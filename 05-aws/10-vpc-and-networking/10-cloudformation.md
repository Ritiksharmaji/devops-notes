# AWS CloudFormation

> Part of **VPC and networking** (GeeksforGeeks AWS tutorial, section 10). Notes are in my own words.

> **Lab cost:** CloudFormation has no charge for `AWS::` resources; you pay for what it creates. The empty S3 bucket here costs practically nothing.

## What it is and why

In [topic 2](02-create-a-custom-vpc.md) we typed about 20 commands to get one VPC. Doing that again for staging and production, without a mistake, is hard. And nobody can review a list of clicks.

**CloudFormation** is AWS's **Infrastructure as Code** (IaC) service. You write a file that says what you want, and AWS creates, updates and deletes the resources to match it.

| Word | Meaning |
|---|---|
| **Template** | The YAML or JSON file |
| **Stack** | The real resources made from a template; you manage and delete them as one unit |
| **Change set** | A preview of what an update would do |
| **Drift** | Someone changed a resource outside CloudFormation |
| **StackSet** | One template rolled out to many accounts and Regions |

It is **declarative**: you describe the result, not the steps. CloudFormation finds the order by looking at references, and if creation fails, it rolls back.

## Template anatomy

Only `Resources` is required.

| Section | For |
|---|---|
| `AWSTemplateFormatVersion` | Always `2010-09-09` |
| `Description` | A text |
| `Parameters` | Input values when you deploy |
| `Rules` | Checks on parameters |
| `Mappings` | Fixed lookup tables, for example per Region |
| `Conditions` | "Only in production" |
| `Transform` | Macros, such as AWS SAM |
| **`Resources`** | **The things to create** |
| `Outputs` | Values to show or to give to other stacks |
| `Metadata` | Extra information, for example how the console groups parameters |

## A small template

```yaml
# file: notes-stack.yaml
AWSTemplateFormatVersion: "2010-09-09"
Description: Private bucket for uploads, and a parameter that tells the app its name

Parameters:
  Stage:
    Type: String
    Default: dev
    AllowedValues: [dev, prod]

Conditions:
  IsProd: !Equals [!Ref Stage, prod]

Resources:
  Uploads:
    Type: AWS::S3::Bucket
    Properties:
      VersioningConfiguration:
        Status: !If [IsProd, Enabled, Suspended]
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
      Tags:
        - Key: stage
          Value: !Ref Stage

  BucketNameParameter:
    Type: AWS::SSM::Parameter
    Properties:
      Name: !Sub /notes/${Stage}/uploads-bucket
      Type: String
      Value: !Ref Uploads

Outputs:
  BucketName:
    Description: Generated name of the bucket
    Value: !Ref Uploads
  BucketArn:
    Value: !GetAtt Uploads.Arn
```

How to read it:

- `Uploads` is the **logical id**, a name only inside the template. I give no real bucket name, so CloudFormation makes a unique one. Fixed names often cause trouble when a resource must be replaced.
- `!Ref Uploads` returns the main id of the resource (here the bucket name), `!GetAtt Uploads.Arn` another attribute. `!Ref Stage` gives the parameter's value.
- `!Sub` puts values into a text. `!If` uses a condition.
- `BucketNameParameter` refers to `Uploads`, so the bucket is created first. For an order it can't see, there is `DependsOn`.

JSON works as well, but it has no comments and no short forms such as `!Ref`. Use YAML.

## Deploy it

```bash
export AWS_REGION=ap-south-1
aws cloudformation validate-template --template-body file://notes-stack.yaml

aws cloudformation deploy \
  --stack-name notes-dev \
  --template-file notes-stack.yaml \
  --parameter-overrides Stage=dev

aws cloudformation describe-stacks --stack-name notes-dev \
  --query 'Stacks[0].Outputs' --output table
```

`deploy` creates the stack or updates it, whichever is needed, and waits. `validate-template` checks little more than the syntax. Install **cfn-lint** for a real local check of property names and values.

If the template creates IAM resources, you must confirm it with `--capabilities CAPABILITY_IAM` (or `CAPABILITY_NAMED_IAM` when you name them yourself).

When it fails, look for the **first** failed event; later ones are usually only "cancelled":

```bash
aws cloudformation describe-stack-events --stack-name notes-dev \
  --query "StackEvents[?contains(ResourceStatus,'FAILED')].[Timestamp,LogicalResourceId,ResourceStatusReason]" \
  --output table
```

## Change sets: look before you update

Some changes are harmless, others **replace** the resource: a new one is made and the old one is deleted. For a database that can mean lost data. A change set shows it first:

```bash
aws cloudformation create-change-set \
  --stack-name notes-dev --change-set-name to-prod \
  --template-body file://notes-stack.yaml \
  --parameters ParameterKey=Stage,ParameterValue=prod
aws cloudformation wait change-set-create-complete \
  --stack-name notes-dev --change-set-name to-prod

aws cloudformation describe-change-set --stack-name notes-dev --change-set-name to-prod \
  --query 'Changes[].ResourceChange.[Action,LogicalResourceId,Replacement]' --output table
```

Output looks like this (example):

```text
|  Modify |  BucketNameParameter |  True  |
|  Modify |  Uploads             |  False |
```

