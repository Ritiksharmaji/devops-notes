# Alerting with Prometheus and Alertmanager

> Part of **Monitoring** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Two programs, two jobs

```text
Prometheus                                   Alertmanager
 evaluates rules every 15-60 s               groups, silences, routes
 "is it true? for long enough?"  -- HTTP --> "who must know, and how?" --> Slack, e-mail, PagerDuty
```

| State of an alert | Meaning |
|---|---|
| **inactive** | The expression gives nothing |
| **pending** | It is true, but not yet for the `for:` time |
| **firing** | True for long enough; sent to Alertmanager |

## Alert rules

```yaml
# file: rules.yml
groups:
  - name: shop
    rules:
      - alert: TargetDown
        expr: up == 0
        for: 5s                       # demo; use 2m to 5m in real life
        labels:
          severity: page
        annotations:
          summary: "{{ $labels.instance }} of {{ $labels.job }} is down"
          runbook_url: https://wiki.example.com/runbooks/target-down

      - alert: HighErrorRate
        expr: |
          sum by (job) (rate(http_requests_total{status=~"5.."}[5m]))
            / sum by (job) (rate(http_requests_total[5m])) > 0.05
        for: 5m
        labels:
          severity: page
        annotations:
          summary: "{{ $labels.job }}: {{ $value | humanizePercentage }} of requests fail"

      - alert: DiskFullSoon
        expr: predict_linear(node_filesystem_avail_bytes{fstype!="tmpfs"}[6h], 24*3600) < 0
        for: 30m
        labels:
          severity: ticket
        annotations:
          summary: "{{ $labels.instance }} {{ $labels.mountpoint }} is full within a day"
```

| Field | Use |
|---|---|
| `expr` | Any PromQL. **Each series in the result is one alert** |
| `for` | How long it must stay true |
| `keep_firing_for` | Keep firing a little after it ends, against on/off flapping |
| `labels` | For **routing**: severity, team |
| `annotations` | For **people**: text, runbook link |

## Test the rules like code

`promtool` checks the syntax, and can also run **unit tests** with invented data. No server is needed. Put this in CI.

```yaml
# file: rules_test.yml
rule_files: [rules.yml]
evaluation_interval: 1m

tests:
  - interval: 1m
    input_series:
      - series: 'http_requests_total{job="api",status="200"}'
        values: "0+90x20"          # start at 0, add 90 each minute, 20 times
      - series: 'http_requests_total{job="api",status="500"}'
        values: "0+10x20"
    alert_rule_test:
      - eval_time: 3m              # true, but not for 5 minutes yet
        alertname: HighErrorRate
        exp_alerts: []
      - eval_time: 15m
        alertname: HighErrorRate
        exp_alerts:
          - exp_labels: { job: api, severity: page }
            exp_annotations:
              summary: "api: 10% of requests fail"
```

```bash
pt() { docker run --rm --entrypoint promtool -v "$PWD:/w:ro" -w /w prom/prometheus:v3.8.0 "$@"; }
pt check rules rules.yml
pt test rules rules_test.yml
```

```text
Checking rules.yml
  SUCCESS: 3 rules found

  SUCCESS
```

## See an alert fire

An app that we will stop, and a Prometheus that loads the rules:

```yaml
# file: prometheus.yml
global:
  scrape_interval: 1s
  evaluation_interval: 1s
rule_files:
  - /etc/prometheus/rules.yml
scrape_configs:
  - job_name: web
    static_configs:
      - targets: ["mon4-exporter:9100"]
```

```bash
docker network create mon4-net >/dev/null
docker run -d --name mon4-exporter --network mon4-net prom/node-exporter:v1.10.2 >/dev/null
docker run -d --name mon4-prom --network mon4-net -p 127.0.0.1:8363:9090 \
  -v "$PWD/prometheus.yml:/etc/prometheus/prometheus.yml:ro" \
  -v "$PWD/rules.yml:/etc/prometheus/rules.yml:ro" prom/prometheus:v3.8.0 >/dev/null
cat > q.sh <<'SH'
docker exec mon4-prom promtool query instant http://localhost:9090 "$1" | sed 's/ @\[.*//'
SH
cat > wait.sh <<'SH'
# wait.sh QUERY TEXT : ask every second until the answer contains TEXT
for i in $(seq 40); do bash q.sh "$1" 2>/dev/null | grep -q "$2" && exit 0; sleep 1; done
exit 1
SH

bash wait.sh 'up{job="web"}' '=> 1' && echo "target is up"
docker stop -t 1 mon4-exporter >/dev/null
bash wait.sh 'ALERTS{alertname="TargetDown"}' pending && bash q.sh 'ALERTS{alertname="TargetDown"}'
bash wait.sh 'ALERTS{alertname="TargetDown"}' firing && bash q.sh 'ALERTS{alertname="TargetDown"}'
```

