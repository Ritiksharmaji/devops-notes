# Disaster recovery strategies

> Part of **AWS storage and content delivery** (GeeksforGeeks AWS tutorial, section 7). Notes are in my own words.

## What it is

**Disaster recovery (DR)** is the plan for the day when the whole workload is gone: a Region has a big problem, someone deletes the production database, or ransomware encrypts everything.

It is not the same as **high availability** (HA):

| | High availability | Disaster recovery |
|---|---|---|
| Protects from | Small, frequent failures: one server, one AZ | Rare, large ones: a Region, lost or damaged data |
| Tools | Several AZs, load balancer, RDS Multi-AZ | Backups, copies in another Region or account |
| Switch | Automatic, seconds | A decision and a runbook, minutes to hours |

HA does not replace DR. A wrong `DELETE FROM users` is copied to the Multi-AZ standby at once.

## RPO and RTO

Two numbers, set by the **business**, not by engineers:

```text
   last good copy              disaster                    working again
---------|------------------------X------------------------------|-------> time
         |<------- RPO ---------->|<------------ RTO ----------->|
          "how much data may we lose"   "how long may we be down"
```

- **RPO** (Recovery Point Objective): the largest acceptable **data loss**, in time. Backups every 24 hours → RPO of 24 hours.
- **RTO** (Recovery Time Objective): the longest acceptable **downtime**.

Smaller numbers cost more. Ask for each system: "What does one hour of downtime cost us?" A blog and a payment system need different answers.

## The four strategies

| | **Backup and restore** | **Pilot light** | **Warm standby** | **Multi-site active/active** |
|---|---|---|---|---|
| In the second Region | Only backups | Live data copy; servers prepared but **off** | A small but **working** copy | Full copy, serving users |
| When disaster comes | Build everything, restore data | Start and scale the servers, switch traffic | Scale up, switch traffic | Send users to the healthy Region |
| RPO (typical) | Hours | Minutes | Seconds to minutes | Near zero |
| RTO (typical) | Up to a day | Tens of minutes | Minutes | Near zero |
| Cost | $ | $$ | $$$ | $$$$ |
| Fits | Internal tools, test systems | Important apps | Business-critical apps | Payments, global products |

(The times are orders of magnitude. Yours come from testing.)

### Pilot light or warm standby?

The classic question. Can the second Region answer a request **right now**?

- **No**, something must be switched on first → pilot light.
- **Yes**, only with less capacity → warm standby.

A full-size standby that gets no traffic is called **hot standby**.

### 1. Backup and restore

Copy backups to another Region, and keep the infrastructure as code (Terraform, CloudFormation), so that you can rebuild it. Without code, "build everything" takes days, not hours. Don't forget AMIs, container images, secrets and DNS settings.

### 2. Pilot light

Like the small flame in a gas heater. The **data** is always live: an RDS cross-Region replica, S3 replication, DynamoDB global tables. The app servers exist only as templates, or an Auto Scaling group with size 0.

### 3. Warm standby

The same, plus a few servers running behind a load balancer. You can test it every day with real requests.

### 4. Active/active

Users are served from both Regions. The hard part is **writes**: either all go to one Region, or each user belongs to one Region, or the database merges conflicts (DynamoDB global tables: last writer wins). Choose this only if the business really needs it.

Even here you need **backups**. Replication copies mistakes too.

## AWS building blocks

| Need | Service |
|---|---|
| Central backups with copies to other Regions and accounts | **AWS Backup** |
| Copy whole servers all the time, from a data center or AWS | **AWS Elastic Disaster Recovery** (DRS). It keeps cheap staging disks and starts real servers in minutes |
| Database copies | RDS cross-Region replicas or backups, Aurora Global Database, DynamoDB global tables. See [RDS](../rds.md) |
| File copies | S3 Cross-Region Replication, EFS replication, snapshot copies |
| Container images | ECR cross-Region replication |
| Move traffic | Route 53 failover records with health checks, Global Accelerator |
| Run the failover plan as steps | Region switch in Amazon Application Recovery Controller (ARC) |
| Rebuild | Terraform, CloudFormation StackSets, CDK |

Prefer a switch that is only a **data plane** action (a health check that changes DNS answers) over one that must create resources during the disaster. Creating things may be exactly what doesn't work that day.

