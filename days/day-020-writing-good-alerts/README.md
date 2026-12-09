# Day 20 — Writing Good Alerts: Symptoms vs Causes, RED and USE Methods

**In one line:** A good alert fires when **users feel pain**, not when a machine looks busy — **page on symptoms** (what users experience, measured with the RED method), **ticket on causes** (what is wrong inside, measured with the USE method), and make every alert say exactly what is broken and what to do about it.

---

## 1. Explain it like I'm five

Imagine you are a doctor. A patient walks in and says, "I have a fever and I feel sick." That is a **symptom** — something the patient feels. The cause might be a cold, food poisoning, or an infection. The doctor does not know yet, and it does not matter for the first decision: the patient is sick *now*, and someone must act *now*.

Now imagine a different doctor. She does not watch the patients. She watches the thermometers in the storage cupboard. One thermometer reads a little high, so she runs through the hospital shouting, "The thermometer is broken!" The patients are fine. Nobody needs her. But she shouts anyway, three times a night.

That second doctor is what most alert setups look like. They alert on **causes** — "CPU is at 90%", "disk is 85% full", "a pod restarted" — things that *might* one day hurt a user, but often do not. The on-call gets woken up for things that do not matter, learns to ignore the pager, and then sleeps through the one alert that *does* matter.

The fix is simple, and it comes from Google's SRE book:

- **Alert on symptoms.** A symptom is something a user feels: the website is slow, checkout returns errors, the app will not load. If a user can feel it, it is worth a page.
- **Ticket on causes.** A cause is something inside the system: high CPU, a full disk, a queue growing. It is worth a ticket, a chat message, or a dashboard — work for tomorrow morning, not a 3 AM wake-up.
- **Use two checklists to find both.** The **RED method** (Rate, Errors, Duration) finds the symptoms of a service. The **USE method** (Utilization, Saturation, Errors) finds the causes inside a resource. Together they cover the whole system — RED tells you the customer is unhappy, USE tells you which part of the machine is responsible.

---

## 2. The real definition

### Symptoms vs causes

A **symptom** is a user-visible problem. The four golden signals from Google's SRE book — **latency, traffic, errors, saturation** — are the classic symptom list for a user-facing system:

- **Latency:** how long requests take. Users feel slowness.
- **Traffic:** how many requests arrive. A sudden drop can mean the service is unreachable.
- **Errors:** how many requests fail. Users see error pages.
- **Saturation:** how full the system is. Users feel it when the system can take no more work.

A **cause** is an internal condition that *might* produce a symptom: CPU at 95%, memory nearly full, a disk filling up, a thread pool exhausted. Causes matter — they are how you *fix* the symptom — but on their own they are not proof that anyone is hurting. A CPU at 95% on a batch worker that has no deadline is not an incident. A CPU at 95% on the checkout service while error rates climb *is* an incident — and the error rate is the alert that should have fired.

The rule of thumb, from the SRE book: **page on symptoms, ticket on causes.** A page means "wake a human up right now." That is only justified when a user is affected, or will be within minutes. Everything else can wait for working hours as a ticket.

### The RED method — symptoms of a service

The RED method was created by Tom Wilkie (then at Weaveworks, 2015) for request-driven services. For **every service**, measure three things:

| Letter | What it is | Plain meaning |
|---|---|---|
| **R — Rate** | Requests per second the service handles | How much work is arriving |
| **E — Errors** | How many of those requests fail | How much work is going wrong |
| **D — Duration** | How long requests take, as a distribution (p50, p95, p99) | How slow the work feels |

RED is the **request-side view**: it describes the deal between a service and its callers. It says nothing about the machine underneath — and that is the point. If every service exposes the same three numbers, every service dashboard looks the same, and an on-call engineer who has never seen a service can still read it at 3 AM.

One rule: **duration is a histogram, not an average.** Averages hide the tail, and the tail is where the user pain lives. If 99% of requests take 100 ms and 1% take 30 seconds, the average looks fine — and 1 in 100 users is furious. Use `histogram_quantile` (Day 12, Day 14) and alert on p95 or p99.

