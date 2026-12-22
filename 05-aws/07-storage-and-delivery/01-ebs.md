# Amazon EBS (Elastic Block Store)

> Part of **AWS storage and content delivery** (GeeksforGeeks AWS tutorial, section 7). Notes are in my own words.

## What it is and why it exists

**EBS** gives an EC2 instance a **virtual disk**. The disk, called a **volume**, is not inside the server: it is connected over the AWS network. So the data **stays** when the instance stops, crashes or is replaced.

The operating system sees a normal disk. You can partition it, format it with ext4 or XFS, boot from it, and run a database on it.

(EBS here is Elastic *Block Store*. Some tutorials also write "EBS" for Elastic *Beanstalk*, a different service.)

```text
 Availability Zone ap-south-1a                  Availability Zone ap-south-1b
 +----------------------------------+           +--------------------+
 | EC2 instance --network-- Volume  |           |  Volume can't be   |
 |                 (kept twice+     |           |  attached here     |
 |                  inside this AZ) |           |                    |
 +----------------------------------+           +--------------------+
              |
              +--> Snapshot (Region-wide) --> new volume in any AZ
```

## The rules

- A volume lives in **one AZ**, and so must its instance. To move it, use a [snapshot](03-ebs-snapshots.md).
- One volume is normally attached to **one instance**. One instance can have many volumes; the limit depends on the instance type.
- You can **grow** a volume and change its type while it is in use. You can **never shrink** it.
- You pay for the size you **provision**, used or not, also while the instance is stopped (the new Adaptive types below are the exception).
- AWS keeps copies inside the AZ, but it does **not** make backups for you.

## Volume types

| | **gp3** (default choice) | **gp3a** (new) | **io2** Block Express | **io2a** (new) | **st1** | **sc1** |
|---|---|---|---|---|---|---|
| Kind | General SSD | General SSD, adaptive | High-end SSD | High-end SSD, adaptive | Throughput HDD | Cold HDD |
| Size | 1 GiB–64 TiB | 1 GiB–64 TiB | 4 GiB–64 TiB | 4 GiB–64 TiB | 125 GiB–16 TiB | 125 GiB–16 TiB |
| Max IOPS | 80,000 | 80,000 | 256,000 | 256,000 | 500 | 250 |
| Max throughput | 2,000 MiB/s | 2,000 MiB/s | 4,000 MiB/s | 4,000 MiB/s | 500 MiB/s | 250 MiB/s |
| Durability | 99.8–99.9 % | 99.8–99.9 % | 99.999 % | 99.999 % | 99.8–99.9 % | 99.8–99.9 % |
| Boot disk | Yes | Yes | Yes | Yes | **No** | **No** |
| Billed storage | Provisioned size | **Used** data | Provisioned size | **Used** data | Provisioned size | Provisioned size |
| Good for | Almost everything | Large or unpredictable volumes | Critical databases | The same, with changing size | Logs, big data, streaming reads | Rarely read big files |

Older types, still available: **gp2** (max 16,000 IOPS, speed tied to size), **io1** (max 64,000 IOPS), and **magnetic** (`standard`). Don't choose them for new work.

Many articles still say gp3 stops at 16 TiB and 16,000 IOPS. Those limits were raised.

### Three words to understand

- **IOPS**: how many reads and writes per second. Matters for databases (many small operations).
- **Throughput**: MiB per second. Matters for large files read in order.
- **Latency**: how long one operation takes. gp3 has single-digit milliseconds; io2 averages under 500 microseconds.

The **instance** has its own EBS limit too. A small instance can't use a very fast volume, so check both.

### gp3 in detail

- Every gp3 volume includes **3,000 IOPS and 125 MiB/s**, whatever its size.
- You can buy more, separately from size: up to 500 IOPS per GiB, and 0.25 MiB/s per provisioned IOPS.
- **gp2 is different**: 3 IOPS per GiB, with burst credits for small volumes. People used to make huge disks only to get speed. With gp3 you don't need that, so moving gp2 → gp3 is an easy saving.

### Adaptive Volumes (gp3a, io2a)

You still set a size, but it is only a maximum. You pay for data really stored, and freed space leaves the bill when the operating system sends TRIM.

- gp3a includes **no** free baseline: you provision and pay for at least 1,000 IOPS and 125 MiB/s.
- AWS's rule of thumb: under 250 GiB use gp3; above 1.5 TiB, or with more than about 250 GiB usually empty, use gp3a.
- They are new, so an older AWS CLI help text may not list them.

## One AZ is a risk: Multi-AZ volumes and Multi-Attach

Two features with similar names:

| | **Multi-AZ volume** (new) | **Multi-Attach** |
|---|---|---|
| Idea | One volume copied, write by write, to a second AZ | One volume attached to up to 16 instances in the **same** AZ |
| Types | gp3, io2 | io1, io2, io2a |
| Purpose | Survive the loss of an AZ; failover is designed for under 10 seconds | Clustered applications |
| Watch out | Only at creation; writes are a bit slower; the standby can't be read | ext4 and XFS will be **corrupted**; you need a cluster file system |

If several servers only need to share files, use [EFS](04-efs.md), not Multi-Attach.

## Encryption

EBS encryption (AES-256, keys in KMS) covers the disk, its snapshots, and the traffic between instance and volume. There is hardly any speed cost.

It is **not** on by default for an account. Turn it on once per Region:

```bash
export AWS_REGION=ap-south-1
aws ec2 enable-ebs-encryption-by-default
aws ec2 get-ebs-encryption-by-default
```

This affects only **new** volumes. To encrypt an old one: snapshot → copy the snapshot with encryption → new volume from the copy.

## What happens when the instance ends?

The flag **`DeleteOnTermination`** decides.

| Volume | Default when the instance is terminated |
|---|---|
| Root volume | **Deleted** |
| Data volume added in the console at launch | Kept |
| Data volume added with the CLI at launch | **Deleted** |
| Volume attached later | Kept |

*Stopping* an instance never deletes EBS data. To protect a root volume of a running instance:

```bash
INSTANCE_ID=i-0123456789abcdef0
aws ec2 modify-instance-attribute --instance-id "$INSTANCE_ID" \
  --block-device-mappings '[{"DeviceName":"/dev/xvda","Ebs":{"DeleteOnTermination":false}}]'
```

## Find wasted money

Volumes in the state `available` are attached to nothing, but billed. Also look for gp2:

```bash
aws ec2 describe-volumes --filters Name=status,Values=available \
  --query 'Volumes[].[VolumeId,Size,VolumeType,CreateTime]' --output table
aws ec2 describe-volumes --filters Name=volume-type,Values=gp2 \
  --query 'Volumes[].[VolumeId,Size]' --output table
```

## What you pay for

Storage per GB-month, extra IOPS and throughput above the gp3 baseline (all of them for io2 and the Adaptive types), and snapshots. Prices: <https://aws.amazon.com/ebs/pricing/>

## Common mistakes

- **Volume and instance in different AZs.** The attach fails.
- **No snapshots**, because "AWS replicates it". Replication also copies your accidental `rm -rf`.
- **Forgotten volumes** after instances are terminated.
- **st1 or sc1 for a database.** They are made for long sequential reads.
- **Buying IOPS the instance can't use.**

---

[Section overview](README.md) · [Quick view](notes.md) | [Attach an EBS volume](02-attach-ebs-volume.md) →
