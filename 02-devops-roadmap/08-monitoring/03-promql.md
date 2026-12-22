# PromQL

> Part of **Monitoring** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Practice data with known answers

PromQL is easier when you know what the answer should be. So we **make** one hour of data and load it into Prometheus. The service has two instances:

| Instance | Good requests | Errors | Note |
|---|---|---|---|
| `api-1` | 10 per second | 0.1 per second | Healthy |
| `api-2` | 10 per second | 1 per second | Has a problem, and **restarted** in the middle |

```python
# file: make_data.py
END = 1797768000              # 2026-12-20 12:00:00 UTC
STEP, N = 15, 241             # a sample every 15 s, for 1 hour
T0 = END - STEP * (N - 1)
restart = 120                 # api-2 restarts at this sample

def out(name, labels, value, i):
    text = ",".join(f'{k}="{v}"' for k, v in labels.items())
    print(f"{name}{{{text}}} {value:g} {T0 + i * STEP}")

print("# TYPE http_requests counter")
for inst, errors in (("api-1", 0.1), ("api-2", 1.0)):
    for status, per_sec in (("200", 10), ("500", errors)):
        for i in range(N):
            n = i - restart if inst == "api-2" and i >= restart else i
            out("http_requests_total", {"job": "api", "instance": inst, "status": status}, round(n * STEP * per_sec, 3), i)

# Of every 100 requests: 60 under 0.1 s, 90 under 0.3 s, 98 under 1 s
print("# TYPE http_request_duration_seconds histogram")
for i in range(N):
    total = i * STEP * 10
    for le, share in (("0.1", 0.60), ("0.3", 0.90), ("1.0", 0.98), ("+Inf", 1.0)):
        out("http_request_duration_seconds_bucket", {"job": "api", "le": le}, round(total * share), i)
    out("http_request_duration_seconds_count", {"job": "api"}, total, i)
    out("http_request_duration_seconds_sum", {"job": "api"}, round(total * 0.18), i)

print("# TYPE queue_length gauge")
for i in range(N):
    out("queue_length", {"job": "worker"}, 5 + i % 20, i)

print("# TYPE disk_free_bytes gauge")
for i in range(N):
    out("disk_free_bytes", {"job": "node"}, 10e9 - i * STEP * 1e6, i)   # loses 1 MB per second
print("# EOF")
```

```bash
docker run --rm -v "$PWD/make_data.py:/m.py:ro" python:3.13-alpine python /m.py > data.txt
wc -l < data.txt
docker volume create mon3-data >/dev/null
docker run --rm --entrypoint promtool -v "$PWD/data.txt:/data.txt:ro" -v mon3-data:/prometheus \
  prom/prometheus:v3.8.0 tsdb create-blocks-from openmetrics /data.txt /prometheus >/dev/null
docker run -d --name mon3-prom -v mon3-data:/prometheus prom/prometheus:v3.8.0 \
  --config.file=/etc/prometheus/prometheus.yml --storage.tsdb.path=/prometheus \
  --storage.tsdb.retention.time=10y >/dev/null
cat > q.sh <<'SH'
docker exec mon3-prom promtool query instant --time=1797768000 http://localhost:9090 "$1" | sed 's/ @\[.*//'
SH
for i in $(seq 30); do docker exec mon3-prom wget -qO- http://localhost:9090/-/ready >/dev/null 2>&1 && break; sleep 1; done
bash q.sh 'count(http_requests_total)'
```

```text
2897
{} => 4
```

`q.sh` asks at a fixed time, the end of our hour. In real life you leave out `--time` and get "now". The `sed` only hides the timestamp.

## 1. Select series

```bash
bash q.sh 'http_requests_total{instance="api-1"}'
```

```text
http_requests_total{instance="api-1", job="api", status="200"} => 36000
http_requests_total{instance="api-1", job="api", status="500"} => 360
```

| Matcher | Meaning |
|---|---|
| `status="500"` | Equal |
| `status!="200"` | Not equal |
| `status=~"5.."` | Matches the regular expression (the whole value) |
| `status!~"2..\|3.."` | Does not match |

An **instant vector** is one value per series. Add a time in brackets and you get a **range vector**: all samples of the last 5 minutes, `http_requests_total[5m]`. You can't draw a range vector. You feed it to a function such as `rate`.

## 2. rate: from a counter to "per second"

```bash
bash q.sh 'rate(http_requests_total[5m])'
```

```text
{instance="api-1", job="api", status="200"} => 9.999999999999998
{instance="api-1", job="api", status="500"} => 0.09999999999999999
{instance="api-2", job="api", status="200"} => 9.999999999999998
{instance="api-2", job="api", status="500"} => 0.9999999999999999
```

These are the numbers from the table (9.999… is 10; computers store decimals like this). `rate` also understands the **restart** of api-2. Compare over the full hour:

```bash
echo "last value minus first value (wrong):"
bash q.sh 'http_requests_total{instance="api-2",status="200"} - http_requests_total{instance="api-2",status="200"} offset 59m'
echo "increase (right):"
bash q.sh 'increase(http_requests_total{instance="api-2",status="200"}[59m])'
```

```text
last value minus first value (wrong):
{instance="api-2", job="api", status="200"} => 17400
increase (right):
{instance="api-2", job="api", status="200"} => 35249.36170212766
```

