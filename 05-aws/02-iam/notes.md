# IAM: securing your account — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [IAM](01-iam.md) | Identities + policies; denied by default, explicit Deny always wins |
| 2 | [SAML and Identity Center](02-saml-and-identity-center.md) | One company login, temporary roles in every account |
| 3 | [IAM roles for EC2](03-iam-roles-for-ec2.md) | Instance profile = no keys on the server |
| 4 | [Denying access to EC2 and EBS](04-deny-access-ec2-ebs.md) | Guardrails by tag, Region and encryption; SCP for whole accounts |
| 5 | [MFA](05-mfa.md) | Passkeys first; a policy that blocks everything without MFA |

## Cheat sheet

```bash
# no-run  (templates)
aws sts get-caller-identity                                   # who am I?
aws iam create-role --role-name R --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name R --policy-arn ARN
aws iam put-role-policy --role-name R --policy-name P --policy-document file://p.json
aws sts assume-role --role-arn ARN --role-session-name NAME

aws iam create-instance-profile --instance-profile-name IP
aws iam add-role-to-instance-profile --instance-profile-name IP --role-name R
aws ec2 associate-iam-instance-profile --instance-id i-0abc --iam-instance-profile Name=IP

aws accessanalyzer validate-policy --policy-type IDENTITY_POLICY --policy-document file://p.json
aws iam simulate-custom-policy --policy-input-list file://p.json --action-names s3:GetObject
aws ec2 terminate-instances --dry-run --instance-ids i-0abc   # may I?
aws sts decode-authorization-message --encoded-message MSG

aws iam generate-credential-report                            # key age, MFA per user
aws iam list-mfa-devices --user-name U
```

## Which identity when

| Who needs access | Use |
|---|---|
| Staff, one or more accounts | **Identity Center** (from the company IdP) |
| Code on EC2 / ECS / Lambda | Instance profile / task role / execution role |
| GitHub Actions | Role through **OIDC**, limited to repo and branch |
| Another AWS account | Role with a trust policy; **external ID** for outside companies |
| Customers of your app | **Cognito**, not IAM |
| Old tool that needs keys | IAM user, tiny policy, rotated keys |

## Which policy when

| Goal | Policy |
|---|---|
| Give an identity permissions | Identity policy (customer managed) |
| Let another account read my bucket | Resource policy, plus their identity policy |
| Say who may use a role | **Trust policy** |
| Cap what a developer can give to new roles | **Permissions boundary** |
| Cap whole accounts | **SCP** (principals), **RCP** (resources) |
| Stop something for good | Explicit **Deny** |

## How AWS decides

```text
explicit Deny anywhere?  → denied
SCP / RCP allow?         → needed
identity OR resource Allow (same account), BOTH (cross-account)
boundary / session policy allow? → needed
```

## Traps to remember

- `s3:ListBucket` is on `bucket`; `s3:GetObject` is on `bucket/*`.
- `"Principal": {"AWS": "…:root"}` means the **account**, not the root user.
- **PassRole** on `*` = a way to become admin.
- A role session has only the role's permissions.
- Missing tag: `StringEquals` does **not** match, `StringNotEquals` **does**.
- If you deny delete by tag, also deny **changing the tag**.
- Deny without MFA needs **`BoolIfExists`**.
- SCPs don't limit the management account or service-linked roles, and give nothing.
- Old keys in environment variables win over the instance role.
- Passkeys can't be registered by CLI, and don't work with `--token-code`.
- IAM changes need some seconds to spread.

### One line to remember

**People federate, programs use roles, everyone has MFA, and a Deny beats every Allow.**

## Practice questions

**1. A user has `AmazonS3FullAccess`. The bucket policy denies `s3:DeleteObject` to everybody. Can the user delete an object?**

<details><summary>Answer</summary>

No. An explicit Deny in any policy wins over every Allow.

</details>

**2. What is the difference between a role's trust policy and its permission policy?**

<details><summary>Answer</summary>

The trust policy says **who may assume** the role (it has a `Principal`). The permission policy says **what the role can do** after that.

</details>

**3. An app on EC2 gets `AccessDenied`, although the instance role has the right policy. Name three things to check.**

<details><summary>Answer</summary>

1) `aws sts get-caller-identity`: old access keys in the environment may be used instead of the role. 2) A Deny somewhere else: bucket policy, SCP, boundary. 3) If the object is encrypted with a customer KMS key, the role needs `kms:Decrypt` and the key policy must allow it.

</details>

**4. Role in account A must read a bucket in account B. What do you need?**

<details><summary>Answer</summary>

Both sides: an identity policy on the role in A that allows `s3:GetObject`, and a bucket policy in B that allows that role. With a customer KMS key, also the key policy in B and `kms:Decrypt` in A.

</details>

**5. Your Deny rule says "deny terminate if `Environment` equals `prod`". An untagged production server is terminated. What went wrong?**

<details><summary>Answer</summary>

Without the tag, `StringEquals` does not match, so the Deny did not apply. Deny everything that is **not** `dev` with `StringNotEquals`, and require the tag when an instance is created.

</details>

**6. Why is an SCP stronger than a Deny policy in the account?**

<details><summary>Answer</summary>

An admin of the member account can detach an IAM policy, but can't change an SCP: it lives in the organization. It also limits the member account's root user.

</details>

**7. You used `"Bool": {"aws:MultiFactorAuthPresent": "false"}` in a Deny. A user with a leaked access key still gets in. Why?**

<details><summary>Answer</summary>

Calls with long-term access keys don't contain that key, so the condition is not met and the Deny does not apply. Use `BoolIfExists`.

</details>

**8. Why does a passkey protect against a fake AWS login page and an authenticator app doesn't?**

<details><summary>Answer</summary>

The passkey is tied to the real domain, so the browser won't use it on another one. A 6-digit code is just text: the fake page can send it to AWS at once.

</details>
