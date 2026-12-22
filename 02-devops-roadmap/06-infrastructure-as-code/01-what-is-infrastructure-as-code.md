# What is infrastructure as code

> Part of **Infrastructure as code** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## The problem

You build a server by clicking in the AWS console. It works. Three months later:

- Nobody remembers which boxes were ticked.
- The staging server is "almost" the same as production.
- Somebody opens a port by hand, and no one knows when or why.
- The region fails, and you must build everything again from memory.

**Infrastructure as code (IaC)** means you describe servers, networks, databases and permissions in **text files**, and a tool creates them. The files live in Git, so infrastructure gets the same treatment as application code: history, review, tests, rollback.

| By hand ("ClickOps") | As code |
|---|---|
| Steps live in someone's head | Steps live in Git |
| Every environment is slightly different | Same files, different variables |
| "Who changed this?" | `git log`, pull request |
| Rebuild takes days | Rebuild is one command, plus waiting |
| Easy to start, hard to keep | Harder to start, easy to keep |

## Two jobs: provisioning and configuration

People mix these up, so separate them early.

| | Provisioning | Configuration management |
|---|---|---|
| Question | **What exists?** | **What is inside the server?** |
| Examples | VPC, EC2 instance, RDS, DNS record | Packages, users, config files, services |
| Tools | Terraform, OpenTofu, CloudFormation, AWS CDK, Pulumi | Ansible, Chef, Puppet, Salt |
| Talks to | A cloud API | The operating system |

With containers, much of the second job moved into the **Dockerfile**. That is why new teams often use Terraform but no Chef or Puppet.

## Declarative and imperative

- **Imperative**: you write the **steps**. "Create a folder, then copy a file, then start the service."
- **Declarative**: you write the **result**. "This folder and this file exist, and the service runs." The tool finds the steps.

You already know this difference: `element.appendChild(...)` is imperative; React JSX is declarative. React compares the virtual DOM with the real one and changes only the difference. Terraform does the same with your cloud account.

| | Imperative | Declarative |
|---|---|---|
| Examples | Shell script, AWS CLI commands | Terraform, CloudFormation, Kubernetes YAML, Puppet |
| Run it twice | May fail or create duplicates | No change the second time |
| Remove something | Write a delete step | Delete it from the file |
| Good at | One-off tasks | Long-lived systems |

Ansible sits in the middle: tasks run **in order**, but each task describes a **state**. AWS CDK and Pulumi let you use TypeScript or Python, but the result is still a declarative model that an engine applies.

## Idempotence

An operation is **idempotent** when doing it many times gives the same result as doing it once. An HTTP `PUT` should be idempotent; a `POST` usually is not.

A script that is not idempotent:

```bash
cat > setup-bad.sh <<'SH'
mkdir site
echo "port=8080" >> site/app.conf
SH
bash setup-bad.sh
bash setup-bad.sh || true
cat site/app.conf
```

```text
mkdir: cannot create directory 'site': File exists
port=8080
port=8080
```

The second run gave an error **and** a duplicate line. Now the idempotent version: check the state first, change only what is wrong, and say if anything changed.

```bash
rm -rf site
cat > setup-good.sh <<'SH'
set -eu
changed=no
[ -d site ] || { mkdir site; changed=yes; }
want="port=8080"
if [ "$(cat site/app.conf 2>/dev/null || true)" != "$want" ]; then
  echo "$want" > site/app.conf
  changed=yes
fi
echo "changed=$changed"
SH
bash setup-good.sh
bash setup-good.sh
```

```text
changed=yes
changed=no
```

This small script is the idea behind every IaC tool: **compare wanted state with real state, then fix the difference**. Such a loop is called **convergence** or **reconciliation**.

## Drift

**Drift** is when the real system no longer matches the code, usually because somebody changed it by hand.

```bash
echo "port=9999" > site/app.conf          # a "quick fix" on the server
bash setup-good.sh
cat site/app.conf
```

```text
changed=yes
port=8080
```

The tool noticed the difference and put the wanted value back. Two lessons:

1. IaC repairs drift, but only **when it runs**. Schedule a check (for example a nightly `terraform plan`).
2. The next run may **remove an urgent manual fix**. So after an emergency change, put it in the code the same day.

## Mutable and immutable servers

| | Mutable | Immutable |
|---|---|---|
| How you update | Change the running server | Build a new image, replace the server |
| Tools | Ansible, Chef, Puppet | Packer or Dockerfile, plus Terraform |
| Risk | Old servers become unique "snowflakes" | You must keep data outside the server |
| Rollback | Undo steps | Start the old image |

Containers are immutable by design. For virtual machines, an Auto Scaling group with a new AMI gives the same effect.

## A normal team workflow

```text
edit .tf files -> pull request -> CI: fmt, validate, plan -> review the PLAN -> merge -> apply
```

The reviewer reads the plan, not only the code. The plan says "1 to destroy" when the code change looks harmless.

## Common mistakes

- **Half as code, half by hand.** Pick a border (for example, "everything in the prod account is Terraform") and give people read-only console access there.
- **Secrets in the files.** IaC files go to Git. Keep secrets in a secret manager.
- **One giant project** for the whole company. A mistake can then touch everything. Split by environment and by lifetime (network, database, app).
- **Thinking IaC is a backup.** It rebuilds the database *server*, not the rows in it.

---

[Section overview](README.md) · [Quick view](notes.md) | [Terraform basics](02-terraform-basics.md) →
