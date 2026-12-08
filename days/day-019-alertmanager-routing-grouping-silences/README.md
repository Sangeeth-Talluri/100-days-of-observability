# Day 19 — Alertmanager: Routing, Grouping, and Silences

**In one line:** Prometheus decides *something is wrong*; **Alertmanager** decides *who hears about it, how often, and bundled with what* — it takes every firing alert, groups related ones into a single message, routes each group to the right person or channel, and lets you silence the ones you already know about.

---

## 1. Explain it like I'm five

Imagine a big hospital. Every room has a nurse call button. When a patient presses the button, a light turns on at the nurses' station.

Now imagine the hospital has no dispatcher — just a loudspeaker. Every pressed button makes the loudspeaker shout, one shout per button, to the whole hospital, all day and night. The heart surgeon hears about a patient who wants a glass of water. The night nurse hears about a broken light in room 204, forty times, once per minute, until someone fixes it. Nobody can sleep. Nobody can tell which shouts matter.

The fix is a **dispatcher** sitting at the nurses' station:

- She **groups** the calls: five patients on the same floor all asking for help at once become one note — "Floor 3 needs help" — not five separate shouts.
- She **routes** them: a heart problem goes to the heart doctor, a broken light goes to maintenance, a water request goes to the nearest nurse.
- She **waits a moment** before shouting, in case three more calls about the same floor arrive in the next few seconds.
- She **repeats** the message every few hours if nobody answered, so a real problem is never forgotten — but she does not shout every minute.
- And when the team already knows about a problem ("we are fixing the elevator, stop telling us"), she **silences** those calls for a while — but the call buttons still work, and the silence has an end time and a reason written on it.

That dispatcher is **Alertmanager**. Prometheus is the nurse call button — it notices the problem and shouts. Alertmanager is the person who decides who hears it, how, and how often.

---

## 2. The real definition

### Where Alertmanager sits

Prometheus evaluates alert rules (Day 14–15). When a rule's condition stays true for the `for:` duration, the alert moves from **pending** to **firing**, and Prometheus sends it to Alertmanager over HTTP. From there, Alertmanager owns everything about *delivery*:

```
Prometheus rule fires (alertname + labels + annotations)
        │
        ▼
 Alertmanager receives the alert
        │
        ├── Deduplication — the same alert sent again is not a new alert
        ├── Grouping — alerts that belong together become one notification
        ├── Routing — the routing tree picks the receiver from the alert's labels
        ├── Silences — muted alerts are held back, not deleted
        ├── Inhibition — a bigger alert suppresses its own symptoms
        └── Notification — the receiver sends it to Slack, PagerDuty,
            email, a webhook, or another integration
```

Two facts frame the whole lesson:

1. **Prometheus decides *that* something is wrong. Alertmanager decides *who hears about it*.** Writing a good alert rule (Day 20) and delivering it well are two different jobs, owned by two different tools. A perfect rule with a bad Alertmanager config still pages the wrong person — or pages everyone, every minute.
2. **Everything Alertmanager does is driven by the alert's labels.** The labels a rule sets (`severity`, `team`, `service`, `cluster`...) are the only information the routing tree, the grouping, the silences, and the inhibition rules can see. If the rule's labels are wrong, every decision downstream is wrong. This is why Day 20 matters so much — but first, the delivery machine itself.

### The routing tree

All routing lives in one file, `alertmanager.yml`, under the `route:` block. It is a tree:

- The **root route** matches every alert (it has no matchers) and must name a `receiver`. It is the catch-all of last resort: anything that matches no child route falls through to the root's receiver.
- Each **child route** has `matchers` — label conditions like `severity="page"` or `team="payments"`. An alert walks the children in order, depth-first. The first child whose matchers *all* match wins, and the alert takes that route's receiver.
- With `continue: true`, a matching route does not stop the walk — the alert keeps matching and can land on several receivers (for example, page the on-call *and* post to the team channel).
- Children **inherit** settings they do not set — `receiver`, `group_by`, and the timers — from their parent. Set the defaults once at the root; override only where a route needs different behavior.

### Grouping: one incident, one notification

`group_by` lists the labels that define a group. Alerts with the same values for those labels, on the same route, share one group — and one notification. A good group is one incident: `group_by: ['alertname', 'cluster', 'namespace']` turns 40 pods failing the same check into one message listing all 40. Group by `pod` or `instance` and the same incident becomes 40 separate pings.

Three timers control the pace of a group (defaults from the Alertmanager configuration reference):

