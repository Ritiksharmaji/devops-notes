# Project 2: a tested image, built by CI

> Part of **Practice** (GeeksforGeeks DevOps roadmap). Notes are in my own words.

**Size:** one week · **Cost:** nothing with a public repo · **Needs:** [Docker](../../03-docker/README.md), [CI/CD](../07-ci-cd/README.md)

## Goal

Every push to `main` produces a small, tested container image in a registry, tagged with the commit. A broken commit never becomes an image. You may use your own Node or Spring app; the example is a tiny Python app without dependencies, and the next projects use it again.

## Architecture

```text
git push --> GitHub Actions
               |-- unit tests ------- red? stop, no image
               |-- docker build
               |-- start it, call /health (smoke test)
               `-- push --> ghcr.io/yourname/shop:<commit>
                                        |
                             docker run / Compose / Kubernetes
```

## Steps

### 1. The app

It has the three endpoints every service should have: the page, a **health** check, and **metrics** for Prometheus.

```python
# file: app.py
import json
import os
import signal
import threading
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

VERSION = os.environ.get("APP_VERSION", "dev")
lock = threading.Lock()
requests = {}                      # (path, status) -> count

def respond(path):
    """Return status, content type and body for a path."""
    if path == "/":
        return 200, "application/json", json.dumps({"app": "shop", "version": VERSION})
    if path == "/health":
        return 200, "application/json", '{"status": "ok"}'
    if path == "/metrics":
        with lock:
            lines = [f'shop_requests_total{{path="{p}",status="{s}"}} {n}' for (p, s), n in sorted(requests.items())]
        return 200, "text/plain; version=0.0.4", "\n".join(["# TYPE shop_requests_total counter", *lines]) + "\n"
    return 404, "application/json", '{"error": "not found"}'

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        path = self.path.split("?")[0]
        status, kind, body = respond(path)
        label = path if status == 200 else "other"      # unknown paths must not create endless series
        with lock:
            requests[(label, status)] = requests.get((label, status), 0) + 1
        data = body.encode()
        self.send_response(status)
        self.send_header("Content-Type", kind)
        self.send_header("Content-Length", str(len(data)))
        self.end_headers()
        self.wfile.write(data)

if __name__ == "__main__":
    server = ThreadingHTTPServer(("0.0.0.0", int(os.environ.get("PORT", "8000"))), Handler)
    # docker stop and Kubernetes send SIGTERM: finish cleanly instead of being killed
    signal.signal(signal.SIGTERM, lambda *_: threading.Thread(target=server.shutdown).start())
    print("shop", VERSION, "is listening", flush=True)
    server.serve_forever()
    print("stopped cleanly", flush=True)
```

```python
# file: test_app.py
import json
import unittest
from app import respond

class AppTest(unittest.TestCase):
    def test_health(self):
        self.assertEqual(respond("/health")[0], 200)

    def test_page_shows_version(self):
        self.assertIn("version", json.loads(respond("/")[2]))

    def test_unknown_path(self):
        self.assertEqual(respond("/nope")[0], 404)
```

### 2. The Dockerfile

```dockerfile
# file: Dockerfile
FROM python:3.13-alpine AS base
WORKDIR /app
COPY app.py .

FROM base AS test
COPY test_app.py .
RUN python -m unittest -v

FROM base AS final
ARG APP_VERSION=dev
ENV APP_VERSION=$APP_VERSION PYTHONUNBUFFERED=1
RUN adduser -D -u 10001 app
USER 10001
EXPOSE 8000
HEALTHCHECK --interval=5s --timeout=2s CMD wget -qO- http://127.0.0.1:8000/health || exit 1
CMD ["python", "app.py"]
```

```bash
# file: .dockerignore
.git
.github
__pycache__
*.md
```

### 3. The same steps on your laptop

A pipeline is easier to repair when you can run its steps by hand.

```bash
docker build -q --target test -t p02-shop:test . >/dev/null && echo "tests passed"
docker build -q --target final --build-arg APP_VERSION=1.0.0 -t p02-shop:1.0.0 . >/dev/null
docker run -d --name p02-shop -p 127.0.0.1:8390:8000 p02-shop:1.0.0 >/dev/null
curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors localhost:8390/ && echo
curl -s localhost:8390/nope && echo
curl -s localhost:8390/metrics
docker exec p02-shop id -u
docker stop p02-shop >/dev/null && docker logs p02-shop
```

```text
tests passed
{"app": "shop", "version": "1.0.0"}
{"error": "not found"}
# TYPE shop_requests_total counter
shop_requests_total{path="/",status="200"} 1
shop_requests_total{path="other",status="404"} 1
10001
shop 1.0.0 is listening
172.17.0.1 - - [22/Dec/2026 16:12:41] "GET / HTTP/1.1" 200 -
172.17.0.1 - - [22/Dec/2026 16:12:41] "GET /nope HTTP/1.1" 404 -
172.17.0.1 - - [22/Dec/2026 16:12:41] "GET /metrics HTTP/1.1" 200 -
stopped cleanly
```

"stopped cleanly" shows that the app reacts to SIGTERM. Without that line, Docker waits ten seconds and kills it, and running requests are lost.

### 4. The workflow

```yaml
# file: .github/workflows/image.yml
name: image
on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

concurrency:
  group: image-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    permissions:
      contents: read
      packages: write            # only this job may push images
    env:
      IMAGE: ghcr.io/${{ github.repository }}
    steps:
      - uses: actions/checkout@v7
      - name: Unit tests
        run: docker build --target test .
      - name: Build
        run: |
          docker build --target final \
            --build-arg APP_VERSION=${GITHUB_SHA::7} \
            -t "$IMAGE:${GITHUB_SHA::7}" .
      - name: Smoke test
        run: |
          docker run -d --name shop -p 8000:8000 "$IMAGE:${GITHUB_SHA::7}"
          curl -fsS --retry 10 --retry-delay 1 --retry-all-errors http://localhost:8000/health
      - name: Push
        if: github.event_name == 'push'
        env:
          TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          echo "$TOKEN" | docker login ghcr.io -u "${{ github.actor }}" --password-stdin
          docker push "$IMAGE:${GITHUB_SHA::7}"
```

- Image names must be **lower case**. If your GitHub name has capital letters, write `ghcr.io/yourname/shop` by hand.
- Pull requests are tested, but push no image.
- `GITHUB_TOKEN` exists by itself and ends with the job. You store no password.
- For real work, pin actions to a full commit SHA: `uses: actions/checkout@<sha> # v7.0.1`. A tag can be moved to other code.

This workflow was checked for correct YAML, but not run on GitHub.

### 5. Prove that the gate works

Make a pull request that breaks a test. Take a screenshot of the red check, repair it, and put both in the README. Also protect `main` so that the check is required.

## Make it better

- Scan the image for known holes, and let the build fail on critical ones.
- Use `docker/build-push-action` with a cache and measure the time before and after.
- Build for `linux/amd64` and `linux/arm64`.
- Let Dependabot update the base image and the actions.

## What it proves

- You understand **build once, deploy many**, tags, and why `latest` is a bad version.
- Your image runs as a normal user, has a health check, and stops cleanly.
- You can write a pipeline with small permissions.

## Clean up

```bash
docker rm -f p02-shop >/dev/null
docker rmi p02-shop:test p02-shop:1.0.0 >/dev/null
```

---

← [Project 1: server check](01-project-server-check.md) | [Section overview](README.md) · [Quick view](notes.md) | [Project 3: a server from code](03-project-infrastructure.md) →
