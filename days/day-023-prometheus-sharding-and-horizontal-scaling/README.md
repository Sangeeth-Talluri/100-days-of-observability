# Day 23 — Prometheus Sharding and Horizontal Scaling

**In one line:** **Sharding** splits the scrape work across many Prometheus servers, so each server holds only a part of the targets — this is how you scale Prometheus sideways when one bigger server is no longer enough.

---

## 1. Explain it like I'm five

Imagine one librarian must read and file every book that arrives at a big library. At first it is fine. Then 10,000 books arrive every day. The librarian falls behind. Books pile up. Nothing gets filed on time.

You have two choices:

- **Vertical scaling:** hire one stronger, faster librarian with a bigger desk. This works for a while. But there is a limit — no single person can file 100,000 books a day.
- **Horizontal scaling:** hire more librarians, and split the books between them. Librarian 1 takes books whose title starts with A–M. Librarian 2 takes N–Z. Each one has a smaller, easy pile.

Prometheus sharding is the second choice. One Prometheus server cannot scrape every target, store every series, and answer every query. So you run several Prometheus servers — the **shards** — and each shard scrapes only its share of the targets.

One rule makes it work: **every target belongs to exactly one shard.** No target is scraped twice (wasted work, double-counted data), and no target is missed (blind spots).

And one problem comes with it: now the data lives in many places. If someone asks "how is the whole library?", no single librarian can answer. You need a way to ask all shards together. We will come back to that — it is the hardest part of sharding.

---

## 2. The real definition

### Why one Prometheus runs out of road

A single Prometheus server does three jobs at once: it **scrapes** targets, **stores** samples in its local TSDB, and **answers queries and rules**. All three grow with the number of active series (Day 10, Day 11):

- More series → more memory for the head block and indexes.
- More samples per second → more CPU for scraping and ingestion.
- More data → slower queries and heavier recording rules.

Vertical scaling — a bigger machine — is the first answer, and it goes surprisingly far. A well-tuned Prometheus can handle millions of active series. But memory, CPU, and disk bandwidth on one machine have hard limits. When you hit them, or when one giant server becomes too risky to restart and too slow to recover, you scale horizontally: shard.

### The two kinds of sharding

**Functional sharding** splits by meaning. One Prometheus for the payments team, one for search, one per cluster, one per region. Each server's job list is simply different. This is easy to understand, failures stay inside one team or cluster, and it is what most companies do first — in fact, "one Prometheus per Kubernetes cluster" (Day 22's local servers) is already functional sharding.

Its weakness: the pieces are uneven. One team's Prometheus is tiny, another's is overloaded, and you cannot move work between them easily.

**Hashmod sharding** splits one big job mechanically. Every shard has the *same* configuration and discovers the *same* full list of targets (Day 18). Then a relabeling rule keeps only the targets that belong to that shard:

1. Take a stable label of the target, usually its address, `__address__`.
2. Hash it and take the remainder when divided by the number of shards. This is the `hashmod` relabel action with a `modulus` — for 4 shards, every target gets a number 0, 1, 2, or 3.
3. Each shard keeps only targets whose number equals its own shard index, and drops the rest.

Because the hash is deterministic, every shard computes the same assignment with no coordination, no leader, and no shared state. Target `10.0.1.5:9100` always hashes to the same shard, on every server, every time. Add a new target and it lands on exactly one shard automatically.

### Shards are not replicas

Do not mix these two words:

- A **shard** holds a *different part* of the data. Shard 0 and shard 1 scrape different targets. If shard 0 dies, its targets are not scraped by anyone.
- A **replica** (an HA pair member) holds the *same* data as its partner. Both scrape the same targets, so if one dies, the other still has everything.

Real production setups combine both: **shards × replicas**. Four shards with two replicas each means eight Prometheus servers — each quarter of the targets is scraped by two servers. Sharding gives you scale; replication gives you safety. One does not replace the other.

### The global query problem

Sharding solves ingestion and creates a query problem. No single shard can answer "total request rate across all targets," because each shard sees only its slice. There are three standard answers, and you have met two of them already:

1. **Federation of aggregates** (Day 22): each shard computes recording-rule aggregates like `job:http_requests:rate5m`, and a leader Prometheus federates those small results from all shards and sums them. Simple, built in, but only aggregates — no raw global queries.
2. **A global query layer**: Thanos Querier sits in front of all shards (via Thanos sidecars) and fans each query out to every shard, then merges and deduplicates the results (Day 21). Grafana sees one endpoint that behaves like one giant Prometheus.
3. **Remote write to a central backend**: every shard pushes its samples to Mimir or Cortex (Day 21), and all queries and long-term storage happen there. The shards become pure collectors.

