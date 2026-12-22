# AWS — quick review

The whole of AWS on one page. Each part links to its full notes. New here? Start from the [index](README.md).

## The big idea

You **rent IT by use** instead of buying servers.

- A **Region** (such as `ap-south-1`, Mumbai) holds several **Availability Zones (AZs)**: separate data-centre groups. Use at least 2 AZs for anything important.
- **Shared responsibility:** AWS secures the cloud. You secure what you put **in** it: access, data, network rules and your operating systems.

**First day:** MFA on root → stop using root → sign in through Identity Center → create a budget → pick one Region.

Full notes: [getting started](01-getting-started/README.md)

## Which service do I need?

| I want to… | Use |
|---|---|
| Rent a virtual server | **EC2** |
| Run code on an event, no servers | **Lambda** |
| Run containers | **ECS on Fargate**; **EKS** if you need Kubernetes |
| Just upload my web app | **Elastic Beanstalk**, or ECS Express Mode for a container |
| Store files | **S3** |
| Give one server a disk / many servers a folder | **EBS** / **EFS** |
| Run a relational database | **RDS** or **Aurora** |
| Look up by key at any scale | **DynamoDB** |
| Cache / analyse history | **ElastiCache** / **Redshift** |
| Serve content fast worldwide | **CloudFront** |
| Pass work between services | **SQS** (queue), **SNS** (copies), **EventBridge** (routing) |
| Run a process with steps | **Step Functions** |
| Publish an API | **API Gateway** |
| Use a ready AI model / train my own | **Bedrock** / **SageMaker AI** |
| Build infrastructure from a file | **CloudFormation** (or CDK, Terraform) |

## A normal web app

```
User ─► Route 53 (DNS) ─► CloudFront (CDN) ─► S3 (static files)
                                  │
                                  ▼
                 ┌── VPC ─────────────────────────────┐
                 │ public subnets:   load balancer    │
                 │ private subnets:  ECS or EC2 app   │ ─► SQS ─► worker
                 │ private subnets:  RDS, ElastiCache │
                 └────────────────────────────────────┘
Around it: IAM (access) · CloudWatch (health) · CloudTrail (who did what) · Budgets (cost)
```

## IAM

- **User** = long-term identity (avoid). **Role** = temporary permissions, for people, servers and services. **Policy** = the JSON with the rules.
- **Order of decision:** explicit **Deny** → wins always. Otherwise an **Allow** is needed. Otherwise → denied.
- People sign in through **Identity Center**. EC2 gets an **instance profile**, Lambda and ECS get a role. **Never put access keys in code.**

Full notes: [IAM](02-iam/README.md)

## Compute

| | EC2 | ECS on Fargate | Lambda |
|---|---|---|---|
| You manage | OS and up | The container | Only the code |
| Paid for | Time running | vCPU and memory of tasks | Requests and duration |
| Limit to know | You patch it | Needs an image | 30 minutes per run (older material: 15) |

| EC2 price model | For |
|---|---|
| On-Demand | Start here; unknown load |
| Savings Plans / Reserved | The steady base, 1 or 3 years |
| Spot | Work that can be interrupted, with a 2-minute warning |

Connect with **Session Manager**: no open port and no key file.

Full notes: [EC2](03-ec2/README.md), [Beanstalk](04-elastic-beanstalk/README.md), [Lambda and containers](05-lambda-and-containers/README.md), [ECS deep dive](ecs.md)

## Storage

| | S3 | EBS | EFS |
|---|---|---|---|
| Kind | Objects over HTTPS | Disk | Shared folder |
| Used by | Anything with permission | Normally one instance, in the same AZ | Many Linux clients |
| Use for | Files, backups, static sites | System disk, databases | Shared uploads |

- S3 is **private by default**. Share with presigned URLs, or CloudFront with **Origin Access Control**.
- Use **lifecycle rules** to move old data to cheaper classes, and **versioning** against accidents.
- **RPO** = how much data you may lose. **RTO** = how long you may be down. Cheapest to fastest: backup and restore → pilot light → warm standby → active-active.

