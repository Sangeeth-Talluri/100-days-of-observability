# Day 13 — Prometheus: Architecture and the Pull Model

**In one line:** Prometheus is a single server that walks around your systems on a schedule, asks each one "how are you doing right now?", writes the answers into its own time-series database, and lets you query and alert on them — it pulls the data to itself instead of waiting for your services to send it.

---

## 1. Explain it like I'm five

Imagine you are the school nurse, and you need to know how every child in the school is feeling.

There are two ways to do it. **The push way:** you sit in your office and hope every sick child walks in and tells you. If a child is too sick to walk, you never hear about them. If a child forgets, you never hear about them.

**The pull way:** you walk the halls yourself, classroom by classroom, on a fixed schedule. You stop at every desk and ask, "How are you feeling?" Every child answers — or you notice immediately when one does not answer. You write the answers in your notebook with the time.

Prometheus is the nurse who walks the halls. It does not wait for your services to report in. Every 15 seconds (or whatever interval you set), it sends an HTTP request to each target's `/metrics` page and collects the numbers. If a target does not answer, Prometheus knows *right away* — because the silence itself is the signal.

That one design choice — **the server goes and fetches, the targets just answer** — shapes everything else about Prometheus: how it finds targets, how it stores data, and how it tells you something is down.

---

## 2. The real definition

### The pull model, in one paragraph

A **target** is any process that exposes metrics on an HTTP endpoint, usually `/metrics` (Days 6, 7, and 12 showed how to build one). A **scrape** is one HTTP GET request from the Prometheus server to a target. Prometheus runs a scrape loop per target: every `scrape_interval`, it fetches the target's `/metrics` page, parses the text format, attaches labels (which job, which instance), and stores every sample in its local time-series database (TSDB), stamped with the scrape time. If the fetch fails or times out, the scrape is recorded as failed — and a built-in metric called `up` drops to `0` for that target.

### The parts inside one Prometheus server

```
                  ┌─────────────────────────────────────────────┐
                  │                Prometheus server          │
                  │                                             │
  ┌─────────┐     │  ┌──────────────────┐   ┌──────────────┐   │
  │ Service │     │  │ Service discovery│   │   TSDB       │   │
  │discovery│────▶│  │ + relabeling     │   │  (WAL + head │   │
  │ (static,│     │  └────────┬─────────┘   │   + blocks)  │   │
  │ K8s,    │     │           │ scrape      └──────┬───────┘   │
  │ Consul) │     │  ┌────────▼─────────┐          │           │
  └─────────┘     │  │ Scrape manager   │          │           │
                  │  │ (one loop per    │          │           │
  ┌─────────┐     │  │  target, every   │          │           │
  │ Targets │◀────│  │  scrape_interval)│          │           │
  │ /metrics│     │  └──────────────────┘          │           │
  └─────────┘     │  ┌──────────────────┐   ┌──────▼───────┐   │
                  │  │ Rules engine     │   │ PromQL engine│   │
                  │  │ (recording +    │   │ + HTTP API / │   │
                  │  │  alerting rules) │   │   web UI     │   │
                  │  └────────┬─────────┘   └──────────────┘   │
                  │           │ alerts                        │
                  │           ▼                               │
                  │     Alertmanager (a separate process)     │
                  └─────────────────────────────────────────────┘
```

Each part has one job:

| Part | What it does |
|---|---|
| **Service discovery** | Finds the targets to scrape — from a static list, from Kubernetes, from Consul, from a cloud API, and more. Targets come and go; discovery keeps the list current. (Day 18 goes deep.) |
| **Scrape manager** | Runs one scrape loop per target. Every `scrape_interval`, it sends the HTTP request, applies the `scrape_timeout`, and hands the samples to the TSDB. |
| **TSDB** | The built-in time-series database. New samples land first in a **write-ahead log (WAL)** on disk (so a crash loses nothing) and in an in-memory **head block**. Every 2 hours the head is cut into an immutable **block** on disk; older blocks are compacted into bigger ones. Data is kept for the retention period — **15 days by default** — then deleted. It is a *short-term* store, not an archive. |
| **Rules engine** | Evaluates rules on a schedule (`evaluation_interval`): **recording rules** pre-compute expensive queries into new series, and **alerting rules** produce alerts when a condition holds for a set time. |
| **PromQL engine + HTTP API / web UI** | Answers queries (`/api/v1/query`, `/api/v1/query_range`) and serves the UI on port **9090**. This is where you ask questions (Day 14 is PromQL). |
| **Alertmanager** | A **separate process** — not inside Prometheus. Prometheus sends it firing alerts; Alertmanager groups, silences, and routes them to PagerDuty, Slack, email, and more. (Day 19 goes deep.) |

### The three numbers that control a scrape

