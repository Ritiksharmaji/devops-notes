# Creating an Auto Scaling group

> Part of **VPC and networking** (GeeksforGeeks AWS tutorial, section 10). Notes are in my own words.

> **Billable lab.** It starts two to three small EC2 instances with disks, and detailed monitoring. It uses `notes-vpc` from [topic 2](02-create-a-custom-vpc.md); no NAT gateway is needed. Do the clean up.

The ideas behind this are in [how Auto Scaling works](07-ec2-auto-scaling.md).

## Step 1: security group and AMI

```bash
export AWS_REGION=ap-south-1
VPC_ID=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=notes-vpc \
  --query 'Vpcs[0].VpcId' --output text)
subnet() {
  aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" "Name=tag:Name,Values=$1" \
    --query 'Subnets[0].SubnetId' --output text
}
PRIV_A=$(subnet notes-private-a)
PRIV_B=$(subnet notes-private-b)

ASG_SG=$(aws ec2 create-security-group --vpc-id "$VPC_ID" --group-name notes-asg-sg \
  --description "Auto Scaling web servers" --query GroupId --output text)

AMI_ID=$(aws ssm get-parameter \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-arm64 \
  --query Parameter.Value --output text)
```

There are no inbound rules yet, because nothing needs to reach the servers. With a load balancer you allow port 8080 from **its** security group ([topic 14](14-create-an-alb.md)).

## Step 2: a start script

User data runs once, as root, at the first boot. This one uses Python, which is already in Amazon Linux 2023, so it downloads nothing:

```bash
cat > user-data.sh <<'EOT'
#!/bin/bash
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token \
  -H 'X-aws-ec2-metadata-token-ttl-seconds: 60')
ID=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id)
mkdir -p /srv/web
echo "Hello from $ID" > /srv/web/index.html
echo ok > /srv/web/health
cat > /etc/systemd/system/web.service <<'UNIT'
[Unit]
After=network-online.target
[Service]
User=nobody
ExecStart=/usr/bin/python3 -m http.server 8080 --directory /srv/web
Restart=always
[Install]
WantedBy=multi-user.target
UNIT
systemctl daemon-reload
systemctl enable --now web
EOT
USER_DATA=$(base64 < user-data.sh | tr -d '\n')
```

The first two lines show **IMDSv2**: you get a token first, then ask for the instance id with it.

## Step 3: launch template

```bash
cat > template.json <<EOT
{
  "ImageId": "$AMI_ID",
  "InstanceType": "t4g.micro",
  "SecurityGroupIds": ["$ASG_SG"],
  "UserData": "$USER_DATA",
  "MetadataOptions": { "HttpTokens": "required", "HttpEndpoint": "enabled" },
  "Monitoring": { "Enabled": true },
  "BlockDeviceMappings": [
    { "DeviceName": "/dev/xvda", "Ebs": { "VolumeType": "gp3", "Encrypted": true } }
  ]
}
EOT
aws ec2 create-launch-template --launch-template-name notes-web \
  --version-description "v1" --launch-template-data file://template.json
```

I store the real AMI id, not `resolve:ssm:…`. Then version 1 always means the same image, and rollback is possible.

## Step 4: the group

```bash
aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name notes-web \
  --launch-template 'LaunchTemplateName=notes-web,Version=1' \
  --min-size 2 --max-size 4 --desired-capacity 2 \
  --vpc-zone-identifier "$PRIV_A,$PRIV_B" \
  --health-check-type EC2 --health-check-grace-period 60 \
  --default-instance-warmup 60 \
  --tags 'Key=Name,Value=notes-web,PropagateAtLaunch=true'

aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names notes-web \
  --query 'AutoScalingGroups[0].Instances[].[InstanceId,AvailabilityZone,LifecycleState,HealthStatus]' \
  --output table
```

Output looks like this (example):

```text
|  i-0a11…  |  ap-south-1a |  InService |  Healthy |
|  i-0b22…  |  ap-south-1b |  InService |  Healthy |
```

One server per AZ, without asking for it.

## Step 5: scale with the load

```bash
cat > cpu50.json <<'EOT'
{
  "PredefinedMetricSpecification": { "PredefinedMetricType": "ASGAverageCPUUtilization" },
  "TargetValue": 50.0
}
EOT
aws autoscaling put-scaling-policy --auto-scaling-group-name notes-web \
  --policy-name cpu-50 --policy-type TargetTrackingScaling \
  --target-tracking-configuration file://cpu50.json
```

