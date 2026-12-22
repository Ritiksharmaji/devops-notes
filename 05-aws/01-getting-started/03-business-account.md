# Setting up an AWS account for a business

> Part of **Getting started with AWS** (GeeksforGeeks AWS tutorial, section 1). Notes are in my own words.

## What is different for a company

A "Business" and a "Personal" account have the same features. The difference is how you run it: the account must **survive people leaving**, the bill must be **explained**, and one mistake must not reach **production**.

The answer is not one big account but **several accounts in one AWS Organization**.

## Sign up with company details

| Field | Use |
|---|---|
| Root email | A group address, such as `aws-root@example.com`, that two or three trusted people read. Never one person's mailbox |
| Phone | A company number |
| Account name | A pattern, such as `example-management`, `example-shop-prod` |
| Payment | Company card, or invoicing if AWS agrees |
| Tax | GST/VAT number, and PAN in India, under *Tax settings* |
| Sign-up type | **Advanced**. The new simple sign-up can't join an existing organization |

Whoever controls the root email can reset the root password, so protect that mailbox with MFA too.

## AWS Organizations

**AWS Organizations** groups many accounts under one **management account**. It has no charge of its own.

```text
Organization
└── Root
    ├── Management account          pays the bill; no workloads here
    ├── OU: Security
    │   ├── log-archive             CloudTrail and Config logs
    │   └── security-tools          GuardDuty, Security Hub
    ├── OU: Workloads
    │   ├── OU: Prod   → shop-prod
    │   └── OU: Dev    → shop-dev
    └── OU: Sandbox    → one per developer, low budget
```

| Term | Meaning |
|---|---|
| **Management account** | Creates the organization and pays for all. It can't be changed later |
| **Member account** | Any other account. Belongs to one organization at a time |
| **OU** (organizational unit) | A folder of accounts; can be nested up to five levels |
| **SCP** (service control policy) | The maximum permissions of member accounts. Gives nothing by itself |
| **RCP** (resource control policy) | The same idea for resources, for example "no bucket open to outsiders" |
| **Delegated administrator** | A member account allowed to run one service for the whole organization |
| **Consolidated billing** | One bill; volume discounts and Savings Plans can be shared |

**Why separate accounts and not just separate VPCs?** An account is the strongest wall AWS has. Permissions, quotas and costs all stop at its edge. A developer who deletes everything in `shop-dev` can't touch `shop-prod`.

**Why is the management account empty?** SCPs **do not apply** to it. Anything there is outside your guardrails.

### Create it with the CLI

Organizations is free, but creating accounts is a real change: practise only in an account you own.

```bash
aws organizations create-organization --feature-set ALL

ROOT_ID=$(aws organizations list-roots --query 'Roots[0].Id' --output text)
aws organizations enable-policy-type --root-id "$ROOT_ID" --policy-type SERVICE_CONTROL_POLICY

WORKLOADS_ID=$(aws organizations create-organizational-unit \
  --parent-id "$ROOT_ID" --name Workloads \
  --query 'OrganizationalUnit.Id' --output text)

# a new member account needs its own unused email address
aws organizations create-account \
  --account-name notes-shop-dev --email aws+shop-dev@example.com
aws organizations list-create-account-status --states IN_PROGRESS SUCCEEDED FAILED

aws organizations list-accounts --query 'Accounts[].{id:Id,name:Name}' --output table
```

`--feature-set ALL` is needed for SCPs. `CONSOLIDATED_BILLING` gives only the shared bill.

A new account starts directly under the root. Move it into its OU, so it gets the right SCPs:

```bash
# no-run  (needs the new account's id)
aws organizations move-account --account-id 111122223333 \
  --source-parent-id "$ROOT_ID" --destination-parent-id "$WORKLOADS_ID"
```

### Control Tower: the ready-made version

**AWS Control Tower** builds a multi-account base ("landing zone") for you: Organizations, a log account, an audit account, Identity Center and a set of rules called **controls**. Control Tower itself has no charge, but services it switches on, such as AWS Config and S3, are billed. Good for a real company; too much for one learner.

