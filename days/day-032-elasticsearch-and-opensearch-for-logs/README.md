# Day 32 — Elasticsearch and OpenSearch for Logs

**In one line:** Elasticsearch and OpenSearch store each log line as a searchable document and build a full-text index over its words and fields, so you can search any field or word across all services fast — you pay for that power with more disk, more memory, and more careful schema design than Loki.

---

## 1. Explain it like I'm five

Think about two libraries.

**Loki (Days 29–31)** is a warehouse of labelled boxes. The label says `service=checkout, env=prod`. To find a letter, you first pick the right boxes, then read the letters inside one by one. Storing boxes is cheap. Finding one special word in *every* box takes work.

**Elasticsearch / OpenSearch** is a library with a giant card catalog. When a letter arrives, the librarian reads it and makes a card for every important word and field:

- the word `payment_failed` → letters 3 and 4
- `level = error` → letters 3 and 4
- `status = 502` → letter 3

This catalog is called an **inverted index** — it maps each word back to the documents that contain it. Now the question "show me every letter, from any service, that mentions `payment_failed`" is answered by looking up one card. Very fast.

The catch: making and storing all those cards costs time, disk, and memory. The catalog can be as big as the letters themselves, sometimes bigger. That is the whole trade-off of today: **pay at write time, search anything fast at read time.**

---

## 2. The real definition

**Elasticsearch** (by Elastic) and **OpenSearch** (the open-source fork) are distributed search and analytics engines built on Apache Lucene. For logs, the model is:

- Each log line is a **document** — a JSON object with fields like `@timestamp`, `service`, `level`, `message`, `status`, `duration_ms`.
- Documents live in an **index** (for example `logs-checkout-2026.12.20`, or a data stream that manages many backing indices for you).
- An index is split into **shards** spread across nodes; each shard is a Lucene index with its own inverted index. **Replicas** copy shards for safety and read speed.
- A **mapping** is the schema: it declares each field's type. The type decides how the field is indexed and how you can query it.
- You query with a JSON **Query DSL** (or Kibana / OpenSearch Dashboards, which build that JSON for you), and you summarize with **aggregations** — counts, averages, percentiles, histograms.

### Elasticsearch vs OpenSearch — why two names?

They were one project. In 2021 Elastic changed Elasticsearch's license, and AWS forked the last Apache-2.0 version (7.10.2) to create **OpenSearch**, which remains Apache 2.0 and is now governed by the OpenSearch Software Foundation. Since then the two have grown apart: same roots, similar APIs, different features, agents, and lifecycle policy syntax. Practical rule:

- **Elasticsearch** — if you want the Elastic Stack: Elastic Agent, built-in integrations, Kibana, and Elastic's support and cloud.
- **OpenSearch** — if you want a fully open-source stack, OpenSearch Dashboards, or Amazon OpenSearch Service on AWS.

Check the current license and feature list of each before you commit; they change over time. The core ideas in this lesson — documents, mappings, inverted index, Query DSL, aggregations — work in both.

### The mapping decides everything: `text` vs `keyword`

This is the most important idea of the day. A string field can be indexed two ways:

| Type | What happens at write time | Good for | Example fields |
|---|---|---|---|
| `text` | The value is **analyzed**: split into words (tokens), lowercased. Each word goes into the inverted index. | Full-text search: "find lines containing `payment` and `failed`" | `message` |
| `keyword` | The value is stored **whole**, exactly as-is. | Exact match, filtering, grouping, sorting: `level = "error"` | `service`, `level`, `env`, `order_id`, `trace_id` |

Other common types: `date` for `@timestamp`, `long` / `integer` for `status`, `double` for `duration_ms`, `boolean`, `ip`.

You can index one field both ways with a **multi-field** — `message` as `text` for search, plus `message.keyword` for exact work. But every extra indexing costs disk, so do it on purpose, not by default.

Two mapping warnings:

- **Dynamic mapping** (letting the engine guess types from the first document) is fine for a demo and dangerous in production. One bad first document — `status: "200"` as a string — locks the wrong type into the index. New fields from one noisy service can also explode the mapping ("mapping explosion"), which slows the whole cluster.
- **Changing a mapping is hard.** You can add new fields, but you generally cannot change an existing field's type. The fix is a new index and a **reindex** — copying all documents over. Design the mapping before the data arrives.

### Lifecycle: indices roll over and expire

Log indices grow forever if you let them. Both engines automate the life of an index:

- **Elasticsearch:** **ILM** (Index Lifecycle Management) with **data streams**. A data stream is one name (`logs-checkout`) over many hidden backing indices. ILM rolls over to a new backing index when the current one reaches a size or age, moves old indices to cheaper tiers (hot → warm → cold → frozen), and deletes them after your retention, for example 30 days.
- **OpenSearch:** **ISM** (Index State Management). A policy is a small state machine: states (hot, warm, delete), actions (rollover, force merge, snapshot, delete), and transitions triggered by index age, size, or document count. An `ism_template` attaches the policy automatically to new indices matching a name pattern.

Same job, different JSON. In both, the rule is: **retention is a policy you set on day one, not a cleanup you do when the disk is full.**

### Query DSL in one picture

```json
{
  "query": {
    "bool": {
      "filter": [
        { "term":  { "service": "checkout" } },
        { "term":  { "level": "error" } },
        { "range": { "@timestamp": { "gte": "now-1h" } } }
      ],
      "must": [
        { "match": { "message": "payment failed" } }
      ]
    }
  },
  "aggs": {
    "by_status": { "terms": { "field": "status" } }
  }
}
```

Read it as: **filter** = exact conditions, no scoring, cacheable — use it for `keyword`, numbers, and time. **must + match** = full-text search over analyzed `text`, with relevance scoring. **aggs** = summarize the matching documents instead of (or besides) returning them.

---

## 3. A real example

A customer says: "My payment failed around 2 PM. Order `ord_9182`." Nobody knows which service logged it — checkout, payments, or the fraud checker.

In Loki, you would need to pick streams first and grep each service. In OpenSearch, one query searches everything:

```json
GET logs-*/_search
{
  "query": {
    "bool": {
      "filter": [
        { "term":  { "order_id": "ord_9182" } },
        { "range": { "@timestamp": { "gte": "now-1d" } } }
      ]
    }
  },
  "sort": [ { "@timestamp": "asc" } ]
}
```

Because `order_id` is a `keyword` field in every service's index, the answer comes back in milliseconds: five lines from three services, in time order, showing the full story of that order. Then the follow-up questions are aggregations: errors by `status` in the last hour, average `duration_ms` by `service`, a date histogram of error count per minute. This "search anything, group by anything" freedom is exactly what the inverted index buys you.

---

## 4. What problem does it solve?

1. **Search without knowing where to look.** Any word, any field, any service, any user or order ID — one query. This is the question Loki's label index cannot answer cheaply (Day 31).
2. **Rich analytics on log fields.** Aggregations over any mapped field: top error codes, p95 duration by endpoint, error rate per minute. No parser at query time — fields were indexed at write time.
3. **Relevance-ranked full-text search.** `match` queries score how well a line matches, which matters when searching human-written messages, support tickets, or security events.
4. **A mature ecosystem.** Kibana / OpenSearch Dashboards for exploration, alerting, anomaly detection, and managed cloud versions (Elastic Cloud, Amazon OpenSearch Service) if you do not want to run nodes yourself.

---

## 5. When to use it — and when NOT to

**Use Elasticsearch/OpenSearch when:** you need full-text search across services; you often search by high-cardinality IDs (order, user, trace) inside logs; you need flexible aggregations for security, audit, or business analytics; your team already runs the Elastic/OpenSearch stack.

**Honest trade-offs — think twice when:**

