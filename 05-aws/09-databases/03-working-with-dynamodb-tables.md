# Working with DynamoDB tables

> Part of **Databases** (GeeksforGeeks AWS tutorial, section 9). Notes are in my own words.

**Billable, but very cheap at this size:** on-demand requests are charged one by one, and storage above the free 25 GB. Clean up at the end. Examples use region `ap-south-1`.

The table holds users and their notes. The words *partition key*, *GSI* and *consistency* are explained in the [introduction](02-dynamodb-introduction.md).

## 1. Create a table

You describe **only the key attributes**. All other attributes appear when you write them.

```bash
export AWS_REGION=ap-south-1

aws dynamodb create-table \
  --table-name notes-items \
  --attribute-definitions AttributeName=userId,AttributeType=S AttributeName=sk,AttributeType=S \
  --key-schema AttributeName=userId,KeyType=HASH AttributeName=sk,KeyType=RANGE \
  --billing-mode PAY_PER_REQUEST \
  --tags Key=project,Value=notes

aws dynamodb wait table-exists --table-name notes-items

aws dynamodb describe-table --table-name notes-items \
  --query 'Table.{status:TableStatus,keys:KeySchema,billing:BillingModeSummary.BillingMode}'

aws dynamodb list-tables
```

- `HASH` is the partition key and `RANGE` is the sort key.
- `PAY_PER_REQUEST` is on-demand mode. For provisioned mode use `--billing-mode PROVISIONED --provisioned-throughput ReadCapacityUnits=5,WriteCapacityUnits=5`.
- `create-table` returns before the table is ready. Always **wait** in scripts.

**Console:** DynamoDB → Tables → Create table → name, partition key, sort key → Default settings.

## 2. Put items

```bash
aws dynamodb put-item --table-name notes-items \
  --item '{"userId":{"S":"u1"},"sk":{"S":"PROFILE"},"email":{"S":"asha@example.com"},"noteCount":{"N":"0"}}' \
  --condition-expression 'attribute_not_exists(userId)'

cat > note.json <<'JSON'
{
  "userId":    { "S": "u1" },
  "sk":        { "S": "NOTE#2026-12-20T10:00:00Z" },
  "title":     { "S": "Learn DynamoDB" },
  "tag":       { "S": "aws" },
  "version":   { "N": "1" }
}
JSON

aws dynamodb put-item --table-name notes-items --item file://note.json
```

**`put-item` replaces the whole item** if the key exists, without a warning. The condition `attribute_not_exists(userId)` turns it into "create only": if an item with this key is already there, the call fails with `ConditionalCheckFailedException`.

For many items, use `batch-write-item` (up to 25 per call). It is **not** a transaction, and the reply can contain `UnprocessedItems` that you must send again.

## 3. Get one item

```bash
cat > key.json <<'JSON'
{ "userId": { "S": "u1" }, "sk": { "S": "NOTE#2026-12-20T10:00:00Z" } }
JSON

aws dynamodb get-item --table-name notes-items --key file://key.json

aws dynamodb get-item --table-name notes-items --key file://key.json \
  --consistent-read \
  --projection-expression 'title, #t' \
  --expression-attribute-names '{"#t":"tag"}' \
  --return-consumed-capacity TOTAL
```

- You need the **full key**, both parts.
- A **projection** returns fewer attributes, but you still pay for the full item.
- `--return-consumed-capacity TOTAL` shows the cost of a call. Use it while you learn.
- If nothing matches, there is **no error**, just an empty reply.

## 4. Query

A query needs **one exact partition key value**. The sort key can be a range.

```bash
# the 10 newest notes of one user
aws dynamodb query --table-name notes-items \
  --key-condition-expression 'userId = :u AND begins_with(sk, :p)' \
  --expression-attribute-values '{":u":{"S":"u1"},":p":{"S":"NOTE#"}}' \
  --no-scan-index-forward \
  --max-items 10
```

| Sort key condition | Example |
|---|---|
| `=` `<` `<=` `>` `>=` | `sk > :s` |
| `BETWEEN` | `sk BETWEEN :from AND :to` |
| `begins_with` | `begins_with(sk, :p)` |

