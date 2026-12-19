# Day 31 — LogQL: Querying Logs Like Metrics

**In one line:** LogQL is Loki's query language — first pick log streams by their labels, then filter and parse the lines in a pipeline, and when you need a number instead of lines, wrap the same query in a function like `rate()` or `count_over_time()` to turn logs into metrics.

---

## 1. Explain it like I'm five

Yesterday (Day 30) the delivery worker brought labelled boxes of letters to the warehouse (Loki). Today we learn how to ask the warehouse questions.

Imagine you ask in three steps:

1. **"Bring me the boxes labelled `service=checkout`, `env=prod`."** — That is the *stream selector*. The warehouse only opens those boxes. This is fast because the label is the index (Day 29).
2. **"From those letters, keep only the ones that say `payment_failed`. Then read the fields inside each letter — level, status, duration — and keep only the slow ones."** — That is the *pipeline*: line filters first, then a parser, then label filters.
3. **"Now don't show me letters. Count them. How many errors per second in the last 5 minutes?"** — That is a *metric query*. The same question, but the answer is a number you can put on a graph or an alert.

That is all of LogQL: **select streams → filter/parse lines → optionally count**. If you learned PromQL (Days 14–15), the shape will feel familiar on purpose — LogQL was designed to look like PromQL.

---

## 2. The real definition

**LogQL** is Grafana Loki's PromQL-inspired query language. There are two kinds of queries:

- **Log queries** return log lines (text).
- **Metric queries** return numbers (time series) computed from log lines.

Every query starts with a **log stream selector** in curly braces. A log query can then add a **log pipeline**. A metric query wraps a log query in a range function with a time window like `[5m]`.

```logql
{service="checkout", env="prod"} |= "payment_failed" | json | status >= 500
└────────── selector ───────────┘ └─ line filter ─┘ └parser┘ └ label filter ┘

sum(rate({service="checkout", env="prod"} |= "payment_failed" [5m]))
└────── metric query: errors per second, summed across streams ──────┘
```

### The stream selector (always first, always required)

The selector picks streams by their labels — the only thing Loki indexes. Matchers:

| Operator | Meaning | Example |
|---|---|---|
| `=` | exactly equal | `{service="checkout"}` |
| `!=` | not equal | `{env!="staging"}` |
| `=~` | regex matches (fully anchored — must match the whole value) | `{service=~"checkout\|cart"}` |
| `!~` | regex does not match | `{service!~"test-.*"}` |

The selector decides how much data Loki must open. A narrow selector (`service` + `env` + `namespace`) is the single biggest speed lever you have. A selector like `{env="prod"}` alone opens every production stream — legal, but slow and expensive at scale.

### The pipeline (left to right, each stage sees fewer lines)

Pipeline stages run in order, per line. If a stage drops a line, later stages never see it. There are four kinds of stages:

**1. Line filters** — keep/drop by the raw text. This is a distributed `grep` over the selected streams:

| Operator | Meaning |
|---|---|
| `\|= "error"` | line contains `error` (case-sensitive) |
| `!= "timeout"` | line does not contain `timeout` |
| `\|~ "status=5.."` | line matches the regex (RE2 syntax, not anchored) |
| `!~ "health.*check"` | line does not match the regex |

Line filters are the cheapest filter after the selector, so put them **first**, before any parser. `{job="mysql"} |= "error" | json` runs faster than parsing every line and filtering after.

**2. Parsers** — extract fields from inside the line and turn them into labels *at query time*. This is Loki's "schema at query" idea: you did not index these fields when writing, you extract them when reading.

| Parser | For lines like | Notes |
|---|---|---|
| `\| json` | `{"level":"error","status":500}` | Nested keys flatten with `_` (`response.status` → `response_status`); arrays are skipped |
| `\| logfmt` | `level=error status=500` | `key=value` pairs; `--strict` stops at a malformed pair |
| `\| pattern "<ip> - <method> <path> <status>"` | fixed-layout text (access logs) | `<name>` captures, `<_>` skips; easier and faster than regexp |
| `\| regexp "(?P<status>\\d+)"` | irregular text | Each named group `(?P<name>...)` becomes a label |
| `\| unpack` | lines packed by Alloy's pack stage | Restores packed labels |

