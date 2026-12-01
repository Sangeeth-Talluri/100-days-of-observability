# Day 12 — Metric Types: Counter, Gauge, Histogram, Summary

**In one line:** Prometheus has only four kinds of numbers — a counter that only goes up, a gauge that moves either way, a histogram that sorts values into buckets, and a summary that pre-computes percentiles — and picking the right one decides which questions you can ever answer about your service.

---

## 1. Explain it like I'm five

Imagine you run a lemonade stand, and you want to keep track of four different things:

- **Counter — tally marks on a sheet of paper.** Every time you sell a cup, you add one tally mark. The total only ever goes up: 1, 2, 3… 147. You never erase marks. If you want to know "how fast am I selling right now," you count how many new marks appeared in the last five minutes. That is a **counter**.

- **Gauge — a thermometer on the wall.** The temperature goes up and down during the day: 22°, 25°, 19°. Nobody asks "how many degrees in total" — the current reading *is* the answer. That is a **gauge**: a value that can move either way, and you read it as it is right now.

- **Histogram — sorting marbles into jars by size.** You drop every marble you find into a jar labelled "smaller than 1 cm", "smaller than 5 cm", "smaller than 10 cm", or "any size". Each jar holds a count. From the jars you can work out: "half the marbles were under 5 cm, and almost all were under 10 cm." That is a **histogram**: it does not remember each marble, but it remembers the *shape* of all of them.

- **Summary — the teacher who already did the math.** Instead of handing you the jars, the teacher says: "the middle marble was 4 cm, 95 out of 100 marbles were under 9 cm." The answers are ready, but you cannot ask a new question — if you later want the 99th marble, the teacher never measured it. That is a **summary**: percentiles computed in advance, inside your app.

Four tools, four jobs. Most beginner mistakes in metrics are just using the wrong one.

---

## 2. The real definition

Prometheus defines exactly four metric types. The type is declared in the `# TYPE` line of the exposition format, and it decides which PromQL functions make sense later. (Day 11 covered samples, labels, and time series — the types below are *what kind* of number each series holds.)

### Counter — a number that only goes up

- It starts at `0` and can only increase. The one exception: it resets to `0` when the process restarts.
- Name it with a `_total` suffix by convention: `http_requests_total`, `orders_completed_total`.
- You almost never graph a counter directly. You graph its **rate of change**: `rate(http_requests_total[5m])` = requests per second.
- **Use for:** things you count — requests, errors, bytes sent, tasks completed, cache misses.

### Gauge — a number that goes up or down

- It holds the *current* value of something, read as it is: temperature, memory used, queue depth, requests in flight, a feature flag (0 or 1).
- You graph a gauge directly — no `rate()` needed.
- **Use for:** things you measure *right now* — CPU percent, disk free, active connections, items in a queue.

### Histogram — values sorted into buckets

- Every observation is dropped into a bucket, and each bucket is a counter. Buckets are **cumulative**: the `le="0.1"` bucket counts *all* observations ≤ 0.1 seconds, including the ones in smaller buckets. The last bucket is always `le="+Inf"` — it catches everything.
- One histogram actually exposes three groups of series: `_bucket{le="..."}` (one series per bucket), `_sum` (total of all observed values), and `_count` (number of observations).
- Prometheus computes percentiles **at query time** from the buckets, with `histogram_quantile()`. Because the raw buckets are stored, you can ask for *any* percentile later — p50, p95, p99 — and you can add buckets across instances before computing. That is the histogram's superpower.
- The price: the buckets are fixed when you write the code. If your buckets are too wide, the percentile is a rough guess. Choose buckets around the values you care about.
- **Use for:** distributions — request latency, response size, job duration. Anything where "how slow is the slowest 5%?" matters.

### Summary — percentiles computed in the client

