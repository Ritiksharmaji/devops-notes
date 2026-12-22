# Amazon EC2 — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [What is EC2?](01-what-is-ec2.md) | Rented virtual servers; you look after everything inside the OS |
| 2 | [Create and manage](02-create-and-manage-an-instance.md) | AMI + type + subnet + security group + role = instance |
| 3 | [Instance types](03-instance-types.md) | `m8g.large` = family, generation, options, size |
| 4 | [Pricing](04-pricing.md) | Start On-Demand, cover the steady base with a Savings Plan |
| 5 | [Spot](05-spot-instances.md) | Spare capacity, up to 90% off, two minutes' notice |
| 6 | [Connect](06-connect-to-instances.md) | Session Manager first: no open port, no key |
| 7 | [AMIs](07-amazon-machine-images.md) | The template for the disk; one Region, one architecture |
| 8 | [Your own AMIs](08-create-and-manage-amis.md) | Clean, create, test, copy or share, retire |

## Cheat sheet

```bash
# no-run  (templates)
aws ec2 run-instances --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --instance-type t3.micro --security-group-ids sg-... --subnet-id subnet-... \
  --iam-instance-profile Name=... --metadata-options HttpTokens=required --user-data file://user-data.sh
aws ec2 describe-instances --query "Reservations[].Instances[].[InstanceId,State.Name,PublicIpAddress]" --output table
aws ec2 stop-instances --instance-ids i-...
aws ec2 modify-instance-attribute --instance-id i-... --instance-type Value=t3.small   # stopped only
aws ec2 start-instances --instance-ids i-...
aws ec2 terminate-instances --instance-ids i-...
aws ec2 get-console-output --instance-id i-... --latest --output text

aws ssm start-session --target i-...                                   # shell, no open port
aws ec2-instance-connect ssh --instance-id i-... --connection-type eice # private instance
aws ec2 get-password-data --instance-id i-... --priv-launch-key key.pem # Windows

aws ec2 create-image --instance-id i-... --name app-2026-12-22          # reboots the instance!
aws ec2 copy-image --region DEST --source-region SRC --source-image-id ami-... --name ... --encrypted
aws ec2 deregister-image --image-id ami-... --delete-associated-snapshots
```

## Reboot, stop or terminate?

| | Reboot | Stop + start | Terminate |
|---|---|---|---|
| Auto public IP | Kept | Changes | Gone |
| EBS data | Kept | Kept | Root deleted by default |
| Instance store | Kept | Lost | Lost |
| Instance cost | Goes on | Paused; disks still cost | Ends |

## Which family when

| Need | Family |
|---|---|
| Small or irregular load | T (burstable) |
| Normal app | M |
| CPU heavy | C |
| Memory heavy | R, X |
| Fast local disks | I |
| GPU or AI chips | G, P, Trn, Inf |

## Which way to pay when

| Situation | Choose |
|---|---|
| New or unpredictable | On-Demand |
| Always on, may change type or move to Fargate/Lambda | Compute Savings Plan |
| Always on, one family in one Region | EC2 Instance Savings Plan |
| Can be interrupted | Spot |
| Licence per core or socket | Dedicated Host |
| Must be sure to get capacity | On-Demand Capacity Reservation |

## Traps to remember

- **Stopped is not free:** EBS volumes and Elastic IPs still cost money.
- Every **public IPv4 address** is charged, used or not.
- **User data** runs as root, once, at first boot, and is not a place for secrets.
- Force **IMDSv2** with `HttpTokens=required`.
- Security groups are **stateful** and have only allow rules.
- **Timeout** = firewall or route. **Refused** = the app isn't listening.
- T types in **unlimited** mode can cost extra; in standard mode they slow down.
- ED25519 keys don't work for **Windows**. Use RSA.
- **Deregistering** an AMI keeps the snapshots unless you ask for them to be deleted.
- Spot needs **many types and AZs**, not a clever maximum price.

### One line to remember

**Treat instances as replaceable: build them from an image, give them a role, reach them through Session Manager, and keep the data somewhere else.**

## Practice questions

**1. You stop and start an instance and the website is gone, but the app is running. Why?**

<details><summary>Answer</summary>

The automatic public IPv4 address changed. Point DNS at a load balancer, or use an Elastic IP.

</details>

**2. What does IMDSv2 protect against?**

<details><summary>Answer</summary>

Stealing the role's credentials through an SSRF bug. The caller must first get a token with a `PUT` request and send it in a header, which most SSRF bugs can't do.

</details>

**3. Read this name: `c7gn.xlarge`.**

<details><summary>Answer</summary>

C = compute optimised, 7th generation, `g` = Graviton (Arm), `n` = extra network, size xlarge. It needs an arm64 AMI.

</details>

**4. A `t3.small` is fast in the morning and the bill has an extra CPU line at the end of the month. What happened?**

<details><summary>Answer</summary>

T3 runs in unlimited mode by default. It stayed above its baseline for long, used up its credits and was charged for the extra CPU. Move to an M or C type, or use standard mode and accept slower CPU.

</details>

**5. Savings Plan or Reserved Instance?**

<details><summary>Answer</summary>

AWS recommends Savings Plans. You commit to dollars per hour and not to one configuration. A Compute Savings Plan even follows you to other families, Regions, Fargate and Lambda. Neither one reserves capacity (only a zonal RI or a Capacity Reservation does).

</details>

**6. An instance has no public IP and no port 22 rule. How do you get a shell?**

<details><summary>Answer</summary>

Session Manager. The agent on the instance makes the connection outwards on 443. It needs a role with `AmazonSSMManagedInstanceCore` and a way out through NAT or VPC endpoints.

</details>

**7. How do you run a worker fleet on Spot safely?**

<details><summary>Answer</summary>

An Auto Scaling group over all AZs with many instance types and the `price-capacity-optimized` strategy, a small On-Demand base, capacity rebalancing, and jobs that save progress and can run twice.

</details>

**8. You shared an AMI, but the other account can't launch it. It is encrypted. What do you check?**

<details><summary>Answer</summary>

The key. Images encrypted with the default `aws/ebs` key can't be shared at all. Use a customer managed KMS key and give the other account permission to use it. Also check that they are in the same Region as the AMI.

</details>
