# Amazon SageMaker AI

> Part of **Machine learning and IoT** (GeeksforGeeks AWS tutorial, section 12). Notes are in my own words.

## Two names, one trap

In December 2024 AWS changed the names:

| Name today | What it is |
|---|---|
| **Amazon SageMaker AI** | The machine learning service from the old tutorials: build, train and host your own models |
| **Amazon SageMaker** | A bigger platform for data, analytics and AI. It contains SageMaker AI, a lakehouse, a data catalogue, SQL analytics, and one workspace named **SageMaker Unified Studio** |

The CLI (`aws sagemaker`), the policies (`AmazonSageMaker...`) and the console URLs kept their old names. In these notes we talk about **SageMaker AI**.

## What it is for

You have data and want **your own model**: predict which customers will leave, find damaged parts in photos, or fine-tune a language model. SageMaker AI rents the machines for each step and switches them off afterwards.

**You often don't need it.** To *use* a ready-made language model through an API, take [Amazon Bedrock](04-amazon-bedrock.md). To read text in documents or label images, take a ready service such as Textract or Rekognition.

## The three steps

```
 BUILD                     TRAIN                          DEPLOY
 Studio / notebook  ──►  training job          ──►  model + endpoint ──► your app
 (explore, write code)   (starts machines, reads     (serves predictions)
                          S3, writes model.tar.gz
                          to S3, stops machines)
```

| Step | Main tools |
|---|---|
| **Build** | **Studio** (JupyterLab and Code Editor in the browser), notebook instances (older, simpler), **Canvas** (no code), **JumpStart** (ready models to deploy or fine-tune) |
| **Train** | **Training jobs**, hyperparameter tuning, **HyperPod** (long-running clusters for very large models) |
| **Deploy** | Endpoints and batch transform (next table) |
| **Operate** | **Pipelines** (repeatable workflow), **Model Registry** (versions and approval), **MLflow** (experiments), Feature Store |

## What is closed to new customers

SageMaker AI lost several parts that old courses teach. As of December 2026 these are in **maintenance**: existing customers can go on, new ones can't start.

