# Cloud and AWS basics (my addition)

> Part of **Getting started with AWS** (GeeksforGeeks AWS tutorial, section 1). Notes are in my own words.

## What "cloud" means

**Cloud computing** is renting computers, storage, databases and other IT services over the internet, and paying for what you use.

Before the cloud, a company bought servers, waited weeks for them, and had to guess how many it needed. Too few: the site falls over on a busy day. Too many: money sits idle in a rack.

| | Own data centre | Cloud |
|---|---|---|
| Getting a server | Weeks | Minutes, by console, CLI or code |
| Cost | Large payment first (**capital expense**) | Monthly, by use (**operating expense**) |
| Capacity | You guess | Grow and shrink with traffic |
| Hardware failure | Your problem | The provider replaces it |
| New country | Build or rent a building | Choose another Region |

The cloud is not always cheaper. A server that runs all year at full load, or resources that nobody switches off, can cost more than you expect. That is why [billing](../11-billing/README.md) is part of the basics.

## IaaS, PaaS, SaaS

| Model | You manage | AWS example |
|---|---|---|
| **IaaS** (infrastructure) | OS, runtime, app, data | EC2, EBS, VPC |
| **PaaS** (platform) | App and data | Elastic Beanstalk |
| **Serverless** | Code and settings | Lambda, DynamoDB, S3 |
| **SaaS** (software) | Only your data and users | Amazon Quick, Amazon Connect |

The further down the table, the less you run yourself, and the less you can change.

**Deployment models:** *public cloud* (all in AWS), *private cloud* (your own data centre with cloud-like tools), *hybrid* (both, joined by VPN or Direct Connect), *multi-cloud* (more than one provider).

## What AWS is

**Amazon Web Services** is a cloud provider with a large set of services. You use them as building blocks:

| Group | Main services | Notes section |
|---|---|---|
| Compute | EC2, Lambda, ECS, EKS | [03](../03-ec2/README.md), [05](../05-lambda-and-containers/README.md) |
| Storage | S3, EBS, EFS | [06](../06-s3/README.md), [07](../07-storage-and-delivery/README.md) |
| Database | RDS, Aurora, DynamoDB, ElastiCache | [09](../09-databases/README.md) |
| Network | VPC, Route 53, load balancers, CloudFront | [10](../10-vpc-and-networking/README.md) |
| Security | IAM, KMS, GuardDuty | [02](../02-iam/README.md) |
| Messaging | SQS, SNS, EventBridge, API Gateway | [08](../08-application-services/README.md) |
| Operations | CloudWatch, CloudTrail, CloudFormation | [13](../13-monitoring/README.md) |

Everything in AWS is an **API call**. The console, the CLI, the SDKs and Terraform all call the same APIs, so whatever you click can also be scripted.

## The global infrastructure

```text
AWS
└── Region  ap-south-1 (Mumbai)              an area of the world
    ├── Availability Zone  ap-south-1a       one or more data centres
    ├── Availability Zone  ap-south-1b
    └── Availability Zone  ap-south-1c

Edge locations (CloudFront, Route 53): many more, close to users
```

In December 2026 the AWS infrastructure page counts **127 Availability Zones in 40 Regions**. The number keeps growing.

### Region

A **Region** is a geographic area, such as `ap-south-1` (Mumbai) or `us-east-1` (N. Virginia). Regions are **separated from each other**: an EC2 instance in Mumbai does not appear when the console shows Ireland. Your data stays in the Region you put it in unless you copy it or switch on a feature that does.

How to choose one:

1. **Law**: must the data stay in one country?
2. **Distance**: close to your users means low latency.
3. **Services**: new features do not reach every Region at the same time.
4. **Price**: the same instance type costs different amounts in different Regions.

Regions introduced after 20 March 2019, such as Hyderabad (`ap-south-2`), are **opt-in**: you enable them before use.

### Availability Zone (AZ)

An **AZ** is one or more data centres with their own power, cooling and network. AZs of a Region are far enough apart that one local disaster should not take out two, and joined by fast private links.

**This is the main idea of high availability on AWS: run in at least two AZs.** One AZ can fail; two rarely fail together.

The letter in a name like `ap-south-1a` may point to a different building in different accounts. When two accounts must match, compare the **AZ ID** (`aps1-az1`).

### Edge locations and friends

| Place | Purpose |
|---|---|
| **Edge location** | CloudFront cache and Route 53 DNS near the user |
| **Regional edge cache** | A larger CloudFront cache between the edge and your origin |
| **Local Zone** | Some AWS compute and storage in a big city away from a Region |
| **Wavelength Zone** | Compute inside a telecom's 5G network |
| **Outposts** | AWS hardware in your own building |

### What lives where

| Scope | Examples |
|---|---|
| **Global** | IAM, Route 53, CloudFront, Organizations |
| **Region** | S3 buckets, VPC, Lambda, DynamoDB, SQS, ECR |
| **One AZ** | Subnet, EC2 instance, EBS volume |

An EBS volume in `1a` can't attach to an instance in `1b`. That surprises most beginners once.

## Shared responsibility

AWS and you share the security work.

- **AWS: security *of* the cloud**: buildings, hardware, the network, the host software and the managed services.
- **You: security *in* the cloud**: your data, users and permissions, network rules, and settings.

The line moves with the service:

| Task | EC2 | RDS | Lambda / S3 |
|---|---|---|---|
| Physical servers | AWS | AWS | AWS |
| Guest OS patches | **You** | AWS | AWS |
| Database or runtime patches | **You** | AWS, in your maintenance window | AWS |
| Firewall rules, public access | **You** | **You** | **You** |
| IAM permissions | **You** | **You** | **You** |
| Your data, encryption choices | **You** | **You** | **You** |

A public S3 bucket with customer data is a customer mistake, not an AWS one. The last three rows never move to AWS.

## Well-Architected: the six pillars

AWS's checklist for good design. Interviewers like it.

| Pillar | Simple question |
|---|---|
| Operational excellence | Can we deploy, watch and improve it safely? |
| Security | Who can do what, and is the data protected? |
| Reliability | Does it recover from failure? |
| Performance efficiency | Is this the right type and size of resource? |
| Cost optimization | Are we paying for something we don't need? |
| Sustainability | Are we wasting energy and hardware? |

## Words you will see everywhere

| Word | Meaning |
|---|---|
| **Account** | The container for resources and the bill; has a 12-digit id |
| **ARN** | A resource's unique name: `arn:aws:service:region:account:resource` |
| **Tag** | A key and value on a resource, for cost, search and permissions |
| **Quota** | A limit per account or Region; many can be raised in Service Quotas |
| **Scalability** | Able to grow when load grows |
| **Elasticity** | Grows **and shrinks** by itself |
| **High availability** | Keeps running, with a short break at most, when a part fails |
| **Fault tolerance** | No visible effect at all when a part fails |
| **RTO / RPO** | How long you may be down / how much data you may lose |

## Common mistakes

- **Working in the wrong Region** and thinking the resources are gone. Check the Region first.
- **One AZ for production.** Cheap until the day it fails.
- **"AWS does security."** Only its half.
- **Assuming managed means backed up for ever.** Check the retention and test a restore.
- **Choosing `us-east-1` because the tutorial did.** Choose by your users and your data rules.

---

[Section overview](README.md) · [Quick view](notes.md) | [Free Tier account](02-free-tier-account.md) →
