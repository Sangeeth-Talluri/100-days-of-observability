# Day 37 — Parsing and Transforming Logs in the Pipeline

**In one line:** Parsing turns one raw log line into named fields, and transforming then cleans those fields — same names, right types, secrets removed, useful context added — so every log that reaches storage is already easy to search, group, and alert on.

---

## 1. Explain it like I'm five

Imagine a post office that receives letters with everything written in one long sentence on the envelope:

> "For Maria, house 42, urgent, please deliver before Friday, sender is the bank"

A worker must read the whole sentence every time to decide anything. Slow, and mistakes are easy.

So the post office adds a sorting desk at the door. The desk reads each envelope **once** and sticks labels on it: `name=Maria`, `house=42`, `priority=urgent`, `sender=bank`. After that, anyone can sort, count, and find letters by label — nobody re-reads the sentence.

That sorting desk is your **log pipeline**. The raw line is the envelope. **Parsing** is reading the sentence and pulling out the pieces. **Transforming** is fixing the labels: writing `priority` the same way on every letter, removing a private note that should never be stored, and adding the city stamp. Do it once, at the door, and every later step — search, dashboards, alerts — becomes simple.

---

## 2. The real definition

**Parsing** = taking a raw log line (a string) and extracting named, typed fields from it.

```
Raw:    203.0.113.10 - - [25/Dec/2026:08:04:02 +0000] "POST /checkout HTTP/1.1" 500 1234 0.842
Parsed: client_ip=203.0.113.10  method=POST  path=/checkout  http_status=500  bytes=1234  duration_s=0.842
```

**Transforming** = changing the parsed record before storage. The common jobs:

| Job | Example |
|---|---|
| **Rename / normalize** | `msg`, `message`, and `log` from three services all become `message`; `WARN`, `warning`, `W` all become `warn` |
| **Convert types** | `"500"` (text) → `500` (number), so you can do `http_status >= 500` and averages |
| **Fix the timestamp** | Parse the time inside the line and use it as the event time, not the arrival time |
| **Enrich** | Add `service`, `env`, `cluster`, `version` from the agent's knowledge of where the log came from |
| **Redact** | Delete or mask `password`, `authorization`, card numbers, emails — before storage, not after |
| **Drop noise fields** | Remove huge stack traces from info logs, internal debug fields nobody queries |
| **Join multiline** | Glue a Java stack trace's 40 lines back into one event (multiline handling) |
| **Derive new fields** | `level=error` when `http_status >= 500`; `route=/users/{id}` from `path=/users/9182` |

### Where in the pipeline?

You can parse at four places. Each has a trade-off:

1. **In the app** (structured JSON logging, Day 27). Best place — the app already knows the fields, so there is nothing to guess. But you cannot fix old/third-party software this way.
2. **In the agent** on the node (Fluent Bit, Alloy, Vector — Days 30, 33). Close to the source, spreads CPU across nodes, can redact before data leaves the machine. Config changes roll out with the agent.
3. **In a central collector/gateway** (OpenTelemetry Collector, Day 45). One place to enforce one schema for everyone. But it is a bottleneck and a single point to scale and protect.
4. **At query time** (LogQL `| json`, Day 31; Elasticsearch ingest pipelines sit between 3 and 4). Flexible — you can parse differently tomorrow — but you pay the parsing cost on **every query**, and you stored the secrets you meant to remove.

Rule of thumb: **emit structured if you can; parse at the agent what you cannot; normalize and redact as early as possible; keep query-time parsing for exploration.**

### The formats you will meet

- **JSON** — easiest and safest; a real parser, no guessing.
- **logfmt** (`level=error msg="disk full"`) — also easy, key=value pairs.
- **Regex / grok** — for fixed text formats like nginx access logs and syslog. Powerful, but brittle: if the format changes, the regex silently stops matching.
- **Syslog, CEF, vendor formats** — use the pipeline's built-in parser for these instead of hand-writing regex.

---

## 3. A real example

Your checkout service runs behind nginx. The app logs JSON, but nginx logs plain text access lines. During an incident you ask: *"How many 500s on /checkout in the last hour, and how slow were they?"*

**Without pipeline parsing:** The access lines are stored as one text blob. Every query must regex the blob, the status is text so ">= 500" does not work cleanly, and each engineer writes a slightly different regex. One person's count says 312, another's says 298. Nobody trusts the number.

**With pipeline parsing:** The agent parses each line once into `method`, `path`, `http_status` (number), `duration_s` (number), adds `service=checkout` and `env=prod`, and derives `level`. Now the question is one short query, the same for everyone, and tomorrow's alert (Day 38) can count `level=error` directly. The raw line can still be kept in a `raw` field for the rare case where you need the original.

That is the value: **parse once, correctly, in one place — instead of badly, many times, in every query.**

---

## 4. What problem does it solve?

