# AWS Budgets

> Part of **AWS billing and management** (GeeksforGeeks AWS tutorial, section 11). Notes are in my own words.

> Budgets and their alerts are **free**. Budgets with **actions** are free for the first two, then charged per day, and emailed **budget reports** have a small price each. See [Budgets pricing](https://aws.amazon.com/aws-cost-management/aws-budgets/pricing/).

## What it is

A **budget** is a limit plus alerts. You say "50 USD a month, mail me at 80%", and AWS mails you.

**It does not stop anything by itself.** This is the most common misunderstanding. A normal budget is a smoke alarm, not a sprinkler.

It is also late: budget data is updated up to **three times a day**, usually 8–12 hours apart. A mistake can cost money for some hours before the mail comes.

## Types

| Type | Watches |
|---|---|
| **Cost** | Money. The one everybody needs |
| **Usage** | An amount, such as instance hours or GB |
| **Savings Plans / RI utilization** | Do we use what we committed to? Alerts when it **falls below** |
| **Savings Plans / RI coverage** | How much of our use has a discount? |
| **AI cost** | Spend on Amazon Bedrock, Kiro and Quick. Updates within minutes, and can **block new Bedrock requests** at the limit |

**Period:** daily, monthly, quarterly, yearly, or your own dates (a project).

**Amount:** fixed, planned per month, or **auto-adjusting** from your past spend.

### Actual or forecasted?

| Alert | Fires when | Good for |
|---|---|---|
| **ACTUAL** | You have really spent it | The hard facts |
| **FORECASTED** | AWS expects you to pass it by the end of the period | Time to react. Needs some weeks of history first |

Use both: forecasted 100%, actual 80%, actual 100%.

## The quick way: a template

*Billing and Cost Management → Budgets → Create budget → Use a template*:

- **Zero spend budget**: mail as soon as you pass the free limits.
- **Monthly cost budget**: an amount and an email address.
- **Daily Savings Plans coverage** and **daily RI utilization**.

For a learning account, the zero-spend one is the first thing to create.

## Create budgets with the CLI

### 1. Zero spend

```bash
ACCOUNT_ID=111122223333       # yours: aws sts get-caller-identity --query Account --output text
EMAIL=you@example.com

cat > zero.json <<'EOF'
{
  "BudgetName": "notes-zero-spend",
  "BudgetType": "COST",
  "TimeUnit": "MONTHLY",
  "BudgetLimit": { "Amount": "1", "Unit": "USD" }
}
EOF

cat > zero-alerts.json <<EOF
[
  {
    "Notification": {
      "NotificationType": "ACTUAL",
      "ComparisonOperator": "GREATER_THAN",
      "Threshold": 0.01,
      "ThresholdType": "ABSOLUTE_VALUE"
    },
    "Subscribers": [ { "SubscriptionType": "EMAIL", "Address": "$EMAIL" } ]
  }
]
EOF

aws budgets create-budget --account-id "$ACCOUNT_ID" \
  --budget file://zero.json \
  --notifications-with-subscribers file://zero-alerts.json
```

### 2. A monthly budget with three alerts

```bash
cat > monthly.json <<'EOF'
{
  "BudgetName": "notes-monthly",
  "BudgetType": "COST",
  "TimeUnit": "MONTHLY",
  "BudgetLimit": { "Amount": "20", "Unit": "USD" },
  "CostTypes": { "IncludeCredit": false, "IncludeRefund": false }
}
EOF

cat > monthly-alerts.json <<EOF
[
  {
    "Notification": { "NotificationType": "ACTUAL", "ComparisonOperator": "GREATER_THAN",
                      "Threshold": 80, "ThresholdType": "PERCENTAGE" },
    "Subscribers": [ { "SubscriptionType": "EMAIL", "Address": "$EMAIL" } ]
  },
  {
    "Notification": { "NotificationType": "ACTUAL", "ComparisonOperator": "GREATER_THAN",
                      "Threshold": 100, "ThresholdType": "PERCENTAGE" },
    "Subscribers": [ { "SubscriptionType": "EMAIL", "Address": "$EMAIL" } ]
  },
  {
    "Notification": { "NotificationType": "FORECASTED", "ComparisonOperator": "GREATER_THAN",
                      "Threshold": 100, "ThresholdType": "PERCENTAGE" },
    "Subscribers": [ { "SubscriptionType": "EMAIL", "Address": "$EMAIL" } ]
  }
]
EOF

aws budgets create-budget --account-id "$ACCOUNT_ID" \
  --budget file://monthly.json \
  --notifications-with-subscribers file://monthly-alerts.json
```

**`IncludeCredit: false` matters while you live on credits.** Otherwise credits bring the cost to zero, and the budget stays quiet until the day they are gone.

### Confirm the address

AWS sends a **verification mail** to each new address. Until the person clicks the link (signed in to that account), **no alerts arrive**. Up to 10 addresses per notification.

### Look at it

```bash
aws budgets describe-budgets --account-id "$ACCOUNT_ID" \
  --query 'Budgets[].{name:BudgetName,limit:BudgetLimit.Amount,now:CalculatedSpend.ActualSpend.Amount,forecast:CalculatedSpend.ForecastedSpend.Amount}' \
  --output table
aws budgets describe-notifications-for-budget --account-id "$ACCOUNT_ID" --budget-name notes-monthly
```

## A budget for one project

Add a filter. The tag must be an **activated cost allocation tag**. For user tags the filter value has the form `user:Key$Value`.

```bash
cat > project.json <<'EOF'
{
  "BudgetName": "notes-project-shop",
  "BudgetType": "COST",
  "TimeUnit": "MONTHLY",
  "BudgetLimit": { "Amount": "10", "Unit": "USD" },
  "CostFilters": { "TagKeyValue": ["user:Project$shop"] }
}
EOF
aws budgets create-budget --account-id "$ACCOUNT_ID" --budget file://project.json
```

In an organization the management account can make budgets per member account (filter `LinkedAccount`).

## Actions: when the budget should do something

A **budget action** runs at a threshold, by itself or after your approval. It can:

- attach an **IAM policy** (for example "no new instances") to users, groups or roles,
- attach an **SCP** to an account or OU (from the management account),
- **stop** chosen EC2 or RDS instances in the same account.

The policy it attaches could be this one:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NoNewSpending",
      "Effect": "Deny",
      "Action": ["ec2:RunInstances", "ec2:CreateNatGateway", "rds:CreateDBInstance", "eks:CreateCluster"],
      "Resource": "*"
    }
  ]
}
```

Set it up under *Budgets → (budget) → Actions*. AWS needs a role that it may assume (`budgets.amazonaws.com`).

Be careful in production: stopping servers to save 20 USD can cost much more. Use actions in **dev and sandbox** accounts, with manual approval elsewhere.

Even an action does not remove what is already there: storage, IP addresses and load balancers go on costing money.

## Spend limits (new sign-up only)

Accounts from AWS's new 2026 sign-up, on the Paid plan, have something stronger: a **spend limit** per project, from 20 USD a month. At the limit AWS **pauses the project** and its resources. Mails come at 50%, 75% and 90%. Accounts with advanced features don't have it and use budgets.

## Reading the bill

*Billing → Bills*, choose the month, and go from top to bottom:

1. **Total**, credits used, tax.
2. **Charges by service**: open a service, then a Region, then the usage lines.
3. Each line shows **quantity × price**: "720 Hrs" means that one thing ran all month.
4. Compare with last month in [Cost Explorer](01-cost-explorer.md).

Something unexpected? A line of 700+ hours is nearly always a resource that nobody deleted.

## Common mistakes

- **Believing a budget stops the spending.**
- **Not confirming the email**, or using a mailbox nobody reads. Send important alerts to a chat channel through SNS.
- **One alert at 100%.** Then it is too late.
- **A limit so low that it fires every month.** People learn to ignore it.
- **Credits included**, so the alarm sleeps.

## Clean up

Keep the budgets in a real account. To remove the practice ones:

```bash
for NAME in notes-zero-spend notes-monthly notes-project-shop; do
  aws budgets delete-budget --account-id "$ACCOUNT_ID" --budget-name "$NAME"
done
rm zero.json zero-alerts.json monthly.json monthly-alerts.json project.json
```

---

← [Cost Explorer](01-cost-explorer.md) | [Section overview](README.md) · [Quick view](notes.md) | [Cost and usage reports](03-cost-and-usage-reports.md) →
