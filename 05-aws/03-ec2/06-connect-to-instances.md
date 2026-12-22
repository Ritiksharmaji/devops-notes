# Connecting to Linux and Windows instances

> Part of **Amazon EC2** (GeeksforGeeks AWS tutorial, section 3). Notes are in my own words.

## Which way?

| Method | Open port | Needs | Use it for |
|---|---|---|---|
| **Session Manager** | **None** | SSM Agent, a role, outbound HTTPS | **Default choice**, Linux and Windows shell |
| **EC2 Instance Connect** | 22 | Package on the instance (in Amazon Linux 2023), IAM permission | Quick SSH without keeping keys |
| **EC2 Instance Connect Endpoint** | 22 or 3389 from the endpoint only | The endpoint in your VPC | SSH or RDP to **private** instances |
| **Plain SSH** | 22 from your IP | Key pair | Tools that must use SSH |
| **Fleet Manager Remote Desktop** | **None** | Same as Session Manager | Windows desktop in the browser |
| **Plain RDP** | 3389 from your IP | RDP client, password | A full Windows desktop client |

**Never open 22 or 3389 to `0.0.0.0/0`.** Bots find an open port within minutes and start guessing passwords.

The examples use an instance created as in [topic 2](02-create-and-manage-an-instance.md).

```bash
export AWS_REGION=ap-south-1
INSTANCE_ID=$(aws ec2 describe-instances \
  --filters Name=tag:Name,Values=notes-web Name=instance-state-name,Values=running \
  --query "Reservations[0].Instances[0].InstanceId" --output text)
```

## 1. Session Manager

```
your terminal ──HTTPS──► AWS Systems Manager ◄──HTTPS── SSM Agent on the instance
   (IAM checks who you are)                    (the agent calls out; nothing comes in)
```

**You need:**

1. The **SSM Agent**. Already in Amazon Linux 2023 and the Windows Server AMIs from AWS, and in many Ubuntu ones.
2. **Permission for the instance**: a role with `AmazonSSMManagedInstanceCore`, or **Default Host Management Configuration** turned on for the account.
3. **A way out** to AWS on port 443: internet, NAT, or VPC endpoints for `ssm` and `ssmmessages`.
4. The **Session Manager plugin** for the CLI on your computer. The console (EC2 > Connect > Session Manager) doesn't need it.

```bash
# is the instance registered?
aws ssm describe-instance-information \
  --query "InstanceInformationList[].[InstanceId,PingStatus,PlatformName]" --output table
```

```bash
# no-run  (interactive)
aws ssm start-session --target "$INSTANCE_ID"

# tunnel: open http://localhost:8080 to reach port 80 on the instance
aws ssm start-session --target "$INSTANCE_ID" \
  --document-name AWS-StartPortForwardingSession \
  --parameters 'portNumber=80,localPortNumber=8080'
```

You land as `ssm-user`, not `ec2-user`. Access is given and removed with IAM, each session start is in CloudTrail, and what was typed can be logged to CloudWatch Logs or S3.

To run one command on many servers without logging in, use **Run Command**:

```bash
aws ssm send-command --document-name AWS-RunShellScript \
  --targets Key=tag:Name,Values=notes-web \
  --parameters 'commands=["uptime","df -h /"]'
```

## 2. EC2 Instance Connect

You ask AWS to place a **temporary public key** on the instance. It stays for **60 seconds**, long enough to log in. IAM decides who may do that, so there is no `.pem` file to share.

```bash
# no-run  (interactive)
aws ec2-instance-connect ssh --instance-id "$INSTANCE_ID" --os-user ec2-user
```

The security group must allow port 22 from you. If you use the **console** button, traffic comes from AWS addresses instead, so allow the managed prefix list `com.amazonaws.ap-south-1.ec2-instance-connect`.

## 3. Instance Connect Endpoint, for private instances

The endpoint is a door inside your VPC. It replaces the old **bastion host** (a public server used only to jump to private ones). The endpoint itself has no extra charge; traffic to another AZ does.

