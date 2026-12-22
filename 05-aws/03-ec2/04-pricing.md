# EC2 pricing

> Part of **Amazon EC2** (GeeksforGeeks AWS tutorial, section 3). Notes are in my own words.

## What you pay for

"EC2 cost" is really several lines on the bill:

| Item | Billed on |
|---|---|
| **Instance time** | Seconds in the `running` state, one-minute minimum per start (some commercial OSes have other rules) |
| **EBS volumes** | GB **provisioned**, even when the instance is stopped or the disk is empty |
| **Snapshots and AMIs** | GB stored |
| **Public IPv4 addresses** | Every hour, for each address, attached or not. Older guides that say "one Elastic IP is free" are out of date |
| **Data transfer** | Out to the internet, between Regions, and between AZs. Inbound from the internet is free |
| **Extras** | Load balancer, NAT gateway, detailed monitoring, T-type bursting in unlimited mode |

Prices depend on type, Region and OS, and they change, so these notes give no numbers. Look at the [EC2 On-Demand page](https://aws.amazon.com/ec2/pricing/on-demand/) or build an estimate in the [AWS Pricing Calculator](https://calculator.aws/).

## The ways to buy

| Option | Commitment | Discount (up to) | Can AWS take it back? | Good for |
|---|---|---|---|---|
| **On-Demand** | None | – | No | Tests, new apps, short peaks |
| **Compute Savings Plan** | $/hour for 1 or 3 years | 66% | No | Steady use that may change type or Region, or move to Fargate or Lambda |
| **EC2 Instance Savings Plan** | $/hour, one family in one Region | 72% | No | Steady use of one family |
| **Reserved Instance (Standard)** | One configuration, 1 or 3 years | 72% | No | Older choice; AWS now recommends Savings Plans |
| **Reserved Instance (Convertible)** | Same, but can be exchanged | 66% | No | Older choice |
| **Spot** | None | 90% | **Yes, two minutes' notice** | Batch, CI, stateless workers |
| **Dedicated Instance** | None needed | – | No | Hardware not shared with other customers |
| **Dedicated Host** | None needed; can be reserved | – | No | Licences counted per socket or core; host-level compliance |

The discounts are AWS's "up to" figures (December 2026). Your real saving depends on type, term and payment.

### On-Demand

You start it, you pay the list price per second, you stop it. Nothing to sign. **Everything begins here**; the other options are discounts on top.

### Savings Plans

You promise to **spend** an amount per hour, for example "$2 of compute every hour for one year". Use up to that amount is billed at the lower rate; use above it is On-Demand.

- It is only a **billing discount**. Nothing changes on the servers.
- You pay the commitment **even if you use nothing**. So commit to the level that is always there, not to the peak.
- Payment: all upfront (cheapest), partial upfront, or no upfront.

```
usage ▲        ___
      │   ____/   \___      ← On-Demand or Spot for this part
      │──────────────────── ← commitment: cover only this steady base
      │▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒
      └────────────────────► time
```

### Reserved Instances

An RI is **not a server**. It is a discount that matches running instances with the same type, Region, OS and tenancy. RIs don't renew by themselves; when one ends, you quietly go back to the On-Demand price.

A **zonal** RI (for one AZ) also reserves capacity there. A **regional** RI does not.

### Capacity Reservations

A different problem: "I must be able to start 20 servers in this AZ, whatever happens." An **On-Demand Capacity Reservation** keeps room for you. It gives **no discount**, and you pay for it whether you use it or not. Combine it with a Savings Plan. **Capacity Blocks** do the same for a group of GPU instances for a fixed period.

### Dedicated Instance or Dedicated Host?

Both run on hardware used only by your account.

| | Dedicated Instance | Dedicated Host |
|---|---|---|
| Billing | Per instance | **Per host** |
| See sockets and cores | No | **Yes** |
| Choose which host | No | Yes |
| Bring per-core or per-socket licences | No | **Yes** |

Choose a host only when a licence or an auditor asks for it.

## Free Tier

For new accounts the Free Tier is **credit based**: $100 at sign-up and up to $100 more for doing certain tasks. It lasts six months or until the credits are used, whichever is first (EC2 documentation, December 2026). Older guides describe "750 hours of `t2.micro` for 12 months"; that was the earlier plan. More in [getting started](../01-getting-started/README.md).

## A sensible mix

1. Production base load: **Savings Plan**.
2. Daily peaks: **On-Demand** with Auto Scaling.
3. Workers, CI and batch: **Spot**.
4. Dev servers: On-Demand, **stopped at night and at weekends**.

## Look at your costs

```bash
# On-Demand price list entry for one type (the Price List API has few endpoints; us-east-1 is one)
aws pricing get-products --region us-east-1 --service-code AmazonEC2 --max-results 1 \
  --filters Type=TERM_MATCH,Field=instanceType,Value=t3.micro \
            Type=TERM_MATCH,Field=regionCode,Value=ap-south-1 \
            Type=TERM_MATCH,Field=operatingSystem,Value=Linux \
            Type=TERM_MATCH,Field=tenancy,Value=Shared \
            Type=TERM_MATCH,Field=preInstalledSw,Value=NA \
            Type=TERM_MATCH,Field=capacitystatus,Value=Used

# what does AWS suggest I commit to?
aws ce get-savings-plans-purchase-recommendation \
  --savings-plans-type COMPUTE_SP --term-in-years ONE_YEAR \
  --payment-option NO_UPFRONT --lookback-period-in-days THIRTY_DAYS

# forgotten things that still cost money
aws ec2 describe-volumes --region ap-south-1 --filters Name=status,Values=available \
  --query "Volumes[].[VolumeId,Size,CreateTime]" --output table
aws ec2 describe-addresses --region ap-south-1 \
  --query "Addresses[?AssociationId==null].[PublicIp,AllocationId]" --output table
```

Cost Explorer API calls (`aws ce`) are themselves charged per request; the console page is not. More in the [billing section](../11-billing/README.md).

## Common mistakes

- **Buying a commitment before right-sizing.** You lock in the wrong size for years.
- **"It is stopped, so it is free."** Disks, snapshots and public IPv4 addresses you hold still cost money.
- **Forgetting data transfer.** Chatty services in different AZs pay for each GB.
- **Thinking a Savings Plan reserves capacity.** It does not.
- **No budget alert.** Create one on the first day.

---

← [EC2 instance types](03-instance-types.md) | [Section overview](README.md) · [Quick view](notes.md) | [EC2 Spot Instances](05-spot-instances.md) →

---

← [EC2 instance types](03-instance-types.md) | [Section overview](README.md) · [Quick view](notes.md) | [EC2 Spot Instances](05-spot-instances.md) →

---

← [EC2 instance types](03-instance-types.md) | [Section overview](README.md) · [Quick view](notes.md) | [EC2 Spot Instances](05-spot-instances.md) →
