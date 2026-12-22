# VPC and networking — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [What is a VPC](01-what-is-a-vpc.md) | Your private network in one Region; subnets live in one AZ |
| 2 | [Custom VPC](02-create-a-custom-vpc.md) | Public subnet → internet gateway, private subnet → NAT gateway |
| 3 | [Components](03-vpc-components.md) | ENI, Elastic IP, endpoints, flow logs |
| 4 | [Security](04-security-in-a-vpc.md) | Security group: stateful, per resource. NACL: stateless, per subnet |
| 5 | [Peering and TGW](05-vpc-peering-and-transit-gateway.md) | Peering for a few VPCs, Transit Gateway for many |
| 6 | [Private access](06-bastion-and-private-access.md) | Session Manager first, then EICE, then a bastion |
| 7 | [Auto Scaling](07-ec2-auto-scaling.md) | Template + group + policy; it also replaces broken servers |
| 8 | [Create an ASG](08-create-an-auto-scaling-group.md) | Target tracking at 50 % CPU, release by instance refresh |
| 9 | [Lightsail](09-lightsail.md) | A simple server at a fixed monthly price |
| 10 | [CloudFormation](10-cloudformation.md) | Infrastructure as a YAML file |
| 11 | [DNS basics](11-dns-basics.md) | Root → TLD → authoritative server; TTL is the cache time |
| 12 | [Route 53](12-route-53.md) | DNS, routing policies, health checks |
| 13 | [Load balancers](13-load-balancers.md) | ALB for HTTP, NLB for TCP/UDP, GWLB for firewalls |
| 14 | [Create an ALB](14-create-an-alb.md) | Target group → load balancer → HTTPS listener → alias record |

## The whole picture

```text
User ──► Route 53 (alias) ──► ALB  [public subnets, SG: 443 from all]
                               │
                               ▼
                       Auto Scaling group  [private subnets, SG: 8080 from ALB's SG]
                               │                    │
                               ▼                    └──► NAT ──► internet (outgoing only)
                          RDS database  [isolated subnets, SG: 5432 from app's SG]
```

## Cheat sheet

```bash
# no-run  (templates)
# look around
aws ec2 describe-vpcs --query 'Vpcs[].[VpcId,CidrBlock,IsDefault]' --output table
aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC_ID --output table
aws ec2 describe-route-tables --filters Name=vpc-id,Values=$VPC_ID
aws ec2 describe-network-interfaces --filters Name=vpc-id,Values=$VPC_ID   # what is still inside?

# build
aws ec2 create-vpc --cidr-block 10.20.0.0/16
aws ec2 create-nat-gateway --vpc-id $VPC_ID --availability-mode regional
aws ec2 create-route --route-table-id $RT --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW
aws ec2 create-vpc-endpoint --vpc-id $VPC_ID --vpc-endpoint-type Gateway \
  --service-name com.amazonaws.ap-south-1.s3 --route-table-ids $RT
aws ec2 authorize-security-group-ingress --group-id $APP_SG \
  --protocol tcp --port 8080 --source-group $ALB_SG

# get in without SSH ports
aws ssm start-session --target $INSTANCE_ID
aws ec2-instance-connect ssh --instance-id $INSTANCE_ID --connection-type eice

# Auto Scaling: why did it (not) start?
aws autoscaling describe-scaling-activities --auto-scaling-group-name $ASG
aws autoscaling start-instance-refresh --auto-scaling-group-name $ASG

# load balancer: why unhealthy?
aws elbv2 describe-target-health --target-group-arn $TG

# CloudFormation
aws cloudformation deploy --stack-name app --template-file app.yaml
aws cloudformation describe-stack-events --stack-name app
aws cloudformation detect-stack-drift --stack-name app

# DNS
dig +short shop.example.com
dig +trace shop.example.com
```

## CIDR

| | Addresses | Usable in AWS |
|---|---|---|
| `/16` | 65,536 | biggest VPC or subnet |
| `/24` | 256 | 251 |
| `/27` | 32 | 27 (smallest advised for an ALB) |
| `/28` | 16 | 11 (smallest subnet) |

AWS keeps **5** addresses in each subnet.

## Which one when

| Question | Answer |
|---|---|
| Private server needs the internet | NAT gateway (regional is simplest) |
| Private server needs S3 or DynamoDB | **Gateway endpoint**, no charge |
| Private server needs another AWS API, no internet | Interface endpoint |
| IPv6, outgoing only | Egress-only internet gateway |
| Connect 2–3 VPCs | Peering |
| Connect many VPCs and the office | Transit Gateway |
| Offer one service to another VPC | PrivateLink |
| Block one IP range | NACL (or WAF for web visitors) |
| Everything else in firewalls | Security group |
| Shell on a private server | Session Manager |
| HTTP routing by path or host | ALB |
| Fixed IPs, TCP or UDP | NLB |
| Domain's apex → load balancer | Route 53 alias |
| 10 % of users to a new version | Weighted target groups (exact) or weighted DNS (rough) |
| Small blog at a fixed price | Lightsail |

