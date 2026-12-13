# Day 24 — Google Managed Service for Prometheus

**In one line:** **Google Cloud Managed Service for Prometheus (GMP)** keeps the Prometheus way of working — scrape targets, PromQL, labels, rules — but Google runs the hard backend: global storage, long retention, and query scale, so you stop operating sharded Prometheus servers yourself.

---

## 1. Explain it like I'm five

Yesterday (Day 23) you were the librarian who hired more librarians. You split the books between them. That worked, but now *you* must manage all the librarians: their desks, their holidays, their mistakes, and the question "how is the whole library?" that no single librarian can answer.

Now imagine a big company says: "Keep your small local collectors. They still walk around your building and collect the books. But send every book to our giant central library. We will store it for two years, keep it safe, and answer questions about all your buildings at once."

That is GMP. Small collectors still run near your apps and scrape `/metrics` the normal Prometheus way. But the samples are pushed to Google's central time-series database, **Monarch** — the same system Google uses to monitor its own services, and the backend behind Cloud Monitoring. You query it with PromQL. You do not run the big storage servers, you do not shard them, and you do not plan disk space for two years of data.

You traded running servers for paying per sample and trusting Google's cloud. That trade is the whole topic today.

---

## 2. The real definition

### What GMP is, piece by piece

GMP is a Prometheus-compatible monitoring service on Google Cloud. It separates the three jobs a single Prometheus server used to do (Day 13, Day 23):

1. **Collection** — scraping targets. This still happens close to your workloads, because only something inside your network can reach your pods. Google never reaches into your cluster to scrape; your collectors push data out to Google Cloud.
2. **Storage** — Monarch, Google's global time-series database. Metrics are kept for **two years by default, included in the price**. No local TSDB sizing, no Thanos/Cortex/Mimir to operate (Day 21), no shard count to choose (Day 23).
3. **Query and rules** — PromQL through Cloud Monitoring (Metrics Explorer, dashboards), through Grafana with a Prometheus data source, or through a Prometheus-compatible HTTP API. Alerting and recording rules run in a rule evaluator.

Because storage is global, one query can cover many clusters, regions, and even projects. Cloud Monitoring **metrics scopes** decide which projects one query can see; a scoping project hosts the scope. This is the "global query problem" from Day 23, answered by the vendor instead of by you.

### Two ways to collect

