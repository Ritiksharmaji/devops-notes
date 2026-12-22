# Amazon Aurora

> Part of **Databases** (GeeksforGeeks AWS tutorial, section 9). Notes are in my own words.

## What it is

**Amazon Aurora** is AWS's own relational database engine. To your app it looks like **PostgreSQL** or **MySQL**: same drivers, same SQL. Inside, AWS replaced the storage part with a distributed one. Aurora is managed through RDS, so the commands start with `aws rds`.

Read [Amazon RDS](../rds.md) first. Networking, security groups, secrets, TLS and parameter groups work the same way and are not repeated here.

## The storage design (the main idea)

In normal RDS, each instance has **its own disk**. In Aurora, all instances share **one storage volume**.

```text
             writer            reader            reader        compute: DB instances
               │                 │                 │
     ┌─────────┴─────────────────┴─────────────────┴─────────┐
     │                 one cluster volume                    │   storage
     │     AZ-a: 2 copies   AZ-b: 2 copies   AZ-c: 2 copies  │
     └───────────────────────────────────────────────────────┘
```

- Data is kept in **six copies over three AZs**, even with a single instance.
- The volume **grows by itself**, up to 256 TiB on recent versions, and shrinks when you drop data. You never set a disk size.
- You pay for **one** volume, not once per instance.

What follows from this:

| Fact | Result |
|---|---|
| Readers don't copy the data | Adding a reader is quick, and replica lag is usually well under 100 ms |
| A reader already sees all data | Failover only promotes it: usually under 60 seconds, often under 30 |
| Storage is separate from compute | Backups are continuous and don't slow the database |
| A copy can share unchanged pages | **Cloning** a huge database takes little time and little extra space |

## Cluster, instances and endpoints

A **DB cluster** = the volume + one **writer** + up to **15 Aurora Replicas** (readers). Connect to endpoints, never to a fixed instance:

| Endpoint | Goes to | Use for |
|---|---|---|
| **Cluster** (writer) | The current writer | All writes, and reads that must be fresh |
| **Reader** | Spreads **connections** over the readers | Read-only work |
| **Custom** | A group you choose | Reports on bigger readers |
| **Instance** | One instance | Debugging |

The reader endpoint balances **connections, not queries**. One long-lived connection pool can end up on one reader.

**High availability needs at least two instances in different AZs.** With only a writer, the data is safe, but if the instance fails Aurora must rebuild it, usually in less than 10 minutes. With a reader it only has to promote. A **failover priority** from 0 (first) to 15 decides which reader is chosen.

## Aurora Serverless

You can run an instance at a fixed size (`db.r…`), or as class **`db.serverless`**, which changes its size by itself. The docs now simply say *Aurora serverless*; you will also hear **Serverless v2**. (The old v1 is gone.)

- The unit is the **ACU**: about 2 GiB of memory with matching CPU and network.
- You set a minimum and a maximum. Scaling moves in steps as small as **0.5 ACU** and doesn't break connections.
- The range is 0 to 256 ACUs on many versions, and up to 384 on the newest ones.
- **Minimum 0** turns on **auto-pause**: with no connections for the time you set, the instance pauses and you pay only for storage. The next connection wakes it in about **15 seconds**, so client timeouts must be longer than that.

**What silently prevents a pause:** any open connection (also an idle pool), **RDS Proxy**, logical replication, being part of a Global Database, and a zero-ETL integration.

| Load | Choose |
|---|---|
| Dev and test, used some hours a day | Serverless, minimum 0 |
| Production with peaks | Serverless, minimum high enough to keep your data in memory |
| High and steady all day | Provisioned instances, maybe with a reservation |

You can mix both kinds in one cluster.

**Express configuration** (Aurora PostgreSQL) creates a ready serverless cluster in seconds, by default **without a VPC**: you reach it over the internet with IAM tokens. Handy for experiments. For a normal production app inside a VPC, keep the setup below.

## Hands-on: a small serverless cluster

**Billable:** ACU time, storage and I/O. The minimum of 0 stops the compute cost when idle. Clean up at the end.

We use the **RDS Data API**, which runs SQL through an HTTPS call with IAM. So the database needs no open port at all.

