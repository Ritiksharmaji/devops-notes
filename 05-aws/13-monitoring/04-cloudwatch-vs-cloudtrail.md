# CloudWatch vs CloudTrail

> Part of **Monitoring** (GeeksforGeeks AWS tutorial, section 13). Notes are in my own words.

## The difference in one line

- **CloudWatch**: *how is the system doing?* Numbers, logs, alarms.
- **CloudTrail**: *who did what, when and from where?* A record of API calls in the account.

"The website is slow" → CloudWatch. "Who deleted the database?" → CloudTrail.

| | CloudWatch | CloudTrail |
|---|---|---|
| Records | Metrics, application logs | API calls: console, CLI, SDK and AWS services |
| For | Operations, performance | Security, audit, finding the cause of a change |
| Example | CPU 92% | `TerminateInstances` by role `deploy` from 203.0.113.10 |
| On from the start | Basic metrics of AWS services | **Event history**: 90 days of management events |
| Speed | Seconds to minutes | About 5 minutes on average |
| Keeps longer | Log retention setting | A **trail** into S3 |
| Can raise an alarm | Yes | Not itself; through CloudWatch Logs or EventBridge |

They work together: CloudWatch shows errors since 14:05, CloudTrail shows that somebody changed a security group at 14:04.

**AWS Config** is the third one people mix up. It records **how a resource looked** at a time and checks rules ("no public bucket").

## What an event looks like

```json
{
  "eventTime": "2026-12-22T08:34:10Z",
  "eventSource": "ec2.amazonaws.com",
  "eventName": "AuthorizeSecurityGroupIngress",
  "awsRegion": "ap-south-1",
  "sourceIPAddress": "203.0.113.10",
  "userIdentity": {
    "type": "AssumedRole",
    "arn": "arn:aws:sts::111122223333:assumed-role/notes-deploy/asha"
  },
  "requestParameters": { "groupId": "sg-0123456789abcdef0" },
  "errorCode": null
}
```

Read it as: **who** (`userIdentity`), **what** (`eventName`), **on what** (`requestParameters`), **when**, **from where**, and if it failed (`errorCode`, for example `AccessDenied`).

With roles, the last part of the ARN is the session name. Shared users make this record worthless: everybody is "admin". One more reason for Identity Center.

## Kinds of events

| Kind | Example | Logged |
|---|---|---|
| **Management events** | Create a bucket, change a role, start an instance | Always, in Event history |
| **Data events** | Read an S3 object, invoke a Lambda function | **Only if you turn it on** in a trail; costs extra, can be very many |
| **Insights events** | "Unusually many `RunInstances` calls" | Only if you turn it on; costs extra |

So the question "who downloaded this S3 file?" has **no answer** in the default setup. Turn on data events for important buckets before you need them.

## Search the Event history

Free, no setup, but only 90 days and one Region at a time:

```bash
export AWS_REGION=ap-south-1

aws cloudtrail lookup-events --max-results 10 \
  --lookup-attributes AttributeKey=EventName,AttributeValue=TerminateInstances \
  --query 'Events[].[EventTime,Username,EventName,Resources[0].ResourceName]' --output table

# everything that happened to one resource
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=ResourceName,AttributeValue=sg-0123456789abcdef0 \
  --query 'Events[].[EventTime,Username,EventName]' --output table
```

You can use one lookup attribute per call. Events of global services such as **IAM** are in `us-east-1`; add `--region us-east-1` when you search for them.

**In the console:** CloudTrail → Event history → filter by event name, user or resource.

## Keep events longer: a trail

**Cost:** the first copy of management events is delivered free; you pay for S3 storage, and for data events and extra copies.

A trail writes all events into an S3 bucket. Every real account should have one, for **all Regions**. In a company, make one **organization trail** into a separate log account, where normal admins can't delete anything.

