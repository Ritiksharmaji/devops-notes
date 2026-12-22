# IAM roles for EC2

> Part of **IAM: securing your account** (GeeksforGeeks AWS tutorial, section 2). Notes are in my own words.

> This lab starts a small EC2 instance, which is **billable** while it runs (instance, disk, public IPv4). Do the clean-up.

## Why

An app on EC2 must read from S3. How does it prove who it is?

| Way | Problem |
|---|---|
| Access key in the code or in `.env` | Leaks through Git, backups and images; never expires |
| Access key in `~/.aws/credentials` on the server | Everyone with access to the server has it; must be rotated by hand |
| **IAM role on the instance** | Nothing stored. AWS delivers temporary keys and changes them by itself |

The SDKs and the CLI find the role automatically. Your code has **no** credentials in it.

## How it works

```text
IAM role  ──is inside──►  instance profile  ──is attached to──►  EC2 instance
   │                                                                │
   ├─ trust policy: ec2.amazonaws.com may assume me                 │
   └─ permission policy: read this bucket                           ▼
                                              metadata service  169.254.169.254
                                                                    │
                                       SDK asks here, gets temporary keys
```

- **Instance profile**: a box that holds **one** role. EC2 takes the box, not the role. The console makes it for you with the same name; with the CLI you make it yourself.
- One instance has at most one role. One role can serve many instances.
- **IMDS** (instance metadata service) hands out the keys, only from inside the instance.
- Use **IMDSv2** only. It wants a session token first, which stops many attacks where a web app is tricked into fetching a URL (**SSRF**).

## Create the role

```bash
export AWS_REGION=ap-south-1
ACCOUNT_ID=111122223333             # yours: aws sts get-caller-identity --query Account --output text
BUCKET="notes-ec2-role-$ACCOUNT_ID"

aws s3api create-bucket --bucket "$BUCKET" \
  --create-bucket-configuration LocationConstraint=ap-south-1
echo "read by a role" > note.txt
aws s3 cp note.txt "s3://$BUCKET/note.txt"
```

**1. Trust policy**: who may use the role.

```bash
cat > ec2-trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow",
      "Principal": { "Service": "ec2.amazonaws.com" },
      "Action": "sts:AssumeRole" }
  ]
}
EOF
aws iam create-role --role-name notes-web-role \
  --assume-role-policy-document file://ec2-trust.json
```

**2. Permission policy**: only this bucket, only reading.

```bash
cat > s3-read.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::$BUCKET" },
    { "Effect": "Allow", "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::$BUCKET/*" }
  ]
}
EOF
aws iam put-role-policy --role-name notes-web-role \
  --policy-name read-notes-bucket --policy-document file://s3-read.json

# lets you open a shell with Session Manager: no SSH key, no open port 22
aws iam attach-role-policy --role-name notes-web-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
```

**3. Instance profile.**

```bash
aws iam create-instance-profile --instance-profile-name notes-web-profile
aws iam add-role-to-instance-profile \
  --instance-profile-name notes-web-profile --role-name notes-web-role
aws iam wait instance-profile-exists --instance-profile-name notes-web-profile
```

**Console path:** *IAM → Roles → Create role → AWS service → EC2 → choose policies → name it*. The profile is made at the same time.

## Start an instance with it

```bash
INSTANCE_ID=$(aws ec2 run-instances \
  --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-arm64 \
  --instance-type t4g.micro \
  --iam-instance-profile Name=notes-web-profile \
  --metadata-options HttpTokens=required,HttpPutResponseHopLimit=1 \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=notes-web},{Key=Project,Value=notes}]' \
  --query 'Instances[0].InstanceId' --output text)
aws ec2 wait instance-status-ok --instance-ids "$INSTANCE_ID"
```

`Invalid IAM Instance Profile name` right after creating it only means that IAM has not spread yet. Wait ten seconds and try again.

This uses the default VPC, where instances can reach the internet. Session Manager needs that outgoing connection, or VPC endpoints.

### Test it from inside

```bash
# no-run  (interactive; needs the Session Manager plugin)
aws ssm start-session --target "$INSTANCE_ID"

# now on the instance:
aws sts get-caller-identity                       # .../assumed-role/notes-web-role/i-0...
aws s3 cp s3://notes-ec2-role-111122223333/note.txt -      # works
aws s3 rm s3://notes-ec2-role-111122223333/note.txt        # AccessDenied: good
```