```bash
export AWS_REGION=ap-south-1

# the default VPC is enough for a test; use private subnets for real work
VPC=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true --query 'Vpcs[0].VpcId' --output text)
SUBNETS=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC --query 'Subnets[].SubnetId' --output text)

aws rds create-db-subnet-group --db-subnet-group-name notes-aurora-subnets \
  --db-subnet-group-description "Notes Aurora" --subnet-ids $(echo $SUBNETS)

# a security group without inbound rules: nobody can connect to the port
SG=$(aws ec2 create-security-group --group-name notes-aurora-sg \
  --description "Notes Aurora" --vpc-id $VPC --query GroupId --output text)

# 1. the cluster: storage, endpoints, settings
aws rds create-db-cluster --db-cluster-identifier notes-aurora \
  --engine aurora-postgresql \
  --database-name notesdb \
  --master-username notesadmin --manage-master-user-password \
  --serverless-v2-scaling-configuration MinCapacity=0,MaxCapacity=2,SecondsUntilAutoPause=600 \
  --db-subnet-group-name notes-aurora-subnets \
  --vpc-security-group-ids $SG \
  --storage-encrypted \
  --backup-retention-period 7 \
  --enable-http-endpoint

# 2. at least one instance: the compute
aws rds create-db-instance --db-instance-identifier notes-aurora-1 \
  --db-cluster-identifier notes-aurora \
  --engine aurora-postgresql \
  --db-instance-class db.serverless \
  --no-publicly-accessible
aws rds wait db-instance-available --db-instance-identifier notes-aurora-1
```

**A cluster without an instance is storage only.** Forgetting step 2 is the classic beginner error: the cluster says "available" but nothing answers.

(`$(echo $SUBNETS)` splits the list into separate words in both bash and zsh.)

Run SQL:

```bash
CLUSTER_ARN=$(aws rds describe-db-clusters --db-cluster-identifier notes-aurora \
  --query 'DBClusters[0].DBClusterArn' --output text)
SECRET_ARN=$(aws rds describe-db-clusters --db-cluster-identifier notes-aurora \
  --query 'DBClusters[0].MasterUserSecret.SecretArn' --output text)

sql() {
  aws rds-data execute-statement --resource-arn "$CLUSTER_ARN" --secret-arn "$SECRET_ARN" \
    --database notesdb --format-records-as JSON --sql "$1"
}

sql "CREATE TABLE note (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, title text NOT NULL)"
sql "INSERT INTO note (title) VALUES ('hello aurora')"
sql "SELECT * FROM note"
```

If the cluster is paused, the first call may fail while it wakes up. Wait a few seconds and try again.

Add a reader for high availability, and look at the endpoints:

```bash
aws rds create-db-instance --db-instance-identifier notes-aurora-2 \
  --db-cluster-identifier notes-aurora --engine aurora-postgresql \
  --db-instance-class db.serverless --promotion-tier 1 --no-publicly-accessible
aws rds wait db-instance-available --db-instance-identifier notes-aurora-2

aws rds describe-db-clusters --db-cluster-identifier notes-aurora \
  --query 'DBClusters[0].{writer:Endpoint,reader:ReaderEndpoint}'

# practise a failover
aws rds failover-db-cluster --db-cluster-identifier notes-aurora
```

**Console:** RDS → Create database → Aurora (PostgreSQL Compatible) → Dev/Test → Serverless → set the capacity range.

### Clean up

Delete the instances first, then the cluster.

```bash
aws rds delete-db-instance --db-instance-identifier notes-aurora-2
aws rds delete-db-instance --db-instance-identifier notes-aurora-1
aws rds wait db-instance-deleted --db-instance-identifier notes-aurora-2
aws rds wait db-instance-deleted --db-instance-identifier notes-aurora-1

aws rds delete-db-cluster --db-cluster-identifier notes-aurora --skip-final-snapshot
aws rds wait db-cluster-deleted --db-cluster-identifier notes-aurora

aws rds delete-db-subnet-group --db-subnet-group-name notes-aurora-subnets
aws ec2 delete-security-group --group-id $SG
```