| Setting | Default | What it means |
|---|---|---|
| `scrape_interval` | `1m` | How often Prometheus fetches each target. Most teams set `15s` or `30s` — shorter means fresher data and more storage. |
| `scrape_timeout` | `10s` | How long Prometheus waits for an answer before giving up. It **cannot be longer than the scrape interval**. |
| `evaluation_interval` | `1m` | How often recording and alerting rules are evaluated. |

These defaults matter because a common beginner surprise is "why is my graph one minute old?" — the answer is usually the default 1-minute scrape interval.

### Why pull instead of push?

| Pull (Prometheus) | Push (agents send data in) |
|---|---|
| The server knows immediately when a target stops answering — `up == 0` *is* the health check. | A missing push looks the same as "nothing changed" — you need extra logic to notice silence. |
| No agent to install on the target — the app only needs to expose `/metrics`. | Each service needs an agent or SDK that knows where to send data. |
| The server controls the pace: one interval for everything, easy to reason about. | Each service pushes at its own pace; bursts and floods are the sender's choice. |
| Works best when the server can reach the target over the network. | Works best when the target cannot be reached (short-lived batch jobs, firewalled networks). |

Prometheus is not dogmatic about it: for jobs that are too short-lived to be scraped (a cron job that runs for 30 seconds), it offers the **Pushgateway** — a small middleman that accepts pushes and lets Prometheus scrape *it*. (Day 17 covers it.) But the default, and the right mental model, is pull.

---

## 3. A real example

Your checkout service from Day 12 runs three copies, plus a `node_exporter` on each host. Your Prometheus config has two jobs:

```yaml
global:
  scrape_interval: 15s
  scrape_timeout: 10s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "checkout"
    static_configs:
      - targets: ["checkout-1:8000", "checkout-2:8000", "checkout-3:8000"]
  - job_name: "node"
    static_configs:
      - targets: ["host-1:9100", "host-2:9100", "host-3:9100"]
```

Every 15 seconds, Prometheus runs **6 scrape loops** — one per target. Each loop does the same thing:

1. HTTP GET `http://checkout-1:8000/metrics` (with a 10-second timeout).
2. Parse the text — `checkout_requests_total`, `checkout_in_flight`, `checkout_duration_seconds_bucket{...}`, and so on.
3. Add the labels `job="checkout"` and `instance="checkout-1:8000"` to every sample.
4. Write the samples into the TSDB, stamped with the scrape time.
5. Record scrape health as its own metrics (more on these in the hands-on part).

Now imagine `checkout-2` crashes at 2:14 PM. The next scrape at 2:14:15 fails — connection refused. Prometheus does not wait for anyone to tell it. It records `up{job="checkout", instance="checkout-2:8000"} = 0`, and the scrape-failure counter goes up. Your alert rule — "any target down for 1 minute" — fires, and Alertmanager pages you at 2:15. The pull model turned a crash into a page in under a minute, with **no agent on the dead machine and no heartbeat the dead machine had to send**.

Meanwhile, the surviving two copies keep answering, so `rate(checkout_requests_total[5m])` keeps working — it just sums two instances instead of three. That is also why Day 12's histogram advice matters: the percentile is still computable from the buckets of the two live instances.

---

## 4. What problem does it solve?

**"I have fifty services and I need to know, right now, which ones are alive, how they are behaving, and what changed — without installing an agent on every machine and without trusting each service to report its own death."**

Before the pull model, the usual answer was agents: a daemon on every host, pushing data to a central collector. That works, but it has three pains Prometheus removes:

- **Dead services cannot report themselves.** A push agent on a crashed host sends nothing, and silence is ambiguous. A pull server *detects* the silence, because it was the one asking.
- **Every service needs a sender.** With pull, the service only needs to *expose* numbers — one HTTP endpoint, no outbound connection, no credentials to a collector, no queue to manage.
- **One pace, one place.** Every metric in the system arrives on the same schedule, with the same labels, in one database, behind one query language. Debugging starts from one UI instead of five pipelines.

The trade-off is honest: Prometheus is a *local, short-term* database (15 days by default) on a *single* server. It is not a data warehouse, and it is not a log store. Long-term storage and multi-server scale come later (Days 21–25) — by adding components around this same core, not by replacing it.

---

## 5. When to use it — and when NOT to

**Prometheus — use when:**

- Your services are long-lived and reachable over HTTP — the normal case for microservices, VMs, and Kubernetes.
- You want health detection for free: `up == 0` tells you a target died, with no extra heartbeat system.
- You want one query language (PromQL) over metrics from many sources, with alerting built in.
- Your retention need is days to a few weeks locally, with long-term storage handled by a remote backend (Thanos, Mimir, Cortex — Day 21).

**Prometheus — do NOT use when:**