- The client library (inside your app) watches the values, computes the percentiles itself (usually p50, p90, p99), and exposes them as ready-made series: `metric{quantile="0.95"} 0.087`.
- It also exposes `_sum` and `_count`, like a histogram.
- The catch: percentiles **cannot be combined across instances**. The average of the p99 of ten servers is *not* the p99 of the service — it is a wrong number that looks right. And you cannot ask for a percentile you did not configure in advance.
- **Use for:** when you need an exact percentile from a *single* instance and will never aggregate — rare in practice. For anything with more than one instance, use a histogram.

### The comparison, in one table

| Type | Moves | Exposes | Quantiles | Aggregates across instances? | Best for |
|---|---|---|---|---|---|
| **Counter** | Up only (resets to 0 on restart) | One series, `_total` | No | Yes, with `sum()` + `rate()` | Requests, errors, bytes, tasks done |
| **Gauge** | Up or down | One series, read as-is | No | Yes, with `sum()` / `avg()` | CPU, memory, queue depth, in-flight requests |
| **Histogram** | Buckets (counters) | `_bucket`, `_sum`, `_count` | At query time, any percentile | Yes — this is the point | Latency, sizes, durations |
| **Summary** | Client-computed | `{quantile="..."}`, `_sum`, `_count` | Pre-computed in the app | **No** | Single-instance exact percentiles |

---

## 3. A real example

Your checkout service exposes all four types at once on its `/metrics` page:

```
# HELP http_requests_total Total HTTP requests to checkout
# TYPE http_requests_total counter
http_requests_total{method="POST", status="200"} 8412
http_requests_total{method="POST", status="500"} 41

# HELP checkout_in_flight Checkouts being processed right now
# TYPE checkout_in_flight gauge
checkout_in_flight 7

# HELP checkout_duration_seconds Time to complete a checkout
# TYPE checkout_duration_seconds histogram
checkout_duration_seconds_bucket{le="0.05"} 120
checkout_duration_seconds_bucket{le="0.1"} 950
checkout_duration_seconds_bucket{le="0.25"} 7100
checkout_duration_seconds_bucket{le="0.5"} 8300
checkout_duration_seconds_bucket{le="1"} 8400
checkout_duration_seconds_bucket{le="+Inf"} 8453
checkout_duration_seconds_sum 612.4
checkout_duration_seconds_count 8453

# HELP payment_latency_seconds Time to call the payment provider (single instance)
# TYPE payment_latency_seconds summary
payment_latency_seconds{quantile="0.5"} 0.042
payment_latency_seconds{quantile="0.9"} 0.091
payment_latency_seconds{quantile="0.99"} 0.21
payment_latency_seconds_sum 388.1
payment_latency_seconds_count 8453
```

Read the histogram like this: 8,453 checkouts happened. 120 finished in under 0.05s. 950 finished in under 0.1s (that *includes* the 120). 8,400 finished in under 1 second, and 53 took longer than 1 second (8,453 − 8,400). The average checkout took 612.4 / 8,453 ≈ 0.072 seconds. And because the buckets are cumulative, you can compute the p95 from them later — no need to have decided in advance.

Now the incident: "Checkout feels slow." You query the p95 from the histogram and see it jumped from 0.15s to 0.9s at 2 PM. You query the gauge and see `checkout_in_flight` jumped from 5 to 80 at the same time — checkouts are piling up. You query the counter's rate and see errors are flat. So it is not failures — it is slowness, and the queue is growing. Three metric types, one clear picture, in under a minute.

---

## 4. What problem does it solve?

**Each type answers a different kind of question, and the wrong type makes the question unanswerable.**

- **"How fast is this happening?"** needs a counter + `rate()`. A gauge cannot tell you a rate, and a raw counter value tells you nothing on a graph.
- **"What is the value right now?"** needs a gauge. A counter cannot go down, so it can never say "the queue is empty now."
- **"How slow is the slowest 5%?"** needs a histogram. A gauge only knows the current value; a counter only knows totals. Neither remembers a distribution.
- **"What is the exact p99 on this one machine?"** is the one question a summary answers — but if you later add a second machine, the summary's answer becomes misleading, and a histogram would have stayed correct.

