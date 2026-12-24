# Day 36 — Correlation: Tying Logs to Traces and Metrics

**In one line:** Correlation means every signal carries the same few shared keys — above all `trace_id` and `service.name` — so during an incident you can jump in one click from a metric spike to the exact trace, and from that trace to the exact log lines, instead of guessing by time.

---

## 1. Explain it like I'm five

Imagine a big hospital. A patient visits three rooms: reception, the lab, and the doctor. Each room writes its own note. If the notes only say "a patient came at 10 AM," nobody can tell which notes belong to the same person. The doctor reads the lab note of a stranger.

So the hospital gives every patient one **wristband number**. Reception writes it. The lab writes it. The doctor writes it. Now anyone can collect all notes for one patient in seconds.

Your system is the hospital. One user request is the patient. Metrics, logs, and traces are the notes in different rooms. The wristband number is the **`trace_id`** — one ID for the whole request, written into every log line that request produces. Correlation is simply this: **same request, same ID, in every signal** — plus the same service name and time, so the tools can build links between the rooms.

---

## 2. The real definition

Each pillar answers a different question (Day 4):

- **Metrics:** *Is something wrong, and how bad?* (error rate jumped at 14:03)
- **Traces:** *Which request, and where did it spend time or fail?* (this checkout took 4 s in the payment call)
- **Logs:** *What exactly happened inside?* (the payment call failed because the card token had expired)

Alone, each one leaves you stuck at a handoff. Correlation is the set of shared keys that removes the handoff:

| Shared key | Where it lives | What it links |
|---|---|---|
| `trace_id` | Every span of a trace; every log line written while handling that request; exemplars attached to metric samples | Log ↔ trace, metric ↔ trace |
| `span_id` | One span; log lines written inside that span | Log line ↔ the exact step of the request |
| `service.name` | Trace resource attributes, log labels/fields, metric labels | "Same service" across all three signals |
| Time | Timestamps everywhere | Narrows every jump to the right window |
| Environment / cluster / namespace | Resource attributes and labels | Stops you jumping from prod metrics to staging logs |

Two rules make it work:

1. **The ID must be created once and carried everywhere.** The trace ID is born at the first service (or arrives in the incoming `traceparent` header, Day 40) and must be passed to every downstream call and written into every log line. If each service invents its own ID, you have three wristbands for one patient.
2. **The names must match.** If traces say `service.name=checkout`, logs say `app=checkout-api`, and metrics say `job=checkout_prod`, the tools cannot join them automatically. One naming convention, everywhere, is half the battle.

### The three jumps you are building

- **Metric → trace:** via **exemplars** — a trace ID stored next to one histogram sample, so a spike on a latency graph has a clickable dot that opens a real slow trace (full day on this: Day 77).
- **Trace → logs:** from a span, query logs with the same `trace_id` (and service) in the span's time window.
- **Log → trace:** from an error log line, open the full trace that produced it.

And a fourth, quieter one: **anything → metrics for the same service and time**, using shared `service.name` + time window, even without a trace ID.

---

## 3. A real example

14:03. The checkout error-rate alert fires (metrics). You open the dashboard: errors jumped from 0.1% to 6% in two minutes, only for `service=checkout`.

**Without correlation:** You open logs and search `level=error` for the last 15 minutes. There are 40,000 lines from every service. You filter by eye, guess which lines match the spike, copy a timestamp, open the tracing tool, search traces near that time, open three wrong ones. Twenty minutes gone, and you still are not sure the trace you are reading is one of the failing requests.

**With correlation:** On the latency panel, exemplar dots sit on the spike. You click one — it opens the exact trace of a slow, failing checkout. The trace shows the `POST /pay` span taking 3.8 s and ending in error. You click "Logs for this span." Three log lines appear, all with that trace ID, and the last one says: `payment provider timeout after 3500ms, retrying`. Root cause found: the payment provider is slow, retries are piling up. Total time: about two minutes, and every step was a fact, not a guess.

That is the whole value: correlation turns three separate tools into one investigation.

---

## 4. What problem does it solve?

- **The handoff gap.** Metrics tell you *that* it broke; without links you re-search from zero in logs and traces, by time and hope.
- **Wrong-request debugging.** In a busy system, "a trace from around 14:03" is usually not *the* failing request. The trace ID removes the doubt.
- **Slow incidents.** Most incident time is not fixing — it is finding. One-click jumps cut the finding part hard.
- **Broken sampling decisions.** If logs and traces sample independently (Day 35), you keep the log but drop its trace. Shared IDs let you make one keep/drop decision per request.

---

## 5. When to use it — and when NOT to