The same warning applies to **rules**. A recording rule or alert evaluated inside one shard sees only that shard's slice. `sum(rate(http_requests_total[5m]))` on shard 0 is the sum for shard 0's targets only — silently wrong as a global number. Global rules must run where the global data is: on the federation leader, in Thanos Ruler, or in the central backend. Per-target alerts ("this instance is down") are fine inside a shard; global alerts ("error ratio across the fleet") are not.

### Resharding: changing the shard count

Going from 2 shards to 4 sounds easy. It is not free:

- The hash assignment changes, so many targets move to a different shard. Their **history does not move** — old samples stay on the old shard's disk until retention deletes them. Queries that span the change must read from both the old and new owners, which is another reason to have Thanos or a central backend in front.
- Scaling *down* is worse: if you remove a shard, its stored data must be moved by hand or it is lost when the disk goes away.
- During the change, be careful with timing: if shards run with different modulus values at the same time, some targets get scraped twice and some not at all.

This is why teams shard with headroom: pick a shard count that will last a while, rather than resharding every few months.

---

## 3. A real example

A company runs one big Kubernetes cluster. It grew from 50 services to 800. The single Prometheus pair now scrapes 6 million active series. Memory is near the limit, queries time out during incidents, and a restart takes long enough that everyone is nervous about touching it.

The team first does the cheap things: they drop unused metrics with metric relabeling, fix two labels that had unbounded values (Day 10), and move the scrape interval for slow jobs from 15s to 30s. That buys months, not years.

Then they shard. Using Prometheus Operator, they set `shards: 4` and keep `replicas: 2`. The operator creates 4 StatefulSets with 2 pods each — 8 Prometheus servers. Every shard discovers all targets in the cluster, hashes each target's address with modulus 4, and keeps only its quarter. Each server now holds about 1.5 million series instead of 6 million. Memory per server drops, queries get fast again, and a single server restart is no longer an event.

For the global view, each Prometheus runs a Thanos sidecar, and Grafana points at Thanos Querier, which merges all 8 servers and deduplicates the replica pairs. Dashboards and queries did not change — they still look like one Prometheus. Global recording rules move to Thanos Ruler so they evaluate over the full data, not one shard's slice.

Notice what did *not* happen: nobody wrote custom code, and no target list was split by hand. The split is one relabeling rule, applied the same way everywhere.

---

## 4. What problem does it solve?

1. **Ingestion beyond one machine.** Scraping, storing, and querying millions of series eventually exceeds one server's memory and CPU. Sharding divides that work across many servers, each with a comfortable share.
2. **Blast radius.** When one giant Prometheus dies or restarts, *all* monitoring for the cluster is down. When one shard dies, only its slice is affected — and with replicas, even that slice keeps being scraped.
3. **Faster recovery and upgrades.** Smaller TSDBs restart faster, replay their write-ahead log faster, and are less scary to upgrade or move.
4. **Uneven growth.** With functional sharding, a hot team or cluster gets its own servers without forcing everyone else to scale too.
5. **A path that keeps the Prometheus model.** Sharding keeps the pull model, PromQL, and local TSDB you already know. It is horizontal scaling without changing tools — the global layer (Thanos/Mimir) is added only for queries and retention.

---

## 5. When to use it — and when NOT to

**Use sharding when:**
- One Prometheus is near its memory/CPU limits *after* you have cut cardinality waste and dropped unused metrics. Shard the real load, not the garbage.
- A single server's restart or failure takes down monitoring for too much of your world.
- You run many clusters or teams and want each to own its monitoring (functional sharding), with a global view on top.
- You already plan a global query layer — Thanos, Mimir, or federation of aggregates — so the shards' data can be read together.

**Do NOT shard when:**
- **One server still fits comfortably.** Sharding adds moving parts: more servers, a global query layer, rule placement questions, resharding pain. Vertical scaling is boring and correct until it stops working.
- **Your real problem is cardinality.** If one label is exploding series count (Day 10), sharding just spreads the explosion across more machines and a bigger bill. Fix the label first.
- **You have no answer for global queries and rules.** Shards without Thanos, Mimir, or federation means every dashboard and global alert is quietly partial. That is worse than one slow server, because it looks healthy while lying.
- **You expect shards to balance by load.** Hashmod balances by *target count*, not by series or samples. One huge target (a big exporter, a busy service) lands whole on one shard and can unbalance it. Watch per-shard series counts, not just target counts.
- **You plan to change shard count often.** Resharding moves scrape ownership but not history, and scaling down can strand data. Choose a count with headroom.

