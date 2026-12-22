# AWS Elastic Beanstalk — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [What it is](01-what-is-elastic-beanstalk.md) | PaaS: you bring code, it builds normal AWS resources in your account |
| 2 | [Launch an app](02-launch-an-application.md) | Zip → S3 → version → environment; needs two roles |
| 3 | [Health and replacing](03-health-and-replacing-instances.md) | Set the group's health check to `ELB` or a crashed app is never replaced |
| 4 | [Security groups and config](04-security-groups-and-configuration.md) | Add groups with `.ebextensions` or option settings; use the group as a badge for the database |

## Words

**Application** (folder) → **application version** (zip in S3) → **environment** (running resources, one version at a time) on a **platform** (OS + language).

## Cheat sheet

```bash
# no-run  (templates)
aws elasticbeanstalk list-available-solution-stacks
aws elasticbeanstalk create-application --application-name APP
aws elasticbeanstalk create-application-version --application-name APP --version-label v2 \
  --source-bundle S3Bucket=B,S3Key=K
aws elasticbeanstalk create-environment --application-name APP --environment-name ENV \
  --version-label v1 --solution-stack-name "..." --option-settings file://options.json
aws elasticbeanstalk update-environment --environment-name ENV --version-label v2     # deploy or roll back
aws elasticbeanstalk describe-events --environment-name ENV --max-items 15
aws elasticbeanstalk describe-environment-health --environment-name ENV --attribute-names All
aws elasticbeanstalk swap-environment-cnames --source-environment-name BLUE --destination-environment-name GREEN
aws elasticbeanstalk terminate-environment --environment-name ENV

eb init; eb create ENV; eb deploy; eb health; eb logs; eb terminate ENV               # EB CLI
```

```yaml
# .ebextensions/app.config
option_settings:
  aws:elasticbeanstalk:environment:process:default:
    HealthCheckPath: /health
  aws:autoscaling:launchconfiguration:
    SecurityGroups: sg-0123456789abcdef0
Resources:
  AWSEBAutoScalingGroup:
    Type: AWS::AutoScaling::AutoScalingGroup
    Properties:
      HealthCheckType: ELB
      HealthCheckGracePeriod: 300
```

## Which deployment policy when

| Policy | Downtime | Extra cost | Choose it for |
|---|---|---|---|
| AllAtOnce (default) | Short | None | Dev |
| Rolling | None, less capacity | None | Cheap production |
| RollingWithAdditionalBatch | None | Small | Production that needs full capacity |
| Immutable | None | Double for a while | Safe production |
| TrafficSplitting | None | Double for a while | Canary test with real users |
| Blue/green (own swap) | None | Second environment | Big changes, new platform |

## Who checks what

| Check | Looks at | Result |
|---|---|---|
| EC2 status | The VM | Replaced |
| Load balancer | Health path | Out of traffic; replaced only with `HealthCheckType: ELB` |
| Enhanced health | Whole environment | Colour and causes |

## Traps to remember

- **EBS** = Elastic Block Store. Beanstalk is **EB**.
- The **instance profile is no longer created for you**. Make it first.
- Files must be at the **top of the zip**, and `.ebextensions` must be in it.
- A setting made **directly** on the environment beats `.ebextensions`.
- One YAML key twice in a file: one is dropped.
- Terminate the **environment**, never its instance.
- Keep the **database outside** the environment.
- Amazon Linux 2 platforms were retired in August 2026: use AL2023.
- `.ebextensions` works in **Standard** mode only, not in Cluster mode.

### One line to remember

**Beanstalk is free glue around EC2, Auto Scaling and a load balancer: change it through its settings, not by hand.**

## Practice questions

**1. What does Beanstalk cost?**

<details><summary>Answer</summary>

Nothing extra. You pay for what it creates: EC2, disks, load balancer, S3, public IPv4 addresses, logs.

</details>

**2. The Node process crashes on one of three instances. What happens with default settings?**

<details><summary>Answer</summary>

The load balancer marks it unhealthy and stops sending traffic. Auto Scaling uses EC2 status checks only, so it sees a healthy VM and keeps it. Set `HealthCheckType: ELB` on `AWSEBAutoScalingGroup` to have it replaced.

</details>

**3. After you set `HealthCheckType: ELB`, instances are replaced again and again and the site never comes up. Why?**

<details><summary>Answer</summary>

Most likely the grace period is shorter than the start-up time, or the health path does not return 200. Make the period longer and check the path on the instance.

</details>

**4. You put `SecurityGroups` in `.ebextensions` and deployed, but nothing changed. Name a likely reason.**

<details><summary>Answer</summary>

The option was already set directly on the environment (by the console, CLI or EB CLI), and that wins. Remove it with `--options-to-remove` or change it there.

</details>

**5. How do you let only the app reach the database, also after scaling out?**

<details><summary>Answer</summary>

Attach a group such as `notes-app-sg` to the instances and allow port 5432 in the database's group with that group as the source. New instances carry the group, so no rule needs editing.

</details>

**6. When do you use a worker environment?**

<details><summary>Answer</summary>

For background work. A daemon on the instance reads messages from SQS and sends each one to your app as an HTTP POST. A `200` answer deletes the message.

</details>

**7. How do you move from Node.js 22 to 24 with no downtime?**

<details><summary>Answer</summary>

Blue/green. Create a second environment on the Node.js 24 platform, deploy and test it, then swap the CNAMEs. Keep the old one until you are sure, then terminate it.

</details>
