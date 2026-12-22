# A full pipeline for a Node API (my addition)

> Part of **CI/CD** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## The plan

A small API goes from pull request to production on ECS Fargate, with GitHub Actions.

```text
pull request:   test  +  build image and scan (no push)
merge to main:  test  ->  build, scan, push ONE image to ECR
                      ->  deploy to staging -> smoke test
                      ->  [approval] -> deploy the SAME image to production -> smoke test
```

I checked the YAML and shell syntax, but I have **not run** this pipeline: it needs a GitHub repository, an AWS account and a Node image that is not in my test setup.

What must exist already (make it with [Terraform](../06-infrastructure-as-code/README.md)): an ECR repository, ECS clusters and services for staging and production with a load balancer, and the OIDC roles from [topic 3](03-secrets-and-oidc-to-aws.md). For ECS itself see the [ECS notes](../../05-aws/ecs.md).

## The application

```js
// file: src/app.js
import { createServer } from "node:http";

export function createApp({ version = "dev" } = {}) {
  return createServer((req, res) => {
    const send = (code, body) => {
      res.writeHead(code, { "content-type": "application/json" });
      res.end(JSON.stringify(body));
    };
    if (req.url === "/health") return send(200, { status: "ok", version });
    if (req.url === "/api/hello") return send(200, { message: "hello" });
    send(404, { error: "not found" });
  });
}
```

```js
// file: src/server.js
import { createApp } from "./app.js";

const server = createApp({ version: process.env.APP_VERSION });
server.listen(process.env.PORT ?? 3000, "0.0.0.0");

// ECS and Kubernetes send SIGTERM before they stop a container.
process.on("SIGTERM", () => server.close(() => process.exit(0)));
```

```js
// file: test/app.test.js
import assert from "node:assert/strict";
import { after, before, test } from "node:test";
import { createApp } from "../src/app.js";

const server = createApp({ version: "test" });
let base;

before(async () => {
  await new Promise((resolve) => server.listen(0, resolve));
  base = `http://localhost:${server.address().port}`;
});
after(() => server.close());

test("health shows the version", async () => {
  const res = await fetch(`${base}/health`);
  assert.equal(res.status, 200);
  assert.deepEqual(await res.json(), { status: "ok", version: "test" });
});

