# CloudWatch Logs and the agent

> Part of **Monitoring** (GeeksforGeeks AWS tutorial, section 13). Notes are in my own words.

## How logs are organised

```
Log group   /aws/lambda/notes-hello          settings: retention, encryption, access
└── Log stream   2026/12/22/[$LATEST]8f5…    one source: one Lambda copy, one container, one server
    └── Log event   time + text
```

- Lambda, ECS (`awslogs` driver), API Gateway, RDS, VPC Flow Logs and others can write here.
- **Retention is "never expire" by default.** Set it, or you pay for old logs for ever.
- **Log classes**: **Standard** (everything) and **Essentials**, called *Infrequent Access* until 2026: cheaper to write, but without live tail, metric filters and some other features. You can't change the class later.

**Billed:** GB written (the largest part), GB stored, GB scanned by queries. 5 GB a month are free.

## Work with a log group

**Billable** beyond the free tier; this lab writes a few lines.

```bash
export AWS_REGION=ap-south-1
GROUP=/notes/shop

aws logs create-log-group --log-group-name $GROUP
aws logs put-retention-policy --log-group-name $GROUP --retention-in-days 30
aws logs create-log-stream --log-group-name $GROUP --log-stream-name manual

NOW=$(( $(date +%s) * 1000 ))
cat > events.json <<EOF
[
  { "timestamp": $NOW, "message": "{\"level\":\"INFO\",\"route\":\"/orders\",\"ms\":45}" },
  { "timestamp": $((NOW + 1)), "message": "{\"level\":\"ERROR\",\"route\":\"/pay\",\"ms\":3021,\"error\":\"timeout\"}" }
]
EOF
aws logs put-log-events --log-group-name $GROUP --log-stream-name manual --log-events file://events.json
```

Read them:

```bash
aws logs tail $GROUP --since 1h                               # like tail; add --follow to wait for more
aws logs tail $GROUP --since 1h --filter-pattern ERROR
aws logs filter-log-events --log-group-name $GROUP \
  --filter-pattern '{ $.level = "ERROR" && $.ms > 1000 }' --query 'events[].message' --output text
```

The last form works because the lines are **JSON**. Write JSON logs from the first day: one line, one object, with a request id. Then you can filter by any field.

## Logs Insights: questions to your logs

```bash
QUERY=$(aws logs start-query --log-group-name $GROUP \
  --start-time $(( $(date +%s) - 3600 )) --end-time $(date +%s) \
  --query-string 'filter level = "ERROR" | stats count(*) as errors, max(ms) as slowest by route | sort errors desc | limit 10' \
  --query queryId --output text)

aws logs get-query-results --query-id "$QUERY"
```

A query runs in the background; ask for the result until the status is `Complete`. In the console it is one page: CloudWatch → Logs Insights.

Queries worth keeping:

```text
# last errors
fields @timestamp, @message | filter @message like /ERROR/ | sort @timestamp desc | limit 50

# Lambda: cold starts and memory
filter @type = "REPORT"
| stats count(*) as calls, count(@initDuration) as coldStarts, avg(@duration) as avgMs,
        max(@maxMemoryUsed / 1000 / 1000) as maxMB by bin(1h)
```

You pay for the data scanned, so use a **short time range** and the right log group.

## Turn log lines into an alarm

A **metric filter** counts lines and makes a metric. It works from now on, not for old lines.

```bash
aws logs put-metric-filter --log-group-name $GROUP --filter-name errors \
  --filter-pattern '{ $.level = "ERROR" }' \
  --metric-transformations metricName=AppErrors,metricNamespace=Notes/Shop,metricValue=1,defaultValue=0

aws cloudwatch put-metric-alarm --alarm-name notes-app-errors \
  --namespace Notes/Shop --metric-name AppErrors --statistic Sum --period 60 \
  --evaluation-periods 3 --datapoints-to-alarm 2 --threshold 5 \
  --comparison-operator GreaterThanThreshold --treat-missing-data notBreaching
```

Add `--alarm-actions` with an SNS topic to get a mail. A **subscription filter** is different: it sends the lines themselves in near real time to Lambda, Kinesis or Firehose.

## The CloudWatch agent

The agent is a small program on an EC2 instance or on your own server. It sends what AWS can't see from outside: **memory, disk space, processes, and log files**.

