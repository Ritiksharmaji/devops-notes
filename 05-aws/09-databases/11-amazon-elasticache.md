# Amazon ElastiCache (my addition)

> Part of **Databases** (GeeksforGeeks AWS tutorial, section 9). Notes are in my own words.

## What it is and why

**Amazon ElastiCache** is a managed **in-memory** key-value store. Reading from memory takes **less than a millisecond**, where a database query takes several, or hundreds for a heavy one.

You put it **next to** a database, to:

- answer the same question many times without asking the database again,
- keep short-lived data: sessions, one-time codes, rate-limit counters,
- use special structures: leaderboards (sorted sets), queues, pub/sub.

**Cache only when there is a measured reason.** First try an index. A cache adds a second copy that can be **out of date**.

## The three engines

| | **Valkey** | **Redis OSS** | **Memcached** |
|---|---|---|---|
| What it is | The open-source continuation of Redis, started in 2024 after Redis changed its licence | The older engine; AWS offers versions up to 7.x | A simple, older cache |
| Data types | Strings, hashes, lists, sets, sorted sets, streams… | Same family | Strings and objects only |
| Replication and failover | Yes | Yes | No |
| Backup | Yes | Yes | Only for serverless |
| Pub/sub, Lua | Yes | Yes | No |
| Multi-threaded | I/O threads | I/O threads | Yes |
| New features (search, vectors, durability) | **Yes** | No | No |

**Choose Valkey for new work.** It understands Redis commands, so most Redis clients just work, and an existing Redis OSS cache can be upgraded to it. Choose Memcached only if you already use it or want nothing but simple `get` and `set`.

**Old versions cost more.** Redis OSS 4 and 5 left standard support on 31 January 2026, and version 6 leaves it on 31 January 2027. After that, AWS adds a paid **Extended Support** charge.

## Serverless or node-based

| | **Serverless** | **Node-based** |
|---|---|---|
| You choose | A name | Node type, shards, replicas, AZs |
| Scaling | Automatic | You resize, or set up auto scaling |
| Availability | Several AZs always, 99.99% SLA | You must add replicas and Multi-AZ |
| Encryption | Always on, in transit and at rest | You turn it on |
| Paid for | GB-hours stored + requests (**ECPU**) | Node hours |
| Minimum billed | 100 MB for Valkey, 1 GB for Redis OSS and Memcached | One node |
| Only here | Public endpoint (Valkey 9, IAM login), DynamoDB caching | Durability, Global Datastore, data tiering |

AWS recommends **Serverless for most workloads**. Node-based can be cheaper when the load is steady and the memory is well used.

Two technical points about Serverless:

- It always runs in **cluster mode** with **TLS**. Use a cluster client and turn TLS on. A client without TLS simply **hangs**.
- It uses port **6379** for reads and writes and **6380** for reads from replicas. Open both in the security group.

## Is my data safe in a cache?

Normally **no**. When memory is full, keys are **evicted**, and a failure can lose recent writes. So the database stays the owner, and the app must work, only slower, with an **empty** cache.

Since **Valkey 9.0**, a node-based cluster can turn on **durability**, a log across AZs. Synchronous mode loses no confirmed write; asynchronous mode can lose up to 10 seconds. **MemoryDB** is the older AWS service for the same need.

## Caching patterns

| Pattern | How | Good | Bad |
|---|---|---|---|
| **Cache-aside** (lazy loading) | The app asks the cache; on a miss it reads the database and stores the result | Only needed data is cached; survives a cache failure | The first read is slow; data can be stale until the TTL |
| **Write-through** | Every write goes to the database and the cache | Cache is fresh | Slower writes; caches data nobody reads |
| **Write-behind** | Write to the cache, save to the database later | Very fast writes | Data loss if the cache fails |
| **TTL** | Each key expires by itself | Limits how old data can be | You must choose the number |

**The usual answer: cache-aside + a TTL + delete the key when the data changes.**

```text
read:   app ─► cache ── hit ──► return
                 └─ miss ─► database ─► save in cache with a TTL ─► return
write:  app ─► database ─► delete the key in the cache
```

