# Day 15 — PromQL Advanced: Aggregations, Joins, and Recording Rules

**In one line:** Day 14 taught you to ask one series a question; today you learn to *combine* series — add them up across a fleet, join two different metrics together, and pre-compute the answers you ask every day so they are instant.

---

## 1. Explain it like I'm five

Imagine you run a chain of 10 coffee shops.

**Aggregations — adding things up.** Each shop reports its own sales every hour. "How much did the whole chain sell today?" You do not read 10 numbers — you add them into one number. That is `sum()`. "Which shop sold the most?" That is `topk(1, ...)`. "What is the average sale per shop?" That is `avg()`. One question, many shops, one answer.

**Joins — combining two different lists.** You have the sales list (one number per shop) and the staff list (how many people worked in each shop). "How much did each shop sell *per worker*?" You cannot answer from one list alone — you must match the two lists by shop name and divide. That is a **join**: `sales / on(shop) group_left staff`.

**Recording rules — writing the answer on the board.** Every morning the boss asks for yesterday's total sales. Instead of adding up 10 numbers every time, you add them once, write the total on a whiteboard, and the boss just reads the board. That is a **recording rule**: Prometheus runs your query on a schedule and saves the result as a brand-new metric, so dashboards and alerts read it instantly.

Three tools. One idea: **stop looking at single series and start combining them into answers.**

---

## 2. The real definition

### Tool 1 — Aggregations: many series in, few series out

An aggregation operator takes an instant vector (many series, one value each) and collapses it into fewer series. It never looks across time — in a graph, it runs again at every step.

| Operator | What it does | Use it for |
|---|---|---|
| `sum(v)` | Adds the values | Total requests across all replicas |
| `avg(v)` | Arithmetic mean | Average CPU use across a fleet |
| `min(v)` / `max(v)` | Smallest / largest value | The hottest host, the emptiest disk |
| `count(v)` | How many series | How many targets are up |
| `count_values("label", v)` | How many series have each value | How many instances run each version |
| `stddev(v)` / `stdvar(v)` | How spread out the values are | Spotting one instance behaving differently |
| `quantile(φ, v)` | A quantile *across series* | Median memory use across pods |
| `topk(k, v)` / `bottomk(k, v)` | The k largest / smallest series, **kept as individual series** | The 3 busiest instances |
| `group(v)` | Collapses each group to the value 1 | Testing whether something exists (mostly in joins) |

Two clauses control **which labels survive**:

```promql
sum by (job) (rate(http_requests_total[5m]))
# Keep ONLY the job label. Everything else is dropped.
# Result: one series per job.

sum without (instance) (rate(http_requests_total[5m]))
# Drop ONLY the instance label. Everything else is kept.
# Result: one series per (job, method, route, status, ...) combination.
```

- **`by (labels)`** — you name exactly what to keep. Good for dashboards, where the label set must stay stable.
- **`without (labels)`** — you name only what to drop. Good for recording rules and alerts, because a label added next month (say `team`, which Alertmanager routes on) survives instead of being silently dropped.
- With no clause at all, everything collapses into **one series with no labels**.
- `topk` and `bottomk` are special: they return the original series unchanged, with all their labels. `by` / `without` only decides how the series are grouped before picking the top k.

### Tool 2 — Joins (vector matching): combine two different metrics

A binary operator (`/`, `*`, `-`, `==`, ...) between two vectors matches series that have **identical label sets**. When the two sides have different labels, you must say how to match them:

```promql
# Left side has labels {method, status}; right side has only {method}.
# Without help, nothing matches — the label sets differ.
method_status:http_errors:rate5m{status="500"} / ignoring(status) method:http_requests:rate5m
# ignoring(status) means: match on every label EXCEPT status.
# Result: {method="get"} 0.04 — 4% of GET requests returned 500.
```

- **`on(labels)`** — match on *only* the listed labels.
- **`ignoring(labels)`** — match on *all* labels except the listed ones.
- If several series on one side match a single series on the other side, you must say so explicitly, with a **group modifier**:
  - **`group_left`** — many series on the *left*, one on the *right* (many-to-one).
  - **`group_right`** — one on the *left*, many on the *right* (one-to-many).
  - You can list labels after the modifier, e.g. `group_left(version)`, to copy labels from the "one" side into the result.
- The official docs warn: many-to-one and one-to-many matching are advanced, and often plain `ignoring(...)` is all you need. Reach for `group_left` / `group_right` only when the two sides really have different cardinalities.

### Tool 3 — Recording rules: pre-compute the query, save the answer

