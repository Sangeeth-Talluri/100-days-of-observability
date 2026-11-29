# Day 10 — Cardinality: The One Concept That Decides Your Power and Your Bill

**In one line:** Cardinality is how many different values a label can take — and because every new combination of label values creates a new time series, one careless label can turn one metric into millions of series, and your observability bill with it.

---

## 1. Explain it like I'm five

Imagine you run a small shop, and every day you count your sales.

**Counting by product type** is easy. You have a notebook with a few rows: "coffee", "tea", "cake", "sandwich". Four rows. Every sale fits in one row. The notebook stays small forever.

Now imagine you decide to count sales **by the name of every customer**. The first week you have 200 rows. After a year, 20,000 rows — and a new row appears every time a new customer walks in. Your notebook grows forever, it takes longer to find anything, and you have to buy a bigger notebook every month.

That is cardinality. **Labels with few values (product type, country, status code) are cheap. Labels with endless values (customer name, user ID, full web address) are expensive — because each new value creates a whole new time series that your system must store, search, and pay for.**

Cardinality is the lever that decides two things at once: **how finely you can slice your data** (your power) and **how much it costs you** (your bill). Get it right, and you can answer almost any question cheaply. Get it wrong, and one deploy can crash your monitoring or double your bill overnight.

---

## 2. The real definition

In metrics, a **time series** is one metric name plus one exact set of label values. For example:

```
http_requests_total{method="GET", status="200", handler="/checkout"}
```

That line is one time series. Change one label value and you have a different series:

```
http_requests_total{method="POST", status="200", handler="/checkout"}
```

**Cardinality** is a count of how many of those exist:

- **Label cardinality** = how many different values one label can take. `status` can be 200, 404, 500… maybe 5 values. `user_id` can be 50,000 values — one per user.
- **Series cardinality** = how many complete label combinations a metric has. It is the **product** of its labels' cardinalities. That multiplication is the whole story of this day.

The maths:

```
series = values(label 1) × values(label 2) × values(label 3) × ...
```

So a metric with 3 labels — method (5 values) × status (5 values) × handler (20 values) — is:

```
5 × 5 × 20 = 500 time series
```

Add one label, `user_id`, with 50,000 users:

```
5 × 5 × 20 × 50,000 = 25,000,000 time series
```

One label turned 500 series into 25 million. And every one of those series costs memory, disk, query time, and money — even the ones nobody ever looks at.

Why does each series cost real resources? In Prometheus, every active series takes roughly 1–3 KiB of memory in the head block (the part of the database that holds recent data). A million series is a few gigabytes of RAM before you store a single sample. And managed services charge by the series: Grafana Cloud Pro, for example, charges $6.50 per 1,000 active series per month beyond the 10,000 free ones — so 100,000 series costs about $585 a month, and 25 million would be over $160,000 a month. The bill is a cardinality bill.

**The rule of thumb from the Prometheus guidance: keep most labels under about 10 values, and if a label could pass 100 values, find another approach.** Low-cardinality labels are your slicing power. High-cardinality detail belongs in logs and traces, not in metrics.

---

## 3. A real example

A team runs a checkout service. Their request counter looks like this:

```
http_requests_total{method, status, handler}
```

With 5 methods, 5 statuses, and 20 handlers, that is 500 series. Dashboards are fast, alerts are fast, the bill is small. Life is good.

Then a developer wants to know *which users* hit errors, so they add a label:

```
http_requests_total{method, status, handler, user_id}
```

Nothing breaks on day one. But the user base grows, and every new user silently creates hundreds of new series (one per method × status × handler combination). Six months later:

- Prometheus uses 10× the memory and restarts with out-of-memory errors.
- Dashboards that used to load in a second now take a minute, because every query scans millions of series.
- The managed-metrics bill jumps from a few hundred dollars to thousands.

The fix is one line — drop the `user_id` label — but finding it took a week, because nobody knew which metric was exploding until the bill arrived. That is the classic cardinality story, and it happens to almost every team once.

**The same trap, in other clothes:**

| The label | Why it explodes |
|---|---|
| `user_id`, `email`, `customer_id` | One value per user — unbounded |
| `request_id`, `trace_id`, `session_id` | Unique per request — the worst possible label |
| Raw URL path, e.g. `/users/84721/orders` | One value per resource ID — unbounded |
| `pod` or `container_id` in Kubernetes | New values every deploy and restart (churn) |
| `commit_sha`, `build_id` | New value every deploy |
| Histogram buckets (`le`) on many labels | Each bucket is a series — 10 buckets × your labels |

