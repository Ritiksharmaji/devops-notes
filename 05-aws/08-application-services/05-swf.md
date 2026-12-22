# Amazon SWF

> Part of **Application services** (GeeksforGeeks AWS tutorial, section 8). Notes are in my own words.

> **Status (December 2026):** SWF still runs and is not on AWS's list of services in maintenance or sunset, but it is an old service (2012) and its product page itself points to **AWS Step Functions** for low-code workflows. **For new work, use [Step Functions](10-step-functions.md).** Learn SWF to understand old systems and interview questions.

## What it is

**Amazon SWF** (Simple Workflow Service) keeps the state of a long process that has many steps, for example an order: check the card → pack → ship → send the invoice. It remembers which step is done, hands out the next one, and notices when a worker is too slow.

SWF does **not** run your code. Your own programs (on EC2, in containers, or in your office) ask SWF for work.

## The parts

| Part | Meaning |
|---|---|
| **Domain** | A container that keeps workflows apart, for example `test` and `production` |
| **Workflow execution** | One running process, for example order 101 |
| **Workflow starter** | The program that starts an execution |
| **Activity** | One step, for example "charge the card" |
| **Activity worker** | Your program that does activities. It polls SWF for tasks |
| **Decider** | Your program that looks at the history and says what comes next |
| **Task list** | A named list that connects tasks with workers |
| **Event history** | The complete log of everything that happened |

```
starter ──start──► SWF ◄──poll── decider           "history so far → next: charge card"
                    ▲
                    └──poll── activity worker       "charged, here is the receipt number"
```

The special thing is the **decider**: the control flow is normal code that you write, deploy and keep running. That gives all freedom, and a lot of work.

## Facts

- An execution can last up to **1 year**.
- A task is given to one worker only; SWF never gives the same task out twice at the same moment.
- Tasks wait in SWF until a worker asks, so workers can sit behind a firewall.
- Human steps are possible: an activity can simply wait for a person.
- 100 domains per account, and a domain can **only be deprecated, not deleted**. Deprecated ones count too.
- The **AWS Flow Framework** (Java, Ruby) hides the polling behind normal-looking code.

## What it looks like in the CLI

These commands show the idea. They leave a deprecated domain behind, so don't run them just for fun.

```bash
# no-run  (a domain can't be deleted)
export AWS_REGION=ap-south-1
aws swf register-domain --name notes-demo --workflow-execution-retention-period-in-days 1
aws swf register-workflow-type --domain notes-demo --name order --workflow-version 1.0
aws swf register-activity-type --domain notes-demo --name charge-card --activity-version 1.0

aws swf start-workflow-execution --domain notes-demo --workflow-id order-101 \
  --workflow-type name=order,version=1.0 --task-list name=order-deciders \
  --execution-start-to-close-timeout 3600 --task-start-to-close-timeout 60 --child-policy TERMINATE

# the decider asks for a decision task, a worker asks for an activity task
aws swf poll-for-decision-task --domain notes-demo --task-list name=order-deciders
aws swf poll-for-activity-task --domain notes-demo --task-list name=payments

aws swf deprecate-domain --name notes-demo
```

This is safe; it only lists what you have:

```bash
aws swf list-domains --registration-status REGISTERED --region ap-south-1
```

## SWF or Step Functions?

| | SWF | Step Functions |
|---|---|---|
| Flow is written as | Your own decider program | A JSON definition (Amazon States Language) or drag and drop |
| Who runs the flow logic | You | AWS |
| Calls AWS services | Through your workers | Directly, more than 200 services |
| Retries and error handling | You program them | `Retry` and `Catch` in the definition |
| Seeing a run | A list of events | A picture with input and output of each step |
| External workers | Yes, always | Yes: activities or task tokens |
| Longest run | 1 year | 1 year (Standard), 5 minutes (Express) |
| Signals from outside, child workflows | Built in | Task tokens, nested executions |
| New projects | No | **Yes** |

If the team prefers to write the flow in normal code, look at **Lambda durable functions**. They fill the place SWF once had.

## SWF or SQS?

SQS moves single messages and knows nothing about the process. SWF knows the whole process: which step, which order, what is finished. If you catch yourself building "step 3 of 7" flags around SQS, you need a workflow service.

## If you have an old SWF system

1. Draw the decider logic as states: tasks, choices, waits, parallel parts.
2. Build it in Step Functions; keep the old workers first through **activities** or `.waitForTaskToken`.
3. Send new executions to Step Functions. Let the running ones finish in SWF.
4. Replace workers with Lambda or ECS tasks step by step.

## What is billed

Started executions, tasks and signals, and each day an execution stays open or is kept in the history. Prices: [aws.amazon.com/swf/pricing](https://aws.amazon.com/swf/pricing/).

---
← [S3 event notifications to SNS](04-s3-notifications-to-sns.md) | [Section overview](README.md) · [Quick view](notes.md) | [Elastic Transcoder and MediaConvert](06-elastic-transcoder.md) →
