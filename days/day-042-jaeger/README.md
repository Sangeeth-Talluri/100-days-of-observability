# Day 42 — Jaeger: The Tracing Backend Basics

**In one line:** Jaeger is an open-source tracing backend — it receives spans from your services, stores them, and gives you a web UI to search traces and see exactly where one request spent its time.

Yesterday (Day 41) we decided which traces to keep. Today we answer the next question: where do the kept traces live, and how do you read them? That home is called a **tracing backend**, and Jaeger is one of the best-known ones.

---

## 1. Explain it like I'm five

Imagine a big railway station with a lost-and-found office. Every train that passes through leaves a card: "Train 42 arrived at 10:01, left at 10:03, went to platform 5." Hundreds of stations send their cards to one central office.

When a passenger says, "My journey was slow yesterday," the office does not guess. It pulls every card for that one journey and lays them in a row, in time order. Now you can see it clearly: the train was fine, but it waited 40 minutes at one small station. That station is your problem.

That central office is Jaeger:

- Your **services** are the stations. Each one writes cards (spans, from Day 40).
- **Jaeger** collects the cards, stores them, and lays one journey (one trace) out as a timeline.
- The **Jaeger UI** is the counter where you ask: "Show me the slow journeys from the checkout service in the last hour."

Jaeger does not create the cards. Your code, instrumented with OpenTelemetry (Day 6), creates them. Jaeger is where they land and where you read them.

---

## 2. The real definition

**Jaeger** is an open-source, end-to-end distributed tracing system. It was created at Uber and donated to the Cloud Native Computing Foundation (CNCF), where it graduated in 2019. "Graduated" is the CNCF's highest maturity level — it means the project is widely used in production and well governed.

A tracing backend has three jobs, and Jaeger does all three:

1. **Receive** spans from many services, at high speed, without slowing those services down.
2. **Store** spans so a whole trace can be rebuilt later, and so you can search by service, operation, duration, or tags.
3. **Query and display** — a UI and API to find traces and read them as a timeline (the "waterfall" view).

### The parts inside Jaeger

Jaeger version 2 — the current line — is built on the **OpenTelemetry Collector** framework (the Collector gets its own day on Day 45). That means one Jaeger binary is configured with the same YAML style as the Collector: receivers, processors, exporters, and extensions. The same binary can play different **roles** depending on its config:

| Role | What it does |
|---|---|
| **All-in-one** | Everything in one process: receive, store (in memory), and serve the UI. For learning and local development only. |
| **Collector** | Receives spans from services and writes them to storage. Run several, behind a load balancer, in production. |
| **Query** | Serves the UI and the query API, reading from storage. |
| **Ingester** | Reads spans from a Kafka topic and writes them to storage. Used when you want a durable buffer between collectors and storage. |

In production you split these roles so each can scale on its own: many collectors for write volume, a few query instances for readers, storage sized for retention.

### Storage backends

Jaeger itself is stateless — the traces live in a storage backend you choose:

| Backend | When it fits |
|---|---|
| **In-memory** | Local testing only. Traces are lost on restart. This is the all-in-one default. |
| **Badger** | Embedded key-value store on local disk. Small single-node setups that need traces to survive a restart. |
| **Elasticsearch / OpenSearch** | The common production choice when you want rich search over span tags. You run and pay for the cluster. |
| **Cassandra** (ScyllaDB works too) | Very high write volume, when you already operate Cassandra. |
| **ClickHouse** | Via a gRPC storage plugin; popular where ClickHouse is already in the stack. |

Read that table honestly: Jaeger is "free," but the storage under it is not. At real traffic, the Elasticsearch or Cassandra cluster is the bill and the operational work. This cost shape is exactly why Grafana Tempo exists — that is tomorrow's topic.

### How spans get in

Modern Jaeger speaks **OTLP** (the OpenTelemetry Protocol, Day 46) natively:

- **OTLP gRPC** on port `4317`
- **OTLP HTTP** on port `4318`
- **UI and query API** on port `16686`
- **Remote sampling** config on port `5778` (Jaeger can tell SDKs what sampling rate to use — remember adaptive sampling from Day 41)
- **Zipkin-compatible** endpoint on port `9411` (for older Zipkin-format senders; Day 44)

The old Jaeger client libraries and the old Thrift/agent ports are deprecated. The project's own guidance is simple: instrument with OpenTelemetry SDKs, send OTLP to Jaeger. That is good news — your instrumentation is not locked to Jaeger. If you later move to Tempo or a vendor, the same spans go there instead.

One more feature to know by name: **Service Performance Monitoring (SPM)**. Jaeger can show RED-style metrics (request rate, errors, duration) per service and operation, computed from spans — but it needs a Prometheus-compatible metrics store behind it to do so. Traces in Jaeger, metrics in Prometheus, one UI. We will meet this pattern again in the dashboards phase.

---

## 3. A real example

Your checkout is slow. Users complain, but every service dashboard looks "mostly fine." Metrics told you *that* it is slow (Phase 2); now you need to know *where*.

You open the Jaeger UI, pick the `checkout` service, set "Min Duration" to 2 seconds, and search the last hour. You get a list of slow traces. You open one. The waterfall shows:

```
checkout        ████████████████████████████████████████  4.1s
  auth            ██                                        0.2s
  pricing           ████                                    0.4s
  payment             ██████████████████████████████      3.3s
    fraud-check         ████████████████████████████      3.1s
      db query            ██████████████████████████      2.9s
  email                                          █          0.1s
```

In ten seconds you know what an hour of log-grepping might not have told you: the time is inside `payment`, inside `fraud-check`, in one database query. The span tags even show the query text and the customer tier. Now the fix has an address.

Notice what made this work: every service sent spans with the same trace ID (Day 40), sampling kept this slow trace (Day 41), and Jaeger stored and indexed it so you could find it by service and duration. Remove any one of those three, and you are back to guessing.

---

## 4. What problem it solves

- **"Which service is slow?"** The waterfall answers it visually, per request, across every hop.
- **"Show me that exact failed request."** Search by service, operation, error tag, or trace ID from a log line (correlation, Day 36).
- **"What does our system actually look like?"** Jaeger builds a service dependency graph from the traces it has seen — real call paths, not the architecture diagram from last year.
- **"Where do we start tracing?"** The all-in-one container gives a team a working tracing backend in one command, before any platform project exists.

---

## 5. When to use it — and when NOT to

**Use Jaeger when:**

- You want a mature, vendor-neutral tracing backend with a good search UI, especially rich search over span tags (that is what the Elasticsearch/OpenSearch backend buys you).
- You already run Elasticsearch, OpenSearch, or Cassandra, so the storage cost is mostly sunk.
- You want remote/adaptive sampling control from the backend.

**Think twice when:**

- **Storage cost is your main pain.** Jaeger's indexed storage is the expensive part at scale. Tempo (tomorrow) trades search power for much cheaper object storage. Compare honestly before committing.
- **You want one pane for everything.** Jaeger is traces only (plus SPM metrics). If your team lives in Grafana for metrics and logs, Tempo next to Loki and Prometheus may fit better — though Grafana can also query Jaeger as a data source.
- **Your traffic is tiny.** A managed tracing service, or even good structured logs with trace IDs, may be enough. Running Elasticsearch for 50 traces a minute is waste.

**Honest trade-offs and limits:**

- **All-in-one is not production.** In-memory storage loses everything on restart and does not scale. It is a learning tool that happens to look like the real thing.
- **No built-in login on the UI.** Anyone who can reach port 16686 can read your traces — and traces can contain sensitive tags. In production, put Jaeger behind an authenticated reverse proxy or ingress, and never expose the collector ports to the internet. Span ingestion ports accept data from anyone who can reach them.
- **Retention is your job.** Jaeger stores what you send until storage fills or your TTL/index-cleaner deletes it. Decide retention (days, not months, for most traces) and automate cleanup.
- **Search quality depends on tags.** Jaeger can only find what your spans carry. If spans have no useful attributes (customer tier, region, error type), search is limited to service, operation, and duration.