`--skip-final-snapshot` is fine for a test. For real data use `--final-db-snapshot-identifier` instead.

## Backups, clones, backtrack

| Feature | What it does |
|---|---|
| **Automated backups** | Always on, 1–35 days, restore to any second into a **new cluster**. Default: 1 day with the CLI, 7 in the console |
| **Snapshot** | Kept until you delete it |
| **Clone** | A fast copy that shares unchanged data. Perfect for testing a migration on real-size data |
| **Backtrack** (Aurora **MySQL** only) | Rewinds the **same** cluster in time, without a restore. You must turn it on beforehand |

## Global Database

One **primary** region takes the writes, and up to **10 secondary** regions hold read-only copies. Copying happens in the storage layer, typically in **less than a second**.

```text
 ap-south-1 (primary: writes + reads) ──storage replication──► eu-west-1 (secondary: reads)
```

| Operation | When | Data loss |
|---|---|---|
| **Switchover** | Planned, everything healthy | None |
| **Failover** | The primary region is down | Usually seconds of data |

- The **global writer endpoint** follows the primary, so the app doesn't need a new address.
- **Write forwarding** lets a secondary accept writes and send them to the primary. The write is still slow, because it travels.
- You pay for instances and storage in **each** region, plus replicated writes.

```bash
# no-run  (template: adds a second region to an existing cluster)
aws rds create-global-cluster --global-cluster-identifier notes-global \
  --source-db-cluster-identifier "$CLUSTER_ARN"
aws rds create-db-cluster --region eu-west-1 --db-cluster-identifier notes-aurora-eu \
  --engine aurora-postgresql --global-cluster-identifier notes-global
```

## Aurora DSQL, in brief

**Aurora DSQL** is a different product with a similar name: a **serverless, distributed** SQL database that speaks the PostgreSQL protocol (compatible with version 16).

| | Aurora | Aurora DSQL |
|---|---|---|
| Servers | You create instances (fixed or serverless) | None |
| Writers | One | Any endpoint, also in several regions at once |
| Two transactions change the same row | One **waits** for the lock | One **fails at commit** with error `40001`; the app must **retry** |
| Login | Password or IAM | IAM tokens only |
| PostgreSQL features | Full, with many extensions | A subset: one database per cluster, no temporary tables, no `TRUNCATE`; check each extension you need |
| Limits to know | – | 3,000 changed rows per transaction, 5 minutes per transaction, 1 hour per connection |

Earlier articles say DSQL has no foreign keys, triggers or PL/pgSQL. **It supports them now**, so always check the current docs. Use random keys such as UUIDs: a counter makes all inserts fight for the same place.

```bash
# billable beyond the monthly free amount
DSQL_ID=$(aws dsql create-cluster --no-deletion-protection-enabled --query identifier --output text)
aws dsql wait cluster-active --identifier "$DSQL_ID"
aws dsql get-cluster --identifier "$DSQL_ID" --query status
aws dsql delete-cluster --identifier "$DSQL_ID"
```

## What is billed

| Part | How |
|---|---|
| Compute | Instance hours, or ACU hours for serverless |
| Storage | GB per month that you use |
| I/O | Per million requests with **Aurora Standard**; included with **I/O-Optimized** (higher compute and storage price) |
| Backups | Beyond the free part |
| Global Database | Everything in each region, plus replicated writes |

AWS's own hint: if I/O is **25% or more** of the Aurora bill, I/O-Optimized is probably cheaper. See [Aurora pricing](https://aws.amazon.com/rds/aurora/pricing/).

## Common mistakes

- **One instance only, and calling it highly available.**
- **Sending everything to the writer endpoint**, so that the readers do nothing.
- **Reading your own fresh write from the reader endpoint.** The lag is small, but it is not zero.
- **Minimum 0 with a connection pool that never closes.** The database never pauses.
- **A very low minimum in production.** The cache is small and the first minutes of a peak are slow.
- **Mixing up Aurora and Aurora DSQL.**

---

← [DynamoDB backups](05-dynamodb-backups.md) | [Section overview](README.md) · [Quick view](notes.md) | [RDS overview and creating an instance](07-rds-overview-and-creating-an-instance.md) →
