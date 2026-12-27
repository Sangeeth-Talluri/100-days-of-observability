# Day 39 — Distributed Tracing: Why Microservices Need It

**In one line:** Distributed tracing follows one single request as it travels through many services, and shows you a timeline of where the time went and where the error started — the one thing metrics and logs alone cannot show you.

This is the first day of the Traces phase (Days 39–50). We finished metrics (Days 11–25) and logs (Days 26–38). Now the third pillar.

---

## 1. Explain it like I'm five

Imagine you order a parcel. It goes from the shop, to a warehouse, to a truck, to a sorting center, to another truck, then to your home.

Now imagine the parcel is late. You call the shop. The shop says, "We sent it on time." The warehouse says, "Not our fault." Every place says it did its own job well. But the parcel is still late, and nobody can tell you *where* it waited for three days.

Now imagine the parcel has a tracking number, and every place scans it when the parcel arrives and when it leaves. You open one page and see the full journey: shop (10 minutes), warehouse (3 days — here is the delay!), truck (2 hours), your home.

That tracking page is a **distributed trace**. The tracking number is the **trace ID**. Each stop on the journey is a **span**.

In a microservices system, one user click is the parcel. It travels through many services. Without tracing, every service says "I was fine" — and the user still waited 8 seconds.

---

## 2. The real definition

**Distributed tracing** is a way to record the full journey of one request across many services, as one connected timeline.

Three words carry the whole idea (we go deep tomorrow, Day 40 — today, just the shape):

| Word | Meaning |
|---|---|
| **Trace** | The whole journey of one request, from the first service to the last |
| **Span** | One step of the journey: one service doing one piece of work, with a start time and an end time |
| **Trace ID** | One ID shared by every span in the trace, so the backend can join them into one picture |

Each span also knows its **parent** — the span that called it. So the spans form a tree: checkout called payment, payment called the bank API, checkout also called inventory, and so on.

When you open a trace in a tool like Jaeger or Grafana Tempo, you see a **waterfall**: horizontal bars, one per span, laid out on a time axis. Long bars are where time went. Red bars are where errors happened. You can read the story of one request in seconds.

How is this different from what we already have?

- **Metrics** (Days 11–25) tell you *how much* and *how many*: "p95 latency is 2.4 seconds, errors are 5%." They are averages over many requests. They cannot tell you about *this one* slow request.
- **Logs** (Days 26–38) tell you *what happened inside one service*, line by line. But the lines from five services are five separate stories. Joining them by hand during an incident is slow and painful.
- **Traces** tell you *the path and the timing of one request across all services*: which service was slow, which call failed first, and how the services actually call each other in real life (not how the architecture diagram says they should).

A simple way to remember: **metrics say something is wrong, traces show you where, logs tell you why.**

---

## 3. A real example

Your shop has five services: `web` → `checkout` → `payment`, `inventory`, and `shipping`. Each one has good metrics and good logs. You did everything right in the last two phases.

At 9 PM, users say checkout takes 8 seconds. You check metrics: checkout p95 latency is up. Payment looks normal. Inventory looks normal. Shipping looks normal. Every team's dashboard is green, except the one the user touches.

You check logs. Checkout logs say "request completed in 8.1s." Payment logs say "charged card in 120ms." Inventory: "stock checked in 40ms." Nothing explains 8 seconds. The time is hiding *between* the services, or in a call nobody logged well.

Now with tracing, you open one slow trace. The waterfall shows:

```
web        ████████████████████████████████████████  8.0s
checkout    ██████████████████████████████████████   7.9s
payment      ██                                       0.12s
inventory     █                                       0.04s
shipping          ████████████████████████████████    7.5s   ← here
  └─ carrier-api   ███████████████████████████████    7.4s   ← the real wait
```

The problem is not your code. The shipping service waits on an outside carrier API that became slow. No metric named that API, because nobody made a metric for it. The trace found it in one look, because the trace records *every* step, including the boring outside calls.

This is the pattern again and again: **the slow part is often a dependency you did not think to measure.** Tracing measures the journey itself, so nothing on the path can hide.

---

## 4. What problem it solves