| Part | Use this now |
|---|---|
| **Ground Truth** (labelling by people), **A2I** (human review) | Other labelling tools; see [topic 2](02-custom-ui-with-sagemaker.md) |
| **Model Monitor** (data drift) | AWS's open-source monitoring examples with Evidently and MLflow; CloudWatch for endpoint metrics |
| **Clarify** (bias, explanations) | The open-source SHAP library; Bedrock Evaluations for language models |
| **Debugger**, **Role Manager**, **Geospatial**, **Studio Lab** | See the [AWS lifecycle page](https://docs.aws.amazon.com/general/latest/gr/maintenance_services.html) |

**Ground Truth Plus** has been shut down completely. Also, notebook instances now run **Amazon Linux 2023**; the Amazon Linux 2 versions ended in mid-2026.

## Four ways to serve a model

| Option | Request limits | Cost when idle | Use it for |
|---|---|---|---|
| **Real-time endpoint** | 25 MB, 60 s (8 min when streaming) | **You pay for the instances all the time** | Steady traffic, low delay |
| **Serverless** | 4 MB, 60 s, up to 6 GB memory | Nothing | Rare or irregular traffic; accepts a **cold start** |
| **Asynchronous** | 1 GB, 1 hour | Can scale down to 0 | Large files, slow models |
| **Batch transform** | Whole datasets, days | No endpoint at all | "Score all customers every night" |

**The classic surprise bill** is a forgotten real-time endpoint or notebook. Both run until you delete or stop them.

## Hands-on: your own tiny model, train and deploy

> **Billable:** ECR and S3 storage, seconds of training time, and each prediction. The endpoint is serverless, so there is no idle charge. Clean up at the end.

SageMaker AI runs **containers**. The rules are simple, and knowing them removes most of the magic:

| | Training | Serving |
|---|---|---|
| Started as | `docker run image train` | `docker run image serve` |
| Input | `/opt/ml/input/data/<channel>/` (copied from S3) | `/opt/ml/model/` (unpacked `model.tar.gz`) |
| Output | Save to `/opt/ml/model/`; it is packed and sent to S3 | Port **8080**: `GET /ping` (healthy?) and `POST /invocations` (predict) |

### The code

It learns a straight line, "flat size → price", with plain Python, so that nothing distracts from SageMaker.

```python
# file: app.py
import csv
import json
import os
import sys
from http.server import BaseHTTPRequestHandler, HTTPServer

ROOT = os.environ.get("ML_ROOT", "/opt/ml")
MODEL = f"{ROOT}/model/model.json"


def train():
    folder = f"{ROOT}/input/data/training"
    xs, ys = [], []
    for name in sorted(os.listdir(folder)):
        with open(f"{folder}/{name}", newline="") as f:
            for size, price in csv.reader(f):
                xs.append(float(size))
                ys.append(float(price))
    mx, my = sum(xs) / len(xs), sum(ys) / len(ys)
    slope = sum((x - mx) * (y - my) for x, y in zip(xs, ys)) / sum((x - mx) ** 2 for x in xs)
    with open(MODEL, "w") as f:
        json.dump({"slope": slope, "intercept": my - slope * mx}, f)
    print("trained on", len(xs), "rows")


def predict(model, body):
    size = float(json.loads(body)["size"])
    return {"price": round(model["intercept"] + model["slope"] * size, 2)}


def serve(port=8080):
    with open(MODEL) as f:
        model = json.load(f)

    class Handler(BaseHTTPRequestHandler):
        def reply(self, status, data):
            out = json.dumps(data).encode()
            self.send_response(status)
            self.send_header("Content-Type", "application/json")
            self.send_header("Content-Length", str(len(out)))
            self.end_headers()
            self.wfile.write(out)

        def do_GET(self):
            self.reply(200 if self.path == "/ping" else 404, {})

        def do_POST(self):
            body = self.rfile.read(int(self.headers.get("Content-Length", 0)))
            try:
                self.reply(200, predict(model, body))
            except (ValueError, KeyError, TypeError):
                self.reply(400, {"error": 'send {"size": number}'})

    HTTPServer(("0.0.0.0", port), Handler).serve_forever()


if __name__ == "__main__":
    {"train": train, "serve": serve}[sys.argv[1]]()
```

```dockerfile
# file: Dockerfile
FROM python:3.13-slim
COPY app.py /app.py
ENTRYPOINT ["python", "/app.py"]
```

### Test it on your computer first

This is free and much faster than waiting for a cloud job.

```bash
mkdir -p ml/input/data/training ml/model
printf '30,3000000\n50,5000000\n80,8000000\n' > ml/input/data/training/data.csv

docker build --platform linux/amd64 --provenance=false -t notes-price .
docker run --rm -v "$PWD/ml:/opt/ml" notes-price train
docker run -d --rm --name notes-price-test -p 8080:8080 -v "$PWD/ml:/opt/ml" notes-price serve
curl -s -d '{"size": 60}' localhost:8080/invocations
docker stop notes-price-test
```

The three rows lie on the line "100,000 per square metre", so the answer is:

```text
{"price": 6000000.0}
```

`--platform linux/amd64` matters on a Mac with an Apple chip. `--provenance=false` makes Docker push one plain image instead of an image index.

### Push image and data

```bash
export AWS_REGION=ap-south-1
ACCOUNT=111122223333
BUCKET=notes-ml-$ACCOUNT
IMAGE=$ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com/notes-price:1

aws ecr create-repository --repository-name notes-price
aws ecr get-login-password | docker login --username AWS \
  --password-stdin $ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com
docker tag notes-price $IMAGE
docker push $IMAGE

aws s3api create-bucket --bucket $BUCKET \
  --create-bucket-configuration LocationConstraint=$AWS_REGION
aws s3 cp ml/input/data/training/data.csv s3://$BUCKET/training/data.csv
```

### The execution role

Many tutorials attach `AmazonSageMakerFullAccess`. This job needs much less:

```bash
cat > trust.json <<'JSON'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "sagemaker.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
JSON
cat > policy.json <<'JSON'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::notes-ml-111122223333/*"
    },
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::notes-ml-111122223333"
    },
    {
      "Effect": "Allow",
      "Action": ["ecr:BatchCheckLayerAvailability", "ecr:GetDownloadUrlForLayer", "ecr:BatchGetImage"],
      "Resource": "arn:aws:ecr:ap-south-1:111122223333:repository/notes-price"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ecr:GetAuthorizationToken",
        "cloudwatch:PutMetricData",
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:DescribeLogStreams",
        "logs:PutLogEvents"
      ],
      "Resource": "*"
    }
  ]
}
JSON
aws iam create-role --role-name notes-sagemaker-role --assume-role-policy-document file://trust.json
aws iam put-role-policy --role-name notes-sagemaker-role --policy-name job \
  --policy-document file://policy.json
ROLE=arn:aws:iam::$ACCOUNT:role/notes-sagemaker-role
```

### Train

```bash
aws sagemaker create-training-job --training-job-name notes-price-1 \
  --role-arn $ROLE \
  --algorithm-specification TrainingImage=$IMAGE,TrainingInputMode=File \
  --input-data-config "[{\"ChannelName\":\"training\",\"DataSource\":{\"S3DataSource\":{\"S3DataType\":\"S3Prefix\",\"S3Uri\":\"s3://$BUCKET/training/\"}}}]" \
  --output-data-config S3OutputPath=s3://$BUCKET/output \
  --resource-config InstanceType=ml.m5.large,InstanceCount=1,VolumeSizeInGB=5 \
  --stopping-condition MaxRuntimeInSeconds=600

aws sagemaker wait training-job-completed-or-stopped --training-job-name notes-price-1
aws sagemaker describe-training-job --training-job-name notes-price-1 \
  --query "[TrainingJobStatus,FailureReason,ModelArtifacts.S3ModelArtifacts]"
```

The **channel name** `training` becomes the folder name in the container. Logs go to the CloudWatch log group `/aws/sagemaker/TrainingJobs`. For long jobs, **managed spot training** (`--enable-managed-spot-training` plus checkpoints) costs less.

### Deploy and call

Three objects: **model** (image + files) → **endpoint config** (how to run it) → **endpoint** (the running thing).

```bash
aws sagemaker create-model --model-name notes-price --execution-role-arn $ROLE \
  --primary-container Image=$IMAGE,ModelDataUrl=s3://$BUCKET/output/notes-price-1/output/model.tar.gz

aws sagemaker create-endpoint-config --endpoint-config-name notes-price-cfg \
  --production-variants '[{"VariantName":"main","ModelName":"notes-price","ServerlessConfig":{"MemorySizeInMB":1024,"MaxConcurrency":2}}]'

aws sagemaker create-endpoint --endpoint-name notes-price --endpoint-config-name notes-price-cfg
aws sagemaker wait endpoint-in-service --endpoint-name notes-price

aws sagemaker-runtime invoke-endpoint --endpoint-name notes-price \
  --content-type application/json --cli-binary-format raw-in-base64-out \
  --body '{"size": 60}' answer.json
cat answer.json
```

For a real-time endpoint, use `"InstanceType":"ml.m5.large","InitialInstanceCount":1` in place of `ServerlessConfig`.

### Clean up

```bash
aws sagemaker delete-endpoint --endpoint-name notes-price
aws sagemaker delete-endpoint-config --endpoint-config-name notes-price-cfg
aws sagemaker delete-model --model-name notes-price
aws s3 rm s3://$BUCKET --recursive
aws s3api delete-bucket --bucket $BUCKET
aws ecr delete-repository --repository-name notes-price --force
aws iam delete-role-policy --role-name notes-sagemaker-role --policy-name job
aws iam delete-role --role-name notes-sagemaker-role
```

Finished training jobs cost nothing. CloudWatch log groups under `/aws/sagemaker/` stay until you delete them.

## The Python SDK

Data scientists usually write the same steps with the **SageMaker Python SDK**. **Version 3 changed the main classes**, so older notebooks break:

| Version 2 (most tutorials) | Version 3 |
|---|---|
| `Estimator`, `SKLearn`, `PyTorch` ... and `.fit()` | `ModelTrainer` and `.train()` |
| `Model`, `Predictor` and `.deploy()` | `ModelBuilder` and `.build()`, `.deploy()` |

To run an old notebook, install `"sagemaker<3"`.

## Common mistakes

- **Leaving a real-time endpoint or notebook on.** Delete or stop it the same day.
- **A quota error on the first job.** New accounts have a limit of 0 for many `ml.*` types. Ask for more in Service Quotas.
- **Mixing up `ml.m5.large` and `m5.large`.** SageMaker types start with `ml.`.
- **Bucket in another Region** than the job.
- **Training a model when a prompt would do.** Try Bedrock first for text work.

---

[Section overview](README.md) · [Quick view](notes.md) | [Custom UI with SageMaker](02-custom-ui-with-sagemaker.md) →
