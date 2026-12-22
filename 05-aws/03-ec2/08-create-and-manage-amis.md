# Creating and managing your own AMIs

> Part of **Amazon EC2** (GeeksforGeeks AWS tutorial, section 3). Notes are in my own words.

> **Billable.** You pay for the instance while it runs and for the AMI's snapshots until they are deleted. The clean-up is at the end.

## The life of an AMI

```
launch ─► customise ─► clean ─► create-image ─► test ─► copy / share
                                                            │
                        deregister (+ delete snapshots) ◄── deprecate
```

## 1. Start from an instance and prepare it

```bash
export AWS_REGION=ap-south-1
INSTANCE_ID=$(aws ec2 describe-instances \
  --filters Name=tag:Name,Values=notes-web Name=instance-state-name,Values=running \
  --query "Reservations[0].Instances[0].InstanceId" --output text)
```

**Everything on the disk goes into the image**, secrets too. Before you make it, on the instance:

```bash
# no-run  (on the instance, as the last step)
sudo dnf upgrade -y
sudo rm -f /etc/ssh/ssh_host_*                       # each new server should make its own
sudo rm -f /root/.ssh/authorized_keys /home/ec2-user/.ssh/authorized_keys
sudo rm -f /root/.bash_history /home/ec2-user/.bash_history
sudo cloud-init clean --logs                         # run first-boot steps again
```

After this you can't start a new SSH login with the old key, so do it last. Also remove `.env` files, tokens and app logs. On **Windows**, run **Sysprep** through EC2Launch v2, so that every server gets its own identity and password.

## 2. Create the image

```bash
AMI_ID=$(aws ec2 create-image --instance-id "$INSTANCE_ID" \
  --name "notes-web-2026-12-22" --description "nginx on Amazon Linux 2023" \
  --tag-specifications 'ResourceType=image,Tags=[{Key=app,Value=notes-web}]' \
                       'ResourceType=snapshot,Tags=[{Key=app,Value=notes-web}]' \
  --query ImageId --output text)
aws ec2 wait image-available --image-ids "$AMI_ID"
```

EC2 **reboots the instance** by default, so that the files are in a consistent state. `--no-reboot` avoids that, but data that is still in memory may be missing. In production, make the image from a separate build server and not from a live one.

The user data of the instance is **not** part of the image.

**Console:** EC2 > Instances > select > Actions > Image and templates > Create image.

Then **test it**: launch one instance from `$AMI_ID` and check the app before anyone else uses it.

## 3. Copy: another Region, or encrypted

```bash
COPY_ID=$(aws ec2 copy-image --region ap-southeast-1 \
  --source-region ap-south-1 --source-image-id "$AMI_ID" \
  --name "notes-web-2026-12-22" --encrypted --copy-image-tags \
  --query ImageId --output text)
```

- `--region` is the **destination**.
- The copy has a **new id** and its own snapshots, so you pay for storage in both places.
- Launch permissions are **not** copied. `--copy-image-tags` copies your tags.
- `--encrypted` can turn an unencrypted image into an encrypted one. Never the other way.

## 4. Share with another account

```bash
aws ec2 modify-image-attribute --image-id "$AMI_ID" \
  --launch-permission "Add=[{UserId=444455556666}]"
aws ec2 describe-image-attribute --image-id "$AMI_ID" --attribute launchPermission
```

The other account can **launch** from it but not change it. You keep paying for the snapshots; they pay for their instances. You can also share with a whole organisation (`OrganizationArn=`).

**Encrypted images:** an AMI encrypted with the default AWS managed key (`aws/ebs`) **can't be shared**. Use a **customer managed KMS key** and also let the other account use that key.

**Public images:** new accounts have **block public access for AMIs** turned on. Keep it on:

```bash
aws ec2 get-image-block-public-access-state
```

## 5. Retire old images

| Action | New launches | Running instances | Can be undone |
|---|---|---|---|
| **Deprecate** | Still possible by id; hidden from other users' lists | Not affected | Yes |
| **Disable** | Blocked, and sharing is removed | Not affected | Yes, enable it again (share it again too) |
| **Deregister** | Impossible | Not affected | Only with a Recycle Bin rule |

```bash
aws ec2 enable-image-deprecation --image-id "$AMI_ID" \
  --deprecate-at "2027-06-30T00:00:00Z"

# stop an important image from being deregistered by accident
aws ec2 enable-image-deregistration-protection --image-id "$AMI_ID"
```

**Deregistering does not delete the snapshots by default**, so the cost goes on. Use `--delete-associated-snapshots`. (Older guides tell you to delete the snapshots by hand; that still works.)

Before you remove an AMI, check that no launch template or Auto Scaling group uses it. The group would fail the next time it needs a server.

## Automate it

Making images by hand is fine for learning. For real use:

| Tool | What it does |
|---|---|
| **EC2 Image Builder** | AWS service: a recipe, tests and a schedule; it builds, copies and shares. You pay only for the resources it uses |
| **Packer** (HashiCorp) | The same idea as code, also for other clouds |

A good routine is one new image each month with all updates, and then an **instance refresh** in the Auto Scaling group to replace the servers bit by bit.

## Clean up

```bash
aws ec2 disable-image-deregistration-protection --image-id "$AMI_ID"
aws ec2 deregister-image --image-id "$AMI_ID" --delete-associated-snapshots
aws ec2 deregister-image --region ap-southeast-1 --image-id "$COPY_ID" \
  --delete-associated-snapshots

# anything left behind?
aws ec2 describe-snapshots --owner-ids self --filters Name=tag:app,Values=notes-web \
  --query "Snapshots[].[SnapshotId,VolumeSize,Description]" --output table
```

If you turned protection on **with a cool-down**, you must wait 24 hours after turning it off. Remove the instance as shown in [topic 2](02-create-and-manage-an-instance.md#clean-up).

## Common mistakes

- **Secrets in the image**, then sharing it. Everyone with the AMI can read the disk.
- **A `create-image` on a live server** that reboots it in the middle of the day.
- **Deregistering without the snapshots**, and paying for years.
- **Names without a date or version**, so nobody knows which image is current.

---

← [Amazon Machine Images (AMI)](07-amazon-machine-images.md) | [Section overview](README.md) · [Quick view](notes.md)

---

← [Amazon Machine Images (AMI)](07-amazon-machine-images.md) | [Section overview](README.md) · [Quick view](notes.md)

---

← [Amazon Machine Images (AMI)](07-amazon-machine-images.md) | [Section overview](README.md) · [Quick view](notes.md)
