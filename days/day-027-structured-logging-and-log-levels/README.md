# Day 27 — Structured Logging (JSON) and Log Levels Done Right

**In one line:** Structured logging means every log line is data with named fields — usually one JSON object per line — and log levels are a promise about seriousness, so machines can filter, group, and alert on your logs without guessing.

---

## 1. Explain it like I'm five

Yesterday's night guard wrote good notebook lines. But imagine the boss now has 500 guards in 500 warehouses, and asks: "Show me every broken lock this week, in all warehouses, sorted by time."

If each guard writes free sentences — "lock broke", "the lock on door 4 is broken!!", "Door 4: lock problem" — a person must read every page. A computer cannot help, because every guard says it differently.

Now imagine every guard fills the same small form:

```text
time: 03:05 | level: ERROR | warehouse: W-12 | event: lock_broken | door: 4
```

Now the boss's question is easy. Filter `event = lock_broken`. Done in seconds, across all 500 warehouses.

That form is **structured logging**. The fields have fixed names, the event name is always spelled the same way, and the changing facts sit in their own boxes. And the **level** (`ERROR`) is the guard's promise: "this one is serious." If guards mark every small thing `ERROR`, the boss stops trusting the word — and misses the real fire.

---

## 2. The real definition

**Structured logging** = writing each log record as structured data — named fields with values — instead of a free-text sentence. In practice today that almost always means **one JSON object per line**, written to stdout:

```json
{"timestamp": "2026-12-15T13:04:19.047Z", "level": "ERROR", "service": "checkout", "event": "payment_failed", "request_id": "92bc34e2", "order_id": "ord_1042", "duration_ms": 2003, "error_type": "TimeoutError"}
```

Compare with the unstructured version of the same event:

```text
2026-12-15 13:04:19 ERROR Payment failed for order ord_1042 after 2003 ms (TimeoutError) req 92bc34e2
```

A human can read both. A machine can only *reliably* use the first. With JSON, every tool in the pipeline — collector, Loki, Elasticsearch, CloudWatch, `jq` on your laptop — can ask exact questions: `level = ERROR AND error_type = TimeoutError`, grouped by `service`, counted per minute. With free text, every question becomes a fragile text search or a regex that breaks the day someone edits the sentence.

### The standard fields

Keep the same core fields on every line, in every service (Day 26 introduced these; now they become a contract):

| Field | Rule |
|---|---|
| `timestamp` | ISO 8601, UTC, with milliseconds: `2026-12-15T13:04:19.047Z`. Same format everywhere so lines sort correctly. |
| `level` | One of the agreed levels (below). Uppercase, same spelling in every language. |
| `service` | Who wrote it. Add `version` too if you can — "did this start after the deploy?" |
| `event` (or `message`) | Stable name, always spelled the same: `payment_failed`, never `Payment failed for order 1042!` |
| `request_id` / `trace_id` | On every line about a request. Set once, attached automatically (hands-on shows how). |
| Event fields | The facts: `order_id`, `duration_ms`, `status_code`, `error_type`. Numbers as numbers, not strings — `"duration_ms": 2003`, not `"2003"`, so tools can average and sort them. |

Two naming rules save pain later:

1. **Pick one naming style and never mix.** `snake_case` everywhere (`order_id`, `duration_ms`) is a safe choice. The day one service writes `orderId` and another writes `order_id`, every query needs both spellings forever.
2. **Same field, same meaning, same type.** If `duration_ms` is a number in one service and a string like `"2s"` in another, grouping and averaging break. Treat your log schema like an API — because your dashboards and alerts depend on it like one.

### Log levels done right

A level is a **severity promise**. The common set, from least to most serious:

| Level | Means | Example | In production |
|---|---|---|---|
| `DEBUG` | Detail for developers while building or deep-debugging | `cart_loaded`, cache hit/miss per item | Usually **off**. Turn on briefly for one service when needed. |
| `INFO` | Normal, important events. The story of the system working | `service_started`, `order_placed`, `payment_succeeded` | On. This is your default. |
| `WARN` / `WARNING` | Something is wrong or risky, but the system recovered or can continue | `payment_retry`, `cache_unavailable_using_db`, disk at 80% | On. Someone should look soon, not at 3 AM. |
| `ERROR` | An operation failed. A user or job was hurt, or work was lost | `payment_failed`, `email_send_failed` after retries | On. Each one should be worth investigating. |
| `FATAL` / `CRITICAL` | The process cannot continue and is about to die | Cannot connect to the database at startup, config missing | On. Rare by definition. |

