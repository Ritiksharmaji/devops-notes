# S3 storage classes

> Part of **Amazon S3** (GeeksforGeeks AWS tutorial, section 6). Notes are in my own words.

## The idea

Not all data is read every day. A **storage class** is a deal you choose per object:

```text
Standard  ->  Infrequent Access  ->  Glacier Instant  ->  Glacier Flexible  ->  Deep Archive
storage price:   high  ----------------------------------------------------------->  low
reading price:   none  ----------------------------------------------------------->  higher
minimum stay:    none  ----------------------------------------------------------->  180 days
```

The class belongs to the **object**, not the bucket. One bucket can hold all of them.

## The full list

All classes are designed for 11 nines of durability (except the old Reduced Redundancy).

| Class (API name) | Use it for | AZs | Availability (design) | Minimum days | Read time |
|---|---|---|---|---|---|
| **Standard** (`STANDARD`) | Active data; the default | ≥ 3 | 99.99 % | – | ms |
| **Intelligent-Tiering** (`INTELLIGENT_TIERING`) | Unknown or changing access | ≥ 3 | 99.9 % | – | ms (hours in the optional archive tiers) |
| **Express One Zone** (`EXPRESS_ONEZONE`) | Fastest access: AI training, analytics | 1 | 99.95 % | – | single-digit ms |
| **Standard-IA** (`STANDARD_IA`) | Read about once a month | ≥ 3 | 99.9 % | 30 | ms |
| **One Zone-IA** (`ONEZONE_IA`) | Same, but data you can recreate | 1 | 99.5 % | 30 | ms |
| **Glacier Instant Retrieval** (`GLACIER_IR`) | Read about once a quarter, needed at once | ≥ 3 | 99.9 % | 90 | ms |
| **Glacier Flexible Retrieval** (`GLACIER`) | Read about once a year | ≥ 3 | 99.99 % after restore | 90 | minutes to hours |
| **Glacier Deep Archive** (`DEEP_ARCHIVE`) | Compliance copies, almost never read | ≥ 3 | 99.99 % after restore | 180 | hours |

Two more names you may meet:

- **Reduced Redundancy** (`REDUCED_REDUNDANCY`): old. AWS says not to use it; Standard is cheaper and safer.
- **S3 on Outposts** (`OUTPOSTS`): for S3 on AWS hardware in your own building.

## The hidden costs

Cheap storage has rules. These decide whether you really save.

| Rule | Applies to | Example |
|---|---|---|
| **Retrieval fee** per GB | Both IA classes and all Glacier classes | Reading IA data every day can cost more than Standard |
| **Minimum duration** | IA 30, Glacier 90, Deep Archive 180 days | Delete after 5 days in IA: you still pay for 30 |
| **Minimum size 128 KB** | IA classes, Glacier Instant | A 10 KB file is billed as 128 KB |
| **40 KB extra per object** | Glacier Flexible, Deep Archive | A million tiny files carry a million times 40 KB |
| **Transition request** | Every move by a lifecycle rule | Moving millions of small files can cost more than it saves |

So: **big and rarely read → colder class. Small or often read → Standard.** Pack many small files into one archive (`tar`) before you send them to Glacier.

## Intelligent-Tiering

You don't know how often the data is read? Let S3 watch. It moves each object by itself:

| Tier | Object moves here after | Access |
|---|---|---|
| Frequent Access | Upload, or any new access | ms |
| Infrequent Access | 30 days without access | ms |
| Archive Instant Access | 90 days without access | ms |
| Archive Access (opt-in) | 90+ days | Restore first, minutes to hours |
| Deep Archive Access (opt-in) | 180+ days | Restore first, hours |

- There are **no retrieval fees** and no minimum duration.
- You pay a small monthly **monitoring fee per object**. Objects under 128 KB are not monitored and stay in the frequent tier.
- Don't turn on the opt-in tiers if a user waits for the file. The app would get `InvalidObjectState`.

Since November 2026 you can set Intelligent-Tiering as the bucket's **default class**. New uploads that name no class then use it.

## Which one when

```text
Is it read often?                                -> Standard
No idea, or it changes?                          -> Intelligent-Tiering
Read rarely, but must open at once?
    about monthly                                -> Standard-IA
    about quarterly                              -> Glacier Instant Retrieval
    and I can make it again (thumbnails)         -> One Zone-IA
Can wait minutes or hours?                       -> Glacier Flexible Retrieval
Keep 7 years for the auditor?                    -> Glacier Deep Archive
Need single-digit ms, one AZ is OK?              -> Express One Zone (needs a directory bucket)
```

Never keep the **only** copy of important data in a one-zone class.

## Set and change the class

**Billable:** small storage and request charges, plus the minimum days of the class. The example uses classes with short minimums and tiny files.

```bash
export AWS_REGION=ap-south-1
BUCKET=notes-classes-111122223333-ap-south-1-an
aws s3api create-bucket --bucket "$BUCKET" --bucket-namespace account-regional \
  --create-bucket-configuration LocationConstraint="$AWS_REGION"

echo 'monthly report' > report.txt
aws s3 cp report.txt "s3://$BUCKET/report.txt" --storage-class STANDARD_IA
aws s3api put-object --bucket "$BUCKET" --key auto.txt --body report.txt --storage-class INTELLIGENT_TIERING

aws s3api list-objects-v2 --bucket "$BUCKET" --query 'Contents[].[Key,StorageClass]' --output table
```

Change an existing object by copying it onto itself:

```bash
aws s3 cp "s3://$BUCKET/report.txt" "s3://$BUCKET/report.txt" --storage-class STANDARD
```

For many objects use a [lifecycle rule](04-lifecycle-management.md), not a script.

`head-object` shows the class of one object. For Standard objects the field `StorageClass` is **missing**; that is normal.

```bash
aws s3api head-object --bucket "$BUCKET" --key auto.txt --query StorageClass
```

**In the console:** open the object → Properties → Storage class → Edit.

## Reading from the archive classes

Glacier Flexible Retrieval and Deep Archive objects can't be read directly. First **restore** a temporary copy, then download it. The steps and the waiting times are in [S3 Glacier](../07-storage-and-delivery/README.md).

Glacier **Instant** Retrieval needs no restore.

## Find out what you have

- **S3 Storage Lens**: a dashboard of size, class and activity across buckets.
- **Storage Class Analysis**: watches access and tells you when Standard-IA would pay off.
- **S3 Inventory**: a daily or weekly list of all objects with their class.

## Common mistakes

- **IA for thumbnails or logs that are read daily.** The retrieval fee eats the saving.
- **Moving millions of tiny files to Glacier.**
- **Mixing up the API names**: `GLACIER` means Glacier *Flexible* Retrieval.
- **Forgetting the minimum days** when temporary backups go to a cold class.
- **Thinking "Glacier" is another service.** The classes live inside S3. The old vault-based Glacier service is separate and closed to new customers.

## Clean up

```bash
aws s3 rb "s3://$BUCKET" --force
rm -f report.txt
```

---

← [Create and use a bucket](02-create-and-use-a-bucket.md) | [Section overview](README.md) · [Quick view](notes.md) | [Lifecycle management](04-lifecycle-management.md) →