There are three ways to configure it now. AWS recommends the **OpenTelemetry** configuration for new setups (metrics are billed per GB and queried with PromQL). The **classic** configuration below gives normal CloudWatch metrics in the namespace `CWAgent`, which most alarms, tutorials and exams use.

**1. Permissions.** The instance role needs two managed policies (role `notes-ec2-role` is used by your instance):

```bash
INSTANCE=i-0123456789abcdef0          # your instance id
aws iam attach-role-policy --role-name notes-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy
aws iam attach-role-policy --role-name notes-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
```

**2. Configuration**, saved in Parameter Store so that all servers can share it:

```bash
cat > agent.json <<'EOF'
{
  "agent": { "metrics_collection_interval": 60, "run_as_user": "cwagent" },
  "metrics": {
    "append_dimensions": { "InstanceId": "${aws:InstanceId}" },
    "metrics_collected": {
      "mem": { "measurement": ["mem_used_percent"] },
      "disk": { "measurement": ["used_percent"], "resources": ["/"], "ignore_file_system_types": ["tmpfs", "overlay"] }
    }
  },
  "logs": {
    "logs_collected": {
      "files": {
        "collect_list": [
          {
            "file_path": "/var/log/nginx/error.log",
            "log_group_name": "/notes/nginx-error",
            "log_stream_name": "{instance_id}",
            "retention_in_days": 14
          }
        ]
      }
    }
  }
}
EOF
aws ssm put-parameter --name AmazonCloudWatch-notes --type String --value file://agent.json --overwrite
```

The name begins with `AmazonCloudWatch-` because the managed policy allows reading only such parameters. The user `cwagent` must be able to read the log file.

**3. Install and start** through Systems Manager, without SSH:

```bash
CMD=$(aws ssm send-command --document-name AWS-ConfigureAWSPackage \
  --instance-ids $INSTANCE \
  --parameters action=Install,name=AmazonCloudWatchAgent --query Command.CommandId --output text)
aws ssm wait command-executed --command-id "$CMD" --instance-id $INSTANCE

aws ssm send-command --document-name AmazonCloudWatch-ManageAgent \
  --instance-ids $INSTANCE \
  --parameters action=configure,mode=ec2,optionalConfigurationSource=ssm,optionalConfigurationLocation=AmazonCloudWatch-notes,optionalRestart=yes
```

Or directly on the server:

```bash
# no-run  (on the Linux server)
sudo dnf install -y amazon-cloudwatch-agent          # Amazon Linux 2023
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl \
  -a fetch-config -m ec2 -s -c ssm:AmazonCloudWatch-notes
sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a status
```

**4. Check** after a few minutes, and copy the exact dimensions from here into your alarm:

```bash
aws cloudwatch list-metrics --namespace CWAgent --dimensions Name=InstanceId,Value=$INSTANCE
```

Nothing there? Read `/opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log`. The usual reason is the missing role.

Each agent metric is a **custom metric** on the bill. Take the few you need, not all.

## Clean up

```bash
aws cloudwatch delete-alarms --alarm-names notes-app-errors
aws logs delete-log-group --log-group-name $GROUP
aws logs delete-log-group --log-group-name /notes/nginx-error
aws ssm send-command --document-name AWS-ConfigureAWSPackage --instance-ids $INSTANCE \
  --parameters action=Uninstall,name=AmazonCloudWatchAgent
aws ssm delete-parameter --name AmazonCloudWatch-notes
aws iam detach-role-policy --role-name notes-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/CloudWatchAgentServerPolicy
rm -f events.json agent.json
```

Keep `AmazonSSMManagedInstanceCore` if you use Session Manager. Deleting the log group also removes its metric filter.

## Common mistakes

- **Passwords, tokens or personal data in logs.** Many people can read logs. Remove such fields in the app.
- **Debug level in production**: the logs can cost more than the servers.
- **Metric filter on old data**: it counts only new lines.
- **No log at all from Lambda or ECS**: the role may not write logs, or the log group does not exist (ECS does not create it by default).

---
← [CloudWatch: metrics, alarms and dashboards](01-cloudwatch-metrics-alarms-dashboards.md) | [Section overview](README.md) · [Quick view](notes.md) | [CloudWatch Synthetics](03-cloudwatch-synthetics.md) →
