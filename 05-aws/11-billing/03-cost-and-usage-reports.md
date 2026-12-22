# Cost and usage reports: Data Exports and CUR 2.0

> Part of **AWS billing and management** (GeeksforGeeks AWS tutorial, section 11). Notes are in my own words.

> **Status:** the *Cost and Usage Report* (CUR) from older tutorials is now called **legacy**. AWS recommends **CUR 2.0**, which you create with **AWS Data Exports**. You pay for the **S3 storage** of the files and for the tool that reads them, such as **Athena** (by data scanned).

## What it is

The most detailed cost data AWS gives you: one row per resource, usage type and hour (or day), written as files into **your** S3 bucket.

| | Cost Explorer | CUR 2.0 |
|---|---|---|
| Form | Graphs | Files with raw rows |
| Detail | Service, usage type, tag | Every resource, every hour |
| History | 13 months by default | From the day you create it, as long as you keep it |
| Tool | Browser | SQL: Athena, Redshift, or your own |
| For | Everybody | Larger accounts, reports per team, "which bucket costs this?" |

For a small learning account, Cost Explorer is enough. Know that CUR exists, and create it early if the account is for a company, because the data starts on the day you switch it on.

## What Data Exports can export

| Table | Content |
|---|---|
| **CUR 2.0** (`COST_AND_USAGE_REPORT`) | Detailed cost and usage |
| **FOCUS** 1.0 / 1.2 with AWS columns | Cost in an open format that other clouds also use |
| **Cost optimization recommendations** | The advice from Cost Optimization Hub |
| **Carbon emissions** | Estimated emissions |

It can also build a ready **dashboard** in Amazon Quick, and it can still create the legacy CUR.

### Why 2.0 is better than the old CUR

- The **columns are fixed**. In the old report they changed from month to month and broke queries.
- Tags and product details are in **map** columns (`resource_tags`, `product`), not hundreds of mostly empty columns.
- You choose columns and rows with a small **SQL** statement.
- It shows account **names**, not only numbers.

## How it flows

```text
AWS billing data ──(1–3 × a day)──► Data Exports ──► S3 bucket (Parquet)
                                                        │
                                              Glue Data Catalog (table)
                                                        │
                                                  Athena (SQL) ──► you, or Quick dashboards
```

- The first file can take up to 24 hours.
- Each update contains the **whole month so far**. The numbers are estimates until the bill is final.
- File path: `s3://<bucket>/<prefix>/<export-name>/data/BILLING_PERIOD=2026-12/`

## Create one with the CLI

> Billable: S3 storage and Athena queries (cents for a small account). Clean-up is at the end.

### 1. A private bucket that the service may write to

```bash
export AWS_REGION=ap-south-1
ACCOUNT_ID=111122223333       # yours: aws sts get-caller-identity --query Account --output text
BUCKET="notes-billing-$ACCOUNT_ID"

aws s3api create-bucket --bucket "$BUCKET" \
  --create-bucket-configuration LocationConstraint=ap-south-1

cat > bucket-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "LetDataExportsWrite",
      "Effect": "Allow",
      "Principal": { "Service": "bcm-data-exports.amazonaws.com" },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::$BUCKET/*",
      "Condition": {
        "StringEquals": { "aws:SourceAccount": "$ACCOUNT_ID" },
        "ArnLike": { "aws:SourceArn": "arn:aws:bcm-data-exports:us-east-1:$ACCOUNT_ID:export/*" }
      }
    }
  ]
}
EOF
aws s3api put-bucket-policy --bucket "$BUCKET" --policy file://bucket-policy.json
```

The conditions stop another AWS account from using the service to write into your bucket.

### 2. The export

```bash
cat > export.json <<EOF
{
  "Name": "notes-cur2",
  "Description": "Daily cost and usage with resource ids",
  "DataQuery": {
    "QueryStatement": "SELECT bill_payer_account_id, line_item_usage_account_id, line_item_usage_start_date, line_item_line_item_type, line_item_product_code, line_item_usage_type, line_item_operation, line_item_resource_id, line_item_usage_amount, line_item_unblended_cost, resource_tags FROM COST_AND_USAGE_REPORT",
    "TableConfigurations": {
      "COST_AND_USAGE_REPORT": {
        "TIME_GRANULARITY": "DAILY",
        "INCLUDE_RESOURCES": "TRUE"
      }
    }
  },
  "DestinationConfigurations": {
    "S3Destination": {
      "S3Bucket": "$BUCKET",
      "S3Prefix": "cur",
      "S3Region": "ap-south-1",
      "S3OutputConfigurations": {
        "OutputType": "CUSTOM",
        "Format": "PARQUET",
        "Compression": "PARQUET",
        "Overwrite": "OVERWRITE_REPORT"
      }
    }
  },
  "RefreshCadence": { "Frequency": "SYNCHRONOUS" }
}
EOF

EXPORT_ARN=$(aws bcm-data-exports create-export --region us-east-1 \
  --export file://export.json --query ExportArn --output text)
aws bcm-data-exports get-export --region us-east-1 --export-arn "$EXPORT_ARN" \
  --query 'ExportStatus'
```

