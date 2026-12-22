# Application services — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [SQS](01-sqs.md) | A queue: one consumer takes the job, does it, deletes it |
| 2 | [SNS](02-sns.md) | A topic: every subscriber gets a copy |
| 3 | [SNS with the CLI](03-sns-with-the-cli.md) | An alert topic with e-mail, usable in scripts |
| 4 | [S3 → SNS](04-s3-notifications-to-sns.md) | A bucket reports new and deleted files |
| 5 | [SWF](05-swf.md) | Old workflow service; use Step Functions |
| 6 | [Elastic Transcoder](06-elastic-transcoder.md) | Shut down on 13 Nov 2025; use MediaConvert |
| 7 | [API Gateway](07-api-gateway.md) | HTTPS front door: routes, login, throttling |
| 8 | [Kinesis](08-kinesis.md) | Streams that many consumers can read and read again |
| 9 | [EventBridge](09-eventbridge.md) | Routes events by content; also a scheduler |
| 10 | [Step Functions](10-step-functions.md) | Runs a process with steps, retries and waits |

## Cheat sheet

```bash
# no-run  (templates)
# SQS
aws sqs create-queue --queue-name q --attributes VisibilityTimeout=60,ReceiveMessageWaitTimeSeconds=20
aws sqs send-message --queue-url URL --message-body '{"a":1}'
aws sqs receive-message --queue-url URL --max-number-of-messages 10 --wait-time-seconds 20
aws sqs delete-message --queue-url URL --receipt-handle HANDLE
aws sqs start-message-move-task --source-arn DLQ_ARN          # redrive

# SNS
aws sns create-topic --name t
aws sns subscribe --topic-arn ARN --protocol email --notification-endpoint you@example.com
aws sns publish --topic-arn ARN --subject S --message M

# S3 events (replaces the whole configuration!)
aws s3api put-bucket-notification-configuration --bucket B --notification-configuration file://n.json

# API Gateway (HTTP API)
aws apigatewayv2 create-api --name api --protocol-type HTTP --target LAMBDA_ARN
aws lambda add-permission --function-name fn --statement-id api --action lambda:InvokeFunction \
  --principal apigateway.amazonaws.com --source-arn 'arn:aws:execute-api:REGION:ACCOUNT:API_ID/*/*'

# Kinesis
aws kinesis create-stream --stream-name s --stream-mode-details StreamMode=ON_DEMAND
aws kinesis put-record --stream-name s --partition-key user-42 --data '{"a":1}' --cli-binary-format raw-in-base64-out

# EventBridge and Step Functions
aws events put-rule --name r --event-pattern file://pattern.json
aws scheduler create-schedule --name daily --schedule-expression 'cron(30 8 * * ? *)' \
  --schedule-expression-timezone Asia/Kolkata --flexible-time-window Mode=OFF --target file://target.json
aws stepfunctions start-execution --state-machine-arn ARN --input '{"orderId":"o-1"}'
```

## Which one when

| You need | Take |
|---|---|
| One job done once, later | **SQS** |
| The same message for several systems | **SNS → one SQS queue each** (fan-out) |
| A mail or SMS to people | **SNS** (real customer mail: SES) |
| React to something in AWS, route by content | **EventBridge** |
| Run at 8:30 every day | **EventBridge Scheduler** |
| Several steps, retries, approval | **Step Functions** |
| A flood of records, many readers, replay | **Kinesis Data Streams** |
| Records into S3 without code | **Amazon Data Firehose** |
| An HTTPS API in front of Lambda | **API Gateway HTTP API** |
| API keys, cache, WAF, private API | **API Gateway REST API** |
| Convert videos | **MediaConvert** |

| | SQS standard | SQS FIFO | Kinesis |
|---|---|---|---|
| Order | Best effort | Per message group | Per partition key |
| Duplicates | Possible | Removed within 5 min | Possible |
| Kept | 4 days, max 14 | 4 days, max 14 | 24 h, max 365 days |
| After reading | Deleted by the consumer | Deleted by the consumer | Stays |

## Traps to remember

- Receiving from SQS only **hides** a message. You must delete it.
- Visibility timeout for Lambda: at least **6 ×** the function timeout.
- DLQ without an alarm = lost and forgotten messages.
- SNS → SQS needs a **queue policy**. S3 → SNS needs a **topic policy**.
- A topic encrypted with `alias/aws/sns` can't receive messages from AWS services.
- `put-bucket-notification-configuration` **replaces** everything.
- S3 keys in events are URL-encoded (`my+cat.jpg`).
- API Gateway 500 with no Lambda log = missing `add-permission`.
- HTTP API timeout is 30 s, no matter how long Lambda may run.
- One bad Kinesis record blocks its shard. Limit the retries.
- EventBridge pattern values are always lists.
- Step Functions state data: 256 KiB at most.
- Gone: Elastic Transcoder, MediaStore, Kinesis Data Analytics for SQL.

### One line to remember

**SQS holds work, SNS copies news, EventBridge routes events, Kinesis keeps a stream, Step Functions leads the process.**

## Practice questions

**1. What is the visibility timeout, and what happens if it is too short?**

<details><summary>Answer</summary>

The time a received message is hidden from other consumers (default 30 s). If the job takes longer, the message becomes visible again and a second consumer does the same work. Make it longer than the job, extend it with `change-message-visibility`, and write idempotent consumers.

</details>

**2. How do you send one order event to billing, shipping and statistics so that nothing is lost when one of them is down?**

<details><summary>Answer</summary>

Publish to an SNS topic with one SQS queue per consumer. Each queue keeps the messages until its consumer is back. Add a DLQ to each queue.

</details>

**3. Long polling or short polling?**

<details><summary>Answer</summary>

Long polling (`WaitTimeSeconds` up to 20). It waits for a message instead of answering empty, so you make fewer requests, pay less and get messages sooner.

</details>

**4. When is FIFO worth it, and what does the message group id do?**

<details><summary>Answer</summary>

When order or duplicates matter, such as payments of one account. Messages with the same group id are processed one after the other; different groups run in parallel. FIFO costs more and has throughput limits.

</details>

**5. HTTP API or REST API?**

<details><summary>Answer</summary>

HTTP API for normal Lambda or container backends: cheaper and simpler, with JWT login and CORS. REST API if you need API keys and usage plans, request validation, caching, direct WAF or a private API.

</details>

**6. Kinesis or SQS for click tracking that is read by a dashboard and a fraud check?**

<details><summary>Answer</summary>

Kinesis Data Streams. Both read the same records at their own position, order per user is kept, and old data can be read again. With SQS a message is gone after one consumer deletes it.

</details>

**7. An interviewer asks about Elastic Transcoder and SWF. What do you say?**

<details><summary>Answer</summary>

Elastic Transcoder converted media files; AWS shut it down in November 2025, and MediaConvert replaces it. SWF still works, but you must run the decider and workers yourself. New workflows use Step Functions.

</details>

**8. How do you see that a queue has problems?**

<details><summary>Answer</summary>

Watch `ApproximateAgeOfOldestMessage` (workers too slow) and the number of visible messages, and set an alarm on the DLQ for more than 0 messages.

</details>
