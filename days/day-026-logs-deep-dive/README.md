# Day 26 — Logs Deep Dive: What Makes a Good Log Line

**In one line:** A good log line is a small, complete story of one event — when it happened, how serious it was, who wrote it, what happened, and the IDs and facts you need to find it again and connect it to other evidence.

---

## 1. Explain it like I'm five

Imagine a night guard at a warehouse. Every hour, the guard writes in a notebook.

A bad notebook says:

```text
something wrong
ok now
error again
```

In the morning, the boss asks: "What went wrong? When? Which door? Did we lose anything?" The notebook cannot answer. The guard was present, but the writing is useless.

A good notebook says:

```text
02:10  Door 4 alarm rang. Guard checked. Door was locked. Wind caused it.
02:40  Truck T-17 arrived. Driver signed in. Loaded 40 boxes.
03:05  Door 4 alarm rang again. Lock was broken. Called repair team.
```

Now the boss can answer real questions. Notice what each good line has: a **time**, a **place**, a **thing that happened**, and a **result**.

A log line is the same notebook, written by your software. Metrics (Phase 2) told you *how many* and *how fast*. Logs tell you *what happened, in words, one event at a time*. But they only help if each line is written like the good guard wrote — complete enough for a stranger, months later, at 3 AM.

---

## 2. The real definition

A **log** is a stream of **log records** (also called log lines or log events). Each record describes **one event** that happened at **one moment** in one part of your system. Logs are append-only: you write new lines at the end; you never edit old ones.

OpenTelemetry (Day 6) defines a standard shape for a log record. You do not need to memorize it, but it is a good checklist because every field exists for a reason:

| Field | What it answers | Example |
|---|---|---|
| **Timestamp** | When did it happen? | `2026-12-14T13:04:19.047Z` |
| **Severity / level** | How serious is it? | `INFO`, `WARN`, `ERROR` |
| **Body / message / event** | What happened? | `payment_failed` |
| **Resource** | Who wrote this? (service, version, host, pod) | `service=checkout`, `version=1.4.2` |
| **Attributes** | The facts of this one event | `order_id=ord_1042`, `duration_ms=2003` |
| **TraceId / SpanId** | Which request does this belong to? | connects the log to a trace (Phase 4) |

That table is the whole lesson in short. A good log line answers six questions: **when, how serious, what, who, which one, and what else was true at that moment.**

### Bad line vs good line

```text
# Bad — a stranger can do nothing with this
Error processing payment!!

# Better — time, level, service, event, IDs, facts, result
2026-12-14T13:04:19Z ERROR checkout payment_failed request_id=92bc34e2 order_id=ord_1042 provider=provider_b duration_ms=2003 error_type=TimeoutError
```

The good line is not longer for fun. Every field earns its place:

- `2026-12-14T13:04:19Z` — one time format everywhere, in UTC, so lines from many servers sort correctly. (`Z` means UTC.)
- `ERROR` — so you can filter "show me only real problems."
- `checkout` — so you know which service to look at when 50 services write into one place.
- `payment_failed` — a stable **event name**. It is always spelled the same way, so you can search and count it. Compare with free text like "payment failed", "Payment failed!", "could not take payment" — three spellings, three different searches.
- `request_id` and `order_id` — the thread that ties this line to the customer's order and to other lines about the same request.
- `provider`, `duration_ms`, `error_type` — the facts you need to decide the next step without reading code.

### The rules that make a line good

1. **One event, one line.** Do not write a paragraph across five lines. Tools collect, search, and count lines. A multi-line story gets split, reordered, or lost. (Stack traces are the one common exception — keep them attached to their line, as one field; the hands-on part shows how.)
2. **Stable event name, facts in fields.** Keep the message the same every time (`payment_failed`) and put the changing parts in named fields (`order_id=...`). If you bake facts into the sentence — `"payment failed for order 1042 after 2003 ms"` — every line looks different, and counting or grouping becomes hard. Tomorrow (Day 27) goes deep on this with JSON.
3. **Always include IDs.** A request ID (or trace ID) on every line is the single highest-value habit in logging. Without it, you have a haystack. With it, you can pull every line about one request, in order, across services. This is called **correlation** (Day 36).
4. **Log the outcome, not just the attempt.** "Calling payment provider" is half a story. Log when the work finishes: success or failure, how long it took, and the status. Duration (`duration_ms`) turns logs into evidence about slowness, not just errors.
5. **Say what failed, in a way you can group.** `error_type=TimeoutError` can be counted: "how many timeouts vs card declines today?" A raw error sentence from a library often contains IDs and numbers, so every line is unique and uncountable. Keep the human sentence too if it helps — but add the groupable field.
6. **Write for the reader at 3 AM.** That reader is tired, maybe new, and did not write your code. "Retry 3 of 3, giving up, order marked unpaid" beats "giving up". If a line needs the source code open to understand it, rewrite the line.

