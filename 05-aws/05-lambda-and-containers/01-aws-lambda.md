# AWS Lambda

> Part of **Lambda and containers** (GeeksforGeeks AWS tutorial, section 5). Notes are in my own words.

## What it is

**AWS Lambda** runs your code without a server that you manage. You upload a function, connect it to something that starts it (a **trigger**), and AWS finds a machine, runs the code, and scales the number of copies.

- No instance to patch, no Auto Scaling group.
- No traffic means no compute charge.
- 1,000 requests at the same time means about 1,000 copies, without any setting.

The price of this comfort: a time limit, no fixed machine to log in to, and a delay when a new copy starts.

**Good for:** APIs with uneven traffic, reacting to a file upload, queue workers, scheduled jobs, glue between AWS services.
**Not so good for:** steady heavy load all day (containers are often cheaper), very long jobs, programs that need a GPU.

### A name change to know

In 2026 the docs started to say **Lambda Event Functions** for the classic Lambda function, because Lambda now has three forms:

| Form | What it runs | Length |
|---|---|---|
| **Event Functions** (the classic one, these notes) | A handler that gets one event | Up to 30 minutes per call |
| **Web Functions** | A normal HTTP server (for example Express) that handles many requests per copy | Up to 15 minutes per request |
| **MicroVMs** | An isolated small VM per user or job, controlled by you | Up to 8 hours |

The CLI, SDK and ARNs of classic functions did not change.

## How it works

```
 trigger ──event (JSON)──►  Lambda service
                               │ is a free copy ready?
                    yes ◄──────┴──────► no
                     │                   │
                     │            INIT: get the code, start the runtime,
                     │            run code outside the handler   (cold start)
                     ▼                   ▼
                  INVOKE: handler(event, context) ──► result
                     │
                  frozen, kept for a while, reused for the next event
```

| Word | Meaning |
|---|---|
| **Handler** | The method that Lambda calls, for example `lambda_function.lambda_handler` |
| **Event** | The input, a JSON object. Its shape depends on the trigger |
| **Context** | Information about this call: request id, time left |
| **Runtime** | The language version, for example `nodejs24.x`, `python3.14`, `java25` |
| **Execution environment** | One running copy (a small isolated VM). It handles **one event at a time** |
| **Execution role** | The IAM role your code uses to call AWS |
| **Layer** | A zip with shared libraries, attached to several functions |
| **Extension** | A helper process next to your code, often for monitoring |

Two different permissions are easy to mix up:

- **Execution role**: what the function may do (write to DynamoDB).
- **Resource-based policy**: who may call the function (API Gateway, S3).

## Three ways to invoke

| Way | Who waits | If your code fails | Examples |
|---|---|---|---|
| **Synchronous** | The caller waits for the answer | The caller gets the error and must retry | API Gateway, `aws lambda invoke` |
| **Asynchronous** | Lambda puts the event in its own queue and answers at once | Lambda tries **2 more times**, then drops it or sends it to an on-failure destination | S3 events, SNS, EventBridge |
| **Event source mapping** | Lambda itself reads a queue or stream and calls you with a **batch** | The batch becomes visible again (SQS) or is retried (streams) | SQS, Kinesis, DynamoDB Streams |

Every way can deliver the same event twice at some point. Write functions so that running twice does no harm (**idempotent**).

## Limits worth remembering

Checked in December 2026. "Soft" limits can be raised.

| Limit | Value |
|---|---|
| Timeout | Default 3 seconds, maximum **30 minutes** (it was 15 minutes for years, so most tutorials and exam material still say 15) |
| Memory | 128 MB to 10,240 MB; CPU grows with memory, 1,769 MB = 1 full vCPU |
| `/tmp` disk | 512 MB to 10,240 MB |
| Zip package | 50 MB for a direct upload, 250 MB unzipped with layers |
| Container image | 10 GB uncompressed |
| Payload | 6 MB request and response (sync), 1 MB (async) |
| Environment variables | 4 KB in total |
| Layers | 5 per function |
| Concurrent executions | 1,000 per Region (soft). **New accounts start lower** and grow with use |
| Scaling speed | 1,000 more copies every 10 seconds, per function |

