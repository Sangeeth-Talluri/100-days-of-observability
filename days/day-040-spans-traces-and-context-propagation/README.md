# Day 40 — Spans, Traces, and Context Propagation (W3C traceparent)

**In one line:** A span is one timed step, a trace is the whole tree of steps for one request, and context propagation is how the trace ID travels from service to service — in the standard W3C `traceparent` header — so all the steps join into one picture.

Yesterday (Day 39) we saw *why* microservices need tracing. Today we open the machine and look at the parts.

---

## 1. Explain it like I'm five

Think again about the parcel from yesterday. It travels: shop → warehouse → truck → your home. Every place scans the parcel.

Each scan record says three things:

1. **The parcel number** — the same number at every place. This joins all the scans into one journey.
2. **This stop's own number** — every stop has a different one.
3. **The previous stop's number** — "I received it from the warehouse." This is how you rebuild the order of the journey.

Now the key question: how does the warehouse know the parcel number? The shop **writes it on the label** before sending the parcel. The warehouse reads the label, does its work, and writes a new label for the truck — same parcel number, but now "previous stop: warehouse."

That is exactly what happens in tracing:

- The **parcel number** is the **trace ID**.
- Each **stop** is a **span**, with its own **span ID**.
- "Previous stop" is the **parent span ID**.
- **Writing the label** is **context propagation** — and the standard label format is the **`traceparent` header**.

If one place forgets to copy the label, the journey breaks into two separate stories. Nobody can join them again. That one forgotten label is the most common tracing bug in real life.

---

## 2. The real definition

### A span: one step, fully described

A **span** is one unit of work with a start time and an end time. A typical span carries:

| Field | Example | Meaning |
|---|---|---|
| Name | `POST /checkout`, `payment.charge_card` | What operation this is (a pattern, never with IDs inside) |
| Trace ID | `4bf92f3577b34da6a3ce929d0e0e4736` | Which journey this step belongs to |
| Span ID | `00f067aa0ba902b7` | This step's own ID |
| Parent span ID | `a3ce929d0e0e4736`… (16 hex chars) | The span that called this one; empty for the root span |
| Start / end time | timestamps | When it began and finished — this draws the bar in the waterfall |
| Attributes | `order.id=12345`, `http.response.status_code=200` | Searchable facts about this step |
| Events | `exception` with a message, at a time | Small timestamped notes *inside* the span |
| Status | `OK`, `ERROR`, or unset | Did this step fail? |
| Kind | `SERVER`, `CLIENT`, `INTERNAL`, `PRODUCER`, `CONSUMER` | Was this handling a request, making a call, internal work, or sending/receiving a message? |
| Links | pointer to another span | A connection to a related span that is *not* the parent (common for queues and batch jobs) |

Two kinds deserve a picture. When checkout calls payment over HTTP, there are usually **two** spans for that one call: a `CLIENT` span in checkout ("I called payment, it took 120 ms") and a `SERVER` span in payment ("I handled the request, it took 110 ms"). The small difference is network and queueing time. Seeing both sides is how you prove "the time was spent waiting, not working."

### A trace: the tree

A **trace** is all the spans that share one trace ID, joined by parent IDs into a tree. The first span is the **root span** — usually the incoming user request. Every other span hangs below its parent. The backend (Jaeger, Tempo) receives spans in any order, from any service, and rebuilds the tree from just two fields: trace ID + parent span ID. That is the whole trick. There is no central coordinator during the request.

### Context propagation: passing the label

**Context** is the small piece of information a service needs to continue a trace: mainly the trace ID, the current span ID, and the sampling decision. **Propagation** is moving that context to the next step:

- **Inside one process**, the tracing library keeps the "current span" in memory (for example, Python's `contextvars`), so nested code automatically becomes child spans. Yesterday's demo worked this way.
- **Between processes**, memory does not travel. The context must be written into the outgoing request — **inject** — and read by the receiver — **extract**. For HTTP, it goes in headers. For queues, it goes in message metadata. For gRPC, in metadata too.

The standard format for this is **W3C Trace Context**, and its main header is `traceparent`:

```
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             │  │                                │                │
             │  │                                │                └─ trace-flags
             │  │                                └─ parent-id (caller's span ID)
             │  └─ trace-id (32 hex chars = 16 bytes)
             └─ version (00 today)
```

Read it field by field:

- **Version** — `00` today. It exists so the format can grow later.
- **Trace ID** — 32 lowercase hex characters. It is created once, at the start, and **never changes** for the whole journey. An all-zero trace ID is invalid.
- **Parent ID** — 16 hex characters. This name confuses everyone, so be careful: it is the **span ID of the caller** — the span that is making this request. When the receiver creates its span, this value becomes its parent span ID. At every hop, the trace ID stays the same and this field changes to the new caller's span ID.
- **Trace flags** — 2 hex characters. The important bit is the last one, the **sampled flag**: when it is set (`01`), it means "the caller is recording this trace"; when it is clear (`00`), "the caller is not." Newer libraries may also set a second bit meaning "this trace ID was generated randomly," so you may see `03` — sampled bit still set, same meaning for sampling. The flag is a strong hint so all services make the same keep/drop decision (Day 41 is all about sampling). It is a hint, not a command — a service may still record an error trace the caller dropped, if its policy says so.

There is a second, optional header, **`tracestate`**: a small comma-separated list of `key=value` pairs where vendors can carry their own extra data (for example, their own sampling details). You rarely write it by hand. The rule is simple: if you receive it, pass it on unchanged unless you are the vendor who owns a key.

Do not confuse this with **baggage**, a separate W3C header for your own application data (like `tenant=tier-gold`) that travels with the request. Baggage is useful and dangerous in the same way: every service on the path can read it, and it adds size to every hop. Never put secrets or personal data in it.

Why a standard at all? Because your checkout may be Java, payment may be Go, and shipping may be Python, each with a different tracing library. If everyone reads and writes `traceparent`, the trace survives every border. Before the standard, every vendor invented its own headers, and traces broke at every vendor boundary. OpenTelemetry (Day 6) uses W3C Trace Context by default — that is a big reason it won.

---

## 3. A real example

A user clicks "Pay." Watch the label move:

```
1. Browser → web
   (no traceparent — web creates the trace)
   web root span:      trace_id=4bf9…4736  span_id=1111…  parent=—
   web → checkout      traceparent: 00-4bf9…4736-1111…-01

2. checkout extracts the header, creates its SERVER span:
   checkout span:      trace_id=4bf9…4736  span_id=2222…  parent=1111…
   checkout → payment  traceparent: 00-4bf9…4736-3333…-01
                       (3333… is checkout's CLIENT span for the call)

3. payment extracts, creates its SERVER span:
   payment span:       trace_id=4bf9…4736  span_id=4444…  parent=3333…
```

Same trace ID everywhere. A new span ID at every step. Each span points at its parent. Later, the backend joins `1111 → 2222 → 3333 → 4444` into one waterfall, even though four different processes sent those spans at four different times.

Now the failure version, which you will meet in real life: a team adds a new `fraud-check` service. It uses a hand-written HTTP client that copies only the headers it knows about — and drops `traceparent`. Fraud-check sees no header, so it starts a **brand-new trace** with a new trace ID. In the UI, checkout's trace shows a gap where fraud-check should be, and fraud-check has its own lonely root traces that nobody connects to a user request. Nothing crashes. No error is logged. The only symptom is "tracing looks incomplete" — which is why propagation bugs hide for months.

The fix is never "write headers by hand everywhere." The fix is: use the OpenTelemetry instrumentation for your HTTP client and server (Day 47), so inject and extract happen automatically, and add a test that fails if a downstream call arrives without a `traceparent`.

---

## 4. What problem it solves

- **Joining work across processes.** Spans are created in different machines, languages, and teams. Trace ID + parent ID + propagation is the minimal agreement that lets a backend rebuild one journey from scattered pieces.
- **Vendor and language freedom.** Because the label format is a W3C standard, you can change tracing backends or mix libraries without breaking traces at the borders.
- **One sampling decision for the whole journey.** The sampled flag carries the keep/drop decision downstream, so you keep whole traces instead of random fragments (more on Day 41).
- **Correlation with logs and metrics.** The same trace ID goes into your log lines (Day 36) and metric exemplars (Day 77). One ID becomes the thread that ties all three pillars together.
- **Async work stays connected.** Put the context in queue message metadata, and the consumer's span joins the producer's trace — or links to it — instead of starting an orphan story.

---

## 5. When to use it — and when NOT to

**Always propagate when you trace.** If a request crosses a process boundary — HTTP, gRPC, a queue, a background job started by a request — the context must cross with it. There is no useful "half propagation."

**Prefer automatic instrumentation.** Framework and HTTP-client instrumentation injects and extracts correctly, including `tracestate`. Hand-written propagation is for custom transports: your own queue format, a file handoff, a protocol nobody instrumented. Even then, call the propagator API (`inject` / `extract`) — never build the header string yourself.

**Be careful — the honest trade-offs and limits:**

- **Do not invent your own header.** A home-grown `X-My-Trace-Id` works until the first service that does not know it. The standard header is understood by every modern library, proxy, and cloud service.
- **Incoming context from the internet is untrusted.** A stranger can send you a `traceparent` with any trace ID. Continuing it is usually fine and even helpful, but do not let the sampled flag force you to record everything — that is a cost attack. Your sampler makes the final decision for your services.
- **Propagation carries identity, not data.** `traceparent` holds IDs and one flag — nothing else. Business data belongs in span attributes (on the span, in your backend) or, sparingly, in baggage. Secrets belong in neither.
- **Clocks are not perfect.** Spans from different machines use different clocks. Small clock skew can make a child span appear to start before its parent. Backends adjust for this, but do not treat cross-machine timestamps as exact to the millisecond.
- **A trace is a tree, but real work is sometimes a graph.** One span can cause work in many places, and one job can serve many requests (a batch). Parent links alone cannot say that — span **links** exist for these cases. Use a link instead of forcing a false parent.

---

## 6. Technical implementation

Today you will pass the label with your own hands: one Python program plays two services. The first service injects `traceparent` into a headers dictionary; the second extracts it and continues the same trace. Then we break it on purpose, so you can recognize the failure.

### Step 1: Install the OpenTelemetry Python SDK

```bash
pip install opentelemetry-sdk
```

(The API package comes with it. We print spans to the console, so no backend is needed today.)

### Step 2: Write the two-service program

Save this as `propagation.py`:

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import ConsoleSpanExporter, SimpleSpanProcessor
from opentelemetry.trace.propagation.tracecontext import TraceContextTextMapPropagator

provider = TracerProvider()
provider.add_span_processor(SimpleSpanProcessor(ConsoleSpanExporter()))
trace.set_tracer_provider(provider)

tracer = trace.get_tracer("day40-demo")
propagator = TraceContextTextMapPropagator()

# ---- Service A: checkout. It receives the user request and calls payment. ----
headers = {}
with tracer.start_as_current_span("POST /checkout") as checkout_span:
    ctx = checkout_span.get_span_context()
    print(f"checkout: trace_id={ctx.trace_id:032x} span_id={ctx.span_id:016x}")

    # INJECT: write the current context into outgoing headers.
    # In real life these headers travel with the HTTP request.
    propagator.inject(headers)
    print(f"headers sent to payment: {headers}")

# ---- Service B: payment. It receives the headers and continues the trace. ----
# EXTRACT: read the context back out of the incoming headers.
parent_ctx = propagator.extract(carrier=headers)

with tracer.start_as_current_span("POST /charge", context=parent_ctx) as payment_span:
    ctx = payment_span.get_span_context()
    print(f"payment:  trace_id={ctx.trace_id:032x} span_id={ctx.span_id:016x}")

provider.shutdown()
```

Run it:

```bash
python propagation.py
```

### Step 3: Read the output

You will see lines like these (your IDs will be different — they are random):

```
checkout: trace_id=4bf92f3577b34da6a3ce929d0e0e4736 span_id=00f067aa0ba902b7
headers sent to payment: {'traceparent': '00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01'}
payment:  trace_id=4bf92f3577b34da6a3ce929d0e0e4736 span_id=b7ad6b7169203331
```

(The last field may be `03` instead of `01` with newer SDK versions — that extra bit only says the trace ID was generated randomly. The sampled bit is set either way.)

Check the three facts that prove propagation worked:

1. **Same trace ID** in checkout, in the header, and in payment. The journey kept its number.
2. **The header's third field equals checkout's span ID** (`00f067aa0ba902b7`). That is the "parent-id" field doing its job: it tells payment who called it.
3. **Payment has a new span ID** (`b7ad6b7169203331`). Every step gets its own ID; only the trace ID is shared.

The console exporter also prints each finished span as JSON. In payment's JSON, look for `parent_id` — it points at checkout's span. Those two JSON records are all a backend needs to draw the parent-child tree.

### Step 4: Break it on purpose

Now simulate the fraud-check bug: delete the header before payment extracts it.

```python
headers.pop("traceparent", None)   # a proxy or client dropped the header
parent_ctx = propagator.extract(carrier=headers)
```

Run again. Payment now prints a **different trace ID**, and its span JSON has no parent. Nothing raised an error — the trace silently split into two. Remember this shape: *downstream service shows root spans with fresh trace IDs* almost always means propagation broke at the hop before it.

### Step 5: See it on a real HTTP call

With any instrumented service, you can watch the header arrive. A quick check with `curl` — send a known trace ID and then search your tracing UI or logs for it:

```bash
curl -H "traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01" \
  https://your-service.example.com/health
```

If the service continues your trace, its spans (and its log lines, if you log the trace ID — Day 36) will carry trace ID `4bf92f3577b34da6a3ce929d0e0e4736`. If a new trace ID appears instead, something between you and the service — a proxy, a gateway, a hand-written client — is dropping the header. This one `curl` is the fastest propagation test there is, and it belongs in your deployment checks.

One production note: in real services you will not call `inject` and `extract` by hand for HTTP. The OpenTelemetry instrumentation for your framework and HTTP client does it on every request (Day 47). Manual propagation is for custom transports — queues without instrumentation, file handoffs, your own protocol — and even there, you pass the same headers dictionary into the message metadata.

---

## 7. Key terms

| Term | Meaning |
|---|---|
| **Span** | One timed unit of work: name, IDs, start/end, attributes, events, status, kind |
| **Trace** | All spans sharing one trace ID, joined by parent IDs into a tree |
| **Trace ID** | 32 hex chars; created once, identical on every span of the journey |
| **Span ID** | 16 hex chars; unique to one span |
| **Parent span ID** | The span that called this one; empty on the root span |
| **Root span** | The first span of a trace, with no parent |
| **Context** | The small state needed to continue a trace: trace ID, current span ID, sampling flag |
| **Context propagation** | Moving context to the next step: in memory inside a process, via headers/metadata between processes |
| **Inject / extract** | Writing context into outgoing headers / reading it from incoming headers |
| **Carrier** | The thing that carries context across the wire: HTTP headers, queue message metadata |
| **`traceparent`** | The W3C standard header: `version-traceid-parentid-flags` |
| **`tracestate`** | Optional companion header for vendor-specific `key=value` data |
| **Sampled flag** | Last bit of `traceparent`: set (`01`, or `03` with the random-ID bit) = caller is recording; clear (`00`) = caller is not |
| **Span kind** | `SERVER`, `CLIENT`, `INTERNAL`, `PRODUCER`, or `CONSUMER` — the role of the span |
| **Span link** | A pointer to a related span that is not the parent (queues, batches) |
| **Baggage** | Separate header for your own app data traveling with the request; never secrets |

---

## 8. Common mistakes

1. **Dropping the header at one hop.** A proxy, gateway, or hand-written HTTP client that forwards only known headers silently splits every trace. Symptom: downstream services show root spans with new trace IDs. Fix: automatic instrumentation everywhere, plus a `curl` propagation test in deployment checks.
2. **Creating a new trace ID in every service.** If each service starts its own trace "for cleanliness," you have logs with extra steps, not tracing. The trace ID is born once, at the edge, and inherited by everyone.
3. **Building the `traceparent` string by hand.** Wrong field lengths, uppercase hex, an all-zero ID — receivers will ignore an invalid header and start a new trace, silently. Always use the propagator API.
4. **Reading "parent-id" as your own ID.** The third field is the *caller's* span ID. Your span gets a fresh ID, and the header value becomes your parent. Mixing this up makes trees that point the wrong way.
5. **Putting data in baggage or `tracestate` that does not belong there.** Both travel to every downstream service, including ones you do not own. IDs and small routing facts only — never tokens, emails, or personal data.

---

## 9. Recap

1. A span is one timed step with a name, IDs, attributes, events, status, and kind; a trace is the tree of spans that share one trace ID.
2. Parent span IDs build the tree. A backend needs only trace ID + parent ID to rebuild the whole journey from scattered spans.
3. Context propagation passes the label between processes: inject into outgoing headers, extract on arrival. Inside a process, the library tracks the current span for you.
4. The standard label is W3C `traceparent`: `version-traceid-parentid-flags`. Trace ID never changes; parent-id is the caller's span ID and changes every hop; the last flag bit carries the sampling decision.
5. Propagation fails silently — one dropped header splits the trace with no error anywhere. Use automatic instrumentation, and test propagation with a known trace ID.

**Tomorrow:** Day 41 — Sampling strategies: head-based, tail-based, and why it matters. We decide which traces to keep, which to drop, and how to never drop the ones that show the fire.
