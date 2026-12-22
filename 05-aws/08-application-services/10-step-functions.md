# AWS Step Functions (my addition)

> Part of **Application services** (GeeksforGeeks AWS tutorial, section 8). Notes are in my own words.

## What it is

**AWS Step Functions** runs a process with several steps. You describe the steps in JSON (or draw them in **Workflow Studio**), and AWS runs them, repeats failed ones, waits, branches, and shows every run as a picture. The description is a **state machine**; one run is an **execution**.

It is the modern answer to what [SWF](05-swf.md) did.

**Why not one Lambda that calls the others?** Then you pay while it waits, it can hit its timeout, and after a crash nobody knows which step was finished.

```
Start ─► Check order ─► total > 500? ──yes──► Ask a person ─► Charge card ─► End
                              └────────no───────────────────────►┘    │ error
                                                                      └► Refund ─► Fail
```

## Standard or Express

The type cannot be changed later.

| | Standard | Express |
|---|---|---|
| Longest run | 1 year | 5 minutes |
| Runs each step | Exactly once (apart from your own retries) | At least once (async), at most once (sync) |
| Billed by | **State transitions** | Number of runs, duration, memory |
| History | In the console for 90 days | Only in CloudWatch Logs, if you turn it on |
| Good for | Orders, payments, approvals | Many short runs, streaming, API backends |

## The states

| State | Does |
|---|---|
| **Task** | Work: Lambda, ECS task, or a direct call of an AWS API (DynamoDB, SNS, SQS …) |
| **Choice** | If / else |
| **Wait** | Pauses for seconds or until a time. No compute cost |
| **Parallel** | Several branches at the same time |
| **Map** | The same steps for each item of a list |
| **Pass** | Changes or adds data |
| **Succeed / Fail** | Ends the run |

The language is **Amazon States Language**. New definitions use **JSONata** for expressions, written as `{% … %}`. Older examples use JSONPath with `$.total`, `InputPath` and `ResultPath`.

## Hands-on: a small order flow

**Cost:** Standard has 4,000 free state transitions every month; one run here uses fewer than ten.

This flow needs no Lambda function, so you can see the logic alone:

```bash
export AWS_REGION=ap-south-1
ACCOUNT=111122223333          # your account id
ROLE=notes-sfn-role

cat > order.asl.json <<'EOF'
{
  "Comment": "Check an order and decide what happens",
  "QueryLanguage": "JSONata",
  "StartAt": "CheckOrder",
  "States": {
    "CheckOrder": {
      "Type": "Choice",
      "Choices": [
        { "Condition": "{% $not($exists($states.input.total)) %}", "Next": "BadOrder" },
        { "Condition": "{% $states.input.total > 500 %}", "Next": "CoolDown" }
      ],
      "Default": "Approve"
    },
    "CoolDown": { "Type": "Wait", "Seconds": 5, "Next": "Approve" },
    "Approve": {
      "Type": "Pass",
      "Output": {
        "orderId": "{% $states.input.orderId %}",
        "status": "approved",
        "tax": "{% $round($states.input.total * 0.18, 2) %}"
      },
      "End": true
    },
    "BadOrder": { "Type": "Fail", "Error": "BadOrder", "Cause": "total is missing" }
  }
}
EOF

aws stepfunctions validate-state-machine-definition --definition file://order.asl.json
```

Create it and start it:

```bash
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Principal": { "Service": "states.amazonaws.com" }, "Action": "sts:AssumeRole" }
  ]
}
EOF
aws iam create-role --role-name $ROLE --assume-role-policy-document file://trust.json

SM_ARN=$(aws stepfunctions create-state-machine --name notes-order \
  --definition file://order.asl.json \
  --role-arn arn:aws:iam::$ACCOUNT:role/$ROLE \
  --query stateMachineArn --output text)

RUN=$(aws stepfunctions start-execution --state-machine-arn "$SM_ARN" \
  --input '{"orderId":"o-101","total":900}' --query executionArn --output text)

aws stepfunctions describe-execution --execution-arn "$RUN" --query '{status:status,output:output}'
aws stepfunctions get-execution-history --execution-arn "$RUN" --query 'events[].type'
```

After about five seconds the status is `SUCCEEDED`, and the output is `{"orderId":"o-101","status":"approved","tax":162}`. An order without `total` ends as `FAILED` with the error `BadOrder`.

The role is empty here, because no step calls AWS. As soon as you add a Task, give it exactly the needed action, for example `lambda:InvokeFunction` on one function.

**In the console:** Step Functions → Create state machine → drag the states → Execute. Click a step to see its input and output. This view is the best part of the service.

## Real tasks: retry and catch

```json
{
  "ChargeCard": {
    "Type": "Task",
    "Resource": "arn:aws:states:::lambda:invoke",
    "Arguments": {
      "FunctionName": "arn:aws:lambda:ap-south-1:111122223333:function:notes-charge:live",
      "Payload": "{% $states.input %}"
    },
    "Output": "{% $states.result.Payload %}",
    "TimeoutSeconds": 30,
    "Retry": [
      {
        "ErrorEquals": ["Lambda.ServiceException", "Lambda.TooManyRequestsException", "States.Timeout"],
        "IntervalSeconds": 2,
        "BackoffRate": 2,
        "MaxAttempts": 4,
        "JitterStrategy": "FULL"
      }
    ],
    "Catch": [
      { "ErrorEquals": ["States.ALL"], "Next": "ReleaseStock" }
    ],
    "Next": "SendReceipt"
  }
}
```

- **Retry** waits 2, 4, 8, 16 seconds (with some random part). Retry only errors that can go away.
- **Catch** goes to another state when nothing helps. With it you build the **saga pattern**: undo the earlier steps in reverse order.
- A repeated payment is dangerous, so the function must be idempotent (send an order id as the idempotency key).

### Ways to wait for a result

| End of the `Resource` | Meaning |
|---|---|
| nothing | Call and go on with the answer |
| `.sync` | Wait until the job is finished (ECS task, Glue job). Standard only |
| `.waitForTaskToken` | Stop until somebody sends the token back, for example after a human approval. Standard only |

## Step Functions or something else?

| Situation | Take |
|---|---|
| Steps over several AWS services, a picture for operations | **Step Functions** |
| The flow lives in the code of one team, written as code | **Lambda durable functions** |
| One event, many independent reactions | **EventBridge** or SNS |
| One kind of background job | **SQS + Lambda** |
| Data pipelines with many schedules | Airflow (Amazon MWAA) |

**Orchestration** = one conductor knows all steps (Step Functions). **Choreography** = services react to events, nobody knows the whole process (EventBridge). Use the first inside one process and the second between teams.

## Clean up

```bash
aws stepfunctions delete-state-machine --state-machine-arn "$SM_ARN"
aws iam delete-role --role-name $ROLE
rm -f order.asl.json trust.json
```

## Common mistakes

- **Big data in the state**: input and output are limited to 256 KiB. Save it in S3 and pass the key.
- **Calling a Lambda only to write to DynamoDB or send to SNS.** A Task can do this directly.
- **No `TimeoutSeconds`**: a step that never answers can hang for up to a year.
- **A loop that polls every second** in a Standard flow: each pass costs transitions. Use `.sync` or a token.
- **Two runs for the same order**: use the order id as the execution name; the name must be unique.

Prices: [aws.amazon.com/step-functions/pricing](https://aws.amazon.com/step-functions/pricing/).

---
← [EventBridge](09-eventbridge.md) | [Section overview](README.md) · [Quick view](notes.md)