- Your jobs are too short-lived to be scraped — a 10-second batch job may finish between two scrapes. Use the Pushgateway (Day 17) or a different tool for batch-job results.
- Prometheus cannot reach the target — a service behind a firewall that only allows outbound traffic, or an edge device with no inbound port. Push-based collection fits better there.
- You need months or years of raw metrics in the same store. The TSDB is a short-term store; forcing long retention onto it means a huge disk and slow queries. Send data onward with `remote_write` instead.
- You need logs or traces as your primary data. Prometheus stores numbers only. Logs go to Loki (Day 29), traces to Tempo or Jaeger (Days 42–43) — and Grafana ties them together (Day 51).

**The honest rule:** if your services live long enough to be scraped and Prometheus can reach them, pull is the simplest reliable design. Reach for push only where pull physically cannot work.

---

## 6. Hands-on: run Prometheus, scrape two jobs, and watch it notice a dead target (30 minutes)

You will run Prometheus and node_exporter in Docker, scrape the checkout service from Day 12, and watch the `up` metric catch a target going down.

### Step 1 — Start the checkout service from Day 12

```bash
python3 four_types.py
```

It serves metrics on `http://127.0.0.1:8000/metrics`. Leave it running.

### Step 2 — Write the Prometheus config

Save this as `prometheus.yml`. Note the `global` block: the **defaults are 1m** for `scrape_interval` and `evaluation_interval`, and `10s` for `scrape_timeout` — here we set them explicitly to 15s so the graphs move fast.

```yaml
global:
  scrape_interval: 15s
  scrape_timeout: 10s
  evaluation_interval: 15s

scrape_configs:
  - job_name: "checkout"
    static_configs:
      - targets: ["host.docker.internal:8000"]
  - job_name: "node"
    static_configs:
      - targets: ["node-exporter:9100"]
```

### Step 3 — Run node_exporter and Prometheus

```bash
docker run -d --name node-exporter -p 9100:9100 prom/node-exporter

docker run -d --name prometheus -p 9090:9090 \
  -v "$PWD/prometheus.yml:/etc/prometheus/prometheus.yml" \
  -v prom-data:/prometheus \
  prom/prometheus:v3.13.1 \
  --config.file=/etc/prometheus/prometheus.yml \
  --storage.tsdb.path=/prometheus \
  --storage.tsdb.retention.time=30d
```

Two details in that command:

- `--storage.tsdb.retention.time=30d` raises retention from the 15-day default to 30 days. (You can also cap by size with `--storage.tsdb.retention.size`, e.g. `200GB` — whichever limit is hit first applies.)
- The version is pinned (`v3.13.1`) instead of `:latest`, so the setup is reproducible.

### Step 4 — Check the targets

Open http://localhost:9090 and go to **Status → Targets**. You should see both jobs **UP**, with a "Last Scrape" time a few seconds ago and a "Duration" well under 1 second.

If a target shows **DOWN**, click it: the error message is right there ("connection refused", "timeout", "404"). That error text is the first thing to read whenever a target is down — Prometheus tells you *why* the scrape failed.

### Step 5 — Query the scrape's own metrics

