# Amazon S3 — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [What is S3](01-what-is-s3.md) | Objects in buckets, over HTTPS; no size limit, 11 nines durability |
| 2 | [Use a bucket](02-create-and-use-a-bucket.md) | `cp`, `sync`, versioning, bucket policy, presigned URLs |
| 3 | [Storage classes](03-storage-classes.md) | Cheaper storage in exchange for read fees and minimum days |
| 4 | [Lifecycle](04-lifecycle-management.md) | Rules that move or delete objects by age |
| 5 | [Security and errors](05-s3-security-and-common-errors.md) | Private by default; how to keep it so, and how to read a 403 |

## Cheat sheet

```bash
# no-run  (templates)
aws s3api create-bucket --bucket NAME-ACCOUNT-ap-south-1-an --bucket-namespace account-regional \
  --create-bucket-configuration LocationConstraint=ap-south-1
aws s3 ls s3://BUCKET --recursive --human-readable --summarize
aws s3 cp file.txt s3://BUCKET/path/file.txt --storage-class STANDARD_IA
aws s3 sync dist/ s3://BUCKET/ --delete --dryrun          # look first
aws s3 presign s3://BUCKET/key --expires-in 900           # download link, 15 minutes

aws s3api put-bucket-versioning --bucket BUCKET --versioning-configuration Status=Enabled
aws s3api list-object-versions --bucket BUCKET --prefix key
aws s3api put-bucket-policy --bucket BUCKET --policy file://policy.json
aws s3api put-bucket-lifecycle-configuration --bucket BUCKET --lifecycle-configuration file://lifecycle.json
aws s3api get-public-access-block --bucket BUCKET

aws s3 rb s3://BUCKET --force                             # unversioned buckets only
```

## Which storage class when

| Need | Class | Minimum days | Read fee |
|---|---|---|---|
| Used often | Standard | – | No |
| Don't know | Intelligent-Tiering | – | No (monitoring fee) |
| Monthly, at once | Standard-IA | 30 | Yes |
| Monthly, can be recreated | One Zone-IA | 30 | Yes |
| Quarterly, at once | Glacier Instant | 90 | Yes |
| Yearly, can wait | Glacier Flexible | 90 | Yes |
| Compliance archive | Glacier Deep Archive | 180 | Yes |
| Lowest latency, one AZ | Express One Zone | – | See pricing |

## Which access tool when

| Situation | Use |
|---|---|
| My app on EC2, ECS or Lambda | IAM role with a small policy |
| Another AWS account | Bucket policy **and** an IAM policy on their side |
| One user, one file, short time | Presigned URL |
| A public website | CloudFront + private bucket |
| Servers in a private subnet | Gateway VPC endpoint (free) |

## Numbers

| Item | Value |
|---|---|
| Largest object | 48.8 TiB (old texts: 5 TB) |
| Largest single `PUT` | 5 GB |
| Buckets per account | 10,000 by default |
| Requests per prefix | 3,500 writes/s, 11,000 reads/s, and growing with load |
| Presigned URL | 12 h console, 7 days CLI/SDK, never longer than the credentials |

## Traps to remember

- Folders don't exist; `/` is just a character in the key.
- The bucket ARN and the object ARN (`/*`) are different. `ListBucket` needs the first, `GetObject` the second.
- With versioning on, delete only adds a **marker**. Old versions are still billed.
- `Expiration` in a versioned bucket frees nothing without `NoncurrentVersionExpiration`.
- Unfinished multipart uploads are invisible and billed. Add the abort rule.
- Objects under 128 KB are not moved by lifecycle rules by default.
- A 403 can mean "the key does not exist" if you lack `s3:ListBucket`.
- `put-bucket-policy` and `put-bucket-lifecycle-configuration` **replace** everything.
- S3 has been strongly consistent since 2020. "Eventually consistent" is an outdated answer.

### One line to remember

**Keep the bucket private, give roles small permissions, turn on versioning, and let lifecycle rules clean up.**

## Practice questions

**1. A versioned bucket has a rule "expire after 30 days", but its size keeps growing. Why?**

<details><summary>Answer</summary>

Expiration only adds a delete marker. The data becomes a noncurrent version and stays. Add `NoncurrentVersionExpiration`, and also abort incomplete multipart uploads.

</details>

**2. Your app may call `s3:GetObject` on `arn:aws:s3:::my-bucket` and gets 403. What is wrong?**

<details><summary>Answer</summary>

That ARN is the bucket. Objects need `arn:aws:s3:::my-bucket/*`.

</details>

**3. Users upload 200 MB videos through your Node API and the server struggles. Better design?**

<details><summary>Answer</summary>

The API checks the user and returns a short-lived presigned `PUT` URL (or presigned multipart URLs). The browser uploads straight to S3. An S3 event can then start the processing.

</details>

**4. You signed a URL for 7 days from a Lambda function, but it stops after a few hours. Why?**

<details><summary>Answer</summary>

Lambda signs with temporary role credentials. The URL dies when they expire, whatever expiry you asked for.

</details>

**5. Ten million 5 KB files are rarely read. Is moving them to Standard-IA a good idea?**

<details><summary>Answer</summary>

No. IA bills each as 128 KB, and each move is a paid request. Combine them into larger archives, or leave them in Standard.

</details>

**6. Standard-IA or Glacier Instant Retrieval?**

<details><summary>Answer</summary>

Both answer in milliseconds. IA has a 30-day minimum and suits monthly reads. Glacier Instant stores cheaper, has higher retrieval costs and a 90-day minimum, and suits quarterly reads.

</details>

**7. How do you make sure nobody, not even an admin, can delete backups for a year?**

<details><summary>Answer</summary>

Versioning plus Object Lock in **compliance** mode with one year of retention, best in a separate account.

</details>

**8. IAM policy or bucket policy?**

<details><summary>Answer</summary>

IAM policy for identities in your own account. Bucket policy for other accounts, AWS services such as CloudFront, and rules for everyone, such as "HTTPS only". Cross-account access needs both sides to allow.

</details>
