# Day 30 — Collecting Logs with Promtail and Grafana Alloy

**In one line:** Promtail was Loki's original log collector and is now end of life; Grafana Alloy is its supported replacement — a component pipeline that discovers log sources, tails them, stamps a small set of labels, remembers how far it read, and pushes streams to Loki.

> **Important date:** Promtail reached end of life (EOL) on **March 2, 2026** and is no longer maintained. Do not start a new setup with Promtail. This lesson teaches the ideas through Promtail's history, then builds the real pipeline with Alloy. If you still run Promtail, the migration path is at the end of the hands-on section.

---

## 1. Explain it like I'm five

Yesterday (Day 29) we built the warehouse: Loki, which stores log lines in labelled boxes.

But a warehouse does not collect letters by itself. Someone must walk to every house, pick up new letters, put the right label on the box, and deliver them — again and again, all day, without missing a letter and without delivering the same letter twice.

That delivery worker is the **log collector agent**:

- **Promtail** was the first delivery worker, built only for Loki.
- **Grafana Alloy** is the new worker. It delivers logs to Loki, and it can also collect metrics, traces, and profiles. One worker for all telemetry.

The worker carries a **notebook** (the *positions file*): "For this file, I have read up to line 500." If the worker restarts, it opens the notebook and continues from line 501. No missed lines. No duplicates.

And the worker writes the **box label** before delivery: `{service="checkout", env="prod"}`. Remember Day 29: in Loki, the label *is* the index. So the collector's most important job is not moving bytes — it is stamping the right, small set of labels.

---

## 2. The real definition

A **log collector** (agent, shipper) is a small program that runs close to where logs are produced — on each host, or as a DaemonSet on each Kubernetes node — and does four jobs:

