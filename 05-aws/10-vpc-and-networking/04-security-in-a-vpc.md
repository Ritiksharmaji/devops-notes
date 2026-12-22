# Security in a VPC: security groups and network ACLs

> Part of **VPC and networking** (GeeksforGeeks AWS tutorial, section 10). Notes are in my own words.

> **Free lab.** Security groups and network ACLs have no charge. It uses `notes-vpc` from [topic 2](02-create-a-custom-vpc.md).

## Layers, not one wall

| Layer | Question it answers |
|---|---|
| **VPC Block Public Access** | Is internet access allowed in this account at all? |
| **Route table** | Is there a path? |
| **Network ACL** | May this traffic enter or leave the **subnet**? |
| **Security group** | May this traffic reach this **resource**? |
| **IAM** | May this person or app call the AWS API? |
| **TLS and the app's own login** | Is the data encrypted, and who is the user? |

Traffic has to pass all of them. The two you set all the time are security groups and, less often, network ACLs.

## Security group vs network ACL

| | **Security group (SG)** | **Network ACL (NACL)** |
|---|---|---|
| Protects | A resource (really its ENI) | A whole subnet |
| Memory | **Stateful**: replies are allowed by themselves | **Stateless**: you must allow replies too |
| Rules | Allow only | Allow **and deny** |
| Order | All rules are checked together | Lowest number first, first match wins |
| Source can be | CIDR, prefix list, **another security group** | CIDR only |
| New one you create | No inbound, all outbound | Denies everything |
| The VPC's default one | Allows inbound from itself, all outbound | Allows everything |
| How many | Up to 5 per ENI by default | Exactly 1 per subnet |
| Default rule limit | 60 inbound + 60 outbound | 20 inbound + 20 outbound |
| Traffic inside the same subnet | Checked | Not checked |

**Which one do I use?** Do nearly everything with security groups. Leave the default NACL as it is, and add NACL rules for what an SG can't do: **deny** a bad IP range, or put a second fence around a sensitive subnet.

## Security groups that point to each other

The best habit: allow the **group**, not the IP. Servers come and go, but the group stays.

```text
Internet ──443──► [notes-alb-sg] ──8080──► [notes-app-sg] ──5432──► [notes-db-sg]
```

```bash
export AWS_REGION=ap-south-1
VPC_ID=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=notes-vpc \
  --query 'Vpcs[0].VpcId' --output text)

new_sg() {   # name, description
  aws ec2 create-security-group --vpc-id "$VPC_ID" \
    --group-name "$1" --description "$2" --query GroupId --output text
}
ALB_SG=$(new_sg notes-alb-sg "Public load balancer")
APP_SG=$(new_sg notes-app-sg "App servers")
DB_SG=$(new_sg notes-db-sg "Database")

# the world may use HTTPS on the load balancer
aws ec2 authorize-security-group-ingress --group-id "$ALB_SG" \
  --protocol tcp --port 443 --cidr 0.0.0.0/0
# only the load balancer may reach the app
aws ec2 authorize-security-group-ingress --group-id "$APP_SG" \
  --protocol tcp --port 8080 --source-group "$ALB_SG"
# only the app may reach the database
aws ec2 authorize-security-group-ingress --group-id "$DB_SG" \
  --protocol tcp --port 5432 --source-group "$APP_SG"
```

Someone who finds the database's address still can't connect: their machine is not in `notes-app-sg`.

**Stateful** means: when the app opens a connection to the database, the answer comes back without any rule for it. You think only about who **starts** the connection.

### Outbound rules

A new group allows all outbound traffic. Often that is fine. For a database you can remove it:

```bash
aws ec2 revoke-security-group-egress --group-id "$DB_SG" \
  --ip-permissions 'IpProtocol=-1,IpRanges=[{CidrIp=0.0.0.0/0}]'
```

### Look for open doors

```bash
aws ec2 describe-security-group-rules \
  --filters "Name=group-id,Values=$ALB_SG,$APP_SG,$DB_SG" \
  --query 'SecurityGroupRules[?!IsEgress].[GroupId,FromPort,ToPort,CidrIpv4,ReferencedGroupInfo.GroupId]' \
  --output table
```

**Never open 22 (SSH) or 3389 (RDP) to `0.0.0.0/0`.** Bots find such a server very quickly. Better: don't open them at all, see [bastion hosts and private access](06-bastion-and-private-access.md).

## Network ACLs

Rules have numbers. AWS reads from the lowest; the first match decides, and the rest is ignored. The last rule, `*`, denies everything.

### Block one bad range

The default NACL allows everything with rule 100. A deny with a **lower** number comes first:

