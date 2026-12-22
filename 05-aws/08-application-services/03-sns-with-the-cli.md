# SNS with the AWS CLI

> Part of **Application services** (GeeksforGeeks AWS tutorial, section 8). Notes are in my own words.

**Cost:** billable per request and per e-mail; a short test normally stays inside the free tier.

The goal is an alert topic that sends you an e-mail. You can use the same topic later for [CloudWatch alarms](../13-monitoring/README.md) and [budgets](../11-billing/README.md). The ideas (topics, filters, fan-out) are in the [previous topic](02-sns.md).

## 0. The CLI

Install CLI v2 and sign in without long-term keys: `aws login`, or IAM Identity Center with `aws configure sso`. See [getting started](../01-getting-started/README.md). Check it:

```bash
export AWS_REGION=ap-south-1
aws --version
aws sts get-caller-identity
```

The Region matters: a topic lives in one Region, and an alarm needs a topic in **its own** Region.

## 1. Create a topic

```bash
TOPIC_ARN=$(aws sns create-topic --name notes-alerts \
  --tags Key=project,Value=notes --query TopicArn --output text)
echo "$TOPIC_ARN"
```

`create-topic` is **idempotent**: if the topic exists already, you get the same ARN back. That makes it safe in scripts.

## 2. Subscribe an e-mail address

```bash
aws sns subscribe --topic-arn "$TOPIC_ARN" \
  --protocol email --notification-endpoint you@example.com
```

The answer is `pending confirmation`. Open the mail from AWS and click **Confirm subscription**. Until then nothing is delivered. Look at the state:

```bash
aws sns list-subscriptions-by-topic --topic-arn "$TOPIC_ARN" \
  --query 'Subscriptions[].{to:Endpoint,protocol:Protocol,arn:SubscriptionArn}' --output table
```

`PendingConfirmation` instead of an ARN means the link was not clicked. Look in the spam folder.

Every mail has an unsubscribe link, and anybody with a forwarded copy could click it. To prevent this, confirm on the command line with the token from the link:

```bash
# no-run  (needs the token from the mail)
aws sns confirm-subscription --topic-arn "$TOPIC_ARN" --token TOKEN_FROM_THE_LINK \
  --authenticate-on-unsubscribe true
```

## 3. Publish

```bash
aws sns publish --topic-arn "$TOPIC_ARN" \
  --subject "Disk almost full" \
  --message "Server notes-web-1 uses 91% of /data."
```

The answer contains a `MessageId`. That means SNS **accepted** the message, not that somebody received it.

A longer text from a file, and different texts per protocol:

```bash
printf 'Backup finished\nFiles: 1240\nErrors: 0\n' > report.txt
aws sns publish --topic-arn "$TOPIC_ARN" --subject "Nightly backup" --message file://report.txt

cat > message.json <<'EOF'
{
  "default": "Backup failed",
  "email": "The nightly backup failed. See the log group /notes/backup.",
  "sqs": "{\"event\":\"backup_failed\",\"job\":\"nightly\"}"
}
EOF
aws sns publish --topic-arn "$TOPIC_ARN" --message-structure json --message file://message.json
```

With `--message-structure json` the key `default` is required.

Up to 10 messages in one call:

```bash
aws sns publish-batch --topic-arn "$TOPIC_ARN" --publish-batch-request-entries \
  Id=1,Message=first Id=2,Message=second
```

One entry can fail while the call succeeds. Check the `Failed` list in the answer.

## 4. Topic settings

```bash
aws sns set-topic-attributes --topic-arn "$TOPIC_ARN" \
  --attribute-name DisplayName --attribute-value "Notes alerts"

aws sns get-topic-attributes --topic-arn "$TOPIC_ARN" \
  --query 'Attributes.{confirmed:SubscriptionsConfirmed,pending:SubscriptionsPending,name:DisplayName}'
```

`DisplayName` is the sender name in the e-mail.

### Encryption

```bash
aws sns set-topic-attributes --topic-arn "$TOPIC_ARN" \
  --attribute-name KmsMasterKeyId --attribute-value alias/aws/sns
```

Careful: with the AWS managed key `alias/aws/sns`, services such as CloudWatch alarms, S3 or EventBridge **cannot publish**, because you cannot change that key's policy. For such a topic use your own KMS key and allow the service in its key policy. So for the alert topic switch it off again:

```bash
aws sns set-topic-attributes --topic-arn "$TOPIC_ARN" \
  --attribute-name KmsMasterKeyId --attribute-value ""
```

### Who may publish

By default only the topic's own account, through IAM. To let an AWS service publish, add a policy with the service name **and a source condition**, so that nobody else's resources can use it:

```bash
cat > topic-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAlarmsOfThisAccount",
      "Effect": "Allow",
      "Principal": { "Service": "cloudwatch.amazonaws.com" },
      "Action": "sns:Publish",
      "Resource": "$TOPIC_ARN",
      "Condition": { "StringEquals": { "aws:SourceAccount": "111122223333" } }
    }
  ]
}
EOF
aws sns set-topic-attributes --topic-arn "$TOPIC_ARN" \
  --attribute-name Policy --attribute-value file://topic-policy.json
```

This **replaces** the whole policy, also the default statement of the owner. IAM permissions inside your account still work.

## 5. Use it in a script

```bash
notify() {
  aws sns publish --topic-arn "$TOPIC_ARN" --subject "$1" --message "$2" >/dev/null
}

if ! tar -czf /tmp/notes-backup.tgz ./data 2>/dev/null; then
  notify "Backup failed" "tar ended with an error on $(hostname)"
fi
```

On EC2 the instance role needs only `sns:Publish` on this one topic ARN.

## Clean up

```bash
aws sns delete-topic --topic-arn "$TOPIC_ARN"
rm -f report.txt message.json topic-policy.json
```

Deleting the topic also deletes its confirmed subscriptions.

## Common errors

| What you see | Reason |
|---|---|
| No e-mail | Not confirmed, spam folder, or wrong Region |
| `NotFound: Topic does not exist` | The ARN has another Region than the CLI |
| `InvalidParameter: Subject` | The subject is too long or has line breaks |
| Alarm changes state but sends nothing | Topic policy, or a topic encrypted with `alias/aws/sns` |

---
← [Amazon SNS](02-sns.md) | [Section overview](README.md) · [Quick view](notes.md) | [S3 event notifications to SNS](04-s3-notifications-to-sns.md) →
