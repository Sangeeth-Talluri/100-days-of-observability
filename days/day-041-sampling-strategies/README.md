# Day 41 — Sampling Strategies: Head-Based, Tail-Based, and Why It Matters

**In one line:** Sampling means keeping only some traces — head-based sampling decides at the start of a request, before you know if it was interesting, while tail-based sampling waits until the request is finished, so it can keep every error and every slow trace and drop most of the boring ones.

Yesterday (Day 40) we saw how a trace travels from service to service. Today we answer the next question: do we keep *every* trace? At real traffic levels, the honest answer is almost always no.

---

## 1. Explain it like I'm five

Imagine a big shop with a security camera at the door. Ten thousand people walk in every day. Keeping video of every person, forever, would fill a warehouse with tapes. And almost all of the video is boring: people walk in, buy milk, walk out.

So the shop needs a rule for what to keep. There are two ways to make the rule:

**Way 1 — decide at the door.** "Keep the video of every 100th person who walks in." This is simple and cheap. But here is the problem: if someone steals something, there is only a 1-in-100 chance you kept *their* video. You decided before anything happened, so you cannot know who will matter.

**Way 2 — decide at the end of the day.** Record everyone, hold the video for a short time, then check: "Did anything bad happen? Was anyone in the shop for a very long time?" Keep those videos, plus a few normal ones for comparison. Delete the rest. Now you almost never miss the theft. But you need a big room to hold all the video while you wait, and someone (or something) must review it before deleting.

That is trace sampling:

- **Way 1 is head-based sampling** — the decision happens at the *head* (start) of the request.
- **Way 2 is tail-based sampling** — the decision happens at the *tail* (end), after the result is known.

Neither way is "correct." They trade cost, simplicity, and how often you keep the traces that actually show the problem.

---

## 2. The real definition

**Sampling** is choosing which traces to record and store, and which to drop. A **sampler** is the code or component that makes that choice. The kept fraction is the **sampling rate** — for example, 0.1 means keep about 10% of traces.

Why sample at all? Do the math for a medium service:

```
10,000 requests per second
× 20 spans per trace (a normal microservice request)
= 200,000 spans per second
= about 17 billion spans per day
```

Every span must be created, sent over the network, stored, and indexed. Most of those traces say the same boring thing: "request came in, everything was fast, status 200." Keeping all of them costs real money and real CPU, and it does not make you 100 times smarter than keeping 1% of them. Sampling is how you spend your storage budget on traces that teach you something.

### Head-based sampling: decide at the start

In head-based sampling, the decision is made when the trace **starts** — usually in the first service, when the root span is created. That decision then travels with the request in the sampled flag of the `traceparent` header (Day 40), so every downstream service makes the **same** decision. You keep whole traces or drop whole traces, never random fragments.

The common head-based samplers in OpenTelemetry are:

| Sampler | What it does |
|---|---|
| **AlwaysOn** | Keep every trace (100%). |
| **AlwaysOff** | Keep nothing (0%). |
| **TraceIdRatioBased** | Keep a fixed fraction, e.g. 0.1 = about 10%. The choice is made from the trace ID itself, so it is consistent and needs no coordination. |
| **ParentBased** | Follow the caller's decision if there is a parent; if this service starts the trace, use a "root" sampler (often TraceIdRatioBased). This is the one you normally use. |

The strength of head-based sampling is that it is **cheap and simple**. A dropped trace costs almost nothing: the spans are not recorded or exported. (The trace ID still exists and still propagates, so your logs can carry it — only the recording is skipped.)

The weakness is built into the idea: **you decide before you know the outcome.** At a 1% rate, you keep about 1% of your error traces and 1% of your slow traces too. If a rare bug hits 10 requests a day, a 1% head sampler will probably keep none of them. The trace you needed most is the one you threw away at the door.

### Tail-based sampling: decide at the end

In tail-based sampling, **all** spans are sent to a collector first. The collector holds each trace in memory for a short time, waits for it to finish, and then applies **policies** to the complete trace, for example:

- Keep every trace that contains an **error** span.
- Keep every trace slower than **2 seconds**.
- Keep every trace for the **payments** service, or for a premium customer.
- Keep a **5% random sample** of everything else, as a healthy baseline.

A trace is kept if **any** policy matches. Everything else is dropped before it reaches your storage backend.

The strength is obvious: you keep the traces that show the fire, not a random slice of the building. The weaknesses are just as real:

1. **You pay to move everything.** Head sampling drops traces inside the app, before the network. Tail sampling needs every span to reach the collector first, so network and collector CPU costs stay high. You save on *storage*, not on *collection*.
2. **You pay in memory and delay.** The collector must buffer traces until it decides. Traces appear in your backend late — after the wait — not instantly.
3. **All spans of one trace must reach the same collector.** If spans of one trace land on three different collector instances, none of them sees the whole trace, and each makes a wrong decision. At scale this needs routing by trace ID (more below).

### The honest comparison

| Question | Head-based | Tail-based |
|---|---|---|
| When is the decision made? | At trace start | After the trace finishes |
| Can it keep all errors / slow traces? | No — it cannot know yet | Yes — that is the point |
| Cost saved | CPU, network, and storage | Mostly storage |
| Complexity | Low — a setting in the SDK | Higher — collector memory, routing, tuning |
| Risk | Dropping the one trace you needed | Collector overload, late spans, partial traces |

Many production systems use **both**: a generous head rate (or AlwaysOn) into the collector, then tail policies decide what reaches expensive storage. Some use a head rate limit to protect the collector, then tail policies inside that budget.

One more idea you will hear about: **adaptive / rate-based sampling**, where the system targets a fixed number of traces per second per service or operation (for example, "keep up to 10 traces/sec of `POST /checkout`") and adjusts the percentage as traffic changes. This protects you during a traffic spike, when a fixed 10% suddenly becomes 10 times more data. Jaeger offers this style; some vendors do too. The concept matters more than the product: a percentage alone does not cap your bill.

---

## 3. A real example

Your checkout service gets 5,000 requests per second. Normal latency is 200 ms. About 0.1% of requests fail — that is 5 errors per second, 432,000 errors per day. Sounds like a lot, until sampling touches it.

**With 1% head sampling:** you keep about 50 traces per second. Of the 5 error traces per second, you keep about 0.05 per second — roughly 3 error traces per minute. During an incident, when the error rate jumps to 20%, you will see plenty of errors. But for the quiet, rare bug — one specific customer, one specific card type, failing twice an hour — you will almost certainly have **no trace at all**. The customer complains, support asks for the trace ID, and there is nothing to open.

**With tail sampling** (keep all errors, keep traces over 2 s, keep 1% of the rest): you keep all 5 error traces per second, the slow ones, and about 50 normal traces per second as a baseline. Storage is similar to the head-sampling case, but now *every* failure has a trace. When support gets a complaint, the trace is there.

That difference — "we have a random sample of failures" versus "we have every failure" — is why tail sampling exists. The price is running collectors that can hold 5,000 traces per second in memory for several seconds each, and routing every trace's spans to one place.

One warning that belongs in this example: after tail sampling, your stored traces are **biased on purpose** — errors are over-represented. If 50% of stored traces are errors, that does **not** mean your error rate is 50%. Never compute error rates or latency percentiles from sampled traces. That is what metrics are for (Phase 2): metrics count everything, traces explain individual cases.

---

## 4. What problem it solves

- **Cost control.** Trace volume grows with traffic × services. Sampling is the main lever that keeps tracing affordable at scale.
- **Keeping the signal, dropping the noise.** Tail policies spend storage on errors, slowness, and important paths instead of millions of identical healthy traces.
- **Protecting the pipeline.** A sampler is also a safety valve: during a traffic spike or a retry storm, it stops the tracing system from becoming the outage.
- **Whole traces, not fragments.** Parent-based head decisions and trace-ID routing for tail decisions both exist so a kept trace is complete and readable.

---

## 5. When to use it — and when NOT to

**Keep 100% (AlwaysOn) when traffic is low.** A service with 10 requests per second produces 864,000 traces a day. That is cheap. Do not add sampling complexity you do not need. Most small systems should start at 100% and sample only when volume or cost forces it.

**Use head-based sampling when** you need simple, cheap volume control and a representative sample is enough — for example, understanding normal latency shape across services, or a first step before you have collectors in place. Set it at the edge (the first service) with ParentBased, and let the decision propagate.

**Use tail-based sampling when** errors and slow traces are the ones you cannot afford to lose: payments, checkout, anything customer-facing where "show me that exact failed request" is a real support question. Budget for collector memory and trace-ID routing when you choose it.

**Honest trade-offs and limits:**