**Managed collection** (Google's recommendation). On GKE it is on by default for Autopilot clusters (GKE 1.25+) and Standard clusters (GKE 1.27+), and it also works on non-GKE Kubernetes. Google deploys and upgrades the in-cluster pieces for you:

- a **collector DaemonSet** — one collector per node, scraping only targets on its own node, so collection scales sideways automatically as nodes are added;
- the **gmp-operator**, which turns your config into scrape jobs;
- a **rule-evaluator** for alerting and recording rules;
- an **alertmanager** that sends firing alerts to your notification channels.

You do not write `prometheus.yml`. You write small Kubernetes custom resources:

- `PodMonitoring` — scrape pods in one namespace (the same namespace as the resource).
- `ClusterPodMonitoring` — scrape matching pods in all namespaces.
- `ClusterNodeMonitoring` — scrape node components such as kubelet and cAdvisor.
- `Rules` / `ClusterRules` — alerting and recording rules, scoped to a namespace or the whole cluster.

The collector adds labels that tell you where each series came from, such as `project_id`, `location`, `cluster`, `namespace`, `job`, and `instance`. Those labels are how one global query can still split results per cluster or namespace.

**Self-deployed collection.** You keep running Prometheus your own way — your Helm chart, prometheus-operator, your scrape configs — but you swap the upstream binary for Google's drop-in replacement binary. It scrapes and evaluates rules like normal Prometheus and also exports samples to Monarch. You still scale and shard the collectors yourself, but storage and global query are Google's problem. This is the gentle migration path: same configs, managed backend. One hard limit to know: exporting from a federation server or a remote-write receiver is not supported — export from the servers that scrape, or aggregate locally with filters and recording rules before export.

There are also collection paths for VMs (the Ops Agent) and Cloud Run, but Kubernetes is where most teams meet GMP first.

### How you pay

GMP charges **per sample ingested**, not per server and not per active series up front. As of the pricing page checked for this lesson, the first tier is **$0.06 per million samples** (first 0–50 billion samples per billing account, with lower tiers after that), and Monitoring API reads are charged per time series returned after a free allotment. Prices change — always check the current pricing page before you budget.

Per-sample pricing has a simple consequence you can compute: samples per second = series × (1 ÷ scrape interval). Double the scrape frequency and you double the bill. Scrape every 15s instead of 30s and you pay twice as much for the same series. Histograms cost more than plain numbers, because each non-empty bucket counts too. So the cost levers are the ones you already know: fewer useless series (Day 10), metric filtering with relabeling, and sane scrape intervals. Cardinality still matters — it just shows up as samples, not as a server melting.

---

## 3. A real example

A company runs 12 GKE clusters across three regions. Each cluster had its own Prometheus pair, sharded in the two biggest clusters. Dashboards existed per cluster, but the question "what is our total error rate right now?" needed 12 queries and a spreadsheet. Retention was 15 days locally, so "did this start before last month's release?" was unanswerable. Two engineers spent real time every month on Prometheus upgrades, disk alerts, and shard rebalancing.

They move to GMP managed collection, cluster by cluster. In each cluster they delete the big Prometheus StatefulSets and write `PodMonitoring` resources for their services, with `metricRelabeling` keep-filters so only useful metrics are ingested. The collector DaemonSet appears on every node; nobody sizes it.

Now one PromQL query in Cloud Monitoring answers the global question, grouped by the injected `cluster` label:

```promql
sum by (cluster) (rate(http_requests_total{status=~"5.."}[5m]))
  /
sum by (cluster) (rate(http_requests_total[5m]))
```

Grafana dashboards keep working — the data source points at GMP instead of at 12 local servers. Retention is two years, so the "before last month's release" question is now a normal query. The monthly Prometheus babysitting mostly disappears.

The new monthly conversation is about the bill: one team scraped a chatty exporter every 15s and ingested hundreds of metrics nobody queried. The fix was a keep-filter and a 60s interval — a config change, not a capacity project. That is the honest shape of managed Prometheus: operations pain becomes cost discipline.

---

## 4. What problem does it solve?

1. **Operating the backend.** Sharding, HA pairs, disk growth, upgrades, and the global query layer (Days 21–23) become Google's job. Your team keeps only small collectors and config.
2. **Long retention without a project.** Two years of metrics by default, instead of 15 days on local disk or a self-run Thanos/Mimir with object storage.
3. **One global view.** Many clusters, regions, and projects answer as one PromQL endpoint, with labels to split the answer back apart. No federation of aggregates, no partial sums.
4. **Scale without resharding.** Collection scales per node automatically; storage scale is Monarch's problem. Adding a cluster does not mean rebalancing shards.
5. **Keeping the Prometheus ecosystem.** Same exposition format, same PromQL, same exporters, Grafana dashboards keep working. You change who runs the backend, not how your apps expose metrics.

---

## 5. When to use it — and when NOT to

**Use GMP when:**
- You already run on Google Cloud, especially GKE, and Prometheus operations are eating team time.
- You need global queries across clusters/regions/projects, or retention measured in years.
- Your scale is heading toward the sharding conversation and you would rather not have it.
- You want the gentle path: self-deployed collectors first, managed collection later.

**Do NOT use it (or think hard) when:**
- **Your metrics must not leave your network.** Air-gapped, regulated, or data-residency rules may forbid pushing samples to Google Cloud. Self-hosted Prometheus keeps everything inside.
- **You are not on Google Cloud and do not want to be.** Collectors can run outside GCP, but you then pay data-transfer fees and take a cloud dependency for a core signal. Tomorrow's lesson covers the AWS and Azure equivalents for the same reason.
- **Your volume is huge and steady, and you have the team.** Per-sample pricing is predictable, but at very large, constant volume a well-run self-hosted stack can be cheaper. Do the arithmetic with your real samples/second before deciding.
- **You need full upstream Prometheus behavior.** GMP is Prometheus-*compatible*, not a Prometheus server you control. Some workflows (exporting from a federation server, arbitrary local config tricks) do not map. Check the exact features you depend on.
- **Nobody will own cost discipline.** Managed does not mean free of cardinality thinking. Unfiltered exporters at 15s intervals will quietly build a bill. Someone must own filters, intervals, and the ingestion dashboard.

Honest trade-off: GMP trades control and data locality for operational simplicity and global scale. For a GKE shop drowning in Prometheus operations, that trade is usually right. For a regulated or multi-cloud shop, it may be exactly wrong.

---

## 6. Hands-on: managed collection on GKE (30 minutes)

You need a GKE cluster and `gcloud` + `kubectl`. This uses a small example app that exposes Prometheus metrics, so you can see the full loop: enable → scrape → query.

### Step 1 — Check whether managed collection is already on

```bash
gcloud config set project PROJECT_ID

gcloud container clusters describe CLUSTER_NAME \
  --location=LOCATION \
  --format='value(monitoringConfig.managedPrometheusConfig.enabled)'
```

Expected: `True` on most current GKE clusters. If it prints `False`, enable it (this can take a few minutes):

```bash
gcloud container clusters update CLUSTER_NAME \
  --location=LOCATION \
  --enable-managed-prometheus

gcloud container clusters get-credentials CLUSTER_NAME \
  --location=LOCATION --project PROJECT_ID
```

### Step 2 — Deploy a target and tell GMP to scrape it

```bash
kubectl create ns gmp-test

# Example app: 3 replicas, exposes example_requests_total and a histogram
# on a port named "metrics".
kubectl -n gmp-test apply -f \
  https://raw.githubusercontent.com/GoogleCloudPlatform/prometheus-engine/v0.19.4/examples/example-app.yaml
```

Now the important part — the scrape config is a custom resource, not a Prometheus config file. Save as `pod-monitoring.yaml`:

```yaml
apiVersion: monitoring.googleapis.com/v1
kind: PodMonitoring
metadata:
  name: prom-example
  namespace: gmp-test
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: prom-example
  endpoints:
  - port: metrics
    interval: 30s
    metricRelabeling:
    # Cost control: ingest only the metrics we actually use.
    - action: keep
      regex: example_requests_total|up
      sourceLabels: [__name__]
```

```bash
kubectl apply -f pod-monitoring.yaml
kubectl get podmonitoring -A
```

Expected: your `prom-example` PodMonitoring in namespace `gmp-test`. The collector on each node now scrapes matching pods on that node every 30s and pushes samples to Monarch. Note the `metricRelabeling` keep-filter: without it, every metric the app exposes is ingested and billed. Filtering at collection time is the main cost lever.

### Step 3 — Query it with PromQL

Simplest check: open Cloud Monitoring → Metrics Explorer, switch to PromQL, and run:

```promql
sum by (cluster, namespace) (rate(example_requests_total[5m]))
```

Or use the Prometheus-compatible HTTP API from your terminal:

```bash
curl -s -G \
  "https://monitoring.googleapis.com/v1/projects/PROJECT_ID/location/global/prometheus/api/v1/query" \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  --data-urlencode 'query=sum by (cluster, namespace) (rate(example_requests_total[5m]))'
```

Expected: a JSON response with `"status":"success"` and one series per cluster/namespace, carrying the injected labels (`project_id`, `location`, `cluster`, `namespace`, `job`, `instance`). Give it a minute or two after applying the PodMonitoring — the first scrape plus ingestion is not instant. An empty result usually means the selector does not match the pod labels, the port name is wrong, or the keep-filter dropped your metric name.

### Step 4 — Add a rule (alerting without running Alertmanager yourself)

Save as `rules.yaml`. `Rules` is namespace-scoped, so the expression is automatically limited to this namespace's series:

```yaml
apiVersion: monitoring.googleapis.com/v1
kind: Rules
metadata:
  name: example-rules
  namespace: gmp-test
spec:
  groups:
  - name: example
    interval: 30s
    rules:
    - alert: ExampleTargetDown
      expr: sum(up{job="prom-example"}) < 3
      for: 2m
      labels:
        severity: warning
      annotations:
        summary: "Fewer than 3 example targets are up"
```

```bash
kubectl apply -f rules.yaml
```

The managed rule-evaluator evaluates this against Monarch and hands firing alerts to the managed alertmanager, which you configure with your notification channels. For cluster-wide rules, use `ClusterRules` instead.

### Step 5 — Clean up

```bash
kubectl delete ns gmp-test
```

Deleting the namespace removes the app, the PodMonitoring, and the Rules. Samples already ingested stay in Monarch for the retention period — and stop costing new ingestion the moment scraping stops.

### What to look for

- **No data in Metrics Explorer:** check the pod labels really match `selector.matchLabels`, the container port is *named* `metrics`, and your keep-filter regex matches the real metric name. Then check `kubectl get podmonitoring -A` shows the resource in the right namespace — PodMonitoring only scrapes its own namespace.
- **Data present but labels surprise you:** `job` comes from the PodMonitoring name, and `cluster`/`location`/`namespace` are injected. Write queries against these labels, not against the labels your old local Prometheus used.
- **Bill growing faster than expected:** look at samples ingested by metric name and namespace in Cloud Monitoring. The usual causes are a chatty exporter with no keep-filter, a 15s interval where 60s would do, and high-cardinality labels (Day 10) multiplying series.
- **Grafana shows only local data:** the Grafana data source must point at the GMP endpoint with refreshed OAuth credentials (Google provides a data source syncer for this). A plain Prometheus data source without that setup queries the wrong place.

---

## 7. Key terms from today

- **GMP** — Google Cloud Managed Service for Prometheus: Prometheus-compatible collection, storage, and query, with Google operating the backend.
- **Monarch** — Google's global time-series database behind Cloud Monitoring and GMP; stores GMP metrics for two years by default.
- **Managed collection** — Google deploys and upgrades the collectors (DaemonSet, operator, rule-evaluator, alertmanager); you configure scraping with custom resources.
- **Self-deployed collection** — you run Prometheus your way with Google's drop-in binary, which also exports samples to Monarch; you still scale and shard collectors.
- **PodMonitoring / ClusterPodMonitoring** — custom resources that select pods to scrape, in one namespace or across all namespaces, with port, interval, and metric filtering.
- **Rules / ClusterRules** — custom resources holding Prometheus alerting and recording rule groups, namespace-scoped or cluster-scoped.
- **Metrics scope** — Cloud Monitoring construct deciding which projects one query can see; hosted by a scoping project.
- **Per-sample pricing** — you pay for samples ingested (series × scrape frequency), not for servers; filtering and intervals are the cost levers.
- **Injected labels** — `project_id`, `location`, `cluster`, `namespace`, `job`, `instance` added by the collector so global queries can split results.

---

## 8. Common mistakes

1. **Enabling collection but writing no PodMonitoring.** Managed collection installs collectors; it does not guess your targets. No PodMonitoring (or managed metrics package) means no application metrics, however healthy the collectors look.
2. **Scraping everything, filtering nothing.** Ingesting every metric from every exporter at 15s is the fastest way to a surprising bill. Start with keep-filters and 30–60s intervals; widen only what dashboards and alerts actually use.
3. **Forgetting PodMonitoring is namespace-scoped.** The same resource must exist in each namespace you want scraped, or use ClusterPodMonitoring deliberately — knowing it matches across the whole cluster.
4. **Writing queries with old local labels.** After migration, `job`, `cluster`, and `namespace` come from GMP's injected labels. Dashboards copied from a local Prometheus often need label fixes, not PromQL fixes.
5. **Assuming "managed" means "no cost thinking."** Cardinality (Day 10) still multiplies series, and series × frequency is literally the bill. Managed removes server operations, not metric hygiene.
6. **Trying to export from a federation server.** With self-deployed collection, export from the scraping servers. Federation/remote-write-receiver export is not supported; aggregate locally first if you need to reduce volume.

---

## 9. Recap — the 5 things to remember

1. **GMP splits the jobs:** small collectors scrape near your apps and push samples to Monarch; Google runs storage, global query, and retention (two years by default).
2. **Managed collection is the default path:** collector DaemonSet per node, configured with `PodMonitoring`/`ClusterPodMonitoring` and `Rules`/`ClusterRules` — no `prometheus.yml`, no shard count, automatic upgrades on GKE.
3. **Self-deployed collection is the migration path:** keep your Prometheus setup, swap in Google's drop-in binary, and let Monarch take over storage and global queries.
4. **You pay per sample:** series × scrape frequency is the bill, so keep-filters, sane intervals, and cardinality hygiene (Day 10) are your cost controls.
5. **The trade is control for operations:** you give up data locality and full upstream control; you gain global PromQL across clusters/projects and stop babysitting sharded Prometheus servers (Day 23).

**Tomorrow — Day 25:** Amazon Managed Service for Prometheus and Azure Monitor managed Prometheus — the same managed idea on AWS and Azure, and how the three clouds differ.

---

*Sources checked for this lesson: Google Cloud documentation on managed collection setup, querying via the Prometheus API/Grafana, and cost controls; Google Cloud pricing page for Managed Service for Prometheus (per-sample tiers). Prices and defaults change — verify before budgeting.*
