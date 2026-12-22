# Docker security tools

> Part of **Docker Swarm and security** (GeeksforGeeks Docker tutorial, section 10). Notes are in my own words.

## Which tool looks at what

No single tool covers everything. Each one looks at a different stage:

```text
 Dockerfile  -->  image  -->  registry  -->  running host and containers
     |              |             |                 |
  Hadolint       Trivy        Scout            Docker Bench
  build --check  Scout        signing          runtime monitors
                 SBOM
```

| Tool | Question it answers | Free? |
|---|---|---|
| **`docker build --check`** | Is my Dockerfile written correctly? (built in) | Yes |
| **Hadolint** | Same, with more rules, and it checks the shell in `RUN` | Open source |
| **Trivy** | Known holes, secrets and bad settings in an image, folder or cluster? | Open source |
| **Docker Scout** | Known holes, and which base image to move to? | Needs a Docker account; paid plans for more |
| **Syft / Grype** | What is inside the image (SBOM)? Is any of it vulnerable? | Open source |
| **Docker Bench** | Is this **host** set up safely? | Open source |

**CVE** means a public ID for a known hole, such as CVE-2022-24999. A scanner lists the packages in an image and compares them with CVE databases.

Only the built-in checks run on this page. The scanners download large databases, so their commands are marked `no-run`; they come from each tool's own docs.

## Lint the Dockerfile: build --check

This is part of BuildKit. It reads the Dockerfile and builds nothing.

```dockerfile
# file: bad/Dockerfile
FROM node:22-alpine as build
ENV DB_PASSWORD=changeme
WORKDIR app
CMD node server.js
```

```bash
docker build --check bad 2>&1 | grep -E '^(WARNING|Check)' || true
```

```text
Check complete, 4 warnings have been found!
WARNING: FromAsCasing - https://docs.docker.com/go/dockerfile/rule/from-as-casing/
WARNING: SecretsUsedInArgOrEnv - https://docs.docker.com/go/dockerfile/rule/secrets-used-in-arg-or-env/
WARNING: WorkdirRelativePath - https://docs.docker.com/go/dockerfile/rule/workdir-relative-path/
WARNING: JSONArgsRecommended - https://docs.docker.com/go/dockerfile/rule/json-args-recommended/
```

Four lines, four real problems: mixed upper and lower case, a password in the image, a relative folder, and a `CMD` that hides the signals from the app. With problems found, the exit code is not 0, so a CI job fails.

## Lint more: Hadolint

```bash
# no-run  (downloads the hadolint image)
docker run --rm -i hadolint/hadolint < Dockerfile
docker run --rm -i hadolint/hadolint hadolint --failure-threshold warning - < Dockerfile
```

Rules to know:

| Rule | Says |
|---|---|
| `DL3002` | The last `USER` should not be root |
| `DL3006`, `DL3007` | Give the image a tag, and not `latest` |
| `DL3008`, `DL3018` | Pin versions in `apt-get install` / `apk add` |
| `DL3020` | Use `COPY`, not `ADD`, for files and folders |
| `DL3025` | Write `CMD` and `ENTRYPOINT` in JSON form |

To skip one rule for a good reason, write it above the line: `# hadolint ignore=DL3018`.

## Scan an image: Trivy

```bash
# no-run  (downloads a vulnerability database)
brew install trivy                                   # Mac; see the docs for Linux
trivy image nginx:1.29-alpine                        # holes and secrets
trivy image --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 yourname/app:1.0
trivy fs --scanners vuln,secret,misconfig .          # the project folder, before a build
```

- `--ignore-unfixed` hides holes that have no fix yet, as you can't act on them today.
- `--exit-code 1` makes the command fail, so CI stops.

