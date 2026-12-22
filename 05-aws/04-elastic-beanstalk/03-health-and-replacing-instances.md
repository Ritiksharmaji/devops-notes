# Health, and replacing unhealthy instances

> Part of **AWS Elastic Beanstalk** (GeeksforGeeks AWS tutorial, section 4). Notes are in my own words.

## Three different health checks

This is the part that confuses people: three parts of AWS check your instance, and each asks a different question.

| Who | Question | If it fails |
|---|---|---|
| **EC2 status check** | Is the virtual machine alive? | Auto Scaling replaces the instance |
| **Load balancer check** | Does the app answer on the health path? | No more traffic to it, but **by default it is not replaced** |
| **Beanstalk enhanced health** | How is the whole environment: errors, slow requests, CPU, deployments? | A colour and a status; no replacement |

So, with the default settings:

```
app crashes, VM is fine
   ├─ load balancer:  "unhealthy", stops sending users    ✓
   └─ Auto Scaling:   "the VM is running, all good"       ✗ stays broken
```

AWS chose this on purpose: if a new version crashes at start, instances are not killed again and again, and you can look at a broken one. In production you usually want replacement.

## Health colours

| Status | Colour | Meaning |
|---|---|---|
| **Ok** | Green | Fine |
| **Info** | Green | An operation is running |
| **Warning** | Yellow | Some failures |
| **Degraded** | Red | Many failures |
| **Severe** | Red | Very many failures |
| **Pending** | Grey | Still starting |
| **Unknown / No data** | Grey | The health agent sends nothing |

**Enhanced** health needs the service role and an agent on the instance (included in the platforms). **Basic** health only looks at the load balancer and status checks.

```bash
export AWS_REGION=ap-south-1
aws elasticbeanstalk describe-environment-health \
  --environment-name notes-prod --attribute-names All
aws elasticbeanstalk describe-instances-health \
  --environment-name notes-prod --attribute-names HealthStatus Causes Deployment \
  --query "InstanceHealthList[].[InstanceId,HealthStatus,Causes[0]]" --output table
```

`Causes` says in plain words what is wrong. With the EB CLI, `eb health --refresh` shows it live.

**4xx errors count too.** Bots asking for pages that don't exist can turn a small app yellow. You can tell enhanced health to ignore application 4xx errors: Configuration > Monitoring > Health monitoring rule customization.

## Replace instances when the app is broken

Two changes are needed: a **real health path**, and an Auto Scaling group that **listens to the load balancer**.

Both go in `.ebextensions`: a folder in your source bundle with YAML files ending in `.config`.

```bash
mkdir -p .ebextensions
```

```yaml
# file: .ebextensions/01-health.config
option_settings:
  aws:elasticbeanstalk:environment:process:default:
    HealthCheckPath: /health
    MatcherHTTPCode: "200"
    HealthCheckInterval: "15"
    UnhealthyThresholdCount: "3"
```

```yaml
# file: .ebextensions/02-autoscaling.config
Resources:
  AWSEBAutoScalingGroup:
    Type: AWS::AutoScaling::AutoScalingGroup
    Properties:
      HealthCheckType: ELB
      HealthCheckGracePeriod: 300
```

| Setting | Meaning |
|---|---|
| `HealthCheckPath` | The page to test. The default is `/`, which may answer even when the app is half broken |
| `HealthCheckType: ELB` | Replace an instance also when the **load balancer** calls it unhealthy. EC2 checks still count |
| `HealthCheckGracePeriod` | Seconds after launch in which failures are ignored. Set it **longer than your slowest start** |

`AWSEBAutoScalingGroup` is the fixed name Beanstalk gives to its group in CloudFormation. There is no normal option setting for the health check type, so we change the resource directly with `Resources`.

This needs a **load-balanced** environment. A single instance environment has no load balancer to ask.

Deploy it as part of a new version:

```bash
zip -r app-v3.zip server.js package.json Procfile .ebextensions
BUCKET="elasticbeanstalk-$AWS_REGION-111122223333"
aws s3 cp app-v3.zip "s3://$BUCKET/notes-app/app-v3.zip"
aws elasticbeanstalk create-application-version --application-name notes-app \
  --version-label v3 --source-bundle S3Bucket="$BUCKET",S3Key=notes-app/app-v3.zip
aws elasticbeanstalk update-environment --environment-name notes-prod --version-label v3
```

The files are the same as in [the launch topic](02-launch-an-application.md), plus the new folder. `notes-prod` stands for a load-balanced environment (`EnvironmentType` = `LoadBalanced`, `LoadBalancerType` = `application`). **Billable:** at least a load balancer and the instances.

### Check that it worked

```bash
ASG=$(aws elasticbeanstalk describe-environment-resources --environment-name notes-prod \
  --query "EnvironmentResources.AutoScalingGroups[0].Name" --output text)
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names "$ASG" \
  --query "AutoScalingGroups[0].[HealthCheckType,HealthCheckGracePeriod]"

# later: what was replaced, and why?
aws autoscaling describe-scaling-activities --auto-scaling-group-name "$ASG" \
  --max-items 5 --query "Activities[].[StartTime,Cause]" --output table
```

### Replace one instance now

```bash
INSTANCE_ID=$(aws elasticbeanstalk describe-environment-resources --environment-name notes-prod \
  --query "EnvironmentResources.Instances[0].Id" --output text)
aws autoscaling set-instance-health --instance-id "$INSTANCE_ID" \
  --health-status Unhealthy --no-should-respect-grace-period
```

Auto Scaling removes it and starts a new one. Keep at least two instances, so users don't notice.

## What a good health path checks

- Answer **fast**, without login, with `200`.
- Check that the app itself works.
- **Be careful with the database.** If `/health` fails whenever the database is down, *all* instances look broken together, and Auto Scaling replaces every one of them, which helps nobody. Check the database in a separate monitoring URL.

## Clean up

Terminate the environment and remove the version. This is the same as in [the launch topic](02-launch-an-application.md#clean-up):

```bash
aws elasticbeanstalk terminate-environment --environment-name notes-prod
aws elasticbeanstalk wait environment-terminated --environment-names notes-prod
aws elasticbeanstalk delete-application-version --application-name notes-app \
  --version-label v3 --delete-source-bundle
```

## Common mistakes

- **Grace period too short.** The app needs 4 minutes, the limit is 2, so instances are replaced for ever and the site never comes up.
- **Tabs in a `.config` file.** YAML allows only spaces.
- **The same key twice in one file**, such as two `option_settings` blocks. One is silently dropped.
- **`.ebextensions` missing in the zip.** It starts with a dot, and `zip -r app.zip *` skips it.
- **Only one instance.** Replacement then means downtime.
- **Not reading logs before the instance is gone.** Turn on log streaming to CloudWatch (`StreamLogs` in `aws:elasticbeanstalk:cloudwatch:logs`).

---

← [Launching an application on Elastic Beanstalk](02-launch-an-application.md) | [Section overview](README.md) · [Quick view](notes.md) | [Adding a security group (.ebextensions and option settings)](04-security-groups-and-configuration.md) →

---

← [Launching an application on Elastic Beanstalk](02-launch-an-application.md) | [Section overview](README.md) · [Quick view](notes.md) | [Adding a security group (.ebextensions and option settings)](04-security-groups-and-configuration.md) →
