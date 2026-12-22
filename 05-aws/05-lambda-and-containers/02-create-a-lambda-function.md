# Create a Lambda function

> Part of **Lambda and containers** (GeeksforGeeks AWS tutorial, section 5). Notes are in my own words.

**Cost:** small tests fit in the Lambda free tier (1 million requests a month). Clean up at the end anyway.

The plan: code → zip → IAM role → create → invoke → read logs → update → version and alias.

## 1. The code

```python
# file: lambda_function.py
import json
import logging
import os

logger = logging.getLogger()
logger.setLevel(logging.INFO)

GREETING = os.environ.get("GREETING", "Hello")


def lambda_handler(event, context):
    name = (event.get("name") or "").strip()
    if not name:
        raise ValueError("name is required")

    logger.info(json.dumps({"requestId": context.aws_request_id, "name": name}))
    return {"message": f"{GREETING}, {name}!"}
```

The handler setting will be `lambda_function.lambda_handler`: **file name**, dot, **function name**.

The same thing in Node.js. New runtimes (Node.js 24 and later) accept only `async` handlers, not the old callback style:

```js
// file: index.mjs
const greeting = process.env.GREETING ?? "Hello";

export const handler = async (event) => {
  const name = (event.name ?? "").trim();
  if (!name) throw new Error("name is required");
  return { message: `${greeting}, ${name}!` };
};
```

For this one: runtime `nodejs24.x`, handler `index.handler`. The rest of the page uses Python.

## 2. The execution role

The **trust policy** says who may use the role: the Lambda service.

```bash
export AWS_REGION=ap-south-1
ACCOUNT=111122223333          # yours: aws sts get-caller-identity --query Account --output text
FN=notes-hello
ROLE=notes-hello-role

cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "lambda.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
EOF

aws iam create-role --role-name $ROLE --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name $ROLE \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
```

`AWSLambdaBasicExecutionRole` only allows writing logs to CloudWatch. Add more when the code needs more.

## 3. Create the log group and the function

Lambda creates the log group by itself, but then the logs are kept forever. Create it first with a limit:

```bash
aws logs create-log-group --log-group-name /aws/lambda/$FN
aws logs put-retention-policy --log-group-name /aws/lambda/$FN --retention-in-days 14
```

```bash
zip function.zip lambda_function.py

aws lambda create-function \
  --function-name $FN \
  --runtime python3.14 \
  --architectures arm64 \
  --handler lambda_function.lambda_handler \
  --role arn:aws:iam::$ACCOUNT:role/$ROLE \
  --memory-size 256 \
  --timeout 10 \
  --environment 'Variables={GREETING=Namaste}' \
  --zip-file fileb://function.zip

aws lambda wait function-active-v2 --function-name $FN
```

- `fileb://` with a **b**: binary file. `file://` breaks the zip.
- "The role defined for the function cannot be assumed by Lambda" right after creating the role: IAM needs some seconds. Try again.

**In the console:** Lambda → Create function → Author from scratch → name, runtime → Create. The console makes the role for you. Paste the code in the editor and press **Deploy**; without Deploy the old code keeps running.

## 4. Invoke it

```bash
aws lambda invoke --function-name $FN \
  --cli-binary-format raw-in-base64-out \
  --payload '{"name": "Asha"}' \
  out.json

cat out.json 2>/dev/null
```

Output looks like this (example):

```text
{
    "StatusCode": 200,
    "ExecutedVersion": "$LATEST"
}
{"message": "Namaste, Asha!"}
```

CLI v2 expects the payload in base64, so `--cli-binary-format raw-in-base64-out` is needed for plain JSON.

If the code throws an error, `StatusCode` is **still 200**. Look for the field `FunctionError`. For an asynchronous call add `--invocation-type Event`: you get 202 and no result.

## 5. Read the logs

```bash
aws logs tail /aws/lambda/$FN --since 10m --format short
```

The last line of every call is the most useful one. It looks like this (example):

```text
REPORT RequestId: 8f5…  Duration: 2.31 ms  Billed Duration: 92 ms  Memory Size: 256 MB  Max Memory Used: 38 MB  Init Duration: 89.20 ms
```

