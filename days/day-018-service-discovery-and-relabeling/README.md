# Day 18 — Service Discovery and Relabeling in Prometheus

**In one line:** In a world where servers and pods appear and disappear every minute, Prometheus cannot rely on a hand-written list of targets — so **service discovery** asks a live source (Kubernetes, Consul, a cloud API, or a file) "who exists right now?", and **relabeling** turns that raw answer into clean targets with the right address, path, and labels.

---

## 1. Explain it like I'm five

Imagine you run a pizza delivery service. Every day, new drivers join, some quit, and some change their phone numbers. You have a list of drivers on a piece of paper on the wall.

If you only update that paper once a month, two things go wrong: you call drivers who quit weeks ago (and nobody answers), and you never call the new drivers (so they sit idle while orders pile up).

The smart fix is a **live roster**: a board that updates itself the moment a driver joins, quits, or changes number. You look at the board, not the old paper.

That board is **service discovery**.

- The drivers are your **targets** — the servers, pods, and services Prometheus scrapes.
- The board is a source Prometheus asks again and again: the Kubernetes API, Consul, the EC2 API, a DNS server, or a simple file.
- But the board is messy. It lists a driver as "DRIVER-4829, bike, night-shift, phone 555-0142, joined Tuesday." You do not want all of that in your phone. You want a clean contact: name, number, and which shift.
- Cleaning up the board's messy notes into clean contacts is **relabeling**.

The big idea: **discovery finds the targets; relabeling decides which ones to scrape, how to reach them, and what labels they carry.** You never edit a target list by hand again.

---

## 2. The real definition

### The problem: static lists do not survive real systems

Day 13 showed `static_configs` — a hand-written list of `host:port` targets in `prometheus.yml`. That works for five fixed servers. It breaks the moment your system is dynamic:

- A Kubernetes pod lives for 20 minutes, then a new one replaces it with a different IP.
- An auto-scaling group adds three servers at 9 AM and removes them at 6 PM.
- A deploy rolls out a new version and every pod name changes.

Every change would need a human to edit `prometheus.yml` and reload Prometheus. In a busy cluster, that is hundreds of edits a day — and every missed edit means a blind spot (a target never scraped) or a ghost (a dead target scraped forever, failing every time).

### Service discovery: ask, don't list

With service discovery, Prometheus asks a source for the current list of targets, on a schedule, and keeps its own list up to date:

```
Kubernetes API / Consul / EC2 / DNS / a file / an HTTP endpoint
        │  "who exists right now?"  (asked again and again)
        ▼
 Prometheus service discovery
        │  a list of targets, each with an address and metadata labels
        ▼
 Relabeling (filter, rewrite, label)
        │  the final list of scrape targets
        ▼
 Scrape → TSDB
```

Each discovery mechanism is a `*_sd_configs` block inside a scrape job:

| Mechanism | What it asks | Typical use |
|---|---|---|
| `kubernetes_sd_configs` | The Kubernetes API | Anything in a cluster: nodes, pods, services, endpoints |
| `file_sd_configs` | JSON or YAML files on disk | A script or config tool writes the files; Prometheus re-reads them |
| `http_sd_configs` | An HTTP endpoint returning the same JSON as file SD | An internal inventory service |
| `consul_sd_configs` | A Consul service registry | Classic service discovery outside Kubernetes |
| `dns_sd_configs` | DNS SRV or A records | Services announced through DNS |
| `ec2_sd_configs`, `azure_sd_configs`, `gce_sd_configs` | Cloud APIs | VMs in AWS, Azure, or GCP, with their tags |
| `docker_sd_configs` | The Docker daemon | Containers on a Docker host |

All of them produce the same thing: a list of targets. Every target has an **address** and a set of **metadata labels** that describe it.

### The `__meta_*` labels: discovery's raw notes

Every target that comes out of discovery carries two kinds of labels:

- **`__address__`** — where to scrape. A special label. It is the `host:port` Prometheus will connect to, unless a relabeling rule changes it.
- **`__meta_*` labels** — the raw metadata from the source. For Kubernetes pods, for example: `__meta_kubernetes_namespace`, `__meta_kubernetes_pod_name`, `__meta_kubernetes_pod_ip`, `__meta_kubernetes_pod_label_app`, `__meta_kubernetes_pod_annotation_prometheus_io_scrape`, and many more. For EC2, the instance tags arrive as `__meta_ec2_tag_<name>`.

Two facts about these labels matter more than anything else in this lesson:

1. **Labels that start with `__` are internal.** They exist only while Prometheus is deciding what to scrape. They are **dropped before anything is stored** — you can never query `__meta_kubernetes_namespace` in PromQL. If you want that information on your stored metrics, a relabeling rule must first copy it onto a normal label, like `namespace`.
2. **They are the input to relabeling.** Relabeling reads these labels, and only these labels, to decide what to do with each target.

### Relabeling: a small program that runs on every target

`relabel_configs` is a list of rules. They run **in order**, one after another, on every discovered target, **before the scrape**. Each rule is a `relabel_config` with seven fields:

| Field | What it does | Default |
|---|---|---|
| `source_labels` | Which label values to read (joined into one string) | — |
| `separator` | The string placed between joined values | `;` |
| `regex` | A regular expression (RE2) the joined value must match — **fully anchored**, as if wrapped in `^(?:...)$` | `(.*)` (matches everything) |
| `replacement` | The value to write, with `$1`, `$2` for capture groups | `$1` (the first capture group, or the whole value) |
| `target_label` | The label to write to (or compare against) | — |
| `modulus` | The divisor for `hashmod` | — |
| `action` | What to do | `replace` |

The actions:

| Action | What it does |
|---|---|
| `replace` | If the regex matches, write `replacement` into `target_label`. No match, no change. An empty result removes the label. |
| `keep` | Keep the target only if the regex matches. Everything else is dropped, never scraped. |
| `drop` | Drop the target if the regex matches. Everything else is kept. |
| `labelmap` | For every label **name** matching the regex, copy its value to a new label named by `replacement`. The original stays. |
| `labeldrop` | Remove every label whose **name** matches the regex. |
| `labelkeep` | Remove every label whose **name** does **not** match the regex. |
| `hashmod` | Write `MD5(value) % modulus` into `target_label` — the building block for sharding (Day 23). |
| `keepequal` / `dropequal` | Keep or drop the target when the joined source value equals the current value of `target_label`. No regex involved. |
| `lowercase` / `uppercase` | Write the case-converted value into `target_label`. |

Three special labels you can write with `replace` control **how** the scrape happens:

- **`__address__`** — change where Prometheus connects (for example, swap in a different port).
- **`__metrics_path__`** — change the URL path (default `/metrics`).
- **`__scheme__`** — change `http` to `https`.

### Two stages of relabeling — do not mix them up

| Stage | Where it runs | Input | What it decides |
|---|---|---|---|
| `relabel_configs` | After discovery, **before** the scrape | The target's labels, including `__meta_*` | Which targets to scrape, their address/path/scheme, and their target labels |
| `metric_relabel_configs` | After the scrape, **before** storage | The scraped samples, including `__name__` (the metric name) | Which series to keep or drop, and what their labels look like |

The difference matters for cost: dropping a target in `relabel_configs` means it is never scraped — no network traffic, no storage. Dropping a series in `metric_relabel_configs` still pays the scrape, but saves the storage. Use the first stage to choose targets, the second to trim series.

### Kubernetes SD roles: one source, six different questions

`kubernetes_sd_configs` takes a `role` — which kind of Kubernetes object to discover:

| Role | Discovers | Address is... | Use case |
|---|---|---|---|
| `node` | Cluster nodes | Node IP + kubelet port | Node exporter, kubelet metrics |
| `pod` | All pods (every container port) | Pod IP + container port | App metrics, annotation-based scraping |
| `service` | Services | Service IP + service port | Blackbox-probing service endpoints |
| `endpoints` | Endpoints (the pods behind a service) | Pod IP + target port | The ServiceMonitor pattern — the most common |
| `endpointslice` | EndpointSlices | Pod IP + target port | Same as `endpoints`, scales better in big clusters |
| `ingress` | Ingress resources | Ingress host + 80/443 | Blackbox-probing external URLs |

