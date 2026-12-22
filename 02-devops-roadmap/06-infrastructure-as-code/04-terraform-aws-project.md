# A small AWS project with Terraform

> Part of **Infrastructure as code** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## What we build

One web server that shows a page, in the default VPC, with no SSH port open.

```text
 browser --80--> security group --> EC2 (Amazon Linux 2023, nginx from user data)
                                      |
                                      +-- IAM role --> Session Manager (login without SSH)
 state --> S3 bucket (versioned, use_lockfile)
```

You need Terraform (or OpenTofu), an AWS account and working credentials (`aws sts get-caller-identity` must answer). **It costs money** while it runs: the instance, its disk and its public IPv4 address. Destroy it at the end. I have not run this project in my test setup, because it needs a cloud account.

## Files

```hcl
# file: versions.tf
terraform {
  required_version = ">= 1.10"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }

  # Start with local state. Remove the comment signs after you have a state bucket.
  # backend "s3" {
  #   bucket       = "CHANGE-ME-terraform-state"
  #   key          = "tf-web/dev/terraform.tfstate"
  #   region       = "ap-south-1"
  #   encrypt      = true
  #   use_lockfile = true
  # }
}

provider "aws" {
  region = var.region

  default_tags {
    tags = {
      Project   = "tf-web"
      Env       = var.env
      ManagedBy = "terraform"
    }
  }
}
```

`default_tags` puts the same tags on everything. Later you can find all of it, and its cost, by tag.

```hcl
# file: variables.tf
variable "region" {
  type    = string
  default = "ap-south-1"
}

variable "env" {
  type    = string
  default = "dev"
}

variable "instance_type" {
  type    = string
  default = "t3.micro"
}

variable "allowed_cidr" {
  type        = string
  description = "Who may open the page, for example 203.0.113.7/32"

  validation {
    condition     = can(cidrhost(var.allowed_cidr, 0))
    error_message = "allowed_cidr must be a CIDR block such as 203.0.113.7/32."
  }
}
```

`allowed_cidr` has no default on purpose, so you must decide who gets in.

```hcl
# file: main.tf
data "aws_vpc" "default" {
  default = true
}

data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
  filter {
    name   = "default-for-az"
    values = ["true"]
  }
}

# AWS publishes the newest Amazon Linux 2023 image ID in this public parameter.
data "aws_ssm_parameter" "al2023" {
  name = "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64"
}

resource "aws_security_group" "web" {
  name_prefix = "tf-web-${var.env}-"
  description = "HTTP in, everything out"
  vpc_id      = data.aws_vpc.default.id

  lifecycle {
    create_before_destroy = true
  }
}

resource "aws_vpc_security_group_ingress_rule" "http" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4         = var.allowed_cidr
  ip_protocol       = "tcp"
  from_port         = 80
  to_port           = 80
}

resource "aws_vpc_security_group_egress_rule" "all" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "-1"
}

data "aws_iam_policy_document" "ec2_trust" {
  statement {
    actions = ["sts:AssumeRole"]
    principals {
      type        = "Service"
      identifiers = ["ec2.amazonaws.com"]
    }
  }
}

resource "aws_iam_role" "web" {
  name_prefix        = "tf-web-${var.env}-"
  assume_role_policy = data.aws_iam_policy_document.ec2_trust.json
}

resource "aws_iam_role_policy_attachment" "ssm" {
  role       = aws_iam_role.web.name
  policy_arn = "arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore"
}

resource "aws_iam_instance_profile" "web" {
  name_prefix = "tf-web-${var.env}-"
  role        = aws_iam_role.web.name
}

resource "aws_instance" "web" {
  ami                         = data.aws_ssm_parameter.al2023.insecure_value
  instance_type               = var.instance_type
  subnet_id                   = data.aws_subnets.default.ids[0]
  vpc_security_group_ids      = [aws_security_group.web.id]
  iam_instance_profile        = aws_iam_instance_profile.web.name
  associate_public_ip_address = true
  user_data_replace_on_change = true

  user_data = <<-EOT
    #!/bin/bash
    set -eux
    dnf install -y nginx
    echo "<h1>Hello from ${var.env}</h1>" > /usr/share/nginx/html/index.html
    systemctl enable --now nginx
  EOT

  metadata_options {
    http_tokens = "required" # IMDSv2 only
  }

  root_block_device {
    encrypted = true
  }

  lifecycle {
    ignore_changes = [ami] # don't rebuild each time AWS publishes a new image
  }

  tags = { Name = "tf-web-${var.env}" }
}
```

