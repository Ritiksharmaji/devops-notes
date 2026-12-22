# Cost Explorer and cost management

> Part of **AWS billing and management** (GeeksforGeeks AWS tutorial, section 11). Notes are in my own words.

> Cost Explorer is free in the console. Each request through the **API or CLI costs 0.01 USD** (AWS docs, December 2026), so don't put it in a loop.

## How an AWS bill is made

You pay for **use**, and nearly every service has several meters:

| Meter | Examples |
|---|---|
| **Time** | EC2 instance, RDS instance, NAT gateway, load balancer, public IPv4 address |
| **Storage** | GB-month in S3, EBS, snapshots, logs |
| **Requests** | S3 GET/PUT, Lambda calls, API Gateway calls |
| **Data transfer** | Out to the internet, between Regions, between AZs |

Data coming **in** from the internet is normally free. Data going **out** is not. Transfer lines are the part people forget to plan.

The bill closes after the end of the month. During the month all numbers are **estimates**.

## The toolbox

| Tool | Question it answers |
|---|---|
| **Bills** page | What do I owe this month, line by line? |
| **Cost Explorer** | Where did the money go, and how is it changing? |
| **AWS Budgets** | Warn me **before** or when I pass a limit ([next topic](02-aws-budgets.md)) |
| **Cost Anomaly Detection** | Did something unusual happen that I did not set a limit for? |
| **Cost Optimization Hub / Compute Optimizer** | What can I shrink, stop or commit to? |
| **Data Exports (CUR 2.0)** | Give me every line for my own SQL ([topic 3](03-cost-and-usage-reports.md)) |
| **Pricing Calculator** | What **will** this design cost? |

All are in the **Billing and Cost Management** console.

## Cost Explorer

A graph and table of cost and usage.

| Fact | Value |
|---|---|
| History | Up to 13 months by default, plus the current month |
| Forecast | Up to 18 months |
| Update | At least every 24 hours; today's cost is not there yet |
| First use | Current month after about 24 hours, older data some days later |
| Switch off | Not possible once enabled |

**First time:** *Billing and Cost Management → Cost Explorer → Launch*. IAM users and roles also need the account setting *IAM access to billing information* (root switches it on once) and a policy such as `Billing` or `AWSBillingReadOnlyAccess`.

### Two controls: group and filter

- **Group by** splits the bars: by service, Region, account, usage type, or a tag.
- **Filter** keeps only a part: only EC2, only `Environment=prod`.

A good way to find a cost:

```text
1. Last 3 months, daily, group by SERVICE           → which service grew, and on which day?
2. Filter to that service, group by USAGE TYPE      → instance hours? storage? transfer?
3. Group by REGION, then by account or tag          → where, and whose?
4. Filter on that usage type, group by API OPERATION → what exactly?
5. CloudTrail for that day                          → who created it?
```

**Usage types** look cryptic: `APS3-BoxUsage:t3.micro` is instance time in Mumbai (`APS3`), `EBS:VolumeUsage.gp3` is disk, `NatGateway-Bytes` is NAT traffic, `DataTransfer-Out-Bytes` is internet traffic.

**EC2 – Other** is not instances. It holds EBS volumes, snapshots, NAT gateways and data transfer. It is often the surprise on the bill.

### Which cost number?

| Type | Meaning | Use it for |
|---|---|---|
| **Unblended** | What was charged on that day | Default, matches the bill |
| **Amortized** | Upfront and monthly fees of Savings Plans and Reserved Instances spread over the time | The true daily cost of a service |
| **Net** unblended / amortized | The same after discounts | Companies with special prices |
| **Blended** | An average over the organization | Rarely useful |

If you pay a commitment upfront, unblended shows one huge bar on that day. Amortized shows a flat line.

**On credits?** Your graph may show zero although you use a lot. Filter **Charge type → exclude Credit** to see the real use.

### Questions in plain words

Cost Explorer has an **AWS assistant** ("why did my cost go up last week?") that sets the filters for you. Good for a start. Check the filters before you trust the answer.

## From the CLI

`End` is **exclusive**: for all of November use 1 November to 1 December.

```bash
# cost by service in November
aws ce get-cost-and-usage --region us-east-1 \
  --time-period Start=2026-11-01,End=2026-12-01 \
  --granularity MONTHLY --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE \
  --filter '{"Not":{"Dimensions":{"Key":"RECORD_TYPE","Values":["Credit","Refund"]}}}' \
  --query 'ResultsByTime[0].Groups[].[Keys[0],Metrics.UnblendedCost.Amount]' --output text

# what is inside EC2 - Other?
aws ce get-cost-and-usage --region us-east-1 \
  --time-period Start=2026-11-01,End=2026-12-01 \
  --granularity MONTHLY --metrics UnblendedCost UsageQuantity \
  --filter '{"Dimensions":{"Key":"SERVICE","Values":["EC2 - Other"]}}' \
  --group-by Type=DIMENSION,Key=USAGE_TYPE

# by project tag
aws ce get-cost-and-usage --region us-east-1 \
  --time-period Start=2026-11-01,End=2026-12-01 \
  --granularity MONTHLY --metrics UnblendedCost \
  --group-by Type=TAG,Key=Project
```

