# Day 14 — PromQL Basics: Instant Vectors, Ranges, and rate()

**In one line:** PromQL is the language you use to ask Prometheus questions — and its two most important ideas are *instant vectors* (a snapshot right now) and *range vectors* (a window of time), which `rate()` turns into "how fast is this growing per second?"

---

## 1. Explain it like I'm five

Imagine a water meter on your house.

**The raw number on the meter** says `8,413,502` liters. That number is useless by itself. It only tells you how much water has flowed *since the meter was installed*. It does not tell you if someone left a tap running *right now*.

**What you actually want to know is the speed:** "How many liters per minute is flowing right now?" To find that, you read the meter, wait 5 minutes, read it again, and do the math:

> (new reading − old reading) ÷ time passed = liters per minute

That is exactly what PromQL does. A **counter** (like `http_requests_total`) is the water meter — it only goes up. `rate()` is the math that turns the meter reading into a speed. And an **instant vector** is one reading at one moment, while a **range vector** is all the readings inside a window of time, like "the last 5 minutes."

---

## 2. The real definition

PromQL (Prometheus Query Language) is how you ask Prometheus questions about your metrics. Every PromQL expression returns one of four things, but today you only need two:

1. **Instant vector** — one value per time series, at one moment in time.
   `http_requests_total` is an instant vector: the latest value of every series with that name, right now. If a series has no sample in the last 5 minutes, it is left out (that 5-minute window is called the *lookback delta*).

2. **Range vector** — all the values of each time series over a window of time.
   `http_requests_total[5m]` is a range vector: every sample from the last 5 minutes. You write the window in square brackets: `[5m]`, `[1h]`, `[24h]`, `[7d]`.

One rule to learn today: **a range vector cannot be graphed or returned on its own.** It only exists to be fed into a function — and the most important function is `rate()`.

> **`rate()` takes a range vector of a counter and returns an instant vector: the average per-second rate of increase over that window.**
>
> `rate(http_requests_total[5m])` means: "on average, how many requests per second arrived during the last 5 minutes?"

Three things `rate()` does for you automatically:

1. **It handles counter resets.** When a service restarts, its counter drops back to zero. `rate()` sees the drop, treats it as a reset (not as negative traffic), and keeps the math correct.
2. **It extrapolates to the window edges.** Samples rarely land exactly on the start and end of your window, so Prometheus extends the observed increase to cover the full window.
3. **It always answers in "per second."** A counter that grew by 300 in 5 minutes gives a rate of `1` — one per second — not 300.

Two close cousins you will meet today:

- **`increase(v[range])`** — the *total* growth over the window, not per second. It is `rate()` × window length. `increase(http_requests_total[1h])` answers "how many requests arrived in the last hour?"
- **`irate(v[range])`** — the rate between only the *last two samples* in the window. It is the "speed right this second," jumpy and fast — good for a graph, bad for an alert.

---

## 3. A real example

Your checkout service runs behind Prometheus. The counter `http_requests_total` has labels `job="checkout"` and `status="200"` or `"500"`.

At 3:00 PM, the on-call engineer opens the Prometheus graph page and types:

```promql
rate(http_requests_total{job="checkout"}[5m])
```

The graph shows a flat line at `42` — the checkout service is handling 42 requests per second. Good.

Then she wants the error rate, the single most useful number in an incident:

```promql
sum(rate(http_requests_total{job="checkout",status="500"}[5m]))
  /
sum(rate(http_requests_total{job="checkout"}[5m]))
```

The result is `0.04` — 4% of checkout requests are failing. Five minutes ago it was `0.001`. Something broke, and she knows it in one query, without opening a single log file.

One more: she wants to compare with an hour ago, to check whether this is a deploy or a slow build-up:

```promql
sum(rate(http_requests_total{job="checkout"}[5m] offset 1h))
```

The `offset 1h` shifts the whole query one hour into the past. Same question, yesterday's answer.

---

## 4. What problem does it solve?

A raw counter is almost useless on a graph. Picture `http_requests_total` plotted directly: a line that climbs forever, from 0 to 8 million. It tells you nothing about *now* — a flat stretch and a steep stretch look almost the same at that scale, and a restart (the line dropping to zero) looks like a disaster.

