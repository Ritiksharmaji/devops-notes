# VPC peering and Transit Gateway

> Part of **VPC and networking** (GeeksforGeeks AWS tutorial, section 10). Notes are in my own words.

> **No hourly charge.** VPCs, peering connections and routes are free to create. You pay for data that crosses AZs or Regions. The Transit Gateway commands are **billable** and marked `# no-run`.

## What peering is

Two VPCs can't see each other by default. A **peering connection** joins them, so their resources talk over **private IPs** on AWS's own network. It isn't a server or a VPN, so there is nothing that can become a bottleneck or a single point of failure.

It works between two VPCs of yours, with another AWS account, and between Regions (that traffic is encrypted).

**Typical use:** a shared-tools VPC with monitoring that must reach the production VPC, or a partner's VPC.

## The rules people get wrong

- **The CIDR blocks must not overlap.** Two VPCs with `10.0.0.0/16` can never be peered.
- **It is not transitive.** If A–B and A–C are peered, B still can't reach C through A.

  ```text
  B ──── A ──── C        B → C: no
  ```

- **You can't borrow the other side's gateways.** B can't use A's internet gateway, NAT gateway, VPN or S3 gateway endpoint.
- **Accepting is not enough.** Both sides need **routes**, and security groups must allow the traffic.
- One peering connection per pair of VPCs. A request that nobody accepts expires after 7 days.

## Lab: connect two VPCs

`notes-vpc` (10.20.0.0/16) comes from [topic 2](02-create-a-custom-vpc.md). We make a small second one:

```bash
export AWS_REGION=ap-south-1
VPC_A=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=notes-vpc \
  --query 'Vpcs[0].VpcId' --output text)
RT_A=$(aws ec2 describe-route-tables --filters Name=tag:Name,Values=notes-private \
  --query 'RouteTables[0].RouteTableId' --output text)

VPC_B=$(aws ec2 create-vpc --cidr-block 10.30.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=notes-tools-vpc}]' \
  --query Vpc.VpcId --output text)
aws ec2 wait vpc-available --vpc-ids "$VPC_B"
aws ec2 modify-vpc-attribute --vpc-id "$VPC_B" --enable-dns-hostnames
RT_B=$(aws ec2 describe-route-tables \
  --filters "Name=vpc-id,Values=$VPC_B" Name=association.main,Values=true \
  --query 'RouteTables[0].RouteTableId' --output text)
```

**1. Ask and accept.** Within one account you do both:

```bash
PCX=$(aws ec2 create-vpc-peering-connection --vpc-id "$VPC_A" --peer-vpc-id "$VPC_B" \
  --tag-specifications 'ResourceType=vpc-peering-connection,Tags=[{Key=Name,Value=notes-a-b}]' \
  --query VpcPeeringConnection.VpcPeeringConnectionId --output text)
aws ec2 wait vpc-peering-connection-exists --vpc-peering-connection-ids "$PCX"
aws ec2 accept-vpc-peering-connection --vpc-peering-connection-id "$PCX"
```

For another account add `--peer-owner-id`, for another Region `--peer-region`. The other owner runs the accept command there.

**2. Routes on both sides.** Each side points to the **other** side's range:

```bash
aws ec2 create-route --route-table-id "$RT_A" \
  --destination-cidr-block 10.30.0.0/16 --vpc-peering-connection-id "$PCX"
aws ec2 create-route --route-table-id "$RT_B" \
  --destination-cidr-block 10.20.0.0/16 --vpc-peering-connection-id "$PCX"
```

Every subnet that should use the peering needs the route in **its** route table.

**3. Let the traffic in.** In the same Region you can name the other VPC's security group. Across Regions use its CIDR.

```bash
SG_A=$(aws ec2 create-security-group --vpc-id "$VPC_A" --group-name notes-metrics-sg \
  --description "App metrics port" --query GroupId --output text)
SG_B=$(aws ec2 create-security-group --vpc-id "$VPC_B" --group-name notes-monitor-sg \
  --description "Monitoring server" --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id "$SG_A" \
  --protocol tcp --port 9100 --source-group "$SG_B"
```

