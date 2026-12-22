# S3 Glacier: archive storage

> Part of **AWS storage and content delivery** (GeeksforGeeks AWS tutorial, section 7). Notes are in my own words.

> **Status (December 2026):** the old standalone **Amazon Glacier** service, with *vaults* and *archives*, is **closed to new customers**. Existing vaults keep working. Use the **S3 Glacier storage classes** instead: normal S3 buckets, normal S3 commands.

## What it is

Archive storage is for data you must keep but almost never open: old invoices, medical images, raw video, yearly backups. Storing is very cheap. In return you wait, or pay, when you read.

Two different things have the name "Glacier":

| | Old Amazon Glacier | **S3 Glacier storage classes** |
|---|---|---|
| Data sits in | Vaults, as archives with long random ids | Buckets, as objects with your key names |
| API | Its own (`aws glacier`) | S3 (`aws s3`, `aws s3api`) |
| List the content | An inventory job that takes hours | A normal S3 listing |
| "Nobody may delete" | Vault Lock | S3 Object Lock |
| New customers | **No** | Yes |

If a tutorial starts with "create a vault", it teaches the old service.

## The three classes

| | **Glacier Instant Retrieval** | **Glacier Flexible Retrieval** | **Glacier Deep Archive** |
|---|---|---|---|
| API name | `GLACIER_IR` | `GLACIER` | `DEEP_ARCHIVE` |
| Typical access | Once a quarter | Once a year | Less than once a year |
| Read | At once, in milliseconds | **Restore first** | **Restore first** |
| Minimum storage time | 90 days | 90 days | 180 days |
| Small objects | Billed as at least 128 KB | 40 KB extra per object | 40 KB extra per object |

### How long a restore takes

| Speed | Flexible Retrieval | Deep Archive | Cost |
|---|---|---|---|
| **Expedited** | 1–5 minutes (objects under 250 MB) | Not available | Highest |
| **Standard** (default) | 3–5 hours | Within 12 hours | Middle |
| **Bulk** | 5–12 hours | Within 48 hours | Lowest; free per GB for Flexible |

This matters for [disaster recovery](07-disaster-recovery.md): if the backup is in Deep Archive, your recovery time starts at half a day.

## Put data in, get it out

**Billable:** storage with a 90-day minimum, requests and retrieval. With a tiny file this is very little.

```bash
export AWS_REGION=ap-south-1
BUCKET=notes-archive-111122223333-ap-south-1-an
aws s3api create-bucket --bucket "$BUCKET" --bucket-namespace account-regional \
  --create-bucket-configuration LocationConstraint="$AWS_REGION"

echo 'invoice 2019' > invoice.txt
aws s3 cp invoice.txt "s3://$BUCKET/2019/invoice.txt" --storage-class GLACIER
```

A direct download now fails with `InvalidObjectState`. Ask for a restore:

```bash
aws s3api restore-object --bucket "$BUCKET" --key 2019/invoice.txt \
  --restore-request '{"Days":3,"GlacierJobParameters":{"Tier":"Standard"}}'
aws s3api head-object --bucket "$BUCKET" --key 2019/invoice.txt --query Restore
```

Output looks like this (example), first while waiting and then when ready:

```text
"ongoing-request=\"true\""
"ongoing-request=\"false\", expiry-date=\"Sat, 26 Dec 2026 00:00:00 GMT\""
```

- S3 puts a **temporary copy** next to the archived object for the number of days you asked. During that time you pay for both.
- The object itself **stays** in Glacier. To move it back for good, copy it after the restore: `aws s3 cp s3://… s3://… --storage-class STANDARD --force-glacier-transfer`.
- Instead of asking again and again, use the S3 event `s3:ObjectRestore:Completed`.
- For thousands of objects use **S3 Batch Operations** with a list.

**In the console:** upload with a storage class under *Properties*, and later open the object → **Initiate restore**.

## Move data automatically

Normally nobody uploads straight to Glacier. A lifecycle rule moves old objects:

```json
{
  "Rules": [
    {
      "ID": "archive-invoices",
      "Status": "Enabled",
      "Filter": { "Prefix": "invoices/" },
      "Transitions": [
        { "Days": 90, "StorageClass": "GLACIER_IR" },
        { "Days": 365, "StorageClass": "DEEP_ARCHIVE" }
      ],
      "Expiration": { "Days": 3650 }
    }
  ]
}
```

More about these rules in [Amazon S3](../06-s3/README.md).

## Which one?

```text
A user may click on it and expects it now     -> Glacier Instant Retrieval
Backups; some hours are fine                  -> Glacier Flexible Retrieval
Law says 7–10 years; nobody ever asks         -> Glacier Deep Archive
Deleted again within 90 days                  -> no Glacier class; use Standard or Standard-IA
```

For records that must not change, add **Object Lock** (write once, read many).

## Common mistakes

- **Millions of tiny files.** 40 KB of overhead each, plus a request for each move. Pack them with `tar` or `zip` first, and keep an index of what is in which archive.
- **No plan for reading.** Restoring 50 TB costs money and time. Calculate it before you archive.
- **Encrypting with a KMS key and deleting the key later.** The archive is then lost.
- **Using it for daily backups kept 14 days.** You pay 90.

## Clean up

```bash
aws s3 rb "s3://$BUCKET" --force
rm -f invoice.txt
```

The rest of the 90 days is still charged once.

---

← [Choosing storage](05-choosing-storage.md) | [Section overview](README.md) · [Quick view](notes.md) | [Disaster recovery](07-disaster-recovery.md) →
