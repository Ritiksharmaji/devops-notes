# Amazon Kinesis

> Part of **Application services** (GeeksforGeeks AWS tutorial, section 8). Notes are in my own words.

## What it is

**Kinesis** is the AWS family for **streaming data**: many small records that never stop, such as clicks, sensor values, app logs or GPS positions. You want to use them within seconds, not in tomorrow's report.

| Service | Job | Old name |
|---|---|---|
| **Kinesis Data Streams** | Stores the stream for a time; your own consumers read it, also again | – |
| **Amazon Data Firehose** | Carries the stream into S3, Redshift, OpenSearch, Splunk and others. No consumer code | Kinesis Data Firehose |
| **Amazon Managed Service for Apache Flink** | Calculates on the stream: averages per minute, joins, alarms | Kinesis Data Analytics |
| **Kinesis Video Streams** | Video from cameras | – |

> **Status:** *Kinesis Data Analytics for SQL* was shut down on 27 January 2026. The Flink service took its place. Firehose lives on, but its **Snowflake** destination closes for new customers on 14 January 2027.

```
apps, devices ──► Data Streams ──┬──► Lambda           (react now)
                                 ├──► Flink            (calculate)
                                 └──► Firehose ──► S3  (keep for ever)
```

## Data Streams: how it works

| Word | Meaning |
|---|---|
| **Record** | Partition key + data + sequence number. 1 MB by default, up to 10 MiB if you allow it on the stream |
| **Shard** | One lane of the stream with a fixed speed |
| **Partition key** | Decides the shard. Same key → same shard → **order is kept** |
| **Sequence number** | Position inside the shard |
| **Retention** | 24 hours by default, up to 365 days |
| **Consumer** | A program that reads and remembers its position (**checkpoint**) |

One shard can do:

- **write**: 1 MB/s **or** 1,000 records/s,
- **read**: 2 MB/s, shared by all normal consumers. With **enhanced fan-out** each consumer gets its own 2 MB/s (extra cost).

```
How many shards?  5,000 records/s of 0.5 KB
  by size:    2.5 MB/s ÷ 1 MB/s   = 3
  by records: 5,000 ÷ 1,000       = 5   ← the larger number wins
```

A bad partition key gives a **hot shard**: with `country` as the key, nearly everything goes to one lane. Use something with many values, such as a user or device id.

### Capacity modes

| Mode | You set | Choose it for |
|---|---|---|
| **On-demand** | Nothing; AWS adds shards. A new stream starts with 4 MB/s write | Unknown or changing traffic |
| **Provisioned** | The number of shards | Steady traffic that you know, lowest cost |

There is also **On-demand Advantage**, an account setting for large users with another price model.

## Hands-on: write and read

**Billable, and not in the AWS free tier.** A stream costs money **per hour while it exists**, even when it is empty, plus the data. Delete it after the test.

```bash
export AWS_REGION=ap-south-1
STREAM=notes-clicks

aws kinesis create-stream --stream-name $STREAM \
  --stream-mode-details StreamMode=ON_DEMAND
aws kinesis wait stream-exists --stream-name $STREAM

aws kinesis put-record --stream-name $STREAM --partition-key user-42 \
  --cli-binary-format raw-in-base64-out \
  --data '{"user":42,"page":"/pricing"}'
```

The answer tells the shard and the sequence number. Put it again with the same key: same shard.

Reading by hand needs a **shard iterator**, a pointer into one shard:

```bash
SHARD=$(aws kinesis put-record --stream-name $STREAM --partition-key user-42 \
  --cli-binary-format raw-in-base64-out --data '{"user":42,"page":"/buy"}' \
  --query ShardId --output text)

ITERATOR=$(aws kinesis get-shard-iterator --stream-name $STREAM --shard-id "$SHARD" \
  --shard-iterator-type TRIM_HORIZON --query ShardIterator --output text)

aws kinesis get-records --shard-iterator "$ITERATOR" --query 'Records[].[PartitionKey,Data]' --output text
```

- `TRIM_HORIZON` = from the oldest record; `LATEST` = only new ones; `AT_TIMESTAMP` = from a time.
- `Data` is base64. Decode one with `echo … | base64 --decode`.
- An iterator is valid for 5 minutes. Each answer brings the next one.
- An empty answer does not mean the shard is empty. Ask again with `NextShardIterator`.

In real life nobody reads like this. Use **Lambda** (it polls, batches and checkpoints for you) or the **Kinesis Client Library**.

### Lambda as consumer

```python
# file: consumer.py
import base64
import json


def lambda_handler(event, context):
    for record in event["Records"]:
        kinesis = record["kinesis"]
        try:
            click = json.loads(base64.b64decode(kinesis["data"]))
            print(json.dumps({"user": click["user"], "page": click["page"]}))
        except (ValueError, KeyError):
            # tell Lambda where to start again
            return {"batchItemFailures": [{"itemIdentifier": kinesis["sequenceNumber"]}]}
    return {"batchItemFailures": []}
```

Inside a shard Lambda keeps the order, so one bad record **blocks its shard** until it succeeds, or until it is too old. Always limit the retries:

```bash
STREAM_ARN=$(aws kinesis describe-stream-summary --stream-name $STREAM \
  --query StreamDescriptionSummary.StreamARN --output text)

# the function notes-clicks must exist, with AWSLambdaKinesisExecutionRole on its role
MAPPING=$(aws lambda create-event-source-mapping --function-name notes-clicks \
  --event-source-arn "$STREAM_ARN" --starting-position LATEST --batch-size 100 \
  --maximum-retry-attempts 3 --bisect-batch-on-function-error \
  --function-response-types ReportBatchItemFailures --query UUID --output text)
```