- **"Where did the time go?"** In one service, a profiler or logs can answer this. Across ten services, only a trace can. The waterfall makes the slow step obvious.
- **"Which service failed first?"** When payment fails, checkout logs an error, web logs an error, and five alerts fire. The trace shows the *first* red span — the root cause — and which errors are just echoes of it.
- **"How do our services really talk?"** Real call paths drift from diagrams. Traces show the true dependency map: who calls whom, how often, and with what latency. (Day 50 builds service graphs from exactly this data.)
- **"Why was *this* user / *this* order slow?"** Metrics are averages; averages hide single bad journeys. A trace is one real journey, with its order ID and user tier attached as attributes. Support asks "why did order 12345 fail?" — you open its trace.
- **Safe change.** Before you refactor or move a service, traces show who really depends on it and how much latency it adds. You change the system with your eyes open.

---

## 5. When to use it — and when NOT to

**You need tracing when:**

- One user request touches **more than one service** (or a service plus a database, queue, or outside API). The more hops, the more you need it.
- Latency matters and you must explain slow requests, not just count them.
- Many teams own different services, and incidents turn into "not my service" arguments. A trace is neutral evidence everyone can see.

**Be careful — the honest trade-offs:**

- **A single monolith may not need it first.** If one process does everything, good logs, metrics, and a profiler answer most questions. Tracing still helps for database and outside API calls, but it is not the first thing to buy.
- **Traces are usually sampled.** Keeping every trace from a busy system is expensive, so most teams keep a fraction (Day 41). That means the exact trace you want may not exist. Tracing is for understanding patterns and typical journeys, not a legal record of every request.
- **It needs cooperation from every service.** A trace is only as complete as its weakest hop. If one service does not pass the trace context to the next, the journey breaks into pieces. This is why the standard (OpenTelemetry, Day 6) matters: everyone must speak the same language.
- **Spans can leak sensitive data.** It is easy to put a full SQL query, an email address, or a token into a span attribute. Treat span attributes like logs: no secrets, no personal data you do not need.
- **Tracing does not replace metrics and alerts.** You do not alert on single traces; you alert on metrics (Days 19–20), then open traces to investigate. The three pillars work as a team.

---

## 6. Technical implementation

Today we make one trace with our own hands and look at it. We use OpenTelemetry (Day 6) in Python, and Jaeger as the backend that draws the waterfall. Jaeger gets its own deep day later (Day 42); today it is just the screen.

To keep it simple, one Python program will *play the role* of three services with nested spans. In real life each service is its own process, and the trace ID travels in HTTP headers — that is tomorrow's topic (Day 40). The spans and the waterfall look exactly the same.

### Step 1: Start Jaeger

```bash
docker run --rm --name jaeger \
  -p 16686:16686 \
  -p 4317:4317 \
  -p 4318:4318 \
  cr.jaegertracing.io/jaegertracing/jaeger:2.17.0
```

This runs Jaeger all-in-one: it receives spans and serves the UI, with in-memory storage (traces are lost when the container stops — fine for learning). Port `16686` is the UI, `4318` receives OpenTelemetry data over HTTP (OTLP/HTTP), and `4317` is the same over gRPC. Open `http://localhost:16686` — the UI is empty for now, because no service has sent anything yet.

### Step 2: Install the OpenTelemetry Python SDK

```bash
pip install opentelemetry-sdk opentelemetry-exporter-otlp-proto-http
```

### Step 3: Write a program that makes one trace

Save this as `checkout_trace.py`:

```python
import time

from opentelemetry import trace
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import SimpleSpanProcessor

# Who is sending these spans? This name appears in the Jaeger UI.
resource = Resource.create({"service.name": "checkout-demo"})
provider = TracerProvider(resource=resource)

# Send finished spans to Jaeger over OTLP/HTTP.
exporter = OTLPSpanExporter(endpoint="http://localhost:4318/v1/traces")
provider.add_span_processor(SimpleSpanProcessor(exporter))
trace.set_tracer_provider(provider)

tracer = trace.get_tracer("checkout-demo")

# One user request = one trace. Nested "with" blocks = child spans.
with tracer.start_as_current_span("POST /checkout") as root:
    root.set_attribute("order.id", "12345")
    root.set_attribute("user.tier", "free")

    with tracer.start_as_current_span("payment.charge_card"):
        time.sleep(0.12)  # pretend to call the bank

    with tracer.start_as_current_span("inventory.check_stock"):
        time.sleep(0.04)  # pretend to check stock

    with tracer.start_as_current_span("shipping.get_rates") as shipping:
        with tracer.start_as_current_span("carrier-api GET /rates"):
            time.sleep(0.75)  # the slow outside API from our example
        shipping.set_attribute("carrier", "slow-post")

print("trace sent — open http://localhost:16686")
provider.shutdown()  # flush spans before the program exits
```