At 10 per second, 59 minutes is 35,400 requests. The simple subtraction is far off, because the counter went back to 0. `increase` noticed the reset. The small missing part is real: requests between the last scrape and the restart were never seen by Prometheus.

| Function | Gives | Use |
|---|---|---|
| `rate(x[5m])` | Average per second over the window | Graphs and alerts |
| `irate(x[5m])` | From the last two samples only | Zooming into fast peaks |
| `increase(x[1h])` | Total growth in the window | "How many in the last hour?" |

- The window must hold several samples. Rule: at least **4 × the scrape interval**. In Grafana use `$__rate_interval`.
- `increase` can give broken numbers such as 9.7, because it estimates the edges of the window.
- **First `rate`, then `sum`.** Never `rate(sum(...))`: the sum hides the resets.

## 3. Aggregate

```bash
echo "all:";         bash q.sh 'sum(rate(http_requests_total[5m]))'
echo "by instance:"; bash q.sh 'sum by (instance) (rate(http_requests_total[5m]))'
```

```text
all:
{} => 21.099999999999998
by instance:
{instance="api-1"} => 10.099999999999998
{instance="api-2"} => 10.999999999999998
```

`sum by (x)` keeps only label `x`. `sum without (x)` removes only `x`. Others: `avg`, `max`, `min`, `count`, `topk(3, ...)`.

## 4. Error rate in percent

```bash
bash q.sh '100 * sum by (instance) (rate(http_requests_total{status=~"5.."}[5m]))
       / sum by (instance) (rate(http_requests_total[5m]))'
```

```text
{instance="api-1"} => 0.9900990099009903
{instance="api-2"} => 9.090909090909092
```

About 1 % and 9 %. The bad instance is visible at once.

In a division, both sides must have the **same labels**, or Prometheus finds no pairs and the result is **empty**. That is why both sides have `by (instance)`.

## 5. Percentiles from a histogram

```bash
bash q.sh 'histogram_quantile(0.50, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))'
bash q.sh 'histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))'
```

```text
{} => 0.08333333333333333
{} => 0.7374999999999993
```

The label **`le`** ("less or equal") must stay in the `sum`, or the function can't work. The answer is an **estimate**: Prometheus knows only that the value is between 0.3 and 1.0 and draws a straight line there. Put bucket borders near your goal, for example one at 0.3 when your SLO says 300 ms.

With good bucket borders, the SLO question needs no estimate:

```bash
bash q.sh 'sum(rate(http_request_duration_seconds_bucket{le="0.3"}[5m])) / sum(rate(http_request_duration_seconds_count[5m]))'
```

```text
{} => 0.9
```

So 90 % of requests are faster than 300 ms.

**Never average percentiles** of several instances. Sum the buckets first, then take the quantile.

With a **native** histogram it is shorter, with no `_bucket` and no `le`: `histogram_quantile(0.95, sum(rate(http_request_duration_seconds[5m])))`.

## 6. Gauges

```bash
echo "now:";            bash q.sh 'queue_length'
echo "max in 5 min:";   bash q.sh 'max_over_time(queue_length[5m])'
echo "disk in 4 h, GB:"; bash q.sh 'predict_linear(disk_free_bytes[30m], 4*3600) / 1e9'
```

```text
now:
queue_length{job="worker"} => 5
max in 5 min:
{job="worker"} => 24
disk in 4 h, GB:
{job="node"} => -8
```

`predict_linear` draws a line into the future. A **negative** number means that the disk will be full before then. This makes a much better alert than "disk 80 % full".

## 7. Compare and join

| Query | Meaning |
|---|---|
| `up == 0` | Only the series with value 0. This is a **filter**, not true/false |
| `x > bool 5` | Gives 1 or 0 |
| `rate(x[5m]) / rate(x[5m] offset 1w)` | Compared with last week |
| `absent(up{job="api"})` | 1 when the series does **not exist** at all |
| `a and b`, `a or b`, `a unless b` | Set operations on series |
| `a * on (instance) group_left (version) app_info` | Add a label from another metric |

## Recording rules

A heavy query that many dashboards use can be calculated in advance and saved as a new metric:

```yaml
groups:
  - name: api
    interval: 30s
    rules:
      - record: instance:http_requests:rate5m
        expr: sum by (instance) (rate(http_requests_total[5m]))
```

## Queries to know by heart

```text
Traffic      sum(rate(http_requests_total[5m]))
Errors       sum(rate(http_requests_total{status=~"5.."}[5m])) / sum(rate(http_requests_total[5m]))
Latency      histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))
CPU %        100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))
Memory %     100 * (1 - node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
Disk %       100 * (1 - node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"})
Target down  up == 0
```

## Common mistakes

- `rate` on a gauge, or a raw counter on a graph.
- A window that is too short: `rate(x[15s])` with a 15 s scrape gives nothing.
- Forgetting `le` in `sum by (...)`.
- An empty result read as "zero errors". If the 5xx series has never existed, the division gives **nothing**, not 0. Start such counters at 0 in the app.

## Clean up

```bash
docker rm -f mon3-prom >/dev/null
docker volume rm mon3-data
```

---

← [Prometheus](02-prometheus.md) | [Section overview](README.md) · [Quick view](notes.md) | [Alerting](04-alerting.md) →