You can extract only the fields you need: `| json level, status, duration_ms` or rename while extracting: `| json code="response.status"`. Extracting everything from wide JSON lines is wasted work.

Two parser behaviors to know:

- If a line does not parse, it is **not dropped**. It gets an `__error__` label and continues. Filter with `| __error__=""` when you want only clean lines.
- If an extracted name collides with a stream label, the extracted one is renamed with an `_extracted` suffix (e.g. `service_extracted`), so stream labels are never silently overwritten.

**3. Label filters** — compare extracted (or stream) labels with typed values:

```logql
| json | level="error"                  # string comparison (=, !=, =~, !~)
| json | status >= 500                  # number comparison
| logfmt | duration > 2s                # duration comparison
| logfmt | bytes_consumed > 20MB        # byte-size comparison
| json | status >= 500 and duration_ms > 1000
```

Combine with `and` / `or` (comma or space also means `and`); `and` binds tighter than `or`, parentheses override.

**4. Formatters** — reshape the result for reading. They change only the query output, never the stored data:

```logql
| json | line_format "{{.level}} {{.event}} status={{.status}} took {{.duration_ms}}ms"
| json | label_format severity=level        # rename an extracted label
| json | drop order_id, trace_id            # drop labels from the result
```

`line_format` uses Go templates; every label is available as `{{.name}}`. This is how you turn wide JSON into one readable line in Grafana Explore.

### Metric queries — logs become numbers

Wrap a log query in a **range aggregation** with a time window, and you get a time series:

| Function | Returns |
|---|---|
| `count_over_time({...} [5m])` | number of matching lines in the window, per stream |
| `rate({...} [5m])` | matching lines per second |
| `bytes_over_time({...} [5m])` / `bytes_rate({...} [5m])` | log volume in bytes / bytes per second |
| `absent_over_time({...} [5m])` | `1` if no lines matched — useful for "service went silent" alerts |

Then aggregate across streams with PromQL-style operators — `sum`, `avg`, `max`, `topk`, with `by (...)` / `without (...)` grouping. Extracted labels can be grouped on too:

```logql
sum by (level) (count_over_time({service="checkout"} | json [5m]))
```

**Unwrap** goes one step further: use a numeric field *inside* the line as the sample value.

```logql
avg_over_time({service="checkout"} | json | unwrap duration_ms | __error__="" [5m])
quantile_over_time(0.95, {service="checkout"} | json | unwrap duration_ms | __error__="" [5m])
```

That is average and p95 latency computed from log lines — no histogram metric required. (`unwrap duration_seconds(duration)` converts Go-duration strings like `1.5s`; `unwrap bytes(size)` converts byte strings.) The `| __error__=""` after unwrap drops lines whose value could not be converted — in metric queries, parse errors otherwise fail the query.

An `offset` modifier shifts a range into the past for comparisons: `count_over_time({service="checkout"}[5m] offset 1h)` — note `offset` goes immediately after the `[5m]`, inside the function.

---

## 3. A real example

Checkout errors are spiking. The on-call engineer works in Grafana Explore with the Loki data source, narrowing step by step:

```logql
# 1. All checkout prod lines (too many — start narrowing)
{service="checkout", env="prod"}

# 2. Only failures (line filter first — cheap)
{service="checkout", env="prod"} |= "payment_failed"

# 3. Parse and keep server errors that were also slow
{service="checkout", env="prod"} |= "payment_failed" | json | status >= 500 and duration_ms > 1000

# 4. Make it readable
{service="checkout", env="prod"} |= "payment_failed" | json
  | line_format "{{.level}} order={{.order_id}} status={{.status}} {{.duration_ms}}ms {{.error}}"
```

Then the question changes from "show me" to "how bad":

```logql
# Error ratio: failed payments per second / all checkout lines per second
sum(rate({service="checkout", env="prod"} |= "payment_failed" [5m]))
/
sum(rate({service="checkout", env="prod"} [5m]))

# Which error codes dominate?
sum by (status) (count_over_time({service="checkout", env="prod"} | json | level="error" [15m]))

# p95 latency from the logs themselves
quantile_over_time(0.95, {service="checkout", env="prod"} | json | unwrap duration_ms | __error__="" [5m])
```

One language covered the whole incident: find the lines, read them, count them, alert on the ratio. That ratio query is exactly what a Loki alert rule (Day 38) will run every minute.