## People: IAM Identity Center

Do not make an IAM user in every account. **IAM Identity Center** gives each person **one sign-in** to all the accounts they need, with temporary credentials.

1. In the management account, open **IAM Identity Center** and enable the **organization instance**. Choose its Region with care.
2. Choose where users live: in Identity Center itself, or in Google Workspace, Entra ID, Okta and similar.
3. Create groups: `admins`, `developers`, `billing`.
4. Create **permission sets**: `AdministratorAccess`, `PowerUserAccess`, `Billing`.
5. Assign *group + permission set + account*.
6. Require MFA in *Settings → Authentication*.

Details are in [IAM](../02-iam/README.md).

## Billing set-up

- Root must once switch on *Account → IAM user and role access to Billing information*, or nobody else sees the billing pages, even with the right policy. Member accounts created inside the organization have it on already.
- Decide **tags** on day one, such as `Project`, `Environment`, `Owner`, and activate them as **cost allocation tags**. Tags do not work backwards for past costs by themselves.
- Make a **budget** for each account and one for the total.
- Turn on **Cost Anomaly Detection**.
- Set **alternate contacts** for billing, operations and security, so AWS mail reaches the right people:

```bash
aws account put-alternate-contact --alternate-contact-type SECURITY \
  --name "Security team" --title "Security" \
  --email-address security@example.com --phone-number "+91-00000-00000"
```

More in [Billing](../11-billing/README.md).

### Support plans in December 2026

| Plan | For |
|---|---|
| **Basic** | Everyone, included. Account and billing help, docs, core Trusted Advisor checks |
| **Business Support+** | AWS's minimum advice for production |
| **Enterprise Support** | Business-critical systems, with a named technical manager |
| **Unified Operations** | Mission-critical systems |

The old **Developer**, **Business** and **Enterprise On-Ramp** plans end on **1 January 2027**. Many tutorials still list them.

## First security steps, in order

1. **MFA on every root user**, with two devices kept by different people. Delete any root access keys.
2. **Central root access**: from the management account you can remove root passwords from member accounts completely.
3. **Identity Center** for people, **roles** for programs, no shared logins.
4. **CloudTrail** organization trail into the log account, so every API call is recorded.
5. **Block public access for S3** at account level, and **EBS encryption by default** in every Region you use.
6. **GuardDuty** to watch for attacks (billed after a trial).
7. **SCPs**: block unused Regions, block leaving the organization, protect the trail.

```bash
ACCOUNT_ID=111122223333     # yours: aws sts get-caller-identity --query Account --output text

aws iam get-account-summary --query 'SummaryMap.{rootMfa:AccountMFAEnabled,rootKeys:AccountAccessKeysPresent}'
aws s3control put-public-access-block --account-id "$ACCOUNT_ID" \
  --public-access-block-configuration BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
aws ec2 enable-ebs-encryption-by-default --region ap-south-1
aws ec2 modify-instance-metadata-defaults --http-tokens required --region ap-south-1
```

In the first answer you want `rootMfa` = 1 and `rootKeys` = 0.

An example SCP that stops member accounts from leaving or switching off the trail:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ProtectTheBasics",
      "Effect": "Deny",
      "Action": [
        "organizations:LeaveOrganization",
        "cloudtrail:StopLogging",
        "cloudtrail:DeleteTrail"
      ],
      "Resource": "*"
    }
  ]
}
```

Test an SCP on one sandbox OU before you attach it higher up. A wrong one can lock out whole teams.

## Common mistakes

- **The founder's private email as root.** When that person leaves, so does the account.
- **One account for dev, test and prod.**
- **Workloads in the management account.**
- **Sharing one IAM user in the team.** The log then can't tell who did what.
- **Tagging "later".** Old costs stay unexplained.

---

← [Free Tier account](02-free-tier-account.md) | [Section overview](README.md) · [Quick view](notes.md) | [Management Console](04-management-console.md) →
