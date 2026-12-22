# 40 DevOps interview questions

> Part of **Practice** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

Say your answer aloud first, then open it. A strong answer has three parts: **what it is, why it matters, and one example from your own project.** For more depth on single tools, see the question lists in the [Docker](../../03-docker/README.md), [Kubernetes](../../04-kubernetes/README.md) and [AWS](../../05-aws/README.md) notes.

## DevOps ideas

<details><summary>1. What is DevOps?</summary>

A way of working where development and operations share responsibility for a service, from the idea until it runs. Small changes go through an automated path, and feedback from production goes back into the plan. It is culture plus automation, not a tool.
</details>

<details><summary>2. Name the DORA metrics.</summary>

Throughput: change lead time, deployment frequency, failed deployment recovery time. Instability: change fail rate, deployment rework rate. Many texts still list only four and say MTTR. I would add that they are for a team to compare with itself, not a ranking.
</details>

<details><summary>3. Continuous integration, delivery, deployment: the difference?</summary>

Integration: everybody merges small changes often, and each is built and tested. Delivery: every good build is ready to go live, and a person decides. Deployment: every good build goes live without a person.
</details>

<details><summary>4. What are SLI, SLO, SLA and an error budget?</summary>

The SLI is what we measure (share of successful requests), the SLO our goal (99.9 % in 30 days), the SLA the contract with a penalty. The error budget is what may fail: 0.1 %, about 43 minutes. If it is used up, reliability work goes before features.
</details>

<details><summary>5. The team does everything by hand. Where do you start?</summary>

I watch one real release and write down each step with its time and its errors. Then I automate the most painful one, usually build and test on every push. After that a repeatable deployment with rollback, then infrastructure as code. One step at a time, with the team, and measured.
</details>

## Programming and scripting

<details><summary>6. Bash or Python?</summary>

Bash for a few commands in a row. Python when there is JSON, an API, real error handling, tests, or more than about 50 lines.
</details>

<details><summary>7. What makes a script safe for a pipeline?</summary>

Correct exit codes, errors on standard error, timeouts, no questions to a person, no secrets in arguments or output, and it can run twice without damage (idempotent). In Bash: `set -euo pipefail` and quotes around variables. In Python: `check=True` for subprocesses.
</details>

<details><summary>8. An API sometimes answers 503. How do you call it from a script?</summary>

With a timeout, a limited number of retries, exponential backoff and some random jitter. Only for calls that are safe to repeat; for others I need an idempotency key. In the end it must fail loudly.
</details>

<details><summary>9. Why are so many DevOps tools written in Go?</summary>

It compiles to one binary without a runtime, for every system, starts fast, and has goroutines for many parallel connections.
</details>

## Operating systems

<details><summary>10. Process or thread?</summary>

A process has its own memory; threads of one process share it. Threads are cheaper, but one can damage the data of another, and a crash ends all of them. A container is one or more processes with their own namespaces and limits.
</details>

<details><summary>11. Virtual machine or container?</summary>

A VM has its own kernel on virtual hardware: strong isolation, starts slower, needs more memory. A container shares the kernel of the host: starts in moments, small, weaker isolation. In the cloud we usually run containers inside VMs.
</details>

<details><summary>12. `free` shows almost no free memory. Is that a problem?</summary>

Usually not. Linux uses free memory as file cache and gives it back when needed. I look at the "available" column, at swap activity, and in the kernel log for the OOM killer.
</details>

<details><summary>13. What is load average?</summary>

The average number of processes that run, wait for a CPU, or (on Linux) wait in uninterruptible sleep, mostly for disk, over 1, 5 and 15 minutes. Compare it with the number of CPUs. High load with idle CPUs points to slow disks or network storage.
</details>

## Networking

<details><summary>14. What happens when you open https://example.com?</summary>

DNS turns the name into an address. The browser opens a TCP connection to port 443 (or QUIC over UDP for HTTP/3), then TLS checks the certificate and agrees on keys. It sends the HTTP request, which usually meets a CDN or load balancer first, then the app and perhaps a database. The answer comes back with a status, headers and body.
</details>

