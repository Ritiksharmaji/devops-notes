# What is a VPC?

> Part of **VPC and networking** (GeeksforGeeks AWS tutorial, section 10). Notes are in my own words.

## The idea

A **VPC** (Virtual Private Cloud) is your own private network inside AWS. You choose its IP range, cut it into smaller networks, and decide what can come in and go out. EC2 instances, RDS databases, load balancers and Fargate tasks all get their network addresses from a VPC.

Without it, your servers would share one flat network with other customers. With it, a database can live in a place that the internet has **no route to**, which is much stronger than "we hope the password is good".

Compare it with an office building:

| Building | VPC |
|---|---|
| The building | The VPC, in one Region |
| Floors | Subnets, each in one Availability Zone |
| Signs that say where each corridor leads | Route tables |
| The main door to the street | Internet gateway |
| A door that only opens from the inside | NAT gateway |
| A guard at each floor entrance | Network ACL |
| A lock on each room | Security group |

## How the parts fit

```text
Region ap-south-1
└── VPC 10.20.0.0/16
    ├── Internet gateway  <────────────────>  Internet
    │
    ├── AZ ap-south-1a                    ├── AZ ap-south-1b
    │   ├── public  10.20.0.0/24          │   ├── public  10.20.1.0/24
    │   │     load balancer               │   │     load balancer
    │   └── private 10.20.10.0/24         │   └── private 10.20.11.0/24
    │         app, database               │         app, standby database
```

- A **VPC belongs to one Region** and covers all its Availability Zones (AZs).
- A **subnet belongs to one AZ**. It can't stretch over two. For high availability you make the same subnet twice, in two AZs.
- Every VPC has a built-in **router**. It has no box you can see; you control it with route tables.
- Things in the same VPC can reach each other by private IP, because every route table has a fixed `local` route. Security groups still decide if the traffic is accepted.

## Public or private subnet?

There is no "public" switch. The **route table** decides:

| Subnet type | Its route table has | Typical content |
|---|---|---|
| **Public** | `0.0.0.0/0` → internet gateway | Load balancers, zonal NAT gateways |
| **Private** | `0.0.0.0/0` → NAT gateway | App servers, containers |
| **Isolated** | No `0.0.0.0/0` route at all | Databases |

For an instance to be reached from the internet over IPv4, **all four** must be true:

1. the subnet routes to an internet gateway,
2. the instance has a public IPv4 address,
3. its security group allows the traffic,
4. the network ACL allows it, in both directions.

This is also your checklist when "I can't open my site".

## CIDR in five minutes

A CIDR block such as `10.20.0.0/16` is a start address plus a **prefix length**. An IPv4 address has 32 bits. `/16` means the first 16 bits are fixed and the other 16 are free, so the block has 2^(32−16) = 65,536 addresses.

**Bigger number after the slash = smaller network.** Each step of 1 halves the size.

| CIDR | Addresses | Usable in an AWS subnet | Good for |
|---|---|---|---|
| `/16` | 65,536 | 65,531 | A whole VPC (the largest allowed) |
| `/20` | 4,096 | 4,091 | Big subnet, for example Kubernetes pods |
| `/24` | 256 | 251 | Normal subnet |
| `/27` | 32 | 27 | Smallest AWS advises for an ALB subnet |
| `/28` | 16 | 11 | The smallest subnet AWS allows |
| `/32` | 1 | – | One single address, used in rules |
| `0.0.0.0/0` | all | – | "Everywhere", used in routes and rules |

**Why 5 fewer?** AWS keeps the first four addresses and the last one in every subnet. In `10.20.0.0/24`:

| Address | Kept for |
|---|---|
| `10.20.0.0` | Network address |
| `10.20.0.1` | The VPC router |
| `10.20.0.2` | DNS |
| `10.20.0.3` | Future use |
| `10.20.0.255` | Broadcast address (broadcast itself doesn't work in a VPC) |

You can check the maths with Python, no AWS needed:

```python
# file: cidr.py
import ipaddress

vpc = ipaddress.ip_network("10.20.0.0/16")
print(vpc.num_addresses)

subnets = list(vpc.subnets(new_prefix=24))
print(len(subnets), subnets[0], subnets[1], subnets[-1])

print(ipaddress.ip_address("10.20.10.7") in ipaddress.ip_network("10.20.10.0/24"))
print(vpc.overlaps(ipaddress.ip_network("10.20.128.0/20")))
```

Output:

```text
65536
256 10.20.0.0/24 10.20.1.0/24 10.20.255.0/24
True
True
```

### Choosing a range

- Use the private ranges (RFC 1918): `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`.
- **Don't overlap** with your other VPCs, your office network or your VPN. Overlapping networks can't be peered, and fixing it later means moving everything.
- `172.17.0.0/16` is Docker's default bridge. Avoid it, or containers on your servers may fail to reach part of your VPC.
- Leave gaps between subnets so that you can add more. You can't change a VPC's first CIDR block or resize a subnet; you can only add more blocks.

## The default VPC

AWS makes a **default VPC** in each Region of a new account, with one public subnet per AZ and an internet gateway. Instances started there get a public IP by default. That is handy for a first test. For real work make your own VPC, so nothing is public unless you decide it.

## IPv6 in short

A VPC can also have an IPv6 block. IPv6 addresses in AWS are all globally unique, so there is no NAT for hiding: a private IPv6 subnet uses an **egress-only internet gateway**, which allows connections out but not in. IPv6 also avoids the charge that AWS makes for every public IPv4 address (see [VPC components](03-vpc-components.md)).

## What costs money?

The VPC itself, subnets, route tables, internet gateways, security groups and network ACLs have no charge of their own. You pay for **NAT gateways**, **public IPv4 addresses**, **interface endpoints**, and **data transfer** between AZs, between Regions and out to the internet. See the [VPC pricing page](https://aws.amazon.com/vpc/pricing/).

## Useful default limits

| Item | Default quota |
|---|---|
| VPCs per Region | 5 |
| Subnets per VPC | 200 |
| IPv4 CIDR blocks per VPC | 5 |
| Internet gateways per VPC | 1 attached |
| Elastic IPs per Region | 5 |

Except for the one gateway per VPC, you can ask for more in Service Quotas.

## Common mistakes

- **Thinking a subnet is private because of its name.** Look at its route table.
- **One AZ only.** An ALB and an RDS subnet group both need subnets in at least two AZs.
- **Subnets that are too small.** Load balancers, Fargate tasks, Lambda functions and Kubernetes pods all use up addresses.
- **Using `10.0.0.0/16` for every VPC.** Then you can never connect two of them.
- **Putting a database in a public subnet** and trusting only its password.

---

[Section overview](README.md) · [Quick view](notes.md) | [Creating a custom VPC](02-create-a-custom-vpc.md) →
