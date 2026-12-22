# Amazon EFS (Elastic File System)

> Part of **AWS storage and content delivery** (GeeksforGeeks AWS tutorial, section 7). Notes are in my own words.

## What it is and why it exists

An EBS disk belongs to one server. But what if five web servers need the **same** `uploads/` folder?

**EFS** is a shared folder on the network. It speaks **NFS** (version 4.0 and 4.1), so Linux mounts it like a disk. Thousands of clients in different AZs can read and write at once.

- **No size to set.** It grows and shrinks with your files, and you pay for what is there.
- **Serverless.** No file server to patch.
- Works with EC2, ECS, EKS, Fargate and Lambda. **Not with Windows** servers (use FSx for Windows).

```text
              EFS file system (Regional: data in several AZs)
               /                    |                    \
      mount target 1a       mount target 1b       mount target 1c     (a network card, one per AZ)
             |                      |                     |
        EC2 / task              EC2 / task             Lambda
              security group of the mount target: allow TCP 2049 from the apps
```

A **mount target** is the door to EFS in one AZ. Clients use the one in their own AZ.

## Options

**File system type**

| | Regional (recommended) | One Zone |
|---|---|---|
| Data in | Several AZs | One AZ |
| If that AZ is lost | Data is safe | Data may be lost |
| Cost | Higher | Lower |

**Throughput mode**

| Mode | How it works | Choose when |
|---|---|---|
| **Elastic** (recommended) | Follows the load; pay per GB read and written | Spiky or unknown load |
| **Provisioned** | You set a fixed MiB/s | High, steady, known load |
| **Bursting** | Speed depends on stored size, with credits | Large data, light use |

**Performance mode**: always **General Purpose**. *Max I/O* is an old mode with higher latency, and it doesn't work with Elastic or One Zone.

**Storage classes**: files start in **Standard** (SSD, reads from about 1 ms) and can move to **Infrequent Access** and **Archive** (first byte in tens of ms, with a charge for access). A lifecycle policy moves them.

## Create and mount

**Billable:** storage and data access are charged; the CLI commands below create nothing with an hourly price, but the test instance has one.

The security group: only the app servers may connect.

```bash
export AWS_REGION=ap-south-1
VPC_ID=vpc-0123456789abcdef0         # your VPC
SUBNETS="subnet-0aaaaaaaaaaaaaaaa subnet-0bbbbbbbbbbbbbbbb"   # one per AZ
APP_SG=sg-0123456789abcdef0          # security group of the servers

EFS_SG=$(aws ec2 create-security-group --group-name notes-efs --description "NFS from app" \
  --vpc-id "$VPC_ID" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id "$EFS_SG" \
  --protocol tcp --port 2049 --source-group "$APP_SG"
```

The file system, encrypted and with automatic backups:

```bash
FS_ID=$(aws efs create-file-system --encrypted --backup \
  --throughput-mode elastic --performance-mode generalPurpose \
  --tags Key=Name,Value=notes-shared --query FileSystemId --output text)

for subnet in $SUBNETS; do
  aws efs create-mount-target --file-system-id "$FS_ID" --subnet-id "$subnet" --security-groups "$EFS_SG"
done
aws efs describe-mount-targets --file-system-id "$FS_ID" \
  --query 'MountTargets[].[MountTargetId,AvailabilityZoneName,LifeCycleState]' --output table
```

The console turns on encryption and backups for you; with the CLI you must ask (`--encrypted --backup`). Encryption can't be added later.

Wait until the state is `available` (a minute or two), then on each server:

```bash
# no-run  (on the instance, Amazon Linux 2023)
sudo dnf install -y amazon-efs-utils
sudo mkdir -p /shared
sudo mount -t efs -o tls fs-0123456789abcdef0:/ /shared
df -hT /shared
echo "hello from $(hostname)" | sudo tee /shared/hello.txt
```

`tls` encrypts the traffic. For a mount at every boot, add to `/etc/fstab`:

```text
fs-0123456789abcdef0:/  /shared  efs  _netdev,tls,nofail  0  0
```

`_netdev` tells Linux to wait for the network.

**In the console:** EFS → Create file system → choose the VPC. The **Attach** button then shows the exact mount command.

## Save money with lifecycle

```bash
aws efs put-lifecycle-configuration --file-system-id "$FS_ID" --lifecycle-policies \
  TransitionToIA=AFTER_30_DAYS \
  TransitionToArchive=AFTER_90_DAYS \
  TransitionToPrimaryStorageClass=AFTER_1_ACCESS
```

The last line moves a file back to Standard when somebody reads it.

## Access points: one folder per app

An **access point** is an entry with a fixed root folder and a fixed user id. Lambda needs one, and it is good for ECS too: app A can't see the files of app B.

```bash
AP_ID=$(aws efs create-access-point --file-system-id "$FS_ID" \
  --posix-user Uid=1000,Gid=1000 \
  --root-directory 'Path=/app-a,CreationInfo={OwnerUid=1000,OwnerGid=1000,Permissions=750}' \
  --query AccessPointId --output text)
```

For using EFS in containers see the storage part of [ECS](../ecs.md).

## When not to use EFS

- **A database's data folder.** Network file latency hurts. Use EBS or RDS.
- **Very many tiny files with constant `npm install` or `git status`.** Each small operation is a network trip.
- **Files that only need upload and download.** S3 is cheaper.
- **`node_modules` or code of a deployment.** Put it in the image.

## Common mistakes

| Symptom | Reason |
|---|---|
| Mount hangs, then **times out** | Security group: port 2049 is not open from the app's group. The most common one |
| `Failed to resolve "fs-….efs…amazonaws.com"` | No mount target in this AZ, or DNS support is off in the VPC |
| `access denied by server` | The file system policy or IAM forbids it |
| `Permission denied` when writing | Normal Linux rights: the root folder belongs to root. `chown`, or use an access point |
| Slow after some days | Bursting mode without credits. Change to Elastic |

## Clean up

Mount targets go first; they need a minute to disappear.

```bash
aws efs delete-access-point --access-point-id "$AP_ID"
for mt in $(aws efs describe-mount-targets --file-system-id "$FS_ID" --query 'MountTargets[].MountTargetId' --output text); do
  aws efs delete-mount-target --mount-target-id "$mt"
done
sleep 90
aws efs delete-file-system --file-system-id "$FS_ID"
aws ec2 delete-security-group --group-id "$EFS_SG"
```

Backups made by AWS Backup stay in the vault `aws/efs/automatic-backup-vault` until they expire.

---

← [EBS snapshots](03-ebs-snapshots.md) | [Section overview](README.md) · [Quick view](notes.md) | [Choosing storage](05-choosing-storage.md) →
