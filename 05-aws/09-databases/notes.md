# Databases — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Relational and non-relational](01-relational-vs-non-relational.md) | Choose by the questions the app asks; if unsure, PostgreSQL |
| 2 | [DynamoDB introduction](02-dynamodb-introduction.md) | Serverless key-value store: fast by key, no joins |
| 3 | [Working with tables](03-working-with-dynamodb-tables.md) | Query by key, conditional writes instead of locks, GSI for other questions |
| 4 | [NoSQL Workbench](04-nosql-workbench.md) | Desktop app to design and test a model before you create it |
| 5 | [DynamoDB backups](05-dynamodb-backups.md) | PITR for accidents, on-demand for archives; a restore is a new table |
| 6 | [Aurora](06-amazon-aurora.md) | PostgreSQL/MySQL on shared storage: six copies in three AZs |
| 7 | [RDS overview](07-rds-overview-and-creating-an-instance.md) | Managed relational server; full notes in [rds.md](../rds.md) |
| 8 | [RDS backups](08-rds-backups.md) | Automated (0–35 days, any second) and manual snapshots |
| 9 | [RDS vs Aurora](09-rds-vs-aurora.md) | One disk per instance, or one shared volume |
| 10 | [Redshift](10-amazon-redshift.md) | Columnar warehouse for analysis; load with `COPY` |
| 11 | [ElastiCache](11-amazon-elasticache.md) | In-memory cache; cache-aside + TTL |

## Which service when

| Need | Service |
|---|---|
| Normal app, joins, changing questions | **RDS** or **Aurora** |
| Fast failover, many readers, spiky load | **Aurora** |
| SQL with no servers, writes in several regions | **Aurora DSQL** |
| Known key lookups at any scale | **DynamoDB** |
| Reports over billions of rows | **Redshift** |
| Repeated reads, sessions, counters | **ElastiCache** (Valkey) |
| MongoDB / Cassandra / graph / time series | DocumentDB / Keyspaces / Neptune / Timestream for InfluxDB |

## Cheat sheet

```bash
# no-run  (templates)
# DynamoDB
aws dynamodb create-table --table-name T --billing-mode PAY_PER_REQUEST \
  --attribute-definitions AttributeName=pk,AttributeType=S AttributeName=sk,AttributeType=S \
  --key-schema AttributeName=pk,KeyType=HASH AttributeName=sk,KeyType=RANGE
aws dynamodb get-item --table-name T --key file://key.json --consistent-read
aws dynamodb query --table-name T --key-condition-expression 'pk = :p AND begins_with(sk, :s)' \
  --expression-attribute-values file://values.json --no-scan-index-forward
aws dynamodb update-continuous-backups --table-name T \
  --point-in-time-recovery-specification PointInTimeRecoveryEnabled=true
aws dynamodb create-backup --table-name T --backup-name before-change
aws dynamodb restore-table-to-point-in-time --source-table-name T \
  --target-table-name T-restored --use-latest-restorable-time

# Aurora serverless: the cluster (storage), then an instance (compute)
aws rds create-db-cluster --db-cluster-identifier C --engine aurora-postgresql \
  --master-username dbadmin --manage-master-user-password --storage-encrypted \
  --serverless-v2-scaling-configuration MinCapacity=0,MaxCapacity=2
aws rds create-db-instance --db-instance-identifier C-1 --db-cluster-identifier C \
  --engine aurora-postgresql --db-instance-class db.serverless

# RDS
aws rds create-db-snapshot --db-instance-identifier D --db-snapshot-identifier D-before
aws rds restore-db-instance-to-point-in-time --source-db-instance-identifier D \
  --target-db-instance-identifier D-new --use-latest-restorable-time

# Redshift
aws redshift-data execute-statement --workgroup-name W --database dev --sql "SELECT 1"
```

```sql
COPY sales FROM 's3://bucket/sales/' IAM_ROLE default FORMAT AS CSV IGNOREHEADER 1;
```

## Numbers to remember

| DynamoDB | |
|---|---|
| Item / query page | 400 KB / 1 MB |
| 1 read unit | 4 KB strong, or 2 × 4 KB eventual |
| 1 write unit | 1 KB |
| One partition | 3,000 reads and 1,000 writes per second |
| Transaction | 100 items, 4 MB, double price |
| Indexes | 20 GSI, 5 LSI |
| PITR window | 1–35 days |

