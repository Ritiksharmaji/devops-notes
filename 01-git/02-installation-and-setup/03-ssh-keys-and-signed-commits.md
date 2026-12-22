# SSH keys and signed commits

> Part of **Installation and setup** (GeeksforGeeks Git tutorial). Notes are in my own words.

## Two different jobs

| | Authentication | Signing |
|---|---|---|
| Question | May this computer push? | Who really made this commit? |
| Checked by | The server, at each connection | Anybody, at any time |
| Without it | You can't push | Everybody can fake your name |

One SSH key can do both jobs, but you register it for each one.

## How an SSH key works

A key has two parts:

- **Private key** (`id_ed25519`): stays on your computer. Never send it to anybody.
- **Public key** (`id_ed25519.pub`): you give it to GitHub, GitLab or a server.

```text
 your computer                        server
 private key --> signs a challenge --> checks it with your public key --> OK
```

The private key never travels over the network.

## Create a key

On your own machine, the normal way asks for a place and a **passphrase**. Take the default place, and set a passphrase:

```bash
# no-run  (interactive; writes to ~/.ssh)
ssh-keygen -t ed25519 -C "asha@example.com"
eval "$(ssh-agent -s)"                 # start the agent, if none runs
ssh-add ~/.ssh/id_ed25519              # type the passphrase once per session
```

On macOS, `ssh-add --apple-use-keychain ~/.ssh/id_ed25519` keeps the passphrase in the keychain.

For these notes, make a practice key in the current folder. `-N ""` means no passphrase, which is fine only for a test:

```bash
ssh-keygen -q -t ed25519 -C "asha@example.com" -N "" -f ./demo_key
ls -l demo_key* | awk '{print $1, $NF}'
cut -c1-40 demo_key.pub
```

```text
-rw------- demo_key
-rw-r--r-- demo_key.pub
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIKVJ
```

`-rw-------` on the private key is important. SSH refuses a private key that other users can read.

**Ed25519** is short, fast and the usual choice. Use `-t rsa -b 4096` only for an old server that doesn't know it.

## Give the public key to GitHub

1. Copy the content of the **`.pub`** file.
2. GitHub: **Settings → SSH and GPG keys → New SSH key**, type **Authentication Key**.
3. Test the connection:

```bash
# no-run  (needs an account and the network)
ssh -T git@github.com
git clone git@github.com:yourname/app.git
```

The user is always `git`, never your own name. The first time, SSH shows the server's fingerprint. Compare it with the list in the GitHub docs before you type `yes`.

An old HTTPS clone can change over: `git remote set-url origin git@github.com:yourname/app.git`.

### Two accounts on one computer

Give each account its own key and an alias in `~/.ssh/config`:

```text
Host github-work
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_work
  IdentitiesOnly yes
```

Then clone with `git clone git@github-work:company/app.git`.

If port 22 is blocked in your network, GitHub also accepts SSH on port 443 at the host `ssh.github.com`.

## Why sign commits?

The name on a commit is only text. Anybody can write yours:

```bash
git init -q app && cd app
git -c user.name="Linus Torvalds" -c user.email="torvalds@example.com" \
    commit -q --allow-empty -m "I am surely Linus"
git log --format='%an | signature: %G?'
```

```text
Linus Torvalds | signature: N
```

`N` = no signature. A signature binds the commit to a key.

## Sign with your SSH key

Since Git 2.34 you don't need GPG for this:

```bash
git config gpg.format ssh
git config user.signingkey "$PWD/../demo_key.pub"
git config commit.gpgsign true          # sign every commit
echo "ok" > a.txt && git add a.txt && git commit -qm "Signed work"
git cat-file -p HEAD | grep -A1 gpgsig | cut -c1-50
```

```text
gpgsig -----BEGIN SSH SIGNATURE-----
 U1NIU0lHAAAAAQAAADMAAAALc3NoLWVkMjU1MTkAAAAgpUkrT
```

On your machine use `--global` and `~/.ssh/id_ed25519.pub`. Without `commit.gpgsign`, sign single commits with `git commit -S`. Tags: `git tag -s v1.0 -m "..."`.

### Check a signature

Git must know which key belongs to which person. That is the **allowed signers** file:

```bash
echo "asha@example.com $(cat ../demo_key.pub)" > ../allowed_signers
git config gpg.ssh.allowedSignersFile "$PWD/../allowed_signers"
git verify-commit HEAD 2>&1 | cut -c1-55
git log --format='%G? %an: %s'
```

```text
Good "git" signature for asha@example.com with ED25519
G Asha Verma: Signed work
N Linus Torvalds: I am surely Linus
```

`G` = good signature, `N` = none.

For the green **Verified** label on GitHub, add the same public key a second time, now with the type **Signing Key**. The commit email must also be a verified email of your account.

### SSH, GPG or S/MIME?

| | Good for |
|---|---|
| **SSH** | Most people: you have the key already |
| **GPG** | Expiry dates, revoking keys, projects that ask for it |
| **S/MIME** | Companies with their own certificates |

## HTTPS instead of SSH

Some company networks allow only HTTPS. Then let a **credential helper** keep the token:

| Helper | Where it keeps the login |
|---|---|
| Git Credential Manager | The system's safe store, after a browser login; comes with Git for Windows |
| `osxkeychain` | macOS keychain |
| `gh auth login`, then `gh auth setup-git` | Lets the GitHub CLI answer for Git |
| `cache` | Memory, for a short time |
| `store` | A **plain text** file. Avoid it |

Your GitHub account itself should use a passkey or two-factor login.

## Common mistakes

- Pasting the **private** key into a website or chat. If that happens, delete the key on the server and make a new one.
- `Permission denied (publickey)`: wrong key, key not in the agent, or the remote uses the wrong user. `ssh -vT git@github.com` shows which keys are tried.
- One key copied to all machines. Make one per computer; then you can remove a lost laptop alone.
- Deleting an old signing key from GitHub: old commits can lose their label. GitHub keeps a verification record for commits it already checked, but don't remove keys without a reason.

---

← [First configuration](02-first-configuration.md) | [Section overview](README.md) · [Quick view](notes.md) | [Using Git on the command line](04-git-on-the-command-line.md) →

---

← [First configuration](02-first-configuration.md) | [Section overview](README.md) · [Quick view](notes.md) | [Using Git on the command line](04-git-on-the-command-line.md) →
