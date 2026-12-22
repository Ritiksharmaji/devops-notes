# AWS Snowball and the Snow family

> Part of **AWS storage and content delivery** (GeeksforGeeks AWS tutorial, section 7). Notes are in my own words.

> **Status (22 December 2026): you can't start with Snowball any more.** It closed to new customers on 7 November 2025, and AWS ends support for all Snowball devices in its commercial Regions on **31 December 2026**. After that date the Snow console is gone too (GovCloud customers with active jobs are an exception). Learn the idea for interviews; use the alternatives below for real work.

## The idea

A very large amount of data can take months over the internet. So AWS sent you a **box**: a strong, encrypted storage device. You copied the data in your own network and sent the box back by truck.

When does a box beat a cable? Calculate:

```text
days = data in TB x 8,000,000 / (speed in Mbit/s x 0.8 x 86,400)
                                              ^ you rarely get 100 % of the line
```

| Data | 100 Mbit/s | 1 Gbit/s | 10 Gbit/s |
|---|---|---|---|
| 1 TB | 1.2 days | 3 hours | 17 minutes |
| 10 TB | 12 days | 1.2 days | 3 hours |
| 100 TB | 116 days | 12 days | 1.2 days |
| 1 PB | 3 years | 116 days | 12 days |

The old rule of thumb was: if it takes more than a week online, think of shipping.

## The family, and what happened to it

| Device | What it was | Status |
|---|---|---|
| **Snowcone** | Small box, a few kilograms, 8 TB HDD or 14 TB SSD | Discontinued November 2024 |
| **Snowball Edge Storage Optimized** | Suitcase size, up to 210 TB, for moving data | No new customers; support ends 31 December 2026 |
| **Snowball Edge Compute Optimized** | The same with more CPU, to run EC2 and Kubernetes at remote places | The same |
| **Snowmobile** | A shipping container on a truck, up to 100 PB | Retired 2024 |

## How a job worked

```text
1. Order a job in the console        5. Send it back (the E Ink display is the label)
2. AWS ships the device              6. AWS imports the data into your S3 bucket
3. Connect it, unlock it             7. AWS erases the device
4. Copy files (S3 API or NFS)        8. You get a report
```

Data was always encrypted, with keys from KMS that never travelled on the device. It worked in both directions (import to S3 and export from S3).

## What to use now

| Situation | Use |
|---|---|
| Copy files over the network, once or regularly | **AWS DataSync** |
| Line too slow, but it is a long project | **Direct Connect** plus DataSync |
| Data is on your own disks and must go in fast | **AWS Data Transfer Terminal** |
| Physical shipping | AWS **Partners** in the Marketplace, such as Seagate |
| Servers in your building all the time need cloud storage | [Storage Gateway](11-storage-gateway.md) |
| Compute at a remote site | **AWS Outposts** (racks or servers) |
| Move databases | AWS Database Migration Service (DMS) |
| A few TB from a laptop or server | `aws s3 sync`, with S3 Transfer Acceleration for far Regions |

### DataSync

A managed copy service. For a source outside AWS you install an **agent** (a virtual machine) near the data.

- From NFS, SMB, HDFS, object storage and other clouds (Google, Azure, Cloudflare R2 and more) to S3, EFS or FSx, and also back or between AWS services.
- It copies only changes, compresses, encrypts, **checks** the result, and can run on a schedule or with a speed limit.
- One task can fill a 10 Gbit/s line. You pay per GB copied.

Compared with `aws s3 sync`: for one folder the CLI is fine. For millions of files, file permissions, schedules and verification take DataSync.

### Data Transfer Terminal

A room in a city with a very fast line to AWS. You book a time, bring your own disks, upload, and take them home again. Today only **AWS Enterprise Support** customers can book it directly; others must ask AWS Support.

## In an interview

Old exam questions still expect "Snowball" when they say *hundreds of terabytes* and *slow or no internet*. A good answer today:

> "Classically that is Snowball Edge, but it is closed. I would calculate the transfer time first, then use DataSync, with Direct Connect if the line is too small, or a partner's shipping device."

## Common mistakes

- **Planning a new project with Snowball** because a tutorial says so.
- **Ignoring data that changes** during a long copy. Do a first full copy, then small differences, then a short stop for the last one.
- **Mixing up bits and bytes.** 1 Gbit/s is about 125 MB/s at best.
- **Forgetting requests.** Millions of tiny files cost requests and time; pack them first.

---

← [CloudFront for a private S3 bucket](09-cloudfront-for-private-s3.md) | [Section overview](README.md) · [Quick view](notes.md) | [Storage Gateway](11-storage-gateway.md) →
