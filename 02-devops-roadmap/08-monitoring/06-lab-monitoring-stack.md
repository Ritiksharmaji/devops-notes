# Lab: a full monitoring stack with Compose (my addition)

> Part of **Monitoring** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## What we build

```text
 load ----> shop (Python, /metrics) <--+
                                       |-- scrape --- Prometheus <--- Grafana :8371
            node-exporter  <-----------+   :8370       + alert rule
```

Everything is in files, and one command starts it. You need the ideas from [Prometheus](02-prometheus.md), [PromQL](03-promql.md) and [Grafana](05-grafana.md).

## 1. An app with real metrics

This time we use the official client library. The app is slow and wrong on purpose, sometimes.

```python
# file: app/app.py
import random
import time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

from prometheus_client import Counter, Gauge, Histogram, start_http_server

REQUESTS = Counter("http_requests_total", "Requests", ["route", "status"])
DURATION = Histogram("http_request_duration_seconds", "Duration", ["route"],
                     buckets=(0.01, 0.025, 0.05, 0.1, 0.3, 1))
IN_FLIGHT = Gauge("http_requests_in_flight", "Requests being handled now")

ROUTES = {"/products": (0.02, 0.00), "/checkout": (0.08, 0.20)}   # delay, share of errors

for name in ROUTES:                                # start at 0, so the series exist from the beginning
    for status in ("200", "500"):
        REQUESTS.labels(name, status)

class Shop(BaseHTTPRequestHandler):
    @IN_FLIGHT.track_inprogress()
    def do_GET(self):
        route = self.path if self.path in ROUTES else "other"      # never the raw path as a label
        delay, errors = ROUTES.get(route, (0, 0))
        with DURATION.labels(route).time():
            time.sleep(delay * random.uniform(0.5, 1.5))
            status = 404 if route == "other" else 500 if random.random() < errors else 200
        REQUESTS.labels(route, str(status)).inc()
        self.send_response(status)
        self.end_headers()
        self.wfile.write(b"done\n")

    def log_message(self, *args):
        pass

start_http_server(9000)                            # /metrics on its own port, not public
ThreadingHTTPServer(("0.0.0.0", 8000), Shop).serve_forever()
```

```dockerfile
# file: app/Dockerfile
FROM python:3.13-alpine
RUN pip install --no-cache-dir prometheus-client==0.23.1
COPY app.py /app.py
USER nobody
CMD ["python", "-u", "/app.py"]
```

Three details worth copying:

- **Metrics on a separate port.** Users can reach 8000; only Prometheus can reach 9000.
- **Unknown paths become `other`.** Otherwise a bot that tries 10,000 URLs creates 10,000 series.
- **Series start at 0**, so an error rate is 0 and not "no data".

The same thing in Node with `prom-client` (not run here):

```js
import client from "prom-client";

client.collectDefaultMetrics();                    // event loop lag, heap, CPU
const duration = new client.Histogram({
  name: "http_request_duration_seconds",
  help: "Duration",
  labelNames: ["method", "route", "status"],
  buckets: [0.01, 0.05, 0.1, 0.3, 1, 3],
});

app.use((req, res, next) => {
  const end = duration.startTimer();
  res.on("finish", () => end({ method: req.method, route: req.route?.path ?? "other", status: res.statusCode }));
  next();
});
```

## 2. Prometheus

```yaml
# file: prometheus/prometheus.yml
global:
  scrape_interval: 2s          # short, so that the lab shows data quickly
  evaluation_interval: 2s
rule_files: [/etc/prometheus/rules.yml]
scrape_configs:
  - job_name: shop
    static_configs: [{ targets: ["shop:9000"] }]
  - job_name: node
    static_configs: [{ targets: ["node-exporter:9100"] }]
```

