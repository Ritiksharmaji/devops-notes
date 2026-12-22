# What is Elastic Beanstalk?

> Part of **AWS Elastic Beanstalk** (GeeksforGeeks AWS tutorial, section 4). Notes are in my own words.

> **Name warning.** The GfG tutorial shortens this service to "EBS". In AWS, **EBS almost always means Elastic Block Store**, the disks of EC2 ([storage section](../07-storage-and-delivery/README.md)). Say "Beanstalk" or "EB" for this one, especially in an interview.

## What it is

You upload your web app. **Elastic Beanstalk** creates the servers, load balancer, scaling, monitoring and deployments for you. It is AWS's oldest **Platform as a Service (PaaS)**, similar in idea to Heroku.

The difference from many PaaS products: everything it makes is **normal AWS resources in your own account**. You can see the EC2 instances, open a session on them, and change settings.

**Price:** Beanstalk itself is free. You pay for the EC2 instances, load balancer, disks and so on.

**Status (December 2026):** open to new customers and still updated, with new platform versions every month.

## The words

```
Application  "notes-app"
├── Application versions   v1, v2, v3   (zip files in S3)
└── Environments
    ├── notes-dev    runs v3   (single instance)
    └── notes-prod   runs v2   (load balanced)
```

| Term | Meaning |
|---|---|
| **Application** | A folder that holds versions and environments |
| **Application version** | One labelled copy of your code (a **source bundle**: a `.zip` or `.war` in S3) |
| **Environment** | The running AWS resources. It runs **one** version at a time |
| **Platform** | OS + language + web server, such as "Node.js 24 on Amazon Linux 2023" |
| **Option settings** | The configuration: instance type, size of the group, health path, environment variables |
| **Saved configuration** | Option settings stored as a template for the next environment |

## Two tiers

| | Web server environment | Worker environment |
|---|---|---|
| Work arrives by | HTTP from users | Messages in an **SQS** queue |
| Has | Load balancer (or one public instance) | A small daemon that reads the queue and POSTs each message to your app on `localhost` |
| For | Sites and APIs | Emails, reports, image processing, scheduled jobs (`cron.yaml`) |

## Two modes: Standard and Cluster

Older tutorials know only the first one.

| | **Beanstalk Standard** | **Beanstalk Cluster** |
|---|---|---|
| Runs on | EC2 instances in an Auto Scaling group | Containers on an **EKS** cluster that Beanstalk creates and runs |
| You give | Code for a platform, or Docker | A container image, or code that is built into one |
| `.ebextensions` files | Yes | **No**; use option settings and the Dockerfile |
| Windows apps | Yes | No |
| Good for | One or a few small apps | Many environments that share compute; faster deployments and scaling |

These notes use **Standard**, like the tutorial.

## What it creates (Standard, load balanced)

```
users ─► Load balancer ─► EC2 instances in an Auto Scaling group
          (own security      ├─ nginx (port 80) ─► your app (PORT)
           group)           └─ health agent
 also: S3 bucket, CloudWatch alarms, security groups, a CloudFormation stack that ties it together
```

A **single instance** environment has one EC2 instance and no load balancer: cheap, good for learning and dev, not highly available.

## Platforms

Go, Java (Corretto, also with Tomcat), .NET (Linux and Windows), Node.js, PHP, Python, Ruby and Docker. A platform is **retired** when its language version reaches end of life:

- All **Amazon Linux 2** platforms were retired in August 2026. Use **Amazon Linux 2023**.
- **Node.js 22** on AL2023 is planned for retirement in July 2027, so start new Node apps on 24 or newer.

A retired environment goes on running but gets no more updates. The [platform schedule](https://docs.aws.amazon.com/elasticbeanstalk/latest/dg/platforms-schedule.html) has the dates. **Managed platform updates** can install minor and patch versions for you in a weekly window.

## Is it still a good choice?

| You want | Look at |
|---|---|
| To run a classic web app on servers with little setup | **Elastic Beanstalk** |
| Containers without servers | **ECS on Fargate**, or ECS Express Mode for a quick start ([ECS notes](../ecs.md)) |
| Event-driven or very low traffic | **Lambda** ([section 05](../05-lambda-and-containers/README.md)) |
| Full control of every piece | EC2 and Auto Scaling with infrastructure as code |

**AWS App Runner** was often named as the simple alternative. It is closed to new customers (announced 31 March 2026).

| Pros | Cons |
|---|---|
| Very quick start | Less control than building it yourself |
| No extra charge | A wrong `.ebextensions` file can break an environment, and errors are hard to read |
| Deployment policies built in | Deployments are slower than with containers |
| Standard AWS resources you can inspect | Servers still run (and cost) all day |

## Common mistakes

- **Changing the created resources by hand** in the EC2 console. The next update may put them back. Change option settings.
- **Creating the production database inside the environment.** By default it is tied to the environment's life. Create [RDS](../rds.md) separately and pass the connection details.
- **Writing uploads to the local disk.** Instances are replaced. Use S3.

---

[Section overview](README.md) · [Quick view](notes.md) | [Launching an application on Elastic Beanstalk](02-launch-an-application.md) →

---

[Section overview](README.md) · [Quick view](notes.md) | [Launching an application on Elastic Beanstalk](02-launch-an-application.md) →
