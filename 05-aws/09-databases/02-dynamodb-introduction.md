# DynamoDB introduction

> Part of **Databases** (GeeksforGeeks AWS tutorial, section 9). Notes are in my own words.

## What it is

**Amazon DynamoDB** is AWS's serverless key-value and document database. There is no server, version or disk to manage. You create a **table** and call an HTTPS API. Reads and writes by key take **single-digit milliseconds**, with a thousand items or a trillion.

The price of that speed: you must read by **key**. There are no joins and no `GROUP BY`, and a filter on another attribute is slow unless you made an index for it.

## Tables, items, attributes

| DynamoDB | Similar in SQL | Difference |
|---|---|---|
| **Table** | Table | Only the key is fixed |
| **Item** | Row | Up to **400 KB**, including attribute names |
| **Attribute** | Column | Each item can have different ones |

**Types:** string `S`, number `N`, binary `B`, boolean `BOOL`, `NULL`, list `L`, map `M`, and sets `SS`, `NS`, `BS`. In the raw API and the CLI, every value carries its type:

```json
{
  "userId": { "S": "u1" },
  "sk": { "S": "NOTE#2026-12-20T10:00:00Z" },
  "title": { "S": "Learn DynamoDB" },
  "minutes": { "N": "45" },
  "links": { "L": [ { "S": "https://aws.amazon.com/dynamodb/" } ] }
}
```

Numbers are sent as strings, so that no precision is lost (up to 38 digits).

## The primary key

You choose it when you create the table and **can't change it later**. There are two forms:

| Form | Made of | One item is found by |
|---|---|---|
| **Simple** | Partition key | The partition key |
| **Composite** | Partition key + sort key | Both together |

**What each part does:**

- The **partition key** (HASH) decides **where** the item lives. DynamoDB hashes it to pick a partition, a piece of storage.
- The **sort key** (RANGE) decides the **order** inside one partition key value. It makes range questions possible: "starts with", "between", "latest 10".

```text
            hash(userId)
  u1 ───────────► partition A:  PROFILE | NOTE#2026-12-20… | NOTE#2026-12-21…   (sorted)
  u2 ───────────► partition B:  PROFILE | NOTE#2026-12-19…
```

All items with the same partition key are an **item collection**. One `Query` reads a sorted slice of one collection.

### Choosing a partition key

- **Many different values**, used fairly evenly: `userId`, `orderId`, `deviceId`.
- **Not** `status`, `country` or today's date: most traffic would hit one value.

Each partition can serve **3,000 read units and 1,000 write units per second**. If one key gets more, requests are throttled even when the table as a whole is quiet. That is a **hot partition**. DynamoDB helps with burst and adaptive capacity, but one single item can't go above the limit.

## Reading: GetItem, Query, Scan

| Call | Reads | Cost grows with |
|---|---|---|
| **GetItem** | One item, by full key | The item's size |
| **Query** | One partition key value, and a range of sort keys | The items it **reads** |
| **Scan** | The **whole table** | The whole table |

A **filter expression** runs **after** the read. If a query reads 1,000 items and the filter keeps 5, you pay for 1,000. Filters save network traffic, not money.

`Query` and `Scan` return at most **1 MB per call**. If there is more, the reply has a `LastEvaluatedKey`; send it back as `ExclusiveStartKey` for the next page.

## Secondary indexes

An index is a second copy of (part of) the data with **another key**. DynamoDB keeps it up to date.

| | **GSI** (global) | **LSI** (local) |
|---|---|---|
| Partition key | Any attribute | Same as the table |
| Sort key | Any attribute | Another one |
| When to create | Any time | Only with the table |
| Strongly consistent read | **No** | Yes |
| Limit | 20 per table (can be raised) | 5 per table |
| Extra catch | Every write to an indexed item also costs a write in the index | One item collection can't pass **10 GB** |

**Use a GSI by default.** Two useful facts:

- An item **without** the index key attribute is simply not in the index. This is a **sparse index**: a cheap list of only the "open" or "featured" items.
- A newer feature: a GSI key can have **up to four attributes** for the partition key and four for the sort key, so you no longer have to glue values together like `REGION#CITY`. The **table's** own key still has one attribute per part.

DynamoDB also has **vector indexes** (2026) for similarity search on embeddings, through the `SearchVectors` call.

## Capacity modes

| | **On-demand** | **Provisioned** |
|---|---|---|
| You set | Nothing | Reads and writes per second |
| You pay for | Each request | The capacity you set, used or not |
| Good for | Most apps, new apps, uneven traffic | Steady, predictable traffic |
| Zero traffic | No request cost, only storage | Still paid |
| Too much traffic | Up to double the earlier peak at once; more within about 30 minutes | Throttled, unless auto scaling adds capacity in time |

