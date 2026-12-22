# Create a private repository and push an image

> Part of **Docker Registry** (GeeksforGeeks Docker tutorial, section 8). Notes are in my own words.

There are two ways to get a private place for your images:

1. **A private repository on a hosted service.** A few clicks.
2. **Your own registry server.** We build one below, with a login, storage that survives, and cleanup.

## The quick way: a private repository on Docker Hub

1. On `hub.docker.com`: **My Hub > Repositories > Create repository**.
2. Choose your namespace, a name, and the visibility **Private**. The free plan includes one.
3. Push to it, and invite people under the **Collaborators** settings.

```bash
# no-run  (needs a Docker account)
docker login
docker tag shop-api:1.0.0 yourname/shop-api:1.0.0
docker push yourname/shop-api:1.0.0
```

**Create it as private before you push.** When a push creates the repository, your account's default visibility decides, and that may be public.

## The full way: your own registry

What we want:

```text
             login needed           named volume
 docker  ---- :8170 ---->  registry:3  ---->  /var/lib/registry
                              |
                              +-- auth/htpasswd   (users)
```

### Step 1: create the users

The registry reads users from an **`htpasswd`** file, and accepts **only bcrypt** hashes (`-B`). The `registry` image has no tool to make one, so we use a throwaway container:

```bash
mkdir -p auth
docker run --rm alpine:3.22 sh -c '
  apk add --no-cache -q apache2-utils
  htpasswd -Bbn ci     demo-ci-only
  htpasswd -Bbn server demo-server-only' | grep . > auth/htpasswd
cut -d: -f1 auth/htpasswd
```

```text
ci
server
```

For real use, do not write the password on the command line, because it stays in your shell history. Leave out `-b` and `htpasswd` asks for it.

### Step 2: describe it in Compose

```yaml
# file: compose.yaml
name: reg-private
services:
  registry:
    image: registry:3
    container_name: reg-private
    restart: unless-stopped
    ports:
      - "127.0.0.1:8170:5000"
    environment:
      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: "Private registry"
      REGISTRY_AUTH_HTPASSWD_PATH: /auth/htpasswd
      REGISTRY_STORAGE_DELETE_ENABLED: "true"
    volumes:
      - registry-data:/var/lib/registry
      - ./auth:/auth:ro
volumes:
  registry-data:
```

| Line | Why |
|------|-----|
| `127.0.0.1:8170:5000` | Reachable only from this machine. Put a TLS proxy in front before you open it to others |
| `REGISTRY_...` | Any setting of the config file can be given this way. `auth.htpasswd.path` becomes `REGISTRY_AUTH_HTPASSWD_PATH` |
| `registry-data` | The images. Without a named volume they are lost with the container |
| `./auth:/auth:ro` | The user file, read-only |
| `DELETE_ENABLED` | Allows deleting images through the API |

```bash
docker compose up -d 2>&1 | grep -E 'Started|Created' | tail -1
curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors \
  -o /dev/null -w 'no login:   HTTP %{http_code}\n' http://localhost:8170/v2/
curl -s -u ci:demo-ci-only -o /dev/null -w 'with login: HTTP %{http_code}\n' http://localhost:8170/v2/
```

```text
no login:   HTTP 401
with login: HTTP 200
```

### Step 3: log in, tag, push

We keep the login in a folder of its own, so your real `~/.docker/config.json` stays untouched ([explained here](../04-docker-hub/02-login-pull-and-push.md)):

```bash
export DOCKER_CONFIG="$PWD/docker-config"
mkdir -p "$DOCKER_CONFIG"
echo '{"auths":{"example.invalid":{}}}' > "$DOCKER_CONFIG/config.json"

printf '%s' 'demo-ci-only' | docker login localhost:8170 -u ci --password-stdin 2>&1 | grep Succeeded
docker tag busybox:1.37 localhost:8170/shop/tool:1.0.0
docker tag alpine:3.22  localhost:8170/shop/base:3.22
docker push -q localhost:8170/shop/tool:1.0.0 | head -1
docker push -q localhost:8170/shop/base:3.22 | head -1
```

```text
Login Succeeded
localhost:8170/shop/tool:1.0.0
localhost:8170/shop/base:3.22
```

### Step 4: list what is inside

`registry:3` has no web page. You ask its API:

```bash
AUTH="-u ci:demo-ci-only"
curl -s $AUTH http://localhost:8170/v2/_catalog
curl -s $AUTH http://localhost:8170/v2/shop/tool/tags/list
curl -sI $AUTH -H 'Accept: application/vnd.oci.image.index.v1+json, application/vnd.oci.image.manifest.v1+json' \
  http://localhost:8170/v2/shop/tool/manifests/1.0.0 | grep -i docker-content-digest
```

```text
{"repositories":["shop/base","shop/tool"]}
{"name":"shop/tool","tags":["1.0.0"]}
Docker-Content-Digest: sha256:049bef498eca…
```