| Aurora | |
|---|---|
| Copies | 6 in 3 AZs |
| Readers / secondary regions | 15 / 10 |
| Largest volume | 256 TiB |
| 1 ACU | About 2 GiB of memory |
| Wake from pause | About 15 seconds |

## Easy to mix up

| A | B |
|---|---|
| **Query**: one partition key, cheap | **Scan**: whole table, expensive |
| **GSI**: any key, any time, eventual only | **LSI**: same partition key, only at creation, can be strong |
| **On-demand**: pay per request | **Provisioned**: pay for reserved capacity |
| **Multi-AZ**: survive failure | **Read replica**: more reads |
| **DISTKEY**: which node holds the row | **SORTKEY**: the order on disk |
| **Cache-aside**: fill on a miss | **Write-through**: fill on each write |
| **Aurora serverless**: a cluster that resizes | **Aurora DSQL**: another product, no instances |

## Traps to remember

- A DynamoDB **filter does not reduce the cost**; it runs after the read.
- `put-item` **replaces** the item. `update-item` **creates** it if it is missing.
- A GSI read right after a write can miss the item.
- TTL is in **seconds**, and the delete can come days later.
- PITR is **off** by default. `ContinuousBackupsStatus: ENABLED` does not mean PITR.
- Every restore (DynamoDB, RDS, Aurora) makes something **new**; settings such as TTL and alarms don't come back by themselves.
- An Aurora cluster **without an instance** accepts no connections.
- An open connection or RDS Proxy stops Aurora serverless from pausing.
- Redshift does **not enforce** primary keys, and `COPY` run twice loads twice.
- ElastiCache Serverless needs **TLS** and a **cluster** client.
- Multi-AZ, global tables and replicas are **not backups**.

### One line to remember

**Relational when the questions may change, DynamoDB when every question has a key, Redshift for history, a cache only for a measured problem.**

## Practice questions

**1. Your DynamoDB query reads 5,000 items, and a filter returns 10. What do you pay for, and how do you fix it?**

<details><summary>Answer</summary>

For all 5,000, because the filter runs after the read. Put the filtered attribute into a key: a better sort key, or a GSI (a sparse one if only few items qualify).

</details>

**2. A table has the partition key `status`. The total load is low, but requests are throttled. Why?**

<details><summary>Answer</summary>

A hot partition. Few different values send most of the traffic to one partition, and each partition is limited to 3,000 read and 1,000 write units per second. Use a key with many values, such as `orderId`, and make a GSI for status questions.

</details>

**3. Two users edit the same note at once and one edit disappears. How do you prevent this without locks?**

<details><summary>Answer</summary>

Optimistic locking: keep a `version` number and update with the condition `version = :expected`, raising it by one. The second writer gets `ConditionalCheckFailedException`, loads the note again and retries.

</details>

**4. How many units does one 9 KB item cost for a strong read, an eventual read and a write?**

<details><summary>Answer</summary>

Strong: 9 / 4 rounded up = 3. Eventual: half, 1.5. Write: 9 / 1 = 9.

</details>

**5. Why can Aurora fail over faster and add readers more quickly than normal RDS?**

<details><summary>Answer</summary>

All instances use one shared storage volume. A new reader does not copy the data, and a failover only gives a reader the writer role. In normal RDS each instance has its own disk.

</details>

**6. You set the minimum of an Aurora serverless cluster to 0, but it never pauses. What do you check?**

<details><summary>Answer</summary>

Open connections (an idle pool is enough), RDS Proxy, logical replication, a Global Database and zero-ETL integrations. Each of them keeps the instance awake. Also check that the engine version supports 0 ACU.

</details>

**7. A colleague wants to run monthly reports on the production RDS database. What do you suggest?**

<details><summary>Answer</summary>

Not on the primary. For small data, a read replica. For large history and many reports, Redshift, filled by zero-ETL or by files in S3 and `COPY`. Its columnar storage reads only the columns that the query needs.

</details>

**8. In cache-aside, why do you delete the key after a database write, and why do you still need a TTL?**

<details><summary>Answer</summary>

Deleting avoids the case where two writers update the cache in the wrong order. A small race is still possible, and the delete itself can fail, so the TTL makes sure that a stale value disappears after a known time.

</details>
