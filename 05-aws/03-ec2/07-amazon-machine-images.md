# Amazon Machine Images (AMI)

> Part of **Amazon EC2** (GeeksforGeeks AWS tutorial, section 3). Notes are in my own words.

## What it is

An **AMI** is the template an instance starts from. You can't launch without one. Think of a Docker image, but for a whole virtual machine with its own kernel.

```
AMI ami-0abc...
 ├─ snapshot(s) of the disk(s)     what is on the disks
 ├─ block device mapping           which disks to create, and their size
 ├─ launch permissions             who may use it
 └─ details                        architecture, boot mode, IMDSv2 setting
        │
        ├──► instance 1 (own new EBS volume)
        ├──► instance 2 (own new EBS volume)
        └──► instance 3 ...
```

Each instance gets **its own copy** of the disk. Changing instance 1 never changes the AMI or instance 2.

An AMI belongs to **one Region** and **one CPU architecture** (`x86_64` or `arm64`).

## Where AMIs come from

| Source | Examples | Trust |
|---|---|---|
| **AWS and OS makers** | Amazon Linux 2023, Windows Server, Ubuntu by Canonical | Good; check the owner |
| **AWS Marketplace** | Firewalls, hardened images | Seller is checked; may add an hourly software fee |
| **Your own** | Your base image with agents and settings | Yours to keep patched |
| **Community** | Anyone can publish | **Be careful**: it may hold malware or somebody's old keys |

**Always filter on the owner.** Searching by name alone can return a fake image with a similar name. The **Allowed AMIs** account setting can limit everyone to owners you trust.

## EBS-backed or instance store-backed

| | EBS-backed | Instance store-backed (S3-backed) |
|---|---|---|
| Root disk | EBS volume from a snapshot | Local disk, copied from S3 |
| Stop and start | Yes | **No**, only reboot or terminate |
| Use today | **Almost always** | A legacy kind; AWS is limiting it (since November 2026 you can copy one only to Regions where you already have such an AMI) |

You will also see **HVM** and **PV** in old guides. Every current instance type uses HVM.

## Amazon Linux versions

Use **Amazon Linux 2023** (`dnf`, IMDSv2 by default). It has standard support until June 2027 and maintenance until June 2029. Many tutorials still show **Amazon Linux 2** (`yum`, `amazon-linux-extras`), whose support ended in June 2026.

## Find the right AMI

All of these are free, read-only calls.

```bash
export AWS_REGION=ap-south-1

# best: AWS keeps the newest id in a public SSM parameter
aws ssm get-parameter --query Parameter.Value --output text \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-arm64

# list what is offered
aws ssm get-parameters-by-path --path /aws/service/ami-amazon-linux-latest \
  --query "Parameters[].Name" --output text

# search by owner and name: newest Ubuntu 24.04 (099720109477 is Canonical)
aws ec2 describe-images --owners 099720109477 \
  --filters "Name=name,Values=ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*" \
            Name=state,Values=available \
  --query "sort_by(Images,&CreationDate)[-1].[ImageId,Name,CreationDate]" --output text

# details of one image
AMI_ID=$(aws ssm get-parameter --query Parameter.Value --output text \
  --name /aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-arm64)
aws ec2 describe-images --image-ids "$AMI_ID" \
  --query "Images[0].[Name,Architecture,RootDeviceName,ImdsSupport,DeprecationTime]"
```

Use `resolve:ssm:<parameter>` directly in `run-instances` or a launch template to skip the lookup.

**Newest or fixed?** Newest gets security fixes without work. Fixed means every server is the same and nothing changes by surprise. Common practice: test a new image, then roll that exact id out.

## What does an AMI cost?

Images from AWS have no fee of their own (a licence such as Windows is part of the instance price). For **your own** AMIs you pay for the snapshots behind them. Marketplace images may add a software price.

## Golden image or user data?

| | Bake it into an AMI | Install with user data |
|---|---|---|
| Boot time | Fast | Slower, installs each time |
| Can break at boot | Rarely | Yes, if a download fails |
| To update | Build a new AMI | Change the script |
| Good for | Auto Scaling, large installs, agents | Small settings, per-environment values |

Most teams do both: the AMI holds the slow, common parts, and user data adds the last settings.

## Common mistakes

- **Using an id from a blog post.** It is for another Region, or years old.
- **Architecture mismatch:** an x86 AMI on a Graviton type.
- **Seeing an AMI as a backup plan.** It is a copy from one moment. For regular backups use EBS snapshots with AWS Backup or Data Lifecycle Manager.
- **Never rebuilding.** An image from last year has last year's security holes.

---

← [Connecting to Linux and Windows instances](06-connect-to-instances.md) | [Section overview](README.md) · [Quick view](notes.md) | [Creating and managing your own AMIs](08-create-and-manage-amis.md) →

---

← [Connecting to Linux and Windows instances](06-connect-to-instances.md) | [Section overview](README.md) · [Quick view](notes.md) | [Creating and managing your own AMIs](08-create-and-manage-amis.md) →

---

← [Connecting to Linux and Windows instances](06-connect-to-instances.md) | [Section overview](README.md) · [Quick view](notes.md) | [Creating and managing your own AMIs](08-create-and-manage-amis.md) →