- **Unsearchable text.** Fields can be filtered, grouped, and counted. Blobs can only be grepped.
- **Schema chaos.** Ten services, ten names for the same thing (`level`/`severity`/`lvl`). Normalizing in the pipeline gives one schema to query and alert on.
- **Wrong types.** Text `"500"` cannot be averaged or compared as a number. Type conversion in the pipeline fixes it once.
- **Secrets in storage.** Redaction at the agent means passwords and tokens never reach disk, backups, or another vendor. Deleting them later is much harder.
- **Broken correlation.** The pipeline is where you make sure `service.name` and `trace_id` exist and are spelled the same as in traces and metrics (Day 36).
- **Cost.** Dropping noise fields and deriving a low-cardinality `route` instead of storing every unique `path` as a label keeps indexes small (Days 10, 35).

---

## 5. When to use it — and when NOT to

**Always:**

- Parse any non-JSON source you query regularly (access logs, syslog, database logs).
- Normalize level names and the message field across services.
- Redact known secret fields at the earliest point you control.
- Convert numeric fields you will compare or average (status, duration, bytes).

**Careful — the honest trade-offs:**

- **Do not parse what nobody queries.** Every regex costs CPU on every line, forever. Parse the fields you filter, group, or alert on; leave the rest in the message.
- **Do not make high-cardinality fields into labels.** `user_id`, full `path`, `trace_id` as Loki/Prometheus-style labels will explode your index (Day 10). Keep them as fields inside the line, not labels.
- **Do not silently drop parse failures.** If the format changes and your regex stops matching, dropping those lines means losing exactly the logs from the new, possibly broken, deploy. Keep the raw line, tag it `parse_error=true`, and count failures.
- **Do not over-transform.** If the pipeline renames and reshapes everything, debugging gets hard: the stored log no longer looks like what the app printed. Keep `raw` during rollout, and change one thing at a time.
- **Regex is a contract.** A regex parser is a promise about a format. Version it, test it with sample lines, and alert when the failure rate rises.

---

## 6. Technical implementation

We will parse an nginx-style access line with **Vector** (a pipeline tool like Fluent Bit; its transform language is called VRL), then see the same job in Fluent Bit, Grafana Alloy, and the OpenTelemetry Collector.

### Step 1: A runnable Vector pipeline

Save as `vector.yaml`:

```yaml
sources:
  stdin_in:
    type: stdin

transforms:
  parse_access:
    type: remap
    inputs: [stdin_in]
    source: |
      fields, err = parse_regex(.message, r'^(?<client_ip>\S+) \S+ \S+ \[(?<time>[^\]]+)\] "(?<method>[A-Z]+) (?<path>\S+) [^"]*" (?<http_status>\d{3}) (?<bytes>\d+) (?<duration_s>[\d.]+)$')
      if err == null {
        . |= fields
        .http_status = to_int!(.http_status)
        .bytes = to_int!(.bytes)
        .duration_s = to_float!(.duration_s)
        .service = "checkout"
        if .http_status >= 500 {
          .level = "error"
        } else if .http_status >= 400 {
          .level = "warn"
        } else {
          .level = "info"
        }
        del(.message)
        del(.time)
      } else {
        .parse_error = true
      }
      del(.authorization)

sinks:
  console_out:
    type: console
    inputs: [parse_access]
    encoding:
      codec: json
```

Feed it two lines — one good, one broken on purpose:

```bash
printf '%s\n%s\n' \
  '203.0.113.10 - - [25/Dec/2026:08:04:02 +0000] "POST /checkout HTTP/1.1" 500 1234 0.842' \
  'this line does not match the format' \
  | vector --config vector.yaml
```

What to look for in the output (Vector also adds `host`, `source_type`, and `timestamp`):

```json
{"client_ip":"203.0.113.10","method":"POST","path":"/checkout","http_status":500,"bytes":1234,"duration_s":0.842,"service":"checkout","level":"error", ...}
{"message":"this line does not match the format","parse_error":true, ...}
```

Three things to notice:

1. `http_status` is now the **number** `500`, not the text `"500"` — queries and alerts can compare it.
2. The broken line is **kept and tagged**, not dropped. In production you would count `parse_error` and alert if it spikes after a deploy.
3. The `!` in `to_int!` means "this must not fail." We only reach it after the regex matched, so the value is known to be digits. For untrusted fields, handle the error like we did with `parse_regex` instead of using `!`.

### Step 2: The same job in Fluent Bit (Day 33)

Fluent Bit splits it into a **parser** (in `parsers.conf`) and **filters**:

```ini
# parsers.conf
[PARSER]
    Name        nginx_access
    Format      regex
    Regex       ^(?<client_ip>[^ ]*) [^ ]* [^ ]* \[(?<time>[^\]]*)\] "(?<method>\S+) (?<path>\S+)[^"]*" (?<http_status>[0-9]+) (?<bytes>[0-9]+) (?<duration_s>[0-9.]+)$
    Time_Key    time
    Time_Format %d/%b/%Y:%H:%M:%S %z
    Types       http_status:integer bytes:integer duration_s:float
```