Pick the type by the question, not by habit. The type is a one-line decision in your code; changing it later means losing history and re-instrumenting.

---

## 5. When to use it — and when NOT to

**Counter — use when:**

- You are counting events that happen: requests, errors, messages processed, bytes written.
- You want a rate (`rate()`) or a total over a window (`increase()`).

**Counter — do NOT use when:**

- The value can go down. Queue depth, memory, temperature, "items in progress" are gauges. A counter that goes down breaks `rate()` — Prometheus treats a drop as a restart and your graphs lie.
- You need the current value itself. `http_requests_total = 15234` is meaningless alone; the rate is the signal.

**Gauge — use when:**

- The value is a snapshot: CPU %, memory bytes, active connections, queue length, time of the last successful run (a common pattern: `set_to_current_time()`).
- You want to alert on a threshold: "queue depth above 1000 for 5 minutes."

**Gauge — do NOT use when:**

- You need a rate or a total. A gauge has no memory of how it got here — "CPU was 80%" says nothing about how many requests that was.

**Histogram — use when:**

- You measure latency, duration, or size, and you care about the slow tail (p95, p99), not just the average.
- You run more than one instance and need one percentile for the whole service.
- You might want a *different* percentile later — histograms keep the raw buckets, so any percentile is available.

**Histogram — do NOT use when:**

- The value has no distribution worth measuring — a simple count or a current value is cheaper. Do not histogram a boolean.
- You cannot choose sensible buckets. Buckets must bracket the values you care about — including a bucket at your SLO threshold, so the percentile is accurate exactly where it matters.

**Summary — use when:**

- You need an exact percentile from one instance and you will never aggregate or ask for a new percentile. This is rare.
- A client library you use already exposes one (some older libraries default to summaries).

**Summary — do NOT use when:**

- You have more than one instance of the service — the default case. Averaging percentiles across instances is wrong, and it fails silently: the number looks fine and means nothing.
- You are writing new instrumentation. The Prometheus docs themselves say: prefer histograms.

**Honest rule:** if in doubt, pick counter for counts, gauge for snapshots, histogram for latency. Summary is the exception, not the default.

---

## 6. Hands-on: all four types in one small service (30 minutes)

You will build one Python service that exposes all four types, scrape it with Prometheus, and query each type the right way.

### Step 1 — Install the client library

```bash
pip install prometheus-client
```

### Step 2 — Write the service

Save this as `four_types.py`. It simulates a checkout service: a background thread pretends customers are checking out, and the metrics page shows all four types.

```python
# four_types.py — one service, all four Prometheus metric types.
# Run: python3 four_types.py
import random
import threading
import time
from prometheus_client import Counter, Gauge, Histogram, Summary, start_http_server

# COUNTER: only goes up. One series per label combination.
REQUESTS = Counter(
    "checkout_requests_total",
    "Total checkout requests",
    ["method", "status"],
)

# GAUGE: goes up and down. Current checkouts in progress.
IN_FLIGHT = Gauge("checkout_in_flight", "Checkouts being processed right now")

# HISTOGRAM: buckets, chosen around real checkout times (0.05s to 1s).
# Buckets are upper bounds in seconds; +Inf is added automatically.
DURATION = Histogram(
    "checkout_duration_seconds",
    "Time to complete a checkout",
    buckets=[0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0],
)

# SUMMARY: percentiles computed inside the app (p50, p90, p99 by default).
PAYMENT_LATENCY = Summary(
    "payment_latency_seconds",
    "Time to call the payment provider",
)

def simulate_traffic():
    while True:
        IN_FLIGHT.inc()                       # a checkout starts
        duration = random.choice([0.04, 0.07, 0.09, 0.12, 0.2, 0.35, 0.9])
        latency = duration * random.uniform(0.3, 0.7)
        time.sleep(duration / 10)             # keep the demo fast
        DURATION.observe(duration)           # record into histogram buckets
        PAYMENT_LATENCY.observe(latency)      # record into the summary
        status = "500" if random.random() < 0.01 else "200"
        REQUESTS.labels(method="POST", status=status).inc()
        IN_FLIGHT.dec()                       # the checkout finished
        time.sleep(random.uniform(0.05, 0.3))

if __name__ == "__main__":
    start_http_server(8000)                   # serves /metrics on :8000
    threading.Thread(target=simulate_traffic, daemon=True).start()
    print("Metrics at http://127.0.0.1:8000/metrics — press Ctrl+C to stop")
    while True:
        time.sleep(3600)
```

