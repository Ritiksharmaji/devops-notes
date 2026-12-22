# Creating a custom VPC

> Part of **VPC and networking** (GeeksforGeeks AWS tutorial, section 10). Notes are in my own words.

> **Billable lab.** The NAT gateway costs money for every hour it exists, plus every GB it handles, even when idle. The rest is free. Do the [clean up](#clean-up) the same day.

## What we build

```text
VPC notes-vpc 10.20.0.0/16
│
├── notes-public-a   10.20.0.0/24    ap-south-1a  ┐ route table notes-public
├── notes-public-b   10.20.1.0/24    ap-south-1b  ┘   0.0.0.0/0 → internet gateway
│
├── notes-private-a  10.20.10.0/24   ap-south-1a  ┐ route table notes-private
└── notes-private-b  10.20.11.0/24   ap-south-1b  ┘   0.0.0.0/0 → NAT gateway
```

The later labs in this section use this VPC and find it by its `Name` tag.

## Step 1: the VPC

```bash
export AWS_REGION=ap-south-1

VPC_ID=$(aws ec2 create-vpc \
  --cidr-block 10.20.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=notes-vpc}]' \
  --query Vpc.VpcId --output text)

aws ec2 wait vpc-available --vpc-ids "$VPC_ID"
aws ec2 modify-vpc-attribute --vpc-id "$VPC_ID" --enable-dns-hostnames
```

`enableDnsSupport` is on by default, but `enableDnsHostnames` is **off** in a VPC you make yourself. Private hosted zones and private DNS for interface endpoints need both.

## Step 2: four subnets

```bash
new_subnet() {   # name, CIDR, AZ
  aws ec2 create-subnet --vpc-id "$VPC_ID" \
    --cidr-block "$2" --availability-zone "$3" \
    --tag-specifications "ResourceType=subnet,Tags=[{Key=Name,Value=$1}]" \
    --query Subnet.SubnetId --output text
}

PUB_A=$(new_subnet notes-public-a 10.20.0.0/24 ap-south-1a)
PUB_B=$(new_subnet notes-public-b 10.20.1.0/24 ap-south-1b)
PRIV_A=$(new_subnet notes-private-a 10.20.10.0/24 ap-south-1a)
PRIV_B=$(new_subnet notes-private-b 10.20.11.0/24 ap-south-1b)
```

Many guides switch on "auto-assign public IPv4" for the public subnets. I leave it off: then a server is public only when you ask for it. Load balancers get their public addresses anyway.

## Step 3: internet gateway and public route table

```bash
IGW_ID=$(aws ec2 create-internet-gateway \
  --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=notes-igw}]' \
  --query InternetGateway.InternetGatewayId --output text)
aws ec2 attach-internet-gateway --internet-gateway-id "$IGW_ID" --vpc-id "$VPC_ID"

PUB_RT=$(aws ec2 create-route-table --vpc-id "$VPC_ID" \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=notes-public}]' \
  --query RouteTable.RouteTableId --output text)
aws ec2 create-route --route-table-id "$PUB_RT" \
  --destination-cidr-block 0.0.0.0/0 --gateway-id "$IGW_ID"

aws ec2 associate-route-table --route-table-id "$PUB_RT" --subnet-id "$PUB_A"
aws ec2 associate-route-table --route-table-id "$PUB_RT" --subnet-id "$PUB_B"
```

## Step 4: private route table

```bash
PRIV_RT=$(aws ec2 create-route-table --vpc-id "$VPC_ID" \
  --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=notes-private}]' \
  --query RouteTable.RouteTableId --output text)

aws ec2 associate-route-table --route-table-id "$PRIV_RT" --subnet-id "$PRIV_A"
aws ec2 associate-route-table --route-table-id "$PRIV_RT" --subnet-id "$PRIV_B"
```

A subnet without its own association uses the VPC's **main** route table. Keep the main table without an internet route, so a forgotten subnet is private.

## Step 5: NAT gateway

A **NAT gateway** lets private servers start connections **out** (package updates, a payment API) while nobody outside can start one **in**. Since November 2025 there are two kinds:

| | **Regional** (newer) | **Zonal** (classic, still the CLI default) |
|---|---|---|
| Works in | All AZs where you have network interfaces; it grows and shrinks by itself | One AZ |
| Needs a public subnet | No | Yes |
| High availability | Built in | You make one per AZ |
| Private route tables | One can serve all AZs | One per AZ, each to its own NAT |
| Elastic IPs | Handled by AWS (automatic mode) or yours (manual mode) | You allocate them |
| Hourly charge | **Per AZ** it is active in | Per gateway |
| Private NAT (to other private networks) | Not supported | Supported |

AWS now suggests the regional one, except for private NAT. It needs the internet gateway from step 3, but no public subnet:

```bash
NAT_ID=$(aws ec2 create-nat-gateway \
  --vpc-id "$VPC_ID" --availability-mode regional \
  --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=notes-nat}]' \
  --query NatGateway.NatGatewayId --output text)

aws ec2 wait nat-gateway-available --nat-gateway-ids "$NAT_ID"
aws ec2 create-route --route-table-id "$PRIV_RT" \
  --destination-cidr-block 0.0.0.0/0 --nat-gateway-id "$NAT_ID"
```

This lab was not run in a real account, and the VPC is still empty here. If the `wait` command times out, check the state in the console and run it again.

When your first server appears in a **new** AZ, the regional gateway can take up to 60 minutes to expand there. Until then the traffic crosses to another AZ, so it still works.

### The zonal way

You will meet this in most existing accounts. Use it **instead of** step 5, not together with it:

```bash
# no-run  (alternative to the regional gateway; repeat per AZ for high availability)
EIP_ID=$(aws ec2 allocate-address --domain vpc --query AllocationId --output text)
NAT_ID=$(aws ec2 create-nat-gateway --subnet-id "$PUB_A" --allocation-id "$EIP_ID" \
  --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=notes-nat}]' \
  --query NatGateway.NatGatewayId --output text)
```

It goes in the **public** subnet. For full high availability you need a NAT gateway in each AZ and a separate private route table for each. One shared zonal NAT is cheaper, but if its AZ fails, the other AZ loses internet too.

**Cheaper choices:** S3 and DynamoDB don't need NAT if you add a free [gateway endpoint](03-vpc-components.md). And a subnet that never needs the internet needs no NAT at all.

## Step 6: check

```bash
aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" \
  --query 'Subnets[].[Tags[0].Value,AvailabilityZone,CidrBlock,AvailableIpAddressCount]' --output table

aws ec2 describe-route-tables --filters "Name=vpc-id,Values=$VPC_ID" \
  --query 'RouteTables[].{Name:Tags[0].Value,Routes:Routes[].[DestinationCidrBlock,GatewayId,NatGatewayId]}'
```

The first output looks like this (example):

```text
|  notes-public-a  |  ap-south-1a |  10.20.0.0/24  |  251  |
|  notes-public-b  |  ap-south-1b |  10.20.1.0/24  |  251  |
|  notes-private-a |  ap-south-1a |  10.20.10.0/24 |  251  |
|  notes-private-b |  ap-south-1b |  10.20.11.0/24 |  251  |
```

In the route tables, look for `0.0.0.0/0` with an `igw-…` target in `notes-public` and a `nat-…` target in `notes-private`.

## How a route is chosen

If several routes match, the **most specific** one wins (longest prefix). With `10.20.0.0/16 → local` and `0.0.0.0/0 → nat`, a packet to `10.20.11.5` stays inside, and a packet to `8.8.8.8` goes to the NAT.

## In the console

VPC → **Create VPC** → **VPC and more**. It draws a preview and makes subnets, route tables, the internet gateway and NAT for you. Good for a quick start. For real projects write it as code, see [CloudFormation](10-cloudformation.md).

## Common mistakes

- **Making an internet gateway but no route to it.** Nothing works until the route table has `0.0.0.0/0`.
- **A zonal NAT gateway in a private subnet.** It has no way out itself.
- **Forgetting the NAT gateway** after a lab. It is a classic surprise on the bill.
- **Leaving Elastic IPs behind** after deleting a zonal NAT. Idle addresses are charged too.

## Clean up

Keep the VPC if you go on with the next topics, but delete at least the **NAT gateway**; the other labs here don't need it unless they say so. This block looks the ids up again, so it also works in a new terminal:

```bash
export AWS_REGION=ap-south-1
VPC_ID=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=notes-vpc \
  --query 'Vpcs[0].VpcId' --output text)

# 1. the part that costs money
NAT_ID=$(aws ec2 describe-nat-gateways \
  --filter "Name=vpc-id,Values=$VPC_ID" Name=state,Values=available \
  --query 'NatGateways[0].NatGatewayId' --output text)
aws ec2 delete-nat-gateway --nat-gateway-id "$NAT_ID"
aws ec2 wait nat-gateway-deleted --nat-gateway-ids "$NAT_ID"
PRIV_RT=$(aws ec2 describe-route-tables --filters Name=tag:Name,Values=notes-private \
  --query 'RouteTables[0].RouteTableId' --output text)
aws ec2 delete-route --route-table-id "$PRIV_RT" --destination-cidr-block 0.0.0.0/0
```

```bash
# 2. everything else (only when you are done with the whole section)
for s in $(aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" \
    --query 'Subnets[].SubnetId' --output text); do
  aws ec2 delete-subnet --subnet-id "$s"
done
for r in $(aws ec2 describe-route-tables \
    --filters "Name=vpc-id,Values=$VPC_ID" 'Name=tag:Name,Values=notes-*' \
    --query 'RouteTables[].RouteTableId' --output text); do
  aws ec2 delete-route-table --route-table-id "$r"
done
IGW_ID=$(aws ec2 describe-internet-gateways --filters "Name=attachment.vpc-id,Values=$VPC_ID" \
  --query 'InternetGateways[0].InternetGatewayId' --output text)
aws ec2 detach-internet-gateway --internet-gateway-id "$IGW_ID" --vpc-id "$VPC_ID"
aws ec2 delete-internet-gateway --internet-gateway-id "$IGW_ID"
aws ec2 delete-vpc --vpc-id "$VPC_ID"
```

If you used a zonal NAT, also run `aws ec2 release-address --allocation-id <eipalloc-…>`.

`DependencyViolation` means something still lives in the VPC. This shows what:

```bash
aws ec2 describe-network-interfaces --filters "Name=vpc-id,Values=$VPC_ID" \
  --query 'NetworkInterfaces[].[NetworkInterfaceId,Description,Status]' --output table
```

---

← [What is a VPC?](01-what-is-a-vpc.md) | [Section overview](README.md) · [Quick view](notes.md) | [VPC networking components](03-vpc-components.md) →