```yaml
# file: prometheus/rules.yml
groups:
  - name: shop
    rules:
      - record: route:http_errors:ratio_rate1m
        expr: |
          sum by (route) (rate(http_requests_total{status=~"5.."}[1m]))
            / sum by (route) (rate(http_requests_total[1m]))
      - alert: RouteFailing
        expr: route:http_errors:ratio_rate1m > 0.05
        for: 5s
        labels: { severity: page }
        annotations:
          summary: "{{ $labels.route }} fails"
```

## 3. Grafana

```yaml
# file: grafana/provisioning/datasources/ds.yml
apiVersion: 1
datasources:
  - { name: Prometheus, uid: prom, type: prometheus, access: proxy, url: "http://prometheus:9090", isDefault: true, jsonData: { timeInterval: 2s } }
```

```yaml
# file: grafana/provisioning/dashboards/files.yml
apiVersion: 1
providers:
  - { name: files, type: file, options: { path: /var/lib/grafana/dashboards } }
```

A dashboard with the golden signals. A few lines of Python write the JSON, because the panels are nearly the same:

```python
# file: make_dashboard.py
import json

panels = [
    ("Traffic (requests/s)", "reqps", "sum by (route) (rate(http_requests_total[$__rate_interval]))", "{{route}}"),
    ("Errors", "percentunit", "route:http_errors:ratio_rate1m", "{{route}}"),
    ("Latency p95", "s", "histogram_quantile(0.95, sum by (le, route) (rate(http_request_duration_seconds_bucket[$__rate_interval])))", "{{route}}"),
    ("Saturation: host memory used", "percentunit", "1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes", "memory"),
]
print(json.dumps({
    "uid": "shop", "title": "Shop: golden signals", "refresh": "5s",
    "time": {"from": "now-5m", "to": "now"},
    "panels": [{
        "id": i + 1, "type": "timeseries", "title": title,
        "gridPos": {"x": 12 * (i % 2), "y": 8 * (i // 2), "w": 12, "h": 8},
        "datasource": {"type": "prometheus", "uid": "prom"},
        "fieldConfig": {"defaults": {"unit": unit, "min": 0}, "overrides": []},
        "targets": [{"refId": "A", "expr": expr, "legendFormat": legend}],
    } for i, (title, unit, expr, legend) in enumerate(panels)],
}, indent=2))
```

## 4. The Compose file

```yaml
# file: compose.yaml
name: mon6

services:
  shop:
    build: ./app
    image: mon6-shop:1

  load:                              # a pretend user
    image: alpine:3.22
    init: true
    command:
      - sh
      - -c
      - while true; do wget -qO- http://shop:8000/products; wget -qO- http://shop:8000/checkout; sleep 0.05; done >/dev/null 2>&1
    depends_on: [shop]

  node-exporter:
    image: prom/node-exporter:v1.10.2
    command: ["--path.rootfs=/host"]
    pid: host
    volumes: ["/:/host:ro"]

  prometheus:
    image: prom/prometheus:v3.8.0
    command:
      - --config.file=/etc/prometheus/prometheus.yml
      - --storage.tsdb.retention.time=7d
    volumes:
      - ./prometheus:/etc/prometheus:ro
      - prom-data:/prometheus
    ports: ["127.0.0.1:8370:9090"]

  grafana:
    image: grafana/grafana:12.3.0
    environment:
      GF_SECURITY_ADMIN_PASSWORD: ${GRAFANA_PASSWORD:?set it in .env}
      GF_ANALYTICS_REPORTING_ENABLED: "false"
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - ./grafana/dashboards:/var/lib/grafana/dashboards:ro
      - grafana-data:/var/lib/grafana
    ports: ["127.0.0.1:8371:3000"]

volumes:
  prom-data:
  grafana-data:
```

node-exporter reads the **host**, so it gets the host's file system read-only and the host's process list. It has no published port: only Prometheus needs it.

## 5. Start