There is no `ends_with` and no `contains` for keys. Because the sort key contains an ISO date, text order **is** time order, and `--no-scan-index-forward` gives newest first.

**Expression placeholders:** `:name` stands for a **value** and `#name` for an **attribute name**. You need `#` when the name is one of DynamoDB's reserved words, such as `name`, `status`, `count`, `data` or `views`.

## 5. Update

`update-item` changes some attributes and leaves the others.

```bash
aws dynamodb update-item --table-name notes-items --key file://key.json \
  --update-expression 'SET title = :t, version = version + :one REMOVE draft' \
  --condition-expression 'attribute_exists(sk) AND version = :expected' \
  --expression-attribute-values '{":t":{"S":"DynamoDB basics"},":one":{"N":"1"},":expected":{"N":"1"}}' \
  --return-values ALL_NEW
```

| Clause | Does |
|---|---|
| `SET a = :v` | Sets or replaces; also `SET n = n + :x` and `SET a = if_not_exists(a, :v)` |
| `REMOVE a` | Deletes the attribute |
| `ADD n :x` | Adds to a number (a missing one starts at 0) or to a set |
| `DELETE s :x` | Takes values out of a set |

**Trap:** `update-item` **creates** the item if the key doesn't exist. `attribute_exists(sk)` in the condition stops that.

## 6. Conditional writes

DynamoDB checks the condition and writes in **one atomic step** on the item. This replaces locks.

| Need | Condition |
|---|---|
| Create, never overwrite | `attribute_not_exists(userId)` |
| Update, never create | `attribute_exists(userId)` |
| Don't go below zero | `stock >= :n` |
| Don't overwrite someone else's edit | `version = :expected` |

The last one is **optimistic locking**: read the item with version 1, write "only if the version is still 1", and set it to 2. If another user saved first, your write fails, and you read again. Compare that with a naive read-then-write, where the second save silently wins.

## 7. Add an index later (GSI)

Question: "all notes with the tag `aws`, over all users". The table key can't answer it, so add a GSI.

```bash
cat > gsi.json <<'JSON'
[
  {
    "Create": {
      "IndexName": "byTag",
      "KeySchema": [
        { "AttributeName": "tag", "KeyType": "HASH" },
        { "AttributeName": "sk", "KeyType": "RANGE" }
      ],
      "Projection": { "ProjectionType": "INCLUDE", "NonKeyAttributes": ["title"] }
    }
  }
]
JSON

aws dynamodb update-table --table-name notes-items \
  --attribute-definitions AttributeName=tag,AttributeType=S AttributeName=sk,AttributeType=S \
  --global-secondary-index-updates file://gsi.json

aws dynamodb describe-table --table-name notes-items \
  --query 'Table.GlobalSecondaryIndexes[].{name:IndexName,status:IndexStatus}'

# when the status is ACTIVE
aws dynamodb query --table-name notes-items --index-name byTag \
  --key-condition-expression '#t = :t' \
  --expression-attribute-names '{"#t":"tag"}' \
  --expression-attribute-values '{":t":{"S":"aws"}}'
```

- The status goes from `CREATING` to `ACTIVE` while existing items are copied in.
- The **projection** decides what the index stores: `KEYS_ONLY`, `INCLUDE` or `ALL`. A GSI query can't return an attribute that is not projected.
- The `PROFILE` item has no `tag`, so it is not in the index: a **sparse** index.
- One call can create or delete only **one** GSI.

## 8. Expire items (TTL)

Choose an attribute that holds a Unix time in **seconds**, as a number.

```bash
aws dynamodb update-time-to-live --table-name notes-items \
  --time-to-live-specification Enabled=true,AttributeName=expiresAt

EXPIRES=$(( $(date +%s) + 3600 ))
aws dynamodb put-item --table-name notes-items \
  --item "{\"userId\":{\"S\":\"u1\"},\"sk\":{\"S\":\"SESSION#abc\"},\"expiresAt\":{\"N\":\"$EXPIRES\"}}"
```

TTL deletes cost nothing, but they happen **some time after** the date, possibly days. So check the date yourself when you read:

```bash
aws dynamodb query --table-name notes-items \
  --key-condition-expression 'userId = :u AND begins_with(sk, :p)' \
  --filter-expression 'expiresAt > :now' \
  --expression-attribute-values "{\":u\":{\"S\":\"u1\"},\":p\":{\"S\":\"SESSION#\"},\":now\":{\"N\":\"$(date +%s)\"}}"
```

**Trap:** JavaScript's `Date.now()` is in **milliseconds**. That number is far in the future as seconds, so the item never expires.

## 9. The same from Node.js (SDK v3)

```bash
# no-run  (installs packages)
npm init -y
npm install @aws-sdk/client-dynamodb @aws-sdk/lib-dynamodb
```

`client-dynamodb` is the low-level client. `lib-dynamodb` adds the **Document Client**, which lets you use plain JavaScript values instead of `{ "S": "…" }`.

```js
// file: notes-repo.mjs
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import {
  DynamoDBDocumentClient, GetCommand, PutCommand, QueryCommand,
  TransactWriteCommand, UpdateCommand,
} from "@aws-sdk/lib-dynamodb";

const TABLE = process.env.TABLE ?? "notes-items";

// Create the client once and reuse it. Credentials come from the
// environment (aws login, ECS task role, Lambda role), never from code.
const db = DynamoDBDocumentClient.from(new DynamoDBClient({}), {
  marshallOptions: { removeUndefinedValues: true },
});

export async function createUser(userId, email) {
  await db.send(new PutCommand({
    TableName: TABLE,
    Item: { userId, sk: "PROFILE", email, noteCount: 0 },
    ConditionExpression: "attribute_not_exists(userId)",
  }));
}

// Both writes happen, or neither does.
export async function createNote(userId, { title, tag }, now = new Date()) {
  const note = { userId, sk: `NOTE#${now.toISOString()}`, title, tag, version: 1 };
  await db.send(new TransactWriteCommand({
    TransactItems: [
      { Put: {
          TableName: TABLE,
          Item: note,
          ConditionExpression: "attribute_not_exists(userId)",
      } },
      { Update: {
          TableName: TABLE,
          Key: { userId, sk: "PROFILE" },
          UpdateExpression: "SET noteCount = noteCount + :one",
          ConditionExpression: "attribute_exists(userId) AND noteCount < :max",
          ExpressionAttributeValues: { ":one": 1, ":max": 1000 },
      } },
    ],
  }));
  return note;
}

export async function getNote(userId, sk) {
  const { Item } = await db.send(new GetCommand({ TableName: TABLE, Key: { userId, sk } }));
  return Item ?? null;
}

// One page, newest first. Pass `next` back in to get the following page.
export async function listNotes(userId, { limit = 20, next } = {}) {
  const page = await db.send(new QueryCommand({
    TableName: TABLE,
    KeyConditionExpression: "userId = :u AND begins_with(sk, :p)",
    ExpressionAttributeValues: { ":u": userId, ":p": "NOTE#" },
    ScanIndexForward: false,
    Limit: limit,
    ExclusiveStartKey: next,
  }));
  return { notes: page.Items, next: page.LastEvaluatedKey };
}

export async function renameNote(note, title) {
  try {
    const { Attributes } = await db.send(new UpdateCommand({
      TableName: TABLE,
      Key: { userId: note.userId, sk: note.sk },
      UpdateExpression: "SET title = :t, version = version + :one",
      ConditionExpression: "attribute_exists(userId) AND version = :expected",
      ExpressionAttributeValues: { ":t": title, ":one": 1, ":expected": note.version },
      ReturnValues: "ALL_NEW",
    }));
    return Attributes;
  } catch (err) {
    if (err.name === "ConditionalCheckFailedException") {
      throw new Error("The note was changed by someone else. Load it again.");
    }
    throw err;
  }
}
```

```js
// file: demo.mjs
import { createUser, createNote, getNote, listNotes, renameNote } from "./notes-repo.mjs";

const user = "u2";
await createUser(user, "ravi@example.com");
await createNote(user, { title: "First note", tag: "aws" }, new Date("2026-12-20T10:00:00Z"));
await createNote(user, { title: "Second note" }, new Date("2026-12-21T10:00:00Z"));

const { notes } = await listNotes(user);
console.log(notes.map((n) => n.title));          // newest first

