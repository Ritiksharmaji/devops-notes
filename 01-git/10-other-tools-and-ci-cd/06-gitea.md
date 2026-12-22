# A private Git server with Gitea

> Part of **Other tools and CI/CD** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is

**Gitea** is a small, free, self-hosted Git service: repositories, a web page, users and teams, pull requests, issues, packages, and CI. It is one program and runs on a small server.

It is the step after the bare [SSH server](../02-installation-and-setup/README.md):

| | SSH + bare repo | Gitea | GitLab (own server) |
|---|---|---|---|
| Web page, pull requests | No | Yes | Yes |
| Rights per person and repo | No | Yes | Yes |
| CI/CD | Own hooks | Gitea Actions | GitLab CI/CD |
| Memory need | Almost none | Small | Several GB |

## Try it in Docker

```bash
# no-run  (starts a server on your machine)
docker volume create gitea-data
docker volume create gitea-config
docker run -d --name gitea \
  -p 127.0.0.1:3000:3000 -p 127.0.0.1:2222:2222 \
  -v gitea-data:/var/lib/gitea -v gitea-config:/etc/gitea \
  gitea/gitea:28.5.0-rootless
```

Open `http://localhost:3000`, finish the setup page (SQLite is fine for a test), and create your user. The **first** user becomes the administrator.

Then create an empty repo `shop` on the page, and push:

```bash
# no-run  (needs the server above)
git remote add origin http://localhost:3000/asha/shop.git
git push -u origin main

# or over SSH, after adding your public key on the page
git remote set-url origin ssh://git@localhost:2222/asha/shop.git
```

## On Kubernetes and AKS

The tutorial installs it on **AKS**, the Kubernetes service of Azure. The path is always the same:

```text
 1. cluster          az aks create ...
 2. chart            helm install gitea ... -f values.yaml
 3. storage          a PersistentVolumeClaim for repos and database
 4. access           Service / Ingress with TLS for the page, port 22 for SSH
 5. use              create a repo, git push
 6. clean up         delete the resource group, or it costs money
```

The full version, with a manifest by hand first and then Helm on AKS, is in the [Kubernetes notes: projects and practice](../../04-kubernetes/09-projects-and-practice/README.md).

## Gitea Actions

The workflow files look like GitHub Actions, in the folder `.gitea/workflows/`. Many simple GitHub workflows run with few changes. You must install a **runner** yourself.

## Before you use it for real work

- **Backup**: repos **and** database **and** the configuration. Try a restore once.
- **Close registration**, or strangers create accounts.
- **HTTPS** in front of the page.
- **Updates**: read the release notes, back up, then change the image version.
- If this server is down, nobody can push. Who will repair it?

## Common mistakes

- No volume: the container is recreated and all repos are gone.
- The clone address on the page shows `localhost`. Set the real address (`ROOT_URL`, `SSH_DOMAIN`) in the configuration.
- Forgetting the SSH port in the address, when it is not 22.

---

← [GitLab CI/CD](05-gitlab-ci-cd.md) | [Section overview](README.md) · [Quick view](notes.md) | [Deploying with Git](07-deploying-with-git.md) →

---

← [GitLab CI/CD](05-gitlab-ci-cd.md) | [Section overview](README.md) · [Quick view](notes.md) | [Deploying with Git](07-deploying-with-git.md) →
