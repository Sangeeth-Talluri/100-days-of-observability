# Day 28 — Log Aggregation Architecture: Agents, Shippers, and Sinks

**In one line:** Log aggregation is the delivery system that collects log lines from every server and pod, carries them safely to one central place, and stores them there so you can search all of them together — even after the pod that wrote them is gone.

---

## 1. Explain it like I'm five

Yesterday, every guard filled the same form. Today the question is: how do 500 forms from 500 warehouses reach the boss's desk?

Each warehouse has a **mail carrier** who visits again and again. The carrier picks up only the new forms, never the same form twice — he keeps a notebook that says "last time I took up to page 40." If the road to headquarters is blocked, he does not throw the forms away. He keeps them in his bag and tries again later. At headquarters, all forms go into one big **archive room**, sorted by time, where the boss can search every warehouse at once.

That is log aggregation:

- The **guard** is your application, writing log lines.
- The **mail carrier** is the **agent** (also called a shipper or collector) — a small program that reads new lines and sends them on.
- The **archive room** is the **sink** — the central backend that stores the logs, like Loki, Elasticsearch, or CloudWatch Logs.
- The carrier's **notebook** is the agent's saved position (offset) in each file, so a restart does not resend everything or skip lines.

Without this system, the forms stay in each warehouse. When a warehouse burns down — a pod is deleted, a node dies — its forms burn with it. And to answer one question, you must visit every warehouse yourself, one by one, usually at 3 AM.

---

## 2. The real definition

**Log aggregation** = collecting logs from many sources into one central system where they can be stored, searched, and alerted on together. The architecture has four parts. Every real system — Loki, Elasticsearch, Splunk, CloudWatch — is some version of these four:

```text
  SOURCE            AGENT / SHIPPER          (optional)          SINK / BACKEND
  app writes   →    collects, parses,   →    AGGREGATOR     →    stores, indexes,
  to stdout,        enriches, buffers,       tier: routing,      searches, alerts
  file, journal     sends with retries       buffering (Kafka)
```

### Part 1 — The source: where lines are born

Your app should write logs to **stdout/stderr** and stop there (Day 26–27). It should not manage files, rotation, or shipping. Something else captures that stream:

- In **Kubernetes**, the container runtime captures stdout/stderr and writes it to files on the node, by default under `/var/log/pods/`. The kubelet rotates these files so a chatty container cannot fill the disk. Kubernetes itself has **no central log storage** — that part is yours to add.
- On a **VM or bare metal**, lines land in files (`/var/log/nginx/access.log`) or in the systemd journal (`journald`).

Key fact: source-side logs are **temporary**. Pods get deleted, nodes get replaced, files rotate. If the agent does not pick a line up before that, the line is gone forever. This is the whole reason the rest of the architecture exists.

### Part 2 — The agent / shipper: the mail carrier

A small program whose only job is moving logs. Common ones: **Fluent Bit**, **Fluentd**, **Vector**, **Grafana Alloy** (successor of Promtail), the **OpenTelemetry Collector**, and cloud agents like the CloudWatch agent. Day 30 and Day 33 go deep on specific agents; today is about the role, which is the same in all of them. An agent does five jobs:

1. **Collect** — tail files, read the journal, or receive lines over the network. It remembers its **offset** (byte position) in each file, saved in a small state file/database, so restarts resume exactly where they stopped.
2. **Parse** — turn each line into fields. JSON logs (Day 27) parse almost for free; plain text needs a parser rule per format (Day 37).
3. **Enrich** — attach facts the app did not write: hostname, namespace, pod name, container, labels, environment. In Kubernetes the agent asks the Kubernetes API "which pod owns this file?" and stamps the answer on every line. This metadata is what makes "show me all errors in namespace `prod`" possible.
4. **Filter and route** — drop noise (health checks), sample busy streams (Day 35), send errors to one place and audit logs to another.
5. **Buffer and send** — batch lines, send them to the sink over the network (usually HTTPS with authentication), and **retry** when the sink is down or slow.

