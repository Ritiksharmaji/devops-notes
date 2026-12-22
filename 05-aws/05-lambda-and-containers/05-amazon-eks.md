# Amazon EKS

> Part of **Lambda and containers** (GeeksforGeeks AWS tutorial, section 5). Notes are in my own words.

## What it is

**Amazon EKS** (Elastic Kubernetes Service) is Kubernetes with the control plane run by AWS. You use normal `kubectl`, YAML and Helm. AWS runs the API server and etcd over several Availability Zones, replaces broken parts and patches them.

Why not install Kubernetes yourself on EC2? You can, but then etcd backups, certificates, upgrades and high availability are your night shift.

EKS is certified Kubernetes, so what you know from the [Kubernetes notes](../../04-kubernetes/README.md) works here. This page is about the AWS part.

## Who runs what

```
┌──────────── AWS runs ────────────┐      ┌──────── in your VPC ─────────┐
│ API server · etcd · scheduler    │◄────►│ nodes (EC2 or Fargate)       │
│ controller manager, multi-AZ     │      │   └── pods, with VPC IPs     │
└──────────────────────────────────┘      └──────────────────────────────┘
        you pay per cluster-hour                 you pay for the compute
```

## Where pods run

| Option | Who looks after the nodes | Notes |
|---|---|---|
| **EKS Auto Mode** | AWS: nodes, scaling, OS patches, load balancers, block storage | Easiest start; a fee on top of the EC2 price |
| **Managed node groups** | AWS helps with create and update; you choose types and start the upgrades | The classic way |
| **Self-managed nodes** | You | Special AMIs or settings |
| **Fargate** | No nodes; one small VM per pod | No DaemonSets, no privileged pods, no GPU |
| **Hybrid Nodes** | You, on your own hardware | Control plane stays in AWS |

## How AWS is connected to Kubernetes

| Need | EKS way |
|---|---|
| Who may use `kubectl`? | **Access entries**: an IAM role or user is linked to Kubernetes permissions. The old `aws-auth` ConfigMap is deprecated |
| A pod must read S3 | **EKS Pod Identity**: link an IAM role to a service account. The older way, **IRSA**, uses an OIDC provider |
| Pod network | **VPC CNI** add-on: each pod gets a real VPC IP. Small subnets can run out of addresses |
| `Service` of type `LoadBalancer`, `Ingress` | Auto Mode has it built in; otherwise install the **AWS Load Balancer Controller** |
| `PersistentVolume` | EBS CSI driver (one node) or EFS CSI driver (many nodes) |
| Node scaling | Auto Mode, **Karpenter**, or Cluster Autoscaler |

Never put AWS access keys in a pod. Use Pod Identity.

## Versions

Kubernetes brings a new minor version about every four months. In EKS each version gets **14 months of standard support**, then **12 months of extended support** at a much higher cluster price. In December 2026 the versions in standard support are 1.35, 1.36 and 1.37.

- Upgrade one minor version at a time: control plane first, then add-ons and nodes.
- Extended support is **on by default**, so an old cluster quietly becomes more expensive. Set the upgrade policy to `STANDARD` if you prefer an automatic upgrade.

## What is billed

- **Cluster fee**: 0.10 USD per hour in standard support, 0.60 USD per hour in extended support (AWS pricing page, December 2026). That is about 73 USD a month for an **empty** cluster.
- EC2 or Fargate for the pods, plus the Auto Mode fee if used.
- Load balancers, EBS volumes, NAT gateway, public IPv4 addresses, logs.

ECS has no cluster fee. For a small project this alone can decide the question. Prices: [aws.amazon.com/eks/pricing](https://aws.amazon.com/eks/pricing/).

## Hands-on: a small Auto Mode cluster

**Billable from the first minute** (cluster, EC2, NAT gateway, load balancer), not in the free tier. Delete it the same day.

You need `kubectl` and **`eksctl`**, the official command-line tool for EKS. It creates the VPC, roles and cluster through CloudFormation. Creation takes about 15 minutes.

```bash
export AWS_REGION=ap-south-1
CLUSTER=notes-eks

eksctl create cluster --name=$CLUSTER --region=$AWS_REGION --enable-auto-mode

aws eks update-kubeconfig --name $CLUSTER      # adds the cluster to ~/.kube/config
kubectl get nodepools
```

A deployment. The first pod makes Auto Mode start a node, so it stays `Pending` for a minute or so:

```yaml
# file: web.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: notes-web
spec:
  replicas: 2
  selector:
    matchLabels: { app: notes-web }
  template:
    metadata:
      labels: { app: notes-web }
    spec:
      containers:
        - name: web
          image: public.ecr.aws/nginx/nginx:stable
          ports:
            - containerPort: 80
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits: { memory: 256Mi }
```

```bash
kubectl apply -f web.yaml
kubectl get pods -o wide
kubectl port-forward deploy/notes-web 8080:80 &     # look at http://localhost:8080
```

`port-forward` is enough for a test and needs no load balancer.

Useful checks from the AWS side:

```bash
aws eks describe-cluster --name $CLUSTER \
  --query 'cluster.{status:status,version:version,support:upgradePolicy.supportType}'
aws eks list-addons --cluster-name $CLUSTER
aws eks list-access-entries --cluster-name $CLUSTER
aws eks update-cluster-config --name $CLUSTER --upgrade-policy supportType=STANDARD
```

### Give a pod access to S3

The role must trust the service `pods.eks.amazonaws.com` with the actions `sts:AssumeRole` and `sts:TagSession`. Then link it to a service account:

```bash
aws eks create-pod-identity-association --cluster-name $CLUSTER \
  --namespace default --service-account notes-web \
  --role-arn arn:aws:iam::111122223333:role/notes-web-pod-role
```

The pod must use `serviceAccountName: notes-web`. In Auto Mode the Pod Identity agent is already there; in other clusters install the add-on `eks-pod-identity-agent`.

## Clean up

First delete Kubernetes objects that created AWS resources (load balancers, volumes), then the cluster. Otherwise a left-over load balancer blocks the deletion of the VPC and keeps costing money.

```bash
kubectl delete -f web.yaml
kubectl delete service,ingress,pvc --all
eksctl delete cluster --name=$CLUSTER --region=$AWS_REGION
aws eks list-clusters
```

Check afterwards in the console: EC2 → Load Balancers and Volumes, VPC → NAT gateways.

## Common mistakes

- **"You must be logged in to the server"**: your IAM identity has no access entry. The creator of the cluster is admin; others must be added.
- **Pods `Pending`**: no node fits (requests too big), or subnets have no free IPs.
- **Public API endpoint open to the world**: it is still protected by IAM, but limit it with `publicAccessCidrs` or make it private.
- **Choosing EKS for one small API**. ECS or Lambda is cheaper and needs less care.

---
← [Amazon ECS in brief](04-amazon-ecs.md) | [Section overview](README.md) · [Quick view](notes.md) | [Amazon ECR](06-amazon-ecr.md) →
