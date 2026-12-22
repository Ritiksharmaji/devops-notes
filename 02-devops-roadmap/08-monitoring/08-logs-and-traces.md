# Logs and traces (my addition)

> Part of **Monitoring** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Part 1: logs

### Write logs that a machine can read

```text
bad :  Payment failed for order 812 after 3 tries!!
good:  {"time":"...","level":"error","msg":"payment failed","order_id":812,"tries":3,"trace_id":"4bf9..."}
```

This is **structured logging**: one JSON object per line. Then you can filter by field, instead of writing a new regular expression for each question.

```bash
cat > app.log <<'LOG'
{"time":"2026-12-20T12:00:01Z","level":"info","service":"api","msg":"request","route":"/checkout","ms":84,"trace_id":"aaa1"}
{"time":"2026-12-20T12:00:02Z","level":"error","service":"payment","msg":"db timeout","ms":4000,"trace_id":"bbb2"}
{"time":"2026-12-20T12:00:02Z","level":"error","service":"api","msg":"request","route":"/checkout","ms":4021,"trace_id":"bbb2"}
{"time":"2026-12-20T12:00:03Z","level":"info","service":"api","msg":"request","route":"/products","ms":19,"trace_id":"ccc3"}
LOG
echo "slow requests:"
jq -r 'select(.ms > 1000 and .route) | "\(.route) \(.ms) ms trace=\(.trace_id)"' app.log
echo "everything about that request:"
jq -r 'select(.trace_id == "bbb2") | "\(.service): \(.msg)"' app.log
```

```text
slow requests:
/checkout 4021 ms trace=bbb2
everything about that request:
payment: db timeout
api: request
```

The **trace ID** joined the two services: checkout was slow, because payment waited for its database.

Rules for logs:

1. In containers, write to **stdout**. Not to files inside the container. The platform collects it.
2. Use levels: `error` = a person should look at some time, `warn`, `info` = normal events, `debug` = off in production.
3. **Never** log passwords, tokens, card numbers or whole request bodies.
4. Set a **retention** time. Logs are often the biggest part of a monitoring bill.
5. Good libraries: **pino** for Node, Logback with a JSON encoder for Java, `log/slog` for Go.

### The path of a log line

```text
app --> stdout --> container runtime (file on the node) --> collector --> storage --> search UI
                                                 Alloy, Fluent Bit,    Loki,         Grafana,
                                                 OTel Collector        OpenSearch    Dashboards
```

### Loki or Elasticsearch / OpenSearch?

| | **Loki** | **Elasticsearch / OpenSearch** |
|---|---|---|
| Indexes | Only the **labels** (`app`, `namespace`) | **Every word** of the text |
| Storage | Cheap: compressed pieces in S3 | Bigger and more expensive |
| Search | Fast by label, then reads through the text | Fast for any word |
| UI | Grafana | Kibana / OpenSearch Dashboards |
| Query language | LogQL (similar to PromQL) | Query DSL, KQL, SQL and others |
| Good for | "Show me the logs of this pod at 12:00" | Free search, analysis, security teams |
| Effort to run | Smaller | Bigger: memory, shards, index rules |

**ELK** = **E**lasticsearch + **L**ogstash (or Beats) + **K**ibana. With Fluentd or Fluent Bit it is called EFK.

A short history that interviewers like: in 2021 Elastic left the Apache 2.0 licence, and AWS started the fork **OpenSearch**, which stays Apache 2.0. In 2024 Elastic added AGPLv3 as one more choice, so the free part of the source is open source again. The two products have grown apart since then.

LogQL examples:

```text
{app="api", namespace="shop"} |= "timeout"                     lines with this text
{app="api"} | json | ms > 1000                                 parse JSON, then filter a field
sum by (app) (count_over_time({namespace="shop"} | json | level="error" [5m]))    a metric from logs
```

As in Prometheus, **labels must have few values**. Don't make `trace_id` or `user_id` a Loki label; keep them in the line.

**Promtail is finished.** Many Loki tutorials use it as the collector, but it reached its end of life on 2 March 2026. Use **Grafana Alloy** or the OpenTelemetry Collector.

On AWS, the simple choice is CloudWatch Logs. See [AWS monitoring](../../05-aws/13-monitoring/README.md).

## Part 2: traces

A **trace** is the story of one request. It is made of **spans**: one span is one piece of work, with a start, an end and a parent.