```hcl
# file: outputs.tf
output "url" {
  value = "http://${aws_instance.web.public_ip}"
}

output "instance_id" {
  value = aws_instance.web.id
}
```

## What to notice

| Line | Why |
|---|---|
| `data` blocks | They **read** existing things. Terraform never deletes them |
| `insecure_value` | An AMI ID is not a secret. The normal `value` is marked sensitive and would hide the plan |
| `name_prefix` | AWS adds a random end, so a replacement does not clash with the old name |
| Rules as separate resources | The current recommended style, instead of `ingress {}` blocks inside the group. Don't mix both styles in one group |
| `ignore_changes = [ami]` | Without it, a new AWS image would plan `-/+` on your server. To patch on purpose, use `terraform apply -replace=aws_instance.web`: a new instance uses the newest image |
| No port 22, no key pair | Session Manager logs in through IAM |

## Run it

```bash
# no-run  (needs Terraform and an AWS account; costs money)
export TF_VAR_allowed_cidr="$(curl -s https://checkip.amazonaws.com)/32"
terraform init
terraform fmt -check
terraform validate
terraform plan -out=tfplan      # expect 7 to add, 0 to change, 0 to destroy
terraform apply tfplan
curl -s "$(terraform output -raw url)"
```

User data runs after boot, so the page may need a minute or two. If it does not appear, log in and read the log:

```bash
# no-run  (needs the AWS CLI with the Session Manager plugin)
aws ssm start-session --region ap-south-1 --target "$(terraform output -raw instance_id)"
sudo tail -50 /var/log/cloud-init-output.log
```

## Try these changes

Run only `plan` first, and guess the symbols before you look.

1. Change the tag `Name`. → `~`, an update in place.
2. Change `instance_type` to `t3.small`. → `~`, but AWS must **stop and start** the instance, so there is downtime and a new public IP.
3. Change the HTML text in `user_data`. → `-/+`, a replacement, because of `user_data_replace_on_change`.
4. Add a tag in the AWS console, then plan. → Terraform wants to remove it. That is **drift**.
5. Delete the egress rule from the file. → `-`, one to destroy.

## Move the state to S3

Create the bucket once (its name must be unique in the world), turn on versioning, then uncomment the `backend` block.

```bash
# no-run  (needs an AWS account)
BUCKET=CHANGE-ME-terraform-state
aws s3api create-bucket --bucket "$BUCKET" --region ap-south-1 \
  --create-bucket-configuration LocationConstraint=ap-south-1
aws s3api put-bucket-versioning --bucket "$BUCKET" \
  --versioning-configuration Status=Enabled
terraform init -migrate-state
```

New buckets already have Block Public Access and encryption on.

## Clean up

```bash
# no-run  (deletes everything this project made)
terraform destroy
```

Look at the EC2 console afterwards, in the **same region**. The state bucket stays, because this project did not create it.

## .gitignore for Terraform

```text
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
tfplan
crash.log
```

Commit `.terraform.lock.hcl`. If your `.tfvars` files hold no secrets, many teams commit them too.

## What a real version adds

Two or more instances in private subnets behind a load balancer, an Auto Scaling group or ECS, HTTPS, and separate state per environment. See [AWS EC2](../../05-aws/03-ec2/README.md) and the [ECS notes](../../05-aws/ecs.md) for those services.

---

← [Terraform state and modules](03-terraform-state-and-modules.md) | [Section overview](README.md) · [Quick view](notes.md) | [Ansible](05-ansible.md) →
