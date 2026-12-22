# Project 5: a complete platform on AWS

> Part of **Practice** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

**Size:** three to four weeks · **Cost:** real money while it runs, so plan "up in the morning, destroyed in the evening" · **Needs:** projects 1–4

> **Not run:** the configuration here follows the official docs, but was not executed for these notes.

## Goal

One repo contains everything: app, infrastructure, pipeline, dashboards, runbook. A merged pull request reaches production without a stored cloud key. A bad version rolls back by itself. **You can delete all of it and have it back in under an hour.** That last sentence is the real test.

## Architecture

```text
developer --> pull request --> checks: tests, scan, terraform plan
                   | merge
                   v
            GitHub Actions --- OIDC (no stored key) ---> AWS role
                   |                                        |
                   |-- push image --> ECR                   |
                   `-- terraform apply ---------------------+
                                                            v
 users --> Route 53 --> ALB (HTTPS) --> ECS Fargate, 2 tasks in 2 zones --> RDS PostgreSQL
              public subnets              private subnets                    private subnets
                                              |
                                              `--> CloudWatch logs, metrics --> alarm --> SNS --> you
```

| Choice | Why | The other option |
|---|---|---|
| ECS Fargate | No servers and no cluster to maintain | EKS, if the job adverts you like ask for Kubernetes |
| RDS | Backups and patching are managed | PostgreSQL in a container: fine for tests only |
| CloudWatch | Works without setup | Prometheus and Grafana, if you want one view for all |
| One AWS region, two zones | Survives the loss of one data centre | Two regions: expensive, rarely needed |

Write this table for **your** project. Interviewers ask "why", not "what". For the services, see the [AWS notes](../../05-aws/README.md).

The app needs a reason for the database: extend the shop from [project 2](02-project-container-ci.md) with `GET /orders` and `POST /orders`, or use your own Node or Spring app.

## The repo

```text
shop-platform/
  app/                 code, tests, Dockerfile
  infra/
    modules/network    VPC, subnets, routes
    modules/service    ALB, ECS service, logs, alarms
    modules/database   RDS, its secret
    envs/staging       small sizes, own state file
    envs/production
  .github/workflows/   ci.yml (pull requests), deploy.yml (main)
  docs/                architecture.md, RUNBOOK.md, postmortems/
```

## Steps

### Week 1 — Network, database, one task by hand

1. S3 bucket for the state, with versioning and `use_lockfile`.
2. Network module: two public and two private subnets.
3. RDS in the private subnets, not public. Let AWS create the password: `manage_master_user_password = true` stores it in Secrets Manager, so it is not in your code.
4. Security groups as a chain: internet → ALB (443), ALB → app (8000), app → database (5432). Each one refers to the **group** before it, not to IP addresses.

### Week 2 — The service

The part that makes deployments safe:

```hcl
resource "aws_ecs_service" "shop" {
  name            = "shop"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.shop.arn
  desired_count   = 2
  launch_type     = "FARGATE"

  deployment_minimum_healthy_percent = 100
  deployment_maximum_percent         = 200

  deployment_circuit_breaker {
    enable   = true
    rollback = true # back to the last completed deployment
  }

  network_configuration {
    subnets         = var.private_subnet_ids
    security_groups = [aws_security_group.app.id]
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.shop.arn
    container_name   = "shop"
    container_port   = 8000
  }

  wait_for_steady_state = true # apply waits until the service is stable
}
```

Tasks in private subnets need a way to ECR, Secrets Manager and CloudWatch: a NAT gateway (simple, costs per hour and per GB) or VPC endpoints. Write in the README which one you chose and what it costs.

### Week 3 — The pipeline, without stored keys

GitHub can prove to AWS who it is with a short-lived token (**OIDC**). AWS then gives temporary credentials for one role. The role's trust policy decides **which repo and which environment** may do this:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Federated": "arn:aws:iam::111122223333:oidc-provider/token.actions.githubusercontent.com"},
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
        "token.actions.githubusercontent.com:sub": "repo:yourname/shop-platform:environment:production"
      }
    }
  }]
}
```

Two traps: without the `sub` condition, workflows of **other** repos could take the role. And the text of `sub` changed: repos created after 15 July 2026 use a form with numeric ids, such as `repo:yourname@111111/shop-platform@222222:environment:production`. Older tutorials don't show it. If you get "not authorized to perform sts:AssumeRoleWithWebIdentity", compare this value first.

```yaml
# file: .github/workflows/deploy.yml
name: deploy
on:
  push:
    branches: [main]

