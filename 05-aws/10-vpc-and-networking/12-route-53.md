# Amazon Route 53

> Part of **VPC and networking** (GeeksforGeeks AWS tutorial, section 10). Notes are in my own words.

> **Billable lab.** A hosted zone costs $0.50 per month for each of the first 25 (pricing page, December 2026), charged when you create it, but **not if you delete it within 12 hours**. Health checks and most queries are charged too.

## What it does

The name comes from port **53**, the DNS port. Route 53 has three jobs:

1. **Domain registration**: buy or move a domain.
2. **Authoritative DNS**: answer questions about your zones.
3. **Health checks**: watch your endpoints and take broken ones out of the answers.

New to records and TTL? Read [DNS basics](11-dns-basics.md) first.

Route 53 is a **global** service: you don't choose a Region.

## Hosted zones

A **hosted zone** is the container for the records of one domain.

| | **Public** | **Private** |
|---|---|---|
| Who can ask | The whole internet | Only the VPCs you connect to it |
| Use | `shop.example.com` | `db.notes.internal` |
| Needs | NS set at the registrar | `enableDnsSupport` and `enableDnsHostnames` on in the VPC |

You can have both for the same name (**split-horizon**): staff inside the VPC get the private address, everyone else the public one.

## Lab: a public zone

Use a domain that you own. Changing the name servers is only needed if it should really go live.

```bash
DOMAIN=yourdomain.in        # change me
ZONE_ID=$(aws route53 create-hosted-zone --name "$DOMAIN" \
  --caller-reference "notes-$(date +%s)" \
  --query HostedZone.Id --output text)

aws route53 get-hosted-zone --id "$ZONE_ID" --query DelegationSet.NameServers
```

Put these four servers into the NS setting at your registrar. The zone already has its NS and SOA records.

### Create or change records

You send a **change batch**. All changes in it succeed or fail together. `UPSERT` means "create it, or update it if it's there":

```bash
cat > records.json <<EOT
{
  "Changes": [
    { "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "api.$DOMAIN", "Type": "A", "TTL": 300,
        "ResourceRecords": [{ "Value": "203.0.113.10" }] } },
    { "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "www.$DOMAIN", "Type": "CNAME", "TTL": 300,
        "ResourceRecords": [{ "Value": "api.$DOMAIN" }] } }
  ]
}
EOT
CHANGE_ID=$(aws route53 change-resource-record-sets --hosted-zone-id "$ZONE_ID" \
  --change-batch file://records.json --query ChangeInfo.Id --output text)
aws route53 wait resource-record-sets-changed --id "$CHANGE_ID"

aws route53 test-dns-answer --hosted-zone-id "$ZONE_ID" \
  --record-name "api.$DOMAIN" --record-type A
```

`test-dns-answer` asks Route 53 itself, so it works even before the registrar is changed.

## Alias records

A normal record holds an address. An **alias** is a Route 53 extra that points to an AWS resource, and Route 53 answers with its **current** IPs.

| | **CNAME** | **Alias** |
|---|---|---|
| At the apex (`example.com`) | No | **Yes** |
| Points to | Any name | Chosen AWS resources, or a record in the same zone |
| What the visitor gets | Another name, then a second question | The IP at once |
| TTL | You set it | Taken from the target |
| Query charge | Yes | Free for A/AAAA aliases to certain AWS resources (such as load balancers and CloudFront) |

Targets: ALB, NLB, CloudFront, API Gateway, S3 website, Elastic Beanstalk, Global Accelerator, interface endpoints and more. **Not** an EC2 instance: use an A record with an Elastic IP, or better, a load balancer.

**Rule:** if the target is an AWS resource that supports it, use an alias. The command for a load balancer is in [creating an ALB](14-create-an-alb.md).

## Routing policies

Several records can have the same name and type. The policy decides which one a visitor gets:

| Policy | Answers with | Example |
|---|---|---|
| **Simple** | The one record (can hold several values) | One site, one load balancer |
| **Weighted** | By share | 90 % old version, 10 % new |
| **Latency** | The Region with the lowest latency for the user | App in Mumbai and Frankfurt |
| **Failover** | Primary, or secondary if it's unhealthy | Main site and a static "sorry" page |
| **Geolocation** | By the user's country or continent | Language, legal rules |
| **Geoproximity** | By distance, with a **bias** to move the border | Shift traffic between Regions |
| **IP-based** | By the user's IP range | Known office or provider networks |
| **Multivalue answer** | Up to 8 healthy records at random | Simple spreading without a load balancer |
| **AZ-affinity** | A record in the caller's own AZ first | Less cross-AZ traffic, private zones |

**Latency or geolocation?** Latency is about **speed**. Geolocation is about **where the person is**, even if another Region is faster. With geolocation always add a **default** record, or people from other places get no answer.

DNS doesn't see load, and resolvers cache. "10 %" is roughly 10 % over many users, not exactly every tenth request. For exact shares use weighted target groups on an ALB.

### Weighted: a careful release

