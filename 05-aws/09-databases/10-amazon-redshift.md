# Amazon Redshift

> Part of **Databases** (GeeksforGeeks AWS tutorial, section 9). Notes are in my own words.

## What it is

**Amazon Redshift** is a **data warehouse**: an SQL database for **analysis**, not for running an app. It answers questions such as "sales per city per month for five years" over billions of rows.

| | App database (**OLTP**) | Data warehouse (**OLAP**) |
|---|---|---|
| Example | RDS, Aurora | Redshift |
| One query touches | A few rows, most columns | Millions of rows, a few columns |
| Writes | Many small ones | Few, big loads |
| Storage | By row | **By column** |
| Users | Thousands of app requests | Analysts, dashboards, jobs |

The SQL is **based on PostgreSQL**, and many PostgreSQL tools can connect. But it is another engine. **There are no normal indexes**, and it does **not enforce** primary keys, foreign keys or `UNIQUE`. Only `NOT NULL` is enforced.

## Why it is fast

### 1. Columnar storage

```text
row storage:     [1, Pune, 250] [2, Delhi, 900] [3, Pune, 120] …
column storage:  [1, 2, 3 …]   [Pune, Delhi, Pune …]   [250, 900, 120 …]
```

`SELECT city, sum(amount)` reads only two columns and skips the others. Similar values sit together, so they compress very well. The other side: **reading or changing one single row is slow**.

### 2. Many workers in parallel (MPP)

```text
 client ──► leader node: plans the query, joins the results
               │
   ┌───────────┼───────────┐
 compute 1   compute 2   compute 3      each is divided into slices,
 slice slice slice slice slice slice    and each slice works on its part
```

### 3. Skipping blocks

Data is stored in 1 MB blocks. For each block Redshift remembers the smallest and largest value. If the table is sorted by date, a query for December skips all other blocks without reading them.

## Serverless or provisioned

| | **Redshift Serverless** | **Provisioned cluster** |
|---|---|---|
| You choose | A base size in **RPU** (1 RPU = 16 GB of memory) | Node type and number of nodes |
| Paid for compute | RPU seconds while queries run, **at least 60 seconds** each time | Node hours while the cluster is on; it can be paused |
| Scaling | Automatic | Resize, or concurrency scaling |
| Good for | Starting out, dashboards some hours a day, uneven load | Heavy load all day, with reserved nodes |

**Start with Serverless.** Storage (**Redshift Managed Storage**) is billed separately in both.

- The default base is **128 RPU**, large for a test. The minimum is **4 RPU**; if your region does not accept it, use 8.
- Node types today are **RG** (Graviton, newest) and **RA3**. DC2 and DS2 in old tutorials are previous generations.
- Serverless has two objects: a **namespace** (data, users, keys) and a **workgroup** (compute, network).
- New in 2026, **express configuration** gives a ready endpoint in each region for data that is already in S3 and the Glue catalog. It can't `COPY` into permanent tables, so the lab below uses a normal workgroup.

## Distribution: which slice gets the row?

When two tables are joined, matching rows must be on the same node. If they aren't, Redshift sends rows over the network, and that is slow.

| Style | Rows go | Use it for |
|---|---|---|
| **AUTO** (default) | Redshift decides, and changes it as the table grows | **Almost always** |
| **KEY** | By the hash of one column | Two big tables that are joined on that column |
| **ALL** | A full copy to every node | Medium tables that rarely change and are joined often |
| **EVEN** | Round robin | Tables that are not joined |

A good **distribution key** has many different values, spread evenly, and is the usual join column. A bad one, like `country`, creates **skew**: one slice has most of the rows, and everyone waits for it.

## Sort keys: in which order?

- **`SORTKEY AUTO`** (recommended): Redshift chooses.
- **Compound** (the default type when you name columns): sorted by the first column, then the second. It helps only if the query filters on the **first** column.
- **Interleaved**: equal weight for each column; expensive to maintain, rarely used now.

If you choose by hand, take the column of your usual range filter, most often the **date**.

```sql
CREATE TABLE sales (
  sale_id     bigint        NOT NULL,
  customer_id bigint        NOT NULL,
  sold_on     date          NOT NULL,
  city        varchar(50),
  amount      decimal(12,2) NOT NULL
)
DISTKEY (customer_id)
SORTKEY (sold_on);
```

