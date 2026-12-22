# Secrets, and OIDC to AWS (my addition)

> Part of **CI/CD** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

## Secrets and variables

| | Secret | Variable |
|---|---|---|
| Read as | `${{ secrets.NAME }}` | `${{ vars.NAME }}` |
| Shown in logs | Masked with `***` | Yes |
| Use for | Tokens, passwords | Region, cluster name, role ARN |

Both exist on three levels:

| Level | Who sees it |
|---|---|
| Organization | The chosen repositories |
| Repository | All its workflows |
| **Environment** | Only jobs with `environment: name`, after its protection rules pass |

An **environment** can require a reviewer, allow only the `main` branch, and hold its own secrets. That is how you put a human approval before production.

```yaml
jobs:
  deploy:
    environment: production
    runs-on: ubuntu-24.04
    steps:
      - name: Tell the team
        env:
          WEBHOOK: ${{ secrets.DEPLOY_WEBHOOK }}
        run: |
          curl -fsS -X POST -H 'Content-Type: application/json' \
            -d '{"text":"deploy started"}' "$WEBHOOK"
```

Pass a secret through `env:` to the **one step** that needs it, not to the whole workflow. Workflows started by a pull request from a **fork** don't get your secrets.

## The problem with stored AWS keys

The old way is an IAM user with an access key saved as `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`.

- The key works **for ever**, from **anywhere**.
- If one bad action reads it, the attacker has your account until you notice.
- Nobody rotates it.

## The better way: OpenID Connect

With **OIDC**, GitHub signs a small token (a JWT) that says who the job is: "repository acme/shop-api, branch main". AWS checks the signature and the text, and gives **temporary** credentials, for 1 hour by default. There is no key to store, leak or rotate.

```text
 job -- 1. "give me a token" --> GitHub OIDC provider
     <- 2. signed JWT  (sub = repo:acme/shop-api:..., aud = sts.amazonaws.com)
     -- 3. AssumeRoleWithWebIdentity + JWT --> AWS STS
                                               checks signature, aud, sub
     <- 4. temporary keys (1 hour) ----------
     -- 5. normal AWS calls ----------------> ECR, ECS, S3
```

## Set it up

### 1. Tell AWS to trust GitHub (once per account)

```bash
# no-run  (needs an AWS account)
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com
```

### 2. Create a role with a trust policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::111122223333:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:acme/shop-api:environment:production"
        }
      }
    }
  ]
}
```

The **`sub`** condition is the lock on the door. Without it, workflows of **other people's** repositories could try to use your role. What `sub` looks like depends on the job:

| Job | `sub` |
|---|---|
| Push to `main` | `repo:acme/shop-api:ref:refs/heads/main` |
| Job with `environment: production` | `repo:acme/shop-api:environment:production` |
| Pull request | `repo:acme/shop-api:pull_request` |

When a job has an environment, the environment **replaces** the branch in `sub`. Then limit the branch in the environment's protection rules.

**New in 2026:** repositories created after **15 July 2026** get a `sub` with fixed ID numbers too, so that someone who later takes over an old account name can't match your policy:

```text
repo:acme@123456/shop-api@456789:ref:refs/heads/main
```

Most tutorials show only the old form. If your new repository gets "Not authorized to perform sts:AssumeRoleWithWebIdentity", check this first. Older repositories keep the short form unless they opt in.

### 3. Give the role small permissions

Only what this pipeline does: push to one ECR repository, update one ECS service. Not `AdministratorAccess`. See [AWS IAM](../../05-aws/02-iam/README.md).

### 4. Use it in the workflow

```yaml
# file: .github/workflows/whoami.yml
name: AWS whoami
on: workflow_dispatch

permissions:
  contents: read
  id-token: write          # may ask GitHub for the OIDC token

jobs:
  whoami:
    runs-on: ubuntu-24.04
    environment: production
    steps:
      - uses: aws-actions/configure-aws-credentials@789683517d297d8e6dae7a179e3ab5483a61a739 # v6.3.3
        with:
          role-to-assume: ${{ vars.AWS_ROLE_ARN }}
          aws-region: ap-south-1
      - run: aws sts get-caller-identity
```

`id-token: write` sounds dangerous, but it only lets the job **request the identity token**. It gives no write access to the repository. A role ARN is not a secret, so a variable is fine.

## See what is inside a JWT

A JWT has three Base64 parts: header, payload, signature. Here is a made-up payload, decoded in the way AWS reads it:

```bash
payload='{"iss":"https://token.actions.githubusercontent.com","aud":"sts.amazonaws.com","sub":"repo:acme/shop-api:ref:refs/heads/main"}'
b64=$(printf '%s' "$payload" | base64 -w0 | tr '+/' '-_' | tr -d '=')
token="header.$b64.signature"
part=$(echo "$token" | cut -d. -f2 | tr -- '-_' '+/')
while [ $(( ${#part} % 4 )) -ne 0 ]; do part="$part="; done
echo "$part" | base64 -d | jq -r '.sub, .aud'
```

```text
repo:acme/shop-api:ref:refs/heads/main
sts.amazonaws.com
```

Anyone can read a JWT, but nobody can change it, because the signature would no longer match.

## Two roles, not one

| Role | Trusted `sub` | May do |
|---|---|---|
| `ci-plan` | `...:pull_request` | Read only: `terraform plan` |
| `ci-deploy` | `...:environment:production` | Change production |

Then code in a pull request, which nobody has reviewed yet, can't change anything.

## Other clouds and registries

The same idea works with Azure and Google Cloud. npm has **trusted publishing**, so you can publish a package without a stored npm token.

## Common mistakes

- `"sub": "repo:acme/*"` with `StringLike`. Now every repository of the organization can deploy this one.
- Missing `id-token: write`. The error says that it could not get credentials or load a token.
- Trusting the branch in `sub` while the job uses an environment. They never match.
- Setting up OIDC and forgetting to **delete the old access key**.

---

← [GitHub Actions](02-github-actions.md) | [Section overview](README.md) · [Quick view](notes.md) | [Jenkins](04-jenkins.md) →
