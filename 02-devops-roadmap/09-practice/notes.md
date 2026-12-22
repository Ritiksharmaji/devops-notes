# Practice — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Server check](01-project-server-check.md) | Bash + cron: limits, exit codes, a test for the bad case |
| 2 | [Image by CI](02-project-container-ci.md) | Test, build, smoke test, push with the commit id |
| 3 | [Server from code](03-project-infrastructure.md) | Terraform creates, Ansible configures, destroy cleans up |
| 4 | [Kubernetes + GitOps](04-project-kubernetes-gitops.md) | A change in Git is the release; `git revert` is the rollback |
| 5 | [Complete platform](05-project-complete-platform.md) | OIDC, ECS, RDS, alarms, runbook, game day |
| 6 | [Interview questions](06-interview-questions.md) | 40 questions with answers |
| 7 | [Glossary](07-glossary.md) | The words of the trade, one line each |

## What each project proves

| Project | Time | Cost | The proof to show |
|---|---|---|---|
| 1 | Weekend | – | Test output with a forced failure |
| 2 | 1 week | – | A red pull request, then a green one |
| 3 | 1 week | Small | Second Ansible run: `changed=0` |
| 4 | 2 weeks | – | Self-heal and rollback, dashboard |
| 5 | 3–4 weeks | Real, destroy daily | Time to rebuild all from zero |

## Checklist for every project

| Check | Question |
|---|---|
| README | Picture, reason, numbers, how to run, how to destroy? |
| Secrets | None in the code, the image, the state or the Git history? |
| Version | Can I tell which commit is running? |
| Failure | What did I break on purpose, and what happened? |
| Rollback | How, and how long? |
| Cost | What stays on tonight? |

## Debugging order

```text
What changed? --> Who is affected? --> Stop the damage (roll back)
   --> outside to inside:  DNS > network > load balancer > app > database
   --> metrics (when?) > traces (where?) > logs (why?)
   --> repair, then postmortem
```

## Symptom → first idea

| Symptom | Look at |
|---|---|
| Connection refused | Is the service running, and on which address does it listen? |
| Connection timed out | Firewall, security group, route |
| 502 / 503 / 504 | App crashed / no healthy target / app too slow |
| Disk full, `du` finds nothing | Deleted but open file: `lsof +L1`; inodes: `df -i` |
| CrashLoopBackOff | `kubectl logs --previous`, exit code |
| Works in CI, not in production | Configuration, permissions, a different artifact |
| Plan wants to replace a resource | Which attribute "forces replacement"? |

## Traps to remember

- Ten half projects say less than three finished ones.
- Test the failure, not only the success.
- An OIDC role without a `sub` condition is open to other repos.
- Rollback made the service healthy, but the pipeline must still be red.
- A backup that was never restored is only a hope.
- Destroy cloud resources the same evening, then check what stayed.

### One line to remember

**Build it, break it, repair it, write it down: that is both the portfolio and the job.**

## Practice questions

**1. "Tell me about a project." How do you build the answer?**

<details><summary>Answer</summary>

The problem in one sentence, the architecture in two, one decision with its trade-off, one thing that broke and how you found it, one measured result. About two minutes, then let them ask.

</details>

**2. Why use the commit id as image tag, and not `latest`?**

<details><summary>Answer</summary>

It says exactly which code runs, it never changes its meaning, and going back means choosing the older tag. `latest` can be a different image tomorrow.

</details>

**3. Why does the shop app count unknown paths as `other` in its metrics?**

<details><summary>Answer</summary>

Each label value creates a new time series. Robots ask for thousands of random paths, and Prometheus would store a series for each one. This is the cardinality problem.

</details>

**4. In project 4 a wrong image tag is pushed. Why do users notice nothing?**

<details><summary>Answer</summary>

With `maxUnavailable: 0`, an old Pod is removed only when a new one is ready. The new Pod can't pull its image, so it never becomes ready and the old Pods keep serving.

</details>

**5. Why does the pipeline use OIDC and not an access key in GitHub secrets?**

<details><summary>Answer</summary>

A stored key is valid until somebody changes it, and works from anywhere if it leaks. With OIDC, each run gets credentials for a short time, and only for the repo and environment named in the trust policy.

</details>

**6. You have one free weekend and no project yet. What do you do?**

<details><summary>Answer</summary>

Project 1, completely: script, forced failure, test, README, CI check. A finished small thing gives you a real story, and project 2 can start from the same repo.

</details>
