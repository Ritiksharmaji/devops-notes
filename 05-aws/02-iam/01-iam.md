# IAM: users, groups, roles and policies

> Part of **IAM: securing your account** (GeeksforGeeks AWS tutorial, section 2). Notes are in my own words.

> IAM has no charge, so this lab costs nothing. It does create a real user and role; clean-up is at the end.

## What it is

**IAM** (Identity and Access Management) answers two questions for **every** AWS API call:

1. **Authentication**: who are you?
2. **Authorization**: may you do this action, on this resource, under these conditions?

It is a **global** service. Users and roles are not tied to a Region.

## The parts

| Part | What it is | Credentials | Use it for |
|---|---|---|---|
| **Root user** | The owner of the account | Email + password + MFA | A few owner tasks only |
| **IAM user** | A long-lived identity in one account | Password and/or access keys, **permanent** | Old tools that can't use roles |
| **Group** | A set of IAM users | None; can't sign in | Giving the same policies to many users |
| **Role** | An identity that is **assumed** for a time | **Temporary**, from STS | EC2, Lambda, CI, other accounts, people through Identity Center |
| **Policy** | A JSON document with permissions | – | Attached to the identities above, or to a resource |

A group can't contain another group, and a role can't be in a group.

**User or role?** A user *is* somebody. A role is a *hat*: whoever is trusted puts it on, works, and takes it off. AWS's advice today: **people sign in through federation, programs use roles, and IAM users are the exception.**

> Accounts made with AWS's new 2026 sign-up go further: IAM users there can't sign in to the console at all. They also have **role manager** on, which creates service roles for you.

