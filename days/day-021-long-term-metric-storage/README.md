# Day 21 — Long-Term Metric Storage: Thanos, Cortex, and Mimir

**In one line:** One Prometheus keeps recent data well, but it is not built to keep years of data for many clusters — **Thanos, Cortex, and Grafana Mimir** move old metric blocks to cheap object storage (S3, GCS, Azure Blob) and still let you query them with normal PromQL.

---

## 1. Explain it like I'm five

Imagine you write one page in a notebook every day. Your desk can hold only the last 15 pages. On day 16, you must throw the first page away to make room.

That is one Prometheus server. By default, it keeps about **15 days** of data on its own disk. Then it deletes the oldest data.

Now imagine three ways to keep every page:

- **Thanos** is a helper who sits next to your desk. Every 2 hours, he takes the finished pages and puts them in a big, cheap warehouse. When you ask, "Show me last March," he brings the right pages back. Your desk stays small. The warehouse holds years.
- **Cortex** is a big library. Many desks send their pages to the library by post. The library sorts them, keeps copies, and answers questions for everyone.
- **Mimir** is the newer library, built by Grafana Labs from the Cortex idea. It does the same job, with more work on speed, scale, and easy operation.

The warehouse in real life is **object storage**: Amazon S3, Google Cloud Storage (GCS), or Azure Blob Storage. It is cheap, and it does not die when one server dies. That one idea — *old blocks go to object storage* — is the heart of all three systems.

---

## 2. The real definition

### Why one Prometheus is not enough

Prometheus (Day 13) stores samples on its local disk in **blocks**. New samples first go into memory and a write-ahead log (WAL). About every **2 hours**, Prometheus writes a finished block to disk. A block holds the compressed samples plus an index of metric names and labels.

Local storage has three limits:

1. **Time.** Default retention is 15 days (`--storage.tsdb.retention.time`). You can set it longer, but then you need a bigger and bigger disk.
2. **One machine.** Local storage is not copied to other machines. If the disk or the node dies, the history on it dies too.
3. **One view.** Each Prometheus sees only its own targets. With 20 clusters, you have 20 separate histories and no single place to ask, "How did all clusters behave last quarter?"

Long-term storage systems fix these three limits. They keep blocks for months or years, in object storage, and give you **one PromQL endpoint** for all of it.

### The shared idea: blocks in object storage

All three systems store the same kind of data: Prometheus TSDB blocks in object storage. Two extra jobs come with that:

- A **store gateway** reads old blocks from object storage when a query needs them.
- A **compactor** merges many small 2-hour blocks into bigger blocks, removes duplicate copies, and deletes data past your retention rule. Without compaction, a year of data is thousands of tiny blocks, and queries get slow.

The difference between the three systems is mainly **how data gets in** and **how much of Prometheus they replace**.

### Thanos — keep your Prometheus, add a sidecar

Thanos does not replace Prometheus. Prometheus still scrapes, stores recent data, and fires alerts. Thanos adds pieces around it:

| Piece | Job in simple words |
|---|---|
| **Sidecar** | Runs next to each Prometheus. Uploads finished 2-hour blocks to object storage. Also answers queries for recent data. |
| **Store Gateway** | Answers queries for old data, reading blocks from object storage. |
| **Querier (Query)** | The one door for PromQL. It asks sidecars and store gateways, merges the answers, and removes duplicates from HA Prometheus pairs. |
| **Compactor** | Merges small blocks, makes **downsampled** copies (for example 5-minute and 1-hour averages) so old-data queries are fast, and applies retention. |
| **Ruler / Receiver** | Optional. Ruler runs recording and alerting rules over the global data. Receiver accepts remote-write data from Prometheus servers that have no sidecar. |

Two labels make Thanos work: each Prometheus needs **external labels** that say where it lives, for example `cluster="prod-eu"` and `replica="a"`. The querier uses them to know which data is a duplicate copy and which data is from a different cluster.

### Cortex — Prometheus as a multi-tenant service

Cortex takes the other road. Prometheus does not keep the long-term data at all. It **pushes** samples with **remote write** to Cortex, and Cortex is the database:

| Piece | Job in simple words |
|---|---|
| **Distributor** | The front door for writes. Checks each sample, applies per-tenant limits, and sends each series to the right ingesters. |
| **Ingester** | Holds recent samples in memory and WAL, writes 2-hour blocks, uploads them to object storage. By default each series is copied to 3 ingesters. |
| **Querier + Query Frontend** | Run PromQL. The frontend splits long queries and caches results. |
| **Store Gateway + Compactor** | Same jobs as in Thanos: read old blocks, merge and clean them. |

