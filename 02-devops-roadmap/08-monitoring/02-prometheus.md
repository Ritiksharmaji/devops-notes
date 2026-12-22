# Prometheus

> Part of **Monitoring** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## What it is

**Prometheus** collects **metrics** and stores them as time series. It has its own query language (**PromQL**) and evaluates alert rules. It is open source, part of the CNCF, and the standard in the Kubernetes world.

```text
   your app  /metrics  <---+
   node-exporter /metrics <-+--- scrape every 15 s --- Prometheus --- rules --> Alertmanager --> Slack, pager
   postgres-exporter     <--+                          (own database)
                                                          ^
                                                          | PromQL
                                                       Grafana
```

## Pull, not push

Most tools wait until the app **sends** data. Prometheus goes and **fetches** it: an HTTP GET to `/metrics` on each **target**, every few seconds. This is a **scrape**.

| Pull is good because | Pull is awkward when |
|---|---|
| Prometheus knows at once that a target is down (`up == 0`) | The job lives only 5 seconds → use the **Pushgateway** |
| The app doesn't need to know where monitoring lives | The target is behind a firewall or NAT |
| You can open `/metrics` in a browser and look | |

## The metrics format

It is plain text. We write a small app **without any library**, so you see that there is no magic.

```python
# file: app.py
import time
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

START = time.time()
requests = {"200": 0, "500": 0}

class App(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/metrics":
            lines = [
                "# HELP shop_requests_total Requests handled.",
                "# TYPE shop_requests_total counter",
                *[f'shop_requests_total{{status="{s}"}} {n}' for s, n in requests.items()],
                "# HELP shop_uptime_seconds Seconds since start.",
                "# TYPE shop_uptime_seconds gauge",
                f"shop_uptime_seconds {time.time() - START:.1f}",
            ]
            self.answer(200, "\n".join(lines) + "\n")
        else:
            status = 500 if self.path == "/fail" else 200
            requests[str(status)] += 1
            self.answer(status, "hello\n")

    def answer(self, code, text):
        self.send_response(code)
        self.send_header("Content-Type", "text/plain; version=0.0.4")
        self.end_headers()
        self.wfile.write(text.encode())

    def log_message(self, *args):
        pass

ThreadingHTTPServer(("0.0.0.0", 8000), App).serve_forever()
```

```bash
docker network create mon2-net >/dev/null
docker run -d --name mon2-app --network mon2-net -p 127.0.0.1:8361:8000 \
  -v "$PWD/app.py:/app.py:ro" python:3.13-alpine python -u /app.py >/dev/null
try() { curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors "$@"; }
try http://localhost:8361/
for i in 1 2 3; do curl -s http://localhost:8361/ >/dev/null; done
curl -s http://localhost:8361/fail >/dev/null
curl -s http://localhost:8361/metrics
```

```text
hello
# HELP shop_requests_total Requests handled.
# TYPE shop_requests_total counter
shop_requests_total{status="200"} 4
shop_requests_total{status="500"} 1
# HELP shop_uptime_seconds Seconds since start.
# TYPE shop_uptime_seconds gauge
shop_uptime_seconds 0.8
```

One line is one **time series**:

```text
shop_requests_total{status="200"}  4
|                  |               |
metric name        labels          value
```

A different label value is a **different series**.

## Configuration

```yaml
# file: prometheus.yml
global:
  scrape_interval: 2s        # only for this demo; 15s to 60s is normal

scrape_configs:
  - job_name: prometheus
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: shop
    static_configs:
      - targets: ["mon2-app:8000", "mon2-ghost:8000"]
        labels:
          env: demo
```

`mon2-ghost` does not exist. We want to see how a dead target looks.

```bash
docker run --rm --entrypoint promtool -v "$PWD/prometheus.yml:/p.yml:ro" prom/prometheus:v3.8.0 check config /p.yml
docker run -d --name mon2-prom --network mon2-net -p 127.0.0.1:8360:9090 \
  -v "$PWD/prometheus.yml:/etc/prometheus/prometheus.yml:ro" prom/prometheus:v3.8.0 >/dev/null
curl -s --retry 15 --retry-connrefused --retry-delay 1 --retry-all-errors -f http://localhost:8360/-/ready
```

```text
Checking /p.yml
 SUCCESS: /p.yml is valid prometheus config file syntax

Prometheus Server is Ready.
```

Prometheus adds two labels to every series: **`job`** (from the config) and **`instance`** (host and port). It also makes a metric **`up`** for each target: 1 = the scrape worked, 0 = it failed.

```bash
cat > q.sh <<'SH'
docker exec mon2-prom promtool query instant http://localhost:9090 "$1"
SH
for i in $(seq 20); do [ "$(bash q.sh 'up' | wc -l)" -ge 3 ] && break; sleep 1; done
bash q.sh 'up'
bash q.sh 'shop_requests_total'
```