A recording rule is a PromQL expression Prometheus evaluates on a schedule and stores as a **new time series**. Dashboards and alerts then query that series directly instead of re-running the expensive query.

The naming convention from the Prometheus docs is `level:metric:operations` — it says what was aggregated and how:

```yaml
# rules/promql-advanced.yml
groups:
  - name: http-requests
    interval: 30s
    rules:
      - record: job:http_requests:rate5m
        expr: sum by (job) (rate(http_requests_total[5m]))
      - record: method:http_requests:rate5m
        expr: sum by (method) (rate(http_requests_total[5m]))
      - record: method_status:http_errors:rate5m
        expr: sum by (method, status) (rate(http_requests_total{status=~"5.."}[5m]))
```

Read `job:http_requests:rate5m` as: "at the *job* level, the *http_requests* metric, the *rate over 5 minutes*." Anyone reading the name knows exactly what is inside — no need to open the rule file.

One more function that belongs in this chapter, because every latency dashboard needs it:

```promql
histogram_quantile(0.99, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
```

`histogram_quantile()` turns histogram buckets into a percentile ("99% of requests finished faster than this"). Two rules: aggregate with `sum by (le)` first, and **never drop the `le` label** — without it, there are no buckets left to read. (Day 12 covered histograms; this is where they pay off.)

---

## 3. A real example

It is 3 PM. Checkout is slow, and the team needs three numbers fast:

**1. The p99 latency — is it slow for everyone, or just the tail?**

```promql
histogram_quantile(0.99,
  sum by (le) (rate(http_request_duration_seconds_bucket{job="checkout"}[5m])))
```

Result: `2.4` — 99% of checkout requests finish in under 2.4 seconds. But the *average* latency is only 0.3 seconds. The average hides the problem; the p99 shows it. One percent of customers wait over 2 seconds, and those are the ones abandoning their carts.

**2. Which instances are the slowest?**

```promql
topk(3, sum by (instance) (rate(http_request_duration_seconds_sum{job="checkout"}[5m]))
          / sum by (instance) (rate(http_request_duration_seconds_count{job="checkout"}[5m])))
```

Result: three instances, and one of them is 8× slower than the others. Same code, same traffic — one bad machine. (Averaging across all instances would have hidden it completely.)

**3. Are those slow instances also starved of CPU?**

```promql
sum by (pod, container) (rate(container_cpu_usage_seconds_total[5m]))
  / on (pod) group_left
sum by (pod) (kube_pod_container_resource_limits{resource="cpu"})
```

The left side has one series per container; the right side has one per pod — many-to-one, so `group_left` is required. Result: the slow instance is running at 98% of its CPU limit. Root cause: the container is CPU-throttled. The fix is a bigger limit, not a code change — found in three queries, no guessing.

---

## 4. What problem does it solve?

Day 14 gave you questions about *one* series at a time. Real incidents are never about one series:

- **Fleet questions need aggregation.** "How many requests is the whole service handling?" is a sum across replicas. "Is any instance sick?" is a `max` or a `topk`, because an `avg` hides the sick one.
- **Ratios need joins.** An error rate is errors divided by total requests — two different series. CPU use *against its limit* is usage divided by a limit from a different exporter. Without joins, you can only look at the two numbers side by side and guess.
- **Slow, repeated queries need recording rules.** A dashboard with 20 panels that each run `sum by (job) (rate(...))` over millions of series makes every page load slow and hammers Prometheus. A recording rule runs the query once, every 30 seconds, and all 20 panels read the cheap result. The same rule also makes alerts faster and lets you write *alerts on the aggregated value* instead of re-aggregating inside every alert.
- **Consistency.** When the error-rate formula lives in one recording rule, every dashboard, alert, and teammate uses the same number. When it is copy-pasted into 12 places, the 13th copy will have a typo.

---

## 5. When to use it — and when NOT to

**Use aggregations when:**
- You need a fleet-level number: total traffic, total errors, how many replicas are up.
- You need the extremes: `max` for the hottest host, `topk` for the busiest routes.
- You are building a dashboard panel or an alert. Almost every panel is an aggregation.

**Use joins when:**
- You need a ratio across two metrics: errors / total, used / limit, this week / last week.
- You need a label that lives on a different metric — e.g. joining `kube_pod_info` to get the `owner` of a pod. (`group_left(owner_name)` copies that label into the result.)

**Use recording rules when:**
- A query is slow, or the same query is used by many dashboards and alerts.
- You want a stable, named number the whole team can rely on (`job:http_requests:rate5m`).

