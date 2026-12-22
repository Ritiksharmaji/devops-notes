# Where the field is going

> Part of **What is DevOps** (GeeksforGeeks DevOps roadmap). Notes are in my own words. Written in December 2026.

Predictions age badly, so this page describes only directions that are already visible in normal companies, and what to do about each.

## 1. Platform engineering

"You build it, you run it" is a good idea, but it gave every product team a long list: Kubernetes, Terraform, pipelines, dashboards, security scans. Many developers now spend too much time on it.

**Platform engineering** answers this with an internal product. A platform team offers ready-made, supported paths:

```text
without a platform                      with a platform
team A: own pipeline, own Helm chart    team A \
team B: own pipeline, own Terraform     team B  --> "new service" template --> repo, pipeline,
team C: asks team B, copies             team C /                              dashboard, alerts
```

| Term | Meaning |
|---|---|
| **Internal developer platform (IDP)** | The collection of self-service tools |
| **Golden path** | The recommended, supported way to do a common job. Not a prison: you may leave it, but then you maintain your own way |
| **Developer portal** | A website over the platform: service catalogue, templates, docs. Backstage is the known open-source one |
| **Cognitive load** | How much a team must keep in its head. The platform should reduce it |

The important point is **platform as a product**: the users are developers, so ask them, write docs, and measure if they choose it freely. A platform that everybody is forced to use and nobody likes is the old operations wall with a nicer website.

**For you:** build a reusable pipeline or a project template once. That is platform work in small.

## 2. GitOps

Classic pipelines **push**: the CI server has the keys to production and runs a deploy command. **GitOps** turns this around: an agent **inside** the cluster pulls from Git and makes reality match.

The OpenGitOps project describes it with four principles: the desired state is **declarative**, **versioned and immutable**, **pulled automatically**, and **continuously reconciled**.

| | Push (classic CI/CD) | Pull (GitOps) |
|---|---|---|
| Who changes the cluster | The pipeline | An agent in the cluster (Argo CD, Flux) |
| Production credentials | In the CI system | Stay in the cluster |
| Somebody edits by hand | Nobody notices | Shown as drift, and can be put back |
| Rollback | Run the pipeline again | `git revert` |
| Good for | Any target | Kubernetes above all |

The idea is easy to see without Kubernetes. A loop compares the wanted state with the real one and repairs only the difference:

```bash
mkdir -p wanted real
echo 'replicas: 3' > wanted/web.yaml
echo 'replicas: 1' > wanted/worker.yaml

reconcile() {
  if diff -rq wanted real >/dev/null; then echo "in sync"; else
    echo "drift found:"; diff -r wanted real | grep '^[<>O]' || true
    rsync -a --delete wanted/ real/; echo "repaired"
  fi
}
reconcile                                   # first run: nothing exists yet
reconcile
echo 'replicas: 9' > real/web.yaml          # somebody edits production by hand
reconcile
```

```text
drift found:
Only in wanted: web.yaml
Only in wanted: worker.yaml
repaired
in sync
drift found:
< replicas: 3
> replicas: 9
repaired
```

Kubernetes controllers, Terraform and Argo CD are all this loop, with more care.

**For you:** learn plain `kubectl` and Helm first, then add Argo CD to a project. See [Kubernetes](../../04-kubernetes/README.md).

## 3. AI in DevOps

Most developers now use AI assistants at work: 90 % of the people in DORA's 2025 survey said so. What does it change?

| Useful today | Be careful |
|---|---|
| First draft of a Dockerfile, pipeline or Terraform module | It may use old versions, or options that don't exist |
| Explaining an unknown error or a long log | It sounds sure even when it is wrong |
| Writing tests, docs, runbooks | Never paste secrets or customer data |
| Summarising an incident timeline | The cause still needs a person to check it |

The same DORA report calls AI an **amplifier**: it makes strong teams stronger and shows the weak points of others. It found that AI use goes together with more throughput, but also with **less stability**. That is logical: more code arrives faster, so tests, review, small batches and rollback matter **more**, not less.

Sensible rules when an AI tool or agent touches infrastructure:

- It proposes; the change goes through a **pull request**, `terraform plan` and the normal checks.
- It gets its own account with **few permissions**, read-only at first, and its actions are logged.
- Anything that can't be undone needs a person.
- You must be able to **explain every line** you merge. This is also what an interviewer tests.

There is a second side: **running** AI systems. Models need GPUs, large files, versions, monitoring and cost control. This is often called **MLOps**, and it is mostly the DevOps you learn here, plus some new parts.

## 4. Security in the supply chain

Your pipeline can reach production, so attackers aim at it. In March 2026 attackers moved almost all version tags of a popular scanning action, `aquasecurity/trivy-action`, to malicious code that stole secrets from CI runs. Workflows that used a tag ran it without any change on their side.

What teams do now:

- **Pin** third-party actions to a full commit SHA, not a tag, and let a bot propose updates.
- Use **short-lived credentials** (OIDC) instead of stored cloud keys.
- Give each job the smallest `permissions`.
- Create an **SBOM** (list of everything inside an artifact) and sign images.

More in [CI/CD](../07-ci-cd/README.md).

## 5. Quieter changes

| Direction | What it means |
|---|---|
| **OpenTelemetry** | One open standard to send metrics, logs and traces to any monitoring product |
| **FinOps** | Engineers see and own the cloud cost of their service |
| **Terraform's licence** | It left open source for the BSL licence in 2023. **OpenTofu** is the open-source fork; the language is nearly the same |
| **Less server work** | Managed containers and serverless for many apps; Kubernetes where it is really needed |
| **DataOps** | The same ideas (versions, tests, pipelines, monitoring) for data |

## What does not change

Linux, networking, HTTP, permissions, reading logs, small changes, backups that were tested, and clear writing. If you have limited time, put it there. Tools on top of these are learned in weeks.

## Common mistakes

- **Learning only the newest tool.** Argo CD is hard to understand if a Deployment is still unclear.
- **Believing "DevOps is dead".** Names change. Somebody still has to bring changes to users safely.
- **Accepting AI output because it runs once.** Ask: what happens on the second run, and when it fails halfway?

---

← [The 13-week roadmap](04-roadmap-13-weeks.md) | [Section overview](README.md) · [Quick view](notes.md)
