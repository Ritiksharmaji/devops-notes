# RDS backups

> Part of **Databases** (GeeksforGeeks AWS tutorial, section 9). Notes are in my own words.

**This is the short version.** The reasons, RPO and RTO are in [Amazon RDS, section 7](../rds.md#7-backups-and-restore).

## Two kinds

| | **Automated backups** | **Manual snapshot** |
|---|---|---|
| Who starts it | RDS, every day in the backup window, plus transaction logs | You |
| Restore to | Any second in the window (**PITR**) | The moment of the snapshot |
| Kept | 0–35 days; **0 = switched off** | Until you delete it |
| After you delete the database | Removed, unless you choose to keep them | Stay |
| Typical use | Everyday safety | Before an upgrade or a migration |

**Default retention:** 7 days when you use the console, only **1 day** with the CLI. Set it yourself.

**A restore always makes a new instance with a new endpoint.** The old one stays as it is.

## Commands

**Billable:** snapshots, and each restored instance. The commands assume an instance called `notes-quick` from the [previous page](07-rds-overview-and-creating-an-instance.md).

### Set the retention

```bash
export AWS_REGION=ap-south-1

aws rds modify-db-instance --db-instance-identifier notes-quick \
  --backup-retention-period 14 \
  --preferred-backup-window 20:00-20:30 \
  --apply-immediately

# which moments can I restore to?
aws rds describe-db-instance-automated-backups --db-instance-identifier notes-quick \
  --query 'DBInstanceAutomatedBackups[0].RestoreWindow'
```

- The window is in **UTC**. 20:00 UTC is 01:30 in India, a quiet time.
- Changing the retention **from 0 to another number, or back to 0, causes an outage**. Changing 7 to 14 does not.

**Console:** RDS → Databases → your database → Modify → Backup retention period.

### Take a snapshot

```bash
aws rds create-db-snapshot --db-instance-identifier notes-quick \
  --db-snapshot-identifier notes-quick-before-v2
aws rds wait db-snapshot-available --db-snapshot-identifier notes-quick-before-v2
```

On a **Single-AZ** instance, a snapshot can pause disk I/O for a few seconds up to a few minutes. With **Multi-AZ** on PostgreSQL, MySQL, MariaDB and Oracle, the copy is taken from the standby, so the main database doesn't pause.

### Restore

```bash
DB_SG=$(aws rds describe-db-instances --db-instance-identifier notes-quick \
  --query 'DBInstances[0].VpcSecurityGroups[0].VpcSecurityGroupId' --output text)

# from a snapshot
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier notes-from-snapshot \
  --db-snapshot-identifier notes-quick-before-v2 \
  --db-instance-class db.t4g.micro \
  --db-subnet-group-name notes-quick-subnets \
  --vpc-security-group-ids $DB_SG --no-publicly-accessible

# to a point in time
aws rds restore-db-instance-to-point-in-time \
  --source-db-instance-identifier notes-quick \
  --target-db-instance-identifier notes-from-pitr \
  --use-latest-restorable-time \
  --db-subnet-group-name notes-quick-subnets \
  --vpc-security-group-ids $DB_SG --no-publicly-accessible

aws rds wait db-instance-available --db-instance-identifier notes-from-pitr
```

Name the security group and the subnet group **in the restore command**. If you leave them out, you may get default ones, and the app can't connect.

After the restore, either copy the lost rows back into the old database, or point the app at the new endpoint.

### Copy to another region

Two ways to survive the loss of a region:

```bash
SNAP_ARN=$(aws rds describe-db-snapshots --db-snapshot-identifier notes-quick-before-v2 \
  --query 'DBSnapshots[0].DBSnapshotArn' --output text)

# one snapshot; run in the target region. Encrypted snapshots need a KMS key there
aws rds copy-db-snapshot --region ap-southeast-1 --source-region ap-south-1 \
  --source-db-snapshot-identifier "$SNAP_ARN" \
  --target-db-snapshot-identifier notes-quick-copy \
  --kms-key-id alias/aws/rds
```

The second way is **cross-region automated backups** (`start-db-instance-automated-backups-replication`), which also copies the transaction logs, so you get PITR in the second region.

## Clean up

```bash
aws rds delete-db-instance --db-instance-identifier notes-from-snapshot --skip-final-snapshot --delete-automated-backups
aws rds delete-db-instance --db-instance-identifier notes-from-pitr --skip-final-snapshot --delete-automated-backups
aws rds delete-db-snapshot --db-snapshot-identifier notes-quick-before-v2
aws rds delete-db-snapshot --region ap-southeast-1 --db-snapshot-identifier notes-quick-copy
```

Then remove `notes-quick` itself with the clean-up block of the [previous page](07-rds-overview-and-creating-an-instance.md#clean-up).

## Common mistakes

- **Thinking Multi-AZ is a backup.** A wrong `DELETE` reaches the standby at once.
- **Retention 0 "to save money"** on a database that matters.
- **Deleting a database with no final snapshot.**
- **Sharing a snapshot publicly.** It contains all your data. Share with one account id, and keep it encrypted.
- **Never testing a restore**, and finding out during the incident that it takes three hours.

---

← [RDS overview and creating an instance](07-rds-overview-and-creating-an-instance.md) | [Section overview](README.md) · [Quick view](notes.md) | [RDS vs Aurora](09-rds-vs-aurora.md) →
