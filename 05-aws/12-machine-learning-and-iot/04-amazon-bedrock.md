# Amazon Bedrock: a short orientation (my addition)

> Part of **Machine learning and IoT** (GeeksforGeeks AWS tutorial, section 12). Notes are in my own words.

This topic is not in the GfG list. I added it because most new AI work on AWS starts here and not in SageMaker AI.

## What it is

**Amazon Bedrock** gives you ready-made **foundation models** (large language models and others) through an AWS API. No servers, no training. Models come from Amazon, Anthropic, OpenAI, DeepSeek and others.

You **pay per use**, mostly for **tokens** (pieces of words) going in and out. [Pricing page](https://aws.amazon.com/bedrock/pricing/).

**Why through AWS?** IAM controls access, CloudTrail logs calls, traffic can stay private with PrivateLink, and it is on one bill. AWS states that your inputs and outputs are not used to train the models.

## Bedrock or SageMaker AI?

| | **Bedrock** | **SageMaker AI** |
|---|---|---|
| You bring | A prompt, maybe your documents | Data, training code, ML knowledge |
| Model | Ready; some can be fine-tuned | Yours, or an open model that you host |
| Machines | None to see | You choose instance types |
| Typical bill | Tokens | Instance hours |
| Example | Chat, summaries, extracting fields from text | Price forecast, fraud score, vision model for your own parts |

## The parts

| Part | What it does |
|---|---|
| **Converse API** | One request format for all chat models. Prefer it to `InvokeModel`, where each provider has its own format |
| **Knowledge Bases** | **RAG**: finds the right passages in your documents and gives them to the model. AWS recommends the **managed** type for new work |
| **Guardrails** | Filters for harmful content, blocked topics and personal data |
| **AgentCore** | Runs AI agents: runtime, memory, tools (gateway), identity, tracing |
| **Evaluations** | Compares models and prompts on your own test questions |
| **Fine-tuning, batch inference** | Adapt some models; process many prompts offline |

**Status note:** the older **Bedrock Agents** is now "Agents Classic" and has been **closed to new customers since 30 July 2026**. Use **AgentCore**.

## First call

> **Billable** per token. This example costs very little, but there is no free amount to rely on.

**Model access:** the old "Request model access" page is no longer the first step. Most models are on by default. The first call to a third-party model starts an AWS Marketplace subscription in the background, so the first caller needs Marketplace permissions, and some models have extra conditions.

```bash
export AWS_REGION=ap-south-1

# which models and profiles can I use from here?
aws bedrock list-foundation-models --by-output-modality TEXT \
  --query "modelSummaries[].[providerName,modelId]" --output table
aws bedrock list-inference-profiles \
  --query "inferenceProfileSummaries[].[inferenceProfileId,status]" --output table

aws bedrock-runtime converse \
  --model-id in.anthropic.claude-haiku-5-5 \
  --system '[{"text":"Answer in one short sentence."}]' \
  --messages '[{"role":"user","content":[{"text":"What is an EC2 instance?"}]}]' \
  --inference-config maxTokens=1000 \
  --query "output.message.content[?text].text" --output text
```

**The model id is the tricky part.** Newer models often can't be called by their plain id. You call an **inference profile**, which spreads requests over several Regions:

| Prefix | Requests stay in |
|---|---|
| `in.` | India (Mumbai and Hyderabad) |
| `us.`, `eu.`, `apac.`, ... | That area |
| `global.` | Any commercial Region |

Choose by your **data location rules**. Models are also retired after some time, so keep the id in configuration and not in the code. Each model's page in the Bedrock guide lists its ids.

### From Python

```python
# file: ask.py
import os

import boto3
from botocore.config import Config

MODEL_ID = os.environ.get("MODEL_ID", "in.anthropic.claude-haiku-5-5")


def text_of(response):
    # an answer can also hold reasoning blocks, so take only the text ones
    blocks = response["output"]["message"]["content"]
    return "".join(b["text"] for b in blocks if "text" in b)


def ask(client, question):
    response = client.converse(
        modelId=MODEL_ID,
        system=[{"text": "You help a developer learn AWS. Be brief."}],
        messages=[{"role": "user", "content": [{"text": question}]}],
        inferenceConfig={"maxTokens": 2000},
    )
    if response["stopReason"] == "max_tokens":
        print("warning: the answer was cut off")
    usage = response["usage"]
    print(f"[tokens in {usage['inputTokens']}, out {usage['outputTokens']}]")
    return text_of(response)


if __name__ == "__main__":
    client = boto3.client(
        "bedrock-runtime",
        region_name="ap-south-1",
        config=Config(read_timeout=300, retries={"mode": "adaptive", "max_attempts": 5}),
    )
    print(ask(client, "When should I use Spot Instances?"))
```

The API has **no memory**. For a chat, send the earlier messages again each time, so long chats cost more per question.

### Least privilege

With an inference profile, IAM checks the **profile** and the **model in every Region** it can use:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["bedrock:InvokeModel", "bedrock:InvokeModelWithResponseStream"],
      "Resource": [
        "arn:aws:bedrock:ap-south-1:111122223333:inference-profile/in.anthropic.claude-haiku-5-5",
        "arn:aws:bedrock:ap-south-1::foundation-model/anthropic.claude-haiku-5-5",
        "arn:aws:bedrock:ap-south-2::foundation-model/anthropic.claude-haiku-5-5"
      ]
    }
  ]
}
```

`Converse` uses the same `InvokeModel` permission. Bedrock also has **API keys**: use the short-term kind (up to 12 hours) if a tool needs a key; AWS says long-term keys are only for trying things out.

## Clean up

A single call leaves nothing running. **Knowledge Bases** can: a vector store such as OpenSearch Serverless costs money even with no questions, so delete it after a lab.

## Common errors

| Error | Usual reason |
|---|---|
| `AccessDeniedException` | IAM, or the Marketplace subscription is missing or still being set up |
| "on-demand throughput isn't supported" | You used the plain model id. Use an inference profile id |
| `ThrottlingException` | Over your tokens or requests per minute. Retry with waiting, ask for a higher quota |
| Model not found | Wrong Region or a retired model |

## Good habits

- **Set `maxTokens` and a budget alert.**
- **Never trust the output blindly.** Check it before it goes into SQL, a shell or a web page.
- **User text can contain instructions** ("ignore your rules ..."), which is called prompt injection. Give the model only the permissions the task needs.
- **Start with a small, cheap model** and move up only when your own tests show that you must.

---

← [AWS IoT services](03-iot-services.md) | [Section overview](README.md) · [Quick view](notes.md)