Run it:

```bash
python3 four_types.py
```

### Step 3 — Read the exposition format

```bash
curl -s http://127.0.0.1:8000/metrics | grep -v "^#"
```

Expected output (numbers will differ — yours are live):

```
checkout_requests_total{method="POST",status="200"} 412.0
checkout_requests_total{method="POST",status="500"} 3.0
checkout_in_flight 2.0
checkout_duration_seconds_bucket{le="0.05"} 61.0
checkout_duration_seconds_bucket{le="0.1"} 201.0
checkout_duration_seconds_bucket{le="0.25"} 355.0
checkout_duration_seconds_bucket{le="0.5"} 402.0
checkout_duration_seconds_bucket{le="1.0"} 415.0
checkout_duration_seconds_bucket{le="2.5"} 415.0
checkout_duration_seconds_bucket{le="5.0"} 415.0
checkout_duration_seconds_bucket{le="+Inf"} 415.0
checkout_duration_seconds_sum 58.13
checkout_duration_seconds_count 415.0
payment_latency_seconds{quantile="0.5"} 0.049
payment_latency_seconds{quantile="0.9"} 0.126
payment_latency_seconds{quantile="0.99"} 0.315
payment_latency_seconds_sum 27.4
payment_latency_seconds_count 415.0
```

Notice: the buckets are **cumulative** — `le="0.25"` (355) already includes the 201 in `le="0.1"`. And the summary gives you ready-made percentiles, but only the three it was configured with.

### Step 4 — Scrape it with Prometheus

Reuse the setup from Day 11. Save this as `prometheus.yml`:

```yaml
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: "checkout"
    static_configs:
      - targets: ["host.docker.internal:8000"]
```

```bash
docker run --rm -p 9090:9090 \
  -v "$PWD/prometheus.yml:/etc/prometheus/prometheus.yml" \
  prom/prometheus
```

Open http://localhost:9090 and check **Status → Targets**: the `checkout` job should be UP.

### Step 5 — Query each type the right way

**Counter — requests per second (never graph the raw counter):**

```
rate(checkout_requests_total[5m])
```

**Counter — how many requests in the last hour:**

```
increase(checkout_requests_total[1h])
```

**Counter — error rate as a percentage:**

```
sum(rate(checkout_requests_total{status="500"}[5m]))
/
sum(rate(checkout_requests_total[5m]))
```

**Gauge — read it directly, no function needed:**

```
checkout_in_flight
```

**Histogram — p95 latency across all instances:**

```
histogram_quantile(0.95,
  sum by (le) (rate(checkout_duration_seconds_bucket[5m]))
)
```

**Histogram — average latency, from `_sum` / `_count`:**

```
sum(rate(checkout_duration_seconds_sum[5m]))
/
sum(rate(checkout_duration_seconds_count[5m]))
```

**Histogram — what fraction of checkouts were slower than 0.5s:**

```
sum(rate(checkout_duration_seconds_bucket{le="0.5"}[5m]))
/
sum(rate(checkout_duration_seconds_count[5m]))
```

Wait — that gives the fraction *under* 0.5s, because buckets are cumulative. The fraction *over* 0.5s is `1 -` that number. Keep this in mind every time you read a bucket.

**Summary — read the pre-computed percentile directly, like a gauge:**