test("unknown path gives 404", async () => {
  const res = await fetch(`${base}/nope`);
  assert.equal(res.status, 404);
});
```

`package.json` needs `"type": "module"` and the scripts `"start": "node src/server.js"` and `"test": "node --test"`. The app and server are in separate files so that tests can start it on a random port.

The `/health` answer contains the **version**. The pipeline uses that to prove that the new code is really live.

```dockerfile
# file: Dockerfile
FROM node:24-alpine
ENV NODE_ENV=production
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
COPY src ./src
ARG APP_VERSION=dev
ENV APP_VERSION=$APP_VERSION
USER node
EXPOSE 3000
CMD ["node", "src/server.js"]
```

## The pipeline

```yaml
# file: .github/workflows/pipeline.yml
name: Pipeline

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: pipeline-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  test:
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm test
      - run: npm audit --omit=dev --audit-level=high

  image:
    needs: test
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    permissions:
      contents: read
      id-token: write
    outputs:
      tag: ${{ steps.tag.outputs.tag }}
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - id: tag
        run: echo "tag=${GITHUB_SHA::12}" >> "$GITHUB_OUTPUT"

      - uses: docker/setup-buildx-action@f87e5991a6d7451dcb8d9637bfbc97413f497069 # v4.4.1

      - name: Build into the local Docker, don't push yet
        uses: docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc # v7.4.0
        with:
          context: .
          load: true
          tags: shop-api:${{ steps.tag.outputs.tag }}
          build-args: APP_VERSION=${{ steps.tag.outputs.tag }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Scan the image
        uses: aquasecurity/trivy-action@ed142fd0673e97e23eac54620cfb913e5ce36c25 # v0.36.0
        with:
          image-ref: shop-api:${{ steps.tag.outputs.tag }}
          severity: CRITICAL,HIGH
          ignore-unfixed: true
          exit-code: "1"

      - uses: aws-actions/configure-aws-credentials@789683517d297d8e6dae7a179e3ab5483a61a739 # v6.3.3
        if: github.event_name == 'push'
        with:
          role-to-assume: ${{ vars.AWS_PUSH_ROLE_ARN }}
          aws-region: ${{ vars.AWS_REGION }}

      - id: ecr
        if: github.event_name == 'push'
        uses: aws-actions/amazon-ecr-login@4e2d8e39d7a39068ab482ed3757ebcfbe06f5e47 # v2.2.1

      - name: Push the image that was scanned
        if: github.event_name == 'push'
        env:
          TAG: ${{ steps.tag.outputs.tag }}
          REGISTRY: ${{ steps.ecr.outputs.registry }}
        run: |
          docker tag "shop-api:$TAG" "$REGISTRY/shop-api:$TAG"
          docker push "$REGISTRY/shop-api:$TAG"

  staging:
    if: github.event_name == 'push'
    needs: image
    uses: ./.github/workflows/deploy.yml
    permissions:
      contents: read
      id-token: write
    with:
      environment: staging
      tag: ${{ needs.image.outputs.tag }}

  production:
    needs: [image, staging]
    uses: ./.github/workflows/deploy.yml
    permissions:
      contents: read
      id-token: write
    with:
      environment: production
      tag: ${{ needs.image.outputs.tag }}
```

The deploy steps are the same for both environments, so they live in one reusable workflow:

```yaml
# file: .github/workflows/deploy.yml
name: Deploy

on:
  workflow_call:
    inputs:
      environment:
        required: true
        type: string
      tag:
        required: true
        type: string

jobs:
  deploy:
    runs-on: ubuntu-24.04
    timeout-minutes: 30
    environment: ${{ inputs.environment }}
    concurrency:
      group: deploy-${{ inputs.environment }}
      cancel-in-progress: false
    permissions:
      contents: read
      id-token: write
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - uses: aws-actions/configure-aws-credentials@789683517d297d8e6dae7a179e3ab5483a61a739 # v6.3.3
        with:
          role-to-assume: ${{ vars.AWS_DEPLOY_ROLE_ARN }}
          aws-region: ${{ vars.AWS_REGION }}

      - id: ecr
        uses: aws-actions/amazon-ecr-login@4e2d8e39d7a39068ab482ed3757ebcfbe06f5e47 # v2.2.1

      - id: task
        name: Put the new image into the task definition
        uses: aws-actions/amazon-ecs-render-task-definition@8d79160660ad39c402a16e5fc7cd2a32e8f7d6b7 # v1.9.1
        with:
          task-definition: deploy/task-${{ inputs.environment }}.json
          container-name: api
          image: ${{ steps.ecr.outputs.registry }}/shop-api:${{ inputs.tag }}

      - name: Deploy and wait until it is stable
        uses: aws-actions/amazon-ecs-deploy-task-definition@9063232df05ea8445e5f7a43715a5e9b8a5cfa9f # v2.6.5
        with:
          task-definition: ${{ steps.task.outputs.task-definition }}
          cluster: ${{ vars.ECS_CLUSTER }}
          service: ${{ vars.ECS_SERVICE }}
          wait-for-service-stability: true

      - name: Smoke test
        env:
          URL: ${{ vars.APP_URL }}
          TAG: ${{ inputs.tag }}
        run: |
          curl -fsS --retry 10 --retry-delay 3 --retry-all-errors "$URL/health" | tee health.json
          test "$(jq -r .version health.json)" = "$TAG"
```

## Settings in GitHub

| Where | What |
|---|---|
| Repository variables | `AWS_REGION`, `AWS_PUSH_ROLE_ARN` |
| Environment `staging` | `AWS_DEPLOY_ROLE_ARN`, `ECS_CLUSTER`, `ECS_SERVICE`, `APP_URL` |
| Environment `production` | The same names, other values, plus **required reviewers** and "only branch `main`" |
| Branch rules for `main` | Pull request needed; `test` and `image` must pass |

There is **no secret** in the list. All AWS access uses OIDC.

## Why it is built this way

| Decision | Reason |
|---|---|
| Build once, one tag | Production gets the exact image that staging tested |
| Tag = commit SHA | You can go from a running container to the code. Turn on **immutable tags** in ECR |
| Scan **before** push | A bad image never reaches the registry |
| `if: push` on the AWS steps | A pull request never gets cloud credentials |
| Two roles | The push role can't deploy; the deploy role can't push |
| Deploy job never cancelled | Stopping in the middle leaves an unclear state |
| `wait-for-service-stability` | Without it the job is green before the new containers have even started |
| Smoke test checks the version | A health check alone would also pass with the **old** version still running |

The deploy role needs `iam:PassRole` for the task's roles, or the deploy fails with AccessDenied. This is the most common first error.

## Rollback

Two layers:

1. **Automatic**: turn on the **deployment circuit breaker** with rollback in the ECS service. If the new tasks don't become healthy, ECS returns to the last good version. Then the smoke test sees the old version and the pipeline goes red, as it should.
2. **By hand**: `git revert` the bad commit and let the pipeline run. If minutes count, point the service at the previous task definition:

```bash
# no-run  (needs an AWS account)
aws ecs list-task-definitions --family-prefix shop-api --sort DESC --max-items 5
aws ecs update-service --cluster prod --service shop-api --task-definition shop-api:41
```

## Database migrations

Run migrations as a **separate step before** the deploy (a one-off ECS task), and make each one work with **both** the old and the new code. During a rolling deploy both run at the same time. The method has a name: **expand and contract**.

| Release | Change |
|---|---|
| 1 | Add the new column, empty allowed. The code writes both |
| 2 | Fill old rows. The code reads the new column |
| 3 | Drop the old column |

## The same pipeline for Kubernetes

Only the deploy job changes: `helm upgrade --install shop-api ./chart --set image.tag=$TAG --wait`. Or with GitOps: the job commits the new tag to a config repository, and Argo CD applies it. See [Kubernetes](../../04-kubernetes/README.md).

## Common mistakes

- Building again for production.
- Deploying without waiting, and reporting success too early.
- One role with all rights for the whole pipeline.
- Migrations that delete a column in the same release that stops using it.

---

← [Jenkins](04-jenkins.md) | [Section overview](README.md) · [Quick view](notes.md) | [Deployment strategies and rollback](06-deployment-strategies-and-rollback.md) →