---

## 4. What problem does it solve?

1. **Finding lines without a full-text index.** Loki indexes only labels (Day 29), so LogQL's job is to narrow by selector first, then grep/parse only what survives. The query language *is* the cost model, made visible.
2. **Schema at query time.** Fields you never indexed (`status`, `duration_ms`, `order_id`) become filterable labels when you parse. No re-indexing, no schema migration — write the parser in the query.
3. **Logs that answer metric questions.** Error rates, top error codes, p95 latency, "no logs in 10 minutes" — computed from lines you already store, in the same syntax family as PromQL.
4. **One skill across signals.** Selectors, `rate()`, `sum by (...)`, `[5m]` windows — the PromQL mental model (Days 14–15) transfers directly. Teams learn one shape of query for metrics and logs.

---

## 5. When to use it — and when NOT to

**Use LogQL when:** Loki is your log backend; you are debugging in Grafana Explore; you need log-derived numbers for dashboards/alerts (error ratio, log volume, silence detection); your lines are structured (JSON/logfmt) so parsers can extract fields.

**Honest trade-offs — think twice when:**

- **You need true full-text search over everything.** LogQL greps only the streams your selector picked, over the time range you asked. Searching "any line containing this user ID, any service, last 30 days" is an Elasticsearch/OpenSearch-shaped question (Day 32) — or a sign the ID belongs in structured metadata / a trace, not a log grep.
- **The metric matters for SLOs at high volume.** Log-derived metrics re-scan lines on every evaluation. For a core SLO, a real Prometheus histogram/counter (scraped once, queried cheaply) is usually more accurate and cheaper than `unwrap` over millions of lines. LogQL metrics shine for the long tail: rare errors, per-error-code counts, things you did not think to instrument.
- **Lines are unstructured prose.** Parsers need structure. Free-text logs force fragile `regexp` extraction; fix the logging (Days 26–27) instead of heroics in the query.
- **The selector is too wide.** `{env="prod"} |~ ".*error.*"` over 7 days will time out or hit query limits. Narrow the selector, shorten the range, add a plain `|=` filter before any regex. If you cannot narrow, the label set (Day 30) needs work.

---

## 6. Hands-on: query a local Loki with LogQL

You will run Loki in Docker (same setup as Day 29), push a few JSON checkout lines, then run log queries and metric queries with `curl`. Everything here also works by pasting the query into Grafana Explore.

### Step 1 — Start Loki and push sample lines

```bash
docker run -d --name loki-day31 -p 127.0.0.1:3100:3100 grafana/loki:3.7.11 \
  -config.file=/etc/loki/local-config.yaml
curl -s http://localhost:3100/ready    # wait until it answers "ready"
```

Push six JSON lines into one stream. Note what is a **label** (`service`, `env` — few, bounded) and what stays **inside the line** (`order_id`, `status`, `duration_ms` — extracted later by the parser):

```bash
TS=$(date +%s%N)
curl -s -X POST http://localhost:3100/loki/api/v1/push \
  -H 'Content-Type: application/json' \
  --data-raw "{
    \"streams\": [{
      \"stream\": {\"service\": \"checkout\", \"env\": \"prod\"},
      \"values\": [
        [\"$TS\", \"{\\\"level\\\":\\\"info\\\",\\\"event\\\":\\\"order_placed\\\",\\\"order_id\\\":\\\"ord_1\\\",\\\"status\\\":200,\\\"duration_ms\\\":120}\"],
        [\"$((TS+1000000000))\", \"{\\\"level\\\":\\\"info\\\",\\\"event\\\":\\\"order_placed\\\",\\\"order_id\\\":\\\"ord_2\\\",\\\"status\\\":200,\\\"duration_ms\\\":180}\"],
        [\"$((TS+2000000000))\", \"{\\\"level\\\":\\\"error\\\",\\\"event\\\":\\\"payment_failed\\\",\\\"order_id\\\":\\\"ord_3\\\",\\\"status\\\":502,\\\"duration_ms\\\":2400}\"],
        [\"$((TS+3000000000))\", \"{\\\"level\\\":\\\"error\\\",\\\"event\\\":\\\"payment_failed\\\",\\\"order_id\\\":\\\"ord_4\\\",\\\"status\\\":500,\\\"duration_ms\\\":900}\"],
        [\"$((TS+4000000000))\", \"{\\\"level\\\":\\\"warn\\\",\\\"event\\\":\\\"payment_retry\\\",\\\"order_id\\\":\\\"ord_5\\\",\\\"status\\\":429,\\\"duration_ms\\\":300}\"],
        [\"$((TS+5000000000))\", \"{\\\"level\\\":\\\"info\\\",\\\"event\\\":\\\"order_placed\\\",\\\"order_id\\\":\\\"ord_6\\\",\\\"status\\\":200,\\\"duration_ms\\\":150}\"]
      ]
    }]
  }"
```