permissions:
  contents: read
  id-token: write              # may ask for the OIDC token

concurrency: production        # never two deployments at once

jobs:
  deploy:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    environment: production    # here you can require an approval
    env:
      AWS_REGION: eu-central-1
      REPO: 111122223333.dkr.ecr.eu-central-1.amazonaws.com/shop
    steps:
      - uses: actions/checkout@v7
      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: arn:aws:iam::111122223333:role/shop-deploy
          aws-region: ${{ env.AWS_REGION }}
      - name: Test, build, push
        run: |
          docker build --target test app
          docker build --target final --build-arg APP_VERSION=${GITHUB_SHA::7} -t "$REPO:${GITHUB_SHA::7}" app
          aws ecr get-login-password | docker login --username AWS --password-stdin "${REPO%%/*}"
          docker push "$REPO:${GITHUB_SHA::7}"
      - uses: hashicorp/setup-terraform@v4
      - name: Deploy
        working-directory: infra/envs/production
        run: |
          terraform init -input=false
          terraform apply -input=false -auto-approve -var image_tag=${GITHUB_SHA::7}
      - name: Smoke test
        run: |
          curl -fsS --retry 10 --retry-delay 3 --retry-all-errors https://shop.example.com/ | tee answer.json
          grep -q "${GITHUB_SHA::7}" answer.json        # is it really the NEW version?
```

Terraform also changes the image version here, so there is **one owner** of the task definition. Many teams instead deploy the image with a separate step and tell Terraform to ignore that field. Both are fine; mixing them without thinking makes each tool undo the other.

If the circuit breaker rolls back, the *service* is healthy again but runs the old version. The pipeline must be **red** in this case. That is why the smoke test looks for the new version, and not only for "healthy". Test it.

### Week 4 — Operate it

1. **Dashboard** with the four golden signals: traffic, errors, latency, saturation.
2. **Alarms on symptoms**: 5xx rate at the load balancer, p95 latency, fewer than two healthy tasks. Send them to SNS.
3. **Runbook**: for each alarm, what it means, how to check, how to repair, who to ask.
4. **Restore test**: restore yesterday's RDS snapshot into a new instance and count the rows. A backup that was never restored is only a hope.
5. **Game day**: break things on purpose.

| Break | Expected | Write down |
|---|---|---|
| Stop one task | ECS starts a new one; users notice nothing | Minutes until two are healthy |
| Deploy an image that crashes at start | Circuit breaker rolls back; pipeline is red | How long it took |
| Remove the app's rule in the database security group | Errors, alarm; `terraform plan` shows the change | Time until the alarm, time until you found it |
| Run a load test | Autoscaling adds tasks | Requests per second at the limit, and what limited it |
| `terraform destroy`, then build it again | All back, data from the snapshot | Total time |

Write one **postmortem** about the worst result: timeline, impact, causes, what went well, actions.

### Every evening

```bash
# no-run
terraform -chdir=infra/envs/production destroy
```

NAT gateway, load balancer, RDS and public addresses cost money every hour, also at night. RDS final snapshots, ECR images and log groups can stay behind; look for them.

## The README that gets read

A visitor gives you one minute. Put this at the top:

1. One sentence: what it is.
2. The architecture picture.
3. A short recording or screenshots: pull request → pipeline → live → dashboard.
4. Numbers you measured: pipeline time, rollback time, rebuild time.
5. "Decisions and trade-offs": three choices with reasons.
6. "What broke": link to the postmortem.
7. How to run it, and how to **destroy** it.

No account ids, keys or state files in the repo. Check the Git history too.

## What it proves

You can take a change from a laptop to users, safely, and you know what to do when it fails. That is the job.

---

← [Project 4: Kubernetes with GitOps](04-project-kubernetes-gitops.md) | [Section overview](README.md) · [Quick view](notes.md) | [Interview questions](06-interview-questions.md) →
