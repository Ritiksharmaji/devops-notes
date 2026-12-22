# Relational and non-relational databases on AWS

> Part of **Databases** (GeeksforGeeks AWS tutorial, section 9). Notes are in my own words.

## The short version

A **relational** database keeps data in tables with a fixed schema, and joins them with SQL. A **non-relational** (NoSQL) database drops part of that (joins, the fixed schema, or both) and in return is very good at **one kind of access**.

On AWS the question is not only "SQL or NoSQL". You choose a **service**, and each one is built for a certain shape of data.

| | Relational | Non-relational |
|---|---|---|
| Schema | Fixed, checked by the database | Flexible; the app is responsible |
| You design from | The **data** (entities and relations) | The **questions** the app will ask |
| Joins | Yes | Usually no: store data together instead |
| New kind of query later | Easy: write SQL, maybe add an index | Can need a new index or a new table design |
| Growing | Mostly a bigger machine, plus read replicas | Data is split over many machines |
| Transactions | Any rows, any tables | Often limited (DynamoDB: 100 items) |
| Main AWS services | RDS, Aurora, Aurora DSQL, Redshift | DynamoDB, DocumentDB, ElastiCache, Neptune, Keyspaces |

Two old "facts" that are no longer true:

- **"NoSQL has no transactions or strong consistency."** DynamoDB has ACID transactions, and strongly consistent reads if you ask for them.
- **"SQL can't scale writes out."** Aurora DSQL is a distributed SQL database that does this.

## Which service for which job

| The job | Service | Kind |
|---|---|---|
| Normal web app: users, orders, payments, reports | **RDS** (PostgreSQL, MySQL, MariaDB, Oracle, SQL Server, Db2) | Relational |
| Same, but more reads, faster failover, or load that goes up and down | **Aurora** (PostgreSQL or MySQL compatible) | Relational |
| New app that wants PostgreSQL-style SQL with no servers, or writes in several regions | **Aurora DSQL** | Relational, distributed |
| Reports over billions of rows | **Redshift** | Relational, columnar |
| Known lookups by key at any scale: carts, sessions, devices | **DynamoDB** | Key-value and document |
| An app already written for MongoDB | **DocumentDB** | Document |
| Speeding up another database; counters; leaderboards | **ElastiCache** | In-memory |
| Valkey/Redis commands as the **main** durable database | **MemoryDB**, or ElastiCache with durability on | In-memory |
| Friends of friends, fraud rings | **Neptune** | Graph |
| An app already written for Cassandra | **Keyspaces** | Wide-column |
| Metrics and sensor readings over time | **Timestream for InfluxDB** | Time-series |

### Services you may still see in old tutorials

| Service | Status (December 2026) | Use instead |
|---|---|---|
| **Timestream for LiveAnalytics** | Closed to new customers since 20 June 2025 | Timestream for InfluxDB |
| **QLDB** (ledger database) | Shut down | A relational database with an audit table |

## How to choose

```text
Do I need reports over huge history?            -> Redshift, fed from the app database
Do I know every query, and each one has a key?  -> DynamoDB is a good fit
Do I need joins, or will questions change a lot? -> relational
    small to medium, steady load                 -> RDS
    many readers, fast failover, spiky load      -> Aurora
    no servers at all, or multi-region writes    -> Aurora DSQL (check its limits)
Is one query slow and asked again and again?    -> keep the database, add ElastiCache
```

**If you are not sure, start with PostgreSQL on RDS or Aurora.** You can ask it new questions later without redesigning the data. DynamoDB is wonderful when you know the access patterns, and painful when you guess them.

## The same data in both styles

A notes app: users write notes.

**Relational.** Two tables, one relation:

```sql
CREATE TABLE app_user (
  id    bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email text NOT NULL UNIQUE
);

CREATE TABLE note (
  id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id    bigint NOT NULL REFERENCES app_user (id),
  title      text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now()
);

-- a question nobody planned for: easy
SELECT u.email, count(*) AS notes
FROM app_user u JOIN note n ON n.user_id = u.id
GROUP BY u.email ORDER BY notes DESC;
```

**DynamoDB.** One group of items per user, so that the common question ("this user with the latest notes") is **one** fast read:

| userId (partition key) | sk (sort key) | Other attributes |
|---|---|---|
| `u1` | `PROFILE` | email, noteCount |
| `u1` | `NOTE#2026-12-20T10:00:00Z` | title, tag |
| `u1` | `NOTE#2026-12-21T09:30:00Z` | title, tag, body |

Here `noteCount` is **stored**, because DynamoDB has no `GROUP BY`. The app must keep it correct (see [transactions](03-working-with-dynamodb-tables.md#transactions)).

## Using more than one

Real systems often mix them. The rule: **one service owns each piece of data**, and the others hold copies.

```text
app ──► Aurora (owner of orders)
 │         └── zero-ETL ──► Redshift   (copy, for reports)
 ├────► ElastiCache                    (copy, short-lived)
 └────► DynamoDB (owner of sessions and carts)
```

Each extra database adds cost, monitoring, backups and one more thing that can be out of date. Add one because of a real problem, not because of a diagram.

## Common mistakes

- **Choosing DynamoDB "because it scales"** and then needing joins, search and ad-hoc reports.
- **Running heavy reports on the live app database.** One big query slows down every user. Use a replica, or Redshift.
- **Treating "schemaless" as "no design".** The schema moves into your code, and old items keep their old shape.
- **Treating a cache as the owner of the data.** Without durability, a cache may lose data at any time.
- **Installing a database on EC2 by default.** Do it only if you need something the managed service doesn't allow.

---

[Section overview](README.md) · [Quick view](notes.md) | [DynamoDB introduction](02-dynamodb-introduction.md) →
