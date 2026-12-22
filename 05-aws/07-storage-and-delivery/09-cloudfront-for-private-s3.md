# CloudFront distribution for a private S3 bucket

> Part of **AWS storage and content delivery** (GeeksforGeeks AWS tutorial, section 7). Notes are in my own words.

## The goal

A static website with HTTPS, fast everywhere, while the bucket stays **completely private**.

```text
Browser --HTTPS--> CloudFront --signed request (OAC)--> S3 bucket (Block Public Access ON)
Browser ----------------- direct to S3 ----------------> 403 AccessDenied
```

**Origin Access Control (OAC)** makes CloudFront sign its requests to S3. The bucket policy trusts exactly one distribution.

| Way | Judge |
|---|---|
| Public bucket + S3 website endpoint | Old. HTTP only, bucket open to the world |
| **OAI** (Origin Access Identity) | Legacy. No SSE-KMS, no `PUT`; replace it with OAC |
| **OAC** | The current way |

**Billable:** a small test normally stays inside CloudFront's always-free usage; S3 storage and requests cost a little.

## 1. A private bucket with a page

```bash
export AWS_REGION=ap-south-1
ACCOUNT_ID=111122223333
BUCKET="notes-site-${ACCOUNT_ID}-${AWS_REGION}-an"

aws s3api create-bucket --bucket "$BUCKET" --bucket-namespace account-regional \
  --create-bucket-configuration LocationConstraint="$AWS_REGION"

mkdir -p dist/about
echo '<h1>Home</h1>'  > dist/index.html
echo '<h1>About</h1>' > dist/about/index.html
aws s3 sync dist/ "s3://$BUCKET/" --cache-control "no-cache"
```

Don't turn on "static website hosting". We need the normal bucket endpoint.

## 2. The origin access control

```bash
cat > oac.json <<'EOF'
{
  "Name": "notes-site-oac",
  "Description": "CloudFront to the notes site bucket",
  "SigningProtocol": "sigv4",
  "SigningBehavior": "always",
  "OriginAccessControlOriginType": "s3"
}
EOF
OAC_ID=$(aws cloudfront create-origin-access-control \
  --origin-access-control-config file://oac.json \
  --query OriginAccessControl.Id --output text)
```

## 3. A small function for clean URLs

CloudFront's *default root object* works only for `/`. For `/about/` S3 would look for a key named `about/` and fail. This function adds `index.html`:

```bash
cat > rewrite.js <<'EOF'
function handler(event) {
  var request = event.request;
  if (request.uri.endsWith("/")) {
    request.uri += "index.html";
  } else if (!request.uri.split("/").pop().includes(".")) {
    request.uri += "/index.html";
  }
  return request;
}
EOF
aws cloudfront create-function --name notes-rewrite \
  --function-config Comment=index-rewrite,Runtime=cloudfront-js-2.0 \
  --function-code fileb://rewrite.js

FN_ETAG=$(aws cloudfront describe-function --name notes-rewrite --query ETag --output text)
FN_ARN=$(aws cloudfront publish-function --name notes-rewrite --if-match "$FN_ETAG" \
  --query FunctionSummary.FunctionMetadata.FunctionARN --output text)
```

| Request | Becomes |
|---|---|
| `/` | `/index.html` |
| `/about/` and `/about` | `/about/index.html` |
| `/logo.png` | unchanged |

For a **single-page app** (React Router) every page path must return the same `/index.html`. Then the function is shorter:

```js
function handler(event) {
  var request = event.request;
  var last = request.uri.split("/").pop();
  if (!last.includes(".")) request.uri = "/index.html"; // a page, not a file
  return request;
}
```

## 4. The distribution

```bash
cat > distribution.json <<EOF
{
  "CallerReference": "notes-site-1",
  "Comment": "notes static site",
  "Enabled": true,
  "DefaultRootObject": "index.html",
  "HttpVersion": "http2and3",
  "Origins": {
    "Quantity": 1,
    "Items": [
      {
        "Id": "s3-site",
        "DomainName": "$BUCKET.s3.$AWS_REGION.amazonaws.com",
        "OriginAccessControlId": "$OAC_ID",
        "S3OriginConfig": { "OriginAccessIdentity": "" }
      }
    ]
  },
  "DefaultCacheBehavior": {
    "TargetOriginId": "s3-site",
    "ViewerProtocolPolicy": "redirect-to-https",
    "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6",
    "ResponseHeadersPolicyId": "67f7725c-6f97-4210-82d7-5512b31e9d03",
    "Compress": true,
    "FunctionAssociations": {
      "Quantity": 1,
      "Items": [{ "EventType": "viewer-request", "FunctionARN": "$FN_ARN" }]
    }
  }
}
EOF
DIST_ID=$(aws cloudfront create-distribution --distribution-config file://distribution.json \
  --query Distribution.Id --output text)
DOMAIN=$(aws cloudfront get-distribution --id "$DIST_ID" --query Distribution.DomainName --output text)
```

