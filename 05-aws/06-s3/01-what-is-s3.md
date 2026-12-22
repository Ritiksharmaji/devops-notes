# What is Amazon S3?

> Part of **Amazon S3** (GeeksforGeeks AWS tutorial, section 6). Notes are in my own words.

## What it is and why it exists

**Amazon S3** (Simple Storage Service) stores **objects**: files plus some information about them. You put and get them over HTTPS, from anywhere, with an API.

Without S3 you would keep uploads on a server's disk. Then the disk fills up, the server dies, or a second server can't see the files. With S3:

- There is **no size to choose** and nothing to grow. You pay for what you store.
- Data survives hardware failure. Most storage classes keep copies in **at least three Availability Zones** (AZs) and are designed for **99.999999999 % ("11 nines") durability**.
- Every server, Lambda function and laptop with permission sees the same files.

Typical uses: user uploads, website assets, backups, logs, data lakes, build artifacts.

S3 is **object** storage. It is not a disk: you can't install an operating system on it or change 10 bytes in the middle of a file. You replace the whole object. For disks see [EBS and EFS](../07-storage-and-delivery/README.md).

## The basic words

```text
Bucket:  notes-app-111122223333-ap-south-1-an        (lives in ONE Region)
  |
  +-- Key: users/42/avatar.png     --> Object = data + metadata + tags
  +-- Key: users/43/avatar.png
  +-- Key: reports/2026/12.csv
             ^^^^^^^^^^^^^
             prefix (looks like a folder, but is only part of the name)
```

| Word | Meaning |
|---|---|
| **Bucket** | A container for objects. You choose its name and Region once; neither can change |
| **Object** | The data (any bytes) plus metadata, such as `Content-Type` |
| **Key** | The full name of an object in the bucket, e.g. `users/42/avatar.png` |
| **Prefix** | The first part of a key. The console shows prefixes as folders |
| **Version ID** | Tells versions of the same key apart, when versioning is on |
| **Storage class** | How the object is stored and billed. See [Storage classes](03-storage-classes.md) |
| **ARN** | `arn:aws:s3:::bucket` for the bucket, `arn:aws:s3:::bucket/*` for its objects |

**There are no real folders.** "Renaming a folder" means copying every object to a new key and deleting the old one.

## Bucket names

- 3 to 63 characters: lowercase letters, numbers, hyphens (dots are allowed, but avoid them: they break HTTPS certificates for the bucket address).
- By default, names share one **global namespace**: if anybody in the world has `my-app`, you can't have it. When a bucket is deleted, someone else may take its name and receive requests meant for you.
- Newer and safer: the **account regional namespace**. The name ends with your account id, the Region and `-an`, and only your account can ever create it:

```text
notes-app-111122223333-ap-south-1-an
```

AWS now recommends this form, and these notes use it.

## Kinds of buckets

| Bucket type | For |
|---|---|
| **General purpose** | The normal one. Everything in these notes |
| **Directory** | Very low latency (S3 Express One Zone), or data that must stay in a Local Zone |
| **Table** | Analytics tables in Apache Iceberg format (S3 Tables) |
| **Vector** | Embeddings for AI search (S3 Vectors) |

## Limits worth knowing

| Item | Limit |
|---|---|
| General purpose buckets per account | 10,000 by default |
| Objects in a bucket | No limit |
| Largest object | **48.8 TiB** (AWS also says "50 TB"). Older texts say 5 TB |
| Largest upload in one `PUT` | 5 GB. Above that, use **multipart upload** |
| Multipart | 10,000 parts, 5 MiB–5 GiB each (the last can be smaller). Advised from about 100 MB |
| Request rate | At least 3,500 writes and 11,000 reads per second **per partitioned prefix**, and it grows with load |

`aws s3 cp` and the SDK upload helpers do multipart for you.

## Consistency

S3 gives **strong read-after-write consistency** for objects:

- After a successful `PUT`, the next `GET` returns the new data. This is also true for overwrites, deletes and listings.
- Older articles say "eventual consistency for overwrites". That ended in December 2020.

Two things to remember:

- **No locking.** If two clients write the same key at the same time, the last one wins. To say "only create, never overwrite", use a **conditional write** (`--if-none-match '*'`).
- **Bucket settings** (such as a new policy or turning on versioning) can still take a short time to spread.

## Safe by default

A new bucket today already has:

| Default | What it does |
|---|---|
| **Block Public Access** on | Even a careless policy can't make the bucket public |
| **ACLs disabled** ("Bucket owner enforced") | You own all objects; access is controlled only with **policies** |
| **Encryption at rest** with SSE-S3 | Every object is encrypted (AES-256), at no extra charge |
| **SSE-C blocked** (new buckets since April 2026) | Uploads with customer-provided keys are refused unless you allow them |

**Not** on by default: versioning, lifecycle rules, access logs, replication. More in [S3 security](05-s3-security-and-common-errors.md).

## Who can reach a bucket

Nobody except your account, until a policy says so.

- **IAM policy**: attached to a user or role. "This role may read these buckets."
- **Bucket policy**: attached to the bucket. "These principals may read me." Needed for other accounts and for services such as CloudFront.

An explicit **Deny** anywhere always wins. For the basics see [IAM](../02-iam/README.md).

## Useful features in one line each

| Feature | What it gives you |
|---|---|
| **Versioning** | Undo for overwrites and deletes |
| **Lifecycle rules** | Move or delete old objects automatically |
| **Replication** | Copies to another bucket, in the same or another Region |
| **Event notifications** | Call Lambda, SQS, SNS or EventBridge when an object arrives |
| **Presigned URLs** | A temporary link to one private object |
| **Object Lock** | Write once, read many: nobody can delete before a date |
| **S3 Files** (2026) | Mount a bucket as an NFS file system on EC2, Lambda, ECS or EKS |
| **Static website hosting** | Serves HTML, but only over **HTTP** and only from a public bucket. Prefer [CloudFront with a private bucket](../07-storage-and-delivery/README.md) |

**Closed to new customers:** *S3 Select* (use Athena or filter in your code) and *S3 Object Lambda* (since November 2025; transform in Lambda or behind API Gateway or CloudFront).

## What you pay for

1. **Storage**, per GB-month. The rate depends on the storage class.
2. **Requests**: `PUT`, `LIST`, `GET`, lifecycle transitions.
3. **Retrieval**, per GB, for the infrequent-access and archive classes.
4. **Data transfer out** to the internet or another Region. Upload from the internet is free.

Prices: <https://aws.amazon.com/s3/pricing/>

## Common mistakes

- **Treating S3 like a disk.** Appending a log line by re-uploading the whole file is slow and costs a request each time.
- **Making the bucket public** so that a browser can show images. Use CloudFront or presigned URLs.
- **Secrets or customer names in bucket names.** Names appear in URLs.
- **Deleting a bucket to reuse its name later.** In the global namespace you may never get it back.
- **Writing the object ARN without `/*`** in policies. `arn:aws:s3:::bucket` is the bucket, not its content.

---

[Section overview](README.md) · [Quick view](notes.md) | [Create and use a bucket](02-create-and-use-a-bucket.md) →