Run it:

```bash
python checkout_trace.py
```

### Step 4: Look at the waterfall

Open `http://localhost:16686`, choose service `checkout-demo`, and click **Find Traces**. You will see one trace of about 0.9 seconds. Click it.

What to look for:

1. **Five spans, one trace.** The root span `POST /checkout` covers the whole time. The other spans sit inside it. `carrier-api GET /rates` sits inside `shipping.get_rates` — that nesting is the parent-child tree.
2. **The long bar wins.** `carrier-api` takes about 0.75s of the 0.9s total. You found the slow step without reading one log line. That is the whole value of tracing in one picture.
3. **Attributes are searchable facts.** Click the root span and see `order.id=12345`. In a real system you search traces by such attributes to answer "show me slow checkouts for free-tier users."
4. **One trace ID everywhere.** Every span shows the same trace ID. That shared ID is how Jaeger joined five separate span records into one journey.

### No Docker? Print the spans instead

Replace the exporter lines with the console exporter, and each finished span prints as JSON in your terminal:

```python
from opentelemetry.sdk.trace.export import ConsoleSpanExporter, SimpleSpanProcessor

provider.add_span_processor(SimpleSpanProcessor(ConsoleSpanExporter()))
```

Look at the printed JSON: every span has the same `trace_id`, its own `span_id`, and a `parent_id` pointing at the span that called it. Those three fields are the skeleton of every trace, in every tool. Tomorrow (Day 40) we look at them closely, and at how the trace ID travels between real services in the W3C `traceparent` header.

One production note: `SimpleSpanProcessor` sends each span immediately, which is good for learning. Real services use `BatchSpanProcessor`, which groups spans and sends them in batches, so tracing adds almost no delay to user requests.

---

## 7. Key terms

| Term | Meaning |
|---|---|
| **Distributed tracing** | Recording the full journey of one request across many services as one connected timeline |
| **Trace** | The whole journey of one request, made of many spans |
| **Span** | One step of the journey: one unit of work with a name, start time, end time, and attributes |
| **Trace ID** | The ID shared by all spans in one trace; the "tracking number" of the request |
| **Parent span** | The span that called this span; parent links turn spans into a tree |
| **Root span** | The first span of a trace, usually the incoming user request |
| **Waterfall** | The picture of a trace: one horizontal bar per span on a time axis |
| **Span attribute** | A key-value fact on a span, like `order.id=12345`, used for searching and filtering |
| **OTLP** | The OpenTelemetry protocol that moves spans (and other telemetry) to a backend; ports 4317 (gRPC) and 4318 (HTTP) |
| **Sampling** | Keeping only a fraction of traces to control cost (Day 41) |

---

## 8. Common mistakes

1. **Tracing only your own service.** If checkout creates spans but does not pass context to payment, you get fragments, not journeys. Tracing works when *every* hop takes part — which is why teams standardize on OpenTelemetry instead of each service inventing its own IDs.
2. **Expecting the exact trace to always exist.** With sampling, most traces are dropped on purpose. Use metrics to know *how often* it happens, traces to understand *how* it happens, and keep error/slow traces with smarter sampling (Day 41).
3. **Putting secrets or personal data in span attributes.** Full URLs with tokens, raw SQL with user values, email addresses — all of these end up stored and searchable. Add IDs and categories, not secrets.
4. **Replacing metrics and logs with traces.** Traces do not page you at 2 AM; metric alerts do. Logs still hold the detailed "why" inside a service. Each pillar has its job (Day 4).
5. **Naming spans after URLs with IDs in them.** `GET /orders/12345` as a span name creates endless different names. Name the operation — `GET /orders/:id` — and put `12345` in an attribute. Same cardinality lesson as Day 10, new costume.

---

## 9. Recap

1. Distributed tracing follows one request across many services and draws it as a waterfall timeline.
2. A trace is the whole journey; spans are the steps; one shared trace ID joins them; parent links make the tree.
3. Metrics say something is wrong and how much; traces show where the time went and which service failed first; logs explain why.
4. The slow step is often a dependency nobody thought to measure — tracing measures the journey, so nothing on the path can hide.
5. You need it when one request crosses services; be honest about sampling, sensitive attributes, and the need for every hop to take part.

**Tomorrow:** Day 40 — Spans, traces, and context propagation (W3C traceparent). We open up the span itself, and see how the trace ID travels from service to service in HTTP headers.
