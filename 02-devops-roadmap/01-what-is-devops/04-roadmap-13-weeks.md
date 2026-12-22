# The 13-week roadmap

> Part of **What is DevOps** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## How realistic is 13 weeks?

13 weeks is a good plan for a **first complete round**: you see every part once and build something with it. It is not enough to become an expert in Kubernetes, and nobody expects that.

| Your time per week | What to expect |
|---|---|
| 5 hours | Take about 26 weeks: two weeks for each week below |
| 10–12 hours | The plan fits, if you already program |
| Full time | The plan fits, with time for deeper projects |

Three rules make it work:

1. **Half reading, half doing.** Notes that you did not type into a terminal are gone in a week.
2. **One project grows through all weeks.** Take one small web app and give it tests, a container, a pipeline, a cloud home and a dashboard. The projects are in [Practice](../09-practice/README.md).
3. **Move on at "done when", not at "perfect".** You come back to everything later.

## The plan at a glance

| Week | Stage | Notes |
|---|---|---|
| 1 | Programming: Python (and a look at Go) | [Programming](../02-programming/README.md) |
| 2 | Operating systems and networking | [Operating systems](../03-operating-systems/README.md), [Networking](../04-networking/README.md) |
| 2–3 | Linux and shell scripting | [Linux](../05-linux/README.md) |
| 4 | Git and GitHub | [Git](../../01-git/README.md) |
| 5–7 | One cloud | [AWS](../../05-aws/README.md) |
| 8–9 | Docker | [Docker](../../03-docker/README.md) |
| 10–12 | Kubernetes | [Kubernetes](../../04-kubernetes/README.md) |
| 13 | IaC, CI/CD, monitoring | [IaC](../06-infrastructure-as-code/README.md), [CI/CD](../07-ci-cd/README.md), [Monitoring](../08-monitoring/README.md) |

### What I would change

The order comes from the GfG roadmap. Two honest remarks:

- **Week 13 is too full.** CI/CD, Terraform and monitoring are daily work in most DevOps jobs, more than advanced Kubernetes. Start a small CI pipeline already in **week 4**, together with Git, and write Terraform in **week 7**. Then week 13 is for monitoring and for joining the parts.
- **Docker before the cloud** also works well, and it costs nothing. If you wait for a cloud account, swap weeks 5–7 and 8–9.

## Stage by stage, with a check

Every check starts with "**done when you can…**". Do it without looking at the notes.

### Week 1 — Programming

- Day 1–3: Python basics, collections, functions. You know JavaScript or Java, so read the differences.
- Day 4–5: files, JSON, `subprocess`, `argparse`.
- Day 6–7: write the log analyser yourself. Go can wait; read its first file only.

**Done when you can** write a 40-line script that reads a file, takes an option from the command line, prints a table, and returns exit code 1 on a problem.

### Week 2 — Operating systems and networking

- Processes, threads, memory, file systems, virtual machines against containers.
- TCP/IP, ports, DNS, HTTP, TLS.

**Done when you can** explain aloud everything that happens between typing a URL and seeing the page, and say which tool checks each step (`dig`, `nc`, `curl -v`, `openssl`).

### Weeks 2–3 — Linux

- Files, permissions, users, packages, processes, services, logs, SSH, Bash.

**Done when you can** take an empty Ubuntu server and, by script only, create a user, allow key-only SSH, install nginx, open the firewall, and find out why nginx does not start after you break its config.

### Week 4 — Git

- Commits, branches, merge and rebase, conflicts, pull requests.
- Add a first CI workflow: run the tests on every push.

**Done when you can** solve a merge conflict calmly, undo a pushed commit without destroying history, and show a pull request with a red and then a green check.

### Weeks 5–7 — One cloud (AWS)

- Week 5: IAM, EC2, S3. Set a **budget alert** on day one.
- Week 6: VPC, load balancer, auto scaling, RDS.
- Week 7: ECS or Lambda, CloudWatch; write one small part again in Terraform.

Learn **one** cloud well. Azure and Google Cloud have the same ideas under other names, and the notes for them come later ([Azure](../../06-azure/README.md), [Google Cloud](../../07-google-cloud/README.md)).

**Done when you can** draw a VPC with public and private subnets, a load balancer, two app servers and a database, explain who may talk to whom, and **delete everything** afterwards.

### Weeks 8–9 — Docker

- Week 8: images, containers, Dockerfile, volumes, networks.
- Week 9: Compose, registries, small and safe images.

**Done when you can** put your own app and its database in Compose, push an image tagged with the commit id, and explain why the final image does not run as root.

### Weeks 10–12 — Kubernetes

- Week 10: Pods, Deployments, Services, on a local cluster (kind or minikube).
- Week 11: ConfigMaps, Secrets, probes, resources, storage, routing traffic from outside.
- Week 12: Helm, RBAC, troubleshooting, one full project.

**Done when you can** deploy your app with probes and limits, update it without downtime, roll it back, and find the cause of `ImagePullBackOff`, `CrashLoopBackOff` and `Pending` in a few minutes each.

### Week 13 — Join it all

- Terraform for the infrastructure, a full pipeline, Prometheus and Grafana.
- GfG also lists Chef and Puppet. Know what they are; for new projects, Terraform with Ansible (or no server configuration at all, with containers) is the more common start.

**Done when you can** push one commit and watch it get tested, built, deployed and visible on a dashboard, with an alert when you break it on purpose.

## A weekly rhythm that works

| Day | Do |
|---|---|
| 1–3 | Read one topic, type every example, change one thing and guess the result first |
| 4–5 | Add it to your project, commit |
| 6 | Break it on purpose and repair it |
| 7 | Quick view page + practice questions, then rest |

Day 6 is the most valuable one. Interviews and real jobs are both about broken things.

## Common mistakes

- **Tutorial after tutorial.** If a week ends without a commit, it was only watching.
- **Three clouds at once.** You learn three sets of names and no depth.
- **Kubernetes first.** Without Linux, networking and containers, every error looks like magic.
- **Leaving cloud resources on.** Destroy them the same evening.
- **Hiding the learning.** A public repo with a clear README is your best proof.

---

← [Roles and responsibilities](03-roles-and-responsibilities.md) | [Section overview](README.md) · [Quick view](notes.md) | [Where the field is going](05-where-the-field-is-going.md) →
