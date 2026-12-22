# 50 AWS interview questions

> Part of **AWS interview questions and certification** (GeeksforGeeks AWS tutorial, section 14). Notes are in my own words.

**How to use this page:** say your answer aloud before you open the box. A good spoken answer has three parts: *what it is*, *when you use it*, *one trade-off or trap*. Thirty to sixty seconds is enough. Numbers were checked in the AWS docs in December 2026.

| Area | Questions | Notes |
|---|---|---|
| Basics | 1–5 | [Getting started](../01-getting-started/README.md) |
| IAM and security | 6–12 | [IAM](../02-iam/README.md) |
| EC2 and scaling | 13–18 | [EC2](../03-ec2/README.md) |
| Beanstalk, Lambda, containers | 19–25 | [Beanstalk](../04-elastic-beanstalk/README.md), [Lambda and containers](../05-lambda-and-containers/README.md), [ECS](../ecs.md) |
| Storage and delivery | 26–31 | [S3](../06-s3/README.md), [Storage and delivery](../07-storage-and-delivery/README.md) |
| Messaging and APIs | 32–35 | [Application services](../08-application-services/README.md) |
| Databases | 36–40 | [Databases](../09-databases/README.md), [RDS](../rds.md) |
| Networking and IaC | 41–46 | [VPC and networking](../10-vpc-and-networking/README.md) |
| Billing, monitoring, ML and IoT | 47–50 | [Billing](../11-billing/README.md), [Monitoring](../13-monitoring/README.md), [ML and IoT](../12-machine-learning-and-iot/README.md) |

## Basics

**1. What is the difference between a Region, an Availability Zone and an edge location?**

<details><summary>Answer</summary>

A **Region** is a geographic area, such as Mumbai. An **AZ** is one or more separate data centres in it, with own power and network. An **edge location** is a small site near users for CloudFront and Route 53. Use two or more AZs for high availability, a second Region for disaster recovery or far-away users, and edge locations for speed.

</details>

**2. Explain the shared responsibility model with an example.**

<details><summary>Answer</summary>

AWS secures the cloud itself: buildings, hardware, host software. You secure what you put in it: data, users, network rules, settings. The line moves: on EC2 you patch the operating system; on RDS and Lambda AWS does. Data and permissions are always yours, so a public bucket is your mistake.

</details>

**3. What is the difference between scalability, elasticity, high availability and fault tolerance?**

<details><summary>Answer</summary>

**Scalability**: it can handle more load when you add resources. **Elasticity**: it adds *and removes* them automatically. **High availability**: a failure causes a short break at most. **Fault tolerance**: a failure is not noticed at all, which needs more spare parts and costs more.

</details>

**4. Vertical or horizontal scaling: what is the difference?**

<details><summary>Answer</summary>

**Vertical** = a bigger machine. Simple, but it has a limit, often needs a restart, and stays a single point of failure. **Horizontal** = more machines behind a load balancer. Nearly no limit and survives failures, but the app must be **stateless**: sessions go to Redis or DynamoDB, files to S3.

</details>

**5. Name the six pillars of the Well-Architected Framework.**

<details><summary>Answer</summary>

Operational excellence, security, reliability, performance efficiency, cost optimization, sustainability. Use them as review questions for a design, and say which one you trade against another, for example Multi-AZ: more reliability, more cost.

</details>

## IAM and security

**6. IAM user, group, role: when do you use each?**

<details><summary>Answer</summary>

A **user** is a long-lived identity with permanent credentials; today an exception. A **group** gives the same policies to many users. A **role** has no permanent credentials; a trusted person or service assumes it and gets temporary ones. People should come through Identity Center, programs should use roles.

</details>

**7. How does AWS decide if a request is allowed?**

<details><summary>Answer</summary>

Denied by default. An explicit **Deny** anywhere ends it. Then SCPs and RCPs must allow it, an identity or resource policy must allow it, and a permissions boundary or session policy, if present, must allow it too. For access across accounts, both sides must allow.

</details>

**8. How does an app on EC2 get AWS credentials without stored keys?**

