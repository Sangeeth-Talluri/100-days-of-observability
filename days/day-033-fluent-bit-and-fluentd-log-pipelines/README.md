# Day 33 — Fluent Bit and Fluentd: Log Pipelines

**In one line:** Fluent Bit and Fluentd are log pipeline tools — they collect log lines, parse and clean them, add useful fields, buffer them safely, and route each record to the right backend (Loki, OpenSearch, S3, Kafka); Fluent Bit is the small agent for every node, Fluentd is the bigger, more flexible aggregator.

---

## 1. Explain it like I'm five

Think about a mail system.

Every app in your company writes letters (log lines) and drops them in a box on its own desk (a log file, or container stdout). Somebody must pick the letters up, read the address, throw away junk mail, stamp "production, us-east" on each envelope, and deliver them to the right building — some to the archive (S3), some to the search office (OpenSearch, Day 32), some to the cheap warehouse (Loki, Day 29).

That delivery system is a **log pipeline**, and it has four jobs:

1. **Collect** — read new lines as they appear (tail the file).
2. **Parse and clean** — turn one text line into fields: `level`, `service`, `message`, `order_id`. Drop noise. Add fields like `env` and `host`.
3. **Buffer** — hold letters safely in a bag when the destination is down or slow, and retry. Never lose mail silently, never let the bag grow until it breaks the truck (backpressure).
4. **Route** — send each record to the right destination, based on a label called a **tag**.

**Fluent Bit** is the bicycle courier on every street: very small, very fast, one per node or machine. **Fluentd** is the central post office: bigger, slower to run, but it has a counter for almost every strange destination in the world (over a thousand plugins). Many companies use both: Fluent Bit on every node forwards to a few Fluentd aggregators, which route to the final backends.

---

## 2. The real definition

**Fluent Bit** and **Fluentd** are open-source data collectors from the Fluent project (CNCF graduated). Both are built around the same pipeline shape:

```
input/source  →  parser  →  filters  →  buffer  →  router (by tag)  →  outputs
```

Every event that moves through the pipeline has three parts: a **tag** (a dot-separated label like `app.checkout` that decides routing), a **timestamp**, and a **record** (the fields, like a JSON object).

### Fluent Bit — the lightweight agent

- Written in **C**, zero dependencies, one binary. Memory use is a few MB — small enough to run on every Kubernetes node as a DaemonSet, on edge devices, and inside sidecars.
- Plugins are **built in** (around a hundred inputs, filters, and outputs): `tail`, `systemd`, `syslog`, `kubernetes` filter, `grep`, `modify`, `loki`, `opensearch`, `es`, `s3`, `kafka`, `forward`, and more. Custom logic goes in a Lua filter.
- Handles **logs, metrics, and traces** (including OpenTelemetry input/output), not only logs.
- Config is INI-style "classic" format (`[INPUT]`, `[FILTER]`, `[OUTPUT]` sections) or YAML.
- Routing: **every output whose `Match` pattern matches the tag receives the record.** Two outputs matching `app.*` means the record goes to both places. That is how you send errors to OpenSearch *and* everything to S3.
- Buffering: in memory by default, with `Mem_Buf_Limit` per input for backpressure; switch to filesystem buffering (`storage.type filesystem`) when records must survive a restart or a long backend outage.

### Fluentd — the flexible aggregator

