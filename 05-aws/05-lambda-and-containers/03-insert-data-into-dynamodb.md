# Insert data into DynamoDB from Lambda

> Part of **Lambda and containers** (GeeksforGeeks AWS tutorial, section 5). Notes are in my own words.

**Cost:** billable, but tiny for a test: a few Lambda calls and a few on-demand DynamoDB writes. Clean up at the end.

A small, common pattern: an event comes in, the function checks it, and saves one item. DynamoDB itself is explained in [databases](../09-databases/README.md).

```
event ──► Lambda (notes-save-order) ──PutItem──► DynamoDB table notes-orders
                 │
                 └── execution role: only dynamodb:PutItem, only on this table
```

## 1. The table

```bash
export AWS_REGION=ap-south-1
ACCOUNT=111122223333          # your account id
TABLE=notes-orders
FN=notes-save-order
ROLE=notes-save-order-role

aws dynamodb create-table --table-name $TABLE \
  --attribute-definitions AttributeName=orderId,AttributeType=S \
  --key-schema AttributeName=orderId,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST
aws dynamodb wait table-exists --table-name $TABLE
```

You define only the **key**. All other attributes can differ from item to item.

## 2. The role

Many tutorials attach `AmazonDynamoDBFullAccess`. That lets a bug in the function delete every table. Give one action on one table:

```bash
cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Principal": { "Service": "lambda.amazonaws.com" }, "Action": "sts:AssumeRole" }
  ]
}
EOF

cat > put-only.json <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "dynamodb:PutItem",
      "Resource": "arn:aws:dynamodb:$AWS_REGION:$ACCOUNT:table/$TABLE"
    }
  ]
}
EOF

aws iam create-role --role-name $ROLE --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name $ROLE \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam put-role-policy --role-name $ROLE --policy-name put-orders \
  --policy-document file://put-only.json
```

## 3. The function

```python
# file: lambda_function.py
import json
import os
from datetime import datetime, timezone
from decimal import Decimal

import boto3
from botocore.exceptions import ClientError

table = boto3.resource("dynamodb").Table(os.environ["TABLE_NAME"])


def lambda_handler(event, context):
    # parse_float=Decimal: DynamoDB does not accept Python floats
    order = json.loads(json.dumps(event), parse_float=Decimal)

    missing = [k for k in ("orderId", "customer", "total") if k not in order]
    if missing:
        return {"ok": False, "error": f"missing: {', '.join(missing)}"}

    item = {
        "orderId": str(order["orderId"]),
        "customer": order["customer"],
        "total": order["total"],
        "createdAt": datetime.now(timezone.utc).isoformat(),
    }

    try:
        table.put_item(Item=item, ConditionExpression="attribute_not_exists(orderId)")
    except ClientError as err:
        if err.response["Error"]["Code"] == "ConditionalCheckFailedException":
            return {"ok": True, "orderId": item["orderId"], "duplicate": True}
        raise

    return {"ok": True, "orderId": item["orderId"], "duplicate": False}
```

Three details that matter:

1. **The client is created outside the handler**, so warm calls reuse it.
2. **`Decimal`**: `boto3` raises `TypeError: Float types are not supported` for floats.
3. **`ConditionExpression`**: a plain `PutItem` silently **replaces** an item with the same key. With the condition, the first write wins. If the same event arrives twice, the second call changes nothing.

Every other error is raised again, so that Lambda sees a failure and can retry.

## 4. Deploy and test

```bash
zip function.zip lambda_function.py

aws lambda create-function --function-name $FN \
  --runtime python3.14 --architectures arm64 \
  --handler lambda_function.lambda_handler \
  --role arn:aws:iam::$ACCOUNT:role/$ROLE \
  --timeout 10 --memory-size 256 \
  --environment "Variables={TABLE_NAME=$TABLE}" \
  --zip-file fileb://function.zip
aws lambda wait function-active-v2 --function-name $FN

aws lambda invoke --function-name $FN --cli-binary-format raw-in-base64-out \
  --payload '{"orderId": "o-101", "customer": "Asha", "total": 499.5}' out.json

aws dynamodb get-item --table-name $TABLE --key '{"orderId": {"S": "o-101"}}'
```

The item looks like this (example). The CLI shows DynamoDB's own format, where every value has a type: `S` string, `N` number (written as text).

```text
{
    "Item": {
        "orderId":   { "S": "o-101" },
        "customer":  { "S": "Asha" },
        "total":     { "N": "499.5" },
        "createdAt": { "S": "2026-12-22T09:30:11.204518+00:00" }
    }
}
```

Invoke it again with the same payload: the answer has `"duplicate": true` and the item is unchanged.

**In the console:** DynamoDB → Create table → name and partition key. Lambda → Create function → paste the code → Deploy → **Test** with a JSON event. Then DynamoDB → Explore items.

## The same in Node.js

SDK v3 is part of the runtime. The **document client** converts normal JavaScript values, so you don't write `{ S: "…" }`.

```js
// file: index.mjs
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, PutCommand } from "@aws-sdk/lib-dynamodb";

const db = DynamoDBDocumentClient.from(new DynamoDBClient({}));

export const handler = async ({ orderId, customer, total }) => {
  if (!orderId || !customer || total === undefined) {
    return { ok: false, error: "orderId, customer and total are required" };
  }
  try {
    await db.send(new PutCommand({
      TableName: process.env.TABLE_NAME,
      Item: { orderId, customer, total, createdAt: new Date().toISOString() },
      ConditionExpression: "attribute_not_exists(orderId)",
    }));
    return { ok: true, orderId, duplicate: false };
  } catch (err) {
    if (err.name === "ConditionalCheckFailedException") {
      return { ok: true, orderId, duplicate: true };
    }
    throw err;
  }
};
```

## Many items at once

| Way | Use it for |
|---|---|
| `batch_writer()` in boto3 | Many independent items. It groups 25 per request and retries the ones that DynamoDB did not process |
| `TransactWriteItems` | All or nothing across items; costs double write capacity |

`BatchWriteItem` has no condition expressions, so it always overwrites.

## Clean up

```bash
aws lambda delete-function --function-name $FN
aws logs delete-log-group --log-group-name /aws/lambda/$FN
aws iam delete-role-policy --role-name $ROLE --policy-name put-orders
aws iam detach-role-policy --role-name $ROLE \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name $ROLE
aws dynamodb delete-table --table-name $TABLE
rm -f function.zip out.json trust.json put-only.json
```

## Common errors

| Error | Reason |
|---|---|
| `AccessDeniedException … dynamodb:PutItem` | The role misses the action, or the ARN has another Region or table name |
| `ResourceNotFoundException` | The function runs in a different Region than the table |
| `ValidationException: Missing the key orderId` | The item must contain the key, with the exact spelling |
| `KeyError: 'TABLE_NAME'` | The environment variable is not set |

---
← [Create a Lambda function](02-create-a-lambda-function.md) | [Section overview](README.md) · [Quick view](notes.md) | [Amazon ECS](04-amazon-ecs.md) →