- **Cost at high volume.** Indexing every field of every line commonly needs several times the raw log size in disk once replicas are counted, plus RAM-hungry nodes. Loki stores compressed chunks with a tiny label index and is usually far cheaper for plain "find lines from service X" work. Many teams run both: Loki for high-volume app logs, OpenSearch for security/audit/search-heavy data.
- **Schema discipline is on you.** Mappings, index templates, shard counts, and lifecycle policies must be designed up front. Dynamic mapping plus a chatty service equals mapping explosion and a slow cluster.
- **Too many small shards.** One index per service per day with default shard counts creates thousands of tiny shards; each shard has overhead. Rollover by size (for example ~30–50 GB primary shards) beats rollover by calendar alone.
- **It is a database you must operate.** Nodes, heap, disk watermarks, snapshot/restore, upgrades. If nobody owns it, use the managed service — or Loki.
- **Logs are not the only signal.** Full-text log search does not replace metrics and traces (Days 4, 39+). An order ID found in logs should hand off to the trace, not become your tracing system.

| Question | Loki (Day 29) | Elasticsearch / OpenSearch |
|---|---|---|
| What is indexed? | Labels only | Every mapped field + message words |
| "Errors from checkout, last hour" | Fast | Fast |
| "Any line with order `ord_9182`, any service" | Slow / wide scan | Fast |
| Storage cost | Low (compressed chunks) | Higher (inverted index + replicas) |
| Schema needed at write time | Labels only | Mapping per field |
| Query language | LogQL | Query DSL / KQL / PPL |

---

## 6. Hands-on: index and search logs in local OpenSearch

You will run one OpenSearch node in Docker (security disabled, local only — never do this in production), create an index with an explicit mapping, add checkout log documents, then search and aggregate. The same Query DSL works in Elasticsearch.

### Step 1 — Start OpenSearch

```bash
docker run -d --name opensearch-day32 -p 127.0.0.1:9200:9200 \
  -e "discovery.type=single-node" \
  -e "DISABLE_SECURITY_PLUGIN=true" \
  opensearchproject/opensearch:latest

curl -s http://localhost:9200    # wait ~30s; answers with version JSON when ready
```

### Step 2 — Create the index with a mapping

Note the choices: `message` is `text` (search the words), `service` / `level` / `order_id` are `keyword` (exact match and grouping), `status` and `duration_ms` are numbers (range and average), `@timestamp` is a `date`.

```bash
curl -s -X PUT http://localhost:9200/logs-checkout \
  -H 'Content-Type: application/json' -d '{
  "settings": { "number_of_shards": 1, "number_of_replicas": 0 },
  "mappings": {
    "properties": {
      "@timestamp":  { "type": "date" },
      "service":     { "type": "keyword" },
      "env":         { "type": "keyword" },
      "level":       { "type": "keyword" },
      "message":     { "type": "text" },
      "order_id":    { "type": "keyword" },
      "status":      { "type": "integer" },
      "duration_ms": { "type": "double" }
    }
  }
}'
```

`number_of_replicas: 0` is only because this is a single local node — production indices keep at least 1 replica.

### Step 3 — Add log documents (bulk API)

```bash
cat > /tmp/logs.ndjson <<'EOF'
{"index":{}}
{"@timestamp":"2026-12-20T14:01:00Z","service":"checkout","env":"prod","level":"info","message":"order placed successfully","order_id":"ord_1","status":200,"duration_ms":120}
{"index":{}}
{"@timestamp":"2026-12-20T14:02:00Z","service":"checkout","env":"prod","level":"error","message":"payment failed: gateway timeout","order_id":"ord_3","status":502,"duration_ms":2400}
{"index":{}}
{"@timestamp":"2026-12-20T14:03:00Z","service":"checkout","env":"prod","level":"error","message":"payment failed: card declined","order_id":"ord_4","status":500,"duration_ms":900}
{"index":{}}
{"@timestamp":"2026-12-20T14:04:00Z","service":"payments","env":"prod","level":"warn","message":"payment retry scheduled","order_id":"ord_3","status":429,"duration_ms":300}
EOF

curl -s -X POST "http://localhost:9200/logs-checkout/_bulk?refresh=wait_for" \
  -H 'Content-Type: application/x-ndjson' --data-binary @/tmp/logs.ndjson
```