Prometheus monitors itself. In the expression browser (http://localhost:9090/graph), try these:

**Is every target up? (1 = yes, 0 = no)**

```
up
```

**How long did each scrape take?**

```
scrape_duration_seconds
```

**How many samples did each scrape collect?**

```
scrape_samples_scraped
```

**How many samples survived relabeling and were actually stored?**

```
scrape_samples_post_metric_relabeling
```

These four queries are your first move whenever "the graph looks wrong" — they separate "the target is broken" from "Prometheus is not collecting" from "the query is wrong".

### Step 6 — Kill a target and watch Prometheus notice

Stop the checkout service (`Ctrl+C` in its terminal), wait about 30 seconds, and query `up` again:

```
up{job="checkout"}
```

It now returns `0`. The graph of `up` shows a clean step from 1 to 0 at the moment the service died — no heartbeat was missed, no agent had to report, because Prometheus was the one asking.

Restart the service and `up` returns to `1`. Try the same with node_exporter:

```bash
docker stop node-exporter
```

Wait 30 seconds, check `up{job="node"}` — `0`. Then `docker start node-exporter` brings it back.

### Step 7 — Look inside the TSDB

```bash
docker exec prometheus ls /prometheus
```

Expected output (the block names are random-looking IDs — yours will differ):

```
01K.../        # a 2-hour block of compressed samples
01K.../        # another 2-hour block
chunks_head/   # the in-memory head block, on disk
lock
queries.active
wal/           # write-ahead log — what survives a crash
```

Each `01K...` directory is one immutable 2-hour block. The WAL holds the newest samples; if Prometheus restarts, it replays the WAL to rebuild the head block. After 30 days (your retention setting), whole blocks are deleted.

### What to look for

- **The `up` metric is the cheapest health check you own.** Alert on it before you alert on anything else — it catches crashes, network partitions, and bad deploys without any instrumentation in the app.
- **Scrape duration tells you when a target is struggling.** A target that answers in 9.5 seconds with a 10-second timeout is one slow day away from failing every scrape.
- **Samples scraped vs samples stored.** If `scrape_samples_scraped` is much bigger than `scrape_samples_post_metric_relabeling`, relabeling is dropping series — usually on purpose, but check it is the series you meant to drop (Day 18).
- **Retention is a delete, not an archive.** When a block ages past 30 days it is gone. If you need history, `remote_write` it somewhere else *before* that (Day 21).

---

## 7. Key terms from today

- **Prometheus** — an open-source monitoring and alerting system (created at SoundCloud in 2012, now a graduated CNCF project) built around the pull model: it scrapes targets, stores samples in a local TSDB, and answers PromQL queries.
- **Pull model** — the server fetches metrics from each target on a schedule, instead of targets sending data in. Silence from a target is detected immediately.
- **Target** — one thing Prometheus scrapes: an HTTP endpoint (usually `/metrics`) on a host and port. Identified by the labels `job` and `instance`.
- **Job** — a group of targets that do the same thing, e.g. all `checkout` instances. The `job` label comes from `job_name` in the config.
- **Scrape** — one HTTP GET of a target's `/metrics` page, at the `scrape_interval`, giving up after `scrape_timeout`.
- **TSDB** — Prometheus's built-in time-series database. New samples go to the **WAL** (write-ahead log) and the in-memory **head block**; every 2 hours the head is cut into an immutable **block** on disk; blocks are compacted and deleted after the retention period.
- **Retention** — how long the TSDB keeps data: **15 days by default**, set with `--storage.tsdb.retention.time` (or capped by size with `--storage.tsdb.retention.size`).
- **`up`** — a built-in metric Prometheus creates for every target: `1` if the last scrape worked, `0` if it failed. Your cheapest health check.
- **Service discovery** — how Prometheus finds targets: static lists, Kubernetes, Consul, cloud APIs, and more. It keeps the target list current as services start and stop.
- **Relabeling** — rewriting target labels before scraping (drop targets, add labels, change the scrape path). Day 18 goes deep.
- **Recording rule** — a PromQL query Prometheus evaluates on a schedule and stores as a new series, so dashboards do not recompute it every time.
- **Alerting rule** — a PromQL query evaluated on a schedule; when it stays true for the `for` duration, Prometheus sends an alert to Alertmanager.
- **Alertmanager** — the separate process that receives alerts from Prometheus and groups, silences, and routes them to PagerDuty, Slack, email, and more.
- **Pushgateway** — a small middleman for short-lived jobs: the job pushes to it, Prometheus scrapes it. Day 17 goes deep.
- **`remote_write`** — sending samples onward to a long-term backend (Thanos, Mimir, Cortex, VictoriaMetrics) as they arrive. Day 21 goes deep.

---

## 8. Common mistakes

1. **Leaving the default 1-minute scrape interval and wondering why graphs lag.** The default `scrape_interval` is `1m`, not `15s`. If you want fresh data, set it explicitly — `15s` is the common choice — and remember shorter intervals mean more samples and more storage.
2. **Treating Prometheus as long-term storage.** The TSDB keeps 15 days by default and deletes old blocks. Teams that raise retention to a year get a giant disk and slow queries, then blame Prometheus. Keep local retention short and `remote_write` history elsewhere.
3. **Not alerting on `up`.** The single most useful alert in any Prometheus setup is "a target has been down for 1 minute." It needs no app instrumentation, it catches crashes and bad deploys, and beginners skip it because it feels too simple — then find out about an outage from a customer instead of a page.

---

## 9. Recap — the 5 things to remember

1. **Prometheus pulls.** It scrapes each target's `/metrics` page on a schedule — the server asks, the target answers, and silence is detected immediately.
2. **One server, five jobs inside:** service discovery finds targets, the scrape manager fetches them, the TSDB stores samples (WAL → head block → 2-hour blocks), the rules engine evaluates recording and alerting rules, and the PromQL engine answers queries on port 9090.
3. **The defaults are 1m / 10s / 1m / 15d.** `scrape_interval` 1 minute, `scrape_timeout` 10 seconds, `evaluation_interval` 1 minute, retention 15 days — set them explicitly when you want something else.
4. **`up` is your cheapest health check.** `up == 0` means the last scrape failed — alert on it before anything else, and use `scrape_duration_seconds` and `scrape_samples_scraped` to tell a broken target from a broken collector.
5. **Alertmanager is separate, and the TSDB is short-term.** Prometheus sends alerts out to Alertmanager for routing, and long-term history belongs in a remote backend via `remote_write` — not in the local TSDB.

**Tomorrow — Day 14:** PromQL basics: instant vectors, ranges, and rate() — the query language that turns all these stored samples into answers.