| Timer | Default | What it controls |
|---|---|---|
| `group_wait` | 30s | How long a brand-new group waits before its first notification — time for late-arriving sibling alerts to join, or for an inhibiting alert to arrive |
| `group_interval` | 5m | How long to wait before notifying again when new alerts join a group that already notified |
| `repeat_interval` | 4h | How long before re-sending a notification for a group that has not changed — long enough to not spam, short enough that a firing alert is never forgotten |

For pages, shorten `group_wait` (10s) and `repeat_interval` (1h). For ticket routes, lengthen them — batching beats speed when nobody is being woken up.

### Receivers: where the message goes

A receiver pairs a name with one or more integrations: `slack_configs`, `pagerduty_configs`, `email_configs`, `opsgenie_configs`, `webhook_configs`, `msteams_configs`, `telegram_configs`, and more. One receiver can send to several places at once — page PagerDuty *and* post to Slack. A receiver with no integrations is legal and useful for testing: it receives and drops, so you can check routing without notifying anyone.

### Silences: mute, don't delete

A **silence** mutes notifications for alerts whose labels match its matchers, for a time window. Three things to understand about silences:

- The alert **still fires in Prometheus**. Alertmanager only stops notifying. The silence never hides the problem from your dashboards or your queries.
- A silence has an **end time**, an **author**, and a **comment**. Always write the comment — "DB maintenance, upgrading to v15" — because a silence with no reason is a mystery six months later.
- Silences are **temporary by design**. They expire. If the problem is still there when the silence ends, the notifications start again. That is a feature, not a bug: it stops a "temporary" mute from becoming a permanent blind spot.

### Inhibition: the big alert eats its symptoms

An **inhibition rule** says: when alert A (the source) is firing, suppress alert B (the target) if they share the same values for the `equal` labels. The classic case: a host goes down. `InstanceDown` fires — and so do `HighCPU`, `HighMemory`, `DiskFilling`, and every other alert for that host, because a dead host trips everything. The `InstanceDown` alert *inhibits* the rest for the same `instance`, so the on-call gets one page — "the host is down" — instead of twenty pages describing its symptoms. The inhibited alerts are not deleted; they sit in Alertmanager marked inhibited, and they notify the moment the source alert resolves.

---

## 3. A real example

It is 2 AM. Your checkout service runs 40 pods. A bad deploy goes out, and every pod starts returning HTTP 500 errors.

Without Alertmanager, Prometheus fires `CheckoutHighErrorRatio` once per pod — 40 alerts — plus `PodCrashLooping` for the pods that restart, plus `InstanceDown` for the nodes that get overloaded. The on-call phone buzzes 60 times in five minutes. By the third buzz they stop reading. The one alert that matters — "checkout is down" — is buried in the noise.

With Alertmanager, here is what happens instead:

1. **Grouping** — all 40 `CheckoutHighErrorRatio` alerts share `alertname`, `cluster`, and `namespace`, so they become one group. One notification, listing all 40 pods.
2. **Routing** — the alerts carry `severity="page"` and `team="checkout"`. The routing tree matches the child route for critical checkout alerts and sends the group to the `pagerduty-checkout` receiver. The warning alerts from the same deploy carry `severity="ticket"` and go to the ticketing webhook instead. Nobody is paged for a warning.
3. **Group wait** — the first notification waits 10 seconds, so the pods that fail a second later join the same message instead of starting a second one.
4. **Inhibition** — `InstanceDown` fires for two overloaded nodes. It inhibits the `HighCPU` and `HighMemory` alerts on those same instances, so the on-call does not get paged about CPU on a host that is already known to be down.
5. **Repeat** — the checkout alert is still firing an hour later. `repeat_interval: 1h` re-sends the page once, so the shift handover cannot silently drop it. It does not re-send every minute.

Result: the on-call gets **one page** that says "checkout is failing on 40 pods in production," with a link to the runbook. They fix the deploy. When the alerts resolve, Alertmanager sends one resolved notification, and the incident is over. That is the whole job.

---

## 4. What problem does it solve?

1. **Alert storms.** One incident produces dozens of alerts. Grouping turns them into one notification per incident, so humans can actually read what they are paged about.
2. **Wrong-person pages.** Without routing, every alert goes to the same channel, and the DBA gets paged for a switch reboot. The routing tree sends each alert to the team that owns it, based on labels.
3. **Notification spam.** A firing alert re-sent every minute trains people to ignore alerts. The three timers set a sane pace: quick first notice, batched updates, occasional reminders.
4. **Known problems that keep shouting.** A planned maintenance window, a known bug awaiting a fix — silences mute the noise for a bounded time, with a written reason, while the alert keeps firing where you can see it.
5. **Symptom noise from a root cause.** When a host dies, everything on it complains. Inhibition lets the root-cause alert speak and quiets its own symptoms, so one page means one incident.