Where the agent runs is the main design choice:

| Pattern | How it works | Good | Cost |
|---|---|---|---|
| **Node agent** (Kubernetes DaemonSet) | One agent per node reads all container log files on that node | The standard. One agent serves every pod; apps need zero log config | Agent needs access to node log files and pod metadata; one broken agent affects the whole node |
| **Sidecar** | A small agent container inside each pod, next to the app | Per-app config; can read app log *files* the node agent cannot see | One agent per pod — more CPU/memory, more things to upgrade |
| **Host agent** (VMs) | Agent installed on each server, tails files and journal | Simple, proven for years (rsyslog, Fluent Bit, Vector) | You manage installs and upgrades on every host |
| **Direct push from the app** | App code or an SDK sends logs straight to the backend | No agent to run; works where files are not available (some serverless) | Couples app to vendor; if the backend is down, the app must buffer or lose logs; every language needs the SDK |

Default choice: **node agent in Kubernetes, host agent on VMs**. Reach for sidecars only when an app truly cannot log to stdout. Avoid direct push unless the platform leaves no choice — your app's job is serving users, not being a reliable mail carrier.

### Part 3 — The aggregator tier (optional): the sorting center

At small and medium scale, agents send straight to the sink. At large scale, a middle tier appears: regional **forwarders/aggregators** (for example Fluentd or Vector aggregators), or a **buffer like Kafka** between agents and sink. It exists for three reasons:

- **Absorb spikes.** If the sink is down for an hour, Kafka holds the lines; agents keep working; nothing is lost.
- **Fan out.** One copy to the search backend, one copy to cheap object storage (S3/GCS) for long retention, one copy to a security tool.
- **Reduce connections.** 10,000 agents do not each open connections to the sink; a few aggregators do.

Do not build this tier on day one. It is real machinery to operate. Add it when volume, spikes, or fan-out force you to (Day 84 covers this properly).

### Part 4 — The sink / backend: the archive room

Where logs are stored and searched: **Grafana Loki** (Day 29), **Elasticsearch/OpenSearch** (Day 32), **CloudWatch Logs**, **Google Cloud Logging**, **Azure Log Analytics**, Splunk, and others. The sink decides:

- **Retention** — how many days of logs you keep hot and searchable (this is usually your biggest log cost lever).
- **Indexing** — what you can search fast: full text, fields, or only labels (Loki's choice).
- **Query and alerting** — LogQL, KQL, Lucene-style queries; alerts on error patterns (Day 38).

"Sinks" also appears in cloud language for **routing rules**: a GCP log sink or an AWS subscription filter says "logs matching this filter go to that destination" (Day 34). Same idea: a sink is where logs land.

### The reliability rules (this is where architecture earns its name)

A log pipeline is easy on a sunny day. The design questions are all about bad days:

1. **At-least-once delivery.** The safe order is: send the line, wait for the sink to accept it, *then* save the new offset. If the agent crashes between "sink accepted" and "offset saved," it resends that line after restart — a duplicate. The alternative order (save offset first) can *lose* lines. Duplicates are annoying; lost error logs during an incident are worse. Almost every pipeline chooses **at-least-once** and accepts rare duplicates. Design queries and counts to tolerate them.
2. **Buffering and backpressure.** When the sink is slow or down, lines pile up. Memory buffers are fast but vanish on crash; **disk buffers** survive restarts but need space and limits. When the buffer is full, something must give: pause reading (backpressure — files grow on the node until rotation deletes unread lines) or drop the least important lines. Decide this on purpose, before the incident decides for you.
3. **Rotation races.** Log files rotate and pods die while the agent is reading. Good agents track files by identity (inode), keep reading a rotated file until it is drained, and handle the Kubernetes CRI format where very long lines arrive split into partial pieces that must be glued back together.
4. **Timestamps.** The line's own timestamp (from the app, Day 27) is the truth about when the event happened. Arrival time at the sink can be minutes later during an outage. Store both if you can; query by event time.
5. **The agent is production software.** It needs CPU/memory limits, its own metrics and health checks, TLS and credentials for the sink, and an upgrade plan. A silent dead agent means silent missing logs — alert on "no logs from this node/service in X minutes," not only on errors inside the logs.

---

## 3. A real example

Your checkout service runs 40 pods across 6 Kubernetes nodes. At 02:10, a bad deploy starts failing payments. At 02:25, Kubernetes deletes the failing pods and starts new ones on other nodes. At 02:40, you get paged.

**Without aggregation:** `kubectl logs` shows only the new, healthy pods. The failing pods are gone, and their logs went with them. You are debugging an incident whose evidence was deleted by the platform doing its normal job.

**With aggregation:** each node runs a Fluent Bit DaemonSet. It tails `/var/log/pods/...`, stamps every line with `namespace`, `pod`, `container`, and `node`, buffers to disk, and ships to Loki. You open Grafana and ask one question across all 40 pods, including the deleted ones:

```logql
{namespace="prod", service="checkout"} |= "payment_failed"
```

(Day 31 teaches LogQL properly.) You see the first failure at 02:10:12, only from pods running the new version, `error_type=TimeoutError`. Roll back. The evidence survived because the mail carriers had already taken the forms off the nodes before the pods died.

Notice what each part contributed: stdout from the app, node files from the runtime, collection + enrichment + buffering from the agent, storage + search from the sink. Remove any one part and the story breaks.

---

## 4. What problem does it solve?

1. **Logs survive their source.** Pods, containers, and nodes are temporary; the central copy is not. This alone justifies the architecture.
2. **One search across everything.** "All `ERROR` lines from every service in the last hour" is one query, not 200 SSH sessions.
3. **Metadata you did not have to write.** Namespace, pod, node, host, environment — attached by the agent, identical for every service.
4. **A place to enforce policy.** Filtering, sampling, redaction, routing, and retention are controlled centrally, not re-implemented in every app.
5. **Alerts and audit.** Central logs feed alert rules (Day 38) and become evidence for security and compliance (Day 85, Day 89).

---

## 5. When to use it — and when NOT to

**Use log aggregation** as soon as you have more than one machine or pod, or whenever logs must outlive the thing that wrote them — which in Kubernetes is always. The node-agent-to-one-sink version is the default, not an advanced design.

**Honest exceptions and trade-offs:**

- **One small server, one app:** `journalctl` or a rotated log file plus `grep` may honestly be enough. Aggregation adds a moving part; add it when the pain is real (you SSH in to read logs, or a restart ate the evidence once).
- **Do not over-build the middle.** Kafka buffers and aggregator tiers solve real scale problems and create real operational ones. Start agent → sink; add tiers when you can name the failure they prevent.
- **Aggregation is not free.** Agents use node CPU/memory, network bandwidth is real at high volume, and sink storage/ingestion is often the largest observability bill. Filtering and sampling (Day 35) and retention choices matter from the start.
- **Centralizing concentrates risk.** All logs in one place means one place that must be secured: access control, TLS in transit, and redaction of secrets/personal data *before* shipping (Day 26's warning, now with a bigger blast radius).
- **It does not fix bad logs.** Aggregation moves lines; it cannot invent fields. Unstructured, level-lying logs (Day 27) are just as unsearchable in Loki as on disk — now at storage prices.

---

## 6. Hands-on: build a tiny shipper, then see the real agent config

### Step 1 — A 20-line shipper that teaches the core ideas

This Python program is the mail carrier in miniature: it reads only new lines from `app.log`, appends them to `central.log` (the sink), and saves its offset in `shipper.state` — *after* delivering, which is the at-least-once order from Section 2.

Save as `shipper.py`:

```python
import json, os

SOURCE, SINK, STATE = "app.log", "central.log", "shipper.state"

offset = 0
if os.path.exists(STATE):
    offset = json.load(open(STATE))["offset"]

sent = 0
with open(SOURCE) as src, open(SINK, "a") as sink:
    src.seek(offset)
    while True:
        line = src.readline()
        if not line:
            break
        sink.write(line)          # 1. deliver to the sink first
        sink.flush()
        offset = src.tell()
        json.dump({"offset": offset}, open(STATE, "w"))  # 2. then remember
        sent += 1
print(f"shipped {sent} line(s), offset now {offset}")
```

Run the full story — ship, ship again (nothing new), new line arrives, ship once more:

```bash
printf '{"level":"INFO","event":"order_placed","order_id":"ord_1"}\n{"level":"ERROR","event":"payment_failed","order_id":"ord_2"}\n' > app.log
python3 shipper.py     # shipped 2 line(s), offset now 121
python3 shipper.py     # shipped 0 line(s), offset now 121   <- notebook works: no resend
printf '{"level":"INFO","event":"order_placed","order_id":"ord_3"}\n' >> app.log
python3 shipper.py     # shipped 1 line(s), offset now 180   <- only the new line
cat central.log        # all 3 lines, in order, no duplicates
cat shipper.state      # {"offset": 180}
```

Now break it the way production breaks: delete `shipper.state` (the agent lost its notebook) and run again. All 3 lines are resent and `central.log` now has duplicates. That is exactly why real agents store their position database on persistent disk, and why pipelines promise at-least-once, not exactly-once.

### Step 2 — The same design as a real agent (Fluent Bit)

Here is the production version of the same three files. `DB` is the notebook, `Mem_Buf_Limit` is the buffer limit, `Tag` is the routing label, and the `stdout` output is a stand-in sink you can watch (Day 33 swaps in real sinks):

Save as `fluent-bit.conf`:

```ini
[SERVICE]
    Flush        1
    Log_Level    info

[INPUT]
    Name         tail
    Path         /var/log/app.log
    Tag          app.*
    DB           /tmp/fluent-bit-tail.db
    Mem_Buf_Limit 5MB
    Skip_Long_Lines On

[FILTER]
    Name         record_modifier
    Match        app.*
    Record       host ${HOSTNAME}
    Record       env  learning

[OUTPUT]
    Name         stdout
    Match        app.*
```

Run it with Docker, mounting your config and a log file, then append a line from a second terminal and watch it arrive, enriched with `host` and `env`:

```bash
docker run --rm \
  -v "$PWD/fluent-bit.conf:/fluent-bit/etc/fluent-bit.conf:ro" \
  -v "$PWD/app.log:/var/log/app.log:ro" \
  fluent/fluent-bit

# in a second terminal:
printf '{"level":"ERROR","event":"payment_failed","order_id":"ord_4"}\n' >> app.log
```

What to look for: within about a second (the `Flush` interval), Fluent Bit prints the new record with your JSON inside a `message` field, plus the `host` and `env` fields the filter added. That one moment contains the whole architecture: source file → tail input with saved position → enrichment filter → output to a sink. In Kubernetes, the same agent runs as a DaemonSet, the `Path` points at the node container logs, a `kubernetes` filter adds pod metadata, and the output points at Loki or Elasticsearch instead of stdout (Days 29–33).

### Step 3 — Inspect a real cluster's pipeline (read-only)

If you have a cluster with a logging agent, these commands show the parts in place. Adapt the namespace and names to yours:

```bash
kubectl get daemonset -A | grep -iE 'fluent|alloy|vector|promtail'  # is there a node agent?
kubectl logs -n <logging-namespace> daemonset/<agent-name> --tail=20 # is it healthy? retry errors?
kubectl logs <pod> --tail=20                                         # source side: what the app wrote
```

Healthy signs: one agent pod per node, no repeated connection/retry errors in the agent's own logs, and app lines appearing in the sink seconds after `kubectl logs` shows them. The gap between those two is your pipeline delay — know it before an incident, not during one.

---

## 7. Key terms from today

- **Log aggregation** — collecting logs from many sources into one central system for storage, search, and alerting.
- **Agent / shipper / collector** — the small program that collects, parses, enriches, buffers, and sends logs (Fluent Bit, Vector, Grafana Alloy, OTel Collector). The terms are used interchangeably.
- **Sink / backend** — where logs land and are stored/searched (Loki, Elasticsearch, CloudWatch Logs). In cloud routing, a "sink" is also the rule that sends matching logs to a destination.
- **Offset / position** — the saved byte position of how far the agent has read in each file; stored in a state file/DB so restarts resume without resending or skipping.
- **Enrichment** — metadata the agent attaches to each line (host, namespace, pod, labels) that the app did not write.
- **Buffering / backpressure** — holding lines (memory or disk) when the sink is slow or down, and slowing/pausing collection when the buffer fills.
- **At-least-once delivery** — send first, save offset after; crashes can cause duplicates, but lines are not lost. The normal promise of log pipelines.
- **DaemonSet (node agent)** — the Kubernetes pattern of one agent pod per node, reading all container logs on that node from files like `/var/log/pods/...`.

---

## 8. Common mistakes

1. **Treating `kubectl logs` as the log system.** It reads temporary node files for pods that still exist. The first deleted-pod incident teaches this the hard way — aggregate before you need the evidence.
2. **App writes log files inside the container.** The node agent cannot see them, rotation is nobody's job, and the files die with the pod. Write to stdout; let the platform and agent do the rest. (Sidecar only when you truly cannot.)
3. **Agent state on ephemeral disk.** If the offset DB resets on every agent restart, you get floods of duplicates — or, with "start from end" settings, silent gaps. Persist the position store.
4. **No buffer limits, no drop policy.** Sink goes down → buffer grows → node disk fills → the logging system takes down the workloads it was watching. Set memory/disk limits and decide what drops first.
5. **Nobody monitors the pipeline.** Missing logs look exactly like "no errors." Alert on absence (no lines from a service/node for X minutes) and watch agent retry/buffer metrics.
6. **Building the sorting center first.** Kafka + aggregators + three sinks for a system that ships 1 GB/day is cost and complexity with no failure to justify it. Agent → sink first; add tiers when a named problem appears.

---

## 9. Recap — the 5 things to remember

1. **Four parts:** source (app → stdout/files) → agent/shipper → optional aggregator/buffer tier → sink/backend. Every log system is this shape.
2. **Source logs are temporary; the central copy is the record.** Pods and nodes die — aggregation is how evidence survives them.
3. **Default pattern:** node agent (DaemonSet) in Kubernetes, host agent on VMs; sidecars for apps that cannot use stdout; direct push only when forced.
4. **Reliability is the design:** saved offsets, disk buffering with limits, retries, backpressure, and at-least-once delivery (rare duplicates beat lost lines).
5. **The pipeline itself needs observing:** agent health, buffer/retry metrics, pipeline delay, and alerts on missing logs — silence must never look like health.

**Tomorrow — Day 29:** Loki: log aggregation, the Prometheus way — a sink that indexes labels instead of full text, and why that makes it cheap.

---

*Sources checked for this lesson: Kubernetes documentation, "Logging Architecture" (container stdout/stderr capture, `/var/log/pods`, kubelet rotation, no native central storage, node-agent/DaemonSet, sidecar, and direct-push patterns); Fluent Bit configuration structure (`[SERVICE]`/`[INPUT]`/`[FILTER]`/`[OUTPUT]`, tail input with `DB` position file and `Mem_Buf_Limit`, `record_modifier` filter, `stdout` output). The Python shipper was run to verify its output across first ship, no-new-lines, and incremental ship.*