Work longer than that? Use **Step Functions**, an ECS task, or **Lambda durable functions**, which save checkpoints and can wait for up to a year without paying for the waiting time.

## Cold starts

A **cold start** is the extra time when no free copy exists: Lambda loads the code, starts the runtime, and runs everything **outside** the handler. The next call on the same copy is **warm** and skips this.

What makes it longer: big packages, many imports, heavy frameworks (Spring), slow connections opened at start.

| Fix | How | Cost |
|---|---|---|
| Smaller package | Bundle and remove unused libraries | Free |
| More memory | More CPU, so faster start | Higher price per ms, but fewer ms |
| Create clients **outside** the handler | Reused by warm calls | Free |
| **SnapStart** | Starts from a saved snapshot. For Java 11+, Python 3.12+, .NET 8+; works on published versions | Free for Java; Python and .NET pay for the cached snapshot and each restore |
| **Provisioned concurrency** | Keeps N copies ready all the time | You pay for them even when idle |

```python
import boto3

table = boto3.resource("dynamodb").Table("notes-orders")   # runs once per copy (INIT)


def lambda_handler(event, context):                        # runs for every event
    return table.get_item(Key={"orderId": event["orderId"]}).get("Item")
```

A reused copy keeps global variables and files in `/tmp`. Good for a cache; dangerous for data of one user. Never keep state there that you cannot lose.

## Concurrency

**Concurrency** = how many events are being handled at this moment.

```
concurrency = requests per second × average duration in seconds

100 requests/s × 0.5 s = 50 copies
100 requests/s × 2 s   = 200 copies   ← slow code needs more copies
```

All functions in one Region share the account limit. When it is used up, new calls are **throttled** (error 429).

| Setting | What it does | Price |
|---|---|---|
| **Reserved concurrency** | Guarantees N copies for this function **and** never lets it go above N. `0` switches the function off | Free |
| **Provisioned concurrency** | N copies are started before the traffic | Paid |

Use reserved concurrency to protect a small database: a function that scales to 1,000 copies also opens 1,000 connections. With RDS, put **RDS Proxy** in between (see [RDS](../rds.md)).

## What is billed

1. **Requests**: the number of calls.
2. **Duration**: milliseconds × memory you configured, in **GB-seconds**. The INIT time counts too. Waiting for a slow API is also billed.
3. Extras if you use them: provisioned concurrency, `/tmp` above 512 MB, SnapStart (not Java), data transfer.

The free tier has 1 million requests and 400,000 GB-seconds per month. ARM (`arm64`, Graviton) costs less per GB-second than x86. Logs in CloudWatch are billed separately and are often a surprise. Prices: [aws.amazon.com/lambda/pricing](https://aws.amazon.com/lambda/pricing/).

```
Example: 3 million calls × 0.12 s × 0.5 GB = 180,000 GB-seconds   → below the free amount
```

More memory is not always more expensive. If double memory makes the code run twice as fast, the price is about the same and users wait less.

## Lambda in a VPC

By default a function runs outside your VPC and has internet access. Attach it to a VPC only if it must reach something private, like RDS. Then:

- choose private subnets in two zones and a security group;
- internet access needs a **NAT gateway**. A public subnet does not help, because the function gets no public IP;
- S3 and DynamoDB can be reached through a free gateway endpoint instead of NAT.

## Common mistakes

- **Timeout left at 3 seconds** for a function that calls other services.
- **Recursion**: S3 upload starts a function that writes to the same bucket, which starts it again. Use a second bucket or a prefix filter.
- **Database connection inside the handler**: slow, and it uses up connections.
- **Secrets in plain environment variables**. Read them from Secrets Manager or Parameter Store.
- **One big role for all functions**. Give each function its own small role.
- **No log retention**: log groups keep data forever unless you set a limit.

---
[Section overview](README.md) · [Quick view](notes.md) | [Create a Lambda function](02-create-a-lambda-function.md) →