---

## 6. Technical implementation

We will run Jaeger all-in-one in Docker, send it a real trace from a small Python program over OTLP, and read the trace in the UI. You need Docker and Python 3.

### Step 1: Start Jaeger

```bash
docker run --rm --name jaeger \
  -p 127.0.0.1:16686:16686 \
  -p 127.0.0.1:4317:4317 \
  -p 127.0.0.1:4318:4318 \
  -p 127.0.0.1:5778:5778 \
  -p 127.0.0.1:9411:9411 \
  cr.jaegertracing.io/jaegertracing/jaeger:latest
```

Read the ports: `16686` is the UI, `4317`/`4318` receive OTLP spans, `5778` serves remote sampling config, `9411` accepts Zipkin-format spans. The `127.0.0.1:` prefix binds them to your own machine only — good practice, since none of these ports ask for a password. In production, pin a version tag instead of `latest`.

Open **http://localhost:16686** in your browser. You should see the Jaeger UI with an empty service list — no traces yet. Leave the container running and open a second terminal.

### Step 2: Send a trace

Install the OpenTelemetry SDK and the OTLP HTTP exporter:

```bash
pip install opentelemetry-sdk opentelemetry-exporter-otlp-proto-http
```

Save this as `send_trace.py`. It pretends to be a checkout service with three child operations, one of them slow:

```python
import time

from opentelemetry import trace
from opentelemetry.exporter.otlp.proto.http.trace_exporter import OTLPSpanExporter
from opentelemetry.sdk.resources import Resource
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor

# service.name is how Jaeger groups traces in the UI.
resource = Resource.create({"service.name": "checkout-demo"})
provider = TracerProvider(resource=resource)

# OTLP HTTP to Jaeger. The exporter appends /v1/traces itself.
exporter = OTLPSpanExporter(endpoint="http://localhost:4318/v1/traces")
provider.add_span_processor(BatchSpanProcessor(exporter))
trace.set_tracer_provider(provider)

tracer = trace.get_tracer("day42-demo")

with tracer.start_as_current_span("POST /checkout") as root:
    root.set_attribute("customer.tier", "premium")

    with tracer.start_as_current_span("auth.check"):
        time.sleep(0.05)

    with tracer.start_as_current_span("payment.charge") as payment:
        payment.set_attribute("payment.method", "card")
        time.sleep(0.30)  # the slow part

    with tracer.start_as_current_span("email.send"):
        time.sleep(0.02)

# Flush the batch so spans are sent before the program exits.
provider.shutdown()
print("trace sent")
```

Run it a few times:

```bash
python send_trace.py
python send_trace.py
python send_trace.py
# trace sent
```

### Step 3: Read the trace in the UI

Go back to http://localhost:16686 and refresh. Now:

1. In the **Service** dropdown, choose `checkout-demo`.
2. Click **Find Traces**. You should see three traces, each about 370 ms.
3. Click one trace. The waterfall shows `POST /checkout` with `auth.check`, `payment.charge`, and `email.send` nested inside — and `payment.charge` clearly taking most of the time.
4. Click the `payment.charge` span to see its tags (`payment.method = card`). Click the root span to see `customer.tier = premium`.
5. Try the search filters: set **Min Duration** to `300ms`, or add a tag search `customer.tier=premium`. This is the same search you would use in an incident.

That is the whole loop: instrument → OTLP → Jaeger → waterfall. In a real system, each span would come from a different service, but Jaeger does not care — it rebuilds the trace from the trace ID and parent span IDs (Day 40).

### Step 4: What production looks like (sketch)

You do not run this today, but know the shape. Production Jaeger is the same binary with a YAML config file that picks roles and storage. A collector writing to Elasticsearch is configured in the Collector style:

```yaml
extensions:
  jaeger_storage:
    backends:
      primary:
        elasticsearch:
          server_urls: ["http://elasticsearch:9200"]
          index_prefix: "jaeger-main"

exporters:
  jaeger_storage_exporter:
    trace_storage: primary

receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

service:
  extensions: [jaeger_storage]
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [jaeger_storage_exporter]
```

A separate instance with the `jaeger_query` extension serves the UI from the same storage. The exact config evolves between versions, so always start from the example configs in the Jaeger repository for your version — do not copy config from old blog posts, especially Jaeger v1 examples with environment variables like `SPAN_STORAGE_TYPE`. V2 is config-file only.

When you are done, stop the container with `Ctrl+C`. Your three traces vanish with it — that is in-memory storage, exactly as promised.

---

## 7. Key terms

| Term | Meaning |
|---|---|
| **Tracing backend** | The system that receives, stores, and serves traces (Jaeger, Tempo, Zipkin, vendor APMs) |
| **Jaeger** | CNCF-graduated open-source tracing backend, created at Uber |
| **All-in-one** | Jaeger role with collector + query + in-memory storage in one process; for learning only |
| **Collector (role)** | Jaeger instance that receives spans and writes them to storage |
| **Query (role)** | Jaeger instance that serves the UI and query API |
| **Ingester (role)** | Jaeger instance that reads spans from Kafka into storage |
| **Storage backend** | Where traces actually live: memory, Badger, Elasticsearch/OpenSearch, Cassandra, ClickHouse |
| **Waterfall** | The timeline view of one trace, spans nested by parent |
| **OTLP** | OpenTelemetry Protocol; how spans arrive on ports 4317 (gRPC) and 4318 (HTTP) |
| **Remote sampling** | Jaeger telling SDKs which sampling rate to use (port 5778) |
| **SPM** | Service Performance Monitoring: RED metrics from spans, backed by Prometheus |
| **Dependency graph** | Map of which service calls which, built from observed traces |

---

## 8. Common mistakes

1. **Running all-in-one in production.** It looks complete, but storage is in memory: a restart erases your traces, and one process will not keep up with real traffic. All-in-one is for laptops and demos.
2. **Exposing the UI and collector ports without auth.** The UI has no login by default, and ingestion ports accept spans from anyone. Bind to localhost locally; in production use an authenticated proxy/ingress and private networking.
3. **Following Jaeger v1 tutorials.** Old posts use the `jaegertracing/all-in-one` image, Jaeger client libraries, and environment-variable config. Current Jaeger is v2: one `jaeger` image, OpenTelemetry SDKs, OTLP, YAML config file. Check the date on anything you copy.
4. **Forgetting `service.name`.** Without it, your traces land under an unknown service name and are painful to find. Set it on every service, via the resource or `OTEL_SERVICE_NAME`.
5. **Blaming Jaeger for missing traces.** If a trace is not in the UI, check in order: was it sampled (Day 41)? Did the exporter reach port 4317/4318? Did the program flush before exit (`provider.shutdown()`)? Jaeger can only show what actually arrived.

---

## 9. Recap

1. Jaeger is a tracing backend: it receives spans over OTLP, stores them in a backend you choose, and serves a UI to search traces and read them as a waterfall.
2. Jaeger v2 is built on the OpenTelemetry Collector framework — one binary, YAML config, roles: all-in-one (learning), collector, query, and ingester (production).
3. Storage is the real cost: in-memory and Badger for small setups, Elasticsearch/OpenSearch or Cassandra for production search and scale.
4. Instrument with OpenTelemetry SDKs, not old Jaeger clients — your spans stay portable to Tempo or any OTLP backend.
5. Protect it: no default UI login, open ingestion ports, retention is your job. And never run all-in-one beyond your laptop.

**Tomorrow:** Day 43 — Grafana Tempo: trace storage at scale, cheaply. Same traces, very different storage idea — object storage instead of a search index, and what you give up for the lower bill.
