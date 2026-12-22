# VPC networking components

> Part of **VPC and networking** (GeeksforGeeks AWS tutorial, section 10). Notes are in my own words.

> **Mostly free lab.** It uses `notes-vpc` from [topic 2](02-create-a-custom-vpc.md) (no NAT gateway needed). The Elastic IP and the flow log's data in CloudWatch are billable, so do the clean up.

## All the parts on one page

| Part | What it does |
|---|---|
| **Subnet** | A slice of the VPC's IP range, in one AZ |
| **Route table** | Says where traffic goes next, by destination |
| **Internet gateway (IGW)** | Connects the VPC to the internet, both directions |
| **Egress-only internet gateway** | The same for IPv6, but only connections from inside |
| **NAT gateway** | Lets private IPv4 servers go out, hides them from outside |
| **ENI** | A virtual network card |
| **Elastic IP** | A public IPv4 address that stays yours |
| **VPC endpoint** | A private way to an AWS service, without the internet |
| **Security group / network ACL** | Firewalls, see [topic 4](04-security-in-a-vpc.md) |
| **Flow logs** | A record of the connections |
| **Peering / Transit Gateway** | Connect VPCs, see [topic 5](05-vpc-peering-and-transit-gateway.md) |
| **Site-to-Site VPN** | Encrypted tunnel to your office over the internet |
| **Direct Connect** | A private physical line to your office or data centre |

The IGW, NAT and route tables are explained with commands in [topic 2](02-create-a-custom-vpc.md).

## ENI: the network card

An **Elastic Network Interface** holds the network identity of a server: a private IP (or several), maybe a public one, a MAC address and its **security groups**. Every EC2 instance has a primary ENI that you can't detach. You can add more, or move a second one to another instance in the same AZ.

You will mostly meet ENIs because **AWS services create them in your subnets**: load balancers, RDS, Fargate tasks, Lambda in a VPC, NAT gateways and interface endpoints. That is why:

- those services use up your subnet's IP addresses,
- a security group or subnet sometimes "can't be deleted": some ENI still uses it.

## Public IPv4 and Elastic IP

| | Auto-assigned public IP | Elastic IP |
|---|---|---|
| Survives stop/start of the instance | No, you get a new one | Yes |
| Can move to another instance | No | Yes |
| Charged | Yes, while in use | Yes, in use **and** idle |

AWS charges by the hour for **every** public IPv4 address, whether it's used or idle, and the price is the same. The [VPC pricing page](https://aws.amazon.com/vpc/pricing/) used $0.005 per address per hour in its example (December 2026), about $3.60 for a 30-day month. That includes the addresses of internet-facing load balancers and NAT gateways.

So give public addresses to the load balancer only, and keep servers private.

```bash
export AWS_REGION=ap-south-1
EIP_ID=$(aws ec2 allocate-address --domain vpc \
  --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=Name,Value=notes-eip}]' \
  --query AllocationId --output text)

# find addresses you pay for but don't use
aws ec2 describe-addresses \
  --query 'Addresses[?AssociationId==null].[PublicIp,AllocationId]' --output table

aws ec2 release-address --allocation-id "$EIP_ID"
```

## VPC endpoints

S3, Secrets Manager, ECR and other AWS APIs have public addresses. A private server would need a NAT gateway to call them. An **endpoint** gives a private path instead.

| | **Gateway endpoint** | **Interface endpoint** (PrivateLink) |
|---|---|---|
| Works for | **S3 and DynamoDB only** | Most AWS services, partner services, your own services |
| How | A route in your route table | An ENI with a private IP in your subnet |
| Cost | **No charge** | Per hour for each AZ, plus per GB |
| Security group | No | Yes, must allow 443 from your servers |
| Reachable from a peered VPC or office | No | Yes |

**Rule of thumb:** always add the S3 gateway endpoint to a VPC with private subnets. It is free, and it takes S3 traffic (ECR image layers too) off the NAT gateway's per-GB bill. Interface endpoints pay off when you need privacy or have a lot of traffic; ten of them in three AZs can cost more than a NAT gateway.

```bash
VPC_ID=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=notes-vpc \
  --query 'Vpcs[0].VpcId' --output text)
PRIV_RT=$(aws ec2 describe-route-tables --filters Name=tag:Name,Values=notes-private \
  --query 'RouteTables[0].RouteTableId' --output text)

S3_EP=$(aws ec2 create-vpc-endpoint \
  --vpc-id "$VPC_ID" --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.ap-south-1.s3 \
  --route-table-ids "$PRIV_RT" \
  --tag-specifications 'ResourceType=vpc-endpoint,Tags=[{Key=Name,Value=notes-s3}]' \
  --query VpcEndpoint.VpcEndpointId --output text)
```

The route table now has a line with a **prefix list** (`pl-…`, the IP ranges of S3 in this Region) as destination and `vpce-…` as target. Your app needs no change.

