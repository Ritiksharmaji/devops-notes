# S3 security and common errors (my addition)

> Part of **Amazon S3** (GeeksforGeeks AWS tutorial, section 6). Notes are in my own words.

Most S3 leaks are not hacks. Somebody opened a bucket, or leaked a key. New buckets are private; this page is about keeping them so.

## How S3 decides

```text
Request
  1. Block Public Access: is this public access?            yes -> 403
  2. Explicit Deny in any policy?                           yes -> 403
  3. Allowed by IAM policy or bucket policy?                no  -> 403
     (other account: BOTH sides must allow)
  4. Object encrypted with a KMS key: may the caller use it? no -> 403
  -> OK
```

(Organization policies and VPC endpoint policies can also deny.)

## Block Public Access

Four switches, for the **bucket**, the **account** or the whole **organization**. The strictest level wins.

| Switch | Effect |
|---|---|
| `BlockPublicAcls` | Refuses new public ACLs |
| `IgnorePublicAcls` | Ignores public ACLs that already exist |
| `BlockPublicPolicy` | Refuses a new bucket policy that is public |
| `RestrictPublicBuckets` | If a public policy already exists, only your account and AWS services get in |

Turn all four on for the **account**, so that no single bucket can be opened by accident:

```bash
export AWS_REGION=ap-south-1
aws s3control put-public-access-block --account-id 111122223333 \
  --public-access-block-configuration \
  BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

Check first that no website in the account depends on a public bucket.

## ACLs: leave them off

**ACLs** are the old way to give access, per object. With **Object Ownership = Bucket owner enforced** (the default) they are disabled, and you own every object, also those uploaded by other accounts. Use policies.

If old code sends `--acl public-read`, it fails with `AccessControlListNotSupported`. Fix the code; don't turn ACLs on again.

## Encryption at rest

| Type | Who holds the key | Choose it when |
|---|---|---|
| **SSE-S3** (default) | S3 | Normal case; nothing to do, no extra charge |
| **SSE-KMS** | AWS KMS, your key and key policy | You need control over the key, or an audit trail of its use |
| **DSSE-KMS** | KMS, two layers | A rule demands double encryption |
| **SSE-C** | You send the key with each request | Almost never. Blocked by default on new buckets since April 2026 |
| **Client-side** | You encrypt before upload | AWS must never see the plain data |

**Billable:** a customer managed KMS key has a monthly charge, and KMS requests are charged.

```bash
BUCKET=notes-secure-111122223333-ap-south-1-an
aws s3api create-bucket --bucket "$BUCKET" --bucket-namespace account-regional \
  --create-bucket-configuration LocationConstraint="$AWS_REGION"
KEY_ID=$(aws kms create-key --description notes-s3 --query KeyMetadata.KeyId --output text)