```bash
ACCOUNT=111122223333                      # your account id
TRAIL=notes-trail
BUCKET=notes-cloudtrail-$ACCOUNT
TRAIL_ARN=arn:aws:cloudtrail:$AWS_REGION:$ACCOUNT:trail/$TRAIL

aws s3api create-bucket --bucket $BUCKET \
  --create-bucket-configuration LocationConstraint=$AWS_REGION

cat > bucket-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AclCheck", "Effect": "Allow",
      "Principal": { "Service": "cloudtrail.amazonaws.com" },
      "Action": "s3:GetBucketAcl",
      "Resource": "arn:aws:s3:::$BUCKET",
      "Condition": { "StringEquals": { "aws:SourceArn": "$TRAIL_ARN" } }
    },
    {
      "Sid": "Write", "Effect": "Allow",
      "Principal": { "Service": "cloudtrail.amazonaws.com" },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::$BUCKET/AWSLogs/$ACCOUNT/*",
      "Condition": { "StringEquals": {
        "s3:x-amz-acl": "bucket-owner-full-control",
        "aws:SourceArn": "$TRAIL_ARN"
      } }
    }
  ]
}
EOF
aws s3api put-bucket-policy --bucket $BUCKET --policy file://bucket-policy.json

aws cloudtrail create-trail --name $TRAIL --s3-bucket-name $BUCKET \
  --is-multi-region-trail --enable-log-file-validation
aws cloudtrail start-logging --name $TRAIL
aws cloudtrail get-trail-status --name $TRAIL --query '{logging:IsLogging,error:LatestDeliveryError}'
```

- `create-trail` alone does **not** record from the CLI. `start-logging` is needed.
- **Log file validation** writes signed digest files, so you can prove that nobody changed the logs (`aws cloudtrail validate-logs`).
- Search the files with **Amazon Athena** (SQL over S3).

> **Status:** **CloudTrail Lake**, the built-in SQL store, takes **no new customers since 31 May 2026**. AWS points to CloudWatch for similar features. Trails, Event history and Insights are not affected.

## Get a mail for dangerous actions

CloudTrail events also reach EventBridge once a trail records them. This rule catches somebody switching the trail off:

```bash
cat > pattern.json <<'EOF'
{
  "source": ["aws.cloudtrail"],
  "detail-type": ["AWS API Call via CloudTrail"],
  "detail": {
    "eventSource": ["cloudtrail.amazonaws.com"],
    "eventName": ["StopLogging", "DeleteTrail", "UpdateTrail"]
  }
}
EOF
aws events put-rule --name notes-trail-changed --event-pattern file://pattern.json
```

Add an SNS topic as the target, as shown for EventBridge in [application services](../08-application-services/README.md). Other events worth a mail: root login, new access keys, changes to security groups. **Amazon GuardDuty** finds many attacks in the same data without rules of your own.

## Which tool for which question?

| Question | Tool |
|---|---|
| Why is the response slow? | CloudWatch metrics, X-Ray |
| Why did this request fail? | CloudWatch Logs |
| Who changed the security group? | CloudTrail |
| How did the security group look last month? | AWS Config |
| Which IP addresses talked to my server? | VPC Flow Logs |
| Who read this object in S3? | CloudTrail **data events** |
| Is somebody attacking the account? | GuardDuty |
| Is the site up for users? | [Synthetics](03-cloudwatch-synthetics.md) |

## Clean up

Only for the test trail. Never do this with the trail of a real account.

```bash
aws events delete-rule --name notes-trail-changed
aws cloudtrail delete-trail --name $TRAIL
aws s3 rm s3://$BUCKET --recursive
aws s3api delete-bucket --bucket $BUCKET
rm -f bucket-policy.json pattern.json
```

If you added a target to the rule, remove it first with `aws events remove-targets`.

---
← [CloudWatch Synthetics](03-cloudwatch-synthetics.md) | [Section overview](README.md) · [Quick view](notes.md) | [Bash scripting for operations](05-bash-scripting.md) →
