# Day 43 — Grafana Tempo: Trace Storage at Scale, Cheaply

**In one line:** Grafana Tempo is an open-source tracing backend that stores traces as compact files in cheap object storage (S3, GCS, Azure Blob) instead of an expensive search index — so keeping lots of traces costs much less.

Yesterday (Day 42) we met Jaeger and saw its honest cost: Jaeger itself is free, but the Elasticsearch or Cassandra cluster under it is the bill. Tempo starts from that pain and asks: what if traces did not need a search database at all?

---

## 1. Explain it like I'm five

Think about how you store old photos.

One way is a **fancy album shop**. Every photo gets a card in a big catalog: date, place, people, colors. Finding any photo is fast. But the catalog itself is huge, and you pay for the shop, the shelves, and the staff every month. That is Jaeger on Elasticsearch: a rich index over every span tag.

The other way is **plain boxes in a cheap warehouse**. You pack photos into boxes, write the date range on each box, and stack them. Storage is very cheap. When you want one photo, you go to the right box and look inside. It takes a little more work to find, but you can afford to keep *all* your photos, for years.

Tempo is the warehouse:

- Traces are packed into **blocks** (files) and put in **object storage** — Amazon S3, Google Cloud Storage, or Azure Blob Storage. Object storage is the cheapest durable storage the clouds sell.
- There is **no big index** over every span attribute. That index is the expensive part Tempo refuses to build.
- To find traces, Tempo reads the blocks. The blocks use a smart column format (Apache Parquet, explained below), so reading them is faster than you would expect.

The trade is simple: **cheap storage and long retention, in exchange for search that scans data instead of looking it up in an index.** For most teams, that is a very good trade.

---

## 2. The real definition

**Grafana Tempo** is an open-source distributed tracing backend from Grafana Labs. It receives spans (mostly over OTLP, Day 46), stores them in object storage, and serves them back to Grafana, where you read the same waterfall view you saw in Jaeger. Tempo has no UI of its own — Grafana is the UI. That is by design: Tempo sits next to Prometheus/Mimir (metrics) and Loki (logs) in the Grafana stack, so one Grafana shows all three pillars.

### Why it is cheap: Parquet blocks, no span index

Tempo groups spans into **blocks**. Inside a block, data is stored in **Apache Parquet**, a columnar format. "Columnar" means all values of one field sit together: all service names together, all durations together, all status codes together.

Why does that help? If your query is "spans from `checkout` slower than 2 seconds," Tempo reads only the service-name column and the duration column. It skips everything else. Columns also compress very well, because similar values sit next to each other. So blocks are small, cheap to store, and quick to scan.

Compare with an indexed backend: Elasticsearch builds an index entry for nearly every field of every span, and keeps that index on fast disks, replicated. That is why it costs so much more per trace.

### The parts inside Tempo

Tempo runs as one binary. In **monolithic mode** (single binary, for small setups and learning) all parts run in one process. In **microservices mode** each part scales on its own. Current Tempo (3.x) has these main parts:

| Part | What it does |
|---|---|
| **Distributor** | The front door. Receives spans (OTLP on 4317/4318, plus Jaeger and Zipkin formats), checks limits, and routes them onward by trace ID. |
| **Live-store** | Holds very recent traces (roughly the last 30–60 minutes) so they are searchable within seconds, then cuts them into blocks for object storage. In microservices mode, a Kafka-compatible queue and **block-builders** do the block cutting instead. |
| **Query frontend** | Receives queries from Grafana (port 3200), splits big searches into parallel jobs. |
| **Querier** | Does the actual work: reads recent data from the live-store and older blocks from object storage. |
| **Backend scheduler / worker** | Background housekeeping: merges small blocks into bigger ones (compaction) and deletes blocks past your retention. |
| **Metrics-generator** (optional) | Watches incoming spans and produces Prometheus metrics from them — request rate, errors, duration per service, plus service graphs. More below. |

If you read older Tempo material (2.x), you will see the names **ingester** and **compactor**. Those jobs still exist; Tempo 3.0 reorganized them into the live-store, block-builders, and backend workers. Same idea, new names — check the version on anything you copy.

### Finding traces: TraceQL

Tempo has two ways to get a trace back:

1. **By trace ID** — `GET /api/traces/<traceID>`. This is the fast path, used when a log line or an exemplar (Day 77) hands you the exact ID.
2. **By search, using TraceQL** — Tempo's query language. A TraceQL query describes spans you want, in curly braces:

```traceql
{ resource.service.name = "checkout" && status = error && duration > 1s }
```

Read it as: "find traces that contain a span from the checkout service, with error status, slower than one second." TraceQL can also match the *shape* of a trace — for example, traces where a server span has a failing descendant:

```traceql
{ kind = server } >> { status = error }
```

And TraceQL can compute metrics directly from spans (for example, error rate per service), which is useful for questions you did not plan dashboards for.

Because there is no full index, a TraceQL search **scans blocks** in your time window. A search over the last hour is cheap. A search over 30 days reads a lot of data and is slower and more costly. Time range is your main cost knob — remember that.

### Metrics from traces

The optional **metrics-generator** reads spans as they arrive and writes Prometheus metrics: span metrics (rate, errors, duration histograms per service and operation — the RED method from Day 20) and service-graph metrics (which service calls which, with latency and errors). These go to Prometheus or Mimir by remote write, and Grafana draws service graphs and dashboards from them.

One honest warning, same as sampling (Day 41): if you sample away 90% of traces before Tempo, the metrics-generator only sees 10%. Its counts are then 10% of reality unless you correct for the sampling rate. Decide sampling and metrics together, not separately.

---

## 3. A real example

A platform team runs 200 microservices. They sample traces at 10% and still produce about 2 TB of trace data a month. On an indexed backend, that means a large Elasticsearch cluster with fast disks — the tracing bill rivals the compute bill, so retention is cut to 3 days. When a customer reports a slow checkout from last week, the trace is already gone.

They move to Tempo on S3. The same traces, compressed into Parquet blocks in object storage, cost a small fraction of the indexed cluster. Now they can afford two things they could not before:

- **Longer retention** — 30 days instead of 3, so last week's incident is still readable.
- **Higher sampling** — or even keeping all error traces, because storing them is cheap.

During the next incident, an engineer opens Grafana, picks the Tempo data source, and runs:

```traceql
{ resource.service.name = "checkout" && duration > 2s }
```

over the last hour. Slow traces appear, she opens one, and the waterfall shows the time inside a payment call — the same reading skill as Day 42. The difference is not the waterfall. The difference is that the trace still exists, and keeping it did not hurt.

---

## 4. What problem it solves

- **"Tracing storage costs too much."** Object storage plus Parquet compression makes per-trace cost far lower than an indexed cluster.
- **"We delete traces before we need them."** Cheap storage buys long retention, so old incidents stay debuggable.
- **"Sampling throws away the interesting traces."** When storage is cheap, you can sample less aggressively and keep more errors.
- **"Our signals live in five tools."** Tempo lives inside Grafana next to metrics and logs, so you jump from a dashboard spike to a log line to a trace in one place (correlation, Day 36).
- **"We want RED metrics and service graphs without extra instrumentation."** The metrics-generator derives them from spans you already send.

---

## 5. When to use it — and when NOT to

**Use Tempo when:**

- Trace volume is high and storage cost or retention is your pain.
- Your team already uses Grafana for metrics and logs, and wants traces in the same pane.
- You are happy searching with TraceQL and by trace ID, and your searches mostly cover recent time windows.

**Think twice when:**

- **You need rich, fast search over arbitrary span tags across long periods.** That is what an index (Jaeger on Elasticsearch/OpenSearch) is for. Tempo scans; wide scans are slow.
- **You do not use Grafana.** Tempo has no UI of its own. Without Grafana, you are reading JSON from the API.
- **Your volume is tiny.** A managed tracing service, or Jaeger all-in-one for a small team, may be simpler than operating Tempo plus object storage.

**Honest trade-offs and limits:**

- **Search cost grows with time range.** Narrow windows are fast; month-wide TraceQL searches read many blocks. Teach your team to start narrow.
- **Local disk storage is for learning only.** Tempo can store blocks on a local filesystem, but production belongs on S3/GCS/Azure Blob. A single node's disk is not durable or shared.
- **No built-in user login.** Like Jaeger, Tempo's ports (3200 for queries, 4317/4318 for ingestion) do not ask who you are. Keep them on private networks; Grafana provides the login for readers. Multi-tenancy exists, but it trusts a tenant header set by your gateway — it is not authentication by itself.
- **Retention is still your decision.** Tempo deletes blocks past the retention you configure (the default is 14 days). Cheap storage makes long retention possible, not automatic.
- **Version matters.** Tempo 3.x reorganized the write path (live-store, block-builders, Kafka in microservices mode). Old 2.x configs and blog posts will mislead you. Start from the docs for your version.

