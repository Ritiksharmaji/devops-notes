# S3 event notifications to SNS

> Part of **Application services** (GeeksforGeeks AWS tutorial, section 8). Notes are in my own words.

## What it is

An S3 bucket can tell somebody when something happens in it: a file was created, deleted, restored, moved by a lifecycle rule, and so on. You choose the **event types**, optionally a **prefix** and **suffix**, and the **destination**.

```
upload photos/cat.jpg ──► S3 bucket ──event──► SNS topic ──► e-mail
                                                         └──► SQS queue ──► thumbnail worker
```

| Destination | Choose it when |
|---|---|
| **SNS topic** | Several receivers, or people |
| **SQS queue** | One worker that must not lose events |
| **Lambda** | Do something small at once |
| **EventBridge** | Many rules, more filters, many target types |

FIFO topics and FIFO queues are **not** possible as a direct destination. For a FIFO queue go through EventBridge.

Good to know:

- Delivery is **at least once**, usually within seconds, sometimes a minute or more. The order is not guaranteed.
- The event contains bucket, key, size and ETag, but **not the file**.
- You pay for the service that receives the message (SNS, SQS or Lambda).

## Hands-on

**Billable** (S3 storage and requests, SNS), a few files cost almost nothing. Bucket names are unique in the whole world, so change the name.

**1. Bucket and topic**

```bash
export AWS_REGION=ap-south-1
ACCOUNT=111122223333                       # your account id
BUCKET=notes-uploads-$ACCOUNT

aws s3api create-bucket --bucket $BUCKET \
  --create-bucket-configuration LocationConstraint=$AWS_REGION
TOPIC_ARN=$(aws sns create-topic --name notes-uploads --query TopicArn --output text)
aws sns subscribe --topic-arn "$TOPIC_ARN" --protocol email \
  --notification-endpoint you@example.com
```

Confirm the subscription in the e-mail. Bucket and topic must be in the same Region.

**2. Allow S3 to publish**

```bash
cat > topic-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowBucketToPublish",
      "Effect": "Allow",
      "Principal": { "Service": "s3.amazonaws.com" },
      "Action": "sns:Publish",
      "Resource": "$TOPIC_ARN",
      "Condition": {
        "ArnEquals": { "aws:SourceArn": "arn:aws:s3:::$BUCKET" },
        "StringEquals": { "aws:SourceAccount": "$ACCOUNT" }
      }
    }
  ]
}
EOF
aws sns set-topic-attributes --topic-arn "$TOPIC_ARN" \
  --attribute-name Policy --attribute-value file://topic-policy.json
```

Older tutorials use `"Principal": "*"`. With the condition that is not fully open, but naming the service is clearer. `aws:SourceAccount` is important because a deleted bucket name can be taken by somebody else.

**3. Connect the bucket**

```bash
cat > notification.json <<EOF
{
  "TopicConfigurations": [
    {
      "Id": "new-photos",
      "TopicArn": "$TOPIC_ARN",
      "Events": ["s3:ObjectCreated:*"],
      "Filter": {
        "Key": {
          "FilterRules": [
            { "Name": "prefix", "Value": "photos/" },
            { "Name": "suffix", "Value": ".jpg" }
          ]
        }
      }
    }
  ]
}
EOF
aws s3api put-bucket-notification-configuration --bucket $BUCKET \
  --notification-configuration file://notification.json
```

S3 sends a test message (`s3:TestEvent`) at this moment. If the topic policy is wrong, the command fails with *Unable to validate the following destination configurations*.

**This command replaces the complete notification configuration of the bucket.** If there were other notifications, read them first and add yours:

```bash
aws s3api get-bucket-notification-configuration --bucket $BUCKET
```

**4. Test**

```bash
echo test > cat.jpg
aws s3 cp cat.jpg s3://$BUCKET/photos/cat.jpg       # mail arrives
aws s3 cp cat.jpg s3://$BUCKET/other/cat.jpg        # no mail: wrong prefix
```

**In the console:** S3 → bucket → Properties → Event notifications → Create. The topic policy from step 2 is needed there as well.

## The message

It looks like this (example, shortened):

```json
{
  "Records": [
    {
      "eventSource": "aws:s3",
      "awsRegion": "ap-south-1",
      "eventTime": "2026-12-22T09:30:11.204Z",
      "eventName": "ObjectCreated:Put",
      "s3": {
        "configurationId": "new-photos",
        "bucket": { "name": "notes-uploads-111122223333" },
        "object": { "key": "photos/my+cat.jpg", "size": 48213, "eTag": "d41d8cd98f00b204e9800998ecf8427e" }
      }
    }
  ]
}
```

Two traps when you write the consumer:

1. The **key is URL-encoded**: `my cat.jpg` arrives as `my+cat.jpg`.
2. Through SNS → SQS the event is packed twice: the S3 event is a **string** inside the field `Message`. Raw message delivery removes this extra layer.

```python
# file: read_event.py
import json
from urllib.parse import unquote_plus


def keys_from(body: str) -> list[str]:
    data = json.loads(body)
    if "Message" in data:                       # packed by SNS
        data = json.loads(data["Message"])
    return [unquote_plus(r["s3"]["object"]["key"]) for r in data.get("Records", [])]
```

`data.get("Records", [])` also handles the test event, which has no records.

## Event types you will use

| Event | When |
|---|---|
| `s3:ObjectCreated:*` | Any new object: PUT, POST, copy, multipart upload |
| `s3:ObjectRemoved:Delete` | An object or a version was really deleted |
| `s3:ObjectRemoved:DeleteMarkerCreated` | "Delete" in a bucket with versioning |
| `s3:LifecycleExpiration:*` | A lifecycle rule deleted it. `ObjectRemoved` does **not** report this |
| `s3:ObjectRestore:Completed` | An archived object can be read again |

## The EventBridge way

One switch, and then **all** events of the bucket go to EventBridge, where you write rules (see [EventBridge](09-eventbridge.md)):

```bash
aws s3api put-bucket-notification-configuration --bucket $BUCKET \
  --notification-configuration '{"EventBridgeConfiguration": {}}'
```

This also replaces the topic configuration from step 3. To keep both, write both into one file.

## Clean up

```bash
aws s3api put-bucket-notification-configuration --bucket $BUCKET --notification-configuration '{}'
aws s3 rm s3://$BUCKET --recursive
aws s3api delete-bucket --bucket $BUCKET
aws sns delete-topic --topic-arn "$TOPIC_ARN"
rm -f cat.jpg topic-policy.json notification.json
```

## Common mistakes

- **Endless loop**: a Lambda function reacts to an upload and writes the result to the same prefix. Use another bucket or prefix.
- **Two rules that overlap** for the same event type (`photos/` and `photos/2026/`): S3 refuses them. Use one rule and fan out behind it.
- **Topic encrypted with `alias/aws/sns`**: S3 cannot publish. Use your own KMS key that allows `s3.amazonaws.com`.
- **Expecting events for files that are already there.** Only new changes send events.

---
← [SNS with the CLI](03-sns-with-the-cli.md) | [Section overview](README.md) · [Quick view](notes.md) | [Amazon SWF](05-swf.md) →
