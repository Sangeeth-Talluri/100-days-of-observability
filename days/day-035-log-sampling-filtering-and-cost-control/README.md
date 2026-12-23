# Day 35 — Log Sampling, Filtering, and Cost Control

**In one line:** Keep 100% of the logs that matter (errors, warnings, audit), keep only a small sample of the routine logs, and drop pure noise — decided as early in the pipeline as possible, because every log you ship, index, and store costs money.

---

## 1. Explain it like I'm five

Imagine a security camera at a shop door. It takes a photo every second, all day. At night you have 86,400 photos. Almost all of them show the same empty door. Storing and searching all of them is slow and expensive — and the one photo you really need, the moment something went wrong, is buried in the pile.

A smart shop does three things:

- **Keep every alarm photo.** If the alarm rang, that photo is gold. Never throw it away.
- **Keep 1 in 10 normal photos.** You can still see the normal pattern of the day — "about 10 people came in this hour" — from a sample.
- **Throw away the useless photos.** The camera's own "I am still alive" photo, taken every 5 seconds, tells you nothing. Drop it.

Logs are the same. A busy service writes millions of lines a day. Most lines say "everything is normal." A tiny number say "something broke." **Filtering** is the rule that drops the useless lines. **Sampling** is keeping a fixed fraction — say 10% — of the routine lines. Together they cut the bill hard while keeping the story you need during an incident.

---

## 2. The real definition

First, know what you are paying for. Log cost usually has four parts:

1. **Ingest** — gigabytes shipped into the system per day.
2. **Indexing** — making lines searchable (this is why Elasticsearch/OpenSearch, Day 32, costs more per GB than Loki, Day 29).
3. **Storage × retention** — gigabytes kept, multiplied by how many days you keep them.
4. **Copies and queries** — every extra destination (Day 34) is another billed copy; some systems also charge for data scanned by queries.

So there are four levers to pull:

| Lever | What it does | Example |
|---|---|---|
| **Filtering** | Drop lines that match a rule, keep the rest | Drop `/healthz` health-check lines; drop `DEBUG` in production |
| **Sampling** | Keep a fixed percentage of a class of lines | Keep 10% of `INFO` lines, 100% of `ERROR` |
| **Shortening** | Make each line smaller | Drop huge fields, truncate stack traces you already have elsewhere, don't log request bodies |
| **Retention tiering** | Keep hot/searchable briefly, archive cheaply, then delete | 14 days searchable, 1 year in object storage, then gone |

And one rule about **where** to pull the lever: **as early as possible.** Dropping a line in the app or the agent (Alloy, Fluent Bit, the OTel Collector) saves network, ingest, indexing, and storage. Dropping it in the backend saves only storage — you already paid to ship and index it. The trade-off: an early drop is **irreversible**. A line dropped at the agent can never be recovered for a later investigation. That is why the policy must be deliberate, not random.

### A sane starting policy

| Log class | Keep | Why |
|---|---|---|
| `ERROR` / `FATAL` | **100%** | Rare, and exactly what you need in an incident |
| `WARN` | **100%** (or a high sample) | Early warning signs; usually low volume |
| Business events (order placed, payment done) | **100%** | This is data, not noise |
| Routine `INFO` (request done, cache hit) | **Sample 1–10%** | You need the pattern, not every line |
| Health checks / readiness probes | **Drop, or sample ~1%** | Pure repetition; a metric already says "up" |
| `DEBUG` in production | **Off** — turn on briefly, for one service, when debugging | Highest volume, lowest everyday value |
| Audit / security logs | **100%, never sampled** | Compliance and forensics need completeness |

### Two kinds of sampling — this matters

- **Random per line:** each line flips its own coin. Simple, but it shreds the story: for one failed request you may keep line 1 and line 4 and lose lines 2, 3, and 5.
- **Deterministic by ID:** hash the `trace_id` or `request_id` and make one decision for the whole request. Either all its lines are kept or none are, and every service makes the *same* decision for the same ID. This keeps logs and traces in agreement (correlation is tomorrow, Day 36; trace sampling is Day 41).

Prefer deterministic sampling whenever your lines carry a trace or request ID.

### Sampled counts are estimates

If you keep 10% of `INFO` lines and count 500 of them, the real number was about 5,000. Multiply by `1 / rate` to estimate. But for numbers you **alert** on — error rate, request rate — do not count sampled logs at all. Use real metrics (RED method, Day 20), which are exact and cheap. Logs are for the story; metrics are for the count.

---

## 3. A real example

A checkout service writes **100 million lines a day**, average 1 KB per line — about **100 GB/day** into the log system. The mix:

- 2% `ERROR`, 3% `WARN` — the lines that matter.
- 95% routine `INFO`, and inside that, a flood of health-check lines from the load balancer.

Apply the policy: keep all errors and warnings (5 GB), drop health checks, sample the remaining `INFO` at 10% (about 9.5 GB). Total kept: **about 14.5 GB/day instead of 100 GB/day — roughly an 85% cut** in ingest, indexing, and storage.