### The USE method — causes inside a resource

The USE method was created by Brendan Gregg, and its whole summary is one sentence: *"For every resource, check utilization, saturation, and errors."* A **resource** is anything a system uses up: CPU, memory, disks, network, but also thread pools, file descriptors, and locks. For **every resource**, check three things:

| Letter | What it is | Plain meaning |
|---|---|---|
| **U — Utilization** | What percentage of time the resource was busy | How hard it is working |
| **S — Saturation** | How much work is queued, waiting for the resource | How long the line is |
| **E — Errors** | How many error events the resource reported | How often it fails outright |

The key insight: a resource is a **bottleneck when utilization is high *and* there is saturation**. High utilization alone is not a problem — a CPU at 90% with no queue is just a busy CPU doing its job. But a CPU at 90% with a run queue of waiting threads means work is standing in line. Saturation is the signal that work is *waiting*.

USE is a **checklist, not a tool**. You list every resource, tick the three boxes for each, and the bottleneck reveals itself. It stops you from chasing the wrong thing: "the site is slow" → check every resource → the disk has 95% utilization *and* a growing queue → the disk is the bottleneck, not the CPU you were about to blame.

### How the two methods fit together

| | RED | USE |
|---|---|---|
| Watches | A service (what users talk to) | A resource (what the service runs on) |
| Answers | "Are users hurting?" | "Which part of the machine is the bottleneck?" |
| Alerts | Page — symptoms | Ticket — causes |
| Fails when | You page with no lead on the cause | You find a busy CPU but cannot say whether users care |

**RED without USE** pages the on-call with "checkout is slow" and no lead on why. **USE without RED** pages the on-call with "CPU is hot" while users are perfectly happy. A good alerting setup has both: RED rules that page, USE rules that ticket — and the RED alert's runbook points at the USE dashboard for that service, so the on-call goes from "users are hurting" to "the disk is the bottleneck" in one click.

---

## 3. A real example

It is 2 PM on a normal Tuesday. Your checkout service runs on four servers. A flash sale starts, traffic triples, and the database disk fills up with slow queries.

Here is what a **bad** alert setup does:

1. 2:01 PM — `HighCPU` fires on all four servers. Four pages. CPU is high because the sale tripled traffic. Users are fine so far.
2. 2:03 PM — `DiskFilling` fires. A page. The disk is at 85% and will last another day. No user is affected.
3. 2:07 PM — `PodMemoryHigh` fires. A page. Memory is high because of a cache warming up. Users are fine.
4. 2:12 PM — `CheckoutHighErrorRate` fires. A page. **This is the real one:** the database disk queue is so long that checkout requests time out and return errors. Users cannot pay.
5. The on-call has been paged four times already. They muted their phone after the third page. The real alert is the one they miss.

Here is what a **good** alert setup does:

1. `HighCPU`, `DiskFilling`, and `PodMemoryHigh` are **ticket alerts** (`severity="ticket"`). They open tickets and post to the team channel. Nobody is woken up. They are causes, and causes can wait for a human who is already awake.
2. `CheckoutHighErrorRate` is a **page alert** (`severity="page"`). It fires only when the error ratio stays above 5% for 5 minutes — long enough to ignore a one-minute blip, short enough to catch a real outage fast.
3. The page says: *"Checkout error rate 12% for 5 min (normal: under 1%). Runbook: link. First check: disk saturation on db-01 (USE dashboard link)."* The on-call opens the runbook, sees the disk queue is the cause, and pages the DBA — with evidence, not a guess.
4. Result: **one page, for the real problem, with the cause attached.** The three ticket alerts are still there, in the channel, as background: they explain *why* the error rate rose, and they get fixed in the morning.

The difference is not the monitoring. Both setups saw the same numbers. The difference is **which numbers are allowed to wake a human up.**

---

## 4. What problem does it solve?