- `Init Duration` appears only on a cold start.
- `Max Memory Used` close to `Memory Size` means: raise the memory.
- A run that reached the limit says `Status: timeout`.

## 6. Update the code or the settings

```bash
zip function.zip lambda_function.py
aws lambda update-function-code --function-name $FN --zip-file fileb://function.zip
aws lambda wait function-updated-v2 --function-name $FN

aws lambda update-function-configuration --function-name $FN \
  --timeout 15 --environment 'Variables={GREETING=Hello}'
aws lambda wait function-updated-v2 --function-name $FN
```

- Without the wait, a second update can fail with `ResourceConflictException`.
- `--environment` **replaces** all variables. Send the full set each time.

### With libraries

Libraries must be inside the zip, at the top level. For Python on ARM:

```bash
# no-run  (needs internet)
pip install --target package --platform manylinux2014_aarch64 --only-binary=:all: \
  --python-version 3.14 requests
cd package && zip -r ../function.zip . && cd ..
zip function.zip lambda_function.py
```

Libraries with compiled code must match the function's CPU and Linux, not your Mac. That is the usual reason for "No module named …" or "invalid ELF header". `boto3` and, for Node.js, the AWS SDK v3 are already in the runtime.

## 7. Versions and aliases

- **`$LATEST`** is the draft that you change.
- A **version** (1, 2, 3 …) is a frozen copy of code and settings.
- An **alias** is a name like `live` that points to a version. Callers use the alias, and you move it.

```bash
V1=$(aws lambda publish-version --function-name $FN --query Version --output text)
aws lambda create-alias --function-name $FN --name live --function-version "$V1"

aws lambda invoke --function-name $FN --qualifier live \
  --cli-binary-format raw-in-base64-out --payload '{"name":"Ravi"}' out.json
```

After the next code change, publish again and send only 10% of the calls to the new version (a **canary release**):

```bash
V2=$(aws lambda publish-version --function-name $FN --query Version --output text)

aws lambda update-alias --function-name $FN --name live \
  --routing-config "AdditionalVersionWeights={$V2=0.1}"

# all good: move everything to V2
aws lambda update-alias --function-name $FN --name live \
  --function-version "$V2" --routing-config 'AdditionalVersionWeights={}'
```

Rollback = point the alias back to the old version. It takes one command and no upload.

`publish-version` makes no new version when nothing has changed since the last one.

## 8. Limit the concurrency

```bash
aws lambda put-function-concurrency --function-name $FN --reserved-concurrent-executions 5
aws lambda delete-function-concurrency --function-name $FN
```

AWS keeps at least 100 units free for the other functions. In a new account with a low limit the first command can therefore fail. Ask for a higher quota first.

## Calling it over HTTP

- **API Gateway**: routes, login, throttling. See [application services](../08-application-services/README.md).
- **Function URL**: one HTTPS address for one function, no extra service. Use `--auth-type AWS_IAM`. With `NONE`, everybody on the internet can call it and you pay for the calls.

## Clean up

```bash
aws lambda delete-function --function-name $FN
aws logs delete-log-group --log-group-name /aws/lambda/$FN
aws iam detach-role-policy --role-name $ROLE \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name $ROLE
rm -f function.zip out.json trust.json
```

## Common errors

| Error | Reason |
|---|---|
| `Runtime.ImportModuleError` | Wrong handler name, or a library is missing from the zip |
| `Unable to import module` after zipping a folder | The files are inside a sub-folder of the zip |
| `Task timed out after 3.00 seconds` | Default timeout, or no network path from a VPC |
| `AccessDeniedException` inside the code | The **execution role** lacks the permission |
| `AccessDeniedException` on `invoke` | **You** lack `lambda:InvokeFunction` |
| `Runtime exited … signal: killed` | Out of memory |

---
← [AWS Lambda](01-aws-lambda.md) | [Section overview](README.md) · [Quick view](notes.md) | [Insert data into DynamoDB from Lambda](03-insert-data-into-dynamodb.md) →