No output and HTTP 204 means the push worked.

### Step 2 — Log queries: selector, line filter, parser, label filter

Log queries go to `/loki/api/v1/query_range`. Watch the result shrink as stages are added:

```bash
# a) Selector only — all 6 lines
curl -s -G http://localhost:3100/loki/api/v1/query_range \
  --data-urlencode 'query={service="checkout", env="prod"}' \
  --data-urlencode 'limit=10' | python3 -m json.tool

# b) Line filter — only the 2 payment_failed lines (cheap, before parsing)
curl -s -G http://localhost:3100/loki/api/v1/query_range \
  --data-urlencode 'query={service="checkout", env="prod"} |= "payment_failed"' \
  --data-urlencode 'limit=10' | python3 -m json.tool

# c) Parser + label filters — server errors slower than 1s (only ord_3)
curl -s -G http://localhost:3100/loki/api/v1/query_range \
  --data-urlencode 'query={service="checkout", env="prod"} | json | status >= 500 and duration_ms > 1000' \
  --data-urlencode 'limit=10' | python3 -m json.tool

# d) line_format — same lines, readable shape
curl -s -G http://localhost:3100/loki/api/v1/query_range \
  --data-urlencode 'query={service="checkout", env="prod"} | json | line_format "{{.level}} {{.event}} order={{.order_id}} status={{.status}} {{.duration_ms}}ms"' \
  --data-urlencode 'limit=10' | python3 -m json.tool
```

In (c), notice the extracted labels in the response (`level`, `status`, `duration_ms`, …) — the parser created them at query time; nothing was stored that way. In (d), the returned line is the formatted text, while the stored line is untouched.

### Step 3 — Metric queries: count, rate, group, unwrap

Metric queries are instant queries, so use `/loki/api/v1/query`:

```bash
# e) How many payment failures in the last 5 minutes?  -> 2
curl -s -G http://localhost:3100/loki/api/v1/query \
  --data-urlencode 'query=sum(count_over_time({service="checkout", env="prod"} |= "payment_failed" [5m]))' \
  | python3 -m json.tool

# f) Lines per level (grouping on an extracted label)
curl -s -G http://localhost:3100/loki/api/v1/query \
  --data-urlencode 'query=sum by (level) (count_over_time({service="checkout", env="prod"} | json [5m]))' \
  | python3 -m json.tool
# -> info=3, error=2, warn=1

# g) Average duration from inside the lines (unwrap)
curl -s -G http://localhost:3100/loki/api/v1/query \
  --data-urlencode 'query=avg_over_time({service="checkout", env="prod"} | json | unwrap duration_ms | __error__="" [5m])' \
  | python3 -m json.tool
# -> (120+180+2400+900+300+150)/6 = 675

# h) Error ratio — the alert-shaped query
curl -s -G http://localhost:3100/loki/api/v1/query \
  --data-urlencode 'query=sum(rate({service="checkout", env="prod"} | json | level="error" [5m])) / sum(rate({service="checkout", env="prod"} [5m]))' \
  | python3 -m json.tool
# -> 2/6 = 0.333...
```

Query (h) is the one to remember: a ratio built from two `rate()`s over the same stream. In production you would alert when it stays above a threshold — and guard the denominator, because dividing by zero (no traffic) returns no data, which your alert must treat as "unknown", not "healthy".

Clean up: `docker rm -f loki-day31`.

---

## 7. Key terms from today

