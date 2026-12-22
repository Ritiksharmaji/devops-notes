# NoSQL Workbench

> Part of **Databases** (GeeksforGeeks AWS tutorial, section 9). Notes are in my own words.

## What it is

**NoSQL Workbench for DynamoDB** is a free desktop app from AWS for macOS, Windows and Linux. You use it to **design** tables, **test** the design with sample data, and **run** queries on real tables.

Why have a special tool? In DynamoDB you must get the keys right **before** you have data. A design on paper looks fine until you try to answer the fifth question. Workbench lets you try all the questions first, with no AWS account.

| Part | What you do there |
|---|---|
| **Data modeler** | Draw tables and GSIs, add sample items, write down the access patterns and run them against the sample data |
| **Operation builder** | Connect to a real table or to DynamoDB local, build a request in a form, run it, and get the **code** for it |
| **DynamoDB local** | An emulator that comes with the app; one switch turns it on. It needs Java 17 or newer |

Old tutorials also describe a separate **Visualizer**. Its job, seeing sample data by table, by index and by facet, is now described as part of the data modeler.

## Install

Download it only from the [official page](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/workbench.settingup.html). There are separate files for Macs with Intel and with Apple silicon. On newer Ubuntu versions the AppImage needs the `libfuse2` package.

## Design a model, step by step

Example: the notes app from [Working with DynamoDB tables](03-working-with-dynamodb-tables.md).

1. **Write the questions first**, before you open the app:

   | # | Question | Answered by |
   |---|---|---|
   | 1 | One user's profile | `GetItem` userId + `PROFILE` |
   | 2 | A user's newest notes | `Query` userId, `begins_with(sk, "NOTE#")`, newest first |
   | 3 | All notes with one tag | `Query` on the GSI `byTag` |

2. **Create a model** (or open one of the sample models to learn from) and add the table: partition key `userId`, sort key `sk`.
3. **Add the other attributes** (`title`, `tag`, `version`) and the GSI `byTag`.
4. **Add sample data**: a few users, several notes each. You can import a CSV file.
5. **Look at the aggregate view**, which shows the table and its indexes together. Check that items you read together sit together.
6. **Add the access patterns** as real operations and **run them** on the sample data. If a question needs a scan, change the keys now, while it is free.
7. **Commit** the model to DynamoDB local or to an AWS account. This creates the tables there.

A **facet** is a named view of one kind of item, for example only the `PROFILE` items. It helps with single-table designs, where one table holds many kinds.

## Export

| Format | Use it for |
|---|---|
| **NoSQL Workbench model (JSON)** | Keep it in Git next to the code, and share it with the team |
| **CloudFormation (JSON)** | Create the table through infrastructure as code |

Import works with both formats too, so you can load an existing CloudFormation template and see its tables as a model.

**For real environments, prefer the CloudFormation file (or Terraform/CDK) over "commit" from a laptop.** Then the table's definition is reviewed and repeatable.

## Operation builder

1. Add a connection. For a local one you need only a name and the port (8000).
2. For AWS, it asks for a region, an access key, a secret key and, as an option, a session token and a role ARN.
3. Open a table, choose an operation (get, put, update, query, transaction, PartiQL…), fill in the form and run it.
4. Generate the **code** for the operation in the language you use.

**Don't create a long-term access key for this.** If you signed in with `aws login` or IAM Identity Center, print the temporary credentials you already have, and paste all three values, session token included:

```bash
# no-run  (prints secrets on the screen; they expire by themselves)
aws configure export-credentials --format env
```

The operation builder can also **clone** a table to another account or region, or between AWS and DynamoDB local, with or without the items. Don't copy real customer data to a laptop.

## PartiQL in one minute

PartiQL is an SQL-like way to call DynamoDB. It works in Workbench, in the console and in the CLI:

```bash
aws dynamodb execute-statement \
  --statement 'SELECT title, sk FROM "notes-items" WHERE userId = ?' \
  --parameters '[{"S":"u1"}]'
```

It is **not** real SQL: no joins and no `GROUP BY`. **The trap:** a `SELECT` without the partition key in `WHERE` is a full table **scan**, even though it looks harmless.

## Workbench, console or CLI?

| Task | Best tool |
|---|---|
| Design keys, try access patterns | **Workbench** |
| A quick look at a few items | Console → Explore items |
| Scripts, repeatable steps | CLI |
| Create tables in production | CloudFormation, CDK or Terraform |

## Common mistakes

- **Starting with the tables instead of the questions.**
- **Too little sample data.** With two items every design looks good. Add a busy user with many notes.
- **Forgetting that a local connection and an AWS connection look the same.** Name them clearly, like `LOCAL` and `PROD (careful)`.
- **Leaving committed test tables in the account.** Delete them after the exercise.

---

← [Working with DynamoDB tables](03-working-with-dynamodb-tables.md) | [Section overview](README.md) · [Quick view](notes.md) | [DynamoDB backups](05-dynamodb-backups.md) →