1. **Discover** sources: which files, pods, containers, or journal units to read. Sources appear and disappear (pods restart), so discovery must be continuous, not a fixed list.
2. **Tail** them: read new lines as they are written, handle log rotation, and remember the read offset per file (positions).
3. **Label and process**: attach a small, bounded label set; optionally parse, filter, drop noise, or extract fields.
4. **Ship**: batch lines into streams and push them to the backend (Loki's `POST /loki/api/v1/push`), with retries and backoff when the backend is busy or down.

### Promtail — the original

Promtail was configured with YAML, in a shape Prometheus users already knew: `clients` (where to push), `scrape_configs` (what to tail), `positions` (where the notebook lives), plus `relabel_configs` and pipeline stages for labels and parsing. It discovered Kubernetes pods the same way Prometheus discovers targets. For years it was the default way to feed Loki.

That era is over. Promtail is EOL since March 2, 2026: no fixes, no security updates, no support. Existing installs keep running, but every month on an unmaintained agent is risk. Grafana provides a converter (below) — migration is expected, not optional.

### Grafana Alloy — the replacement

**Grafana Alloy** is Grafana Labs' distribution of the OpenTelemetry Collector, with Prometheus- and Loki-style pipelines built in. Instead of one YAML file of jobs, you write **components** and wire them together by name. A log pipeline is usually four components:

```text
local.file_match   ->  loki.source.file  ->  loki.process   ->  loki.write
(find the files)       (tail them)          (clean labels,     (push to Loki)
                                             parse, drop)
```

For Kubernetes pods, discovery replaces the file glob:

```text
discovery.kubernetes -> discovery.relabel -> loki.source.kubernetes -> loki.process -> loki.write
(find the pods)         (make labels)        (tail via K8s API)         (clean)        (push)
```

Key Alloy ideas, in simple words:

- **Component**: one block with a type and a name you choose, like `loki.write "default"`. Components export values (`.targets`, `.receiver`) that other components reference. The config is a small graph, not a list.
- **Targets**: a list of label sets describing what to read. The special label `__path__` says which file; labels starting with `__` are internal and are not stored in Loki. The other labels (`service`, `env`, …) become the stream labels.
- **Positions**: `loki.source.file` stores read offsets in its data directory, under the `--storage.path` you pass to `alloy run`. That directory must survive restarts (a volume, a PersistentVolume), or the agent forgets where it stopped.
- **`tail_from_end`**: if no stored position exists, start at the end of the file (only new lines) instead of reading the whole history. Usually what you want in production; old lines may also be rejected by Loki as too old.
- **One agent for everything**: the same Alloy can scrape Prometheus metrics, receive OTLP traces, and tail logs. Fewer agents per node, one config language, one upgrade path.

---

## 3. A real example

Your checkout service runs as 12 pods in the `payments` namespace. Pods restart during deploys; new pods get new names and new log files.

Without a collector, you would `kubectl logs` pod by pod — and a deleted pod takes its logs with it. With Alloy as a DaemonSet:

1. `discovery.kubernetes` watches the API and lists the pods **on its own node** (a field selector on `spec.nodeName`, so each node collects only its own pods — no duplicates).
2. `discovery.relabel` turns pod metadata into a small label set: `namespace`, `app`, `container`, `job`. Notice what is *not* there: no `order_id`, no `user_id` (Day 29's rule). Even `pod` is a choice to make carefully — it changes on every restart, so it multiplies streams; many teams keep `app`/`namespace`/`container` and put the pod name inside the line or structured metadata.
3. `loki.source.kubernetes` tails each container through the Kubernetes API (no need to mount the node's log directory), or `loki.source.file` reads `/var/log/pods/...` directly — the file path is cheaper on the API server but needs node-level file access.
4. `loki.process` drops the automatic `filename` label (the path changes per restart — a new stream each time) and adds a static `cluster` label.
5. `loki.write` batches and pushes to Loki. If Loki is briefly down, Alloy retries with backoff instead of losing lines.

During the incident, you query `{namespace="payments", app="checkout"} |= "payment_failed"` and get lines from all 12 pods, including pods that no longer exist. That is the collector earning its keep.

---

## 4. What problem does it solve?

1. **Logs die with their container.** Files on a node are temporary. The collector moves lines to durable storage (Loki + object storage) before the pod, node, or disk goes away.
2. **Discovery at cluster speed.** Pods and files appear and vanish constantly. The agent watches and adjusts by itself; nobody edits a config for each deploy.
3. **Labels, stamped consistently.** Every line arrives with the same small label set, so Loki streams stay few and queries stay fast (Days 10 and 29). Consistency is enforced in one agent config, not hoped for in every app.
4. **No loss, no duplicates on restart.** Positions remember offsets; retries handle a busy backend. You get at-least-once delivery in practice, without re-reading whole files.
5. **One agent, all signals.** Alloy collects logs, metrics, traces, and profiles in one process with one config style — simpler operations than a different shipper per signal.

---

## 5. When to use it — and when NOT to

**Use Grafana Alloy when:** Loki is your log backend (or Grafana Cloud Logs); you run Kubernetes or fleets of hosts/VMs; you also want Prometheus scraping or OTLP collection from the same agent; you are migrating off Promtail or Grafana Agent (also EOL, Nov 1, 2025).

**Honest trade-offs — think twice when:**

- **You are about to install Promtail.** Don't. It is unmaintained since March 2, 2026. New installs start with Alloy; existing Promtail gets migrated (converter below).
- **Your backend is not Loki-shaped.** Alloy *can* forward logs elsewhere (OTLP), but if your world is Elasticsearch/OpenSearch, Fluent Bit (Day 33) is the more natural pipeline. Match the collector to the sink.
- **Your platform already collects logs.** On GKE/EKS/AKS or Lambda, the cloud's built-in logging may already ship everything (Days 61–68). Running your own DaemonSet must earn its place — usually for Loki, label control, or cost.
- **Apps can push directly.** A small number of services can send logs via OTLP straight to a collector gateway or Loki, with no file tailing at all. File tailing is for when apps write files/stdout and you cannot or should not change them.
- **Nobody owns the agent.** A DaemonSet with node access is privileged software. It needs upgrades, resource limits, and label standards. Unowned agents become the next EOL surprise.

---

## 6. Hands-on: tail a file into Loki with Alloy

You will run Loki and Alloy with Docker Compose, write lines into a log file, and query them back. Then you will convert an old Promtail config to Alloy.

### Step 1 — The log file and the Alloy config

Create a folder with three files. First, `app.log` with two lines:

```text
level=INFO event=order_placed order_id=ord_1
level=ERROR event=payment_failed order_id=ord_2
```

Second, `config.alloy` — the four-component pipeline:

```alloy
local.file_match "app" {
  path_targets = [{
    __path__ = "/var/log/app/app.log"
    service  = "checkout"
    env      = "prod"
    job      = "checkout"
  }]
  sync_period = "5s"
}

loki.source.file "app" {
  targets    = local.file_match.app.targets
  forward_to = [loki.process.app.receiver]
}

loki.process "app" {
  // The file path becomes a "filename" label automatically.
  // Drop it: paths change, and every change would open a new stream.
  stage.label_drop {
    values = ["filename"]
  }
  forward_to = [loki.write.local.receiver]
}

loki.write "local" {
  endpoint {
    url = "http://loki:3100/loki/api/v1/push"
  }
}
```

Read it as a sentence: *find this file and label it checkout/prod → tail it → drop the filename label → push to Loki.* The labels in `path_targets` are the stream labels Loki will store. `order_id` stays inside the line, exactly as Day 29 taught.

Note there is no `tail_from_end` here, so on first start Alloy reads the two existing lines. In production you would usually set `tail_from_end = true` so a fresh agent does not replay old history.

### Step 2 — Docker Compose

Third file, `docker-compose.yml`:

```yaml
services:
  loki:
    image: grafana/loki:3.7.11
    command: -config.file=/etc/loki/local-config.yaml
    ports:
      - "127.0.0.1:3100:3100"

  alloy:
    image: grafana/alloy:latest
    command: >
      run --server.http.listen-addr=0.0.0.0:12345
      --storage.path=/var/lib/alloy/data
      /etc/alloy/config.alloy
    volumes:
      - ./config.alloy:/etc/alloy/config.alloy:ro
      - ./app.log:/var/log/app/app.log:ro
      - alloy-data:/var/lib/alloy/data
    ports:
      - "127.0.0.1:12345:12345"
    depends_on:
      - loki

volumes:
  alloy-data:
```

Two details matter: the log file is mounted **read-only** (the agent never writes your logs), and `alloy-data` is a named volume — that is where the positions notebook lives, so restarts resume instead of re-reading. Both ports bind to `127.0.0.1` only; this Loki has no auth (Day 29's warning).

Start it and check both ends:

```bash
docker compose up -d
curl -s http://localhost:3100/ready        # Loki is ready
# Alloy UI: http://localhost:12345  (Graph tab shows the 4 components)
```

### Step 3 — Query the shipped lines

Wait a few seconds, then ask Loki (same API as Day 29):

```bash
curl -s -G http://localhost:3100/loki/api/v1/query_range \
  --data-urlencode 'query={service="checkout", env="prod"} |= "payment_failed"' \
  --data-urlencode 'limit=10' | python3 -m json.tool

curl -s http://localhost:3100/loki/api/v1/labels | python3 -m json.tool
# -> data includes "env", "job", "service"  (and no "filename" — the drop worked)
```

You did not push these lines with `curl` this time. Alloy found the file, tailed it, labelled it, and pushed it. Now prove the tail is live — append a line on the host and query again:

```bash
echo 'level=ERROR event=payment_failed order_id=ord_3' >> app.log
```

The new line appears in Loki within seconds. Then prove positions work: `docker compose restart alloy`, wait, and query again — the three lines are still there **once each**, not duplicated, because the notebook in the `alloy-data` volume remembered the offset. (Delete that volume and Alloy would re-read from the start — the classic self-inflicted duplicate.)

### Step 4 — The Kubernetes shape (read, adapt)

On Kubernetes, Alloy usually runs as a DaemonSet (Helm chart `grafana/alloy`). The pipeline swaps the file glob for discovery. This is the official pattern, trimmed to the labels that matter:

```alloy
discovery.kubernetes "pod" {
  role = "pod"
  selectors {
    role  = "pod"
    field = "spec.nodeName=" + coalesce(sys.env("HOSTNAME"), constants.hostname)
  }
}

discovery.relabel "pod_logs" {
  targets = discovery.kubernetes.pod.targets

  rule {
    source_labels = ["__meta_kubernetes_namespace"]
    target_label  = "namespace"
  }
  rule {
    source_labels = ["__meta_kubernetes_pod_label_app_kubernetes_io_name"]
    target_label  = "app"
  }
  rule {
    source_labels = ["__meta_kubernetes_pod_container_name"]
    target_label  = "container"
  }
}

loki.source.kubernetes "pod_logs" {
  targets    = discovery.relabel.pod_logs.output
  forward_to = [loki.process.pod_logs.receiver]
}

loki.process "pod_logs" {
  stage.static_labels {
    values = { cluster = "prod-us-east" }
  }
  stage.label_drop {
    values = ["filename"]
  }
  forward_to = [loki.write.default.receiver]
}

loki.write "default" {
  endpoint {
    url = "http://loki-gateway.monitoring.svc.cluster.local/loki/api/v1/push"
  }
}
```

The `spec.nodeName` selector is the line that prevents duplicates: each node's Alloy collects only that node's pods. The relabel rules are where label discipline is enforced — `namespace`/`app`/`container`/`cluster`, nothing with endless values.

### Step 5 — Migrate an old Promtail config

If you inherit a Promtail YAML, convert it — do not hand-translate:

```bash
alloy convert --source-format=promtail \
  --report=convert-report.txt \
  --output=config.alloy \
  promtail.yaml
```

Read `convert-report.txt` before running anything: conversion is best-effort. Known gaps include Promtail's own metrics (Alloy's have different names — update alerts/dashboards), Promtail tracing (not migrated automatically), extra CLI flags and environment variables the converter cannot see, and the positions file living in a new place (update any PersistentVolume). As a temporary bridge, Alloy can also run a Promtail config directly with `--config.format=promtail`, but that is a transition step, not a destination.

Clean up the lab when done: `docker compose down -v`.

---

## 7. Key terms from today

- **Collector / agent / shipper** — the program near the logs that discovers, tails, labels, and pushes them to a backend.
- **Promtail** — Loki's original log shipper (YAML config, Prometheus-style discovery). **End of life March 2, 2026**; migrate to Alloy.
- **Grafana Alloy** — Grafana's OpenTelemetry Collector distribution; component pipelines for logs, metrics, traces, profiles. The supported replacement for Promtail and Grafana Agent.
- **Component** — one named block in Alloy config (`loki.write "default"`); components wire together through exported values like `.targets` and `.receiver`.
- **Target** — one thing to read, described as a label set; `__path__` is the file, `__`-labels are internal, the rest become stream labels.
- **Positions file** — the agent's notebook of read offsets per file, stored under `--storage.path`; must survive restarts.
- **`tail_from_end`** — with no stored position, start at the end of the file instead of replaying history.
- **DaemonSet** — the Kubernetes pattern of one agent pod per node, collecting that node's logs.

---

## 8. Common mistakes

1. **Installing Promtail in 2026.** It is EOL and unmaintained. Tutorials and old blog posts still show it; check dates. New work starts with Alloy, old Promtail gets converted.
2. **Losing the positions volume.** If `--storage.path` is on ephemeral disk, every restart re-reads files (duplicates, or Loki rejecting old lines) or, with `tail_from_end = true`, silently skips the backlog. Persist it.
3. **Collecting the same pod from every node.** A DaemonSet without the `spec.nodeName` selector means N copies of every line. Restrict discovery to the local node — or use Alloy clustering deliberately.
4. **Letting labels explode at the agent.** Keeping `filename`, adding `pod` without thinking, or promoting `order_id`/`user_id` to labels creates streams by the million (Day 29). Decide the label set in the agent config and drop the rest.
5. **Reading whole history on first start.** Without `tail_from_end = true`, a new agent replays gigabytes of old logs into Loki — slow, costly, and often rejected as too old. Start from the end unless you truly need backfill.
6. **Treating conversion as done.** `alloy convert` is best-effort. Skipping the report means broken alerts (renamed metrics), lost positions, and silent behavior changes in production.

---

## 9. Recap — the 5 things to remember

1. **The collector is where logs are won or lost**: discover, tail, label, ship — continuously, close to the source, before containers and nodes disappear.
2. **Promtail is history** (EOL March 2, 2026); **Grafana Alloy is the supported agent** — one component pipeline for logs, metrics, traces, and profiles.
3. **Alloy pipelines are wired components**: `local.file_match`/`discovery.kubernetes` → source → `loki.process` → `loki.write`, with labels decided in discovery/relabel rules.
4. **Positions + persistent storage** give no-loss, no-duplicate restarts; `tail_from_end` controls first-start behavior.
5. **Label discipline is enforced at the agent**: few bounded labels (`service`, `env`, `namespace`, `app`, `cluster`), drop `filename`, keep IDs inside the line.

**Tomorrow — Day 31:** LogQL: querying logs like metrics — label selectors, line filters, parsers, and turning log lines into numbers you can alert on.

---

*Sources checked for this lesson: Grafana Alloy documentation — send-logs-to-Loki tutorial (`local.file_match`, `loki.source.file` with `tail_from_end`, `loki.process` stages, `loki.write` endpoint, UI on port 12345, `/-/reload`), collect-Kubernetes-logs guide (`discovery.kubernetes` with `spec.nodeName` selector, `discovery.relabel` label rules, `loki.source.kubernetes`, `stage.static_labels`, `loki.write`), `loki.source.file` reference (positions file under `--storage.path`, `__path__`/`filename` label, `tail_from_end` semantics), Docker install (`grafana/alloy` image, `run --server.http.listen-addr=0.0.0.0:12345 --storage.path=/var/lib/alloy/data`), and the Promtail migration guide (Promtail EOL March 2, 2026; `alloy convert --source-format=promtail` with `--report`/`--bypass-errors`; `--config.format=promtail` bridge; conversion limits: metrics renamed, tracing not migrated, positions path changes). Loki image/config as in Day 29.*