| Choice | Why |
|---|---|
| `--region us-east-1` | The Data Exports API is there; the bucket can be elsewhere |
| `DAILY` | `HOURLY` is more exact, with many more rows |
| `INCLUDE_RESOURCES` | Adds the id of each bucket, instance and volume. Larger files, much more useful |
| `PARQUET` | Column format: small, and Athena reads only the columns it needs |
| `OVERWRITE_REPORT` | One copy per month. `CREATE_NEW_REPORT` keeps every version |

The export's SQL can choose columns and filter rows, but it can't `SUM` or `GROUP BY`. Do that later in Athena.

**Console path:** *Billing and Cost Management → Data Exports → Create export → Standard data export → CUR 2.0*. It can create the bucket and policy for you.

### 3. Ask questions with Athena

The easy way is a **Glue crawler** on the `data/` folder. By hand, the table looks like this:

```sql
CREATE EXTERNAL TABLE notes_cur2 (
  bill_payer_account_id       string,
  line_item_usage_account_id  string,
  line_item_usage_start_date  timestamp,
  line_item_line_item_type    string,
  line_item_product_code      string,
  line_item_usage_type        string,
  line_item_operation         string,
  line_item_resource_id       string,
  line_item_usage_amount      double,
  line_item_unblended_cost    double,
  resource_tags               map<string,string>
)
PARTITIONED BY (billing_period string)
STORED AS PARQUET
LOCATION 's3://notes-billing-111122223333/cur/notes-cur2/data/';

ALTER TABLE notes_cur2 ADD IF NOT EXISTS
  PARTITION (billing_period = '2026-12')
  LOCATION 's3://notes-billing-111122223333/cur/notes-cur2/data/BILLING_PERIOD=2026-12/';
```

The ten most expensive resources of the month:

```sql
SELECT line_item_product_code              AS service,
       line_item_resource_id               AS resource,
       ROUND(SUM(line_item_unblended_cost), 2) AS usd
FROM notes_cur2
WHERE billing_period = '2026-12'
  AND line_item_line_item_type = 'Usage'
GROUP BY 1, 2
ORDER BY usd DESC
LIMIT 10;
```

Cost per day of one service:

```sql
SELECT date(line_item_usage_start_date) AS day,
       ROUND(SUM(line_item_unblended_cost), 2) AS usd
FROM notes_cur2
WHERE billing_period = '2026-12'
  AND line_item_product_code = 'AmazonEC2'
GROUP BY 1
ORDER BY 1;
```

Always filter on `billing_period`: Athena then reads one month, and you pay for less data. (I checked this SQL against the docs, but did not run it.)

## Columns to know

| Column | Meaning |
|---|---|
| `line_item_usage_account_id` | Which account used it |
| `line_item_product_code` | Service, such as `AmazonEC2`, `AmazonS3` |
| `line_item_usage_type` | What was measured, such as `APS3-BoxUsage:t3.micro` |
| `line_item_line_item_type` | `Usage`, `Tax`, `Credit`, `Refund`, `SavingsPlanCoveredUsage`… |
| `line_item_resource_id` | Instance id, bucket name, ARN |
| `line_item_unblended_cost` | Cost of this row |
| `resource_tags` | Map of your activated cost allocation tags |

## Containers

Many ECS tasks or EKS pods share one server, so one EC2 row tells nothing about teams. **Split cost allocation data** adds rows per task or pod. Switch it on in the billing preferences, then in the export with `INCLUDE_SPLIT_COST_ALLOCATION_DATA`.

## Common mistakes

- **Creating it after the problem.** There are no old rows by default.
- **Opening the CSV in Excel.** A real report has too many lines. Use Athena.
- **Adding rows of all line types** and counting twice. Filter on the type.
- **An open bucket.** Billing data shows account ids and resource names. Keep it private.
- **Changing the bucket policy later**, so that the delivery stops without a message to you.
- **Following an old tutorial to *Cost & Usage Reports*** in the menu. Go to **Data Exports**.

## Clean up

```bash
aws bcm-data-exports delete-export --region us-east-1 --export-arn "$EXPORT_ARN"
aws s3 rm "s3://$BUCKET" --recursive
aws s3api delete-bucket --bucket "$BUCKET"
rm bucket-policy.json export.json
```

Also drop the Athena table (`DROP TABLE notes_cur2;`) and the crawler, if you made them.

---

← [AWS Budgets](02-aws-budgets.md) | [Section overview](README.md) · [Quick view](notes.md) | [Cost-saving checklist](04-cost-saving-checklist.md) →
