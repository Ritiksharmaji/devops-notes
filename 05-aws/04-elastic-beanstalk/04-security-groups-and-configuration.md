# Adding a security group (.ebextensions and option settings)

> Part of **AWS Elastic Beanstalk** (GeeksforGeeks AWS tutorial, section 4). Notes are in my own words.

## What Beanstalk creates by itself

```
internet ─► [load balancer SG: 80/443] ─► load balancer ─► [instance SG: 80 from the load balancer SG] ─► EC2
```

Each environment gets a default security group for its instances, and a load-balanced one gets a second group for the load balancer. A **security group** is a firewall; see [EC2](../03-ec2/README.md).

**Why add your own?**

- **Database access.** The best reason. Give the app instances a group `notes-app-sg`, and let the database accept connections only from that group.
- Another port, for example for a monitoring tool.
- A company rule that all servers carry one shared group.

An instance can have several groups. The rules are **added together**: there are no deny rules, so a second group can only open more, never close something.

## Create the group and use it for the database

> The security group is free. The environment is **billable**.

```bash
export AWS_REGION=ap-south-1
VPC_ID=$(aws ec2 describe-vpcs --filters Name=is-default,Values=true \
  --query "Vpcs[0].VpcId" --output text)

APP_SG=$(aws ec2 create-security-group --group-name notes-app-sg \
  --description "Beanstalk app instances" --vpc-id "$VPC_ID" --query GroupId --output text)
DB_SG=$(aws ec2 create-security-group --group-name notes-db-sg \
  --description "Database" --vpc-id "$VPC_ID" --query GroupId --output text)

# the database accepts PostgreSQL only from instances that carry notes-app-sg
aws ec2 authorize-security-group-ingress --group-id "$DB_SG" \
  --protocol tcp --port 5432 --source-group "$APP_SG"
```

`notes-app-sg` has **no inbound rules**. It works like a name badge: the database trusts whoever wears it. New instances from Auto Scaling get the badge automatically, so you never edit IP addresses.

The group must be in the **same VPC** as the environment. Use the **id** (`sg-...`), not the name.

## Way 1: `.ebextensions` in the code

```yaml
# file: .ebextensions/03-security-group.config
option_settings:
  aws:autoscaling:launchconfiguration:
    SecurityGroups: sg-0123456789abcdef0
```

Put the folder at the top of the source bundle and deploy a new version, as in [the health topic](03-health-and-replacing-instances.md). Separate more than one id with commas. Beanstalk **keeps its default group** and adds yours.

The namespace still says `launchconfiguration`, although Beanstalk now uses **launch templates** (accounts created since October 2024 can't use launch configurations at all). Only the name is old.

**Weak point:** the id is different in dev and prod, but the code is the same. That is a reason for way 2.

## Way 2: option settings on the environment

```bash
aws elasticbeanstalk update-environment --environment-name notes-prod \
  --option-settings "Namespace=aws:autoscaling:launchconfiguration,OptionName=SecurityGroups,Value=$APP_SG"

aws elasticbeanstalk describe-configuration-settings \
  --application-name notes-app --environment-name notes-prod \
  --query "ConfigurationSettings[0].OptionSettings[?OptionName=='SecurityGroups'].[Namespace,Value]" \
  --output table
```

**Console:** environment > Configuration > Instance traffic and scaling > Edit > EC2 security groups.

Changing this setting can **replace the instances**, so do it at a quiet time and with a rolling update.

### Who wins when a setting is in two places?

From strongest to weakest:

1. Set **directly** on the environment (CLI, console, `eb create` options)
2. **Saved configuration**
3. **`.ebextensions`** files
4. **Default** value

So if a value in `.ebextensions` "does nothing", somebody probably set it directly. The console sets several values directly when it creates an environment. Remove the direct one with `--options-to-remove`.

## Way 3: let the bundle create the group

A `Resources` block accepts any CloudFormation resource. This needs no fixed id:

```yaml
# file: .ebextensions/04-own-group.config
Resources:
  NotesAppGroup:
    Type: AWS::EC2::SecurityGroup
    Properties:
      GroupDescription: Created with the environment

option_settings:
  aws:autoscaling:launchconfiguration:
    SecurityGroups: '`{"Ref": "NotesAppGroup"}`'
```

The backquotes mean "work this out with CloudFormation". The group lives and dies with the environment. In a **custom VPC**, also set `VpcId`. Don't use this way for a group that a long-lived database refers to: the environment could then not be deleted cleanly.

## Without the default group

Set `DisableDefaultEC2SecurityGroup` to `true` in the same namespace if only your own groups are allowed. Then **you** must:

- give at least one group in `SecurityGroups`,
- in a load-balanced environment, also give the load balancer its own group (`SecurityGroups` in `aws:elbv2:loadbalancer`),
- **allow port 80 from the load balancer's group** in the instance group. If you forget this, every instance becomes unhealthy.

## Other useful things in `.ebextensions`

| Section | For |
|---|---|
| `option_settings` | Any configuration option |
| `packages` | Install OS packages |
| `files` | Write files on the instance |
| `commands` | Run before the app is unpacked |
| `container_commands` | Run after unpacking, before the app goes live; `leader_only: true` runs it on one instance only (database migrations) |
| `Resources` | Extra or changed AWS resources |

On Amazon Linux 2023, AWS also has **platform hooks**: scripts in `.platform/hooks/prebuild`, `predeploy` and `postdeploy`, and nginx changes in `.platform/nginx/conf.d/`. For scripts, these are the cleaner way. Files run in name order, as root.

Neither folder is used in Beanstalk **Cluster** mode.

## SSH

You don't need port 22: use **Session Manager**. If you do set a key pair (`EC2KeyName`), limit the source as well:

```yaml
# file: .ebextensions/05-ssh.config
option_settings:
  aws:autoscaling:launchconfiguration:
    SSHSourceRestriction: tcp, 22, 22, 203.0.113.10/32
```

## Clean up

Terminate the environment first ([how](02-launch-an-application.md#clean-up)); a group in use can't be deleted. Then delete `notes-db-sg` before `notes-app-sg`, because its rule refers to the other one.

```bash
aws ec2 delete-security-group --group-id "$DB_SG"
aws ec2 delete-security-group --group-id "$APP_SG"
```

## Common mistakes

- **Editing the default group in the EC2 console.** The change is outside Beanstalk and can be lost when the environment is rebuilt.
- **A group from another VPC.** The update fails.
- **Opening the database to `0.0.0.0/0`** "to make it work". Refer to the app group.
- **Trying to block an address with a second group.** Security groups can't deny. Use a network ACL or AWS WAF.

---

← [Health, and replacing unhealthy instances](03-health-and-replacing-instances.md) | [Section overview](README.md) · [Quick view](notes.md)

---

← [Health, and replacing unhealthy instances](03-health-and-replacing-instances.md) | [Section overview](README.md) · [Quick view](notes.md)
