# Creating an Application Load Balancer with HTTPS

> Part of **VPC and networking** (GeeksforGeeks AWS tutorial, section 10). Notes are in my own words.

> **Billable lab.** The load balancer (per hour, plus capacity units), its public IPv4 addresses and two small instances cost money. It uses `notes-vpc` from [topic 2](02-create-a-custom-vpc.md); no NAT gateway is needed. Do the clean up.

```text
Internet ──443──► ALB (public subnets) ──8080──► 2 servers (private subnets)
```

The terms are explained in [load balancers](13-load-balancers.md).

## Step 1: security groups

```bash
export AWS_REGION=ap-south-1
VPC_ID=$(aws ec2 describe-vpcs --filters Name=tag:Name,Values=notes-vpc \
  --query 'Vpcs[0].VpcId' --output text)
subnet() {
  aws ec2 describe-subnets --filters "Name=vpc-id,Values=$VPC_ID" "Name=tag:Name,Values=$1" \
    --query 'Subnets[0].SubnetId' --output text
}
PUB_A=$(subnet notes-public-a);   PUB_B=$(subnet notes-public-b)
PRIV_A=$(subnet notes-private-a); PRIV_B=$(subnet notes-private-b)

LB_SG=$(aws ec2 create-security-group --vpc-id "$VPC_ID" --group-name notes-lb-sg \
  --description "Load balancer" --query GroupId --output text)
WEB_SG=$(aws ec2 create-security-group --vpc-id "$VPC_ID" --group-name notes-web-sg \
  --description "Web servers" --query GroupId --output text)

for port in 80 443; do
  aws ec2 authorize-security-group-ingress --group-id "$LB_SG" \
    --protocol tcp --port "$port" --cidr 0.0.0.0/0
done
aws ec2 authorize-security-group-ingress --group-id "$WEB_SG" \
  --protocol tcp --port 8080 --source-group "$LB_SG"
```

`0.0.0.0/0` is right here: 80 and 443 on a public load balancer are meant for everyone.

## Step 2: two web servers

```bash
cat > web.sh <<'EOT'
#!/bin/bash
mkdir -p /srv/web
echo "Hello from $(hostname)" > /srv/web/index.html
echo ok > /srv/web/health
cat > /etc/systemd/system/web.service <<'UNIT'
[Service]
User=nobody
ExecStart=/usr/bin/python3 -m http.server 8080 --directory /srv/web
Restart=always
[Install]
WantedBy=multi-user.target
UNIT
systemctl daemon-reload
systemctl enable --now web
EOT

server() {   # subnet
  aws ec2 run-instances --instance-type t4g.micro \
    --image-id resolve:ssm:/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-arm64 \
    --subnet-id "$1" --security-group-ids "$WEB_SG" --no-associate-public-ip-address \
    --user-data file://web.sh \
    --metadata-options HttpTokens=required,HttpEndpoint=enabled \
    --block-device-mappings 'DeviceName=/dev/xvda,Ebs={VolumeType=gp3,Encrypted=true}' \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=notes-web}]' \
    --query 'Instances[0].InstanceId' --output text
}
WEB_1=$(server "$PRIV_A")
WEB_2=$(server "$PRIV_B")
aws ec2 wait instance-running --instance-ids "$WEB_1" "$WEB_2"
```

## Step 3: target group

```bash
TG_ARN=$(aws elbv2 create-target-group --name notes-web-tg \
  --protocol HTTP --port 8080 --vpc-id "$VPC_ID" --target-type instance \
  --health-check-path /health --health-check-interval-seconds 15 \
  --healthy-threshold-count 2 --matcher HttpCode=200 \
  --query 'TargetGroups[0].TargetGroupArn' --output text)

aws elbv2 modify-target-group-attributes --target-group-arn "$TG_ARN" \
  --attributes Key=deregistration_delay.timeout_seconds,Value=30

aws elbv2 register-targets --target-group-arn "$TG_ARN" \
  --targets "Id=$WEB_1" "Id=$WEB_2"
```

**`instance` or `ip`?** Use `instance` for EC2, and `ip` for Fargate tasks. You can't change it later.

## Step 4: load balancer and first listener

