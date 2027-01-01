# Day 44 — Zipkin and the Tracing Ecosystem Story

**In one line:** Zipkin is the original open-source distributed tracing system — built at Twitter in 2012 from Google's Dapper idea — and almost everything you have learned in this phase (spans, trace IDs, B3 headers, Jaeger, Tempo, OpenTelemetry) grew out of the world Zipkin started.

Yesterday (Day 43) we met Grafana Tempo, a modern tracing backend. Today we go back to the beginning. If you understand Zipkin, you understand why tracing looks the way it does — and why you will still meet `X-B3-` headers and port `9411` in real systems many years later.

---

## 1. Explain it like I'm five

Imagine a parcel that passes through many hands. First the shop, then a truck, then a warehouse, then another truck, then your home.

If the parcel is late, you ask: **where did it wait?** To answer, every person who touches the parcel writes two times on a card: when it arrived, and when it left. All the cards carry the same parcel number. At the end, you collect the cards, sort them by the parcel number, and you can see the full journey — and the slow stop.

That is Zipkin:

- The **parcel number** is the **trace ID**. One request, one ID, everywhere.
- Each **card** is a **span**: one step, with a start time and a duration.
- Each service **writes its own card** and sends it to one place.
- Zipkin is that **one place**: it collects the cards, stores them, and draws the journey as bars so you can see where time went.

Before Zipkin, if a request crossed ten services and took five seconds, each team could only see its own small piece. Nobody could see the whole journey. Zipkin made the whole journey visible — and it was the first open-source tool to do it.

---

## 2. The real definition

**Zipkin** is an open-source distributed tracing system. It collects timing data (spans) from instrumented services, stores the spans, and serves a web UI and an API to search traces and draw them as a waterfall, plus a dependency diagram showing which services call which.

### The short history — the ecosystem story

This history matters, because it explains the tools you already met:

| Year | What happened | Why it matters to you |
|---|---|---|
| 2010 | Google publishes the **Dapper** paper, describing how Google traced requests across its huge systems. | The design everyone copied: trace ID, span ID, parent ID, sampling. |
| 2012 | **Twitter open-sources Zipkin**, built from the Dapper idea for Twitter's own services. | First widely used open-source tracer. Its header format, **B3**, spread everywhere. |
| 2016–2018 | **OpenTracing** (a vendor-neutral tracing API) and Google's **OpenCensus** (traces + metrics) compete. **Jaeger** (Day 42), built at Uber, is open-sourced in 2017. | Too many competing standards. Teams had to pick sides. |
| 2019 | OpenTracing and OpenCensus **merge into OpenTelemetry** (Day 6). | One standard for instrumentation. Backends like Jaeger, Tempo, and Zipkin become interchangeable storage choices. |
| 2020 onward | **Grafana Tempo** (Day 43) and other backends focus on cheap storage; W3C `traceparent` (Day 40) becomes the standard header. | The fight moved from "how do we instrument?" to "how cheaply can we store and search?" |

Today Zipkin is maintained by the **OpenZipkin** community, not Twitter. It is still released and still used — especially in Java/Spring shops, where its instrumentation library **Brave** and Spring's tracing support have deep roots.

The key idea to keep: **OpenTelemetry replaced Zipkin's instrumentation layer, not Zipkin itself.** Zipkin is a backend (collect, store, query, draw). OpenTelemetry is how you produce and move telemetry. They can work together, and in the hands-on part you will see how.

### The parts of Zipkin

A Zipkin setup has four parts:

1. **Instrumentation** — libraries inside your services that create spans and pass the trace context to the next service. For Java this is **Brave**; there are libraries for Go, JavaScript, Python, Ruby, and others. Today, many teams use OpenTelemetry instrumentation and export in Zipkin format instead.
2. **Transport / collector** — how spans reach the server. The common way is HTTP `POST /api/v2/spans` on port **9411**. Kafka, RabbitMQ, ActiveMQ, and gRPC transports also exist for high volume.
3. **Storage** — where spans live. **In-memory** for learning (gone on restart), or **Elasticsearch/OpenSearch** or **Apache Cassandra** for production. MySQL exists as a legacy option.
4. **Query and UI** — the same server on port 9411 serves the web UI and the query API (`/api/v2/traces`, `/api/v2/services`, `/api/v2/dependencies`).

Notice the shape: it is the same shape as Jaeger (Day 42). That is not an accident — Jaeger learned from Zipkin, including accepting Zipkin-format spans so teams could migrate without re-instrumenting.

### B3: Zipkin's header format

When service A calls service B, the trace context must travel with the call (Day 40). Zipkin's format for this is called **B3**. It has two forms:

**Multi-header form** — one header per field:

```http
X-B3-TraceId: 80f198ee56343ba864fe8b2a57d3eff7
X-B3-SpanId: e457b5a2e4d86bd1
X-B3-ParentSpanId: 05e3ac9a4f6e3b90
X-B3-Sampled: 1
```

**Single-header form** — everything in one header:

```http
b3: 80f198ee56343ba864fe8b2a57d3eff7-e457b5a2e4d86bd1-1-05e3ac9a4f6e3b90
```

Read the fields: trace ID (which journey), span ID (which step is calling), parent span ID, and the sampling decision (`1` = keep this trace, `0` = drop it, `d` = debug, always keep).

Compare with the modern standard from Day 40, W3C `traceparent`:

```http
traceparent: 00-80f198ee56343ba864fe8b2a57d3eff7-e457b5a2e4d86bd1-01
```

Same information, different envelope. If a service speaks only B3 and the next speaks only `traceparent`, the trace breaks in the middle — you get two half-traces. This is the number one legacy-tracing bug, and the fix is to configure your instrumentation to send and accept **both** formats during migration. OpenTelemetry propagators can do exactly that.

### The Zipkin span model (v2)

A span sent to Zipkin is JSON with these main fields:

- `traceId` — 32 hex characters (128-bit) or 16 (64-bit, legacy).
- `id` — this span's ID, 16 hex characters.
- `parentId` — the parent span's ID; absent on the root span.
- `name` — operation name, lowercase, like `post /checkout`.
- `timestamp` — start time in **microseconds** since epoch. Note: microseconds, not milliseconds, not nanoseconds. This trips up everyone once.
- `duration` — how long it took, also in **microseconds**.
- `kind` — `SERVER`, `CLIENT`, `PRODUCER`, or `CONSUMER`, when the span is one side of a call.
- `localEndpoint.serviceName` — which service recorded this span. This is what search by service uses.
- `remoteEndpoint.serviceName` — the other side of the call, used to build the dependency diagram.
- `tags` — string key-value pairs, like `"error": "true"` or `"http.status_code": "500"`. All values are strings in Zipkin's model.
- `annotations` — timestamped events inside the span, like `"cache-miss"`.

One Zipkin quirk worth knowing: for an RPC call, the client span and server span can **share the same span ID** (the `shared` flag). This comes from the Dapper model. Jaeger and OpenTelemetry instead give each side its own span ID with a parent-child link. When you migrate data between systems, this difference can make waterfalls look slightly different. It is normal, not data loss.

---

## 3. A real example

A bank runs a Java payment platform built years ago on Spring. Every service uses Brave instrumentation and reports to Zipkin on Elasticsearch. It works. Then the platform team adds new services in Go and Python, instrumented with OpenTelemetry, sending W3C `traceparent` headers.

During an incident, an engineer opens Zipkin and finds the Java half of a slow payment trace — but the trace stops at the boundary where Java calls the new Go fraud-check service. The Go service started a **new** trace, because it did not read the B3 headers, and the Java service did not send `traceparent`.

The fix is not to rip out Zipkin. The fix is propagation configuration:

- The Java services are configured to send **both** B3 and W3C headers (Brave and Spring's Micrometer Tracing support this).
- The Go service accepts both.
- New services export spans via the OpenTelemetry Collector (Day 45), which can receive OTLP and export in Zipkin format to the existing Zipkin server — or later, to Tempo — without any app changes.

Now one trace crosses old and new services in one waterfall. The team keeps Zipkin while it serves them, and the migration to a modern backend becomes a config change in the Collector, not a rewrite of every service. This gradual path is how most real Zipkin estates evolve.

---

## 4. What problem it solves

- **"Where did this request spend its time?"** — the original problem. One waterfall across all services, instead of guessing from separate logs.
- **"Which services actually call each other?"** — the dependency diagram is built from real traces, not from a diagram someone drew once and never updated.
- **"We have legacy services we cannot re-instrument."** — Zipkin format and B3 headers are understood by Jaeger, Tempo, and the OpenTelemetry Collector, so old instrumentation keeps working while you modernize around it.
- **"We need tracing today, simply."** — one Docker container gives you collector, storage (in-memory), API, and UI. For a small team or a learning setup, that simplicity is real value.

---

## 5. When to use it — and when NOT to

**Use Zipkin when:**

- Your estate already runs it and it works — especially Java/Spring with Brave. Do not migrate for fashion.
- You want the simplest possible self-hosted tracing for a small team, a demo, or learning, and in-memory or a small Elasticsearch is enough.
- You need a backend that natively speaks Zipkin format and B3 for legacy clients.

**Think twice when:**

- **You are starting fresh at large scale.** Tempo's object-storage model (Day 43) is far cheaper per trace than Zipkin on Elasticsearch/Cassandra, and Jaeger (Day 42) offers richer search. New greenfield tracing usually lands on Tempo or a managed service.
- **You need rich search over many span attributes.** Zipkin search is service + span name + tags + duration. It does not have a query language like TraceQL.
- **You want metrics and service graphs derived from traces.** That is Tempo's metrics-generator territory; Zipkin's dependency view is simpler and, on Cassandra/Elasticsearch, needs a separate aggregation job to stay fresh.

**Honest trade-offs and limits:**

- **Storage is your bill again.** In-memory loses everything on restart. Production means running Elasticsearch/OpenSearch or Cassandra — the same cost story as Jaeger.
- **No built-in login.** Port 9411 serves ingestion, API, and UI without authentication by default. Keep it on private networks or behind a gateway, exactly like Jaeger and Tempo ports.
- **String-only tags.** Zipkin tag values are strings. Numbers and booleans lose their type, which matters when other systems read the data.
- **B3 is legacy.** New instrumentation should default to W3C `traceparent`, sending B3 only for compatibility with services that still need it.

---

## 6. Technical implementation

We will run Zipkin in Docker, send it a trace in its own v2 JSON format with a small Python script (no extra libraries needed), then query it back with `curl`. You need Docker and Python 3.

### Step 1: Start Zipkin

```bash
docker run -d --name zipkin -p 127.0.0.1:9411:9411 openzipkin/zipkin
```

The `127.0.0.1:` prefix keeps port 9411 on your own machine only — remember, there is no login. This default setup uses in-memory storage: perfect for learning, gone when the container stops. In production you would pin a version tag instead of using the latest image, and set storage, for example `-e STORAGE_TYPE=elasticsearch -e ES_HOSTS=http://elasticsearch:9200`.

Wait a few seconds, then check it answers:

```bash
curl -s http://localhost:9411/health
# {"status":"UP", ...}
```

### Step 2: Send a trace in Zipkin v2 format

Save this as `send_zipkin_trace.py`. It builds the same checkout journey as Days 42–43, but in Zipkin's own JSON shape. Read the field names against the span model above — and note the microseconds.

```python
import json
import secrets
import time
import urllib.request

now_us = int(time.time() * 1_000_000)  # Zipkin wants MICROseconds
trace_id = secrets.token_hex(16)       # 32 hex chars

def span(span_id, parent_id, name, service, start_offset_us, duration_us,
         kind=None, remote=None, tags=None):
    s = {
        "traceId": trace_id,
        "id": span_id,
        "name": name,
        "timestamp": now_us + start_offset_us,
        "duration": duration_us,
        "localEndpoint": {"serviceName": service},
        "tags": tags or {},
    }
    if parent_id:
        s["parentId"] = parent_id
    if kind:
        s["kind"] = kind
    if remote:
        s["remoteEndpoint"] = {"serviceName": remote}
    return s

root = secrets.token_hex(8)   # span IDs are 16 hex chars
auth = secrets.token_hex(8)
pay = secrets.token_hex(8)

spans = [
    span(root, None, "post /checkout", "checkout-demo", 0, 370_000,
         kind="SERVER", tags={"http.method": "POST", "http.status_code": "200"}),
    span(auth, root, "auth.check", "checkout-demo", 10_000, 40_000),
    span(pay, root, "payment.charge", "checkout-demo", 60_000, 280_000,
         kind="CLIENT", remote="payment-service",
         tags={"error": "false"}),
]

req = urllib.request.Request(
    "http://localhost:9411/api/v2/spans",
    data=json.dumps(spans).encode(),
    headers={"Content-Type": "application/json"},
    method="POST",
)
with urllib.request.urlopen(req) as resp:
    print("status:", resp.status)  # 202 = accepted
print("traceId:", trace_id)
```

```bash
python3 send_zipkin_trace.py
# status: 202
# traceId: 80f198ee56343ba864fe8b2a57d3eff7   (yours will differ)
```

`202 Accepted` means Zipkin took the spans. Keep the trace ID it prints.

### Step 3: Query it back

List the services Zipkin knows:

```bash
curl -s http://localhost:9411/api/v2/services
# ["checkout-demo"]
```

Search for recent traces from our service:

```bash
curl -s "http://localhost:9411/api/v2/traces?serviceName=checkout-demo&limit=5" | python3 -m json.tool
```

You get a list of traces; each trace is a list of spans with the fields you sent. Then fetch your exact trace by ID (use the ID from Step 2):

```bash
curl -s http://localhost:9411/api/v2/trace/<traceId> | python3 -m json.tool
```

And the dependency links Zipkin derived from `remoteEndpoint`:

```bash
curl -s "http://localhost:9411/api/v2/dependencies?endTs=$(date +%s)000" | python3 -m json.tool
# [{"parent": "checkout-demo", "child": "payment-service", "callCount": 1, ...}]
```

Note `endTs` is in **milliseconds** here, while span timestamps are microseconds. Zipkin mixes units between APIs — check the unit for every field you touch. That one habit prevents a whole class of "my trace is from 1970 / the year 50000" bugs.

### Step 4: See it in the UI

Open **http://localhost:9411** in your browser. Pick `checkout-demo` as the service, run the search, and click the trace. You will see the same waterfall as Jaeger and Tempo: `post /checkout` on top, `payment.charge` taking most of the time. The **Dependencies** tab shows the `checkout-demo → payment-service` link.

Three backends, three UIs, one reading skill. That is the point of this phase.

### Step 5: The modern bridge — OpenTelemetry in, Zipkin out

Real teams rarely hand-write span JSON. The common modern setup is: services instrumented with OpenTelemetry send OTLP to the **OpenTelemetry Collector** (tomorrow, Day 45), and the Collector exports to Zipkin. The Collector config sketch:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318

exporters:
  zipkin:
    endpoint: http://zipkin:9411/api/v2/spans
    format: json

service:
  pipelines:
    traces:
      receivers: [otlp]
      exporters: [zipkin]
```

The reverse also exists: the Collector has a **zipkin receiver** (listening on 9411, accepting `/api/v2/spans`), so legacy Brave services can report to the Collector unchanged, and the Collector forwards to Tempo or Jaeger. Either direction, the Collector is the translator that lets old and new live together. We build it properly tomorrow.

When you are done: `docker rm -f zipkin` removes the container and its in-memory data.

---

## 7. Key terms

| Term | Meaning |
|---|---|
| **Zipkin** | Open-source distributed tracing system from Twitter (2012), now run by the OpenZipkin community; collector + storage + API + UI on port 9411 |
| **Dapper** | Google's 2010 tracing design paper; the blueprint Zipkin, Jaeger, and others followed |
| **OpenZipkin** | The volunteer community that maintains Zipkin today |
| **Brave** | Zipkin's Java instrumentation library; deeply rooted in Spring ecosystems |
| **B3** | Zipkin's trace-context header format: `X-B3-TraceId` etc., or single `b3:` header. Legacy; W3C `traceparent` is the modern standard |
| **Span model v2** | Zipkin's JSON span format: `traceId`, `id`, `parentId`, microsecond `timestamp`/`duration`, `localEndpoint.serviceName`, string `tags` |
| **Shared span** | Zipkin/Dapper quirk where client and server sides of one call can share a span ID |
| **Dependency diagram** | Service-to-service call graph Zipkin builds from real traces (`remoteEndpoint`) |
| **OpenTracing / OpenCensus** | The two competing standards that merged into OpenTelemetry in 2019 |

---

## 8. Common mistakes

1. **Milliseconds instead of microseconds.** Span `timestamp` and `duration` are microseconds. Send milliseconds and your trace lands in January 1970; send nanoseconds and it lands in the far future. It will not be findable in search either way.
2. **B3 on one side, `traceparent` on the other.** The trace silently breaks at the boundary. During migration, send and accept both formats, then verify one full trace end to end.
3. **Running in-memory storage in production.** It is the default and it loses everything on restart. Production needs Elasticsearch/OpenSearch or Cassandra — and a budget for it.
4. **Exposing port 9411 to the internet.** Ingestion, API, and UI have no login by default. Private network or gateway only; bind to `127.0.0.1` for local work.
5. **Expecting typed tags.** Zipkin tag values are strings. `"http.status_code": "500"`, not `500`. Downstream systems must parse them back.
6. **Ripping out a working Zipkin estate in one big move.** Put the OpenTelemetry Collector in front as translator first; migrate services and backends gradually, with traces flowing the whole time.

---

## 9. Recap

1. Zipkin (Twitter, 2012, from Google's Dapper design) is the original open-source tracer: instrumentation creates spans, the server on port 9411 collects, stores, and draws them, with a dependency diagram from real calls.
2. Its lasting fingerprints are everywhere: the span model, B3 headers (`X-B3-TraceId`…), Brave in Java/Spring, and the collector/storage/UI shape Jaeger and Tempo inherited.
3. The ecosystem story in one line: Dapper → Zipkin → competing standards (OpenTracing, OpenCensus, Jaeger) → merged into OpenTelemetry (2019) → modern backends compete on storage cost (Tempo), while W3C `traceparent` replaced B3.
4. OpenTelemetry replaced Zipkin's instrumentation, not the backend. The Collector bridges both directions: OTLP in → Zipkin format out, or Zipkin format in → Tempo/Jaeger out.
5. Use Zipkin where it already works or where simplicity wins; for fresh large-scale tracing, price Tempo or a managed backend first. Either way, protect port 9411 and mind the microseconds.

**Tomorrow:** Day 45 — OpenTelemetry Collector: the pipeline engine. The translator we sketched today becomes the hero: receive, process, and export telemetry of every kind.
