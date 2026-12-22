# Your own Git server on Ubuntu

> Part of **Installation and setup** (GeeksforGeeks Git tutorial). Notes are in my own words.

## The idea

A Git server needs no special program. It is:

1. a machine with **SSH**,
2. a user, usually called `git`,
3. one **bare repository** per project.

```text
 Asha's laptop --ssh key-->  git@server  -->  /srv/git/shop.git (bare)
 Ravi's laptop --ssh key-->      "
```

| Use this | Use something else |
|---|---|
| Small team, private code, one server you know | You want pull requests, issues, a web page → **Gitea**, GitLab, GitHub |
| Learning how Git transport works | You need rights per person and repo → Gitolite or Gitea |

## Step 1: the bare repository, locally

Everything except SSH can be tried on your own machine. The folder `srv/git` plays the server:

```bash
mkdir -p srv/git
git init --bare -q --initial-branch=main srv/git/shop.git
ls -F srv/git/shop.git
```

```text
config
description
HEAD
hooks/
info/
objects/
refs/
```

Asha has a project and pushes it:

```bash
git init -q shop && cd shop
echo "tea" > items.txt && git add . && git commit -qm "First item"
git remote add origin ../srv/git/shop.git
git push -u origin main 2>&1 | tail -2
cd ..
```

```text
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

Ravi clones, changes and pushes. Asha gets it:

```bash
git clone -q srv/git/shop.git ravi
echo "coffee" >> ravi/items.txt
git -C ravi -c user.name="Ravi" commit -qam "Add coffee"
git -C ravi push -q
git -C shop pull -q
cat shop/items.txt
```

```text
tea
coffee
```

That is a complete Git server. SSH only changes the address, from a path to `git@server:/srv/git/shop.git`.

## Step 2: the Ubuntu server

```bash
# no-run  (on the server, needs sudo)
sudo apt update
sudo apt install -y git openssh-server

# a user without a password: login only with keys
sudo adduser --disabled-password --gecos "Git" git
sudo install -d -m 700 -o git -g git /home/git/.ssh
sudo install -m 600 -o git -g git /dev/null /home/git/.ssh/authorized_keys

# a place for the repositories, owned by git
sudo install -d -o git -g git /srv/git
sudo -u git git init --bare --initial-branch=main /srv/git/shop.git
```

Why `sudo -u git git init`? The folder must belong to the `git` user. If root owns it, pushes fail with "permission denied", or Git stops with "detected dubious ownership".

## Step 3: let people in

Each person sends you their **public** key ([SSH keys](03-ssh-keys-and-signed-commits.md)). Add one line per key:

```bash
# no-run  (on the server)
echo 'restrict ssh-ed25519 AAAA...yourkey asha@laptop' | sudo tee -a /home/git/.ssh/authorized_keys
```

`restrict` turns off port forwarding, terminals and other extras for this key. To remove a person, delete the line.

## Step 4: use it

```bash
# no-run  (on your laptop)
git clone git@server.example.com:/srv/git/shop.git

# or connect an existing project
git remote add origin git@server.example.com:/srv/git/shop.git
git push -u origin main

# SSH on another port
git clone ssh://git@server.example.com:2222/srv/git/shop.git
```

## Step 5: close the shell

At the moment, everybody with a key can also log in and run commands. **`git-shell`** allows only clone, fetch and push:

```bash
# no-run  (on the server)
command -v git-shell | sudo tee -a /etc/shells
sudo chsh git -s "$(command -v git-shell)"
```

Try what it does, without a server:

```bash
git shell -c "ls /" 2>&1 || true
```

```text
fatal: unrecognized command 'ls /'
```

`ls` is refused. Only the server sides of Git's own transfer commands (`git-upload-pack` for fetch, `git-receive-pack` for push) are allowed.

You still make new repositories with your own admin user: `sudo -u git git init --bare …`.

## Rules on the server

Without GitHub there are no protected branches, but two settings help:

```bash
git -C srv/git/shop.git config receive.denyNonFastForwards true
git -C srv/git/shop.git config receive.denyDeletes true
cd ravi
git commit -q --amend -m "Rewrite history"
git push --force 2>&1 | grep -E "error|rejected" || true
cd ..
```

```text
remote: error: denying non-fast-forward refs/heads/main (you should pull first)
 ! [remote rejected] main -> main (non-fast-forward)
error: failed to push some refs to '/home/asha/work/srv/git/shop.git'
```

For more, write a `pre-receive` or `post-receive` hook in the bare repo, for example to start a deployment: see [Advanced commands](../08-advanced-commands/README.md).

## Security and backup

- Keys only: set `PasswordAuthentication no` in the SSH configuration. **First** test that your own admin key works in a second terminal, or you lock yourself out.
- Open only the SSH port in the firewall. Install updates.
- All people share the user `git`, so the server log can't tell from Git alone who pushed. Rights are the same for all repos.
- Back up `/srv/git` to another machine. `git clone --mirror git@server:/srv/git/shop.git` copies all branches and tags of a repo.

## Want a web page too?

**Gitea** is a small server with pull requests, issues and users. In Docker it starts in a minute; on Kubernetes see [Gitea in the Kubernetes notes](../../04-kubernetes/09-projects-and-practice/README.md) and the short page in [Other tools and CI/CD](../10-other-tools-and-ci-cd/README.md).

## Common mistakes

- `git init` without `--bare` on the server: the first push to `main` is refused.
- Repos created as root.
- A path without the first `/`: `git@server:srv/git/shop.git` is relative to the **home** folder of `git`.
- Clone says "remote HEAD refers to nonexistent ref": the server's default branch is `master`, but you pushed `main`. Fix on the server: `git symbolic-ref HEAD refs/heads/main`.

---

← [Git Bash on Windows](05-git-bash.md) | [Section overview](README.md) · [Quick view](notes.md)

---

← [Git Bash on Windows](05-git-bash.md) | [Section overview](README.md) · [Quick view](notes.md)