---

## 6. Technical implementation

We will run Tempo and Grafana with Docker Compose, send the same demo trace as Day 42, then find it with TraceQL — first with `curl`, then in Grafana. You need Docker with the Compose plugin, and Python 3.

### Step 1: Write the Tempo config

Save this as `tempo.yaml`. It is the minimal monolithic setup: OTLP receivers on, blocks on local disk (learning only, as warned above).

```yaml
stream_over_http_enabled: true

server:
  http_listen_port: 3200

distributor:
  receivers:
    otlp:
      protocols:
        grpc:
          endpoint: "0.0.0.0:4317"
        http:
          endpoint: "0.0.0.0:4318"

storage:
  trace:
    backend: local
    wal:
      path: /tmp/tempo/wal
    local:
      path: /tmp/tempo/blocks

usage_report:
  reporting_enabled: false
```

Read it top to bottom: the query API listens on `3200`; spans arrive on `4317` (gRPC) and `4318` (HTTP); blocks and the write-ahead log live under `/tmp/tempo`. In production, `backend: local` becomes `backend: s3` (or `gcs` / `azure`) with a bucket name — the rest of the shape stays similar.

### Step 2: Start Tempo and Grafana

Save this as `docker-compose.yaml` next to `tempo.yaml`:

```yaml
services:
  tempo:
    image: grafana/tempo:latest
    command: ["-config.file=/etc/tempo.yaml"]
    volumes:
      - ./tempo.yaml:/etc/tempo.yaml
      - tempo-data:/tmp/tempo
    ports:
      - "127.0.0.1:3200:3200"
      - "127.0.0.1:4317:4317"
      - "127.0.0.1:4318:4318"

  grafana:
    image: grafana/grafana:latest
    ports:
      - "127.0.0.1:3000:3000"

volumes:
  tempo-data:
```

The `127.0.0.1:` prefixes keep every port on your own machine only — none of these services should face the internet without auth in front. In production, pin image versions instead of `latest`.

```bash
docker compose up -d
curl -s http://localhost:3200/ready
# ready
```

Wait until `/ready` answers before sending traces; Tempo needs a few seconds to start.

### Step 3: Send a trace

Reuse yesterday's `send_trace.py` exactly as it is — same OTLP HTTP endpoint, `http://localhost:4318/v1/traces`, same `checkout-demo` service. That is the portability point from Day 42 in action: your instrumentation does not know or care whether Jaeger or Tempo is listening.

```bash
pip install opentelemetry-sdk opentelemetry-exporter-otlp-proto-http
python send_trace.py
python send_trace.py
python send_trace.py
# trace sent
```

### Step 4: Find it with TraceQL and curl

Search for spans from our demo service. Note the query parameter is `q`, and `--data-urlencode` handles the braces and spaces for you:

```bash
curl -G -s http://localhost:3200/api/search \
  --data-urlencode 'q={ resource.service.name = "checkout-demo" }' | jq
```

You should get JSON with a `traces` list: each entry has a `traceID`, the root service and operation name, and `durationMs` (about 370). Now narrow it the way you would in an incident — only slow payment spans:

```bash
curl -G -s http://localhost:3200/api/search \
  --data-urlencode 'q={ name = "payment.charge" && duration > 200ms }' | jq '.traces[].traceID'
```

Then fetch one full trace by ID, using an ID from the output:

```bash
curl -s http://localhost:3200/api/traces/<traceID> | jq '.batches[].scopeSpans[].spans[].name'
# "POST /checkout"
# "auth.check"
# "payment.charge"
# "email.send"
```

That is the two query shapes from the theory part: search to *find* trace IDs, lookup to *read* one trace. If search returns nothing, wait a few seconds and retry — recent traces are served from the live-store, but give Tempo a moment after startup. Also check the service name spelling; TraceQL matches attribute values exactly.

### Step 5: See it in Grafana

1. Open **http://localhost:3000** and sign in with `admin` / `admin` (Grafana will ask you to set a new password).
2. Go to **Connections → Data sources → Add data source → Tempo**.
3. Set the URL to `http://tempo:3200` — inside the Compose network, Grafana reaches Tempo by its service name, not `localhost`. Save and test.
4. Go to **Explore**, choose the Tempo data source, and run the same TraceQL:

```traceql
{ resource.service.name = "checkout-demo" }
```

5. Click a trace. The waterfall is the same one you read in Jaeger: `POST /checkout` on top, `payment.charge` taking most of the time, tags on each span.

### Step 6: What production adds (sketch)

Two config additions matter most, and both need care:

**Object storage** replaces the local backend:

```yaml
storage:
  trace:
    backend: s3
    s3:
      bucket: my-tempo-traces
      endpoint: s3.us-east-1.amazonaws.com
    wal:
      path: /tmp/tempo/wal
```

Prefer cloud IAM roles over static access keys in the config file. Exact fields differ per cloud — follow the storage docs for your provider and Tempo version.

**Metrics-generator** derives RED metrics and service graphs, remote-written to Prometheus/Mimir:

```yaml
metrics_generator:
  storage:
    path: /tmp/tempo/generator/wal
    remote_write:
      - url: http://prometheus:9090/api/v1/write
        send_exemplars: true

overrides:
  defaults:
    metrics_generator:
      processors: [service-graphs, span-metrics]
```

Remember the sampling warning: these metrics count only the traces Tempo receives. And set retention deliberately instead of accepting the 14-day default by accident.

When you are done: `docker compose down -v` removes the containers and the demo data.

---

## 7. Key terms

| Term | Meaning |
|---|---|
| **Tempo** | Grafana Labs' open-source tracing backend; stores traces in object storage, queried through Grafana |
| **Object storage** | Cheap, durable cloud file storage: S3, GCS, Azure Blob. Tempo's production home for trace blocks |
| **Block** | A file holding many traces, in Apache Parquet format |
| **Parquet** | Columnar file format: values of one field stored together, so queries read only needed columns and compression is strong |
| **TraceQL** | Tempo's query language: `{ ... }` selects spans by attributes, duration, status, and trace shape |
| **Distributor** | Tempo's front door: receives spans, routes them by trace ID |
| **Live-store** | Holds recent traces for fast search, then cuts blocks (Tempo 3.x; older docs say ingester) |
| **Query frontend / querier** | Split and execute TraceQL searches across live-store and stored blocks |
| **Metrics-generator** | Optional part that derives RED span metrics and service graphs, remote-written to Prometheus/Mimir |
| **Monolithic mode** | All Tempo parts in one process; for learning and small setups. Microservices mode scales parts separately |
| **Retention** | How long blocks are kept before deletion; default 14 days, your job to set |

---

## 8. Common mistakes

1. **Running local-disk storage in production.** `backend: local` is for laptops and evaluation. Production traces belong in object storage, or one dead disk takes your history with it.
2. **Searching 30 days when you mean 1 hour.** TraceQL scans blocks; wide windows are slow and expensive. Start narrow, widen only if needed.
3. **Copying Tempo 2.x configs into 3.x.** Ingester/compactor-era YAML and blog posts do not match the current architecture. Check versions before you paste.
4. **Forgetting the sampling effect on metrics.** Span metrics and service graphs count received traces only. Sample at 10% and your "request rate" is off by 10× unless you account for it.
5. **Exposing ports 3200/4317/4318 without protection.** Query and ingestion ports have no login. Private network, gateway, or localhost binding — never the open internet.
6. **Expecting a Tempo UI.** There is none; Grafana is the UI. Budget for running Grafana (you probably already do) and add Tempo as a data source.

---

## 9. Recap

1. Tempo is a tracing backend built for cheap storage: traces become Parquet blocks in object storage (S3/GCS/Azure), with no expensive per-span index.
2. Columnar blocks compress well and let TraceQL read only the columns a query needs — search scans data, so time range is the main cost knob.
3. The parts: distributor receives, live-store (or Kafka + block-builders) cuts blocks, query frontend and queriers search, backend workers compact and enforce retention, metrics-generator optionally derives RED metrics and service graphs.
4. Two query shapes: by trace ID (fast lookup, from logs/exemplars) and TraceQL search (find traces by service, status, duration, or shape) — read in Grafana's waterfall.
5. Trade honestly: Tempo wins on cost and retention inside the Grafana stack; an indexed backend wins on rich tag search over long periods. Protect the ports either way.

**Tomorrow:** Day 44 — Zipkin and the tracing ecosystem story. The original open-source tracer that started this whole family tree, and how Jaeger, Tempo, and OpenTelemetry grew from it.
