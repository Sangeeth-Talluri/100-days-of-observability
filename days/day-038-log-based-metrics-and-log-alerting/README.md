# Day 38 — Log-Based Metrics and Log Alerting

**In one line:** A log-based metric counts matching log lines (or pulls a number out of them) and turns that into a normal metric you can graph and alert on — so logs stop being only a story you read after an incident, and start waking you up during one.

This is the last day of the Logs phase (Days 26–38). Tomorrow we start Traces.

---

## 1. Explain it like I'm five

Imagine a shop where every sale is written in a big notebook: "sold shoes", "sold hat", "customer angry", "sold shoes"...

If the owner asks, "How many angry customers today?", someone must read the whole notebook and count. That is slow, and nobody does it until the day is over.

So the shop puts a small counter on the wall. Every time a worker writes "customer angry" in the notebook, they also press the counter button. Now the owner can look at the wall any time and see the number. And they can add a bell: "If this counter goes above 10 in one hour, ring loudly."

That is a **log-based metric** (the counter on the wall) and **log alerting** (the bell). The notebook is still there when you need the details. But the number and the bell work all day, without anyone reading.

---

## 2. The real definition

A **log-based metric** is a metric derived from log lines instead of from instrumentation in code. There are two kinds:

| Kind | What it does | Example |
|---|---|---|
| **Counter** | Counts log lines that match a filter | "payment failed" lines per minute |
| **Distribution / value** | Pulls a number out of each matching line and aggregates it | p95 of `duration_s` from request logs |

There are also two places where the counting can happen:

1. **At query time** — the logs are stored as lines, and a query counts them when you ask (LogQL metric queries in Loki, Day 31). Flexible: you can invent a new count tomorrow and even apply it to old logs. But every evaluation must scan the matching lines, so a dashboard or alert that runs every minute pays that scan cost every minute.
2. **At ingest time / on a schedule, stored as a real metric** — a rule or filter counts lines as they arrive (or every minute) and writes the result into a metrics store (Prometheus/Mimir, CloudWatch, Cloud Monitoring). After that, graphing and alerting are cheap, exactly like any other metric. The trade-off: you must decide the filter in advance, and it only counts logs from when you created it.

**Log alerting** is then just alerting (Days 19–20) on top of either form. Four alert shapes cover most real cases:

- **Threshold:** "more than 50 error lines in 5 minutes."
- **Ratio:** "errors are more than 5% of all requests for 10 minutes." Usually better than a raw count, because it does not fire just because traffic grew.
- **Any occurrence (event alert):** "even one line matching `credentials leaked` / `panic` / `data corruption` should page someone." Some events are so bad that one is enough.
- **Absence:** "the nightly batch job produced no log lines in 25 hours." Silence is also a signal — a dead service and a dead log agent both look quiet.

---

## 3. A real example

Your checkout service logs one structured JSON line per request (Days 27, 37), with fields like `level`, `route`, and `duration_s`. It has no Prometheus endpoint yet — or the part you care about is a third-party payment library that only writes logs.

At 2 AM, the payment provider starts timing out. Error lines climb from 2 per minute to 300 per minute. Nobody is reading logs at 2 AM.

**Without log-based metrics:** you find out from customers in the morning, then grep the notebook.

**With them:** a recording rule turns error lines into the metric `checkout:log_errors:rate5m` every minute. An alert rule watches the error *ratio*. At 2:07 AM it crosses 5% for 10 minutes and pages you through Alertmanager (Day 19). You open the dashboard, see the spike, click through to the exact error lines (correlation, Day 36), and read "payment provider timeout" in the message. The metric woke you up; the log line told you why.

That division of labour is the whole point: **metrics and alerts say *that* something is wrong and *how much*; logs say *why*.**

---

## 4. What problem it solves?

- **Software you cannot instrument.** Legacy apps, third-party tools, nginx, databases, batch jobs — many expose no metrics but always write logs. Log-based metrics bring them into your dashboards and alerts anyway. This is called black-box monitoring: you observe from the outside.
- **Events that only exist in logs.** "User account locked", "fraud check flagged", "config reload failed" — business and security events often live only as log lines. Counting them makes them visible and alertable.
- **A fast first alert.** Adding a counter on `level=error` takes minutes and needs no code deploy. It is often the first alert a service ever gets.
- **Detecting silence.** An absence alert catches the cron job that never ran and the agent that stopped shipping — failures that produce no error lines at all.
- **Cheap long-term trends.** Raw logs may be kept for 14 days (Day 35), but the recorded metric is tiny and can be kept for a year. "Are errors trending up month over month?" becomes answerable.

---

## 5. When to use it — and when NOT to

**Use it when:**

- The source has logs but no metrics (third-party, legacy, infrastructure components).
- The event is rare and important — one occurrence should alert (security events, panics, corruption).
- You need an alert today and a code change would take weeks.
- You want to alert on a missing heartbeat or batch job.

**Careful — the honest trade-offs:**

