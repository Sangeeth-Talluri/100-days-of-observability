# Day 11 — Metrics Deep Dive: Samples, Labels, and Time Series

**In one line:** A metric is a number with a name, a set of labels, and a timestamp — and a time series is that same number measured again and again over time.

---

## 1. Explain it like I'm five

Imagine a nurse checks a patient's temperature every hour and writes it in a chart:

```
9:00 AM  — 98.6°F
10:00 AM — 99.1°F
11:00 AM — 100.4°F
```

One reading is just a number. But the whole chart — the same measurement, taken again and again — tells a story: the fever is rising. The nurse can also write *who* the patient is, *which* ward they are in, and *which* thermometer was used. Those little notes let her compare one ward with another, or one patient with another.

A metric works the same way:

- **Sample** = one reading: a number + the time it was taken. ("At 10:00, the value was 99.1.")
- **Label** = a little note attached to the reading: `ward="ICU"`, `patient="Asha"`.
- **Time series** = the whole chart: the same metric, with the same labels, measured over and over.

One number is a fact. A time series is a story you can graph, compare, and alert on.

---

## 2. The real definition

In the Prometheus world (the model most of the industry copied), a metric has three parts:

**1. A sample** — the smallest unit of data. It is exactly two things:

- a **timestamp** (when the measurement was taken, in milliseconds)
- a **value** (one number, a 64-bit float — so `42`, `0.5`, and `3.14159` are all fine)

A sample says: *"At this exact time, the value was this."* Nothing more.

**2. A time series** — a stream of samples that all belong together. A series is identified by:

- a **metric name**, like `http_requests_total`
- a **set of labels**, like `{method="GET", status="200"}`

The name + the full label set = the identity of the series. Change one label value and you have a *different* series. `http_requests_total{status="200"}` and `http_requests_total{status="500"}` are two separate series, each with its own stream of samples.

**3. Labels** — `key="value"` pairs attached to a series. Labels are the whole superpower of metrics:

- They let you **slice** one metric many ways: by service, by endpoint, by status code, by region.
- They let you **aggregate**: add up all series with the same name, or group them by one label.
- They are also the danger: every new label value creates a new series. (Day 10 — cardinality — is exactly this problem.)

Think of it like a spreadsheet: the metric name is the table, each label is a column, and each row is a sample at one point in time.

---

## 3. A real example

Your shop's checkout service counts every HTTP request. It exposes its numbers like this:

```
# HELP http_requests_total Total number of HTTP requests
# TYPE http_requests_total counter
http_requests_total{method="GET", handler="/checkout", status="200"} 15234
http_requests_total{method="GET", handler="/checkout", status="500"} 17
http_requests_total{method="POST", handler="/checkout", status="200"} 8412
http_requests_total{method="POST", handler="/checkout", status="500"} 41
```

That is four time series (one per label combination), and each line is the *latest* sample of its series. Prometheus scrapes this page every 15 or 30 seconds and stores each sample with a timestamp. Over a day, each series grows into a line on a graph.

Now the incident: "Checkout errors are up." One question — `rate(http_requests_total{status="500"}[5m])` — shows errors per second, split by method and handler. You see in one glance that only `POST /checkout` is failing, not `GET`. That is a *label* doing its job: without labels, you would only know "errors are up" and nothing else.

---

## 4. What problem does it solve?

**Metrics answer "how much, how fast, how many" — over time, sliced any way you need.**

- **Numbers, not words.** A log line says "request failed." A metric says "41 failures in the last minute, and the rate tripled at 2 PM." Numbers can be graphed, compared, and alerted on. (Logs tell the story; metrics draw the chart. Day 4 covered the split.)
- **Cheap to store, fast to query.** A sample is ~1–2 bytes on disk in Prometheus. That is why you can keep millions of series and ask questions in milliseconds.
- **One metric, many questions.** You collect `http_requests_total` once. Then you can ask for total traffic, error rate, traffic per endpoint, traffic per region — all from the same data, just by grouping labels differently.
- **History for free.** Because every sample has a timestamp, you can ask "what changed at 2 PM?" or "is this worse than last Tuesday?" without having planned for that question in advance.

