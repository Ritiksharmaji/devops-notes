# Bastion hosts and reaching a private EC2 instance

> Part of **VPC and networking** (GeeksforGeeks AWS tutorial, section 10). Notes are in my own words.

> **Billable lab.** EC2 instances, interface endpoints (per hour, per AZ) and the bastion's public IPv4 address cost money. It uses `notes-vpc` from [topic 2](02-create-a-custom-vpc.md); no NAT gateway is needed. Do the clean up.

## The problem

Your app server is in a private subnet. The internet can't reach it, and that's the point. But neither can you, when you want a shell on it.

| Way | Open port to the internet | Public IP needed | Who may enter is decided by | Extra cost |
|---|---|---|---|---|
| **Session Manager** | None | No | IAM | Interface endpoints or NAT, if the subnet has no way out |
| **EC2 Instance Connect Endpoint** | None | No | IAM + security group | No charge for the endpoint itself |
| **Bastion host** | 22 on the bastion | Yes | SSH keys + security group | An instance and its public IPv4 |

**Short answer:** use **Session Manager** as the normal way, use an **Instance Connect Endpoint** when you want plain SSH, and know the **bastion** because many companies still have one and interviewers ask for it.

## Setup: one private instance

A role that lets the instance talk to Systems Manager (SSM):

```bash
export AWS_REGION=ap-south-1
cat > ec2-trust.json <<'EOT'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "ec2.amazonaws.com" },
    "Action": "sts:AssumeRole"
  }]
}
EOT
aws iam create-role --role-name notes-ec2-ssm \
  --assume-role-policy-document file://ec2-trust.json
aws iam attach-role-policy --role-name notes-ec2-ssm \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam create-instance-profile --instance-profile-name notes-ec2-ssm
aws iam add-role-to-instance-profile \
  --instance-profile-name notes-ec2-ssm --role-name notes-ec2-ssm
```

The instance itself, with IMDSv2 required and an encrypted disk. The key pair is only for way 3:

```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=notes-vpc \
  --query 'Vpcs[0].VpcId' --output text)
subnet() {
  aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" "Name=tag:Name,Values=$1" \
    --query 'Subnets[0].SubnetId' --output text
}
PUB_A=$(subnet notes-public-a)
PRIV_A=$(subnet notes-private-a)

APP_SG=$(aws ec2 create-security-group --vpc-id "$VPC_ID" --group-name notes-private-sg \
  --description "Private server" --query GroupId --output text)

aws ec2 create-key-pair --key-name notes-key --key-type ed25519 \
  --query KeyMaterial --output text > notes-key.pem
chmod 400 notes-key.pem

launch() {   # name, subnet, security group, extra options...
  local name=$1 subnet=$2 sg=$3; shift 3
  aws ec2 run-instances --instance-type t4g.micro \
    --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-arm64 \
    --subnet-id "$subnet" --security-group-ids "$sg" --key-name notes-key \
    --metadata-options HttpTokens=required,HttpEndpoint=enabled \
    --block-device-mappings 'DeviceName=/dev/xvda,Ebs={VolumeType=gp3,Encrypted=true}' \
    --tag-specifications "ResourceType=instance,Tags=[{Key=Name,Value=$name}]" \
    --query 'Instances[0].InstanceId' --output text "$@"
}
APP_ID=$(launch notes-private "$PRIV_A" "$APP_SG" \
  --no-associate-public-ip-address --iam-instance-profile Name=notes-ec2-ssm)
aws ec2 wait instance-running --instance-ids "$APP_ID"
```

If `run-instances` says the instance profile is invalid, wait some seconds: a new IAM role needs a moment to spread.

## Way 1: Session Manager (recommended)

The SSM Agent on the server opens an **outgoing** HTTPS connection to AWS. Your terminal connects to AWS too, and AWS joins the two. So there are no inbound rules, no keys and no public IP. IAM decides who may start a session, CloudTrail records it, and you can log what was typed to S3 or CloudWatch.

It needs three things:

1. **SSM Agent** on the server (already in Amazon Linux 2023).
2. **Permission**: the role above.
3. **A way to SSM on port 443**: a NAT gateway **or** interface endpoints.

