# Custom UI with SageMaker

> Part of **Machine learning and IoT** (GeeksforGeeks AWS tutorial, section 12). Notes are in my own words.

## Two meanings

"Custom UI in SageMaker" is used for two different things:

| | Who looks at it | What it does | Status (December 2026) |
|---|---|---|---|
| **A. Your own web page on top of a model** | Your users | Sends data to an endpoint and shows the prediction | Normal, current |
| **B. Custom worker templates** (Ground Truth, A2I) | People who label data | Shows an image or text and collects the answer | **Closed to new customers**; existing ones can go on |

The GfG article is about A today. The name "UI template" comes from B, so both are here.

## A. A web page for your model

### The rule: a browser never calls the endpoint directly

`InvokeEndpoint` needs AWS credentials. Credentials in browser code can be read by everyone. So something of yours must stand in between:

```
browser ──► your backend ──► SageMaker endpoint
         (login, limits,   (IAM: may call only
          checks input)     this one endpoint)
```

In production, the backend is usually **API Gateway + Lambda** with a login (Cognito) and throttling, and the page is on **S3 + CloudFront**. See [Lambda](../05-lambda-and-containers/README.md) and [application services](../08-application-services/README.md).

### Try it on your own computer

This small server uses your normal AWS login, listens only on `127.0.0.1`, and needs only `boto3`. It calls the `notes-price` endpoint from [topic 1](01-sagemaker-ai.md).

```python
# file: ui.py
import json
from http.server import BaseHTTPRequestHandler, HTTPServer

import boto3

runtime = boto3.client("sagemaker-runtime", region_name="ap-south-1")

PAGE = b"""<!doctype html>
<title>Flat price</title>
<h1>Flat price</h1>
<form id="f">
  <label>Size in square metres
    <input id="size" type="number" min="10" max="1000" required>
  </label>
  <button>Predict</button>
</form>
<p id="out" role="status"></p>
<script>
f.onsubmit = async (e) => {
  e.preventDefault();
  out.textContent = "Working...";
  const res = await fetch("/predict", {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify({ size: Number(size.value) }),
  });
  const data = await res.json();
  out.textContent = res.ok ? "About " + data.price.toLocaleString() : data.error;
};
</script>"""


def predict(raw):
    size = float(json.loads(raw)["size"])
    if not 10 <= size <= 1000:
        raise ValueError("size out of range")
    answer = runtime.invoke_endpoint(
        EndpointName="notes-price",
        ContentType="application/json",
        Body=json.dumps({"size": size}),
    )
    return json.loads(answer["Body"].read())


class Handler(BaseHTTPRequestHandler):
    def reply(self, status, kind, body):
        self.send_response(status)
        self.send_header("Content-Type", kind)
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):
        self.reply(200, "text/html; charset=utf-8", PAGE)

    def do_POST(self):
        raw = self.rfile.read(int(self.headers.get("Content-Length", 0)))
        try:
            status, data = 200, predict(raw)
        except (ValueError, KeyError, TypeError):
            status, data = 400, {"error": "Please send a size from 10 to 1000"}
        except Exception as err:
            print("endpoint error:", err)
            status, data = 502, {"error": "The model is not available"}
        self.reply(status, "application/json", json.dumps(data).encode())


if __name__ == "__main__":
    print("open http://127.0.0.1:8000")
    HTTPServer(("127.0.0.1", 8000), Handler).serve_forever()
```

```bash
# no-run  (starts a server; needs an AWS login and the endpoint)
pip install boto3
python ui.py
```

Three things to copy into a real backend: **check the input** before paying for a call, **don't show AWS errors** to users, and allow only `sagemaker:InvokeEndpoint` on **one endpoint ARN**:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "sagemaker:InvokeEndpoint",
      "Resource": "arn:aws:sagemaker:ap-south-1:111122223333:endpoint/notes-price"
    }
  ]
}
```

A serverless endpoint that was idle needs some seconds for the first answer, so show "Working..." and set your timeouts for it. For demos inside a data team, **Streamlit** or **Gradio** build such a page in a few lines of Python.

## B. Worker templates (Ground Truth and Augmented AI)

> **Status:** Amazon SageMaker **Ground Truth** and **Amazon Augmented AI (A2I)** are **no longer open to new customers** (announced 30 June 2026). Existing customers can continue, without new features. **Ground Truth Plus** is shut down. Read this part to understand old projects and exam questions.

### What they were for

- **Ground Truth:** people label raw data (draw boxes, choose a class), and the labels are used to train a model. **Before** training.
- **A2I:** a person checks a prediction when the model is unsure. **After** deployment. This is called **human in the loop**.

The people come from a **workforce**: private (your staff) or a vendor.

### How a custom template works

```
manifest line in S3 ──► (optional Lambda) ──► template + data ──► worker's browser
                                                                        │
      output manifest in S3 ◄── (optional Lambda joins answers) ◄───────┘
```

A template is an HTML page with two additions:

- **Crowd HTML Elements**: ready tags such as `<crowd-form>`, `<crowd-classifier>` and `<crowd-bounding-box>`.
- **Liquid**: `{{ ... }}` places that are filled with the data of each task.

One line of the input manifest (JSON Lines):

```json
{ "source": "The parcel came two days late, but support was friendly.", "labels": ["positive", "negative", "mixed"] }
```

The template for it:

```html
<script src="https://assets.crowd.aws/crowd-html-elements.js"></script>

<crowd-form>
  <crowd-classifier
    name="mood"
    categories="{{ task.input.labels | to_json | escape }}"
    header="How does the customer feel?"
  >
    <classification-target>{{ task.input.source | escape }}</classification-target>
    <short-instructions>Choose the overall mood.</short-instructions>
    <full-instructions header="Rules">
      Choose "mixed" when there is both praise and a complaint.
    </full-instructions>
  </crowd-classifier>
</crowd-form>
```

| Part | Meaning |
|---|---|
| `crowd-form` | Must surround everything; it sends the answer |
| `name="mood"` | The key of the answer in the output |
| `task.input.source` | A field from the manifest line |
| `escape` | Makes special characters harmless, so that data can't inject HTML |
| `source-ref` | Used in the manifest in place of `source` for files in S3, such as images |

### What to use now

| Need | Options |
|---|---|
| Label data | Open-source tools such as **Label Studio** or **CVAT**, run on ECS or EC2, or a labelling company |
| Human review of predictions | Your own small app: store the unsure cases in SQS or DynamoDB, show them on an internal page. **Step Functions** can pause until a person answers (callback with a task token) |
| Judge the output of language models | **Bedrock Evaluations**, which can also use human reviewers |

## Clean up

`ui.py` creates nothing in AWS. Delete the endpoint as shown in [topic 1](01-sagemaker-ai.md).

## Common mistakes

- **AWS keys in JavaScript.** Never, not even "for a demo".
- **A public backend without login or limits.** Every call costs you money.
- **Starting a new project on Ground Truth or A2I** because an old tutorial does. The account will be refused.

---

← [Amazon SageMaker AI](01-sagemaker-ai.md) | [Section overview](README.md) · [Quick view](notes.md) | [AWS IoT services](03-iot-services.md) →
