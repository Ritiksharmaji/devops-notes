# Getting started with AWS — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Cloud and AWS basics](01-cloud-and-aws-basics.md) | Rent IT by use; Regions hold AZs; AWS secures the cloud, you secure what is in it |
| 2 | [Free Tier account](02-free-tier-account.md) | Credits up to 200 USD and a 6-month Free plan, not "12 months free" |
| 3 | [Business account](03-business-account.md) | Many accounts in one Organization, people through Identity Center |
| 4 | [Management Console](04-management-console.md) | Look here, change with code; check the Region first |
| 5 | [AWS CLI](05-aws-cli.md) | One command = one API call; sign in with temporary credentials |

## Cheat sheet

```bash
# no-run  (templates)
aws login --profile NAME                 # console credentials, CLI 2.32+
aws configure sso                        # Identity Center set-up
aws sso login --profile NAME
aws sts get-caller-identity              # who am I?
export AWS_PROFILE=NAME AWS_REGION=ap-south-1 AWS_PAGER=""
aws configure list                       # which settings are used

aws freetier get-account-plan-state --region us-east-1
aws organizations list-accounts
aws ec2 describe-regions --query 'Regions[].RegionName' --output text

aws SERVICE COMMAND --query 'A[].{x:Y}' --output table
ID=$(aws ... --query Id --output text)   # id into a variable
aws ec2 wait instance-running --instance-ids ID
aws ec2 run-instances --dry-run ...      # permission check only
aws s3 sync DIR s3://BUCKET --dryrun
```

## Which one when

| Need | Use |
|---|---|
| Survive a data centre failure | Two or more **AZs** |
| Survive the loss of a Region, or be near far-away users | Two or more **Regions** |
| Fast static files worldwide | **Edge locations** (CloudFront) |
| Separate prod and dev | Separate **accounts** |
| Limit what whole accounts can do | **SCP** |
| A person signs in | **Identity Center** (or `aws login`) |
| A program calls AWS | An IAM **role** |
| A quick command, nothing installed | **CloudShell** |

## Free plan or Paid plan

| | Free | Paid |
|---|---|---|
| Credits for new customers | 100 USD + up to 100 | Same |
| Charged? | No | Beyond the credits |
| Ends | 6 months or credits used up | No |
| Services | Selected | All |
| Change | To Paid, any time | Never back to Free |

## Who secures what

| AWS | You |
|---|---|
| Buildings, hardware, host software | Data, users, permissions |
| Managed services' own patches | Guest OS patches on EC2 |
| The network backbone | Security groups, public access settings |

## Traps to remember

- "12 months of free `t2.micro`" is **old**.
- When a Free plan ends, the account **closes**; 90 days to upgrade and save the data.
- Joining an Organization turns a Free plan into Paid.
- SCPs do **not** limit the management account, and they never **give** permissions.
- Resources "missing"? Wrong **Region**.
- AZ letters can differ between accounts; AZ **IDs** don't.
- A **stopped** instance still costs money for its disk.
- `pip install awscli` gives the old v1.
- Environment variables beat your profile.
- `aws s3 sync --delete` in the wrong direction deletes your files.
- Developer, Business and Enterprise On-Ramp support end on 1 January 2027.

### One line to remember

**Protect root with MFA, work with temporary credentials, set a budget first, and delete every lab.**

## Practice questions

**1. What is the difference between a Region and an Availability Zone?**

<details><summary>Answer</summary>

A Region is a geographic area. An AZ is one or more separate data centres inside it, with its own power and network. Use several AZs for high availability, and several Regions for disaster recovery or far-away users.

</details>

**2. You run PostgreSQL on EC2. Your friend uses RDS. Who patches the operating system in each case?**

<details><summary>Answer</summary>

On EC2: you. On RDS: AWS, in your maintenance window. In both cases you own the data, the users and the network rules.

</details>

**3. A new customer signs up today and picks the Free plan. What do they get, and what happens after 6 months?**

<details><summary>Answer</summary>

100 USD of credits, up to 100 USD more for activities, always-free allowances, and only selected services. After 6 months, or when the credits run out, the account closes. AWS keeps the content for 90 days, in which they can upgrade to Paid.

</details>

**4. Why should the management account of an Organization hold no workloads?**

<details><summary>Answer</summary>

SCPs do not apply to it, so your guardrails do not protect it. It also controls billing and all other accounts, so as few people and programs as possible should touch it.

</details>

**5. Why is `aws login` better than an access key in `~/.aws/credentials`?**

<details><summary>Answer</summary>

It gives temporary credentials that expire (12 hours at most) and uses your console sign-in, including MFA. An access key works until someone deletes it, so a leak can be used for months.

</details>

**6. `--filters` or `--query`: which one makes a slow command faster?**

<details><summary>Answer</summary>

`--filters`, because AWS returns fewer results. `--query` runs on your machine after everything is downloaded.

</details>

**7. `aws ec2 run-instances --dry-run` returns an error called `DryRunOperation`. Is that bad?**

<details><summary>Answer</summary>

No. It means the request would have worked and you have permission. `UnauthorizedOperation` would mean you don't.

</details>

**8. A teammate can't see any EC2 instances, but you can. Same account. First two checks?**

<details><summary>Answer</summary>

The Region selected in the console, then their identity and permissions (`aws sts get-caller-identity`).

</details>