Without the last two lines you get AUTO for both, which is the better start. Check a table with `SELECT "table", diststyle, sortkey1, skew_rows, unsorted FROM svv_table_info;`.

## Loading data: COPY

**Never load a warehouse row by row.** Put files in S3 and use `COPY`, which reads them with all slices in parallel.

```sql
COPY sales
FROM 's3://notes-redshift-111122223333/sales/'
IAM_ROLE default
FORMAT AS CSV
IGNOREHEADER 1;
```

- The path is a **prefix**: every file under it is loaded.
- `IAM_ROLE default` uses the role attached to the namespace. **Don't put access keys in SQL.**
- `COPY` **appends**. Running it twice gives you duplicates, and no primary key will stop you.

| File type | How to prepare it |
|---|---|
| Parquet, ORC, uncompressed CSV | Large files are split by Redshift (from 128 MB) |
| gzip CSV, JSON | Can't be split: make several files of similar size, 1 MB to 1 GB each |

If a load fails, look at `SYS_LOAD_ERROR_DETAIL`: it shows the file, the line, the column and the reason.

**To update existing rows:** load into a **staging table**, then use `MERGE` in one step.

**Other ways in**

| Way | For |
|---|---|
| **Zero-ETL** from Aurora, RDS, DynamoDB | App data arrives by itself, without a pipeline |
| **Auto-copy job** (`COPY … JOB CREATE`) | New files in S3 are loaded when they appear |
| **Streaming ingestion** | Kinesis and Kafka |
| **Query S3 directly** (external tables, "Spectrum") | Old or rarely used data that stays in S3 |

`UNLOAD` is the opposite of `COPY`: it writes a query result to S3.

**Data sharing** lets another Redshift warehouse, also in another account, query live tables without a copy. A common setup: one warehouse loads the data, and each team reads it with its own compute. **Materialized views** store the result of a heavy query, so that dashboards don't calculate it again each time.

## Hands-on

**Billable:** compute while queries run, storage, S3 and a secret. A **usage limit** stops the workgroup if you forget it. New customers may get a free trial credit; check the console.

### 1. Data and role

```bash
export AWS_REGION=ap-south-1
BUCKET=notes-redshift-111122223333     # use your own account id

cat > sales.csv <<'CSV'
sale_id,customer_id,sold_on,city,amount
1,10,2026-11-03,Pune,250.00
2,11,2026-11-04,Delhi,900.00
3,10,2026-12-01,Pune,120.50
CSV

aws s3 mb s3://$BUCKET
aws s3 cp sales.csv s3://$BUCKET/sales/sales.csv

cat > trust.json <<'JSON'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": ["redshift-serverless.amazonaws.com", "redshift.amazonaws.com"] },
      "Action": "sts:AssumeRole"
    }
  ]
}
JSON

cat > read-bucket.json <<JSON
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["s3:ListBucket", "s3:GetBucketLocation"], "Resource": "arn:aws:s3:::$BUCKET" },
    { "Effect": "Allow", "Action": "s3:GetObject", "Resource": "arn:aws:s3:::$BUCKET/sales/*" }
  ]
}
JSON

ROLE_ARN=$(aws iam create-role --role-name notes-redshift-copy \
  --assume-role-policy-document file://trust.json --query Role.Arn --output text)
aws iam put-role-policy --role-name notes-redshift-copy \
  --policy-name read-sales --policy-document file://read-bucket.json
```

### 2. Namespace and workgroup

