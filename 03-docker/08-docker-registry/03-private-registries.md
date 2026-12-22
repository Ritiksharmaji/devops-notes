# Private registries

> Part of **Docker Registry** (GeeksforGeeks Docker tutorial, section 8). Notes are in my own words.

## What it is and why you want one

A **private registry** gives out images only to people and machines that log in. Reasons to use one:

- **Your code is inside the image.** Company apps must not be public.
- **Speed.** A registry in the same cloud region as your servers is fast, and often has no transfer cost.
- **Control.** You decide who may push, how long images are kept, and which ones are scanned.
- **Independence.** No pull limits, and no surprise when a public image disappears.

Two meanings get mixed up:

| | Private **repository** | Private **registry** |
|---|---|---|
| What | One closed repository on a shared service | A whole server for you only |
| Example | `yourname/secret-app` on Docker Hub | `123456789012.dkr.ecr.eu-west-1.amazonaws.com`, or your own `registry.example.com` |
| Who runs it | The service | You, or your cloud provider |

## Hosted or self-hosted?

| Option | You take care of | Good for |
|--------|------------------|----------|
| **AWS ECR** | IAM rules, cleanup rules | Apps on ECS, EKS, Lambda |
| **Google Artifact Registry** | IAM rules | GKE, Cloud Run |
| **Azure Container Registry** | Entra ID roles | AKS, Container Apps |
| **GHCR** or **GitLab registry** | Package permissions | Images built from that Git repository |
| **Docker Hub private** | Members and tokens | Small teams |
| **Harbor** (self-hosted) | A server, its database, updates, backups | Companies that must keep it in-house and want scanning and user roles |
| **`registry:3`** (self-hosted) | TLS, passwords, disk, cleanup | Labs, CI cache, offline networks |

**Simple advice:** if your app runs in a cloud, use that cloud's registry. Run your own only when you have a reason.

## How login works

A client that has no login gets `401` and a header that says how to log in:

| Method | How | Used by |
|--------|-----|---------|
| **Basic auth** | User and password in each request | `registry:3` with an `htpasswd` file |
| **Token auth** | The client gets a short-lived token from an auth server, for one repository and one action | Docker Hub, GHCR, GitLab, Harbor |
| **Cloud identity** | The cloud's own login makes a temporary password | ECR, Artifact Registry, ACR |

For you the command is always `docker login HOST`:

```bash
# no-run  (needs accounts)
# GitHub: a personal access token with write:packages
printf '%s' "$GITHUB_TOKEN" | docker login ghcr.io -u yourname --password-stdin

# AWS ECR: the user name is always AWS, and the password works for 12 hours
aws ecr get-login-password --region eu-west-1 \
  | docker login --username AWS --password-stdin 123456789012.dkr.ecr.eu-west-1.amazonaws.com

# Your own registry
docker login registry.example.com
```

Then name the image with the host, and push:

```bash
# no-run  (needs an AWS account)
REG=123456789012.dkr.ecr.eu-west-1.amazonaws.com
aws ecr create-repository --repository-name shop/api
docker tag shop-api:1.0.0 $REG/shop/api:1.0.0
docker push $REG/shop/api:1.0.0
```

By default ECR does **not** create a repository on push, so you create it first. Docker Hub does create it.

## TLS: why your registry needs a certificate

Docker insists on **HTTPS** for every registry except those on `localhost`. There is a good reason: with basic auth over plain HTTP, anybody on the network can read the password, or swap the image.

Let us see the error that everybody meets. `172.17.0.1` below is Docker's own bridge address, so it counts as "another machine" and not as localhost:

```bash
GW=$(docker network inspect bridge --format '{{(index .IPAM.Config 0).Gateway}}')
docker run -d --name reg-plain -p 8164:5000 registry:3 > /dev/null
curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors -o /dev/null http://localhost:8164/v2/
docker tag busybox:1.37 $GW:8164/demo:1
docker push -q $GW:8164/demo:1 2>&1 | grep -o 'http: server.*' || true
```

```text
http: server gave HTTP response to HTTPS client
```

The Docker client spoke HTTPS, but the registry spoke HTTP.

### Give it a certificate

For real use, take a certificate from **Let's Encrypt**, or put the registry behind a reverse proxy (nginx, Caddy, Traefik) or a load balancer that has one. For practice we make a **self-signed** one:

```bash
GW=$(docker network inspect bridge --format '{{(index .IPAM.Config 0).Gateway}}')
mkdir -p certs
openssl req -x509 -newkey rsa:2048 -nodes -days 30 \
  -keyout certs/registry.key -out certs/registry.crt \
  -subj "/CN=registry.example.com" \
  -addext "subjectAltName=DNS:registry.example.com,DNS:localhost,IP:$GW" 2> /dev/null

docker run -d --name reg-tls -p 8165:5000 \
  -v "$(pwd)/certs:/certs:ro" \
  -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/registry.crt \
  -e REGISTRY_HTTP_TLS_KEY=/certs/registry.key \
  registry:3 > /dev/null

curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors \
  --cacert certs/registry.crt -o /dev/null -w 'HTTPS works: %{http_code}\n' https://localhost:8165/v2/
```

```text
HTTPS works: 200
```

The name that clients use must be in **`subjectAltName`**. The old `CN` field alone is not enough.

But Docker does not know who signed this certificate, so a push still fails, with a different error:

```bash
GW=$(docker network inspect bridge --format '{{(index .IPAM.Config 0).Gateway}}')
docker tag busybox:1.37 $GW:8165/demo:1
docker push -q $GW:8165/demo:1 2>&1 | grep -o 'x509:.*' || true
```

```text
x509: certificate signed by unknown authority
```

### Make Docker trust it

Copy the certificate to every Docker host, to a folder named after the registry **with its port**. No restart is needed:

```bash
# no-run  (Linux host, needs sudo)
sudo mkdir -p /etc/docker/certs.d/registry.example.com:5000
sudo cp certs/registry.crt /etc/docker/certs.d/registry.example.com:5000/ca.crt
docker push registry.example.com:5000/demo:1
```

On Docker Desktop, add the certificate to the macOS Keychain or the Windows certificate store, and restart Docker.

### The shortcut to avoid

```json
{ "insecure-registries": ["registry.example.com:5000"] }
```

This line in `/etc/docker/daemon.json` tells Docker to accept bad certificates and plain HTTP for that host. Passwords and images then travel without protection. Use it only in a closed test network.

| You see | It means | Do this |
|---------|----------|---------|
| `server gave HTTP response to HTTPS client` | The registry has no TLS | Add a certificate |
| `x509: certificate signed by unknown authority` | Self-signed or company certificate | Install the CA in `certs.d` |
| `x509: certificate is valid for A, not B` | Wrong name in the certificate | New certificate with the right `subjectAltName` |
| `no basic auth credentials` | Not logged in to this host | `docker login HOST` |

## Pulling from servers and clusters

The machine that **runs** the container needs the login, not only your laptop.

| Where it runs | How it gets access |
|---------------|--------------------|
| A single server | `docker login` once, with a **read-only** token |
| ECS or EKS with ECR | An IAM role. There is no password to store |
| Kubernetes, other registry | A Secret of type `docker-registry`, named in `imagePullSecrets` |
| Docker Swarm | `docker stack deploy --with-registry-auth` |

```bash
# no-run  (needs a cluster)
kubectl create secret docker-registry regcred \
  --docker-server=registry.example.com --docker-username=ci --docker-password="$TOKEN"
```

A missing one is the most common cause of `ImagePullBackOff`.

## Running it well

- **Few rights.** CI may push. Servers may only pull. Give each its own token.
- **Tags that cannot be overwritten**, for release versions. ECR, Harbor and Docker Hub can enforce this.
- **Cleanup rules.** For example: delete untagged images after 7 days and keep the last 20 releases. ECR calls this a *lifecycle policy*.
- **Scanning** on push, and again later: new bugs are found in old images.
- **Backup or replication**, if you host it yourself. When the registry is down, no server can start a new version.

## Common mistakes

- **Leaving a self-hosted registry open.** `registry:3` has **no login by default**. On a public address, everybody can read and overwrite your images.
- **Basic auth without TLS.** The password is only base64 in each request.
- **An ECR login that worked yesterday.** It lasts 12 hours. Use the ECR credential helper, or log in again in each CI job.
- **Baking registry passwords into an image.** Use build secrets (`RUN --mount=type=secret`).

## Clean up

```bash
GW=$(docker network inspect bridge --format '{{(index .IPAM.Config 0).Gateway}}')
docker rm -fv reg-plain reg-tls
docker image rm $GW:8164/demo:1 $GW:8165/demo:1 > /dev/null
```

---
← [Using public repositories](02-public-repositories.md) | [Section overview](README.md) · [Quick view](notes.md) | [Create a private registry](04-create-a-private-registry.md) →
