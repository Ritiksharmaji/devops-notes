# Cost-saving checklist (my addition)

> Part of **AWS billing and management** (GeeksforGeeks AWS tutorial, section 11). Notes are in my own words.

## The order that works

```text
1. SEE      tags, budgets, Cost Explorer
2. DELETE   what nobody uses                     ← largest quick win, no risk
3. SCHEDULE what is not needed at night
4. RESIZE   what is too big
5. CHANGE   to a cheaper type or design
6. COMMIT   Savings Plans for what remains       ← last, not first
```

Commit **last**. If you buy a Savings Plan for oversized servers, you have a discount on waste.

## 1. Find what nobody uses

These commands only read. They work on **one Region**, so repeat them for each Region you have used.

```bash
export AWS_REGION=ap-south-1

# disks attached to nothing
aws ec2 describe-volumes --filters Name=status,Values=available \
  --query 'Volumes[].{id:VolumeId,gb:Size,type:VolumeType,made:CreateTime}' --output table

# Elastic IPs attached to nothing
aws ec2 describe-addresses \
  --query 'Addresses[?AssociationId==null].{ip:PublicIp,id:AllocationId}' --output table

# stopped instances: no compute cost, but their disks still cost
aws ec2 describe-instances --filters Name=instance-state-name,Values=stopped \
  --query 'Reservations[].Instances[].{id:InstanceId,type:InstanceType,why:StateTransitionReason}' --output table

# own snapshots, oldest first
aws ec2 describe-snapshots --owner-ids self \
  --query 'sort_by(Snapshots,&StartTime)[:20].{id:SnapshotId,gb:VolumeSize,date:StartTime}' --output table

# always-on network parts
aws ec2 describe-nat-gateways --filter Name=state,Values=available \
  --query 'NatGateways[].{id:NatGatewayId,vpc:VpcId}' --output table
aws elbv2 describe-load-balancers \
  --query 'LoadBalancers[].{name:LoadBalancerName,type:Type}' --output table

# databases and their size
aws rds describe-db-instances \
  --query 'DBInstances[].{id:DBInstanceIdentifier,class:DBInstanceClass,multiAZ:MultiAZ,state:DBInstanceStatus}' --output table

# log groups that are kept for ever
aws logs describe-log-groups \
  --query 'logGroups[?retentionInDays==null].{name:logGroupName,bytes:storedBytes}' --output table
```

Before you delete a disk, take a snapshot if you are not sure. Snapshots are cheaper than volumes, but not free.

A **stopped RDS instance starts again by itself after 7 days**, and its storage costs money all the time. For longer breaks take a final snapshot and delete it.

## 2. Compute

| Action | Note |
|---|---|
| **Switch dev off** at night and at weekends | 50 hours a week instead of 168 is about 70% less instance time. EventBridge Scheduler or Instance Scheduler can do it |
| **Right-size** | Compute Optimizer looks at real CPU and memory use. For memory on EC2 it needs the CloudWatch agent |
| **Graviton (ARM)**: `t4g`, `m8g`, … | Often better price for the same work. Test your images on `arm64` |
| **Newest generation** | Usually faster for a similar price |
| **Spot** | Large discount, but AWS can take it back with a 2-minute warning. For batch jobs, CI, stateless workers |
| **Auto Scaling** | Follow the traffic, don't plan for the busiest hour |
| **Lambda or Fargate** for small, uneven load | No idle server. For steady high load a server may be cheaper: calculate |

### Commitments

| | **Compute Savings Plan** | **EC2 Instance Savings Plan** | **Reserved Instances** |
|---|---|---|---|
| You promise | USD per hour, 1 or 3 years | The same, for one instance family in one Region | One instance type |
| Flexible | Any family, size, Region; also Fargate and Lambda | Size and OS within that family | Little |
| Discount | Good | Higher | Similar to EC2 plan |
| Use for | **Default** | A very stable fleet | Services with their own reservations, such as RDS |

AWS states savings of **up to 72%** for Savings Plans. You can't cancel one, so cover only the load that is there day and night, and watch **utilization** with a budget.

