# Choosing an IaC tool (my addition)

> Part of **Infrastructure as code** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## First ask which job

Most "Terraform or Ansible?" questions are wrong, because the two do different jobs.

```text
Create cloud things (network, DB, DNS, IAM)?   -> provisioning tool
Set up what is inside a long-lived server?     -> configuration tool
Package an application?                        -> Dockerfile
Run containers in a cluster?                   -> Kubernetes YAML, Helm
One-time job, never again?                     -> a script or the CLI is fine
```

## Provisioning tools

| Tool | You write | State kept by | Clouds | Choose it when |
|---|---|---|---|---|
| **Terraform** | HCL | You (S3) or HCP Terraform | All | Default choice; most jobs ask for it |
| **OpenTofu** | HCL | You | All | You need a real open-source licence or state encryption |
| **CloudFormation** | YAML / JSON | AWS | AWS only | AWS only, and you want no state file to manage |
| **AWS CDK** | TypeScript, Python, Java... | AWS (it makes CloudFormation) | AWS only | App developers on AWS who like real code |
| **Pulumi** | TypeScript, Python, Go... | Pulumi Cloud or you | All | Real code **and** several clouds |
| **SST** and similar | TypeScript | You | Mostly AWS | Serverless web apps with a small team |

As a TypeScript developer you may like CDK or Pulumi. Remember the cost: in real code, people build clever abstractions, and then the reviewer can't see what will be created. HCL is boring on purpose.

### Terraform or CloudFormation?

| | Terraform | CloudFormation |
|---|---|---|
| State | Your job: bucket, lock, access | AWS does it |
| Failure in the middle | Stops; the finished part stays. Fix and apply again | Rolls back by default |
| Preview | `plan` | Change set |
| Non-AWS things (GitHub, Cloudflare) | Yes | Not normally |
| Import of existing things | `import` block | Resource import |

## Configuration tools

| Situation | Take |
|---|---|
| A few to a few hundred servers | **Ansible** |
| Thousands of servers that must correct themselves | Puppet or Chef (or Ansible on a schedule) |
| Same setup on every new VM | Build an image with **Packer**, maybe with Ansible inside |
| First boot only, very little to do | **cloud-init** / user data |
| Everything is in containers | None of them |

## Typical combinations

| Team | Stack |
|---|---|
| Small SaaS on AWS | Terraform + Docker + ECS Fargate + GitHub Actions |
| Platform team with Kubernetes | Terraform for the cluster, Helm + Argo CD inside it |
| Company with old VMs | Terraform for new things, Ansible for the servers |
| One developer with one VPS | Docker Compose + a short Ansible playbook |

Draw one border and keep it: **each object is owned by exactly one tool**. If Terraform and Helm both manage the same load balancer, they will undo each other's work for ever.

## Safety rules for any tool

1. Code in Git, changes through pull requests, and the **plan** in the pull request.
2. State remote, locked, versioned and private.
3. CI gets short-lived credentials through OIDC, not stored keys. See [CI/CD](../07-ci-cd/README.md).
4. Read-only role for `plan`, stronger role only for `apply` on the main branch.
5. Check files automatically: `terraform fmt -check`, `terraform validate`, **TFLint**, and a security scanner such as **Checkov** or **Trivy**.
6. `deletion_protection` and backups on every database.
7. Tag everything with owner, environment and project.
8. A nightly plan to find drift.

## Common mistakes

- Choosing by fashion. The best tool is often the one your team already knows.
- Learning five tools a little. Learn **Terraform and Ansible** properly; the others then take days.
- Moving everything to code in one big project. Begin with the next new thing, then import the old ones step by step.

---

← [Chef vs Puppet](06-chef-vs-puppet.md) | [Section overview](README.md) · [Quick view](notes.md)