Cortex is **multi-tenant**: many teams share one system, and each team's data is kept apart with a tenant ID. This is the model behind hosted Prometheus services.

### Grafana Mimir — the Cortex idea, grown up

Mimir is Grafana Labs' system, started as a fork of Cortex in 2022. The shape is the same — distributor, ingester, querier, query frontend, store gateway, compactor — with years of extra work on scale, query speed, and operations. It can run as many small services, in read/write/backend groups, or as **one single process** (monolithic mode) for small setups and learning. Like Cortex, Prometheus sends data in with remote write, and each tenant is identified by the `X-Scope-OrgID` header when multi-tenancy is on.

### Side by side

| Question | Thanos | Cortex | Mimir |
|---|---|---|---|
| How does data get in? | Sidecar uploads blocks (or Receiver takes remote write) | Remote write to distributor | Remote write to distributor |
| Does Prometheus keep local data? | Yes — recent data, alerts stay local | Only a short local window for its own use | Only a short local window |
| Multi-tenant? | Not the main goal | Yes, core design | Yes, core design |
| Downsampling old data? | Yes, built in | No | No |
| Best fit | You already run Prometheus in many places and want one global view + long retention | You want a shared, multi-team metrics service | Same as Cortex, with Grafana's active development behind it |

---

## 3. A real example

Your company runs Kubernetes in three regions. Each region has two Prometheus servers (an HA pair) with 15 days of local data.

In April, finance asks: "Show checkout request rate and error rate for the last 12 months. We want to see if the new release in November made things better or worse."

With only local Prometheus, you cannot answer. November data was deleted in December. Each region also has its own separate data.

With Thanos:

1. Each Prometheus has a sidecar. For 12 months, sidecars have uploaded 2-hour blocks to one S3 bucket.
2. The compactor has merged old blocks and made 5-minute and 1-hour downsampled copies.
3. You open Grafana, point it at the Thanos Querier, and run one PromQL query over 12 months and all three regions.
4. The querier asks the store gateway for old blocks, uses the downsampled copies for speed, removes the HA duplicates, and returns one graph.

The same story works with Mimir: each Prometheus remote-writes to Mimir, and Grafana queries Mimir. The user sees the same graph. The difference is who operates what — sidecars next to every Prometheus, or one central write service.

---

## 4. What problem does it solve?

1. **History longer than local disk.** Months or years of metrics, kept in cheap object storage instead of expensive server disks.
2. **One global view.** Many clusters, regions, and teams — one PromQL endpoint, one Grafana data source.
3. **Data survives machine death.** Blocks in object storage do not die with one Prometheus disk.
4. **HA without double counting.** Run two Prometheus servers for safety; the query layer removes duplicate samples so graphs stay correct.
5. **Shared service for many teams.** With Cortex or Mimir, one platform team runs the metrics store, and every product team just remote-writes to it with its own tenant and limits.

---

## 5. When to use it — and when NOT to

**Use Thanos when:**
- You already run Prometheus in several clusters or regions and want to keep that setup.
- You want long retention plus one global query view, with alerts still firing locally in each Prometheus.
- You want downsampling, so year-long queries stay fast and cheap.

**Use Cortex or Mimir when:**
- You want one central, multi-tenant metrics service for many teams, with per-tenant limits and retention.
- Your Prometheus servers are short-lived or many small agents push data in.
- You use Grafana heavily and want the system Grafana Labs develops and supports (Mimir).

**Do NOT add any of them when:**
- One Prometheus with 15–30 days of data answers your questions. A bigger disk is simpler than a distributed system. **Do not buy a warehouse for 15 pages.**
- Nobody will operate it. These systems have many moving parts — compactors, store gateways, rings, caches. An unoperated Thanos or Mimir will fail in quiet, expensive ways.
- Your real problem is cardinality (Day 10). Long-term storage keeps bad data for longer. Fix the labels first; then store the good data for years.
- You only need a few long-term numbers, like daily error rate for a year. A recording rule (Day 15) plus a small export may be enough.