```
payment_latency_seconds{quantile="0.99"}
```

### What to look for

- **The counter only goes up** — until you restart the service, when it drops to 0. `rate()` handles the reset for you; a plain graph of the counter would show a cliff.
- **The gauge moves both ways** — watch `checkout_in_flight` bounce between 0 and a few. If it climbs and never comes down, checkouts are stuck.
- **The histogram's p95 is an estimate.** `histogram_quantile()` interpolates linearly inside a bucket, so its answer lands somewhere between the bucket's edges. Narrow buckets near your SLO make it accurate where it matters.
- **The summary's p99 is exact for this one process — and useless for the fleet.** If you ran a second copy of this service, you could not combine the two p99s. The histogram's buckets combine cleanly; that is why histograms win.
- **Every bucket is a time series.** Seven buckets = seven series, plus `_sum` and `_count`. Buckets cost cardinality (Day 10) — so do not use 50 buckets when 7 will do.

---

## 7. Key terms from today

- **Counter** — a metric that only increases (resets to 0 on restart). Names end in `_total`. Query it with `rate()` or `increase()`, never raw.
- **Gauge** — a metric that can go up or down. It holds the current value: temperature, queue depth, in-flight requests. Query it directly.
- **Histogram** — observations sorted into cumulative buckets (`_bucket{le="..."}`), plus `_sum` and `_count`. Percentiles are computed at query time with `histogram_quantile()`. Aggregates across instances.
- **Bucket (`le`)** — one histogram bucket; `le` = "less than or equal to", the bucket's upper bound. Buckets are cumulative: each includes all smaller buckets. `le="+Inf"` catches everything.
- **Summary** — percentiles computed inside the app and exposed as `{quantile="0.95"}` series, plus `_sum` and `_count`. Exact per instance, but **not aggregatable** across instances.
- **Quantile / percentile** — the value below which a given share of observations falls. p95 (quantile 0.95) = 95% of observations were at or below this value.
- **`histogram_quantile()`** — the PromQL function that estimates a quantile from histogram buckets.
- **`rate()`** — per-second rate of change of a counter over a time window. Handles counter resets.
- **`increase()`** — total growth of a counter over a time window.
- **Native histograms** — a newer Prometheus feature where the server picks bucket boundaries automatically instead of you fixing them in code. Useful, but classic (fixed-bucket) histograms are still the default you will meet everywhere — learn these first.

---

## 8. Common mistakes

1. **Graphing a raw counter instead of `rate()`.** A counter that reads `15,234` on a graph is a line that only climbs — it tells you nothing about *right now*. Always wrap counters in `rate()` or `increase()`. (Day 11 said it too, because it is the single most common beginner graph.)
2. **Using a counter for something that can go down.** Queue depth, free disk, active users — if the value can fall, a counter is wrong, and `rate()` will silently misread the drop as a restart. Use a gauge.
3. **Averaging percentiles across instances.** The p99 of server A and the p99 of server B do not average into the service's p99 — and a summary gives you no way to do it right. If you need one percentile for the whole service, instrument a histogram and compute it with `histogram_quantile()`.

---

## 9. Recap — the 5 things to remember

1. **Counter** only goes up — count events with it, and always query it through `rate()` or `increase()`, never raw.
2. **Gauge** moves either way — use it for the value *right now* (CPU, queue depth, in-flight requests), and read it directly.
3. **Histogram** sorts observations into cumulative buckets — it is the right tool for latency and distributions, because any percentile can be computed later, across all instances, with `histogram_quantile()`.
4. **Summary** pre-computes percentiles inside your app — exact for one instance, but you cannot combine instances or ask for a new percentile later. Prefer histograms for new code.
5. **Pick the type by the question:** "how fast?" → counter; "how much right now?" → gauge; "how slow is the slowest 5%?" → histogram.

**Tomorrow — Day 13:** Prometheus: architecture and the pull model — how the server scrapes, stores, and serves the metrics you just created.