- **Native metrics are better when you control the code.** A real counter/histogram in the app (Days 11–12) is cheaper, more accurate, and does not depend on log wording. Log-based metrics are a bridge, not the destination. If a log message text changes in a deploy, your filter silently counts zero.
- **Counting at query time costs CPU every evaluation.** An alert evaluating `count_over_time` over a high-volume stream every minute scans all those lines every minute. For heavy streams, record the metric once (ingest/scheduled) and alert on the cheap stored metric.
- **Sampling breaks counting.** If you sample or drop logs for cost (Day 35), counts from the remaining logs are wrong — unless the sampling is uniform and you correct for it, which almost nobody does correctly. Never alert on counts from sampled logs without thinking about this.
- **Labels and dimensions can explode.** Grouping a log metric by `user_id`, full path, or IP address creates a new time series per value (Day 10) — and in cloud metric filters, each dimension value is billed as a separate custom metric. Group only by low-cardinality fields: `service`, `env`, `route`, `level`.
- **Logs arrive late and out of order.** Agent buffering and retries mean a log alert can lag a native metric alert by minutes, and counts for a window can change after the fact. Fine for most alerts; wrong for split-second detection.
- **Do not alert on every error line.** One error is normal life. Alert on ratio, rate change, or truly critical events — otherwise you train people to ignore the bell (Day 20).

---

## 6. Technical implementation

We will use the checkout service from Day 37: JSON logs in Loki, labels `service` and `env`, fields `level`, `route`, `duration_s`, one line per request.

### Step 1: LogQL metric queries — counting at query time

These run in Grafana Explore against Loki. A log query returns lines; wrapping it in a range function returns numbers (Day 31).

```logql
# How many error lines in the last 5 minutes?
sum(count_over_time({service="checkout", env="production"} | json | level="error" [5m]))

# Error rate per second, split by route (route has few values — safe to group by)
sum by (route) (rate({service="checkout", env="production"} | json | level="error" [5m]))

# Error ratio: errors divided by all requests (one log line per request)
sum(rate({service="checkout", env="production"} | json | level="error" [5m]))
/
sum(rate({service="checkout", env="production"} [5m]))

# p95 request duration pulled out of the logs — no histogram in the app needed.
# "unwrap" takes the number in duration_s and uses it as the sample value.
quantile_over_time(0.95,
  {service="checkout", env="production"} | json | unwrap duration_s [5m]
) by (route)

# Silence detector: returns 1 only if the batch job logged nothing in 25 hours
absent_over_time({service="nightly-batch", env="production"}[25h])
```

What to look for: the first query returns a single number, the second a small table by route, the ratio a number like `0.012` (1.2%). If a query returns nothing, check the stream selector first — a wrong label value is the most common cause, and an empty result in an alert means "no data", not "zero errors."

Run every alert query here first and look at its value over the last day. If it would have fired three times yesterday for normal reasons, fix the threshold before it ever pages anyone.

### Step 2: Loki ruler — recording and alerting rules

Loki has a component called the **ruler**. It evaluates Prometheus-style rule files, but the expressions are LogQL. Alerting rules send alerts to Alertmanager; recording rules write the result as a real metric to Prometheus/Mimir via remote-write.

Add this to your Loki config:

```yaml
ruler:
  storage:
    type: local
    local:
      directory: /tmp/rules        # rule files live here (use object storage in production)
  rule_path: /tmp/scratch          # local working directory for the ruler
  alertmanager_url: http://alertmanager:9093
  ring:
    kvstore:
      store: inmemory              # fine for a single Loki; clustered setups use a real ring
  enable_api: true
  remote_write:
    enabled: true
    clients:
      mimir:
        url: http://mimir:9009/api/v1/push   # or Prometheus: http://prometheus:9090/api/v1/write
```

Now the rules file. With local storage, place it under a tenant folder — `fake/` for a single-tenant Loki — for example `/tmp/rules/fake/checkout.yaml`:

```yaml
groups:
  - name: checkout-log-rules
    interval: 1m
    rules:
      # Recording rule: logs in, real metric out, every minute
      - record: checkout:log_errors:rate5m
        expr: |
          sum(rate({service="checkout", env="production"} | json | level="error" [5m]))
        labels:
          service: checkout

      # Alerting rule: page on error ratio, not raw count
      - alert: CheckoutHighLogErrorRatio
        expr: |
          sum(rate({service="checkout", env="production"} | json | level="error" [5m]))
          /
          sum(rate({service="checkout", env="production"} [5m]))
          > 0.05
        for: 10m
        labels:
          severity: page
        annotations:
          summary: "Checkout log error ratio above 5% for 10 minutes"
          description: "Check the error lines: {service=\"checkout\"} | json | level=\"error\""

      # Absence rule: the nightly batch went silent
      - alert: NightlyBatchSilent
        expr: absent_over_time({service="nightly-batch", env="production"}[25h])
        for: 10m
        labels:
          severity: page
        annotations:
          summary: "Nightly batch produced no logs in 25 hours"
```

Three things to notice:

1. The rule format is exactly Prometheus's (Days 15, 19) — `record`/`alert`, `expr`, `for`, `labels`, `annotations`. Only the expression language changed to LogQL.
2. `for: 10m` means the condition must stay true for 10 minutes before paging. This kills alerts from one bad minute.
3. The recorded metric `checkout:log_errors:rate5m` now lives in Mimir/Prometheus. Dashboards and further alerts use it like any native metric, without re-scanning logs.