<details><summary>Answer</summary>

Through an IAM role in an **instance profile**. The SDK asks the metadata service (169.254.169.254) and gets temporary keys, which AWS renews. Require **IMDSv2**, which needs a session token and makes SSRF attacks much harder.

</details>

**9. What is `iam:PassRole` and why is it dangerous?**

<details><summary>Answer</summary>

The permission to hand a role to a service, for example when you create a Lambda function. With `Resource: "*"`, someone could pass an admin role to their own function and use it to become admin. Limit it to certain role ARNs and use the `iam:PassedToService` condition.

</details>

**10. What is an SCP, and what does it not do?**

<details><summary>Answer</summary>

A service control policy sets the **maximum** permissions of accounts in an organization, including the root user of member accounts. It never gives permissions, and it does not affect the management account or service-linked roles. Typical use: block Regions, protect CloudTrail.

</details>

**11. Explain KMS and envelope encryption.**

<details><summary>Answer</summary>

KMS keeps keys that never leave it in plain form. For large data, KMS gives a **data key**: the plain copy encrypts the data on the spot and is then thrown away; the encrypted copy is stored beside the data. To read, KMS decrypts the data key first. It is fast because big data never travels to KMS, and access can be controlled and logged on one key.

</details>

**12. Secrets Manager or SSM Parameter Store?**

<details><summary>Answer</summary>

Both store encrypted values. **Secrets Manager** adds rotation, for example for RDS passwords, and is billed per secret. **Parameter Store** is good for configuration and simple secrets (`SecureString`), and its standard tier has no storage charge. Neither value belongs in an image or in Git.

</details>

## EC2 and scaling

**13. How do you choose an instance type?**

<details><summary>Answer</summary>

By the limit of the workload: `t` for small and uneven load, `m` general, `c` CPU, `r` memory, `i` local disk, `g`/`p` GPU. Then check Graviton (ARM) for price, network and EBS limits, and measure. Start small and let Compute Optimizer correct you. `t` types use **CPU credits**, so steady high CPU makes them slow or more expensive.

</details>

**14. Stop, hibernate, reboot, terminate: what happens to the data and the bill?**

<details><summary>Answer</summary>

**Reboot**: same host, nothing lost. **Stop**: EBS stays and is billed, instance store is lost, compute billing ends, the automatic public IP changes. **Hibernate**: like stop, but memory is saved to the disk. **Terminate**: the instance is gone, and the root volume too by default (`DeleteOnTermination`).

</details>

**15. What are the EC2 price models?**

<details><summary>Answer</summary>

**On-Demand**: no promise. **Savings Plans / Reserved Instances**: 1 or 3 years of commitment for up to 72% less. **Spot**: spare capacity at a large discount, with a 2-minute warning before AWS takes it back. **Dedicated Hosts**: for licences or rules. A common mix: Savings Plan for the base, On-Demand for peaks, Spot for batch.

</details>

**16. What do you need for an Auto Scaling group, and how does it scale?**

<details><summary>Answer</summary>

A **launch template** (AMI, type, role, security group), subnets in several AZs, and min / desired / max sizes. Add a target group and a policy: **target tracking** ("keep CPU at 50%") is the default choice; there are also step, scheduled and predictive scaling. It also replaces unhealthy instances. Use **ELB health checks**, or it only notices dead machines, not dead apps.

</details>

**17. ALB, NLB, GWLB: which one when?**

<details><summary>Answer</summary>

**ALB**: HTTP(S), routing by path, host or header; web apps and APIs. **NLB**: TCP/UDP/TLS, very high throughput, a static IP per AZ. **GWLB**: sends traffic through firewall appliances. The Classic Load Balancer is the old generation.

</details>

**18. What is an AMI, and what is a golden AMI?**

<details><summary>Answer</summary>

An AMI is a template for an instance: root disk snapshot, launch permissions, block device mapping. It belongs to one Region; copy it for others. A **golden AMI** has the OS, patches, agents and maybe the app already installed, so new instances start fast and equal. Build it automatically (EC2 Image Builder or Packer) and rebuild it for patches.