```bash
VPC_ID=$(aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query "Reservations[0].Instances[0].VpcId" --output text)
SUBNET_ID=$(aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query "Reservations[0].Instances[0].SubnetId" --output text)
APP_SG=$(aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query "Reservations[0].Instances[0].SecurityGroups[0].GroupId" --output text)

EICE_SG=$(aws ec2 create-security-group --group-name notes-eice-sg \
  --description "Instance Connect Endpoint" --vpc-id "$VPC_ID" --query GroupId --output text)

# the instance accepts SSH only from the endpoint
aws ec2 authorize-security-group-ingress --group-id "$APP_SG" \
  --protocol tcp --port 22 --source-group "$EICE_SG"

EICE_ID=$(aws ec2 create-instance-connect-endpoint --subnet-id "$SUBNET_ID" \
  --security-group-ids "$EICE_SG" \
  --query InstanceConnectEndpoint.InstanceConnectEndpointId --output text)
```

```bash
# no-run  (interactive)
aws ec2-instance-connect ssh --instance-id "$INSTANCE_ID" --connection-type eice

# Windows: a tunnel for your RDP client, then connect it to localhost:3390
aws ec2-instance-connect open-tunnel --instance-id "$INSTANCE_ID" \
  --remote-port 3389 --local-port 3390
```

## 4. Plain SSH

```bash
# no-run  (needs a running server)
chmod 400 notes-key.pem
ssh -i notes-key.pem ec2-user@203.0.113.10
scp -i notes-key.pem ./app.zip ec2-user@203.0.113.10:/tmp/
```

| AMI | User name |
|---|---|
| Amazon Linux, RHEL, SUSE | `ec2-user` |
| Ubuntu | `ubuntu` |
| Debian | `admin` |
| Windows | `Administrator` |

PuTTY on Windows wants a `.ppk` key, but Windows now has the normal `ssh` command, so a `.pem` works there too.

## 5. Windows

**Create it** like a Linux instance, with these differences:

- AMI: `resolve:ssm:/aws/service/ami-windows-latest/Windows_Server-2025-English-Full-Base`
- a bigger type (a desktop in 1 GiB of memory is painful),
- an **RSA** key pair. ED25519 keys don't work for Windows.

**Get the password.** EC2 makes a random `Administrator` password and encrypts it with your public key. It is ready a few minutes after launch.

```bash
# no-run  (needs a Windows instance and its key file)
aws ec2 get-password-data --instance-id "$INSTANCE_ID" \
  --priv-launch-key notes-win-key.pem --query PasswordData --output text
```

**Then connect:**

- **Fleet Manager** (no open port): Systems Manager > Fleet Manager > select the node > Node actions > Connect with Remote Desktop. Log in with the key pair or a user name and password. A session ends after 60 minutes unless you renew it, or after 10 idle minutes.
- **RDP client:** open 3389 for **your IP only**, or use the tunnel above. Windows Server includes two remote desktop connections at a time for administration.
- **Session Manager** gives you a PowerShell prompt.

Change the password after the first login.

## When it does not connect

| You see | Meaning | Check |
|---|---|---|
| **Timeout** | Packets don't arrive | Security group, your current IP, public IP, route table, network ACL |
| **Connection refused** | Arrived, but nothing listens | Still booting, or sshd is down |
| **Permission denied (publickey)** | SSH works, login doesn't | User name, right key file |
| **UNPROTECTED PRIVATE KEY FILE** | Key file is too open | `chmod 400` |
| **Host key changed** | The IP now belongs to another server | Make sure that is true, then remove the old line from `known_hosts` |
| **Not listed in Session Manager** | The agent can't register | Role, outbound 443, agent running. After adding a role, wait or restart the agent |

**Locked out completely?** The **EC2 Serial Console** works even when the network is broken (Nitro types, must be allowed in the account).

## Clean up

```bash
aws ec2 delete-instance-connect-endpoint --instance-connect-endpoint-id "$EICE_ID"
aws ec2 revoke-security-group-ingress --group-id "$APP_SG" \
  --protocol tcp --port 22 --source-group "$EICE_SG"
# wait until the endpoint is deleted (some minutes), then:
aws ec2 delete-security-group --group-id "$EICE_SG"
```

Then remove the instance with the clean-up in [topic 2](02-create-and-manage-an-instance.md#clean-up).

---

← [EC2 Spot Instances](05-spot-instances.md) | [Section overview](README.md) · [Quick view](notes.md) | [Amazon Machine Images (AMI)](07-amazon-machine-images.md) →

---

← [EC2 Spot Instances](05-spot-instances.md) | [Section overview](README.md) · [Quick view](notes.md) | [Amazon Machine Images (AMI)](07-amazon-machine-images.md) →

---

← [EC2 Spot Instances](05-spot-instances.md) | [Section overview](README.md) · [Quick view](notes.md) | [Amazon Machine Images (AMI)](07-amazon-machine-images.md) →
