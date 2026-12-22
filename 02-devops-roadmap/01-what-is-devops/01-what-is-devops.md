# What is DevOps?

> Part of **What is DevOps** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## In one sentence

**DevOps** is a way of working where the people who **build** software and the people who **run** it share one goal, one process and one set of tools, so that small changes reach users quickly **and** safely.

It is not a tool, and not only a job title. Installing Jenkins does not "do DevOps".

## The problem it solves

In the older model there are two teams with opposite goals:

| | Development | Operations |
|---|---|---|
| Paid to | Ship new features | Keep the system stable |
| So a change is | Good news | A risk |
| Sees production | Rarely | Every day |
| When it breaks | "Works on my machine" | "Your code is bad" |

The code goes "over the wall" once every few months. What follows is predictable:

1. Releases are **big**, because they are rare.
2. Big releases break more, and it is hard to see which of 400 changes did it.
3. So the company adds approvals and makes releases **rarer**. Go back to step 1.

DevOps turns the circle around: release **small** changes **often**, automate every step, and let the team that writes the service also feel how it runs.

## The two halves: culture and automation

A well-known way to remember the parts is **CALMS**:

| Letter | Means | In daily work |
|---|---|---|
| **C**ulture | Shared responsibility, no blame | Developers join on-call; incident reviews ask "what allowed this?", not "who did this?" |
| **A**utomation | Machines do the repeated steps | Tests, builds, deployments, server set-up |
| **L**ean | Small batches, less waiting | Short branches, small pull requests, few hand-overs |
| **M**easurement | Decide with numbers | Delivery metrics, error rates, alerts |
| **S**haring | Knowledge is not in one head | Runbooks, docs in the repo, shared dashboards |

Automation without culture gives you a fast way to throw code over the same wall. Culture without automation gives you friendly people who still deploy by hand at midnight.

### Blameless does not mean careless

After an incident, a **postmortem** (incident review) writes down the timeline, the causes and the actions. "Asha ran the wrong command" is not a cause you can fix. "The production and test terminals look the same and nothing asks for confirmation" is.

## The main practices

| Practice | Idea | Notes |
|---|---|---|
| **Version control for everything** | Code, config, pipelines and infrastructure are in Git | [Git](../../01-git/README.md) |
| **Continuous integration (CI)** | Everyone merges small changes often; each one is built and tested | [CI/CD](../07-ci-cd/README.md) |
| **Continuous delivery** | Every good build **could** go live at any time; a person presses the button | [CI/CD](../07-ci-cd/README.md) |
| **Continuous deployment** | Every good build **does** go live, no button | [CI/CD](../07-ci-cd/README.md) |
| **Infrastructure as code (IaC)** | Servers and networks are described in files | [IaC](../06-infrastructure-as-code/README.md) |
| **Containers** | Same package on the laptop and in production | [Docker](../../03-docker/README.md) |
| **Monitoring and observability** | You learn about problems before the users tell you | [Monitoring](../08-monitoring/README.md) |
| **Security from the start (DevSecOps)** | Scans and secret checks are in the pipeline, not a last-week audit | [CI/CD](../07-ci-cd/README.md) |

## Measuring it: the DORA metrics

**DORA** (DevOps Research and Assessment, now part of Google Cloud) has studied software teams for more than ten years. Older texts, and many interviewers, speak of **four** key metrics. DORA's current guide lists **five**, in two groups:

| Group | Metric | Question it answers |
|---|---|---|
| **Throughput** | Change lead time | How long from commit to running in production? |
| | Deployment frequency | How often do we deploy? |
| | Failed deployment recovery time | When a deployment breaks something, how fast is it fixed? (older name: MTTR, time to restore) |
| **Instability** | Change fail rate | What share of deployments needs an immediate fix or rollback? |
| | Deployment rework rate | What share of deployments was unplanned, caused by a production problem? |

The most important result of this research: **speed and stability are not opposites.** Good teams are usually good at both, because small changes help both.

### Calculate them yourself

No product is needed. A list of deployments is enough.

```bash
cat > deploys.csv <<'EOF'
id,committed,deployed,failed,recovered,planned
1,2026-03-02T09:00,2026-03-02T15:00,no,,yes
2,2026-03-03T10:00,2026-03-04T10:00,no,,yes
3,2026-03-05T11:00,2026-03-05T16:00,yes,2026-03-05T16:40,yes
4,2026-03-05T16:20,2026-03-05T16:40,no,,no
5,2026-03-09T09:30,2026-03-09T13:30,no,,yes
6,2026-03-10T08:00,2026-03-10T10:00,no,,yes
7,2026-03-11T14:00,2026-03-12T09:00,yes,2026-03-12T10:20,yes
8,2026-03-12T10:00,2026-03-12T10:20,no,,no
9,2026-03-13T09:00,2026-03-13T12:00,no,,yes
10,2026-03-13T13:00,2026-03-13T15:00,no,,yes
EOF
```

```python
# file: dora.py
import csv
from datetime import datetime
from statistics import median

DAYS = 14          # length of the period in the file
time = datetime.fromisoformat

with open("deploys.csv", newline="") as f:
    rows = list(csv.DictReader(f))

lead = [time(r["deployed"]) - time(r["committed"]) for r in rows]
failed = [r for r in rows if r["failed"] == "yes"]
repair = [time(r["recovered"]) - time(r["deployed"]) for r in failed]
unplanned = [r for r in rows if r["planned"] == "no"]

print("change lead time (median)  ", median(lead))
print("deployment frequency       ", f"{len(rows) / DAYS * 7:.1f} per week")
print("recovery time (median)     ", median(repair))
print("change fail rate           ", f"{len(failed) / len(rows):.0%}")
print("deployment rework rate     ", f"{len(unplanned) / len(rows):.0%}")
```

```bash
python3 dora.py
```

```text
change lead time (median)   3:30:00
deployment frequency        5.0 per week
recovery time (median)      1:00:00
change fail rate            20%
deployment rework rate      20%
```

The **median** is better than the average here: one change that waited three weeks would spoil the average.

### How to use them well

- Compare a team with **itself last quarter**, not with another team.
- Look at all of them together. "Deploy more" alone is easy to fake with empty deployments.
- Don't make them a target for bonuses. When a number becomes the goal, people improve the number and not the work.

## Common mistakes

- **Creating a separate "DevOps team" that does all deployments.** Now there are three walls instead of two. A team that builds shared tools for others is fine; see [platform engineering](05-where-the-field-is-going.md).
- **Starting with the tools.** Start with the slowest or most painful step, then choose a tool for it.
- **Copying Netflix.** A team of five needs one pipeline and good backups, not twenty microservices.
- **Mixing up delivery and deployment.** Delivery: ready to go live. Deployment: goes live by itself.

---

[Section overview](README.md) · [Quick view](notes.md) | [The DevOps lifecycle](02-devops-lifecycle.md) →
