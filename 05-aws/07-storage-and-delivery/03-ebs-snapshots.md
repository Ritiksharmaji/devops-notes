# EBS snapshots

> Part of **AWS storage and content delivery** (GeeksforGeeks AWS tutorial, section 7). Notes are in my own words.

## What it is

A **snapshot** is a backup of an EBS volume at one moment. AWS stores it in S3, in buckets you can't see, across all AZs of the **Region**. From it you can make a new volume in any AZ.

Use snapshots to back up, to move a disk to another AZ or Region, to encrypt an old volume, and as the base of an AMI.

## Incremental, but complete

Only **changed blocks** are saved after the first snapshot. Still, each snapshot can restore the full disk.

```text
Volume:      A B C D       A B X D       A B X Y
Snapshot 1:  A B C D   (4 blocks stored)
Snapshot 2:  . . X .   (1 new block, points to 1 for the rest)
Snapshot 3:  . . . Y   (1 new block)

Delete snapshot 1 -> blocks A, B, D stay, because others need them. Only C goes.
```

So you can delete any snapshot safely, but deleting one may not lower the bill much.

## Create one

**Billable:** snapshots are charged per GB stored.

```bash
export AWS_REGION=ap-south-1
VOLUME_ID=vol-0123456789abcdef0      # your volume

SNAPSHOT_ID=$(aws ec2 create-snapshot --volume-id "$VOLUME_ID" \
  --description "notes-data before upgrade" \
  --tag-specifications 'ResourceType=snapshot,Tags=[{Key=Name,Value=notes-data}]' \
  --query SnapshotId --output text)
aws ec2 wait snapshot-completed --snapshot-ids "$SNAPSHOT_ID"
```

**In the console:** EC2 → Volumes → Actions → Create snapshot.

- The moment is fixed when the snapshot becomes `pending`. You can keep writing; the upload runs in the background.
- A snapshot contains only what reached the disk. Data in the application's memory or the OS cache is missing. This is **crash-consistent**, as after a power cut.
- For a clean copy: stop writes and flush the database, or unmount, start the snapshot, then continue. For an instance with several disks use `create-snapshots`, which takes them all at the same moment.

## Restore

You never restore "into" a volume. You make a **new** one:

```bash
NEW_VOLUME=$(aws ec2 create-volume --snapshot-id "$SNAPSHOT_ID" \
  --availability-zone ap-south-1b --volume-type gp3 \
  --query VolumeId --output text)
aws ec2 wait volume-available --volume-ids "$NEW_VOLUME"
```

Then [attach and mount it](02-attach-ebs-volume.md), **without** formatting. It may be larger than the original, not smaller.

**The first read is slow.** Blocks come from S3 when first touched. If that matters:

| Way | Idea |
|---|---|
| `--volume-initialization-rate 200` | AWS loads the blocks at a fixed rate (100–300 MiB/s), paid once |
| **Fast snapshot restore** | Volumes are full speed at once. Billed per minute, per snapshot and AZ; turn it off after use |
| `fio` or `dd` over the whole disk | Free, but slow, and you wait |

## Copy: other Region, or encrypt

Run the copy in the **destination** Region:

```bash
COPY_ID=$(aws ec2 copy-snapshot --region ap-southeast-1 \
  --source-region ap-south-1 --source-snapshot-id "$SNAPSHOT_ID" \
  --encrypted --description "DR copy" --query SnapshotId --output text)
```

- `--encrypted` turns an unencrypted snapshot into an encrypted one.
- The first copy to a Region is a full copy. You also pay for the transfer between Regions.

## Automate it

Manual backups get forgotten. Two tools:

| | **Data Lifecycle Manager** (DLM) | **AWS Backup** |
|---|---|---|
| Covers | EBS snapshots and AMIs | EBS, EC2, RDS, EFS, DynamoDB, S3 and more |
| Price | The tool is free; you pay for the snapshots | You pay for backup storage, copies, restores |
| Choose for | Only EC2 disks | One policy for everything; see [Disaster recovery](07-disaster-recovery.md) |

A DLM **default policy** backs up **every volume in the Region** that has no recent snapshot. That is good for safety, but it is billed for all of them:

```bash
aws dlm create-default-role --resource-type snapshot
POLICY_ID=$(aws dlm create-lifecycle-policy \
  --default-policy VOLUME --state ENABLED \
  --description "notes daily snapshots" \
  --execution-role-arn arn:aws:iam::111122223333:role/AWSDataLifecycleManagerDefaultRole \
  --create-interval 1 --retain-interval 7 \
  --query PolicyId --output text)
```

One per day, kept 7 days. DLM only cleans up snapshots it made itself. (If the console created the role, its path is `role/service-role/AWSDataLifecycleManagerDefaultRole`.)

## Cheaper, safer

- **Snapshots Archive**: up to 75 % cheaper, for copies you keep **90 days or longer**. An archived snapshot becomes a *full* copy, so archiving one of many small increments can cost more. Restore it to the standard tier before use; that can take up to 72 hours.
- **Recycle Bin**: keeps deleted snapshots for some days, so a mistake can be undone.
- **Snapshot lock**: nobody can delete the snapshot until a date, not even an admin (compliance mode).
- **Block public access**: a public snapshot shows your whole disk to the world. Forbid it per Region:

```bash
aws ec2 enable-snapshot-block-public-access --state block-all-sharing
aws ec2 modify-snapshot-tier --snapshot-id "$SNAPSHOT_ID" --storage-tier archive --dry-run
```

`--dry-run` only checks permission. Leave it out to really archive.

## Snapshot or AMI?

| | Snapshot | AMI |
|---|---|---|
| Contains | One volume | Snapshots of all volumes, plus launch settings |
| Makes | A volume | A whole instance |

You can't delete a snapshot that an AMI uses. Deregister the AMI first.

## Common mistakes

- **Never testing a restore.** A backup you have not restored is only a hope.
- **All backups in one account and Region.** Copy the important ones elsewhere.
- **Snapshots of a busy database** without a flush, or instead of the database's own backup.
- **Old snapshots forever.** Set a retention time.

## Clean up

```bash
aws dlm delete-lifecycle-policy --policy-id "$POLICY_ID"
aws ec2 delete-volume --volume-id "$NEW_VOLUME"
aws ec2 delete-snapshot --region ap-southeast-1 --snapshot-id "$COPY_ID"
aws ec2 delete-snapshot --snapshot-id "$SNAPSHOT_ID"
```

If the policy already ran, delete its snapshots too: `aws ec2 describe-snapshots --owner-ids self` lists them.

---

← [Attach an EBS volume](02-attach-ebs-volume.md) | [Section overview](README.md) · [Quick view](notes.md) | [Amazon EFS](04-efs.md) →
