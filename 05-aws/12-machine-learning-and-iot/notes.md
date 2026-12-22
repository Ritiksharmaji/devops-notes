# Machine learning and IoT — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [SageMaker AI](01-sagemaker-ai.md) | Build, train and host your own models; machines are rented per step |
| 2 | [Custom UI](02-custom-ui-with-sagemaker.md) | Browser → your backend → endpoint. Worker templates belong to a closed service |
| 3 | [IoT services](03-iot-services.md) | IoT Core is the centre: MQTT, certificates, rules, shadows |
| 4 | [Bedrock](04-amazon-bedrock.md) | Ready models through an API, paid per token |

## Still open? (December 2026)

| Open | Closed to new customers | Shut down |
|---|---|---|
| SageMaker AI (training, endpoints, Studio, Canvas, JumpStart, Pipelines) | Ground Truth, A2I, Model Monitor, Clarify, Debugger, Role Manager, Geospatial, Studio Lab | Ground Truth Plus |
| Bedrock, AgentCore, Knowledge Bases, Guardrails | Bedrock Agents Classic | – |
| IoT Core, Greengrass V2, Device Management, SiteWise, TwinMaker, Device Defender Audit | IoT FleetWise, SiteWise Monitor, Device Defender Detect | IoT Analytics, IoT Events, Greengrass V1, Fleet Hub, 1-Click, Things Graph, RoboRunner |

## Cheat sheet

```bash
# no-run  (templates)
aws sagemaker create-training-job --training-job-name J --role-arn R --algorithm-specification ... 
aws sagemaker create-model --model-name M --execution-role-arn R --primary-container Image=I,ModelDataUrl=S3
aws sagemaker create-endpoint-config --endpoint-config-name C --production-variants file://v.json
aws sagemaker create-endpoint --endpoint-name E --endpoint-config-name C
aws sagemaker-runtime invoke-endpoint --endpoint-name E --content-type application/json --body fileb://in.json out.json
aws sagemaker list-endpoints                        # forgotten ones cost money
aws sagemaker list-notebook-instances --status-equals InService

aws iot create-thing --thing-name T
aws iot create-keys-and-certificate --set-as-active --certificate-pem-outfile c.pem --private-key-outfile k.key
aws iot describe-endpoint --endpoint-type iot:Data-ATS
aws iot create-topic-rule --rule-name R --topic-rule-payload file://rule.json

aws bedrock list-inference-profiles
aws bedrock-runtime converse --model-id PROFILE_ID --messages file://m.json --inference-config maxTokens=1000
```

## Which AI service when

| Need | Use |
|---|---|
| Chat, summaries, extracting data from text | Bedrock |
| Answers from your own documents | Bedrock Knowledge Bases |
| An agent that uses tools | Bedrock AgentCore |
| Your own prediction from your own data | SageMaker AI |
| No code | SageMaker Canvas |
| Text from scans, labels for images | Textract, Rekognition |

## Which inference option when

| Traffic | Option |
|---|---|
| Steady, fast answers | Real-time endpoint (billed all day) |
| Rare | Serverless |
| Big files, slow model | Asynchronous |
| All data at night | Batch transform |

## Traps to remember

- "**SageMaker**" is now the big data platform; the ML service is "**SageMaker AI**".
- Real-time endpoints and notebooks cost money **until you delete or stop them**.
- SageMaker containers get `train` or `serve`, and answer on port **8080** at `/ping` and `/invocations`.
- Python SDK **v3** removed `Estimator`. Old notebooks need `sagemaker<3`.
- Never call an endpoint from the browser with AWS keys.
- IoT: **one certificate per device**, and a policy with the thing name in it.
- IoT Core has QoS 0 and 1, **not 2**.
- Bedrock: newer models need an **inference profile id** (`in.`, `us.`, `global.`).

### One line to remember

**Use a ready model from Bedrock if you can, train with SageMaker AI if you must, and check that a service is still open before you design with it.**

## Practice questions

**1. What is the difference between Bedrock and SageMaker AI?**

<details><summary>Answer</summary>

Bedrock offers ready foundation models as an API, paid mostly per token, with no servers. SageMaker AI is for training and hosting your own models on machines you choose.

</details>

**2. What are the steps from training data to a prediction in SageMaker AI?**

<details><summary>Answer</summary>

Data in S3 → training job, which writes `model.tar.gz` to S3 → model (image + file) → endpoint configuration → endpoint → `InvokeEndpoint`.

</details>

**3. A demo model gets ten requests a day, but the bill is high. What do you change?**

<details><summary>Answer</summary>

It is probably a real-time endpoint, which is billed every hour. Use a serverless endpoint, or batch transform if the answers can wait.

</details>

**4. A course tells you to label images with Ground Truth. What do you do?**

<details><summary>Answer</summary>

New customers can't use it any more. Use an open-source tool such as Label Studio or CVAT, or a labelling company, and store the labels in S3.

</details>

**5. What does a Device Shadow solve?**

<details><summary>Answer</summary>

The device may be offline. The app writes the `desired` state to the shadow; the device gets the difference (`delta`) when it connects and writes back `reported`.

</details>

**6. What can go wrong if all sensors share one certificate with an `iot:*` policy?**

<details><summary>Answer</summary>

One stolen sensor can read and send everything, and you can't block it without cutting off all the others. Give each device its own certificate and a policy limited to its own client id and topics.

</details>

**7. Bedrock answers that on-demand throughput isn't supported for the model id. Fix?**

<details><summary>Answer</summary>

Call the model through an inference profile, for example the id that starts with `in.` or `global.`. The IAM policy must allow the profile and the model in all its Regions.

</details>
