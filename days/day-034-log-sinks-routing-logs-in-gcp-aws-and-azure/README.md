# Day 34 — Log Sinks: Routing Logs in GCP, AWS, and Azure

**In one line:** A log sink is a routing rule inside the cloud platform — "logs that match this filter go to that destination" — called **log sinks** in Google Cloud, **subscription filters** in AWS CloudWatch Logs, and **diagnostic settings** in Azure Monitor.

---

## 1. Explain it like I'm five

Yesterday (Day 33), Fluent Bit and Fluentd were the mail couriers *you* run: they pick up letters from every machine and deliver them where you say.

Today, imagine the building already has a mail room. Every letter your apps write already lands in one central room — Cloud Logging in Google Cloud, a CloudWatch log group in AWS, Azure Monitor in Azure. You do not need a courier. You just put sorting rules on the wall:

- "Error letters → the search office, so we can find them fast during an incident."
- "Every letter → the cheap archive warehouse, keep for one year."
- "Security letters → the central security team's building, in another account."

That sorting rule is a **log sink**. Each cloud has its own name for it, but the idea is the same everywhere:

```
logs arrive  →  filter (which logs?)  →  destination (where to?)  →  permission (who is allowed to write there?)
```

Three parts, always. If one part is wrong, logs quietly go nowhere — and that is the most common failure in this whole topic.

---

## 2. The real definition

A **log sink** (routing rule) has three parts:

1. **A filter** — which log entries match. "Severity is ERROR or higher." "The JSON field `level` equals `error`." "All log categories of this resource." An empty or "all" filter matches everything.
2. **A destination** — where matching entries are delivered: an analytics dataset, object storage for archive, a stream, a search index, a central security account.
3. **An identity with permission** — the cloud writes to the destination *as somebody*. If that identity has no permission on the destination, delivery fails, often silently.

The three clouds implement the same idea with different names, different units, and different limits:

| | Google Cloud | AWS | Azure |
|---|---|---|---|
| Name | **Log sink** (in the Log Router) | **Subscription filter** (on a CloudWatch log group) | **Diagnostic setting** (on an Azure resource) |
| Rule is attached to | A project, folder, organization, or billing account | One log group | One resource (or subscription / management group for activity log) |
| Filter language | Logging query language (`severity>=ERROR`) | CloudWatch filter pattern (`{ $.level = "error" }`) | Log **categories** or category groups (`allLogs`, `audit`) — no free-text filter |
| Destinations | Log bucket, BigQuery dataset, Cloud Storage bucket, Pub/Sub topic, another project | Kinesis Data Streams, Amazon Data Firehose, Lambda, cross-account logical destination, OTLP endpoint | Log Analytics workspace, storage account, Event Hubs, partner solution |
| Writing identity | The sink's **writer identity** (a service account) | An IAM **role** you pass (not needed for Lambda) | Azure Monitor service itself; destinations must exist first |

### Google Cloud — log sinks

Cloud Logging receives log entries, and the **Log Router** checks every entry against every sink in the project. Each sink that matches gets its own copy — one entry can go to BigQuery *and* Cloud Storage *and* stay in the default log bucket at the same time.

Key facts:

- Destinations: a **log bucket** (query in Cloud Logging, can link to BigQuery), a **BigQuery dataset** (SQL analytics, join logs with business data), a **Cloud Storage bucket** (cheap long-term archive, JSON files), a **Pub/Sub topic** (stream out to Splunk, Datadog, or your own consumer), or **another project** (centralize, then re-route there).
- The destination must already exist before you create the sink.
- Every sink that writes outside its own project's log bucket has a **writer identity** — a service account Google creates for the sink. It starts with **no permission** on your destination. Until you grant it, exports fail. This is the number-one "my sink delivers nothing" cause.
- **Aggregated sinks** live on a folder or organization and can include all child projects (`--include-children`), so new projects are covered automatically. An **intercepting** aggregated sink can stop matching logs from reaching project-level sinks — powerful for central control, dangerous if you forget it exists.
- Every project starts with a `_Default` sink to the `_Default` log bucket and a `_Required` sink for audit logs you cannot turn off. Adding an **exclusion** to `_Default` is a classic cost move: keep errors in the searchable bucket, exclude chatty info logs (more on Day 35).

