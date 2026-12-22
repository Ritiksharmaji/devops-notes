# Terraform state and modules

> Part of **Infrastructure as code** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Why state exists

Your code says `aws_instance.web`. AWS knows only `i-0abc...`. The **state file** (`terraform.tfstate`) keeps the link between the two, plus the last known attributes.

| Without state | With state |
|---|---|
| Can't tell "my" server from others | Knows exactly what it manages |
| Removing a block does nothing | Removing a block plans a delete |
| Must search the whole account | Reads only the known objects |

Three facts about state:

1. It is **JSON with everything in it, including secrets** in clear text.
2. If you lose it, the cloud objects stay, but Terraform forgets them.
3. Two people applying at the same time can corrupt it, so it needs a **lock**.

So a local state file is fine for learning alone, and wrong for a team.

## Remote state in S3

```hcl
terraform {
  backend "s3" {
    bucket       = "acme-terraform-state"
    key          = "shop/prod/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true          # native S3 locking
  }
}
```

`use_lockfile = true` makes Terraform create a small object, `terraform.tfstate.tflock`, next to the state while it works. If it already exists, the second person gets a lock error.

**Old way:** most tutorials add a DynamoDB table with `dynamodb_table = "..."`. That was needed because S3 had no safe "create only if missing" write. Terraform now marks DynamoDB locking as **deprecated**, and it will be removed in a later version. You can set both during a migration. Note that `use_lockfile` is **false by default**, so you must write it.

The state bucket needs:

| Setting | Why |
|---|---|
| **Versioning on** | Go back to an earlier state after a mistake |
| Block Public Access on | State has secrets |
| Encryption (default SSE-S3, or KMS) | Same reason |
| Narrow IAM policy | Who can read the state can read the passwords |

The role needs `s3:ListBucket` on the bucket, `s3:GetObject` and `s3:PutObject` on the state key, and also `s3:DeleteObject` on the `.tflock` key.

**Chicken and egg:** who creates the bucket? Make it once by hand or with a tiny separate project that uses local state, then never touch it. The backend block can't use variables in Terraform; pass values with `terraform init -backend-config=prod.hcl`.

### If a lock is stuck

A crashed run can leave the lock behind. First make sure that nobody is applying. Then use the ID from the error message:

```bash
# no-run  (needs Terraform)
terraform force-unlock LOCK_ID
```

## Working with state

```bash
# no-run  (needs Terraform and a project)
terraform state list                      # what do I manage?
terraform state show aws_s3_bucket.logs   # details of one
terraform plan -refresh-only              # has someone changed things by hand?
terraform output -raw bucket_arn          # one value, for scripts
```

Never edit the JSON by hand. For changes, use **blocks in the code**. They show up in the plan and in the pull request, unlike the older `terraform state mv`, `state rm` and `terraform import` commands.

**Rename or move** without destroying:

```hcl
moved {
  from = aws_s3_bucket.logs
  to   = aws_s3_bucket.audit_logs
}
```

**Forget** an object but keep it in the cloud:

```hcl
removed {
  from = aws_s3_bucket.old_reports
  lifecycle {
    destroy = false
  }
}
```

## Import: bring existing things under Terraform

You have a bucket made by hand. Write an `import` block (Terraform 1.5+):

```hcl
import {
  to = aws_s3_bucket.uploads
  id = "acme-uploads-prod"
}
```

Terraform can write the first version of the resource block for you:

```bash
# no-run  (needs Terraform and an AWS account)
terraform plan -generate-config-out=generated.tf   # writes the resource block
terraform plan                                     # goal: "1 to import, 0 to add, 0 to change, 0 to destroy"
terraform apply
```

Clean up the generated file: it contains many default values. When the plan shows no changes except the import, apply and then delete the `import` block.

## Modules

A **module** is a folder of `.tf` files that you call with inputs, like a function or a React component. Your main folder is the **root module**.

```text
infra/
  modules/
    bucket/        main.tf  variables.tf  outputs.tf
  envs/
    dev/           main.tf  backend.tf
    prod/          main.tf  backend.tf
```

The module:

```hcl
# modules/bucket/main.tf
variable "name" { type = string }

resource "aws_s3_bucket" "this" {
  bucket = var.name
}

resource "aws_s3_bucket_versioning" "this" {
  bucket = aws_s3_bucket.this.id
  versioning_configuration {
    status = "Enabled"
  }
}

output "arn" { value = aws_s3_bucket.this.arn }
```

Using it:

```hcl
# envs/prod/main.tf
module "invoices" {
  source = "../../modules/bucket"
  name   = "acme-prod-invoices"
}

output "invoices_arn" { value = module.invoices.arn }
```

Ready-made modules live in the public registry. **Pin the version**, as you would for an npm package:

```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 6.0"

  name            = "shop"
  cidr            = "10.20.0.0/16"
  azs             = ["ap-south-1a", "ap-south-1b"]
  public_subnets  = ["10.20.1.0/24", "10.20.2.0/24"]
  private_subnets = ["10.20.11.0/24", "10.20.12.0/24"]
}
```

Run `terraform init` again after adding or changing a module source.

Make a module when the same group of resources appears **twice or more**, or when a team wants safe defaults. Don't wrap a single resource just to have a module.

## Separate environments

| Way | How | Good for |
|---|---|---|
| **Folder per environment** | `envs/dev`, `envs/prod`, each with its own state | The usual choice. Clear, separate credentials |
| One folder, different `-var-file` and `-backend-config` | Same code, chosen at `init` | Environments that are nearly equal |
| **Workspaces** | `terraform workspace new test` | Short-lived copies. Same backend and code, so it is easy to apply to the wrong one |

Best of all, prod is in a **different AWS account**. Then a mistake in dev can't reach it.

## Common mistakes

- State in Git. The secrets stay in the history for ever.
- No bucket versioning.
- One state for everything: slow plans, and a big blast radius.
- `force-unlock` while a colleague's apply is still running.
- Modules without a pinned version. A new major release breaks your plan on a random day.
- Reading another project's whole state with `terraform_remote_state`. That gives access to all its secrets. Share single values through SSM Parameter Store instead.

---

← [Terraform basics](02-terraform-basics.md) | [Section overview](README.md) · [Quick view](notes.md) | [A small AWS project with Terraform](04-terraform-aws-project.md) →
