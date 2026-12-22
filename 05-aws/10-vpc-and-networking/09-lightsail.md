# Amazon Lightsail

> Part of **VPC and networking** (GeeksforGeeks AWS tutorial, section 10). Notes are in my own words.

> **Billable lab.** A Lightsail instance is charged until you **delete** it, also while it is stopped. New AWS customers can use their Free Tier credits for it.

## What it is

**Lightsail** is the simple side of AWS: a virtual server (VPS) with disk, data transfer and a firewall for **one fixed monthly price**, on a small console of its own. Think of DigitalOcean or Hostinger, but inside AWS.

The normal AWS way to get one small website online means choosing a VPC, subnet, security group, instance type, disk and Elastic IP, and then guessing the bill. Lightsail hides all that.

It also offers managed MySQL and PostgreSQL databases, load balancers, container services, object storage buckets, block disks, CDN distributions, DNS zones and snapshots, all with plain plans.

## Lightsail, EC2 or Elastic Beanstalk?

| | **Lightsail** | **EC2** | **Elastic Beanstalk** |
|---|---|---|---|
| You get | A ready server with a plan | Building blocks, full control | A platform for your code, on top of EC2 |
| Price | Fixed per month, with a transfer allowance | Per second and per GB, for each part | The EC2, ALB and other resources below it |
| Network | Hidden; can be peered with your default VPC | Your own VPC | Your own VPC |
| Auto Scaling | No | Yes | Yes |
| IAM role on the server | No instance profile of your own | Yes | Yes |
| Best for | Blog, portfolio, small shop, test server | Anything serious or unusual | Web app without managing the parts |

## Lab: an Nginx server

### 1. Choose a plan and an image

A **bundle** is the size and price, a **blueprint** is the image. Ids differ per Region, so ask for them:

```bash
export AWS_REGION=ap-south-1
aws lightsail get-blueprints \
  --query 'blueprints[?isActive].[blueprintId,name,type]' --output table

aws lightsail get-bundles \
  --query 'bundles[?isActive].[bundleId,price,ramSizeInGb,cpuCount,publicIpv4AddressCount]' \
  --output table

# the cheapest Linux plan that has a public IPv4 address
BUNDLE=$(aws lightsail get-bundles --output text --query \
  'sort_by(bundles[?isActive && publicIpv4AddressCount==`1` && contains(supportedPlatforms, `"LINUX_UNIX"`)], &price)[0].bundleId')
```

Plans without a public IPv4 address are cheaper, but then visitors need IPv6.

### 2. Create it

```bash
cat > setup.sh <<'EOT'
#!/bin/bash
dnf install -y nginx
echo "Hello from Lightsail" > /usr/share/nginx/html/index.html
systemctl enable --now nginx
EOT

aws lightsail create-instances --instance-names notes-web \
  --availability-zone ap-south-1a \
  --blueprint-id amazon_linux_2023 --bundle-id "$BUNDLE" \
  --user-data file://setup.sh

aws lightsail get-instance-state --instance-name notes-web --query state.name --output text
```

### 3. A fixed address

The normal public IP changes when you stop and start the server. A **static IP** stays:

```bash
aws lightsail allocate-static-ip --static-ip-name notes-ip
aws lightsail attach-static-ip --static-ip-name notes-ip --instance-name notes-web
IP=$(aws lightsail get-static-ip --static-ip-name notes-ip \
  --query staticIp.ipAddress --output text)
curl -s "http://$IP/"
```

It is free while attached. An **unattached** static IP is charged.

### 4. Close the firewall

By default Lightsail opens port 22 (SSH) to **the whole world**. Allow only yourself, and open 443 for the site. This command **replaces** the full list:

```bash
MY_IP=$(curl -s https://checkip.amazonaws.com)
cat > ports.json <<EOT
[
  { "fromPort": 80,  "toPort": 80,  "protocol": "tcp", "cidrs": ["0.0.0.0/0"] },
  { "fromPort": 443, "toPort": 443, "protocol": "tcp", "cidrs": ["0.0.0.0/0"] },
  { "fromPort": 22,  "toPort": 22,  "protocol": "tcp", "cidrs": ["$MY_IP/32"], "cidrListAliases": ["lightsail-connect"] }
]
EOT
aws lightsail put-instance-public-ports --instance-name notes-web \
  --port-infos file://ports.json
```

`lightsail-connect` keeps the SSH button in the browser console working. The Lightsail firewall has rules for IPv4 and IPv6 **separately**.

### 5. Backup

```bash
aws lightsail create-instance-snapshot --instance-name notes-web \
  --instance-snapshot-name notes-web-1
aws lightsail enable-add-on --resource-name notes-web \
  --add-on-request 'addOnType=AutoSnapshot,autoSnapshotAddOnRequest={snapshotTimeOfDay=20:00}'
```

The time is in UTC. Snapshots are charged per GB. You also use them to move to a **bigger** plan: make a snapshot, create a new instance from it, move the static IP. You can't go to a smaller plan that way.

## WordPress in a few clicks

1. Lightsail console → **Create instance** → Linux → **WordPress**, choose a plan, create.
2. Attach a static IP, and point your domain to it.
3. Open the instance → **Set up your website**. The guide installs a free Let's Encrypt certificate and redirects HTTP to HTTPS. Port 22 must be open to all **while it runs**; close it afterwards.
4. Get the first admin password with **Retrieve default password**, sign in at `/wp-admin`, and change it.

**Old tutorials** use the image *WordPress certified by Bitnami*. Since 19 November 2026 you can't create new instances from it; existing ones keep running. Use the **WordPress** blueprint. File paths and the password file in Bitnami guides don't apply to it.

## When to move to EC2 or containers

Move when you need automatic scaling, an IAM role for the server, private subnets, or an instance type that Lightsail doesn't have. The way out is built in: **export the snapshot to EC2** (`export-snapshot`), and it becomes an AMI and EBS snapshot.

To reach RDS or other things in your **default VPC** from Lightsail, turn on VPC peering in the Lightsail account settings (`aws lightsail peer-vpc`). It works only with the default VPC of that Region.

## Common mistakes

- **Stopping the server to save money.** A stopped one costs the same. Make a snapshot and delete it.
- **Forgetting the IPv6 firewall** after closing SSH for IPv4.
- **Using more than the transfer allowance.** Traffic in and out both count towards it, and extra outgoing traffic is charged.
- **Looking for it in the EC2 console.** Lightsail resources appear only in Lightsail.
- **Deleting the instance but not** the static IP and the snapshots. They stay and cost money.

## Clean up

```bash
aws lightsail disable-add-on --resource-name notes-web --add-on-type AutoSnapshot
aws lightsail delete-instance --instance-name notes-web
aws lightsail release-static-ip --static-ip-name notes-ip
aws lightsail delete-instance-snapshot --instance-snapshot-name notes-web-1
rm -f setup.sh ports.json
```

Prices: [Lightsail pricing](https://aws.amazon.com/lightsail/pricing/).

---

← [Creating an Auto Scaling group](08-create-an-auto-scaling-group.md) | [Section overview](README.md) · [Quick view](notes.md) | [AWS CloudFormation](10-cloudformation.md) →