What did we lose? The ability to find one specific routine request from last Tuesday. What did we keep? Every error, every warning, and a representative sample of normal traffic — enough to answer "what does normal look like?" and "what broke?" Those are the two questions logs must answer.

---

## 4. What problem does it solve?

- **The bill.** Logs are often the largest observability cost, and volume grows with traffic and with every new service. Sampling and filtering are the difference between a bill that scales with your *problems* and one that scales with your *traffic*.
- **Search speed and signal.** Fewer, better lines means faster queries and less noise to read at 3 AM.
- **Pipeline safety.** A traffic spike or a retry storm can flood the pipeline itself. Dropping known noise at the agent protects the system that is supposed to help you during the incident.
- **Retention you can afford.** Cutting volume 85% is what makes "keep errors for a year" affordable.

---

## 5. When to use it — and when NOT to

**Use it when:**

- Volume is high and mostly routine (`INFO` request logs, access logs, health checks).
- A line class is repetitive by design — probes, heartbeats, cache hits, "job ran OK" every minute.
- You are paying per GB ingested/indexed and the top log sources are not the top incident sources. Always measure first: find your top 10 log sources by volume before writing any rule.

**Do NOT sample or filter when:**

- **Audit, security, or compliance logs.** Completeness is the point. Sample these and you have destroyed evidence.
- **Billing or business-record logs.** If money or legal duty depends on the line, it is a record, not telemetry.
- **Errors.** They are already rare. Sampling them saves almost nothing and can hide the one failure you needed.
- **Low-volume services.** If a service writes 1 GB/day, keep everything. Simplicity beats savings.
- **During an active incident, blindly.** The right move is the opposite: temporarily *raise* the rate (or enable `DEBUG`) for the affected service, then turn it back down. Make the rate a config knob you can change without a deploy if you can.

One more honest trade-off: every rule is a decision about the future. You are betting that dropped lines will not be needed. Make that bet per class, in writing, with a named owner — not as a silent default nobody remembers.

---

## 6. Hands-on: the same policy in three places

The policy in all three examples: **errors and warnings always pass; routine `INFO` is sampled at 10%; health-check lines are dropped.**

### Step 1 — Grafana Alloy: sample only `INFO`, drop health checks

Alloy's `loki.process` component (Day 30) has `stage.drop`, `stage.match`, and `stage.sampling` stages. Stages run in order. Here we extract the `level` field from JSON logs, turn it into a label, then apply sampling *only inside* a match on `level="info"` — errors never touch the sampler:

```alloy
loki.process "checkout" {
  forward_to = [loki.write.default.receiver]

  // Pull "level" out of the JSON line and make it a label.
  stage.json {
    expressions = { level = "" }
  }
  stage.labels {
    values = { level = "" }
  }

  // Drop load-balancer health checks completely.
  stage.match {
    selector            = "{app=\"checkout\"} |= \"/healthz\""
    action              = "drop"
    drop_counter_reason = "health_checks"
  }

  // Sample routine INFO lines at 10%. ERROR/WARN do not match
  // this selector, so they always pass through untouched.
  stage.match {
    selector = "{level=\"info\"}"
    stage.sampling {
      rate                = 0.1
      drop_counter_reason = "info_sampling"
    }
  }
}
```

What to verify after deploying:

- Every dropped line increments the metric `loki_process_dropped_lines_total`, with your reason as a label. Query it in Prometheus/Grafana:

  ```promql
  sum by (drop_counter_reason) (rate(loki_process_dropped_lines_total[5m]))
  ```

  You should see `health_checks` and `info_sampling` climbing, and the `info_sampling` drop rate should be about 9× the kept `INFO` rate.
- In Loki, confirm errors are untouched and `INFO` volume fell:

  ```logql
  sum by (level) (count_over_time({app="checkout"}[1h]))
  ```

### Step 2 — OpenTelemetry Collector: probabilistic sampling by trace ID

If your logs flow through the OTel Collector (Day 45 goes deep), the `probabilistic_sampler` processor samples a percentage of log records. For logs it can decide from the record's trace ID, so all lines of one sampled request stay together:

```yaml
processors:
  probabilistic_sampler/logs:
    sampling_percentage: 10   # keep ~10% of log records

service:
  pipelines:
    logs:
      receivers: [otlp]            # your existing receiver
      processors: [probabilistic_sampler/logs]
      exporters: [otlp]            # your existing exporter
```

Two honest notes: this processor's logs support is still marked **alpha** upstream (traces are beta), so test it before trusting it in production; and a flat 10% here samples errors too, unless the record carries a sampling-priority attribute that forces it to 100%. That is why severity-based routing *before* the sampler — like the Alloy example — is the safer shape.

### Step 3 — Google Cloud: exclusion with the `sample()` function

