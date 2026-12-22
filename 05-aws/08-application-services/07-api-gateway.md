# Amazon API Gateway

> Part of **Application services** (GeeksforGeeks AWS tutorial, section 8). Notes are in my own words.

## What it is

**Amazon API Gateway** is the front door of an API. It takes the HTTPS request, checks who is calling, limits the speed, and passes the request to the backend: Lambda, a container behind a load balancer, or another AWS service.

```
client ──HTTPS──► API Gateway ──► Lambda / ECS / any HTTP server / AWS service
                    │ TLS, routes, login check, throttling, CORS, logs
```

Without it, every service would need its own code for these things.

## Three kinds of API

| Kind | For |
|---|---|
| **HTTP API** | Simple, fast, cheaper. **The normal choice** for Lambda and microservices |
| **REST API** | The older one with more features |
| **WebSocket API** | Two-way connection: chat, live updates |

"REST API" here is a **product name**. You can build a RESTful API with both.

### HTTP API or REST API?

| Feature | HTTP API | REST API |
|---|---|---|
| Price per request | Lower | Higher |
| Lambda, HTTP backends, private backends (ALB, NLB) | Yes | Yes |
| JWT authorizer, IAM, Lambda authorizer | Yes | Yes |
| CORS as a setting | Yes | Yes, needs more steps |
| Automatic deployment | Yes | No, you deploy to a stage |
| API keys and usage plans per client | No | **Yes** |
| Request validation, body transformation | No | **Yes** |
| Response cache | No | **Yes** |
| AWS WAF directly | No | **Yes** |
| Private API (only inside a VPC) | No | **Yes** |
| Canary release, response streaming, X-Ray | No | **Yes** |
| Backend timeout | 30 s, fixed | 29 s by default; can be raised for Regional and private APIs |

Start with an HTTP API. Take REST when you need a line that says "No" on the left. Need WAF with an HTTP API? Put CloudFront in front.

## The words

| Word | Meaning |
|---|---|
| **Route** | Method + path: `GET /orders/{id}`. `$default` catches the rest |
| **Integration** | The backend behind a route |
| **Stage** | A published version with its own URL and settings: `dev`, `prod`, or `$default` without a path |
| **Authorizer** | Checks the caller before your code runs |
| **Throttling** | Rate (requests per second) and burst |

## Hands-on: HTTP API with Lambda

**Billable** per request; a few tests cost practically nothing (new customers on the 12-month free tier have 1 million calls a month).

**1. The function**

The event in payload format 2.0 has the path parameters, the query string and the body as a **string**. The answer has `statusCode` and `body`, also a string.

```js
// file: index.mjs
const orders = new Map([["101", { id: "101", item: "Notebook", total: 120 }]]);

const reply = (statusCode, data) => ({
  statusCode,
  headers: { "content-type": "application/json" },
  body: JSON.stringify(data),
});

export const handler = async (event) => {
  switch (event.routeKey) {
    case "GET /orders/{id}": {
      const order = orders.get(event.pathParameters.id);
      return order ? reply(200, order) : reply(404, { error: "not found" });
    }
    case "POST /orders": {
      let body;
      try {
        const text = event.isBase64Encoded
          ? Buffer.from(event.body, "base64").toString()
          : event.body;
        body = JSON.parse(text ?? "");
      } catch {
        return reply(400, { error: "body must be JSON" });
      }
      if (!body?.item) return reply(400, { error: "item is required" });
      return reply(201, { id: crypto.randomUUID(), ...body });
    }
    default:
      return reply(404, { error: "no such route" });
  }
};
```

The `Map` is only for the demo. Real data goes to DynamoDB, because each copy of a function has its own memory.

```bash
export AWS_REGION=ap-south-1
ACCOUNT=111122223333          # your account id
FN=notes-orders-api
ROLE=notes-orders-api-role

cat > trust.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Principal": { "Service": "lambda.amazonaws.com" }, "Action": "sts:AssumeRole" }
  ]
}
EOF
aws iam create-role --role-name $ROLE --assume-role-policy-document file://trust.json
aws iam attach-role-policy --role-name $ROLE \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole

zip function.zip index.mjs
aws lambda create-function --function-name $FN --runtime nodejs24.x --architectures arm64 \
  --handler index.handler --role arn:aws:iam::$ACCOUNT:role/$ROLE \
  --timeout 10 --memory-size 256 --zip-file fileb://function.zip
aws lambda wait function-active-v2 --function-name $FN
```

**2. API, integration, routes, stage**

```bash
API_ID=$(aws apigatewayv2 create-api --name notes-orders --protocol-type HTTP \
  --cors-configuration 'AllowOrigins=https://app.example.com,AllowMethods=GET,POST,AllowHeaders=content-type,authorization' \
  --query ApiId --output text)

INTEGRATION=$(aws apigatewayv2 create-integration --api-id "$API_ID" \
  --integration-type AWS_PROXY --payload-format-version 2.0 \
  --integration-uri arn:aws:lambda:$AWS_REGION:$ACCOUNT:function:$FN \
  --query IntegrationId --output text)

aws apigatewayv2 create-route --api-id "$API_ID" \
  --route-key 'GET /orders/{id}' --target "integrations/$INTEGRATION"
aws apigatewayv2 create-route --api-id "$API_ID" \
  --route-key 'POST /orders' --target "integrations/$INTEGRATION"

aws apigatewayv2 create-stage --api-id "$API_ID" --stage-name '$default' --auto-deploy \
  --default-route-settings ThrottlingRateLimit=20,ThrottlingBurstLimit=40
```