`refresh=wait_for` makes the documents searchable before the call returns — handy for demos; in production, bulk indexing without it is faster.

### Step 4 — Search: exact filter + full-text match

```bash
# a) Exact: all error lines (term query on a keyword field)
curl -s -X GET http://localhost:9200/logs-checkout/_search \
  -H 'Content-Type: application/json' -d '{
  "query": { "term": { "level": "error" } }
}' | python3 -m json.tool
# -> 2 hits: ord_3 and ord_4

# b) Full-text: lines whose message contains payment AND failed
curl -s -X GET http://localhost:9200/logs-checkout/_search \
  -H 'Content-Type: application/json' -d '{
  "query": { "match": { "message": { "query": "payment failed", "operator": "and" } } }
}' | python3 -m json.tool
# -> the same 2 hits, now with relevance scores (_score)

# c) The order-ID hunt from Section 3 — across services, in time order
curl -s -X GET http://localhost:9200/logs-checkout/_search \
  -H 'Content-Type: application/json' -d '{
  "query": { "term": { "order_id": "ord_3" } },
  "sort": [ { "@timestamp": "asc" } ]
}' | python3 -m json.tool
# -> checkout error line, then the payments retry line
```

Try a `term` query on `message` with `"payment failed"` — it returns nothing, because `text` fields store analyzed words, not the whole string. That one experiment teaches `text` vs `keyword` better than any diagram.

### Step 5 — Aggregate: count by level, average duration

```bash
curl -s -X GET http://localhost:9200/logs-checkout/_search \
  -H 'Content-Type: application/json' -d '{
  "size": 0,
  "aggs": {
    "by_level":    { "terms": { "field": "level" } },
    "avg_duration": { "avg":  { "field": "duration_ms" } }
  }
}' | python3 -m json.tool
# -> by_level: error=2, info=1, warn=1 ; avg_duration = (120+2400+900+300)/4 = 930
```

`"size": 0` means "no documents, only the summary" — the aggregation is the answer.

### Step 6 — See the index, then set a retention policy

```bash
curl -s "http://localhost:9200/_cat/indices/logs-checkout?v"
# health, docs.count=4, store.size — the inverted index made visible
```

In production you would attach a lifecycle policy so old indices delete themselves. OpenSearch ISM version (delete after 30 days):

```bash
curl -s -X PUT http://localhost:9200/_plugins/_ism/policies/logs-delete-30d \
  -H 'Content-Type: application/json' -d '{
  "policy": {
    "description": "Delete log indices after 30 days",
    "default_state": "hot",
    "states": [
      { "name": "hot", "actions": [],
        "transitions": [ { "state_name": "delete",
          "conditions": { "min_index_age": "30d" } } ] },
      { "name": "delete", "actions": [ { "delete": {} } ], "transitions": [] }
    ],
    "ism_template": { "index_patterns": ["logs-checkout-*"], "priority": 100 }
  }
}'
```

The Elasticsearch equivalent is an ILM policy (`PUT _ilm/policy/logs-30d`) with hot rollover and a delete phase, attached through an index template / data stream. Different JSON, same promise: retention happens automatically.

Clean up: `docker rm -f opensearch-day32`.

---

## 7. Key terms from today

