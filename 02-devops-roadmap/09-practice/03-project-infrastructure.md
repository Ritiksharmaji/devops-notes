# Project 3: a server from code

> Part of **Practice** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

**Size:** one week · **Cost:** small, if you destroy it the same day · **Needs:** [AWS](../../05-aws/README.md), [IaC](../06-infrastructure-as-code/README.md), [Linux](../05-linux/README.md)

> **Not run:** the Terraform and Ansible code below follows the official docs, but was not executed for these notes. Read every plan before you apply it.

## Goal

`terraform apply` creates a network and a server; `ansible-playbook` turns it into a web server; `terraform destroy` removes everything. Nobody clicks in the console. A second run changes nothing.

## Architecture

```text
Terraform (creates things)                Ansible (configures the inside)
  VPC 10.20.0.0/16                          packages, nginx site, firewall
   `-- public subnet 10.20.1.0/24                     |
        `-- EC2 Ubuntu <------------- SSH ------------+
              security group: 80 from all, 22 only from my IP
```

| Tool | Answers |
|---|---|
| **Terraform** | *Which* servers, networks and databases exist? |
| **Ansible** | *What* is installed and configured on them? |

## Before you start

- Set a **budget alert** in the AWS account.
- Use a normal IAM identity with short-lived credentials, not the root user.
- The server **and its public IPv4 address** both cost money while they exist.

## Steps

### 1. Terraform

```hcl
# file: infra/main.tf
terraform {
  required_version = ">= 1.10"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

variable "region" {
  type    = string
  default = "eu-central-1"
}

variable "my_ip" {
  type        = string
  description = "Your public address, for example 198.51.100.7/32"
}

provider "aws" {
  region = var.region
  default_tags {
    tags = { project = "server-from-code" }
  }
}

resource "aws_vpc" "main" {
  cidr_block = "10.20.0.0/16"
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.20.1.0/24"
  map_public_ip_on_launch = true
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}

resource "aws_security_group" "web" {
  name_prefix = "web-"
  vpc_id      = aws_vpc.main.id
}

resource "aws_vpc_security_group_ingress_rule" "http" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "tcp"
  from_port         = 80
  to_port           = 80
}

resource "aws_vpc_security_group_ingress_rule" "ssh" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4         = var.my_ip
  ip_protocol       = "tcp"
  from_port         = 22
  to_port           = 22
}

resource "aws_vpc_security_group_egress_rule" "all" {
  security_group_id = aws_security_group.web.id
  cidr_ipv4         = "0.0.0.0/0"
  ip_protocol       = "-1"
}

data "aws_ssm_parameter" "ubuntu" {
  name = "/aws/service/canonical/ubuntu/server/24.04/stable/current/arm64/hvm/ebs-gp3/ami-id"
}

resource "aws_key_pair" "me" {
  key_name_prefix = "me-"
  public_key      = file(pathexpand("~/.ssh/id_ed25519.pub"))
}

resource "aws_instance" "web" {
  ami                    = data.aws_ssm_parameter.ubuntu.value
  instance_type          = "t4g.micro"
  subnet_id              = aws_subnet.public.id
  vpc_security_group_ids = [aws_security_group.web.id]
  key_name               = aws_key_pair.me.key_name

  metadata_options {
    http_tokens = "required" # IMDSv2 only
  }

  lifecycle {
    ignore_changes = [ami] # a newer image must not replace the server by surprise
  }
}

output "ip" {
  value = aws_instance.web.public_ip
}
```

```bash
# no-run  (needs Terraform and an AWS account)
cd infra
terraform init
terraform fmt -check && terraform validate
terraform plan -var my_ip="$(curl -s https://checkip.amazonaws.com)/32" -out plan.bin
terraform apply plan.bin
```

### 2. Ansible

```yaml
# file: config/site.yml
- name: Web server
  hosts: web
  become: true
  tasks:
    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
        cache_valid_time: 3600

    - name: Site configuration
      ansible.builtin.copy:
        dest: /etc/nginx/sites-available/default
        mode: "0644"
        content: |
          server {
            listen 80 default_server;
            root /var/www/site;
            location /health { default_type text/plain; return 200 "ok\n"; }
          }
      notify: Reload nginx

    - name: Web folder
      ansible.builtin.file:
        path: /var/www/site
        state: directory
        mode: "0755"

    - name: Page
      ansible.builtin.copy:
        dest: /var/www/site/index.html
        mode: "0644"
        content: "<h1>Built from code</h1>\n"

    - name: Check the configuration
      ansible.builtin.command: nginx -t
      changed_when: false

    - name: nginx runs, also after a reboot
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true

  handlers:
    - name: Reload nginx
      ansible.builtin.service:
        name: nginx
        state: reloaded
```

```bash
# no-run  (needs Ansible and the server from step 1)
cd config
printf '[web]\n%s ansible_user=ubuntu\n' "$(terraform -chdir=../infra output -raw ip)" > inventory.ini
ansible web -i inventory.ini -m ansible.builtin.wait_for_connection
ansible-playbook -i inventory.ini site.yml
ansible-playbook -i inventory.ini site.yml        # again: the summary must say changed=0
curl "http://$(terraform -chdir=../infra output -raw ip)/health"
```

The **handler** runs only when the configuration changed. The second run with `changed=0` is the proof that your playbook is idempotent; put that output in the README.

### 3. Store the state safely

Terraform writes what it created into a **state file**. It can contain secrets, so it never goes to Git. For a team, keep it in an S3 bucket with versioning:

```hcl
# file: infra/backend.tf
terraform {
  backend "s3" {
    bucket       = "yourname-tf-state"
    key          = "server-from-code/terraform.tfstate"
    region       = "eu-central-1"
    use_lockfile = true # two people can't apply at the same time
  }
}
```

Many tutorials still create a DynamoDB table for the lock. The Terraform docs call that deprecated; `use_lockfile` replaces it.

`.gitignore`: `.terraform/`, `*.tfstate*`, `*.tfvars`, `plan.bin`. The file `.terraform.lock.hcl` **does** belong in Git.

### 4. Make drift, then repair it

1. In the console, open port 8080 in the security group by hand.
2. Run `terraform plan`. Terraform tracks separate rules as separate resources, so an extra rule made by hand may **not** appear. Now change the port 80 rule instead: the plan shows it, and `apply` puts it back.
3. Write down what you learned: Terraform only guards what is in its code.

### 5. Destroy

```bash
# no-run
terraform -chdir=infra destroy -var my_ip="203.0.113.1/32"
```

Then look at the EC2 page once more. Nothing with your project tag should be left.

## Make it better

- Close port 22 completely and use **SSM Session Manager**.
- Turn the network into a module, and create `dev` and `prod` from the same code.
- Run `terraform plan` in the pipeline for every pull request, and `apply` after the merge.
- Compare: what would be left of the Ansible part if the app were a container? (Almost nothing. Good thing to say in an interview.)

## What it proves

- You can read a plan and know what "forces replacement" means.
- You know the difference between creating and configuring.
- You think about state, locks, cost and clean-up.

---

← [Project 2: a tested image by CI](02-project-container-ci.md) | [Section overview](README.md) · [Quick view](notes.md) | [Project 4: Kubernetes with GitOps](04-project-kubernetes-gitops.md) →
