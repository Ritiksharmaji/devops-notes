# SAML federation and IAM Identity Center

> Part of **IAM: securing your account** (GeeksforGeeks AWS tutorial, section 2). Notes are in my own words.

> Both ways are free of charge. Identity Center needs an AWS Organization to give access to accounts, and joining one turns a Free plan account into a Paid one.

## The problem

A company has 200 people with one work login each (Google Workspace, Microsoft Entra ID, Okta). Making 200 IAM users means 200 more passwords, and when someone leaves, one more place to forget.

**Federation** solves it: AWS **trusts** the company's login system. People use one login, and AWS gives them **temporary** credentials.

## SAML in simple words

**SAML 2.0** is an XML standard for **single sign-on** (SSO).

| Word | Meaning | Example |
|---|---|---|
| **IdP** (identity provider) | Knows the users and checks the password and MFA | Okta, Entra ID, Google |
| **SP** (service provider) | The app the user wants | AWS |
| **Assertion** | A signed XML note: "this is Asha, she is in group developers" | – |
| **Metadata** | XML with URLs and certificates, swapped once to create the trust | – |
| **ACS URL** | Where the browser delivers the assertion | An AWS sign-in address |

```text
 1. Asha opens the company portal and clicks "AWS"
 2. IdP checks password + MFA
 3. IdP sends a SIGNED assertion to the browser
 4. Browser posts it to AWS
 5. AWS checks signature, audience and time, then calls STS
 6. Asha is in the console, with a role's temporary credentials

 Asha ──► IdP ──(assertion)──► browser ──► AWS sign-in ──► STS ──► role session
```

AWS never sees the password. The signature proves that the note came from the IdP and was not changed.

This is **IdP-initiated** login (start at the portal). In **SP-initiated** login the user starts at the app, which sends them to the IdP first.

### What the receiver must check

These are the classic SAML security holes, useful for interviews:

| Check | Attack it stops |
|---|---|
| The signature covers the part you read | Changed or wrapped XML |
| `Audience` is me | An assertion made for another app |
| Short validity time, and each id used once | **Replay** of a stolen assertion |
| Safe XML parser | Entity attacks, comment tricks in the user name |

With AWS as the receiver, AWS does this. If you write your own SP, use a well-known library.

### SAML, OIDC, OAuth

| | SAML 2.0 | OpenID Connect | OAuth 2.0 |
|---|---|---|---|
| Question | Who is the user? | Who is the user? | May this app use that API? |
| Format | XML | JSON (JWT) | Access token |
| Typical use | Company SSO | Web and mobile apps, CI systems | API access between apps |
| On AWS | Identity Center, IAM SAML provider | IAM OIDC provider, Cognito | Cognito, API Gateway |

## Ways to connect people to AWS

| | **Identity Center + permission sets** | **Identity Center + account access manager** | **IAM SAML provider** |
|---|---|---|---|
| Where set up | Once, for all accounts | Once, for all accounts | In **every** account |
| Roles | Made for you | You make your own IAM roles | You make your own IAM roles |
| CLI sign-in | `aws sso login` | `aws login` | `aws login`, or a helper tool |
| Choose it when | **Default choice** | Permission sets are not flexible enough | One account, or an existing set-up |

**Account access manager** is a newer IAM feature. It maps Identity Center users and groups to IAM roles that you already have.

## IAM Identity Center

**IAM Identity Center** (called *AWS SSO* until 2022) is one front door for people.

```text
 Users and groups                Permission sets           Accounts
 (own directory, or       ×      ReadOnly          ×       shop-dev
  Okta / Entra / Google)         PowerUser                 shop-prod
                                 Admin

 Assignment = group "developers" + PowerUser + shop-dev
```

- A **permission set** is a template of policies. Identity Center turns it into an IAM role named `AWSReservedSSO_…` in each assigned account.
- Session time: 1 hour by default, 12 hours at most.
- Users open the **access portal**, see their accounts and choose one.
- **SCIM** copies users and groups from the IdP automatically. When HR disables a person there, access to AWS ends too.

| Instance type | Can give access to AWS accounts? |
|---|---|
| **Organization instance** (in the management account) | Yes. Use this one |
| **Account instance** (one account) | No, only to some AWS applications |

### Set it up

Console: *IAM Identity Center → Enable*, then *Settings → Identity source*, *Users/Groups*, *Permission sets*, *AWS accounts → Assign users*.

By CLI, after it is enabled:

```bash
ACCOUNT_ID=111122223333
INSTANCE_ARN=$(aws sso-admin list-instances --query 'Instances[0].InstanceArn' --output text)
STORE_ID=$(aws sso-admin list-instances --query 'Instances[0].IdentityStoreId' --output text)
echo "$INSTANCE_ARN $STORE_ID"

PS_ARN=$(aws sso-admin create-permission-set --instance-arn "$INSTANCE_ARN" \
  --name notes-developer --session-duration PT4H \
  --query PermissionSet.PermissionSetArn --output text)

aws sso-admin attach-managed-policy-to-permission-set --instance-arn "$INSTANCE_ARN" \
  --permission-set-arn "$PS_ARN" \
  --managed-policy-arn arn:aws:iam::aws:policy/PowerUserAccess
```

`PowerUserAccess` allows nearly everything **except** managing users, roles and the organization. Good for developers in a dev account, too much for production.

Now a group and the assignment:

```bash
# no-run  (needs a real Identity Center instance)
GROUP_ID=$(aws identitystore create-group --identity-store-id "$STORE_ID" \
  --display-name developers --query GroupId --output text)

aws sso-admin create-account-assignment --instance-arn "$INSTANCE_ARN" \
  --permission-set-arn "$PS_ARN" \
  --principal-type GROUP --principal-id "$GROUP_ID" \
  --target-type AWS_ACCOUNT --target-id "$ACCOUNT_ID"
```

If you change a permission set later, **provision** it again, or the accounts keep the old version:

```bash
aws sso-admin provision-permission-set --instance-arn "$INSTANCE_ARN" \
  --permission-set-arn "$PS_ARN" --target-type ALL_PROVISIONED_ACCOUNTS
```

Signing in with the CLI is in [Getting started](../01-getting-started/README.md).

## SAML straight into IAM

For one account, or when Identity Center is not possible.

1. In the IdP, add AWS as an app. Download its **metadata XML**.
2. In IAM, create the SAML provider from that file.
3. Create a role that trusts the provider.
4. In the IdP, send the right attributes.

```bash
# no-run  (needs a metadata file from your IdP)
aws iam create-saml-provider --name notes-idp \
  --saml-metadata-document file://idp-metadata.xml
```

The role's trust policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Federated": "arn:aws:iam::111122223333:saml-provider/notes-idp" },
      "Action": "sts:AssumeRoleWithSAML",
      "Condition": {
        "StringEquals": { "SAML:aud": "https://ap-south-1.signin.aws.amazon.com/saml" }
      }
    }
  ]
}
```

AWS recommends the **Regional** sign-in address over the global `https://signin.aws.amazon.com/saml`, and to set up more than one, so sign-in does not depend on one Region.

Two attributes the IdP must send:

| Attribute | Value |
|---|---|
| `https://aws.amazon.com/SAML/Attributes/Role` | The role ARN and the provider ARN, joined by a comma |
| `https://aws.amazon.com/SAML/Attributes/RoleSessionName` | Who it is, for example the email. Appears in CloudTrail |

## The same idea for programs: OIDC

A CI job also has no reason to store AWS keys. GitHub Actions can prove who it is with an OIDC token:

```bash
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com
```

The trust policy of the role it may use:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Federated": "arn:aws:iam::111122223333:oidc-provider/token.actions.githubusercontent.com" },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:yourname/app:ref:refs/heads/main"
        }
      }
    }
  ]
}
```

The `sub` condition is the important line. It limits the role to one repository and branch. A loose pattern there lets other repositories use your role.

App customers (not staff) are a different case: use **Amazon Cognito**.

## Common mistakes

- **IAM users for staff** although the company has an IdP.
- **No way in when the IdP is down.** Have one well-guarded emergency ("break glass") access with MFA, and an alarm on its use.
- **Assigning people one by one** instead of groups.
- **Admin for everyone**, because it is one click. Give two permission sets, and use the smaller one daily.
- **Expired IdP certificate.** Sign-in stops for all. Put the date in the calendar.
- **Wrong audience** in the trust policy: "Not authorized to perform sts:AssumeRoleWithSAML".

## Clean up

```bash
aws sso-admin delete-permission-set --instance-arn "$INSTANCE_ARN" --permission-set-arn "$PS_ARN"
aws iam delete-open-id-connect-provider \
  --open-id-connect-provider-arn "arn:aws:iam::$ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
```

If you made the assignment, remove it first with `aws sso-admin delete-account-assignment`, then the group. If you made the SAML provider, use `aws iam delete-saml-provider`.

---

← [IAM](01-iam.md) | [Section overview](README.md) · [Quick view](notes.md) | [IAM roles for EC2](03-iam-roles-for-ec2.md) →