**Why delete the key and not update it?** Two writes at the same time can reach the cache in the wrong order and leave the old value there. After a delete, the next read loads the current value. A small race remains (a slow reader can store an old value just after the delete), and the TTL limits how long that lasts.

## Cache-aside in Node.js

This helper knows nothing about ElastiCache. It needs an object with `get`, `set` and `del`, which makes it easy to test.

```js
// file: cache-aside.mjs
const inFlight = new Map();

export async function cacheAside(cache, key, ttlSeconds, load) {
  try {
    const hit = await cache.get(key);
    if (hit !== null) return JSON.parse(hit);
  } catch (err) {
    console.warn("cache read failed, using the database:", err.message);
  }

  // Ten requests miss at the same moment? Only the first one runs the query.
  if (inFlight.has(key)) return inFlight.get(key);

  const work = (async () => {
    const value = (await load()) ?? null;         // null is cached too: "not found"
    const jitter = Math.floor(Math.random() * ttlSeconds * 0.1);
    try {
      await cache.set(key, JSON.stringify(value), ttlSeconds + jitter);
    } catch (err) {
      console.warn("cache write failed:", err.message);
    }
    return value;
  })();

  inFlight.set(key, work);
  try {
    return await work;
  } finally {
    inFlight.delete(key);
  }
}

export async function invalidate(cache, key) {
  try {
    await cache.del(key);
  } catch (err) {
    console.warn("cache delete failed, the TTL will fix it:", err.message);
  }
}
```

Three details that matter in production:

1. **A cache error is not an app error.** Every cache call has its own `try`.
2. **Jitter:** a random extra time, so that thousands of keys don't expire in the same second.
3. **`inFlight`** stops a **stampede**, where one popular key expires and all requests hit the database together. It works per process; with 10 containers you get at most 10 queries.

Now the real connection, with **Valkey GLIDE**, the open-source client that AWS supports. The login uses **IAM**, so there is no password to store:

```js
// file: valkey.mjs
import { GlideClusterClient, ServiceType, TimeUnit } from "@valkey/valkey-glide";

// Create it once when the app starts, and share it.
const client = await GlideClusterClient.createClient({
  addresses: [{ host: process.env.CACHE_HOST, port: 6379 }],
  useTLS: true,
  requestTimeout: 500, // ms: a slow cache must not block the app
  credentials: {
    username: "notes-app",
    iamConfig: {
      clusterName: "notes-cache",
      service: ServiceType.Elasticache,
      region: process.env.AWS_REGION,
    },
  },
});

export const cache = {
  get: (key) => client.get(key),
  set: (key, value, ttl) =>
    client.set(key, value, { expiry: { type: TimeUnit.Seconds, count: ttl } }),
  del: (key) => client.del([key]),
};
```

And in the app (`pool` is a normal `pg` pool):

```js
// file: notes-service.mjs
import { cacheAside, invalidate } from "./cache-aside.mjs";
import { cache } from "./valkey.mjs";
import { pool } from "./db.mjs";

const keyOf = (id) => `notes:v1:note:${id}`;

export function getNote(id) {
  return cacheAside(cache, keyOf(id), 300, async () => {
    const { rows } = await pool.query("SELECT id, title FROM note WHERE id = $1", [id]);
    return rows[0];
  });
}

export async function renameNote(id, title) {
  await pool.query("UPDATE note SET title = $2 WHERE id = $1", [id, title]);
  await invalidate(cache, keyOf(id)); // after the database write, not before
}
```

**Key names:** use a pattern such as `app:version:type:id`. If the shape of the value changes, raise `v1` to `v2`, and old entries are ignored.

## Hands-on: a serverless Valkey cache

**Billable** from the first hour, even when empty (100 MB minimum). Clean up at the end.