1. **Alert fatigue.** The number one killer of on-call teams. When pages fire for things that do not matter, people learn to ignore pages — and then they ignore the real ones too. Symptom-based paging cuts the page count to the incidents that actually hurt users.
2. **Pages with no action.** A page that says "CPU is high" gives the on-call nothing to *do*. A symptom page says "users cannot check out" — the action is obvious (fix checkout), and the runbook says where to look first.
3. **Causes investigated too late.** When every cause is a page, the on-call drowns in noise and never gets to the real investigation. When causes are tickets with dashboards attached, they get fixed calmly, before they become symptoms.
4. **Inconsistent dashboards.** RED gives every service the same three panels — rate, errors, duration. USE gives every resource the same three checks. A new engineer can read any service's health in minutes instead of learning a new dashboard per service.
5. **Arguments about what "bad" means.** "CPU at 90% is bad" is an opinion. "Error rate above 5% for 5 minutes" is a number tied to user pain. Symptom thresholds are defensible in a way cause thresholds never are, because they are measured in user experience, not machine internals.

---

## 5. When to use it — and when NOT to

**Alert on symptoms (page) when:**
- A user can feel it: errors, slowness, unavailability, missing data. RED gives you the three numbers to check for every service.
- The symptom has lasted long enough to be real — use a `for:` duration (Section 6) so a 30-second blip does not page anyone.
- There is something a human can do about it *right now*. If nobody can act at 3 AM, it is not a page — it is a ticket, even if it is a symptom.

**Alert on causes (ticket) when:**
- A resource is heading toward trouble: disk filling up, a queue growing, a certificate expiring. USE gives you the checklist for every resource.
- The fix is a planned action: add capacity, clean up a disk, tune a pool. Tickets are for work that can be scheduled.
- You want an early warning, not an interruption. A ticket that says "disk will fill in 4 hours" is worth more than a page at 3 AM saying "disk is full."

**Use RED when:**
- The thing you watch takes requests: APIs, web frontends, gRPC services, message consumers. Every request-driven service gets Rate, Errors, Duration.

**Use USE when:**
- The thing you watch is a resource: CPU, memory, disk, network, thread pool, connection pool, file descriptors. Every resource gets Utilization, Saturation, Errors.

**Do NOT:**
- **Page on a cause.** "CPU > 90%" is not a page. It is a ticket. If the CPU being hot does not hurt users, waking a human for it is pure cost — and it spends the trust the pager needs for the real pages.
- **Alert on an average.** Alert on the error *ratio* and on p95/p99 latency, not on the average latency or the raw error count. A raw count of 500 errors means nothing without knowing the total traffic; an average hides the slow tail.
- **Set a threshold and forget it.** Thresholds go stale as traffic grows. A "requests below 10 per second" alert that was right for a small service fires constantly after the service grows — or never fires because the service shrank. Revisit thresholds when traffic changes, or alert on ratios and percentiles, which scale with traffic.
- **Write an alert with no runbook.** An alert without a runbook link, a description of what is broken, and a first step is a riddle at 3 AM. If you cannot write down what the on-call should do first, the alert is not ready to page anyone.

---

## 6. Hands-on: write RED and USE alert rules, test them, load them (45 minutes)

### Step 1 — Write the alert rules file

Save this as `alerts.yml`. It has two groups: **RED symptom alerts** that page, and **USE cause alerts** that ticket. Every alert has a `for:` duration (so blips do not page), a `severity` label (so Alertmanager from Day 19 routes it correctly), and annotations that tell the on-call what is broken and what to do first.