**Always, for these:**

- `trace_id` (and `span_id`) in every structured log line written while handling a request. This is cheap and is the single highest-value correlation step.
- One `service.name` value, identical in traces, logs, and metrics.
- Both link directions in your UI (log → trace *and* trace → logs). One direction only helps half the investigations.

**Careful — the honest trade-offs:**

- **`trace_id` must never be a metric label or a Loki stream label.** Every request has a unique ID, so as a label it creates unbounded cardinality (Day 10) and can take the system down. In Loki it belongs in **structured metadata** or inside the log line; in metrics it belongs only in **exemplars**, which are built for exactly this.
- **Correlation needs the trace to exist.** If you sample traces at 1% but keep 100% of error logs, most error logs will link to a trace that was dropped. Either sample by the same ID-based decision (Day 35), keep error traces with tail sampling (Day 41), or accept dead links and make the UI say so.
- **Background jobs and startup logs have no request.** They will have no `trace_id`, and that is fine. Do not invent fake IDs — an empty field is honest; a fake one sends people to wrong traces. A job can still start its own trace per run if you want its logs linked.
- **Do not put personal data in the shared keys.** IDs like user email or order number can help debugging, but they are high-cardinality and may be sensitive. Keep them as log fields with a retention policy, not as labels, and never in metric labels.

---

## 6. Hands-on: wire the three jumps in Grafana

This uses the stack from earlier days: Prometheus (metrics), Loki (logs), Tempo (traces). Traces themselves start on Day 39 — but the log side and the Grafana links can be set up now, and they light up fully when traces arrive.

### Step 1 — Make every log line carry the IDs

Your structured log line (Day 27) should look like this while handling a request:

```json
{"ts":"2026-12-24T14:03:11Z","level":"error","service.name":"checkout","trace_id":"4bf92f3577b34da6a3ce929d0e0e4736","span_id":"00f067aa0ba902b7","msg":"payment provider timeout after 3500ms, retrying"}
```

Notes that matter:

- `trace_id` is 32 lowercase hex characters; `span_id` is 16. These come from the active span's context — your logging library or OpenTelemetry bridge fills them in; application code should not invent them.
- In OpenTelemetry's log data model these are first-class fields (`TraceId`, `SpanId`) on the log record, not just text. When OTLP logs land in Loki, `trace_id` is stored as structured metadata automatically — never as a stream label.
- Keep the field names identical in every service: `trace_id`, `span_id`, `service.name`. Pick once, write it down, enforce it in review.

Check it in Loki — select the service stream first (low-cardinality label), then filter by trace ID after the pipe:

```logql
{service_name="checkout"} | trace_id="4bf92f3577b34da6a3ce929d0e0e4736"
```

You should get only that request's lines, across every level. If you get nothing, the ID is not reaching the logs — fix that before touching Grafana.

### Step 2 — Log → trace: a Loki derived field

A **derived field** tells Grafana: "when a log line contains this pattern, turn the captured value into a link." Provision it on the Loki data source:

```yaml
apiVersion: 1
datasources:
  - name: Loki
    type: loki
    uid: loki
    url: http://loki:3100
    jsonData:
      derivedFields:
        - name: TraceID
          matcherRegex: '"trace_id":"([a-f0-9]{32})"'
          datasourceUid: tempo
          url: '$${__value.raw}'
```