**4. DNS (optional).** So that the public DNS name of an instance on the other side resolves to its **private** IP:

```bash
aws ec2 modify-vpc-peering-connection-options --vpc-peering-connection-id "$PCX" \
  --requester-peering-connection-options AllowDnsResolutionFromRemoteVpc=true \
  --accepter-peering-connection-options AllowDnsResolutionFromRemoteVpc=true
```

**5. Check:**

```bash
aws ec2 describe-vpc-peering-connections --vpc-peering-connection-ids "$PCX" \
  --query 'VpcPeeringConnections[0].Status.Code' --output text
```

`active` means the link is up. It does **not** mean your routes and security groups are right.

**Console path:** VPC → Peering connections → Create, then Actions → Accept request, then edit the route tables.

## When peering becomes a mess: Transit Gateway

Because peering isn't transitive, connecting everything to everything needs n × (n − 1) / 2 links:

| VPCs | Peering links |
|---|---|
| 3 | 3 |
| 5 | 10 |
| 10 | 45 |
| 20 | 190 |

A **Transit Gateway (TGW)** is a router in the middle. Each VPC has **one** attachment to it:

```text
   VPC A   VPC B   VPC C
      \      |      /
       Transit Gateway ──── VPN / Direct Connect to the office
```

| | **VPC peering** | **Transit Gateway** |
|---|---|---|
| Shape | One-to-one | Hub in the middle |
| Transitive | No | Yes |
| VPN and Direct Connect for all VPCs | No | Yes |
| Separate groups (prod can't see dev) | By which links you make | With TGW route tables |
| Charge | Only data transfer (free inside one AZ) | Per attachment per hour, plus per GB |
| Reference security groups of the other side | Yes, same Region | Yes, same Region, if you turn it on |
| Choose it for | A few VPCs | Many VPCs, or a company network |

```bash
# no-run  (billable per attachment per hour)
TGW=$(aws ec2 create-transit-gateway --description notes-hub \
  --query TransitGateway.TransitGatewayId --output text)
aws ec2 create-transit-gateway-vpc-attachment --transit-gateway-id "$TGW" \
  --vpc-id "$VPC_A" --subnet-ids "$PRIV_A" "$PRIV_B"
aws ec2 create-route --route-table-id "$RT_A" \
  --destination-cidr-block 10.0.0.0/8 --transit-gateway-id "$TGW"
```

CIDR ranges should still not overlap: a router can't choose between two equal networks.

## Do you need the whole network?

Often another team needs only **one service**, not your whole VPC:

- **PrivateLink:** you publish one service behind a load balancer, and they get an interface endpoint for it. Overlapping CIDRs are fine.
- **VPC sharing:** several accounts use subnets of one VPC (through AWS RAM), so there is nothing to connect.

## Common mistakes

- **A route on one side only.** The request arrives but the answer has no way back: a timeout.
- **Changing the wrong route table.** Check which one the subnet really uses.
- **Expecting a chain A–B–C to work.**
- **Planning IP ranges after the fact.** Keep a small list of all VPC ranges from day one.

## Clean up

```bash
aws ec2 delete-route --route-table-id "$RT_A" --destination-cidr-block 10.30.0.0/16
aws ec2 delete-security-group --group-id "$SG_A"
aws ec2 delete-security-group --group-id "$SG_B"
aws ec2 delete-vpc-peering-connection --vpc-peering-connection-id "$PCX"
aws ec2 wait vpc-peering-connection-deleted --vpc-peering-connection-ids "$PCX"
aws ec2 delete-vpc --vpc-id "$VPC_B"
```

---

← [Security in a VPC: security groups and network ACLs](04-security-in-a-vpc.md) | [Section overview](README.md) · [Quick view](notes.md) | [Bastion hosts and reaching a private EC2 instance](06-bastion-and-private-access.md) →
