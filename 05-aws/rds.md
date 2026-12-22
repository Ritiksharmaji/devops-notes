# Amazon RDS (Relational Database Service)

> Notes in my own words. Numbers and defaults checked against the AWS documentation in December 2026.
> Goes with [ECS](ecs.md): the app deployed there uses the database created here. Examples use PostgreSQL.

## Contents

1. [What RDS is](#1-what-rds-is)
2. [The building blocks](#2-the-building-blocks)
3. [Instance classes and storage](#3-instance-classes-and-storage)
4. [Networking](#4-networking)
5. [High availability: Multi-AZ](#5-high-availability-multi-az)
6. [Read replicas](#6-read-replicas)
7. [Backups and restore](#7-backups-and-restore)
8. [Security](#8-security)
9. [Connections and RDS Proxy](#9-connections-and-rds-proxy)
10. [Hands-on: create a database and connect ECS to it](#10-hands-on-create-a-database-and-connect-ecs-to-it)
11. [Upgrades and changes](#11-upgrades-and-changes)
12. [Monitoring and slow queries](#12-monitoring-and-slow-queries)
13. [Cost](#13-cost)
14. [Common errors and fixes](#14-common-errors-and-fixes)
15. [RDS vs Aurora vs DynamoDB vs your own server](#15-rds-vs-aurora-vs-dynamodb-vs-your-own-server)
16. [Quick view](#16-quick-view)
17. [Interview questions](#17-interview-questions)

---

## 1. What RDS is

**Amazon RDS** runs a relational database for you. You still write SQL and design tables. AWS looks after the server.

**Engines:** PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, Db2. **Aurora** (AWS's own engine, compatible with PostgreSQL and MySQL) is part of the same family.

| Job | Database on EC2 | RDS |
|---|---|---|
| Hardware, OS, installing the engine | You | AWS |
| OS and engine patches | You | AWS, in your maintenance window |
| Backups and point-in-time restore | You | AWS, once you set the retention |
| Failover to another data centre | You | AWS, if you turn on Multi-AZ |
| Schema, indexes, slow queries | You | **You** |
| Who can connect, users and grants | You | **You** |

**What you give up:** no SSH to the server, no real superuser (you get a limited master user), and only supported extensions.

## 2. The building blocks

| Term | Meaning |
|---|---|
| **DB instance** | One database server (CPU, memory, storage). It can hold many databases |
| **Endpoint** | The DNS name you connect to. **Always use it, never the IP**: the IP changes at failover |
| **DB subnet group** | The subnets (in at least 2 AZs) where RDS may place the database |
| **Security group** | Firewall: who can reach the port |
| **Parameter group** | Engine settings, such as `max_connections` or `log_min_duration_statement` |
| **Option group** | Extra engine features, mainly for Oracle, SQL Server and MySQL |
| **Snapshot** | A manual backup, kept until you delete it |
| **Maintenance window** | Weekly time slot when AWS may patch |

**Parameter group rules:** you can't edit the **default** group, so create a custom one from the start. **Dynamic** parameters apply at once; **static** ones (such as `max_connections`) need a **reboot**.

**Default ports:** PostgreSQL 5432, MySQL/MariaDB 3306, SQL Server 1433, Oracle 1521.

## 3. Instance classes and storage

### Instance classes

Example: `db.m7g.large` → family `m`, generation `7`, `g` = Graviton (ARM), size `large`.

| Family | Good for |
|---|---|
| `db.t4g`, `db.t3` (burstable) | Dev, test, small apps. Uses **CPU credits**: constant high CPU slows it down or costs extra |
| `db.m…` (general) | Most production apps |
| `db.r…`, `db.x…` (memory) | Large data sets: more of the data fits in RAM |

**Graviton** (`g`) classes usually give better value, and nothing in your SQL changes.

### Storage

| Type | Use |
|---|---|
| **gp3** | The default choice. You set size, IOPS and throughput separately |
| gp2 | Older; IOPS depend on the size. Prefer gp3 |
| **io2 Block Express** | Heavy, delay-sensitive production load; up to 256,000 IOPS |
| io1 | Older provisioned IOPS. Prefer io2 |
| Magnetic | **Retired.** New instances can't use it |

**gp3 for PostgreSQL, MySQL and MariaDB:**

| Size | Baseline | Can you pay for more? |
|---|---|---|
| Under 400 GiB | 3,000 IOPS, 125 MiB/s | No |
| 400 GiB and up | 12,000 IOPS, 500 MiB/s | Yes, up to 64,000 IOPS and 4,000 MiB/s |

So a 390 GiB disk and a 400 GiB disk differ by **four times** in speed.

**Storage autoscaling:** set `--max-allocated-storage` and RDS grows the disk when free space stays under 10% for 5 minutes. Two warnings:

- Storage **only grows**; you can't shrink an instance's allocated storage with a simple modify.
- A full disk stops the database, so keep an alarm on `FreeStorageSpace` as well.

## 4. Networking

- Put the database in **private subnets** with `--no-publicly-accessible`.
- Allow the port **only from the app's security group**, never from `0.0.0.0/0`.
- The subnet group needs subnets in **at least 2 AZs**, even for a single-AZ database.

**How do I connect from my laptop then?** Use a small EC2 "bastion" with Session Manager port forwarding. No open SSH port is needed:

```bash
aws ssm start-session --target i-0123456789abcdef0 \
  --document-name AWS-StartPortForwardingSessionToRemoteHost \
  --parameters '{"host":["notes-db.abc123xyz.ap-south-1.rds.amazonaws.com"],"portNumber":["5432"],"localPortNumber":["5433"]}'
```

Then, in a second terminal, connect to `localhost:5433`.

## 5. High availability: Multi-AZ

**The goal: survive a server or data-centre failure.**

```
        app  ──►  endpoint (DNS name, never changes)
                      │
          ┌───────────┴────────────┐
          ▼                        ▼ after failover
   AZ-a: PRIMARY  ──sync copy──►  AZ-b: STANDBY
```

| | Single-AZ | **Multi-AZ instance** | **Multi-AZ cluster** |
|---|---|---|---|
| Servers | 1 | 1 primary + 1 standby | 1 writer + 2 readers, in 3 AZs |
| Can you read from the extra copies? | – | **No** | **Yes** |
| Copying | – | Synchronous | Semi-synchronous |
| Typical failover | Restore or rebuild: long | 60–120 seconds | Usually under 35 seconds |
| Engines | All | All | PostgreSQL and MySQL |
| Cost | 1× | About 2× | About 3× |

**What happens at failover:** RDS promotes the standby and points the **same DNS name** to it. Open connections **break**. So the app must:

1. use the endpoint name,
2. **reconnect and retry**,
3. not cache DNS for long (Java apps: set a short JVM DNS TTL).

Test it before you need it:

```bash
aws rds reboot-db-instance --db-instance-identifier notes-db --force-failover
```

Multi-AZ is **not a backup**: a bad `DELETE` is copied to the standby at once.

## 6. Read replicas

**The goal: more read capacity.** A replica is a separate instance with its **own endpoint**, updated **asynchronously**.

| | **Multi-AZ (standby)** | **Read replica** |
|---|---|---|
| Purpose | Survive failure | Scale reads |
| Copying | Synchronous | Asynchronous, so it can **lag** |
| Readable | No | Yes |
| Endpoint | Same as the primary | Its own |
| Failover | Automatic | Manual: you **promote** it |
| Another region | No | Yes |

```bash
aws rds create-db-instance-read-replica \
  --db-instance-identifier notes-db-replica \
  --source-db-instance-identifier notes-db
```

- **Automated backups must be on** in the source.
- **The app must send reads to the replica itself**; RDS does not split traffic.
- **Lag trap:** the user saves a profile and the next page reads the replica, which still has the old data. Read your own recent writes from the primary.
- Good for reports, dashboards and search pages. It does **not** help with heavy writes.
- Promoting a replica makes it an independent database, and replication ends for good.

## 7. Backups and restore

| | **Automated backups** | **Manual snapshots** |
|---|---|---|
| Made by | RDS, daily, plus transaction logs every 5 minutes | You |
| Kept for | 0–35 days (0 = off) | Until you delete them |
| Restore to | **Any second** in the window (**PITR**, point-in-time recovery) | The moment of the snapshot |
| After deleting the database | Removed, unless you choose to keep them | Stay |

**Default retention differs:** 7 days if you create it in the console, but only **1 day** with the CLI or API. Set it yourself.

**The key fact:** a restore always creates a **new instance with a new endpoint**. It never overwrites the old one.

```bash
# go back to just before the bad DELETE
aws rds restore-db-instance-to-point-in-time \
  --source-db-instance-identifier notes-db \
  --target-db-instance-identifier notes-db-restored \
  --restore-time 2026-12-22T09:59:00Z \
  --db-subnet-group-name notes-db-subnets \
  --vpc-security-group-ids $DB_SG \
  --db-parameter-group-name notes-pg17
```

Then copy the lost rows back, or point the app at the new endpoint. If you leave out the security group and parameter group, you may get the **default** ones.

**Two numbers to agree with the business:**

- **RPO** (how much data can we lose?): about 5 minutes with PITR.
- **RTO** (how long can we be down?): a restore can take from minutes to hours on a large database. That is why you also want Multi-AZ.

**Practise a restore.** A backup you have never restored is only a hope. For a region-wide failure, copy snapshots or backups to a second region.

## 8. Security

| Layer | What to do |
|---|---|
| Network | Private subnets; security group open only to the app |
| At rest | **Encrypt with KMS** when you create it |
| In transit | Require TLS and verify the certificate |
| Login | Secrets Manager or IAM authentication |
| Inside the database | A separate app user with few rights; never use the master user in the app |
| Accidents | Deletion protection on; final snapshot on delete |

**Encryption at rest** covers storage, logs, backups, snapshots and replicas. You **can't switch it on for an existing instance** with a modify. Build an encrypted copy instead, with a blue/green deployment, an encrypted replica, or a snapshot copy and restore.

**TLS:** RDS for PostgreSQL **15 and later refuses plain connections by default** (`rds.force_ssl = 1`). Encrypting is not enough; also check who you are talking to:

| `sslmode` | Encrypted | Checks the certificate | Checks the host name |
|---|---|---|---|
| `require` | Yes | No | No |
| `verify-ca` | Yes | Yes | No |
| **`verify-full`** | Yes | Yes | Yes |

**Passwords, two ways:**

1. **Secrets Manager.** With `--manage-master-user-password`, RDS creates the master password and **rotates it every 7 days** by default. You never see or store it.
2. **IAM database authentication.** The app asks AWS for a **15-minute token** and uses it as the password. The token matters only at login; open connections continue. Available for PostgreSQL, MySQL and MariaDB.

## 9. Connections and RDS Proxy

Each PostgreSQL connection is a **server process** that uses memory. `max_connections` depends on the instance's memory, so a small instance allows few.

**The sum to do every time:**

```
app copies × pool size per copy  <  max_connections − a reserve for admins
      10   ×        5            =  50
```

**RDS Proxy** sits between the app and the database and **shares** a small set of database connections among many clients.

- **Use it for** Lambda, many small ECS tasks, apps that open and close connections often, and faster recovery at failover.
- **Skip it** for a few long-running servers with a good pool.
- It costs extra, and it must be in the **same VPC** as the database.
- **Pinning:** some session features (such as `SET` or temporary tables) tie a client to one connection, which removes the benefit.

## 10. Hands-on: create a database and connect ECS to it

**Billable.** Clean up at the end. The shell variables `$VPC`, `$PRIV_A`, `$PRIV_B` and `$APP_SG` come from [ecs.md, step 4](ecs.md#step-4-security-groups-and-load-balancer). Create only the variables and `app-sg` first, then return here.

### Step 1: network

```bash
aws rds create-db-subnet-group --db-subnet-group-name notes-db-subnets \
  --db-subnet-group-description "Private subnets for RDS" \
  --subnet-ids $PRIV_A $PRIV_B

export DB_SG=$(aws ec2 create-security-group --group-name db-sg \
  --description "RDS" --vpc-id $VPC --query GroupId --output text)

aws ec2 authorize-security-group-ingress --group-id $DB_SG \
  --protocol tcp --port 5432 --source-group $APP_SG
```

### Step 2: parameter group

```bash
aws rds create-db-parameter-group --db-parameter-group-name notes-pg17 \
  --db-parameter-group-family postgres17 --description "Notes PG 17"

# log every query slower than 500 ms
aws rds modify-db-parameter-group --db-parameter-group-name notes-pg17 \
  --parameters "ParameterName=log_min_duration_statement,ParameterValue=500,ApplyMethod=immediate"
```

### Step 3: the database

```bash
aws rds create-db-instance \
  --db-instance-identifier notes-db \
  --engine postgres --engine-version 17 \
  --db-instance-class db.t4g.micro \
  --db-name notesdb \
  --master-username notesadmin \
  --manage-master-user-password \
  --allocated-storage 20 --max-allocated-storage 100 --storage-type gp3 \
  --storage-encrypted \
  --db-subnet-group-name notes-db-subnets \
  --vpc-security-group-ids $DB_SG \
  --db-parameter-group-name notes-pg17 \
  --no-publicly-accessible \
  --backup-retention-period 7 \
  --copy-tags-to-snapshot \
  --deletion-protection

aws rds wait db-instance-available --db-instance-identifier notes-db

export DB_HOST=$(aws rds describe-db-instances --db-instance-identifier notes-db \
  --query 'DBInstances[0].Endpoint.Address' --output text)
```

For production, add `--multi-az` and use a `db.m` or `db.r` class.

### Step 4: log in as the master user

```bash
export MASTER_SECRET=$(aws rds describe-db-instances --db-instance-identifier notes-db \
  --query 'DBInstances[0].MasterUserSecret.SecretArn' --output text)

curl -o global-bundle.pem https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem

# run this from inside the VPC, for example from the bastion
PGPASSWORD=$(aws secretsmanager get-secret-value --secret-id $MASTER_SECRET --query SecretString --output text | jq -r .password) \
psql "host=$DB_HOST port=5432 dbname=notesdb user=notesadmin sslmode=verify-full sslrootcert=global-bundle.pem"
```

Through the port-forward of section 4, the host is `localhost`, so the name check fails. Use `sslmode=verify-ca` there.

### Step 5: make a limited app user

```sql
CREATE ROLE notes_app LOGIN;

CREATE TABLE note (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  title      text        NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);

GRANT USAGE ON SCHEMA public TO notes_app;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO notes_app;

-- also cover tables that this user creates later
ALTER DEFAULT PRIVILEGES IN SCHEMA public
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO notes_app;
```

Set the password with psql's `\password notes_app`. It asks for the password and sends it already hashed, so it doesn't appear in the logs.

The app can now read and write rows, but can't create or drop tables.

### Step 6: store the app login and give it to ECS

Put the login in a file, so the password doesn't stay in your shell history. `app-db.json`:

```json
{ "username": "notes_app", "password": "the-password-you-typed" }
```

```bash
aws secretsmanager create-secret --name notes/app-db --secret-string file://app-db.json --query ARN --output text
rm app-db.json
```

Put that ARN and `$DB_HOST` into `taskdef.json`, as shown in [ecs.md, section 4](ecs.md#4-task-definition). When `curl http://$URL/time` returns a time, ECS and RDS are connected.

**Why not give the app the RDS-managed master secret?** Two reasons: the master user has too many rights, and its password rotates every 7 days while ECS reads secrets only at start, so the app would fail after a rotation.

### Step 7: clean up

```bash
aws rds modify-db-instance --db-instance-identifier notes-db --no-deletion-protection --apply-immediately
aws rds delete-db-instance --db-instance-identifier notes-db \
  --final-db-snapshot-identifier notes-db-final
aws rds wait db-instance-deleted --db-instance-identifier notes-db
aws rds delete-db-subnet-group --db-subnet-group-name notes-db-subnets
aws rds delete-db-parameter-group --db-parameter-group-name notes-pg17
aws ec2 delete-security-group --group-id $DB_SG
aws secretsmanager delete-secret --secret-id notes/app-db --recovery-window-in-days 7
```

The final snapshot is also billed. Delete it when you are sure you don't need the data.

## 11. Upgrades and changes

| Upgrade | Example | Risk |
|---|---|---|
| **Minor** | 17.5 → 17.6 | Low: fixes only. Can be automatic |
| **Major** | 16 → 17 | Higher: test first. Never automatic while the version is in standard support |

**`--apply-immediately` or not?** Without it, most changes wait for the **maintenance window**. With it, they start now, and some (such as a new instance class) cause **downtime**.

**Blue/green deployment** is the safe way to do a major upgrade (PostgreSQL, MySQL, MariaDB):

1. RDS makes a full copy (**green**) and keeps it in sync with production (**blue**).
2. Upgrade and test green.
3. **Switch over**: usually under a minute, with no data loss and the **same endpoint names**.
4. Keep the old one until you are sure, then delete it.

**Don't stay on old versions.** After standard support ends, RDS moves you to **Extended Support**, which is **charged per vCPU-hour**, for up to 3 years.

| Version | RDS standard support ends |
|---|---|
| PostgreSQL 14 | 28 February 2027 |
| PostgreSQL 15 | 29 February 2028 |
| PostgreSQL 16 | 28 February 2029 |
| PostgreSQL 17 | 28 February 2030 |
| PostgreSQL 18 | 28 February 2031 |
| MySQL 8.4 | 31 July 2029 |

## 12. Monitoring and slow queries

| Tool | Shows |
|---|---|
| **CloudWatch metrics** | CPU, memory, storage, connections, IOPS |
| **Enhanced Monitoring** | Operating system detail, down to 1 second |
| **CloudWatch Database Insights** | Which SQL and which waits load the database (the home of the older Performance Insights) |
| **Database logs** | Errors and slow queries |

**Alarms to set:**

| Metric | Warn when |
|---|---|
| `CPUUtilization` | Above 80% for 10 minutes |
| `FreeStorageSpace` | Below 15–20% of the disk |
| `FreeableMemory` | Low and still falling |
| `DatabaseConnections` | Above 80% of `max_connections` |
| `ReadLatency`, `WriteLatency` | Well above your normal level |
| `ReplicaLag` | More than your app can accept |
| `CPUCreditBalance` (t classes) | Close to 0 |

**When the database is slow:** find the top query in Database Insights → run `EXPLAIN (ANALYZE, BUFFERS)` → add an index or rewrite it → only **then** think about a bigger instance.

```sql
-- what is running now, longest first
SELECT pid, now() - query_start AS running_for, state, wait_event_type, left(query, 80) AS query
FROM pg_stat_activity
WHERE state <> 'idle' AND pid <> pg_backend_pid()
ORDER BY running_for DESC;

-- connections by user and state
SELECT usename, state, count(*)
FROM pg_stat_activity
GROUP BY usename, state
ORDER BY count(*) DESC;
```

## 13. Cost

**You pay for:** instance hours, storage, extra IOPS, backup storage above the free amount, data transfer, and any proxy or Extended Support.

- **Reserved Instances** (1 or 3 years) for databases that always run.
- **Graviton** and **gp3** are usually cheaper for the same work.
- **Single-AZ for dev**, Multi-AZ for production.
- **Stop** dev databases when not used. Storage is still billed, and RDS **starts it again after 7 days**.
- Delete old manual snapshots; they never expire.

## 14. Common errors and fixes

| Error | Usual cause | Fix |
|---|---|---|
| **Connection timed out** | Network: security group, wrong VPC, or no route | Allow the port from `app-sg` in `db-sg` |
| **Connection refused** | Wrong port, or the database is restarting | Check the endpoint, port and status |
| `password authentication failed` | Wrong or rotated password | Check the secret; redeploy the ECS tasks |
| `no pg_hba.conf entry … no encryption` | Client is not using TLS | Turn on SSL in the client |
| `self-signed certificate in certificate chain` | Client doesn't trust the RDS CA | Give it `global-bundle.pem`. Don't turn the check off |
| `remaining connection slots are reserved` / `too many clients` | Too many connections | Smaller pools, fewer tasks, or RDS Proxy |
| `permission denied for table` | App user has no grant | `GRANT`, and set default privileges |
| Status `storage-full` | Disk is full | Raise the storage; turn on autoscaling |
| Fast in the morning, slow later (t class) | CPU credits ran out | Move to a `db.m` class |
| Parameter change has no effect | Static parameter | Reboot; check for `pending-reboot` |

**Timeout or refused?** *Timeout* = the packet never arrived (firewall). *Refused* = it arrived, but nothing was listening there.

## 15. RDS vs Aurora vs DynamoDB vs your own server

| | **RDS** | **Aurora** | **DynamoDB** | **Database on EC2** |
|---|---|---|---|---|
| Type | Relational | Relational (PostgreSQL/MySQL compatible) | NoSQL key-value | Anything |
| Storage | A disk per instance | Shared, 6 copies in 3 AZs, grows by itself | Fully managed | You manage it |
| Failover | 1–2 minutes (instance) | Usually under a minute with a replica | Nothing to do | You build it |
| Read replicas | Separate copies, more lag | Up to 15 on the same storage, little lag | – | You build it |
| Cost | Lower to start | Higher, but strong at scale | Pay per request or capacity | Cheapest bill, most work |
| Choose when | Normal apps, known engine | Busy or critical systems | Simple lookups at huge scale | You need full control |

## 16. Quick view

- RDS runs the **server**; you own the **schema, queries and access**.
- **Multi-AZ = survive failure** (synchronous, standby not readable). **Read replica = more reads** (asynchronous, own endpoint).
- **Neither one is a backup.**
- Restore always makes a **new instance and endpoint**.
- CLI backup default is only **1 day**: set 7 or more.
- Private subnets, and the port open only to the **app's security group**.
- **Encrypt when you create it**; you can't just switch it on later.
- PostgreSQL 15+ needs **TLS**. Use `verify-full` with the RDS CA file.
- App uses a **limited user**, not the master user.
- **Copies × pool size < `max_connections`**. RDS Proxy for many short clients.
- gp3 gets four times faster at **400 GiB**.
- **Blue/green** for major upgrades. Leave old versions before Extended Support fees start.
- Timeout = security group. Refused = port or database down.

## 17. Interview questions

<details><summary><b>1. Multi-AZ or read replica: what is the difference?</b></summary>

Multi-AZ is for availability: a synchronous standby in another AZ, automatic failover, same endpoint, and not readable in the instance version. A read replica is for scaling reads: asynchronous, own endpoint, can lag, and is promoted by hand. Many production systems use both.
</details>

<details><summary><b>2. What happens to the app during a failover?</b></summary>

RDS promotes the standby and moves the DNS name to it, usually in 60–120 seconds. Existing connections drop. The app must reconnect with retries, use the endpoint name and not cache DNS for long.
</details>

<details><summary><b>3. Someone ran DELETE without WHERE at 10:00. What do you do?</b></summary>

Stop further writes if possible. Use point-in-time recovery to create a new instance at 09:59, check the data, then copy the lost rows back into production. Multi-AZ and replicas don't help, because they copied the delete too.
</details>

<details><summary><b>4. How do you encrypt an existing unencrypted database?</b></summary>

It can't be switched on in place. Create an encrypted copy with a blue/green deployment, an encrypted read replica that you promote, or a snapshot copied with a KMS key and restored. Then move the app over.
</details>

<details><summary><b>5. ECS can't connect to RDS. How do you debug it?</b></summary>

Read the error first. Timeout: check that the database security group allows the port from the task's security group, and that both are in the same or connected VPCs. Refused: port or database status. Authentication failed: the secret or a rotation. An encryption message: TLS settings. Too many clients: pool sizes.
</details>

<details><summary><b>6. Reads are slow. What do you try, in order?</b></summary>

Find the slow query, read its plan, add an index or rewrite it. Then cache results that repeat. Then add a read replica if some lag is fine. A bigger instance comes last, or as a quick temporary fix.
</details>

<details><summary><b>7. When do you need RDS Proxy?</b></summary>

When many short-lived clients open connections, such as Lambda or many small tasks, or when you want smoother failovers. A few long-running servers with good pools don't need it.
</details>

<details><summary><b>8. How do you do a major version upgrade with little downtime?</b></summary>

A blue/green deployment: RDS keeps an upgraded copy in sync, you test it, then switch over, usually in under a minute with the same endpoints. Check extensions and query plans first, and keep the old environment until you are sure.
</details>
