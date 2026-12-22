# What is EC2?

> Part of **Amazon EC2** (GeeksforGeeks AWS tutorial, section 3). Notes are in my own words.

## What it is

**Amazon EC2** (Elastic Compute Cloud) rents you **virtual servers**. One server is called an **instance**. You choose the operating system, CPU, memory, disk and network, and AWS runs it on its own hardware. You can create an instance in a minute, resize it, and delete it when you are finished.

**Elastic** means you can grow and shrink. Ten servers for a sale weekend, one server the week after.

**What it replaces:** buying a machine, waiting for delivery, finding a rack for it, and paying for it even when it does nothing.

## Who looks after what

EC2 is **Infrastructure as a Service (IaaS)**. AWS gives you the machine; everything inside it is your job.

| AWS does | You do |
|---|---|
| Buildings, power, network, physical servers | Operating system updates |
| The hypervisor that splits a server into VMs | Firewall rules (security groups) |
| Replacing broken hardware | Installing and updating your app |
| Keeping your VM apart from other customers | Backups, users, keys, permissions |

This split is the **shared responsibility model**. If an old package on your instance is hacked, that is your side of the line.

## The parts of an instance

```
                       VPC / subnet (one Availability Zone)
                     ┌──────────────────────────────────────┐
 AMI ──(boot disk)──►│  EC2 instance (type: t3.micro)       │
 key pair ──(SSH)───►│   ├─ network interface (private IP)  │◄── security group
 user data ─(script)►│   ├─ EBS root volume                 │    (firewall)
 IAM role ─(perms)──►│   └─ instance store (some types)     │
                     └──────────────────────────────────────┘
```

| Part | What it is |
|---|---|
| **AMI** | The image the disk is made from: OS plus any software. See [AMIs](07-amazon-machine-images.md) |
| **Instance type** | The size and kind of hardware, such as `t3.micro`. See [instance types](03-instance-types.md) |
| **EBS volume** | A network disk. It lives on after a stop. Details in [storage](../07-storage-and-delivery/README.md) |
| **Instance store** | A disk inside the host machine, on some types only. Fast, but **lost on stop, hibernate or terminate** |
| **Security group** | A firewall around the instance. Inbound is closed until you open it; replies are allowed automatically (**stateful**) |
| **Key pair** | A public key placed on the instance and a private key you keep, for SSH or the Windows password |
| **User data** | A script that runs on the first boot |
| **IAM role** | Permissions for the programs on the instance, without stored keys. See [IAM](../02-iam/README.md) |
| **Instance metadata (IMDS)** | An address inside the instance, `169.254.169.254`, that tells it its own id, region and role credentials |
| **Elastic IP** | A fixed public IPv4 address that you own until you release it |

## Where it runs

An instance lives in one **subnet**, so in one **Availability Zone** (AZ) of one **Region**. If that AZ has a problem, the instance is affected. For a service that must stay up:

- run at least two instances in two AZs,
- put a **load balancer** in front,
- let an **Auto Scaling group** replace broken instances and change the number.

One EC2 instance is **not** highly available, whatever its size.

## EC2 or something else?

| You want | Use |
|---|---|
| Full control of the OS, special software, a long-running server | **EC2** |
| To run containers without looking after servers | **ECS on Fargate** ([full notes](../ecs.md)) |
| Short functions that run on an event | **Lambda** ([section 05](../05-lambda-and-containers/README.md)) |
| To upload web app code and let AWS build the EC2 setup | **Elastic Beanstalk** ([section 04](../04-elastic-beanstalk/README.md)) |
| A database | **RDS** ([full notes](../rds.md)), not a database you install on EC2 |

## Look around with the CLI

These commands only read, so they create nothing.

```bash
aws ec2 describe-regions --query "Regions[].RegionName" --output text
aws ec2 describe-availability-zones --region ap-south-1 \
  --query "AvailabilityZones[].[ZoneName,State]" --output table

# every instance in this Region, whatever its state
aws ec2 describe-instances --region ap-south-1 \
  --query "Reservations[].Instances[].[InstanceId,InstanceType,State.Name,PublicIpAddress]" \
  --output table
```

`describe-instances` groups results under **Reservations** (one per launch request). That is why the query starts with `Reservations[].Instances[]`.

**Console:** EC2 > Instances. Check the Region in the top bar first: EC2 shows one Region at a time.

## Common mistakes

- **Looking in the wrong Region** and thinking the server is gone.
- **Treating the public IP as fixed.** It changes after a stop and start, unless you use an Elastic IP or, better, a load balancer with a DNS name.
- **Copying access keys onto the instance.** Attach an IAM role.
- **Keeping data on instance store.** It is only for caches and scratch files.
- **Changing servers by hand for months.** Nobody can rebuild them. Put the setup in user data, an AMI or infrastructure as code.

---

[Section overview](README.md) · [Quick view](notes.md) | [Creating and managing an EC2 instance](02-create-and-manage-an-instance.md) →

---

[Section overview](README.md) · [Quick view](notes.md) | [Creating and managing an EC2 instance](02-create-and-manage-an-instance.md) →

---

[Section overview](README.md) · [Quick view](notes.md) | [Creating and managing an EC2 instance](02-create-and-manage-an-instance.md) →
