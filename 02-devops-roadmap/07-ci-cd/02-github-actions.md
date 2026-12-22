# GitHub Actions (my addition)

> Part of **CI/CD** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## What it is

**GitHub Actions** runs your pipeline when something happens in the repository: a push, a pull request, a timer, a button. The pipeline is a YAML file in `.github/workflows/`.

```text
 event (push) --> workflow (ci.yml) --> job "test"  on runner 1:  step, step, step
                                    \-> job "build" on runner 2:  step, step
```

| Word | Meaning |
|---|---|
| **Workflow** | One YAML file |
| **Event** | What starts it (`on:`) |
| **Job** | A group of steps on **one machine**. Jobs run in **parallel** unless you write `needs:` |
| **Step** | One command (`run:`) or one action (`uses:`) |
| **Action** | A reusable step, from a repository such as `actions/checkout` |
| **Runner** | The machine. GitHub-hosted (fresh VM each job) or self-hosted |

The most common surprise: **each job gets a new, empty machine**. Files from job A are not in job B. Pass them with artifacts, or push an image to a registry.

## A first workflow

```yaml
# file: .github/workflows/ci.yml
name: CI

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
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
      - run: npm run lint
      - run: npm test
```

Line by line:

| Part | Why |
|---|---|
| `permissions: contents: read` | The automatic `GITHUB_TOKEN` may only read. Add more per job when needed |
| `concurrency` | A new push to the same pull request cancels the old run. On `main` it does not cancel |
| `runs-on: ubuntu-24.04` | A fixed version. `ubuntu-latest` moves to a new release from time to time (now 26.04) |
| `timeout-minutes` | The default is 6 hours. A hanging test would burn minutes |
| `@3d3c42e… # v7.0.1` | A full commit **SHA**, not a tag. See [Pipeline security](07-pipeline-security.md) |
| `persist-credentials: false` | Don't leave the Git token on disk for later steps |
| `npm ci` | Installs exactly the lock file, and fails if it does not match `package.json` |

## Events you will use

```yaml
on:
  push:
    branches: [main]
    tags: ["v*"]
    paths-ignore: ["docs/**"]
  pull_request:
  schedule:
    - cron: "30 1 * * 1"        # Mondays 01:30 UTC
  workflow_dispatch:            # a "Run workflow" button
    inputs:
      env:
        type: choice
        options: [staging, production]
```

Cron runs in UTC and can start late when GitHub is busy. Trap: if a workflow with `paths-ignore` is a **required check**, a pull request that skips it stays "pending" and can't be merged.

## Order, conditions and data between jobs

```yaml
jobs:
  version:
    runs-on: ubuntu-24.04
    outputs:
      tag: ${{ steps.v.outputs.tag }}
    steps:
      - id: v
        run: echo "tag=${GITHUB_SHA::12}" >> "$GITHUB_OUTPUT"

  deploy:
    needs: version
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-24.04
    env:
      TAG: ${{ needs.version.outputs.tag }}
    steps:
      - run: echo "deploying $TAG"
```

| Special file | Use |
|---|---|
| `$GITHUB_OUTPUT` | `name=value` for later steps and jobs |
| `$GITHUB_ENV` | Environment variables for later **steps** in this job |
| `$GITHUB_STEP_SUMMARY` | Markdown shown on the run page |

Useful conditions: `if: failure()`, `if: always()` (for example to upload the test report even when tests failed).

## Matrix: the same job many times

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-24.04, windows-2025]
        node: [22, 24, 26]
        exclude:
          - { os: windows-2025, node: 22 }
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0
        with:
          node-version: ${{ matrix.node }}
      - run: npm ci && npm test
```

2 × 3 − 1 = **5 jobs**. By default one failure cancels the others; `fail-fast: false` lets all finish, so you see if only one version is broken. The maximum is 256 jobs in one run. Use a matrix for a **library**. An application runs on one Node version, so it needs only that one.

## Caching

`cache: npm` in `setup-node` stores npm's download cache (`~/.npm`), not `node_modules`. The key contains a hash of the lock file. For anything else use `actions/cache`:

```yaml
- uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
  with:
    path: ~/.cache/ms-playwright
    key: pw-${{ runner.os }}-${{ hashFiles('package-lock.json') }}
    restore-keys: |
      pw-${{ runner.os }}-
```

- Exact `key` found: cache hit.
- Not found: the newest cache that begins with a `restore-keys` value is used, and a new one is saved at the end.

| | Cache | Artifact |
|---|---|---|
| Purpose | Make the next run **faster** | **Keep** a result of this run |
| If it is missing | Slower, still correct | Something is wrong |
| Examples | npm downloads, Docker layers | Test report, built `dist/` |
| Actions | `actions/cache` | `actions/upload-artifact`, `actions/download-artifact` |

## A database for integration tests

`services:` starts containers next to the job.

```yaml
jobs:
  integration:
    runs-on: ubuntu-24.04
    services:
      postgres:
        image: postgres:17-alpine
        env:
          POSTGRES_PASSWORD: test
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U postgres"
          --health-interval 5s
          --health-retries 10
    env:
      DATABASE_URL: postgres://postgres:test@localhost:5432/postgres
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
      - run: npm ci && npm run test:integration
```

The health options matter: without them the tests may start before Postgres is ready.

## Reuse

| Way | What it is | Use it for |
|---|---|---|
| **Reusable workflow** | A workflow with `on: workflow_call`, called with `uses:` at **job** level | The same deploy job in ten repositories |
| **Composite action** | A folder with `action.yml` that groups steps | The same five setup steps in several jobs |

```yaml
jobs:
  deploy-staging:
    uses: ./.github/workflows/deploy.yml
    with:
      environment: staging
    permissions:
      id-token: write
      contents: read
```

## Hosted or self-hosted runners

| | GitHub-hosted | Self-hosted |
|---|---|---|
| Machine | New VM for each job | Yours; can keep old files |
| Care | None | Updates, disk, security |
| Access to a private network | Needs extra setup | Easy |
| Public repository | Fine | **Dangerous**: a stranger's pull request could run code on your machine |

Need self-hosted at scale? Run them as short-lived pods with Actions Runner Controller on Kubernetes.

## Debugging

- Re-run with **debug logging** switched on in the re-run dialog.
- `gh run list`, `gh run view --log-failed` and `gh run watch` in the terminal.
- **actionlint** finds mistakes in workflow files before you push.

## Common mistakes

- Expecting files from one job in the next.
- `npm install` instead of `npm ci`.
- Secrets in `echo`. GitHub masks known secrets, but not changed forms such as Base64.
- No `permissions:` block, so the token may have more rights than needed.
- A cache key without the lock file hash. Then the cache never updates.

---

← [What is CI/CD](01-what-is-ci-cd.md) | [Section overview](README.md) · [Quick view](notes.md) | [Secrets and OIDC to AWS](03-secrets-and-oidc-to-aws.md) →