## 3. Storage

- **S3 lifecycle rules**: move old objects to a colder class, delete old versions, and **abort incomplete multipart uploads**. Those hidden parts cost money and do not show up in a normal listing.
- **S3 Intelligent-Tiering** when you don't know the access pattern.
- Cold classes have a **minimum time** (30, 90 or 180 days) and a price for reading. Don't move small or short-lived files there.
- **`gp2` → `gp3`**: usually cheaper, and you can change it while the volume is in use.
- **Snapshots**: a lifecycle policy (Data Lifecycle Manager or AWS Backup) with an end date.

```bash
VOLUME_ID=vol-0123456789abcdef0
aws ec2 modify-volume --volume-id "$VOLUME_ID" --volume-type gp3
```

For large `gp2` volumes, check first that the `gp3` settings give the same IOPS and throughput.

## 4. Network

The quiet part of the bill.

| Cost | How to lower it |
|---|---|
| **NAT gateway**: per hour **and** per GB | **Gateway endpoints** for S3 and DynamoDB have no charge and keep that traffic off the NAT. One shared NAT in dev |
| **Public IPv4 addresses**: per hour, used or idle | Put servers behind one load balancer; release unused addresses; IPv6 |
| **Between AZs**: per GB, often in both directions | Keep chatty services in one AZ where that is acceptable. Don't give up Multi-AZ for the database |
| **Out to the internet** | CloudFront in front, compression, smaller images |
| **Between Regions** | Only copy what you need |

```bash
VPC_ID=vpc-0123456789abcdef0
ROUTE_TABLE_ID=rtb-0123456789abcdef0
aws ec2 create-vpc-endpoint --vpc-id "$VPC_ID" --route-table-ids "$ROUTE_TABLE_ID" \
  --service-name com.amazonaws.ap-south-1.s3 --vpc-endpoint-type Gateway
```

**Interface** endpoints (PrivateLink) are different: they cost money per hour and per GB.

## 5. Databases and logs

- Smaller instance class first; storage autoscaling instead of a huge disk on day one.
- No Multi-AZ and short backups in dev; Multi-AZ in production.
- **Aurora Serverless v2** can scale down when idle; good for dev and uneven load.
- **DynamoDB on-demand** for unknown traffic, **provisioned** with auto scaling for steady traffic.
- **CloudWatch Logs**: you pay for writing (ingestion) more than for keeping. Don't log at debug level in production, and set a retention:

```bash
aws logs put-retention-policy --log-group-name /aws/lambda/notes-api --retention-in-days 30
```

- **Custom metrics** with a user id as a dimension can create thousands of metrics. Each one is billed.

## 6. Habits

- [ ] MFA on root and no leaked keys. The worst bills come from **stolen credentials**, not from bad design.
- [ ] Zero-spend budget, monthly budget, anomaly detection.
- [ ] Tags `Project`, `Environment`, `Owner` on everything, activated for billing.
- [ ] Separate accounts for dev and prod.
- [ ] Unused Regions blocked by SCP.
- [ ] Infrastructure as code, so a test environment is one command to delete.
- [ ] Price in the **Pricing Calculator** before you build.
- [ ] Ten minutes in Cost Explorer each week.
- [ ] Cost Optimization Hub each month.

**FinOps** is the name for this work as a team habit: engineers see the cost of what they build, and decide with it.

## What not to save on

Backups, MFA, CloudTrail, encryption, a second AZ in production. They cost little compared with one bad day.

## Got a surprise bill?

1. Stop the cause: find it in Cost Explorer (day → service → usage type → Region).
2. If you did not create it, treat the account as **broken into**: disable keys, change passwords, check all Regions and IAM for new users.
3. Open a **billing case** with AWS Support. It is free on every plan. Explain what happened and what you fixed. AWS may give a credit, but doesn't have to.

---

← [Cost and usage reports](03-cost-and-usage-reports.md) | [Section overview](README.md) · [Quick view](notes.md)
