# DevOps Roadmap

Full notes in my own words, following the [GeeksforGeeks DevOps roadmap](https://www.geeksforgeeks.org/devops/devops-roadmap/). The roadmap only touches CI/CD, so section 07 is my addition.

> **How far these are tested:** Linux, networking, Python, Go, Prometheus and Grafana examples ran in throwaway containers, except blocks that start with `# no-run`. Terraform, Ansible, Chef, Puppet, Jenkins, Helm, cloud steps and the GitHub Actions workflows were **not** run; they follow the official docs.

Short on time? Read [`notes.md`](notes.md), the whole roadmap on one page.

## The full path

| Weeks | Stage | Notes |
|---|---|---|
| 1 | Programming | [02 Programming](02-programming/README.md) |
| 2 | Operating systems and networking | [03 Operating systems](03-operating-systems/README.md), [04 Networking](04-networking/README.md) |
| 2–3 | Linux | [05 Linux](05-linux/README.md) |
| 4 | Git | [Part 1: Git](../01-git/README.md) |
| 5–7 | Cloud | [Part 5: AWS](../05-aws/README.md) (Azure and Google Cloud: later) |
| 8–9 | Docker | [Part 3: Docker](../03-docker/README.md) |
| 10–12 | Kubernetes | [Part 4: Kubernetes](../04-kubernetes/README.md) |
| 13 | Infrastructure as code, CI/CD, monitoring | [06](06-infrastructure-as-code/README.md), [07](07-ci-cd/README.md), [08](08-monitoring/README.md) |

The plan with a "done when you can…" check for each stage: [13-week roadmap](01-what-is-devops/04-roadmap-13-weeks.md).

## Sections

| # | Section | What you learn | Quick view |
|---|---|---|---|
| 01 | [What is DevOps](01-what-is-devops/README.md) | The idea, the lifecycle, the roles and a 13-week plan | [notes](01-what-is-devops/notes.md) |
| 02 | [Programming for DevOps](02-programming/README.md) | Python and Go through real DevOps tasks | [notes](02-programming/notes.md) |
| 03 | [Operating systems](03-operating-systems/README.md) | Processes, memory, disks and virtualization on a server | [notes](03-operating-systems/notes.md) |
| 04 | [Networking](04-networking/README.md) | TCP/IP, DNS, HTTP, TLS, mail, SSH tunnels | [notes](04-networking/notes.md) |
| 05 | [Linux](05-linux/README.md) | Commands, permissions, Bash, services, security, a slow server | [notes](05-linux/notes.md) |
| 06 | [Infrastructure as code](06-infrastructure-as-code/README.md) | Terraform, Ansible, Chef and Puppet | [notes](06-infrastructure-as-code/notes.md) |
| 07 | [CI/CD](07-ci-cd/README.md) | GitHub Actions, Jenkins, deployment strategies, pipeline security | [notes](07-ci-cd/notes.md) |
| 08 | [Monitoring](08-monitoring/README.md) | Prometheus, Grafana, alerts, logs and traces | [notes](08-monitoring/notes.md) |
| 09 | [Practice](09-practice/README.md) | Five portfolio projects, 40 questions, a glossary | [notes](09-practice/notes.md) |

## All topics

### 01. What is DevOps

- [What is DevOps?](01-what-is-devops/01-what-is-devops.md)
- [The DevOps lifecycle](01-what-is-devops/02-devops-lifecycle.md)
- [Roles and responsibilities](01-what-is-devops/03-roles-and-responsibilities.md)
- [The 13-week roadmap](01-what-is-devops/04-roadmap-13-weeks.md)
- [Where the field is going](01-what-is-devops/05-where-the-field-is-going.md)

### 02. Programming for DevOps

- [Python basics](02-programming/01-python-basics.md)
- [Python: strings and collections](02-programming/02-python-strings-and-collections.md)
- [Python: functions, modules and virtual environments](02-programming/03-python-functions-and-modules.md)
- [Python: classes and errors](02-programming/04-python-classes-and-errors.md)
- [Python: files, regex, JSON and YAML](02-programming/05-python-files-and-formats.md)
- [Python: system scripting](02-programming/06-python-system-scripting.md)
- [Tool 1: a log analyser (my addition)](02-programming/07-tool-log-analyser.md)
- [Tool 2: a health checker (my addition)](02-programming/08-tool-health-checker.md)
- [Go basics](02-programming/09-go-basics.md)
- [Go: slices, maps, structs and interfaces](02-programming/10-go-types.md)
- [Go: goroutines, channels and a URL checker](02-programming/11-go-concurrency.md)

### 03. Operating systems

- [Operating system basics: kernel, user space, system calls](03-operating-systems/01-os-basics.md)
- [Processes and threads](03-operating-systems/02-processes-and-threads.md)
- [CPU scheduling and load average](03-operating-systems/03-cpu-scheduling.md)
- [Process synchronization](03-operating-systems/04-process-synchronization.md)
- [Deadlock](03-operating-systems/05-deadlock.md)
- [Memory management: virtual memory, swap, OOM killer](03-operating-systems/06-memory-management.md)
- [File systems, disk management and disk scheduling](03-operating-systems/07-file-systems-and-disks.md)
- [Virtualization: server, network, storage, desktop, application, data](03-operating-systems/08-virtualization.md)

### 04. Networking

- [TCP/IP, the OSI model, IP addresses and subnets](04-networking/01-tcp-ip-and-osi.md)
- [TCP, UDP and ports](04-networking/02-tcp-udp-and-ports.md)
- [DNS](04-networking/03-dns.md)
- [HTTP: methods, status codes, headers, versions](04-networking/04-http.md)
- [HTTPS and the SSL/TLS handshake](04-networking/05-https-and-tls.md)
- [FTP, FTPS and SFTP](04-networking/06-ftp-vs-sftp.md)
- [SMTP and mail records (SPF, DKIM, DMARC)](04-networking/07-smtp-and-email.md)
- [SSH and port forwarding](04-networking/08-ssh-and-port-forwarding.md)

### 05. Linux

- [Command line essentials](05-linux/01-command-line-essentials.md)
- [Files and permissions](05-linux/02-files-and-permissions.md)
- [Users, groups and sudo](05-linux/03-users-and-sudo.md)
- [Text processing: grep, sed, awk, pipes](05-linux/04-text-processing.md)
- [Bash and shell scripting](05-linux/05-bash-scripting.md)
- [Package management: apt, dpkg, dnf](05-linux/06-package-management.md)
- [Services and logs: systemd, journalctl](05-linux/07-services-and-logs.md)
- [Networking tools](05-linux/08-networking-tools.md)
- [Security basics](05-linux/09-security-basics.md)
- ["The server is slow": a troubleshooting checklist (my addition)](05-linux/10-server-is-slow.md)

### 06. Infrastructure as code

- [What is infrastructure as code](06-infrastructure-as-code/01-what-is-infrastructure-as-code.md)
- [Terraform basics](06-infrastructure-as-code/02-terraform-basics.md)
- [Terraform state and modules](06-infrastructure-as-code/03-terraform-state-and-modules.md)
- [A small AWS project with Terraform](06-infrastructure-as-code/04-terraform-aws-project.md)
- [Ansible (my addition)](06-infrastructure-as-code/05-ansible.md)
- [Chef vs Puppet](06-infrastructure-as-code/06-chef-vs-puppet.md)
- [Choosing an IaC tool (my addition)](06-infrastructure-as-code/07-choosing-a-tool.md)

### 07. CI/CD

- [What is CI/CD](07-ci-cd/01-what-is-ci-cd.md)
- [GitHub Actions](07-ci-cd/02-github-actions.md)
- [Secrets, and OIDC to AWS](07-ci-cd/03-secrets-and-oidc-to-aws.md)
- [Jenkins](07-ci-cd/04-jenkins.md)
- [A full pipeline for a Node API](07-ci-cd/05-full-pipeline-node-api.md)
- [Deployment strategies and rollback](07-ci-cd/06-deployment-strategies-and-rollback.md)
- [Pipeline security](07-ci-cd/07-pipeline-security.md)

### 08. Monitoring

- [Monitoring and observability](08-monitoring/01-monitoring-and-observability.md)
- [Prometheus](08-monitoring/02-prometheus.md)
- [PromQL](08-monitoring/03-promql.md)
- [Alerting with Prometheus and Alertmanager](08-monitoring/04-alerting.md)
- [Grafana](08-monitoring/05-grafana.md)
- [Lab: a full monitoring stack with Compose (my addition)](08-monitoring/06-lab-monitoring-stack.md)
- [Prometheus and Grafana on Kubernetes with Helm](08-monitoring/07-kube-prometheus-stack.md)
- [Logs and traces (my addition)](08-monitoring/08-logs-and-traces.md)

### 09. Practice

- [Project 1: a server check that runs by itself](09-practice/01-project-server-check.md)
- [Project 2: a tested image, built by CI](09-practice/02-project-container-ci.md)
- [Project 3: a server from code](09-practice/03-project-infrastructure.md)
- [Project 4: Kubernetes with GitOps and monitoring](09-practice/04-project-kubernetes-gitops.md)
- [Project 5: a complete platform on AWS](09-practice/05-project-complete-platform.md)
- [40 interview questions](09-practice/06-interview-questions.md)
- [Glossary](09-practice/07-glossary.md)
