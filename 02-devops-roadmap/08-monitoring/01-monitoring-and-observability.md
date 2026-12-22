# Monitoring and observability

> Part of **Monitoring** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Why

Without monitoring, your users are the alarm system. They find the problem first, and most of them don't tell you, they leave.

| | Monitoring | Observability |
|---|---|---|
| Question | "Is the known thing broken?" | "**Why** is it broken, even in a way I never thought of?" |
| How | Dashboards and alerts on chosen numbers | Rich data that you can cut in any way |
| Example | CPU above 90 % → alert | "Slow only for Android users with a coupon. Why?" |

Monitoring tells you **that** something is wrong. Observability helps you find **why**. You need both.

## The three signals

| Signal | What it is | Good at | Weak at | Cost |
|---|---|---|---|---|
| **Metrics** | Numbers over time: `requests = 5120` | Alerts, trends, cheap for years | No detail about one request | Low |
| **Logs** | Text or JSON about one event | Exact detail, error messages | Slow and costly in big amounts | High |
| **Traces** | The path of **one** request through all services, with times | Finding the slow service | Needs work in every service; usually sampled | Medium |

They work as a chain:

```text
metric  "error rate is 5 %"          -> something is wrong
trace   "checkout calls payment, payment waits 4 s for the DB"   -> where
log     "too many connections for role shop"                    -> why
```

Put the same **trace ID** in the logs, and you can jump from one to the other. A fourth signal, **profiles** (which function burns the CPU), is on its way into the same tools.

## What to measure

You could collect 10,000 metrics. Start with one of these short lists.

**The four golden signals** (from Google's SRE book), for anything that serves users:

| Signal | Question | Example |
|---|---|---|
| **Latency** | How long does a request take? | p95 = 320 ms. Measure failed requests separately |
| **Traffic** | How much is asked of us? | 450 requests per second |
| **Errors** | How many fail? | 0.4 % answer 5xx |
| **Saturation** | How full are we? | DB connections 85 of 100 |

**RED** for services: **R**ate, **E**rrors, **D**uration. It is the golden signals without saturation.
**USE** for resources (CPU, disk, pool): **U**tilization, **S**aturation, **E**rrors.

### Average is a lie

Ten requests: nine take 100 ms and one takes 5 seconds.

```bash
printf '%s\n' 100 100 100 100 100 100 100 100 100 5000 > ms.txt
awk '{s+=$1} END {print "average:", s/NR, "ms"}' ms.txt
sort -n ms.txt | awk '{a[NR]=$1} END {print "median (p50):", a[int(NR*0.5)], "ms"; print "p99:", a[int(NR*0.99+0.999)], "ms"}'
```

```text
average: 590 ms
median (p50): 100 ms
p99: 5000 ms
```

Nobody had a 590 ms request. The **median** shows the normal user, and **p95 / p99** show the unlucky ones. Always use percentiles for latency.

## SLI, SLO, SLA and the error budget

| Term | Meaning | Example |
|---|---|---|
| **SLI** (indicator) | What you measure | Share of requests that answer without 5xx in under 300 ms |
| **SLO** (objective) | Your own goal | 99.9 % over 30 days |
| **SLA** (agreement) | A promise in a contract, with a penalty | 99.5 %, or the customer gets money back |

The SLA is **looser** than the SLO, so that you notice trouble before it costs money.

**The error budget** is what the SLO leaves over: 100 % − 99.9 % = 0.1 % may fail.

```bash
for slo in 99 99.5 99.9 99.95 99.99; do
  awk -v s=$slo 'BEGIN {m=(100-s)/100*30*24*60; printf "%-6s%% -> %7.1f minutes in 30 days\n", s, m}'
done
```

```text
99    % ->   432.0 minutes in 30 days
99.5  % ->   216.0 minutes in 30 days
99.9  % ->    43.2 minutes in 30 days
99.95 % ->    21.6 minutes in 30 days
99.99 % ->     4.3 minutes in 30 days
```

What the budget is for:

- **Budget left?** Ship features, take risks.
- **Budget used up?** Stop risky releases and work on stability.

So developers who want speed and operations who want calm look at the **same number**. 100 % is the wrong goal: it costs a fortune, and the user's own Wi-Fi fails more often than that.

**Burn rate** says how fast you use the budget. Burn rate 1 uses it up in exactly 30 days. At 14.4, one hour eats 2 % of the month's budget: wake somebody up.

```bash
awk 'BEGIN {err=0.0144; budget=0.001; r=err/budget; printf "burn rate %.1f, budget gone in %.1f days\n", r, 30/r}'
```

```text
burn rate 14.4, budget gone in 2.1 days
```

## Good alerts

1. **Alert on symptoms, not causes.** "Users get errors" wakes a person. "CPU is 90 %" does not, if everything still works.
2. **Every page needs an action.** If nobody has to do anything now, make it a ticket or a dashboard.
3. **Link a runbook**: what it means, what to check, how to fix.
4. **Wait a little** (`for: 5m`), so that a short peak does not page anyone.
5. **Delete noisy alerts.** After ten false alarms people ignore the real one. This is **alert fatigue**.

## Whitebox and blackbox

| | Whitebox | Blackbox |
|---|---|---|
| View | From inside: the app's own metrics | From outside, like a user |
| Finds | Early signs, reasons | DNS errors, expired certificates, a dead load balancer |
| Tools | Prometheus client libraries | Blackbox exporter, CloudWatch Synthetics, uptime services |

You need at least one check from **outside** your own network. A monitoring system that dies together with the app reports nothing.

## The tool map

| Job | Open source | Hosted |
|---|---|---|
| Metrics | **Prometheus**, VictoriaMetrics, Mimir | CloudWatch, Datadog |
| Dashboards | **Grafana** | Grafana Cloud, Datadog |
| Logs | Loki, OpenSearch, Elasticsearch | CloudWatch Logs, Splunk |
| Traces | Jaeger, Tempo | AWS X-Ray, Honeycomb |
| Collecting all three | **OpenTelemetry** | OpenTelemetry too |
| Paging people | Alertmanager | PagerDuty, Grafana Cloud |

For the AWS side see [AWS monitoring](../../05-aws/13-monitoring/README.md).

## Common mistakes

- Watching servers but not users.
- Averages for latency.
- Dashboards with 60 panels that nobody can read at 3 a.m.
- An SLO of 100 %.
- Adding monitoring after the first big outage.

---

[Section overview](README.md) · [Quick view](notes.md) | [Prometheus](02-prometheus.md) →