---

## 5. When to use it — and when NOT to

**Use Alertmanager when:**
- Prometheus fires alerts at all. If you have alert rules, you need Alertmanager — sending alerts straight from Prometheus to a webhook is the same as having no dispatcher: no grouping, no routing, no silences.
- More than one team or service shares a Prometheus. Routing by labels is how each team gets only its own alerts.
- You have ever been paged twice for the same incident. That is a grouping problem, and Alertmanager is the fix.

**Use silences when:**
- The problem is known, someone is working on it, and the notifications add nothing. A deploy, a maintenance window, a known flaky test in staging.
- Always with a comment, an author, and the shortest duration that covers the work. A 2-hour silence for a 2-hour maintenance window — not a 2-week silence "just in case."

**Use inhibition when:**
- One alert is clearly the cause and others are its symptoms on the same object — host down vs. host metrics, service down vs. service errors. The `equal` labels must name the object they share (`instance`, `service`, `cluster`).

**Do NOT:**
- **Silence an alert you do not understand.** A silence is for a *known* problem. If you do not know why an alert fires, silencing it is choosing not to know. Fix the rule or the system instead.
- **Route everything to the pager.** Severity exists for a reason. Only `severity="page"` (or `critical`) should wake a human. Warnings go to chat or tickets. If everything pages, nothing pages — people learn to ignore the pager.
- **Run a single Alertmanager for a critical setup.** One Alertmanager is a single point of failure: if it is down, no alert reaches anyone. For production, run a cluster of them (they gossip with each other and deduplicate) — or use a managed alerting path. High availability is a Day 23-scale topic, but know the trade-off now.
- **Expect Alertmanager to fix a bad alert rule.** If a rule fires on noise, no amount of grouping or silencing makes it a good alert. Fix the rule (Day 20). Alertmanager delivers alerts; it does not judge them.

---

## 6. Hands-on: run Alertmanager, route an alert, silence it (45 minutes)

### Step 1 — Run Alertmanager

The fastest way is Docker. Alertmanager listens on port **9093** by default:

```bash
docker run -d --name alertmanager -p 9093:9093 \
  -v $(pwd)/alertmanager.yml:/etc/alertmanager/alertmanager.yml \
  prom/alertmanager
```

No Docker? Download the release tarball from the Prometheus Alertmanager GitHub releases page and run it directly:

```bash
./alertmanager --config.file=alertmanager.yml
```

Open `http://localhost:9093` — you should see the Alertmanager web UI, with an empty alerts list.

### Step 2 — Point Prometheus at Alertmanager

Prometheus does not find Alertmanager by itself. Tell it where to send firing alerts (add to `prometheus.yml`):

```yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets:
            - "localhost:9093"
```

Reload Prometheus and check `http://localhost:9090/targets` — the Alertmanager target should be **UP**. If Prometheus fires but Alertmanager shows no alert, check this connection first: it is the most common break in the chain.

### Step 3 — Write a routing tree

Save this as `alertmanager.yml`. It is a complete, working starting config — pages go to the pager, warnings go to chat, everything else falls through to the default receiver:

```yaml
# alertmanager.yml — routing, grouping, inhibition
global:
  resolve_timeout: 5m

route:
  receiver: team-chat
  group_by: ['alertname', 'cluster', 'namespace']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  routes:
    # Pages: critical alerts go to the on-call pager, fast.
    - matchers:
        - severity="page"
      receiver: oncall-pager
      group_wait: 10s
      group_interval: 2m
      repeat_interval: 1h
      routes:
        # Critical + checkout team → the checkout rotation.
        - matchers:
            - team="checkout"
          receiver: pagerduty-checkout
    # Warnings that need a ticket, not a page.
    - matchers:
        - severity="ticket"
      receiver: ticket-webhook
      group_interval: 15m
      repeat_interval: 12h

receivers:
  - name: team-chat
    slack_configs:
      - api_url: "https://hooks.slack.com/services/REPLACE-WITH-YOUR-WEBHOOK"
        channel: "#alerts"
        send_resolved: true
  - name: oncall-pager
    pagerduty_configs:
      - routing_key: "REPLACE-WITH-YOUR-PAGERDUTY-KEY"
        send_resolved: true
  - name: pagerduty-checkout
    pagerduty_configs:
      - routing_key: "REPLACE-WITH-YOUR-CHECKOUT-KEY"
        send_resolved: true
  - name: ticket-webhook
    webhook_configs:
      - url: "http://localhost:5001/alerts"
        send_resolved: true

inhibit_rules:
  # When a host is down, mute its symptom alerts on the same instance.
  - source_matchers:
      - alertname="InstanceDown"
    target_matchers:
      - severity="warning"
    equal: ["instance"]
```

