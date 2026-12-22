# DynamoDB backups

> Part of **Databases** (GeeksforGeeks AWS tutorial, section 9). Notes are in my own words.

## Why, if AWS already keeps several copies?

DynamoDB stores every item in several Availability Zones. That protects you from a **broken disk or data centre**. It does not protect you from **yourself**: a bug that overwrites prices, or a script that deletes the wrong table. The mistake is copied to every AZ in the same moment. For that you need a backup.

## The two kinds

| | **PITR** (point-in-time recovery) | **On-demand backup** |
|---|---|---|
| How it is made | Continuous, automatic, after you switch it on | One full backup when you ask |
| Restore to | **Any second** in the last 1 to 35 days (you choose the window) | The moment of the backup |
| Newest point | About 5 minutes ago | – |
| Kept | A rolling window | Until you delete it, even after the table is deleted |
| Good for | Accidents | Before a risky change, long archives, audits |
| Billed by | Table size (a shorter window is **not** cheaper) | Backup size, per month |
| Effect on the table | None: no capacity used, no slowdown | None |

**Use both:** PITR on every production table, and an on-demand backup before a migration.

**PITR is off by default.** `ContinuousBackupsStatus` always says `ENABLED`, which fools people. The field to look at is **`PointInTimeRecoveryStatus`**.

## The rule for every restore

**A restore always creates a new table.** It never overwrites the old one. So a real recovery has two parts:

1. restore into a new table,
2. copy the damaged items back, or point the app at the new table.

The restored table gets the data, the keys, the indexes and the capacity and encryption settings. **You must set these again yourself:**

- PITR and deletion protection
- TTL
- Streams
- Tags
- Auto scaling policies
- IAM policies that name the table, and CloudWatch alarms

A restore can take from minutes to hours, depending on the size and layout of the table. Practise it once and write the time down.

## Hands-on

**Billable:** backups, restores and the tables. Small amounts for a test table, but clean up at the end.

### 1. A table with one item

```bash
export AWS_REGION=ap-south-1

aws dynamodb create-table --table-name notes-backup-demo \
  --attribute-definitions AttributeName=id,AttributeType=S \
  --key-schema AttributeName=id,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --deletion-protection-enabled
aws dynamodb wait table-exists --table-name notes-backup-demo

aws dynamodb put-item --table-name notes-backup-demo \
  --item '{"id":{"S":"n1"},"title":{"S":"important"}}'
```

**Deletion protection** makes `delete-table` fail until you switch it off. It is free. Turn it on for every production table.

### 2. Turn on PITR

```bash
aws dynamodb update-continuous-backups --table-name notes-backup-demo \
  --point-in-time-recovery-specification PointInTimeRecoveryEnabled=true,RecoveryPeriodInDays=35

aws dynamodb describe-continuous-backups --table-name notes-backup-demo \
  --query 'ContinuousBackupsDescription.PointInTimeRecoveryDescription'
```

Output looks like this (example):

```text
{
    "PointInTimeRecoveryStatus": "ENABLED",
    "RecoveryPeriodInDays": 35,
    "EarliestRestorableDateTime": "2026-12-22T10:00:12+05:30",
    "LatestRestorableDateTime": "2026-12-22T10:20:12+05:30"
}
```

If you switch PITR off and on again, the history starts from zero.

**Console:** Tables → your table → Backups tab → Point-in-time recovery → Edit.

### 3. Take an on-demand backup

```bash
BACKUP_ARN=$(aws dynamodb create-backup --table-name notes-backup-demo \
  --backup-name before-migration --query BackupDetails.BackupArn --output text)

aws dynamodb describe-backup --backup-arn "$BACKUP_ARN" \
  --query BackupDescription.BackupDetails.BackupStatus

aws dynamodb list-backups --table-name notes-backup-demo
```

Wait for the status `AVAILABLE` before you restore.

### 4. Restore

From the backup:

```bash
aws dynamodb restore-table-from-backup \
  --target-table-name notes-restored-backup \
  --backup-arn "$BACKUP_ARN"
```

From PITR, to a moment just before the mistake:

```bash
aws dynamodb restore-table-to-point-in-time \
  --source-table-name notes-backup-demo \
  --target-table-name notes-restored-pitr \
  --restore-date-time 2026-12-22T10:15:00+05:30
```

Or to the newest possible point, with `--use-latest-restorable-time` in place of the date.

```bash
aws dynamodb wait table-exists --table-name notes-restored-backup
aws dynamodb wait table-exists --table-name notes-restored-pitr
aws dynamodb scan --table-name notes-restored-pitr --max-items 5
```

- A restore into **another region** is possible too: run the PITR restore in the target region and use `--source-table-arn` for the table.
- Leaving out the secondary indexes can make a restore faster and cheaper. You can add GSIs later.

### 5. If the table itself was deleted

If PITR was on, DynamoDB makes a free **system backup** at the moment of deletion and keeps it for **35 days**. Its name ends in `$DeletedTableBackup`:

```bash
aws dynamodb list-backups --backup-type SYSTEM
```

Restore it like any on-demand backup.

### Clean up

```bash
aws dynamodb delete-backup --backup-arn "$BACKUP_ARN"
aws dynamodb delete-table --table-name notes-restored-backup
aws dynamodb delete-table --table-name notes-restored-pitr

aws dynamodb update-table --table-name notes-backup-demo --no-deletion-protection-enabled
aws dynamodb wait table-exists --table-name notes-backup-demo
aws dynamodb delete-table --table-name notes-backup-demo
```

On-demand backups are **not** deleted with the table. That is good for safety and bad for a forgotten bill.

## AWS Backup

**AWS Backup** is a separate service that manages backups for many services in one place.

| Need | DynamoDB's own backup | AWS Backup |
|---|---|---|
| One backup by hand | Yes | Yes |
| A **schedule** and automatic expiry | No (you would write a script) | **Yes** |
| Copy to another **region or account** | No (but you can restore across regions) | **Yes** |
| Where you delete it | DynamoDB | Only in AWS Backup |

For protection against a stolen admin account, copy backups to a **separate account**.

## Export to S3 is not a backup

`export-table-to-point-in-time` writes the table to an S3 bucket as DynamoDB JSON or Ion. It needs PITR, and it uses no read capacity. It is meant for **analysis**, for example with Athena. You can import such files into a **new** table, but for recovery use a real backup.

## Who may do what

Give the app role **no** backup permissions at all. Two actions deserve special care, because together they can remove your safety net: `dynamodb:DeleteBackup` and `dynamodb:UpdateContinuousBackups`. More in [IAM](../02-iam/README.md).

## Common mistakes

- **Thinking PITR is on by default.**
- **Restoring and forgetting TTL, streams, PITR and alarms** on the new table.
- **Calling a global table a backup.** A bad delete is copied to all regions within about a second.
- **Never testing a restore.**
- **Keeping hundreds of old on-demand backups**: each one is a full copy that you pay for every month. Use AWS Backup with an expiry.

---

← [NoSQL Workbench](04-nosql-workbench.md) | [Section overview](README.md) · [Quick view](notes.md) | [Amazon Aurora](06-amazon-aurora.md) →