```bash
ALB_ARN=$(aws elbv2 create-load-balancer --name notes-alb --type application \
  --scheme internet-facing --subnets "$PUB_A" "$PUB_B" --security-groups "$LB_SG" \
  --query 'LoadBalancers[0].LoadBalancerArn' --output text)
aws elbv2 modify-load-balancer-attributes --load-balancer-arn "$ALB_ARN" \
  --attributes Key=routing.http.drop_invalid_header_fields.enabled,Value=true

HTTP_LISTENER=$(aws elbv2 create-listener --load-balancer-arn "$ALB_ARN" \
  --protocol HTTP --port 80 \
  --default-actions "Type=forward,TargetGroupArn=$TG_ARN" \
  --query 'Listeners[0].ListenerArn' --output text)

aws elbv2 wait load-balancer-available --load-balancer-arns "$ALB_ARN"
aws elbv2 wait target-in-service --target-group-arn "$TG_ARN"
```

Test it. Call it a few times and the name of the server changes:

```bash
ALB_DNS=$(aws elbv2 describe-load-balancers --load-balancer-arns "$ALB_ARN" \
  --query 'LoadBalancers[0].DNSName' --output text)
for i in 1 2 3 4; do curl -s "http://$ALB_DNS/"; done
```

Output looks like this (example):

```text
Hello from ip-10-20-10-41.ap-south-1.compute.internal
Hello from ip-10-20-11-87.ap-south-1.compute.internal
```

Does it hang or say 502/503? Ask why the targets are not healthy:

```bash
aws elbv2 describe-target-health --target-group-arn "$TG_ARN" \
  --query 'TargetHealthDescriptions[].[Target.Id,TargetHealth.State,TargetHealth.Reason]' \
  --output table
```

| Reason | Meaning |
|---|---|
| `Target.Timeout` | Security group, or the app isn't running |
| `Target.ResponseCodeMismatch` | The health page doesn't answer 200 |
| `Target.FailedHealthChecks` | Nothing listens on the port, or the answer is broken |
| `Elb.RegistrationInProgress` | Just wait |

## Step 5: HTTPS

You need a domain of your own with a public hosted zone in [Route 53](12-route-53.md). First ask ACM for a certificate, in the **same Region** as the load balancer:

```bash
DOMAIN=yourdomain.in        # change me
ZONE_ID=$(aws route53 list-hosted-zones-by-name --dns-name "$DOMAIN" \
  --query 'HostedZones[0].Id' --output text)

CERT_ARN=$(aws acm request-certificate --domain-name "app.$DOMAIN" \
  --validation-method DNS --query CertificateArn --output text)
```

ACM wants proof that the domain is yours: a CNAME with a value it gives you.

```bash
read -r V_NAME V_VALUE <<< "$(aws acm describe-certificate --certificate-arn "$CERT_ARN" \
  --query 'Certificate.DomainValidationOptions[0].ResourceRecord.[Name,Value]' --output text)"

cat > validate.json <<EOT
{ "Changes": [{ "Action": "UPSERT", "ResourceRecordSet": {
    "Name": "$V_NAME", "Type": "CNAME", "TTL": 300,
    "ResourceRecords": [{ "Value": "$V_VALUE" }] } }] }
EOT
aws route53 change-resource-record-sets --hosted-zone-id "$ZONE_ID" \
  --change-batch file://validate.json
aws acm wait certificate-validated --certificate-arn "$CERT_ARN"
```

If the first command prints `None`, wait a few seconds and repeat it. **Keep this CNAME**: ACM uses it again for every renewal.

Now the HTTPS listener, and turn port 80 into a redirect:

```bash
aws elbv2 create-listener --load-balancer-arn "$ALB_ARN" \
  --protocol HTTPS --port 443 \
  --certificates "CertificateArn=$CERT_ARN" \
  --ssl-policy ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09 \
  --default-actions "Type=forward,TargetGroupArn=$TG_ARN"

aws elbv2 modify-listener --listener-arn "$HTTP_LISTENER" \
  --default-actions 'Type=redirect,RedirectConfig={Protocol=HTTPS,Port=443,StatusCode=HTTP_301}'
```

**Always give `--ssl-policy`.** Without it the CLI uses `ELBSecurityPolicy-2016-08`, an old policy that still allows old TLS versions. The one above is what the console uses and AWS recommends (December 2026): TLS 1.3 and 1.2, with post-quantum key exchange for clients that support it.