How to choose, in one question each:

- "Would I want to know this happened, on a normal day?" → `INFO`
- "Did we recover by ourselves, but a human should check later?" → `WARN`
- "Did a user or a job fail because of this?" → `ERROR`
- "Is the process dying?" → `FATAL`
- "Is this only useful while I am developing?" → `DEBUG`

Three level rules that matter more than the table:

1. **Levels are a filter, not decoration.** Production runs at `INFO`, so `DEBUG` lines must be safe to lose. Never put the only copy of important evidence at `DEBUG`.
2. **`ERROR` must stay rare and real.** If a known, handled case (a declined card, a user typing a wrong password) logs `ERROR`, your error count stops meaning "users are hurt," alerts cry wolf, and the team learns to ignore them. Declined card = `INFO` or `WARN` with `error_type=CardDeclined`; payment system down = `ERROR`.
3. **One failure, one `ERROR` line.** If five layers each log the same exception as `ERROR`, one incident looks like five, and counts lie. Log the error once, where it is finally handled, with full context. Inner layers can add context or stay silent.

A note on names: languages differ — Python uses `WARNING` and `CRITICAL`, many Java/Go libraries use `WARN` and `FATAL`. Pick your team's spellings and normalize at the collector if services disagree, so queries use one spelling.

### Context that follows the request

Passing `request_id` by hand into every log call is error-prone — someone forgets, and that line becomes an orphan. The standard fix is **context**: set the ID once when the request arrives, store it in request-scoped storage (Python `contextvars`, Go `context.Context`, Java MDC), and let the log formatter attach it to every line automatically. The hands-on part does exactly this. The same trick carries `trace_id`, `user_id`, and `tenant_id`.

---

## 3. A real example

Monday, 10 AM. Support says: "Some customers cannot pay." Metrics show checkout error rate up from 0.5% to 6% since 09:40.

**With unstructured logs**, the on-call engineer greps `payment` and gets 40,000 lines in five spellings, most of them retries and declines mixed with real failures. An hour goes into reading.

**With structured logs and honest levels**, three queries settle it:

1. Count `ERROR` by `error_type`, last hour → `TimeoutError`: 1,180. Everything else: normal.
2. First `TimeoutError` line → 09:40:12, `provider=provider_b`, `version=1.4.2`. The deploy finished at 09:39.
3. Pull one `request_id` end to end → request → retry ×3 → `payment_failed`. Orders are marked unpaid, no double charge.

Root cause in minutes: the new version's calls to Provider B time out. Roll back or fail over. Notice what made this fast: the event name never changed spelling, `error_type` was a field (not buried in a sentence), `ERROR` meant "user hurt" (declines were not in the count), and every line carried the request ID. None of that is a tool feature. It is a writing habit, applied before the incident.

---

## 4. What problem does it solve?

1. **Machines can read your logs.** Filtering, grouping, counting, and alerting become exact field queries instead of fragile text searches and regexes.
2. **One question, all services.** Same field names everywhere means "all `ERROR` with `error_type=TimeoutError`" works across 50 services at once.
3. **Levels become a trustworthy signal.** Error rate from logs, `WARN` trends, and alert rules only work if levels mean what they promise.
4. **Cost control becomes possible.** You can drop or sample by level and event (`DEBUG` off, health-check `INFO` sampled) without reading content — Day 35 builds on this.
5. **New tools just work.** Loki, Elasticsearch, Cloud Logging, and friends all parse JSON natively. Structured lines need no per-service parsing rules to maintain (Day 37).

---

## 5. When to use it — and when NOT to

**Use structured JSON logging** for essentially every service that runs in production, especially in containers and Kubernetes where stdout is collected for you. It is the default choice, not an advanced one.

**Honest exceptions and trade-offs:**

