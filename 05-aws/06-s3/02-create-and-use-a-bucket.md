# Create a bucket and work with it

> Part of **Amazon S3** (GeeksforGeeks AWS tutorial, section 6). Notes are in my own words.

**Billable:** a few small files for an hour cost almost nothing, but storage and requests are charged. Clean up at the end.

You need the AWS CLI v2 and a signed-in session (`aws login` or IAM Identity Center). No long-term access keys.

## 1. Create the bucket

```bash
export AWS_REGION=ap-south-1
ACCOUNT_ID=111122223333
BUCKET="notes-app-${ACCOUNT_ID}-${AWS_REGION}-an"

aws s3api create-bucket \
  --bucket "$BUCKET" \
  --bucket-namespace account-regional \
  --create-bucket-configuration LocationConstraint="$AWS_REGION"

aws s3api wait bucket-exists --bucket "$BUCKET"
```

- `--bucket-namespace account-regional` reserves the name for your account. The name must then end in `-<account id>-<region>-an`.
- `LocationConstraint` is needed in every Region **except** `us-east-1`, where you must leave it out.

**In the console:** S3 → General purpose buckets → Create bucket → choose the namespace and a name → keep the defaults → Create.

Check the safe defaults instead of trusting them:

```bash
aws s3api get-public-access-block --bucket "$BUCKET"
aws s3api get-bucket-ownership-controls --bucket "$BUCKET"
aws s3api get-bucket-encryption --bucket "$BUCKET"
```

You want four times `true`, `BucketOwnerEnforced` and `AES256`.

## 2. Upload, list, download

There are two command families:

| | `aws s3` | `aws s3api` |
|---|---|---|
| Level | Friendly, like `cp` and `ls` | One command per API call |
| Large files | Multipart automatically | You do it yourself |
| Use for | Daily file work | Settings, versions, policies |

```bash
mkdir -p site
echo '<h1>Hello from S3</h1>' > site/index.html
echo 'first version' > report.txt

aws s3 cp report.txt "s3://$BUCKET/reports/report.txt"
aws s3 cp site/index.html "s3://$BUCKET/site/index.html" --content-type text/html
aws s3 ls "s3://$BUCKET" --recursive --human-readable --summarize
aws s3 cp "s3://$BUCKET/reports/report.txt" copy.txt
```

**sync** copies only what changed. It is the usual deploy command for a static site:

```bash
aws s3 sync site/ "s3://$BUCKET/site/" --delete --dryrun
aws s3 sync site/ "s3://$BUCKET/site/" --delete
```

`--delete` removes objects that no longer exist locally. Always look at `--dryrun` first: with the paths the wrong way round it deletes the wrong side.

**Create only if it does not exist** (a conditional write). If the key exists, S3 answers `412 Precondition Failed`:

```bash
aws s3api put-object --bucket "$BUCKET" --key locks/job-42 --body report.txt --if-none-match '*'
```

## 3. Versioning: undo for files

```bash
aws s3api put-bucket-versioning --bucket "$BUCKET" --versioning-configuration Status=Enabled

echo 'second version' > report.txt
aws s3 cp report.txt "s3://$BUCKET/reports/report.txt"
aws s3api list-object-versions --bucket "$BUCKET" --prefix reports/ \
  --query 'Versions[].[VersionId,IsLatest,Size]' --output table
```

What happens now:

```text
PUT same key   -> a new version on top, the old one is kept
DELETE key     -> a "delete marker" on top; GET gives 404, but the data is still there
DELETE key + version id -> that version is really gone
```

Delete, then undelete by removing the marker:

```bash
aws s3 rm "s3://$BUCKET/reports/report.txt"

MARKER=$(aws s3api list-object-versions --bucket "$BUCKET" --prefix reports/report.txt \
  --query 'DeleteMarkers[?IsLatest].VersionId' --output text)
aws s3api delete-object --bucket "$BUCKET" --key reports/report.txt --version-id "$MARKER"
```

Good to know:

- A bucket goes from *unversioned* to *enabled*, and later only to *suspended*. It never returns to unversioned.
- Files from before versioning have the version id `null`.
- **Every version is a full copy and is billed.** Add a [lifecycle rule](04-lifecycle-management.md) for old versions.

## 4. A bucket policy

This policy refuses all requests that don't use HTTPS. It is a good rule for every bucket.