- **Document** — one log line as a JSON object with typed fields.
- **Index / shard / replica** — documents live in an index, split into shards across nodes; replicas copy shards for safety and read speed.
- **Inverted index** — the catalog mapping each word/term to the documents containing it; the reason full-text search is fast.
- **Mapping** — the schema declaring each field's type; hard to change after data arrives (fix = new index + reindex).
- **`text` vs `keyword`** — `text` is analyzed into words for full-text search (`message`); `keyword` is stored whole for exact match, filtering, grouping (`level`, `order_id`). Multi-fields index one field both ways.
- **Analyzer** — the write-time (and search-time) process that turns text into tokens: split, lowercase, and more.
- **Query DSL** — the JSON query language: `term`/`range` in `filter` context for exact conditions, `match` in `must` for scored full-text search.
- **Aggregation** — summarizing matching documents: `terms` (group by), `avg`, percentiles, `date_histogram`.
- **Data stream + ILM (Elasticsearch)** — one name over rolling backing indices; lifecycle phases hot → warm → cold → frozen → delete.
- **ISM (OpenSearch)** — Index State Management: policy states, actions, and transitions by age/size/count, auto-attached via `ism_template`.

---

## 8. Common mistakes

1. **Letting dynamic mapping guess in production.** Wrong types get locked in, and stray fields cause mapping explosion. Ship an index template with explicit mappings before the first document.
2. **Mapping IDs and codes as `text`.** `order_id`, `level`, `status`-like fields must be `keyword` (or numbers) for exact search and aggregations. `term` on a `text` field silently matches analyzed words, not your value.
3. **Indexing everything "just in case."** Every mapped field costs disk and write CPU. Index what you search or group by; keep the rest in `_source` only, or drop it in the pipeline (Day 37).
4. **Thousands of tiny shards.** Daily indices per service with default shard counts waste heap and slow cluster state. Roll over by size with ILM/ISM; aim for primary shards in the tens of GB.
5. **No retention policy.** Indices grow until the disk watermark blocks writes — during an incident, of course. Set ILM/ISM delete (and snapshots if you need them) on day one.
6. **Using it as your only observability tool.** Expensive full-text logs do not replace cheap metrics and traces. Search logs to find the story; use metrics to alert and traces to follow the request.

---

## 9. Recap — the 5 things to remember

1. **Elasticsearch/OpenSearch index every field at write time** (inverted index), so any word or ID is searchable across all services in milliseconds — paid for with disk, memory, and schema care.
2. **OpenSearch is the Apache-2.0 fork** of Elasticsearch 7.10.2 (2021 license change); same roots and similar APIs, diverging features, agents, and lifecycle syntax (ILM vs ISM).
3. **The mapping is the design**: `text` for searched words (`message`), `keyword` for exact/filter/group fields (`level`, `order_id`), numbers and dates typed properly — wrong types mean reindexing.
4. **Query DSL splits exact from scored**: `term`/`range` under `filter`, `match` under `must`, and `aggs` (`terms`, `avg`, `date_histogram`) to summarize instead of listing.
5. **Lifecycle is not optional**: data streams + ILM, or ISM policies, roll indices over by size/age and delete them on schedule; versus Loki, choose this stack when search freedom beats storage cost.

**Tomorrow — Day 33:** Fluent Bit and Fluentd — the log pipeline tools that collect, parse, and route logs to backends like Loki and OpenSearch.

---

*Sources checked for this lesson: Elastic documentation — data streams (append-only backing indices, `@timestamp` requirement, ILM rollover), Index Lifecycle Management (phases hot/warm/cold/frozen/delete, rollover/shrink/force-merge/delete actions), and the `text` field type (analyzed tokens, not for sorting/aggregations, `keyword` for structured values, multi-fields). OpenSearch documentation — installation quickstart (single-node Docker with `DISABLE_SECURITY_PLUGIN=true`, local testing only) and Index State Management (policies as states/actions/transitions triggered by age, size, or document count; `ism_template` auto-attach; `PUT _plugins/_ism/policies/<id>`). Fork history: OpenSearch created from Elasticsearch/Kibana 7.10.2, the last Apache-2.0 versions, after Elastic's 2021 license change; OpenSearch remains Apache 2.0.*
