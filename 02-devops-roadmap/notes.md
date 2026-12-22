# DevOps roadmap — quick review

The whole roadmap on one page. Each part links to its full notes. New here? Start from the [index](README.md).

## The big idea

The people who **build** software and the people who **run** it share one goal: small changes, delivered often, that don't break things.

```
plan → code → build → test → release → deploy → operate → monitor ─┐
  ▲                                                                │
  └──────────────────────── learn and repeat ──────────────────────┘
```

| Step | Common tool |
|---|---|
| Code | Git, GitHub |
| Build and test | GitHub Actions, Jenkins |
| Package | Docker |
| Create servers / configure them | Terraform / Ansible |
| Run | Linux, ECS, Kubernetes |
| Watch | Prometheus, Grafana, CloudWatch |

**DevOps** is the way of working, **SRE** looks after reliability with numbers, **platform engineering** builds self-service tools for other teams.

Full notes: [what is DevOps](01-what-is-devops/README.md)

## Programming

- **Python** for scripts: `pathlib`, `subprocess.run([...], check=True)`, `argparse`, `json`. One `.venv` per project.
- **Go** for tools: one binary to copy, errors are return values, goroutines for parallel work.
- A good script has **options, a timeout, clear errors and an exit code** (0 = fine).

Full notes: [programming](02-programming/README.md)

## A server, from the inside

| Sign | Meaning | Look with |
|---|---|---|
| Load above the number of CPUs | Work is waiting, for the CPU **or** the disk | `uptime`, `top` |
| Little `available` memory | Real shortage (`free` alone says little) | `free -h` |
| Exit code 137 | Killed; often out of memory | `dmesg`, `docker inspect` |
| "No space left" but space is free | No inodes left | `df -h`, then `df -i` |
| Disk full after deleting a log | A program still has the file open | `lsof +L1` |

- Stop a process with **SIGTERM** first, and **SIGKILL** only if it doesn't react.
- **VM** = its own kernel. **Container** = an isolated process on the host's kernel.

Full notes: [operating systems](03-operating-systems/README.md)

## Networking

Follow a request: **DNS → TCP → TLS → HTTP → proxy → app → database**.

| Sign | Meaning |
|---|---|
| Connection refused | The machine answers, but nothing listens on that port |
| Connection timeout | Firewall, wrong address or no route |
| 4xx / 5xx | The client's mistake / the server's mistake |
| 502 / 503 / 504 | App down / no healthy target / app too slow |

- **Ports:** 22 SSH, 53 DNS, 80 HTTP, 443 HTTPS, 5432 PostgreSQL, 3306 MySQL, 6379 Redis.
- **/24** = 256 addresses. Each step down in the number doubles it: /23 = 512.
- **Mail:** SPF = who may send, DKIM = signature, DMARC = what to do with fakes.
- **Tunnel:** `ssh -L 5433:db:5432 server` brings a private database to your computer.

Full notes: [networking](04-networking/README.md)

## Linux

```bash
# no-run
ss -tlnp                                  # what listens here?
journalctl -u myapp --since "10 min ago"  # why did it stop?
systemctl enable --now myapp              # start now and after a reboot
du -xh / | sort -h | tail                 # what fills the disk?
curl -sv https://example.com -o /dev/null # DNS, TLS and HTTP in one test
```

- **Permissions:** r=4, w=2, x=1. `640` for config, `600` for keys, never `777`.
- **Bash scripts** start with `set -euo pipefail`, and variables go in quotes.
- **Safe server:** SSH keys only, firewall on, automatic security updates, few open ports.

Full notes: [Linux](05-linux/README.md)

## Infrastructure as code

- Describe the **wanted state** in Git. The tool finds the difference and fixes it.
- **Idempotent** = running it twice changes nothing the second time. **Drift** = someone changed it by hand.
- **Terraform creates, Ansible configures, Docker packages.**
- Terraform: `init` → `plan` (read it!) → `apply`. Keep the state in S3 with locking, never in Git, because it can contain secrets.

Full notes: [infrastructure as code](06-infrastructure-as-code/README.md)

## CI/CD

| | Meaning |
|---|---|
| Continuous **integration** | Every change is merged often and tested automatically |
| Continuous **delivery** | Every good version **could** go live; a person decides |
| Continuous **deployment** | Every good version goes live by itself |

**Build once**, then move the same image from staging to production.

| Strategy | How | Way back |
|---|---|---|
| Rolling | Replace a few at a time | Roll out the old version |
| Blue/green | Two full copies, switch the traffic | Switch back, fast |
| Canary | A small part of the users first | Send them back |

**Pipeline security:** pin actions to a full commit SHA (attackers moved the tags of a popular scanner in March 2026), give small permissions, and use **OIDC** instead of stored cloud keys.

Full notes: [CI/CD](07-ci-cd/README.md)

## Monitoring

- **Metrics** say *that* something is wrong, **traces** say *where*, **logs** say *why*.
- **Four golden signals:** latency, traffic, errors, saturation.
- **SLI** = what you measure. **SLO** = your target. **SLA** = the promise in a contract. **Error budget** = how much failure the SLO allows: 99.9 % is about 43 minutes in 30 days.
- **Prometheus** fetches `/metrics`, **Alertmanager** delivers the alerts, **Grafana** draws.
- Alert on what **users feel**, and only if someone must act.

Full notes: [monitoring](08-monitoring/README.md)

## Something is broken: the order

1. **What do users see**, and since when?
2. **What changed?** Deploy, config, certificate, traffic.
3. **Roll back first** if a change caused it. Look for the reason after.
4. Follow the request, one step at a time.
5. Write down what happened, without blame, and fix the cause.

## Ten lines to remember

1. Small changes are safer than big ones.
2. If you do it twice, script it.
3. If it isn't in Git, it doesn't exist.
4. Build once, deploy the same thing everywhere.
5. Every deploy needs a tested way back.
6. No secrets in code, images or logs.
7. Give the smallest permission that works.
8. Read the error message and the log before you change anything.
9. A backup counts only after a test restore.
10. Learn one tool per job well; the ideas carry over to the others.

## Test yourself

[40 interview questions](09-practice/06-interview-questions.md) with answers, a [glossary](09-practice/07-glossary.md), and [five projects](09-practice/README.md) for your portfolio.