Read the tree top to bottom, the way an alert walks it:

- An alert with `severity="page"` and `team="checkout"` matches the first child, then its nested child, and lands on `pagerduty-checkout`. `continue` is false (the default), so it stops there — it does **not** also go to `oncall-pager`.
- An alert with `severity="page"` and `team="payments"` matches the first child but no nested child, so it lands on `oncall-pager`.
- An alert with `severity="ticket"` lands on `ticket-webhook`.
- Anything else — a warning with no ticket severity, an info alert — falls through to the root receiver, `team-chat`.

`send_resolved: true` means the receiver also gets a message when the alert stops firing. Without it, the on-call never learns the incident ended.

### Step 4 — Check the config before you ship it

`amtool` is Alertmanager's command-line tool. Install it from the same release tarball as Alertmanager, or `go install github.com/prometheus/alertmanager/cmd/amtool@latest`. Point it at your server once:

```bash
# ~/.config/amtool/config.yml
alertmanager.url: http://localhost:9093
```

Then validate the file and test the routing **without firing any alert**:

```bash
amtool check-config alertmanager.yml
# Expected: "Checking 'alertmanager.yml'  SUCCESS"

amtool config routes test --config.file=alertmanager.yml \
  --verify.receivers=pagerduty-checkout \
  alertname=CheckoutHighErrorRatio severity=page team=checkout cluster=prod namespace=production

amtool config routes test --config.file=alertmanager.yml \
  --verify.receivers=team-chat \
  alertname=DiskFillingSoon severity=warning cluster=prod namespace=production
```

The first command must report the `pagerduty-checkout` receiver; the second must fall through to `team-chat`. If a test reports the wrong receiver, the labels on your alert rule and the matchers on your route do not agree — fix the mismatch in the file, not by firing alerts and hoping.

Reload Alertmanager after editing the config (no restart needed):

```bash
curl -X POST http://localhost:9093/-/reload
```

### Step 5 — Fire a test alert and watch it arrive

Send a test alert straight into Alertmanager — no Prometheus rule needed:

```bash
amtool alert add TestAlert severity=page team=checkout cluster=prod namespace=production \
  --annotation=summary="Fire drill — testing the checkout page route" \
  --annotation=description="This is a test alert. If the checkout on-call gets paged, routing works."
```

Watch it in the UI at `http://localhost:9093`, and check what Alertmanager holds:

```bash
amtool alert query alertname=TestAlert
amtool alert query --silenced    # include silenced alerts
amtool alert query --inhibited   # include inhibited alerts
```

The alert should appear grouped under `alertname=TestAlert`, routed to `pagerduty-checkout`. When you are done, resolve it by sending it with an end time, or just let `resolve_timeout` (5 minutes) clear it.

### Step 6 — Silence it with amtool

Now mute the same alert for two hours, the way you would during a maintenance window:

```bash
amtool silence add alertname=TestAlert \
  --comment="Fire drill done — silencing the test alert" \
  --author="sre-oncall" \
  --duration=2h
# Output: a silence ID, e.g. b3ede22e-ca14-4aa0-932c-ca2f3445f926
```

Check it, then end it early:

```bash
amtool silence query
amtool silence query alertname=TestAlert

# End the silence now — no need to wait two hours:
amtool silence expire b3ede22e-ca14-4aa0-932c-ca2f3445f926
```

You can also create and manage silences in the web UI at `http://localhost:9093/#/silences`, and through the API (`GET /api/v2/silences`, `POST /api/v2/silences`). The rule is the same everywhere: matchers + end time + author + comment.

### Step 7 — See the full picture: the API

Everything in the UI is also an API, which is how other tools (and your own scripts) read Alertmanager state:

```bash
curl -s http://localhost:9093/api/v2/alerts | head -c 1000
curl -s http://localhost:9093/api/v2/silences | head -c 1000
curl -s http://localhost:9093/api/v2/status | head -c 1000
```

### What to look for