const first = await getNote(user, notes[1].sk);
await renameNote(first, "First note, edited");    // version 1 -> 2
await renameNote(first, "Too late").catch((e) => console.log(e.message));
```

Run it with `AWS_REGION=ap-south-1 node demo.mjs`. It should print:

```text
[ 'Second note', 'First note' ]
The note was changed by someone else. Load it again.
```

**Good to know**

- The SDK **retries** throttled calls by itself, with a growing delay.
- With a network timeout you don't know if the write happened. Conditions make a retry safe.
- `removeUndefinedValues: true` avoids an error when an optional field, like `tag` above, is `undefined`.

## Transactions

`TransactWriteCommand` groups up to **100 items (4 MB)**, in one or more tables of one account and region: `Put`, `Update`, `Delete`, and `ConditionCheck` (check an item without changing it).

- It costs **double** the write units.
- You can't use the same item twice in one transaction.
- On failure you get `TransactionCanceledException`, and `CancellationReasons` in the error tells you which part failed.
- Pass a `ClientRequestToken` to make a repeat of the same request harmless for 10 minutes.

Use a transaction when two items must agree. If one item is enough, a conditional write is cheaper.

## Single-table design, in brief

The table above already stores **two kinds of items** under one partition key: `PROFILE` and `NOTE#…`. Going further, one table can hold the whole app, with general key names such as `pk` and `sk`.

| pk | sk | What it is |
|---|---|---|
| `USER#u1` | `PROFILE` | A user |
| `USER#u1` | `NOTE#2026-12-20…` | One of the user's notes |
| `NOTE#n77` | `COMMENT#2026-12-21…` | A comment on a note |

**How to design it**

1. List every question the app asks ("the user with the latest 10 notes", "comments of a note").
2. Give each one a key: a table key or a GSI.
3. Store together what is read together.

| For | Against |
|---|---|
| Related items in one fast query | Hard to read and to learn |
| Fewer tables to watch | A new question may mean rewriting old items |
| | One backup, one stream and one encryption key for everything |

**It is a choice, not a rule.** If you never read two kinds of items together, separate tables are simpler and just as fast.

## Least-privilege IAM policy for the app

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem", "dynamodb:Query", "dynamodb:PutItem",
        "dynamodb:UpdateItem", "dynamodb:DeleteItem"
      ],
      "Resource": [
        "arn:aws:dynamodb:ap-south-1:111122223333:table/notes-items",
        "arn:aws:dynamodb:ap-south-1:111122223333:table/notes-items/index/*"
      ]
    }
  ]
}
```

The index has its **own ARN**; forgetting it is a common `AccessDeniedException`. There is no `Scan` and no `DeleteTable` here on purpose. A transaction needs the permissions of the operations inside it.

## Test without AWS

**DynamoDB local** is an official free emulator. It ignores real credentials and stores data on your machine.

```bash
# no-run  (starts a local container)
docker run -d --name ddb-local -p 127.0.0.1:8000:8000 amazon/dynamodb-local
aws dynamodb list-tables --endpoint-url http://localhost:8000
```

In Node.js pass `new DynamoDBClient({ endpoint: "http://localhost:8000", region: "local" })`. It has no point-in-time recovery, so test backups in a real account.

## Common mistakes

- **Expecting `put-item` to merge.** It replaces the item, so missing attributes are gone. Use `update-item`.
- **Reading, adding 1 in code, and writing back.** Two requests at once lose a count. Use `SET n = n + :one`.
- **`ValidationException: The provided key element does not match the schema`**: you sent only one part of a composite key, or the wrong type.
- **`Attribute name is a reserved keyword`**: use a `#name` placeholder.
- **Using `Limit` with a filter** and expecting that many results. `Limit` counts items **read**, before the filter.

## Clean up

```bash
aws dynamodb delete-table --table-name notes-items
aws dynamodb wait table-not-exists --table-name notes-items
rm -f note.json key.json gsi.json
```

---

← [DynamoDB introduction](02-dynamodb-introduction.md) | [Section overview](README.md) · [Quick view](notes.md) | [NoSQL Workbench](04-nosql-workbench.md) →
