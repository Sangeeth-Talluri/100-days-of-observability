# Day 45 — OpenTelemetry Collector: the Pipeline Engine

**In one line:** The OpenTelemetry Collector is one small program that sits between your services and your observability backends — it receives telemetry in many formats, cleans, filters, samples, and enriches it, then sends each signal to the right place, so your apps never need to know where telemetry finally lives.

Yesterday (Day 44) we kept meeting a translator: OTLP in, Zipkin format out; Zipkin format in, Tempo out. Today that translator is the hero. If you learn only one piece of OpenTelemetry deeply, learn this one — in most real platforms, the Collector *is* the telemetry pipeline.

---

## 1. Explain it like I'm five

Imagine a big post office sorting room.

Letters arrive from everywhere. Some are in blue envelopes, some in brown boxes, some are postcards. The sorting room does four jobs:

1. **Receive** — take in everything that arrives, whatever shape it is.
2. **Check and fix** — read the address, stamp the city name on letters that forgot it, throw away junk mail, and remove private notes that should never leave the building.
3. **Bundle** — pack letters going to the same city into one bag, instead of sending one truck per letter.
4. **Send** — each bag goes to its city. One letter can even be copied to two cities.

Your services are the people writing letters. Tempo, Loki, Prometheus, and vendor clouds are the cities. The Collector is the sorting room in the middle.

Why not let every person drive their own letters to every city? Because then every service needs every city's address, every password, and every rule. Change a city, and you must visit every writer. With a sorting room, writers learn one address — the Collector — and all the rules live in one place.

---

## 2. The real definition

**The OpenTelemetry Collector** is a vendor-neutral, open-source program (written in Go) that receives, processes, and exports telemetry: traces, metrics, and logs. You configure it with one YAML file. It does not store telemetry for querying — it is a pipeline, not a backend. Storage and search belong to systems like Tempo (Day 43), Loki (Day 29), Prometheus (Day 13), Jaeger (Day 42), Zipkin (Day 44), or a vendor cloud.

### The five kinds of components

Everything in a Collector config is one of five component kinds:

| Kind | Job | Examples you will meet |
|---|---|---|
| **Receiver** | How data gets **in**. Listens on a port, scrapes a target, or tails a file. | `otlp` (gRPC 4317, HTTP 4318), `zipkin` (9411), `jaeger`, `prometheus` (scrapes), `filelog` (tails log files), `host_metrics` |
| **Processor** | What happens **in the middle**, in order: protect, drop, change, enrich, batch. | `memory_limiter`, `filter`, `transform`, `resource`, `k8sattributes`, `tail_sampling`, `batch` |
| **Exporter** | How data gets **out** to a backend. | `otlp_grpc`, `otlp_http`, `debug` (prints to the Collector's own log), `prometheus_remote_write`, `zipkin`, `file`, vendor exporters |
| **Connector** | The end of one pipeline **and** the start of another. Turns one signal into another. | `span_metrics` (traces in → RED metrics out), `routing` |
| **Extension** | Extra ability for the Collector itself; does not touch telemetry. | `health_check` (port 13133), `pprof`, authentication extensions, `file_storage` |

### Pipelines: the wiring

Defining a component does **not** turn it on. A component runs only when the `service` section wires it into a **pipeline**. This is the number one beginner trap, so say it plainly:

> Top sections **define**. The `service` section **enables**.

A pipeline is one path for one signal type — `traces`, `metrics`, or `logs`:

```yaml
service:
  pipelines:
    traces:
      receivers: [otlp, zipkin]          # two doors in
      processors: [memory_limiter, batch] # in this exact order
      exporters: [otlp_grpc/tempo, debug] # fan-out: each gets a copy
```

Rules that matter:

- **Processor order is real.** Data flows left to right. `memory_limiter` goes first (protect the process before anything buffers data), then processors that drop data (filters, samplers — do not pay to enrich data you will throw away), then processors that change or enrich, then `batch` last. In newer Collector versions, batching is moving into each exporter's `sending_queue.batch` settings and the `batch` processor is being phased out — check your version's docs before copying any config, including this one.
- **Fan-out is free.** List two exporters and both receive a copy. This is how you send traces to Tempo *and* keep a `debug` copy while learning, or dual-write during a backend migration.
- **Named instances** use `type/name`: `otlp_grpc/tempo` and `otlp_grpc/vendor` are two exporters of the same type with different endpoints. Pipelines can be named too: `traces`, `traces/2`.
- **A receiver in two pipelines** sends the same data down both paths — for example, full traces to one backend and a sampled copy to another.
- **Connectors join pipelines.** A connector listed as an exporter in the traces pipeline and as a receiver in the metrics pipeline converts spans into metrics (the `span_metrics` connector does exactly this, giving you request-rate/error/duration metrics from traces).

### Distributions: core, contrib, and custom

The Collector is not one fixed binary. It is built from components, and you pick a **distribution**:

- **Core** (`otel/opentelemetry-collector`, binary `otelcol`) — a small, stable set: OTLP receiver/exporters, `debug`, `memory_limiter`, `batch`, and a few others.
- **Contrib** (`otel/opentelemetry-collector-contrib`, binary `otelcol-contrib`) — core plus the large community component library: `zipkin`, `jaeger`, `prometheus`, `filelog`, `k8sattributes`, `tail_sampling`, `load_balancing`, cloud exporters, and hundreds more. Most teams start here.
- **Vendor distributions** — for example AWS's ADOT (Day 63) or a vendor's own build, pre-wired for their cloud.
- **Custom builds** — the OpenTelemetry Collector Builder (`ocb`) compiles a binary with only the components you list. Smaller binary, smaller attack surface, but now *you* own the build.

One naming warning, because it confuses everyone reading older blogs: since Collector **v0.144.0**, the OTLP exporters are named **`otlp_grpc`** and **`otlp_http`** (they were `otlp` and `otlphttp`; the old names still load as deprecated aliases). The OTLP **receiver** kept the name `otlp`. So `receivers: [otlp]` with `exporters: [otlp_grpc]` is correct, modern config.

### Where the Collector runs: agent, gateway, or both

The same binary plays three roles:

1. **Agent** — one Collector close to the apps: a sidecar container, a DaemonSet pod on every Kubernetes node, or a daemon on each VM. Apps send to `localhost` (or the node IP), which is fast and never crosses the network. The agent adds local facts (host, pod, namespace via `k8sattributes`), tails container log files with `filelog`, and scrapes local Prometheus endpoints.
2. **Gateway** — a central, scaled tier of Collectors behind a load balancer. Apps or agents send to one central endpoint. The gateway holds the backend credentials, applies company-wide policy (redaction, sampling, cost filters), and exports to backends. One place to rotate a vendor API key; no app ever sees it.
3. **Agent → gateway** — both, and this is the common production shape at scale. Agents collect locally and forward; gateways do the heavy, stateful work. The key detail: **tail sampling** (Day 41) must see *all* spans of a trace in one Collector before deciding, so agents use the **`load_balancing` exporter** with `routing_key: traceID` to send every span of one trace to the same gateway replica. Without that, each gateway sees half a trace and sampling decisions fall apart.

You can also skip the Collector and let SDKs export straight to a backend. That is fine for one small app and one backend. The Collector earns its place the moment you have many services, more than one backend, legacy formats, or policy to enforce.

---

## 3. A real example

A checkout platform runs 60 services on Kubernetes. Some are new (OpenTelemetry SDKs), some are old Java services still reporting Zipkin format with Brave (Day 44), and every pod writes JSON logs to stdout.

The platform team runs Collectors as a DaemonSet agent on every node, plus a gateway tier:

- **Traces:** SDKs send OTLP to the node agent; legacy services send Zipkin format to the same agent (`zipkin` receiver). Agents enrich spans with Kubernetes facts (`k8sattributes`: namespace, pod, deployment) and forward with `load_balancing` by trace ID. Gateways tail-sample: keep 100% of error and slow traces, 5% of the rest (Day 41), then export to Tempo.
- **Metrics:** agents scrape each pod's `/metrics` with the `prometheus` receiver and also accept OTLP metrics; gateways remote-write to Mimir (Day 21). A `span_metrics` connector in the gateway also derives RED metrics from traces, so a service with no metrics code still appears on dashboards.
- **Logs:** agents tail container logs with `filelog`, parse the JSON, and attach trace IDs (Day 36); gateways drop health-check noise with a `filter` processor and export to Loki.
- **Policy in one place:** a `transform` processor deletes `user.email` and `http.request.header.authorization` attributes from every signal before export. When the company later moves traces from Tempo to a vendor cloud, the team changes one exporter in the gateway config. Sixty services notice nothing.

During an incident, an engineer asks "are we dropping telemetry?" and checks the Collector's own metrics on port 8888 — accepted vs refused vs sent spans per pipeline. The pipeline observes itself. That is not a nice extra; it is how you trust the data during the worst hour.

---

## 4. What problem it solves

- **"Every app is wired to a vendor."** Apps send OTLP to the Collector; backends become a config change, not a code change in every service. This is the exit door that keeps vendors honest.
- **"We have five telemetry formats."** OTLP, Zipkin, Jaeger, Prometheus scrape, log files — receivers translate them all into one internal model, and exporters translate back out.
- **"Secrets and policy are everywhere."** Backend API keys live in the gateway Collector (injected from environment variables or a secret store), and redaction/sampling/filtering rules are enforced once, centrally, for every team.
- **"Telemetry cost is out of control."** Filter health checks, drop high-cardinality attributes (Day 10), sample in the pipeline, batch and compress on export — before the data reaches a backend that bills you for it.
- **"The backend went down and apps suffered."** Exporters queue and retry with backoff, so a backend outage becomes a Collector queue, not errors and latency inside your services. (Queues are memory by default — see the honest limits below.)
- **"Apps should not do heavy work."** Batching, compression, enrichment, and format conversion move out of the request path into a process built for it.

---

## 5. When to use it — and when NOT to

**Use the Collector when:**

- You have more than a couple of services, or expect to grow.
- You use (or may switch between) multiple backends, or mix legacy formats with OTLP.
- You need central policy: redaction, sampling, cost control, Kubernetes enrichment, log tailing.
- You want backend credentials and endpoints out of application code and config.

**Think twice when:**

- **One small app, one backend, no policy needs.** SDK → backend directly is fewer moving parts. Add the Collector when the second backend or the tenth service arrives.
- **You cannot operate another tier.** The Collector is production infrastructure: it needs CPU/memory limits, dashboards on its own metrics, config review, and upgrades. An unmonitored Collector fails silently — and silent telemetry loss is worse than a loud crash.
- **You need durable, guaranteed delivery.** Exporter queues are in-memory by default; if the Collector dies, queued data dies with it. Persistent queues exist (the `file_storage` extension), and Kafka in front (Day 84) is the heavy-duty answer — but neither is free. Decide what loss you can accept, on purpose.
- **Stateful processing at scale.** Tail sampling and span-metrics need all spans of a trace in one place. That means the `load_balancing` exporter tier and careful scaling. It works, but it is real architecture, not a checkbox.

**Honest trade-offs and limits:**

- **One more hop.** Every hop adds a little latency and one more thing that can be misconfigured. The gain is control; the price is operations.
- **Config is code.** A YAML typo can drop a signal or crash-loop the fleet. Validate before rollout (`validate` subcommand, below), review config like code, and roll out gradually.
- **No authentication by default on receivers.** Port 4317/4318 will accept telemetry from anyone who can reach it. Keep receivers on private networks or localhost, and add TLS/auth extensions where the network is not trusted. Never expose a Collector receiver to the internet as-is.
- **Component quality varies.** Contrib components have stability levels (stable, beta, alpha). Check the stability of a component before betting production on it.

---

## 6. Technical implementation

We will run the contrib Collector in Docker with a real config: OTLP and Zipkin receivers in, `memory_limiter` + `resource` + `batch` processors, `debug` exporter out, health check on 13133, and the Collector's own metrics on 8888. Then we send it a span with `curl` and watch it come out the other side. You need Docker and Python 3.

### Step 1: Write the config

Save as `collector-config.yaml`:

```yaml
receivers:
  otlp:
    protocols:
      grpc:
        endpoint: 0.0.0.0:4317
      http:
        endpoint: 0.0.0.0:4318
  zipkin:
    endpoint: 0.0.0.0:9411

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 256
    spike_limit_mib: 64
  resource:
    attributes:
      - key: deployment.environment.name
        value: lab
        action: upsert
  batch:
    timeout: 1s
    send_batch_size: 1024

exporters:
  debug:
    verbosity: detailed

extensions:
  health_check:
    endpoint: 0.0.0.0:13133

service:
  extensions: [health_check]
  telemetry:
    metrics:
      readers:
        - pull:
            exporter:
              prometheus:
                host: 0.0.0.0
                port: 8888
  pipelines:
    traces:
      receivers: [otlp, zipkin]
      processors: [memory_limiter, resource, batch]
      exporters: [debug]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, resource, batch]
      exporters: [debug]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, resource, batch]
      exporters: [debug]
```

Read it top to bottom: two doors in (OTLP on 4317/4318, Zipkin format on 9411 — yesterday's legacy services could report here unchanged), three processors in order, one exporter that prints everything, a health endpoint, and three pipelines wiring it together. The `resource` processor stamps `deployment.environment.name=lab` on everything — you will use that stamp to prove the pipeline ran. Note the `service.telemetry` block: it exposes the Collector's *own* metrics in Prometheus format on 8888. (Older configs used `service.telemetry.metrics.address`; since v0.123.0 that setting is ignored — the `readers` form above is the current one.)

### Step 2: Validate, then run

Always validate before starting. The binary has a `validate` subcommand that loads the config and reports wiring errors without running:

```bash
docker run --rm \
  -v "$PWD/collector-config.yaml:/etc/otelcol-contrib/config.yaml:ro" \
  otel/opentelemetry-collector-contrib \
  validate --config=/etc/otelcol-contrib/config.yaml
# no output + exit code 0 = valid
```

Now run it. Ports are bound to `127.0.0.1` only — remember, receivers have no login:

```bash
docker run -d --name otel-collector \
  -p 127.0.0.1:4317:4317 -p 127.0.0.1:4318:4318 \
  -p 127.0.0.1:9411:9411 -p 127.0.0.1:13133:13133 \
  -p 127.0.0.1:8888:8888 \
  -v "$PWD/collector-config.yaml:/etc/otelcol-contrib/config.yaml:ro" \
  otel/opentelemetry-collector-contrib \
  --config=/etc/otelcol-contrib/config.yaml

curl -s -i http://localhost:13133/
# HTTP/1.1 200 OK
# {}
```

For production, pin an image version tag instead of using the latest, and set container CPU/memory limits that sit *above* the `memory_limiter` values — the limiter should refuse data gracefully before the kernel kills the process.

### Step 3: Send a span through the pipeline

Save as `send_span.py`. It builds one OTLP/HTTP JSON span (the same shape an SDK sends, minus the protobuf encoding) with fresh IDs and timestamps:

```python
import json
import secrets
import time
import urllib.request

now_ns = time.time_ns()
payload = {
    "resourceSpans": [{
        "resource": {"attributes": [
            {"key": "service.name",
             "value": {"stringValue": "checkout-demo"}},
        ]},
        "scopeSpans": [{
            "scope": {"name": "manual-test"},
            "spans": [{
                "traceId": secrets.token_hex(16),
                "spanId": secrets.token_hex(8),
                "name": "POST /checkout",
                "kind": 2,  # SERVER
                "startTimeUnixNano": str(now_ns),
                "endTimeUnixNano": str(now_ns + 370_000_000),  # +370 ms
                "attributes": [
                    {"key": "http.response.status_code",
                     "value": {"intValue": "200"}},
                ],
                "status": {"code": 1},  # OK
            }],
        }],
    }],
}

req = urllib.request.Request(
    "http://localhost:4318/v1/traces",
    data=json.dumps(payload).encode(),
    headers={"Content-Type": "application/json"},
    method="POST",
)
with urllib.request.urlopen(req) as resp:
    print("status:", resp.status)          # 200
    print("body:", resp.read().decode())   # {} = fully accepted
```

```bash
python3 send_span.py
# status: 200
# body: {}
```

An empty `{}` body means full success. A `partialSuccess` field would tell you some spans were rejected and why — always check for it when testing ingest.

### Step 4: Watch it come out, and check the Collector's own numbers

The `debug` exporter printed the span into the Collector's log. Because of the 1-second `batch` timeout, give it a moment:

```bash
sleep 2
docker logs otel-collector 2>&1 | grep -E "checkout-demo|POST /checkout|deployment.environment.name"
```

You should see the service name, the span name, and — the proof the processors ran — `deployment.environment.name: lab`, which your script never sent. The `resource` processor added it in the middle of the pipeline.

Now the Collector observing itself:

```bash
curl -s http://localhost:8888/metrics | grep -E "otelcol_.*spans" | head
```

Look for receiver-accepted and exporter-sent span counters with a value of at least 1. In production these counters (accepted, refused, sent, failed, queue size) are the first dashboard you build for the Collector itself. Refused spans climbing means `memory_limiter` is protecting the process by turning data away; exporter failures climbing means a backend is down and queues are filling.

### Step 5: The production shape — fan-out to a real backend

Replace the `debug`-only ending with a real exporter. This sketch sends traces to Tempo (Day 43) over OTLP gRPC *and* keeps `debug` during rollout — fan-out means both get a copy:

```yaml
exporters:
  debug:
    verbosity: basic
  otlp_grpc/tempo:
    endpoint: tempo:4317        # a hostname your Collector can resolve
    tls:
      insecure: true            # only inside a trusted private network
    sending_queue:
      num_consumers: 10
      queue_size: 5000
    retry_on_failure:
      enabled: true

service:
  pipelines:
    traces:
      receivers: [otlp, zipkin]
      processors: [memory_limiter, resource, batch]
      exporters: [otlp_grpc/tempo, debug]
```

Three habits in this sketch are worth copying:

- **Named instance** (`otlp_grpc/tempo`) so a second OTLP exporter can sit beside it during a migration.
- **Explicit queue and retry.** Exporters queue in memory and retry with backoff by default; sizing them on purpose beats discovering the defaults during an outage.
- **Secrets from the environment**, never hard-coded: a vendor exporter would take `headers: { Authorization: "Bearer ${env:BACKEND_API_KEY}" }`, with the key injected by your secret manager.

When you are done: `docker rm -f otel-collector` removes the container.

---

## 7. Key terms

| Term | Meaning |
|---|---|
| **Collector** | Vendor-neutral program that receives, processes, and exports telemetry; a pipeline, not a storage backend |
| **Receiver / Processor / Exporter** | Data in / data changed in order / data out — the three pipeline stages |
| **Connector** | Component that ends one pipeline and starts another, e.g. `span_metrics` (traces → metrics) |
| **Extension** | Collector-level ability that does not touch telemetry, e.g. `health_check` on 13133 |
| **Pipeline** | One wired path for one signal (`traces`, `metrics`, `logs`) under `service.pipelines`; defining a component does not enable it |
| **Fan-out** | Multiple exporters on one pipeline; each receives a copy of the data |
| **Core / Contrib** | The small stable distribution vs the large community-component distribution (`otelcol` vs `otelcol-contrib`) |
| **Agent / Gateway** | Collector near the apps (sidecar/DaemonSet) vs central tier holding policy and credentials |
| **`memory_limiter`** | First processor in every pipeline; refuses data before the process runs out of memory |
| **`load_balancing` exporter** | Routes by trace ID (or service) so stateful processing like tail sampling sees whole traces |
| **`debug` exporter** | Prints telemetry into the Collector's own log; your best local debugging tool, too noisy for production |
| **Internal telemetry** | The Collector's own metrics/logs, exposed for Prometheus scraping on port 8888 by default |

---

## 8. Common mistakes

1. **Defining a component but never wiring it.** A processor listed under `processors:` but absent from every pipeline does nothing — silently. When data does not change, check `service.pipelines` first.
2. **`memory_limiter` not first, or set above the container limit.** If other processors buffer data before the limiter sees it, or the kernel OOM-kills the Collector before the limiter acts, you lose everything instead of dropping a little. Limiter first, limit below the container's memory limit.
3. **Exposing receivers to untrusted networks.** No auth by default on 4317/4318/9411. Private network, localhost binding, or TLS + auth extensions — pick one on purpose.
4. **Leaving `debug` with `verbosity: detailed` in production.** It writes every span, metric, and log to the Collector's stdout. Wonderful for an afternoon of debugging; a disk and CPU fire after that.
5. **Tail sampling without trace-ID load balancing.** Scale the gateway to three replicas behind a plain load balancer and each replica sees fragments of traces. Sampling decisions become random and traces arrive incomplete. Route by `traceID` with the `load_balancing` exporter first.
6. **Treating the queue as storage.** In-memory queues survive a backend hiccup, not a Collector restart. If loss is unacceptable, say so in the design: persistent queue (`file_storage`) or Kafka in front (Day 84).
7. **Copying old configs blindly.** Component names and settings move (`otlp` exporter → `otlp_grpc`, batching moving into `sending_queue.batch`, internal-telemetry config changes). Pin a version, read that version's component docs, and run `validate` before every rollout.

---

## 9. Recap

1. The Collector is the sorting room between services and backends: receivers take telemetry in (OTLP, Zipkin, Jaeger, Prometheus, files), processors protect/filter/enrich/batch it in order, exporters send it out — with fan-out to several backends from one pipeline.
2. Defining components does nothing; `service.pipelines` wires them per signal. Connectors join pipelines (traces → metrics), extensions serve the Collector itself (health on 13133, own metrics on 8888).
3. Run it as an agent near apps, a gateway holding policy and credentials, or both — with `load_balancing` by trace ID before any stateful processing like tail sampling.
4. It solves vendor lock-in, format chaos, scattered secrets/policy, and telemetry cost — at the price of operating one more production tier whose own health you must dashboard.
5. Production habits: `memory_limiter` first, validate config before rollout, pin versions, keep receivers private, size queues and retries on purpose, and never leave detailed `debug` running.

**Tomorrow:** Day 46 — OTLP: the protocol that moves telemetry. We open the envelope the Collector just carried: gRPC vs HTTP, protobuf vs JSON, and the exact endpoints and payloads.