```ini
# fluent-bit.conf (extract)
[SERVICE]
    Parsers_File parsers.conf

[INPUT]
    Name   tail
    Path   /var/log/nginx/access.log
    Tag    nginx.access
    Parser nginx_access

[FILTER]
    Name   modify
    Match  nginx.access
    Add    service checkout
    Add    env production
    Remove authorization

[OUTPUT]
    Name  stdout
    Match nginx.access
```

`Time_Key` + `Time_Format` make the event time the time **inside** the line — important when logs arrive late. `Types` does the text→number conversion. The `modify` filter does enrichment and redaction.

### Step 3: The same job in Grafana Alloy (Day 30)

Alloy's `loki.process` runs **stages** in order. Extract fields, promote only low-cardinality ones to labels, set the output:

```alloy
loki.process "access" {
  forward_to = [loki.write.default.receiver]

  stage.regex {
    expression = `^(?P<client_ip>\S+) \S+ \S+ \[[^\]]+\] "(?P<method>[A-Z]+) (?P<path>\S+) [^"]*" (?P<http_status>\d{3})`
  }

  stage.labels {
    values = {
      method = "",
      // http_status has few values, so it is safe as a label.
      // path and client_ip are NOT safe labels (Day 10) — leave them in the line.
      http_status = "",
    }
  }

  stage.static_labels {
    values = {
      service = "checkout",
      env     = "production",
    }
  }
}
```

### Step 4: Normalizing in the OpenTelemetry Collector (Day 45 preview)

When logs already arrive structured, the Collector's **transform processor** (language: OTTL) renames and cleans attributes centrally:

```yaml
processors:
  transform:
    error_mode: ignore
    log_statements:
      - set(log.attributes["service.name"], "checkout") where log.attributes["service.name"] == nil
      - set(log.severity_text, "ERROR") where log.attributes["http_status"] >= 500
      - delete_key(log.attributes, "authorization")
```

`error_mode: ignore` means one bad statement logs an error and moves on, instead of dropping your data — the same "never lose logs silently" rule as parse failures.

### Step 5: Query-time parsing, for contrast (Day 31)

If the line was stored as JSON, LogQL can still parse at query time:

```logql
{service="checkout"} | json | level = "error"
```

Useful for exploration. But notice: this parses on **every query**, and it cannot un-store a secret. Pipeline parsing is parse-once; query parsing is parse-forever.

### Test your parser like code

Keep 5–10 real sample lines (including ugly ones: `-` for missing bytes, IPv6 addresses, paths with query strings) in your repo next to the config, and run them through the pipeline in CI before deploying a parser change. A parser change is a code change.

---

## 7. Key terms

| Term | Meaning |
|---|---|
| **Parsing** | Extracting named fields from a raw log line |
| **Transforming** | Renaming, converting, enriching, redacting, or dropping fields after parsing |
| **Schema normalization** | Making every service use the same field names and values (`level=error` everywhere) |
| **Enrichment** | Adding context the line does not carry (`service`, `env`, `cluster`) |
| **Redaction** | Removing or masking secrets/PII before storage |
| **Multiline** | Joining one event that spans many lines (stack traces) back into one record |
| **Parse failure** | A line the parser could not match; keep it, tag it, count it |
| **Grok** | Named, reusable regex patterns (Logstash tradition) for text formats |
| **VRL / OTTL** | The transform languages of Vector and the OpenTelemetry Collector |

---

## 8. Common mistakes

1. **Dropping lines that fail to parse.** The format changed, the regex broke, and the pipeline quietly threw away the new deploy's logs. Keep the raw line, add `parse_error=true`, and alert on the failure rate.
2. **Promoting every parsed field to a label.** `path=/users/9182` and `client_ip` as labels create a new stream per value and blow up Loki/Prometheus-style indexes (Day 10). Labels are for few, stable values: `service`, `env`, `level`, `method`.
3. **Parsing with regex what the app could emit as JSON.** Regex is brittle and costs CPU on every line. Fix the app's logging first (Day 27); use pipeline regex for software you do not control.
4. **Redacting at query time.** If the password reached storage, it is in backups and exports too. Redact in the agent, before the data leaves the machine.

---

## 9. Recap

1. Parsing turns a raw line into named, typed fields; transforming cleans those fields into one shared schema.
2. Parse as early as you can: structured in the app first, then the agent, then a central collector; query-time parsing is for exploration.
3. The high-value transforms are: normalize names/levels, convert types, fix timestamps, enrich with service/env, redact secrets, derive low-cardinality fields like `route` and `level`.
4. Never drop parse failures silently — keep the raw line, tag it, count it, alert on it.
5. Parsed fields are not automatically labels; high-cardinality values stay inside the line.

**Tomorrow:** Day 38 — Log-based metrics and log alerting: turning these clean fields into counters and alerts.
