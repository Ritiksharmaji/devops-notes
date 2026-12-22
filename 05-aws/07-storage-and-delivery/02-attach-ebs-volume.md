# Attach an EBS volume to EC2

> Part of **AWS storage and content delivery** (GeeksforGeeks AWS tutorial, section 7). Notes are in my own words.

**Billable:** the volume is charged from creation until you delete it, attached or not. You also need a running Linux instance (see [EC2](../03-ec2/README.md)); this page uses Amazon Linux 2023.

```text
create volume -> attach -> find the device -> format (only if empty!) -> mount -> fstab
   (AWS side)                (inside the server) -------------------------------->
```

## 1. Create the volume in the same AZ

```bash
export AWS_REGION=ap-south-1
INSTANCE_ID=i-0123456789abcdef0      # your instance

AZ=$(aws ec2 describe-instances --instance-ids "$INSTANCE_ID" \
  --query 'Reservations[0].Instances[0].Placement.AvailabilityZone' --output text)

VOLUME_ID=$(aws ec2 create-volume \
  --availability-zone "$AZ" --size 10 --volume-type gp3 --encrypted \
  --tag-specifications 'ResourceType=volume,Tags=[{Key=Name,Value=notes-data}]' \
  --query VolumeId --output text)

aws ec2 wait volume-available --volume-ids "$VOLUME_ID"
```

Always write `--volume-type gp3`. Without it the CLI still creates **gp2**.

**In the console:** EC2 → Volumes → Create volume → choose the instance's AZ.

## 2. Attach it

```bash
aws ec2 attach-volume --volume-id "$VOLUME_ID" --instance-id "$INSTANCE_ID" --device /dev/sdf
aws ec2 wait volume-in-use --volume-ids "$VOLUME_ID"
```

Use `/dev/sdf` to `/dev/sdp` for data disks.

## 3. Find it inside the server

Connect with Session Manager (no open SSH port needed):

```bash
# no-run  (interactive)
aws ssm start-session --target i-0123456789abcdef0
```

```bash
# no-run  (on the instance)
sudo lsblk -f
```

Output looks like this (example):

```text
NAME          FSTYPE LABEL UUID                                 MOUNTPOINTS
nvme0n1
├─nvme0n1p1   xfs    /     90e29211-…                           /
└─nvme0n1p128 vfat         …
nvme1n1
```

**The name changed.** You asked for `/dev/sdf`, but on modern (Nitro) instances disks are called `/dev/nvme…n1`, and the order can change after a reboot. Amazon Linux also makes a link, so `ls -l /dev/sdf` shows the real device. The volume id is the disk's serial number:

```bash
# no-run  (on the instance)
lsblk -o NAME,SIZE,SERIAL
```

`nvme1n1` has no `FSTYPE`: it is empty.

## 4. Format, only if it is empty

```bash
# no-run  (on the instance)
sudo file -s /dev/nvme1n1
```

- Answer `data` → no file system. Format it.
- Answer `XFS filesystem…` → **it has data. Do not format.** This is the case for a volume made from a snapshot.

```bash
# no-run  (on the instance; mkfs ERASES the disk)
sudo mkfs -t xfs /dev/nvme1n1
```

## 5. Mount

```bash
# no-run  (on the instance)
sudo mkdir -p /data
sudo mount /dev/nvme1n1 /data
sudo chown ec2-user:ec2-user /data
df -hT /data
```

## 6. Mount again after every reboot

A manual mount is gone after a reboot. Add a line to `/etc/fstab`. Use the **UUID**, because device names can change.

```bash
# no-run  (on the instance)
sudo cp /etc/fstab /etc/fstab.bak
UUID=$(sudo blkid -s UUID -o value /dev/nvme1n1)
echo "UUID=$UUID  /data  xfs  defaults,nofail  0  2" | sudo tee -a /etc/fstab

sudo umount /data
sudo mount -a          # test it NOW, not at the next reboot
df -h /data
```

`nofail` is important: without it, a missing disk or a typo can stop the server from booting.

## 7. Grow it without downtime

First AWS, then the server. Many people forget the second half.

```bash
aws ec2 create-snapshot --volume-id "$VOLUME_ID" --description "before resize"
aws ec2 modify-volume --volume-id "$VOLUME_ID" --size 20
aws ec2 describe-volumes-modifications --volume-ids "$VOLUME_ID" \
  --query 'VolumesModifications[0].[ModificationState,Progress]' --output text
```

As soon as the state is `optimizing`, the new size can be used:

```bash
# no-run  (on the instance)
sudo lsblk                          # the disk is bigger, the file system is not yet
sudo growpart /dev/nvme0n1 1        # only if the disk has partitions (the root disk does)
sudo xfs_growfs -d /data            # XFS: give the mount point
sudo resize2fs /dev/nvme1n1         # ext4 instead: give the device
```

Our data disk has no partition, so skip `growpart`.

- You can't cancel a change, and you can't shrink.
- You can change a volume up to **four times in 24 hours**, and each change must finish first. (Older texts say "wait 6 hours".)
- You can change the type the same way: `aws ec2 modify-volume --volume-id … --volume-type gp3`.

**Need a smaller disk?** Create a small volume, copy with `rsync`, then swap.

## Problems

| Symptom | Reason |
|---|---|
| Attach fails with `InvalidVolume.ZoneMismatch` | Volume and instance are in different AZs |
| Volume stays `attaching` | Device name already used, or an instance problem. Try another name |
| `wrong fs type, bad option` | Disk is not formatted, or you mounted the disk instead of its partition (`nvme1n1p1`) |
| `df` shows the old size | File system not grown (`xfs_growfs` / `resize2fs`) |
| Server doesn't boot after an `fstab` edit | Typo or no `nofail`. Attach the root disk to another instance and fix the file |
| `target is busy` on unmount | A program uses the folder: `sudo lsof +f -- /data` |

## Clean up

Unmount first, or you may lose the last writes:

```bash
# no-run  (on the instance)
sudo sed -i '\|/data|d' /etc/fstab
sudo umount /data
```

```bash
aws ec2 detach-volume --volume-id "$VOLUME_ID"
aws ec2 wait volume-available --volume-ids "$VOLUME_ID"
for snap in $(aws ec2 describe-snapshots --owner-ids self \
  --filters Name=volume-id,Values="$VOLUME_ID" --query 'Snapshots[].SnapshotId' --output text); do
  aws ec2 delete-snapshot --snapshot-id "$snap"
done
aws ec2 delete-volume --volume-id "$VOLUME_ID"
```

---

← [Amazon EBS](01-ebs.md) | [Section overview](README.md) · [Quick view](notes.md) | [EBS snapshots](03-ebs-snapshots.md) →