- **Local development:** raw JSON is hard to read while coding. Many logging libraries can print pretty, colored text locally and JSON in production, from the same log calls. Use that switch; do not maintain two code paths.
- **Tiny scripts and CLI tools:** a human reading the terminal is the only consumer. Plain text is fine and friendlier.
- **Very high-volume hot paths:** JSON formatting costs some CPU, and verbose fields cost storage. The fix is usually fewer, better lines and honest levels — not going back to free text.
- **Humans still matter:** a stable event name plus fields is precise but terse. If a line needs a human sentence too, add a `message` field with the sentence *and* keep the structured fields. Never replace fields with the sentence.

And the Day 26 warnings still apply inside JSON: no secrets, no personal data, no giant payloads. JSON does not make a leaked token safer — it makes it easier to find.

---

## 6. Hands-on: JSON logs with levels and automatic context

A complete Python program, standard library only. It shows the three habits: JSON formatter, level controlled by environment, and `request_id` attached automatically via `contextvars` — set once, present on every line.

Save as `app.py`:

```python
import contextvars, json, logging, os, sys
from datetime import datetime, timezone

request_id = contextvars.ContextVar("request_id", default="-")

class JsonFormatter(logging.Formatter):
    def format(self, record):
        entry = {
            "timestamp": datetime.fromtimestamp(record.created, tz=timezone.utc)
                                  .isoformat().replace("+00:00", "Z"),
            "level": record.levelname,
            "service": "checkout",
            "event": record.getMessage(),
            "request_id": request_id.get(),          # attached automatically
        }
        for field in ("order_id", "duration_ms", "error_type"):
            if hasattr(record, field):
                entry[field] = getattr(record, field)
        if record.exc_info:
            entry["exception"] = self.formatException(record.exc_info)
        return json.dumps(entry)

handler = logging.StreamHandler(sys.stdout)
handler.setFormatter(JsonFormatter())
log = logging.getLogger("checkout")
log.setLevel(os.environ.get("LOG_LEVEL", "INFO").upper())  # level from environment
log.handlers = [handler]
log.propagate = False

request_id.set("92bc34e2")   # set once, when the request arrives
log.debug("cart_loaded", extra={"order_id": "ord_1042"})
log.info("payment_started", extra={"order_id": "ord_1042"})
log.warning("payment_retry", extra={"order_id": "ord_1042", "duration_ms": 2003})
log.error("payment_failed", extra={"order_id": "ord_1042", "duration_ms": 2003,
                                   "error_type": "TimeoutError"})
```

### Run it — production level (INFO)

```bash
python3 app.py > app.log
cat app.log
```

Expected: three lines. The `DEBUG` line is gone — filtered by level, exactly as in production. Every line carries `request_id` even though only one line of code set it:

```json
{"timestamp": "2026-12-15T13:04:32.342420Z", "level": "INFO", "service": "checkout", "event": "payment_started", "request_id": "92bc34e2", "order_id": "ord_1042"}
{"timestamp": "2026-12-15T13:04:32.342619Z", "level": "WARNING", "service": "checkout", "event": "payment_retry", "request_id": "92bc34e2", "order_id": "ord_1042", "duration_ms": 2003}
{"timestamp": "2026-12-15T13:04:32.342691Z", "level": "ERROR", "service": "checkout", "event": "payment_failed", "request_id": "92bc34e2", "order_id": "ord_1042", "duration_ms": 2003, "error_type": "TimeoutError"}
```

### Turn DEBUG on without changing code

```bash
LOG_LEVEL=DEBUG python3 app.py
```