---

## 5. When to use metrics — and when NOT to

**Use metrics when:**

- The question is about a **number over time**: request rate, error rate, latency, CPU, queue depth, cache hits.
- You need **alerts**: "error rate above 5% for 5 minutes" is a metric query.
- You need **dashboards and trends**: graphs need numbers, and metrics are built for graphs.
- You need to **compare slices**: by service, region, endpoint, status code — labels make this one query.

**Do NOT use metrics when:**

- You need the **details of one specific event** — "what exactly did user 48291 do at 2:03 PM?" That is a log or a trace. Metrics are summaries; they deliberately throw away individual detail.
- The value you want to label by is **unbounded or unique per event** — user IDs, request IDs, email addresses, full URLs. Each unique value creates a new series, and your storage and memory explode. (This was Day 10. The rule: if a label can take thousands of values, it belongs in a log, not a metric.)
- The data is **text**: error messages, stack traces, user names. Metrics only store numbers.
- You need **exact counts over long periods** with no sampling: metrics are sampled at scrape time, so very short events between scrapes can be missed. (That is a real trade-off, not a bug.)

**Honest rule:** if the question starts with "how many / how fast / how long" — metric. If it starts with "what happened to this one request" — log or trace.

---

## 6. Hands-on: build a time series from scratch (30 minutes)

No cluster needed. You will expose a metric by hand, scrape it with Prometheus, and query it.

### Step 1 — Expose one metric with plain Python

Save this as `demo_metrics.py`. It uses only the standard library — no packages to install.

```python
# demo_metrics.py — a tiny web server that exposes metrics
# in the Prometheus text format. Run: python3 demo_metrics.py
from http.server import BaseHTTPRequestHandler, HTTPServer
import time, random

start = time.time()
requests_total = 0

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        global requests_total
        if self.path == "/metrics":
            # Every scrape, pretend some traffic happened.
            requests_total += random.randint(1, 20)
            uptime = int(time.time() - start)
            body = (
                "# HELP demo_requests_total Total demo requests served\n"
                "# TYPE demo_requests_total counter\n"
                f'demo_requests_total{{method="GET", handler="/demo"}} {requests_total}\n'
                "# HELP demo_uptime_seconds Seconds since this demo started\n"
                "# TYPE demo_uptime_seconds gauge\n"
                f"demo_uptime_seconds {uptime}\n"
            )
            self.send_response(200)
            self.send_header("Content-Type", "text/plain")
            self.end_headers()
            self.wfile.write(body.encode())
        else:
            self.send_response(404)
            self.end_headers()
    def log_message(self, *args):
        pass  # keep the console quiet

HTTPServer(("127.0.0.1", 8000), Handler).serve_forever()
```

Run it in one terminal:

```bash
python3 demo_metrics.py
```

Check it in another terminal:

```bash
curl -s http://127.0.0.1:8000/metrics
```

Expected output (numbers will differ):

```
# HELP demo_requests_total Total demo requests served
# TYPE demo_requests_total counter
demo_requests_total{method="GET", handler="/demo"} 57
# HELP demo_uptime_seconds Seconds since this demo started
# TYPE demo_uptime_seconds gauge
demo_uptime_seconds 42
```

Notice the format: `# HELP` and `# TYPE` are comments for humans. Each metric line is `name{label="value"} number`. That is the whole exposition format — simple text, easy to produce from any language.

### Step 2 — Scrape it with Prometheus

If you have Docker, run Prometheus with a small config. Save this as `prometheus.yml`:

```yaml
global:
  scrape_interval: 15s   # how often to scrape (default is 1m)
scrape_configs:
  - job_name: "demo"
    static_configs:
      - targets: ["host.docker.internal:8000"]
```

```bash
docker run --rm -p 9090:9090 \
  -v "$PWD/prometheus.yml:/etc/prometheus/prometheus.yml" \
  prom/prometheus
```

Open http://localhost:9090 and check **Status → Targets**: your `demo` job should be UP.