Each role attaches its own `__meta_kubernetes_*` labels. The `pod` role gives you `__meta_kubernetes_pod_name`, `__meta_kubernetes_pod_label_<name>` (pod labels, dots turned into underscores), and `__meta_kubernetes_pod_annotation_<name>` (pod annotations). The `endpoints` role gives you `__meta_kubernetes_service_name`, `__meta_kubernetes_endpoints_name`, `__meta_kubernetes_endpoint_port_name`, and `__meta_kubernetes_endpoint_ready` — whether that pod is ready to serve traffic.

---

## 3. A real example

Your team runs a checkout service in Kubernetes. There are 12 pods across two namespaces, `production` and `staging`. Deploys replace pods every day; each new pod gets a new name and a new IP. Some pods carry the annotation `prometheus.io/scrape: "true"`, some expose metrics on a custom port (`prometheus.io/port: "8081"`), and some on a custom path (`prometheus.io/path: "/internal/metrics"`).

Without service discovery, someone would have to edit `prometheus.yml` after every deploy. Nobody does that reliably, so half the pods are unscraped and the dashboards lie.

With Kubernetes SD and relabeling, one scrape job handles all of it, forever:

1. Discovery asks the Kubernetes API: "give me every pod." It gets 12 targets, each with `__meta_kubernetes_*` labels.
2. A `keep` rule drops every pod without the `prometheus.io/scrape: "true"` annotation. Only the pods that opted in survive.
3. A `replace` rule reads the `prometheus.io/port` annotation and rewrites `__address__` to use that port.
4. A `replace` rule reads the `prometheus.io/path` annotation and sets `__metrics_path__`.
5. A `labelmap` rule copies every pod label (`app`, `version`, `team`) onto the target as real labels.
6. Two `replace` rules copy the namespace and pod name into clean `namespace` and `pod` labels.

Result: every checkout pod is scraped at its own address, path, and port, with labels you can actually query — `checkout_requests_total{namespace="production", pod="checkout-7d9f-x2k4p", version="v2.4.1"}` — and the next deploy needs no config change at all. The config describes the *rule*, not the *list*.

---

## 4. What problem does it solve?

1. **Targets that change faster than humans can edit.** Pods, containers, and auto-scaled VMs appear and disappear constantly. Discovery keeps the target list current without a human in the loop.
2. **The "we forgot to add the new service" blind spot.** With a static list, a new service is invisible until someone remembers to add it. With discovery, it appears on the list the moment it exists — and a `keep` rule based on an annotation or label decides whether it gets scraped.
3. **The ghost-target problem.** A dead server in a static list fails every scrape, forever, until someone cleans it up. Discovery removes it automatically.
4. **Labels that come from the real world.** The namespace, the team, the version, the environment — that information already exists in Kubernetes labels, EC2 tags, or Consul metadata. Relabeling copies it onto your metrics, so your queries and alerts can use it, instead of someone re-typing it (wrong) in a config file.
5. **One config for many environments.** The same scrape job works in staging and production, because the labels come from the environment itself — not from a config that differs per cluster.

---

## 5. When to use it — and when NOT to

**Use service discovery when:**
- Your targets change often — Kubernetes, auto-scaling groups, containers, ephemeral environments. This is the normal case for anything cloud-native.
- You have more than a handful of targets. Past about ten, a hand-written list is a maintenance burden and a source of mistakes.
- The metadata you need for labels already lives in the source — Kubernetes labels and annotations, EC2 tags, Consul tags. Copy it; do not re-type it.

**Use `file_sd_configs` when:**
- A script, a CI pipeline, or a config-management tool (Ansible, Terraform) already knows your targets and can write them to a file. Prometheus re-reads the file automatically (default every 5 minutes) — no reload, no restart.
- You want discovery without giving Prometheus access to an API (for example, no Kubernetes API credentials in a locked-down environment).