### What should you log?

Log events that a future human will need to answer "what happened?":

- Service start/stop, and the version and config it started with.
- Requests received and completed (method, route, status, duration) — often one line per request.
- Important business events: order placed, payment taken, email sent, job finished.
- Decisions and state changes: cache miss that caused a slow path, feature flag on/off, leader elected.
- Retries, timeouts, and failures — with the reason.
- Anything you would want in an incident timeline.

### What should you never log?

- **Secrets:** passwords, API keys, tokens, session cookies. Logs get copied to many systems and read by many people. A secret in a log is a leaked secret.
- **Sensitive personal data:** full card numbers, government IDs, health details, and usually emails, phone numbers, and addresses. Log an ID you can look up in the real system instead (`user_id=8812`, not the person's email).
- **Huge payloads:** whole request bodies and database rows. They cost money to store, slow down search, and often contain the sensitive data above. Log the size and a few safe fields instead.
- **Noise with no reader:** a line inside a tight loop, or "still alive" every second. Every line costs money to ship, store, and search (Day 35 is about this bill). If nobody will ever read it during an incident, do not write it — or write it at `DEBUG` level and keep `DEBUG` off in production.

### Logs are not metrics, and not traces

Keep the pillars straight (Day 4):

- A **metric** answers "how many / how fast, over time?" — cheap, aggregated, no individual story.
- A **log** answers "what happened in this one case?" — rich, exact, but expensive at high volume.
- A **trace** answers "where did this one request spend its time across services?"

A common mistake is using logs as metrics: writing a line for every request and then counting lines to build a dashboard. It works until volume grows, and then the bill and the search time grow with it. Count with metrics; explain with logs; connect them with IDs.

One more connection to Phase 2: **cardinality** (Day 10) hurt metrics because every label value created a new time series. Logs are different — fields like `order_id` with millions of values are normal in logs, because each line is stored as itself. But do not copy that freedom back into metric labels, and remember some log systems charge or index by field, so "log everything" still has a price.

---

## 3. A real example

Checkout errors spike at 3 PM. The dashboard (metrics) says: error rate 12%, started 14:58, only the `checkout` service. That is *that* something is wrong. Now the logs must say *why*.

**With bad logs**, the search shows:

```text
Error processing payment!!
Error processing payment!!
Something went wrong, retrying
```

Which orders? Which provider? Is money being taken twice? Nobody knows. The team starts reading code and guessing, exactly like Day 1's monitoring-only team.

**With good logs**, one search for `event=payment_failed` shows 400 lines, all with `provider=provider_b` and `error_type=TimeoutError`, first one at 14:58:11. Grouping by `error_type` shows timeouts are 98% of failures; card declines are normal. One `request_id` pulled end to end shows: request received → cart loaded → payment call started → timed out after 2003 ms → retry 1, 2, 3 → order marked unpaid, customer shown a safe error. No double charge: the "payment taken" event never appears for those orders.

In five minutes the team knows: Provider B is timing out, orders are safe but failing, and the fix is to fail over to Provider A and call Provider B. The metrics found the fire; the log lines explained it. That only worked because someone, months earlier, wrote lines with event names, IDs, durations, and error types.

---

## 4. What problem does it solve?

1. **"What happened to this one customer/order/request?"** — the question metrics can never answer, because metrics forget individuals on purpose.
2. **Unknown failures** — a brand-new bug has no dashboard. Its log lines, with stack traces and context, are often the first and best evidence.
3. **Incident timelines** — good lines, sorted by time, rebuild the story: when it started, what changed, what the system did about it.
4. **Proof** — audit and support questions ("did we send that email? was this order charged?") are answered from log records, not memory.
5. **Debugging without redeploying** — if the context is already in the line, you do not add print statements and ship during an incident.

---

## 5. When to use it — and when NOT to

**Logs are the right tool when** you need the exact story of individual events: errors with stack traces, business events, decisions, and anything you will search by ID.

**Logs are the wrong tool when:**

- **You need a number over time** ("requests per second", "p99 latency") — that is a metric. Counting log lines for this is slow and expensive at scale.
- **The event happens millions of times a second** — a log line per packet or per loop iteration will drown the system and the budget. Sample, aggregate into metrics, or log only the interesting cases (errors, slow ones).
- **You need the path of one request across many services** — that is a trace. Logs with trace IDs support traces; they do not replace them.
- **The data must never leak** — if a field would be dangerous in a widely-copied system, keep it out of logs entirely, even "just for debugging".

Honest trade-off: logs are the richest signal and the most expensive one per event. Good logging is a writing skill and a cost skill at the same time: write complete lines about events that matter, and stay quiet about the rest.

---

## 6. Hands-on: write one good log line, then interrogate it

You will write a tiny Python program (standard library only, nothing to install) that logs a failed payment as one structured line, then search that line the way you would during an incident.

### Step 1 — the program

Save this as `good_log.py`:

```python
import json, logging, sys, time, uuid
from datetime import datetime, timezone

class JsonFormatter(logging.Formatter):
    def format(self, record):
        entry = {
            "timestamp": datetime.fromtimestamp(record.created, tz=timezone.utc)
                                  .isoformat().replace("+00:00", "Z"),
            "level": record.levelname,
            "service": "checkout",
            "event": record.getMessage(),
        }
        for field in ("request_id", "order_id", "duration_ms", "status", "error_type"):
            if hasattr(record, field):
                entry[field] = getattr(record, field)
        if record.exc_info:
            entry["exception"] = self.formatException(record.exc_info)
        return json.dumps(entry)

handler = logging.StreamHandler(sys.stdout)   # log to stdout, not to a file you manage
handler.setFormatter(JsonFormatter())
log = logging.getLogger("checkout")
log.setLevel(logging.INFO)
log.handlers = [handler]
log.propagate = False

request_id = uuid.uuid4().hex[:8]
start = time.perf_counter()
try:
    raise TimeoutError("payment provider did not answer in 2s")
except TimeoutError:
    log.error("payment_failed", extra={
        "request_id": request_id,
        "order_id": "ord_1042",
        "duration_ms": round((time.perf_counter() - start) * 1000),
        "status": "failed",
        "error_type": "TimeoutError",
    }, exc_info=True)
```

Run it and save the output:

```bash
python3 good_log.py > app.log
cat app.log
```

Expected: **one line** of JSON (your timestamp, request ID, and duration will differ):

```json
{"timestamp": "2026-12-14T13:04:19.047224Z", "level": "ERROR", "service": "checkout", "event": "payment_failed", "request_id": "92bc34e2", "order_id": "ord_1042", "duration_ms": 0, "status": "failed", "error_type": "TimeoutError", "exception": "Traceback (most recent call last):\n ... TimeoutError: payment provider did not answer in 2s"}
```

Notice: even the stack trace is inside the one line, as the `exception` field with `\n` escapes. One event, one line — a collector can never split it.

Why stdout? In containers and Kubernetes, the platform collects stdout/stderr for you (Days 28 and 30). Your app should not manage log files, rotation, or shipping. Write lines to stdout; let the platform move them.

### Step 2 — ask incident questions

Plain text search still works:

```bash
grep '"level": "ERROR"' app.log
```

But because the line is structured, you can ask precise questions with `jq` (install it if needed, or use any JSON tool):

```bash
# "Show me the failed payments: when, which order, what kind of error?"
jq 'select(.level == "ERROR") | {timestamp, event, order_id, error_type}' app.log

# "Give me the request ID so I can find every line about this request."
jq -r '.request_id' app.log
```

Expected output of the first query:

```json
{
  "timestamp": "2026-12-14T13:04:19.047224Z",
  "event": "payment_failed",
  "order_id": "ord_1042",
  "error_type": "TimeoutError"
}
```

Try the same trick on a bad line — `Error processing payment!!` — and there is nothing to select, group, or count. That difference is the whole point of today. Day 27 turns this JSON habit into a full practice: field naming, levels, and context that follows a request automatically.

### Step 3 — audit your own logs (10 minutes)

Open the logs of any service you run and score 10 random lines against this checklist:

- [ ] Timestamp with timezone (UTC), same format everywhere?
- [ ] Level that matches seriousness (not everything `ERROR`, not everything `INFO`)?
- [ ] Service name and version known?
- [ ] Stable event name, spelled the same every time?
- [ ] Request/trace ID present, so lines can be tied together?
- [ ] Outcome and duration logged, not just "starting..."?
- [ ] Error type you can group by, plus the human message?
- [ ] No secrets, no personal data, no giant payloads?

Every unchecked box is a concrete fix. Most teams find the missing request ID first — fix that one before anything else.

---

## 7. Key terms from today

- **Log record / log line** — one entry describing one event at one moment. One event, one line.
- **Event name** — the stable, always-same-spelling name of what happened (`payment_failed`). Search and count by this.
- **Level / severity** — how serious the event is (`DEBUG`, `INFO`, `WARN`, `ERROR`). Day 27 covers using levels well.
- **Attributes / fields** — named facts attached to a line (`order_id`, `duration_ms`, `error_type`). Facts go in fields, not baked into sentences.
- **Resource** — who wrote the line: service name, version, host, pod. In OpenTelemetry this is separate from per-event attributes.
- **Correlation ID** — an ID (request ID, trace ID) stamped on every line about one request, so the full story can be pulled together across services.
- **Structured logging** — writing log lines as data (usually JSON) instead of free-text sentences. Tomorrow's topic.

---

## 8. Common mistakes

1. **Logging sentences with facts baked in.** `"Payment failed for order 1042 after 2003ms"` reads nicely and searches terribly. Stable event name + fields (`event=payment_failed order_id=ord_1042 duration_ms=2003`) can be filtered, grouped, and counted.
2. **No IDs on the lines.** Without a request/trace ID, ten services' logs are ten haystacks. The ID is cheap; add it everywhere, ideally automatically from request context.
3. **Logging secrets and personal data "just for debugging".** Logs are copied, retained, and widely read. A token or card number in a log must be treated as leaked — rotate it, and fix the code that wrote it.
4. **Everything at ERROR, or everything at INFO.** If routine events are `ERROR`, real errors hide in the noise and alerts cry wolf. If failures are `INFO`, nobody finds them. Levels only work when they mean something.
5. **Using logs as metrics.** Counting lines to build rate/latency dashboards works at small scale, then gets slow and expensive. Emit a metric for numbers; keep logs for stories.
6. **Multi-line stories.** Five lines that only make sense together will be split by collectors and interleaved with other requests. One event per line; stack trace inside the line as a field.

---

## 9. Recap — the 5 things to remember

1. **A log line is one event's complete story:** when (UTC timestamp), how serious (level), what (stable event name), who (service/resource), which one (request/order IDs), and the facts (fields like duration and error type).
2. **Stable event name, facts in fields.** Never bake changing values into the message sentence; that kills searching, grouping, and counting.
3. **IDs are the highest-value habit.** A request/trace ID on every line turns haystacks into a story you can pull end to end.
4. **Log outcomes of important events; never log secrets, personal data, giant payloads, or noise.** Logs are rich and expensive — write complete lines about what matters.
5. **Metrics count, logs explain, traces connect.** Do not build dashboards by counting log lines, and do not expect metrics to tell one customer's story.

**Tomorrow — Day 27:** Structured logging (JSON) and log levels done right — turning today's one good line into a habit your whole codebase follows.

---

*Sources checked for this lesson: OpenTelemetry documentation on the logs data model (Timestamp, ObservedTimestamp, TraceId/SpanId, SeverityText/SeverityNumber, Body, Resource, Attributes). The Python example uses only the standard library and was run to verify its output.*