- **Sampling is not a metrics replacement.** Rates, percentiles, and alerts must come from metrics, which are not sampled. Sampled traces will lie to you about percentages — by design.
- **Sampling is not an audit log.** If you must prove every transaction happened (billing, security, compliance), that record belongs in logs or a database, not in traces you might drop.
- **A dropped trace is gone forever.** There is no "unsample." If a class of request matters, a policy must keep it *before* the incident, not after.
- **Health checks and probes pollute samples.** Load-balancer health checks can be a large share of traces and teach you nothing. Drop or heavily sample them by name/route, so your baseline is real user traffic.
- **Different rates per service break traces.** If checkout keeps 10% and payment independently keeps 10%, most kept traces are missing pieces. One decision per trace: ParentBased head sampling, or one tail decision in the collector.

---

## 6. Technical implementation

Two hands-on parts: head sampling in the SDK (you can run this now), then tail sampling in the OpenTelemetry Collector (the config you would run in production). The Collector itself gets its full day on Day 45 — today we only use its sampling processor.

### Part A: Head sampling with OpenTelemetry (Python)

Install the SDK:

```bash
pip install opentelemetry-sdk
```

Save this as `sampling_demo.py`. It creates 1,000 traces with a 10% parent-based sampler and counts how many were kept:

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor
from opentelemetry.sdk.trace.export.in_memory_span_exporter import InMemorySpanExporter
from opentelemetry.sdk.trace.sampling import ParentBased, TraceIdRatioBased

exporter = InMemorySpanExporter()
provider = TracerProvider(sampler=ParentBased(root=TraceIdRatioBased(0.1)))
provider.add_span_processor(SimpleSpanProcessor(exporter))
trace.set_tracer_provider(provider)
tracer = trace.get_tracer("day41-demo")

for i in range(1000):
    with tracer.start_as_current_span("GET /checkout"):
        pass

print(f"requests: 1000, traces kept: {len(exporter.get_finished_spans())}")
provider.shutdown()
```

Run it:

```bash
python sampling_demo.py
# requests: 1000, traces kept: 102   (your number will be near 100, not exact)
```

About 10% survived. The other ~900 spans were never recorded or exported — that is the saving. Change `0.1` to `0.01` and you keep about 10; change it to `1.0` and you keep all 1,000.

In real services you usually set this with environment variables instead of code, so operations can tune it without a deploy:

```bash
export OTEL_TRACES_SAMPLER=parentbased_traceidratio
export OTEL_TRACES_SAMPLER_ARG=0.1
```

`OTEL_TRACES_SAMPLER_ARG` is the ratio, from 0 to 1. Two traps: if you set the sampler but forget the argument, the default ratio is 1.0 — you keep everything and think you sampled. And the default sampler with no variables set is `parentbased_always_on` — 100% — which is right for small systems and a surprise bill for big ones.

Note what `ParentBased` buys you: the ratio is applied only where a trace **starts**. Downstream services follow the sampled flag in `traceparent`. That is why the same `0.1` setting is safe to put on every service — only the edge actually rolls the dice.

### Part B: Tail sampling in the OpenTelemetry Collector

Tail sampling lives in the Collector's `tail_sampling` processor, which is in the **contrib** distribution (`otelcol-contrib`), not the core build. A minimal config that keeps all errors, all traces over 2 seconds, and 5% of the rest:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

processors:
  tail_sampling:
    # Wait this long after a trace's first span before deciding.
    # Must be longer than your slowest normal request.
    decision_wait: 10s
    # Most traces held in memory at once.
    num_traces: 50000
    # Hint for sizing internal buffers: peak new traces per second.
    expected_new_traces_per_sec: 1000
    policies:
      - name: keep-errors
        type: status_code
        status_code:
          status_codes: [ERROR]
      - name: keep-slow
        type: latency
        latency:
          threshold_ms: 2000
      - name: baseline
        type: probabilistic
        probabilistic:
          sampling_percentage: 5

exporters:
  debug:
    verbosity: basic

service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [tail_sampling]
      exporters: [debug]
```

Read the important parts:

- **Policies are OR-ed.** A trace is kept if *any* policy matches. The `baseline` 5% does not limit the error policy — errors are kept at 100%, and 5% of the *rest* is kept for comparison. Never skip the baseline: without healthy traces, you cannot answer "what does normal look like?" during an incident.
- **`decision_wait`** is the memory/delay trade-off in one number. Too short, and late spans arrive after the decision — slow traces get judged before their slowest span shows up. Too long, and the collector holds more traces in memory and your backend sees traces later. Set it above your slowest normal request duration.
- **`num_traces`** caps how many traces are buffered. If traffic exceeds it, traces are evicted before a decision — silently. Size it from real numbers: traces-per-second × decision_wait, plus headroom, and watch the collector's own metrics.
- For this to work, your services must send (almost) everything to the collector — head sampler at AlwaysOn or a high rate. If the SDK already dropped 99% at the head, the tail processor never sees the errors you wanted to keep.

The `debug` exporter just prints kept traces to the collector log, which is perfect for a local test. In production you replace it with your backend exporter (Jaeger, Tempo — Days 42–43).

**The scaling rule you must not forget:** with more than one collector, all spans of a trace must land on the **same** instance, or each instance judges a fragment. The standard pattern is two tiers: a first tier of collectors receives spans and forwards them with the `loadbalancing` exporter using `routing_key: traceID`, so every span of a trace goes to the same second-tier collector, which runs `tail_sampling`. If you skip this and load-balance randomly, tail sampling quietly keeps and drops the wrong traces.

---

## 7. Key terms

| Term | Meaning |
|---|---|
| **Sampling** | Choosing which traces to record/store and which to drop |
| **Sampler** | The code or component that makes the keep/drop decision |
| **Sampling rate** | The kept fraction, e.g. 0.1 = about 10% |
| **Head-based sampling** | Decision at trace start, before the outcome is known |
| **Tail-based sampling** | Decision after the trace finishes, using policies on the whole trace |
| **AlwaysOn / AlwaysOff** | Keep every trace / keep no traces |
| **TraceIdRatioBased** | Keep a fixed fraction, decided from the trace ID |
| **ParentBased** | Follow the caller's decision; use a root sampler only when starting a trace |
| **Sampled flag** | The bit in `traceparent` that carries the head decision downstream (Day 40) |
| **Policy** | A tail-sampling rule, e.g. "keep if any span has status ERROR" |
| **Baseline sample** | A small random slice of normal traces kept for comparison |
| **`decision_wait`** | How long the collector buffers a trace before deciding |
| **Adaptive / rate-based sampling** | Targeting traces-per-second instead of a fixed percentage |

---

## 8. Common mistakes

1. **Computing error rates from sampled traces.** Tail-kept traces are mostly errors by design; head-kept traces are a sample, not a census. Rates and percentiles come from metrics. Traces explain *examples*.
2. **Head-dropping before tail sampling.** Setting the SDK to 1% and then adding tail policies to "keep all errors" keeps 1% of errors — the other 99% never reached the collector. Tail sampling needs the full stream at the collector.
3. **Random load balancing in front of tail sampling.** If spans of one trace scatter across collectors, every decision is made on a fragment. Route by trace ID (`loadbalancing` exporter, `routing_key: traceID`) so one collector sees each whole trace.
4. **No baseline policy.** Keeping only errors and slow traces leaves nothing healthy to compare against. Always keep a small percentage of normal traffic.
5. **Setting the sampler but forgetting the ratio.** `OTEL_TRACES_SAMPLER=parentbased_traceidratio` without `OTEL_TRACES_SAMPLER_ARG` defaults to a ratio of 1.0 — everything is kept, and the bill tells you later.

---

## 9. Recap

1. Sampling keeps some traces and drops the rest, because at real traffic levels keeping everything is too expensive — and most traces are boring.
2. Head-based sampling decides at the start (ParentBased + TraceIdRatioBased is the usual setup) and carries the decision in the `traceparent` sampled flag. It is cheap and simple, but it drops most error traces too.
3. Tail-based sampling decides at the end, in the collector, with policies like "keep all errors, keep traces over 2 s, keep 5% of the rest." It saves storage, not collection cost.
4. Tail sampling needs memory (`decision_wait`, `num_traces`), a healthy baseline sample, and routing by trace ID so one collector sees each whole trace.
5. Never compute rates from sampled traces — metrics count everything, traces explain individual cases. And if your traffic is small, keep 100% and skip the complexity.

**Tomorrow:** Day 42 — Jaeger: the tracing backend basics. We have traces and a sampling decision; now we need somewhere for the kept traces to live, and a UI to read them in.
