# Roles and responsibilities

> Part of **What is DevOps** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Three titles that overlap

DevOps is a way of working, but companies still hire for roles. Three names appear most:

| | DevOps engineer | Site reliability engineer (SRE) | Platform engineer |
|---|---|---|---|
| Main question | How do changes reach production quickly and safely? | Is the service reliable enough for its users? | How can 30 teams do this by themselves? |
| Customer | A product team | The users of the service | The company's own developers |
| Typical work | Pipelines, IaC, containers, cloud set-up | SLOs, on-call, incident response, capacity, removing manual work | Internal platform: templates, portals, shared clusters |
| Success looks like | Small, frequent, boring releases | Error budget is respected; few repeated incidents | Teams use the platform because it is easier |
| Origin | A movement from about 2009 | Google, early 2000s | Grew out of DevOps in bigger companies |

The borders are not strict. In a company of 20 people, one person is all three. **Read the job description, not the title.** "DevOps engineer" may mean cloud administrator in one place and pipeline developer in another.

A common short version: **SRE is one concrete way to do DevOps**, with rules and numbers.

## Three SRE ideas everybody should know

### SLI, SLO, SLA

| Term | Meaning | Example |
|---|---|---|
| **SLI** (indicator) | What you measure | Share of requests answered without a server error |
| **SLO** (objective) | Your internal goal for it | 99.9 % over 30 days |
| **SLA** (agreement) | A contract with the customer, with a penalty | 99.5 %, or the customer gets money back |

Keep the SLO stricter than the SLA, so you notice a problem before it costs money.

### Error budget

If the goal is 99.9 %, then 0.1 % may fail. That is your **error budget**, and you may spend it on releases and experiments.

```bash
for slo in 99 99.9 99.95 99.99; do
  awk -v s="$slo" 'BEGIN { m = (100 - s) / 100 * 30 * 24 * 60; printf "SLO %-6s allows %6.1f minutes down in 30 days\n", s "%", m }'
done
```

```text
SLO 99%    allows  432.0 minutes down in 30 days
SLO 99.9%  allows   43.2 minutes down in 30 days
SLO 99.95% allows   21.6 minutes down in 30 days
SLO 99.99% allows    4.3 minutes down in 30 days
```

Budget left? Ship. Budget gone? Stop new features for a while and work on reliability. This ends the old fight between "faster" and "safer" with a number that both sides agreed on.

Note how each extra nine costs ten times more care. **100 % is the wrong goal** for almost every service: users can't see the difference, because their own network fails more often.

### Toil

**Toil** is work that is manual, repeated, could be automated, and leaves nothing better behind: restarting the same service every Monday, creating accounts by hand. Google's SRE book sets a limit: at most **half** of an SRE's time. The other half goes to engineering that removes toil.

## What a DevOps engineer does

| Responsibility | What it looks like in a normal week |
|---|---|
| Build and maintain CI/CD | A build takes 18 minutes; add caching and split the tests; now 6 |
| Automate infrastructure | A new environment comes from a Terraform pull request, not from clicks |
| Work with developers and operations | Review a Dockerfile; help a team add a health endpoint |
| Availability and performance | Tune autoscaling; test that a backup can really be restored |
| Troubleshoot | "The site is slow": check dashboards, logs, last deployment |
| Security | Rotate keys, reduce permissions, patch base images |
| Cost | Find the forgotten test database that runs all night |
| Documentation | Write the runbook for the next person on call |

Much of the week is **reading and explaining**: logs, other people's config, reasons for a decision. Clear writing is a real skill here.

## Skills, in order of use

1. **Linux and networking**: most incidents end here. [Linux](../05-linux/README.md), [Networking](../04-networking/README.md)
2. **Git and scripting**: Bash and Python. [Programming](../02-programming/README.md)
3. **CI/CD and containers.** [CI/CD](../07-ci-cd/README.md), [Docker](../../03-docker/README.md)
4. **One cloud and IaC.** [AWS](../../05-aws/README.md), [IaC](../06-infrastructure-as-code/README.md)
5. **Kubernetes and monitoring.** [Kubernetes](../../04-kubernetes/README.md), [Monitoring](../08-monitoring/README.md)

## Coming from web development

You already have half of it: you read code, use Git, know HTTP, and understand why a build fails. Say this in interviews.

| You know | It becomes |
|---|---|
| `package.json`, Maven | Build stages, caching, artifact versions |
| Express / Spring apps | Health checks, graceful shutdown, config by environment |
| Debugging with logs | Troubleshooting production |
| REST APIs | Automating clouds and tools: they are all APIs |

What is usually new: Linux in depth, networking, permissions, and thinking about **failure** first ("what happens when this disk is full?").

## Common mistakes

- **Learning tool names instead of problems.** Tools change; "how do I deploy without downtime?" stays.
- **Becoming the person who deploys for everybody.** Build the path, so that others can walk it alone.
- **Hero work.** If only you can fix it, it is a risk and not a strength. Write it down.

---

← [The DevOps lifecycle](02-devops-lifecycle.md) | [Section overview](README.md) · [Quick view](notes.md) | [The 13-week roadmap](04-roadmap-13-weeks.md) →
