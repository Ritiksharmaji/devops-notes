# Amazon ECS in brief

> Part of **Lambda and containers** (GeeksforGeeks AWS tutorial, section 5). Notes are in my own words.

This is the short version. The full notes, with a complete Fargate deployment, are in **[ecs.md](../ecs.md)**.

## What it is

**Amazon ECS** (Elastic Container Service) is AWS's own container orchestrator. You say "keep 3 copies of this image running behind this load balancer", and ECS starts them, replaces dead ones and rolls out new versions. It is simpler than Kubernetes and works only with AWS.

## The five words

| Word | Meaning |
|---|---|
| **Cluster** | A logical group for services and tasks |
| **Task definition** | The recipe in JSON: image, CPU, memory, ports, roles, logs. Each change is a new revision |
| **Task** | One running copy of the recipe |
| **Service** | Keeps N tasks alive, connects the load balancer, does deployments |
| **Capacity** | Where tasks run: **Fargate**, EC2, or ECS Managed Instances |

```
ECR image ──► task definition web:7 ──► service (desired count 3) ──► 3 tasks on Fargate
                                              ▲
                              load balancer ──┘
```

## Fargate or EC2?

| | Fargate | EC2 |
|---|---|---|
| Servers | You never see them | You choose, patch and scale them |
| You pay for | vCPU and memory per task | Instances, used or not |
| Choose it for | Most apps, small teams | GPU, special hardware, steady big load |

## Two roles that people mix up

- **Task execution role**: used by ECS to pull the image, read secrets and write logs.
- **Task role**: used by **your code** to call AWS (S3, DynamoDB).

Image pull fails → look at the execution role. `AccessDenied` in the app log → look at the task role.

## Look around with the CLI

These commands only read:

```bash
export AWS_REGION=ap-south-1
aws ecs list-clusters
aws ecs list-services --cluster notes
aws ecs describe-services --cluster notes --services notes-web \
  --query 'services[0].{desired:desiredCount,running:runningCount,events:events[:3].message}'
aws ecs list-tasks --cluster notes --service-name notes-web
```

`events` is the first place to look when tasks do not start.

## ECS, EKS or Lambda?

| Question | Answer |
|---|---|
| Short work that starts from an event, uneven traffic | **Lambda** |
| A normal web app or API in a container, team knows AWS | **ECS on Fargate** |
| The team already uses Kubernetes, or needs its tools, or must run on other clouds too | **EKS** |

AWS App Runner, the "just run my container" service in many older lists, has been in maintenance since 2026: new customers cannot start with it. **ECS Express Mode** is the simple start now; see [ecs.md](../ecs.md).

---
← [Insert data into DynamoDB from Lambda](03-insert-data-into-dynamodb.md) | [Section overview](README.md) · [Quick view](notes.md) | [Amazon EKS](05-amazon-eks.md) →
