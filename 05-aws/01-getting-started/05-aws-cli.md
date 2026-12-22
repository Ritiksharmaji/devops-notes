# AWS Command Line Interface (CLI)

> Part of **Getting started with AWS** (GeeksforGeeks AWS tutorial, section 1). Notes are in my own words.

> The tour below creates an S3 bucket and a 1 GiB EBS volume. Both are **billable** (very small for a few minutes; credits cover it). Clean-up is at the end.

## What it is

The **AWS CLI** is a program that calls the AWS APIs from your terminal. One command is one API call:

```text
aws   ec2       describe-instances   --region ap-south-1 --output table
│     │         │                    │
program service  operation            options
```

| | Console | CLI | SDK | CloudFormation / Terraform |
|---|---|---|---|---|
| Good for | Looking, learning | Scripts, quick checks | Application code | The real infrastructure |
| Repeatable | No | Yes | Yes | Yes, and it knows the current state |

Use **version 2**. Version 1 is the old Python package; do not `pip install awscli` for a new set-up, because that gives you v1.

## Install

```bash
# no-run  (installs software)
# macOS
curl "https://awscli.amazonaws.com/AWSCLIV2.pkg" -o AWSCLIV2.pkg
sudo installer -pkg AWSCLIV2.pkg -target /

# Linux x86_64 (for ARM use awscli-exe-linux-aarch64.zip)
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip awscliv2.zip
sudo ./aws/install            # later: sudo ./aws/install --update

aws --version                 # must start with aws-cli/2.
```

On Windows run the MSI: `msiexec.exe /i https://awscli.amazonaws.com/AWSCLIV2.msi`. On a Mac `brew install awscli` also works. In CloudShell it is already there.

## Signing in, without access keys

Old tutorials tell you to create an IAM user, make an **access key** and run `aws configure`. That key never expires and sits in a plain text file. Leaked keys are one of the most common ways AWS accounts get broken into. Use temporary credentials.

| You are | Use |
|---|---|
| A person with Identity Center | `aws configure sso`, then `aws sso login` |
| A person who signs in to the console another way (root, IAM user, federation, Builder ID) | `aws login` |
| Code on EC2, ECS or Lambda | An IAM **role**. Nothing to configure |
| GitHub Actions | A role through **OIDC** |
| A server outside AWS | **IAM Roles Anywhere** |

### `aws login`

Needs CLI **2.32.0** or newer. It opens the browser, you pick your console session, and the CLI gets temporary credentials.

```bash
# no-run  (interactive: opens a browser)
aws login --profile notes
aws login --profile notes --remote     # on a server with no browser: gives a URL and asks for a code
aws logout --profile notes
```

- The CLI refreshes the credentials by itself, for at most **12 hours**. Then you log in again.
- IAM users and roles need the managed policy `SignInLocalDevelopmentAccess`. Root needs nothing extra, but don't use root daily.
- It works with passkey MFA, because the sign-in happens in the browser.

If you have no account yet, `aws signup` (CLI 2.41.0+) starts the new simple sign-up from the terminal.

### Identity Center

```bash
# no-run  (interactive)
aws configure sso                      # asks for start URL, Region, account, role, profile name
aws sso login --profile shop-dev
aws sts get-caller-identity --profile shop-dev
aws sso logout
```

It writes this to `~/.aws/config`:

```ini
[sso-session example]
sso_start_url = https://example.awsapps.com/start
sso_region = ap-south-1
sso_registration_scopes = sso:account:access

[profile shop-dev]
sso_session = example
sso_account_id = 111122223333
sso_role_name = PowerUserAccess
region = ap-south-1
output = json

[profile shop-prod-read]
sso_session = example
sso_account_id = 444455556666
sso_role_name = ReadOnlyAccess
region = ap-south-1
```

One login serves all profiles that share the `sso-session`.

## Profiles

A **profile** is a named set of settings. Choose it in one of two ways:

```bash
# no-run  (needs your own profiles)
aws s3 ls --profile shop-dev           # one command
export AWS_PROFILE=shop-dev            # the whole terminal
aws configure list-profiles
aws configure list                     # which values are used, and where they came from
```

A profile can also **assume a role** in another account:

```ini
[profile prod-deploy]
role_arn = arn:aws:iam::444455556666:role/notes-deploy
source_profile = shop-dev
region = ap-south-1
```

### Which setting wins

From strongest to weakest:

1. Options on the command: `--region`, `--profile`
2. Environment variables: `AWS_ACCESS_KEY_ID`, `AWS_REGION`, …
3. The profile in `~/.aws/config` and `~/.aws/credentials`
4. The role of the container or EC2 instance

A forgotten `AWS_ACCESS_KEY_ID` in your shell beats your profile. If the CLI acts as the wrong person, check `env | grep AWS`.

**Before any change, ask who you are:**

```bash
aws sts get-caller-identity
```

Output looks like this (example):

```text
{
    "UserId": "AROAEXAMPLEID:asha",
    "Account": "111122223333",
    "Arn": "arn:aws:sts::111122223333:assumed-role/AWSReservedSSO_PowerUserAccess_abc123/asha"
}
```

## Output and `--query`

`--output` can be `json`, `yaml`, `text` (tabs, for scripts), `table` (for people) and more. `--query` filters with **JMESPath**.