Already in Cloud Logging? An **exclusion** on a sink (Day 34) keeps matching entries out of that sink's destination. The `sample()` function in the filter excludes only a fraction. This excludes about 90% of entries below `WARNING` from the `_Default` bucket, keeping about 10%:

```bash
# Test the filter in Logs Explorer first. Then add the exclusion.
# The ^:^ delimiter is gcloud's way to allow commas inside values.
gcloud logging sinks update _Default \
  --project=my-project \
  --add-exclusion="^:^name=sample-routine-info:^filter=severity<WARNING sample(insertId, 0.9)"
```

Remember from Day 34: an exclusion applies to **that sink only**. If another sink exports everything to BigQuery or Cloud Storage, that copy still arrives — and still bills — until you add the same exclusion there. And `_Required` audit logs cannot be excluded at all, which is exactly right.

### The comparison to remember

| Where you cut | Saves | Risk |
|---|---|---|
| In the app (log level, structured fields) | Everything downstream | Needs a deploy to change |
| In the agent / Collector (Alloy, Fluent Bit, OTel) | Network, ingest, index, storage | Irreversible; must exempt errors/audit by rule |
| At the router / sink exclusion | That destination's storage/index bill | Other sink copies still bill |
| Retention settings in the backend | Storage only | You already paid ingest + indexing |

Cut early for money, cut carefully for safety, and always keep a **dropped-lines counter** so the policy itself is observable. A sudden change in drop rate is a signal, not a detail.

---

## 7. Key terms from today

- **Filtering** — dropping log lines that match a rule (health checks, `DEBUG`, a noisy message).
- **Sampling** — keeping a fixed percentage of a class of lines, e.g. 10% of `INFO`.
- **Deterministic sampling** — one keep/drop decision per request, hashed from `trace_id`/`request_id`, so a request's lines stay together.
- **Exclusion** — a filter on a GCP log sink that keeps matching entries out of that sink's destination; `sample()` makes it partial.
- **Retention tiering** — hot and searchable for a short time, cheap archive after, then delete.
- **Ingest** — data shipped into the system; usually billed per GB, before storage.
- **Dropped-lines counter** — a metric counting what your policy dropped, by reason (e.g. `loki_process_dropped_lines_total`). Your cost policy must itself be observable.

---

## 8. Common mistakes

1. **Sampling everything at one flat rate.** 10% of everything means 10% of errors. Always route by severity first: errors, warnings, and audit bypass the sampler.
2. **Random per-line sampling.** You keep fragments of requests and lose the story. Hash the trace/request ID so one request is kept whole or dropped whole.
3. **Counting sampled logs as if they were exact.** 500 kept `INFO` lines at 10% means ~5,000 real ones. Alert on metrics, estimate from sampled logs.
4. **Cutting only in the backend.** Shorter retention saves storage, but you already paid to ship and index every line. The big money is saved at the app and the agent.
5. **Forgetting the other copies.** An exclusion on one GCP sink does nothing to the BigQuery sink beside it. Every destination from Day 34 needs its own decision.
6. **No counter, no owner, no review.** If nobody can see how much is being dropped, by which rule, the policy will silently eat something important one day. Name the reason on every drop and graph it.

---

## 9. Recap — the 5 things to remember

1. **Keep 100% of errors, warnings, business events, and audit logs. Sample routine `INFO` at 1–10%. Drop health checks and production `DEBUG`.** That one policy usually cuts log volume by 80% or more.
2. **Cut as early as you safely can** — app first, then agent/Collector, then sink exclusion, then retention — because each later stage has already spent part of the money. Early cuts are irreversible, so make them deliberate.
3. **Sample by trace/request ID, not per line**, so a kept request keeps its whole story and logs agree with traces.
4. **Sampled log counts are estimates** (multiply by `1 / rate`); alert on exact metrics, use logs for the story.
5. **Make the policy observable**: a dropped-lines counter with a named reason for every rule, reviewed like any other production config.

**Tomorrow — Day 36:** Correlation: tying logs to traces and metrics — how one ID lets you jump from a metric spike to the exact log lines and trace behind it.

---

*Sources checked for this lesson: Grafana Alloy documentation, `loki.process` component (`stage.drop` with `expression`/`source`/`value` and `drop_counter_reason`; `stage.match` with LogQL `selector`, `action = "keep"|"drop"`, nested stages; `stage.sampling` with `rate` in [0, 1], e.g. 0.1 keeps 10%; all drops increment `loki_process_dropped_lines_total`). OpenTelemetry Collector contrib, `probabilisticsamplerprocessor` (sampling for spans and log records, `sampling_percentage`, trace-ID-based decisions for logs, sampling-priority override; stability alpha for logs, beta for traces). Google Cloud documentation, `gcloud logging sinks update` (`--add-exclusion` with required `name` and `filter`) and the Cloud Logging exclusion reference (`sample(insertId, 0.99)` excludes 99% of matching entries; `_Required` logs cannot be excluded).*