</details>

## Beanstalk, Lambda, containers

**19. What does Elastic Beanstalk do, and when would you not use it?**

<details><summary>Answer</summary>

You upload code; it creates EC2, Auto Scaling, a load balancer and monitoring, and handles deployments. You still see and pay for these resources; Beanstalk has no price of its own. Good for a classic web app and a small team. Less good for many microservices or very special infrastructure: there use ECS, EKS or your own IaC.

</details>

**20. Rolling, immutable, blue/green, canary: explain.**

<details><summary>Answer</summary>

**Rolling**: replace in batches; cheap, but old and new run together and rollback is slow. **Immutable**: new instances beside the old, then switch; safer. **Blue/green**: a full second environment, switch traffic, switch back in seconds; double cost for a time. **Canary**: a few percent of traffic first, watch the alarms, then all. In all cases the database change must work with both versions.

</details>

**21. What are Lambda's main limits?**

<details><summary>Answer</summary>

Timeout up to **30 minutes** for a function (many articles still say 15; the docs now say 1,800 seconds), memory 128 MB to 10,240 MB with CPU in proportion, 6 MB request and response for synchronous calls, and 1,000 concurrent executions per Region by default (new accounts start lower). It keeps no state between calls that you may rely on.

</details>

**22. What is a cold start and how do you reduce it?**

<details><summary>Answer</summary>

When no warm environment is free, Lambda must create one, load the code and run the init part. Reduce it: small packages, few dependencies, connections made once outside the handler, more memory (more CPU), **SnapStart** for Java, Python and .NET, or **provisioned concurrency** when it must always be fast. The VPC is no longer the big reason that old articles describe.

</details>

**23. Lambda or a container on Fargate?**

<details><summary>Answer</summary>

**Lambda** for short, event-driven, uneven work: it scales to zero and you pay per request. **Fargate** for long-running processes, steady traffic, or software that needs full control of the container. At steady high load Fargate or EC2 is usually cheaper.

</details>

**24. ECS or EKS?**

<details><summary>Answer</summary>

**ECS** is AWS's own orchestrator: simple, no control plane fee, deep AWS integration. **EKS** is managed Kubernetes: the standard API, a huge ecosystem, portable skills, but more to learn, to upgrade and a fee per cluster. Choose EKS if you need Kubernetes itself, otherwise ECS. Both run on EC2 or Fargate.

</details>

**25. In ECS, what is the difference between the task role and the execution role?**

<details><summary>Answer</summary>

The **execution role** is used by ECS to start the task: pull the image from ECR, read secrets, write logs. The **task role** is used by **your code** for its own AWS calls. If the container can't start, look at the execution role; if the app gets AccessDenied, look at the task role.

</details>

## Storage and delivery

**26. S3, EBS, EFS: what is the difference?**

<details><summary>Answer</summary>

**S3**: object storage by HTTP API, unlimited, for files, backups, static sites. **EBS**: a block disk for an instance, in **one AZ**; for databases and boot disks. **EFS**: a shared NFS file system for many Linux machines across AZs. S3 is not a disk: you replace a whole object, you don't edit a part of it.

</details>

**27. What does "11 nines" mean, and is it the same as availability?**

<details><summary>Answer</summary>

99.999999999% **durability**: the chance of losing an object in a year is extremely small. **Availability** is whether you can read it right now: S3 Standard is designed for 99.99%. Durability does not protect from **your** delete command. For that use versioning, Object Lock and copies.

</details>

**28. Which S3 storage classes do you know, and how do you move data between them?**

<details><summary>Answer</summary>

Standard; Intelligent-Tiering (unknown pattern); Standard-IA and One Zone-IA (rare reads); Glacier Instant, Flexible and Deep Archive; Express One Zone (very fast, one AZ). **Lifecycle rules** move or delete objects by age. Watch the minimum storage time (30, 90, 180 days) and the read fees.

</details>

**29. How do you keep an S3 bucket private but serve a website from it?**

<details><summary>Answer</summary>

