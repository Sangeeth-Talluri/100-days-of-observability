# Day 29 — Loki: Log Aggregation, the Prometheus Way

**In one line:** Loki is a log backend that indexes only a small set of labels — like Prometheus does for metrics — and stores the log lines themselves as compressed chunks in cheap object storage, so keeping logs costs much less than full-text indexing every word.

---

## 1. Explain it like I'm five

Imagine a huge warehouse full of boxes. Each box holds many letters (your log lines).

One kind of warehouse writes **every word of every letter** into a giant card catalog. Searching is very fast. But the catalog becomes almost as big as the letters themselves, and keeping it up to date is expensive.

Loki does something smarter. It puts a **label on the outside of each box**: "checkout service, production, payments." The catalog only lists the box labels and where each box sits. When you search, Loki first finds the right boxes using the labels, then opens only those boxes and reads the letters inside to find your word.

- The **box label** is a set of **labels** like `{service="checkout", env="prod"}`.
- All letters in boxes with the same label are one **stream**.
- Each sealed box is a **chunk** — compressed log lines for one stream over a time range.
- The **catalog** is the **index**: labels → which chunks, for which times.
- The warehouse shelves are **object storage** (S3, GCS, Azure Blob) — cheap and almost endless.

The trade is clear: the catalog stays tiny and cheap, but searching means opening boxes. So you must first narrow down *which* boxes — that is what labels are for.

---

## 2. The real definition

**Grafana Loki** is an open-source, horizontally scalable, multi-tenant log aggregation system from Grafana Labs. It is the "sink" from yesterday's architecture (Day 28): agents like Grafana Alloy, Fluent Bit, or the OpenTelemetry Collector push logs to it, and you query it from Grafana (or its HTTP API) using **LogQL**, a query language modeled on PromQL (Day 31).

Three design choices define Loki:

### Choice 1 — Index labels, not log content

The content of a log line is **not indexed**. Log entries are grouped into **streams**, and each stream is one unique combination of label values:

```text
{service="checkout", env="prod", namespace="payments"}   <- one stream
{service="checkout", env="staging", namespace="payments"} <- a different stream
```

Change one label value and you have created a new stream. This is exactly the Prometheus model from Day 11, applied to logs instead of metric samples — hence "the Prometheus way." The same label names (`service`, `env`, `namespace`) can describe both your metrics and your logs, which makes jumping from a metric spike to the matching logs natural.

Because labels define streams, **label cardinality is everything** (Day 10). Good labels are few and bounded: `service`, `env`, `cluster`, `namespace`, `app`, `job`. Bad labels have endless values: `user_id`, `trace_id`, `order_id`, IP addresses, timestamps. Every new value creates a new stream, a bigger index, and many tiny chunks — Loki gets slow and expensive. High-cardinality values belong inside the log line (Day 27) or in **structured metadata** (below), never in labels.

### Choice 2 — Chunks + a small index, both in object storage

Loki stores two kinds of files, both in one object storage backend (S3, GCS, Azure Blob, or local filesystem for small setups):

- **Chunks** — the log lines of one stream for a time range, compressed. This is almost all of your bytes, and object storage is the cheapest place to keep bytes.
- **Index** — a table of contents: for a set of labels and a time range, which chunks hold the data. Loki's index format is **TSDB**, borrowed from Prometheus, shipped to the same object storage by the "index shipper."

No big local disks, no index that rivals the data in size. That is the whole cost story: you pay object-storage prices for the bulk of the data and run relatively small compute in front of it.

### Choice 3 — One binary, many components, three deployment modes

All Loki components compile into a single binary (or Docker image); a `-target` flag decides which components a process runs:

- **Monolithic** — everything in one process. Perfect for learning, small teams, and today's hands-on.
- **HA monolithic** — several all-in-one replicas with shared storage, for availability without microservice complexity.
- **Microservices** — components scaled separately, for large installations.

The main components, in the order data flows:

| Component | Job |
|---|---|
| **Distributor** | Front door for writes. Receives pushed streams over HTTP, validates them, enforces per-tenant limits, hashes each stream to pick its ingesters. |
| **Ingester** | Builds chunks in memory per stream, protects them with a write-ahead log (WAL), flushes finished chunks + index entries to object storage, and serves recent data to queries. |
| **Query frontend / scheduler** | Receive LogQL queries, split them into smaller pieces (by time, by shard), queue and cache. |
| **Querier** | Executes LogQL: asks ingesters for recent data and object storage for older chunks, deduplicates, returns results. |
| **Compactor** | Maintains the index in object storage and enforces **retention** (deleting data older than your policy). |
| **Ruler** | Evaluates alerting/recording rules over logs (Day 38) and sends alerts to Alertmanager (Day 19). |