Honest trade-off: object storage is cheap, but **queries over old data cost time and compute**. A careless PromQL query over 12 months of raw data can be very slow. Downsampling (Thanos), query splitting and caching (Mimir/Cortex), and good recording rules are how you keep that cost sane.

---

## 6. Hands-on: run Mimir in one process and remote-write to it (30 minutes)

You will run Mimir in **monolithic mode** — all components in one process, data on local disk — and send it metrics from Prometheus with remote write. This is a learning setup, not production. Production uses object storage and many replicas.

### Step 1 — Write the Mimir demo config

Save this as `demo.yaml`. It is the shape from Grafana's own get-started guide: multi-tenancy off, blocks on the local filesystem, replication factor 1.

```yaml
# demo.yaml — learning only, do not use in production
multitenancy_enabled: false
blocks_storage:
  backend: filesystem
  bucket_store:
    sync_dir: /tmp/mimir/tsdb-sync
  filesystem:
    dir: /tmp/mimir/data/tsdb
  tsdb:
    dir: /tmp/mimir/tsdb
compactor:
  data_dir: /tmp/mimir/compactor
  sharding_ring:
    kvstore:
      store: memberlist
distributor:
  ring:
    instance_addr: 127.0.0.1
    kvstore:
      store: memberlist
ingester:
  ring:
    instance_addr: 127.0.0.1
    kvstore:
      store: memberlist
    replication_factor: 1
ruler_storage:
  backend: filesystem
  filesystem:
    dir: /tmp/mimir/rules
server:
  http_listen_port: 9009
  log_level: error
store_gateway:
  sharding_ring:
    replication_factor: 1
```

Read the important lines:

- `multitenancy_enabled: false` — no tenant header needed for this demo. In production you keep it on and send `X-Scope-OrgID`.
- `blocks_storage.backend: filesystem` — blocks go to a local folder. In production this is `s3`, `gcs`, or `azure`.
- `replication_factor: 1` — one copy of each series. Production default is 3 ingesters per series.

### Step 2 — Start Mimir with Docker

```bash
docker pull grafana/mimir:latest
docker network create grafanet
docker run --rm --name mimir \
  --network grafanet \
  --publish 9009:9009 \
  --volume "$(pwd)"/demo.yaml:/etc/mimir/demo.yaml \
  grafana/mimir:latest \
  --config.file=/etc/mimir/demo.yaml
```

Mimir now listens on port **9009**. Leave this terminal running.

### Step 3 — Point Prometheus at Mimir

Add a `remote_write` block to your `prometheus.yml` (the Prometheus from Day 13) and restart Prometheus:

```yaml
remote_write:
  - url: http://localhost:9009/api/v1/push
```

That one block is the whole integration. Prometheus keeps scraping as before, keeps its local data, and also pushes every sample to Mimir. In production with multi-tenancy on, you add the tenant header:

```yaml
remote_write:
  - url: http://mimir.example.com/api/v1/push
    headers:
      X-Scope-OrgID: team-checkout
```

### Step 4 — Query Mimir with PromQL

Wait about a minute, then ask Mimir — not Prometheus — for data:

```bash
curl -s 'http://localhost:9009/prometheus/api/v1/query?query=up'
```

Expected output (shortened): a JSON result with `"status":"success"` and one series per scrape target, each with a recent timestamp and value `"1"`. That proves the full path works: Prometheus scraped, remote-wrote, the distributor accepted, the ingester stored, and the querier answered.

In Grafana, you add Mimir as a **Prometheus data source** with URL `http://localhost:9009/prometheus`. Your dashboards and PromQL do not change.

### Step 5 — See the Thanos shape (config sketch)

If you choose Thanos instead, the moving part is the sidecar. Prometheus needs unique external labels and local compaction turned off, so the sidecar uploads clean 2-hour blocks:

```yaml
# prometheus.yml
global:
  external_labels:
    cluster: prod-eu
    replica: a
```

```bash
# Prometheus flags for Thanos sidecar upload
prometheus \
  --storage.tsdb.min-block-duration=2h \
  --storage.tsdb.max-block-duration=2h \
  --web.enable-lifecycle \
  --web.enable-admin-api

# The sidecar next to it
thanos sidecar \
  --tsdb.path=/var/prometheus \
  --prometheus.url=http://localhost:9090 \
  --objstore.config-file=bucket_config.yaml
```

Equal min/max block duration (2h) is not optional decoration — it stops Prometheus from compacting blocks locally, which would corrupt the blocks the Thanos compactor later merges. The bucket config file holds your S3/GCS/Azure settings and credentials; keep it out of git.

