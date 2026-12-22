# Infrastructure as code — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [What is IaC](01-what-is-infrastructure-as-code.md) | Describe the wanted state in Git; a tool compares and fixes the difference |
| 2 | [Terraform basics](02-terraform-basics.md) | Providers, resources, variables; `init`, `plan`, `apply` |
| 3 | [State and modules](03-terraform-state-and-modules.md) | State links code to real objects; keep it in S3 with `use_lockfile` |
| 4 | [AWS project](04-terraform-aws-project.md) | EC2 + security group + IAM role, no SSH port |
| 5 | [Ansible](05-ansible.md) | YAML playbooks over SSH, no agent |
| 6 | [Chef vs Puppet](06-chef-vs-puppet.md) | Older agent-based tools; Ruby recipes vs Puppet manifests |
| 7 | [Choosing](07-choosing-a-tool.md) | Terraform creates, Ansible configures, Docker packages |

## Cheat sheet

```bash
# no-run  (templates)
terraform init                       # providers + backend
terraform fmt -check && terraform validate
terraform plan -out=tfplan
terraform apply tfplan
terraform apply -replace=aws_instance.web    # rebuild one thing
terraform plan -refresh-only         # look for drift
terraform state list
terraform output -raw url
terraform plan -generate-config-out=generated.tf   # with an import block
terraform init -migrate-state        # after changing the backend
terraform destroy

ansible -i inventory.yml all -m ansible.builtin.ping
ansible-playbook -i inventory.yml site.yml --check --diff
ansible-playbook -i inventory.yml site.yml --limit web1
ansible-vault edit group_vars/db/vault.yml
ansible-galaxy install -r requirements.yml
```

```hcl
terraform {
  backend "s3" {
    bucket       = "acme-terraform-state"
    key          = "shop/prod/terraform.tfstate"
    region       = "ap-south-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

## Plan symbols

| Symbol | Meaning |
|---|---|
| `+` | Create |
| `~` | Change in place |
| `-` | Destroy |
| `-/+` | Destroy, then create. Look for `forces replacement` |

## Which one when

| Need | Tool |
|---|---|
| Cloud resources, any cloud | Terraform / OpenTofu |
| AWS only, no state to manage | CloudFormation or CDK |
| Packages and files on servers | Ansible |
| Huge fleet that repairs itself | Puppet or Chef |
| Same VM image each time | Packer |
| Application | Dockerfile |

| | Terraform | Ansible | Chef | Puppet |
|---|---|---|---|---|
| Language | HCL | YAML | Ruby | Own language |
| State file | Yes | No | No (server has node data) | No (server has node data) |
| Agent | No | No | Yes | Yes |
| Model | You run it | Push | Pull | Pull |

## Traps to remember

- State holds **secrets in clear text**. `sensitive = true` hides only the screen output.
- `use_lockfile` is **off by default**. The DynamoDB lock is deprecated.
- Commit `.terraform.lock.hcl`; ignore `.terraform/` and `*.tfstate`.
- Renaming a resource = delete + create, unless you add a `moved` block.
- `count` with a list shifts when you remove an item. Use `for_each`.
- Ansible does not delete what you remove from the playbook. Write `state: absent`.
- `command` and `shell` tasks are not idempotent without `creates` or `changed_when`.
- Handlers run once, at the end, and only on change.
- Terraform is BSL since August 2023; OpenTofu is the open-source fork.

### One line to remember

**Write the wanted state, read the plan, let the tool fix the difference, and never fix it by hand.**

## Practice questions

**1. What does idempotent mean, and why does it matter here?**

<details><summary>Answer</summary>

Running it many times gives the same result as running it once. So you can run the tool on every deploy, after a failure, or on a schedule, without fear of duplicates.

</details>

**2. A teammate opened port 22 in the console on a Terraform-managed security group. What happens at the next apply?**

<details><summary>Answer</summary>

That is drift. If the group's rules are written as `ingress` blocks inside the group, Terraform sees the extra rule and plans to remove it. With separate rule resources, Terraform manages only the rules it created, so an **extra** rule made by hand is not noticed. A change to one of its own rules is noticed in both cases.

</details>

**3. Why keep state in S3 and not in Git?**

<details><summary>Answer</summary>

State has secrets in clear text, Git has no lock against two applies at once, and people forget to pull before they apply. S3 gives encryption, access control, versioning and, with `use_lockfile = true`, a lock.

</details>

**4. The plan shows `-/+` on `aws_db_instance.main`. What do you do?**

<details><summary>Answer</summary>

Stop. The database would be destroyed and created empty. Find the argument with `forces replacement`, and undo that change or plan a migration (snapshot, restore, switch). Protect it with `deletion_protection` and `prevent_destroy`.

</details>

**5. How do you bring a hand-made S3 bucket under Terraform?**

<details><summary>Answer</summary>

Write an `import` block with `to` and `id`, run `terraform plan -generate-config-out=generated.tf`, clean the generated code until the plan shows only the import, then apply.

</details>

**6. Terraform or Ansible?**

<details><summary>Answer</summary>

Different jobs. Terraform creates and deletes cloud objects and remembers them in state. Ansible changes what is inside servers, over SSH, without state. Many teams use both; teams with only containers often need just Terraform.

</details>

**7. What is the main difference between Ansible and Puppet or Chef?**

<details><summary>Answer</summary>

Ansible has no agent and pushes over SSH when you run it. Puppet and Chef have an agent on each server that pulls its configuration, by default every 30 minutes, and so repairs drift by itself.

</details>

**8. What is OpenTofu?**

<details><summary>Answer</summary>

The open-source (MPL 2.0) fork of Terraform under the Linux Foundation, made after HashiCorp changed the licence to BSL in 2023. The language is almost the same; the command is `tofu`.

</details>