<details><summary>15. "Connection refused" or "connection timed out"?</summary>

Refused: the machine was reached, but nothing listens on that port (or a firewall actively rejects). So I check the service and its listen address. Timed out: no answer at all, so I check the firewall, security group, routing, or whether the host is up.
</details>

<details><summary>16. TCP or UDP?</summary>

TCP makes a connection, delivers everything in order and repeats lost packets: HTTP/1.1 and 2, SSH, databases. UDP just sends: DNS queries, video, games. QUIC builds its own reliability on UDP.
</details>

<details><summary>17. Which load balancer: layer 4 or layer 7?</summary>

Layer 4 forwards connections by address and port: fast, any protocol. Layer 7 understands HTTP: it can route by path or host, end TLS, and check `/health`. On AWS: NLB and ALB.
</details>

<details><summary>18. 502, 503, 504?</summary>

502: the proxy got a bad answer or no connection from the app (crashed, wrong port). 503: no healthy target, or overloaded. 504: the app did not answer in time. All three tell me the proxy itself works, so I look behind it.
</details>

## Linux

<details><summary>19. A server is slow. What do you do in the first five minutes?</summary>

`uptime` for the load, `top` for CPU and memory, `free -h`, `df -h` and `df -i` for the disk, `iostat` or `vmstat 1` for disk waiting, `ss -s` for connections, then `journalctl -p err --since "1 hour ago"`. And I ask: what changed? Last deployment, traffic, a cron job.
</details>

<details><summary>20. The disk is full, but `du` does not find the big file.</summary>

Probably a deleted file that a process still has open. `sudo lsof +L1` shows it; restarting or reloading that process frees the space. Other causes: files hidden under a mount point, or no free inodes (`df -i`).
</details>

<details><summary>21. What does `chmod 640 file` mean?</summary>

Owner: read and write (4+2). Group: read (4). Others: nothing. Good for a config file with a secret that a service group must read.
</details>

<details><summary>22. A service does not start after a reboot.</summary>

`systemctl status name` and `journalctl -u name -b` for the reason. Then `systemctl is-enabled name`: started by hand is not the same as enabled. Also check its order: it may need the network or a disk that is mounted later.
</details>

<details><summary>23. SIGTERM or SIGKILL?</summary>

SIGTERM asks a program to stop; it can finish requests and close files. SIGKILL (`kill -9`) can't be caught: the kernel removes the process at once. Docker and Kubernetes send TERM first and KILL after a waiting time, so an app should handle TERM.
</details>

## Git

<details><summary>24. Merge or rebase?</summary>

Merge joins two histories and keeps them as they were. Rebase writes my commits again on top of the other branch: a straight line, but new commit ids. I rebase my own unpushed work, and never a branch others use.
</details>

<details><summary>25. A bad commit is on main and already pushed. What now?</summary>

`git revert <commit>`: a new commit that undoes it, without changing history. Not `reset` with a force push. If the commit had a secret, I change the secret first, because it is already public.
</details>

## Containers and cloud

<details><summary>26. How do you make a Docker image smaller and safer?</summary>

A small base image, multi-stage build, only the needed files with `.dockerignore`, dependencies in an own layer for the cache, a normal user, fixed versions, a scan in the pipeline, and no secrets in any layer.
</details>

<details><summary>27. A Pod is in CrashLoopBackOff. How do you find the cause?</summary>

The container starts and ends again and again. `kubectl describe pod` for the exit code and events, `kubectl logs --previous` for the last run. Exit 137 with OOMKilled: memory limit. Otherwise often a missing variable, a wrong command, or a liveness probe that is too strict.
</details>

<details><summary>28. How do you give an app on AWS access to S3?</summary>

With an IAM role on the task, instance or Pod, and a policy for only this bucket and these actions. The SDK gets temporary credentials by itself. No access keys in the code or in variables.
</details>

