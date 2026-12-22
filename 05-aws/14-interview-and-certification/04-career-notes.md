# Career notes

> Part of **AWS interview questions and certification** (GeeksforGeeks AWS tutorial, section 14). Notes are in my own words.

This page is my view, not official facts. There are no salary numbers here: they differ by city, company and year. Look at current job adverts and ask people in the role.

## Roles that work with AWS

| Role | Daily work | Most important skills |
|---|---|---|
| **Cloud support engineer** | Solve customer problems | Linux, networking, reading logs, clear writing |
| **Cloud / infrastructure engineer** | Build networks, accounts, servers | VPC, IAM, Terraform or CloudFormation |
| **DevOps engineer** | Pipelines, deployments, automation | CI/CD, Docker, Kubernetes, scripting, IaC |
| **Site reliability engineer (SRE)** | Keep systems up, reduce manual work | Monitoring, SLOs, incidents, programming |
| **Platform engineer** | Tools other developers use | Kubernetes, IaC, product thinking |
| **Backend developer with cloud** | Features that run on AWS | A language, SQL, Lambda or containers, queues |
| **Solutions architect** | Design and explain systems | Wide knowledge, trade-offs, communication |
| **Cloud security engineer** | Permissions, detection, response | IAM, KMS, CloudTrail, GuardDuty |
| **Data / ML engineer** | Pipelines, models | SQL, Python, S3, Glue, SageMaker AI, Bedrock |

The names mix between companies. Read the tasks in the advert, not the title.

## What to learn, in order

```text
1. Linux, networking (IP, DNS, HTTP, TLS), Git
2. One language: Python, JavaScript, Go or Java
3. AWS core: IAM, VPC, EC2, S3, RDS, CloudWatch
4. Docker
5. CI/CD (GitHub Actions or GitLab)
6. Infrastructure as code (Terraform, CDK or CloudFormation)
7. ECS or Kubernetes, and Lambda
8. Monitoring, security, cost
```

Steps 1 and 2 are the ones people skip, and the ones interviews test. AWS services are easy to learn if you know what a subnet or a process is.

## Projects that show the skill

One finished project with a good README beats ten tutorials.

| Project | Shows |
|---|---|
| Static site: S3 + CloudFront + HTTPS + own domain | Basics, DNS, private bucket |
| REST API: API Gateway + Lambda + DynamoDB, in IaC | Serverless, least privilege |
| Three-tier app: ALB + ECS + RDS in private subnets | Networking, containers |
| Pipeline for it: tests → ECR → canary, with OIDC | CI/CD without stored keys |
| Image upload: S3 → SQS → Lambda with a DLQ | Events, idempotency |
| Dashboard, alarms and a budget for one of them | Operations and cost |

In the README: a diagram, **why** you chose these services, what it costs per month, what broke, how to delete it.

Before you make a repository public, check that it has no keys, account ids of others, or `.env` files, **also in the Git history**.

## CV and profile

- Write **what changed**, not a list of services: "Moved the deployment from manual steps to a pipeline; a release takes 6 minutes instead of 45."
- Only list what you can talk about for five minutes.
- Link the repository and, if it is cheap to run, the live site.
- Put certificates in one line, with the date.

## Freshers

- Internships, support roles and backend roles are common ways in. Many DevOps jobs ask for experience, because the job is to look after systems of others.
- Say clearly what was a project and what was paid work.
- User groups, **AWS Community Builders** and student programmes help to meet people.

## The first months in the job

1. Read before you change. Draw the architecture you find.
2. Ask who to call before you touch production.
3. Make small changes with a way back.
4. Write down what you had to ask. It is the documentation that was missing.
5. When you break something, say so at once. Everybody in this work has done it.

## Common mistakes

- Learning 100 services a little. Know 15 well.
- Waiting for the next certificate before applying.
- Collecting tools without the basics.
- Leaving practice resources running: see [Billing](../11-billing/README.md).

---

← [Certification path](03-certification-path.md) | [Section overview](README.md) · [Quick view](notes.md)
