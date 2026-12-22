# S3 lifecycle management

> Part of **Amazon S3** (GeeksforGeeks AWS tutorial, section 6). Notes are in my own words.

## What it is

A **lifecycle configuration** is a set of rules on a bucket. S3 runs them for you every day. Two kinds of action:

- **Transition**: move the object to a cheaper [storage class](03-storage-classes.md).
- **Expiration**: delete it.

```text
day 0          day 30           day 120               day 365
Standard  -->  Standard-IA  --> Glacier Flexible -->  deleted
```

No cron job, no script, no server.

## The parts of a rule

| Part | Meaning |
|---|---|
| `ID` | A name for you |
| `Status` | `Enabled` or `Disabled` |
| `Filter` | Which objects: by `Prefix`, `Tag`, `ObjectSizeGreaterThan`, `ObjectSizeLessThan`, or several under `And`. An empty prefix means all |
| `Transitions` | After how many days, to which class |
| `Expiration` | After how many days the **current** version goes |
| `NoncurrentVersionTransitions` | The same for **old versions** |
| `NoncurrentVersionExpiration` | Delete old versions, optionally keep the newest N |
| `AbortIncompleteMultipartUpload` | Remove parts of uploads that never finished |

## Example

**Billable:** lifecycle rules are free, but storage and each transition request are charged.

```bash
export AWS_REGION=ap-south-1
BUCKET=notes-logs-111122223333-ap-south-1-an
aws s3api create-bucket --bucket "$BUCKET" --bucket-namespace account-regional \
  --create-bucket-configuration LocationConstraint="$AWS_REGION"
aws s3api put-bucket-versioning --bucket "$BUCKET" --versioning-configuration Status=Enabled

cat > lifecycle.json <<'EOF'
{
  "Rules": [
    {
      "ID": "logs-cool-down-then-delete",
      "Status": "Enabled",
      "Filter": { "Prefix": "logs/" },
      "Transitions": [
        { "Days": 30, "StorageClass": "STANDARD_IA" },
        { "Days": 120, "StorageClass": "GLACIER" }
      ],
      "Expiration": { "Days": 365 }
    },
    {
      "ID": "old-versions",
      "Status": "Enabled",
      "Filter": { "Prefix": "" },
      "NoncurrentVersionExpiration": { "NoncurrentDays": 30, "NewerNoncurrentVersions": 3 }
    },
    {
      "ID": "housekeeping",
      "Status": "Enabled",
      "Filter": { "Prefix": "" },
      "Expiration": { "ExpiredObjectDeleteMarker": true },
      "AbortIncompleteMultipartUpload": { "DaysAfterInitiation": 7 }
    }
  ]
}
EOF
aws s3api put-bucket-lifecycle-configuration --bucket "$BUCKET" \
  --lifecycle-configuration file://lifecycle.json
aws s3api get-bucket-lifecycle-configuration --bucket "$BUCKET"
```

What the rules do:

1. **logs**: only keys under `logs/`. Cheaper at 30 and 120 days, gone after a year.
2. **old-versions**: an old version goes 30 days after it was replaced, but the 3 newest old ones always stay.
3. **housekeeping**: removes delete markers with nothing behind them, and half-finished uploads. Those parts are invisible in a normal listing, **but you pay for them**. Put this rule on every bucket.

`put-bucket-lifecycle-configuration` **replaces all rules**. Send the full file each time.

**In the console:** bucket → Management → Lifecycle rules → Create rule. It draws a timeline of your rule, which is a nice check.

## Which moves are allowed

It is a waterfall: objects only go **down**.

| From | Can go to |
|---|---|
| Standard | Any class below |
| Standard-IA | Intelligent-Tiering, One Zone-IA, all Glacier classes |
| Intelligent-Tiering | One Zone-IA, all Glacier classes (depends on the object's tier) |
| One Zone-IA | Glacier Flexible, Deep Archive |
| Glacier Instant | Glacier Flexible, Deep Archive |
| Glacier Flexible | Deep Archive |

To bring data **up** again, copy the object (`aws s3 cp` with another class), after a restore if it is archived.

## Rules that surprise people

- **Small files stay.** Since September 2024, objects under **128 KB** are not transitioned by default, because the request would cost more than you save. A size filter changes that.
- **Minimum stay counts.** In one rule you can't leave a class before its minimum days: Glacier Instant at day 4 means Deep Archive at day 94 or later.
- **Not exact to the hour.** S3 finds the objects once a day and works in the background. Billing follows the rule, so you don't pay storage for an object that is already past its expiry (minimum days still apply).
- **Tags are checked twice**: when the object is picked, and again when the action runs.

## Lifecycle and versioning

This is the most common trap, and a good interview question.

| Bucket | What `Expiration` does |
|---|---|
| Unversioned | Deletes the object **for good** |
| Versioning on | Adds a **delete marker**. The data becomes an old version and **is still billed** |

So in a versioned bucket, `Expiration` alone saves nothing. You also need `NoncurrentVersionExpiration`.

## Common mistakes

- **Versioning without a rule for old versions.** The bill grows silently.
- **A rule with an empty prefix and `Expiration`** in a bucket that also holds important data. It deletes everything. Test on one prefix first.
- **Writing the prefix with a slash in front** (`/logs/`). Keys don't start with `/`.
- **Short-lived data to a cold class.** You pay the minimum days anyway.
- **Using lifecycle as access control or legal hold.** For "must not be deleted" use Object Lock.

## Clean up

```bash
aws s3api delete-bucket-lifecycle --bucket "$BUCKET"
aws s3api list-object-versions --bucket "$BUCKET" \
  --query '[Versions,DeleteMarkers][].[Key,VersionId]' --output text |
while IFS=$'\t' read -r key version; do
  aws s3api delete-object --bucket "$BUCKET" --key "$key" --version-id "$version"
done
aws s3api delete-bucket --bucket "$BUCKET"
rm -f lifecycle.json
```

---

← [Storage classes](03-storage-classes.md) | [Section overview](README.md) · [Quick view](notes.md) | [S3 security and common errors](05-s3-security-and-common-errors.md) →