AWS creates the CloudWatch alarms for it. Don't edit or delete them by hand.

Scaling by time also works. Here the minimum goes up on weekday mornings and down in the evening, in Indian time:

```bash
aws autoscaling put-scheduled-update-group-action --auto-scaling-group-name notes-web \
  --scheduled-action-name morning --recurrence "30 8 * * 1-5" \
  --time-zone Asia/Kolkata --min-size 3 --max-size 4
aws autoscaling put-scheduled-update-group-action --auto-scaling-group-name notes-web \
  --scheduled-action-name evening --recurrence "0 20 * * 1-5" \
  --time-zone Asia/Kolkata --min-size 2 --max-size 4
```

## Step 6: see the self-healing

Kill one server and keep the desired number. The group starts a new one:

```bash
VICTIM=$(aws autoscaling describe-auto-scaling-groups --auto-scaling-group-names notes-web \
  --query 'AutoScalingGroups[0].Instances[0].InstanceId' --output text)
aws autoscaling terminate-instance-in-auto-scaling-group \
  --instance-id "$VICTIM" --no-should-decrement-desired-capacity

aws autoscaling describe-scaling-activities --auto-scaling-group-name notes-web \
  --max-items 5 --query 'Activities[].[StartTime,StatusCode,Description]' --output table
```

**`describe-scaling-activities` is the first place to look** when servers don't start. It gives the real reason, such as a wrong security group, a quota or no capacity.

## Step 7: release version 2

Change something in the template, save it as version 2, and roll it out:

```bash
aws ec2 create-launch-template-version --launch-template-name notes-web \
  --source-version 1 --version-description "v2 small" \
  --launch-template-data '{"InstanceType":"t4g.small"}'

cat > desired.json <<'EOT'
{ "LaunchTemplate": { "LaunchTemplateName": "notes-web", "Version": "2" } }
EOT
cat > prefs.json <<'EOT'
{
  "MinHealthyPercentage": 100,
  "MaxHealthyPercentage": 150,
  "SkipMatching": true,
  "AutoRollback": true
}
EOT
aws autoscaling start-instance-refresh --auto-scaling-group-name notes-web \
  --desired-configuration file://desired.json --preferences file://prefs.json

aws autoscaling describe-instance-refreshes --auto-scaling-group-name notes-web \
  --query 'InstanceRefreshes[0].[Status,PercentageComplete,StatusReason]' --output text
```

- Min 100 % means: start new servers first, then remove old ones. You always have two in service.
- After success the group itself is on version 2.
- Changed your mind while it runs? `aws autoscaling rollback-instance-refresh --auto-scaling-group-name notes-web`.

With skip matching, a changed **script that user data downloads** isn't noticed, because the template is the same. Turn it off for such releases.

## In the console

EC2 → Launch Templates → Create. Then EC2 → Auto Scaling Groups → Create: choose the template, the VPC and two private subnets, the load balancer (optional), the sizes and the target tracking policy.

## Common mistakes

- **Servers start and die in a loop.** The health check fails, or the grace period is too short for the boot.
- **You terminate an instance and it comes back.** That's the group's job. Change the desired number or delete the group.
- **`Max` equal to `Desired`.** The policy wants to scale but can't.
- **User data that isn't base64** in a launch template. `run-instances` encodes it for you, launch templates don't.
- **Editing the template and waiting.** Running servers change only with an instance refresh.

## Clean up

Delete the **group first**, or it will replace the servers you terminate:

```bash
aws autoscaling delete-auto-scaling-group --auto-scaling-group-name notes-web --force-delete
aws ec2 wait instance-terminated \
  --filters Name=tag:aws:autoscaling:groupName,Values=notes-web
aws ec2 delete-launch-template --launch-template-name notes-web
aws ec2 delete-security-group --group-id "$ASG_SG"
rm -f user-data.sh template.json cpu50.json desired.json prefs.json
```

`--force-delete` terminates the instances too. The policy and the scheduled actions disappear with the group.

---

← [Scaling EC2: how Auto Scaling works](07-ec2-auto-scaling.md) | [Section overview](README.md) · [Quick view](notes.md) | [Amazon Lightsail](09-lightsail.md) →