An interface endpoint is made with `--vpc-endpoint-type Interface`, subnets, a security group and `--private-dns-enabled`. Private DNS makes the normal name (`secretsmanager.ap-south-1.amazonaws.com`) resolve to the private IP. There is a full example in [bastion hosts and private access](06-bastion-and-private-access.md).

You can attach an **endpoint policy** to limit what may pass, for example only your own buckets. IAM and bucket policies still apply as well.

## Flow logs

**VPC Flow Logs** record who talked to whom: addresses, ports, bytes, and `ACCEPT` or `REJECT`. They do **not** contain the data itself. You can turn them on for a VPC, a subnet or one ENI, and send them to CloudWatch Logs, S3 or Amazon Data Firehose.

First a role that lets the flow logs service write to CloudWatch Logs:

```bash
cat > flow-trust.json <<'EOT'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "vpc-flow-logs.amazonaws.com" },
    "Action": "sts:AssumeRole",
    "Condition": {
      "StringEquals": { "aws:SourceAccount": "111122223333" },
      "ArnLike": { "aws:SourceArn": "arn:aws:ec2:ap-south-1:111122223333:vpc-flow-log/*" }
    }
  }]
}
EOT
cat > flow-policy.json <<'EOT'
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "logs:CreateLogGroup",
      "logs:CreateLogStream",
      "logs:PutLogEvents",
      "logs:DescribeLogGroups",
      "logs:DescribeLogStreams"
    ],
    "Resource": "*"
  }]
}
EOT
ROLE_ARN=$(aws iam create-role --role-name notes-flow-logs \
  --assume-role-policy-document file://flow-trust.json --query Role.Arn --output text)
aws iam put-role-policy --role-name notes-flow-logs \
  --policy-name write-logs --policy-document file://flow-policy.json
```

Then the log group (with a limit on how long data is kept) and the flow log:

```bash
aws logs create-log-group --log-group-name /notes/vpc-flow
aws logs put-retention-policy --log-group-name /notes/vpc-flow --retention-in-days 7

FLOW_ID=$(aws ec2 create-flow-logs \
  --resource-type VPC --resource-ids "$VPC_ID" \
  --traffic-type REJECT \
  --log-destination-type cloud-watch-logs \
  --log-group-name /notes/vpc-flow \
  --deliver-logs-permission-arn "$ROLE_ARN" \
  --query 'FlowLogIds[0]' --output text)

aws logs tail /notes/vpc-flow --since 30m
```

`REJECT` keeps the volume small and shows what your firewalls stopped. Use `ALL` when you must see everything.

A line in the default format looks like this (example):

```text
2 111122223333 eni-0a1b2c3d4e5f67890 198.51.100.7 10.20.0.15 49152 22 6 3 180 1766400000 1766400060 REJECT OK
```

Read it as: version, account, ENI, **source IP, destination IP, source port, destination port**, protocol (6 = TCP), packets, bytes, start, end, **action**, log status. So here someone at `198.51.100.7` tried SSH and was refused.

Good to know:

- Not live: it takes some minutes before data appears.
- Traffic to the Amazon DNS server and to instance metadata (`169.254.169.254`) is not logged.
- You can't edit a flow log. Delete it and make a new one.
- For large volumes, S3 is usually the cheaper target, and you query it with Athena.
- `ACCEPT` going in but `REJECT` going back points to a **network ACL**, because security groups allow replies by themselves.

There is also **Reachability Analyzer** (`create-network-insights-path`): it checks your configuration and tells which rule blocks the path. It costs money per analysis.

## DNS inside a VPC

Every VPC has a DNS server at the VPC's base address plus two (`10.20.0.2` for `10.20.0.0/16`), also reachable at `169.254.169.253`. It resolves public names, private names of instances and your Route 53 private hosted zones.

## Common mistakes

- **Paying NAT per-GB prices for S3 traffic** because nobody added the gateway endpoint.
- **An interface endpoint whose security group blocks 443.** Calls hang until they time out.
- **Private DNS that doesn't work** because `enableDnsHostnames` is off.
- **Flow logs without a retention time.** CloudWatch keeps them forever by default.

## Clean up

```bash
aws ec2 delete-flow-logs --flow-log-ids "$FLOW_ID"
aws logs delete-log-group --log-group-name /notes/vpc-flow
aws iam delete-role-policy --role-name notes-flow-logs --policy-name write-logs
aws iam delete-role --role-name notes-flow-logs
aws ec2 delete-vpc-endpoints --vpc-endpoint-ids "$S3_EP"
rm -f flow-trust.json flow-policy.json
```

---

← [Creating a custom VPC](02-create-a-custom-vpc.md) | [Section overview](README.md) · [Quick view](notes.md) | [Security in a VPC: security groups and network ACLs](04-security-in-a-vpc.md) →