`Replacement: True` for the parameter, because its **name** contains the stage and a name can't be changed. The bucket is only updated in place. Happy with it? Run it:

```bash
aws cloudformation execute-change-set --stack-name notes-dev --change-set-name to-prod
aws cloudformation wait stack-update-complete --stack-name notes-dev
```

The preview doesn't promise success: an update can still fail, and then it rolls back.

## Drift: who touched it?

Someone opens the console at night and changes the bucket. Now the template and reality differ:

```bash
DRIFT_ID=$(aws cloudformation detect-stack-drift --stack-name notes-dev \
  --query StackDriftDetectionId --output text)
aws cloudformation describe-stack-drift-detection-status \
  --stack-drift-detection-id "$DRIFT_ID" \
  --query '[DetectionStatus,StackDriftStatus]' --output text
aws cloudformation describe-stack-resource-drifts --stack-name notes-dev \
  --stack-resource-drift-status-filters MODIFIED DELETED
```

- Only properties you **set** in the template are compared, not defaults. Some resource types aren't supported.
- It only reports. To fix it, change the template to match, or bring the resource back. A **drift-aware change set** (`--deployment-mode REVERT_DRIFT`) compares template, old template **and** the real state, and puts things back.

**Rule for the team:** what is made by code is changed by code.

## Protect your data

| Tool | Does |
|---|---|
| `DeletionPolicy: Retain` | Keeps the resource when the stack is deleted |
| `DeletionPolicy: Snapshot` | Takes a snapshot first (RDS, EBS volumes and others) |
| `UpdateReplacePolicy` | The same, for when an update replaces it |
| Termination protection | The stack can't be deleted until you turn it off |
| Stack policy | Forbids updates to chosen resources |

Without a policy, most resources are simply **deleted** with the stack.

## Bigger setups

- One template can hold up to 500 resources. Split by lifetime: network, database, app.
- Share values with `Outputs` + `Export` and `Fn::ImportValue`, or through SSM parameters. An export that is in use can't be changed, so many teams prefer parameters.
- **Nested stacks** reuse a template inside another one.
- **IaC generator** scans resources you made by hand and writes a template for them.
- **Hooks** check resources before they are created, for example "no unencrypted disks".
- **Express mode** (`--deployment-config '{"Mode":"EXPRESS"}'` on a change set) finishes without waiting until each resource is fully stable. For quick development, not for production.

**Old names:** tutorials show *CloudFormation Designer*, the old drag-and-drop tool. Its successor, the standalone *Infrastructure Composer* console, ended on 21 December 2026. AWS now has a visual IaC editor inside the console pages, and Infrastructure Composer lives on in the AWS Toolkit for VS Code.

## CloudFormation, CDK or Terraform?

| | **CloudFormation** | **AWS CDK** | **Terraform / OpenTofu** |
|---|---|---|---|
| You write | YAML or JSON | TypeScript, Python, Java, Go, C# | HCL |
| Works with | AWS | AWS | AWS, Azure, Google Cloud, Cloudflare, GitHub… |
| Runs through | – | Makes CloudFormation templates | Calls the APIs itself |
| Who keeps the state | AWS | AWS | You: a state file, usually in S3 with locking |
| Preview | Change set | `cdk diff` | `terraform plan` |
| Choose it when | You want nothing to install or host | Your team are programmers and use only AWS | You use several clouds, or the company already does |

The same bucket in CDK (TypeScript). The safe defaults are short, and you get types and autocomplete:

```ts
import { Stack, StackProps } from 'aws-cdk-lib';
import * as s3 from 'aws-cdk-lib/aws-s3';
import { Construct } from 'constructs';

export class NotesStack extends Stack {
  constructor(scope: Construct, id: string, props?: StackProps) {
    super(scope, id, props);
    new s3.Bucket(this, 'Uploads', {
      versioned: true,
      blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
      enforceSSL: true,
    });
  }
}
```

And in Terraform:

```hcl
resource "aws_s3_bucket" "uploads" {
  bucket_prefix = "notes-uploads-"
}

resource "aws_s3_bucket_versioning" "uploads" {
  bucket = aws_s3_bucket.uploads.id
  versioning_configuration {
    status = "Enabled"
  }
}
```

**OpenTofu** is the open-source fork of Terraform, made after Terraform changed its licence in 2023. Both use nearly the same language.

## Common mistakes

- **Passwords in a template or parameter.** Use a dynamic reference: `{{resolve:secretsmanager:notes/db:SecretString:password}}`.
- **Fixing things by hand in the console.** The next update may undo it or fail.
- **A stack in `ROLLBACK_COMPLETE`** after its very first creation failed. You can't update it; delete it and create it again.
- **`DELETE_FAILED` because a bucket isn't empty.** Empty it, or use `Retain`.
- **Not reading the change set** and replacing a database.

## Clean up

```bash
aws cloudformation delete-stack --stack-name notes-dev
aws cloudformation wait stack-delete-complete --stack-name notes-dev
rm -f notes-stack.yaml
```

---

← [Amazon Lightsail](09-lightsail.md) | [Section overview](README.md) · [Quick view](notes.md) | [DNS basics](11-dns-basics.md) →
