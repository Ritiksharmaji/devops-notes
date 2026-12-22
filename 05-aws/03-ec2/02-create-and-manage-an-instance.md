# Creating and managing an EC2 instance

> Part of **Amazon EC2** (GeeksforGeeks AWS tutorial, section 3). Notes are in my own words.

> **Billable.** The instance, its EBS volume and its public IPv4 address all cost money while they exist. New accounts can pay with AWS Free Tier credits; `t3.micro` was on the list of free-tier eligible types in December 2026. Do the clean-up at the end.

We will create a small Linux web server the careful way: encrypted disk, IMDSv2 only, no SSH port, and a role instead of keys.

## 1. Choose the settings

```bash
export AWS_REGION=ap-south-1
MY_IP=$(curl -s https://checkip.amazonaws.com)

VPC_ID=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true \
  --query "Vpcs[0].VpcId" --output text)
SUBNET_ID=$(aws ec2 describe-subnets \
  --filters Name=vpc-id,Values="$VPC_ID" Name=default-for-az,Values=true \
  --query "Subnets[0].SubnetId" --output text)
```

This uses the **default VPC**, whose subnets are public. In real projects, put app servers in private subnets behind a load balancer ([VPC section](../10-vpc-and-networking/README.md)).

## 2. Security group

```bash
SG_ID=$(aws ec2 create-security-group --group-name notes-web-sg \
  --description "Notes web server" --vpc-id "$VPC_ID" \
  --query GroupId --output text)

aws ec2 authorize-security-group-ingress --group-id "$SG_ID" \
  --protocol tcp --port 80 --cidr "$MY_IP/32"
```

Only port 80, and only from your own address. There is **no port 22 rule**: we will connect with Session Manager, which needs no inbound port.

## 3. Key pair (optional here)

You need a key pair only for SSH or to read the Windows password.

```bash
aws ec2 create-key-pair --key-name notes-key --key-type ed25519 \
  --query KeyMaterial --output text > notes-key.pem
chmod 400 notes-key.pem
```

AWS keeps only the public half. **The private key can be saved once, now.** Never commit it to Git. For Windows, use `--key-type rsa`.

## 4. Role for Session Manager

```bash
cat > ec2-trust.json <<'JSON'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
JSON
aws iam create-role --role-name notes-ec2-role \
  --assume-role-policy-document file://ec2-trust.json
aws iam attach-role-policy --role-name notes-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore

aws iam create-instance-profile --instance-profile-name notes-ec2-profile
aws iam add-role-to-instance-profile --instance-profile-name notes-ec2-profile \
  --role-name notes-ec2-role
```

An **instance profile** is the wrapper that lets EC2 carry a role. The console makes it for you; the CLI does not. A new profile can take a few seconds before EC2 accepts it.

## 5. User data

```bash
cat > user-data.sh <<'SH'
#!/bin/bash
dnf install -y nginx
echo "Hello from $(hostname -f)" > /usr/share/nginx/html/index.html
systemctl enable --now nginx
SH
```

- It runs as **root**, on the **first boot only** by default. A reboot does not run it again.
- The limit is **16 KB** before base64 encoding. The CLI encodes `file://` content for you.
- Output is in `/var/log/cloud-init-output.log`. Look there first when the app did not start.
- **Never put passwords in it.** Any program on the instance can read it. Use Secrets Manager or Parameter Store with the role.

## 6. Launch

```bash
INSTANCE_ID=$(aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \
  --instance-type t3.micro \
  --key-name notes-key \
  --subnet-id "$SUBNET_ID" \
  --security-group-ids "$SG_ID" \
  --associate-public-ip-address \
  --iam-instance-profile Name=notes-ec2-profile \
  --user-data file://user-data.sh \
  --metadata-options HttpTokens=required,HttpEndpoint=enabled,HttpPutResponseHopLimit=1 \
  --block-device-mappings 'DeviceName=/dev/xvda,Ebs={VolumeSize=8,VolumeType=gp3,Encrypted=true,DeleteOnTermination=true}' \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=notes-web}]' \
  --query "Instances[0].InstanceId" --output text)

aws ec2 wait instance-status-ok --instance-ids "$INSTANCE_ID"

PUBLIC_IP=$(aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query "Reservations[0].Instances[0].PublicIpAddress" --output text)
curl "http://$PUBLIC_IP"
```

| Option | Why |
|---|---|
| `resolve:ssm:...` | Always the newest Amazon Linux 2023 AMI, so no hard-coded id. AMI ids are different in every Region |
| `HttpTokens=required` | **IMDSv2 only** (next heading) |
| `Encrypted=true` | Encrypts the disk with KMS |
| `DeleteOnTermination=true` | The root disk goes away with the instance (already the default for the root volume) |