See where the keys come from:

```bash
# no-run  (run on the instance)
TOKEN=$(curl -sX PUT http://169.254.169.254/latest/api/token \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" \
  http://169.254.169.254/latest/meta-data/iam/security-credentials/
```

It prints the role name. With the name added to the URL you would see the temporary keys, so never paste that output anywhere.

### In code

```js
import { S3Client, GetObjectCommand } from "@aws-sdk/client-s3";

const s3 = new S3Client({ region: "ap-south-1" });   // no keys here

export async function readNote(bucket) {
  const res = await s3.send(new GetObjectCommand({ Bucket: bucket, Key: "note.txt" }));
  return res.Body.transformToString();
}
```

The same code works on your laptop, where the SDK uses your CLI profile. (For `aws login` sessions the SDK must be a recent version.)

## Attach or change a role on a running instance

No restart is needed.

```bash
# the instance has no role yet
aws ec2 associate-iam-instance-profile --instance-id "$INSTANCE_ID" \
  --iam-instance-profile Name=notes-web-profile

# it has one: replace it
ASSOC_ID=$(aws ec2 describe-iam-instance-profile-associations \
  --filters Name=instance-id,Values="$INSTANCE_ID" \
  --query 'IamInstanceProfileAssociations[0].AssociationId' --output text)
aws ec2 replace-iam-instance-profile-association \
  --association-id "$ASSOC_ID" --iam-instance-profile Name=notes-web-profile
```

(On our instance the first command fails, because a profile is already there. It is shown for the case without one.)

If you only change the **policy** of the role, you do nothing on the instance. The change arrives by itself. To change permissions through the profile, **replace the profile**; taking the role out of the box can need up to an hour to work.

## Who may give out roles: `iam:PassRole`

To start an instance with a role you need `ec2:RunInstances` **and** `iam:PassRole` for that role. Limit it:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::111122223333:role/notes-web-*",
      "Condition": { "StringEquals": { "iam:PassedToService": "ec2.amazonaws.com" } }
    }
  ]
}
```

With `"Resource": "*"`, a developer could start an instance with an admin role, log in, and become admin.

## The same idea elsewhere

| Where the code runs | The role is called |
|---|---|
| EC2 | Instance profile |
| ECS task | **Task role** (see [ECS](../ecs.md)) |
| Lambda | **Execution role** |
| EKS pod | **Pod Identity** or IRSA |
| Outside AWS | IAM Roles Anywhere, or OIDC |

On an ECS or EKS host, do not give the app's permissions to the instance role: every container there could use them.

## Troubleshooting

| Problem | Look at |
|---|---|
| `Unable to locate credentials` on the instance | Is a profile attached? Is IMDS enabled? |
| Works on the host, not in a Docker container | Hop limit 1 stops at the host. Set `HttpPutResponseHopLimit=2` if containers really must use it |
| `AccessDenied` | Which identity? `aws sts get-caller-identity`. Old keys in environment variables win over the role |
| Encrypted object can't be read | The role also needs `kms:Decrypt` on the KMS key |
| `not authorized to perform: iam:PassRole` | Your own permissions, not the role's |

## Common mistakes

- `AmazonS3FullAccess` on a web server that reads one folder.
- Keeping an old access key in `.env` next to the role. The key wins, and stays leaked.
- Allowing IMDSv1.
- One role for every server.

## Clean up

```bash
aws ec2 terminate-instances --instance-ids "$INSTANCE_ID"
aws ec2 wait instance-terminated --instance-ids "$INSTANCE_ID"

aws iam remove-role-from-instance-profile \
  --instance-profile-name notes-web-profile --role-name notes-web-role
aws iam delete-instance-profile --instance-profile-name notes-web-profile
aws iam delete-role-policy --role-name notes-web-role --policy-name read-notes-bucket
aws iam detach-role-policy --role-name notes-web-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore
aws iam delete-role --role-name notes-web-role

aws s3 rm "s3://$BUCKET" --recursive
aws s3api delete-bucket --bucket "$BUCKET"
rm note.txt ec2-trust.json s3-read.json
```

---

← [SAML and Identity Center](02-saml-and-identity-center.md) | [Section overview](README.md) · [Quick view](notes.md) | [Denying access to EC2 and EBS](04-deny-access-ec2-ebs.md) →
