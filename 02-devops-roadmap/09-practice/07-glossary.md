# DevOps glossary (my addition)

> Part of **Practice** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

One page of words you hear in every team. One line each.

## Process

| Word | Meaning |
|---|---|
| **Artifact** | The result of a build: jar, image, archive |
| **CI / CD** | Continuous integration / delivery or deployment |
| **Pipeline** | The automatic steps from commit to production |
| **Runner / agent** | The machine that runs a pipeline job |
| **Trunk-based development** | Everybody merges small changes into one main branch at least daily |
| **Feature flag** | A switch that turns code on without a new deployment |
| **Rolling / blue-green / canary** | Replace step by step / switch between two environments / few users first |
| **Rollback / roll forward** | Go back to the old version / repair with a new one |
| **Smoke test** | A quick check after deployment: is it alive? |
| **Shift left** | Test and check security earlier |
| **DORA metrics** | Five numbers about delivery speed and stability |
| **Toil** | Repeated manual work without lasting value |

## Infrastructure

| Word | Meaning |
|---|---|
| **IaC** | Infrastructure as code |
| **Declarative / imperative** | Describe the result / describe the steps |
| **Idempotent** | Twice gives the same as once |
| **Drift** | Reality differs from the code |
| **State (Terraform)** | The file that connects code and real resources |
| **Immutable infrastructure** | Replace servers, never change them |
| **Provisioning** | Creating resources |
| **Configuration management** | Keeping software and settings on machines right (Ansible, Puppet, Chef) |
| **Region / availability zone** | A geographic area / separate data centres in it |
| **Horizontal / vertical scaling** | More machines / a bigger machine |
| **Serverless** | You bring code; the provider runs and scales it |
| **FinOps** | Teams see and manage their cloud cost |

## Containers

| Word | Meaning |
|---|---|
| **Image / container** | The package / a running instance of it |
| **Registry** | Storage for images |
| **Orchestrator** | Runs containers on many machines (Kubernetes) |
| **Pod** | Smallest unit in Kubernetes: one or more containers together |
| **Sidecar** | A helper container next to the app |
| **Helm chart** | A package of Kubernetes YAML with settings |
| **Operator** | A program in the cluster that manages another application |
| **Service mesh** | A layer for traffic between services: encryption, retries, metrics |
| **GitOps** | Git holds the desired state; an agent makes it real |
| **Reconciliation** | The loop: compare, repair, repeat |

## Reliability

| Word | Meaning |
|---|---|
| **SLI / SLO / SLA** | Measured value / internal goal / contract |
| **Error budget** | How much may fail within the SLO |
| **Observability** | Understanding a system from its metrics, logs and traces |
| **Golden signals** | Latency, traffic, errors, saturation |
| **p95** | 95 % of the requests are faster than this |
| **MTTR** | Mean time to recover or repair |
| **RTO / RPO** | How long recovery may take / how much data may be lost |
| **Runbook** | Steps for a known problem |
| **Postmortem** | Blameless review after an incident |
| **On-call** | Being the person the alert goes to |
| **Chaos engineering** | Breaking things on purpose to learn |
| **Single point of failure** | One part that stops everything |

## Security

| Word | Meaning |
|---|---|
| **Least privilege** | Only the permissions that are needed |
| **IAM** | Who may do what |
| **MFA** | A second proof at login |
| **OIDC** | A standard to prove identity; here: CI gets cloud access without a stored key |
| **mTLS** | Both sides show a certificate |
| **CVE** | A number for a known vulnerability |
| **SBOM** | A list of everything inside an artifact |
| **SAST / DAST** | Scan the code / scan the running app |
| **Supply-chain attack** | Attack through a dependency or build tool |
| **Secret rotation** | Changing keys regularly, or after a leak |
| **Bastion** | A guarded jump server into a private network |

---

← [Interview questions](06-interview-questions.md) | [Section overview](README.md) · [Quick view](notes.md)