<details><summary>29. High availability or disaster recovery?</summary>

High availability keeps the service running when one part fails: several instances in several zones. Disaster recovery brings it back after a big loss: backups, another region, a tested plan. RTO is how long it may take, RPO how much data may be lost. Replication does not replace a backup: it also copies a wrong DELETE.
</details>

## Infrastructure as code

<details><summary>30. What does idempotent mean, and why is it important?</summary>

Running something twice gives the same result as once. Then a failed run can simply be repeated. "Make sure nginx is installed" is idempotent; "add this line to the file" is not.
</details>

<details><summary>31. What is Terraform state, and how do you protect it?</summary>

It connects the code with the real resources. Without it Terraform does not know what it owns. I keep it in remote storage with encryption, versioning and locking, with limited access, because it can contain secrets. Never in Git.
</details>

<details><summary>32. Somebody changed a resource by hand. What happens?</summary>

That is drift. The next `terraform plan` shows the difference for the things it manages. Either `apply` puts it back, or we take the change into the code. Then we ask why the person had to do it by hand.
</details>

<details><summary>33. Terraform or Ansible?</summary>

Terraform creates cloud resources and tracks them in a state. Ansible configures the inside of existing machines over SSH, without state. Often both; with containers and managed services, Ansible has less to do. Chef and Puppet do a similar job as Ansible, classically with an agent on each server, and are met mostly in older setups.
</details>

## CI/CD

<details><summary>34. Describe a good pipeline.</summary>

Fast checks first (lint, unit tests), then one build, one artifact with the commit id, a security scan, deployment to staging with a smoke test, then the **same** artifact to production, step by step, with automatic rollback. Under ten minutes until the first real feedback.
</details>

<details><summary>35. Rolling, blue-green, canary?</summary>

Rolling: replace the instances a few at a time; cheap, both versions run together for a while. Blue-green: a complete second environment, then switch; fast way back, double cost for a time. Canary: 5 % of the users first, compare the numbers, then more; the safest, needs good monitoring.
</details>

<details><summary>36. How do you deploy a database change without downtime?</summary>

Expand and contract. First add the new column, so that old and new code both work. Deploy code that writes both, copy the old data, switch the reading. Remove the old column in a later release. Never rename a column in one step, because during a rolling update both versions run.
</details>

<details><summary>37. How do you keep secrets safe in CI?</summary>

Short-lived credentials by OIDC instead of stored keys. Other secrets in the CI's secret store or a vault, only for the jobs and environments that need them. Not for pull requests from forks. Third-party actions pinned to a commit SHA, because they can read what the job can read. A secret scanner on the repo.
</details>

## Monitoring and incidents

<details><summary>38. Metrics, logs, traces: which one when?</summary>

Metrics are numbers over time: *is* something wrong, since when? Traces follow one request through the services: *where* is it slow? Logs give the detail: *why*? I start with an alert from metrics and go to the log line at the end.
</details>

<details><summary>39. What is a good alert?</summary>

It tells about something users feel (error rate, latency), needs a person now, and links to a runbook. High CPU alone is a line on a dashboard. An alert that everybody ignores should be repaired or deleted.
</details>

<details><summary>40. Production is down after a deployment. What do you do?</summary>

Stop the damage first: roll back, then look for the cause. Tell people early and regularly; one person leads. Save logs and times. When it is stable: find the cause, write a blameless postmortem with a few actions that have an owner. And ask why the tests or the canary did not catch it.
</details>

## How to prepare

- Prepare **three stories** from your projects: something that broke, a decision with a trade-off, something you made faster (with numbers).
- For "how would you debug…", go from outside to inside, and say what each step rules out.
- "I haven't used it, but it solves the same problem as X" is a good answer. Guessing with a sure voice is not.

---

← [Project 5: complete platform on AWS](05-project-complete-platform.md) | [Section overview](README.md) · [Quick view](notes.md) | [Glossary](07-glossary.md) →
