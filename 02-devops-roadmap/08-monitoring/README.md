# Monitoring

GeeksforGeeks DevOps roadmap — section 08. Notes are in my own words.

This section shows how to see what a system does and how to be told when it breaks. It starts with the ideas (golden signals, SLO, error budget), then goes through Prometheus, its query language and alerting, and Grafana with dashboards as code. A lab puts everything together with Docker Compose, and the last two topics cover the Helm chart for Kubernetes, logs and traces.

**What was tested:** topics 1–6 were run with Prometheus 3.8, Grafana 12.3 and node-exporter 1.10, and the outputs are real. **Not run**: Alertmanager, the Helm chart, Loki, the OpenTelemetry Collector and the Node examples, because they are not in my test setup.

## Topics

- [x] Monitoring and observability → [`01-monitoring-and-observability.md`](01-monitoring-and-observability.md)
- [x] Prometheus → [`02-prometheus.md`](02-prometheus.md)
- [x] PromQL → [`03-promql.md`](03-promql.md)
- [x] Alerting with Prometheus and Alertmanager → [`04-alerting.md`](04-alerting.md)
- [x] Grafana → [`05-grafana.md`](05-grafana.md)
- [x] Lab: a full monitoring stack with Compose (my addition) → [`06-lab-monitoring-stack.md`](06-lab-monitoring-stack.md)
- [x] Prometheus and Grafana on Kubernetes with Helm → [`07-kube-prometheus-stack.md`](07-kube-prometheus-stack.md)
- [x] Logs and traces (my addition) → [`08-logs-and-traces.md`](08-logs-and-traces.md)

**Quick view / revision:** [`notes.md`](notes.md) — the whole section on one page, with practice questions.