```yaml
# alerts.yml — RED symptom alerts (page) + USE cause alerts (ticket)
groups:
  - name: checkout-red-symptoms
    interval: 30s
    rules:
      # SYMPTOM: users see errors. Page.
      - alert: CheckoutHighErrorRate
        expr: |
          sum(rate(http_requests_total{job="checkout", status=~"5.."}[5m]))
          /
          sum(rate(http_requests_total{job="checkout"}[5m]))
          > 0.05
        for: 5m
        labels:
          severity: page
          team: checkout
        annotations:
          summary: "Checkout error rate is above 5% (now {{ $value | humanizePercentage }})"
          description: "More than 5% of checkout requests have failed for 5 minutes. Users cannot pay."
          runbook_url: "https://wiki.example.com/runbooks/checkout-errors"

      # SYMPTOM: users feel slowness. Page.
      - alert: CheckoutHighLatency
        expr: |
          histogram_quantile(0.99,
            sum by (le) (rate(http_request_duration_seconds_bucket{job="checkout"}[5m]))
          ) > 0.5
        for: 5m
        labels:
          severity: page
          team: checkout
        annotations:
          summary: "Checkout p99 latency is above 0.5s (now {{ $value }}s)"
          description: "1 in 100 checkout requests takes longer than half a second. First check: disk saturation on the database (USE dashboard)."
          runbook_url: "https://wiki.example.com/runbooks/checkout-latency"

      # SYMPTOM: traffic vanished. Page — a sudden drop can mean the service is unreachable.
      - alert: CheckoutTrafficDrop
        expr: |
          sum(rate(http_requests_total{job="checkout"}[5m]))
          /
          sum(rate(http_requests_total{job="checkout"}[5m] offset 1h))
          < 0.5
        for: 5m
        labels:
          severity: page
          team: checkout
        annotations:
          summary: "Checkout traffic is less than half of one hour ago"
          description: "Request rate dropped by more than 50% compared with an hour ago. Check the load balancer and the service health first."

  - name: hosts-use-causes
    interval: 30s
    rules:
      # CAUSE (USE — CPU): high utilization AND saturation. Ticket, not page.
      - alert: HostHighCpuSaturation
        expr: |
          avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) < 0.15
          and
          avg by (instance) (node_load1) / count by (instance) (count by (cpu, instance) (node_cpu_seconds_total{mode="idle"})) > 1
        for: 15m
        labels:
          severity: ticket
          team: platform
        annotations:
          summary: "CPU saturated on {{ $labels.instance }} (idle under 15%, load above 1 per core)"
          description: "CPU is busy AND work is waiting in the run queue. A busy CPU alone is not a problem — the queue is what makes it a bottleneck."

      # CAUSE (USE — memory): utilization high AND swap activity (saturation). Ticket.
      - alert: HostMemoryPressure
        expr: |
          (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes) < 0.1
          and
          rate(node_vmstat_pswpin[5m]) > 0
        for: 10m
        labels:
          severity: ticket
          team: platform
        annotations:
          summary: "Memory pressure on {{ $labels.instance }} (under 10% available, swapping)"
          description: "Little memory is free and the host is swapping pages to disk. Add memory or reduce the workload before it becomes an outage."

      # CAUSE (USE — disk): utilization high AND a prediction it will fill soon. Ticket.
      - alert: HostDiskWillFillSoon
        expr: |
          predict_linear(node_filesystem_avail_bytes{mountpoint="/"}[1h], 4 * 3600) < 0
        for: 5m
        labels:
          severity: ticket
          team: platform
        annotations:
          summary: "Disk on {{ $labels.instance }} will fill within 4 hours at the current rate"
          description: "At the current fill rate the root disk runs out in under 4 hours. Clean up or grow the disk now — this is the ticket that prevents a 3 AM page."
```

Read the design choices:

- **Error rate is a ratio, not a count.** `5xx / total > 0.05` means "more than 5 in 100 requests fail." A raw count of 100 errors is a disaster for a small service and noise for a big one; a ratio scales with traffic.
- **Latency is p99 from a histogram, not an average.** `histogram_quantile(0.99, ...)` catches the slow tail that an average hides.
- **Every page rule has `for: 5m`.** The condition must stay true for 5 minutes before the alert fires. A 30-second spike during a deploy does not page anyone; a real outage still pages within 5 minutes.
- **USE rules need *two* signals.** CPU pages only when utilization is high *and* there is a queue; memory only when it is nearly full *and* swapping. One signal alone is not a bottleneck.
- **`predict_linear` looks ahead.** Instead of alerting "disk is 85% full" (a number that means nothing on its own), the disk rule asks "will it be full in 4 hours at the current rate?" That is a ticket with a deadline — exactly what a cause alert should be.

