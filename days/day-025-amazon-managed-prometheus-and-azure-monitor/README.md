# Day 25 — Amazon Managed Service for Prometheus and Azure Monitor managed Prometheus

**In one line:** AWS and Azure sell the same idea you saw on Google Cloud yesterday — keep Prometheus scraping and PromQL, let the cloud run storage, scaling, and long retention — but each cloud wires collection, identity, retention, and pricing in its own way.

---

## 1. Explain it like I'm five

Yesterday, Google offered to run the giant central library for your metric books. Today, two other big companies make the same offer.

Amazon says: "Here is a **workspace** — a big, safe storeroom in one AWS Region. Your own small collectors still walk around your building, collect the books, and send copies to the storeroom. Every delivery must carry your AWS ID badge, signed in the AWS way. Or, if your building is an EKS cluster, we can send our own collector to do the walking for you."

Microsoft says: "Here is an **Azure Monitor workspace** — the storeroom. If your building is an AKS cluster, flip one switch and our agent moves in, collects the books, and sends them to the storeroom. We keep them for 18 months, and storage itself is free — you pay for delivering books and for asking questions."

Same promise, different house rules. Today you learn both sets of rules, and how to choose between the three clouds.

---

## 2. The real definition

### The shared shape

All three managed Prometheus services split the old single Prometheus server (Day 13) into the same three jobs:

1. **Collection** — scraping `/metrics` near your workloads. Something inside your network must do this; the cloud cannot reach into your cluster by itself.
2. **Storage** — a managed, highly available time-series store you do not size, shard (Day 23), or back up.
3. **Query and rules** — PromQL, recording rules, and alerting, usually viewed through Grafana.

What differs is who runs the collector, how it proves its identity, how long data lives, and which meters run your bill.

### Amazon Managed Service for Prometheus (AMP)

AMP is a serverless, Prometheus-compatible service. The unit you create is a **workspace**, in one AWS account and one Region. Data ingested into a workspace is replicated across three Availability Zones in that Region. Metrics are kept **150 days by default**, and you can configure retention up to **1095 days (three years)**.

Collection is mostly *your* job, with three common paths:

- **Your Prometheus server or agent** scrapes targets and **remote-writes** to the workspace endpoint. Requests are signed with **AWS SigV4**, and the identity needs the IAM permission `aps:RemoteWrite` on the workspace. This works from EKS, self-managed Kubernetes, EC2, ECS, or on-premises — anywhere that can reach the endpoint with AWS credentials.
- **The AWS Distro for OpenTelemetry (ADOT) Collector** scrapes Prometheus targets and remote-writes to AMP, also with SigV4. This is the path AWS pushes when you want one collector for metrics, logs, and traces.
- **The AWS managed collector (scraper)** — an agentless option for EKS: AWS runs a scraper that pulls metrics from your EKS cluster and sends them to your workspace. Least work, least control; for example, its scrape interval cannot go below 30 seconds, and changing its configuration means creating a new scraper.

Rules and alerting are managed too: you upload **rule group namespaces** (recording and alerting rules in normal Prometheus YAML) and an **Alertmanager definition** to the workspace, and AMP evaluates them. For dashboards, **Amazon Managed Grafana** connects to AMP as a Prometheus data source with SigV4 authentication, or your own Grafana can do the same.

Pricing has several meters (US East list prices checked for this lesson; verify before budgeting): **ingestion** at $0.90 per 10 million samples for the first 2 billion samples per month, with cheaper tiers above that; **storage** at $0.03 per GB-month for samples and metadata; and **query samples processed** at $0.10 per billion samples scanned by PromQL queries. The managed collector adds its own per-collector-hour and per-sample charges. The lesson from Day 24 still holds — samples per second = series × scrape frequency — but on AMP, storage and query volume also appear on the bill.

### Azure Monitor managed service for Prometheus

Azure's service stores Prometheus metrics in an **Azure Monitor workspace** (not to be confused with a Log Analytics workspace, which holds logs — that distinction matters in Phase 3). Data is retained for **18 months, with storage included at no extra cost**. Pricing is based on **samples ingested** and **samples processed by queries**; there is no direct charge for the workspace itself.

Collection is more turnkey than AMP when you are on AKS:

- **Managed collection on AKS (and Azure Arc-enabled Kubernetes):** enabling Azure Monitor metrics installs Microsoft's agent (the `ama-metrics` pods in `kube-system`) and creates a **data collection rule (DCR)** that routes scraped metrics to your Azure Monitor workspace. Default targets cover nodes, kubelet, cAdvisor, and kube-state-metrics-style cluster metrics, and Microsoft ships preconfigured dashboards, recording rules, and alerts. You add your own scrape jobs through a ConfigMap.
- **Remote-write from self-managed Prometheus:** if you already run Prometheus (in AKS, Arc, VMs, or even another cloud or on-premises), it can remote-write directly to the Azure Monitor workspace. Authentication uses a **managed identity** or **Microsoft Entra ID** application, and that identity needs the **Monitoring Metrics Publisher** role on the workspace's data collection rule.

Querying is PromQL through **Azure Managed Grafana**, the Azure portal's metrics explorer for the workspace, or the workspace's Prometheus query endpoint. Recording and alert rule groups are managed as Azure resources attached to the workspace.

### The three clouds, side by side

| | Google (Day 24) | Amazon AMP | Azure Monitor managed Prometheus |
|---|---|---|---|
| Storage unit | Cloud Monitoring project / metrics scope | AMP workspace (account + Region) | Azure Monitor workspace (Region) |
| Default retention | 2 years, included | 150 days, configurable to 1095 days | 18 months, storage included |
| Managed collection | Collector DaemonSet on GKE, `PodMonitoring` CRDs | Agentless scraper for EKS; otherwise your Prometheus/ADOT | Agent add-on on AKS/Arc, DCR routing |
| Bring your own Prometheus | Self-deployed binary exporting to Monarch | Remote-write with SigV4 + IAM | Remote-write with managed identity / Entra ID |
| Identity | Google IAM / OAuth | AWS IAM, SigV4 signing | Azure RBAC, managed identity |
| Pricing meters | Per sample ingested (+ API reads) | Ingestion + storage GB-month + query samples (+ collector) | Samples ingested + query samples; storage included |
| Grafana | Your Grafana + data source syncer | Amazon Managed Grafana or your own (SigV4) | Azure Managed Grafana or your own |

The pattern to remember: **the closer you stay to the cloud's own Kubernetes (GKE/EKS/AKS), the more collection is done for you; the further away, the more it becomes "remote-write with that cloud's identity system."**

---

## 3. A real example

A retail company runs its checkout platform on EKS in two AWS Regions, and a smaller analytics platform on AKS. Each cluster had a Prometheus pair with 15-day local retention. Every capacity question — "how did checkout traffic grow over the last quarter?" — hit the same wall: the data was already deleted.

On AWS, they create one AMP workspace per Region. Their existing Prometheus servers keep scraping exactly as before; the team only adds a `remote_write` block with SigV4 and grants `aps:RemoteWrite` to the Prometheus service account through IAM Roles for Service Accounts. Local Prometheus retention drops to a few hours — it is now just a scraper and buffer. Dashboards move to Amazon Managed Grafana pointed at AMP. Retention is set to 400 days so year-over-year comparisons work.

On Azure, they create an Azure Monitor workspace and enable Azure Monitor metrics on the AKS cluster with one CLI command (below). The agent starts collecting node and cluster metrics immediately; they add a scrape job for the analytics app through the ConfigMap. Eighteen months of retention comes included, so nobody has the retention conversation at all.

The first surprise is the AMP bill: a chatty exporter scraped every 15 seconds was remote-writing hundreds of metrics nobody queried, and now ingestion, storage, *and* dashboard queries all meter that waste. The fix is the same as Day 24 — a keep-filter in `write_relabel_configs` and a 60-second interval. The second surprise is identity, not metrics: the Azure remote-write from a VM outside AKS fails until the managed identity gets the Monitoring Metrics Publisher role on the data collection rule. In managed Prometheus, half of "it doesn't work" is really "the badge is wrong."

---

## 4. What problem does it solve?