Our subnet has no NAT, so we add the endpoints for `ssm` and `ssmmessages`. (Older guides add `ec2messages` as a third; agents from version 3.3.40.0 use `ssmmessages` where it is available.)

```bash
EP_SG=$(aws ec2 create-security-group --vpc-id "$VPC_ID" --group-name notes-endpoint-sg \
  --description "Interface endpoints" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id "$EP_SG" \
  --protocol tcp --port 443 --source-group "$APP_SG"

EP_IDS=""
for svc in ssm ssmmessages; do
  id=$(aws ec2 create-vpc-endpoint --vpc-id "$VPC_ID" --vpc-endpoint-type Interface \
    --service-name "com.amazonaws.ap-south-1.$svc" \
    --subnet-ids "$PRIV_A" --security-group-ids "$EP_SG" --private-dns-enabled \
    --query VpcEndpoint.VpcEndpointId --output text)
  EP_IDS="$EP_IDS $id"
done

aws ssm describe-instance-information \
  --query 'InstanceInformationList[].[InstanceId,PingStatus,AgentVersion]' --output table
```

When the instance is listed as `Online` (this can take a few minutes), open a shell. Your laptop needs the **Session Manager plugin** for the AWS CLI:

```bash
# no-run  (interactive)
aws ssm start-session --target "$APP_ID"
```

**Port forwarding** is the part developers love: reach a private database from a tool on your laptop, through the instance.

```bash
# no-run  (interactive; the host name is an example)
aws ssm start-session --target "$APP_ID" \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["notes-db.abc123xyz.ap-south-1.rds.amazonaws.com"],"portNumber":["5432"],"localPortNumber":["15432"]}'
# in a second terminal:  psql -h localhost -p 15432 -U notes notesdb
```

**Console path:** EC2 → Instances → select → Connect → Session Manager.

## Way 2: EC2 Instance Connect Endpoint (EICE)

An endpoint in your VPC that carries SSH or RDP to private instances. You sign in with IAM; the server needs no way to the internet.

```bash
EICE_SG=$(aws ec2 create-security-group --vpc-id "$VPC_ID" --group-name notes-eice-sg \
  --description "Instance Connect Endpoint" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id "$APP_SG" \
  --protocol tcp --port 22 --source-group "$EICE_SG"

EICE_ID=$(aws ec2 create-instance-connect-endpoint \
  --subnet-id "$PRIV_A" --security-group-ids "$EICE_SG" \
  --query InstanceConnectEndpoint.InstanceConnectEndpointId --output text)
aws ec2 describe-instance-connect-endpoints --instance-connect-endpoint-ids "$EICE_ID" \
  --query 'InstanceConnectEndpoints[0].State' --output text
```

After some minutes the state is `create-complete`. Then one command makes a temporary key, sends it, and connects:

```bash
# no-run  (interactive)
aws ec2-instance-connect ssh --instance-id "$APP_ID" --connection-type eice --os-user ec2-user
```

With your own key, `ssh` and `scp` work through a tunnel:

```bash
# no-run  (interactive)
ssh -i notes-key.pem ec2-user@"$APP_ID" \
  -o ProxyCommand='aws ec2-instance-connect open-tunnel --instance-id %h'
```

Limits: one endpoint per VPC, 20 connections at a time, one hour per connection. It is meant for admin work; big file copies are slowed down.

## Way 3: the bastion host

A **bastion** (jump host) is a small server in a **public** subnet. You SSH to it, and from there to the private servers. Only this one machine has port 22 open, and only for your address.

```text
You ──22──► bastion (public subnet) ──22──► app server (private subnet)
```