## Security group vs network ACL

| | Security group | Network ACL |
|---|---|---|
| Level | Resource (ENI) | Subnet |
| State | Stateful | Stateless: allow ports 1024–65535 for replies |
| Rules | Allow | Allow and deny |
| Order | All together | Lowest number wins |
| New one | Nothing in, all out | Nothing in, nothing out |

## Routing policies

| Policy | Key word |
|---|---|
| Simple | One answer |
| Weighted | Percent |
| Latency | Fastest Region |
| Failover | Primary and backup |
| Geolocation | Where the user is |
| Geoproximity | Distance plus bias |
| IP-based | Known IP ranges |
| Multivalue | Up to 8 healthy ones |
| AZ-affinity | Same AZ first |

## Old → now

| In old tutorials | Today |
|---|---|
| Launch configuration | Launch template |
| Classic Load Balancer | ALB or NLB |
| One zonal NAT gateway per AZ | One regional NAT gateway |
| Bastion with `ssh -A` | Session Manager, EICE, or `ProxyJump` |
| CloudFormation Designer, Infrastructure Composer console | The console's visual IaC editor, or the VS Code toolkit |
| Lightsail "WordPress certified by Bitnami" | Lightsail "WordPress" blueprint |

## Traps to remember

- A subnet is public because of its **route table**, not its name.
- NAT gateways and load balancers cost money **while idle**. So does every public IPv4 address, used or not.
- A regional NAT gateway is billed for **each AZ** it covers.
- Peering is **not transitive** and needs routes on **both** sides.
- Overlapping CIDRs can't be peered. Plan ranges early.
- The ASG health check is `EC2` by default. Behind a load balancer set `ELB`.
- Changing a launch template doesn't touch running servers.
- An HTTPS listener made by CLI gets an **old TLS policy** unless you name one.
- ALB needs two AZs. Its IPs change, so use the DNS name.
- Timeout = firewall or route. "Refused" = nothing is listening.

### One line to remember

**Load balancer in public, everything else in private; let security groups name each other; and delete the NAT gateway when you are done.**

## Practice questions

**1. What exactly makes a subnet public? And is an instance in it reachable at once?**

<details><summary>Answer</summary>

Its route table has a route to an internet gateway. The instance also needs a public IPv4 (or IPv6) address, and the security group and network ACL must allow the traffic.

</details>

**2. A private server downloads 2 TB a month from S3, and the NAT bill is high. What do you do?**

<details><summary>Answer</summary>

Add an S3 **gateway endpoint** to the private route table. It has no charge, and S3 traffic no longer goes through the NAT gateway, which bills per GB. The app needs no change.

</details>

**3. You allow port 443 in a new network ACL, but clients time out. The security group is right. Why?**

<details><summary>Answer</summary>

NACLs are stateless. The reply goes to the client's ephemeral port, so you need an **outbound** rule for 1024–65535. A security group allows replies by itself.

</details>

**4. VPC A is peered with B and with C. B can't reach C. Two solutions?**

<details><summary>Answer</summary>

Peering isn't transitive. Either peer B and C directly (with routes on both sides), or connect all three to a Transit Gateway. If B needs only one service of C, PrivateLink is a third way.

</details>

**5. How do you get a shell on a private instance with no open port and no public IP?**

<details><summary>Answer</summary>

Session Manager: the SSM Agent makes an outgoing HTTPS connection. You need the agent, a role with `AmazonSSMManagedInstanceCore`, and a way to SSM (NAT, or interface endpoints for `ssm` and `ssmmessages`). An EC2 Instance Connect Endpoint also works, but the instance must allow port 22 from the endpoint.

</details>

**6. The app process has crashed on one server of an Auto Scaling group, but the group doesn't replace it. Why?**

<details><summary>Answer</summary>

The group uses only EC2 status checks, and the machine itself is fine. Set the health check type to `ELB`, so that a target the load balancer calls unhealthy is replaced. Give a grace period long enough for the start.

</details>

**7. Why can't `example.com` be a CNAME to your load balancer, and what do you use?**

<details><summary>Answer</summary>

The apex already has SOA and NS records, and a CNAME can't stand beside other records. A Route 53 **alias** A record works there, follows the changing IPs, and its queries are free for load balancers.

</details>

**8. The ALB gives 502, 503 or 504. What does each tell you?**

<details><summary>Answer</summary>

502: the target closed the connection or gave an invalid answer (crash, short keep-alive). 503: no registered targets. 504: the target didn't answer in time (slow, or blocked by a security group).

</details>

**9. Before you update a stack with a database in it, what do you check?**

<details><summary>Answer</summary>

Create a change set and look at the `Replacement` column. `True` means a new resource is made and the old one removed. Protect data with `DeletionPolicy` and `UpdateReplacePolicy` set to `Snapshot` or `Retain`, and with termination protection.

</details>