Leave Block Public Access on. Put **CloudFront** in front with **Origin Access Control**, and a bucket policy that allows only this distribution. You also get HTTPS, caching and WAF. For single private files use **presigned URLs** or CloudFront signed URLs.

</details>

**30. How does an EBS snapshot work? How do you move a volume to another AZ?**

<details><summary>Answer</summary>

A snapshot is an incremental copy kept in S3 storage by AWS: only changed blocks are saved, yet each snapshot restores the full volume. Volumes live in one AZ, so to move: snapshot → create a new volume from it in the other AZ. For another Region, copy the snapshot first.

</details>

**31. What are the four disaster recovery strategies?**

<details><summary>Answer</summary>

From cheap and slow to expensive and fast: **backup and restore** (hours), **pilot light** (data is copied, servers are off), **warm standby** (a small running copy), **multi-site active/active** (nearly no break). Choose by **RTO** (how long down) and **RPO** (how much data lost), and practise the recovery.

</details>

## Messaging and APIs

**32. SQS or SNS or EventBridge?**

<details><summary>Answer</summary>

**SQS**: a queue; one consumer group pulls and works at its own speed. **SNS**: push one message to many subscribers. **EventBridge**: an event bus with rules on the content, schedules and SaaS sources. Typical pattern: **fan-out**, SNS or EventBridge to several SQS queues, so that each service has its own buffer.

</details>

**33. Standard or FIFO queue? And what are visibility timeout and DLQ?**

<details><summary>Answer</summary>

**Standard**: nearly unlimited speed, at-least-once delivery, order not guaranteed. **FIFO**: order within a message group and deduplication, with lower limits. **Visibility timeout** (30 s by default, 12 h at most) hides a message while someone works on it; it must be longer than the work. After several failures the message goes to the **dead-letter queue**. Consumers must be **idempotent** in any case.

</details>

**34. SQS or Kinesis Data Streams?**

<details><summary>Answer</summary>

**SQS** is for jobs: each message is handled once and then deleted. **Kinesis** is for streams: ordered records per shard, kept for a time, read by **several** consumers independently and replayable. Clicks, logs and sensor data go to Kinesis; "send this email" goes to SQS.

</details>

**35. What does API Gateway give you in front of Lambda? HTTP API or REST API?**

<details><summary>Answer</summary>

Routing, authentication (JWT, Cognito, IAM), throttling, custom domains and logs. **HTTP API** is cheaper, simpler and enough for most backends. **REST API** has more: API keys with usage plans, caching, request validation, WAF, private endpoints.

</details>

## Databases

**36. RDS or DynamoDB?**

<details><summary>Answer</summary>

**RDS** (relational) for joins, transactions over many tables and queries you don't know yet. **DynamoDB** for known access patterns by key, huge scale and steady milliseconds, without servers. In DynamoDB you design the table **from the queries**; an item can have at most 400 KB.

</details>

**37. Multi-AZ or read replica?**

<details><summary>Answer</summary>

**Multi-AZ** is for **availability**: a synchronous standby and automatic failover; with the classic single standby you can't read from it. A **read replica** is for **read speed**: asynchronous, so data can be a little old, with its own endpoint, also in another Region. Many systems use both. Neither replaces a backup.

</details>

**38. How is Aurora different from normal RDS?**

<details><summary>Answer</summary>

Compute and storage are separate. The storage is shared, keeps six copies over three AZs and grows by itself (up to 256 TiB). Up to 15 replicas use the **same** storage, so lag is small and failover fast. It is compatible with MySQL and PostgreSQL. RDS may be cheaper and simpler for small, quiet databases.

</details>

**39. What is a hot partition in DynamoDB?**

<details><summary>Answer</summary>

Too many requests for one partition key value, for example `date=today`. That partition reaches its limit and requests are throttled, although the table has capacity. Fix: a key with many values (`userId`), write sharding (add a suffix), caching with DAX or Redis.

</details>

**40. Where do you put a cache, and what is the hard part?**

<details><summary>Answer</summary>