## A policy, line by line

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadReports",
      "Effect": "Allow",
      "Action": ["s3:GetObject"],
      "Resource": "arn:aws:s3:::notes-reports/*",
      "Condition": { "Bool": { "aws:SecureTransport": "true" } }
    },
    {
      "Sid": "ListReports",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::notes-reports"
    }
  ]
}
```

| Element | Meaning |
|---|---|
| `Version` | The policy **language** version. Always `2012-10-17`; not today's date |
| `Sid` | A label for people. Optional |
| `Effect` | `Allow` or `Deny` |
| `Action` / `NotAction` | `service:Operation`; wildcards work, `s3:Get*` |
| `Resource` | ARNs. Bucket and objects are **different** ARNs: `bucket` and `bucket/*` |
| `Principal` | **Who**. Only in resource policies and trust policies |
| `Condition` | When the statement counts: tag, IP, Region, MFA, time… |

`NotAction` with `Allow` is dangerous: "allow everything except these" also covers every service AWS adds next year. Use it with `Deny`.

### Types of policy

| Type | Attached to | Gives permission? |
|---|---|---|
| **Identity policy** | User, group, role | Yes |
| **Resource policy** | S3 bucket, SQS queue, KMS key, Lambda… | Yes, also to other accounts |
| **Trust policy** | A role | Says **who may assume** the role |
| **Permissions boundary** | User or role | No, only a maximum |
| **SCP / RCP** | Organization, OU, account | No, only a maximum |
| **Session policy** | One temporary session | No, only a maximum |

An identity policy can be **AWS managed** (made by AWS, often wide), **customer managed** (yours, reusable, with versions) or **inline** (glued to one identity, deleted with it). Prefer customer managed.

## How AWS decides

```text
request
  │
  ├─ any matching explicit Deny, in any policy? ── yes ──► DENIED (final)
  │
  ├─ do RCP and SCP allow it?  (if they exist) ─── no ───► denied
  │
  ├─ does an identity or resource policy allow it? no ───► denied
  │
  ├─ boundary and session policy allow it too? ─── no ───► denied
  │
  └──────────────────────────────────────────────────────► ALLOWED
```

Three sentences to remember:

1. Everything is denied by default (**implicit deny**).
2. You need an **Allow**.
3. An **explicit Deny always wins**.

**Same account:** an Allow in the identity policy *or* the resource policy is normally enough. KMS keys and role trust policies are special: they must allow it themselves.

**Different accounts:** you need an Allow on **both** sides.

(The real order has more special cases for resource policies. The three sentences are right for daily work and for interviews.)

## Roles and STS

A role has two kinds of policy:

- **Trust policy**: who may put on the hat.
- **Permission policies**: what the hat allows.

```text
Lambda / EC2 / a user in account B
        │  sts:AssumeRole     (trust policy checked)
        ▼
       STS ──► access key + secret + SESSION TOKEN, valid for a limited time
        │
        ▼
   calls AWS as arn:aws:sts::111122223333:assumed-role/notes-reader/session-name
```

- A session lasts 1 hour by default. The role can allow up to 12 hours.
- **Role chaining** (a role assuming a role) is limited to 1 hour.
- While you use a role you have **only** the role's permissions, not your own added.
- To give a service a role, you need **`iam:PassRole`** on it. Without that check, anyone who can create a Lambda function could give it an admin role.

**Confused deputy:** when an outside company assumes a role in your account, put an **external ID** in the trust policy, so that another customer of theirs can't point them at your role. For AWS services use `aws:SourceArn` or `aws:SourceAccount`.

## Hands-on

### A group and a user

Learn this once, even if you use Identity Center later.

```bash
ACCOUNT_ID=111122223333        # yours: aws sts get-caller-identity --query Account --output text

aws iam create-group --group-name notes-developers
aws iam attach-group-policy --group-name notes-developers \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess

aws iam create-user --user-name notes-asha --tags Key=Project,Value=notes
aws iam add-user-to-group --user-name notes-asha --group-name notes-developers
```

The policy is on the **group**, so the next developer needs no new policy. This user has no password and no keys, so nobody can sign in with it yet.

### Your own policy, with a check

```bash
cat > notes-reports-read.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "ListReports", "Effect": "Allow",
      "Action": "s3:ListBucket", "Resource": "arn:aws:s3:::notes-reports" },
    { "Sid": "ReadReports", "Effect": "Allow",
      "Action": "s3:GetObject", "Resource": "arn:aws:s3:::notes-reports/*" }
  ]
}
EOF

# finds errors and risky parts
aws accessanalyzer validate-policy --policy-type IDENTITY_POLICY \
  --policy-document file://notes-reports-read.json

# "would this be allowed?" without touching S3
aws iam simulate-custom-policy --policy-input-list file://notes-reports-read.json \
  --action-names s3:GetObject s3:DeleteObject \
  --resource-arns arn:aws:s3:::notes-reports/2026/december.csv \
  --query 'EvaluationResults[].{action:EvalActionName,decision:EvalDecision}' --output table

POLICY_ARN=$(aws iam create-policy --policy-name notes-reports-read \
  --policy-document file://notes-reports-read.json --query Policy.Arn --output text)
```

Expected decisions: `s3:GetObject` → `allowed`, `s3:DeleteObject` → `implicitDeny`.

### A role that people in this account can assume

```bash
cat > trust.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::$ACCOUNT_ID:root" },
      "Action": "sts:AssumeRole",
      "Condition": { "Bool": { "aws:MultiFactorAuthPresent": "true" } }
    }
  ]
}
EOF

aws iam create-role --role-name notes-reports-reader \
  --assume-role-policy-document file://trust.json --max-session-duration 3600
aws iam attach-role-policy --role-name notes-reports-reader --policy-arn "$POLICY_ARN"

aws sts assume-role --role-arn "arn:aws:iam::$ACCOUNT_ID:role/notes-reports-reader" \
  --role-session-name asha-reads-reports
```

`:root` here does **not** mean the root user. It means "this account": any identity in it that also has `sts:AssumeRole` for this role, and that signed in with MFA.

**Console path:** *IAM → Roles → Create role → Trusted entity → Permissions → Name*.

## Least privilege in practice

You rarely guess the perfect policy. A workable way:

1. Start in a **dev** account with a managed policy that fits.
2. Let the app run through all its functions.
3. *IAM → Roles → (role) → Generate policy*: **Access Analyzer** reads up to 90 days of CloudTrail and writes a policy template from what was really used.
4. Tighten `Resource`, add conditions, test, use it in production.
5. Look at **Last accessed** every few months and remove what nobody uses.

**ABAC** (permissions by tag) saves policies when teams grow: "allow if the resource's `Project` tag equals your own `Project` tag", with `aws:ResourceTag/Project` and `${aws:PrincipalTag/Project}`.

## If you must have access keys

- At most two per user, so you can rotate: create new → change the app → **deactivate** old → wait → delete.
- Never in code, Git, a Docker image, or a chat.
- Find old ones:

```bash
aws iam generate-credential-report
aws iam get-credential-report --query Content --output text > report.b64
```

The report (base64 CSV) lists every user, key age, last use and MFA state.

**A key leaked?** Deactivate it at once, look in CloudTrail for what it did, delete anything it created (check **all** Regions), then rotate other secrets it could read. Deleting the Git commit does not help.

## Limits worth knowing

| Limit | Default |
|---|---|
| Managed policies on a user / group / role | 10 / 10 / 20 |
| Size of a managed policy | 6,144 characters (spaces not counted) |
| Roles per account | 1,000 |
| Role session | Up to 12 hours |

## Common mistakes

- `"Action": "*", "Resource": "*"` "for now".
- Policy on `arn:aws:s3:::bucket` but not on `bucket/*`: listing works, reading fails.
- Confusing the **trust** policy with the **permission** policy.
- One role for all Lambda functions.
- Looking only at the identity policy when access is denied. The reason may be an SCP, a boundary, the bucket policy or the KMS key policy.
- Expecting changes at the same second. IAM is **eventually consistent**; wait a little and retry.

## Clean up

```bash
aws iam detach-role-policy --role-name notes-reports-reader --policy-arn "$POLICY_ARN"
aws iam delete-role --role-name notes-reports-reader
aws iam delete-policy --policy-arn "$POLICY_ARN"

aws iam remove-user-from-group --user-name notes-asha --group-name notes-developers
aws iam delete-user --user-name notes-asha
aws iam detach-group-policy --group-name notes-developers \
  --policy-arn arn:aws:iam::aws:policy/ReadOnlyAccess
aws iam delete-group --group-name notes-developers
rm notes-reports-read.json trust.json report.b64
```

IAM refuses to delete something that still has policies or members, so the order matters.

---

[Section overview](README.md) · [Quick view](notes.md) | [SAML and Identity Center](02-saml-and-identity-center.md) →