### AWS — subscription filters

AWS has no single "sink" button. The routing rule is a **subscription filter** attached to one **CloudWatch log group**: matching log events stream out in near real time to a destination.

Key facts:

- Destinations: **Amazon Data Firehose** (the usual path to S3 archive or OpenSearch), **Kinesis Data Streams** (your own consumers), **Lambda** (transform, alert, forward anywhere), a **cross-account logical destination** (a Firehose/Kinesis stream in a central logging account), or an **OTLP HTTPS endpoint** (a third-party observability platform).
- There is **no direct "to S3" or "to OpenSearch"** subscription. Firehose (or Lambda) is the bridge: CloudWatch → Firehose → S3. If someone says "we stream CloudWatch logs to S3," there is a Firehose stream in the middle.
- For Firehose/Kinesis destinations you pass an IAM **role** that CloudWatch Logs assumes to deliver. For Lambda, instead, you grant CloudWatch Logs permission to invoke the function.
- The filter pattern decides what flows: empty pattern = everything; `ERROR` = lines containing that text; `{ $.level = "error" }` = JSON field match; `{ $.statusCode >= 500 }` = numeric match. Filtering here is filtering *before you pay* for downstream delivery and storage.
- Delivery is batched and compressed: Lambda receives base64-encoded gzip data in the `awslogs.data` field, and Kinesis records contain the gzip bytes. Your consumer must decode before it parses.
- The rule is per log group, so with many services you manage many filters. Plan destinations carefully — each log group supports only a small number of subscription filters, so "one filter per team wish" does not scale; one stream to a central place, split later, usually wins.

### Azure — diagnostic settings

In Azure, a **diagnostic setting** is a rule on one resource: "send these log categories (and optionally metrics) to these destinations."

Key facts:

- **Resource logs are not collected by default.** A database, Key Vault, or App Service produces resource logs only after you create a diagnostic setting. No setting = no logs, and nothing is backfilled later.
- You choose **categories**, not a text filter. Each resource type has its own category names (for example `AuditEvent` on Key Vault). Two **category groups** save effort: `allLogs` (every category) and `audit` (customer-interaction and settings logs). If you use a category group, you cannot also pick individual categories in the same setting.
- Destinations: a **Log Analytics workspace** (query with KQL, alerts, workbooks), a **storage account** (cheap archive/audit), **Event Hubs** (stream to a SIEM or third-party tool), or a **partner solution**. One setting can send to several destinations at once, and one resource can have up to five diagnostic settings.
- Destinations must exist before you create the setting. A storage account destination must be in the same region as a regional resource.
- Diagnostic settings route **platform/resource logs** — what the Azure service itself did. Your application's own custom logs usually arrive through Application Insights or the Azure Monitor Agent with data collection rules; that is a different door into the same workspace (Days 67–68).

---

## 3. A real example

Your checkout service runs in Google Cloud. The platform team wants:

- Errors searchable with SQL next to order data → sink to **BigQuery**, filter `severity>=ERROR`.
- Everything archived for one year for audits → sink to **Cloud Storage**, no filter.
- Everyday debugging stays in the default log bucket, but debug/info noise is excluded to control cost.

Three rules on the Log Router wall. The app changed nothing. The same shape in the other clouds:

| Need | GCP | AWS | Azure |
|---|---|---|---|
| Errors to a searchable place | Sink → BigQuery, `severity>=ERROR` | Subscription filter `{ $.level = "error" }` → Firehose → OpenSearch | Diagnostic setting, `allLogs` → Log Analytics workspace |
| Everything to cheap archive | Sink → Cloud Storage bucket | Subscription filter, empty pattern → Firehose → S3 | Same setting also → storage account |
| Security logs to central team | Aggregated sink on the org → central project / Pub/Sub | Cross-account destination → central account's Firehose | Diagnostic setting → Event Hubs → SIEM |

