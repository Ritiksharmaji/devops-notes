# CloudWatch Synthetics

> Part of **Monitoring** (GeeksforGeeks AWS tutorial, section 13). Notes are in my own words.

## What it is

**CloudWatch Synthetics** runs a small script again and again that behaves like a user: open the page, log in, put something in the cart. Such a script is a **canary** (miners took canary birds along as an early warning for gas).

Why, if you already have metrics? At 3 a.m. nobody uses your site. Server metrics are green, but the login has been broken since midnight. A canary finds it before the first customer does. It also sees problems **outside** your servers: DNS, an expired certificate, a broken CDN.

```
schedule ──► canary (a Lambda function with a browser) ──► your site
                 │
                 ├── metrics: SuccessPercent, Duration ──► alarm ──► mail
                 └── screenshots, HAR file, logs ──► S3 bucket
```

(A **canary release**, where 5% of the users get a new version, is something else.)

## Facts

- Scripts in **Node.js, Python or Java**, with the browser tools **Playwright**, **Puppeteer** or **Selenium** (Java has no browser).
- Runs once or on a schedule, at most **once per minute**.
- The **runtime version** has its own name, such as `syn-nodejs-playwright-9.0` (December 2026). Old ones get deprecated: existing canaries go on running, but you can't create new ones with them.
- A canary can run from several Regions (multi-location).
- Artifacts are in **your** S3 bucket, the code in **your** Lambda.

### Blueprints

The console has ready scripts:

| Blueprint | Does |
|---|---|
| **Heartbeat** | Opens a URL and takes a screenshot |
| **API canary** | Calls an API and checks the answer |
| **Broken link checker** | Follows the links of a page |
| **Visual monitoring** | Compares the screenshot with a saved one |
| **Canary recorder** | You click in Chrome, an extension writes the script |
| **GUI workflow** | Fill a form, click, check the text |
| **Multi checks** | Several checks (HTTP, DNS, TLS …) from a JSON file |

## Hands-on

**Billable:** per canary run (100 runs a month are free), **plus** Lambda, S3, logs and metrics. One run per minute is about 43,800 runs a month, so choose the interval with care.

**1. The script**

```js
// file: index.mjs
import { synthetics } from "@aws/synthetics-playwright";

const URL = process.env.SITE_URL;

export const handler = async () => {
  try {
    const browser = await synthetics.launch();
    const page = await synthetics.newPage(browser);

    await synthetics.executeStep("open-home", async () => {
      const response = await page.goto(URL, { waitUntil: "domcontentloaded", timeout: 30_000 });
      if (!response || response.status() !== 200) {
        throw new Error(`expected 200, got ${response?.status()}`);
      }
    });

    await synthetics.executeStep("check-title", async () => {
      const title = await page.title();
      if (!title.includes("Example")) throw new Error(`wrong title: ${title}`);
    });
  } finally {
    await synthetics.close();
  }
};
```

A thrown error = failed run. **Check the content too, not only the status 200**: an error page can also answer with 200. Each step gets its own metric.

**2. Bucket and role**

```bash
export AWS_REGION=ap-south-1
ACCOUNT=111122223333                       # your account id
NAME=notes-home
BUCKET=notes-canary-$ACCOUNT
ROLE=notes-canary-role

aws s3api create-bucket --bucket $BUCKET \
  --create-bucket-configuration LocationConstraint=$AWS_REGION

cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Principal": { "Service": "lambda.amazonaws.com" }, "Action": "sts:AssumeRole" }
  ]
}
EOF
cat > access.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["s3:PutObject", "s3:GetObject"], "Resource": "arn:aws:s3:::$BUCKET/*" },
    { "Effect": "Allow", "Action": "s3:GetBucketLocation", "Resource": "arn:aws:s3:::$BUCKET" },
    { "Effect": "Allow", "Action": "s3:ListAllMyBuckets", "Resource": "*" },
    { "Effect": "Allow",
      "Action": ["logs:CreateLogGroup", "logs:CreateLogStream", "logs:PutLogEvents"],
      "Resource": "arn:aws:logs:$AWS_REGION:$ACCOUNT:log-group:/aws/lambda/cwsyn-$NAME-*" },
    { "Effect": "Allow", "Action": "cloudwatch:PutMetricData", "Resource": "*",
      "Condition": { "StringEquals": { "cloudwatch:namespace": "CloudWatchSynthetics" } } }
  ]
}
EOF
aws iam create-role --role-name $ROLE --assume-role-policy-document file://trust.json
aws iam put-role-policy --role-name $ROLE --policy-name canary --policy-document file://access.json
```