1. **Operating the backend** — sharding, HA pairs, disk growth, upgrades, and long-term storage (Days 21–23) become the cloud's job on AWS and Azure, exactly as on Google Cloud.
2. **Retention longer than local disk** — 150 days to 3 years on AMP, 18 months included on Azure, instead of the classic 15 days. Capacity planning and "when did this start?" questions become answerable.
3. **Many clusters, one query** — several EKS or AKS clusters can write to one workspace and be queried together with PromQL, split apart again by labels like `cluster`.
4. **Keeping the Prometheus ecosystem** — same exposition format, same PromQL, same exporters, Grafana dashboards keep working. You change who runs the backend, not how apps expose metrics.
5. **Cloud-native identity and governance** — IAM policies on AWS, Azure RBAC and managed identities on Azure. Access to metrics follows the same controls as the rest of your cloud estate.

---

## 5. When to use it — and when NOT to

**Use AMP when** your workloads already live on AWS (especially EKS), your team knows IAM, and you want to keep your own Prometheus/ADOT collection while deleting the storage problem. **Use Azure managed Prometheus when** you are on AKS or Arc and want the most turnkey collection of the three — one switch, agent installed, dashboards and alerts preconfigured.

**Do NOT use them (or think hard) when:**

- **Your metrics must not leave your network.** Regulated or air-gapped environments may forbid sending samples to a cloud workspace. Self-hosted Prometheus keeps everything inside.
- **You are multi-cloud and want one pane of glass.** Each workspace is regional and cloud-bound. Three clouds can mean three workspaces, three identity systems, and three bills — unless you deliberately remote-write everything into one place and accept the transfer costs and dependency. (Day 60 and Day 69 return to this.)
- **Your volume is huge, steady, and you have the team.** Per-sample pricing is predictable, but at very large constant volume a well-run self-hosted stack (Day 21) can be cheaper. Do the arithmetic with your real samples/second.
- **You need full upstream Prometheus behavior.** Both services are Prometheus-*compatible*, not Prometheus servers you control. Check the exact features you depend on — rule evaluation details, query limits, label limits — before migrating.
- **Nobody will own cost discipline.** Unfiltered exporters at 15-second intervals build a bill on every cloud. On AMP you pay to ingest, store, *and* query the waste. Someone must own filters, intervals, and the ingestion dashboard.

Honest trade-off: AMP gives you the most collection freedom and the most meters to watch. Azure gives you the smoothest AKS onboarding and the simplest storage story. Both trade data locality and full control for not operating a metrics backend.

---

## 6. Hands-on: one workspace on each cloud

### Part A — AMP: create a workspace and remote-write to it

You need the AWS CLI configured with permission to create AMP workspaces.

```bash
# 1. Create the workspace
aws amp create-workspace --alias day25-demo --region us-east-1

# Note the workspaceId from the output (ws-xxxxxxxx-...), then get endpoints:
aws amp describe-workspace --workspace-id ws-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx \
  --region us-east-1
```

Expected: a JSON object with `status.statusCode` moving to `ACTIVE`, an `arn`, and a `prometheusEndpoint` like `https://aps-workspaces.us-east-1.amazonaws.com/workspaces/ws-.../`. The remote-write URL is that endpoint plus `api/v1/remote_write`.

Give the identity that will send metrics permission to write. Minimal IAM policy (attach it to the Prometheus pod's role via IRSA/Pod Identity, or to your test user):

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": ["aps:RemoteWrite"],
    "Resource": "arn:aws:aps:us-east-1:ACCOUNT_ID:workspace/ws-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  }]
}
```

Now add remote-write to your Prometheus config. The `sigv4` block is the whole trick — Prometheus signs each request with AWS credentials from its environment:

```yaml
# prometheus.yml (add to your existing config)
remote_write:
  - url: https://aps-workspaces.us-east-1.amazonaws.com/workspaces/ws-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/api/v1/remote_write
    sigv4:
      region: us-east-1
    queue_config:
      max_samples_per_send: 1000
      max_shards: 200
      capacity: 2500
    write_relabel_configs:
      # Cost control: only send metrics someone actually queries.
      - action: keep
        regex: up|http_requests_total|node_cpu_seconds_total
        sourceLabels: [__name__]