The safe replacements: `status` as a *class* (`2xx`, `4xx`, `5xx`), the route *template* (`/users/:id`) instead of the raw path, and the *service* or *region* instead of the individual pod.

---

## 4. What problem does it solve?

Understanding cardinality solves the central tension of metrics:

1. **You keep your slicing power.** Bounded labels — method, status class, region, service — still let you ask "which region is slow?" or "which endpoint errors most?" during an incident. That is the whole point of metrics.
2. **You stop the bill and the crashes.** A metric with a few hundred series costs almost nothing to store and query. The same metric with millions of series can take down your Prometheus and shock your finance team.
3. **You put detail where it belongs.** Per-user and per-request detail is real and useful — but it lives in **logs and traces**, which are built for high-cardinality data. Metrics are for the *shape* of the system, not for individual events. Cardinality is the rule that tells you which is which.

---

## 5. When to use it — and when NOT to

**Use high-cardinality data (lots of unique values) when:**

- It is in **logs or traces** — they are designed for it. A trace ID or user ID in a log line is free and exactly what you want.
- The values are **bounded and small** — status codes, HTTP methods, regions, service names. A handful of values each.
- You genuinely need to slice by it in dashboards and alerts, and the value count is stable over time.

**Do NOT put high-cardinality values in metric labels when:**

- The values are **unbounded** — user IDs, emails, request IDs, session tokens, raw URLs. Every new value is a new series, forever.
- The values **churn** — pod names, container IDs, and build IDs create new series on every restart, and old series linger until they age out.
- You only need the detail **after** an incident, for one specific request — that is a trace lookup, not a metric.
- You are tempted to add a label "just in case." In metrics, "just in case" is how bills explode. Add the label when a real question needs it, and check the series count after.

**Honest trade-off:** dropping a label loses the ability to slice by it in metrics. That hurts for about a day — until you remember the same answer is one log query or one trace away, with no bill attached.

---

## 6. Hands-on: measure it, find it, fix it (30 minutes)

You need a running Prometheus for this part (any local install, or the one from your own stack). Everything below is read-only until the fix step.

### Step 1 — How many series do you have right now?

In the Prometheus web UI, go to **Graph** and run:

```promql
# Total active series in the head block
prometheus_tsdb_head_series
```

Or ask the API directly — this is the cheapest way, and it works even when the UI is slow:

```bash
curl -s 'http://localhost:9090/api/v1/status/tsdb?limit=10' | jq '.data.headStats.numSeries'
```

Expected output: a single number, like `128430`. Write it down. That number is the one your bill and your memory usage are based on.

### Step 2 — Find the worst offenders

Still in the Graph UI, run this query. It ranks every metric name by how many series it owns:

```promql
topk(10, count by (__name__) ({__name__=~".+"}))
```

Expected output: a table like this (yours will differ):

```
http_requests_total          412,000
http_request_duration_seconds_bucket   380,000
go_gc_duration_seconds       1,200
...
```

If one metric owns most of the total, you have found your suspect. Note: on a very large server this query is heavy — run it off-peak, or scope it to one job, e.g. `{job="api"}`.

### Step 3 — Find the label doing the multiplying

Pick the suspect metric and count the distinct values of each of its labels, one at a time:

```promql
# How many values does the 'path' label have on this metric?
count(count by (path) (http_requests_total))

# How many values does the 'user_id' label have?
count(count by (user_id) (http_requests_total))
```

Expected output: a single number per query. The label that returns thousands (or millions) is your bill. A healthy label returns a handful.

### Step 4 — Fix it at the scrape, not in the query

Query-side tricks (like `sum by (...)`) make dashboards faster, but they do **not** shrink the database — the series are already stored. Fix it where the series are created: in the scrape config, with `metric_relabel_configs`.

Drop a bad label, keep everything else:

```yaml
scrape_configs:
  - job_name: api
    static_configs:
      - targets: ['api:9090']
    metric_relabel_configs:
      # Collapse the unbounded label away; the rest of the metric survives.
      - regex: 'user_id|request_id'
        action: labeldrop
```

Drop a whole metric that is heavy and never queried (here, one example — check first that nobody uses it):