**3. Create and start**

```bash
zip canary.zip index.mjs

aws synthetics create-canary --name $NAME \
  --code Handler=index.handler,ZipFile=fileb://canary.zip \
  --runtime-version syn-nodejs-playwright-9.0 \
  --execution-role-arn arn:aws:iam::$ACCOUNT:role/$ROLE \
  --artifact-s3-location s3://$BUCKET/$NAME \
  --schedule 'Expression=rate(15 minutes)' \
  --run-config '{"TimeoutInSeconds":60,"EnvironmentVariables":{"SITE_URL":"https://example.com"}}' \
  --success-retention-period-in-days 7 --failure-retention-period-in-days 30

aws synthetics get-canary --name $NAME --query 'Canary.Status'
aws synthetics start-canary --name $NAME
```

Start it when the state is `READY`. Newer runtimes exist? See the list:

```bash
aws synthetics describe-runtime-versions \
  --query 'RuntimeVersions[?DeprecationDate==null].VersionName' --output text
```

**4. Look at the runs**

```bash
aws synthetics get-canary-runs --name $NAME --max-results 5 \
  --query 'CanaryRuns[].{state:Status.State,reason:Status.StateReason,start:Timeline.Started}'
```

In the console (CloudWatch → Synthetics Canaries) a failed run shows the screenshot, the step that failed, and the network requests.

**5. The alarm**: a canary without an alarm is only a diary.

```bash
TOPIC_ARN=$(aws sns create-topic --name notes-canary-alarms --query TopicArn --output text)
aws cloudwatch put-metric-alarm --alarm-name notes-home-down \
  --namespace CloudWatchSynthetics --metric-name SuccessPercent \
  --dimensions Name=CanaryName,Value=$NAME \
  --statistic Average --period 900 --evaluation-periods 2 \
  --threshold 100 --comparison-operator LessThanThreshold \
  --treat-missing-data breaching --alarm-actions "$TOPIC_ARN"
```

`breaching` for missing data: if the canary itself stops running, you want to know. The alarm period (900 s) should fit the schedule (15 minutes).

## Good practice

- Watch the **two or three paths that earn money**: login, search, checkout.
- Use a **test user**, with the password in Secrets Manager, and mark its orders so that nobody ships them.
- Exclude the canary from your visitor statistics.
- For a private site, put the canary into the VPC. It then needs a NAT gateway or endpoints to reach S3 and CloudWatch.
- Put the script in Git and deploy it like other code.

## Synthetics or something else?

| Tool | Measures |
|---|---|
| **Synthetics** | A robot on a schedule. Finds outages without visitors |
| **CloudWatch RUM** | Real browsers of real users: load time, JavaScript errors |
| **Route 53 health check** | Only "does the address answer?". Cheap, and can switch DNS |
| **Load balancer health check** | Is one server healthy? Seen from inside |

## Clean up

A canary leaves things in five places: Lambda, S3, logs, IAM and alarms.

```bash
aws synthetics stop-canary --name $NAME
sleep 30                                             # until the state is STOPPED
aws synthetics delete-canary --name $NAME --delete-lambda

aws cloudwatch delete-alarms --alarm-names notes-home-down
aws sns delete-topic --topic-arn "$TOPIC_ARN"
aws s3 rm s3://$BUCKET --recursive
aws s3api delete-bucket --bucket $BUCKET
aws iam delete-role-policy --role-name $ROLE --policy-name canary
aws iam delete-role --role-name $ROLE

for group in $(aws logs describe-log-groups --log-group-name-prefix /aws/lambda/cwsyn-$NAME \
                 --query 'logGroups[].logGroupName' --output text); do
  aws logs delete-log-group --log-group-name "$group"
done
rm -f canary.zip trust.json access.json
```

## Common mistakes

- **Fails only sometimes**: the script does not wait for the element. Wait for a selector, not for a fixed time.
- **Timeout under 15 seconds**: starting the function and the browser already takes a while.
- **Canary blocked by your own firewall** (WAF bot rules). Allow it with a secret header.
- **Access denied on S3**: the path in `--artifact-s3-location` and in the policy are different.

---
← [CloudWatch Logs and the agent](02-cloudwatch-logs-and-agent.md) | [Section overview](README.md) · [Quick view](notes.md) | [CloudWatch vs CloudTrail](04-cloudwatch-vs-cloudtrail.md) →