```text
target is up
ALERTS{alertname="TargetDown", alertstate="pending", instance="mon4-exporter:9100", job="web", severity="page"} => 1
ALERTS{alertname="TargetDown", alertstate="firing", instance="mon4-exporter:9100", job="web", severity="page"} => 1
```

`ALERTS` is a metric that Prometheus makes for each active alert. The text that a person would read:

```bash
curl -s --retry 5 --retry-delay 1 --retry-all-errors http://localhost:8363/api/v1/alerts |
  docker run --rm -i python:3.13-alpine python -c '
import json, sys
for a in json.load(sys.stdin)["data"]["alerts"]:
    print(a["state"], "|", a["labels"]["severity"], "|", a["annotations"]["summary"])'
```

```text
firing | page | mon4-exporter:9100 of web is down
pending | ticket | mon4-exporter:9100 /etc/hostname is full within a day
...
```

You may see some **pending** `DiskFullSoon` alerts too, as here. They are nonsense: with only a few seconds of data, the prediction is a wild guess. This is exactly what `for: 30m` is for. They never reach "firing", so nobody gets a message.

Start the exporter again, and the alert ends by itself:

```bash
docker start mon4-exporter >/dev/null
bash wait.sh 'up{job="web"}' '=> 1'
sleep 2
echo "active alerts: [$(bash q.sh 'ALERTS{alertname="TargetDown"}')]"
```

```text
active alerts: []
```

## Alertmanager

Prometheus sends **every** firing alert again and again. **Alertmanager** turns that into a few useful messages.

| Feature | What it does |
|---|---|
| **Grouping** | 50 pods down → one message, not 50 |
| **Routing** | `severity=page` → pager, `severity=ticket` → e-mail |
| **Inhibition** | "Cluster is down" hides "service X in this cluster is down" |
| **Silence** | Quiet for two hours during planned work (made in its UI or with `amtool`) |
| **Deduplication** | Two equal Prometheus servers → one message |

An example config. I did not run this part, because the Alertmanager image is not in my test setup:

```yaml
# alertmanager.yml
route:
  receiver: team-chat                 # default
  group_by: [alertname, job]
  group_wait: 30s                     # wait for others of the group
  group_interval: 5m                  # then news about this group
  repeat_interval: 4h                 # remind when still firing
  routes:
    - matchers: [severity="page"]
      receiver: on-call

receivers:
  - name: team-chat
    slack_configs:
      - api_url_file: /run/secrets/slack_url
        channel: "#alerts"
        send_resolved: true
  - name: on-call
    pagerduty_configs:
      - routing_key_file: /run/secrets/pagerduty_key

inhibit_rules:
  - source_matchers: [alertname="ClusterDown"]
    target_matchers: [severity="page"]
    equal: [cluster]
```

And in `prometheus.yml`:

```yaml
alerting:
  alertmanagers:
    - static_configs:
        - targets: ["alertmanager:9093"]
```

Trap in the inhibition rule: if a label in `equal` is **missing** on both alerts, that counts as equal. So be sure that your alerts really have a `cluster` label.

## Grafana alerting or Alertmanager?

Grafana can also evaluate alerts, over any data source, with a UI. Prometheus rules live in Git, are easy to test, and keep working when Grafana is down. Choose **one** place for a team, so that nobody has to search in two.

## Alert on the error budget

A fixed "5 % errors" is a start. Better is the **burn rate** against your SLO, over two windows: a long one so that it matters, and a short one so that the alert stops soon after the fix.

```yaml
- alert: ErrorBudgetBurn
  # SLO 99.9 %: budget 0.001. Burn rate 14.4 uses 2 % of a 30-day budget in 1 hour.
  expr: |
    job:http_errors:ratio_rate1h > (14.4 * 0.001)
      and
    job:http_errors:ratio_rate5m > (14.4 * 0.001)
  labels:
    severity: page
```

The two `job:...` metrics are recording rules that you define yourself.

## Who watches the watcher?

If Prometheus dies, there are no alerts, and silence looks like good news. The trick is a **dead man's switch**: a rule with `expr: vector(1)` that **always** fires, sent to an outside service. That service raises the alarm when the signal **stops**.

## Common mistakes

- No `for:`, so each short network problem pages someone.
- Alerts without an action.
- `up == 0` when the target vanished from service discovery. Then there is no `up` series at all; use `absent(up{job="api"})`.
- Editing the rules without a reload. Send `SIGHUP`, or `POST /-/reload` with `--web.enable-lifecycle`.

## Clean up

```bash
docker rm -fv mon4-prom mon4-exporter >/dev/null
docker network rm mon4-net
```

---

← [PromQL](03-promql.md) | [Section overview](README.md) · [Quick view](notes.md) | [Grafana](05-grafana.md) →
