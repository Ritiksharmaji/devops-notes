# Installation and setup — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Installing Git](01-install-git.md) | Use the system's package manager, never npm |
| 2 | [First configuration](02-first-configuration.md) | Name, email, `main`; the most specific level wins |
| 3 | [SSH keys and signing](03-ssh-keys-and-signed-commits.md) | One key logs you in and proves your commits |
| 4 | [Command line](04-git-on-the-command-line.md) | `git [global options] command [options] [arguments]` |
| 5 | [Git Bash](05-git-bash.md) | Bash and Linux tools on Windows |
| 6 | [Git server](06-git-server-on-ubuntu.md) | SSH + user `git` + bare repos |

## Cheat sheet

```bash
# no-run  (templates)
# install
brew install git                                   # macOS
sudo apt update && sudo apt install git            # Ubuntu
winget install --id Git.Git -e --source winget     # Windows

# first configuration
git config --global user.name "Asha Verma"
git config --global user.email "asha@example.com"
git config --global init.defaultBranch main
git config list --show-origin --show-scope         # where does it come from?

# SSH key and signing
ssh-keygen -t ed25519 -C "asha@example.com"
ssh -T git@github.com
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true

# help
git commit -h
git help commit

# daily flow
git switch main && git pull
git switch -c my-task
git add file.js && git commit -m "Say what it does"
git push -u origin my-task

# server
sudo -u git git init --bare --initial-branch=main /srv/git/shop.git
git clone git@server.example.com:/srv/git/shop.git
```

## Config levels

| Level | File | Wins over |
|---|---|---|
| `--system` | `/etc/gitconfig` | nothing |
| `--global` | `~/.gitconfig` | system |
| `--local` | `.git/config` | global |
| `-c key=value` | one command | all |

## Which one when

| Need | Use |
|---|---|
| Same line endings for the team | `.gitattributes` in the repo |
| Another email for all work repos | `includeIf "gitdir:…"` |
| Push without typing a password | SSH key, or a credential helper |
| Prove who made a commit | Signing |
| Linux commands on Windows | Git Bash; for real Linux: WSL 2 |
| Private repos for a few people | SSH + bare repo |
| Private repos with web page and pull requests | Gitea or GitLab |

## Traps to remember

- `user.name` is a label, not a login.
- `npm install git` does not install Git.
- The `.pub` file goes to GitHub. The other one never leaves your computer.
- Authentication key and signing key are **two entries** on GitHub.
- `git commit -a` doesn't add new files.
- The pager: press `q`.
- CRLF in a shell script breaks it in a Linux container.
- On the server: `--bare`, and owned by the user `git`.
- Test your own key login before you switch passwords off.

### One line to remember

**Install Git, set name and email, make one SSH key per computer, and you can talk to any Git server.**

## Practice questions

**1. Your work commits show your private email. How do you fix it for the future?**

<details><summary>Answer</summary>

Set `git config user.email` in that repo (local wins over global), or use `includeIf "gitdir:~/work/"` for all work repos. Old commits keep the old email.

</details>

**2. How do you find out which file sets `core.autocrlf`?**

<details><summary>Answer</summary>

`git config get --show-origin --show-scope core.autocrlf`, or the older `git config --show-origin core.autocrlf`.

</details>

**3. What is the difference between an authentication key and a signing key?**

<details><summary>Answer</summary>

The first proves to the server that you may connect. The second creates a signature in the commit, so others can check who made it. The same SSH key can do both.

</details>

**4. `git push` says `Permission denied (publickey)`. What do you check?**

<details><summary>Answer</summary>

Is the public key in your account? Is the private key loaded (`ssh-add -l`)? Does the remote use the user `git`? `ssh -vT git@github.com` shows the keys that are tried.

</details>

**5. A teammate on Windows changes one line, but the diff shows the whole file. Why?**

<details><summary>Answer</summary>

Line endings changed from LF to CRLF. Add `.gitattributes` with `* text=auto`, run `git add --renormalize .`, and commit.

</details>

**6. Which three things do you need for your own Git server?**

<details><summary>Answer</summary>

SSH, a user (`git`) with the public keys of the team, and a bare repository that this user owns.

</details>

**7. Why change the login shell of the `git` user to `git-shell`?**

<details><summary>Answer</summary>

So people with a key can clone, fetch and push, but can't run other commands on the server.

</details>