```bash
VPC=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true --query 'Vpcs[0].VpcId' --output text)
SUBNETS=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC --query 'Subnets[].SubnetId' --output text)
SG=$(aws ec2 create-security-group --group-name notes-redshift-sg \
  --description "Notes Redshift" --vpc-id $VPC --query GroupId --output text)

aws redshift-serverless create-namespace --namespace-name notes-dw \
  --db-name notesdw \
  --admin-username notesadmin --manage-admin-password \
  --iam-roles "$ROLE_ARN" --default-iam-role-arn "$ROLE_ARN"

WG_ARN=$(aws redshift-serverless create-workgroup --workgroup-name notes-wg \
  --namespace-name notes-dw --base-capacity 4 \
  --subnet-ids $(echo $SUBNETS) --security-group-ids $SG \
  --no-publicly-accessible --query workgroup.workgroupArn --output text)

# stop everything after 4 RPU-hours in one day
aws redshift-serverless create-usage-limit --resource-arn "$WG_ARN" \
  --usage-type serverless-compute --amount 4 --period daily --breach-action deactivate

# repeat until it says AVAILABLE
aws redshift-serverless get-workgroup --workgroup-name notes-wg --query workgroup.status
```

### 3. Run SQL with the Data API

The **Redshift Data API** needs no open port and no driver. Calls are **asynchronous**: you get an id, and ask for the result later.

```bash
SECRET_ARN=$(aws redshift-serverless get-namespace --namespace-name notes-dw \
  --query namespace.adminPasswordSecretArn --output text)

run() {
  aws redshift-data execute-statement --workgroup-name notes-wg --database notesdw \
    --secret-arn "$SECRET_ARN" --sql "$1" --query Id --output text
}

run "CREATE TABLE sales (sale_id bigint NOT NULL, customer_id bigint NOT NULL, sold_on date NOT NULL, city varchar(50), amount decimal(12,2) NOT NULL)"
```

Wait until the first statement is finished before you send the next one that depends on it:

```bash
COPY_ID=$(run "COPY sales FROM 's3://$BUCKET/sales/' IAM_ROLE default FORMAT AS CSV IGNOREHEADER 1")
aws redshift-data describe-statement --id "$COPY_ID" --query '{status:Status,error:Error}'

QUERY_ID=$(run "SELECT city, date_trunc('month', sold_on) AS month, sum(amount) AS total FROM sales GROUP BY 1, 2 ORDER BY 1, 2")
aws redshift-data describe-statement --id "$QUERY_ID" --query Status
aws redshift-data get-statement-result --id "$QUERY_ID" --query Records
```

**Console:** Redshift → Query editor v2 → choose the workgroup → write SQL. This is the nicest way to explore.

### Clean up

```bash
aws redshift-serverless delete-workgroup --workgroup-name notes-wg

# when get-workgroup says that it no longer exists:
aws redshift-serverless delete-namespace --namespace-name notes-dw
aws ec2 delete-security-group --group-id $SG

aws iam delete-role-policy --role-name notes-redshift-copy --policy-name read-sales
aws iam delete-role --role-name notes-redshift-copy
aws s3 rm s3://$BUCKET --recursive
aws s3 rb s3://$BUCKET
rm -f sales.csv trust.json read-bucket.json
```

## What is billed

Compute (RPU seconds or node hours), managed storage per GB-month, manual snapshots, and data copied between regions. See [Redshift pricing](https://aws.amazon.com/redshift/pricing/).

**A trap with Serverless:** every query counts, also `SELECT 1`. A connection pool that sends a health check each minute keeps the warehouse running, and you pay all day.

## Redshift or Athena?

| | Redshift | Athena |
|---|---|---|
| Data | Loaded into Redshift (S3 possible too) | Stays in S3 |
| You pay for | Compute time and storage | Data scanned |
| Best for | Many repeated, complex queries and dashboards | Now-and-then questions on files |

## Common mistakes

- **Using Redshift as the app's database.** Single-row reads and writes are its weak point.
- **Many small `INSERT`s** instead of `COPY`.
- **Trusting `PRIMARY KEY`.** It is only a hint for the planner. If the data has duplicates, results can even be wrong.
- **`SELECT *`** on a wide table. In a columnar store you pay for every column.
- **A hand-picked distribution key with skew.** Begin with AUTO.
- **An open `BEGIN` without `COMMIT`** on Serverless: it keeps using RPUs.
- **New Python UDFs.** Redshift ended support for scalar Python UDFs after 30 June 2026. Use SQL or Lambda UDFs.

---

← [RDS vs Aurora](09-rds-vs-aurora.md) | [Section overview](README.md) · [Quick view](notes.md) | [Amazon ElastiCache](11-amazon-elasticache.md) →
