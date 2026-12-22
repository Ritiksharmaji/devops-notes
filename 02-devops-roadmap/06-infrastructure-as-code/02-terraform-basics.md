# Terraform basics

> Part of **Infrastructure as code** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## What it is

**Terraform** is a command-line tool from HashiCorp (now part of IBM). You describe infrastructure in **HCL** (HashiCorp Configuration Language) files ending in `.tf`. Terraform compares them with what exists and calls the cloud APIs to make them match.

It is not tied to AWS. The same tool and language manage Azure, Google Cloud, Cloudflare, GitHub, Kubernetes and thousands more.

```text
 *.tf files (wanted) ----+
                         |--> terraform core --> plan --> provider plugin --> cloud API
 state file (last known)-+                                      |
        ^                                                       |
        +------------------ updated after apply ----------------+
```

| Piece | Job |
|---|---|
| **Core** | Reads the files and state, builds a dependency graph, makes the plan |
| **Provider** | A plugin that knows one API (`hashicorp/aws`). Downloaded by `init` |
| **State** | A JSON file that links each block in your code to a real object |

## Licence change and OpenTofu

Until August 2023 Terraform was open source (MPL 2.0). HashiCorp then moved new versions to the **Business Source License (BSL)**. You can still use it free of charge inside your company; the limit is on offering a product that **competes** with HashiCorp.

The community forked the last open version as **OpenTofu**, under the Linux Foundation, still MPL 2.0. The command is `tofu` instead of `terraform`.

| | Terraform | OpenTofu |
|---|---|---|
| Licence | BSL (source available) | MPL 2.0 (open source) |
| Owner | HashiCorp / IBM | Linux Foundation |
| Language | HCL | HCL, nearly the same |
| Version at the time of writing (Dec 2026) | 1.17 | 1.13 |
| Special extras | HCP Terraform, Stacks | Built-in state encryption |

The version numbers are **separate** since the fork: OpenTofu 1.13 is not "older" than Terraform 1.17. Everything on this page is basic syntax that works in both. For a job or an interview, learn Terraform and know why OpenTofu exists.

## Your first file

Terraform reads **all** `.tf` files in the folder as one program. File names are only for people. The usual ones: `versions.tf`, `variables.tf`, `main.tf`, `outputs.tf`.

```hcl
terraform {
  required_version = ">= 1.10"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"        # 6.x, but not 7
    }
  }
}

provider "aws" {
  region = "ap-south-1"
}

resource "aws_s3_bucket" "logs" {
  bucket_prefix = "acme-logs-"
  tags          = { Team = "platform" }
}
```

How to read a resource block:

```text
resource "aws_s3_bucket" "logs" { ... }
          |               |
          type            local name (only inside Terraform)
address used elsewhere: aws_s3_bucket.logs
attribute:              aws_s3_bucket.logs.arn
```

`~> 6.0` is the **pessimistic** operator: only the last number written may grow. `~> 6.0` means `>= 6.0, < 7.0`; `~> 6.75.0` means `>= 6.75.0, < 6.76.0`.

**Credentials** never go in the provider block. Terraform uses the normal AWS chain: environment variables, `aws login`/SSO profile, or an IAM role. See [AWS IAM](../../05-aws/02-iam/README.md).

## The workflow

```bash
# no-run  (needs Terraform and an AWS account)
terraform init        # download providers, set up the backend; run once per clone or change
terraform fmt         # format files
terraform validate    # check syntax and types, no cloud call
terraform plan        # show what would change
terraform apply       # show the plan, ask "yes", then do it
terraform destroy     # delete everything this project manages
```

For CI, save the plan and apply **exactly** that:

```bash
# no-run  (needs Terraform and an AWS account)
terraform plan -out=tfplan
terraform show tfplan
terraform apply tfplan
```

A saved plan can contain secrets in clear text. Treat the file as a secret.

### Reading a plan

