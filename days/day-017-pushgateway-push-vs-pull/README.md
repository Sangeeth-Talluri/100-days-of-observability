# Day 17 — Pushgateway, and Push vs Pull Trade-offs

**In one line:** Prometheus normally *pulls* metrics by knocking on a target's door — but a job that lives for 40 seconds and then dies has no door to knock on, so the **Pushgateway** is a mailbox where short-lived jobs drop their final numbers before they disappear, and Prometheus reads the mailbox later.

---

## 1. Explain it like I'm five

Imagine you run a bakery. Every morning, a delivery driver brings fresh flour at 4 AM, drops it off, and is gone by 4:05. You wake up at 7 AM and want to know: "Did the flour arrive? How many bags? Was it on time?"

You cannot ask the driver — he left hours ago. And you cannot stand at the door all night waiting for him.

So you put a **mailbox** by the door. The driver drops a note in it before he leaves: "4:02 AM — 20 bags — on time." When you wake up, you open the mailbox and read the note.

That mailbox is the **Pushgateway**.

- The delivery driver is a **batch job** — a short-lived program (a backup script, a nightly report, a data import) that runs for a few seconds or minutes and then exits.
- The note is the job's **metrics**: how long it took, whether it worked, how many rows it processed.
- You are **Prometheus**. You do not chase the driver. You read the mailbox on your normal schedule, every 15 seconds.
- The mailbox itself is a small server on port **9091**. It holds the latest note from each job until someone replaces it or throws it away.

The big idea: **pull is the rule, push is the exception.** Prometheus pulls from anything that stays alive long enough to be scraped (Day 13). The Pushgateway exists for the one case where pull cannot work — a job that is already gone before the next scrape.

---

## 2. The real definition

### What the Pushgateway is

The Pushgateway is a small, optional Prometheus component. It accepts metrics pushed to it over HTTP, stores the most recent push for each **group**, and exposes everything it holds on its own `/metrics` endpoint for Prometheus to scrape. It is a **cache of last values** — not a database, not an aggregator.

```
Batch job (runs 40 seconds, then exits)
      │  push (HTTP POST/PUT)
      ▼
 Pushgateway :9091  ←── holds the last push for each group
      │  scrape (normal Prometheus pull, every 15s)
      ▼
 Prometheus :9090
```

### The grouping key

A push goes to a URL that names the group it belongs to:

```
/metrics/job/<job_name>                     ← minimum: just the job name
/metrics/job/<job_name>/instance/<instance> ← job + instance
/metrics/job/<job_name>/<label>/<value>     ← any extra grouping labels
```

The **grouping key** is the job name plus any extra labels in the URL. Every unique grouping key is a separate group. A push to the same URL replaces the group's metrics — it never adds to them.

### PUT, POST, and DELETE — three verbs, three different effects

| HTTP method | What it does to the group |
|---|---|
| **PUT** | Replaces the **whole group** with the pushed metrics. Anything not in the new push is gone. |
| **POST** | Replaces only the metrics **with the same names** as the pushed ones. The rest of the group stays. |
| **DELETE** | Deletes the **whole group**. |

Client libraries match this exactly: Python's `push_to_gateway()` uses PUT, `pushadd_to_gateway()` uses POST, `delete_from_gateway()` uses DELETE. Go's `push.Pusher` has `Push()` (PUT) and `Add()` (POST).

### Two facts that decide everything else

1. **Nothing ever expires on its own.** A pushed metric stays in the Pushgateway forever — across restarts too, if you turn on persistence — until someone deletes it. A job that stops running leaves its last good numbers sitting there, looking healthy.
2. **The Pushgateway records when each group was last pushed.** Every group gets a `push_time_seconds` gauge (the Unix time of the last successful push). That timestamp — not the job's own metrics — is how you know whether the job is still alive.

### How Prometheus scrapes it

You add the Pushgateway as a normal scrape target, with one setting that matters more than any other:

```yaml
scrape_configs:
  - job_name: "pushgateway"
    honor_labels: true
    static_configs:
      - targets: ["localhost:9091"]
```

`honor_labels: true` tells Prometheus: **keep the `job` and `instance` labels the job pushed**, do not overwrite them with the scrape job's own labels. Without it, Prometheus renames the pushed labels to `exported_job` and `exported_instance`, and your queries and alerts break in a confusing way. This is the single most common Pushgateway setup mistake.

---

## 3. A real example