### Step 2 — Check the rules file with promtool

`promtool` ships in the Prometheus release tarball (download it from the Prometheus releases page, or run `prom/prometheus` in Docker — `promtool` is inside the image). Validate the file before you load it:

```bash
promtool check rules alerts.yml
# Expected output:
#   Checking alerts.yml
#     SUCCESS: 6 rules found
```

If it reports an error, fix the file — a syntax error here means Prometheus refuses to load *all* of your rules, not just the broken one.

### Step 3 — Unit-test the rules before they ever fire

`promtool test rules` lets you feed fake data to your rules and check which alerts fire — no real traffic needed. Save this as `alerts_test.yml` next to `alerts.yml`:

```yaml
# alerts_test.yml — fake a bad 5 minutes and check the page fires
rule_files:
  - alerts.yml

evaluation_interval: 1m

tests:
  - interval: 1m
    input_series:
      # 100 good requests per second, every minute
      - series: 'http_requests_total{job="checkout", status="200"}'
        values: 100+0x10
      # No errors for 5 minutes, then 20 errors per second
      - series: 'http_requests_total{job="checkout", status="500"}'
        values: 0+0x5 20+0x5
    alert_rule_test:
      - eval_time: 10m
        alertname: CheckoutHighErrorRate
        exp_alerts:
          - exp_labels:
              severity: page
              team: checkout
```

Run it:

```bash
promtool test rules alerts_test.yml
# Expected output:
#   Unit Testing:  alerts_test.yml
#     SUCCESS
```

What the test proves: with 100 good requests and 20 failing ones per second, the error ratio is 20 / 120 ≈ 16.7% — above the 5% threshold — and it stays there long enough to pass the `for: 5m` wait, so the alert fires at minute 10 with the right labels. If the test fails, the rule is wrong *in the file*, and you find out in seconds instead of during a real incident. Add a second test case with a 2% error rate and expect **no** alert — testing that a rule stays quiet is as important as testing that it fires.

### Step 4 — Load the rules into Prometheus

Add the file to `prometheus.yml` and reload (no restart needed):

```yaml
# prometheus.yml
rule_files:
  - alerts.yml
```

```bash
curl -X POST http://localhost:9090/-/reload
```

Check `http://localhost:9090/rules` — all six rules should be listed, each showing its state (`inactive`, `pending`, or `firing`). Click a rule to see the exact PromQL Prometheus evaluated and the last time it ran.

### Step 5 — See the alert reach Alertmanager

When a rule fires, Prometheus sends it to Alertmanager (Day 19). Open `http://localhost:9093` and check:

- The page alert arrives with `severity="page"` and routes to the pager (the route you built in Day 19).
- The ticket alerts arrive with `severity="ticket"` and route to the ticket webhook.
- `amtool alert query` shows the firing alerts with their labels and annotations — including the runbook link the on-call will need.

### What to look for

- `promtool check rules` fails: a YAML or PromQL error. Fix it before loading — Prometheus will not load a file with a bad rule.
- A rule is `pending` forever and never fires: the `for:` duration is doing its job, or the threshold is too high. Check the rule's expression in the Prometheus UI (`/graph`) and see the real value it computes.
- The alert fires but pages the wrong channel: the `severity` label on the rule and the matchers on the Alertmanager route do not agree. Check both (Day 19, Step 4).
- A rule fires all day, every day: the threshold is wrong for this service's real traffic. Look at the metric's normal range on a dashboard first, then set the threshold above the normal range with room to spare — or switch to a ratio/percentile, which scales with traffic.
- The alert fired but the on-call did not know what to do: the annotations are missing a runbook link or a first step. Add them. An alert that cannot be acted on is not finished.

---

## 7. Key terms from today