**3. Allow the API to call the function**

```bash
aws lambda add-permission --function-name $FN --statement-id notes-orders-api \
  --action lambda:InvokeFunction --principal apigateway.amazonaws.com \
  --source-arn "arn:aws:execute-api:$AWS_REGION:$ACCOUNT:$API_ID/*/*"
```

Forgetting this gives `{"message":"Internal Server Error"}`, and the function has **no log at all**. (The console adds the permission by itself.)

**4. Try it**

```bash
URL=https://$API_ID.execute-api.$AWS_REGION.amazonaws.com

curl -s $URL/orders/101
curl -s -X POST $URL/orders -H 'content-type: application/json' -d '{"item":"Pen","total":10}'
curl -s -i $URL/orders/999          # 404
```

The first answer is `{"id":"101","item":"Notebook","total":120}`.

**In the console:** API Gateway → Create API → HTTP API → Build → add the Lambda integration → routes → stage `$default` with auto-deploy.

## Who may call it

Now the API is **open to everybody**. Options:

| Way | For |
|---|---|
| **JWT authorizer** | Users who log in with Cognito, Auth0 or another OpenID Connect provider |
| **IAM** | Other AWS services and accounts; the caller signs the request |
| **Lambda authorizer** | Your own logic, for example an old token format |
| **API key** (REST only) | Counting and limiting clients. **Not a login** |

A JWT authorizer needs no code. API Gateway checks the signature, issuer, audience and expiry:

```bash
AUTH=$(aws apigatewayv2 create-authorizer --api-id "$API_ID" --name users \
  --authorizer-type JWT --identity-source '$request.header.Authorization' \
  --jwt-configuration Issuer=https://login.example.com/,Audience=notes-orders \
  --query AuthorizerId --output text)

ROUTE=$(aws apigatewayv2 get-routes --api-id "$API_ID" \
  --query "Items[?RouteKey=='POST /orders'].RouteId" --output text)
aws apigatewayv2 update-route --api-id "$API_ID" --route-id "$ROUTE" \
  --authorization-type JWT --authorizer-id "$AUTH"
```

Replace issuer and audience with those of your login provider (skip this block if you have none): API Gateway reads the public keys from the issuer's address. In Lambda the claims are in `event.requestContext.authorizer.jwt.claims`.

## Limits

- 10,000 requests per second per account and Region, burst 5,000 (lower in some newer Regions). Above it, the client gets **429**.
- Payload 10 MB. But Lambda accepts only 6 MB, so for files give the client a **presigned S3 URL**.
- A job longer than the timeout: answer `202 Accepted`, put the job in SQS, and let the client ask for the state later.

## Logs

```bash
aws logs create-log-group --log-group-name /notes/orders-api
aws logs put-retention-policy --log-group-name /notes/orders-api --retention-in-days 14
cat > access-log.json <<EOF
{
  "DestinationArn": "arn:aws:logs:$AWS_REGION:$ACCOUNT:log-group:/notes/orders-api",
  "Format": "{\"requestId\":\"\$context.requestId\",\"route\":\"\$context.routeKey\",\"status\":\"\$context.status\",\"ms\":\"\$context.responseLatency\",\"error\":\"\$context.integrationErrorMessage\"}"
}
EOF
aws apigatewayv2 update-stage --api-id "$API_ID" --stage-name '$default' \
  --access-log-settings file://access-log.json
```

The field `error` shows the reason for a 500 that Lambda never saw.

## What is billed

Requests (HTTP APIs in steps of 512 KB) and data sent out. REST adds the cache per hour if you turn it on. WebSocket counts messages and connection minutes. An API without traffic is free. Prices: [aws.amazon.com/api-gateway/pricing](https://aws.amazon.com/api-gateway/pricing/).

## Clean up

```bash
aws apigatewayv2 delete-api --api-id "$API_ID"
aws lambda delete-function --function-name $FN
aws logs delete-log-group --log-group-name /notes/orders-api
aws logs delete-log-group --log-group-name /aws/lambda/$FN
aws iam detach-role-policy --role-name $ROLE \
  --policy-arn arn:aws:iam::aws:policy/service-role/AWSLambdaBasicExecutionRole
aws iam delete-role --role-name $ROLE
rm -f function.zip trust.json access-log.json
```

## Error codes

| Code | Usual reason |
|---|---|
| 401 / 403 | Authorizer said no; in REST also a wrong path (`Missing Authentication Token`) |
| 404 | No route fits |
| 429 | Throttled |
| 500 | Missing Lambda permission, or the answer has a wrong format |
| 502 / 503 / 504 | Backend error, not reachable, or timeout |
| CORS error in the browser | Origin not in the list, or `OPTIONS` answered by your own route. Try with `curl`: CORS only exists in browsers |

---
← [Elastic Transcoder and MediaConvert](06-elastic-transcoder.md) | [Section overview](README.md) · [Quick view](notes.md) | [Amazon Kinesis](08-kinesis.md) →