Honest trade-off: sharding trades one big, simple problem for several smaller problems plus a coordination problem — global queries, global rules, and resharding. That trade is worth it at real scale, and a waste of effort below it.

---

## 6. Hands-on: two shards, one job, hashmod split (20 minutes)

You will run six `node_exporter` targets and two Prometheus shards. Both shards have the same target list and the same config, except for one number: shard 0 keeps targets whose address hash mod 2 is `0`, shard 1 keeps `1`. Docker is the only requirement.

### Step 1 — Write the shard configs

Save as `shard0.yml`. The two relabel rules at the bottom are the whole sharding mechanism: `hashmod` computes the shard number for each target, `keep` drops every target that is not ours.

```yaml
# shard0.yml — shard 0 of 2
global:
  scrape_interval: 15s
  external_labels:
    shard: "0"

scrape_configs:
  - job_name: node
    static_configs:
      - targets:
        - node1:9100
        - node2:9100
        - node3:9100
        - node4:9100
        - node5:9100
        - node6:9100
    relabel_configs:
      - source_labels: [__address__]
        modulus: 2
        target_label: __tmp_hash
        action: hashmod
      - source_labels: [__tmp_hash]
        regex: "0"        # shard 1 uses "1" here
        action: keep
```

Save the same file as `shard1.yml` with two changes: `shard: "1"` in external labels, and `regex: "1"` in the keep rule. Everything else — target list, modulus — must be identical. In production the target list comes from service discovery (Day 18), not static config, but the relabel rules are exactly these.

### Step 2 — Start the targets and both shards

```bash
docker network create shardnet

for i in 1 2 3 4 5 6; do
  docker run -d --rm --name node$i --network shardnet prom/node-exporter:latest
done

docker run -d --rm --name shard0 --network shardnet \
  --publish 9090:9090 \
  --volume "$(pwd)"/shard0.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus:latest \
  --config.file=/etc/prometheus/prometheus.yml

docker run -d --rm --name shard1 --network shardnet \
  --publish 9091:9090 \
  --volume "$(pwd)"/shard1.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus:latest \
  --config.file=/etc/prometheus/prometheus.yml
```

Shard 0 is at `http://localhost:9090`, shard 1 at `http://localhost:9091`.

### Step 3 — Prove the split: no overlap, no gaps

Wait about 30 seconds for the first scrapes, then ask each shard which targets it owns:

```bash
curl -s 'http://localhost:9090/api/v1/targets?state=active' \
  | grep -o '"instance":"[^"]*"' | sort -u

curl -s 'http://localhost:9091/api/v1/targets?state=active' \
  | grep -o '"instance":"[^"]*"' | sort -u
```

Expected: each shard lists only *some* of `node1:9100` … `node6:9100`. The two lists together contain all six targets, and no target appears in both lists. The exact split (3+3, 2+4, …) depends on the hashes — hashmod promises a fair spread over many targets, not an exact half of six.

That is the core proof of sharding: **union = everything, intersection = nothing.**

### Step 4 — See the partial-view problem with your own eyes

Query each shard for the number of healthy node targets:

```bash
curl -s -G 'http://localhost:9090/api/v1/query' \
  --data-urlencode 'query=sum(up{job="node"})'

curl -s -G 'http://localhost:9091/api/v1/query' \
  --data-urlencode 'query=sum(up{job="node"})'
```

Each shard answers with only its own count — for example `2` and `4` — not `6`. Neither answer is wrong; each is partial. This is why global dashboards and alerts cannot point at one shard: they need federation of aggregates (Day 22), Thanos Querier, or remote write to Mimir (Day 21) to see all shards at once.

Also check that every target each shard owns is actually up:

```bash
curl -s -G 'http://localhost:9090/api/v1/query' \
  --data-urlencode 'query=up{job="node"}'
```

Expected: one series per owned target, value `1`, each carrying the external label `shard="0"`. That label is how a global layer later tells which shard a series came from.

### Step 5 — The Kubernetes version (for reference)

On Kubernetes, Prometheus Operator generates the hashmod rules for you. This fragment is the whole idea — 4 shards, 2 replicas each, 8 pods total:

```yaml
apiVersion: monitoring.coreos.com/v1
kind: Prometheus
metadata:
  name: kube-prometheus
  namespace: monitoring
spec:
  shards: 4     # split targets across 4 shards (hashmod on __address__)
  replicas: 2   # each shard runs 2 copies for HA
```