**Do NOT:**
- **Average a ratio.** `avg()` of per-instance error rates is wrong — a tiny instance with 100% errors counts as much as a huge one with 0%. Sum the numerators, sum the denominators, *then* divide. (This is the single most common PromQL math error.)
- **Aggregate away a label you need later.** `sum by (job)` drops `team`, and an alert built on it can no longer route to the right team in Alertmanager. Prefer `without (instance, pod)` — drop only what you must.
- **Reach for `group_left` first.** Try `ignoring(...)` or `on(...)` first. `group_left` / `group_right` are for genuinely different cardinalities, and a wrong one silently returns nothing.
- **Record everything.** Every recording rule is a new stored series, evaluated forever. A rule nobody queries is pure cost — storage, CPU, and a stale name someone will trust by mistake. Record the queries that are slow or shared, not the ones that are merely possible.
- **Take a `rate()` of a recorded rate.** A recording rule that stores `rate(...)` output is already a rate. Running `rate()` on it again is meaningless. If you need a rate of a recorded counter, record the counter sum instead.

---

## 6. Hands-on: aggregations, a join, and your first recording rule (30 minutes)

You need any running Prometheus — your own, or the one from Day 13. Use the Graph tab at `http://localhost:9090`. `prometheus_http_requests_total` is a counter every Prometheus server exposes about itself, so Steps 1–2 work with no other targets.

### Step 1 — Aggregate: total, average, and the hidden outlier

```promql
# Total requests per second, all jobs combined
sum(rate(prometheus_http_requests_total[5m]))

# Same, but one series per job
sum by (job) (rate(prometheus_http_requests_total[5m]))

# Average vs maximum: run both and compare
avg(rate(prometheus_http_requests_total[5m]))
max(rate(prometheus_http_requests_total[5m]))
```

If `avg` and `max` are close, the load is even. If `max` is far above `avg`, one target is doing all the work — and `avg` alone would never have told you.

### Step 2 — topk: who is busiest?

```promql
topk(3, sum by (instance) (rate(prometheus_http_requests_total[5m])))
```

Unlike `sum`, `topk` keeps the original series and their labels, so you can see *which* instance is on top — not just the number.

### Step 3 — p99 latency from a histogram (if you have one)

If any of your services exposes a histogram (Day 12), for example `http_request_duration_seconds_bucket`:

```promql
histogram_quantile(0.99,
  sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
```

Try it with `0.5` too — that is the median. If the p99 is 10× the median, the tail is where your users are hurting.

### Step 4 — Write a recording rule and load it

Create a `rules/` folder next to your `prometheus.yml` and save this file as `rules/promql-advanced.yml`:

```yaml
groups:
  - name: http-requests
    interval: 30s
    rules:
      - record: job:http_requests:rate5m
        expr: sum by (job) (rate(http_requests_total[5m]))
```

Check the file before Prometheus ever sees it — `promtool` ships with every Prometheus release:

```bash
promtool check rules rules/promql-advanced.yml
```

Expected output: `SUCCESS: 1 rules found` (plus the group name). Fix any error it reports — a bad rule that loads is worse than one that fails loudly here.

Now tell Prometheus where the file lives. Add this to `prometheus.yml`:

```yaml
rule_files:
  - "rules/*.yml"
```

Then reload the config without restarting (this needs Prometheus started with `--web.enable-lifecycle`):

```bash
curl -X POST http://localhost:9090/-/reload
```

Or restart Prometheus, or send it a `SIGHUP` (`kill -HUP <pid>`) — all three reload the rules.

Verify it worked: open `http://localhost:9090/rules` and find the `http-requests` group, then query the new series in the Graph tab:

```promql
job:http_requests:rate5m
```

It behaves like any other metric now — graph it, alert on it, put it in a dashboard. That is the whole point.

### Step 5 — Join: the error share, using your new rule

If your app exposes `http_requests_total` with `method` and `status` labels (as in Day 14), add two more rules to the same file, reload, and then join them:

```yaml
      - record: method:http_requests:rate5m
        expr: sum by (method) (rate(http_requests_total[5m]))
      - record: method_status:http_errors:rate5m
        expr: sum by (method, status) (rate(http_requests_total{status=~"5.."}[5m]))
```

```promql
method_status:http_errors:rate5m{status="500"} / ignoring(status) method:http_requests:rate5m
```

Without `ignoring(status)` there would be no match at all: the left side has a `status` label and the right side does not. The result is one value per method — the share of that method's requests returning 500.

### Step 6 — Compare with last week, using offset