Your team runs a nightly job at 3 AM. It exports the product catalog from the database, writes a file for the search team, and takes about 40 seconds. It runs once a day and then exits. Prometheus scrapes every 15 seconds — but the job is gone long before the next scrape, and if the job fails to start at all, there is nothing to scrape. It is invisible either way.

So the job pushes its result to the Pushgateway before it exits:

```bash
# What the job pushes (its final report card)
catalog_export_last_success_timestamp_seconds 1764988800
catalog_export_duration_seconds 41.3
catalog_export_rows_exported 184203
catalog_export_last_run_success 1
```

Now you can answer every question that matters, from Prometheus, at 9 AM:

**Did it run last night?**

```promql
# Seconds since the last push — the freshness check
time() - push_time_seconds{job="catalog_export"}
```

Result: `31,140` — about 8.6 hours ago. The job runs once a day, so that is exactly right. If this number were 50,000 (almost 14 hours), the job missed its run.

**Did it succeed, and how long did it take?**

```promql
catalog_export_last_run_success{job="catalog_export"}          # 1 = success, 0 = failed
catalog_export_duration_seconds{job="catalog_export"}          # 41.3 seconds
catalog_export_rows_exported{job="catalog_export"}              # 184,203 rows
```

Result: success, 41 seconds, 184k rows — the same as every other night. And the timestamp metric, `catalog_export_last_success_timestamp_seconds`, tells you *when* it last succeeded, even if the latest run failed: the age of a success is the alert that catches a job that stopped working three nights ago.

Notice what made this work: the job pushed a **small, fixed set of metrics about the service as a whole** — not per-user, not per-request, not per-machine. One group, one job name, a handful of numbers. That is the shape the Pushgateway is built for.

---

## 4. What problem does it solve?

Pull works when the target is alive at scrape time. Three situations break that:

1. **Short-lived jobs.** A cron job, a CI step, a nightly export — it finishes in seconds or minutes, between scrapes, and then the process is gone. There is nothing for Prometheus to knock on.
2. **Jobs that may never start.** If the 3 AM job fails to start, pull has no target and no data — silence. A push model at least leaves the *previous* run's numbers (and their age) to look at.
3. **Network direction.** A job behind a firewall or NAT that Prometheus cannot reach inbound can still make an *outbound* push to the gateway.

The Pushgateway solves these by **decoupling the timing**: the job reports when it finishes, Prometheus reads whenever it likes. The two sides never have to be alive at the same moment.

It also solves a subtle one: **the last result of a finished job is worth keeping.** "How long did last night's backup take?" is a question you ask at noon, long after the backup process exited. The Pushgateway keeps that answer on the shelf.

---

## 5. When to use it — and when NOT to

The official Prometheus guidance is one sentence, and it is worth memorizing:

> **The Pushgateway should only be used to capture the outcome of a service-level batch job.**

**Use it when:**
- A **service-level batch job** finishes and you want its outcome: a nightly export, a backup, a data import, a report generator, a cleanup script. The numbers are about the *service*, not about one machine.
- The job is **short-lived** — it runs for seconds or a few minutes and exits before Prometheus can scrape it.
- The number of groups is **small and fixed**: one group per job, maybe one per job-and-environment. Each run overwrites the last, which is exactly what you want — you care about the latest outcome.

**Do NOT:**
- **Push from long-running services.** If a service stays alive, scrape it directly. Pushing from it adds a middleman, a single point of failure, and stale-metric risk for zero benefit. The `up` metric for a pushed service tells you about the *gateway*, not the service — you lose the "is it alive?" signal that pull gives you for free (Day 13).
- **Push machine-level metrics.** CPU, memory, disk on a host belong in node_exporter (Day 16). The Pushgateway is not a replacement for exporters.
- **Use it as a StatsD replacement.** Pushing a counter increment from many short processes does **not** add up — each push *replaces* the last value for that group. Ten jobs each pushing `+1` leaves the value at `1`, not `10`. Counters need one process that owns them, or a real aggregator.
- **Put high-cardinality labels in the grouping key.** One group per user, per request, per file, per pod — that is a cardinality explosion (Day 10), and because nothing expires, the groups pile up forever. Grouping keys stay small and fixed.
- **Push to get around a firewall as your first answer.** If Prometheus cannot reach a target because of a firewall or NAT, the better fix is usually to move Prometheus (or a second Prometheus, federated — Day 22) closer to the target, or use a proxy like PushProx. Pushing is the fallback, not the design.
- **Trust a pushed value without checking its age.** A metric that says "last backup: success" is meaningless if the push is three days old. Always alert on freshness (Section 6, Step 5) — never on the value alone.

