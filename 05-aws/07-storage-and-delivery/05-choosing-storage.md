# Choosing storage: S3, EBS, EFS, instance store, FSx

> Part of **AWS storage and content delivery** (GeeksforGeeks AWS tutorial, section 7). Notes are in my own words.

The tutorial compares "EBS vs EFS" and "S3 vs EBS" on two pages. One table answers both, and I added the two that are missing.

## Three kinds of storage

```text
Block   = a raw disk.        "Write these 4 KB at position 81920."      EBS, instance store
File    = a shared folder.   "Open /shared/a.txt and append a line."    EFS, FSx
Object  = a web store.       "PUT this whole file under this key."      S3
```

## The big table

| | **S3** | **EBS** | **EFS** | **Instance store** | **FSx** |
|---|---|---|---|---|---|
| Kind | Object | Block | File (NFS) | Block | File (SMB, NFS, Lustre…) |
| Reached by | HTTPS API, from anywhere | One instance (normally) | Many clients at once | Only the instance it sits in | Many clients at once |
| Where the data is | ≥ 3 AZs (most classes) | One AZ (or two, Multi-AZ volume) | Several AZs, or one | One physical machine | One or two AZs |
| Size | No limit; object up to 48.8 TiB | Up to 64 TiB per volume | Grows alone; file up to 47.9 TiB | Fixed by instance type | You choose, or elastic, by type |
| Capacity planning | None | You set a size | None | None | Usually yes |
| Latency | ~100–200 ms for first byte | under 1 ms to a few ms | ~1 ms read, ~3 ms write at best | Lowest | Around 1 ms or less |
| Change part of a file | No, replace the object | Yes | Yes | Yes | Yes |
| Boot an OS | No | Yes | No | Only very old types | No |
| Survives instance stop | Yes | Yes | Yes | **No** | Yes |
| You pay for | Stored GB, requests, traffic out | Provisioned GB, extra IOPS | Stored GB, data read and written | Included in the instance price | Storage, throughput, backups |
| Relative price per GB | Lowest | Middle | Higher than EBS | – | Depends on type |

## EBS vs EFS

The question behind it: **does more than one server need these files?**

- **No** → EBS. Faster, cheaper per GB, works for databases and as boot disk.
- **Yes, on Linux** → EFS. Also when containers move between machines and AZs.

Classic example: WordPress on one server → EBS. WordPress on an Auto Scaling group → code in the image, `wp-content/uploads` on EFS (or better, S3 with a plugin), database in [RDS](../rds.md).

## S3 vs EBS

The question behind it: **does a program need a disk, or do you need a place for files?**

- A database, an operating system, a build folder → **EBS**. They write small parts all the time.
- Images, videos, backups, logs, exports → **S3**. Written once, read by many, and no server has to run.

Classic mistake: saving user uploads on the EBS disk of a web server. It works until you add a second server.

## Instance store: fast and temporary

Some instance types (often with a **d** in the name, like `c7gd`) have NVMe disks **inside the host machine**. No network in between, so they are very fast, and they are included in the price.

| Event | Is the data still there? |
|---|---|
| Reboot | Yes |
| **Stop**, hibernate or terminate | **No, erased** |
| Change of instance type | No |
| Disk or host fails | No |

You can only get them at launch. Use them for caches, scratch files, sort space, or systems that keep copies on other nodes. Never for the only copy.

## FSx: file systems from other worlds

**Amazon FSx** runs four well-known file systems as a managed service:

| FSx for… | Choose it when |
|---|---|
| **Windows File Server** | Windows servers need SMB shares and Active Directory |
| **NetApp ONTAP** | You come from NetApp, or need NFS, SMB and iSCSI together |
| **OpenZFS** | You come from ZFS or Linux file servers and need low latency, snapshots, clones |
| **Lustre** | Supercomputing and AI training: enormous throughput, can be linked to S3 |

## S3 as a file system

"I want S3 prices but my program wants files." Options:

- **S3 Files** (2026): a managed NFS file system on top of a bucket, with a fast layer for active data. Mount it on EC2, ECS, EKS or Lambda. You pay for the fast layer and access to it, plus normal S3.
- **Mountpoint for Amazon S3**: a free client. Good for reading large files in order; it can't edit files in place.
- **S3 File Gateway**: for servers **outside** AWS. See [Storage Gateway](11-storage-gateway.md).

## Decide in ten seconds

```text
Boot disk or database files on EC2?        -> EBS (gp3)
Uploads, backups, static files, logs?      -> S3
Shared folder for Linux servers?           -> EFS
Shared folder for Windows servers?         -> FSx for Windows File Server
Scratch space, as fast as possible?        -> Instance store
HPC or AI training on huge data?           -> FSx for Lustre
Program needs files, data lives in S3?     -> S3 Files
Relational database?                       -> none of these: use RDS
```

Real systems mix them: EBS for the server's disk, S3 for uploads, EFS only where a shared folder is really needed.

## Common mistakes

- **EFS as "a bigger EBS"** for one server: higher price, slower.
- **S3 for a SQLite file.** No in-place writes and no locking.
- **Important data on instance store**, then someone stops the instance.
- **Comparing only the price per GB.** EBS bills empty space; S3 bills requests; EFS bills access.

---

← [Amazon EFS](04-efs.md) | [Section overview](README.md) · [Quick view](notes.md) | [S3 Glacier](06-s3-glacier.md) →