```bash
export AWS_REGION=ap-south-1
VPC=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true --query 'Vpcs[0].VpcId' --output text)
SUBNET_A=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC --query 'Subnets[0].SubnetId' --output text)
SUBNET_B=$(aws ec2 describe-subnets --filters Name=vpc-id,Values=$VPC --query 'Subnets[1].SubnetId' --output text)

APP_SG=$(aws ec2 create-security-group --group-name notes-cache-app \
  --description "App" --vpc-id $VPC --query GroupId --output text)
CACHE_SG=$(aws ec2 create-security-group --group-name notes-cache-sg \
  --description "Cache" --vpc-id $VPC --query GroupId --output text)
aws ec2 authorize-security-group-ingress --group-id $CACHE_SG \
  --protocol tcp --port 6379-6380 --source-group $APP_SG

# a user that logs in with IAM and may only touch keys that start with notes:
aws elasticache create-user --user-id notes-app --user-name notes-app \
  --engine valkey --authentication-mode Type=iam \
  --access-string "on ~notes:* +@all -@dangerous"
aws elasticache create-user-group --user-group-id notes-cache-users \
  --engine valkey --user-ids notes-app

aws elasticache create-serverless-cache --serverless-cache-name notes-cache \
  --engine valkey --major-engine-version 8 \
  --cache-usage-limits 'DataStorage={Maximum=1,Unit=GB},ECPUPerSecond={Maximum=1000}' \
  --user-group-id notes-cache-users \
  --subnet-ids $SUBNET_A $SUBNET_B \
  --security-group-ids $CACHE_SG

# repeat until the status is available
aws elasticache describe-serverless-caches --serverless-cache-name notes-cache \
  --query 'ServerlessCaches[0].{status:Status,host:Endpoint.Address}'
```

- For IAM login, the **user id and user name must be identical**, and the app's IAM role needs `elasticache:Connect` on both the cache and the user.
- The **usage limits** protect the bill. At the storage maximum, keys that have a TTL are evicted; at the ECPU maximum, requests are throttled.

The policy for the app role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "elasticache:Connect",
      "Resource": [
        "arn:aws:elasticache:ap-south-1:111122223333:serverlesscache:notes-cache",
        "arn:aws:elasticache:ap-south-1:111122223333:user:notes-app"
      ]
    }
  ]
}
```

The cache is reachable only **from inside the VPC**, so run the app on ECS or EC2 with the `notes-cache-app` security group. A Lambda function must be attached to the VPC.

**Console:** ElastiCache → Valkey caches → Create cache → Serverless.

### Clean up

```bash
aws elasticache delete-serverless-cache --serverless-cache-name notes-cache

# when describe-serverless-caches no longer finds the cache:
aws elasticache delete-user-group --user-group-id notes-cache-users
aws elasticache delete-user --user-id notes-app
aws ec2 delete-security-group --group-id $CACHE_SG
aws ec2 delete-security-group --group-id $APP_SG
```

## ElastiCache in front of DynamoDB

DynamoDB is already fast, so most apps need no cache. If the same items are read again and again, there are two ready-made choices:

| | **DAX** | **DynamoDB caching** (ElastiCache Serverless) |
|---|---|---|
| Capacity | You choose nodes | Serverless |
| Code | Replace the client with the DAX client | Install the integration client at startup; normal SDK calls stay |
| Network | VPC only | VPC or public endpoint |

Both are **write-through**. DynamoDB caching must be enabled **when the cache is created**.

## What to watch

| Metric | Meaning |
|---|---|
| Hit rate (`CacheHitRate`) | Low: wrong keys, TTL too short, or data that shouldn't be cached |
| `Evictions` | Rising: not enough memory |
| `ElastiCacheProcessingUnits`, `BytesUsedForCache` | Your bill, for Serverless |

## Common mistakes

- **No TTL.** Stale data stays forever and memory fills up.
- **`KEYS *` in production.** It blocks the server. Use `SCAN`.
- **A new connection per request.** TLS and login make it slow. Create one client and share it.
- **`CROSSSLOT` errors:** in cluster mode, a command with several keys needs them in the same slot. Use a hash tag, for example `cart:{u1}:items` and `cart:{u1}:total`.
- **Caching private data under a shared key**, so that one user sees another user's page. Put the user id in the key.
- **Depending on the cache to stay up.** Test the app once with the cache switched off.

---

← [Amazon Redshift](10-amazon-redshift.md) | [Section overview](README.md) · [Quick view](notes.md)