One guard to add in real life: a ratio alert on a quiet service fires when 1 of 3 requests fails. Combine the ratio with a minimum traffic volume, or use a longer window for low-traffic services.

### Step 3: The same idea in Google Cloud — log-based metrics

Cloud Logging has this built in. Create a counter metric from a log filter:

```bash
gcloud logging metrics create checkout_error_count \
  --description="Checkout error log lines" \
  --log-filter='resource.type="k8s_container" AND severity>=ERROR AND jsonPayload.service="checkout"'
```

Every matching log entry increments the metric `logging.googleapis.com/user/checkout_error_count` in Cloud Monitoring, where you graph it and create an alerting policy on it like any other metric. Google also supports distribution metrics that extract a numeric field (like latency) from each entry — the same counter-vs-distribution split as Loki. Note: the metric only counts entries that arrive **after** you create it; it does not backfill old logs.

### Step 4: The same idea in AWS — CloudWatch metric filters

In CloudWatch Logs, a **metric filter** watches a log group and publishes a custom metric when a line matches:

```bash
aws logs put-metric-filter \
  --log-group-name /ecs/checkout \
  --filter-name CheckoutErrors \
  --filter-pattern '{ $.level = "error" }' \
  --metric-transformations \
      metricName=CheckoutErrorCount,metricNamespace=Checkout,metricValue=1,defaultValue=0
```

`metricValue=1` means each matching line adds 1. `defaultValue=0` is important: CloudWatch publishes a 0 when nothing matches, so your alarm sees "zero errors" instead of "no data" — those need different alarm behaviour. Then create a CloudWatch alarm on `Checkout/CheckoutErrorCount` (for example, sum over 5 minutes greater than 50).

Warning from AWS itself: each dimension value on a metric filter is billed as a separate custom metric, and a filter generating 1,000 different dimension values in an hour gets disabled. This is the cardinality rule (Day 10) wearing a billing costume — never use IP addresses or request IDs as dimensions.

---

## 7. Key terms

| Term | Meaning |
|---|---|
| **Log-based metric** | A metric derived by counting matching log lines or extracting numbers from them |
| **Counter vs distribution** | Count events, or aggregate a numeric field from each event (for example p95 duration) |
| **Query-time vs ingest-time** | Count when asked (flexible, repeated scan cost) vs count on arrival/schedule and store a real metric (cheap to query, filter fixed in advance) |
| **Ruler** | Loki's component that evaluates alerting and recording rules written in LogQL |
| **Recording rule** | A rule that runs a query on an interval and stores the result as a new metric |
| **Remote-write** | The protocol Loki uses to push recorded metrics into Prometheus/Mimir |
| **unwrap** | LogQL: take a numeric field from each log line and use it as the sample value |
| **absent_over_time** | LogQL: returns 1 when a stream produced nothing in the window — the silence detector |
| **Metric filter** | CloudWatch Logs feature that turns matching log lines into a custom metric |
| **Black-box monitoring** | Observing a system from outside (its logs/output) when you cannot instrument its inside |

---

## 8. Common mistakes

1. **Alerting on every error line.** Errors happen on healthy systems. Alert on ratio, sustained rate, absence, or single truly-critical events — and always with a `for` duration so one bad minute does not page.
2. **Counting sampled logs.** If Day 35 sampling drops 90% of info logs, your "requests per minute" from logs is 10x too low and the error ratio is fiction. Count only from unsampled streams, or keep error lines unsampled and count errors only.
3. **Grouping by high-cardinality fields.** `by (user_id)` in LogQL, or a request-ID dimension in CloudWatch, explodes series count and the bill (Day 10). Group by `service`, `route`, `level` — fields with few values.
4. **Depending on exact message text.** A filter on `|= "payment failed"` breaks silently when a developer improves the message to "payment failure". Filter on structured fields (`level`, `event`, `error_code`) that are part of your logging contract (Day 27), and add an absence check so a filter that suddenly matches nothing is itself noticed.
5. **Recording everything.** Turning every possible log query into a recorded metric recreates the cost you were avoiding. Record the few series that dashboards and alerts actually use; leave the rest as query-time exploration.

---

## 9. Recap

1. A log-based metric counts matching log lines (counter) or aggregates a number inside them (distribution), turning logs into graphable, alertable metrics.
2. Count at query time for flexibility, or record on a schedule / at ingest for cheap dashboards, long retention, and alerts that do not re-scan logs every minute.
3. Four alert shapes cover most needs: threshold, error ratio, any-occurrence for critical events, and absence for silence.
4. It is the best tool for software you cannot instrument and events that only exist in logs — but native metrics win where you control the code, and sampled logs must never be counted naively.
5. Loki's ruler, GCP log-based metrics, and AWS metric filters are the same idea in three uniforms: filter lines, publish a metric, alert on the metric, then read the lines to find the why.

**Tomorrow:** Day 39 — Distributed tracing: why microservices need it. We leave the Logs phase and start following one request across many services.