```bash
NACL_ID=$(aws ec2 describe-network-acls \
  --filters "Name=vpc-id,Values=$VPC_ID" Name=default,Values=true \
  --query 'NetworkAcls[0].NetworkAclId' --output text)

aws ec2 create-network-acl-entry --network-acl-id "$NACL_ID" \
  --ingress --rule-number 50 --protocol=-1 --rule-action deny \
  --cidr-block 203.0.113.0/24
```

(`--protocol=-1` means all protocols. The `=` stops the CLI from reading `-1` as an option.)

This only sees the address that arrives at the subnet. If your site is behind CloudFront or a proxy, block visitors with AWS WAF instead.

### Your own NACL: remember the way back

A client connects **to** port 443 but **from** a random high port, called an **ephemeral port**. A NACL doesn't remember the connection, so you must allow the reply. For a public subnet with a load balancer in front of private servers:

| Direction | Rule | Port | Source / destination | Action | Why |
|---|---|---|---|---|---|
| In | 100 | 443 | `0.0.0.0/0` | Allow | Visitors |
| In | 110 | 1024–65535 | `10.20.0.0/16` | Allow | **Replies** from the app servers |
| Out | 100 | 1024–65535 | `0.0.0.0/0` | Allow | **Replies** to visitors |
| Out | 110 | 8080 | `10.20.0.0/16` | Allow | Requests to the app servers |

Linux clients usually use ports 32768–61000, Windows 49152–65535, and NAT gateways and load balancers 1024–65535. So `1024–65535` is the safe choice.

```bash
MY_ACL=$(aws ec2 create-network-acl --vpc-id "$VPC_ID" \
  --tag-specifications 'ResourceType=network-acl,Tags=[{Key=Name,Value=notes-public-acl}]' \
  --query NetworkAcl.NetworkAclId --output text)

allow() {   # direction, rule number, from port, to port, CIDR
  aws ec2 create-network-acl-entry --network-acl-id "$MY_ACL" "$1" \
    --rule-number "$2" --protocol tcp --port-range "From=$3,To=$4" \
    --cidr-block "$5" --rule-action allow
}
allow --ingress 100 443 443 0.0.0.0/0
allow --ingress 110 1024 65535 10.20.0.0/16
allow --egress 100 1024 65535 0.0.0.0/0
allow --egress 110 8080 8080 10.20.0.0/16
```

It does nothing until a subnet uses it. You swap it in with `aws ec2 replace-network-acl-association`. I leave it unattached here: it would also block a zonal NAT gateway in that subnet, which needs more rules.

## VPC Block Public Access

A switch for the whole account in a Region. It wins over every route table and security group:

| Mode | Effect |
|---|---|
| `off` | Default |
| `block-ingress` | No connections from the internet. Going out through NAT or an egress-only gateway still works |
| `block-bidirectional` | No internet in either direction |

```bash
# no-run  (changes the whole Region of the account; it takes public sites offline)
aws ec2 modify-vpc-block-public-access-options --internet-gateway-block-mode block-ingress
```

You can add **exclusions** for single VPCs or subnets. It suits accounts that should never have anything public, such as a data or internal-tools account.

## Is it the SG or the NACL?

| Symptom | Likely cause |
|---|---|
| **Timeout** | A firewall drops the packet (SG or NACL), or there is no route |
| **Connection refused** | The network is fine; nothing listens on that port |
| Flow log: `REJECT` inbound | SG or NACL blocks the request |
| Flow log: inbound `ACCEPT`, outbound `REJECT` | **NACL** blocks the reply (ephemeral ports) |

## More good habits

- Load balancers in public subnets, apps and databases in private ones.
- One SG per role (alb, app, db), not one shared "allow-all" group. Give rules a description.
- Don't use the VPC's **default** security group; remove its rules.
- Turn on [flow logs](03-vpc-components.md). GuardDuty can look for attacks for you.

## Common mistakes

- **Allowing the VPC's whole CIDR to the database** when only the app needs it.
- **Trying to deny with a security group.** It can't. No matching allow rule = blocked.
- **A new NACL without ephemeral ports.** Everything times out.
- **Editing a NACL when an SG would do.** It affects every server in the subnet.

## Clean up

Delete the groups in reverse order, because a group that another group mentions can't be deleted:

```bash
aws ec2 delete-network-acl-entry --network-acl-id "$NACL_ID" --ingress --rule-number 50
aws ec2 delete-network-acl --network-acl-id "$MY_ACL"
aws ec2 delete-security-group --group-id "$DB_SG"
aws ec2 delete-security-group --group-id "$APP_SG"
aws ec2 delete-security-group --group-id "$ALB_SG"
```

---

← [VPC networking components](03-vpc-components.md) | [Section overview](README.md) · [Quick view](notes.md) | [VPC peering and Transit Gateway](05-vpc-peering-and-transit-gateway.md) →