```bash
mkdir -p grafana/dashboards
docker run --rm -v "$PWD/make_dashboard.py:/m.py:ro" python:3.13-alpine python /m.py > grafana/dashboards/shop.json
echo "GRAFANA_PASSWORD=$(openssl rand -hex 12)" > .env
docker compose up -d --build --quiet-pull >/dev/null 2>&1
curl -s -f --retry 30 --retry-connrefused --retry-delay 1 --retry-all-errors http://localhost:8370/-/ready
docker compose ps --format 'table {{.Service}}\t{{.State}}'
```

```text
Prometheus Server is Ready.
SERVICE         STATE
grafana         running
load            running
node-exporter   running
prometheus      running
shop            running
```

Give it some seconds of traffic, then ask Prometheus.

```bash
cat > q.sh <<'SH'
docker compose exec -T prometheus promtool query instant http://localhost:9090 "$1" | sed 's/ @\[.*//'
SH
for i in $(seq 60); do bash q.sh 'ALERTS{alertstate="firing"}' | grep -q RouteFailing && break; sleep 1; done
echo "-- targets";  bash q.sh 'up'
echo "-- errors";   bash q.sh 'route:http_errors:ratio_rate1m'
echo "-- p95";      bash q.sh 'histogram_quantile(0.95, sum by (le, route) (rate(http_request_duration_seconds_bucket[1m])))'
echo "-- alerts";   bash q.sh 'ALERTS'
```

```text
-- targets
up{instance="node-exporter:9100", job="node"} => 1
up{instance="shop:9000", job="shop"} => 1
-- errors
route:http_errors:ratio_rate1m{route="/products"} => 0
route:http_errors:ratio_rate1m{route="/checkout"} => 0.22448979591836737
-- p95
{route="/products"} => 0.04576388888888889
{route="/checkout"} => 0.26789473684210524
-- alerts
ALERTS{alertname="RouteFailing", alertstate="firing", route="/checkout", severity="page"} => 1
```

The numbers change a little each time. But the story is clear: **checkout** fails for about one request in five, and **products** is fine. An average over both routes would show only about 10 % and hide which route is broken.

Check that Grafana has the dashboard, and then open it: `http://localhost:8371/d/shop`, user `admin`, password from `.env`.

```bash
. ./.env
curl -s --retry 60 --retry-connrefused --retry-delay 1 --retry-all-errors -o /dev/null http://localhost:8371/api/health
curl -s -u "admin:$GRAFANA_PASSWORD" 'http://localhost:8371/api/search?query=golden' | grep -o '"title":"[^"]*"'
```

```text
"title":"Shop: golden signals"
```

## 6. Break it and look

```bash
docker compose stop -t 1 shop >/dev/null 2>&1
for i in $(seq 20); do bash q.sh 'up{job="shop"}' | grep -q '=> 0' && break; sleep 1; done
bash q.sh 'up{job="shop"}'
docker compose start shop >/dev/null 2>&1
```

```text
up{instance="shop:9000", job="shop"} => 0
```

Things to try yourself:

1. Change the checkout error share to `0`, run `docker compose up -d --build shop`, and watch the alert end.
2. Add a rule `up == 0`, and reload with `docker compose kill -s HUP prometheus`.
3. Stop only `load`. What happens to the error ratio? (Traffic becomes 0, 0 / 0 is `NaN`, and the alert does **not** fire. So also alert on missing traffic.)

## What is missing for production

| Here | Production |
|---|---|
| One Prometheus, local disk | Two servers, or long-term storage |
| Alerts only visible in the UI | **Alertmanager** with real receivers |
| Password in `.env` | Secret manager, single sign-on |
| Runs next to the app | On another machine, plus a check from outside |

## Clean up

```bash
docker compose down -v --rmi local >/dev/null 2>&1
docker image rm mon6-shop:1 >/dev/null 2>&1 || true
docker compose ps -aq | wc -l | tr -d ' '
```

---

← [Grafana](05-grafana.md) | [Section overview](README.md) · [Quick view](notes.md) | [kube-prometheus-stack with Helm](07-kube-prometheus-stack.md) →
