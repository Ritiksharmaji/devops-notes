# Denying access to EC2 and EBS with policies

> Part of **IAM: securing your account** (GeeksforGeeks AWS tutorial, section 2). Notes are in my own words.

> The lab uses only IAM and the policy simulator, so it costs nothing and touches no real instance.

## Why "deny" when everything is denied already?

Without an Allow, a request is refused anyway. That is an **implicit** deny. An **explicit** deny (`"Effect": "Deny"`) is stronger:

| | Implicit deny | Explicit deny |
|---|---|---|
| Comes from | No matching Allow | A statement you wrote |
| Can another policy open it again? | Yes, any Allow | **No, never** |
| Use | Normal least privilege | A **guardrail** that must hold, whatever else is attached |

Example: the team has `PowerUserAccess`. You don't want to rewrite that big policy. You add one small policy that says "but never delete production".

## The plan

People may work with EC2 and EBS, but:

1. nobody stops, terminates or deletes anything tagged `Environment=prod`,
2. nobody changes that tag to get around rule 1,
3. no unencrypted volumes,
4. nothing outside our Region.

## Tags as the switch

A tag alone protects nothing. A **condition** reads it:

| Condition key | Checks |
|---|---|
| `aws:ResourceTag/Environment` | The tag **already on** the resource |
| `aws:RequestTag/Environment` | The tag **being sent** in this request |
| `aws:TagKeys` | Which tag keys the request touches |
| `aws:PrincipalTag/Team` | A tag on the caller |
| `ec2:Encrypted`, `ec2:VolumeSize`, `ec2:VolumeType`, `ec2:InstanceType` | Properties of the EC2 or EBS resource |
| `aws:RequestedRegion` | The Region the call goes to |

Tag values are **case sensitive**: `prod`, `Prod` and `production` are three different things. Agree on one, and enforce it.

## The policy

```bash
cat > notes-guardrails.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "KeepProdAlive",
      "Effect": "Deny",
      "Action": [
        "ec2:StopInstances",
        "ec2:RebootInstances",
        "ec2:TerminateInstances",
        "ec2:DetachVolume",
        "ec2:DeleteVolume",
        "ec2:DeleteSnapshot"
      ],
      "Resource": "*",
      "Condition": { "StringEquals": { "aws:ResourceTag/Environment": "prod" } }
    },
    {
      "Sid": "KeepTheProdTag",
      "Effect": "Deny",
      "Action": ["ec2:CreateTags", "ec2:DeleteTags"],
      "Resource": "*",
      "Condition": {
        "StringEquals": { "aws:ResourceTag/Environment": "prod" },
        "ForAnyValue:StringEquals": { "aws:TagKeys": "Environment" }
      }
    },
    {
      "Sid": "OnlyEncryptedVolumes",
      "Effect": "Deny",
      "Action": ["ec2:CreateVolume", "ec2:RunInstances"],
      "Resource": "arn:aws:ec2:*:*:volume/*",
      "Condition": { "Bool": { "ec2:Encrypted": "false" } }
    },
    {
      "Sid": "OnlyMumbai",
      "Effect": "Deny",
      "Action": "ec2:*",
      "Resource": "*",
      "Condition": { "StringNotEquals": { "aws:RequestedRegion": "ap-south-1" } }
    }
  ]
}
EOF
aws accessanalyzer validate-policy --policy-type IDENTITY_POLICY \
  --policy-document file://notes-guardrails.json --query 'findings[].issueCode'
```

Read it part by part:

- **KeepProdAlive** covers EC2 *and* EBS actions. Terminating an instance may delete its disk, and deleting the volume or snapshot loses the data directly, so protect all three.
- **KeepTheProdTag** closes the hole that most examples leave open: change `prod` to `dev`, then delete.
- **OnlyEncryptedVolumes** also names `RunInstances`, because launching an instance creates volumes too. The `Resource` limits the check to the volume part of the launch.
- **OnlyMumbai** denies only EC2. For all services see below.
- There is **no Allow** here. Alone, this policy gives nothing.

## Test it before you attach it

The simulator answers without touching any resource. We add an "allow all EC2" policy, to see that Deny wins over it.

```bash
cat > allow-ec2.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [ { "Effect": "Allow", "Action": "ec2:*", "Resource": "*" } ]
}
EOF

simulate() {   # usage: simulate <tag value>
  aws iam simulate-custom-policy \
    --policy-input-list file://allow-ec2.json file://notes-guardrails.json \
    --action-names ec2:TerminateInstances ec2:StartInstances \
    --resource-arns arn:aws:ec2:ap-south-1:111122223333:instance/i-0123456789abcdef0 \
    --context-entries \
      "ContextKeyName=aws:ResourceTag/Environment,ContextKeyValues=$1,ContextKeyType=string" \
      "ContextKeyName=aws:RequestedRegion,ContextKeyValues=ap-south-1,ContextKeyType=string" \
    --query 'EvaluationResults[].{action:EvalActionName,decision:EvalDecision}' --output table
}

simulate prod
simulate dev
```

What you should see:

| | `prod` | `dev` |
|---|---|---|
| `ec2:TerminateInstances` | `explicitDeny` | `allowed` |
| `ec2:StartInstances` | `allowed` | `allowed` |