```bash
MY_IP=$(curl -s https://checkip.amazonaws.com)

BASTION_SG=$(aws ec2 create-security-group --vpc-id "$VPC_ID" --group-name notes-bastion-sg \
  --description "Bastion" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id "$BASTION_SG" \
  --protocol tcp --port 22 --cidr "$MY_IP/32"
aws ec2 authorize-security-group-ingress --group-id "$APP_SG" \
  --protocol tcp --port 22 --source-group "$BASTION_SG"

BASTION_ID=$(launch notes-bastion "$PUB_A" "$BASTION_SG" --associate-public-ip-address)
aws ec2 wait instance-running --instance-ids "$BASTION_ID"

BASTION_IP=$(aws ec2 describe-instances --instance-ids "$BASTION_ID" \
  --query 'Reservations[0].Instances[0].PublicIpAddress' --output text)
APP_IP=$(aws ec2 describe-instances --instance-ids "$APP_ID" \
  --query 'Reservations[0].Instances[0].PrivateIpAddress' --output text)
```

Connect with **ProxyJump**. Put this in `~/.ssh/config` with your own addresses:

```text
Host notes-bastion
  HostName 203.0.113.10
  User ec2-user
  IdentityFile ~/.ssh/notes-key.pem

Host notes-app
  HostName 10.20.10.25
  User ec2-user
  IdentityFile ~/.ssh/notes-key.pem
  ProxyJump notes-bastion
```

Then `ssh notes-app` does both hops.

**Two older habits to avoid:**

- **Copying the private key to the bastion.** Whoever breaks into it gets every server.
- **Agent forwarding (`ssh -A`)**, which many tutorials recommend. While you are connected, anyone with root on the bastion can use your key. With ProxyJump the encrypted SSH session goes from your laptop straight to the private server, and the bastion only passes bytes along.

If you must run one: allow only fixed company IPs, patch it often, install nothing else on it, send its logs elsewhere, and turn it off when nobody uses it.

## It doesn't connect: what to check

| Symptom | Look at |
|---|---|
| Session Manager: instance not in the list | Role attached? Way to 443 (NAT or endpoints)? Endpoint SG allows 443 from the server? `enableDnsHostnames` on? |
| `SessionManagerPlugin is not found` | Install the plugin on your laptop |
| SSH: timeout | Security groups, your IP has changed, route to the internet gateway |
| SSH: `Permission denied (publickey)` | Wrong user (`ec2-user` on Amazon Linux, `ubuntu` on Ubuntu) or wrong key |
| SSH: `UNPROTECTED PRIVATE KEY FILE` | `chmod 400 key.pem` |

## Best of all: don't log in

On servers that are replaced automatically, a manual fix is lost at the next replacement. Send logs to CloudWatch, run scripts on many servers with SSM **Run Command**, and change servers by releasing a new image. A shell is for emergencies.

## Clean up

```bash
aws ec2 terminate-instances --instance-ids "$BASTION_ID" "$APP_ID"
aws ec2 wait instance-terminated --instance-ids "$BASTION_ID" "$APP_ID"
aws ec2 delete-key-pair --key-name notes-key
aws ec2 delete-instance-connect-endpoint --instance-connect-endpoint-id "$EICE_ID"
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids $EP_IDS
aws iam remove-role-from-instance-profile \
  --instance-profile-name notes-ec2-ssm --role-name notes-ec2-ssm
aws iam delete-instance-profile --instance-profile-name notes-ec2-ssm
aws iam detach-role-policy --role-name notes-ec2-ssm \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name notes-ec2-ssm
rm -f notes-key.pem ec2-trust.json
```

The endpoints need a few minutes to disappear. When these two commands list nothing, delete the security groups:

```bash
aws ec2 describe-instance-connect-endpoints --query 'InstanceConnectEndpoints[].State'
aws ec2 describe-vpc-endpoints --filters "Name=vpc-id,Values=$VPC_ID" \
  Name=vpc-endpoint-type,Values=Interface --query 'VpcEndpoints[].State'

aws ec2 delete-security-group --group-id "$EP_SG"
aws ec2 delete-security-group --group-id "$APP_SG"
aws ec2 delete-security-group --group-id "$EICE_SG"
aws ec2 delete-security-group --group-id "$BASTION_SG"
```

---

← [VPC peering and Transit Gateway](05-vpc-peering-and-transit-gateway.md) | [Section overview](README.md) · [Quick view](notes.md) | [Scaling EC2: how Auto Scaling works](07-ec2-auto-scaling.md) →