```text
up{env="demo", instance="mon2-ghost:8000", job="shop"} => 0 @[1797956185.667]
up{instance="localhost:9090", job="prometheus"} => 1 @[1797956185.667]
up{env="demo", instance="mon2-app:8000", job="shop"} => 1 @[1797956185.667]
shop_requests_total{env="demo", instance="mon2-app:8000", job="shop", status="200"} => 4 @[1797956185.81]
shop_requests_total{env="demo", instance="mon2-app:8000", job="shop", status="500"} => 1 @[1797956185.81]
```

The number after `@` is the time of the answer. The web UI at `http://localhost:8360` shows the same data: **Query** for PromQL, **Status → Target health** for the targets.

## Metric types

| Type | Behaviour | Example | How to query |
|---|---|---|---|
| **Counter** | Only goes up; back to 0 at restart | `http_requests_total` | `rate(...)`, never the raw value |
| **Gauge** | Goes up and down | Memory, queue length | The value itself, `avg_over_time` |
| **Histogram** | Counts values into buckets | Request duration | `histogram_quantile(...)` |
| **Summary** | Percentiles calculated in the app | Older apps | Read it; you **can't** combine several instances |

A **classic histogram** has fixed buckets, each its own series:

```text
http_request_duration_seconds_bucket{le="0.1"}   80     80 requests took 0.1 s or less
http_request_duration_seconds_bucket{le="0.5"}   95     95 took 0.5 s or less (includes the 80)
http_request_duration_seconds_bucket{le="+Inf"} 100     all
http_request_duration_seconds_sum                21.4
http_request_duration_seconds_count             100
```

The newer **native histograms** choose the buckets by themselves and are cheaper. The Prometheus documentation now says to prefer them where your client library supports them. Most existing apps and dashboards still use the classic kind, so learn that first.

## Exporters

An **exporter** translates for software that has no `/metrics`.

| Exporter | For |
|---|---|
| **node-exporter** | Linux host: CPU, memory, disk, network |
| **cAdvisor** | Containers (built into the kubelet) |
| **kube-state-metrics** | Kubernetes objects: wanted and ready replicas |
| **postgres_exporter**, **redis_exporter** | Databases |
| **blackbox_exporter** | Checks from outside: HTTP, TCP, DNS, certificate age |

For your own code, use a **client library** (`prom-client` for Node, Micrometer for Spring Boot) instead of building text by hand.

## Naming and labels

- Use base units: `_seconds`, `_bytes`. Counters end in `_total`.
- Good labels have **few** values: `method`, `status`, `route`.
- **Never** use a user ID, e-mail, order ID or full URL as a label. Each value makes a new series in memory: 100,000 users = 100,000 series **per metric**. This is a **cardinality explosion**, the usual way to kill a Prometheus server. Such details belong in logs.

See how many series you have, and which metric is the biggest:

```bash
bash q.sh 'topk(3, count by (__name__) ({__name__=~".+"}))'
```

```text
prometheus_http_requests_total => 58 @[1797956294.312]
prometheus_http_request_duration_seconds_bucket => 20 @[1797956294.312]
prometheus_http_response_size_bytes_bucket => 18 @[1797956294.312]
```

## Finding targets

`static_configs` is fine for a few servers. In a cloud, targets come and go, so use **service discovery**: `kubernetes_sd_configs`, `ec2_sd_configs`, or `file_sd_configs` (a JSON or YAML file that another tool writes). **Relabeling** rules (`relabel_configs`) then keep, drop or rename what was found.

## Storage

- Data is on local disk, **15 days** by default. Change it with `--storage.tsdb.retention.time=30d`.
- One server is not a cluster. For high availability, run **two** equal servers.
- For years of data or many clusters, send it on with `remote_write` to **Mimir**, **Thanos**, **VictoriaMetrics** or Amazon Managed Service for Prometheus.
- New minor versions come about every six weeks. For less work there are **LTS** versions, supported for about a year.

## Security

Prometheus has **no login by default**. Don't publish port 9090 or your `/metrics` to the internet. Here we used `127.0.0.1:`. On a server, put it in a private network or behind a proxy with a login.

## Common mistakes

- Pushing everything through the Pushgateway. It is only for short batch jobs; it remembers old values for ever.
- Looking at a raw counter and wondering why it "only grows".
- Using Prometheus for billing. Scrapes can be missed, so numbers are very good but not exact.
- Forgetting that `localhost` in the config means the Prometheus container itself.

## Clean up

```bash
docker rm -fv mon2-app mon2-prom >/dev/null
docker network rm mon2-net
```

---

← [Monitoring and observability](01-monitoring-and-observability.md) | [Section overview](README.md) · [Quick view](notes.md) | [PromQL](03-promql.md) →