```bash
cat > policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": ["arn:aws:s3:::$BUCKET", "arn:aws:s3:::$BUCKET/*"],
      "Condition": { "Bool": { "aws:SecureTransport": "false" } }
    }
  ]
}
EOF
aws s3api put-bucket-policy --bucket "$BUCKET" --policy file://policy.json
aws s3api get-bucket-policy-status --bucket "$BUCKET"
```

- Two resources: the **bucket** (for `ListBucket`) and the **objects** (`/*`, for `GetObject`).
- `Principal: "*"` is fine here because the effect is **Deny**. With **Allow** it would mean "the whole world", and Block Public Access would reject it.
- `put-bucket-policy` **replaces** the whole policy. Keep it in a file under git.

For your own app you usually don't need a bucket policy at all. Give its role an IAM policy like this:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ListOnlyUploads",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::notes-app-111122223333-ap-south-1-an",
      "Condition": { "StringLike": { "s3:prefix": "uploads/*" } }
    },
    {
      "Sid": "ReadWriteUploads",
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::notes-app-111122223333-ap-south-1-an/uploads/*"
    }
  ]
}
```

## 5. Presigned URLs

A **presigned URL** is a normal link with a signature and an expiry time in it. Whoever has the link can do **one** action on **one** object, with the permissions of the identity that signed it. The bucket stays private.

```bash
aws s3 presign "s3://$BUCKET/reports/report.txt" --expires-in 900 --region "$AWS_REGION"
```

The CLI makes **download** links only. For uploads from a browser use an SDK:

```js
// file: presign.mjs
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";
import { randomUUID } from "node:crypto";

const s3 = new S3Client({ region: "ap-south-1" });
const types = { "image/png": "png", "image/jpeg": "jpg" };

// Call this from your API, after checking that the user is logged in.
export async function createUploadUrl(userId, contentType) {
  const ext = types[contentType];
  if (!ext) throw new Error("Only PNG and JPEG are allowed");

  const key = `uploads/${userId}/${randomUUID()}.${ext}`; // the server chooses the key
  const command = new PutObjectCommand({
    Bucket: process.env.BUCKET,
    Key: key,
    ContentType: contentType,
  });
  const url = await getSignedUrl(s3, command, {
    expiresIn: 300,
    signableHeaders: new Set(["content-type"]), // the browser must send this same type
  });
  return { key, url };
}
```

```text
Browser --"I want to upload a PNG"--> API --signs--> returns URL
Browser --PUT file--> S3 directly        (the file never passes through your server)
```

The browser also needs a **CORS** rule on the bucket, because S3 is another origin:

```bash
cat > cors.json <<'EOF'
{
  "CORSRules": [
    {
      "AllowedOrigins": ["https://app.example.com"],
      "AllowedMethods": ["PUT", "GET"],
      "AllowedHeaders": ["content-type"],
      "MaxAgeSeconds": 3000
    }
  ]
}
EOF
aws s3api put-bucket-cors --bucket "$BUCKET" --cors-configuration file://cors.json
```

How long can a link live?

| Signed with | Longest life |
|---|---|
| Console | 12 hours |
| CLI or SDK with an IAM user's keys | 7 days |
| CLI or SDK with a **role** (temporary credentials) | Until the credentials expire, even if you ask for more |

A link can be used many times until it expires, so keep the time short and don't log it.

## Common mistakes

- **`BucketAlreadyExists`**: the global name is taken. Use the account regional namespace.
- **Forgetting `LocationConstraint`** outside `us-east-1`: `IllegalLocationConstraintException`.
- **Wrong `Content-Type`**: the browser downloads your HTML instead of showing it.
- **Expecting `aws s3 rm` to free space** in a versioned bucket. It only adds delete markers.
- **Letting the client pick the key** for an upload URL. Then one user can overwrite another user's file.

## Clean up

A bucket must be empty before you can delete it, and that includes old versions and delete markers.

```bash
aws s3api list-object-versions --bucket "$BUCKET" \
  --query '[Versions,DeleteMarkers][].[Key,VersionId]' --output text |
while IFS=$'\t' read -r key version; do
  aws s3api delete-object --bucket "$BUCKET" --key "$key" --version-id "$version"
done
aws s3api delete-bucket --bucket "$BUCKET"
rm -rf site report.txt copy.txt policy.json cors.json
```

This deletes every version for good. For an unversioned bucket, `aws s3 rb "s3://$BUCKET" --force` is enough. In the console: **Empty**, then **Delete**.

---

← [What is Amazon S3?](01-what-is-s3.md) | [Section overview](README.md) · [Quick view](notes.md) | [Storage classes](03-storage-classes.md) →
