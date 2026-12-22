# Monitoring — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Monitoring and observability](01-monitoring-and-observability.md) | Metrics say that, traces say where, logs say why |
| 2 | [Prometheus](02-prometheus.md) | Fetches `/metrics` from targets and stores time series |
| 3 | [PromQL](03-promql.md) | `rate` first, then `sum by` |
| 4 | [Alerting](04-alerting.md) | Prometheus decides, Alertmanager delivers |
| 5 | [Grafana](05-grafana.md) | Draws; data sources and dashboards from files |
| 6 | [Lab](06-lab-monitoring-stack.md) | App + Prometheus + Grafana + node-exporter in Compose |
| 7 | [kube-prometheus-stack](07-kube-prometheus-stack.md) | Everything for Kubernetes in one Helm chart |
| 8 | [Logs and traces](08-logs-and-traces.md) | JSON logs, Loki or OpenSearch, OpenTelemetry |

## Cheat sheet

```bash
# no-run  (templates)
curl -s localhost:9000/metrics | head
promtool check config prometheus.yml
promtool check rules rules.yml
promtool test rules rules_test.yml
promtool query instant http://localhost:9090 'up == 0'
curl -s localhost:9090/-/ready
curl -s localhost:9090/api/v1/alerts

helm upgrade --install monitoring oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack \
  -n monitoring --create-namespace --version "$CHART_VERSION" -f values.yaml
kubectl -n monitoring port-forward svc/monitoring-grafana 3000:80
kubectl get servicemonitors,prometheusrules -A
```

```text
Traffic   sum(rate(http_requests_total[5m]))
Errors    sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))
p95       histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
CPU %     100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))
Memory %  100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
Disk      predict_linear(node_filesystem_avail_bytes[6h], 24*3600) < 0
Down      up == 0          Gone completely   absent(up{job="api"})
```

## Metrics, logs or traces?

| Question | Use |
|---|---|
| Is the error rate too high? | Metrics |
| Which service is slow? | Traces |
| What exactly was the error? | Logs |
| What happened to user 812? | Logs (never a metric label) |

## Metric types

| Type | Moves | Query |
|---|---|---|
| Counter | Up only, 0 after restart | `rate`, `increase` |
| Gauge | Up and down | Directly |
| Histogram | Buckets | `histogram_quantile` |
| Summary | Percentiles from the app | Can't be combined |

## SLI, SLO, SLA

| Term | One line | Example |
|---|---|---|
| SLI | What I measure | % of good requests |
| SLO | My goal | 99.9 % in 30 days |
| SLA | Contract with penalty | 99.5 % |
| Error budget | 100 % − SLO | 43.2 minutes a month |

## Traps to remember

- `rate(sum(x))` is wrong. `sum(rate(x))` is right.
- Keep `le` in the `sum by` for `histogram_quantile`.
- The window must be at least 4 × the scrape interval.
- User IDs or raw URLs as labels = cardinality explosion.
- `up == 0` does not fire when the target has vanished. Use `absent`.
- Averages hide slow users. Use p95 and p99.
- An alert without `for:` is noise; an alert without an action is worse.
- `localhost` in a data source URL is the Grafana container itself.
- Prometheus has **no login**. Never publish 9090.
- ServiceMonitor not found? Check the `release` label and the port **name**.
- Promtail is end of life. Use Grafana Alloy.
- OpenTelemetry collects; it does not store.

### One line to remember

**Measure what users feel, alert only when a person must act, and join metrics, traces and logs with one ID.**

## Practice questions

**1. Name the four golden signals.**

<details><summary>Answer</summary>

Latency, traffic, errors, saturation.

</details>

**2. Why does Prometheus pull instead of waiting for data?**

<details><summary>Answer</summary>

It knows at once when a target is down (`up == 0`), apps don't need to know where the monitoring is, and you can check `/metrics` with a browser. For short batch jobs there is the Pushgateway.

</details>

**3. A graph of `http_requests_total` only climbs and sometimes drops to zero. Is something broken?**

<details><summary>Answer</summary>

No. It is a counter: it only grows and starts at 0 after a restart. Use `rate(http_requests_total[5m])`, which also handles the reset.

</details>

**4. The SLO is 99.9 % for 30 days. How much full downtime is allowed, and what if it is used up?**

<details><summary>Answer</summary>

0.1 % of 43,200 minutes = 43.2 minutes. When it is used up, the team stops risky releases and works on stability until the budget recovers.

</details>

**5. Somebody adds the label `user_id` to a request metric. What happens?**

<details><summary>Answer</summary>

Each user makes new time series, for each route, status and bucket. Memory grows until Prometheus is killed. Put the user ID in logs or traces.

</details>

**6. What does Alertmanager do that Prometheus does not?**

<details><summary>Answer</summary>

Prometheus evaluates the rules and sends firing alerts. Alertmanager groups them, removes duplicates, applies silences and inhibition, and routes them to Slack, e-mail or a pager.

</details>

**7. You created a ServiceMonitor, but the target does not show up. What do you check?**

<details><summary>Answer</summary>

Whether Prometheus selects it (the `release` label, or `serviceMonitorSelectorNilUsesHelmValues: false`), whether its selector matches the **Service** labels, whether `port` is the port's name, whether the Service has endpoints, and network policies.

</details>

**8. Loki or Elasticsearch?**

<details><summary>Answer</summary>

Loki indexes only labels, so it is cheap and fits well with Grafana when you know which app to look at. Elasticsearch or OpenSearch index the full text, so any search is fast, but they need more storage and work.

</details>
