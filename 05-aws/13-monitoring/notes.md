# Monitoring — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Metrics, alarms, dashboards](01-cloudwatch-metrics-alarms-dashboards.md) | Numbers over time, and a mail when they are bad |
| 2 | [Logs and the agent](02-cloudwatch-logs-and-agent.md) | Lines of text you can search; the agent adds memory and disk |
| 3 | [Synthetics](03-cloudwatch-synthetics.md) | A robot user tests the site on a schedule |
| 4 | [CloudWatch vs CloudTrail](04-cloudwatch-vs-cloudtrail.md) | How is it doing vs who did it |
| 5 | [Bash scripting](05-bash-scripting.md) | Join commands into safe scripts |

## Cheat sheet

```bash
# no-run  (templates)
# metrics and alarms
aws cloudwatch list-metrics --namespace AWS/EC2
aws cloudwatch put-metric-data --namespace Notes/Shop --metric-name Orders --value 1 --unit Count
aws cloudwatch put-metric-alarm --alarm-name a --namespace NS --metric-name M --statistic Sum --period 60 \
  --evaluation-periods 5 --datapoints-to-alarm 3 --threshold 5 --comparison-operator GreaterThanThreshold \
  --treat-missing-data notBreaching --alarm-actions TOPIC_ARN
aws cloudwatch set-alarm-state --alarm-name a --state-value ALARM --state-reason test
aws cloudwatch describe-alarms --state-value ALARM

# logs
aws logs put-retention-policy --log-group-name G --retention-in-days 30
aws logs tail G --since 1h --follow --filter-pattern ERROR
aws logs filter-log-events --log-group-name G --filter-pattern '{ $.level = "ERROR" }'

# Logs Insights
#   filter level = "ERROR" | stats count(*) by route | sort by count(*) desc | limit 20

# canaries
aws synthetics start-canary --name C
aws synthetics get-canary-runs --name C
aws synthetics stop-canary --name C && aws synthetics delete-canary --name C --delete-lambda

# who did it?
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=TerminateInstances
```

```bash
# no-run  (Bash)
set -euo pipefail                        # stop on errors, unset variables, broken pipes
region="${1:-ap-south-1}"                # argument with a default
: "${BUCKET:?set BUCKET first}"          # required variable
trap 'rm -f "$tmp"' EXIT                 # always clean up
if [[ -z "$x" ]]; then echo empty; fi
for id in $ids; do echo "$id"; done
while read -r id name; do echo "$id $name"; done < file.txt
```

## Which one when

| Question | Tool |
|---|---|
| How much, how fast, how full? | CloudWatch **metrics** |
| What happened in this request? | CloudWatch **Logs** |
| Memory and disk of a server | CloudWatch **agent** |
| Does the login work at 3 a.m.? | **Synthetics** |
| How fast is it for real users? | CloudWatch **RUM** |
| Who changed or deleted it? | **CloudTrail** |
| How did the resource look last month? | **AWS Config** |
| Which IPs talked to it? | **VPC Flow Logs** |

| Missing data in an alarm | Use |
|---|---|
| Error counter (no errors = no data) | `notBreaching` |
| Heartbeat, canary | `breaching` |
| CPU | `missing` |

## Traps to remember

- EC2 sends **no memory and no disk space** metric without the agent.
- Default EC2 metrics are 5 minutes; 1 minute = detailed monitoring, paid.
- The average hides slow requests. Use p95 or p99.
- Each new dimension value is a new paid metric. No user ids.
- Log groups never expire by default.
- A metric filter counts only new lines.
- An alarm acts only when its state **changes**.
- Event history: 90 days, management events, one Region. IAM events are in `us-east-1`.
- S3 object reads are **data events**: off by default.
- `create-trail` needs `start-logging`.
- A canary leaves Lambda, S3, logs, role and alarms behind.
- Closed or gone: CloudTrail Lake (no new customers since 31 May 2026), CloudWatch Evidently (shut down October 2025).
- Bash: quotes around `"$var"`, no spaces around `=`, numbers with `-gt`.

### One line to remember

**Metrics say that something is wrong, logs say what, CloudTrail says who.**

## Practice questions

**1. CloudWatch or CloudTrail: somebody opened port 22 to the world. How do you find out who?**

<details><summary>Answer</summary>

CloudTrail: search the Event history for `AuthorizeSecurityGroupIngress` or for the security group id. The event shows the identity, time and source IP. AWS Config would show how the group looked before and after.

</details>

**2. You need an alarm for 90% memory on EC2. What do you do?**

<details><summary>Answer</summary>

Install the CloudWatch agent, because AWS can't see memory from outside. The instance role needs `CloudWatchAgentServerPolicy`. Then make an alarm on `mem_used_percent` in the namespace `CWAgent`, with exactly the dimensions that `list-metrics` shows.

</details>

**3. What does "3 out of 5 datapoints" mean, and why use it?**

<details><summary>Answer</summary>

The alarm looks at the last 5 periods and fires when at least 3 are bad. A single short peak then sends no mail, but a real problem does.

</details>

**4. An alarm on Lambda `Errors` stays in `INSUFFICIENT_DATA`. Why?**

<details><summary>Answer</summary>

The function was not called, so there is no data. Set `--treat-missing-data notBreaching`. If it is called and still empty, check the function name in the dimension.

</details>

**5. The CloudWatch bill is high. Where do you look?**

<details><summary>Answer</summary>

Log ingestion first (debug logs, VPC Flow Logs), then stored logs without retention, custom metrics with many dimension values, canaries that run every minute, and tools that call `GetMetricData` all the time.

</details>

**6. All metrics are green, but customers can't log in. What would have helped?**

<details><summary>Answer</summary>

A Synthetics canary that does the login every few minutes with a test user, and an alarm on its `SuccessPercent`.

</details>

**7. What does `set -euo pipefail` do?**

<details><summary>Answer</summary>

`-e` stops at the first failing command, `-u` makes unset variables an error, and `pipefail` makes a pipe fail if any part fails. It does not catch everything, for example not failures inside an `if` condition.

</details>

**8. How do you make a trail safe against an attacker with admin rights in the account?**

<details><summary>Answer</summary>

Use an organization trail that writes to a bucket in a separate log account, with log file validation and S3 Object Lock, and an EventBridge rule that reports `StopLogging` and `DeleteTrail`.

</details>