**Write path:** agent pushes streams → distributor hashes each stream → ingesters (replicated, quorum-acknowledged) append lines to the stream's chunk → chunks flush to object storage.

**Read path:** Grafana sends LogQL → frontend splits it → queriers check ingesters for fresh lines and use the index to find and download only the matching chunks → results are merged and deduplicated.

**Multi-tenancy:** with `auth_enabled: true`, every request carries an `X-Scope-OrgID` header naming the tenant, and data is partitioned by tenant. Loki itself does not do user authentication — you put a reverse proxy (NGINX, Envoy) or Grafana in front for that. Remember this before exposing port 3100 anywhere.

**Structured metadata** (since Loki 3.0) is the escape hatch for high-cardinality values: key-value pairs attached to each log line (like `trace_id`) that you can filter on, without creating new streams or touching the index. Labels for what you *always* filter on; structured metadata or parsed fields for everything else.

---

## 3. A real example

Same incident as yesterday: checkout is failing payments in production. Your agents ship every pod's logs to Loki with labels `{service, env, namespace}` — and nothing else. The `order_id` and `trace_id` stay inside the JSON log lines.

In Grafana Explore, you run (Day 31 teaches the syntax properly):

```logql
{service="checkout", env="prod"} |= "payment_failed"
```

What Loki does: the index finds the chunks for that one stream in your time window — maybe a few dozen compressed chunks out of millions. Queriers download those, decompress, and scan the lines for `payment_failed`. You get the failures in seconds, and the storage bill behind it is mostly S3-priced compressed text.

Now imagine someone had added `pod` and `order_id` as labels "to make searching easier." Every pod restart and every order would create new streams — millions of streams, a bloated index, and thousands of tiny half-empty chunks. Ingestion slows, queries slow, costs climb. Same Loki, same logs — the labels decided everything. This is the single most common way teams hurt themselves with Loki.

---

## 4. What problem does it solve?

1. **Log storage cost.** Full-text indexing every word (the Elasticsearch model, Day 32) is powerful but the index is big and the cluster is hungry. Loki's label-only index + compressed chunks in object storage is dramatically cheaper for the common case: "show me this service's logs around this time, containing this text."
2. **Prometheus-shaped operations.** Same labels, same query style (LogQL ≈ PromQL), same Grafana. If you run Prometheus (Days 13–25), Loki feels familiar on day one, and metrics + logs sit side by side in one pane.
3. **Kubernetes-native fit.** Labels map cleanly to namespace/service/env; agents (Alloy, Day 30) discover pods and stamp labels automatically. No per-app schema to design before you can ship logs.
4. **Scale without local-disk pain.** Stateless-ish compute in front of object storage: add distributors/queriers for throughput, ingesters for write volume; retention is a policy, not a disk-full emergency.
5. **Multi-tenancy.** One Loki can serve many teams with isolated data and per-tenant limits — useful for platform teams (Day 90).

---

## 5. When to use it — and when NOT to

**Use Loki when:** you already run (or plan) Prometheus + Grafana; your main questions start from a service/environment/time window; log volume is large and retention cost matters; you want a self-hosted backend you can start monolithic and scale later. It is the default sink choice for the Grafana stack.

**Honest trade-offs — think twice when:**

- **Your main search is "find this one ID anywhere."** Hunting a single `trace_id` or `order_id` across all services and all time, with no label narrowing, means scanning many chunks. Structured metadata and narrow time windows help a lot, but a full-text engine (Day 32) is built for exactly this. (Loki is adding an experimental full-text index for this case; it is not the default path today.)
- **You need rich analytics over log fields** — aggregations, joins, dashboards over parsed fields as a primary use. LogQL can count and aggregate (Day 31), but heavy field analytics is Elasticsearch/OpenSearch or a warehouse's home turf.
- **Nobody will own label discipline.** Loki rewards few, bounded labels and punishes the opposite. If every team ships arbitrary labels, you will pay for it in streams and tiny chunks. Set a label standard (service/env/namespace/cluster) and enforce it in the agent config.
- **You cannot run object storage well.** Production Loki wants S3/GCS/Azure Blob (or a compatible store) plus backups/retention thought through. Filesystem mode is for learning and small single-node setups.
- **You want zero operations.** A managed log service (CloudWatch, Cloud Logging, Azure Log Analytics — Days 61–68) or Grafana Cloud Logs removes the running-it part, at per-GB prices.

---

## 6. Hands-on: run Loki, push a log line, query it back