Notice the pattern: **hot/searchable for a few logs, cheap archive for all logs, central copy for security.** That three-way split is the design you will reuse in every cloud.

---

## 4. What problem does it solve?

1. **No agent to run.** The logs are already in the cloud's logging service. Routing is a config rule, not a DaemonSet you patch, buffer, and monitor (compare Day 33).
2. **One log, many homes.** Search copy, archive copy, security copy — each with its own retention and cost, from one rule set.
3. **Centralization across teams and accounts.** Aggregated sinks (GCP), cross-account destinations (AWS), and Event Hubs/workspace centralization (Azure) give security and platform teams one place to look, including for projects created tomorrow.
4. **Cost control at the router.** Filter or exclude before logs land in the expensive destination. Errors to the search index, everything to cheap object storage, noise nowhere (Day 35 goes deeper).
5. **Compliance and audit.** Audit logs routed to immutable archive or a central account the app team cannot edit — evidence that survives the team that produced it.

---

## 5. When to use it — and when NOT to

**Use native log sinks when:** your logs already land in Cloud Logging / CloudWatch / Azure Monitor; you need archive, analytics, centralization, or SIEM streaming; you want routing owned by platform config (Terraform) instead of agent config on every node.

**Honest trade-offs — think twice when:**

- **You need heavy transforms.** Sinks filter and route; they do not parse, enrich, redact, or reshape like Fluent Bit filters or a Lambda/consumer can. Redaction of secrets or PII usually needs a pipeline step (Day 37) — a sink alone will happily archive the secret to three destinations.
- **You are multi-cloud and want one behavior.** Three clouds = three filter languages, three permission models, three limit sets. A vendor-neutral pipeline (Fluent Bit, OpenTelemetry Collector) gives one config everywhere, at the price of running it.
- **Duplicates cost real money.** Every matching sink gets a copy, and every copy is billed at its destination (ingestion, storage, queries). "Send everything everywhere, just in case" is how log bills double.
- **Permissions fail quietly.** A GCP sink without the writer-identity grant, an AWS role missing a permission, an Azure destination in the wrong region — the rule exists, looks correct, and delivers nothing. You must monitor delivery, not just create rules.
- **Routing is not backfill.** Sinks and subscription filters move *new* logs. Moving last month's logs is a separate export job. Turning on a sink today does not rescue history.
- **Azure category thinking is different.** There is no "only errors" text filter in a diagnostic setting. You route whole categories, then filter at query time in Log Analytics — which means you pay to ingest what you routed.

---

## 6. Hands-on: the same rule in three clouds

Goal in each cloud: **route error logs to a searchable/analytics destination**, then verify the rule exists. Replace every placeholder (`my-project`, ARNs, resource IDs) with your own. Destinations must exist first, and routing can create cloud charges — use a test project/account.

### Step 1 — GCP: sink errors to BigQuery, then grant the writer identity

```bash
# The BigQuery dataset must already exist. Create the sink:
gcloud logging sinks create checkout-errors-to-bq \
  bigquery.googleapis.com/projects/my-project/datasets/app_logs \
  --log-filter='severity>=ERROR' \
  --project=my-project

# Read back the sink — note the writerIdentity field:
gcloud logging sinks describe checkout-errors-to-bq --project=my-project
```

The sink now exists but delivers nothing: its writer identity has no permission on the dataset. Grant it (this is the step everyone forgets):

```bash
WRITER=$(gcloud logging sinks describe checkout-errors-to-bq \
  --project=my-project --format='value(writerIdentity)')

gcloud projects add-iam-policy-binding my-project \
  --member="$WRITER" \
  --role=roles/bigquery.dataEditor
```

The role depends on the destination: BigQuery → `roles/bigquery.dataEditor`, Cloud Storage → `roles/storage.objectCreator`, Pub/Sub → `roles/pubsub.publisher`, log bucket in another project → `roles/logging.bucketWriter`. Grant on the narrowest resource your setup allows.

Verify and inspect all routing rules in the project:

```bash
gcloud logging sinks list --project=my-project
```

