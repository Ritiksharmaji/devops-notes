# EC2 Spot Instances

> Part of **Amazon EC2** (GeeksforGeeks AWS tutorial, section 3). Notes are in my own words.

## What it is

AWS always has some EC2 machines that nobody is using. **Spot Instances** sell that spare capacity for **up to 90% less** than On-Demand. The catch: when AWS needs the machine back, your instance is **interrupted** with a **two-minute notice**.

While it runs, a Spot Instance is exactly the same as an On-Demand one.

**Old advice to ignore:** Spot is no longer an auction. You don't bid. You pay the current Spot price, which moves slowly with supply and demand. You *can* set a maximum price, but then you are interrupted more often, so leave it out.

## Good and bad uses

| Good | Bad |
|---|---|
| CI/CD runners, tests | A single database |
| Queue workers, batch jobs, rendering | Anything that keeps its only copy of data on the instance |
| Stateless web servers behind a load balancer, next to On-Demand ones | One server that must always be up |
| Containers, big data, HPC with checkpoints | Work that can't be split or restarted |

**One test:** if any one instance vanished now, would users notice? If yes, it is not a Spot job.

## What happens in an interruption

```
rebalance recommendation ──► interruption notice ──► 2 minutes ──► terminate (default)
 (maybe; higher risk)          EventBridge event                     or stop / hibernate
                               + instance metadata
```

| Behaviour | Notes |
|---|---|
| **terminate** | Default |
| **stop** | Needs a `persistent` request. Only AWS can start it again, when there is room. You pay for the EBS volumes meanwhile |
| **hibernate** | RAM is saved to disk. Hibernation **starts at once**, so there is no two-minute wait |

**Billing:** if AWS interrupts the instance in its **first hour**, that instance time is free (Linux and Windows; SUSE has its own rules). If *you* stop it, you pay for the seconds used.

The notice is best effort, so also save progress regularly.

### Listen for the notice

AWS suggests checking every 5 seconds. This script goes on the instance, run by systemd or by your worker:

```bash
# file: spot-watch.sh
#!/bin/bash
MD=http://169.254.169.254/latest
while true; do
  TOKEN=$(curl -s -X PUT "$MD/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
  CODE=$(curl -s -o /tmp/spot.json -w '%{http_code}' \
    -H "X-aws-ec2-metadata-token: $TOKEN" "$MD/meta-data/spot/instance-action")
  if [ "$CODE" = "200" ]; then
    echo "Interruption notice: $(cat /tmp/spot.json)"
    systemctl stop my-worker     # stop taking jobs, finish or save the current one
    break
  fi
  sleep 5
done
```

`404` means "no interruption planned". If an Auto Scaling group with a load balancer owns the instance, the group also takes it out of the load balancer for you.

## Launch one Spot Instance

> **Billable.** The clean-up is at the end.

```bash
export AWS_REGION=ap-south-1
INSTANCE_ID=$(aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --instance-type t3.micro \
  --instance-market-options 'MarketType=spot,SpotOptions={SpotInstanceType=one-time,InstanceInterruptionBehavior=terminate}' \
  --metadata-options HttpTokens=required \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=notes-spot}]' \
  --query "Instances[0].InstanceId" --output text)
```

It is the normal command plus `--instance-market-options`. **Console:** Launch instance > Advanced details > Purchasing option > Spot instances.

`request-spot-instances` and Spot Fleet (`request-spot-fleet`) still work, but AWS calls them legacy and advises against them.

## The better way: an Auto Scaling group with many types

One type in one AZ is one **capacity pool**. If that pool is empty, you get nothing. The key to Spot is **flexibility**: AWS suggests at least 10 instance types and every AZ.

First a launch template, which holds everything except the final choice of type:

```bash
AMI_ID=$(aws ssm get-parameter --query Parameter.Value --output text \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64)

cat > lt.json <<JSON
{
  "ImageId": "$AMI_ID",
  "MetadataOptions": { "HttpTokens": "required" },
  "TagSpecifications": [
    { "ResourceType": "instance", "Tags": [{ "Key": "Name", "Value": "notes-worker" }] }
  ]
}
JSON
aws ec2 create-launch-template --launch-template-name notes-worker-lt \
  --launch-template-data file://lt.json
```

