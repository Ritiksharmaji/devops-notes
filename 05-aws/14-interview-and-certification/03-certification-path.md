# AWS certification path

> Part of **AWS interview questions and certification** (GeeksforGeeks AWS tutorial, section 14). Notes are in my own words.

> **Status:** checked on the AWS certification pages in December 2026. Exams change often. Look at the [official list](https://aws.amazon.com/certification/exams/) before you book.

## Is it worth it?

A certificate shows that you know the services and their words. It does not show that you can build. **Certificate + one deployed project** is far stronger than three certificates alone. For learning, the exam guide is useful even if you never take the exam: it is a free study plan.

## The current exams

Prices are the list prices in USD on the AWS pages, December 2026, before tax.

### Foundational: 90 minutes, 65 questions, 100 USD

| Exam | Code | For |
|---|---|---|
| **Cloud Practitioner** | CLF-C02 | Total beginners, non-technical roles |
| **AI Practitioner** | AIF-C01 | Basics of AI, ML and generative AI on AWS |

### Associate: 130 minutes, 65 questions, 150 USD

| Exam | Code | For |
|---|---|---|
| **Solutions Architect** | SAA-C03 | Design; the best known, and the usual first real one |
| **Developer** | DVA-C03 | Lambda, APIs, DynamoDB, CI/CD |
| **CloudOps Engineer** | SOA-C03 | Operations. Called *SysOps Administrator* until September 2025 |
| **Data Engineer** | DEA-C01 | Pipelines, Glue, Redshift, Kinesis |
| **Machine Learning Engineer** | MLA-C01 | ML in production. Last day for this version: 13 January 2027; the next version is in beta |

### Professional: 180 minutes, 75 questions, 300 USD

| Exam | Code | For |
|---|---|---|
| **Solutions Architect** | SAP-C03 | Large, multi-account, migration. Replaced SAP-C02 in November 2026 |
| **DevOps Engineer** | DOP-C02 | CI/CD, IaC, monitoring, incident response |
| **Generative AI Developer** | AIP-C01 | Apps with Bedrock, RAG, agents |

### Specialty: 170 minutes, 65 questions, 300 USD

| Exam | Code | For |
|---|---|---|
| **Security** | SCS-C03 | IAM, KMS, detection, incident response |
| **Advanced Networking** | – | **Retires on 31 December 2026.** Don't start it now |

There is also a new **Business** level with **AI Business Strategist**, in beta when I looked. It is for managers, not engineers.

### Retired: ignore old lists that show them

Machine Learning Specialty (March 2026), Data Analytics, Database, SAP on AWS (all 2024), Alexa Skill Builder. A certificate that was already earned stays valid until its date.

## Which way for whom

```text
New to cloud        Cloud Practitioner (optional) ─► Solutions Architect Associate
                                                          │
             ┌───────────────────┬────────────────────────┼─────────────────────┐
             ▼                   ▼                        ▼                     ▼
        DevOps path         Developer path          Architect path         Data / AI path
        CloudOps or         Developer Assoc.        SA Professional        Data Engineer or
        Developer Assoc.         │                  Security               ML Engineer Assoc.
             ▼                   ▼                                              ▼
        DevOps Pro          DevOps Pro or                                  GenAI Developer Pro
                            GenAI Developer Pro
```

- No exam **requires** another one. You may start anywhere.
- If you already build software, skip Cloud Practitioner and go to **Solutions Architect – Associate**.
- For DevOps: **SAA → DVA or SOA → DOP**, plus Kubernetes (CKA) and Terraform from outside AWS.

## Rules to know

| Topic | Rule |
|---|---|
| Question types | Mainly multiple choice and multiple response. The exam guide of each exam lists the types |
| Passing score | Scaled 100–1,000: **700** foundational, **720** associate, **750** professional and specialty |
| Wrong answers | No penalty, so never leave one empty |
| Where | Pearson VUE test centre, or online with a proctor |
| Result | Within 5 business days |
| Failed | Wait **14 days**, pay the full price again |
| Valid for | **3 years** |
| After a pass | A **50% discount** for the next exam, in your certification account |
| Renew | Pass the current exam again, pass a suitable higher one, or extend an active certificate by 1 year with maintenance activities on Skill Builder (subscription needed) |

Need more time because English is not your first language? AWS offers **30 extra minutes** as an accommodation. Ask for it **before** you book.

## A study plan for Solutions Architect – Associate

About 8 weeks with 1–1.5 hours a day. Change it to your speed.

| Week | Topic | Notes here |
|---|---|---|
| 1 | Exam guide, accounts, IAM | [Getting started](../01-getting-started/README.md), [IAM](../02-iam/README.md) |
| 2 | EC2, load balancers, Auto Scaling | [EC2](../03-ec2/README.md) |
| 3 | VPC, Route 53, CloudFront | [VPC and networking](../10-vpc-and-networking/README.md) |
| 4 | S3, EBS, EFS, backup | [S3](../06-s3/README.md), [Storage and delivery](../07-storage-and-delivery/README.md) |
| 5 | RDS, Aurora, DynamoDB, caches | [Databases](../09-databases/README.md), [RDS](../rds.md) |
| 6 | Lambda, ECS, SQS, SNS, API Gateway | [Lambda and containers](../05-lambda-and-containers/README.md), [Application services](../08-application-services/README.md) |
| 7 | Monitoring, cost, security, disaster recovery | [Monitoring](../13-monitoring/README.md), [Billing](../11-billing/README.md) |
| 8 | Practice exams, weak points | [Interview questions](01-interview-questions.md) |

How to learn, in this order: read a topic → **build it** → delete it → answer questions → write down each mistake and **why** the right answer is right.

**Official and free:** the exam guide, the official practice question set on **AWS Skill Builder**, service FAQs, the Well-Architected Framework.

**Don't use "exam dumps".** They are copied real questions. Using them breaks the exam agreement, can cost you the certificate, and many of the answers are wrong.

## In the exam

- Read the **last sentence first**. It says what counts: *most cost-effective*, *least operational overhead*, *highest availability*.
- Remove the two answers that can't work, then compare the other two.
- "**Least operational overhead**" usually means managed or serverless.
- "**Decouple**" means SQS. "**Fan-out**" means SNS or EventBridge.
- "**Private access to S3**" means a gateway endpoint.
- "**Temporary credentials**" means a role.
- Mark hard questions and go on. About 2 minutes per question.

## Common mistakes

- Only watching videos.
- Learning numbers by heart instead of understanding when to choose what.
- Studying for an old exam code.
- Booking "when I feel ready". Book a date about 3 weeks ahead when practice exams go well.

---

← [Scenario questions](02-scenario-questions.md) | [Section overview](README.md) · [Quick view](notes.md) | [Career notes](04-career-notes.md) →
