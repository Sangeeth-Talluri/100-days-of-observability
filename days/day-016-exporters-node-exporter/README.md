# Day 16 — Exporters: node_exporter and the Exporter Pattern

**In one line:** Prometheus cannot read a machine's mind — an *exporter* is a small program that translates a machine (or a database, or a service) into numbers Prometheus can scrape, and node_exporter is the official one that does this for Linux and Unix hosts.

---

## 1. Explain it like I'm five

Imagine you visit a country where nobody speaks your language. You want to know the temperature, how much food is left in the kitchen, and how many people are in each room. You cannot ask the house directly — it does not speak your language.

So you hire a **translator** who stands at the front door. You ask the translator, in your language: "How hot is it? How full is the fridge? How many people are inside?" The translator walks around the house, reads the thermometers and the fridge, counts the people — and reports back in your language.

That translator is an **exporter**.

- The house is your **server** (a Linux machine).
- You are **Prometheus**, and you only understand one language: the Prometheus exposition format — plain text lines like `node_cpu_seconds_total{cpu="0",mode="idle"} 123456.78`.
- The translator is **node_exporter**: a small program that runs on the machine, reads the kernel's own notebooks (`/proc` and `/sys`), and serves the answers on a web page at `http://<machine>:9100/metrics`.
- Prometheus knocks on that door every 15 seconds (or whatever you set) and copies the numbers. That knock is a **scrape**.

The big idea: **Prometheus never learns to speak "Linux kernel."** Instead, every kind of thing gets its own translator — one for Linux hosts (node_exporter), one for MySQL, one for Redis, one for your own app. Same door, same language, every time.

---

## 2. The real definition

### The exporter pattern

An **exporter** is a program that:

1. Reads the state of something (a host, a database, a queue, a cloud API).
2. Converts that state into Prometheus metrics — counters, gauges, histograms — in the **exposition format**.
3. Serves those metrics over plain HTTP, usually on a `/metrics` endpoint.
4. Does **not** store anything and does **not** push anything. It waits. Prometheus comes to it (pull model, Day 13).

Because every exporter speaks the same format on the same kind of endpoint, Prometheus treats them all the same way: a scrape job with a list of `host:port` targets. The thing being watched never has to know Prometheus exists.

### node_exporter: the exporter for hosts

node_exporter is the official Prometheus exporter for hardware and operating-system metrics on \*NIX systems (Linux, macOS, FreeBSD, and friends). It is a single static Go binary — no database, no config file, no dependencies.

Inside it are **collectors**. A collector is one small piece of code that reads one part of the machine and turns it into metrics:

| Collector | What it reads | Example metrics |
|---|---|---|
| `cpu` | `/proc/stat` | `node_cpu_seconds_total` |
| `meminfo` | `/proc/meminfo` | `node_memory_MemTotal_bytes`, `node_memory_MemAvailable_bytes` |
| `filesystem` | mounted filesystems | `node_filesystem_size_bytes`, `node_filesystem_avail_bytes` |
| `diskstats` | `/proc/diskstats` | `node_disk_read_bytes_total`, `node_disk_io_time_seconds_total` |
| `netdev` | `/proc/net/dev` | `node_network_receive_bytes_total`, `node_network_transmit_bytes_total` |
| `loadavg` | `/proc/loadavg` | `node_load1`, `node_load5`, `node_load15` |
| `uname` | kernel info | `node_uname_info` |
| `timex` | kernel clock sync | `node_timex_sync_status` |
| `systemd` *(off by default)* | systemd units | `node_systemd_unit_state` |
| `textfile` *(needs a directory)* | `.prom` files you write | whatever you put in them |

Most collectors are **enabled by default**. A few are opt-in because they cost more or need extra setup. You control them with flags:

```bash
--collector.systemd                    # turn ON the systemd collector
--no-collector.timex                   # turn OFF a default collector
--collector.disable-defaults --collector.cpu --collector.meminfo
                                       # turn OFF everything, then turn on only cpu and meminfo
```

There is also a **filter on the scrape itself**: `GET /metrics?collect[]=cpu&collect[]=meminfo` returns only those two collectors — handy when you want to see what one collector produces without the other 800 lines.

