# Launching an application on Elastic Beanstalk

> Part of **AWS Elastic Beanstalk** (GeeksforGeeks AWS tutorial, section 4). Notes are in my own words.

> **Billable.** Beanstalk is free, but the EC2 instance, its disk, its public IPv4 address and the S3 storage are not. Clean up at the end.

We deploy a small Node.js app to a **single instance** environment with the AWS CLI.

## 1. The app

```js
// file: server.js
const http = require("node:http");

const port = process.env.PORT || 8080;

http
  .createServer((req, res) => {
    if (req.url === "/health") {
      res.writeHead(200, { "content-type": "text/plain" });
      return res.end("ok");
    }
    res.writeHead(200, { "content-type": "application/json" });
    res.end(JSON.stringify({ app: "notes-app", stage: process.env.STAGE || "none" }));
  })
  .listen(port, () => console.log(`listening on ${port}`));
```

```bash
cat > package.json <<'JSON'
{
  "name": "notes-app",
  "version": "1.0.0",
  "private": true,
  "engines": { "node": "24.x" },
  "scripts": { "start": "node server.js" }
}
JSON
printf 'web: npm start\n' > Procfile
```

- **nginx** on the instance listens on port 80 and forwards to your app's port. We set `PORT` ourselves in step 4, so app and proxy surely agree.
- The **Procfile** gives the start command. Without it, Beanstalk runs `npm start`.

## 2. The source bundle

```bash
zip -r app-v1.zip server.js package.json Procfile
```

**The files must be at the top level of the zip**, not inside a folder. This is the most common reason for a failed first deployment. If you zip everything with `zip -r app.zip .`, hidden folders such as `.ebextensions` are included, but leave out `node_modules`, `.git` and `.env`.

## 3. Two roles

| Role | Who uses it | For what |
|---|---|---|
| **Service role** | Beanstalk | Reading health, platform updates |
| **Instance profile** | Your EC2 instances | Uploading logs, plus whatever your app needs |

Beanstalk used to create the instance profile by itself. **It no longer does**, so old tutorials fail at this step.

```bash
cat > eb-service-trust.json <<'JSON'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "elasticbeanstalk.amazonaws.com" },
      "Action": "sts:AssumeRole",
      "Condition": { "StringEquals": { "sts:ExternalId": "elasticbeanstalk" } }
    }
  ]
}
JSON
cat > ec2-trust.json <<'JSON'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
JSON

aws iam create-role --role-name notes-eb-service-role \
  --assume-role-policy-document file://eb-service-trust.json
aws iam attach-role-policy --role-name notes-eb-service-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSElasticBeanstalkEnhancedHealth
aws iam attach-role-policy --role-name notes-eb-service-role \
  --policy-arn arn:aws:iam::aws:policy/AWSElasticBeanstalkManagedUpdatesCustomerRolePolicy

aws iam create-role --role-name notes-eb-ec2-role \
  --assume-role-policy-document file://ec2-trust.json
aws iam attach-role-policy --role-name notes-eb-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/AWSElasticBeanstalkWebTier
aws iam attach-role-policy --role-name notes-eb-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam create-instance-profile --instance-profile-name notes-eb-ec2-profile
aws iam add-role-to-instance-profile --instance-profile-name notes-eb-ec2-profile \
  --role-name notes-eb-ec2-role
```

The SSM policy is our addition, so that [Session Manager](../03-ec2/README.md) works without an open SSH port.

## 4. Upload and create

```bash
export AWS_REGION=ap-south-1
aws elasticbeanstalk create-storage-location          # makes the bucket if it isn't there
BUCKET="elasticbeanstalk-$AWS_REGION-111122223333"    # always this pattern: Region + your account id
aws s3 cp app-v1.zip "s3://$BUCKET/notes-app/app-v1.zip"

aws elasticbeanstalk create-application --application-name notes-app
aws elasticbeanstalk create-application-version --application-name notes-app \
  --version-label v1 --source-bundle S3Bucket="$BUCKET",S3Key=notes-app/app-v1.zip

# the current Node.js 24 platform name
STACK=$(aws elasticbeanstalk list-available-solution-stacks --output text \
  --query "SolutionStacks[?contains(@, 'Amazon Linux 2023') && ends_with(@, 'running Node.js 24')] | [0]")
echo "$STACK"
```

```bash
cat > options.json <<'JSON'
[
  { "Namespace": "aws:elasticbeanstalk:environment", "OptionName": "EnvironmentType", "Value": "SingleInstance" },
  { "Namespace": "aws:elasticbeanstalk:environment", "OptionName": "ServiceRole", "Value": "notes-eb-service-role" },
  { "Namespace": "aws:autoscaling:launchconfiguration", "OptionName": "IamInstanceProfile", "Value": "notes-eb-ec2-profile" },
  { "Namespace": "aws:autoscaling:launchconfiguration", "OptionName": "DisableIMDSv1", "Value": "true" },
  { "Namespace": "aws:ec2:instances", "OptionName": "InstanceTypes", "Value": "t3.micro" },
  { "Namespace": "aws:elasticbeanstalk:application:environment", "OptionName": "PORT", "Value": "8080" },
  { "Namespace": "aws:elasticbeanstalk:application:environment", "OptionName": "STAGE", "Value": "dev" },
  { "Namespace": "aws:elasticbeanstalk:healthreporting:system", "OptionName": "SystemType", "Value": "enhanced" }
]
JSON

aws elasticbeanstalk create-environment --application-name notes-app \
  --environment-name notes-dev --version-label v1 \
  --solution-stack-name "$STACK" --option-settings file://options.json
aws elasticbeanstalk wait environment-exists --environment-names notes-dev

aws elasticbeanstalk describe-environments --environment-names notes-dev \
  --query "Environments[0].[Status,Health,CNAME]" --output text
```