Full notes: [S3](06-s3/README.md), [storage and delivery](07-storage-and-delivery/README.md)

## Databases

- **Multi-AZ** = survive a failure. **Read replica** = more reads. **Neither is a backup.**
- A restore always creates a **new** instance or table.
- DynamoDB: design from the **questions** the app asks. Use `Query` by key, and avoid `Scan`.

Full notes: [databases](09-databases/README.md), [RDS deep dive](rds.md)

## Network

| | Security group | Network ACL |
|---|---|---|
| Protects | A resource | A subnet |
| Rules | Allow only | Allow and deny |
| Remembers replies | Yes (**stateful**) | No (**stateless**) |

- **Public subnet** = has a route to an internet gateway. **Private subnet** = goes out through a NAT gateway, or not at all.
- **VPC endpoints** reach AWS services without the internet. The S3 and DynamoDB gateway endpoints are free.
- **ALB** for HTTP, **NLB** for TCP/UDP. **Auto Scaling** adds servers and replaces broken ones.

Full notes: [VPC and networking](10-vpc-and-networking/README.md)

## Messaging

| | SQS | SNS | EventBridge | Kinesis |
|---|---|---|---|---|
| Model | Queue: one worker per message | Topic: a copy for each subscriber | Rules by content | Stream: many readers, can re-read |
| Use for | Background jobs | Notifications, fan-out | Joining services and schedules | Clicks, logs, sensor data |

Messages can arrive **twice**, so make consumers **idempotent**, and always add a **dead-letter queue**.

Full notes: [application services](08-application-services/README.md)

## Watch it and pay for it

- **CloudWatch** = how is it doing? **CloudTrail** = who did it?
- EC2 memory and disk use need the **CloudWatch agent**.
- Set a **retention** on every log group; the default is forever.
- A **budget warns; it does not stop** spending.
- **Usual surprises on the bill:** NAT gateways, idle load balancers, unattached disks and old snapshots, public IPv4 addresses, forgotten databases, data transfer.

Full notes: [monitoring](13-monitoring/README.md), [billing](11-billing/README.md)

## What old tutorials get wrong

| Old | Now (December 2026) |
|---|---|
| 12 months free tier for new accounts | Credits and a 6-month Free plan |
| Access keys for daily CLI work | `aws login` or Identity Center |
| Lambda stops after 15 minutes | 30 minutes |
| Largest S3 object is 5 TB | 48.8 TiB |
| Origin Access Identity | Origin Access Control |
| Launch configurations | Launch templates |
| Classic Load Balancer | ALB or NLB |
| Elastic Transcoder | Shut down; MediaConvert |
| Snowball | Closed to new customers; DataSync |
| App Runner | Closed to new customers; ECS Express Mode |
| SysOps Administrator exam | CloudOps Engineer |

## When it breaks

| Sign | Look at |
|---|---|
| Connection **times out** | Security group, route table, or network ACL |
| Connection **refused** | The app isn't listening on that port |
| `AccessDenied` | The role's policy, then any explicit deny (bucket policy, SCP) |
| ALB **502 / 503 / 504** | Bad answer from the app / no healthy target / app too slow |
| Private server has no internet | Route to the NAT gateway |
| Works in one Region, "not found" in another | Most resources belong to **one Region** |

## Ten lines to remember

1. Roles, not keys. MFA for every person.
2. An explicit deny always wins.
3. Two AZs or more for anything that matters.
4. Load balancer in public, everything else in private.
5. Let security groups point to each other, not to IPs.
6. Servers and containers are replaceable; data lives in S3 or a database.
7. Encrypt at creation, because adding it later often means a copy.
8. A backup counts only after a test restore.
9. Set a budget first, and delete every lab.
10. Before you design with a service, check that it is still open to new customers.

## Test yourself

[50 interview questions](14-interview-and-certification/01-interview-questions.md) and [12 scenarios](14-interview-and-certification/02-scenario-questions.md), with answers. Each section's `notes.md` also ends with practice questions.