```text
trace 4bf92f35...                                   0 ms                              420 ms
GET /checkout        api        |==============================================|
  POST /pay          payment         |=================================|
    SELECT orders    postgres          |============================|      <- here is the time
  POST /mail         mailer                                             |===|
```

One look, and you know where the 420 ms went.

### How services stay in one trace

The caller sends an HTTP header, and the next service continues the same trace. This is **context propagation**. The W3C standard header is `traceparent`:

```bash
new_id() { openssl rand -hex "$1"; }
trace=$(new_id 16)
header="00-$trace-$(new_id 8)-01"
echo "$header" | awk -F- '{print "version:", $1; print "trace id length:", length($2); print "parent span length:", length($3); print "sampled:", $4}'

child="00-$(echo "$header" | cut -d- -f2)-$(new_id 8)-01"      # what the next service sends on
[ "$(echo "$child" | cut -d- -f2)" = "$trace" ] && echo "same trace, new span"
```

```text
version: 00
trace id length: 32
parent span length: 16
sampled: 01
same trace, new span
```

If one service in the middle does not pass the header on, the trace breaks into two. Queues need it too: put the header into the message attributes.

### Sampling

Keeping every trace costs too much.

| | Head sampling | Tail sampling |
|---|---|---|
| Decides | At the start of the request | After the trace is complete |
| Example | Keep 5 % | Keep all errors and slow ones, plus 1 % of the rest |
| Cost | Cheap, simple | A collector must hold all spans for a while |

## Part 3: OpenTelemetry

Before, each vendor had its own library, and changing the vendor meant changing the code. **OpenTelemetry (OTel)** is the common standard from the CNCF:

| Part | What it is |
|---|---|
| **API and SDKs** | Libraries for Java, Node, Python, Go and more |
| **Auto-instrumentation** | Traces for HTTP, SQL and so on, without changing your code |
| **OTLP** | The protocol (port **4317** for gRPC, **4318** for HTTP) |
| **Semantic conventions** | Common names, such as `http.request.method` |
| **Collector** | A program that receives, changes and forwards data |

OTel **does not store or show** anything. You still need a backend: Jaeger or Tempo for traces, Prometheus for metrics, Loki for logs, or a vendor.

```text
 api (Node)     --+                       +--> Tempo / Jaeger   traces
 payment (Java) --+--OTLP--> Collector ---+--> Prometheus       metrics
 mailer (Go)    --+                       +--> Loki             logs
```

The Collector in the middle means: the apps know one address, and you change the backend in one file.

```yaml
# collector.yaml
receivers:
  otlp:
    protocols:
      grpc: { endpoint: 0.0.0.0:4317 }
      http: { endpoint: 0.0.0.0:4318 }
processors:
  memory_limiter: { check_interval: 1s, limit_mib: 400 }
  batch: {}
exporters:
  otlp/tempo:
    endpoint: tempo:4317
    tls: { insecure: true }          # only inside a private network
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlp/tempo]
```

A Node app without code changes:

```bash
# no-run  (needs Node, npm and a collector)
npm install @opentelemetry/api @opentelemetry/auto-instrumentations-node
export OTEL_SERVICE_NAME=api
export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
export NODE_OPTIONS="--require @opentelemetry/auto-instrumentations-node/register"
node server.js
```

For Java, download the agent jar and start with `java -javaagent:opentelemetry-javaagent.jar -jar app.jar`.

Prometheus can also receive OTLP metrics directly when you start it with `--web.enable-otlp-receiver`. It is off by default, because Prometheus has no login.

I did not run Loki, the Collector or the instrumented apps; their images and tools are not in my test setup.

## In what order to start

1. Metrics and one outside check, with 3–5 good alerts.
2. JSON logs in one central place, with a request ID.
3. Traces, when you have more than two or three services that call each other.

A single monolith with a database seldom needs tracing on day one.

## Common mistakes

- Logging every request body "for debugging". It is expensive, and a privacy problem.
- Logs without time zone. Use UTC and ISO 8601.
- Traces without the ID in the logs, so the two can't be joined.
- Building new services on a vendor library when OTel does the same.
- An OTLP port that is open to the internet.

---

← [kube-prometheus-stack with Helm](07-kube-prometheus-stack.md) | [Section overview](README.md) · [Quick view](notes.md)