## Example: daily backups with a copy in another Region

**Billable:** backup storage in both Regions, and data transfer between them. The plan itself is free.

Everything with the tag `backup=daily` is saved each night in Mumbai, copied to Singapore, and kept 35 days.

```bash
export AWS_REGION=ap-south-1
aws backup create-backup-vault --backup-vault-name notes-vault
aws backup create-backup-vault --backup-vault-name notes-vault-dr --region ap-southeast-1

cat > plan.json <<'EOF'
{
  "BackupPlanName": "notes-daily",
  "Rules": [
    {
      "RuleName": "daily-35-days",
      "TargetBackupVaultName": "notes-vault",
      "ScheduleExpression": "cron(0 20 * * ? *)",
      "StartWindowMinutes": 60,
      "CompletionWindowMinutes": 300,
      "Lifecycle": { "DeleteAfterDays": 35 },
      "CopyActions": [
        {
          "DestinationBackupVaultArn": "arn:aws:backup:ap-southeast-1:111122223333:backup-vault:notes-vault-dr",
          "Lifecycle": { "DeleteAfterDays": 35 }
        }
      ]
    }
  ]
}
EOF
PLAN_ID=$(aws backup create-backup-plan --backup-plan file://plan.json --query BackupPlanId --output text)

cat > selection.json <<'EOF'
{
  "SelectionName": "tagged-daily",
  "IamRoleArn": "arn:aws:iam::111122223333:role/service-role/AWSBackupDefaultServiceRole",
  "ListOfTags": [
    { "ConditionType": "STRINGEQUALS", "ConditionKey": "backup", "ConditionValue": "daily" }
  ]
}
EOF
SELECTION_ID=$(aws backup create-backup-selection --backup-plan-id "$PLAN_ID" \
  --backup-selection file://selection.json --query SelectionId --output text)
```

- The cron time is **UTC**: 20:00 UTC is 01:30 in India.
- `AWSBackupDefaultServiceRole` appears when you use AWS Backup in the console the first time. Otherwise create a role with the two AWS managed policies for backup and restore.
- **In the console:** AWS Backup → Backup plans → Create, then assign resources by tag.
- RPO of this plan: about 24 hours. RTO: the time to restore plus the time to rebuild the servers.

For ransomware, also copy to a **separate account** and use **Vault Lock**, so that a stolen admin login can't delete the backups.

## Test it

A plan that was never tested will fail. Twice a year:

1. Restore the latest backup into an empty account or Region.
2. Follow the written runbook; let somebody do it who did not write it.
3. Measure the **real** RTO and RPO and compare them with the goals.
4. Check the data, not only that the server starts.
5. Practise the way **back** (failback).

AWS Backup can also run automatic restore tests.

## Common mistakes

- **"We have Multi-AZ, so we have DR."** See above.
- **Backups in the same account** that the attacker controls.
- **Service quotas in the second Region** are still at the small defaults, so you can't start 100 instances.
- **The runbook lives in the wiki that is down too.**
- **DNS TTL of one day.** Users stay on the dead Region.
- **Certificates, secrets and KMS keys** don't exist in the other Region.

## Clean up

A vault must be empty before it can be deleted, so delete its recovery points first if the plan already ran.

```bash
aws backup delete-backup-selection --backup-plan-id "$PLAN_ID" --selection-id "$SELECTION_ID"
aws backup delete-backup-plan --backup-plan-id "$PLAN_ID"
for region in ap-south-1:notes-vault ap-southeast-1:notes-vault-dr; do
  for rp in $(aws backup list-recovery-points-by-backup-vault --region "${region%%:*}" \
    --backup-vault-name "${region#*:}" --query 'RecoveryPoints[].RecoveryPointArn' --output text); do
    aws backup delete-recovery-point --region "${region%%:*}" \
      --backup-vault-name "${region#*:}" --recovery-point-arn "$rp"
  done
done
aws backup delete-backup-vault --backup-vault-name notes-vault
aws backup delete-backup-vault --backup-vault-name notes-vault-dr --region ap-southeast-1
rm -f plan.json selection.json
```

---

← [S3 Glacier](06-s3-glacier.md) | [Section overview](README.md) · [Quick view](notes.md) | [Amazon CloudFront](08-cloudfront.md) →
