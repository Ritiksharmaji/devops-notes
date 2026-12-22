# Amazon EventBridge (my addition)

> Part of **Application services** (GeeksforGeeks AWS tutorial, section 8). Notes are in my own words.

## What it is

**Amazon EventBridge** is a router for **events**. An event is a small JSON message that says "this happened". You write a pattern, and EventBridge sends the fitting events to a target.

It grew out of *CloudWatch Events*. The parts today:

| Part | Job |
|---|---|
| **Default event bus** | In every account. Receives events of AWS services: an EC2 instance stopped, an ECS task failed |
| **Custom Event Bus** (new, September 2026) | For events of **your own apps**. Keeps events 1–365 days, can replay them, can keep the order |
| **Custom Event Bus - Classic** | The older kind of custom bus with rules and targets. Still works; AWS recommends the new one for new apps |
| **Scheduler** | Starts something at a time or by cron |
| **Pipes** | One source (SQS, Kinesis, DynamoDB stream …) → filter → one target |

An event of an AWS service:

```json
{
  "source": "aws.ec2",
  "detail-type": "EC2 Instance State-change Notification",
  "account": "111122223333",
  "region": "ap-south-1",
  "time": "2026-12-22T09:30:11Z",
  "detail": { "instance-id": "i-0123456789abcdef0", "state": "stopped" }
}
```

## 1. React to AWS: a rule on the default bus

**Cost:** events from AWS services on the default bus are free; you pay for the target.

"Tell me when an EC2 instance stops or is terminated":

```bash
export AWS_REGION=ap-south-1
ACCOUNT=111122223333          # your account id

TOPIC_ARN=$(aws sns create-topic --name notes-ec2-alerts --query TopicArn --output text)
cat > topic-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "events.amazonaws.com" },
      "Action": "sns:Publish",
      "Resource": "$TOPIC_ARN"
    }
  ]
}
EOF
aws sns set-topic-attributes --topic-arn "$TOPIC_ARN" \
  --attribute-name Policy --attribute-value file://topic-policy.json

cat > pattern.json <<'EOF'
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": { "state": ["stopped", "terminated"] }
}
EOF
aws events put-rule --name notes-ec2-stopped --event-pattern file://pattern.json
aws events put-targets --rule notes-ec2-stopped --targets "Id=mail,Arn=$TOPIC_ARN"
```

Test a pattern without waiting for a real event. The sample needs all standard fields:

```bash
cat > sample.json <<'EOF'
{
  "id": "1", "source": "aws.ec2", "detail-type": "EC2 Instance State-change Notification",
  "account": "111122223333", "time": "2026-12-22T09:30:11Z", "region": "ap-south-1",
  "resources": [], "detail": { "instance-id": "i-0123456789abcdef0", "state": "stopped" }
}
EOF
aws events test-event-pattern --event-pattern file://pattern.json --event file://sample.json
```

Pattern rules: every value is in a **list** (= OR); several keys are AND; names and values must match exactly, also upper and lower case. Extras: `{"prefix": "prod-"}`, `{"anything-but": ["test"]}`, `{"numeric": [">", 100]}`, `{"exists": false}`.

A rule can have up to five targets. Give important targets a retry policy and a dead-letter queue.

## 2. Your own events: the Custom Event Bus

**Billable** per GB in and out. Delete the bus after the test.

The new bus has its own command, `aws eventsv2`. The words changed: instead of a rule with targets there is a **subscriber** with one filter and **one** target.

```bash
QUEUE_URL=$(aws sqs create-queue --queue-name notes-large-orders --query QueueUrl --output text)
QUEUE_ARN=arn:aws:sqs:$AWS_REGION:$ACCOUNT:notes-large-orders
ROLE=notes-bus-delivery

cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Principal": { "Service": "events.amazonaws.com" }, "Action": "sts:AssumeRole" }
  ]
}
EOF
cat > send.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [ { "Effect": "Allow", "Action": "sqs:SendMessage", "Resource": "$QUEUE_ARN" } ]
}
EOF
aws iam create-role --role-name $ROLE --assume-role-policy-document file://trust.json
aws iam put-role-policy --role-name $ROLE --policy-name send --policy-document file://send.json

BUS_ARN=$(aws eventsv2 create-event-bus --name notes-orders \
  --storage-configuration RetentionPeriodInDays=7 --query EventBusArn --output text)
aws eventsv2 wait event-bus-active --event-bus-arn "$BUS_ARN"
```

A subscriber for orders above 500:

```bash
cat > filter.json <<'EOF'
{
  "Filters": [
    { "Scope": "DATA", "Pattern": "{\"detail\":{\"total\":[{\"numeric\":[\">\",500]}]}}" }
  ]
}
EOF
SUB_ARN=$(aws eventsv2 create-subscriber --name large-orders --event-bus-arn "$BUS_ARN" \
  --filter-configuration file://filter.json \
  --invoke-configuration "TargetArn=$QUEUE_ARN,RoleArn=arn:aws:iam::$ACCOUNT:role/$ROLE" \
  --query SubscriberArn --output text)

cat > entries.json <<'EOF'
[
  { "Source": "notes.shop", "DetailType": "OrderPlaced", "Detail": "{\"orderId\":\"o-1\",\"total\":120}" },
  { "Source": "notes.shop", "DetailType": "OrderPlaced", "Detail": "{\"orderId\":\"o-2\",\"total\":900}" }
]
EOF
aws eventsv2 put-events --event-bus-arn "$BUS_ARN" --entries file://entries.json
aws sqs receive-message --queue-url "$QUEUE_URL" --wait-time-seconds 10
```

Only `o-2` arrives. Things to know:

- `put-events` can succeed while single entries fail. Read each result.
- By default a subscriber starts with **new** events. To read stored ones, use `--starting-position POINT_IN_TIME`.
- IAM actions still begin with `events:`, for example `events:PutEvents`. A policy with `eventsv2:` allows nothing.
- The normal `aws events` command works only with the default and Classic buses.

## 3. Run something on a schedule

**Cost:** 14 million Scheduler invocations a month are free; the target is billed.

**EventBridge Scheduler** replaces the old "scheduled rules" (now marked *legacy*) and cron on a server. It knows time zones and one-time dates.

```bash
SROLE=notes-scheduler
sed 's/events.amazonaws.com/scheduler.amazonaws.com/' trust.json > trust-scheduler.json
aws iam create-role --role-name $SROLE --assume-role-policy-document file://trust-scheduler.json
aws iam put-role-policy --role-name $SROLE --policy-name send --policy-document file://send.json

cat > target.json <<EOF
{
  "Arn": "$QUEUE_ARN",
  "RoleArn": "arn:aws:iam::$ACCOUNT:role/$SROLE",
  "Input": "{\"job\":\"daily-report\"}",
  "RetryPolicy": { "MaximumRetryAttempts": 3 }
}
EOF
aws scheduler create-schedule --name notes-daily-report \
  --schedule-expression 'cron(30 8 ? * MON-FRI *)' \
  --schedule-expression-timezone Asia/Kolkata \
  --flexible-time-window Mode=OFF \
  --target file://target.json
```

| Expression | Meaning |
|---|---|
| `rate(15 minutes)` | Every 15 minutes |
| `cron(30 8 ? * MON-FRI *)` | 08:30 on working days |
| `at(2027-01-15T10:00:00)` | Once |

The cron has **six** fields: minute, hour, day of month, month, day of week, **year**. One of the two day fields must be `?`.

## EventBridge, SNS or SQS?

| | EventBridge | SNS | SQS |
|---|---|---|---|
| Job | Route by content | Copy to many | Hold work for one consumer |
| Sources | AWS services, SaaS partners, your apps | You publish | You send |
| Filter | Strong, on the whole event | Attributes or body | None |
| Keeps events | Custom bus: up to 365 days | No | Up to 14 days |
| People (mail, SMS) | No, through SNS | Yes | No |

A usual chain: **EventBridge → SQS → Lambda**. The bus chooses, the queue protects, the function works.

## Clean up

```bash
aws scheduler delete-schedule --name notes-daily-report
aws iam delete-role-policy --role-name $SROLE --policy-name send
aws iam delete-role --role-name $SROLE

aws eventsv2 delete-subscriber --subscriber-arn "$SUB_ARN"
aws eventsv2 delete-event-bus --event-bus-arn "$BUS_ARN"      # only works without subscribers
aws iam delete-role-policy --role-name $ROLE --policy-name send
aws iam delete-role --role-name $ROLE
aws sqs delete-queue --queue-url "$QUEUE_URL"

aws events remove-targets --rule notes-ec2-stopped --ids mail
aws events delete-rule --name notes-ec2-stopped
aws sns delete-topic --topic-arn "$TOPIC_ARN"
rm -f topic-policy.json pattern.json sample.json trust.json trust-scheduler.json send.json filter.json entries.json target.json
```

If `delete-event-bus` complains, the subscriber is still being deleted. Wait a moment and repeat.

## Common mistakes

- **Rule matches, nothing happens**: the target does not allow EventBridge (topic or queue policy, Lambda permission).
- **Endless loop**: a rule on S3 changes starts something that changes S3.
- **Pattern value without a list**: `"state": "stopped"` is not valid; write `["stopped"]`.
- **Cron in UTC by surprise**: set the time zone.

---
← [Amazon Kinesis](08-kinesis.md) | [Section overview](README.md) · [Quick view](notes.md) | [Step Functions](10-step-functions.md) →