| Request | Answer |
|---------|--------|
| `GET /v2/` | `200` if the login is fine |
| `GET /v2/_catalog?n=100` | Repositories (in pages) |
| `GET /v2/<name>/tags/list` | Tags of one repository |
| `HEAD /v2/<name>/manifests/<tag>` | The digest, in a header |
| `DELETE /v2/<name>/manifests/<digest>` | Remove an image |

Without the `Accept` header the registry may say that the manifest is unknown, because you did not say which formats you understand.

### Step 5: prove that it survives

Delete the container, start a new one, and pull:

```bash
export DOCKER_CONFIG="$PWD/docker-config"
docker rm -f reg-private > /dev/null
docker image rm localhost:8170/shop/tool:1.0.0 > /dev/null
unset DOCKER_CONFIG; docker compose up -d > /dev/null 2>&1
export DOCKER_CONFIG="$PWD/docker-config"
curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors -o /dev/null http://localhost:8170/v2/
docker pull -q localhost:8170/shop/tool:1.0.0
```

```text
localhost:8170/shop/tool:1.0.0
```

New container, same volume, same images. (`unset` is there because the Compose plugin may be installed in your normal Docker config folder.)

### Step 6: delete an image and free the space

Deleting has **two parts**. First remove the manifest, by **digest**:

```bash
AUTH="-u ci:demo-ci-only"
DIGEST=$(curl -sI $AUTH -H 'Accept: application/vnd.oci.image.index.v1+json, application/vnd.oci.image.manifest.v1+json' \
  http://localhost:8170/v2/shop/base/manifests/3.22 | tr -d '\r' | awk 'tolower($1)=="docker-content-digest:"{print $2}')
curl -s $AUTH -X DELETE -o /dev/null -w 'delete: HTTP %{http_code}\n' \
  "http://localhost:8170/v2/shop/base/manifests/$DIGEST"
curl -s $AUTH http://localhost:8170/v2/shop/base/tags/list
docker exec reg-private du -sh /var/lib/registry
```

```text
delete: HTTP 202
{"name":"shop/base","tags":[]}
6.0M	/var/lib/registry
```

The tag is gone, but the disk is as full as before. The layers stay until **garbage collection** removes pieces that nobody points to:

```bash
docker compose stop > /dev/null 2>&1
docker compose run --rm registry garbage-collect --delete-untagged /etc/distribution/config.yml 2>&1 \
  | grep -E 'eligible for deletion$'
docker compose start > /dev/null 2>&1
docker exec reg-private du -sh /var/lib/registry
```

```text
3 blobs marked, 3 blobs and 0 manifests eligible for deletion
2.0M	/var/lib/registry
```

**Stop the registry first**, or make it read-only. If somebody pushes during the cleanup, the new layers can be deleted by mistake. Add `--dry-run` to see what would go.

## Before other machines use it

1. **TLS.** Put nginx, Caddy or Traefik with a real certificate in front, or give the registry a certificate ([how](03-private-registries.md#tls-why-your-registry-needs-a-certificate)). Behind nginx, set `client_max_body_size 0`, or large layers fail with `413`.
2. **Rights.** Basic auth has no roles: **every user can push and pull everything.** For real roles use Harbor or a cloud registry.
3. **Storage.** For more than one server, store images in S3 or similar, not on one disk:

```bash
# no-run  (needs an S3 bucket)
docker run -d --name registry -p 5000:5000 \
  -e REGISTRY_STORAGE=s3 \
  -e REGISTRY_STORAGE_S3_REGION=eu-west-1 \
  -e REGISTRY_STORAGE_S3_BUCKET=my-registry-images \
  registry:3
```

4. **Backup** of the volume ([how](../06-engine-and-storage/02-backing-up-a-container.md)), and an alert for disk space.
5. **Port 5000 on macOS** may already be used by AirPlay Receiver. Choose another host port.

Tutorials with `registry:2` still work in the same way. In version 3 the config file moved from `/etc/docker/registry/config.yml` to `/etc/distribution/config.yml`, and some old storage drivers were removed.

## Common mistakes

- **No volume name.** The image declares an anonymous volume, so the data seems to be "saved", but a new container gets a new empty one.
- **`htpasswd` without `-B`.** Login always fails, because only bcrypt works.
- **Deleting tags and expecting free space.** Run the garbage collection.
- **Pushing to `shop/tool:1.0.0`.** Without the host, it goes to Docker Hub.
- **Opening port 5000 to the internet** without login and TLS.

## Clean up

```bash
docker compose down -v > /dev/null 2>&1
docker image rm localhost:8170/shop/tool:1.0.0 localhost:8170/shop/base:3.22 > /dev/null
docker ps -aq --filter name=reg-private | wc -l | tr -d ' '
```

---
← [Private registries](03-private-registries.md) | [Section overview](README.md) · [Quick view](notes.md)