```

Restart Prometheus and check its logs for remote-write errors. A `403` almost always means the IAM policy or region is wrong; a `400` usually means the payload itself (for example, samples too far in the past or label problems).

Query it back. The cleanest way is Amazon Managed Grafana (add AMP as a Prometheus data source with SigV4 auth) or your own Grafana with SigV4 enabled. Run:

```promql
sum by (job) (rate(http_requests_total[5m]))
```

Expected: the same series your local Prometheus shows, now served from the workspace. If Grafana returns an authentication error, the Grafana identity needs `aps:QueryMetrics` (and related read actions) on the workspace — writing and reading are separate permissions.

Clean up when done:

```bash
aws amp delete-workspace --workspace-id ws-xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx \
  --region us-east-1
```

### Part B — Azure: enable managed Prometheus on AKS

You need the Azure CLI and an existing AKS cluster with managed identity authentication.

```bash
# 1. Create the Azure Monitor workspace (this enables managed Prometheus storage)
export RESOURCE_GROUP=my-rg
export LOCATION=eastus
export CLUSTER=my-aks

export WORKSPACE_ID=$(az monitor account create \
  --name day25-workspace \
  --resource-group $RESOURCE_GROUP \
  --location $LOCATION \
  --query id -o tsv)

# 2. Turn on collection for the cluster, pointing at that workspace
az aks update \
  --name $CLUSTER \
  --resource-group $RESOURCE_GROUP \
  --enable-azure-monitor-metrics \
  --azure-monitor-workspace-resource-id $WORKSPACE_ID
```

Expected: the command completes after a few minutes. Microsoft installs the metrics agent and creates the data collection rule that routes data to your workspace. Verify the agent is running:

```bash
az aks get-credentials --name $CLUSTER --resource-group $RESOURCE_GROUP
kubectl get pods -n kube-system | grep ama-metrics
```

Expected: `ama-metrics` pods in `Running` state. Default collection (nodes, kubelet, cAdvisor, cluster metrics) starts without further config. To scrape your own app, add a job to the `ama-metrics-prometheus-config` ConfigMap in `kube-system` — its `prometheus-config` key holds a normal Prometheus scrape config fragment:

```yaml
# Fragment inside the ConfigMap's prometheus-config key
scrape_configs:
  - job_name: my-app
    kubernetes_sd_configs:
      - role: pod
    relabel_configs:
      - source_labels: [__meta_kubernetes_pod_label_app]
        regex: my-app
        action: keep
      - source_labels: [__meta_kubernetes_pod_container_port_name]
        regex: metrics
        action: keep
