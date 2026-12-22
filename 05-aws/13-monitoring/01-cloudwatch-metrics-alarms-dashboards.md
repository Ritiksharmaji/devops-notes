# CloudWatch: metrics, alarms and dashboards

> Part of **Monitoring** (GeeksforGeeks AWS tutorial, section 13). Notes are in my own words.

## What it is

**Amazon CloudWatch** answers "how is my system doing?" for almost every AWS service.

| Part | Question | Example |
|---|---|---|
| **Metrics** | How much? | CPU 85%, 12 errors per minute |
| **Logs** | What exactly happened? | The stack trace of one error ([next topic](02-cloudwatch-logs-and-agent.md)) |
| **Alarms** | Should somebody act? | Mail when errors > 5 for 3 minutes |
| **Dashboards** | Show it on one page | Requests, errors, CPU, queue length |
| **Traces** (X-Ray, Application Signals) | Where is the time lost? | 900 ms of 1 s in the database |

*CloudWatch Events* is now called **EventBridge**; see [application services](../08-application-services/README.md). *CloudWatch Evidently* (feature flags) was shut down in October 2025. Since 2026 there is also **CloudWatch Omni**, a separate web interface with SQL and PromQL queries and an AI assistant over the same data. Learn the classic parts first.

## Metrics

A metric is a series of numbers over time. It is identified by:

```
namespace  +  metric name     +  dimensions
AWS/EC2       CPUUtilization     InstanceId=i-0123456789abcdef0
```

Other **dimensions** = another metric. If you ask without the right dimension, you get an empty answer, not an error.

| Word | Meaning |
|---|---|
| **Period** | Length of one point, for example 300 seconds |
| **Statistic** | How values in a period become one: `Average`, `Sum`, `Minimum`, `Maximum`, `SampleCount`, `p99` |
| **Resolution** | Standard = 1 minute; high = down to 1 second (custom metrics) |

**Average hides problems.** For response time use **p95** or **p99**: "99% of the requests were faster than this". For counts (errors, requests) use `Sum`.

### How long are they kept?

| Points of | Kept for |
|---|---|
| Under 60 seconds | 3 hours |
| 1 minute | 15 days |
| 5 minutes | 63 days |
| 1 hour | 455 days (15 months) |

Old points are combined into longer periods. You can't delete a metric; it disappears by itself.

### What EC2 sends, and what not

- By default every **5 minutes** (status checks every minute). **Detailed monitoring** = every minute, with a charge.
- Included: CPU, network, disk operations of instance store, status checks, CPU credits.
- **Not included: memory and free disk space.** AWS can't look inside your operating system. Install the [CloudWatch agent](02-cloudwatch-logs-and-agent.md). This is a favourite interview question.

## Hands-on

**Billable** beyond the free tier. The free tier has 10 custom metrics, 10 standard alarm metrics, 3 dashboards and 1 million API requests a month (checked December 2026).

### 1. Read a metric

```bash
export AWS_REGION=ap-south-1
INSTANCE=i-0123456789abcdef0          # your instance id

NOW=$(date -u +%Y-%m-%dT%H:%M:%SZ)
START=$(date -u -d '3 hours ago' +%Y-%m-%dT%H:%M:%SZ 2>/dev/null || date -u -v-3H +%Y-%m-%dT%H:%M:%SZ)

aws cloudwatch list-metrics --namespace AWS/EC2 \
  --dimensions Name=InstanceId,Value=$INSTANCE --query 'Metrics[].MetricName' --output text

aws cloudwatch get-metric-statistics --namespace AWS/EC2 --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=$INSTANCE \
  --start-time "$START" --end-time "$NOW" --period 300 --statistics Average Maximum \
  --query 'sort_by(Datapoints,&Timestamp)[].[Timestamp,Average,Maximum]' --output table
```

The two `date` forms are for Linux and for macOS. The points come back **unsorted**, so `sort_by` is needed.