`rate()` solves this by turning "how much since forever" into "how fast right now":

- **It makes counters readable.** A rate of 42 requests/second means something at a glance; a counter value of 8,413,502 means nothing.
- **It makes counters alertable.** "Alert me when the error rate is above 5% for 5 minutes" is a `rate()` query. You cannot write that alert on a raw counter.
- **It survives restarts.** Deploys and crashes reset counters to zero every day. `rate()` sees the reset and keeps the number honest, so your graphs do not spike every time a pod restarts.

---

## 5. When to use it — and when NOT to

**Use `rate()` when:**
- The metric is a **counter** — a number that only goes up (requests, errors, bytes sent, jobs finished).
- You want "how fast" — requests per second, errors per second, restarts per minute.
- You are writing an alert or a dashboard panel. Almost every Prometheus alert starts with `rate()`.

**Use `irate()` when:**
- You want the *instantaneous* speed on a graph, for a fast-moving counter, and you accept a jumpy line.
- Never in an alert: one odd pair of samples can fire (or silence) it.

**Use `increase()` when:**
- You want a human-readable total: "how many errors in the last hour?" instead of "errors per second."

**Do NOT use `rate()` when:**
- The metric is a **gauge** — a number that goes up *and* down (memory used, temperature, queue depth). `rate()` reads every decrease as a counter reset and invents traffic that never happened. For gauges, use `delta()` (change over the window) or `deriv()` (slope), or just graph the gauge directly.
- The window is too short. If you scrape every 15 seconds and ask for `[1m]`, you get only about 4 samples — noisy, and sometimes empty. Rule of thumb: **the window should be at least 4× your scrape interval.** For a 15-second scrape, `[5m]` is the safe default.
- You need an exact count. `rate()` and `increase()` extrapolate, so `increase()` can return fractional values like `299.7` requests. It is an estimate, not an audit log.

---

## 6. Hands-on: your first PromQL queries (30 minutes)

You need any running Prometheus — your own, or the one from Day 13. Open the Prometheus web UI (usually `http://localhost:9090`) and use the **Graph** tab. Every query below also works through the API with `curl`, so you can run them from a terminal too.

### Step 1 — An instant vector: "what is the value right now?"

```promql
up
```

`up` is a gauge Prometheus creates for every target: `1` if the target is reachable, `0` if not. You get one value per target, right now. That is an instant vector.

Try it through the API:

```bash
curl -G 'http://localhost:9090/api/v1/query' \
  --data-urlencode 'query=up'
```

Expected output: a JSON object with `"resultType": "vector"` and one entry per target, each with a `value` like `[1733222400, "1"]` — a timestamp and the value.

### Step 2 — Filter with label matchers

```promql
up{job="prometheus"}
```

Label matchers filter series. Four operators exist:

| Operator | Meaning | Example |
|---|---|---|
| `=` | exactly equal | `status="500"` |
| `!=` | not equal | `status!="200"` |
| `=~` | matches a regex | `status=~"5.."` (any 5xx) |
| `!~` | does not match a regex | `job!~"test.*"` |

### Step 3 — A range vector and rate(): "how fast?"

```promql
rate(prometheus_http_requests_total[5m])
```

`prometheus_http_requests_total` is a counter every Prometheus server exposes about itself, so this works even with no other targets. The graph shows requests per second to Prometheus itself.

Now the same query as a *range* query over the API — this is what Grafana does behind every graph panel:

```bash
curl -G 'http://localhost:9090/api/v1/query_range' \
  --data-urlencode 'query=rate(prometheus_http_requests_total[5m])' \
  --data-urlencode 'start=2026-12-03T07:00:00Z' \
  --data-urlencode 'end=2026-12-03T08:00:00Z' \
  --data-urlencode 'step=60s'
```

Expected output: `"resultType": "matrix"`, with a list of `[timestamp, "value"]` pairs — one point every 60 seconds for the last hour.

### Step 4 — increase(): "how many in the last hour?"

```promql
increase(prometheus_http_requests_total[1h])
```

Compare it with the Step 3 result: if the rate was about 2 requests/second, `increase()` over one hour should be roughly `2 × 3600 = 7200`. It will not be exact — remember, it is an extrapolated estimate.