| Symbol | Meaning | Worry? |
|---|---|---|
| `+` | Create | Little |
| `~` | Update in place | Little |
| `-` | Destroy | Yes |
| `-/+` | Destroy, **then** create | **Yes**: downtime, and data loss for a database |
| `+/-` | Create, then destroy the old one | Less, but check names |
| `<=` | Read a data source | No |

Look for the text **`forces replacement`**. It tells you which argument causes a `-/+`. Always read the last line: `Plan: X to add, Y to change, Z to destroy.`

### The lock file

`init` writes `.terraform.lock.hcl` with exact provider versions and checksums. It is like `package-lock.json`: **commit it**. The `.terraform/` folder is like `node_modules`: ignore it. To move to newer allowed versions, run `terraform init -upgrade`.

## Dependencies

You don't write the order. When one resource **uses** another's attribute, Terraform sees the dependency and builds in the right order, with independent things in parallel.

```hcl
resource "aws_security_group" "web" {
  name_prefix = "web-"
}

resource "aws_vpc_security_group_ingress_rule" "http" {
  security_group_id = aws_security_group.web.id   # so the group is made first
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "tcp"
  from_port         = 80
  to_port           = 80
}
```

Use `depends_on = [ ... ]` only when the dependency is real but not visible in the values.

## Variables, locals and outputs

| Block | Like in JavaScript | Used as |
|---|---|---|
| `variable` | Function parameter | `var.env` |
| `locals` | `const` | `local.name` |
| `output` | `return` value | printed, or read by a parent module |
| `data` | A read-only fetch | `data.aws_vpc.main.id` |

```hcl
variable "env" {
  type        = string
  description = "Environment name"
  validation {
    condition     = contains(["dev", "prod"], var.env)
    error_message = "env must be dev or prod."
  }
}

variable "db_password" {
  type      = string
  sensitive = true
}

locals {
  name = "shop-${var.env}"
  tags = { Project = "shop", Env = var.env }
}

output "bucket_arn" {
  value = aws_s3_bucket.logs.arn
}
```

Ways to give a value, **weakest first**:

1. `default` in the variable block
2. Environment variable `TF_VAR_env=dev`
3. `terraform.tfvars`
4. `*.auto.tfvars`
5. `-var` and `-var-file` on the command line

`sensitive = true` only hides the value on the screen. It is **still in the state file**. To keep a value out of state, newer versions have **ephemeral** values (Terraform 1.10+) and **write-only arguments** (1.11+) where the provider supports them. Best for RDS: let AWS create the password in Secrets Manager and never see it.

## Several copies: for_each and count

```hcl
resource "aws_sqs_queue" "jobs" {
  for_each = toset(["email", "invoice", "thumbnail"])
  name     = "${local.name}-${each.key}"
}
```

This gives `aws_sqs_queue.jobs["email"]` and so on. Prefer `for_each` to `count` for lists of things: `count` uses positions 0, 1, 2, so removing the first item shifts all the others, and Terraform wants to change or replace them. `count = var.enabled ? 1 : 0` is still the usual way to make a resource optional.

## Lifecycle settings

```hcl
resource "aws_db_instance" "main" {
  # ... engine, size and so on ...
  deletion_protection = true          # AWS refuses to delete it

  lifecycle {
    prevent_destroy = true            # Terraform refuses to plan a destroy
    ignore_changes  = [engine_version] # someone else (AWS auto-upgrade) manages this
  }
}
```

`create_before_destroy = true` makes the new object first, which avoids a gap when a replacement is needed.

## Common mistakes

- Running `apply` and typing `yes` without reading the plan.
- Changing in the console something that Terraform manages. The next apply puts it back.
- Renaming a resource in code. Terraform sees "delete old, create new". Add a `moved` block (next topic).
- Committing `*.tfstate` or a `.tfvars` file with secrets.
- Using `provisioner "remote-exec"` to install software. HashiCorp calls provisioners a last resort. Use user data, an AMI, a container or Ansible.

---

← [What is infrastructure as code](01-what-is-infrastructure-as-code.md) | [Section overview](README.md) · [Quick view](notes.md) | [Terraform state and modules](03-terraform-state-and-modules.md) →