Compare two months and see the forecast (start it today or later):

```bash
aws ce get-cost-and-usage-comparisons --region us-east-1 \
  --baseline-time-period Start=2026-10-01,End=2026-11-01 \
  --comparison-time-period Start=2026-11-01,End=2026-12-01 \
  --metric-for-comparison UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE

aws ce get-cost-forecast --region us-east-1 \
  --time-period Start=2026-12-23,End=2027-01-01 \
  --granularity MONTHLY --metric UNBLENDED_COST
```

The Cost Explorer API lives in `us-east-1`, whatever Region you work in.

## Cost allocation tags

Without tags you know that *EC2* cost money. With tags you know that *the test copy of the shop* cost money.

1. Tag resources: `Project`, `Environment`, `Owner`.
2. **Activate** the keys: *Billing → Cost allocation tags*, or:

```bash
aws ce update-cost-allocation-tags-status --region us-east-1 \
  --cost-allocation-tags-status TagKey=Project,Status=Active TagKey=Environment,Status=Active
```

- A new tag key can take 24 hours to appear in the list, and another 24 until the reports use it.
- Only the management account (or a standalone account) can do this.
- Keys are case sensitive: `Project` and `project` are two keys.

For companies, **cost categories** group accounts, services and tags into your own names, such as "Team A" or "Shared".

## Cost Anomaly Detection

A budget needs a number from you. **Anomaly detection** learns your normal pattern and reports what does not fit, for example a leaked key that starts large instances. It has no charge.

```bash
aws ce get-anomaly-monitors --region us-east-1

MONITOR_ARN=$(aws ce create-anomaly-monitor --region us-east-1 \
  --anomaly-monitor '{"MonitorName":"notes-all-services","MonitorType":"DIMENSIONAL","MonitorDimension":"SERVICE"}' \
  --query MonitorArn --output text)

SUB_ARN=$(aws ce create-anomaly-subscription --region us-east-1 --anomaly-subscription "{
  \"SubscriptionName\": \"notes-daily-mail\",
  \"MonitorArnList\": [\"$MONITOR_ARN\"],
  \"Subscribers\": [{\"Type\":\"EMAIL\",\"Address\":\"you@example.com\"}],
  \"Frequency\": \"DAILY\",
  \"ThresholdExpression\": {\"Dimensions\":{\"Key\":\"ANOMALY_TOTAL_IMPACT_ABSOLUTE\",\"MatchOptions\":[\"GREATER_THAN_OR_EQUAL\"],\"Values\":[\"5\"]}}
}" --query SubscriptionArn --output text)
```

Run the first command first. Your account may already have a monitor for all services; then use its ARN instead of creating another one.

It checks about three times a day, but the data is up to 24 hours old. So it is an alarm for the next day, **not a brake**.

## Finding savings

**Cost Optimization Hub** collects advice from all Regions and accounts: idle resources to delete, sizes to reduce, commitments to buy. Switch it on in the console, or:

```bash
aws cost-optimization-hub update-enrollment-status --region us-east-1 --status Active
aws cost-optimization-hub list-recommendations --region us-east-1 \
  --query 'items[].{what:actionType,resource:resourceId,save:estimatedMonthlySavings}' --output table
```

What to do with the advice is in the [cost-saving checklist](04-cost-saving-checklist.md).

## Common mistakes

- **Looking once a year.** Ten minutes a week is enough for a small account.
- **Expecting live numbers.** They are up to a day old.
- **Reading unblended cost after an upfront payment** and panicking.
- **Credits hiding real use** until the day they run out.
- **Tags not activated.** The graph then shows "No tag key".
- **Checking one Region only.** Cost Explorer shows all; a forgotten instance in Tokyo is visible here.

## Clean up

```bash
aws ce delete-anomaly-subscription --region us-east-1 --subscription-arn "$SUB_ARN"
aws ce delete-anomaly-monitor --region us-east-1 --monitor-arn "$MONITOR_ARN"
```

These cost nothing, so in a real account you should keep them.

---

[Section overview](README.md) · [Quick view](notes.md) | [AWS Budgets](02-aws-budgets.md) →