```

Then query with PromQL in Azure Managed Grafana (link it during enablement with `--grafana-resource-id`, or add the workspace as a data source afterwards) or in the portal's metrics explorer for the workspace:

```promql
sum by (cluster) (rate(container_cpu_usage_seconds_total[5m]))
```

Expected: CPU usage series per cluster, from data the agent scraped and shipped to the workspace. Empty results usually mean the agent pods are not running, the DCR association is missing, or you are querying a different workspace than the one the cluster writes to. Also check your own access: querying requires the **Monitoring Data Reader** role on the workspace — again, the badge, not the metrics.

### What to look for

- **AMP remote-write 403:** wrong region in the `sigv4` block, missing `aps:RemoteWrite`, or the pod is not actually using the IAM role you think it is.
- **AMP bill higher than expected:** check ingestion by metric name; the usual causes are an unfiltered exporter, a 15s interval where 60s would do, and high-cardinality labels (Day 10). Remember storage and query samples are separate meters.
- **Azure agent running but no app metrics:** default targets do not include your app. You must add a scrape job to the ConfigMap, and the pod labels/port name must match your relabel rules.
- **Azure query returns nothing but ingestion works:** you probably lack Monitoring Data Reader on the workspace, or Grafana points at a different workspace.
- **Comparing the three clouds:** do not compare headline per-sample prices alone. Retention included (Azure 18 months, Google 2 years, AMP 150 days default), storage meters, and query meters change the real total.

---

## 7. Key terms from today

- **AMP** — Amazon Managed Service for Prometheus: serverless, Prometheus-compatible storage, query, rules, and alerting on AWS.
- **AMP workspace** — the unit of isolation in AMP, in one account and Region; replicated across three Availability Zones; 150-day default retention, configurable to 1095 days.
- **SigV4** — AWS Signature Version 4 request signing; how Prometheus/ADOT/Grafana authenticate to AMP, backed by IAM permissions like `aps:RemoteWrite` and `aps:QueryMetrics`.
- **Managed collector (scraper)** — AWS-run agentless collection for EKS into AMP; simplest path, least control (for example, minimum 30s scrape interval).
- **ADOT** — AWS Distro for OpenTelemetry; the collector AWS recommends for scraping and remote-writing to AMP (Day 63 goes deeper).
- **Azure Monitor workspace** — Azure resource that stores Prometheus (and OpenTelemetry) metrics for managed Prometheus; 18 months retention with storage included. Different from a Log Analytics workspace, which stores logs.
- **Data collection rule (DCR)** — Azure Monitor configuration that defines what is collected and which workspace it goes to; the remote-write identity needs Monitoring Metrics Publisher on it.
- **ama-metrics agent** — Microsoft's in-cluster agent on AKS/Arc that scrapes Prometheus targets and ships samples to the Azure Monitor workspace.
- **Monitoring Metrics Publisher / Monitoring Data Reader** — Azure RBAC roles for writing metrics to, and reading metrics from, a workspace. Writing and reading are separate badges on both clouds.

---

## 8. Common mistakes

1. **Treating AMP like it scrapes for you.** By default AMP is a store and query engine; nothing collects until you run Prometheus, ADOT, or the managed scraper. Azure on AKS is the opposite — collection is installed for you — and mixing up the two models wastes an afternoon.
2. **Forgetting the identity half.** Remote-write fails with 403s on AWS without `aps:RemoteWrite`, and on Azure without Monitoring Metrics Publisher on the DCR. Grafana reads fail separately without query permissions. Debug the badge first.
3. **Scraping everything, filtering nothing.** On AMP you pay to ingest, store, and query every useless sample. Start with keep-filters and 30–60s intervals on every cloud.
4. **Assuming retention is the same everywhere.** 150 days (AMP default), 18 months (Azure), 2 years (Google) lead to very different capacity-planning answers. Set AMP retention deliberately instead of discovering the default during an incident review.
5. **Confusing Azure Monitor workspace with Log Analytics workspace.** Prometheus metrics go to the former; logs go to the latter. Sending one to the other, or querying the wrong one, looks exactly like "no data."
6. **Comparing only the per-sample price.** Storage meters, query meters, collector charges, included retention, and data-transfer costs decide the real bill. Compare totals for your own samples/second and query load.

---

## 9. Recap — the 5 things to remember

1. **Same idea, three house rules:** keep Prometheus scraping and PromQL; the cloud runs storage, scale, and retention. Collection, identity, retention, and pricing meters are where AWS, Azure, and Google differ.
2. **AMP is a workspace you remote-write to:** SigV4 + IAM, 150-day default retention (up to 1095 days), managed rules/Alertmanager, Amazon Managed Grafana for dashboards. Collection is yours (Prometheus, ADOT) unless you use the EKS managed scraper.
3. **Azure managed Prometheus is turnkey on AKS:** one switch installs the `ama-metrics` agent and a data collection rule; metrics land in an Azure Monitor workspace with 18 months of retention and storage included.
4. **Identity is half the system:** `aps:RemoteWrite`/`aps:QueryMetrics` on AWS, Monitoring Metrics Publisher/Data Reader on Azure. Most "no data" reports are permission problems wearing a metrics costume.
5. **Cost discipline travels with you:** samples/second = series × scrape frequency on every cloud, and AMP also meters storage and queries. Filters, sane intervals, and cardinality hygiene (Day 10) are still your job.

**Tomorrow — Day 26:** Logs deep dive: what makes a good log line — Phase 2 (metrics) ends here, and we start Phase 3, the story in words.

---

*Sources checked for this lesson: AWS documentation for Amazon Managed Service for Prometheus (workspace model, retention, ingestion, managed collector) and AWS pricing examples for AMP meters; Microsoft Learn documentation for Azure Monitor managed service for Prometheus (workspace, 18-month retention, AKS enablement CLI, remote-write authentication) and Azure Monitor pricing structure. Prices and defaults change — verify before budgeting.*