### Step 3 — Query the time series

In the Prometheus UI (or with curl), try these:

**One series, latest value (instant vector):**

```
demo_requests_total
```

**All samples over the last 5 minutes (range vector):**

```
demo_requests_total[5m]
```

**Requests per second over the last 5 minutes** — this is the query you will use every day as an SRE:

```
rate(demo_requests_total[5m])
```

**The same, with curl** (URL-encode the query):

```bash
curl -s "http://localhost:9090/api/v1/query?query=rate(demo_requests_total%5B5m%5D)"
```

Expected result: a JSON object with `"status": "success"` and one result whose `value` is `[<timestamp>, "<requests-per-second>"]` — for example `["1764499200", "0.85"]`. That timestamp is the scrape time; the number is the per-second rate Prometheus calculated from your samples.

**Group by label** — pretend you had two handlers, and add up per handler:

```
sum by (handler) (rate(demo_requests_total[5m]))
```

### What to look for

- **The counter only goes up.** `demo_requests_total` never decreases (unless the process restarts). That is why you almost never graph a counter directly — you graph `rate()` of it. (Day 12 explains counter vs gauge.)
- **The gauge goes up and down.** `demo_uptime_seconds` is a gauge: it can move either way.
- **Each scrape adds one sample per series.** With a 15s scrape interval, each series gains 4 samples a minute, 5,760 a day. Multiply by your number of series and you can estimate storage: roughly 1–2 bytes per sample on disk.
- **A missing series is a signal too.** If a target stops responding, Prometheus writes a *staleness marker* so the series disappears from queries right away, instead of showing its last value for the 5-minute lookback window.

---

## 7. Key terms from today

- **Sample** — one measurement: a timestamp + one number.
- **Time series** — a stream of samples with the same metric name and the same label set.
- **Metric name** — the name of what you measure, e.g. `http_requests_total`. By convention, counters end in `_total`.
- **Label** — a `key="value"` pair attached to a series. Labels define a series' identity and let you slice and group.
- **Exposition format** — the plain-text format (`name{labels} value`) a service exposes on `/metrics` for Prometheus to scrape.
- **Scrape** — Prometheus pulling the `/metrics` page from a target, on a schedule (default every 1 minute, often set to 15s).
- **Instant vector** — the latest sample of each matching series at one moment in time.
- **Range vector** — all samples of each matching series over a time window, e.g. `[5m]`.
- **Staleness** — when a series stops being scraped, Prometheus marks it stale so it vanishes from queries instead of showing an old value.
- **TSDB** — time series database: storage built for timestamped numbers (Prometheus keeps ~15 days locally by default, in 2-hour blocks).

---

## 8. Common mistakes

1. **Putting a high-cardinality value in a label** — `user_id`, `request_id`, or a full URL as a label creates a new series per value. A million users = a million series. That is Day 10's lesson, and it is the most expensive beginner mistake in metrics.
2. **Graphing a raw counter instead of its rate.** A counter that reads `15,234` tells you nothing on a graph — it only goes up. What you want is `rate(http_requests_total[5m])`: how fast it is growing *right now*.
3. **Using a range window that is too short for `rate()`.** `rate(x[1m])` on a 15s scrape uses only ~4 samples, so it is noisy and jumpy. Use at least 4 scrape intervals — `[5m]` is the safe default — and use `rate()` for alerts, not `irate()`.

---

## 9. Recap — the 5 things to remember

1. A **sample** is one number + one timestamp. A **time series** is the same measurement repeated over time.
2. A series is identified by its **metric name + full label set** — change one label value, and it is a different series.
3. **Labels** are the superpower: they let you slice one metric by service, endpoint, status, or region with a single query.
4. Metrics answer **"how many / how fast / how long"** over time. For "what happened to this one request," use logs or traces.
5. Counters only go up — graph their **rate()**, not their raw value — and never put unbounded values (user IDs, request IDs) in a label.

**Tomorrow — Day 12:** Metric types: counter, gauge, histogram, summary — the four kinds of numbers, and which one to pick for each job.