Now four lines appear, starting with `cart_loaded` at `DEBUG`. This is the incident move: raise the level for one service, briefly, then put it back. (In Kubernetes you would change the env var and restart the pod, or use your framework's runtime level endpoint if it has one.)

### Ask machine questions with jq

```bash
# Every real failure: when, what, which order, what kind?
jq -r 'select(.level == "ERROR") | [.timestamp, .event, .order_id, .error_type] | @tsv' app.log

# How many lines per level? (Is ERROR rare and real?)
jq -s 'group_by(.level) | map({level: .[0].level, count: length})' app.log

# The full story of one request, in order
jq -c 'select(.request_id == "92bc34e2")' app.log
```

Expected output of the first two:

```text
2026-12-15T13:04:32.342691Z	payment_failed	ord_1042	TimeoutError
[
  { "level": "ERROR", "count": 1 },
  { "level": "INFO", "count": 1 },
  { "level": "WARNING", "count": 1 }
]
```

These three `jq` questions are the same questions you will ask Loki with LogQL (Day 31) and Elasticsearch with its query language (Day 32). The tool changes; the fields make it possible.

### Level audit for your own service (10 minutes)

Take one hour of production logs and count lines per level and per event. Then ask:

- Is `ERROR` a small, real set — or is a routine case (declines, 404s, retries) flooding it?
- Is one event 90% of `INFO` volume? (Health checks are the usual suspect — sample or drop them.)
- Does every `ERROR` line have an `error_type` you can group by?
- Could you turn on `DEBUG` for one instance right now, without a deploy?

---

## 7. Key terms from today

- **Structured logging** — log records as named fields with values, usually one JSON object per line, instead of free-text sentences.
- **Log level / severity** — the seriousness promise on each line: `DEBUG` < `INFO` < `WARN` < `ERROR` < `FATAL`. Production normally runs at `INFO`.
- **Event name** — the stable, always-same-spelling name of what happened (`payment_failed`). Facts go in fields, never inside the name.
- **Log schema** — your agreed set of field names, meanings, and types (`order_id`, `duration_ms` as a number). Treat it like an API.
- **Context (MDC / contextvars)** — request-scoped storage set once per request; the formatter stamps `request_id`/`trace_id` on every line automatically.
- **Normalization** — fixing spelling differences (`WARN` vs `WARNING`, `orderId` vs `order_id`) at the collector so queries use one form.

---

## 8. Common mistakes

1. **JSON wrapping a sentence.** `{"message": "Payment failed for order 1042 after 2003ms"}` is structured packaging around unstructured content — still unsearchable. Event name in one field, facts in their own fields.
2. **Everything at ERROR.** Declined cards, wrong passwords, and 404s are normal life, not system failures. If `ERROR` includes them, error counts and alerts stop meaning "users are hurt."
3. **The same failure logged at every layer.** Five `ERROR` lines for one exception make counts lie and timelines confusing. Log once, where it is handled, with full context.
4. **Numbers stored as strings.** `"duration_ms": "2003"` cannot be averaged or sorted correctly by most tools. Emit real JSON numbers and booleans.
5. **Inconsistent field names across services.** `order_id` here, `orderId` there, `orderID` in the new service — every cross-service query pays for it forever. Agree the schema once; enforce it in a shared logging library.
6. **DEBUG left on in production.** Volume and cost explode, and sensitive detail often hides at `DEBUG`. Default to `INFO`; raise the level briefly and deliberately.

---

## 9. Recap — the 5 things to remember

1. **One JSON object per line, same fields everywhere:** `timestamp` (UTC), `level`, `service`, stable `event` name, `request_id`, and the event's facts as typed fields.
2. **Facts in fields, never baked into sentences** — that is what lets machines filter, group, count, and alert on your logs.
3. **Levels are a promise:** `DEBUG` for developers (off in production), `INFO` for normal story, `WARN` for recovered-but-check-later, `ERROR` only when a user or job actually failed, `FATAL` when the process dies.
4. **Attach context automatically.** Set `request_id`/`trace_id` once per request; the formatter stamps every line. No orphans.
5. **Your log schema is an API.** One naming style, same field = same meaning and type, numbers as numbers — dashboards, alerts, and cost controls all depend on it.

**Tomorrow — Day 28:** Log aggregation architecture: agents, shippers, and sinks — how these lines travel from every pod and server into one place you can search.

---

*Sources checked for this lesson: Python standard library `logging` and `contextvars` documentation (levels `DEBUG`/`INFO`/`WARNING`/`ERROR`/`CRITICAL`, `extra` fields, context variables). The example program was run to verify its output at both `INFO` and `DEBUG` levels, and the `jq` queries were run against its output.*