## Attach it

```bash
POLICY_ARN=$(aws iam create-policy --policy-name notes-ec2-guardrails \
  --policy-document file://notes-guardrails.json --query Policy.Arn --output text)

aws iam create-group --group-name notes-ops
aws iam attach-group-policy --group-name notes-ops \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2FullAccess
aws iam attach-group-policy --group-name notes-ops --policy-arn "$POLICY_ARN"
```

For people from Identity Center, put the same JSON in the **permission set** as an inline policy.

**Console path:** *IAM → Policies → Create policy → JSON*, then *User groups → (group) → Permissions → Add*.

### Real test, still safe

`--dry-run` asks EC2 "may I?" and does nothing else:

```bash
aws ec2 terminate-instances --dry-run --instance-ids i-0123456789abcdef0
```

- `DryRunOperation` = you may.
- `UnauthorizedOperation` = you may not. The text says if an explicit deny was the reason. If there is an encoded part, read it with `aws sts decode-authorization-message --encoded-message …`.

## What happens when the tag is missing?

This decides whether your guardrail is tight or full of holes.

| Condition | Resource has **no** `Environment` tag | Result |
|---|---|---|
| Deny if `StringEquals … prod` | No match | Not denied. A forgotten tag means **no protection** |
| Deny if `StringNotEquals … dev` | Counts as a match | Denied. Everything not marked `dev` is protected |

The second form is safer for production accounts. Then make the tag **required at creation**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "TagWhenYouLaunch",
      "Effect": "Deny",
      "Action": "ec2:RunInstances",
      "Resource": [
        "arn:aws:ec2:*:*:instance/*",
        "arn:aws:ec2:*:*:volume/*"
      ],
      "Condition": { "Null": { "aws:RequestTag/Environment": "true" } }
    }
  ]
}
```

`"Null": {… "true"}` means "the key is not there".

Not every EC2 action can check tags. `ec2:Describe*` can't: a person can list all instances or none. Look in the **Service Authorization Reference** to see which condition keys an action supports.

## Region lock for all services

`NotAction` with `Deny` means "deny everything except these". The list holds **global** services, whose calls go to a fixed Region such as `us-east-1`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "OnlyOurRegions",
      "Effect": "Deny",
      "NotAction": [
        "iam:*", "sts:*", "organizations:*", "account:*",
        "cloudfront:*", "route53:*", "support:*",
        "budgets:*", "ce:*", "health:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": { "aws:RequestedRegion": ["ap-south-1", "ap-south-2"] }
      }
    }
  ]
}
```

Without the exceptions you would block IAM and billing for yourself. Add other global services that you use.

## SCPs: the same guardrail for whole accounts

An IAM policy can be removed by an admin of the account. A **service control policy** sits above the account, in AWS Organizations, so its admins can't touch it.

| | IAM Deny policy | SCP |
|---|---|---|
| Attached to | User, group, role | Root, OU or account |
| Limits an account admin? | Only until they detach it | **Yes**, and the member account's root user |
| Limits the management account? | Yes | **No** |
| Limits service-linked roles? | – | No |
| Gives permissions? | It can hold Allows | Never |
| Size | 6,144 characters | 10,240 characters |

The JSON is nearly the same, so `OnlyOurRegions` works as an SCP. Keep the default `FullAWSAccess` SCP attached, and add your Deny next to it:

```bash
# no-run  (management account only; test on a sandbox OU first)
SCP_ID=$(aws organizations create-policy --type SERVICE_CONTROL_POLICY \
  --name notes-regions --description "Only Indian Regions" \
  --content file://only-our-regions.json --query Policy.PolicySummary.Id --output text)
aws organizations attach-policy --policy-id "$SCP_ID" --target-id ou-ab12-sandbox1
```

## Other locks for EC2 and EBS

A policy limits *people*. These also help against accidents:

- **Termination protection** (`--disable-api-termination`) and **stop protection** on the instance.
- `DeleteOnTermination=false` on a data volume.
- **EBS encryption by default** per Region, so rule 3 is nearly never needed.
- **Recycle Bin** rules and **snapshot lock** for snapshots.
- **AWS Backup** copies in another account.

## Common mistakes

- **Denying delete but not re-tagging.**
- **`Allow` with a condition where you meant `Deny`.** Another policy may still allow it without the condition.
- **`Prod` and `prod`.**
- **Protecting the instance but not the volume.**
- **Testing as root.** IAM policies don't limit the root user of your account, so everything looks allowed.
- **Denying yourself.** Keep one admin role outside the rule, and test first.

## Clean up

```bash
aws iam detach-group-policy --group-name notes-ops --policy-arn "$POLICY_ARN"
aws iam detach-group-policy --group-name notes-ops \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2FullAccess
aws iam delete-group --group-name notes-ops
aws iam delete-policy --policy-arn "$POLICY_ARN"
rm notes-guardrails.json allow-ec2.json
```

---

← [IAM roles for EC2](03-iam-roles-for-ec2.md) | [Section overview](README.md) · [Quick view](notes.md) | [MFA](05-mfa.md) →