In GitHub Actions (inputs from the action's README):

```yaml
- run: docker build -t yourname/app:${{ github.sha }} .
- name: Scan the image
  uses: aquasecurity/trivy-action@<full-commit-sha>   # v0.36.0
  with:
    image-ref: yourname/app:${{ github.sha }}
    severity: CRITICAL,HIGH
    ignore-unfixed: true
    exit-code: "1"
```

**Why a commit SHA and not `@v0.36.0`?** In March 2026 attackers took over this very action: they moved its version tags to code that stole CI secrets ([advisory](https://github.com/aquasecurity/trivy/security/advisories/GHSA-69fq-xp46-6x23)). Bad Trivy releases were published as well. A tag can be moved; a full SHA can't. The lesson is for **every** third-party action and image: security tools are part of your supply chain too.

## Docker Scout

Docker's own scanner. Docker Desktop includes it; on a Linux server you install the plugin. You must be signed in.

```bash
# no-run  (needs a Docker account)
docker scout quickview yourname/app:1.0          # short summary
docker scout cves --only-severity critical,high yourname/app:1.0
docker scout recommendations yourname/app:1.0    # which base image is better
docker scout compare --to yourname/app:1.0 yourname/app:1.1
```

Its strong side is the advice: often one new base image removes most of the holes.

## SBOM: the list of ingredients

An **SBOM** (Software Bill of Materials) lists every package and version in an image. When the next big hole appears, you search your lists instead of rebuilding and guessing. The two common formats are **SPDX** and **CycloneDX**.

```bash
# no-run  (downloads scanner images or tools)
docker buildx build --sbom=true --provenance=true -t yourname/app:1.0 --push .   # attach it to the image
docker buildx imagetools inspect yourname/app:1.0 --format "{{ json .SBOM }}"    # read it back
docker scout sbom --format list yourname/app:1.0
trivy image --format cyclonedx --output sbom.json yourname/app:1.0
syft yourname/app:1.0 -o spdx-json=./sbom.spdx.json
grype sbom:./sbom.spdx.json                       # scan the list, not the image
```

**Provenance** is the sister idea: a record of how and from which source the image was built.

You can see the idea with tools you already have. This is a very small SBOM, made by hand:

```bash
docker run --rm nginx:1.29-alpine apk list --installed 2>/dev/null | awk '{print $1}' | sort | head -5
echo "packages: $(docker run --rm nginx:1.29-alpine apk list --installed 2>/dev/null | wc -l | tr -d ' ')"
echo "alpine alone: $(docker run --rm alpine:3.22 apk list --installed 2>/dev/null | wc -l | tr -d ' ')"
```

```text
alpine-baselayout-3.7.2-r0
alpine-baselayout-data-3.7.2-r0
alpine-keys-2.6-r0
alpine-release-3.23.4-r0
aom-libs-3.13.1-r1
packages: 72
alpine alone: 16
```

Fewer packages, fewer possible holes. That is the reason for small base images.

## Check the host: Docker Bench for Security

A script from Docker that tests a **host** against the CIS Docker Benchmark: daemon settings, file rights, running containers.

```bash
# no-run  (Linux host; the script needs root)
git clone https://github.com/docker/docker-bench-security.git
cd docker-bench-security
sudo sh docker-bench-security.sh
```

The README says the ready-made image on Docker Hub is out of date, so use the script or build the image yourself. Read it as a list of things to think about; not every `WARN` needs a fix.

## A quick audit with only docker inspect

No tool installed? Ask Docker itself. First, one careless container and one careful one:

```bash
docker run -d --name sec3-careless alpine:3.22 sleep 300 >/dev/null
docker run -d --name sec3-careful --user 1000 --read-only --cap-drop ALL \
  --security-opt no-new-privileges --memory 64m alpine:3.22 sleep 300 >/dev/null
docker inspect -f '{{.Name}} user=[{{.Config.User}}] privileged={{.HostConfig.Privileged}} readonly={{.HostConfig.ReadonlyRootfs}} capdrop={{.HostConfig.CapDrop}} mem={{.HostConfig.Memory}}' \
  sec3-careless sec3-careful
```

```text
/sec3-careless user=[] privileged=false readonly=false capdrop=[] mem=0
/sec3-careful user=[1000] privileged=false readonly=true capdrop=[ALL] mem=67108864
```

An empty `user` means root, and `mem=0` means no limit. On a server, run it for everything with `docker inspect -f '…' $(docker ps -q)`.

## Signing, and older names you will meet

| Name | Status |
|---|---|
| **Docker Content Trust** (`DOCKER_CONTENT_TRUST=1`) | Being retired; Docker planned the shutdown of its Notary v1 service for December 2026. Don't start with it |
| **Cosign** (Sigstore) | The common way to sign and verify images now |
| **Anchore Engine** | Archived in 2023. Use **Syft** and **Grype** from the same company |
| **Clair** | Alive; a scanner made to run as a service inside a registry (Quay) |
| **Falco** | Watches **running** containers for strange behaviour |
| **Calico** | Network policies, mostly for Kubernetes. Not an image scanner |

## A sensible start

1. Run `docker build --check` and Hadolint on every pull request.
2. Scan the image in CI; fail only on **fixable HIGH and CRITICAL** holes.
3. Rebuild and rescan every week. New holes appear in old images.
4. Create an SBOM for each release.
5. Run Docker Bench when you set up a new host.

## Common mistakes

- Scanning once, at release. The image did not change, but the list of known holes did.
- Failing the build on every LOW finding. People then learn to ignore the scanner.
- Thinking "0 CVEs" means safe. Scanners see **known** holes in packages, not bugs in your own code, and not a container started with `--privileged`.
- Mounting `docker.sock` into a scanner you don't trust. It gets root on the host.
- Installing security tools with an unread `curl | sh`, or by a movable tag, in a job that holds secrets.

## Clean up

```bash
docker rm -f sec3-careless sec3-careful
```

---

← [Docker security best practices](02-security-best-practices.md) | [Section overview](README.md) · [Quick view](notes.md)