- **Symptom** — a user-visible problem: errors, slowness, unavailability. What a user feels. Page on symptoms.
- **Cause** — an internal condition that may produce a symptom: high CPU, a full disk, a growing queue. Ticket on causes.
- **RED method** — Tom Wilkie, 2015. For every request-driven service, measure **Rate** (requests per second), **Errors** (failed requests), and **Duration** (latency distribution, p50/p95/p99). The symptom view of a service.
- **USE method** — Brendan Gregg. For every resource, check **Utilization** (how busy it was), **Saturation** (how much work is queued), and **Errors** (how many error events). The cause view of a resource.
- **Four golden signals** — Google's SRE book: **latency, traffic, errors, saturation**. The four things to measure on a user-facing system if you can only measure four.
- **Alert fatigue** — what happens when pages fire for things that do not matter: people learn to ignore the pager, and then they ignore the real pages too.
- **`for:` duration** — in a Prometheus alert rule, how long the condition must stay true before the alert fires. Filters out blips; 5 minutes is a common starting point for page alerts.
- **Severity label** — a label on an alert rule (`severity="page"` or `severity="ticket"`) that Alertmanager uses to route the alert to the pager or to a ticket queue.
- **Runbook** — a written page that tells the on-call what the alert means and what to do first. Linked from the alert's annotations. An alert without a runbook is a riddle at 3 AM.
- **Error ratio** — failed requests divided by total requests. The right way to threshold errors, because it scales with traffic — unlike a raw error count.
- **`promtool test rules`** — Prometheus's unit-test tool for alert rules: feed fake series, assert which alerts fire, and catch broken rules before they reach production.
- **Bottleneck** — the resource that limits the whole system. In USE terms: the resource with high utilization *and* saturation.

---

## 8. Common mistakes

1. **Paging on a cause.** "CPU > 90%" wakes a human for a machine that might be perfectly fine. Page only on symptoms — error rate, latency, traffic drop — and let causes arrive as tickets. Every page spent on a cause is trust spent from the pager.
2. **Alerting on averages and raw counts.** An average latency hides the slow tail; a raw count of 100 errors means nothing without the total. Use the error *ratio* and p95/p99 latency — numbers that mean the same thing at any traffic level.
3. **No `for:` duration — or a `for:` that is too long.** Without `for:`, a 30-second deploy blip pages the on-call. With `for: 30m`, a real outage burns for half an hour before anyone is told. Five minutes is a good starting point for page alerts; tune it per service.
4. **Writing alerts with no runbook and no first step.** The alert fires at 3 AM, the on-call opens it, and it says "HighErrorRate" with no link and no hint. They guess. Add a `runbook_url`, a plain-words `description` of what is broken, and the first thing to check. If you cannot write the first step, the alert is not ready.
5. **Setting thresholds from a guess instead of from real data.** Look at the metric's normal range on a dashboard for a week before choosing a number. A threshold picked from thin air either fires all day (and gets ignored) or never fires (and is decoration). Ratios and percentiles help, but they still need a look at reality first.

---

## 9. Recap — the 5 things to remember

1. **Page on symptoms, ticket on causes:** a symptom is something a user feels (errors, slowness, downtime); a cause is something inside the system (hot CPU, full disk). Only symptoms justify waking a human at 3 AM.
2. **RED finds the symptoms of a service:** for every request-driven service, measure Rate (requests per second), Errors (failed requests), and Duration (latency as a distribution, p95/p99 — never an average).
3. **USE finds the causes inside a resource:** for every resource — CPU, memory, disk, network, pools — check Utilization (how busy), Saturation (how much work is waiting), and Errors (how often it fails). A bottleneck is high utilization *plus* saturation.
4. **A good alert rule has four parts:** a symptom-based expression (a ratio or a percentile), a `for:` duration so blips do not page, a `severity` label so Alertmanager routes it to the pager or the ticket queue, and annotations with a plain-words description and a runbook link.
5. **Test alerts like code:** `promtool check rules` catches syntax errors, and `promtool test rules` proves a rule fires — and stays quiet — on fake data before it ever sees production. A rule that was never tested is a guess.

**Tomorrow — Day 21:** Long-term metric storage: Thanos, Cortex, and Mimir — how to keep Prometheus data for months and years, query it across many clusters, and pay a sane price for it.