The first launch takes several minutes. `Status` goes from `Launching` to `Ready`; then open the `CNAME` address in a browser. If something fails, read the events:

```bash
aws elasticbeanstalk describe-events --environment-name notes-dev --max-items 15 \
  --query "Events[].[EventDate,Severity,Message]" --output table
```

**Console:** Elastic Beanstalk > Create application. The wizard asks for name, platform, code, a preset (**Single instance** or **High availability**), and the two roles. The rest can stay at the defaults.

The default address is plain **HTTP**. For real users, use your own domain with an ACM certificate on the load balancer.

## 5. Deploy a new version

```bash
zip -r app-v2.zip server.js package.json Procfile
aws s3 cp app-v2.zip "s3://$BUCKET/notes-app/app-v2.zip"
aws elasticbeanstalk create-application-version --application-name notes-app \
  --version-label v2 --source-bundle S3Bucket="$BUCKET",S3Key=notes-app/app-v2.zip
aws elasticbeanstalk update-environment --environment-name notes-dev --version-label v2
```

**Roll back** = run the last command again with `--version-label v1`.

### Deployment policies

| Policy | How | Downtime? | Extra instances? |
|---|---|---|---|
| **AllAtOnce** (default) | Every instance at the same time | **Yes, short** | No |
| **Rolling** | Batch by batch | No, but less capacity | No |
| **RollingWithAdditionalBatch** | Adds a batch first | No | One batch |
| **Immutable** | New set of instances, then removes the old set | No; the safest rollback | Full second set for a while |
| **TrafficSplitting** | Like immutable, but sends some percent of users first (**canary**) | No | Full second set for a while |

Set it with option `DeploymentPolicy` in `aws:elasticbeanstalk:command`. Everything except AllAtOnce and Immutable needs a load-balanced environment to make sense.

**Blue/green** is a sixth way that you do yourself: create a second environment, test it, then `aws elasticbeanstalk swap-environment-cnames`. DNS caching means some users move late.

## The EB CLI

`eb` is a separate tool made for daily use. It does the zip, upload and version steps in one go.

```bash
# no-run  (EB CLI templates; installed separately)
eb init notes-app --region ap-south-1    # asks for the platform
eb create notes-dev --single
eb deploy
eb status
eb logs
eb open
eb terminate notes-dev
```

## Settings and secrets

- Normal settings: environment variables in `aws:elasticbeanstalk:application:environment`. They are visible to anyone who may read the configuration.
- **Secrets:** use `aws:elasticbeanstalk:application:environmentsecrets`. The value is the **ARN** of a Secrets Manager secret or Parameter Store parameter, and Beanstalk fills the variable on the instance. The instance role needs permission to read it.

## Clean up

```bash
aws elasticbeanstalk terminate-environment --environment-name notes-dev
aws elasticbeanstalk wait environment-terminated --environment-names notes-dev
aws elasticbeanstalk delete-application-version --application-name notes-app \
  --version-label v1 --delete-source-bundle
aws elasticbeanstalk delete-application-version --application-name notes-app \
  --version-label v2 --delete-source-bundle
aws elasticbeanstalk delete-application --application-name notes-app

aws iam remove-role-from-instance-profile --instance-profile-name notes-eb-ec2-profile \
  --role-name notes-eb-ec2-role
aws iam delete-instance-profile --instance-profile-name notes-eb-ec2-profile
aws iam detach-role-policy --role-name notes-eb-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/AWSElasticBeanstalkWebTier
aws iam detach-role-policy --role-name notes-eb-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name notes-eb-ec2-role
aws iam detach-role-policy --role-name notes-eb-service-role \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSElasticBeanstalkEnhancedHealth
aws iam detach-role-policy --role-name notes-eb-service-role \
  --policy-arn arn:aws:iam::aws:policy/AWSElasticBeanstalkManagedUpdatesCustomerRolePolicy
aws iam delete-role --role-name notes-eb-service-role
```

The bucket `elasticbeanstalk-<region>-<account>` stays. A bucket policy blocks deleting it; if you will never use Beanstalk in this Region again, remove that policy first and then the bucket.

**Don't terminate the EC2 instance yourself.** Its Auto Scaling group starts a new one. Terminate the **environment**.

## Common mistakes

| Symptom | Reason |
|---|---|
| **502 Bad Gateway** from nginx | The app crashed, or listens on another port than `PORT` |
| "The instance profile ... does not exist" | It was not created, or is only a few seconds old |
| App not found after deployment | Files are inside a folder in the zip |
| Health "Severe" just after creating | Look at `eb logs` or request logs in the console; often `npm install` failed |

---

← [What is Elastic Beanstalk?](01-what-is-elastic-beanstalk.md) | [Section overview](README.md) · [Quick view](notes.md) | [Health, and replacing unhealthy instances](03-health-and-replacing-instances.md) →

---

← [What is Elastic Beanstalk?](01-what-is-elastic-beanstalk.md) | [Section overview](README.md) · [Quick view](notes.md) | [Health, and replacing unhealthy instances](03-health-and-replacing-instances.md) →
