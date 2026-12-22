# AWS billing and management — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Cost Explorer](01-cost-explorer.md) | Graphs of the past 13 months and a forecast; group, then filter |
| 2 | [AWS Budgets](02-aws-budgets.md) | A limit with alerts; it warns, it does not stop |
| 3 | [Cost and usage reports](03-cost-and-usage-reports.md) | CUR 2.0 through Data Exports: every row in S3, read with Athena |
| 4 | [Cost-saving checklist](04-cost-saving-checklist.md) | See → delete → schedule → resize → change → commit |

## Cheat sheet

```bash
# no-run  (templates)
aws ce get-cost-and-usage --region us-east-1 --time-period Start=2026-11-01,End=2026-12-01 \
  --granularity MONTHLY --metrics UnblendedCost --group-by Type=DIMENSION,Key=SERVICE
aws ce get-cost-forecast --region us-east-1 --time-period Start=TODAY,End=MONTH_END \
  --granularity MONTHLY --metric UNBLENDED_COST

aws budgets create-budget --account-id ID --budget file://b.json \
  --notifications-with-subscribers file://alerts.json
aws budgets describe-budgets --account-id ID

aws bcm-data-exports create-export --region us-east-1 --export file://export.json
aws cost-optimization-hub list-recommendations --region us-east-1

aws ec2 describe-volumes --filters Name=status,Values=available     # forgotten disks
aws ec2 describe-addresses --query 'Addresses[?AssociationId==null]'  # forgotten IPs
```

## Which tool when

| Question | Tool |
|---|---|
| What will this design cost? | **Pricing Calculator** |
| Why is this month higher? | **Cost Explorer** |
| Tell me when I pass 20 USD | **Budgets** |
| Tell me when something is strange | **Cost Anomaly Detection** |
| Which S3 bucket or pod costs the most? | **CUR 2.0** + Athena |
| What can I shrink or delete? | **Cost Optimization Hub**, Compute Optimizer |
| Block new servers at the limit | **Budget action** (IAM policy or SCP) |

## Which price model when

| Load | Model |
|---|---|
| Unknown or short | On-Demand |
| Always there | Savings Plan |
| Can be interrupted | Spot |
| Rare, short requests | Lambda |

## Traps to remember

- A budget is an **alarm, not a brake**, and its data is hours old.
- Budget emails must be **confirmed** by each person.
- Exclude **credits**, or everything looks free until they end.
- `End` in the Cost Explorer API is exclusive, and each API request costs money.
- **EC2 – Other** = disks, snapshots, NAT, transfer.
- Tags count only after you **activate** them.
- CUR has no rows from before you created it.
- A stopped instance still pays for its disk; a stopped RDS starts again after 7 days.
- NAT gateways and public IPv4 cost money even when idle.
- Savings Plans can't be cancelled. Right-size first.

### One line to remember

**Tag it, set a budget, delete what you don't use, and commit only at the end.**

## Practice questions

**1. You set a 50 USD budget. A test script starts 20 large instances on Friday night. What does the budget do?**

<details><summary>Answer</summary>

It sends an email, hours later. It does not stop the instances. For that you need a budget action, or better, limits before the event: permissions, quotas and separate accounts.

</details>

**2. What is the difference between Budgets and Cost Anomaly Detection?**

<details><summary>Answer</summary>

Budgets compares with a number that you choose. Anomaly detection learns your normal pattern and reports what differs. Use both.

</details>

**3. Cost Explorer shows 300 USD on 1 November and nearly nothing on other days for EC2. Nothing is broken. Why?**

<details><summary>Answer</summary>

A commitment was probably paid upfront that day. Unblended cost shows the payment on its date. Switch to **amortized** cost to spread it.

</details>

**4. The finance team wants the cost per project. You have 200 resources without tags. What do you do?**

<details><summary>Answer</summary>

Choose a tag key such as `Project`, tag the resources (Tag Editor for many at once), activate it as a cost allocation tag, and require it for new ones by policy. Better for the future: one account per project.

</details>

**5. A private subnet downloads 5 TB a month from S3 through a NAT gateway. How do you lower the cost?**

<details><summary>Answer</summary>

Add an S3 **gateway endpoint** to the route table. It has no charge, and the traffic no longer pays the NAT's per-GB fee.

</details>

**6. Why choose CUR 2.0 over the old CUR?**

<details><summary>Answer</summary>

Fixed columns, tags in one map column, column choice with SQL, and it is what AWS recommends. The old one is legacy.

</details>

**7. Your manager wants a 3-year Savings Plan to cut costs today. What do you say?**

<details><summary>Answer</summary>

First delete, schedule and resize. Then cover only the load that runs all the time, perhaps for 1 year first. A plan can't be cancelled, and buying too much means paying for nothing.

</details>
