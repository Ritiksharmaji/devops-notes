# Amazon ECS (Elastic Container Service)

> Notes in my own words. Numbers and defaults checked against the AWS documentation in December 2026.
> Goes with [RDS](rds.md): the app deployed here connects to the database created there.

## Contents

1. [What ECS is](#1-what-ecs-is)
2. [The building blocks](#2-the-building-blocks)
3. [Where containers run: Fargate, EC2, Managed Instances](#3-where-containers-run-fargate-ec2-managed-instances)
4. [Task definition](#4-task-definition)
5. [IAM roles](#5-iam-roles)
6. [Networking](#6-networking)
7. [Load balancer and health checks](#7-load-balancer-and-health-checks)
8. [Secrets and configuration](#8-secrets-and-configuration)
9. [Storage](#9-storage)
10. [Hands-on: deploy an app on Fargate](#10-hands-on-deploy-an-app-on-fargate)
11. [Deployments and rollback](#11-deployments-and-rollback)
12. [Auto scaling](#12-auto-scaling)
13. [Logs, metrics and debugging](#13-logs-metrics-and-debugging)
14. [Cost](#14-cost)
15. [ECS vs EKS vs Lambda](#15-ecs-vs-eks-vs-lambda)
16. [Common errors and fixes](#16-common-errors-and-fixes)
17. [Quick view](#17-quick-view)
18. [Interview questions](#18-interview-questions)

---

## 1. What ECS is

**Amazon ECS** is AWS's own **container orchestrator**. You give it a Docker image and say "keep 3 copies running". ECS then:

- **places** the containers on some compute,
- **restarts** them when they die,
- **connects** them to a load balancer,
- **replaces** them safely when you release a new version,
- **scales** the number of copies up and down.

**Why not just `docker run` on one EC2 server?** If that server dies, the app is down. You would also have to handle restarts, zero-downtime releases and scaling yourself.

There is no charge for the ECS control plane itself. You pay for the compute, load balancer, logs and so on.

## 2. The building blocks

```
Cluster  (logical group)
└── Service  "keep 3 tasks running, behind this load balancer"
    ├── Task  ── container(s)      ← a running copy
    ├── Task  ── container(s)
    └── Task  ── container(s)
          ▲
          └── created from a Task definition revision (web:7)
                    ▲
                    └── points to an image in ECR
```

| Term | Meaning | Docker comparison |
|---|---|---|
| **ECR** | AWS's private image registry | Docker Hub |
| **Task definition** | JSON recipe: image, CPU, memory, ports, env, roles. Every change makes a new **revision** (`web:1`, `web:2`) | `docker-compose.yml` |
| **Task** | One running copy of a task definition; can hold several containers | A running compose stack |
| **Service** | Keeps N tasks alive, handles deployments and the load balancer | No direct match |
| **Cluster** | Logical group of services, tasks and capacity | No direct match |
| **Capacity provider** | Says which compute the tasks use (`FARGATE`, `FARGATE_SPOT`, an EC2 Auto Scaling group, Managed Instances) | The host machine |

**Task or service?**

- **Service** = should always be running: web app, API, queue worker.
- **Standalone task** (`run-task`) = runs once and ends: database migration, report, batch job. **EventBridge Scheduler** can start one on a cron schedule.

**Task lifecycle:** `PROVISIONING → PENDING → ACTIVATING → RUNNING → DEACTIVATING → STOPPING → DEPROVISIONING → STOPPED`

**Essential container:** if a container marked `essential: true` stops, the **whole task** stops. Mark helper (sidecar) containers `essential: false` if the app can live without them.

## 3. Where containers run: Fargate, EC2, Managed Instances

| | **Fargate** | **ECS on EC2** | **ECS Managed Instances** |
|---|---|---|---|
| Who manages servers | AWS; you never see them | You: AMI, patching, scaling | AWS, but they are EC2 instances in your account |
| You pay for | vCPU + memory **per task** | The whole EC2 instance, used or not | The EC2 instances plus a management fee |
| GPU / special hardware | No | Yes | Yes |
| Privileged containers, `host` network | No | Yes | Some extra Linux features; check the docs |
| Best for | Most web apps and APIs, small teams | Steady, heavy load; full control | GPU or special CPUs without the patching work |

**Start with Fargate.** Move only when cost or hardware needs give you a reason.

**Fargate Spot** uses spare AWS capacity at a discount. AWS can take a task back with a **2-minute warning**, so use it for workers and dev environments, not for your only copy of an API.

**ECS Express Mode** is a shortcut: give it an image and two IAM roles, and it creates the Fargate service, HTTPS load balancer, auto scaling and monitoring with sensible defaults. Good for a quick start, but learn the parts below so you can debug them.

### Fargate CPU and memory sizes

Only certain pairs are allowed (1024 CPU units = 1 vCPU):

| CPU units | vCPU | Memory allowed |
|---|---|---|
| 256 | 0.25 | 512 MiB, 1 GB, 2 GB |
| 512 | 0.5 | 1–4 GB (1 GB steps) |
| 1024 | 1 | 2–8 GB (1 GB steps) |
| 2048 | 2 | 4–16 GB (1 GB steps) |
| 4096 | 4 | 8–30 GB (1 GB steps) |
| 8192 | 8 | 16–60 GB (4 GB steps) |
| 16384 | 16 | 32–120 GB (8 GB steps) |
| 32768 | 32 | 60, 120 or 244 GB |

## 4. Task definition

This is the main file you work with. Save it as `taskdef.json`. Replace the account id `111122223333` and region with yours.

```json
{
  "family": "notes-web",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "256",
  "memory": "512",
  "runtimePlatform": { "cpuArchitecture": "X86_64", "operatingSystemFamily": "LINUX" },
  "executionRoleArn": "arn:aws:iam::111122223333:role/notesEcsExecutionRole",
  "taskRoleArn": "arn:aws:iam::111122223333:role/notesEcsTaskRole",
  "containerDefinitions": [
    {
      "name": "web",
      "image": "111122223333.dkr.ecr.ap-south-1.amazonaws.com/notes-web:1.0.0",
      "essential": true,
      "portMappings": [{ "containerPort": 3000, "protocol": "tcp" }],
      "environment": [
        { "name": "PORT", "value": "3000" },
        { "name": "DB_HOST", "value": "notes-db.abc123xyz.ap-south-1.rds.amazonaws.com" },
        { "name": "DB_NAME", "value": "notesdb" }
      ],
      "secrets": [
        { "name": "DB_USER", "valueFrom": "arn:aws:secretsmanager:ap-south-1:111122223333:secret:notes/app-db-AbCdEf:username::" },
        { "name": "DB_PASSWORD", "valueFrom": "arn:aws:secretsmanager:ap-south-1:111122223333:secret:notes/app-db-AbCdEf:password::" }
      ],
      "healthCheck": {
        "command": ["CMD-SHELL", "wget -qO- http://localhost:3000/health || exit 1"],
        "interval": 30,
        "timeout": 5,
        "retries": 3,
        "startPeriod": 20
      },
      "stopTimeout": 30,
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/notes-web",
          "awslogs-region": "ap-south-1",
          "awslogs-stream-prefix": "web"
        }
      }
    }
  ]
}
```

| Field | What to know |
|---|---|
| `family` | Name; ECS adds the revision number (`notes-web:3`) |
| `cpu`, `memory` | Total for the task. On Fargate, must be a pair from the table above |
| `cpuArchitecture` | Must match the image. An Apple Silicon Mac builds **ARM64** by default |
| `image` | Use a fixed tag (`1.0.0` or the git SHA), not `latest`, so you can roll back |
| `environment` | Plain values, visible to anyone who can read the task definition |
| `secrets` | Values fetched from Secrets Manager or SSM Parameter Store at start |
| `healthCheck` | Runs **inside** the container, so the tool (`wget`, `curl`) must exist in the image |
| `stopTimeout` | Seconds between `SIGTERM` and `SIGKILL`. Default 30, max 120 on Fargate |

**Graceful stop:** ECS sends `SIGTERM`, waits `stopTimeout`, then sends `SIGKILL`. Your app should catch `SIGTERM`, finish current requests and close database connections.

## 5. IAM roles

The most mixed-up topic in ECS. There are **two** roles:

| | **Task execution role** | **Task role** |
|---|---|---|
| Used by | ECS itself | **Your code** in the container |
| When | Before and while starting the container | While the app runs |
| Typical permissions | Pull from ECR, write logs, read the secrets in `secrets` | Read S3, send to SQS, call DynamoDB |
| If it is wrong | Task never starts (`CannotPullContainerError`, `ResourceInitializationError`) | App runs, but gets `AccessDenied` |

**Memory trick:** *execution* role = to **start** the task. *Task* role = to **do** the task.

Both use the same trust policy (`trust.json`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ecs-tasks.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

AWS's managed policy `AmazonECSTaskExecutionRolePolicy` covers ECR and logs, but **not secrets**. Add that yourself (`read-secret.json`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:ap-south-1:111122223333:secret:notes/app-db-*"
    }
  ]
}
```

If the secret uses your own KMS key, also allow `kms:Decrypt` on that key.

## 6. Networking

| Mode | How it works | Where |
|---|---|---|
| **awsvpc** | Each task gets its **own network interface and private IP** | Required on Fargate; recommended on EC2 |
| bridge | Docker's virtual network, ports mapped to the host | EC2 only (the Linux default there) |
| host | Container uses the host's network directly | EC2 only |
| none | No external network | EC2 only |

**Usual production layout:**

```
Internet
   │ 443
┌──▼───────────────  public subnets (2 AZs)  ───┐
│  Application Load Balancer      [alb-sg]      │
└──┬────────────────────────────────────────────┘
   │ 3000
┌──▼───────────────  private subnets (2 AZs) ───┐
│  ECS tasks (Fargate)            [app-sg]      │
└──┬────────────────────────────────────────────┘
   │ 5432
┌──▼───────────────  private DB subnets ────────┐
│  RDS PostgreSQL                 [db-sg]       │
└───────────────────────────────────────────────┘
```

**Security groups, chained by group and not by IP** (task IPs change all the time):

| Group | Allow inbound | From |
|---|---|---|
| `alb-sg` | 443 (and 80 to redirect) | the internet |
| `app-sg` | 3000 | `alb-sg` |
| `db-sg` | 5432 | `app-sg` |

**Tasks need a way out** to pull the image, read secrets and write logs. Pick one:

1. **Private subnet + NAT gateway**: simple; costs money per hour and per GB.
2. **Private subnet + VPC endpoints**: `ecr.api`, `ecr.dkr`, `logs`, `secretsmanager` (interface) and `s3` (gateway). No internet needed.
3. **Public subnet + public IP** (`assignPublicIp=ENABLED`): cheapest for learning.

**Service-to-service calls:** use **Service Connect**. ECS adds a small proxy next to each task, so one service calls another by a short name such as `http://orders:3000`, with retries and metrics included. Older setups use Cloud Map DNS discovery or an internal load balancer.

## 7. Load balancer and health checks

An **Application Load Balancer (ALB)** sends traffic to a **target group**. ECS adds and removes task IPs in that group automatically.

- On `awsvpc`, the target type must be **`ip`**, not `instance`.
- Return `200` from a light `/health` route.
- **Do not check the database in the health route.** If the database blips, every task looks unhealthy, ECS replaces them all, and a small problem becomes a full outage.
- Set `healthCheckGracePeriodSeconds` on the service if the app starts slowly, so ECS doesn't kill tasks that are still booting.
- Lower the target group's **deregistration delay** (default 300 s) to about 30 s for short requests; deployments get much faster.

| Check | Run by | Defined in |
|---|---|---|
| Container health check | ECS, inside the container | Task definition |
| Target health check | Load balancer, over the network | Target group |

If **either** fails, the service replaces the task.

## 8. Secrets and configuration

| Kind of value | Put it in |
|---|---|
| Not sensitive (port, log level) | `environment` |
| Passwords, API keys | **Secrets Manager** (can rotate) or SSM Parameter Store `SecureString` |
| Anything secret | Never in the image, git, or `environment` |

To pick one key from a JSON secret, add `:key::` to the ARN: `...:secret:notes/app-db-AbCdEf:password::`.

**Trap:** secrets are read **once, when the container starts**. If the password rotates, running tasks keep the **old** one. Fix it in one of two ways:

- start new tasks after rotation: `aws ecs update-service --cluster notes --service web --force-new-deployment`
- or have the app read the secret from Secrets Manager with the SDK and re-read it when login fails (this uses the **task** role).

## 9. Storage

Container disks are temporary: when the task stops, the files are gone.

| Option | Survives the task? | Use for |
|---|---|---|
| Fargate ephemeral storage | No | Temp files (20 GiB by default, up to 200 GiB) |
| **EFS** | Yes, shared by many tasks | Shared uploads, CMS files |
| **EBS** volume | Service-managed volumes are deleted with the task | Fast scratch disk for one task |
| **S3** (through the SDK) | Yes | User files, images, backups: the usual best choice |

Keep the app **stateless**: data in RDS, files in S3, sessions in Redis or a token. Then any task can be replaced at any time.

## 10. Hands-on: deploy an app on Fargate

**Before you start:** AWS CLI v2 logged in, Docker running, a VPC with 2 public and 2 private subnets, and the database from [rds.md](rds.md). This creates **billable** resources, so do the clean-up at the end.

### Step 1: a small app

`server.js`:

```js
const http = require("node:http");
const fs = require("node:fs");
const { Pool } = require("pg");

// RDS certificates are signed by AWS, so give Node the AWS CA file.
const ca = process.env.DB_CA_FILE;
const pool = new Pool({
  host: process.env.DB_HOST,
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  port: Number(process.env.DB_PORT || 5432),
  ssl: ca ? { ca: fs.readFileSync(ca, "utf8") } : false,
  max: 5, // per task: 10 tasks x 5 = 50 connections
  connectionTimeoutMillis: 5000,
});
pool.on("error", (err) => console.error("idle client error", err.message));

const send = (res, code, body) => {
  res.writeHead(code, { "content-type": "application/json" });
  res.end(JSON.stringify(body));
};

const server = http.createServer(async (req, res) => {
  if (req.url === "/health") return send(res, 200, { ok: true });
  if (req.url === "/time") {
    try {
      const { rows } = await pool.query("SELECT now() AS now");
      return send(res, 200, rows[0]);
    } catch (err) {
      console.error("db error", err.message);
      return send(res, 503, { error: "database unavailable" });
    }
  }
  send(res, 404, { error: "not found" });
});

server.listen(Number(process.env.PORT || 3000), () => console.log("listening"));

// ECS sends SIGTERM before it stops the task.
process.on("SIGTERM", () => {
  console.log("SIGTERM: closing");
  server.close(async () => {
    await pool.end();
    process.exit(0);
  });
});
```

`Dockerfile`:

```dockerfile
FROM node:22-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
ADD https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem /app/rds-ca.pem
RUN chmod 644 /app/rds-ca.pem
ENV DB_CA_FILE=/app/rds-ca.pem
COPY server.js ./
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

Create `package.json` and the lock file with `npm init -y && npm install pg`. Use `CMD ["node", ...]`, not `npm start`, so Node receives `SIGTERM` directly.

### Step 2: push the image to ECR

```bash
export AWS_REGION=ap-south-1
export ACCOUNT=$(aws sts get-caller-identity --query Account --output text)
export REPO=$ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com/notes-web

aws ecr create-repository --repository-name notes-web \
  --image-tag-mutability IMMUTABLE \
  --image-scanning-configuration scanOnPush=true

aws ecr get-login-password | docker login --username AWS --password-stdin $ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com

docker build --platform linux/amd64 -t $REPO:1.0.0 .
docker push $REPO:1.0.0
```

`--platform linux/amd64` matters on an Apple Silicon Mac, because the task definition says `X86_64`.

### Step 3: roles, logs, cluster

```bash
aws iam create-role --role-name notesEcsExecutionRole --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name notesEcsExecutionRole \
  --policy-arn arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy
aws iam put-role-policy --role-name notesEcsExecutionRole \
  --policy-name read-db-secret --policy-document file://read-secret.json

aws iam create-role --role-name notesEcsTaskRole --assume-role-policy-document file://trust.json

aws logs create-log-group --log-group-name /ecs/notes-web
aws logs put-retention-policy --log-group-name /ecs/notes-web --retention-in-days 14

aws ecs create-cluster --cluster-name notes \
  --capacity-providers FARGATE FARGATE_SPOT \
  --settings name=containerInsights,value=enhanced
```

Log groups keep data **forever** unless you set a retention.

### Step 4: security groups and load balancer

```bash
export VPC=vpc-0123456789abcdef0
export PUB_A=subnet-0aaaaaaaaaaaaaaa1 PUB_B=subnet-0bbbbbbbbbbbbbbb2
export PRIV_A=subnet-0ccccccccccccccc3 PRIV_B=subnet-0ddddddddddddddd4

export ALB_SG=$(aws ec2 create-security-group --group-name alb-sg --description "ALB" --vpc-id $VPC --query GroupId --output text)
export APP_SG=$(aws ec2 create-security-group --group-name app-sg --description "ECS tasks" --vpc-id $VPC --query GroupId --output text)

aws ec2 authorize-security-group-ingress --group-id $ALB_SG --protocol tcp --port 80 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $APP_SG --protocol tcp --port 3000 --source-group $ALB_SG

export ALB=$(aws elbv2 create-load-balancer --name notes-alb --type application \
  --subnets $PUB_A $PUB_B --security-groups $ALB_SG \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)

export TG=$(aws elbv2 create-target-group --name notes-web-tg --protocol HTTP --port 3000 \
  --target-type ip --vpc-id $VPC --health-check-path /health \
  --query 'TargetGroups[0].TargetGroupArn' --output text)

aws elbv2 modify-target-group-attributes --target-group-arn $TG \
  --attributes Key=deregistration_delay.timeout_seconds,Value=30

aws elbv2 create-listener --load-balancer-arn $ALB --protocol HTTP --port 80 \
  --default-actions Type=forward,TargetGroupArn=$TG
```

This uses plain HTTP to keep the example short. For real traffic, add an ACM certificate, an HTTPS listener on 443, and redirect 80 to 443.

### Step 5: register the task and create the service

```bash
aws ecs register-task-definition --cli-input-json file://taskdef.json

aws ecs create-service --cluster notes --service-name web \
  --task-definition notes-web \
  --desired-count 2 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[$PRIV_A,$PRIV_B],securityGroups=[$APP_SG],assignPublicIp=DISABLED}" \
  --load-balancers "targetGroupArn=$TG,containerName=web,containerPort=3000" \
  --health-check-grace-period-seconds 60 \
  --deployment-configuration "deploymentCircuitBreaker={enable=true,rollback=true},minimumHealthyPercent=100,maximumPercent=200" \
  --enable-execute-command

aws ecs wait services-stable --cluster notes --services web
```

### Step 6: test it

```bash
export URL=$(aws elbv2 describe-load-balancers --load-balancer-arns $ALB --query 'LoadBalancers[0].DNSName' --output text)
curl http://$URL/health
curl http://$URL/time
```

`/health` works but `/time` returns 503? The app is fine; the problem is the database connection. See [rds.md, connection problems](rds.md#14-common-errors-and-fixes).

### Step 7: release a new version

```bash
docker build --platform linux/amd64 -t $REPO:1.0.1 . && docker push $REPO:1.0.1
# change the image tag in taskdef.json, then:
aws ecs register-task-definition --cli-input-json file://taskdef.json
aws ecs update-service --cluster notes --service web --task-definition notes-web
```

With no revision number, `notes-web` means the latest active revision.

### Step 8: clean up

```bash
aws ecs update-service --cluster notes --service web --desired-count 0
aws ecs delete-service --cluster notes --service web --force
aws ecs wait services-inactive --cluster notes --services web
aws elbv2 delete-load-balancer --load-balancer-arn $ALB
aws elbv2 wait load-balancers-deleted --load-balancer-arns $ALB
aws elbv2 delete-target-group --target-group-arn $TG
aws ecs delete-cluster --cluster notes
aws ecr delete-repository --repository-name notes-web --force
aws logs delete-log-group --log-group-name /ecs/notes-web
```

Then delete the security groups and the two IAM roles, and the NAT gateway if you made one for this.

## 11. Deployments and rollback

| Strategy | How traffic moves | Good for |
|---|---|---|
| **Rolling** (default) | Old tasks are replaced step by step | Most services |
| **Blue/green** | A full new copy starts; traffic switches; the old copy waits during the **bake time** | Fast rollback, testing before the switch |
| **Canary** | A small share (say 10%) first, then all the rest | Risky changes on busy services |
| **Linear** | Equal steps (say 20% every few minutes) | Slow, careful releases |

ECS does all four itself. Blue/green runs both versions together, so it can need double the tasks for a while.

**Rolling update numbers** (desired count = 4):

| `minimumHealthyPercent` / `maximumPercent` | What happens |
|---|---|
| 100 / 200 | Starts up to 4 new, then stops 4 old. Safe; needs extra capacity |
| 50 / 100 | Stops 2 old, starts 2 new, repeats. No extra capacity, less headroom |
| 100 / 100 | Stuck: it can neither stop an old task nor start a new one |

**Deployment circuit breaker:** if new tasks keep failing, ECS marks the deployment failed, and with `rollback=true` returns to the last good version. By default it trips at **50% of the desired count, with a minimum of 3 and a maximum of 200** failures; both the threshold and how failures are counted can be changed. You can also roll back on a **CloudWatch alarm** (for example, a high 5xx rate).

**Manual rollback:** `aws ecs update-service --cluster notes --service web --task-definition notes-web:6`

**Database changes:** during any deployment, old and new code run **at the same time**. Make schema changes in two releases: first add the new column (old code still works), and later remove the old one.

## 12. Auto scaling

ECS **service auto scaling** changes the number of **tasks**. (On EC2 capacity, the number of **instances** must scale too; a capacity provider does that.)

| Policy | Idea |
|---|---|
| **Target tracking** | "Keep average CPU at 60%". Start here |
| Step scaling | Different reactions for different alarm sizes |
| Scheduled | "10 tasks at 9 am on weekdays" |
| Predictive | Scales ahead, based on past patterns |

```bash
aws application-autoscaling register-scalable-target \
  --service-namespace ecs --resource-id service/notes/web \
  --scalable-dimension ecs:service:DesiredCount \
  --min-capacity 2 --max-capacity 10

aws application-autoscaling put-scaling-policy \
  --service-namespace ecs --resource-id service/notes/web \
  --scalable-dimension ecs:service:DesiredCount \
  --policy-name cpu60 --policy-type TargetTrackingScaling \
  --target-tracking-scaling-policy-configuration \
  '{"TargetValue":60,"PredefinedMetricSpecification":{"PredefinedMetricType":"ECSServiceAverageCPUUtilization"},"ScaleOutCooldown":60,"ScaleInCooldown":300}'
```

- **CPU** suits compute-heavy apps. **`ALBRequestCountPerTarget`** suits APIs that mostly wait on a database. **Queue length** suits workers.
- Scale **out** fast and **in** slowly.
- **Check the database limit.** Max tasks × pool size must stay below the database's `max_connections`: 10 × 5 = 50.

## 13. Logs, metrics and debugging

```bash
# live logs
aws logs tail /ecs/notes-web --follow

# what is the service doing? (read the newest events first)
aws ecs describe-services --cluster notes --services web --query 'services[0].events[:5].message'

# why did a task stop?
export TASK=$(aws ecs list-tasks --cluster notes --desired-status STOPPED --query 'taskArns[0]' --output text)
aws ecs describe-tasks --cluster notes --tasks $TASK \
  --query 'tasks[0].{reason:stoppedReason,code:stopCode,containers:containers[].{name:name,exit:exitCode,why:reason}}'

# open a shell in a running task (ECS Exec)
aws ecs execute-command --cluster notes --task <task-id> --container web --interactive --command "/bin/sh"
```

**ECS Exec** needs three things: `enableExecuteCommand` on the service, the Session Manager plugin on your machine, and these actions in the **task role**: `ssmmessages:CreateControlChannel`, `CreateDataChannel`, `OpenControlChannel`, `OpenDataChannel`. It also needs a writable root file system.

Stopped tasks disappear from the API after a short time (about an hour), so check them quickly.

**Alarms worth having:** CPU and memory utilisation, running task count below desired, ALB 5xx count, ALB response time, unhealthy targets.

| Exit code | Meaning |
|---|---|
| 0 | App ended by itself. Wrong for a service: something must keep running |
| 1 | App error; read the logs |
| 137 | Killed (`SIGKILL`): usually **out of memory**, or it ignored `SIGTERM` |
| 139 | Segmentation fault |
| 143 | Ended by `SIGTERM`: a normal stop |

## 14. Cost

- **Right-size first.** Check real CPU and memory use, then shrink the task.
- **ARM64 (Graviton)** tasks cost less per vCPU than x86. Build the image for `linux/arm64`.
- **Fargate Spot** for workers, dev and test.
- **Compute Savings Plans** for steady Fargate use.
- **NAT gateway** is often the surprise on the bill. The free S3 gateway endpoint helps, since ECR image layers come from S3.
- Set **log retention**, and an ECR **lifecycle policy** to delete old images.
- Scale dev services to 0 at night.

## 15. ECS vs EKS vs Lambda

| | **ECS** | **EKS** | **Lambda** |
|---|---|---|---|
| What it is | AWS's own orchestrator | Managed **Kubernetes** | Functions run on events |
| Learning curve | Low to medium | High | Low |
| Control plane cost | None | Hourly fee per cluster | None |
| Works outside AWS | No (the image does, the setup doesn't) | Yes, Kubernetes is standard | No |
| Long-running process | Yes | Yes | No, 30 minutes at most per run (15 in older material) |
| Choose when | You are on AWS and want containers with little work | You need the Kubernetes ecosystem or many clouds | Short, event-driven or rare work |

## 16. Common errors and fixes

| Error | Usual cause | Fix |
|---|---|---|
| `CannotPullContainerError` | No route to ECR, wrong tag, or missing execution role permission | Add NAT or endpoints; check the tag and role |
| `ResourceInitializationError: unable to pull secrets` | Execution role can't read the secret, or no network path | Add `GetSecretValue`; add NAT or the endpoint |
| `exec format error` | ARM image on x86 task, or the reverse | Build with `--platform linux/amd64` |
| `Task failed ELB health checks` | Wrong path or port, app listens on `127.0.0.1`, or slow start | Listen on `0.0.0.0`; check `app-sg`; add a grace period |
| Exit code 137 | Out of memory | Raise memory or fix the leak |
| Tasks start and stop in a loop | App crashes at start | Read the logs and `stoppedReason` |
| ALB returns 503 | No healthy targets | Check the target group's health page |
| ALB returns 504 | App too slow, or a security group blocks it | Check `app-sg` and slow queries |
| `AccessDenied` from the app | Permission is on the wrong role | Put it on the **task** role |
| Deployment never finishes | 100/100 percent, or no capacity | Use 100/200 |

## 17. Quick view

- **Cluster → Service → Task → Container.** The task definition is the recipe; ECR holds the image.
- **Fargate** by default; EC2 or Managed Instances for GPUs and special needs.
- **Execution role** starts the task. **Task role** is for your code.
- Fargate = `awsvpc` = each task has its own IP → target type **`ip`**.
- Chain security groups: ALB → app → database.
- Private tasks need **NAT or VPC endpoints**.
- Secrets are read **only at start**; redeploy after rotation.
- Health route: light, and **no database check**.
- Turn on the **circuit breaker with rollback**. Use fixed image tags.
- Keep containers **stateless**, and handle `SIGTERM`.
- Max tasks × pool size < database `max_connections`.

## 18. Interview questions

<details><summary><b>1. Task definition, task and service: what is the difference?</b></summary>

The task definition is the versioned recipe. A task is one running copy of it. A service keeps a chosen number of tasks running, and handles deployments and the load balancer.
</details>

<details><summary><b>2. Task role or execution role?</b></summary>

The execution role is used by ECS to start the task: pull the image, fetch secrets, write logs. The task role is used by the application code to call AWS services.
</details>

<details><summary><b>3. When would you choose EC2 over Fargate?</b></summary>

For GPUs, special instance types, privileged containers or host networking, or for steady heavy load where well-packed reserved instances cost less. Managed Instances is a middle option: EC2 hardware, with AWS doing the patching.
</details>

<details><summary><b>4. How do you deploy with no downtime?</b></summary>

At least 2 tasks in 2 AZs behind an ALB, minimum healthy 100% and maximum 200%, a correct health check, graceful `SIGTERM` handling, the circuit breaker with rollback, and database changes that work with both the old and new code.
</details>

<details><summary><b>5. A task keeps restarting. How do you debug it?</b></summary>

Read the service events, then the stopped task's `stoppedReason` and exit code, then the logs. No logs at all usually means it failed before the app started: image pull, secrets, role or network. Exit 137 points to memory. A health check message points to the path, port, security group or slow start.
</details>

<details><summary><b>6. How does a private task pull its image without internet access?</b></summary>

Through VPC endpoints: interface endpoints for `ecr.api`, `ecr.dkr`, `logs` and `secretsmanager`, and a gateway endpoint for S3, where the image layers are stored.
</details>

<details><summary><b>7. The database password rotated and new connections fail. Why?</b></summary>

ECS injects secrets only when the container starts, so running tasks still have the old password. Force a new deployment after rotation, or read the secret in code and refresh it when login fails.
</details>

<details><summary><b>8. Traffic grew, ECS scaled out, and then the database failed. What happened?</b></summary>

Each new task opened its own connection pool, and the total passed the database's `max_connections`. Lower the pool size, cap the maximum number of tasks, or put RDS Proxy in between.
</details>