**On-demand is what AWS recommends for most tables.** You can put a maximum on it, so that a bug can't create a huge bill. The default table quota is 40,000 read and 40,000 write units per second; it can be raised.

The **always-free tier** (25 GB of storage, 25 read and 25 write units) covers **provisioned** capacity, not on-demand requests.

### Counting units

| Operation | Size step | Units per step |
|---|---|---|
| Strongly consistent read | 4 KB | 1 read |
| Eventually consistent read | 4 KB | **0.5** read |
| Transactional read | 4 KB | 2 reads |
| Write | 1 KB | 1 write |
| Transactional write | 1 KB | 2 writes |

Sizes are **rounded up**. Example, an item of 9 KB:

```text
strong read      9 / 4 -> 3 steps  = 3 read units
eventual read    3 x 0.5           = 1.5 read units
write            9 / 1 -> 9 steps  = 9 write units
```

A `Query` adds up the sizes of all items first and rounds once, so many small items in one query are cheap.

## Consistency

A write is saved in several Availability Zones before you get "OK". A read may ask a copy that is a moment behind.

| Read | What you get | Where |
|---|---|---|
| **Eventually consistent** (default) | May miss a write from a moment ago | Tables, LSI, GSI |
| **Strongly consistent** (`ConsistentRead: true`) | All earlier successful writes; double the price | Tables and LSI, **never a GSI** |

Use a strong read when a stale value would be a real error, for example a balance check. For a feed or a profile page the default is fine.

## Features to know by name

| Feature | What it does |
|---|---|
| **TTL** | Deletes items after a time you store in them. Free, but not exact: it can take a few days |
| **Streams** | An ordered list of changes, kept for 24 hours. Often starts a [Lambda function](../05-lambda-and-containers/README.md) |
| **Transactions** | Up to 100 items and 4 MB, all or nothing, in one region |
| **Global tables** | Copies in several regions, all of them writable. Default: eventual, usually under a second, last writer wins. Optional: strong consistency across regions |
| **DAX** | A cache cluster in your VPC with the DynamoDB API; microsecond reads of eventually consistent data |
| **DynamoDB caching** | A newer serverless choice: a feature of [ElastiCache Serverless](11-amazon-elasticache.md) that also speeds up normal SDK calls |
| **Backups** | On-demand and point-in-time: [DynamoDB backups](05-dynamodb-backups.md) |
| **Standard-IA table class** | Cheaper storage, dearer requests: for data you rarely read |

**Security:** all tables are encrypted at rest. Access is decided by **IAM** alone: there are no database users or passwords. A **gateway VPC endpoint** lets private subnets reach DynamoDB without a NAT gateway (see [VPC](../10-vpc-and-networking/README.md)).

## Limits worth remembering

| Limit | Value |
|---|---|
| Item | 400 KB |
| Partition key / sort key value | 2,048 / 1,024 bytes |
| Query or Scan page | 1 MB |
| `BatchGetItem` | 100 items, 16 MB |
| `BatchWriteItem` | 25 puts or deletes, 16 MB |
| Transaction | 100 items, 4 MB |
| Tables per region | 2,500 (can be raised) |

For something bigger than 400 KB, put the file in [S3](../06-s3/README.md) and store its key in the item.

## When not to use it

- The questions are not known yet, or change every month.
- You need joins, sums and free reports. (A zero-ETL copy to Redshift can help with reports.)
- You need full-text search: send the data to OpenSearch.

## What is billed

Requests (or provisioned capacity), storage, and then each extra: indexes (their own storage and writes), backups, streams reads, global table copies, data leaving the region. See [DynamoDB pricing](https://aws.amazon.com/dynamodb/pricing/).

## Common mistakes

- **Using `Scan` in a request path.** Fine with 100 items, very slow and expensive with 10 million.
- **Thinking a filter makes a query cheap.**
- **Reading a GSI right after a write** and not finding the item. GSIs are always eventually consistent.
- **Ignoring `LastEvaluatedKey`**, so that lists silently stop at 1 MB.
- **A low-variety partition key**, which gives a hot partition.
- **Very large items.** Changing one small field of a 300 KB item still costs 300 write units. Split big text from small, often-changed fields.

---

← [Relational and non-relational on AWS](01-relational-vs-non-relational.md) | [Section overview](README.md) · [Quick view](notes.md) | [Working with DynamoDB tables](03-working-with-dynamodb-tables.md) →
