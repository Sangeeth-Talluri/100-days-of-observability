# Day 22 — Prometheus Federation

**In one line:** **Federation** lets one Prometheus server scrape selected time series from other Prometheus servers, so you can build one global view from many local servers — without moving all the raw data.

---

## 1. Explain it like I'm five

Imagine every classroom in a school keeps its own attendance book. The book has every detail: every child, every day, every late minute.

The school principal does not need all that detail. She only needs one number per classroom: "How many children are here today?"

So every morning, each classroom sends her just that one number. She writes the numbers in her own small book. Now she can answer, "How is the whole school today?" — and if one classroom looks wrong, she walks to that classroom and reads the full book there.

That is Prometheus federation:

- Each **local Prometheus** (the classroom book) scrapes its own cluster in full detail.
- A **global Prometheus** (the principal's book) scrapes only a small, chosen set of series from each local server.
- For detail, you go to the local server. For the big picture, you query the global one.

The important word is **selected**. Federation is not "copy everything to one place." It is "copy only the few numbers the global view needs."

---

## 2. The real definition

### The `/federate` endpoint

Every Prometheus server has a special HTTP endpoint: `/federate`. When you call it, you must give at least one `match[]` parameter. Each `match[]` value is an instant vector selector (Day 14) — for example `up`, `{job="api-server"}`, or `{__name__=~"job:.*"}`. Prometheus returns the **current value** of every series that matches, in the normal text exposition format — the same format an exporter returns on `/metrics`.

So federation is just a scrape. The global Prometheus treats each local Prometheus as a scrape target, but instead of `/metrics` it scrapes `/federate` with `match[]` parameters that say which series to bring home. The copied samples are stored in the global server's own TSDB, like any other scraped data. From then on, they are normal series: you query them with PromQL, graph them in Grafana, and alert on them.

Two details decide whether federation works well:

1. **`honor_labels: true`** on the federation scrape job. The series coming from a local server already carry labels like `job` and `instance`. Without `honor_labels`, the global server overwrites those labels with its own scrape values, and the originals are renamed to `exported_job` and `exported_instance`. Series from different clusters can then collide and mix together. With `honor_labels: true`, the local server's labels win, and the series keep their true identity.
2. **External labels on each local server**, for example `cluster="prod-eu"` and `region="eu-west"`. These labels are attached to the series the local server exposes, so the global server can always tell where a series came from. Without them, the same metric from 20 clusters looks like 20 copies of one series.

### The two shapes of federation

**Hierarchical federation** is the tree shape from the classroom story. Many local Prometheus servers collect detailed, instance-level data in their own cluster or data center. One or more global servers above them collect only aggregated, job-level data. The usual pattern is:

- On each local server, **recording rules** (Day 15) pre-compute the aggregates the global view needs — for example `job:http_requests:rate5m` or an error ratio per job. The `job:` prefix in the name is the Prometheus naming convention for "this is a job-level recording rule."
- The global server federates only those recording-rule series, plus a few small health series like `up`.

This is how federation scales to tens of data centers: the global server stores a tiny fraction of the total data, because each local server did the heavy math first.

**Cross-service federation** is smaller and sideways. One team's Prometheus scrapes a few selected series from another team's Prometheus, so that one server can query and alert on both datasets together. For example, the checkout team's Prometheus federates the payment service's error rate, so one alert can say "checkout is failing *and* payments are failing."

### What federation is not

Federation is often confused with the systems from Day 21, so be clear:

- It is **not clustering**. The servers do not share storage or coordinate. Each keeps its own TSDB and its own retention.
- It is **not long-term storage**. The global server keeps federated data only for its own retention window, on its own disk.
- It is **not remote write**. Remote write pushes *all* samples (or a filtered set) from Prometheus to a receiver like Mimir. Federation pulls *selected current values* from one Prometheus to another, on a scrape interval.
- It does **not copy history**. `/federate` returns current values only. If the global server was down for an hour, that hour is simply missing in the global view — there is no backfill. The local server still has the data; the global one never will.

That last point is the deepest limit: federation copies **the present, repeatedly**. The resolution of the global copy is the federation scrape interval, not the local scrape interval.

---

## 3. A real example

Your company runs Kubernetes in 12 clusters. Each cluster has its own Prometheus pair, scraping everything in that cluster at 15-second intervals — millions of series per cluster.

Leadership wants one dashboard: "Request rate and error rate for the checkout service, all clusters, one graph." The on-call team wants one alert: "Checkout error rate above 5% in any cluster for 10 minutes."

Copying all raw data from 12 clusters into one Prometheus would be huge and fragile. Instead:

1. In each cluster, a recording rule computes `job:http_requests:rate5m` and `job:http_errors:ratio5m` per job, every 30 seconds. Each local Prometheus has `external_labels: {cluster: <name>}`.
2. One global Prometheus runs a federation job against all 12 local servers, with `match[]` selectors for `{__name__=~"job:.*"}` and `up`, `honor_labels: true`, and a 30-second scrape interval.
3. The global server now holds a few thousand series instead of tens of millions. Grafana points at it for the company-wide dashboard. The global alert fires with a `cluster` label that says exactly where to go look.
4. When the alert fires for `cluster="prod-eu"`, the engineer opens that cluster's local Prometheus or Grafana for the full instance-level detail.

The global view answers "where is the problem?" The local view answers "what exactly is the problem?" Federation is the bridge between the two questions.

---

## 4. What problem does it solve?

1. **One global view without one giant Prometheus.** A single Prometheus cannot scrape every target in 12 clusters — network, memory, and cardinality (Day 10) all say no. Federation lets each cluster keep its own server and still gives you one place for cross-cluster questions.
2. **Cheap global dashboards and alerts.** Aggregates are small. The global server is easy to run, queries are fast, and one alert rule covers every cluster.
3. **Local detail stays local.** High-cardinality, instance-level data never leaves the cluster, so global storage and network costs stay low, and a noisy cluster cannot flood the global server.
4. **A simple path to "both datasets in one server."** Cross-service federation puts another team's key series next to yours for joint queries and alerts, with no new infrastructure.
5. **No new system to operate.** Federation is built into Prometheus. Compared with Thanos or Mimir (Day 21), there is nothing extra to install — it is one scrape job in a config file.

---

## 5. When to use it — and when NOT to

**Use federation when:**
- You have several clusters or data centers, each with its own Prometheus, and you need a global view of **aggregated** numbers: rates, ratios, SLO burn, `up`.
- You want global alerting on symptoms (Day 20) while detail and cause-level alerts stay local.
- One service needs a few series from another service's Prometheus for joint alerting.
- You want the simplest possible global view and can accept its limits below.

**Do NOT use federation when:**
- **You need raw, detailed data globally.** If the global view needs per-instance or per-pod series from everywhere, federation copies become as big as the problem you were avoiding. Use remote write to Mimir/Cortex, or Thanos (Day 21).
- **You need history or backfill.** Federation has gaps whenever the global server or the network is down, and it cannot fetch the past. For durable global history, use long-term storage.
- **You need long retention.** The global Prometheus still deletes data after its retention window (15 days by default). Federation does not change that.
- **You federate from an HA pair without thinking.** If you scrape the same series from both members of a local HA pair, the global server stores both copies and sums double-count. Federate from one member, or make the copies distinguishable and deduplicate in queries — most teams simply federate from one and accept that a local failover means a small global gap, or run two global servers each federating from one side.
- **The `match[]` list is huge.** Each `match[]` selector costs the local server an instant query on every federation scrape. A few selectors with a regex on `__name__` are cheap; hundreds of selectors, or one selector matching millions of series, will hurt both servers.

Honest trade-off: federation is simple and cheap, and in exchange you accept a **lossy, present-only copy**. The global view is a summary with gaps, at scrape-interval resolution. For many teams that is exactly enough. When it stops being enough — raw detail, long history, no gaps — that is the signal to move to Thanos or Mimir, not to federate harder.

---

## 6. Hands-on: two Prometheus servers, one federating the other (20 minutes)

You will run a **local** Prometheus that scrapes itself, and a **global** Prometheus that federates selected series from the local one. Docker is the only requirement.

### Step 1 — Write the local server config

Save as `local.yml`. Note the external label `cluster: demo-local` — this is how the global server will know where series came from. The recording rule creates the job-level aggregate the global server will federate.

```yaml
# local.yml — the "classroom" Prometheus
global:
  scrape_interval: 15s
  external_labels:
    cluster: demo-local

rule_files:
  - /etc/prometheus/rules.yml

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ['localhost:9090']
```

Save as `rules.yml`:

```yaml
# rules.yml — aggregates computed locally, federated globally
groups:
  - name: job-aggregates
    interval: 30s
    rules:
      - record: job:prometheus_http_requests:rate5m
        expr: sum by (job) (rate(prometheus_http_requests_total[5m]))
```

### Step 2 — Write the global server config

Save as `global.yml`. This is the heart of federation: `metrics_path: /federate`, `honor_labels: true`, and `match[]` params that select only the recording-rule series and `up`.

```yaml
# global.yml — the "principal" Prometheus
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: federate
    scrape_interval: 30s
    honor_labels: true
    metrics_path: /federate
    params:
      'match[]':
        - '{__name__=~"job:.*"}'
        - 'up'
    static_configs:
      - targets:
        - 'prom-local:9090'
```

In production, the target list holds one address per cluster (found by service discovery, Day 18), and the `match[]` list stays this short.

### Step 3 — Start both servers

```bash
docker network create fednet

docker run -d --rm --name prom-local --network fednet \
  --publish 9090:9090 \
  --volume "$(pwd)"/local.yml:/etc/prometheus/prometheus.yml \
  --volume "$(pwd)"/rules.yml:/etc/prometheus/rules.yml \
  prom/prometheus:latest \
  --config.file=/etc/prometheus/prometheus.yml

docker run -d --rm --name prom-global --network fednet \
  --publish 9091:9090 \
  --volume "$(pwd)"/global.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus:latest \
  --config.file=/etc/prometheus/prometheus.yml
```

The local server is at `http://localhost:9090`, the global one at `http://localhost:9091`.

### Step 4 — See what `/federate` returns

Ask the local server directly for the federated series. Note how `match[]` must be URL-encoded (`%5B%5D` is `[]`):

```bash
curl -s -G 'http://localhost:9090/federate' \
  --data-urlencode 'match[]={__name__=~"job:.*"}' \
  --data-urlencode 'match[]=up'
```

Expected output, after about a minute (the recording rule needs a little data first):

```
job:prometheus_http_requests:rate5m{cluster="demo-local",job="prometheus"} 0.0xx 17...
up{cluster="demo-local",instance="localhost:9090",job="prometheus"} 1 17...
```

Two things to notice: the `cluster="demo-local"` external label is present, and these are **current values with timestamps** — one sample per series, not history. That is all federation ever moves.

### Step 5 — Query the global server

Wait one federation interval (30s), then query the global server — not the local one:

```bash
curl -s -G 'http://localhost:9091/api/v1/query' \
  --data-urlencode 'query=job:prometheus_http_requests:rate5m'
```

Expected: `"status":"success"` with one series carrying `cluster="demo-local"` and `job="prometheus"`. The global server never scraped the local server's targets — it only scraped `/federate` — yet the aggregate is now in its own TSDB, ready for Grafana and alert rules.

Also check the federation job's own health on the global server:

```bash
curl -s -G 'http://localhost:9091/api/v1/query' \
  --data-urlencode 'query=up{job="federate"}'
```

`1` means the last federation scrape succeeded. Alert on this in production: if federation breaks, your global view silently goes stale, and stale looks exactly like "all quiet."

### Step 6 — Clean up

```bash
docker stop prom-global prom-local
docker network rm fednet
```

### What to look for

- **No `job:` series from `/federate`:** the recording rule has not evaluated yet, or `rules.yml` is not loaded. Check `http://localhost:9090/rules` and wait a minute.
- **Series arrive with `exported_job` labels:** `honor_labels: true` is missing on the federation job. Fix it before anything else — label collisions corrupt the global view quietly.
- **Global query returns nothing but `up{job="federate"}` is 1:** the scrape works but the selectors match nothing. Test the same `match[]` values with `curl` against the local server (Step 4).
- **Duplicate series, double-counted sums:** you are federating the same data from two sources (an HA pair, or two global jobs). Federate each series from exactly one place.

---

## 7. Key terms from today

- **Federation** — one Prometheus scraping selected time series from another Prometheus server's `/federate` endpoint.
- **`/federate` endpoint** — the HTTP endpoint on every Prometheus that returns current values of series matching the given `match[]` selectors, in exposition format.
- **`match[]`** — URL parameter selecting which series to federate; each value is an instant vector selector, and multiple values are combined as a union. At least one is required.
- **Local / leaf Prometheus** — the server close to the workloads, holding full detail for its cluster.
- **Global Prometheus** — the higher-level server that federates aggregates from many local servers for the company-wide view.
- **Hierarchical federation** — the tree shape: detailed local servers below, aggregated global servers above.
- **Cross-service federation** — one service's Prometheus federating selected series from another service's Prometheus, for joint queries and alerts.
- **`honor_labels`** — scrape option; `true` means labels from the source server win over the scraping server's labels. Required for federation.
- **External labels** — labels a Prometheus attaches to all its exposed series, like `cluster` and `region`; how the global server tells sources apart.
- **Recording rule aggregate** — a pre-computed job-level series (Day 15), usually named `job:...`, made locally so federation only moves small numbers.

---

## 8. Common mistakes

1. **Federating raw series instead of aggregates.** Matching `{job="kubernetes-pods"}` or a broad regex pulls instance-level detail into the global server, and it becomes the giant Prometheus you were avoiding. Compute `job:` recording rules locally; federate those.
2. **Forgetting `honor_labels: true`.** Labels get overwritten, originals become `exported_job`/`exported_instance`, and series from different clusters collide. The graphs still draw — they are just wrong.
3. **No external labels on local servers.** Without `cluster`/`region`, the global server cannot tell sources apart, and "which cluster is broken?" has no answer.
4. **Expecting history.** Federation copies current values on an interval. Downtime means permanent gaps in the global view, and there is no backfill. If gaps are unacceptable, you need remote write or Thanos/Mimir (Day 21).
5. **Federating both members of an HA pair.** Both copies land in the global TSDB and every `sum()` double-counts. Federate each series from exactly one source.

---

## 9. Recap — the 5 things to remember

1. **Federation is a scrape:** the global Prometheus scrapes `/federate` on local servers, with `match[]` selectors choosing which series to copy. The copies become normal series in the global TSDB.
2. **Select aggregates, not raw data:** local recording rules compute `job:`-level rates and ratios; the global server federates only those, plus small health series like `up`. That is what makes it scale.
3. **Two settings make it correct:** `honor_labels: true` on the federation job, and external labels like `cluster` on every local server.
4. **It is a present-only, lossy copy:** current values at scrape-interval resolution, gaps when anything is down, no backfill, and retention still limited by the global server's own disk.
5. **Know when to outgrow it:** global raw detail, long history, or no-gap requirements mean remote write to Mimir/Cortex or Thanos (Day 21) — federation is the simple global view, not the global database.

**Tomorrow — Day 23:** Prometheus sharding and horizontal scaling — what to do when one Prometheus cannot scrape everything, and how to split the work across many servers.