**Use `static_configs` when:**
- You have a few targets that never change — a database server, a bare-metal box, a fixed appliance. A static list is simpler and easier to read, and there is nothing to discover.

**Do NOT:**
- **Use discovery without relabeling rules.** Raw discovery scrapes everything it finds, on the default path and port, with no useful labels. In a cluster that means scraping every pod in every namespace, including system pods and pods that do not even expose metrics. Always filter with `keep`/`drop` first.
- **Copy every `__meta_*` label onto your series.** A `labelmap` with a wide regex (like `__meta_kubernetes_pod_label_(.+)`) copies noisy labels too — `pod-template-hash`, deploy timestamps — and each one adds cardinality (Day 10) and storage cost. Copy the labels you query on; drop the rest.
- **Put relabeling logic in `metric_relabel_configs` that belongs in `relabel_configs`.** Dropping a whole target's series after scraping still pays the scrape. Filter targets before the scrape.
- **Expect `__meta_*` labels in your queries.** They never reach storage. If a dashboard query references `__meta_kubernetes_namespace`, it will return nothing, always. Copy it to `namespace` first.

---

## 6. Hands-on: file-based discovery, then Kubernetes pod discovery (45 minutes)

### Step 1 — File-based service discovery: targets from a file, no reload

File SD is the simplest discovery to try on your own machine, and it shows the whole idea with no cluster needed. Prometheus watches the files and picks up changes automatically.

First, create a targets file:

```yaml
# /etc/prometheus/targets/web-servers.yml
- targets:
    - "web-01.example.com:9100"
    - "web-02.example.com:9100"
  labels:
    env: "production"
    role: "web"
- targets:
    - "db-01.example.com:9100"
  labels:
    env: "production"
    role: "database"
```

The format is a list of groups. Each group has `targets` (a list of `host:port` addresses) and `labels` (attached to every target in the group). The same format works as JSON.

Now point a scrape job at it (add to the `prometheus.yml` from Day 13):

```yaml
scrape_configs:
  - job_name: "file-sd-nodes"
    file_sd_configs:
      - files:
          - "/etc/prometheus/targets/*.yml"
        refresh_interval: 30s
```

Reload Prometheus (no restart needed for config changes):

```bash
curl -X POST http://localhost:9090/-/reload
```

Then check that discovery found your targets — two pages tell the story:

- `http://localhost:9090/targets` — the final scrape targets, with their labels.
- `http://localhost:9090/service-discovery` — what discovery found **before** relabeling, including the raw `__meta_*` labels. This is the page to open when a target is missing or wrong: it shows you the input your relabeling rules are working with.

Now edit the file — add `web-03.example.com:9100` to the web group — and watch the targets page. Within 30 seconds (the `refresh_interval`), the new target appears, with no reload and no restart. That is service discovery: **the list is a live query, not a written-down fact.**

### Step 2 — The classic Kubernetes pattern: scrape only the pods that opt in

This is the most widely used relabeling config in the Prometheus world. Pods opt in with three annotations:

```yaml
# On the pod (or its Deployment):
annotations:
  prometheus.io/scrape: "true"
  prometheus.io/path: "/internal/metrics"   # optional, default is /metrics
  prometheus.io/port: "8081"                # optional, default is the container port
```

And the scrape job that reads them:

```yaml
scrape_configs:
  - job_name: "kubernetes-pods"
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      # 1. Keep only pods that opted in. A pod without the annotation
      #    has an empty value here, which does not match "true".
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
        regex: "true"
        action: keep

      # 2. If the pod sets a custom path, scrape that instead of /metrics.
      - source_labels: [__meta_kubernetes_pod_annotation_prometheus_io_path]
        regex: (.+)
        target_label: __metrics_path__

      # 3. If the pod sets a custom port, rewrite the address to use it.
      #    The regex strips any existing port, then appends the annotated one.
      - source_labels: [__address__, __meta_kubernetes_pod_annotation_prometheus_io_port]
        regex: '([^:]+)(?::\d+)?;(\d+)'
        replacement: "$1:$2"
        target_label: __address__

      # 4. Copy every pod label (app, version, team, ...) onto the target.
      - action: labelmap
        regex: __meta_kubernetes_pod_label_(.+)

      # 5. Copy namespace and pod name into clean, queryable labels.
      - source_labels: [__meta_kubernetes_namespace]
        target_label: namespace
      - source_labels: [__meta_kubernetes_pod_name]
        target_label: pod
```

Walk through what happens to one pod, `checkout-7d9f-x2k4p` in namespace `production`, with labels `app=checkout`, `version=v2.4.1` and annotations `prometheus.io/scrape: "true"`, `prometheus.io/port: "8081"`:

| Step | What changes |
|---|---|
| Discovery | Target appears: `__address__ = 10.0.4.17:8080`, plus all `__meta_kubernetes_*` labels |
| Rule 1 (`keep`) | Annotation is `"true"` — target survives |
| Rule 2 (path) | No path annotation — the regex `(.+)` does not match the empty value, so nothing changes; path stays `/metrics` |
| Rule 3 (port) | `__address__` becomes `10.0.4.17:8081` |
| Rule 4 (`labelmap`) | New labels appear: `app="checkout"`, `version="v2.4.1"` |
| Rules 5–6 | New labels appear: `namespace="production"`, `pod="checkout-7d9f-x2k4p"` |
| After relabeling | All `__meta_*` and `__` labels are dropped. The stored series carry `job`, `namespace`, `pod`, `app`, `version` |

If you do not have a cluster handy, you can run the same rules against `static_configs` with the `__meta_*` labels written by hand — it is a useful way to test relabeling logic before it touches production:

```yaml
# A stand-in for kubernetes_sd_configs: same labels, no cluster needed
scrape_configs:
  - job_name: "kubernetes-pods-test"
    static_configs:
      - targets: ["10.0.4.17:8080"]
        labels:
          __meta_kubernetes_namespace: "production"
          __meta_kubernetes_pod_name: "checkout-7d9f-x2k4p"
          __meta_kubernetes_pod_label_app: "checkout"
          __meta_kubernetes_pod_label_version: "v2.4.1"
          __meta_kubernetes_pod_annotation_prometheus_io_scrape: "true"
          __meta_kubernetes_pod_annotation_prometheus_io_port: "8081"
    relabel_configs:
      # ... paste rules 1–6 from above ...
```

### Step 3 — Validate the config before you reload

A typo in a regex can silently drop every target. Check the file first:

```bash
promtool check config prometheus.yml
```

Expected output: `Checking prometheus.yml` followed by `SUCCESS`. If it fails, fix the error before reloading — a broken config reload is rejected, but a *valid* config with a wrong regex is accepted and silently scrapes nothing.

Then reload, and check the targets page: every pod you expect should be **UP**, with the labels from Step 2. A target that is missing was dropped by a `keep`/`drop` rule — open the service-discovery page to see it before relabeling and work out which rule removed it.

### Step 4 — The endpoints pattern: scrape the pods behind a Service

The `pod` role scrapes every pod directly. The `endpoints` role scrapes the pods *behind a Service* — the pattern the Prometheus Operator's ServiceMonitor uses, and the one most teams settle on:

```yaml
scrape_configs:
  - job_name: "kubernetes-service-endpoints"
    kubernetes_sd_configs:
      - role: endpoints
    relabel_configs:
      # Only scrape services that opted in.
      - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_scrape]
        regex: "true"
        action: keep
      # Only scrape pods that are ready to serve traffic.
      - source_labels: [__meta_kubernetes_endpoint_ready]
        regex: "true"
        action: keep
      # Optional scheme and path from the service annotation.
      - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_scheme]
        regex: (https?)
        target_label: __scheme__
      - source_labels: [__meta_kubernetes_service_annotation_prometheus_io_path]
        regex: (.+)
        target_label: __metrics_path__
      # Optional port from the service annotation.
      - source_labels: [__address__, __meta_kubernetes_service_annotation_prometheus_io_port]
        regex: '([^:]+)(?::\d+)?;(\d+)'
        replacement: "$1:$2"
        target_label: __address__
      # Copy the service's labels (team, tier, ...) onto the target.
      - action: labelmap
        regex: __meta_kubernetes_service_label_(.+)
      - source_labels: [__meta_kubernetes_namespace]
        target_label: namespace
      - source_labels: [__meta_kubernetes_service_name]
        target_label: service
```

The extra rule here is the `__meta_kubernetes_endpoint_ready` check: without it, Prometheus scrapes pods that are still starting up or draining, and every one of those failed scrapes shows up as noise. The `endpoints` role knows readiness; the `pod` role does not.

### Step 5 — Sharding with hashmod: split targets across two Prometheus servers

When one Prometheus cannot keep up (Day 23 covers the full story), `hashmod` splits the targets. Each server keeps only its share:

```yaml
# On prometheus-1: keep the targets whose hash is 0
relabel_configs:
  - source_labels: [__address__]
    modulus: 2
    target_label: __tmp_hash
    action: hashmod
  - source_labels: [__tmp_hash]
    regex: "0"
    action: keep

# On prometheus-2: the same config, but regex "1"
```

`__tmp_hash` starts with `__`, so it is dropped after relabeling and never stored. The same address always hashes to the same number, so the split is stable across restarts — no target is scraped twice, none is missed. (Federation, Day 22, is how you query across both servers afterward.)

### Step 6 — Trim series after the scrape with metric_relabel_configs

Relabeling also runs after the scrape. This is where you cut storage cost: drop noisy metrics, and drop labels you never query on.

```yaml
scrape_configs:
  - job_name: "kubernetes-pods"
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      # ... the rules from Step 2 ...
    metric_relabel_configs:
      # Drop Go runtime metrics from every app — useful for debugging,
      # but rarely worth storing for every pod in the fleet.
      - source_labels: [__name__]
        regex: "go_.*"
        action: drop
      # Drop the noisy pod-template-hash label from every series.
      # (labeldrop matches on label NAMES, so source_labels is not used.)
      - regex: "pod_template_hash"
        action: labeldrop
```

Remember the cost difference: dropping the `go_*` series here still scrapes them — the network and CPU cost is paid, only the storage is saved. If a whole job's metrics are unwanted, drop the *target* in `relabel_configs` instead.

### What to look for

- A target that is missing from `/targets` but visible on `/service-discovery`: a `keep`/`drop` rule removed it. Check the regex — remember it is fully anchored, so `prod` does not match `production`; you need `prod.*`.
- A query that returns nothing for a label you expected: the label was never copied out of `__meta_*` land. `__meta_kubernetes_namespace` is not queryable; `namespace` is.
- Every series carrying a label like `pod_template_hash` or `pod-template-hash`: a `labelmap` with too wide a regex copied labels you do not need. Narrow the regex, or add a `labeldrop` in `metric_relabel_configs`.
- A target scraped on the wrong port or path: the annotation rule did not fire. Check the annotation name in the `__meta_kubernetes_pod_annotation_*` label — dots in annotation names become underscores, so `prometheus.io/port` is `__meta_kubernetes_pod_annotation_prometheus_io_port`, not `..._prometheus.io.port`.
- `promtool check config` passes but nothing is scraped: the config is *valid* but a rule is wrong. Valid and correct are different things — the service-discovery page is the debugger.

---

## 7. Key terms from today