What to look for: your new sink with its filter and destination, plus the built-in `_Default` and `_Required` sinks. Generate an error log from your app, wait a short time, and check the BigQuery dataset for a new table/rows. No rows? Check the writer-identity grant first, then the filter.

An archive sink is the same command with a storage destination and no filter (empty filter = all logs):

```bash
gcloud logging sinks create all-logs-to-archive \
  storage.googleapis.com/my-log-archive-bucket \
  --project=my-project
# Then grant its writer identity roles/storage.objectCreator on the bucket.
```

### Step 2 — AWS: subscription filter from a log group to Firehose

Prerequisites: a Firehose delivery stream (for example, delivering to S3) and an IAM role that CloudWatch Logs can assume to write to it. Then attach the routing rule to the log group:

```bash
aws logs put-subscription-filter \
  --log-group-name "/ecs/checkout" \
  --filter-name "errors-to-firehose" \
  --filter-pattern '{ $.level = "error" }' \
  --destination-arn "arn:aws:firehose:us-east-1:123456789012:deliverystream/checkout-errors" \
  --role-arn "arn:aws:iam::123456789012:role/CWLtoFirehose"
```

Read it left to right: this log group, only events whose JSON `level` is `error`, to this Firehose stream, using this role. An empty `--filter-pattern ""` sends everything — that is the archive version of the rule.

Verify what is attached to the log group:

```bash
aws logs describe-subscription-filters --log-group-name "/ecs/checkout"
```

What to look for: your filter name, pattern, and destination ARN. Then produce an error log and check the Firehose destination (the S3 bucket or OpenSearch index). Remember the payload shape: batches arrive gzip-compressed (Lambda sees base64 gzip in `awslogs.data`), so a consumer that expects plain JSON lines will fail until it decodes.

### Step 3 — Azure: diagnostic setting to a Log Analytics workspace

First ask the resource which log categories it offers — category names differ per resource type:

```bash
az monitor diagnostic-settings categories list \
  --resource "$RESOURCE_ID" \
  --output table
```

Then create the setting. `allLogs` routes every category the resource supports; add `--storage-account` to also archive, in the same setting:

```bash
az monitor diagnostic-settings create \
  --name "to-central-workspace" \
  --resource "$RESOURCE_ID" \
  --workspace "$WORKSPACE_ID" \
  --export-to-resource-specific true \
  --logs '[{"categoryGroup":"allLogs","enabled":true}]'
```

Verify the setting on the resource:

```bash
az monitor diagnostic-settings list --resource "$RESOURCE_ID"
```

What to look for: your setting name, the `allLogs` group enabled, and the workspace destination. Resource logs start flowing from creation — give it some minutes, then query the workspace. If `allLogs` is not supported for that resource, pick individual categories from the categories list instead, for example `'[{"category":"AuditEvent","enabled":true}]'` — and do not mix a category group with individual categories in one setting.

### The comparison to remember

| Step | GCP | AWS | Azure |
|---|---|---|---|
| Create rule | `gcloud logging sinks create` | `aws logs put-subscription-filter` | `az monitor diagnostic-settings create` |
| Filter | `--log-filter='severity>=ERROR'` | `--filter-pattern '{ $.level = "error" }'` | `--logs '[{"categoryGroup":"allLogs","enabled":true}]'` |
| Permission | Grant writer identity a role | Pass `--role-arn` (or Lambda invoke permission) | Destination exists; same region for storage |
| Verify | `gcloud logging sinks list/describe` | `aws logs describe-subscription-filters` | `az monitor diagnostic-settings list` |

---

## 7. Key terms from today

