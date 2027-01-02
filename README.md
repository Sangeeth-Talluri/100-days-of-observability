# 100 Days of Observability

A 100-day series for **SREs, developers, and DevOps engineers** who want to venture into observability — and get good enough to do wonders with it.

Every day, one topic, in a proper learning sequence. Every topic is explained **in simple words first** (like to a smart five-year-old), then with the **real technical implementation**: how to use it, when to use it, what problem it solves, with working examples.

## How the series is organized

| Phase | Days | What you learn |
|---|---|---|
| 1. Foundations | 1–10 | What observability is, telemetry, the three pillars, OpenTelemetry, cardinality |
| 2. Metrics | 11–25 | Prometheus, PromQL, exporters, alerting, federation, sharding, managed Prometheus (Google / AWS / Azure) |
| 3. Logs | 26–38 | Structured logging, Loki, LogQL, Elasticsearch, Fluent Bit, log sinks, cost control |
| 4. Traces | 39–50 | Distributed tracing, sampling, Jaeger, Tempo, the OTel Collector, eBPF with Beyla and Odigos |
| 5. Visualization | 51–60 | Grafana dashboards, golden signals, SLOs, the single pane of glass |
| 6. Cloud & Platforms | 61–75 | AWS, GCP, Azure observability; Kubernetes; service mesh; serverless; databases |
| 7. Advanced Practice | 76–90 | Exemplars, profiling, incident response, cost optimization, AI/LLM observability, AIOps |
| 8. Capstone Builds | 91–100 | Full hands-on builds that put everything together |

📋 **Full roadmap:** [CURRICULUM.md](CURRICULUM.md)

## Index of days