```bash
aws ec2 describe-availability-zones --region ap-south-1 --output table

# choose fields and name them
aws ec2 describe-instances \
  --query 'Reservations[].Instances[].{id:InstanceId,type:InstanceType,state:State.Name}' \
  --output table

# only running ones, name taken from the tag
aws ec2 describe-instances \
  --filters Name=instance-state-name,Values=running \
  --query "Reservations[].Instances[].[InstanceId, Tags[?Key=='Name']|[0].Value]" \
  --output text

# sort and take the newest
aws ec2 describe-snapshots --owner-ids self \
  --query 'reverse(sort_by(Snapshots,&StartTime))[:5].{id:SnapshotId,start:StartTime,size:VolumeSize}'
```

| | `--filters` | `--query` |
|---|---|---|
| Works | On the AWS side | On your machine, after the download |
| Good for | Fewer results, faster | Shaping the output |
| Exists | Only on some commands | On all commands |

JMESPath in short: `[]` = every item, `[0]` = first, `{a:B}` = rename, `[?X=='y']` = filter, `|` = then.

## A small tour

```bash
export AWS_REGION=ap-south-1
ACCOUNT_ID=111122223333          # yours: aws sts get-caller-identity --query Account --output text
BUCKET="notes-cli-tour-$ACCOUNT_ID"
```

### S3

There are two command groups. `aws s3` has easy file commands; `aws s3api` has every API call.

```bash
aws s3api create-bucket --bucket "$BUCKET" \
  --create-bucket-configuration LocationConstraint=ap-south-1

echo "hello from the CLI" > hello.txt
aws s3 cp hello.txt "s3://$BUCKET/docs/hello.txt"
aws s3 ls "s3://$BUCKET" --recursive --human-readable
aws s3 presign "s3://$BUCKET/docs/hello.txt" --expires-in 300
```

- Outside `us-east-1` you **must** give `LocationConstraint`.
- New buckets are private and encrypted already.
- `presign` makes a link that works for 5 minutes without an AWS login.

`sync` copies only what changed. Look before you leap with `--dryrun`:

```bash
mkdir -p site && echo "<h1>Notes</h1>" > site/index.html
aws s3 sync site "s3://$BUCKET/site" --delete --dryrun
aws s3 sync site "s3://$BUCKET/site" --delete
```

`--delete` removes files in the target that are not in the source. With the two paths swapped, it deletes your local files.

### EC2 and EBS

```bash
VOLUME_ID=$(aws ec2 create-volume \
  --availability-zone ap-south-1a --size 1 --volume-type gp3 --encrypted \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=notes-cli-tour},{Key=Project,Value=notes}]' \
  --query VolumeId --output text)

aws ec2 wait volume-available --volume-ids "$VOLUME_ID"
aws ec2 describe-volumes --volume-ids "$VOLUME_ID" \
  --query 'Volumes[0].{id:VolumeId,state:State,encrypted:Encrypted,az:AvailabilityZone}'
```

Three patterns to copy:

- `--query X --output text` puts an id into a variable.
- `aws <service> wait …` waits until something is ready. Better than `sleep`.
- Tags at creation time, not later.

`--dry-run` on EC2 checks your **permission** without doing the thing:

```bash
aws ec2 run-instances --dry-run \
  --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-arm64 \
  --instance-type t4g.micro \
  --metadata-options HttpTokens=required
```

It always ends as an error: `DryRunOperation` means "you would be allowed", `UnauthorizedOperation` means "no". Launching and connecting is in [EC2](../03-ec2/README.md).

## Help and speed

```bash
# no-run  (opens a pager or a prompt)
aws ec2 help
aws ec2 run-instances help
aws ec2 run-instances --cli-auto-prompt          # suggests options as you type
aws ec2 run-instances --generate-cli-skeleton    # JSON template of all inputs
aws ec2 run-instances --cli-input-json file://launch.json
```

- Tab completion: `complete -C "$(which aws_completer)" aws` (bash).
- Turn off the pager in scripts: `export AWS_PAGER=""`.
- Long lists are **paged**. The CLI fetches all pages for you; `--max-items 20` stops early.
- Read a parameter from a file with `file://policy.json`; for a zip or image use `fileb://`.
- When something is strange: add `--debug`. The log can contain sensitive values, so don't paste it in public.

## Common errors

| Message | Cause |
|---|---|
| `Unable to locate credentials` | Not signed in, or the wrong profile |
| `ExpiredToken` / `The SSO session has expired` | Log in again |
| `You must specify a region` | Set the Region in the profile or `AWS_REGION` |
| `AccessDenied` / `UnauthorizedOperation` | Signed in, but no permission. The message often names the action |
| `Could not connect to the endpoint URL` | No network, or the service is not in that Region |
| `SignatureDoesNotMatch` | Wrong secret key, or your clock is wrong |

## Clean up

```bash
aws s3 rm "s3://$BUCKET" --recursive
aws s3api delete-bucket --bucket "$BUCKET"
aws ec2 delete-volume --volume-id "$VOLUME_ID"
rm -r hello.txt site
```

---

← [Management Console](04-management-console.md) | [Section overview](README.md) · [Quick view](notes.md)