### 2. Send your own metric

```bash
aws cloudwatch put-metric-data --namespace Notes/Shop \
  --metric-name OrdersPlaced --value 3 --unit Count --dimensions Environment=prod
```

It needs a few minutes to appear the first time. Every combination of dimension values is one more custom metric **on the bill**. Never use a user id or an order id as a dimension.

From Lambda or containers, the better way is the **Embedded Metric Format**: print one log line, and CloudWatch makes the metric from it. No API call, no waiting:

```python
# file: emf.py
import json
import time


def metric_line(name: str, value: float, unit: str = "Count", **details) -> str:
    return json.dumps({
        "_aws": {
            "Timestamp": int(time.time() * 1000),
            "CloudWatchMetrics": [{
                "Namespace": "Notes/Shop",
                "Dimensions": [["Environment"]],
                "Metrics": [{"Name": name, "Unit": unit}],
            }],
        },
        "Environment": "prod",
        name: value,
        **details,          # only in the log, not a dimension: order id, user id ...
    })


print(metric_line("CheckoutTime", 184, "Milliseconds", orderId="o-101"))
```

### 3. An alarm with e-mail

An alarm looks at one metric and has three states: `OK`, `ALARM`, `INSUFFICIENT_DATA`. An action runs only when the state **changes**.

```bash
TOPIC_ARN=$(aws sns create-topic --name notes-alarms --query TopicArn --output text)
aws sns subscribe --topic-arn "$TOPIC_ARN" --protocol email --notification-endpoint you@example.com

aws cloudwatch put-metric-alarm --alarm-name notes-cpu-high \
  --alarm-description "CPU above 80% for 15 minutes. Look at the process list first." \
  --namespace AWS/EC2 --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=$INSTANCE \
  --statistic Average --period 300 \
  --evaluation-periods 3 --datapoints-to-alarm 3 \
  --threshold 80 --comparison-operator GreaterThanThreshold \
  --treat-missing-data missing \
  --alarm-actions "$TOPIC_ARN" --ok-actions "$TOPIC_ARN"
```

Confirm the mail subscription, then test the way of the message without heating the CPU:

```bash
aws cloudwatch set-alarm-state --alarm-name notes-cpu-high \
  --state-value ALARM --state-reason "testing the e-mail"
aws cloudwatch describe-alarms --alarm-names notes-cpu-high \
  --query 'MetricAlarms[].[AlarmName,StateValue,StateReason]' --output table
```

The alarm goes back to its real state at the next check.

**M out of N**: `--evaluation-periods 5 --datapoints-to-alarm 3` means 3 bad points among the last 5. This ignores a single peak.

**Missing data** decides more than people think:

| `--treat-missing-data` | A period without data counts as | Use for |
|---|---|---|
| `missing` (default) | Not counted; can lead to `INSUFFICIENT_DATA` | CPU |
| `notBreaching` | Good | Error counts: no errors = no data |
| `breaching` | Bad | Heartbeats: silence is the problem |
| `ignore` | Keep the state | Rare cases |

### 4. Let the alarm repair something

An alarm can also stop, reboot or **recover** an instance, start an Auto Scaling policy, or call a Lambda function. Recover moves the instance to healthy hardware and keeps its id, private IP and EBS volumes:

```bash
aws cloudwatch put-metric-alarm --alarm-name notes-host-problem \
  --namespace AWS/EC2 --metric-name StatusCheckFailed_System \
  --dimensions Name=InstanceId,Value=$INSTANCE \
  --statistic Maximum --period 60 --evaluation-periods 2 \
  --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold \
  --alarm-actions arn:aws:automate:$AWS_REGION:ec2:recover "$TOPIC_ARN"
```

### 5. A ratio with metric math

"50 errors" can be nothing or a disaster. A percentage says more. This alarm fires when more than 5% of the calls of a function fail:

```bash
cat > error-rate.json <<'EOF'
[
  { "Id": "errors", "ReturnData": false,
    "MetricStat": { "Metric": { "Namespace": "AWS/Lambda", "MetricName": "Errors",
      "Dimensions": [ { "Name": "FunctionName", "Value": "notes-hello" } ] }, "Period": 300, "Stat": "Sum" } },
  { "Id": "calls", "ReturnData": false,
    "MetricStat": { "Metric": { "Namespace": "AWS/Lambda", "MetricName": "Invocations",
      "Dimensions": [ { "Name": "FunctionName", "Value": "notes-hello" } ] }, "Period": 300, "Stat": "Sum" } },
  { "Id": "rate", "Label": "Error rate %", "ReturnData": true,
    "Expression": "IF(calls > 0, 100 * errors / calls, 0)" }
]
EOF
aws cloudwatch put-metric-alarm --alarm-name notes-hello-error-rate \
  --metrics file://error-rate.json --evaluation-periods 2 --threshold 5 \
  --comparison-operator GreaterThanThreshold --treat-missing-data notBreaching \
  --alarm-actions "$TOPIC_ARN"
```

Other kinds of alarms: **composite** (`A AND B`, fewer mails) and **anomaly detection** (CloudWatch learns the normal range).

### 6. A dashboard

```bash
cat > dashboard.json <<EOF
{
  "widgets": [
    {
      "type": "metric", "x": 0, "y": 0, "width": 12, "height": 6,
      "properties": {
        "title": "CPU", "region": "$AWS_REGION", "stat": "Average", "period": 300,
        "metrics": [ [ "AWS/EC2", "CPUUtilization", "InstanceId", "$INSTANCE" ] ]
      }
    },
    {
      "type": "metric", "x": 12, "y": 0, "width": 12, "height": 6,
      "properties": {
        "title": "Orders", "region": "$AWS_REGION", "stat": "Sum", "period": 300,
        "metrics": [ [ "Notes/Shop", "OrdersPlaced", "Environment", "prod" ] ]
      }
    }
  ]
}
EOF
aws cloudwatch put-dashboard --dashboard-name notes-shop --dashboard-body file://dashboard.json
```

The width of a page is 24 units. In practice, click the dashboard together in the console, then copy **Actions → View/edit source** into Git. A dashboard is not bound to one Region: each widget names its own.

## What to watch

Four signals are enough for a start: **traffic, errors, latency, saturation** (how full is it?).

| Service | Watch |
|---|---|
| Load balancer | `HTTPCode_Target_5XX_Count`, `TargetResponseTime` p99, `UnHealthyHostCount` |
| Lambda | `Errors`, `Throttles`, `Duration` p99 |
| RDS | `CPUUtilization`, `FreeStorageSpace`, `DatabaseConnections` |
| SQS | `ApproximateAgeOfOldestMessage`, messages in the DLQ |
| EC2 | `CPUUtilization`, `StatusCheckFailed`, memory and disk from the agent |

A good alarm means **somebody must do something now**, and its description says what. Everything else belongs on a dashboard. If the team ignores mails, there are too many alarms.

## What is billed

Custom metrics and detailed monitoring per metric and month, alarms per metric they watch, dashboards per month, API requests such as `GetMetricData`. Default metrics of AWS services are free. Prices: [aws.amazon.com/cloudwatch/pricing](https://aws.amazon.com/cloudwatch/pricing/).

## Clean up

```bash
aws cloudwatch delete-alarms --alarm-names notes-cpu-high notes-host-problem notes-hello-error-rate
aws cloudwatch delete-dashboards --dashboard-names notes-shop
aws sns delete-topic --topic-arn "$TOPIC_ARN"
rm -f error-rate.json dashboard.json
```

---
[Section overview](README.md) · [Quick view](notes.md) | [CloudWatch Logs and the agent](02-cloudwatch-logs-and-agent.md) →