```yaml
    metric_relabel_configs:
      - source_labels: [__name__]
        regex: 'debug_internal_queue_depth'
        action: drop
```

Guard the door so the next bad deploy fails loudly instead of flooding the database:

```yaml
    sample_limit: 50000   # fail the scrape if one target sends more than this
    label_limit: 30       # fail the scrape if a metric has more than 30 labels
```

Apply the config, restart or reload Prometheus, and re-run Step 1. The series count should fall within a few minutes. The old series fade away as they age out of the head block — check again after an hour.

### Step 5 — Fix it in the code, too

The relabel rule is a safety net. The real fix is to stop emitting the bad label. The pattern is the same in every language: label by the **template**, never by the **value**.

Bad — the raw path is a new label value for every user:

```python
from prometheus_client import Counter

REQUESTS = Counter("http_requests_total", "Total requests",
                   ["method", "status", "path"])

# /users/84721, /users/90210, /users/113 ... one series per user!
REQUESTS.labels(method="GET", status="200", path=request.path).inc()
```

Good — the route template has a handful of values, forever:

```python
from prometheus_client import Counter

REQUESTS = Counter("http_requests_total", "Total requests",
                   ["method", "status", "route"])

# The route template: /users/:id — one series, for all users.
REQUESTS.labels(method="GET", status="200", route="/users/:id").inc()
```

If you need the individual user later, that detail is in the access log or the trace — look it up there, with the request ID, instead of paying for it in every metric.

### Step 6 — Make it a habit: a cardinality budget

Add two cheap alerts to your own Prometheus so this never surprises you again:

```promql
# Alert when the total series count jumps 20% in an hour
(
  prometheus_tsdb_head_series
  / prometheus_tsdb_head_series offset 1h
) > 1.2
```

And in CI, run `promtool check metrics` against your exposition output before a release — it catches malformed metrics before they reach production.

---

## 7. Key terms from today

- **Cardinality** — the number of distinct values a label can take (label cardinality), or the number of complete label combinations a metric has (series cardinality).
- **Time series** — one metric name plus one exact set of label values. Every unique combination is a separate series.
- **Cardinality explosion** — when an unbounded label multiplies one metric into hundreds of thousands or millions of series.
- **Active series** — the series currently held in memory (the head block). This is the number vendors bill on and the number that decides your memory usage.
- **Series churn** — old series dying and new ones being born, e.g. every time a pod restarts with a new name. High churn means the series count never settles down.
- **Unbounded label** — a label whose values keep growing with no limit: user IDs, request IDs, raw URLs. Never use these in metrics.
- **Relabeling** — rewriting, keeping, or dropping labels at scrape time, before the series is stored. The cheapest place to fix cardinality.

---

## 8. Common mistakes

1. **Putting user IDs, emails, or request IDs in metric labels.** This is the number-one cardinality mistake. It feels useful — "I want to see errors per user" — but it creates a new series for every user and every request. Per-user detail belongs in logs and traces.
2. **Labelling by the raw URL path instead of the route template.** `/users/84721/orders` and `/users/90210/orders` look like two different endpoints to Prometheus. Label by `/users/:id/orders` and you get one series for the whole route.
3. **Trying to fix cardinality with queries.** `sum by (method, status)` makes a dashboard fast, but the millions of series are still stored, still use memory, and still cost money. Fix it at the scrape config (or in the code) — that is the only place series stop being created.

---

## 9. Recap — the 5 things to remember

1. Cardinality = how many different values a label can take; series count is the **product** of all labels' values, so one bad label multiplies everything.
2. Low-cardinality labels (method, status class, region) give you slicing power cheaply. Unbounded labels (user ID, request ID, raw URL) turn one metric into millions of series.
3. Each active series costs memory (~1–3 KiB in Prometheus) and money — managed services bill per series, so cardinality *is* your bill.
4. Measure it with `prometheus_tsdb_head_series`, `topk(10, count by (__name__) ({__name__=~".+"}))`, and `count(count by (label) (metric))` — then fix the worst metric first.
5. Fix at the source: drop or rewrite the label in `metric_relabel_configs`, label by route template in code, and guard with `sample_limit`. Per-request detail lives in logs and traces, not metrics.

**Tomorrow — Day 11:** Metrics deep dive: samples, labels, and time series — how a single number becomes a line on a graph.
