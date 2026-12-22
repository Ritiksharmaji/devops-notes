# Amazon SNS

> Part of **Application services** (GeeksforGeeks AWS tutorial, section 8). Notes are in my own words.

## What it is

**Amazon SNS** (Simple Notification Service) is **publish / subscribe**. A publisher sends one message to a **topic**. SNS pushes a copy to every **subscription** of the topic. The publisher does not know who listens.

```
                         ┌──► SQS queue: invoices
order service ──► topic ─┼──► SQS queue: shipping
                         ├──► Lambda: update statistics
                         └──► e-mail: shop owner
```

| | SQS | SNS |
|---|---|---|
| Model | Queue, consumers **pull** | Topic, SNS **pushes** |
| Who gets a message | One consumer | Every subscriber |
| Stores messages | Yes, up to 14 days | No (only retries) |
| Consumer is offline | Message waits | Retried for a time, then lost without a DLQ |

They work best **together**: SNS to copy the message, one SQS queue per consumer to keep it safe. This is the **fan-out** pattern.

## Who can subscribe

| For programs (A2A) | For people (A2P) |
|---|---|
| SQS, Lambda, HTTP/S endpoint, Amazon Data Firehose | E-mail, SMS, mobile push, chat (Slack through Amazon Q Developer in chat applications) |

- E-mail and HTTP/S must **confirm** the subscription first.
- **SMS**: a new account is in the SMS sandbox, which sends only to numbers that you verified. India and many other countries also require sender registration.
- E-mail is plain text for simple alerts. For real customer mails use Amazon **SES**.

## Standard and FIFO topics

- **Standard**: best-effort order, a duplicate is possible, very high speed, all subscriber types.
- **FIFO** (name ends in `.fifo`): order per message group, no duplicates inside 5 minutes. In practice you connect it to SQS queues.

## If delivery fails

- For SQS and Lambda, SNS keeps trying for 23 days (this covers problems on the AWS side).
- For HTTP/S you can set your own retry policy, at most one hour in total.
- Wrong permissions or a deleted queue are **not** retried: the message is lost.

Add a **dead-letter queue to the subscription** to catch such messages.

## Hands-on: fan-out to two queues with a filter

**Cost:** billable per request; the first 1 million SNS requests a month are free, SQS has its own free million.

```bash
export AWS_REGION=ap-south-1
ACCOUNT=111122223333          # your account id

TOPIC_ARN=$(aws sns create-topic --name notes-orders --query TopicArn --output text)

BILL_URL=$(aws sqs create-queue --queue-name notes-billing --query QueueUrl --output text)
SHIP_URL=$(aws sqs create-queue --queue-name notes-shipping --query QueueUrl --output text)
```

**A queue does not accept messages from SNS by itself.** Its policy must allow this topic. This step is forgotten most often: everything looks fine and no message arrives.

```bash
allow_topic() {     # $1 = queue name, $2 = queue URL
  jq -n --arg q "arn:aws:sqs:$AWS_REGION:$ACCOUNT:$1" --arg t "$TOPIC_ARN" '{
    Policy: ({
      Version: "2012-10-17",
      Statement: [{
        Effect: "Allow",
        Principal: { Service: "sns.amazonaws.com" },
        Action: "sqs:SendMessage",
        Resource: $q,
        Condition: { ArnEquals: { "aws:SourceArn": $t } }
      }]
    } | tojson)
  }' > policy-$1.json
  aws sqs set-queue-attributes --queue-url "$2" --attributes file://policy-$1.json
}

allow_topic notes-billing "$BILL_URL"
allow_topic notes-shipping "$SHIP_URL"
```

Now subscribe. Billing gets everything; shipping gets only paid orders:

```bash
aws sns subscribe --topic-arn "$TOPIC_ARN" --protocol sqs \
  --notification-endpoint arn:aws:sqs:$AWS_REGION:$ACCOUNT:notes-billing \
  --attributes RawMessageDelivery=true

cat > ship-attributes.json <<'EOF'
{
  "RawMessageDelivery": "true",
  "FilterPolicyScope": "MessageAttributes",
  "FilterPolicy": "{\"event\":[\"order_paid\"],\"weightKg\":[{\"numeric\":[\"<\",30]}]}"
}
EOF
SHIP_SUB=$(aws sns subscribe --topic-arn "$TOPIC_ARN" --protocol sqs \
  --notification-endpoint arn:aws:sqs:$AWS_REGION:$ACCOUNT:notes-shipping \
  --attributes file://ship-attributes.json --return-subscription-arn \
  --query SubscriptionArn --output text)
```

Publish and read:

```bash
aws sns publish --topic-arn "$TOPIC_ARN" \
  --message '{"orderId":"o-101"}' \
  --message-attributes '{"event":{"DataType":"String","StringValue":"order_paid"},"weightKg":{"DataType":"Number","StringValue":"4"}}'

aws sns publish --topic-arn "$TOPIC_ARN" \
  --message '{"orderId":"o-102"}' \
  --message-attributes '{"event":{"DataType":"String","StringValue":"order_created"}}'

aws sqs receive-message --queue-url "$BILL_URL" --wait-time-seconds 5 --max-number-of-messages 10
aws sqs receive-message --queue-url "$SHIP_URL" --wait-time-seconds 5 --max-number-of-messages 10
```

Billing should see both orders, shipping only `o-101`.

**In the console:** SNS → Topics → Create topic → Create subscription. If you subscribe the queue from the **SQS** page ("Subscribe to Amazon SNS topic"), the console writes the queue policy for you.

## Filter policies

A subscription without a filter gets everything. Rules of a filter:

- Several **keys** = AND. Several **values** of one key = OR.
- A message without the attribute does not match.
- `FilterPolicyScope` is `MessageAttributes` (default, free) or `MessageBody` (looks inside the JSON body, billed by the data scanned).
- A change can take up to **15 minutes** to work everywhere.

| You want | Policy |
|---|---|
| One of two values | `{"event": ["order_paid", "order_refunded"]}` |
| Everything except | `{"event": [{"anything-but": ["test"]}]}` |
| Begins with | `{"event": [{"prefix": "order_"}]}` |
| Number range | `{"amount": [{"numeric": [">=", 100, "<", 500]}]}` |
| Attribute must exist | `{"coupon": [{"exists": true}]}` |

## Raw message delivery

By default SNS packs your message into its own JSON with `Type`, `MessageId`, `TopicArn` and `Message`, where `Message` is a string. The consumer has to parse twice. With `RawMessageDelivery=true` (SQS, HTTP/S, Firehose) the body is exactly what you published.

## Limits and price

- Message size: 256 KiB by default, up to 1 MiB if you set `MaximumMessageSize` on the topic.
- 12.5 million subscriptions per standard topic, 100 per FIFO topic.
- Billed: publish requests (each 64 KB counts as one) and deliveries by type. Delivery to SQS and Lambda has no per-message fee. SMS is the expensive one. Prices: [aws.amazon.com/sns/pricing](https://aws.amazon.com/sns/pricing/).

## Clean up

```bash
aws sns unsubscribe --subscription-arn "$SHIP_SUB"
aws sns delete-topic --topic-arn "$TOPIC_ARN"       # also removes the other subscriptions
aws sqs delete-queue --queue-url "$BILL_URL"
aws sqs delete-queue --queue-url "$SHIP_URL"
rm -f policy-notes-billing.json policy-notes-shipping.json ship-attributes.json
```

---
← [Amazon SQS](01-sqs.md) | [Section overview](README.md) · [Quick view](notes.md) | [SNS with the CLI](03-sns-with-the-cli.md) →
