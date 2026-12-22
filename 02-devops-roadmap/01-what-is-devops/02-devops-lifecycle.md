# The DevOps lifecycle

> Part of **What is DevOps** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## The loop

The lifecycle is drawn as a figure eight, because it never ends: what you learn in production becomes the next plan.

```text
        DEV                                  OPS
   plan ---> code                     release ---> deploy
    ^          |                         ^            |
    |          v                         |            v
    |        build ---> test ------------+         operate
    |                                                 |
    +------------------- monitor <--------------------+
                 (what happened becomes the next plan)
```

Different books draw 6, 7 or 8 steps. The names don't matter much. What matters: **each arrow is automatic where possible, and a failure stops the change early.**

## Each step, with a tool

| Step | What happens | Common tools today | One simple choice to learn first |
|---|---|---|---|
| **Plan** | Decide and split the work into small pieces | GitHub Issues, Jira, Azure Boards | GitHub Issues |
| **Code** | Write, review, merge | Git with GitHub, GitLab, Bitbucket | [Git](../../01-git/README.md) + GitHub |
| **Build** | Turn code into one **artifact** (jar, image) | npm, Maven, Gradle, Docker | [Docker](../../03-docker/README.md) |
| **Test** | Unit, integration, lint, security scans | JUnit, Jest, pytest, SonarQube, Trivy | Your language's test tool |
| **Release** | Give the artifact a version and store it | GHCR, Docker Hub, Amazon ECR, Nexus | GitHub Container Registry |
| **Deploy** | Put that version in an environment | GitHub Actions, GitLab CI, Jenkins, Argo CD | [GitHub Actions](../07-ci-cd/README.md) |
| **Operate** | Run, scale, patch, back up, change config | [Kubernetes](../../04-kubernetes/README.md), [AWS](../../05-aws/README.md), Terraform, Ansible | One cloud + [Terraform](../06-infrastructure-as-code/README.md) |
| **Monitor** | Metrics, logs, traces, alerts | Prometheus, Grafana, OpenTelemetry, CloudWatch, Datadog | [Prometheus + Grafana](../08-monitoring/README.md) |

You don't need every tool in a row. In an interview, know **one per step well**, and be able to say what the others are for.

## Two rules that hold the loop together

**1. Build once, deploy many.** The image tested in staging is the *same* image that goes to production. Only the configuration changes. If you rebuild for production, you deploy something nobody tested.

**2. Fail early.** Put the cheap checks first. A lint error should cost 20 seconds, not appear after a 15-minute build.

```text
cheap and fast  ------------------------------------>  slow and expensive
lint -> unit tests -> build -> integration tests -> staging -> production
```

## See the whole loop in 40 lines of shell

Real pipelines use CI servers and registries, but the logic is small. Here a "web app" is one file, an artifact is a `.tar.gz`, and the server is a folder. Try to find each step.

Create the project:

```bash
git config --global user.name "Asha"
git config --global user.email "asha@example.com"
git config --global init.defaultBranch main
git init -q shop
mkdir -p shop/app
echo '<h1>Shop v1</h1>' > shop/app/index.html
git -C shop add .
git -C shop commit -qm "First version"
```

The pipeline:

```bash
# file: pipeline.sh
#!/usr/bin/env bash
set -euo pipefail
repo=$PWD/shop; registry=$PWD/registry; server=$PWD/server; url=http://localhost:8080
mkdir -p "$registry" "$server/releases"

say() { printf '%-8s %s\n' "[$1]" "$2"; }

# TEST: the page must have a heading
grep -q '<h1>' "$repo/app/index.html" || { say test "FAILED: no heading"; exit 1; }
say test ok

# BUILD + RELEASE: one artifact, named after the commit
version=$(git -C "$repo" rev-parse --short HEAD)
tar -czf "$registry/shop-$version.tar.gz" -C "$repo/app" .
say release "artifact stored"

# DEPLOY: unpack next to the old one, then switch a link
mkdir -p "$server/releases/$version"
tar -xzf "$registry/shop-$version.tar.gz" -C "$server/releases/$version"
previous=$(readlink "$server/current" || true)
ln -sfn "releases/$version" "$server/current"
say deploy "new version is live"

# MONITOR: ask the running app, and roll back if it is unhealthy
if curl -fsS --retry 5 --retry-connrefused --retry-delay 1 "$url/current/" | grep -q 'Shop'; then
  say monitor healthy
else
  say monitor "UNHEALTHY, rolling back"
  [ -n "$previous" ] && ln -sfn "$previous" "$server/current"
  exit 1
fi
```

Start the "server" and run the pipeline:

```bash
mkdir -p server
(python3 -m http.server 8080 --directory server >/dev/null 2>&1 &)
curl -s --retry 10 --retry-connrefused --retry-delay 1 -o /dev/null localhost:8080
bash pipeline.sh
curl -s localhost:8080/current/
```

```text
[test]   ok
[release] artifact stored
[deploy] new version is live
[monitor] healthy
<h1>Shop v1</h1>
```

Now a bad change that the test catches. Nothing is deployed:

```bash
echo 'Shop v2 without heading' > shop/app/index.html
git -C shop commit -qam "Break the heading"
bash pipeline.sh || echo "pipeline stopped"
curl -s localhost:8080/current/
```

```text
[test]   FAILED: no heading
pipeline stopped
<h1>Shop v1</h1>
```

And one that the test does **not** catch. The health check does, and the old version comes back:

```bash
echo '<h1>Oops</h1>' > shop/app/index.html
git -C shop commit -qam "Pass the test, but wrong content"
bash pipeline.sh || echo "pipeline failed"
curl -s localhost:8080/current/
```

```text
[test]   ok
[release] artifact stored
[deploy] new version is live
[monitor] UNHEALTHY, rolling back
pipeline failed
<h1>Shop v1</h1>
```

What this small script already shows:

- The version is the **commit id**, so you always know which code is live.
- Deployment is a **switch**, not an edit of running files. Rollback is the same switch in the other direction.
- Tests never find everything. **Monitoring after the deployment is part of the deployment.**

## Common mistakes

- **Stopping at "deploy".** Without the monitor step the loop is open, and users are your alerting system.
- **Rebuilding per environment.** See rule 1.
- **Manual steps in the middle.** An approval button is fine. "Then Ravi copies the file" is not.
- **Tagging everything `latest`.** You can't roll back to "latest". Use the commit id or a version number.

---

← [What is DevOps?](01-what-is-devops.md) | [Section overview](README.md) · [Quick view](notes.md) | [Roles and responsibilities](03-roles-and-responsibilities.md) →