### What to look for

- **Mimir query returns no series:** check Prometheus logs for remote-write errors, and confirm the URL ends with `/api/v1/push`. Give it a minute after restart.
- **`X-Scope-OrgID` errors:** multi-tenancy is on somewhere. Either send the header in `remote_write` and in queries, or set `multitenancy_enabled: false` for the demo only.
- **Data stops after a few hours in the demo:** the demo stores blocks under `/tmp` inside the container. `--rm` deletes them when the container stops. That is expected here; production uses object storage.
- **Thanos sidecar uploads nothing:** blocks upload only after a 2-hour block finishes. Also check external labels exist and min/max block duration are both `2h`.

---

## 7. Key terms from today

- **Long-term storage** — keeping metric history for months or years, outside one Prometheus disk, usually in object storage.
- **Object storage** — cheap, durable file storage over HTTP: Amazon S3, Google Cloud Storage, Azure Blob Storage. The warehouse for old blocks.
- **Block** — a finished chunk of Prometheus data, normally 2 hours, with compressed samples and an index. The unit that gets uploaded, compacted, and queried.
- **Remote write** — Prometheus pushing samples to another system over HTTP (`POST /api/v1/push` on Cortex/Mimir). How data enters Cortex and Mimir.
- **Sidecar** — a helper process next to Prometheus. In Thanos it uploads blocks and serves recent data to the querier.
- **Store gateway** — the component that answers queries for old blocks in object storage.
- **Compactor** — merges small blocks into big ones, removes duplicates, applies retention, and in Thanos creates downsampled copies.
- **Downsampling** — making lower-resolution copies of old data (for example 5-minute averages) so long-range queries are fast.
- **Distributor / Ingester** — Cortex/Mimir write path: the distributor checks and routes samples; ingesters hold recent data and write blocks.
- **Multi-tenant** — many teams share one system, each with its own tenant ID, limits, and data separation (`X-Scope-OrgID` header).
- **External labels** — labels a Prometheus adds to all its data, like `cluster` and `replica`. Thanos uses them to tell clusters apart and remove HA duplicates.
- **Retention** — how long data is kept before deletion. Local Prometheus default: 15 days. In object storage: your choice, often 1 year or more.

---

## 8. Common mistakes

1. **Buying the warehouse too early.** One cluster, 15 days of questions, one Prometheus — you need a disk, not a distributed system. Add Thanos/Mimir when retention, many clusters, or many teams force the issue.
2. **Forgetting external labels in Thanos.** Without unique `cluster`/`replica` labels, the querier cannot remove HA duplicates or tell regions apart. Graphs double-count and nobody trusts them.
3. **Leaving local compaction on with Thanos sidecar upload.** If min and max block duration are not both `2h`, Prometheus compacts blocks locally and the uploaded data can be corrupted for the Thanos compactor.
4. **Storing high-cardinality junk for a year.** Long-term storage does not fix cardinality (Day 10); it makes the bill last longer. Clean labels and drop useless series before you extend retention.
5. **Querying a year of raw data with no plan.** Long-range queries over raw samples are slow and heavy. Use downsampling, recording rules for the numbers you graph often, and sensible Grafana time ranges.

---

## 9. Recap — the 5 things to remember

1. **One Prometheus is a sliding window:** about 15 days by default, on one disk, for its own targets only. Long-term storage fixes time, durability, and the global view.
2. **The shared idea is blocks in object storage:** finished 2-hour Prometheus blocks go to S3/GCS/Azure; a store gateway reads them back; a compactor merges, deduplicates, and enforces retention.
3. **Thanos adds to Prometheus:** a sidecar uploads blocks, a querier gives one global PromQL door and removes HA duplicates, and downsampling makes old queries fast. External labels are required.
4. **Cortex and Mimir replace the store:** Prometheus remote-writes to a distributor, ingesters write blocks, and many tenants share one service. Mimir is Grafana Labs' actively developed system from the Cortex design.
5. **Choose by your real problem:** many existing Prometheus servers → Thanos; one shared multi-team service → Mimir (or Cortex); one small setup → neither, just a bigger disk.

**Tomorrow — Day 22:** Prometheus federation — how one Prometheus can scrape selected series from other Prometheus servers, when that simple hierarchy is enough, and when it is not.
