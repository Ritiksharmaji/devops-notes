# What is CI/CD (my addition)

> Part of **CI/CD** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## The problem

Without automation, a release looks like this: five developers work on their own branches for three weeks, merge everything on Friday, fix conflicts all evening, and one person copies files to the server with a checklist. It is slow, and it fails in a different way each time.

**CI/CD** is the practice of making small changes and letting a **pipeline** build, test and release each one the same way.

## Three terms

| Term | Means | The question it answers |
|---|---|---|
| **Continuous integration (CI)** | Everyone merges small changes into the main branch often (at least daily). Each change is built and tested automatically | "Does it still work together?" |
| **Continuous delivery (CD)** | Every change that passes is **ready** for production. A person presses the button | "Could we release now?" |
| **Continuous deployment (CD)** | Every change that passes **goes** to production, with no button | "Why wait?" |

```text
 commit -> build -> test -> package -> staging -> [ person approves ] -> production    delivery
 commit -> build -> test -> package -> staging ------------------------> production    deployment
 |<------------ CI ----------->|
```

CI is first a **habit**, and only then a tool. A team with Jenkins and branches that live for a month does not do continuous integration.

## The stages of a pipeline

| Stage | What happens | Typical tools (Node) | Goal time |
|---|---|---|---|
| **Lint and types** | Find mistakes without running code | ESLint, `tsc --noEmit` | Seconds |
| **Unit tests** | Small, fast tests | `node:test`, Vitest, Jest | 1–2 minutes |
| **Build** | Make the thing you ship | `npm run build`, `docker build` | Minutes |
| **Integration tests** | With a real database in a container | Testcontainers, Compose | Minutes |
| **Security checks** | Known holes in packages, secrets, image | `npm audit`, Trivy, secret scanning | Minutes |
| **Publish** | Store the artifact with a unique version | ECR, Docker Hub, npm | Seconds |
| **Deploy to staging** | Same method as production | Terraform, Helm, ECS | Minutes |
| **Smoke test** | "Is it alive? Can I log in?" | `curl`, Playwright | Seconds |
| **Deploy to production** | Rolling, blue/green or canary | Same as staging | Minutes |
| **Watch** | Error rate and latency after the release | Prometheus, CloudWatch | Always |

Put the **fast** checks first. A developer should hear about a missing semicolon in 20 seconds, not after a 15-minute build.

## A tiny pipeline in Bash

A CI server does nothing magic. It runs commands in a clean folder and stops at the first one that fails. We can write that in a few lines.

```bash
mkdir -p app && cd app
cat > price.sh <<'SH'
#!/usr/bin/env bash
# price.sh AMOUNT PERCENT -> amount after discount
echo $(( $1 - $1 * $2 / 100 ))
SH
cat > test.sh <<'SH'
#!/usr/bin/env bash
got=$(bash price.sh 200 10)
[ "$got" = 180 ] && echo "ok: 10% off 200 is 180" || { echo "FAIL: got $got, want 180"; exit 1; }
SH
cat > pipeline.sh <<'SH'
#!/usr/bin/env bash
set -euo pipefail
version=${1:?give a version}
stage() { echo "== $1"; shift; "$@"; }
stage lint    bash -n price.sh
stage test    bash test.sh
stage package tar -czf "price-$version.tgz" price.sh
stage deploy  bash -c "mkdir -p ../prod && tar -xzf price-$version.tgz -C ../prod"
echo "released $version"
SH
bash pipeline.sh 1.0.0
```

```text
== lint
== test
ok: 10% off 200 is 180
== package
== deploy
released 1.0.0
```

Now someone breaks the code. The pipeline must stop **before** the deploy:

```bash
sed -i 's|\$1 - \$1|$1 + $1|' price.sh
bash pipeline.sh 1.1.0 || echo "pipeline failed, exit code $?"
ls *.tgz
bash ../prod/price.sh 200 10
```

```text
== lint
== test
FAIL: got 220, want 180
pipeline failed, exit code 1
price-1.0.0.tgz
180
```

Production still has the good version, and no `1.1.0` package exists. That is the whole point of CI. The signal between the tool and the pipeline is only the **exit code**: 0 is good, anything else stops the line. So a test script that ends with `|| true` makes the pipeline useless.

## Rules of a good pipeline

1. **Build once, deploy the same artifact everywhere.** Don't rebuild for production; you would ship something that nobody tested. Only the configuration changes between environments.
2. **Give every artifact a unique version**, usually the Git commit SHA. Never deploy `latest`.
3. **Everything in Git**: the pipeline file, Dockerfile and infrastructure code.
4. **A clean machine every time.** "Works only on the build server" is the old "works on my machine".
5. **Keep it under about 10 minutes** for a pull request. People avoid slow pipelines.
6. **A red main branch is urgent.** Fix it or revert before new work.
7. **Remove flaky tests** or fix them. When people press "re-run" by habit, nobody believes a red result.

## Trunk-based development

CI works best with **short-lived branches** (hours to two days) into one main branch. Unfinished features go in behind a **feature flag**: the code is deployed but switched off. Long-lived `develop` and `release` branches (Git Flow) suit software with several supported versions, such as a desktop product. See the [Git notes](../../01-git/README.md).

## How to measure it: DORA metrics

The DORA research group uses five numbers:

| Group | Metric | Question |
|---|---|---|
| Throughput | **Change lead time** | From commit to production: how long? |
| Throughput | **Deployment frequency** | How often do we deploy? |
| Throughput | **Failed deployment recovery time** | How fast do we recover from a bad deploy? |
| Instability | **Change fail rate** | How many deploys need a quick fix or rollback? |
| Instability | **Deployment rework rate** | How many deploys were unplanned, because of an incident? |

Older articles list **four** keys and call the recovery one MTTR. The research shows that speed and stability go **together**: small changes are both faster and safer.

## Tools

| Tool | Note |
|---|---|
| **GitHub Actions** | Built into GitHub, easiest start. See [topic 2](02-github-actions.md) |
| **GitLab CI/CD** | Built into GitLab, one `.gitlab-ci.yml` |
| **Jenkins** | Self-hosted, very flexible, common in older companies. See [topic 4](04-jenkins.md) |
| **CircleCI, Buildkite, Azure Pipelines** | Hosted or mixed |
| **AWS CodePipeline + CodeBuild** | Inside AWS |
| **Argo CD, Flux** | Only the deploy part, for Kubernetes: **GitOps**, where the cluster pulls its wanted state from Git |

## Common mistakes

- Calling it CI because there is a build server, while branches live for weeks.
- Testing one image and building another for production.
- Deploying by hand "only this time". Now nobody knows what runs.
- No rollback plan. Decide how to go back **before** you deploy.

---

[Section overview](README.md) · [Quick view](notes.md) | [GitHub Actions](02-github-actions.md) →