The regex captures the 32-hex ID from the JSON line; `datasourceUid: tempo` makes it an internal link to your Tempo data source, and the URL value passes the captured ID as the trace query. (The doubled `$$` is how provisioning YAML escapes Grafana's `${__value.raw}` macro.)

### Step 3 — Trace → logs: Tempo's tracesToLogsV2

On the Tempo data source, declare how to build the log query for a span:

```yaml
  - name: Tempo
    type: tempo
    uid: tempo
    url: http://tempo:3200
    jsonData:
      tracesToLogsV2:
        datasourceUid: loki
        spanStartTimeShift: '-2m'
        spanEndTimeShift: '2m'
        filterByTraceID: true
        filterBySpanID: false
        tags:
          - key: service.name
            value: service_name
```

Reading it: clicking a span queries Loki, widening the span's time window by 2 minutes each side (log and span clocks are never perfectly aligned), filtering by the trace ID, and mapping the span attribute `service.name` to the Loki label `service_name`. That tag mapping is where naming discipline pays off — if the values do not match, the jump lands on an empty result.

### Step 4 — Metric → trace: exemplar destination

On the Prometheus data source, tell Grafana where an exemplar's trace ID should link:

```yaml
  - name: Prometheus
    type: prometheus
    uid: prometheus
    url: http://prometheus:9090
    jsonData:
      exemplarTraceIdDestinations:
        - name: trace_id
          datasourceUid: tempo
```

`name` must match the label name your exemplars carry (commonly `trace_id` or `traceID` — check what your instrumentation emits; a mismatch means the dots show but do not link). Exemplars need histogram metrics with exemplar support in the client and storage — Day 77 goes deep. Setting the destination now costs nothing.

### Step 5 — Verify the loop

1. Send one request through a service that logs with `trace_id`, and note the ID.
2. In Grafana Explore (Loki), run the LogQL from Step 1. Confirm only that request's lines return, and the TraceID link appears on the lines.
3. Click the link — Tempo should open that trace (once tracing is wired, Day 39+).
4. From a span in Tempo, click "Logs for this span" — you should land back on the same lines. If it is empty, check in order: tag value mismatch (`checkout` vs `checkout-api`), time shift too small, `trace_id` missing from logs.
5. On a latency panel with exemplars enabled, confirm dots appear and click through to a trace.

If all three jumps work for one request, correlation is real. If only some work, the checklist above tells you which shared key is broken.

---

## 7. Key terms from today

- **Correlation** — shared keys (`trace_id`, `service.name`, time) that let you jump between metrics, logs, and traces for the same request or service.
- **Trace ID** — one 32-hex ID for a whole request, across every service and log line it touches.
- **Span ID** — 16-hex ID for one step inside the trace; log lines can carry it to point at the exact step.
- **Derived field** — Grafana Loki data-source config that extracts a value (the trace ID) from a log line and turns it into a link.
- **tracesToLogsV2** — Grafana Tempo data-source config that builds the log query when you click a span.
- **Exemplar** — a trace ID attached to one metric sample, linking a graph spike to a real trace (Day 77).
- **Structured metadata** — Loki key-values attached to log lines without creating streams; the right home for `trace_id` (never a stream label).

---

## 8. Common mistakes

1. **`trace_id` as a label.** In Prometheus or as a Loki stream label, a unique-per-request ID is a cardinality explosion (Day 10). Structured metadata, log fields, and exemplars exist precisely so you never need this.
2. **Different names in different signals.** `service.name` in traces, `app` in logs, `job` in metrics — with different values too. The links silently return empty. One name, one value, everywhere.
3. **Sampling that breaks the chain.** Keeping the error log but dropping its trace (or the reverse) creates dead links. Decide per request ID, and prefer keeping error traces (Days 35, 41).
4. **Only wiring one direction.** Log → trace without trace → logs (or the reverse) leaves half of every investigation manual. Configure both, plus the exemplar destination.
5. **Fake or empty IDs treated as real.** All-zero or invented trace IDs in background logs send people to traces that do not exist. No request, no ID — leave the field out.
6. **No time shift on trace → logs.** Span times and log timestamps differ by clock skew and buffering. A small shift (`-2m`/`2m`) prevents "no logs found" for logs that exist.

---

## 9. Recap — the 5 things to remember

1. **Correlation = shared keys.** `trace_id` links the request; `service.name` and time link the service. Same ID, same names, every signal.
2. **Every request log line carries `trace_id` and `span_id`**, filled from the active span context — this one habit is most of the value.
3. **Build all three jumps:** metric → trace (exemplars), trace → logs (`tracesToLogsV2`), log → trace (Loki derived field).
4. **Never put `trace_id` in a metric label or Loki stream label** — structured metadata and exemplars are its safe homes.
5. **Sampling must respect the chain:** one keep/drop decision per request, or your links point at data you threw away.

**Tomorrow — Day 37:** Parsing and transforming logs in the pipeline — turning raw lines into clean, queryable fields before they are stored.

---

*Sources checked for this lesson: Grafana documentation, "Configure trace to logs correlation" (Tempo data source controls the span-to-logs query with time shift, tags, filter-by-trace-ID; Loki derived fields extract the trace ID and link back with `${__value.raw}`; provisioning via `tracesToLogsV2`). Grafana Prometheus data source documentation (exemplars and `exemplarTraceIdDestinations` provisioning with `name` + `datasourceUid`). Grafana Loki documentation on ingesting OpenTelemetry logs (`trace_id` from the OTLP log record is always stored as structured metadata, never a stream label, to avoid unbounded cardinality; query with a label filter after the stream selector, e.g. `{service_name="my-service"} | trace_id="..."`) and on cardinality (trace ID listed as high-cardinality; avoid as label). OpenTelemetry trace-log correlation documentation (logs enriched with `trace_id`/`span_id` link a log entry to its trace and span).*