cat > enc.json <<EOF
{
  "Rules": [
    {
      "ApplyServerSideEncryptionByDefault": { "SSEAlgorithm": "aws:kms", "KMSMasterKeyID": "$KEY_ID" },
      "BucketKeyEnabled": true,
      "BlockedEncryptionTypes": { "EncryptionType": ["SSE-C"] }
    }
  ]
}
EOF
aws s3api put-bucket-encryption --bucket "$BUCKET" --server-side-encryption-configuration file://enc.json
```

- **`BucketKeyEnabled`** makes S3 call KMS much less often, so the KMS bill drops.
- The setting affects **new** objects. Old ones keep their encryption.
- Readers now need `kms:Decrypt` on the key, and writers `kms:GenerateDataKey`.

## Protection against deletion and ransomware

| Tool | Protects from |
|---|---|
| **Versioning** | Overwrite and simple delete |
| **MFA delete** | Permanently deleting versions without an MFA code. Only the root user can set it up |
| **Object Lock**, governance mode | Deletion, except by people with a special permission |
| **Object Lock**, compliance mode | Deletion by **anyone**, root included, until the date |
| **Replication** to another account | Loss of the whole account or Region |

Object Lock needs versioning. Be careful with compliance mode in tests: you can't undo it, and you pay until the date.

## See who does what

- **IAM Access Analyzer for S3**: lists buckets that are public or shared with other accounts.
- **CloudTrail data events**: a log of object reads and writes. They are **off** by default and billed.
- **Server access logs**: simple request logs, delivered to another bucket. Never log a bucket into itself.
- **GuardDuty S3 Protection** warns about strange access; **Macie** finds personal data in buckets.

More in [Monitoring](../13-monitoring/README.md).

## Private path from a VPC

Servers in a private subnet normally reach S3 through a NAT gateway, which charges per GB. A **gateway VPC endpoint** for S3 is free and keeps the traffic inside AWS. See [VPC and networking](../10-vpc-and-networking/README.md).

## Common errors

| Error | Usual reason | Fix |
|---|---|---|
| `403 AccessDenied` | No Allow, a Deny, or Block Public Access | Run `aws sts get-caller-identity` first: are you who you think? Then check IAM policy, bucket policy, KMS key |
| `403` on a key that **does not exist** | Without `s3:ListBucket`, S3 hides "not found" | Check the key's spelling, or allow `s3:ListBucket` |
| `403`, but the policy looks right | Resource is `bucket` instead of `bucket/*`, or the object uses a KMS key | Add `/*`; allow `kms:Decrypt` |
| `404 NoSuchKey` | Wrong key; upper and lower case matter | List the prefix |
| `404 NoSuchBucket` | Typo, or the bucket was deleted | Check the name |
| `301 PermanentRedirect` | Request went to the wrong Region | Set `--region` to the bucket's Region |
| `409 BucketAlreadyExists` | Someone else owns the global name | Use the account regional namespace |
| `409 BucketNotEmpty` | Old versions or delete markers are left | Delete all versions, then the bucket |
| `403 SignatureDoesNotMatch` | Changed presigned URL, or a header differs from what was signed | Send exactly the signed method and headers |
| `403 Request has expired` | The presigned URL or the role session ran out | Sign again |
| `403 RequestTimeTooSkewed` | The computer's clock is wrong | Sync the clock |
| `403 InvalidObjectState` | The object is archived in Glacier | Restore it first |
| `503 SlowDown` | A sudden rush on one prefix | Retry with backoff (SDKs do); spread the keys |
| CORS error in the browser | No CORS rule, or S3 sent a 403 without CORS headers | Test the URL with `curl` first, then fix the CORS rule |

## Debugging a 403, in order

```bash
aws sts get-caller-identity
aws s3api get-bucket-policy --bucket "$BUCKET"
aws s3api get-public-access-block --bucket "$BUCKET"
aws s3api get-bucket-encryption --bucket "$BUCKET"
aws iam simulate-principal-policy \
  --policy-source-arn arn:aws:iam::111122223333:role/notes-app \
  --action-names s3:GetObject \
  --resource-arns "arn:aws:s3:::$BUCKET/uploads/a.png"
```

Read the error text too. For many requests inside the same account it names the policy type that blocked you.

## Checklist

- [ ] Block Public Access on for the account
- [ ] ACLs off; access by role, with a prefix, not `s3:*`
- [ ] A policy that denies plain HTTP
- [ ] Versioning plus a lifecycle rule for old versions
- [ ] Backups locked, or replicated to another account
- [ ] Public websites through CloudFront, bucket private

## Clean up

A KMS key can't be deleted at once; the shortest waiting time is 7 days. You are not charged for a key that is waiting for deletion. The account-wide Block Public Access setting is worth keeping.

```bash
aws s3 rb "s3://$BUCKET" --force
aws kms schedule-key-deletion --key-id "$KEY_ID" --pending-window-in-days 7
rm -f enc.json
```

---

← [Lifecycle management](04-lifecycle-management.md) | [Section overview](README.md) · [Quick view](notes.md)