We look the AMI id up first, because Auto Scaling does **not** accept `resolve:ssm:` in the template together with `InstanceRequirements` (used below).

Then the mix: one On-Demand instance that always stays, and everything above it on Spot.

```bash
cat > mixed.json <<'JSON'
{
  "LaunchTemplate": {
    "LaunchTemplateSpecification": {
      "LaunchTemplateName": "notes-worker-lt",
      "Version": "$Latest"
    },
    "Overrides": [
      {
        "InstanceRequirements": {
          "VCpuCount": { "Min": 2, "Max": 4 },
          "MemoryMiB": { "Min": 4096, "Max": 16384 }
        }
      }
    ]
  },
  "InstancesDistribution": {
    "OnDemandBaseCapacity": 1,
    "OnDemandPercentageAboveBaseCapacity": 0,
    "SpotAllocationStrategy": "price-capacity-optimized"
  }
}
JSON

SUBNETS=$(aws ec2 describe-subnets --filters Name=default-for-az,Values=true \
  --query "join(',', Subnets[].SubnetId)" --output text)

aws autoscaling create-auto-scaling-group \
  --auto-scaling-group-name notes-worker-asg \
  --mixed-instances-policy file://mixed.json \
  --min-size 1 --max-size 4 --desired-capacity 2 \
  --vpc-zone-identifier "$SUBNETS" \
  --capacity-rebalance
```

| Setting | Meaning |
|---|---|
| `InstanceRequirements` | You describe the need (2–4 vCPUs, 4–16 GiB) and AWS finds all matching types |
| `OnDemandBaseCapacity` | This many are never Spot |
| `price-capacity-optimized` | Choose pools that have plenty of room **and** a low price. The recommended strategy |
| `--capacity-rebalance` | Start a replacement when a rebalance recommendation arrives |

**Don't plan "if Spot fails, move everything to On-Demand".** AWS advises against it: when a Spot pool is empty, On-Demand of the same type may be hard to get too.

## Check prices and chances

```bash
aws ec2 describe-spot-price-history --instance-types t3.large m7i.large \
  --product-descriptions "Linux/UNIX" --max-items 10 \
  --query "SpotPriceHistory[].[AvailabilityZone,InstanceType,SpotPrice,Timestamp]" --output table

# score 1-10: how likely is a request of this size to succeed?
aws ec2 get-spot-placement-scores --target-capacity 10 \
  --instance-types m7i.large m6i.large m5.large --region-names ap-south-1
```

The [Spot Instance Advisor](https://aws.amazon.com/ec2/spot/instance-advisor/) page shows how often each type is interrupted.

## Clean up

```bash
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
aws autoscaling delete-auto-scaling-group \
  --auto-scaling-group-name notes-worker-asg --force-delete
aws ec2 delete-launch-template --launch-template-name notes-worker-lt
```

`--force-delete` also terminates the group's instances. Terminating them by hand first does not help: the group would start new ones.

## Common mistakes

- **One instance type, one AZ.** The most common reason for "Spot is unreliable".
- **Setting a low maximum price.** More interruptions, and you already pay the market price.
- **Jobs that can't restart.** Make them safe to run twice (**idempotent**) and save checkpoints to S3.
- **Forgetting that Savings Plans don't apply to Spot.** The Spot price is already the discount.

---

← [EC2 pricing](04-pricing.md) | [Section overview](README.md) · [Quick view](notes.md) | [Connecting to Linux and Windows instances](06-connect-to-instances.md) →

---

← [EC2 pricing](04-pricing.md) | [Section overview](README.md) · [Quick view](notes.md) | [Connecting to Linux and Windows instances](06-connect-to-instances.md) →

---

← [EC2 pricing](04-pricing.md) | [Section overview](README.md) · [Quick view](notes.md) | [Connecting to Linux and Windows instances](06-connect-to-instances.md) →