- **Service discovery** — Prometheus asking a live source (Kubernetes, Consul, EC2, DNS, a file, an HTTP endpoint) for the current list of targets, instead of reading a hand-written list.
- **Target** — one `host:port` that Prometheus scrapes, plus the labels attached to it.
- **`__address__`** — the special label holding the target's `host:port`. Relabeling can rewrite it to change where Prometheus connects.
- **`__meta_*` labels** — raw metadata from the discovery source (`__meta_kubernetes_namespace`, `__meta_ec2_tag_name`, ...). They exist only during relabeling and are dropped before storage.
- **Relabeling (`relabel_configs`)** — an ordered list of rules that runs on every discovered target before the scrape: filter targets, rewrite address/path/scheme, and copy metadata onto real labels.
- **`metric_relabel_configs`** — relabeling that runs after the scrape, before storage: keep or drop whole series, or change their labels. It saves storage, not scrape cost.
- **RE2 regex, fully anchored** — relabeling regexes behave as if wrapped in `^(?:...)$`: the whole joined value must match, not just part of it.
- **`keep` / `drop`** — the filter actions: keep only targets whose value matches, or drop the ones that match.
- **`labelmap`** — copy every label whose *name* matches a regex to a new name given by the replacement (for example, `__meta_kubernetes_pod_label_(.+)` → `app`, `version`).
- **`hashmod`** — write `MD5(value) % modulus` into a label; the building block for splitting targets across several Prometheus servers.
- **Kubernetes SD roles** — `node`, `pod`, `service`, `endpoints`, `endpointslice`, `ingress`: six different questions to ask the Kubernetes API, each returning different targets and `__meta_*` labels.
- **File SD (`file_sd_configs`)** — discovery from JSON/YAML files on disk, re-read automatically (default every 5 minutes). A script or config tool writes the files; Prometheus picks up changes with no reload.

---

## 8. Common mistakes

1. **Writing a regex as if it were a partial match.** Relabeling regexes are fully anchored. `regex: prod` matches only the exact value `prod` — not `production`, not `prod-us`. To match a prefix you need `prod.*`. This is the single most common reason a `keep` rule drops everything.
2. **Querying `__meta_*` labels in PromQL.** They never reach the TSDB. `up{__meta_kubernetes_namespace="production"}` returns nothing, always. Copy the value to a real label (`namespace`) in `relabel_configs` first.
3. **Scraping everything discovery returns.** Raw Kubernetes discovery finds every pod in every namespace, including system pods that expose no metrics. Always put a `keep` rule first — annotation-based opt-in, a namespace filter, or a label filter — before any other rule.
4. **Copying labels you never use.** A wide `labelmap` (`__meta_kubernetes_pod_label_(.+)`) copies `pod-template-hash` and every other pod label onto every series. Each one is cardinality (Day 10) and storage. Copy the labels your queries and alerts use; drop the rest with `labeldrop`.
5. **Using `metric_relabel_configs` to avoid scraping a target.** Dropping series after the scrape does not stop the scrape. The target is still hit every 15 seconds, the network and CPU cost is still paid — only the storage is saved. To not scrape something at all, drop the target in `relabel_configs`.

---

## 9. Recap — the 5 things to remember

1. **Static lists do not survive dynamic systems:** pods, containers, and auto-scaled VMs change too fast to edit by hand — Prometheus asks a live source instead, and that asking is **service discovery**.
2. **Discovery gives you an address and raw notes:** every target arrives with `__address__` and `__meta_*` labels — and those `__` labels are internal, dropped before storage, never queryable.
3. **Relabeling is the pipeline between discovery and scrape:** ordered rules that filter targets (`keep`/`drop`), rewrite how to reach them (`__address__`, `__metrics_path__`, `__scheme__`), and copy metadata onto real labels (`labelmap`, `replace`).
4. **Regexes are fully anchored:** `prod` matches only `prod`, not `production` — write `prod.*` for a prefix, and test rules with `promtool check config` plus the service-discovery page.
5. **Two stages, two costs:** `relabel_configs` chooses targets before the scrape (saves scrape + storage); `metric_relabel_configs` trims series after the scrape (saves storage only). Filter targets early, trim series late.

**Tomorrow — Day 19:** Alertmanager: routing, grouping, and silences — how an alert finds the right person, why ten copies of the same alert become one, and how to silence a known problem without losing the signal.