- **LogQL** — Loki's PromQL-inspired query language; log queries return lines, metric queries return numbers.
- **Stream selector** — `{label="value", ...}`; required first part of every query; picks streams via the label index (`=`, `!=`, `=~`, `!~`, regex fully anchored).
- **Log pipeline** — stages after the selector, applied left to right per line: line filters, parsers, label filters, formatters.
- **Line filter** — `|=`, `!=`, `|~`, `!~` on raw line text; cheapest filter, put it before parsers.
- **Parser** — `| json`, `| logfmt`, `| pattern`, `| regexp`, `| unpack`; extracts fields into labels at query time ("schema at query"). Failed parses add `__error__`, they do not drop the line.
- **Label filter** — typed comparison on extracted/stream labels: `status >= 500`, `duration > 2s`, `level="error"`.
- **`line_format` / `label_format`** — Go-template reshaping of output lines/labels; stored data unchanged.
- **Range aggregation** — `count_over_time`, `rate`, `bytes_rate`, `absent_over_time` over a window like `[5m]`; turns a log query into a metric.
- **`unwrap`** — use a numeric field inside the line as the sample value (`avg_over_time`, `quantile_over_time`, …); pair with `| __error__=""`.

---

## 8. Common mistakes

1. **Wide selector, long range, regex filter.** `{env="prod"} |~ "error"` over a week scans everything and times out. Narrow the selector (service/namespace), shorten the range, use plain `|=` before `|~`.
2. **Parsing before filtering.** `| json | level="error"` parses every line; `|= "error" | json | level="error"` parses only survivors. Order stages cheap-first: selector → line filter → parser → label filter.
3. **Extracting every field.** Bare `| json` on wide lines creates dozens of labels per line. Extract only what you filter/group by: `| json level, status, duration_ms`.
4. **Forgetting `__error__` in metric queries.** One malformed line can fail an `unwrap` metric query. Add `| __error__=""` after `unwrap`, and remember failed parses are kept (not dropped) in log queries.
5. **Grouping by high-cardinality extracted labels.** `sum by (order_id) (...)` creates a series per order — the Day 10 cardinality trap, now at query time. Group by bounded fields (`level`, `status`, `event`); keep IDs for line-level reading.
6. **Treating log-derived ratios as exact.** If a request logs two error lines, or logging is sampled/dropped under load, the ratio counts *lines*, not *requests*. Fine for alerting on change; know what you are actually counting.

---

## 9. Recap — the 5 things to remember

1. **Every LogQL query starts with a stream selector** — labels are the index, so a narrow selector is the biggest speed and cost lever.
2. **The pipeline runs left to right**: line filters (`|=`, `!=`, `|~`, `!~`) first, then a parser (`json`/`logfmt`/`pattern`/`regexp`), then typed label filters, then `line_format` for readability.
3. **Parsers create labels at query time** ("schema at query") — extract only needed fields; failed parses get `__error__` instead of being dropped.
4. **Metric queries wrap log queries**: `count_over_time`/`rate`/`bytes_rate`/`absent_over_time` over `[5m]`, aggregated with `sum by (...)` — including grouping on extracted labels.
5. **`unwrap` turns fields into samples** for `avg_over_time`/`quantile_over_time` (latency from logs), always with `| __error__=""`; log-derived numbers count lines, so know their limits before alerting on them.

**Tomorrow — Day 32:** Elasticsearch and OpenSearch for logs — the full-text index approach, how it differs from Loki's label index, and when each one wins.

---

*Sources checked for this lesson: Grafana Loki documentation — Log queries (stream selector matchers and fully-anchored regex, pipeline stage order and line-filter-first performance guidance, line filter operators, label filter value types — string/duration/number/bytes — and `and`/`or` precedence, parsers: json flattening/arrays skipped/field extraction syntax, logfmt with `--strict`/`--keep-empty`, pattern captures and `<_>`, regexp named groups, unpack, `__error__` on parse failure, `_extracted` suffix on label collision, `line_format`/`label_format`/`drop`), Metric queries (log range aggregations `rate`/`count_over_time`/`bytes_rate`/`bytes_over_time`/`absent_over_time`, offset modifier placement, unwrap with `duration_seconds`/`bytes` conversion and `__error__` filtering, unwrapped aggregations including `quantile_over_time`, aggregation operators `sum`/`topk`/etc. with `by`/`without`), and the HTTP API as used on Day 29 (`POST /loki/api/v1/push`, `GET /loki/api/v1/query_range`, `GET /loki/api/v1/query`). Loki image `grafana/loki:3.7.11` as on Days 29–30.*
