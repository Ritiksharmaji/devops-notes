# Amazon SQS

> Part of **Application services** (GeeksforGeeks AWS tutorial, section 8). Notes are in my own words.

## What it is

**Amazon SQS** (Simple Queue Service) is a managed message queue. One program puts a message in; another takes it out later, does the work, and deletes it.

```
web app ──SendMessage──► [ m5 m4 m3 m2 m1 ] ──ReceiveMessage──► worker ──DeleteMessage──► done
 answers the user                queue                            works at its own speed
 at once
```

**Why use a queue?**

- The user does not wait for slow work (emails, PDF, video).
- A traffic peak fills the queue instead of killing the worker.
- If the worker is down for an hour, nothing is lost.
- You add workers when the queue grows.

SQS is **pull**: consumers ask for messages. Each message is for **one** consumer group. To give the same message to several systems, put [SNS](02-sns.md) in front.

## The life of a message

1. The producer sends it. SQS stores copies on several servers.
2. A consumer receives it. The message is **not removed**; it is only **hidden** for the **visibility timeout** (default 30 seconds).
3. The consumer finishes and calls `DeleteMessage` with the **receipt handle** that it got.
4. If the consumer crashes or is too slow, the time runs out and the message is visible again for somebody else.

So a message can be worked on twice. Consumers must be **idempotent**: doing the job twice gives the same result.

## Standard or FIFO?

| | Standard | FIFO |
|---|---|---|
| Order | Best effort | Strict, inside one **message group** |
| Delivery | At least once; a duplicate is possible | Duplicates from sending again are removed within 5 minutes |
| Speed | Nearly unlimited | 300 API calls/s per action (3,000 messages/s in batches); high-throughput mode goes much higher |
| Name | Anything | Must end in `.fifo` |
| Price | Lower | Higher |
| Use for | Emails, thumbnails, most jobs | Payments per account, stock changes per product |

The **message group id** decides the order. With `customer-42` as the group, the messages of this customer stay in order while other customers run in parallel. One single group for everything means one worker at a time.

A standard queue also accepts a message group id. There it switches on **fair queues**: if one customer sends a flood, the others still get their turn.

## Settings

| Setting | Default | Range | Tip |
|---|---|---|---|
| Visibility timeout | 30 s | 0 s – 12 h | Longer than your slowest job. For Lambda: at least 6 × the function timeout |
| Retention | 4 days | 1 min – 14 days | 14 days for a dead-letter queue |
| Delay | 0 | up to 15 min | Hides new messages first |
| Receive wait time | 0 (short polling) | up to 20 s | Set 20 = **long polling** |
| Message size | 1 MiB | | Bigger data: store it in S3 and send the key |

**Short polling** answers at once, often with nothing, and asks only some of the servers. **Long polling** waits up to 20 seconds for a message. It is faster for you and cheaper, because empty answers are billed too.

## Dead-letter queue (DLQ)

Some messages can never succeed, for example because of broken JSON. Without a limit they come back until the retention ends. A **redrive policy** says: after `maxReceiveCount` receives, move the message to another queue, the **DLQ**. There you can look at it, fix the bug, and send it back (**redrive**).

- The DLQ must be the same type (standard or FIFO), in the same account and Region.
- Don't set `maxReceiveCount` to 1: one short network problem would be enough. 3 to 5 is common.
- **Put an alarm on the DLQ.** A DLQ that nobody watches only hides problems.

## Hands-on

**Cost:** billable per request; the first 1 million requests a month are free.

```bash
export AWS_REGION=ap-south-1

# 1. the dead-letter queue
DLQ_URL=$(aws sqs create-queue --queue-name notes-jobs-dlq \
  --attributes MessageRetentionPeriod=1209600 --query QueueUrl --output text)
DLQ_ARN=$(aws sqs get-queue-attributes --queue-url "$DLQ_URL" --attribute-names QueueArn \
  --query Attributes.QueueArn --output text)

# 2. the main queue: long polling, 60 s visibility, encryption, 3 tries
cat > queue.json <<EOF
{
  "VisibilityTimeout": "60",
  "ReceiveMessageWaitTimeSeconds": "20",
  "SqsManagedSseEnabled": "true",
  "RedrivePolicy": "{\"deadLetterTargetArn\":\"$DLQ_ARN\",\"maxReceiveCount\":\"3\"}"
}
EOF
QUEUE_URL=$(aws sqs create-queue --queue-name notes-jobs --attributes file://queue.json \
  --query QueueUrl --output text)
```

`RedrivePolicy` is JSON **inside a string**; that is why the quotes are escaped.

Send and receive:

```bash
aws sqs send-message --queue-url "$QUEUE_URL" \
  --message-body '{"type":"welcome-email","userId":42}'

aws sqs receive-message --queue-url "$QUEUE_URL" --max-number-of-messages 10 \
  --message-system-attribute-names ApproximateReceiveCount
```

The answer looks like this (example):

```text
{
    "Messages": [
        {
            "MessageId": "5fea7756-0ea4-451a-a703-a558b933e274",
            "ReceiptHandle": "AQEBwJnKyrHigUMZj6rYig…",
            "Body": "{\"type\":\"welcome-email\",\"userId\":42}",
            "Attributes": { "ApproximateReceiveCount": "1" }
        }
    ]
}
```

Delete it after the work. The receipt handle changes with **every** receive, so use the newest one:

```bash
HANDLE=$(aws sqs receive-message --queue-url "$QUEUE_URL" --query 'Messages[0].ReceiptHandle' --output text)

# need more time? extend it for this message
aws sqs change-message-visibility --queue-url "$QUEUE_URL" --receipt-handle "$HANDLE" --visibility-timeout 120

aws sqs delete-message --queue-url "$QUEUE_URL" --receipt-handle "$HANDLE"
```

How long is the queue?

```bash
aws sqs get-queue-attributes --queue-url "$QUEUE_URL" \
  --attribute-names ApproximateNumberOfMessages ApproximateNumberOfMessagesNotVisible
```

The first number is waiting, the second is in work ("in flight"; the limit is about 120,000).

Send messages back from the DLQ after you fixed the bug:

```bash
aws sqs start-message-move-task --source-arn "$DLQ_ARN"
```

**In the console:** SQS → Create queue → type, settings, dead-letter queue. Inside the queue, **Send and receive messages** is a good place to play. Remember that polling there also counts as a receive.

### A FIFO queue

```bash
FIFO_URL=$(aws sqs create-queue --queue-name notes-payments.fifo \
  --attributes FifoQueue=true,ContentBasedDeduplication=true --query QueueUrl --output text)

aws sqs send-message --queue-url "$FIFO_URL" \
  --message-body '{"account":"A1","amount":100}' --message-group-id A1
```

With `ContentBasedDeduplication` the same body sent again within 5 minutes is ignored. If two equal bodies can be two real payments, turn it off and send your own `--message-deduplication-id`.

## Lambda as the worker

Lambda polls the queue for you (an **event source mapping**), passes a batch, and deletes the messages when the function succeeds. If one message in a batch of 10 fails, all 10 come back, unless you report only the failed ones:

```python
# file: worker.py
import json
import logging

log = logging.getLogger()


def handle(job):
    if "type" not in job:
        raise ValueError("job has no type")
    # ... do the work here


def lambda_handler(event, context):
    failed = []
    for record in event["Records"]:
        try:
            handle(json.loads(record["body"]))
        except Exception:
            log.exception("message %s failed", record["messageId"])
            failed.append({"itemIdentifier": record["messageId"]})
    return {"batchItemFailures": failed}
```

This works only with `ReportBatchItemFailures` in the mapping (the function `notes-worker` must exist, and its role needs `AWSLambdaSQSQueueExecutionRole`):

```bash
QUEUE_ARN=$(aws sqs get-queue-attributes --queue-url "$QUEUE_URL" --attribute-names QueueArn \
  --query Attributes.QueueArn --output text)

MAPPING=$(aws lambda create-event-source-mapping --function-name notes-worker \
  --event-source-arn "$QUEUE_ARN" --batch-size 10 \
  --function-response-types ReportBatchItemFailures \
  --scaling-config MaximumConcurrency=5 --query UUID --output text)
```

`MaximumConcurrency` limits how many copies work on this queue, for example to protect a database.

## What is billed

Each API request: send, receive (also an empty one), delete. Every 64 KB of payload counts as one request. A batch of up to 10 messages is one request if it is small, so batching saves money. FIFO costs more than standard. Prices: [aws.amazon.com/sqs/pricing](https://aws.amazon.com/sqs/pricing/).

## Clean up

```bash
aws lambda delete-event-source-mapping --uuid "$MAPPING"
aws sqs delete-queue --queue-url "$QUEUE_URL"
aws sqs delete-queue --queue-url "$DLQ_URL"
aws sqs delete-queue --queue-url "$FIFO_URL"
rm -f queue.json
```

After a delete, wait 60 seconds before you create a queue with the same name.

## Common mistakes

- **Forgetting to delete** the message: it comes back again and again.
- **Visibility timeout shorter than the job**: two workers do the same job.
- **Believing that receive removes the message.** It does not.
- **Large files in the message.** Send the S3 key instead.
- **Scaling workers on CPU.** Scale on queue length or on the age of the oldest message.

---
[Section overview](README.md) · [Quick view](notes.md) | [Amazon SNS](02-sns.md) →