```bash
cat > weighted.json <<EOT
{
  "Changes": [
    { "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "app.$DOMAIN", "Type": "A", "TTL": 60,
        "SetIdentifier": "blue", "Weight": 90,
        "ResourceRecords": [{ "Value": "203.0.113.10" }] } },
    { "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "app.$DOMAIN", "Type": "A", "TTL": 60,
        "SetIdentifier": "green", "Weight": 10,
        "ResourceRecords": [{ "Value": "203.0.113.20" }] } }
  ]
}
EOT
aws route53 change-resource-record-sets --hosted-zone-id "$ZONE_ID" \
  --change-batch file://weighted.json
```

The share is weight ÷ sum of all weights. Weight 0 takes a record out.

## Health checks and failover

| Kind | Watches |
|---|---|
| **Endpoint** | A public URL or port. Checkers around the world call it every 30 seconds, or every 10 for extra money |
| **Private endpoint** | A target inside a VPC, through a check source in your VPC |
| **Calculated** | Other health checks: "at least 2 of 3 are fine" |
| **CloudWatch alarm** | The data behind an alarm |

For HTTP and HTTPS, a status 2xx or 3xx is healthy. After 3 failures in a row (the default threshold) a checker calls it unhealthy. Route 53 counts the endpoint as healthy when more than 18 % of its checkers can reach it.

```bash
cat > check.json <<EOT
{
  "Type": "HTTPS",
  "FullyQualifiedDomainName": "api.$DOMAIN",
  "Port": 443,
  "ResourcePath": "/health",
  "RequestInterval": 30,
  "FailureThreshold": 3
}
EOT
HC_ID=$(aws route53 create-health-check --caller-reference "notes-hc-$(date +%s)" \
  --health-check-config file://check.json --query HealthCheck.Id --output text)

cat > failover.json <<EOT
{
  "Changes": [
    { "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "shop.$DOMAIN", "Type": "A", "TTL": 60,
        "SetIdentifier": "main", "Failover": "PRIMARY", "HealthCheckId": "$HC_ID",
        "ResourceRecords": [{ "Value": "203.0.113.10" }] } },
    { "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "shop.$DOMAIN", "Type": "A", "TTL": 60,
        "SetIdentifier": "backup", "Failover": "SECONDARY",
        "ResourceRecords": [{ "Value": "203.0.113.20" }] } }
  ]
}
EOT
aws route53 change-resource-record-sets --hosted-zone-id "$ZONE_ID" \
  --change-batch file://failover.json
```

How long does a switch take? Time to notice (about 3 × 30 seconds) **plus** the TTL. So use a short TTL for failover records. For alias records to a load balancer set `EvaluateTargetHealth: true` instead of making a health check.

- **Active-passive** = failover policy: the second one waits.
- **Active-active** = any other policy with health checks: all work, and broken ones are left out.

## A private zone

```bash
export AWS_REGION=ap-south-1
VPC_ID=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=notes-vpc \
  --query 'Vpcs[0].VpcId' --output text)
PRIVATE_ZONE=$(aws route53 create-hosted-zone --name notes.internal \
  --vpc "VPCRegion=ap-south-1,VPCId=$VPC_ID" \
  --caller-reference "notes-int-$(date +%s)" \
  --query HostedZone.Id --output text)
```

Now a CNAME `db.notes.internal` can point to your RDS endpoint. If you restore the database under a new name, you change one record and not every app.

## Route 53 VPC Resolver

This is the DNS server that each VPC has (`10.20.0.2` in our VPC). For a company network you can add:

- an **inbound endpoint**: the office asks for names in AWS,
- an **outbound endpoint** with rules: AWS asks the office's DNS for names such as `corp.local`,
- **DNS Firewall**: block lookups of bad domains.

## Domains

Register or transfer under Route 53 → Registered domains. With the CLI (`aws route53domains`) use `--region us-east-1`. A new domain gets a hosted zone by itself. You can also keep the domain at GoDaddy or elsewhere and use only the DNS part.

## Common mistakes

- **Two hosted zones for one domain.** Records are in one, the registrar points to the other.
- **CNAME at the apex.** Use an alias.
- **A failover record without a health check.** It never switches.
- **Deleting a load balancer but not its record.** Someone else might get that address one day; remove old records.
- **Expecting Route 53 to be a load balancer.** It only gives out addresses.

## Clean up

A zone must be empty (except NS and SOA) before you delete it. To delete a record you send exactly the same data with `DELETE`:

```bash
for f in records weighted failover; do
  sed 's/UPSERT/DELETE/' "$f.json" > "$f-delete.json"
  aws route53 change-resource-record-sets --hosted-zone-id "$ZONE_ID" \
    --change-batch "file://$f-delete.json"
done
aws route53 delete-health-check --health-check-id "$HC_ID"
aws route53 delete-hosted-zone --id "$ZONE_ID"
aws route53 delete-hosted-zone --id "$PRIVATE_ZONE"
rm -f records*.json weighted*.json failover*.json check.json
```

If you changed the name servers at the registrar, set them back.

---

← [DNS basics](11-dns-basics.md) | [Section overview](README.md) · [Quick view](notes.md) | [Load balancers: ALB, NLB, GWLB](13-load-balancers.md) →