To query across the shards you then deploy Thanos Querier against the Thanos sidecars, or remote-write from every shard to a central backend. The operator does not reshard stored data when you change `shards` — old data stays where it was written.

### Step 6 — Clean up

```bash
docker stop shard0 shard1 node1 node2 node3 node4 node5 node6
docker network rm shardnet
```

### What to look for

- **A target appears on both shards:** the `keep` regex or the modulus differs between configs, or one shard is missing the relabel rules. Both shards must agree on `modulus`; only the keep value differs.
- **A target appears on neither shard:** same cause, other direction — for example both shards keep `"0"`, so every target hashing to `1` is dropped by both. This is the silent blind spot: no error anywhere, just missing data. Always verify union = all targets after a config change.
- **One shard is much heavier:** hashmod balances target count, not series count. Check active series per shard, not just targets. A few huge targets may need functional sharding (their own job or server) instead.
- **Global numbers look too small:** you queried one shard, or a recording rule inside a shard summed only its slice. Move global rules to the federation leader, Thanos Ruler, or the central backend.

---

## 7. Key terms from today

- **Sharding** — splitting scrape targets across multiple Prometheus servers, each holding a different part of the data.
- **Horizontal scaling** — adding more servers to share work, instead of making one server bigger (vertical scaling).
- **Functional sharding** — splitting by meaning: per team, per cluster, per region. Simple, but pieces can be uneven.
- **Hashmod sharding** — splitting one job mechanically: hash a target label, take it modulo the shard count, each shard keeps its number.
- **`hashmod` relabel action** — computes `hash(source_labels) % modulus` into a target label, usually `__tmp_hash`; followed by a `keep` rule with the shard's own index.
- **Modulus** — the number of shards; the divisor in the hashmod calculation. All shards must use the same value.
- **Replica / HA pair** — a second server scraping the *same* targets as its partner, for safety. Different from a shard, which scrapes *different* targets.
- **Global query layer** — Thanos Querier, Mimir, or a federation leader: the piece that reads all shards together so dashboards and global rules see the whole picture.
- **Resharding** — changing the shard count; scrape ownership moves, stored history does not.
- **External label `shard`** — label identifying which shard produced a series, so global layers can tell shards (and replicas) apart.

---

## 8. Common mistakes

1. **Sharding before fixing cardinality.** Spreading an exploding label across 8 servers gives you 8 overloaded servers. Cut unused metrics and unbounded labels first (Day 10); shard the load that remains.
2. **No global query layer.** Dashboards point at one shard and quietly show a fraction of the fleet. If you shard, you must also federate aggregates, run Thanos Querier, or remote-write to a central backend.
3. **Global rules inside shards.** A recording rule or alert that sums across targets sees only its shard's slice and produces confidently wrong numbers. Per-target alerts belong in shards; global rules belong where global data lives.
4. **Mismatched modulus or keep values.** If shards disagree on `modulus`, or two shards keep the same index, targets get double-scraped or dropped by everyone — with no error message. Verify after every change: union of targets = all targets, overlap = none.
5. **Confusing shards with replicas.** Adding shards does not make you highly available; if a shard dies, its slice stops being scraped. Scale needs shards, safety needs replicas — production runs both.
6. **Expecting perfect balance.** Hashmod spreads target *count* evenly over large numbers, not series or sample load. One giant target can still overload its shard; watch per-shard active series.

---

## 9. Recap — the 5 things to remember

1. **Shard when one server is truly full:** vertical scaling first, cardinality cleanup always; when memory, CPU, and restart risk still say no, split the targets across shards.
2. **Two ways to split:** functional (per team/cluster — simple, uneven) and hashmod (hash the target address modulo the shard count — automatic, balanced by target count). Every target belongs to exactly one shard.
3. **Shards × replicas:** shards divide the data for scale, replicas duplicate it for safety. Production runs both, e.g. 4 shards × 2 replicas = 8 servers.
4. **Sharding creates the global query problem:** no shard sees the whole picture, so global dashboards and rules need federation of aggregates (Day 22), Thanos Querier, or remote write to Mimir (Day 21).
5. **Resharding is not free:** changing the shard count moves scrape ownership but not stored history, and mismatched configs silently double-scrape or drop targets. Pick a count with headroom and verify the split.

**Tomorrow — Day 24:** Google Managed Service for Prometheus — what happens when you stop running Prometheus servers yourself and let Google run the backend, while your collectors keep scraping.
