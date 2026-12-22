# AWS Management Console

> Part of **Getting started with AWS** (GeeksforGeeks AWS tutorial, section 1). Notes are in my own words.

## What it is

The **AWS Management Console** is the website for using AWS: [console.aws.amazon.com](https://console.aws.amazon.com/). Each service has its own pages, and the console joins them with one top bar. The console itself is free; you pay for what you create in it.

| Use the console for | Use the CLI or code for |
|---|---|
| Learning a new service | Anything you will do twice |
| Looking at graphs, logs, bills | Production changes |
| One quick check | Changes that need review and history |

A good habit: **look in the console, change with code.** Hand-made changes ("ClickOps") are hard to repeat and nobody knows later why they were made.

## Ways to sign in

| Way | Page | When |
|---|---|---|
| **IAM Identity Center** | Your access portal, `https://<your-name>.awsapps.com/start` | **Normal way** for people |
| **AWS Builder ID** | The same sign-in page, with Google, GitHub and others | Accounts made with the new 2026 sign-up |
| **Federation (SAML)** | Your company's login portal | Companies that connect their login system straight to IAM |
| **IAM user** | `https://<account-id>.signin.aws.amazon.com/console` | Small or old set-ups; always with MFA |
| **Root user** | Sign-in page, "Root user" | Only for tasks that need root |

Tasks that really need root are few: closing a standalone account, changing its root email, switching on IAM access to billing, and fixing an S3 bucket policy that locked everyone out.

**Session length:** in Identity Center it is set on the permission set, 1 hour by default and at most 12.

## A tour of the top bar

```text
[Services] [Search ____________] [CloudShell] [Bell] [?] [Settings] [Region v] [Account v]
```

| Part | What to know |
|---|---|
| **Search** (`Option+S` / `Alt+S`) | Finds services, features and docs. Faster than the menu |
| **Services and favourites** | Star the services you use |
| **CloudShell** | A terminal in the browser, already signed in as you |
| **Notifications** | AWS health events and your alerts |
| **Settings** | Language, default Region, light or dark |
| **Region** | **Check this first when something is "missing"** |
| **Account menu** | Account id, billing, security credentials, switch role, sign out |

Global services such as IAM and CloudFront show "Global" instead of a Region.

## Console home

The home page is made of **widgets** you can add and move: recently visited, cost and usage, AWS Health, Explore AWS (the activities that earn credits), and **myApplications**, which shows cost, health and security for one application.

There is also an **AI assistant** in the console. You can ask it, for example, "why did my cost go up in November". Check what it says before you act on it, like any other answer from AI.

## CloudShell

**CloudShell** is the quickest way to run an AWS command: nothing to install and no keys to store. It uses the permissions of your console session.

| Fact | Value |
|---|---|
| Price | Free; you pay for the resources you create |
| System | Amazon Linux 2023, 1 vCPU, with the AWS CLI, Python, Node.js, git and `jq` |
| Storage | 1 GB in your home folder **per Region**, deleted after 120 days without use |
| Idle time | Stops after about 20–30 minutes without typing |
| Longest session | About 12 hours |
| Network | Can go out to the internet; nobody can connect in |

Software you install outside the home folder is gone in the next session. Do not use it for long jobs.

```bash
aws sts get-caller-identity
aws ec2 describe-regions --query 'Regions[].RegionName' --output text
```

## Working with several accounts

- **Multi-session support**: be signed in to up to five identities in one browser, each in its own tab. Turn it on in the account menu.
- **Switch role**: from the account menu, enter an account id and role name. AWS shows that role's name and a colour you choose.
- **Account colour**: make production **red**. It is a cheap way to avoid a costly click.

## Features that help you learn

- **Tag Editor / Resource Explorer**: find resources of many types and Regions. Useful for "what did I forget to delete?"
- **Console-to-Code**: records your actions in supported consoles (such as EC2) and helps to produce CLI, CloudFormation or CDK code. Review the code before you use it.
- **CloudTrail → Event history**: shows the last 90 days of management events, so you can see which API calls your clicks made.

Find tagged resources in one Region from the CLI:

```bash
aws resourcegroupstaggingapi get-resources --region ap-south-1 \
  --tag-filters Key=Project,Values=notes \
  --query 'ResourceTagMappingList[].ResourceARN' --output table
```

It lists only resources that are, or were, tagged. An untagged forgotten volume will not appear.

## Common mistakes

- **Wrong Region selected.** The first thing to check.
- **Staying signed in on a shared computer.** Closing the tab is not signing out.
- **Changing by hand what Terraform or CloudFormation manages.** The next deploy may undo it. This is called **drift**.
- **Clicking a sign-in link from an email.** Type the address or use a bookmark. Fake AWS sign-in pages exist; passkeys protect you because they only work on the real site.

---

← [Business account](03-business-account.md) | [Section overview](README.md) · [Quick view](notes.md) | [AWS CLI](05-aws-cli.md) →