- **Log sink** — a routing rule: filter + destination + writing identity. GCP's name; the idea exists in all three clouds.
- **Log Router** — Google Cloud's routing layer that checks every log entry against every sink.
- **Writer identity** — the service account a GCP sink writes as; needs an explicit grant on the destination, or exports fail.
- **Aggregated sink** — a GCP sink on a folder/organization covering child projects; can be **intercepting** (stops logs reaching project sinks).
- **Exclusion** — a filter on a sink (often `_Default`) that keeps matching logs *out* of that destination; a cost-control tool.
- **Subscription filter** — AWS's routing rule on one CloudWatch log group, streaming matching events to Firehose/Kinesis/Lambda.
- **Filter pattern** — AWS's match language: plain text, or JSON field tests like `{ $.level = "error" }`.
- **Diagnostic setting** — Azure's routing rule on one resource: categories → Log Analytics / storage / Event Hubs / partner.
- **Category / category group** — Azure's unit of selection; groups are `allLogs` and `audit`.
- **Destination** — where routed logs land: dataset, bucket, stream, workspace. Must exist before the rule.

---

## 8. Common mistakes

1. **Creating the GCP sink and skipping the writer-identity grant.** The sink looks perfect and delivers zero rows. Always `describe` the sink and grant the role for its destination type.
2. **Expecting AWS to stream straight to S3/OpenSearch.** Subscription filters deliver to Firehose, Kinesis, Lambda, a cross-account destination, or an OTLP endpoint. Firehose is the bridge to S3/OpenSearch — budget and monitor it too.
3. **Forgetting Azure resource logs are off until you route them.** No diagnostic setting = no resource logs collected, and enabling one later does not backfill the past.
4. **Routing everything everywhere.** Each matching rule makes a billed copy. Errors to search, all to archive, audit to central — with filters — beats "all logs to all destinations."
5. **Assuming the rule working means logs arrive.** Wrong filter field (`level` vs `severity`), wrong category, wrong region storage, missing role permission — all fail quietly. Generate a test error and watch it land in the destination.
6. **Treating sinks as a transform pipeline.** No parsing, enrichment, or redaction happens in the router. If secrets must never reach the archive, filter/redact before ingestion or in a real pipeline (Days 33, 37).

---

## 9. Recap — the 5 things to remember

1. **A log sink is filter + destination + identity.** GCP calls it a log sink, AWS a subscription filter, Azure a diagnostic setting — same sorting-rule idea, different names and units.
2. **GCP routes from the Log Router** to log buckets, BigQuery, Cloud Storage, Pub/Sub, or another project; aggregated sinks cover folders/organizations, and the **writer identity must be granted** permission or nothing is exported.
3. **AWS routes per log group** with a filter pattern to Firehose, Kinesis, Lambda, a cross-account destination, or an OTLP endpoint — Firehose is the bridge to S3/OpenSearch, and payloads arrive batched and gzip-compressed.
4. **Azure routes per resource by category**: resource logs are not collected until a diagnostic setting sends `allLogs`/`audit`/chosen categories to a Log Analytics workspace, storage account, Event Hubs, or partner solution.
5. **Design the split, then verify delivery**: errors to the searchable place, everything to cheap archive, audit to central — and always send a test error and watch it arrive, because routing failures are quiet.

**Tomorrow — Day 35:** Log sampling, filtering, and cost control — how to keep the signal and cut the bill.

---

*Sources checked for this lesson: Google Cloud documentation — "Route logs to supported destinations" (sink destinations: log bucket, BigQuery dataset, Cloud Storage bucket, Pub/Sub topic, project; destination must exist; writer identity and per-destination roles `roles/logging.bucketWriter`, `roles/storage.objectCreator`, `roles/bigquery.dataEditor`, `roles/pubsub.publisher`; `gcloud logging sinks describe` to read `writerIdentity`), `gcloud logging sinks create` reference (filter matches routed entries, empty filter matches all, destination path formats), and aggregated sinks (folder/organization, include-children, intercepting). AWS documentation — `PutSubscriptionFilter` API and CLI reference (destinations: Kinesis Data Streams, Firehose, Lambda, cross-account logical destination, OTLP endpoint; `--role-arn` grants delivery permission) and CloudWatch Logs subscription filter guide (gzip-compressed delivery, Lambda `awslogs.data` base64). Microsoft Learn — "Diagnostic settings in Azure Monitor" (resource logs not collected by default, destinations and same-region storage requirement, up to five settings per resource, category groups `allLogs`/`audit` not mixed with individual categories) and Azure CLI references for `az monitor diagnostic-settings create` and `categories list`.*