### The two exporter families

- **Official exporters**, maintained by Prometheus or the project itself: node_exporter, blackbox_exporter, mysqld_exporter, postgres_exporter, redis_exporter, and more. Start here.
- **Community exporters**: hundreds of them, for nearly everything — Kafka, Elasticsearch, nginx, AWS, Kubernetes. Check the [official exporter list](https://prometheus.io/docs/instrumenting/exporters/) first; someone has almost always written the translator you need.

And if nothing exists, the pattern is simple enough to build yourself (Step 5 below): any program that answers `GET /metrics` with text lines is an exporter.

---

## 3. A real example

It is 2 AM. Your phone buzzes: "Disk on web-03 will fill in 4 hours." You open Grafana, and the node_exporter numbers tell the whole story without you logging into the machine:

**CPU — is the machine working hard, or waiting?**

```promql
# CPU used, as a percentage, averaged over 5 minutes, per mode
100 * (1 - avg by (mode) (rate(node_cpu_seconds_total{instance="web-03:9100", mode="idle"}[5m])))
```

Result: `idle` is 8%, `iowait` is 41%. The CPUs are not busy — they are **waiting on disk**. A CPU graph alone would have said "92% busy" and sent you looking at the wrong thing.

**Memory — is it really running out?**

```promql
# Memory actually available to new programs, as a percentage
100 * node_memory_MemAvailable_bytes{instance="web-03:9100"}
    / node_memory_MemTotal_bytes{instance="web-03:9100"}
```

Result: 12% available. The machine has 32 GB, and only ~4 GB is free — but `MemAvailable` already counts memory Linux can reclaim from cache, so 12% is a real warning, not the usual "Linux uses all RAM for cache" false alarm.

**Disk — which filesystem is filling, and how fast?**

```promql
# Free space on the root filesystem, as a percentage
100 * node_filesystem_avail_bytes{instance="web-03:9100", mountpoint="/"}
    / node_filesystem_size_bytes{instance="web-03:9100", mountpoint="/"}
```

Result: 3% free on `/`, and the disk is growing at 2 GB per hour. You check the fastest-growing suspect — `/var/log` — and find a service logging a warning 40,000 times a minute. Root cause: a chatty log, not a traffic spike. You rotate the logs, the alert clears, and you never had to SSH in to guess.

**Load — how overloaded is it, really?**

```promql
node_load1{instance="web-03:9100"} / count by (instance) (node_cpu_seconds_total{instance="web-03:9100", mode="idle"})
```

Load 1 of 14 on an 8-core box means real overload (load per core ≈ 1.75). The same load 1 of 14 on a 32-core box would be nothing. Load only means something **per core** — which is why this query divides by the CPU count.

One binary, one endpoint, four questions answered — CPU, memory, disk, load — before you even open a terminal.

---

## 4. What problem does it solve?

Before exporters, every monitoring tool needed its own agent, its own protocol, and its own way of asking a machine questions. You installed one agent for Nagios, another for Zabbix, another for your cloud — and each one spoke a different language.

The exporter pattern solves that with one agreement:

- **One format for everything.** Hosts, databases, queues, and your own apps all answer the same way: `GET /metrics`, plain text. Prometheus needs only one scraper, and Grafana needs only one query language, no matter what is behind the door.
- **No changes to the thing being watched.** node_exporter reads `/proc` and `/sys` — files the kernel already writes. You do not patch the kernel, install a kernel module, or restart the machine. The MySQL exporter reads MySQL's own status tables. The thing being watched does not even know it is being watched.
- **No agent that pushes.** Because the exporter only answers when asked, a dead exporter is visible immediately: Prometheus records `up{job="node"} == 0` for that target (Day 13). A push-based agent can die silently and nobody notices until the gap in the graph.
- **Reuse across the whole fleet.** One exporter binary, one scrape job, and every machine in the fleet is covered by adding its `host:9100` to the target list. The same dashboards and alerts work for 5 machines or 5,000 — the queries group by `instance`.

---

## 5. When to use it — and when NOT to

**Use node_exporter when:**
- You run Linux/Unix servers, VMs, or bare metal and want CPU, memory, disk, network, and load — this is the default, standard answer.
- You need a uniform host layer under every other signal: the "is the machine itself healthy?" check behind every app alert.
- You need custom host-level numbers: write a small script that drops a `.prom` file for the **textfile collector** (Step 4) instead of writing a whole exporter.

**Use the exporter pattern (some other exporter) when:**
- A database or service already has an official exporter — MySQL, PostgreSQL, Redis, Kafka, nginx, and dozens more. Never write your own for a thing that has one.
- Your own application needs metrics: instrument it directly with a client library (Day 6/7) or, for a quick start, write a tiny exporter (Step 5).

**Do NOT:**
- **Expose node_exporter to the internet, or to anyone but Prometheus.** By default it listens on every interface, port 9100, with **no authentication**, and it leaks useful facts: kernel version, mounted filesystems and their sizes, network interfaces, systemd unit names. Firewall it to the Prometheus server's IP only. If traffic crosses an untrusted network, turn on TLS and basic auth with `--web.config.file`.
- **Enable every collector blindly.** The `processes` collector creates one series per process — on a busy box that is a cardinality bomb (Day 10). The `systemd` collector creates one series per unit. Enable only what you will actually query, and use the include/exclude flags (for example `--collector.systemd.unit-include=(ssh|docker)\.service`) to keep the set small.
- **Scrape node_exporter for application metrics.** It knows nothing about your app. Business numbers (orders per minute, signups, queue depth) belong in your app's own instrumentation or a textfile metric — not in a host exporter.
- **Use the textfile collector for service-level metrics from batch jobs.** The docs say it plainly: textfile is for metrics **tied to a machine** (backup age on this host, RAID state, the host's role). Service-level numbers from short-lived jobs belong in the Pushgateway — which is tomorrow's topic (Day 17).

---

## 6. Hands-on: run node_exporter, scrape it, and write your own metric (30 minutes)

### Step 1 — Install and run it

The current release is **1.13.1** (November 2026). Check the [releases page](https://github.com/prometheus/node_exporter/releases) for a newer one and swap the version number. On a Linux host:

```bash
# Download and unpack (amd64 example)
VERSION=1.13.1
wget https://github.com/prometheus/node_exporter/releases/download/v${VERSION}/node_exporter-${VERSION}.linux-amd64.tar.gz
tar xvfz node_exporter-${VERSION}.linux-amd64.tar.gz
sudo cp node_exporter-${VERSION}.linux-amd64/node_exporter /usr/local/bin/

# Run it (in a terminal for now; the systemd unit is below)
node_exporter
```

Expected output on start: a few log lines ending in `Listening on :9100`. That `:9100` means "all interfaces, port 9100" — fine on your laptop, restricted by firewall in production (see Step 6).

### Step 2 — Look at what it serves

```bash
curl -s http://localhost:9100/metrics | head -30
```

Expected output — lines like this (numbers will differ):

```
# HELP node_cpu_seconds_total Seconds the CPUs spent in each mode.
# TYPE node_cpu_seconds_total counter
node_cpu_seconds_total{cpu="0",mode="idle"} 123456.78
node_cpu_seconds_total{cpu="0",mode="system"} 1234.56
# HELP node_memory_MemTotal_bytes Memory information field MemTotal_bytes.
# TYPE node_memory_MemTotal_bytes gauge
node_memory_MemTotal_bytes 3.4e+10
```

Read it as: `# HELP` is the description, `# TYPE` is the metric type (Day 12), and each line is `name{labels} value`. That whole page is the entire interface — nothing else to learn.

Try the collector filter too:

```bash
curl -s "http://localhost:9100/metrics?collect[]=cpu&collect[]=loadavg" | grep -v "^#"
```

Only CPU and load metrics come back. This is how you check one collector without the noise of the other ~800 series.

### Step 3 — Run it properly, as a service

Kill the terminal process, then create `/etc/systemd/system/node_exporter.service`:

```ini
[Unit]
Description=Prometheus Node Exporter
After=network.target

[Service]
User=nobody
Group=nogroup
Type=simple
ExecStart=/usr/local/bin/node_exporter \
  --web.listen-address=0.0.0.0:9100 \
  --collector.systemd \
  --collector.filesystem.mount-points-exclude=^/(sys|proc|dev|run)($|/) \
  --collector.netclass.ignored-devices=^(veth.*|docker.*)$

[Install]
WantedBy=multi-user.target
```

Then start it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now node_exporter
sudo systemctl status node_exporter
```

Expected output: `Active: active (running)`. Notes on the flags: `--collector.systemd` is opt-in — it gives you `node_systemd_unit_state`, so you can alert on failed services. The two exclude flags keep junk out of your metrics: pseudo-filesystems (`/sys`, `/proc`, `/dev`) that are not real disks, and virtual Docker interfaces (`veth*`) that add noise to network graphs.

### Step 4 — Scrape it with Prometheus

Add a job to `prometheus.yml` (the file from Day 13) and reload:

```yaml
scrape_configs:
  - job_name: "node"
    static_configs:
      - targets: ["localhost:9100"]
```

```bash
curl -X POST http://localhost:9090/-/reload
```

Verify: open `http://localhost:9090/targets` — the `node` job should show `localhost:9100` as **UP**. Then run the four queries from Section 3 in the Graph tab. The CPU one works immediately; the disk and memory ones need the right `instance` label, which you can copy from the Targets page.

### Step 5 — The textfile collector: your own metric, no code

The textfile collector reads `.prom` files from a directory and serves them as metrics. It is the simplest way to add a custom host metric.

Start node_exporter with the directory (add to the `ExecStart` line, or run by hand for this exercise):

```bash
mkdir -p /var/lib/node_exporter
node_exporter --collector.textfile.directory=/var/lib/node_exporter
```

Now write a metric from a cron job — for example, the age of the last backup:

```bash
# /usr/local/bin/backup_age.sh — run it from cron every 5 minutes
#!/bin/bash
LAST_BACKUP=$(stat -c %Y /var/backups/latest.tar.gz)
NOW=$(date +%s)
AGE=$((NOW - LAST_BACKUP))
cat > /var/lib/node_exporter/backup.prom <<EOF
# HELP backup_age_seconds Seconds since the last successful backup.
# TYPE backup_age_seconds gauge
backup_age_seconds $AGE
EOF
```

Rules for `.prom` files: plain exposition format, **no timestamps** (they are not supported), and write to a temp file then rename atomically — a half-written file is served half-broken. Prometheus picks the metric up on the next scrape, and you can alert on it:

```promql
backup_age_seconds > 86400   # no backup in the last 24 hours
```

### Step 6 — A tiny exporter of your own (the pattern in 15 lines)

Any program that serves `/metrics` is an exporter. Here is a complete one in Python — a queue-depth number, scraped like any other:

```python
# queue_exporter.py — needs: pip install prometheus_client
from prometheus_client import start_http_server, Gauge
import time, random

queue_depth = Gauge("orders_queue_depth", "Orders waiting to be processed")

if __name__ == "__main__":
    start_http_server(8000)          # serves /metrics on :8000
    while True:
        queue_depth.set(len(open("/var/orders/queue.txt").readlines()))
        time.sleep(15)
```

Add `localhost:8000` as a target, and Prometheus scrapes your queue depth exactly like it scrapes node_exporter. That is the whole pattern: **read state, expose text, let Prometheus pull.**

One last production rule from Step 1: never leave `:9100` open to the world. On the host's firewall, allow only the Prometheus server:

```bash
# Example with ufw — replace 10.0.1.5 with your Prometheus server's IP
sudo ufw allow from 10.0.1.5 to any port 9100 proto tcp
sudo ufw deny 9100/tcp
```

If the exporter must cross an untrusted network, use `--web.config.file` with a TLS + basic-auth config instead of plain HTTP — the exporter docs show the format.

### What to look for

- A target stuck **DOWN** in the Targets page: check the exporter is running (`curl localhost:9100/metrics` on the host itself), then check the firewall — port 9100 blocked is the most common cause.
- A query that returns nothing: the `instance` label is `host:9100`, not just the hostname — copy it exactly from the Targets page.
- A textfile metric that never appears: the file must end in `.prom`, live in the exact directory from the flag, and contain valid exposition format — check the exporter's own log for a parse error.
- A metric that looks wrong (CPU 400%?): remember `node_cpu_seconds_total` is a **counter** — always wrap it in `rate()` (Day 14). The raw value only ever goes up.

---

## 7. Key terms from today

- **Exporter** — a program that reads the state of something and serves it as Prometheus metrics over HTTP. It stores nothing and pushes nothing.
- **Exporter pattern** — the agreement that every exporter serves `GET /metrics` in the same plain-text exposition format, so one scraper works for everything.
- **node_exporter** — the official exporter for Linux/Unix host metrics: CPU, memory, disk, network, load, and more. Default port **9100**.
- **Collector** — one piece of node_exporter that reads one part of the machine (`cpu`, `meminfo`, `filesystem`, `diskstats`, `netdev`, `loadavg`, …) and turns it into metrics.
- **`/metrics`** — the HTTP endpoint every exporter serves. The whole interface is that one page.
- **`collect[]` / `exclude[]`** — URL parameters to scrape only some collectors: `/metrics?collect[]=cpu`.
- **Textfile collector** — a node_exporter collector that serves `.prom` files from a directory (`--collector.textfile.directory`) as metrics. For machine-tied custom numbers, written by scripts or cron jobs.
- **`up`** — the metric Prometheus writes about every scrape target: `1` if the scrape worked, `0` if the exporter is down or unreachable. Your first host-down alert.
- **`instance` label** — the `host:port` of the scraped target, added automatically by Prometheus. It is how you tell 5,000 identical machines apart.
- **`--web.config.file`** — the flag that turns on TLS and basic auth for an exporter's endpoint.
- **Exposition format** — the plain-text format (`name{labels} value`, with `# HELP` and `# TYPE` lines) that exporters serve and Prometheus scrapes.

---

## 8. Common mistakes

1. **Reading a counter as if it were a gauge.** `node_cpu_seconds_total` only ever goes up — its raw value means nothing. CPU use is `rate(node_cpu_seconds_total[5m])`, and CPU *percentage* is that rate divided by the number of cores. Graphing the raw counter gives a line that climbs forever and tells you nothing.
2. **Forgetting that memory "used" includes cache.** Linux uses free RAM as disk cache, so `MemTotal - MemFree` looks alarming on a healthy machine. Use `node_memory_MemAvailable_bytes` — it is the kernel's own answer to "how much can a new program actually have?"
3. **Leaving port 9100 open to everyone.** The default listens on all interfaces with no login, and the metrics page names your kernel, your filesystems, and your services. Firewall it to the Prometheus server only — or add TLS and basic auth with `--web.config.file`.
4. **Enabling the `processes` or `systemd` collector without limits.** One series per process or per unit, on every machine, is a cardinality explosion (Day 10) — and a bill. Use the include/exclude flags to collect only the units and devices you will actually query.

---

## 9. Recap — the 5 things to remember

1. **An exporter is a translator:** it reads a machine, database, or service and serves the numbers as Prometheus metrics on `GET /metrics`. Prometheus pulls; the exporter never pushes.
2. **node_exporter is the host translator:** one static binary, port **9100** by default, built from collectors that read `/proc` and `/sys` — CPU, memory, disk, network, load.
3. **Control what it exports with flags:** `--collector.<name>` to turn one on, `--no-collector.<name>` to turn one off, `--collector.disable-defaults` to start from zero — and `?collect[]=` to filter a single scrape.
4. **The textfile collector is your escape hatch:** a script writes a `.prom` file, node_exporter serves it. Machine-tied custom metrics, no new program needed.
5. **Lock the door:** the metrics endpoint is unauthenticated by default and leaks real facts about your host. Firewall port 9100 to the Prometheus server only.

**Tomorrow — Day 17:** Pushgateway, and push vs pull trade-offs — what to do when the thing you want to measure cannot be scraped, and why pushing is the exception, not the rule.
