# Lambda and containers — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [AWS Lambda](01-aws-lambda.md) | Code runs per event; you pay for requests and GB-seconds |
| 2 | [Create a function](02-create-a-lambda-function.md) | Zip + role + `create-function`; release with versions and aliases |
| 3 | [DynamoDB from Lambda](03-insert-data-into-dynamodb.md) | `PutItem` with a condition, a role for one action on one table |
| 4 | [ECS](04-amazon-ecs.md) | AWS's own container orchestrator; full notes in [ecs.md](../ecs.md) |
| 5 | [EKS](05-amazon-eks.md) | Kubernetes with the control plane run by AWS |
| 6 | [ECR](06-amazon-ecr.md) | Private image registry with IAM, lifecycle rules and scanning |

## Cheat sheet

```bash
# no-run  (templates)
# Lambda
zip function.zip lambda_function.py
aws lambda create-function --function-name fn --runtime python3.14 --handler lambda_function.lambda_handler \
  --role ROLE_ARN --zip-file fileb://function.zip
aws lambda update-function-code --function-name fn --zip-file fileb://function.zip
aws lambda wait function-updated-v2 --function-name fn
aws lambda invoke --function-name fn --cli-binary-format raw-in-base64-out --payload '{"a":1}' out.json
aws logs tail /aws/lambda/fn --follow
aws lambda publish-version --function-name fn
aws lambda update-alias --function-name fn --name live --function-version 7

# ECR
aws ecr create-repository --repository-name app --image-tag-mutability IMMUTABLE
aws ecr get-login-password | docker login --username AWS --password-stdin ACCOUNT.dkr.ecr.REGION.amazonaws.com
docker build --platform linux/amd64 -t ACCOUNT.dkr.ecr.REGION.amazonaws.com/app:1.0.0 .
docker push ACCOUNT.dkr.ecr.REGION.amazonaws.com/app:1.0.0

# EKS
eksctl create cluster --name=demo --enable-auto-mode
aws eks update-kubeconfig --name demo
eksctl delete cluster --name=demo
```

## Lambda numbers

| What | Value (December 2026) |
|---|---|
| Timeout | 3 s default, **30 min** maximum (older material: 15 min) |
| Memory | 128 MB – 10 GB; 1,769 MB = 1 vCPU |
| Zip / image | 250 MB unzipped / 10 GB |
| Payload | 6 MB sync, 1 MB async |
| Concurrency | 1,000 per Region, soft; lower in new accounts |
| Async retries | 2 more tries |

## Which one when

| | Lambda | ECS on Fargate | EKS |
|---|---|---|---|
| You deliver | A function | A container image | Images + Kubernetes YAML |
| Runs | Per event | All the time (or as a task) | All the time |
| Scales to zero | Yes, by itself | Only if you set it up | Pods with extra tools; the cluster fee stays |
| Fee when idle | None | Running tasks | Cluster fee + nodes |
| Knowledge needed | Low | Medium | High |
| Moves to other clouds | Hard | Image yes, setup no | Mostly yes |

| Lambda setting | Purpose |
|---|---|
| Reserved concurrency | Guarantee **and** upper limit; free |
| Provisioned concurrency | Warm copies; paid |
| SnapStart | Fast start from a snapshot; Java, Python, .NET |

## Traps to remember

- **Execution role** = what the function may do. **Resource policy** = who may call it.
- `invoke` returns `StatusCode: 200` even when the code failed. Check `FunctionError`.
- Events can arrive twice. Make the write **idempotent**.
- A function in a VPC has **no internet** without NAT, even in a public subnet.
- S3 trigger that writes to the same bucket = endless loop.
- `PutItem` replaces silently. Use `attribute_not_exists(key)`.
- `boto3` needs `Decimal`, not `float`.
- Log groups never expire unless you set the retention.
- ECR login lasts 12 hours. The user name is `AWS`.
- An image built on an Apple Silicon Mac fails on x86 with `exec format error`.
- An ECR lifecycle policy does not know which image is in use.
- An empty EKS cluster costs money, and an old Kubernetes version costs six times more.

### One line to remember

**Lambda for events, ECS for normal containers, EKS when you really want Kubernetes, ECR for all images.**

## Practice questions

**1. What happens in a cold start, and name three ways to make it shorter.**

<details><summary>Answer</summary>

No free execution environment exists, so Lambda downloads the code, starts the runtime and runs the code outside the handler. Make the package smaller, give more memory (more CPU), use SnapStart or provisioned concurrency.

</details>

**2. A function gets 200 requests per second and takes 300 ms. How much concurrency does it need?**

<details><summary>Answer</summary>

200 × 0.3 = **60** copies at the same time.

</details>

**3. S3 starts a function and the function throws an error. What does Lambda do?**

<details><summary>Answer</summary>

S3 invokes asynchronously. Lambda tries two more times (after about one and two minutes). Then the event is dropped, unless you set an on-failure destination or a dead-letter queue.

</details>

**4. How do you release a new version to 10% of the traffic and roll back?**

<details><summary>Answer</summary>

Publish a version, then give the alias a routing config with weight 0.1 for the new version. To roll back, remove the weight so that the alias points only to the old version. Callers must use the alias.

</details>

**5. The function has to read a private RDS database and call an external API. What do you need?**

<details><summary>Answer</summary>

Attach it to the VPC in private subnets, allow its security group in the database's security group, and add a NAT gateway for the external API. Use RDS Proxy if many copies can run.

</details>

**6. What is the difference between the ECS task role and the execution role?**

<details><summary>Answer</summary>

The execution role is used by ECS to pull the image, read secrets and write logs. The task role is used by the code inside the container.

</details>

**7. When do you choose EKS over ECS?**

<details><summary>Answer</summary>

When the team already knows Kubernetes, needs its tools (Helm, operators, Argo CD), or wants the same setup on other clouds. For a small AWS-only app, ECS is simpler and has no cluster fee.

</details>

**8. Why immutable tags?**

<details><summary>Answer</summary>

A tag then always means the same image. Nobody can replace `1.4.0` after testing, and a rollback starts exactly the old code.

</details>
