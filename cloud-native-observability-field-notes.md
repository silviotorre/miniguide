# Cloud-Native Observability Stack — Field Notes

Complement to [OpenTelemetry field notes](opentelemetry-field-notes.md): instrumentation and context propagation are not storage, querying, or incident workflows.

## Component boundaries

| Component | Responsibility |
|---|---|
| **Prometheus** | Scrape metrics endpoints, store/query time series with PromQL, evaluate recording/alerting rules. |
| **Grafana** | Explore, dashboards, correlations and alert UX; **not** the telemetry store. |
| **Loki** | Store/query logs with LogQL; index low-cardinality stream labels, retain richer attributes as structured metadata. |
| **Alloy** | Discover/scrape, receive OTLP, filter/process and route telemetry. Collector, **not** long-term storage. |
| **Tempo** | Ingest/query distributed traces with TraceQL; optional metrics-generator for span metrics/service graphs. |
| **Optional** | Mimir for scalable metrics retention, Alertmanager for grouping/routing alerts, Pyroscope for continuous profiling. |

## Reference paths

```text
Apps / K8s
  /metrics  ── scrape ──> Prometheus ───────────────> Grafana (PromQL)
                    OR Alloy prometheus.scrape
                          └─ remote_write ──> Mimir ─> Grafana (PromQL)

  OTel SDK traces ── OTLP ──> Alloy ── OTLP ────────> Tempo ──> Grafana (TraceQL)
  stdout / OTel logs ──────> Alloy ── native OTLP ─> Loki ───> Grafana (LogQL)
```

Choose **one owner per metrics scrape target** to prevent duplicate series. Deploy Alloy at the edge (for example Kubernetes DaemonSet) and/or as an aggregation gateway according to discovery, isolation and failure-domain needs. Upstream OpenTelemetry Collector is also a valid alternative.

## Three useful queries (adapt labels and metric names)

```promql
sum by (job) (rate(http_requests_total{status=~"5.."}[5m]))
```
```logql
sum(count_over_time({service_name="api"} |= "ERROR" [5m]))
```
```traceql
{ resource.service.name = "api" && status = error }
```

Investigate **RED** (request rate, errors, duration), saturation and SLO burn before increasing dashboard coverage. Connect metric exemplars to Tempo and configure Grafana Tempo-to-Loki / Loki-to-Tempo links. Preserve `trace_id` in structured logs; it is **not** a Loki index label. Sampling can make trace coverage incomplete.

## Production guardrails

- **Cardinality:** bound metric labels; avoid user/request/trace IDs as metric labels or Loki stream labels. Use Loki structured metadata for high-cardinality searchable attributes.
- **Security:** apply OTLP/remote-write TLS, authentication, RBAC, network policies and tenant isolation. Redact secrets and personal data at source/collection.
- **Capacity:** budget ingestion, retention, object storage, query concurrency and costs. Monitor Alloy drops, backpressure, queues and remote-write failures; monitor each backend itself.
- **Reliability:** define collector rollout/HA and persistent queue requirements; test backend outage, log bursts, missing spans, duplicate scrapes and time skew.
- **Alerting:** choose ownership between Prometheus rules + Alertmanager and Grafana Alerting; route on user impact/SLOs, suppress duplication, maintain runbooks.
- **Migration:** Promtail reached end of life on **2026-03-02**; use Alloy or another supported client for new log pipelines. Prefer Loki's **native OTLP** ingestion to the legacy Loki exporter.

## Incident path

1. Confirm user impact and metric alert; inspect RED and deployment change windows.
2. Follow exemplar / time window into Tempo; check service/operation and broken trace propagation.
3. Pivot from trace to Loki via service and `trace_id`; inspect structured context without promoting IDs to labels.
4. If telemetry is missing, inspect Alloy receivers/exporters, scrape targets, remote-write health, sampling and retention.

## Primary references

- [Prometheus overview](https://prometheus.io/docs/introduction/overview/) and [Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)
- [Grafana Alloy](https://grafana.com/docs/alloy/latest/) and [Prometheus components](https://grafana.com/docs/alloy/latest/reference/components/prometheus/)
- [Loki OpenTelemetry ingestion](https://grafana.com/docs/loki/latest/send-data/otel/) and [structured metadata](https://grafana.com/docs/loki/latest/get-started/labels/structured-metadata/)
- [Tempo](https://grafana.com/docs/tempo/latest/) and [Grafana trace/log correlation](https://grafana.com/docs/grafana/latest/datasources/tempo/configure-tempo-data-source/configure-trace-to-logs/)
- [Promtail EOL / migration](https://grafana.com/docs/loki/latest/send-data/promtail/)