- Prometheus fires but Alertmanager shows nothing: check the `alerting.alertmanagers` target in Prometheus (`/targets` page) and the network between the two. The chain breaks here more often than anywhere else.
- The alert is in Alertmanager but no notification arrives: open the alert in the UI and read its receiver. Then check, in order: is it **silenced**? Is it **inhibited**? Is the group still inside `group_wait`? Is the receiver's integration (Slack webhook, PagerDuty key) actually valid?
- One incident, forty notifications: `group_by` includes `pod` or `instance`. Group by the labels one incident shares — `alertname`, `cluster`, `namespace` — not by the labels that differ per replica.
- The same alert re-pages all night: `repeat_interval` is too short for that route, or the alert genuinely never resolved and nobody fixed it. A repeat is a reminder, not a fix.
- A silence that never ends: someone created it with a long duration and no comment. Expire it, and write the reason next time.

---

## 7. Key terms from today

- **Alertmanager** — the Prometheus component that receives firing alerts and decides who hears about them, how often, and bundled with what. Prometheus detects; Alertmanager delivers.
- **Routing tree** — the `route:` block in `alertmanager.yml`: a tree of routes with label matchers. The first matching child wins (unless `continue: true`); anything unmatched falls to the root receiver.
- **Receiver** — a named destination for notifications: Slack, PagerDuty, email, Opsgenie, a webhook, and more. One receiver can send to several integrations at once.
- **Grouping (`group_by`)** — alerts sharing the same values for the listed labels become one notification. Group by the labels one incident shares, never by `pod` or `instance`.
- **`group_wait` / `group_interval` / `repeat_interval`** — the three timers: wait before the first notification of a new group (default 30s), wait before notifying about new alerts in a notified group (default 5m), and re-send an unchanged firing group (default 4h).
- **Silence** — a time-boxed mute for alerts matching given label matchers, with an author and a comment. The alert keeps firing in Prometheus; only the notification stops. Silences expire.
- **Inhibition (`inhibit_rules`)** — when a source alert fires, suppress target alerts that share the same `equal` labels (for example, `InstanceDown` inhibits the warning alerts on that same instance).
- **`amtool`** — Alertmanager's command-line tool: check configs, test routing, query alerts, and add/expire silences.
- **Resolved notification** — a message sent when a firing alert stops (`send_resolved: true`). Without it, the on-call never learns the incident ended.
- **Deduplication** — Prometheus re-sends firing alerts every minute; Alertmanager treats repeats of the same alert as one alert, not many.

---

## 8. Common mistakes

1. **Routing every severity to the pager.** If warnings page people at 3 AM, they learn to ignore the pager — and then they ignore the real pages too. Only `severity="page"` (or `critical`) wakes a human. Warnings go to chat or tickets.
2. **Grouping by `pod` or `instance`.** One incident on 40 pods becomes 40 notifications. Group by the labels the incident shares — `alertname`, `cluster`, `namespace` — and let the notification list the affected instances inside one message.
3. **Silencing an alert you do not understand.** A silence is for a *known* problem with a *written reason* and an *end time*. Silencing a mystery alert is choosing not to know. And a silence with no comment is a mystery to the next person on call.
4. **Forgetting the inhibition `equal` labels.** An inhibit rule with no `equal` labels (or the wrong ones) either suppresses alerts it should not, or suppresses nothing at all. The source and target must share the object — `instance`, `service`, `cluster` — or the rule cannot tell which symptoms belong to which cause.
5. **Never testing the route.** A typo in a matcher (`severity="pages"` instead of `severity="page"`) sends every page to the default receiver, and nobody notices until a real incident pages the wrong channel. `amtool config routes test` costs ten seconds. Run it after every routing change.

---

## 9. Recap — the 5 things to remember

1. **Prometheus detects, Alertmanager delivers:** Prometheus decides something is wrong; Alertmanager decides who hears about it, how often, and bundled with what — driven entirely by the alert's labels.
2. **The routing tree is a first-match walk:** children are checked in order, the first whose matchers all match wins, children inherit settings from the parent, and anything unmatched falls through to the root receiver — the catch-all.
3. **Grouping turns one incident into one notification:** group by the labels an incident shares (`alertname`, `cluster`, `namespace`), never by `pod` or `instance`; the three timers (`group_wait` 30s, `group_interval` 5m, `repeat_interval` 4h) set the pace.
4. **Silences mute notifications, not alerts:** the alert keeps firing in Prometheus; a silence needs matchers, an end time, an author, and a comment — and it expires, so a "temporary" mute can never become a permanent blind spot.
5. **Inhibition lets the cause speak and quiets the symptoms:** when `InstanceDown` fires, the warning alerts on that same instance are held back — one page, one incident — and they notify again the moment the source alert resolves.

**Tomorrow — Day 20:** Writing good alerts: symptoms vs causes, RED and USE methods — how to write rules that fire on real problems, stay quiet the rest of the time, and tell the on-call exactly what is broken.
