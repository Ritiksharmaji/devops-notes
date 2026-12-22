# AWS Storage Gateway

> Part of **AWS storage and content delivery** (GeeksforGeeks AWS tutorial, section 7). Notes are in my own words.

> **Status (December 2026):** S3 File Gateway, Volume Gateway and Tape Gateway are available. **FSx File Gateway is closed to new customers.**

## What it is and why it exists

Many companies still have servers in their own building. Those programs know file shares, disks and tape drives, not the S3 API.

**Storage Gateway** is a virtual machine you run **next to those servers**. On the inside it looks like a normal file server, disk or tape library. On the outside it stores the data in AWS. A local **cache** keeps recently used data close, so reading stays fast.

```text
 Your building                                             AWS
 +--------------------------------------------+
 | App --NFS / SMB / iSCSI--> Gateway VM      | --HTTPS--> S3, EBS snapshots,
 |                            local cache     |            Glacier classes
 |                            upload buffer   |
 +--------------------------------------------+
```

It runs on VMware ESXi, Hyper-V, KVM or Nutanix AHV, as a hardware appliance from a reseller, or on an EC2 instance.

## The types

| Type | Your servers see | Data in AWS | Use it for | New customers |
|---|---|---|---|---|
| **S3 File Gateway** | A file share (NFS 3 and 4.1, SMB) | One file = one S3 object | File shares, database dumps, feeding a data lake | Yes |
| **Volume Gateway** | A disk (iSCSI) | Volumes in AWS-managed S3; EBS snapshots | Backup and DR of local disks | Yes |
| **Tape Gateway** | A tape library (iSCSI VTL) | Virtual tapes in S3 and Glacier classes | Replacing real tapes, with the same backup software | Yes |
| **FSx File Gateway** | A Windows share (SMB) | FSx for Windows | – | **No** |

### S3 File Gateway

The most useful one. A file `reports/a.pdf` on the share becomes the object `reports/a.pdf` in your bucket. Lambda or Athena can use it there, and lifecycle rules work as usual.

- Permissions and timestamps are saved as object metadata.
- If you change the bucket **directly**, the gateway does not notice by itself. Refresh its cache (`aws storagegateway refresh-cache`, or an automatic refresh time).
- Let only **one** gateway write to a prefix, or they overwrite each other.

### Volume Gateway

| Mode | Full data is | Local disk holds | Good when | Limits |
|---|---|---|---|---|
| **Cached** | In AWS | Only often used data | You want to buy less local storage | 32 TiB per volume, 32 volumes |
| **Stored** | In your building | Everything; AWS gets backups | All data must be fast | 16 TiB per volume, 32 volumes |

Backups are EBS snapshots, so in a disaster you can make an EBS volume from one (up to 16 TiB) and start on EC2. You can't see the volume's data in your own S3 bucket.

### Tape Gateway

The backup software (Veeam, NetBackup, Commvault and others) believes it writes tapes. "Ejecting" a tape moves it to Glacier Flexible Retrieval or Deep Archive. Nobody has to drive tapes to a safe.

## Set up an S3 File Gateway: the steps

I don't show a lab, because you need a virtual machine with at least one extra disk of 150 GB for the cache, and a gateway on EC2 is billed per hour.

1. **Console** → Storage Gateway → Create gateway → *Amazon S3 File Gateway*. Download the VM image, or launch it on EC2.
2. Add the **cache disk** to the VM. Give it a fixed IP address and a correct clock (NTP).
3. **Activate** it: the gateway gets linked to your account and Region.
4. Create a **file share**: bucket, protocol, an IAM role that may use only that bucket, and which clients may connect.
5. **Mount** it on a server:

```bash
# no-run  (on a server in your network; the bucket name is the export path)
sudo mkdir -p /mnt/share
sudo mount -t nfs -o nolock,hard 10.0.0.50:/notes-files-111122223333-ap-south-1-an /mnt/share
```

6. Watch `CachePercentDirty` and `CacheHitPercent` in CloudWatch. *Dirty* data is not in AWS yet.

After changes in the bucket itself:

```bash
SHARE_ARN=arn:aws:storagegateway:ap-south-1:111122223333:share/share-0123456789
aws storagegateway refresh-cache --file-share-arn "$SHARE_ARN" --folder-list / --recursive
```

To remove everything: delete the file share, delete the gateway (`aws storagegateway delete-gateway`), then the VM or EC2 instance with its disks, then the bucket. Deleting a gateway does not delete the S3 objects.

## Similar services

| Need | Service |
|---|---|
| Local programs use cloud storage **all the time** | **Storage Gateway** |
| **Move** or copy data, once or on a schedule | **DataSync** |
| Partners send files by SFTP | AWS Transfer Family |
| Servers **inside** AWS need files from a bucket | S3 Files, Mountpoint for S3 |
| Servers inside AWS share a folder | EFS or FSx |

Often both: DataSync moves the old files, then the File Gateway gives daily access.

## What you pay for

Data written through the gateway, the storage behind it (S3, snapshots, tapes), requests, and data read back from AWS. A gateway on EC2 also costs the instance and its disks. Prices: <https://aws.amazon.com/storagegateway/pricing/>

## Common mistakes

- **Cache too small.** Every read goes to AWS and users say "the share is slow".
- **Thinking a cached volume works without internet.** Only what is in the cache does.
- **Lifecycle to Glacier Flexible or Deep Archive** under a file share. Opening such a file gives an I/O error until you restore it.
- **Turning off the VM with dirty cache.** The last files are not in AWS yet.
- **Using it as a migration tool** for 100 TB. That is DataSync's job.

---

← [Snow family](10-snow-family.md) | [Section overview](README.md) · [Quick view](notes.md)