CloudFront for static and cacheable HTTP, ElastiCache (Valkey, Redis OSS or Memcached) between app and database. Usual pattern: **cache-aside** (look in the cache, else read the database and store with a TTL). The hard part is **invalidation**: choose a TTL and delete keys on writes. Plan for the moment the cache is empty.

</details>

## Networking and IaC

**41. What makes a subnet public?**

<details><summary>Answer</summary>

Only its **route table**: a route `0.0.0.0/0` to an **internet gateway**. An instance there also needs a public IP and a security group that allows the traffic. A private subnet has no such route; for outgoing traffic it uses a NAT gateway.

</details>

**42. Security group or network ACL?**

<details><summary>Answer</summary>

**Security group**: on the network interface, **stateful** (answers go out by themselves), only Allow rules, can name another security group as the source. **NACL**: on the subnet, **stateless** (you must allow the answers on ephemeral ports), Allow and Deny, rules in number order. Use security groups for daily work, NACLs for broad blocks.

</details>

**43. How do private instances reach the internet, and how do they reach S3 more cheaply?**

<details><summary>Answer</summary>

Internet: a **NAT gateway**, either one per AZ or the newer **regional** NAT gateway that covers the AZs by itself. It is billed per hour and per GB. S3 and DynamoDB: a **gateway endpoint** in the route table, with no charge and no NAT. Other AWS services: **interface endpoints** (PrivateLink), which are billed.

</details>

**44. VPC peering or Transit Gateway?**

<details><summary>Answer</summary>

**Peering** joins two VPCs directly, simple and with no hourly charge, but it is **not transitive**: A–B and B–C do not give A–C. **Transit Gateway** is a hub for many VPCs, VPNs and Direct Connect, billed per attachment and per GB. In both cases the address ranges must not overlap.

</details>

**45. Which Route 53 routing policies do you know?**

<details><summary>Answer</summary>

Simple, weighted (canary), latency, failover (with health checks), geolocation (by the user's place), geoproximity, multivalue answer and IP-based. An **alias** record points to an AWS resource, also at the top of a domain, where a CNAME is not allowed.

</details>

**46. What is CloudFormation? What are change sets and drift?**

<details><summary>Answer</summary>

Infrastructure as code from AWS: a template creates a **stack**, and a failed update rolls back. A **change set** shows what will happen before it does; look for *Replacement: True*, which can delete a database. **Drift** is the difference made by hand outside the template. CDK writes templates from code; Terraform is the common alternative and works with other clouds.

</details>

## Billing, monitoring, ML and IoT

**47. How do you control costs in a new account?**

<details><summary>Answer</summary>

MFA first, because stolen keys cause the worst bills. Then a zero-spend and a monthly budget, anomaly detection, cost tags, separate accounts. Then remove unused things, schedule dev, right-size, and only at the end buy a Savings Plan. A budget warns; it does not stop anything unless you add an action.

</details>

**48. CloudWatch or CloudTrail?**

<details><summary>Answer</summary>

**CloudWatch**: how is the system doing? Metrics, logs, alarms, dashboards. **CloudTrail**: **who** did what in the account? A record of API calls. The event history shows 90 days of management events; for longer, create a trail to S3. "Who opened port 22?" is CloudTrail, "why is the API slow?" is CloudWatch.

</details>

**49. An EC2 dashboard shows CPU but no memory. Why? And what makes a good alarm?**

<details><summary>Answer</summary>

AWS sees the machine from outside, so memory and disk space need the **CloudWatch agent**. A good alarm is about what users feel (error rate, latency, queue age), has a clear owner and action, and waits for a few data points so that one spike wakes nobody.

</details>

**50. SageMaker AI, Bedrock, IoT Core: what is each for?**

<details><summary>Answer</summary>

**SageMaker AI**: build, train and host **your own** models. **Bedrock**: use ready foundation models by API, with RAG, agents and guardrails; no servers. **IoT Core**: connect devices securely by MQTT and certificates, and send their messages by rules to Lambda, Kinesis or S3. If a ready model solves the task, start with Bedrock.

</details>

---

[Section overview](README.md) · [Quick view](notes.md) | [Scenario questions](02-scenario-questions.md) →