### Push vs pull, side by side

| | Pull (the rule) | Push via Pushgateway (the exception) |
|---|---|---|
| Who starts the conversation | Prometheus | The job |
| Target must be alive at scrape time | Yes | No — it pushes, then exits |
| `up` tells you the target is alive | Yes | No — `up` describes the gateway only |
| Stale data disappears on its own | Yes, within minutes | No — stays until deleted |
| Works for long-running services | Yes | No — wrong tool |
| Works for short-lived batch jobs | No | Yes — its one real job |
| Single point of failure | No — each target is independent | Yes — the gateway holds everything |
| Cardinality risk | Normal | High if grouping keys grow |

---

## 6. Hands-on: push a batch job's result, scrape it, and alert on freshness (30 minutes)

### Step 1 — Run the Pushgateway

```bash
docker run -d -p 9091:9091 --name pushgateway prom/pushgateway
```

Or download the binary from the [Pushgateway releases page](https://github.com/prometheus/pushgateway/releases) and run it — it listens on `:9091` by default, no config file needed. Check it is up:

```bash
curl -s http://localhost:9091/-/healthy
```

Expected output: `OK`. Open `http://localhost:9091/` in a browser — you will see an empty page with a list of groups. It starts empty.

### Step 2 — Push your first metrics with curl

```bash
cat <<EOF | curl --data-binary @- http://localhost:9091/metrics/job/catalog_export
# TYPE catalog_export_duration_seconds gauge
# HELP catalog_export_duration_seconds How long the last export took.
catalog_export_duration_seconds 41.3
# TYPE catalog_export_rows_exported gauge
# HELP catalog_export_rows_exported Rows exported in the last run.
catalog_export_rows_exported 184203
EOF
```

`--data-binary @-` tells curl to read the body from stdin. Refresh `http://localhost:9091/` — the group `catalog_export` now appears, with your two metrics plus `push_time_seconds` and `push_failure_time_seconds`, which the gateway adds itself.

Push the same group again with different numbers and watch the old values vanish — PUT (curl's default for `--data-binary`) **replaces the whole group**.

Now add one metric without touching the others, with POST:

```bash
echo "catalog_export_last_run_success 1" | curl --data-binary @- -X POST \
  http://localhost:9091/metrics/job/catalog_export
```

The group now holds all three metrics. POST replaces only the names you send; PUT replaces everything. Remember the difference — it matters on the failure path (Step 4).

### Step 3 — Scrape it with Prometheus

Add the job to `prometheus.yml` (the file from Day 13) and reload:

```yaml
scrape_configs:
  - job_name: "pushgateway"
    honor_labels: true
    static_configs:
      - targets: ["localhost:9091"]
```

```bash
curl -X POST http://localhost:9090/-/reload
```

Verify: `http://localhost:9090/targets` shows the `pushgateway` job as **UP**. Then query:

```promql
catalog_export_rows_exported{job="catalog_export"}
```

It returns `184203`. Now check what happens without `honor_labels: true`: the pushed `job` label is renamed to `exported_job`, and the query above returns nothing. If a Pushgateway query returns nothing, check `honor_labels` first.

### Step 4 — A real batch job in Python: push success AND failure

A job that only pushes on success leaves you blind when it fails — the old success numbers sit there looking fresh. Push on **both** paths, and use `pushadd_to_gateway` (POST) for the failure, so a failed run never wipes the last-success timestamp:

```python
# catalog_export.py — needs: pip install prometheus_client
import time
from prometheus_client import CollectorRegistry, Gauge, push_to_gateway, pushadd_to_gateway

GATEWAY = "localhost:9091"
JOB = "catalog_export"

# A fresh registry: do NOT push the default process metrics (CPU, memory of
# this short-lived script) — they would be stale junk the moment it exits.
registry = CollectorRegistry()
duration = Gauge("catalog_export_duration_seconds",
                 "How long the last export took", registry=registry)
rows = Gauge("catalog_export_rows_exported",
             "Rows exported in the last run", registry=registry)
success = Gauge("catalog_export_last_run_success",
                "1 if the last run succeeded, 0 if it failed", registry=registry)
last_ok = Gauge("catalog_export_last_success_timestamp_seconds",
                "Unix time of the last successful run", registry=registry)

start = time.time()
try:
    exported = run_export()          # your real work here
    duration.set(time.time() - start)
    rows.set(exported)
    success.set(1)
    last_ok.set_to_current_time()
    # PUT: a successful run replaces the whole group with the fresh report card.
    push_to_gateway(GATEWAY, job=JOB, registry=registry)
except Exception:
    # POST: a failed run only updates what it knows — success stays 0, the
    # duration is recorded, and the last-success timestamp is NOT wiped.
    # (PUT here would delete it, and the age query in Step 5 would have
    # nothing left to measure.)
    duration.set(time.time() - start)
    success.set(0)
    pushadd_to_gateway(GATEWAY, job=JOB, registry=registry)
    raise
```

Two details worth copying into every batch job you write:

- **Separate `CollectorRegistry()`.** The default registry includes Python process metrics. Pushing those from a dead process is meaningless noise that never expires.
- **The failure path pushes too.** A job that crashes before pushing leaves only silence. A job that pushes `success 0` leaves evidence — and your alert can fire on the number, not on the absence of one.

### Step 5 — Alert on freshness, not just on values

The value "success = 1" means nothing if it is three days old. Alert on the **age of the last success** and the **age of the last push**:

```yaml
# rules/catalog_export.yml
groups:
  - name: batch_jobs
    rules:
      - alert: CatalogExportNotSuccessful
        expr: time() - catalog_export_last_success_timestamp_seconds{job="catalog_export"} > 90000
        for: 15m
        labels:
          severity: page
        annotations:
          summary: "Catalog export has not succeeded in over 25 hours"
          description: "The catalog_export job runs once a day. Last success was {{ $value | humanizeDuration }} ago."

      - alert: CatalogExportNotPushing
        expr: time() - push_time_seconds{job="catalog_export"} > 90000
        for: 15m
        labels:
          severity: page
        annotations:
          summary: "Catalog export has not pushed anything in over 25 hours"
          description: "Either the job is not running at all, or it crashes before pushing. Check the cron schedule and the job logs."
```

Why two alerts? They catch different failures. `CatalogExportNotSuccessful` fires when the job runs but keeps failing. `CatalogExportNotPushing` fires when the job never runs at all — no cron trigger, a broken schedule, a crash before the first push. The second one is the alert pull-based monitoring can never give you for a job that does not exist at scrape time.

Test the freshness query by hand first:

```promql
time() - push_time_seconds{job="catalog_export"}
```

Right after a push it should be a small number (seconds). Wait a minute, run it again, and watch it grow — that is the age of the last push, ticking up in real time.

### Step 6 — Delete a group you no longer need

A retired job's group stays in the Pushgateway forever. Clean it up with the DELETE API (or the "Delete group" button on the gateway's web page):

```bash
curl -X DELETE http://localhost:9091/metrics/job/catalog_export
```

Refresh `http://localhost:9091/` — the group is gone, and Prometheus stops seeing its metrics on the next scrape. Make this part of a job's retirement checklist, and part of a test job's teardown: a test that pushes `job="catalog_export_test"` and never deletes it leaves a permanent ghost group in production.

### Step 7 — Surviving a restart (optional, production)

By default the Pushgateway keeps everything in memory. Restart it and every pushed group is gone until the jobs run again. If that gap is unacceptable, persist to disk:

```bash
pushgateway --persistence.file=/var/lib/pushgateway/data --persistence.interval=5m
```

The file is rewritten every 5 minutes (the default interval) and reloaded on start. It narrows the gap after a restart, but it does not make the Pushgateway highly available — there is still one gateway, and if it is down, pushes fail. That is the trade-off you accepted in Section 5: batch jobs can usually afford to retry a push or wait for the next run.

### What to look for

- A query that returns nothing: check `honor_labels: true` in the scrape config first — without it, your `job` label became `exported_job`.
- A metric that looks frozen at an old value: that is the Pushgateway working as designed — nothing expires. Check `push_time_seconds` for the group; the push is old, not the value wrong.
- An alert that never fires even though the job stopped: you alerted on the *value* (`success == 0`) instead of the *freshness* (`time() - push_time_seconds`). A dead job leaves `success == 1` behind forever. Alert on age.
- A group that keeps growing new series: a grouping key with a changing label (a pod name, a timestamp, a request ID) — every value creates a permanent group. Fix the job to push a fixed key.
- Pushed counters that do not add up: they were never meant to. Each push replaces the last. If you need a real total, keep the counter in a long-lived process and scrape it, or push a gauge of the final total from the job.

---

## 7. Key terms from today

- **Pushgateway** — a small Prometheus component (default port **9091**) that accepts pushed metrics, holds the latest push per group, and serves them on `/metrics` for Prometheus to scrape.
- **Grouping key** — the job name plus any extra labels in the push URL (`/metrics/job/<job>/instance/<instance>/...`). It identifies one group of metrics, updated or deleted as a unit.
- **Push vs pull** — pull: Prometheus asks a live target for metrics. Push: a job sends its metrics to the gateway before it exits. Pull is the rule; push is the exception for jobs pull cannot reach.
- **`push_time_seconds`** — a gauge the gateway adds to every group: the Unix time of the last successful push. The freshness check — alert on its age, not just on values.
- **`honor_labels: true`** — the scrape-config setting that keeps the job's pushed `job` and `instance` labels instead of overwriting them. Without it, pushed labels are renamed `exported_job` / `exported_instance`.
- **PUT / POST / DELETE** — PUT replaces the whole group; POST replaces only metrics with the same names; DELETE removes the group. Python: `push_to_gateway` (PUT), `pushadd_to_gateway` (POST), `delete_from_gateway` (DELETE).
- **Service-level batch job** — the one approved Pushgateway use case: a short-lived job whose result is about the service as a whole (a backup, an export, an import), not about one machine.
- **Stale metrics** — pushed metrics that never expire. A dead job's last good numbers keep being scraped until someone deletes the group.
- **`--persistence.file`** — the flag that saves pushed groups to disk so they survive a gateway restart.
- **PushProx** — a proxy for the firewall case: it lets Prometheus pull through a firewall instead of pushing around it. Prefer it (or moving Prometheus closer) over the Pushgateway when the target is long-lived.

---

## 8. Common mistakes

1. **Using the Pushgateway for a long-running service.** If the service is alive, scrape it. Pushing from it hides failures (the gateway's `up` says nothing about your service), adds a single point of failure, and leaves stale numbers behind when the service dies. The gateway is for jobs that *cannot* be scraped, not for jobs you *prefer* not to scrape.
2. **Forgetting `honor_labels: true`.** Without it, Prometheus overwrites the pushed `job` label and renames yours to `exported_job`. Every query and alert written against `job="catalog_export"` silently returns nothing — and the metrics are still there, under a different label, which makes it look like the job never pushed.
3. **Alerting on the value instead of the freshness.** `catalog_export_last_run_success == 0` only fires if the job *ran and failed*. A job that stopped running three days ago still shows `success == 1` from its last good run. The alert that catches a dead job is `time() - push_time_seconds > threshold`.
4. **Treating pushes like increments.** Ten short processes each pushing `counter +1` do not make `10` — each push replaces the last, so the value ends at `1`. The Pushgateway is a cache of last values, not a StatsD aggregator. Push final totals as gauges, or keep the counter in a long-lived process.
5. **Putting a changing label in the grouping key.** `instance=pod-abc123`, a timestamp, a request ID — every new value creates a new group that never expires. That is a cardinality bomb (Day 10) that nobody cleans up. Grouping keys are fixed: job name, maybe environment, nothing that changes per run.

---

## 9. Recap — the 5 things to remember

1. **Pull is the rule, push is the exception:** Prometheus scrapes live targets. The Pushgateway (port **9091**) exists only for jobs that are already gone before the next scrape.
2. **It is a mailbox, not a database:** jobs push their final numbers, the gateway holds the latest push per **grouping key**, and Prometheus scrapes the gateway on its normal schedule.
3. **Nothing expires:** a pushed metric stays forever until deleted. Always alert on **freshness** — `time() - push_time_seconds` — not just on the value.
4. **PUT replaces the group, POST merges, DELETE removes:** use `push_to_gateway` for a clean success report, `pushadd_to_gateway` on the failure path so a failed run never wipes the last-success timestamp.
5. **Set `honor_labels: true`, and keep groups small and fixed:** one group per service-level batch job, no changing labels, no long-lived services, no machine metrics — those belong to direct scraping and exporters.

**Tomorrow — Day 18:** Service discovery and relabeling in Prometheus — how Prometheus finds targets that keep changing, and how relabeling turns raw discovery data into the labels your queries need.
