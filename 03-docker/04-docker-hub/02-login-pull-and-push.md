# Log in, pull and push

> Part of **Docker Hub** (GeeksforGeeks Docker tutorial, section 4). Notes are in my own words.

## When you need to log in

| Action | Login needed? |
|--------|---------------|
| Pull a public image | No, but you get a lower [pull limit](01-what-is-docker-hub.md#pull-limits) |
| Pull a private image | Yes |
| Push any image | Yes, with write permission |

`docker login` sends your name and secret to a registry, checks them, and **saves them** so that later `pull` and `push` commands work without asking.

## Logging in to Docker Hub

```bash
# no-run  (needs a Docker account)
docker login                      # opens a browser: type the short code shown in the terminal
docker login -u yourname          # asks for a password: paste an access token here
docker logout                     # forget the saved login
```

- Plain `docker login` uses a **device code**: you get a code and a web address, and confirm in the browser. The password never touches the terminal.
- With `-u`, use an **access token**, not your account password. With two-factor login turned on, the password does not work here at all.

## Access tokens

An **access token** is a long random secret that stands in for your password. It is better because you can make one per machine, limit what it may do, and delete one without touching the others.

| | Personal access token (PAT) | Organization access token (OAT) |
|---|---|---|
| Belongs to | Your account | The organization |
| Limits | One permission level for **all** repositories you can reach | Chosen repositories and chosen actions |
| Use for | Your laptop, small projects | Production servers and company CI |

PAT levels for repositories: *public read-only*, *read-only*, *read & write*, *read, write & delete*. Pick the smallest one that works. A server that only pulls needs **read-only**.

If your CI is GitHub Actions and your organization has a Team or Business plan, an **OIDC connection** can replace the stored token with a short-lived one for each run.

## Practise the whole flow without an account

Every registry works the same way, so we can run one on our own machine and log in to that. It is the official `registry:3` image. The details of running one are in [section 08](../08-docker-registry/04-create-a-private-registry.md); here it is only the "other side".

First make a password file. The registry accepts only **bcrypt** hashes:

```bash
mkdir -p auth
docker run --rm alpine:3.22 sh -c \
  'apk add --no-cache -q apache2-utils && htpasswd -Bbn student demo-pass-only' > auth/htpasswd
cut -c1-15 auth/htpasswd

docker run -d --name hub-login-registry -p 8081:5000 \
  -v "$(pwd)/auth:/auth:ro" \
  -e REGISTRY_AUTH=htpasswd \
  -e REGISTRY_AUTH_HTPASSWD_REALM="Practice registry" \
  -e REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd \
  registry:3 > /dev/null

curl -s --retry 10 --retry-connrefused --retry-delay 1 --retry-all-errors \
  -o /dev/null -w 'without login: HTTP %{http_code}\n' http://localhost:8081/v2/
```

```text
student:$2y$05$
without login: HTTP 401
```

`401` means "the server is up, but who are you?".

### Step 1: name the image for that registry

The image **name decides where a push goes**. There is no "upload to" option. `docker tag` adds a second name to the same image; nothing is copied.

```bash
docker tag busybox:1.37 localhost:8081/student/tool:1.0.0
docker image ls --format '{{.Repository}}:{{.Tag}}  {{.ID}}' | grep -E '^(busybox:1.37|localhost:8081/student)'
```

```text
localhost:8081/student/tool:1.0.0  5b0da975d434
busybox:1.37  5b0da975d434
```

Same ID, two names. For Docker Hub the name would be `yourname/tool:1.0.0`.

### Step 2: pushing without a login fails

```bash
export DOCKER_CONFIG="$PWD/docker-config"
mkdir -p "$DOCKER_CONFIG"
echo '{"auths":{"example.invalid":{}}}' > "$DOCKER_CONFIG/config.json"
docker push -q localhost:8081/student/tool:1.0.0 || true
```

```text
push access denied, repository does not exist or may require authorization: authorization failed: no basic auth credentials
```

`DOCKER_CONFIG` tells the Docker client to use another folder in place of `~/.docker`. We use it here so that this practice never touches your real logins. It is also a good habit in CI. (The dummy entry makes Docker save to this file and not to your system keychain, so that we can look at it.)

### Step 3: log in the safe way, then push

```bash
export DOCKER_CONFIG="$PWD/docker-config"
printf '%s' 'demo-pass-only' | docker login localhost:8081 -u student --password-stdin 2>&1 | grep Succeeded
docker push -q localhost:8081/student/tool:1.0.0
```

```text
Login Succeeded
localhost:8081/student/tool:1.0.0

 Info -> Not all multiplatform-content is present and only the available single-platform image was pushed
         sha256:5b0da975d434… -> sha256:049bef498eca…
```

The `Info` line is not an error. `busybox:1.37` on Docker Hub covers many CPU types, but we pulled only ours, so only ours is pushed. That is why the digest changes.

`--password-stdin` reads the secret from standard input. **Never write `docker login -p SECRET`**: the secret then lands in your shell history and in the process list.

For Docker Hub the same step in CI is:

```bash
# no-run  (needs a Docker account)
printf '%s' "$DOCKERHUB_TOKEN" | docker login -u yourname --password-stdin
docker push yourname/tool:1.0.0
```

### Step 4: pull it back

Remove the local name, then pull from the registry, as another machine would:

```bash
export DOCKER_CONFIG="$PWD/docker-config"
docker image rm localhost:8081/student/tool:1.0.0 > /dev/null
docker pull localhost:8081/student/tool:1.0.0 | tail -2
docker run --rm localhost:8081/student/tool:1.0.0 echo "pulled image works"
```

```text
Status: Downloaded newer image for localhost:8081/student/tool:1.0.0
localhost:8081/student/tool:1.0.0
pulled image works
```

## Where is the login saved?

Look at the file from our practice login:

```bash
cat docker-config/config.json
echo
sed -n 's/.*"auth": "\([^"]*\)".*/\1/p' docker-config/config.json | base64 -d
echo
```

```text
{
	"auths": {
		"example.invalid": {},
		"localhost:8081": {
			"auth": "c3R1ZGVudDpkZW1vLXBhc3Mtb25seQ=="
		}
	}
}
student:demo-pass-only
```

The value under `auth` is only **base64**. That is not encryption: anyone who can read the file has the password. This is why a **credential store** matters.

| Store | System | Helper name |
|-------|--------|-------------|
| macOS Keychain | macOS | `osxkeychain` |
| Windows Credential Manager | Windows | `wincred` |
| `pass` or Secret Service | Linux | `pass`, `secretservice` |

- **Docker Desktop** sets this up for you.
- On a Linux server, install the helper program (`docker-credential-pass`, for example) and put its name in `~/.docker/config.json`:

```bash
# no-run  (example of the setting, do not overwrite your own file)
cat > ~/.docker/config.json <<'JSON'
{
  "credsStore": "pass"
}
JSON
```

If you were logged in already, run `docker logout` and `docker login` again so that the old plain copy goes away. There is also `credHelpers`, which sets a different helper **for one registry**. AWS ECR uses it, for example.

## Log out

```bash
export DOCKER_CONFIG="$PWD/docker-config"
docker logout localhost:8081
docker pull -q localhost:8081/student/tool:1.0.0 || true
```

```text
Removing login credentials for localhost:8081
Error response from daemon: failed to resolve reference "localhost:8081/student/tool:1.0.0": pull access denied, repository does not exist or may require authorization: authorization failed: no basic auth credentials
```

Logging out only deletes the saved copy on this machine. If a token leaked, **delete the token** on the website too.

## Useful pull and push options

| Command | What it does |
|---------|--------------|
| `docker pull IMAGE` | Get one tag (`latest` if you give none) |
| `docker pull IMAGE@sha256:…` | Get the exact content |
| `docker pull --platform linux/amd64 IMAGE` | Get another architecture than yours |
| `docker pull -a REPO` | Get **every** tag. Can be huge, and uses up your limit |
| `docker push REPO:TAG` | Send one tag |
| `docker push -a REPO` | Send every local tag of that repository |
| `-q` | Print only the result |

Only missing layers travel. If the registry already has a layer, push says `Layer already exists`, and pull says `Already exists`. That is why the second push of an app is fast.

## Reading the errors

| Message | Usual cause | Fix |
|---------|-------------|-----|
| `no basic auth credentials` | Not logged in to that registry | `docker login HOST` |
| `denied: requested access to the resource is denied` | Wrong namespace, or a token without write permission | Tag as `yourname/...`; check the token |
| `pull access denied ... repository does not exist or may require 'docker login'` | Typing mistake, or a private image | Check the name, log in |
| `manifest unknown` / `not found` | The tag does not exist | Check the Tags page |
| `toomanyrequests` / `429` | Pull limit | Log in, or use a cache |
| `no matching manifest for linux/arm64` | The image was not built for your CPU | Ask for a multi-platform image, or use `--platform` |

## Common mistakes

- **Pushing `app:1.0`.** Docker reads it as `docker.io/library/app` and refuses. Add your namespace.
- **`docker login` with no host, then pushing to another registry.** Each registry needs its own login.
- **Your account password in CI.** Use a token with few rights.
- **Logging in on a shared server and leaving.** Log out, or use a separate `DOCKER_CONFIG`.

## Clean up

```bash
docker rm -fv hub-login-registry
docker image rm localhost:8081/student/tool:1.0.0 2>/dev/null || true
```

---
← [What is Docker Hub?](01-what-is-docker-hub.md) | [Section overview](README.md) · [Quick view](notes.md) | [Publishing an image](03-publishing-an-image.md) →