- Written in **Ruby with C** for the performance-critical parts. Memory use is tens of MB and up. One process uses about one CPU core (Ruby's global lock), so busy setups run several worker processes.
- Plugins are **Ruby gems you install**: more than 1,000 community plugins. If a niche destination exists — a legacy SIEM, an odd database, a SaaS API — there is probably a Fluentd plugin for it. The price: you manage gem versions and plugin quality varies.
- Mainly a **logs/events** tool (metrics and traces come through plugins).
- Config is a directive DSL: `<source>` (input), `<filter pattern>`, `<match pattern>` (output), with `<parse>` and `<buffer>` sections inside.
- Routing: filters that match all run, in order — but for outputs, **the first matching `<match>` wins**. To send one tag to two destinations you use the `copy` output plugin explicitly. Order your `<match>` blocks from specific to general; a `<match **>` at the top swallows everything below it.
- Buffering is a first-class feature: each output has a `<buffer>` of **chunks**, in memory or in files on disk, with flush interval, chunk size, total size limit, retry policy, and what to do when the buffer is full (`overflow_action`).

### The two-tier pattern

Because both speak the same **forward protocol**, the classic production layout is:

```
[Fluent Bit on every node]  --forward-->  [Fluentd aggregators]  -->  Loki / OpenSearch / S3 / Kafka
   tail, parse, enrich                     route, transform, buffer
```

You get a tiny agent everywhere and one central place for heavy routing rules and destination credentials. The honest alternative is Fluent Bit alone, sending directly to the backend — simpler, and enough for many teams. Add the Fluentd tier when you need its plugins or central control, not by habit.

### The position file: how tailing survives restarts

Both tools remember how far they have read in each file:

- Fluent Bit `tail` input: the `DB` file stores file identity (inode) and offset.
- Fluentd `tail` source: the `pos_file` stores the same.

Without it, a restart either re-reads whole files (duplicates flood your backend) or skips lines written while the agent was down (silent loss). In Kubernetes, this state must live on a host path or persistent volume, or every pod restart loses the position.

---

## 3. A real example

Your checkout service runs on 40 Kubernetes nodes and writes JSON logs (Day 27). Requirements from the platform team:

- All logs go to **Loki** for cheap everyday search (Day 29).
- `error` and `warn` lines also go to **OpenSearch** for full-text search during incidents (Day 32).
- Debug lines from production are dropped before shipping — they are 60% of volume and nobody reads them.
- Every record gets `env=prod` and the Kubernetes namespace/pod fields.
- If Loki is down for 10 minutes, no logs are lost and node memory does not explode.

Fluent Bit as a DaemonSet does all of this: `tail` input on `/var/log/containers/*.log` with a `DB` position file, a `kubernetes` filter to add pod metadata, a `grep` filter to drop `level=debug`, then two outputs — `loki` matching everything, `opensearch` matching only the error tag. `Mem_Buf_Limit` plus filesystem buffering caps memory and survives the Loki outage; the tail input pauses instead of dropping, because the lines are still safe in the file on disk.

Notice what the pipeline bought you: the app changed nothing. All the policy — drop, enrich, split, buffer — lives in one agent config, owned by the platform team.

---

## 4. What problem does it solve?

1. **One collection layer for every app.** Apps just write logs; the pipeline handles parsing, enrichment, and delivery. No per-app shipping code, no per-app credentials for the backend.
2. **Routing and splitting.** The same record can go to a cheap store, a search index, and an archive — or different tags to different teams' backends — by config, not code.
3. **Surviving backend outages.** Buffering, retry, and backpressure turn "Loki was down, logs are gone" into "logs arrived 10 minutes late." The position file does the same for agent restarts.
4. **Cost control at the source.** Drop debug noise, sample chatty services, and strip useless fields *before* you pay to ship and store them (more on Day 35).
5. **A common format.** Whatever the app wrote — JSON, nginx access lines, syslog — the pipeline emits one clean record shape with consistent field names for every backend.

---

## 5. When to use it — and when NOT to

**Use Fluent Bit when:** you need an agent on every node/host/edge device; memory and CPU budget are tight; your destinations are mainstream (Loki, OpenSearch/Elasticsearch, S3, Kafka, CloudWatch, HTTP); you also want metrics/traces from the same agent.

**Use Fluentd when:** you need a plugin that only exists as a Fluentd gem; you want a central aggregation tier with complex routing and transforms; your team already runs and knows it.

**Honest trade-offs — think twice when:**

- **You already have an agent.** Promtail/Alloy (Day 30) for a Loki-only world, the OpenTelemetry Collector (Day 45) for all signals, or a cloud agent (CloudWatch agent, Ops Agent) may already cover you. Two agents tailing the same files is double cost and double confusion. Pick one pipeline per node.
- **Plugin sprawl (Fluentd).** A thousand gems means a thousand maintenance schedules. Pin versions, build your own image, and test upgrades — a broken output plugin stops the whole pipeline.
- **Config is code.** A wrong `Match` pattern silently drops or duplicates logs. Fluentd's first-match rule and Fluent Bit's all-match rule are opposite defaults; mixing them up is a classic incident. Review pipeline config like production code, and dry-run it before deploy.
- **Buffering is not magic.** A file buffer on the same disk that fills up with logs protects nothing. Size buffers for the outage you can absorb, watch buffer metrics, and alert on retry/dropped records — the pipeline itself needs observability.
- **Parsing in the agent has limits.** Regex parsers on every node cost CPU, and a bad regex can be very slow. Prefer structured JSON from the app (Day 27) and keep agent-side parsing light; heavy transforms belong in the aggregator or at query time (Day 37).

| Question | Fluent Bit | Fluentd |
|---|---|---|
| Language / footprint | C, a few MB | Ruby + C, tens of MB+ |
| Plugins | ~100 built in | 1,000+ gems you install |
| Signals | Logs, metrics, traces | Logs/events (plugins for more) |
| Config | INI classic or YAML | `<source>` / `<filter>` / `<match>` DSL |
| Output routing | All matching outputs get it | First matching `<match>` wins (`copy` for more) |
| Position tracking | `DB` file | `pos_file` |
| Best seat | Every node, edge, sidecar | Central aggregator tier |

---

## 6. Hands-on: one pipeline, both tools

You will build the same small pipeline twice: tail a JSON log file, drop `debug` lines, add `env=prod`, print the result. Then you will see the two production outputs (Loki from Fluent Bit, a buffered file/forward output in Fluentd).

### Step 1 — Make a log file

```bash
mkdir -p /tmp/fluent-day33/logs
cat > /tmp/fluent-day33/logs/app.log <<'EOF'
{"time":"2026-12-21T09:00:00Z","service":"checkout","level":"info","message":"order placed","order_id":"ord_1"}
EOF
```

### Step 2 — Fluent Bit: tail → parse → filter → stdout

```bash
cat > /tmp/fluent-day33/parsers.conf <<'EOF'
[PARSER]
    Name   app_json
    Format json
EOF

cat > /tmp/fluent-day33/fluent-bit.conf <<'EOF'
[SERVICE]
    Flush         1
    Log_Level     info
    Parsers_File  /fluent-bit/etc/custom-parsers.conf

[INPUT]
    Name          tail
    Path          /logs/app.log
    Tag           app.checkout
    Parser        app_json
    DB            /tmp/fluent-bit-tail.db
    Mem_Buf_Limit 5MB
    Skip_Long_Lines On

[FILTER]
    Name    grep
    Match   app.*
    Exclude level ^debug$

[FILTER]
    Name    modify
    Match   app.*
    Add     env prod

[OUTPUT]
    Name    stdout
    Match   app.*
EOF

docker run --rm --name fluent-bit-day33 \
  -v /tmp/fluent-day33/logs:/logs:ro \
  -v /tmp/fluent-day33/fluent-bit.conf:/fluent-bit/etc/fluent-bit.conf:ro \
  -v /tmp/fluent-day33/parsers.conf:/fluent-bit/etc/custom-parsers.conf:ro \
  fluent/fluent-bit:latest /fluent-bit/bin/fluent-bit -c /fluent-bit/etc/fluent-bit.conf
```

In a second terminal, append new lines — the tail input picks them up live:

```bash
cat >> /tmp/fluent-day33/logs/app.log <<'EOF'
{"time":"2026-12-21T09:01:00Z","service":"checkout","level":"debug","message":"cache lookup","order_id":"ord_2"}
{"time":"2026-12-21T09:02:00Z","service":"checkout","level":"error","message":"payment failed","order_id":"ord_3"}
EOF
```

What to look for: the `error` record appears on stdout with fields `service`, `level`, `message`, `order_id`, and the added `env=prod`. The `debug` record never appears — the `grep` filter dropped it. Stop with Ctrl+C.

Read the config top to bottom: `[INPUT]` collects and tags, each `[FILTER]` whose `Match` fits the tag transforms, `[OUTPUT]` delivers. `DB` is the position file; `Mem_Buf_Limit 5MB` is the backpressure cap — if the output stalls, the tail input pauses instead of eating node memory.

### Step 3 — Swap stdout for Loki (the production output)

Replace the `[OUTPUT]` section with the built-in Loki output. `Labels` are fixed stream labels; `Label_keys` promotes record fields to labels — keep that list short and low-cardinality (Day 10: never `order_id`).

```ini
[OUTPUT]
    Name        loki
    Match       app.*
    Host        loki
    Port        3100
    Labels      job=fluent-bit, env=prod
    Label_keys  $service, $level
    Line_Format json
    Retry_Limit 5
```

To forward to a Fluentd aggregator instead, the output is `Name forward`, `Host fluentd-aggregator`, `Port 24224` — same tag, same record, different destination. Adding a second `[OUTPUT]` that also matches `app.*` sends the record to both places (all-match routing).

### Step 4 — Fluentd: the same pipeline in the other syntax

```bash
cat > /tmp/fluent-day33/fluent.conf <<'EOF'
<source>
  @type tail
  path /logs/app.log
  pos_file /tmp/fluentd-app.log.pos
  tag app.checkout
  read_from_head true
  <parse>
    @type json
    time_key time
    time_format %Y-%m-%dT%H:%M:%SZ
  </parse>
</source>

<filter app.**>
  @type grep
  <exclude>
    key level
    pattern /^debug$/
  </exclude>
</filter>

<filter app.**>
  @type record_transformer
  <record>
    env prod
  </record>
</filter>

<match app.**>
  @type stdout
</match>
EOF

# Validate the config before running it
docker run --rm \
  -v /tmp/fluent-day33/logs:/logs:ro \
  -v /tmp/fluent-day33/fluent.conf:/fluentd/etc/fluent.conf:ro \
  fluent/fluentd:latest --dry-run -c /fluentd/etc/fluent.conf

# Run it
docker run --rm --name fluentd-day33 \
  -v /tmp/fluent-day33/logs:/logs:ro \
  -v /tmp/fluent-day33/fluent.conf:/fluentd/etc/fluent.conf:ro \
  fluent/fluentd:latest -c /fluentd/etc/fluent.conf
```

`read_from_head true` is for this demo only, so existing lines are read; in production the `pos_file` position decides, and a fresh Fluentd normally starts at the *end* of the file. Same result as Step 2: info and error records with `env=prod`, no debug line. Stop with Ctrl+C.

### Step 5 — The production buffer (Fluentd)

`stdout` has no buffer. A real destination gets one — this is the block that survives a backend outage:

```xml
<match app.**>
  @type forward
  <server>
    host fluentd-aggregator
    port 24224
  </server>
  <buffer>
    @type file
    path /var/log/fluentd/buffer/forward
    flush_mode interval
    flush_interval 5s
    chunk_limit_size 8MB
    total_limit_size 512MB
    retry_forever true
    overflow_action block
  </buffer>
</match>
```

Read it as a promise: chunks wait on disk, flush every 5 seconds, retry forever, and when 512 MB is full, block the input (backpressure) instead of dropping. Every number here is a decision — buffer size divided by log rate equals the outage length you can survive.

And the receiving side of the forward protocol is one block in the aggregator's config:

```xml
<source>
  @type forward
  port 24224
  bind 0.0.0.0
</source>
```

That is the whole two-tier pattern from Section 2: Fluent Bit (or Fluentd) forwarders on the nodes, this source on the aggregators, then `<match>` blocks routing onward.

---

## 7. Key terms from today

- **Log pipeline** — collect → parse → filter → buffer → route → deliver; the layer between apps writing logs and backends storing them.
- **Tag** — the dot-separated label on every event (`app.checkout`) that routing patterns match against.
- **Record** — the fields of one event, like a JSON object; plus its tag and timestamp, that is the whole event.
- **Parser** — turns a raw line into fields (JSON, regex, nginx, syslog, CRI/multiline for stack traces).
- **Filter** — transforms or drops records in flight: `grep` (keep/drop by pattern), `modify` / `record_transformer` (add/rename/remove fields), `kubernetes` (pod metadata).
- **Position file** — Fluent Bit `DB`, Fluentd `pos_file`: remembers inode + offset per file so restarts neither duplicate nor skip lines.
- **Buffer / chunk** — records waiting for delivery, grouped into chunks; memory or file backed, with flush, retry, and overflow policy.
- **Backpressure** — when the destination is slower than the source, the pipeline slows the input (`Mem_Buf_Limit` pause, `overflow_action block`) instead of growing memory until it dies.
- **Forward protocol** — the shared Fluent Bit ↔ Fluentd protocol (port 24224) behind the two-tier agent-plus-aggregator layout.
- **All-match vs first-match** — Fluent Bit delivers to every matching output; Fluentd delivers to the first matching `<match>` (use `copy` for several).

---

## 8. Common mistakes

1. **No position file, or position on ephemeral disk.** Every agent restart re-reads files (duplicate flood, double billing) or skips lines. Set `DB` / `pos_file` and put it on persistent storage.
2. **Routing pattern surprises.** `<match **>` placed first in Fluentd swallows everything below it; in Fluent Bit, a second output matching the same tag silently duplicates delivery. Order specific-to-general, and test with `stdout` before real destinations.
3. **Memory-only buffering for logs you cannot lose.** A node reboot during a backend outage erases the buffer. Use filesystem buffering (Fluent Bit) or file buffers (Fluentd), sized for the outage you must survive.
4. **No backpressure limits.** Without `Mem_Buf_Limit` / buffer total limits, a down backend turns into an OOM-killed agent — and then you lose the logs *and* the agent. Cap it, and alert on buffer/retry metrics.
5. **High-cardinality Loki labels from the pipeline.** Promoting `order_id`, `user_id`, or pod name to labels via `Label_keys` explodes Loki streams (Day 10). Labels are for `service`, `env`, `level` — the rest stays in the line.
6. **Heavy regex parsing on every node.** Parsing is CPU you pay on every machine, forever. Ship JSON from the app, keep agent filters light, and push complex transforms to the aggregator or query time.

---

## 9. Recap — the 5 things to remember

1. **A log pipeline collects, parses, filters, buffers, and routes** — apps just write lines; policy (drop debug, add `env`, split destinations) lives in agent config.
2. **Fluent Bit is the small C agent** (a few MB, ~100 built-in plugins, logs/metrics/traces) for every node; **Fluentd is the flexible Ruby+C aggregator** (tens of MB, 1,000+ gem plugins) for central routing.
3. **Tags drive routing, with opposite defaults**: Fluent Bit sends to all matching outputs; Fluentd sends to the first matching `<match>` unless you use `copy`.
4. **Reliability is configuration**: position files (`DB` / `pos_file`) prevent duplicates and skips across restarts; file buffers plus retry survive backend outages; `Mem_Buf_Limit` and buffer limits provide backpressure instead of OOM.
5. **The two-tier layout** — Fluent Bit forwarders to Fluentd aggregators over the forward protocol (24224) — is powerful but optional; one well-configured agent direct to Loki/OpenSearch is enough until plugins or central control demand more.

**Tomorrow — Day 34:** Log sinks — routing logs in GCP, AWS, and Azure, where the cloud platform itself becomes the pipeline.

---

*Sources checked for this lesson: Fluent Bit official manual — data pipeline stages (input, parser, filter, buffer, router by tag, output), backpressure and `Mem_Buf_Limit` (input pause/resume, tail keeps its file offset), filesystem buffering, and the `loki` output (labels, record-accessor label keys, at least one label required). Fluentd official documentation — `in_tail` (`path`, `pos_file` resume after restart, `<parse>` with `@type json`, starts at file tail by default) and config syntax (`<source>` / `<filter>` / `<match>`, record as JSON object); Fluentd FAQ — Fluent Bit vs Fluentd (C vs C & Ruby, ~450 KB vs ~40 MB, zero dependencies vs Ruby gems, plugin counts, Apache 2.0). Docker images: `fluent/fluent-bit` with config at `/fluent-bit/etc/fluent-bit.conf`, and `fluent/fluentd` with config mounted at `/fluentd/etc` and `-c` to select it.*