```promql
sum(rate(http_requests_total[5m]))
/
sum(rate(http_requests_total[5m] offset 1w))
```

A result of `1.2` means traffic is 20% higher than the same moment last week; `0.8` means 20% lower. This is a join of a metric with *itself, one week ago* — and it is how you tell a real incident ("traffic doubled") from a normal Monday-morning ramp.

### What to look for

- A query that returns **nothing** after adding `/ on(...)` or `/ ignoring(...)` usually means the label sets still do not match. Run each side alone first, look at its labels, and fix the match list.
- A recording rule that never appears in the Graph tab: check `http://localhost:9090/rules` — a failed rule shows its error there. The most common cause is a typo in the expression (which is exactly why Step 4 runs `promtool check rules` first).
- A dashboard that got *slower* after adding recording rules: the rule's `interval` may be shorter than the query needs (a `[5m]` window evaluated every 5 seconds is wasted work — 30s or 1m is plenty), or you recorded series nobody queries.

---

## 7. Key terms from today

- **Aggregation operator** — collapses many series into fewer: `sum`, `avg`, `min`, `max`, `count`, `count_values`, `stddev`, `stdvar`, `quantile`, `topk`, `bottomk`, `group`.
- **`by (labels)`** — keep only the listed labels when aggregating; everything else is dropped.
- **`without (labels)`** — drop only the listed labels; everything else is kept. Safer in recording rules and alerts, because labels added later survive.
- **Vector matching** — how two vectors are paired up in a binary operation: identical label sets by default.
- **`on(labels)` / `ignoring(labels)`** — match on only the listed labels, or on all labels except the listed ones.
- **`group_left` / `group_right`** — allow many-to-one / one-to-many matches. Labels listed after the modifier are copied from the "one" side into the result.
- **`bool` modifier** — `== bool`, `> bool`, etc.: return `0` or `1` instead of filtering series out. Handy for "is this above the limit?" checks.
- **Recording rule** — a PromQL expression evaluated on a schedule, stored as a new series. Named `level:metric:operations`, e.g. `job:http_requests:rate5m`.
- **Rule group** — a set of rules in one file, with a shared evaluation `interval` (default: the global evaluation interval, usually 1 minute).
- **`histogram_quantile(φ, b)`** — reads a percentile from histogram buckets. Always aggregate with `sum by (le)` first and never drop the `le` label.
- **`label_replace(v, "dst", "$1", "src", "regex")`** — a bonus function: copies a label's value (or part of it, via regex) into a new label. Useful when two metrics spell the same thing differently and a join needs them to match.
- **`promtool check rules`** — validates a rule file before loading it. Run it every time you edit rules.

---

## 8. Common mistakes

1. **Averaging ratios instead of summing first.** `avg()` of per-instance error rates gives the small, broken instance the same weight as the big, healthy one. Sum the errors, sum the totals, then divide — exactly like the Day 14 error-rate query does.
2. **A join that silently returns nothing.** Two series with different label sets never match by default — no error, just an empty graph. When a `/` or `*` returns nothing, run each side alone, compare the labels, and add `on(...)` or `ignoring(...)`.
3. **Aggregating away the label your alert route needs.** `sum by (job)` looks tidy, but if Alertmanager routes on `team`, the alert has no `team` label anymore and lands in the wrong place (or nowhere). Prefer `without`, and keep the labels your routing depends on.
4. **Recording rules for everything, or rating a recorded rate.** A rule nobody queries is storage and CPU spent for nothing; and `rate()` on a series that is already a rate is meaningless. Record what is slow or shared — and record counters, not rates, if you want to re-aggregate later.

---

## 9. Recap — the 5 things to remember

1. **Aggregations collapse series:** `sum`, `avg`, `max`, `count`, `topk` — with `by` to keep only named labels, or `without` to drop only named labels.
2. **`avg` hides outliers; `max` and `topk` find them.** When one instance is sick, the average will lie to you.
3. **Joins match on label sets:** use `on(...)` or `ignoring(...)` when the two sides differ, and `group_left` / `group_right` only when one side genuinely has more series than the other.
4. **Recording rules pre-compute the answers you ask every day** — named `level:metric:operations`, checked with `promtool check rules`, loaded via `rule_files:` in `prometheus.yml`.
5. **Rate first, then aggregate; sum first, then divide.** `sum(rate(x[5m]))`, and error rate = `sum(errors) / sum(total)` — never the average of ratios.

**Tomorrow — Day 16:** Exporters: node_exporter and the exporter pattern — how Prometheus gets numbers out of machines that were never built to be scraped.
