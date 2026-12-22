# Amazon ECR

> Part of **Lambda and containers** (GeeksforGeeks AWS tutorial, section 5). Notes are in my own words.

## What it is

**Amazon ECR** (Elastic Container Registry) stores container images in your AWS account. It is like Docker Hub, but private by default, protected by IAM, and close to ECS, EKS and Lambda.

| Word | Meaning |
|---|---|
| **Registry** | One per account and Region: `111122223333.dkr.ecr.ap-south-1.amazonaws.com` |
| **Repository** | One image name with all its tags, for example `notes/api` |
| **Tag** | A name for a version: `1.4.0`, `git-3f9c2a1` |
| **Digest** | `sha256:…`, the exact content. It can never point to something else |
| **ECR Public** | `public.ecr.aws`, a gallery that everyone can pull from |

There is no default Docker login that lasts: you log in with a token that is valid for **12 hours**.

## The push flow

**Billable:** storage per GB-month and data transfer out to the internet. A pull into the same Region is not charged as transfer out. Prices: [aws.amazon.com/ecr/pricing](https://aws.amazon.com/ecr/pricing/).

```
docker build ──► docker tag ──► docker login (token from AWS) ──► docker push ──► ECS / EKS / Lambda pull
```

**1. Create the repository**

```bash
export AWS_REGION=ap-south-1
ACCOUNT=111122223333          # your account id
REGISTRY=$ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com
REPO=notes/api

aws ecr create-repository --repository-name $REPO \
  --image-tag-mutability IMMUTABLE \
  --encryption-configuration encryptionType=AES256
```

`IMMUTABLE` means a tag can be pushed only once. So `1.4.0` is always the same image, and a rollback really gives you the old one. If you want one moving tag such as `latest`, use `IMMUTABLE_WITH_EXCLUSION` with an exclusion filter.

**2. Build something**

```dockerfile
# file: Dockerfile
FROM public.ecr.aws/docker/library/node:24-alpine
WORKDIR /app
COPY server.js .
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

```js
// file: server.js
const http = require("node:http");

http
  .createServer((req, res) => res.end("hello from ECR\n"))
  .listen(3000, "0.0.0.0");
```

**3. Log in, build, push**

```bash
aws ecr get-login-password | docker login --username AWS --password-stdin $REGISTRY

TAG=1.0.0                     # in CI: TAG=$(git rev-parse --short HEAD)
docker build --platform linux/amd64 -t $REGISTRY/$REPO:$TAG .
docker push $REGISTRY/$REPO:$TAG
```

- The user name is always the word `AWS`.
- `--platform`: an image built on an Apple Silicon Mac is ARM. On an x86 server it fails with `exec format error`. Either build for `linux/amd64` or run on Graviton.
- The repository must exist before the push.

**4. Look at the result**

```bash
aws ecr describe-images --repository-name $REPO \
  --query 'sort_by(imageDetails,&imagePushedAt)[].{tags:imageTags,digest:imageDigest,size:imageSizeInBytes}'
```

**In the console:** ECR → Repositories → Create. Open the repository and press **View push commands**: it shows the commands ready to copy.

## Who may push and pull

- **ECS**: the task execution role (`AmazonECSTaskExecutionRolePolicy`).
- **EKS nodes**: `AmazonEC2ContainerRegistryPullOnly`.
- **CI (GitHub Actions)**: a role through OIDC, with push rights on this repository only. No access keys in the CI settings.
- **Another account**: a **repository policy** on the repository, plus IAM rights on their side.

`ecr:GetAuthorizationToken` must be allowed on `*`. All other actions can be limited to a repository ARN.

## Lifecycle policy: delete old images

Each CI build adds an image, and storage grows for ever. A lifecycle policy removes them automatically:

```bash
cat > lifecycle.json <<'EOF'
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Remove untagged images after 3 days",
      "selection": {
        "tagStatus": "untagged",
        "countType": "sinceImagePushed",
        "countUnit": "days",
        "countNumber": 3
      },
      "action": { "type": "expire" }
    },
    {
      "rulePriority": 2,
      "description": "Keep only the last 20 images",
      "selection": {
        "tagStatus": "any",
        "countType": "imageCountMoreThan",
        "countNumber": 20
      },
      "action": { "type": "expire" }
    }
  ]
}
EOF

# preview first: nothing is deleted
aws ecr start-lifecycle-policy-preview --repository-name $REPO \
  --lifecycle-policy-text file://lifecycle.json
aws ecr get-lifecycle-policy-preview --repository-name $REPO

aws ecr put-lifecycle-policy --repository-name $REPO \
  --lifecycle-policy-text file://lifecycle.json
```

- Lower number = higher priority. A rule with `any` must have the highest number.
- Images go within 24 hours after they match.
- The policy **does not know what is running**. If production still uses image number 21, the next new task cannot pull it. Keep enough images.
- A rule can also **archive** instead of expire: cheaper storage, but the image must be restored before you can pull it.

## Scanning for vulnerabilities

| | Basic | Enhanced (Amazon Inspector) |
|---|---|---|
| Finds problems in | OS packages | OS packages **and** language packages (npm, pip, Maven …) |
| When | On push, or by hand | On push, and **continuously** when new CVEs appear |
| Price | Not on the ECR price list | Billed by Amazon Inspector |

Scanning is set for the **whole registry** (account + Region). The old per-repository option `--image-scanning-configuration` is being deprecated.

```bash
# affects all repositories that match the filter
aws ecr put-registry-scanning-configuration --scan-type BASIC \
  --rules '[{"scanFrequency":"SCAN_ON_PUSH","repositoryFilters":[{"filter":"notes/*","filterType":"WILDCARD"}]}]'

aws ecr start-image-scan --repository-name $REPO --image-id imageTag=$TAG
aws ecr wait image-scan-complete --repository-name $REPO --image-id imageTag=$TAG
aws ecr describe-image-scan-findings --repository-name $REPO --image-id imageTag=$TAG \
  --query 'imageScanFindings.findingSeverityCounts'
```

The best fix for most findings is a newer or smaller base image, not a patch by hand. A scan only reports. To block a release, let CI read the result and fail.

## More features in one line each

- **Pull through cache**: ECR keeps a copy of images from Docker Hub, GitHub and others, so you avoid their rate limits.
- **Replication**: copy images to other Regions or accounts automatically.
- **VPC endpoints**: private subnets can pull without a NAT gateway. You need `ecr.api`, `ecr.dkr` and the S3 gateway endpoint.
- **Managed signing**: ECR signs images on push, so you can check where they came from.

## Clean up

```bash
aws ecr put-registry-scanning-configuration --scan-type BASIC --rules '[]'
aws ecr delete-repository --repository-name $REPO --force     # --force also deletes the images
docker logout $REGISTRY
rm -f lifecycle.json
```

If your registry already had scanning rules, put those back instead of the empty list.

## Common errors

| Error | Reason |
|---|---|
| `no basic auth credentials` | Not logged in, token older than 12 hours, or another Region |
| `name unknown: The repository … does not exist` | Create it first; check Region and name |
| `ImageTagAlreadyExistsException` | The tag exists and tags are immutable. Use a new tag |
| `CannotPullContainerError` in ECS | Execution role, or no network path to ECR |
| `exec format error` | Wrong CPU architecture |

---
← [Amazon EKS](05-amazon-eks.md) | [Section overview](README.md) · [Quick view](notes.md)