- ✅ [Day 1 — What is observability?](days/day-001-what-is-observability/README.md)
- ✅ [Day 2 — Why observability matters: the unknown-unknowns problem](days/day-002-why-observability-matters/README.md)
- ✅ [Day 3 — Telemetry: the data observability runs on](days/day-003-telemetry/README.md)
- ✅ [Day 4 — The three pillars: metrics, logs, traces](days/day-004-the-three-pillars/README.md)
- ✅ [Day 5 — Signals beyond the pillars: events, profiles, and dumps](days/day-005-signals-beyond-the-pillars/README.md)
- ✅ [Day 6 — OpenTelemetry: the vendor-neutral standard](days/day-006-opentelemetry/README.md)
- ✅ [Day 7 — Instrumentation: manual vs automatic](days/day-007-instrumentation/README.md)
- ✅ [Day 8 — The terms map: observability vs monitoring vs APM vs logging](days/day-008-the-terms-map/README.md)
- ✅ [Day 9 — The observability lifecycle: collect → ship → store → query → visualize → alert](days/day-009-the-observability-lifecycle/README.md)
- ✅ [Day 10 — Cardinality: the one concept that decides your power and your bill](days/day-010-cardinality/README.md)
- ✅ [Day 11 — Metrics deep dive: samples, labels, and time series](days/day-011-metrics-deep-dive/README.md)
- ✅ [Day 12 — Metric types: counter, gauge, histogram, summary](days/day-012-metric-types/README.md)
- ✅ [Day 13 — Prometheus: architecture and the pull model](days/day-013-prometheus/README.md)
- ✅ [Day 14 — PromQL basics: instant vectors, ranges, and rate()](days/day-014-promql-basics/README.md)
- ✅ [Day 15 — PromQL advanced: aggregations, joins, and recording rules](days/day-015-promql-advanced/README.md)
- ✅ [Day 16 — Exporters: node_exporter and the exporter pattern](days/day-016-exporters-node-exporter/README.md)
- ✅ [Day 17 — Pushgateway, and push vs pull trade-offs](days/day-017-pushgateway-push-vs-pull/README.md)
- ✅ [Day 18 — Service discovery and relabeling in Prometheus](days/day-018-service-discovery-and-relabeling/README.md)
- ✅ [Day 19 — Alertmanager: routing, grouping, and silences](days/day-019-alertmanager-routing-grouping-silences/README.md)
- ✅ [Day 20 — Writing good alerts: symptoms vs causes, RED and USE methods](days/day-020-writing-good-alerts/README.md)
- ✅ [Day 21 — Long-term metric storage: Thanos, Cortex, and Mimir](days/day-021-long-term-metric-storage/README.md)
- ✅ [Day 22 — Prometheus federation](days/day-022-prometheus-federation/README.md)
- ✅ [Day 23 — Prometheus sharding and horizontal scaling](days/day-023-prometheus-sharding-and-horizontal-scaling/README.md)
- ✅ [Day 24 — Google Managed Service for Prometheus](days/day-024-google-managed-service-for-prometheus/README.md)
- ✅ [Day 25 — Amazon Managed Service for Prometheus and Azure Monitor managed Prometheus](days/day-025-amazon-managed-prometheus-and-azure-monitor/README.md)
- ✅ [Day 26 — Logs deep dive: what makes a good log line](days/day-026-logs-deep-dive/README.md)
- ✅ [Day 27 — Structured logging (JSON) and log levels done right](days/day-027-structured-logging-and-log-levels/README.md)
- ✅ [Day 28 — Log aggregation architecture: agents, shippers, and sinks](days/day-028-log-aggregation-architecture/README.md)
- ✅ [Day 29 — Loki: log aggregation, the Prometheus way](days/day-029-loki/README.md)
- ✅ [Day 30 — Collecting logs with Promtail and Grafana Alloy](days/day-030-collecting-logs-with-promtail-and-grafana-alloy/README.md)
- ✅ [Day 31 — LogQL: querying logs like metrics](days/day-031-logql-querying-logs-like-metrics/README.md)
- ✅ [Day 32 — Elasticsearch and OpenSearch for logs](days/day-032-elasticsearch-and-opensearch-for-logs/README.md)
- ✅ [Day 33 — Fluent Bit and Fluentd: log pipelines](days/day-033-fluent-bit-and-fluentd-log-pipelines/README.md)
- ✅ [Day 34 — Log sinks: routing logs in GCP, AWS, and Azure](days/day-034-log-sinks-routing-logs-in-gcp-aws-and-azure/README.md)
- ✅ [Day 35 — Log sampling, filtering, and cost control](days/day-035-log-sampling-filtering-and-cost-control/README.md)
- ✅ [Day 36 — Correlation: tying logs to traces and metrics](days/day-036-correlation-tying-logs-to-traces-and-metrics/README.md)
- ✅ [Day 37 — Parsing and transforming logs in the pipeline](days/day-037-parsing-and-transforming-logs-in-the-pipeline/README.md)
- ✅ [Day 38 — Log-based metrics and log alerting](days/day-038-log-based-metrics-and-log-alerting/README.md)
- ✅ [Day 39 — Distributed tracing: why microservices need it](days/day-039-distributed-tracing/README.md)
- ✅ [Day 40 — Spans, traces, and context propagation (W3C traceparent)](days/day-040-spans-traces-and-context-propagation/README.md)
- ✅ [Day 41 — Sampling strategies: head-based, tail-based, and why it matters](days/day-041-sampling-strategies/README.md)
- ✅ [Day 42 — Jaeger: the tracing backend basics](days/day-042-jaeger/README.md)
- ✅ [Day 43 — Grafana Tempo: trace storage at scale, cheaply](days/day-043-grafana-tempo/README.md)
- ✅ [Day 44 — Zipkin and the tracing ecosystem story](days/day-044-zipkin/README.md)
- ✅ [Day 45 — OpenTelemetry Collector: the pipeline engine](days/day-045-opentelemetry-collector/README.md)
- Day 46 — OTLP: the protocol that moves telemetry *(tomorrow)*

*(One new day is added every morning. The index and the curriculum checkboxes are updated with each day.)*

## Who this is for

- **SREs** who own reliability and are tired of guessing during incidents.
- **Developers** who want their code to explain itself in production.
- **DevOps / platform engineers** who build the systems everyone else observes with.

No prior observability experience needed. We start at the definition and end at capstone builds across AWS, Google Cloud, Azure, and on-prem.

## The promise of each day

1. The idea, in simple terminology.
2. A real example you can picture.
3. The problem it solves, and when to use it.
4. A technical implementation part — commands, config, queries you can run.
5. Key terms, common mistakes, and a 5-point recap.