- `DomainName` contains the **Region**. Without it, requests to a new bucket may be redirected or fail for a while.
- `OriginAccessIdentity` must be there, but **empty**. That is where the old OAI went.
- The two long ids are managed policies: *CachingOptimized* and *SecurityHeadersPolicy* (adds headers such as `X-Content-Type-Options`).

## 5. Let the distribution read the bucket

```bash
cat > bucket-policy.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOnlyOurDistribution",
      "Effect": "Allow",
      "Principal": { "Service": "cloudfront.amazonaws.com" },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::$BUCKET/*",
      "Condition": {
        "StringEquals": { "AWS:SourceArn": "arn:aws:cloudfront::$ACCOUNT_ID:distribution/$DIST_ID" }
      }
    }
  ]
}
EOF
aws s3api put-bucket-policy --bucket "$BUCKET" --policy file://bucket-policy.json
aws cloudfront wait distribution-deployed --id "$DIST_ID"
```

The **condition** is the important part. Without it, *any* CloudFront customer could point a distribution at your bucket. This policy is not "public", so Block Public Access stays on.

## 6. Test both ways

```bash
curl -sI "https://$DOMAIN/"
curl -s  "https://$DOMAIN/about/"
curl -sI "https://$BUCKET.s3.$AWS_REGION.amazonaws.com/index.html"
```

You want `200` for the first, the About page for the second, and **`403`** for the direct S3 address. Call the first one twice and watch `x-cache` change from `Miss` to `Hit` (or `RefreshHit`, because the page is `no-cache`).

**In the console:** CloudFront → Create distribution → Amazon S3 → choose the bucket → *Use recommended origin settings*. It creates the OAC and updates the bucket policy for you.

## 7. Deploy a new version

```bash
aws s3 sync dist/ "s3://$BUCKET/" --delete --exclude "assets/*" --cache-control "no-cache"
aws s3 sync dist/ "s3://$BUCKET/" --exclude "*" --include "assets/*" \
  --cache-control "public,max-age=31536000,immutable"
aws cloudfront create-invalidation --distribution-id "$DIST_ID" --paths "/index.html"
```

In a real pipeline upload the assets **first** and the HTML last, so that no page points to a file that isn't there yet.

## Problems

| Symptom | Reason |
|---|---|
| `403 AccessDenied` (XML) on every page | Bucket policy missing, wrong distribution id in `AWS:SourceArn`, or no OAC on the origin |
| `403` for one page | The key does not exist. Without `s3:ListBucket`, S3 says 403, not 404. Check the spelling |
| `403` only for KMS-encrypted objects | The KMS key policy must also allow `cloudfront.amazonaws.com` to decrypt |
| `/` works, `/about/` doesn't | No rewrite function; the default root object is only for `/` |
| Browser is redirected to the S3 address | Origin name without the Region, bucket still new |
| Old content after a deploy | Edge or browser cache. Look at `age` and `cache-control` in the answer |
| CORS errors for fonts | Set CORS on the bucket and attach a CORS response headers policy |

To show your own 404 page, use *custom error responses* in the distribution.

## Clean up

A distribution must be **disabled** first, and that takes some minutes. Delete it **before** the bucket.

```bash
# no-run  (needs the real answer of get-distribution-config)
ETAG=$(aws cloudfront get-distribution-config --id "$DIST_ID" --query ETag --output text)
aws cloudfront get-distribution-config --id "$DIST_ID" --query DistributionConfig --output json |
  jq '.Enabled = false' > disabled.json
aws cloudfront update-distribution --id "$DIST_ID" --if-match "$ETAG" --distribution-config file://disabled.json
aws cloudfront wait distribution-deployed --id "$DIST_ID"
rm -f disabled.json
```

```bash
etag() { aws cloudfront "$@" --query ETag --output text; }

aws cloudfront delete-distribution --id "$DIST_ID" --if-match "$(etag get-distribution --id "$DIST_ID")"
aws cloudfront delete-function --name notes-rewrite --if-match "$(etag describe-function --name notes-rewrite)"
aws cloudfront delete-origin-access-control --id "$OAC_ID" --if-match "$(etag get-origin-access-control --id "$OAC_ID")"

aws s3 rb "s3://$BUCKET" --force
rm -rf dist oac.json rewrite.js distribution.json bucket-policy.json
```

CloudFront wants the current **ETag** for each change. It is a check that nobody else edited the thing in between.

---

← [Amazon CloudFront](08-cloudfront.md) | [Section overview](README.md) · [Quick view](notes.md) | [Snow family](10-snow-family.md) →