The console path is EC2 > Launch instance: name, AMI, type, key pair, network settings, storage, then **Advanced details** for the role, metadata version and user data.

## IMDSv2

Programs on the instance ask `169.254.169.254` for the role's temporary credentials. In the old **IMDSv1** a plain GET was enough. If your web app could be tricked into fetching a URL (an **SSRF** bug), an attacker could read those credentials.

**IMDSv2** asks for a token first, with a `PUT` request and a special header, which most SSRF bugs can't send.

```bash
# no-run  (only works on the instance)
TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/instance-id
```

Hop limit 1 also stops containers on a bridge network from reaching it. Use 2 only if such a container really needs it. You can make IMDSv2 the default for the whole account in one Region:

```bash
# no-run  (changes an account setting)
aws ec2 modify-instance-metadata-defaults --http-tokens required
```

## Lifecycle states

```
 run-instances ──► pending ──► running ──► shutting-down ──► terminated
                      ▲           │  ▲
                      │           │  └── reboot (stays running)
                      │           ▼
                    start ◄── stopped ◄── stopping
```

| | Reboot | Stop, then start | Hibernate | Terminate |
|---|---|---|---|---|
| What happens | OS restarts | Powered off, starts again later | RAM is saved to the root disk | **Deleted for ever** |
| Host machine | Same | Usually a new one | Usually a new one | – |
| Private IP | Kept | Kept | Kept | Lost |
| Auto-assigned public IPv4 | Kept | **Changes** | **Changes** | Lost |
| EBS data | Kept | Kept | Kept | Root deleted, other volumes kept (defaults) |
| Instance store data | Kept | **Lost** | **Lost** | Lost |
| Instance charge | Continues | Stops | Stops once it is stopped | Stops |

**A stopped instance is not free:** you still pay for its EBS volumes and any Elastic IP.

## Everyday management

```bash
aws ec2 stop-instances --instance-ids "$INSTANCE_ID"
aws ec2 wait instance-stopped --instance-ids "$INSTANCE_ID"

# resize: only while stopped, and only to a type with the same CPU architecture
aws ec2 modify-instance-attribute --instance-id "$INSTANCE_ID" \
  --instance-type Value=t3.small
aws ec2 start-instances --instance-ids "$INSTANCE_ID"

# health checks and the boot log
aws ec2 describe-instance-status --instance-ids "$INSTANCE_ID"
aws ec2 get-console-output --instance-id "$INSTANCE_ID" --latest --output text

# protect an important server from "terminate" by mistake
aws ec2 modify-instance-attribute --instance-id "$INSTANCE_ID" --disable-api-termination
```

**Status checks:** a failed **system** check means a problem with the AWS host, so stop and start to move to another one. A failed **instance** check means a problem inside your OS or its network settings.

For more than one server, save these settings in a **launch template** and give it to an Auto Scaling group. The [Spot topic](05-spot-instances.md) shows one.

## Clean up

```bash
aws ec2 modify-instance-attribute --instance-id "$INSTANCE_ID" --no-disable-api-termination
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
aws ec2 wait instance-terminated --instance-ids "$INSTANCE_ID"

aws ec2 delete-security-group --group-id "$SG_ID"
aws ec2 delete-key-pair --key-name notes-key
rm -f notes-key.pem

aws iam remove-role-from-instance-profile --instance-profile-name notes-ec2-profile \
  --role-name notes-ec2-role
aws iam delete-instance-profile --instance-profile-name notes-ec2-profile
aws iam detach-role-policy --role-name notes-ec2-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name notes-ec2-role
```

The security group can only be deleted after the instance is fully terminated.

## Common mistakes

| Symptom | Usual reason |
|---|---|
| Browser times out | No security group rule for the port, or your IP changed |
| "Connection refused" | The network is fine; the app is not running. Read the cloud-init log |
| `InvalidAMIID.NotFound` | The AMI id belongs to another Region |
| `Invalid IAM Instance Profile name` | The profile is new; wait a few seconds and try again |
| `InsufficientInstanceCapacity` | No free machine of that type in that AZ. Try another AZ or type |
| Edited user data does nothing | It ran at first boot only |

---

← [What is EC2?](01-what-is-ec2.md) | [Section overview](README.md) · [Quick view](notes.md) | [EC2 instance types](03-instance-types.md) →

---

← [What is EC2?](01-what-is-ec2.md) | [Section overview](README.md) · [Quick view](notes.md) | [EC2 instance types](03-instance-types.md) →

---

← [What is EC2?](01-what-is-ec2.md) | [Section overview](README.md) · [Quick view](notes.md) | [EC2 instance types](03-instance-types.md) →