You will run Loki in monolithic mode with Docker, push two log lines with `curl`, and read them back with the HTTP API — no agent, no Grafana needed. This is the write path and read path with your own hands.

### Step 1 — Minimal config

Save as `loki-config.yaml`. This is the official local/filesystem shape, trimmed: single tenant (`auth_enabled: false` — learning only, never expose this), TSDB index, chunks on local disk.

```yaml
auth_enabled: false

server:
  http_listen_port: 3100

common:
  instance_addr: 127.0.0.1
  path_prefix: /loki
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory
  storage:
    filesystem:
      chunks_directory: /loki/chunks
      rules_directory: /loki/rules

schema_config:
  configs:
    - from: 2020-10-24
      store: tsdb
      object_store: filesystem
      schema: v13
      index:
        prefix: index_
        period: 24h
```

Read it top to bottom: no auth, listen on 3100, one replica with an in-memory ring (monolithic mode), filesystem storage under `/loki`, and the TSDB index schema. In production, `filesystem` becomes `s3`/`gcs`/`azure` and the ring becomes a real distributed store — the shape stays the same.

### Step 2 — Start it

```bash
docker run --rm --name loki \
  -v "$PWD/loki-config.yaml:/etc/loki/loki-config.yaml:ro" \
  -p 127.0.0.1:3100:3100 \
  grafana/loki:3.7.11 \
  -config.file=/etc/loki/loki-config.yaml
```

Note `127.0.0.1:3100` — with auth disabled, Loki must only be reachable from your own machine. In a second terminal, wait for readiness:

```bash
curl -s http://localhost:3100/ready
# Loki is ready   (HTTP 200; until then you get 503)
```

### Step 3 — Push two log lines

Loki's push API is `POST /loki/api/v1/push`. With `Content-Type: application/json`, the body is a list of streams: labels in `stream`, and `values` as `[ "<unix-nanoseconds-as-string>", "<log line>" ]` pairs. Timestamps are **nanoseconds, as strings** — the classic first mistake is sending seconds or a number.

```bash
TS=$(date +%s%N)   # GNU date (Linux). On macOS: TS=$(python3 -c 'import time; print(time.time_ns())')
curl -s -X POST http://localhost:3100/loki/api/v1/push \
  -H "Content-Type: application/json" \
  --data-raw "{\"streams\":[{\"stream\":{\"service\":\"checkout\",\"env\":\"prod\"},\"values\":[[\"$TS\",\"level=INFO event=order_placed order_id=ord_1\"],[\"$((TS+1000000000))\",\"level=ERROR event=payment_failed order_id=ord_2\"]]}]}" \
  -w "\nHTTP %{http_code}\n"
# HTTP 204  <- success, no body
```

You just created one stream — `{service="checkout", env="prod"}` — with two lines. Notice `order_id` is *inside* the line, not a label. That is the discipline from Section 2, in action.

### Step 4 — Query it back

`GET /loki/api/v1/query_range` runs a LogQL query over a time range. Ask for the stream, filtered to the error line:

```bash
curl -s -G http://localhost:3100/loki/api/v1/query_range \
  --data-urlencode 'query={service="checkout", env="prod"} |= "payment_failed"' \
  --data-urlencode 'limit=10' | python3 -m json.tool
```

What to look for: `"status": "success"`, `resultType: "streams"`, and one result whose `stream` is your label set and whose `values` contain the `payment_failed` line with its nanosecond timestamp. The response also carries `stats` — including how many bytes Loki processed. That number is the chunk-scanning cost made visible; watch it grow when you query without labels or over long ranges.

Two more quick checks:

```bash
# Which label names exist?
curl -s http://localhost:3100/loki/api/v1/labels | python3 -m json.tool
# -> data: ["env", "service"]

# Error-rate style query: count matching lines per minute (LogQL metric query)
curl -s -G http://localhost:3100/loki/api/v1/query \
  --data-urlencode 'query=sum(count_over_time({service="checkout"} |= "payment_failed" [5m]))' \
  | python3 -m json.tool
```

That last one is the Prometheus way in miniature: logs in, a metric out — the basis of log-based alerting (Day 38).

### Step 5 — Break the label rule (safely, locally)

Push one line with a high-cardinality label and see the stream count grow:

```bash
TS=$(date +%s%N)
curl -s -X POST http://localhost:3100/loki/api/v1/push \
  -H "Content-Type: application/json" \
  --data-raw "{\"streams\":[{\"stream\":{\"service\":\"checkout\",\"env\":\"prod\",\"order_id\":\"ord_999\"},\"values\":[[\"$TS\",\"level=INFO event=order_placed\"]]}]}" \
  -w "\nHTTP %{http_code}\n"

curl -s -G http://localhost:3100/loki/api/v1/series \
  --data-urlencode 'match[]={service="checkout"}' | python3 -m json.tool
```

