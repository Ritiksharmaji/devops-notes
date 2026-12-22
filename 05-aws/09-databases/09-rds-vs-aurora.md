# RDS vs Aurora

> Part of **Databases** (GeeksforGeeks AWS tutorial, section 9). Notes are in my own words.

## First, clear up the names

Aurora is **part of** the RDS service: same console, same `aws rds` commands. So "RDS vs Aurora" really means:

> the **community engine** (PostgreSQL, MySQL…) on one server with its own disk, **or** AWS's **Aurora engine** on shared, distributed storage.

Your SQL and drivers are the same on both. The difference is under the hood; see [the storage design](06-amazon-aurora.md#the-storage-design-the-main-idea).

## Side by side

| | **RDS for PostgreSQL / MySQL** | **Aurora** |
|---|---|---|
| Engines | Also MariaDB, Oracle, SQL Server, Db2 | Only PostgreSQL and MySQL compatible |
| Storage | One EBS volume per instance, you set the size and IOPS | One shared volume, six copies in three AZs, grows and shrinks by itself |
| Largest size | 64 TiB for one gp3 or io2 volume | 256 TiB on recent versions |
| Standby | A Multi-AZ standby that you pay for, not readable (two-instance form) | Any reader is also a standby |
| Failover | 60–120 s (instance), usually under 35 s (Multi-AZ cluster) | Usually under 60 s, often under 30 s, if there is a reader |
| Read replicas | Up to 15, each with a full copy; lag can grow to seconds or more | Up to 15 on the same storage; lag usually well under 100 ms |
| One address for all readers | No (except a Multi-AZ cluster) | Yes, the reader endpoint |
| Automatic sizing of compute | No | Yes, Aurora serverless, down to 0 |
| Several regions | Cross-region read replica, you promote it | Global Database, lag about a second, managed failover |
| Fast clone | No | Yes |
| Rewind in place | No | Backtrack (MySQL only) |
| New community versions | Sooner | Usually later |
| I/O cost | gp3 has no charge per request | Per request, or included with I/O-Optimized |

## Which one when

| Situation | Choice |
|---|---|
| Small app, steady load, tight budget | **RDS** on `db.t4g` or `db.m` |
| You need Oracle, SQL Server, Db2 or MariaDB | **RDS** (the only choice) |
| You need an extension that Aurora doesn't have, or the newest version right away | **RDS** |
| Many reads, several readers | **Aurora** |
| Failover must be as short as possible | **Aurora** with a reader in another AZ |
| Load with high peaks and quiet nights | **Aurora serverless** |
| Dev databases that sleep most of the day | **Aurora serverless** with minimum 0 |
| Disaster recovery in another region within minutes | **Aurora Global Database** |
| Data size hard to predict | **Aurora** |

**A simple rule:** start with RDS when one server is clearly enough. Move to Aurora when you can name the feature that you need.

## About speed and price

- AWS says Aurora can reach **up to 6× the throughput** of standard PostgreSQL or MySQL on similar hardware. That is a benchmark with many parallel clients. A slow query without an index stays slow on both. **Test with your own load.**
- For the same instance size, Aurora costs more per hour. But compare **complete** setups. RDS Multi-AZ pays for two instances and two disks, and the standby does no work. Aurora with a writer and one reader also has two instances, but the reader can serve traffic, and the storage is paid once.
- With Aurora Standard, a query that reads the whole table again and again shows up on the **I/O** line of the bill.

Compare on the [RDS](https://aws.amazon.com/rds/pricing/) and [Aurora](https://aws.amazon.com/rds/aurora/pricing/) pricing pages, for your region.

## Moving from RDS to Aurora

| Way | Downtime | How |
|---|---|---|
| **Snapshot** | From the snapshot until the new cluster is ready | Take a snapshot of the RDS instance and restore it as an Aurora cluster |
| **Aurora read replica** | Short | Create an Aurora cluster as a **replica** of the RDS instance, let it catch up, stop writes, promote it, switch the app |

```bash
# no-run  (template: Aurora replica of an existing RDS for PostgreSQL instance)
SOURCE_ARN=$(aws rds describe-db-instances --db-instance-identifier notes-quick \
  --query 'DBInstances[0].DBInstanceArn' --output text)

aws rds create-db-cluster --db-cluster-identifier notes-move \
  --engine aurora-postgresql --engine-version <same-major-version-as-the-source> \
  --replication-source-identifier "$SOURCE_ARN" \
  --db-subnet-group-name notes-quick-subnets \
  --storage-encrypted --kms-key-id alias/aws/rds
aws rds create-db-instance --db-instance-identifier notes-move-1 \
  --db-cluster-identifier notes-move --engine aurora-postgresql --db-instance-class db.r7g.large

# when the lag is zero and the app has stopped writing
aws rds promote-read-replica-db-cluster --db-cluster-identifier notes-move
```

**Going back is harder.** Aurora's storage can't be restored as a normal RDS instance. You need a dump and restore, or logical replication.

## Common mistakes

- **Choosing Aurora for a tiny app "because it is better"** and paying for features nobody uses.
- **Choosing Aurora for speed when an index is missing.**
- **Comparing an Aurora cluster with a single-AZ RDS instance** on price. They don't offer the same safety.
- **Thinking Aurora scales writes with more readers.** There is still **one writer**.

---

← [RDS backups](08-rds-backups.md) | [Section overview](README.md) · [Quick view](notes.md) | [Amazon Redshift](10-amazon-redshift.md) →