## Firehose: into S3 without code

Firehose collects records until a **size** (MB) or a **time** (seconds) is reached, then writes one file. So it is **near real time**, not instant. It can convert the format (JSON to Parquet), compress, and call a Lambda function for changes.

```bash
ACCOUNT=111122223333          # your account id
BUCKET=notes-clicks-$ACCOUNT
ROLE=notes-firehose-role
aws s3api create-bucket --bucket $BUCKET \
  --create-bucket-configuration LocationConstraint=$AWS_REGION

cat > trust.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "firehose.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF
cat > access.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:AbortMultipartUpload", "s3:GetBucketLocation", "s3:GetObject",
                 "s3:ListBucket", "s3:ListBucketMultipartUploads", "s3:PutObject"],
      "Resource": ["arn:aws:s3:::$BUCKET", "arn:aws:s3:::$BUCKET/*"]
    }
  ]
}
EOF
aws iam create-role --role-name $ROLE --assume-role-policy-document file://trust.json
aws iam put-role-policy --role-name $ROLE --policy-name to-s3 --policy-document file://access.json

cat > destination.json <<EOF
{
  "RoleARN": "arn:aws:iam::$ACCOUNT:role/$ROLE",
  "BucketARN": "arn:aws:s3:::$BUCKET",
  "Prefix": "clicks/!{timestamp:yyyy/MM/dd}/",
  "ErrorOutputPrefix": "errors/!{firehose:error-output-type}/",
  "BufferingHints": { "SizeInMBs": 5, "IntervalInSeconds": 60 },
  "CompressionFormat": "GZIP"
}
EOF
aws firehose create-delivery-stream --delivery-stream-name notes-clicks-to-s3 \
  --delivery-stream-type DirectPut \
  --extended-s3-destination-configuration file://destination.json

aws firehose put-record --delivery-stream-name notes-clicks-to-s3 \
  --cli-binary-format raw-in-base64-out --record '{"Data":"{\"user\":42,\"page\":\"/pricing\"}\n"}'
```

Wait until the stream is `ACTIVE` before you put the first record (about a minute). The `\n` at the end is important: Firehose does not add a line break, and without it all JSON records of a file stand in one line.

`DirectPut` means apps write to Firehose directly. With `KinesisStreamAsSource` it reads from a data stream.

## Apache Flink

Use the managed Flink service when you must calculate **over time**: "failed logins per user in the last 5 minutes", "average temperature per machine". You write a Flink app in Java, Scala, Python or SQL; AWS runs and scales it and saves its state. You pay while it runs, also without data. For small rules on single records, Lambda is enough.

## Kinesis or SQS?

| | Kinesis Data Streams | SQS |
|---|---|---|
| Idea | A log that many read | A list of jobs |
| After reading | Record **stays** until the retention ends | Message is **deleted** by the consumer |
| Several independent readers | Yes, each at its own position | No (use SNS + one queue each) |
| Read old data again | Yes | No |
| Order | Per partition key | Only FIFO queues, per group |
| Scaling | Shards | By itself |
| Single failed item | Blocks its shard | Comes back alone; DLQ |
| Typical use | Clicks, metrics, IoT, change events | E-mails, image jobs, orders |

Ask: *is it a job to be done once, or a fact that several systems want to see?* Job → SQS. Fact in large numbers → Kinesis.

Kinesis got **queues** on on-demand streams, which track each record one by one like SQS. The line between the two is softer now, but SQS stays the simple choice for jobs.

And **Amazon MSK** is managed Apache Kafka. Take it if you already use Kafka tools.

## What is billed

- **Data Streams**: on-demand per stream-hour and per GB written and read; provisioned per shard-hour and per write unit; extra for longer retention and enhanced fan-out.
- **Firehose**: per GB taken in (small records are rounded up), extra for format conversion.
- **Flink**: per processing unit and hour.

Prices: [Data Streams](https://aws.amazon.com/kinesis/data-streams/pricing/), [Firehose](https://aws.amazon.com/firehose/pricing/), [Flink](https://aws.amazon.com/managed-service-apache-flink/pricing/).

## Clean up

```bash
aws lambda delete-event-source-mapping --uuid "$MAPPING"
aws firehose delete-delivery-stream --delivery-stream-name notes-clicks-to-s3
aws kinesis delete-stream --stream-name $STREAM --enforce-consumer-deletion
aws s3 rm s3://$BUCKET --recursive
aws s3api delete-bucket --bucket $BUCKET
aws iam delete-role-policy --role-name $ROLE --policy-name to-s3
aws iam delete-role --role-name $ROLE
rm -f trust.json access.json destination.json
```

## Common mistakes

- **`ProvisionedThroughputExceededException`**: too few shards or a hot key. Use a better key, batch with `put-records`, retry with waiting time.
- **`put-records` answers 200 but some records failed.** Check `FailedRecordCount` and send those again.
- **24 hours are over**: a consumer that was broken all weekend has lost data. Raise the retention and watch the metric `IteratorAgeMilliseconds`.
- **Thousands of tiny files in S3** because of a very small Firehose buffer.

---
← [API Gateway](07-api-gateway.md) | [Section overview](README.md) · [Quick view](notes.md) | [EventBridge](09-eventbridge.md) →