Last, the name. An alias record needs the load balancer's **own** zone id, not yours:

```bash
ALB_ZONE=$(aws elbv2 describe-load-balancers --load-balancer-arns "$ALB_ARN" \
  --query 'LoadBalancers[0].CanonicalHostedZoneId' --output text)
cat > alias.json <<EOT
{ "Changes": [{ "Action": "UPSERT", "ResourceRecordSet": {
    "Name": "app.$DOMAIN", "Type": "A",
    "AliasTarget": {
      "HostedZoneId": "$ALB_ZONE",
      "DNSName": "$ALB_DNS",
      "EvaluateTargetHealth": true } } }] }
EOT
aws route53 change-resource-record-sets --hosted-zone-id "$ZONE_ID" \
  --change-batch file://alias.json

curl -sI "http://app.$DOMAIN/"      # expect 301 and a https:// address
curl -s "https://app.$DOMAIN/"
```

## More rules

Send `/api/*` somewhere else, or show a maintenance page:

```bash
aws elbv2 create-rule --listener-arn "$HTTP_LISTENER" --priority 10 \
  --conditions 'Field=path-pattern,Values=/old/*' \
  --actions 'Type=fixed-response,FixedResponseConfig={StatusCode=410,ContentType=text/plain,MessageBody=Gone}'
```

For an API you would use `Type=forward` with the API's own target group. The ALB does not remove `/api` from the path: your app gets the full `/api/users`.

## With an Auto Scaling group

In real life you don't register servers by hand. Connect the [group](08-create-an-auto-scaling-group.md) to the target group, and it adds and removes its servers itself:

```bash
# no-run  (needs the group from topic 8, and port 8080 open from notes-lb-sg)
aws autoscaling attach-traffic-sources --auto-scaling-group-name notes-web \
  --traffic-sources "Identifier=$TG_ARN,Type=elbv2"
aws autoscaling update-auto-scaling-group --auto-scaling-group-name notes-web \
  --health-check-type ELB --health-check-grace-period 120
```

The second command matters: now a server whose **app** is dead gets replaced, not only one whose machine is dead.

## In the console

EC2 → Target Groups → Create. Then EC2 → Load Balancers → Create → Application Load Balancer: internet-facing, the VPC, two **public** subnets, the security group, and a listener that forwards to the target group. The **Resource map** tab shows the whole chain and marks unhealthy targets.

## Common mistakes

- **ALB in private subnets** but `internet-facing`: it never answers from outside.
- **The app listens on `127.0.0.1`.** It must listen on `0.0.0.0`.
- **The app builds `http://` links** although the visitor uses HTTPS. Tell it to trust `X-Forwarded-Proto` (Express: `app.set('trust proxy', 1)`).
- **A certificate in another Region.** Only CloudFront needs `us-east-1`; an ALB needs its own Region.

## Clean up

```bash
aws elbv2 delete-load-balancer --load-balancer-arn "$ALB_ARN"
aws elbv2 wait load-balancers-deleted --load-balancer-arns "$ALB_ARN"
aws elbv2 delete-target-group --target-group-arn "$TG_ARN"
aws ec2 terminate-instances --instance-ids "$WEB_1" "$WEB_2"
aws ec2 wait instance-terminated --instance-ids "$WEB_1" "$WEB_2"
aws ec2 delete-security-group --group-id "$WEB_SG"
aws ec2 delete-security-group --group-id "$LB_SG"

for f in alias validate; do
  sed 's/UPSERT/DELETE/' "$f.json" > "$f-delete.json"
  aws route53 change-resource-record-sets --hosted-zone-id "$ZONE_ID" \
    --change-batch "file://$f-delete.json"
done
aws acm delete-certificate --certificate-arn "$CERT_ARN"
rm -f web.sh alias*.json validate*.json
```

Listeners and rules disappear with the load balancer. If the last security group is still "in use", wait a minute: the load balancer's network interfaces need a moment to go. When you have finished the whole section, delete the VPC with the clean up of [topic 2](02-create-a-custom-vpc.md).

---

← [Load balancers: ALB, NLB, GWLB](13-load-balancers.md) | [Section overview](README.md) · [Quick view](notes.md)
