# AWS IoT services

> Part of **Machine learning and IoT** (GeeksforGeeks AWS tutorial, section 12). Notes are in my own words.

## What it is

**IoT** (Internet of Things) means devices with sensors or motors that talk over a network: a thermostat, a truck, a factory machine. AWS IoT services connect them, collect their data, send them commands and keep their software up to date.

Why not use a normal web API? Devices have weak processors, bad networks and long lives, there may be a million of them, and nobody is there to type a password.

## The services, and which are gone

This family changed a lot. **Many tutorials and courses still list services that no longer exist.** Status in December 2026:

| Service | What it does | Status |
|---|---|---|
| **AWS IoT Core** | Message broker, device identity, rules, shadows | **Open** – the centre of everything |
| **AWS IoT Greengrass V2** | Runs your code on a gateway near the devices | **Open** (V1 ended 7 October 2026) |
| **AWS IoT Device Management** | Groups, search, jobs, updates over the air | **Open** (its Fleet Hub web app ended October 2025) |
| **AWS IoT Device Defender** | Security checks | **Audit** open; **Detect** closed to new customers |
| **AWS IoT SiteWise** | Data from factory equipment | **Open**; its **Monitor** portals closed to new customers, use Amazon Managed Grafana |
| **AWS IoT TwinMaker** | Digital twins (a live model of a building or plant) | **Open** |
| **FreeRTOS** | Free operating system for microcontrollers | **Open source** |
| **AWS IoT ExpressLink** | Ready connection modules from partners | Available |
| **Amazon Kinesis Video Streams** | Video from cameras | **Open** |
| **AWS IoT FleetWise** | Vehicle data | **Closed to new customers** (announced March 2026) |
| **AWS IoT Analytics** | Pipelines for IoT data | **Shut down** December 2025 |
| **AWS IoT Events** | Detect events from sensors | **Shut down** May 2026 |
| **AWS IoT 1-Click**, **Things Graph**, **RoboRunner** | Buttons, visual flows, robots | **Shut down** |