### Step 5 — rate() vs irate(): see the difference

Run both, on the same counter, in two graph tabs:

```promql
rate(prometheus_http_requests_total[5m])
irate(prometheus_http_requests_total[5m])
```

`rate()` is a smooth line. `irate()` jumps with every scrape. Same data, two speeds: average vs instantaneous. Now you can see why alerts use `rate()`.

### Step 6 — The error-rate query (the one you will use forever)

If you have an app exposing `http_requests_total` with a `status` label, this is the query to memorize:

```promql
sum(rate(http_requests_total{status=~"5.."}[5m]))
  /
sum(rate(http_requests_total[5m]))
```

It returns a number between 0 and 1: the share of requests failing. Multiply by 100 in your head, and you have the error percentage. **Rate first, then aggregate** — always `sum(rate(...))`, never `rate(sum(...))`, because `rate()` must see each counter series separately to detect its resets. (Aggregations get their full day tomorrow — Day 15.)

### What to look for

- A `rate()` graph that is flat at zero while traffic exists usually means the window is shorter than the scrape interval, or the counter is not increasing (check the raw counter first).
- A sudden spike to a huge value right after a deploy is usually a counter reset landing inside a short window — widen the window to `[5m]` and it calms down.
- If `irate()` looks like a sawtooth and `rate()` looks flat, both are correct — they are answering different questions.

---

## 7. Key terms from today

- **PromQL** — the query language of Prometheus. You write an expression; Prometheus returns a vector.
- **Instant vector** — one value per time series, at a single moment. Example: `up`.
- **Range vector** — all samples of each time series over a window. Example: `up[5m]`. Only usable as input to a function.
- **Label matcher** — a filter inside `{ }`: `=`, `!=`, `=~` (regex match), `!~` (regex not-match).
- **Counter** — a metric that only goes up, and resets to zero on restart. The only metric type `rate()` is for.
- **rate()** — average per-second increase of a counter over a range vector. Handles resets, extrapolates to the window edges.
- **increase()** — total increase of a counter over the window (`rate()` × window length). Fractional values are normal — it is an estimate.
- **irate()** — rate from only the last two samples. Instantaneous, jumpy, for graphs only.
- **Lookback delta** — how far back Prometheus looks for the latest sample of an instant-vector query (default 5 minutes).
- **Offset modifier** — shifts a query into the past: `metric offset 1h`.
- **Scrape interval** — how often Prometheus pulls metrics from a target (often 15s). Your `rate()` window should be at least 4× this.

---

## 8. Common mistakes

1. **Graphing a raw counter.** A line that only climbs tells you nothing about right now. Always wrap counters in `rate()` (or `increase()`) before graphing or alerting.
2. **Using `rate()` on a gauge.** Memory, temperature, and queue depth go down legitimately. `rate()` reads each drop as a reset and invents fake traffic. Gauges get graphed directly, or with `delta()` / `deriv()`.
3. **Aggregating before rating — `rate(sum(x[5m]))`.** `sum()` merges the counters first, so `rate()` can no longer see the individual resets. Always `sum(rate(x[5m]))`: rate first, then aggregate.
4. **A window shorter than the scrape interval.** `rate(x[30s])` with a 15-second scrape gives you two samples if you are lucky, and gaps if you are not. Use `[5m]` unless you have a reason not to.

---

## 9. Recap — the 5 things to remember

1. An **instant vector** is a snapshot right now (`up`); a **range vector** is a window of samples (`up[5m]`), and it only exists to feed a function.
2. **`rate()` turns a counter into a speed** — average increase per second over the window — and it handles restarts and extrapolates to the window edges.
3. **`increase()` is the total** over the window; **`irate()` is the speed between the last two samples** — jumpy, for graphs, never for alerts.
4. **`rate()` is for counters only.** Gauges go down for real reasons; rating them invents traffic.
5. Always **rate first, then aggregate** (`sum(rate(x[5m]))`), and keep the window at least 4× the scrape interval — `[5m]` is the safe default.

**Tomorrow — Day 15:** PromQL advanced: aggregations, joins, and recording rules — how to combine series, compare this week with last week, and pre-compute the queries you run every day.
