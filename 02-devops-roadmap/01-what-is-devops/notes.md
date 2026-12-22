# What is DevOps — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [What is DevOps?](01-what-is-devops.md) | Builders and runners share one goal; small changes, automated, measured |
| 2 | [Lifecycle](02-devops-lifecycle.md) | Plan, code, build, test, release, deploy, operate, monitor, and again |
| 3 | [Roles](03-roles-and-responsibilities.md) | DevOps: the path; SRE: reliability; platform: self-service for many teams |
| 4 | [13-week roadmap](04-roadmap-13-weeks.md) | One complete round, one growing project, a check for every stage |
| 5 | [Where it is going](05-where-the-field-is-going.md) | Platforms, GitOps, AI as an amplifier, supply-chain security |

## The loop, with one tool each

| Step | Tool to know first | Result of the step |
|---|---|---|
| Plan | GitHub Issues | A small piece of work |
| Code | Git + GitHub | A reviewed merge |
| Build | Docker | One artifact |
| Test | pytest, Jest, JUnit | Red or green |
| Release | A registry (GHCR, ECR) | A version in storage |
| Deploy | GitHub Actions, Argo CD | That version is live |
| Operate | Kubernetes or a cloud, Terraform | It scales, is patched and backed up |
| Monitor | Prometheus + Grafana | Facts for the next plan |

## DORA metrics

| Metric | Group | Better is |
|---|---|---|
| Change lead time (commit → production) | Throughput | Shorter |
| Deployment frequency | Throughput | More often |
| Failed deployment recovery time | Throughput | Shorter |
| Change fail rate | Instability | Lower |
| Deployment rework rate | Instability | Lower |

Older texts list four (without rework rate) and call recovery time **MTTR**.

## Which is which?

| Pair | Difference |
|---|---|
| Continuous **delivery** / **deployment** | Ready to go live, a person decides / goes live by itself |
| **SLI** / **SLO** / **SLA** | The measured number / our goal / the contract with a penalty |
| **DevOps** / **SRE** | A way of working / one concrete way to do it, with error budgets |
| **DevOps engineer** / **platform engineer** | Helps a product team / builds a product for many teams |
| **Push** deploy / **GitOps** | CI changes production / an agent pulls from Git and repairs drift |
| **CALMS** | Culture, Automation, Lean, Measurement, Sharing |

## Error budget in numbers (30 days)

| SLO | Allowed downtime |
|---|---|
| 99 % | 7.2 hours |
| 99.9 % | 43.2 minutes |
| 99.99 % | 4.3 minutes |

## The plan in one table

| Week | Stage | Short check |
|---|---|---|
| 1 | Python | A 40-line script with options and exit codes |
| 2 | OS, networking | Explain URL → page, with a tool per step |
| 2–3 | Linux | Set up an empty server by script |
| 4 | Git (+ first CI) | Conflict, revert, a red then green check |
| 5–7 | AWS | Draw a VPC, build it, delete it |
| 8–9 | Docker | App + database in Compose; image tagged with the commit |
| 10–12 | Kubernetes | Update, roll back, find three common errors |
| 13 | IaC, CI/CD, monitoring | One commit travels to a dashboard |

## Traps to remember

- DevOps is not a tool and not a separate team that deploys for everybody.
- Speed **or** stability is a false choice: small changes improve both.
- Build once, deploy the **same** artifact everywhere.
- Never use `latest` as a version. You can't roll back to it.
- A metric that becomes a target stops being a good metric.
- 100 % availability is the wrong goal.
- AI output goes through the same pull request, plan and tests as any change.

### One line to remember

**Make changes small, automate their way to production, watch what happens, and learn without blame.**

## Practice questions

**1. Explain DevOps to a manager in three sentences.**

<details><summary>Answer</summary>

The people who write the software and the people who run it work as one team with one goal. Every change is small and goes through an automatic path of tests and deployment. So features arrive sooner, failures are smaller, and they are repaired faster.

</details>

**2. Why do rare, big releases fail more than small ones?**

<details><summary>Answer</summary>

They contain many changes, so there is more that can break, it is harder to find which change did it, and a rollback also removes the good changes. Teams also have less practice, because they do it rarely.

</details>

**3. What is the difference between continuous delivery and continuous deployment?**

<details><summary>Answer</summary>

In both, every change is built and tested automatically. With delivery, each good build *can* go live and a person decides when. With deployment, it goes live automatically when the checks pass.

</details>

**4. A team deploys 40 times a week and 30 % of deployments need a hotfix. Is that good?**

<details><summary>Answer</summary>

Throughput is high, but stability is poor. Look at the metrics together: with a 30 % change fail rate, invest in tests, smaller changes, canary releases and fast rollback before increasing the frequency.

</details>

**5. The SLO is 99.9 % and 40 of the 43 minutes are used up on day 12. What do you do?**

<details><summary>Answer</summary>

The error budget is nearly gone. Slow down or stop risky releases, and put the effort into the causes of the downtime. Security fixes still go out. If this happens every month, the design or the SLO is wrong.

</details>

**6. What does GitOps give you that a pipeline with `kubectl apply` does not?**

<details><summary>Answer</summary>

The cluster credentials stay in the cluster, manual changes are detected and can be repaired, and Git always shows what should be running. Rollback is a `git revert`.

</details>

**7. When is a platform team worth it?**

<details><summary>Answer</summary>

When several teams solve the same problems again and again. For one or two teams, a shared pipeline template and good docs are enough. A platform is a product, so it also needs maintenance and users who like it.

</details>