**In place of the lost ones:** an IoT Core rule → Data Firehose → S3, with Athena for queries (for IoT Analytics); a rule → Lambda, Step Functions or CloudWatch alarms (for IoT Events). The [AWS lifecycle pages](https://docs.aws.amazon.com/general/latest/gr/service-lifecycle.html) have the current list.

## IoT Core

```
 device ──MQTT over TLS──► ┌──────────── IoT Core ───────────┐
 (certificate + key)       │ broker: topics                  │──► other devices, apps
                           │ rules:  SELECT ... FROM 'topic' │──► Lambda, DynamoDB, S3, SNS ...
 device ◄──commands─────── │ shadow: last known state (JSON) │◄── your app (HTTPS)
                           └─────────────────────────────────┘
```

| Part | Meaning |
|---|---|
| **MQTT** | A light publish/subscribe protocol. Devices keep one connection open. IoT Core also speaks MQTT over WebSocket, HTTPS (publish only) and LoRaWAN |
| **Topic** | An address like `notes/sensor-1/telemetry`. When subscribing, `+` matches one level and `#` everything below |
| **QoS** | 0 = at most once, 1 = at least once (can come twice). **QoS 2 is not supported** |
| **Thing** | The entry for one device in the registry |
| **Certificate** | The device's identity (X.509). Each device should have **its own** |
| **IoT policy** | What a certificate may do. Looks like IAM, but is a separate thing |
| **Rule** | SQL that picks messages and sends them to other AWS services |
| **Device Shadow** | A JSON copy of the device's state in the cloud |

### Shadow: talking to a device that is asleep

```
app sets      desired:  { "led": "on" }        device may be offline
AWS works out delta:    { "led": "on" }        sent when the device is back
device sets   reported: { "led": "on" }        delta disappears
```

The app never needs to ask "is it online now?".

## Hands-on: one sensor and one rule

> **Billable,** but tiny: IoT Core charges for connection time, messages, rules and shadow use. Clean up at the end.

### 1. The device's identity

```bash
export AWS_REGION=ap-south-1
aws iot create-thing --thing-name sensor-1

CERT_ARN=$(aws iot create-keys-and-certificate --set-as-active \
  --certificate-pem-outfile sensor.pem --private-key-outfile sensor.key \
  --query certificateArn --output text)

cat > device-policy.json <<'JSON'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "iot:Connect",
      "Resource": "arn:aws:iot:ap-south-1:111122223333:client/${iot:Connection.Thing.ThingName}",
      "Condition": { "Bool": { "iot:Connection.Thing.IsAttached": "true" } }
    },
    {
      "Effect": "Allow",
      "Action": "iot:Publish",
      "Resource": "arn:aws:iot:ap-south-1:111122223333:topic/notes/${iot:Connection.Thing.ThingName}/telemetry"
    }
  ]
}
JSON
aws iot create-policy --policy-name notes-sensor --policy-document file://device-policy.json
aws iot attach-policy --policy-name notes-sensor --target "$CERT_ARN"
aws iot attach-thing-principal --thing-name sensor-1 --principal "$CERT_ARN"
```

`${iot:Connection.Thing.ThingName}` is filled in by AWS. So **one policy serves every device**, and each device can write only to its own topic. Many tutorials use `"iot:*"` on `"*"`: then one stolen device can read and control all the others.

### 2. A rule: write hot readings to CloudWatch Logs

```bash
aws logs create-log-group --log-group-name /notes/iot-hot
cat > iot-trust.json <<'JSON'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "iot.amazonaws.com" },
      "Action": "sts:AssumeRole",
      "Condition": { "StringEquals": { "aws:SourceAccount": "111122223333" } }
    }
  ]
}
JSON
cat > iot-logs.json <<'JSON'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["logs:CreateLogStream", "logs:DescribeLogStreams", "logs:PutLogEvents"],
      "Resource": "arn:aws:logs:ap-south-1:111122223333:log-group:/notes/iot-hot:*"
    }
  ]
}
JSON
aws iam create-role --role-name notes-iot-rule --assume-role-policy-document file://iot-trust.json
aws iam put-role-policy --role-name notes-iot-rule --policy-name logs \
  --policy-document file://iot-logs.json

cat > rule.json <<'JSON'
{
  "sql": "SELECT temperature, topic(2) AS device FROM 'notes/+/telemetry' WHERE temperature > 30",
  "awsIotSqlVersion": "2016-03-23",
  "actions": [
    {
      "cloudwatchLogs": {
        "logGroupName": "/notes/iot-hot",
        "roleArn": "arn:aws:iam::111122223333:role/notes-iot-rule"
      }
    }
  ]
}
JSON
aws iot create-topic-rule --rule-name notes_hot --topic-rule-payload file://rule.json
```

`topic(2)` is the second part of the topic, here the device name. Rule names can't contain a hyphen.

### 3. Send a message as the device

```bash
ENDPOINT=$(aws iot describe-endpoint --endpoint-type iot:Data-ATS \
  --query endpointAddress --output text)
curl -s -o AmazonRootCA1.pem https://www.amazontrust.com/repository/AmazonRootCA1.pem
```

```bash
# no-run  (needs the mosquitto client and a real certificate)
mosquitto_pub -h "$ENDPOINT" -p 8883 --cafile AmazonRootCA1.pem \
  --cert sensor.pem --key sensor.key -i sensor-1 -q 1 \
  -t notes/sensor-1/telemetry -m '{"temperature": 34.5}'
```

The **client id** (`-i`) must be the thing name, because our policy says so. A new policy can take some minutes to work.

```bash
aws logs tail /notes/iot-hot --since 10m
```

**Console:** IoT Core > MQTT test client > subscribe to `notes/#` to watch messages live.

### 4. Use the shadow

```bash
aws iot-data update-thing-shadow --thing-name sensor-1 \
  --cli-binary-format raw-in-base64-out \
  --payload '{"state":{"desired":{"interval":60}}}' shadow.json
aws iot-data get-thing-shadow --thing-name sensor-1 shadow.json
```

### Clean up

```bash
aws iot delete-topic-rule --rule-name notes_hot
aws iot-data delete-thing-shadow --thing-name sensor-1 shadow.json
aws iot detach-thing-principal --thing-name sensor-1 --principal "$CERT_ARN"
aws iot detach-policy --policy-name notes-sensor --target "$CERT_ARN"
```

```bash
# no-run  (needs the real certificate id: the 64 characters after the last / of the ARN)
CERT_ID=${CERT_ARN##*/}
aws iot update-certificate --certificate-id "$CERT_ID" --new-status INACTIVE
aws iot delete-certificate --certificate-id "$CERT_ID"
```

```bash
aws iot delete-policy --policy-name notes-sensor
aws iot delete-thing --thing-name sensor-1
aws logs delete-log-group --log-group-name /notes/iot-hot
aws iam delete-role-policy --role-name notes-iot-rule --policy-name logs
aws iam delete-role --role-name notes-iot-rule
rm -f sensor.pem sensor.key AmazonRootCA1.pem
```

## Greengrass: work at the edge

**AWS IoT Greengrass V2** is software you install on a Linux or Windows machine near the devices, such as a Raspberry Pi or a factory PC. It runs **components** (your programs, containers or Lambda functions) and gets new versions from the cloud.

Use it when:

- the internet connection fails sometimes and work must go on,
- an answer is needed in milliseconds,
- there is too much raw data to send, so you filter or run an ML model locally.

If each device can simply connect to IoT Core, you don't need Greengrass.

## Which one when

| Need | Use |
|---|---|
| Connect devices, route messages | IoT Core |
| Update firmware on 10,000 devices | Device Management **jobs** |
| Run code without internet | Greengrass V2 |
| Check for weak policies or shared certificates | Device Defender audit |
| Factory machines (OPC UA, Modbus) | SiteWise |
| Tiny chip without Linux | FreeRTOS |
| Camera video | Kinesis Video Streams |
| Only messages between servers | Not IoT: SQS, SNS or EventBridge |

## Common mistakes

- **The same certificate on every device.** You can't block one stolen device alone.
- **`iot:*` policies.**
- **Two devices with the same client id.** Each one throws the other off, again and again.
- **Treating QoS 1 as exactly once.** Make the receiver able to handle duplicates.
- **Sending every reading straight to Lambda.** For high volume, collect with Firehose first.

---

← [Custom UI with SageMaker](02-custom-ui-with-sagemaker.md) | [Section overview](README.md) · [Quick view](notes.md) | [Amazon Bedrock: a short orientation (my addition)](04-amazon-bedrock.md) →
