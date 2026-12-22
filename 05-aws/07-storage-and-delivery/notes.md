# AWS storage and content delivery — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [EBS](01-ebs.md) | A network disk for one instance, in one AZ; gp3 is the default choice |
| 2 | [Attach a volume](02-attach-ebs-volume.md) | Create, attach, format only if empty, mount, `fstab` with UUID and `nofail` |
| 3 | [Snapshots](03-ebs-snapshots.md) | Incremental backups, Region-wide; restore makes a new volume |
| 4 | [EFS](04-efs.md) | A shared NFS folder for many Linux clients; grows alone |
| 5 | [Choosing storage](05-choosing-storage.md) | Block, file or object? One table |
| 6 | [S3 Glacier](06-s3-glacier.md) | Cheap archive classes inside S3; the old vault service is closed |
| 7 | [Disaster recovery](07-disaster-recovery.md) | RPO, RTO and four strategies |
| 8 | [CloudFront](08-cloudfront.md) | The CDN: copies near the users, HTTPS, protection |
| 9 | [CloudFront + private S3](09-cloudfront-for-private-s3.md) | OAC and a bucket policy for one distribution |
| 10 | [Snow family](10-snow-family.md) | Closed; use DataSync and others |
| 11 | [Storage Gateway](11-storage-gateway.md) | File share, disk or tape on your side, AWS behind it |

## Cheat sheet

```bash
# no-run  (templates)
# EBS
aws ec2 create-volume --availability-zone ap-south-1a --size 20 --volume-type gp3 --encrypted
aws ec2 attach-volume --volume-id VOL --instance-id INST --device /dev/sdf
aws ec2 modify-volume --volume-id VOL --size 50
aws ec2 describe-volumes --filters Name=status,Values=available      # unused but billed
aws ec2 enable-ebs-encryption-by-default

# on the instance
lsblk -f ; sudo file -s /dev/nvme1n1                  # "data" = empty
sudo mkfs -t xfs /dev/nvme1n1                         # erases the disk
sudo growpart /dev/nvme0n1 1 ; sudo xfs_growfs -d /   # after growing the root volume

# snapshots
aws ec2 create-snapshot --volume-id VOL --description "before upgrade"
aws ec2 copy-snapshot --region ap-southeast-1 --source-region ap-south-1 --source-snapshot-id SNAP --encrypted

# EFS
sudo mount -t efs -o tls FS_ID:/ /shared

# Glacier restore
aws s3api restore-object --bucket B --key K --restore-request '{"Days":3,"GlacierJobParameters":{"Tier":"Bulk"}}'

# CloudFront
aws cloudfront create-invalidation --distribution-id ID --paths "/index.html"
```

## Which storage when

| Need | Service |
|---|---|
| Boot disk, database on EC2 | EBS gp3 (io2 for the hardest) |
| Uploads, backups, static files | S3 |
| Shared folder, Linux | EFS |
| Shared folder, Windows | FSx for Windows File Server |
| Fast scratch data that may be lost | Instance store |
| AI training, HPC | FSx for Lustre |
| Archive for years | Glacier Deep Archive |
| Files for servers outside AWS | S3 File Gateway |

## EBS types

| Type | Max IOPS / throughput | Size | Note |
|---|---|---|---|
| gp3 | 80,000 / 2,000 MiB/s | 64 TiB | 3,000 IOPS and 125 MiB/s included |
| gp3a | 80,000 / 2,000 MiB/s | 64 TiB | Pay for used data; no included IOPS |
| io2, io2a | 256,000 / 4,000 MiB/s | 64 TiB | 99.999 % durability |
| st1 / sc1 | 500 / 250 MiB/s | 16 TiB | HDD, can't boot |

## DR strategies

| Strategy | Second Region has | RPO / RTO | Cost |
|---|---|---|---|
| Backup and restore | Backups | Hours / up to a day | $ |
| Pilot light | Live data, servers off | Minutes / tens of minutes | $$ |
| Warm standby | Small working copy | Seconds–minutes / minutes | $$$ |
| Active/active | Everything, in use | Near zero | $$$$ |

## Outdated in many tutorials

| Old | Now |
|---|---|
| Glacier vaults | Closed to new customers → S3 Glacier classes |
| Snowcone, Snowball, Snowmobile | Gone or ending 31 December 2026 → DataSync, Data Transfer Terminal, partners |
| FSx File Gateway | Closed to new customers |
| CloudFront OAI | Legacy → OAC |
| gp2 | → gp3 |
| gp3 limit 16,000 IOPS, 16 TiB | 80,000 IOPS, 64 TiB |
| "One volume change per 6 hours" | Four in 24 hours, one after the other |
| EFS Max I/O mode | General Purpose with Elastic throughput |

## Traps to remember

- An EBS volume and its instance must be in the **same AZ**.
- `mkfs` on a volume from a snapshot **destroys the data**.
- Growing a volume has two parts: AWS, then the file system.
- Volumes never shrink, and unused ones are billed.
- The CLI still creates **gp2** if you don't give a type.
- EFS mount hangs → port **2049** in the security group.
- **Stopping** an instance erases instance store; a reboot doesn't.
- Multi-Attach with ext4 or XFS corrupts data.
- Multi-AZ is not a backup, and replication copies mistakes.
- The CloudFront certificate must be in **us-east-1**.
- Default root object works only for `/`.

### One line to remember

**One server needs a disk: EBS. Many servers need a folder: EFS. Everything else goes to S3, with CloudFront in front and a tested backup behind.**

## Practice questions

**1. Your web app runs on one EC2 server and stores uploads in `/var/www/uploads`. Now you add a load balancer and a second server. What breaks, and how do you fix it?**

<details><summary>Answer</summary>

Each server has its own EBS disk, so half of the requests can't find a file. Best: store uploads in S3 (served by CloudFront). Quick fix without code changes: EFS mounted on both.

</details>

**2. `df -h` still shows 10 GB after you grew the volume to 20 GB. Why?**

<details><summary>Answer</summary>

Only the disk grew. Run `growpart` if it has a partition, then `xfs_growfs -d <mount point>` or `resize2fs <device>`.

</details>

**3. How do you move a volume from `ap-south-1a` to `ap-south-1b`, or to another Region?**

<details><summary>Answer</summary>

Snapshot it, then create a new volume from the snapshot in the other AZ. For another Region copy the snapshot there first.

</details>

**4. You have 30 daily snapshots and delete the oldest. Do the others still work?**

<details><summary>Answer</summary>

Yes. Blocks that newer snapshots need are kept; only blocks used by nobody else are removed. So the saving may be small.

</details>

**5. What is the difference between pilot light and warm standby?**

<details><summary>Answer</summary>

Warm standby can serve requests at once, with less capacity. Pilot light has live data, but the servers must first be started.

</details>

**6. The business says "at most 15 minutes of data loss, back in one hour". Is a nightly backup enough?**

<details><summary>Answer</summary>

No. Its RPO is 24 hours. You need continuous replication (for example an RDS cross-Region replica) plus prepared infrastructure: pilot light. Keep the backups too, against wrong deletes.

</details>

**7. Why does the bucket policy for CloudFront need the `AWS:SourceArn` condition?**

<details><summary>Answer</summary>

The principal `cloudfront.amazonaws.com` is the whole service. Without the condition, somebody else's distribution could read your bucket.

</details>

**8. You must move 100 TB to AWS over a 1 Gbit/s line. What do you do?**

<details><summary>Answer</summary>

Calculate first: about 12 days at 80 % use. That is fine for DataSync: a full copy, then only changes, then a short final switch. Snowball was the classic answer, but it is closed.

</details>