Now there are **two** streams for checkout — the good one and the `order_id` one. One order did that. A million orders would make a million streams. Delete the container (`Ctrl-C`, it was `--rm`) and the lesson stays: labels are the index, so labels are the budget.

**Where Grafana fits:** in real use you add Loki as a Grafana data source (URL `http://localhost:3100`) and query in Explore with the same LogQL. The API you just used is what Grafana calls under the hood.

---

## 7. Key terms from today

- **Loki** — Grafana Labs' log aggregation backend: label-indexed streams, compressed chunks in object storage, LogQL queries, Prometheus-style operations.
- **Stream** — all log lines sharing one unique set of label values. One label value changes → a new stream.
- **Chunk** — a compressed container of one stream's log lines for a time range; the bulk of Loki's stored bytes, kept in object storage.
- **Index (TSDB)** — the small table of contents mapping label sets + time ranges to chunks. Labels are indexed; log content is not.
- **Distributor / Ingester / Querier** — write front door / chunk builder + recent-data holder / LogQL executor. Plus query frontend, compactor (retention), and ruler (alerts).
- **Structured metadata** — per-line key-values (e.g. `trace_id`) you can filter on without creating streams; the home for high-cardinality values.
- **LogQL** — Loki's query language, modeled on PromQL: label selector first, then line filters and parsers (Day 31).
- **Tenant (`X-Scope-OrgID`)** — the isolation unit in multi-tenant mode; authentication itself lives in a proxy/Grafana in front of Loki.

---

## 8. Common mistakes

1. **High-cardinality labels.** `user_id`, `trace_id`, `order_id`, pod name, IP as labels → stream explosion, huge index, tiny chunks, slow everything. Keep labels few and bounded (service/env/namespace/cluster); put IDs in the line or structured metadata.
2. **Querying with no label selector.** `{}` or a selector matching everything over a long range forces Loki to scan enormous numbers of chunks. Always start from the narrowest labels you have, then filter lines.
3. **Exposing Loki with `auth_enabled: false`.** Single-tenant Loki has no built-in user auth. Bind to localhost for learning; in production put a proxy/Grafana in front and use tenants. An open Loki is an open log database — read *and* write.
4. **Filesystem storage in production.** Local disk chunks die with the node and do not scale. Production means object storage (S3/GCS/Azure) for chunks + index, with retention set on purpose via the compactor.
5. **Expecting full-text search behavior.** Loki scans the chunks your labels select; it does not index every word. Design queries label-first, keep time ranges sane, and choose a full-text engine (Day 32) if ID-hunting across everything is your main job.
6. **Pushing with wrong timestamps.** The JSON push API wants nanosecond timestamps **as strings**. Seconds, milliseconds, or numbers get you 400 errors or lines silently placed in 1970.

---

## 9. Recap — the 5 things to remember

1. **Loki indexes labels, not log content** — the Prometheus model for logs. Streams are defined by label sets; lines live compressed in chunks.
2. **Chunks + a small TSDB index in object storage** is the cost trick: bulk bytes at object-storage prices, small compute in front.
3. **Label discipline decides success:** few, bounded labels (service/env/namespace); IDs go in the line or structured metadata, never in labels.
4. **One binary, three modes** — monolithic to learn/start, HA monolithic, then microservices (distributor → ingester → storage; frontend → querier for reads).
5. **Query label-first with LogQL**, keep ranges narrow, and never expose an unauthenticated Loki. Retention and tenants are production settings, not afterthoughts.

**Tomorrow — Day 30:** Collecting logs with Promtail and Grafana Alloy — the agents that discover your pods, stamp the labels, and push streams into Loki.

---

*Sources checked for this lesson: Grafana Loki documentation — architecture (single binary, `-target`, monolithic/HA/microservices modes, distributor→ingester write path, frontend→querier read path, index + chunks in object storage, TSDB index, multi-tenancy via `X-Scope-OrgID`), labels/cardinality guidance (content not indexed, streams defined by label sets, low-cardinality labels, structured metadata for high-cardinality values, default 15 index labels), HTTP API (`POST /loki/api/v1/push` JSON format with nanosecond string timestamps and structured metadata, `GET /loki/api/v1/query_range`, `/query`, `/labels`, `/series`, `/ready`; authentication out of scope for the API itself), and the official local filesystem configuration example (TSDB schema v13). Latest stable release at writing: Loki 3.7.11 (2026-11-27); 4.0 was still in release candidates.*
