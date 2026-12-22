# AWS interview questions and certification — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [50 interview questions](01-interview-questions.md) | Grouped by area; say the answer aloud first |
| 2 | [Scenario questions](02-scenario-questions.md) | Design and troubleshooting, with a method |
| 3 | [Certification path](03-certification-path.md) | Current exams, retired ones, 8-week plan |
| 4 | [Career notes](04-career-notes.md) | Roles, skills, projects |

## Cheat sheet

The first commands in a troubleshooting question:

```bash
# no-run  (templates)
aws sts get-caller-identity                                         # am I who I think?
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=DeleteBucket
aws logs tail /aws/lambda/NAME --since 30m --follow                 # app logs
aws elbv2 describe-target-health --target-group-arn ARN             # why 502 / 503?
aws ecs describe-services --cluster C --services S --query 'services[0].events[:5]'
aws cloudformation describe-stack-events --stack-name S             # first FAILED event
aws sqs get-queue-attributes --queue-url URL --attribute-names All  # queue depth
aws ec2 describe-instance-status --instance-ids i-0abc              # status checks
```

## Which one when: the pairs that are always asked

| Pair | Short answer |
|---|---|
| Role / user | Temporary / permanent credentials |
| Security group / NACL | Stateful on the interface / stateless on the subnet |
| ALB / NLB | HTTP routing / TCP-UDP and static IP |
| Multi-AZ / read replica | Availability / read speed |
| RDS / DynamoDB | Joins and free queries / known keys at any scale |
| SQS / SNS / EventBridge | Queue / push to many / rules on events |
| SQS / Kinesis | Job done once / stream read by many |
| S3 / EBS / EFS | Objects / disk in one AZ / shared files |
| ECS / EKS | Simple AWS way / Kubernetes |
| Lambda / Fargate | Short and uneven / long and steady |
| CloudWatch / CloudTrail | How is it / who did it |
| NAT gateway / gateway endpoint | Out to the internet, billed / to S3 and DynamoDB, no charge |
| Secrets Manager / Parameter Store | Rotation / configuration |
| Peering / Transit Gateway | Two VPCs / hub for many |

## Words in the question → answer

| Words | Think of |
|---|---|
| Decouple, absorb peaks | SQS |
| Least operational overhead | Managed or serverless |
| Most cost-effective, can be interrupted | Spot |
| Shared files, many Linux servers | EFS |
| Static content worldwide | S3 + CloudFront |
| Limit all accounts | SCP |
| Unknown access pattern | S3 Intelligent-Tiering |

## Traps to remember

- Lambda's maximum timeout is **30 minutes** now. Many question banks still say 15.
- A replica or Multi-AZ is **not a backup**.
- Durability is not availability.
- VPC peering is not transitive.
- 502 = bad answer from the target, 503 = no healthy target, 504 = too slow.
- SysOps is now **CloudOps Engineer**. Database, Data Analytics and ML Specialty exams are gone.
- CloudTrail **Lake** takes no new customers since 31 May 2026. Use a trail to S3 with Athena.

### One line to remember

**Ask about the needs, draw the simple design, break it, and say the trade-off.**

## Practice questions

**1. An interviewer says "design a URL shortener". What is your first sentence?**

<details><summary>Answer</summary>

A question: how many links and clicks per day, for how long are they kept, do we need statistics, what may it cost? Then a simple design: API Gateway + Lambda + DynamoDB (key = short code), CloudFront in front, clicks sent to a queue or stream for statistics.

</details>

**2. "Our site is down." What do you do first?**

<details><summary>Answer</summary>

Find out how big it is and **what changed**. If a deployment just happened, roll back first and search for the cause afterwards. Then follow the path: DNS, CDN, load balancer, app, database.

</details>

**3. You don't know the service the interviewer asks about. What do you say?**

<details><summary>Answer</summary>

Say so, then show how you think: "I haven't used it. From the name I expect it does …; the similar service I know is …; I would check limits and price in the docs."

</details>

**4. Which certificate first for a developer who already deploys apps on EC2?**

<details><summary>Answer</summary>

Solutions Architect – Associate. Cloud Practitioner is not a requirement and would teach little new.

</details>

**5. A friend sends you a PDF with "real exam questions". Why not use it?**

<details><summary>Answer</summary>

It breaks the exam agreement and can cost the certificate. The answers are often wrong or old, and you learn nothing that helps in the job.

</details>

**6. Your design has one NAT gateway in one AZ. What does the interviewer want to hear?**

<details><summary>Answer</summary>

That it is a single point of failure: if that AZ fails, private subnets in the other AZs lose outgoing internet. Production: one per AZ or a regional NAT gateway. In dev a single one is a fair way to save money, if you say it.

</details>
