# Authentication failed

> Part of **Advanced usage and fixes** (GeeksforGeeks Git tutorial). Notes are in my own words.

## The error

```text
remote: Invalid username or token. Password authentication is not supported for Git operations.
fatal: Authentication failed for 'https://github.com/yourname/shop.git/'
```

GitHub stopped accepting the **account password** for Git over HTTPS in August 2021. So a correct password fails too. You need one of these:

| Way | Remote URL | Good for |
|---|---|---|
| **Credential manager** (sign in with the browser) | `https://…` | Laptops. The easiest |
| **GitHub CLI** (`gh auth login`) | `https://…` | Laptops, if you use `gh` anyway |
| **SSH key** | `git@github.com:…` | Laptops and servers |
| **Personal access token** (PAT) | `https://…` | Scripts, when nothing else fits |
| **Deploy key**, or the CI's own token | both | Servers and pipelines |

Passkeys and 2FA protect the login on the **website**. Git itself still uses a token or an SSH key.

## Step 1: which way do you use?

```bash
git init -q shop && cd shop
git remote add origin https://github.com/yourname/shop.git
git remote -v
git config --get-all credential.helper || echo "no credential helper set"
```

```text
origin	https://github.com/yourname/shop.git (fetch)
origin	https://github.com/yourname/shop.git (push)
no credential helper set
```

`https://` means token or credential manager. `git@…` means SSH key.

## Step 2 (HTTPS): remove the old saved login

The most common reason: your computer keeps sending an **old password or an expired token**, without asking.

```bash
# no-run  (deletes your saved GitHub login)
printf 'protocol=https\nhost=github.com\n\n' | git credential reject
```

Or do it by hand:

| System | Where |
|---|---|
| macOS | Keychain Access → search `github.com` → delete the entry |
| Windows | Credential Manager → Windows Credentials → `git:https://github.com` → Remove |
| Linux | Depends on the helper. For `store`, the file is `~/.git-credentials` |

## Step 3 (HTTPS): sign in again

```bash
# no-run  (needs an account and a browser)
gh auth login            # choose GitHub.com, HTTPS, browser
gh auth setup-git        # Git now asks gh for the login
git push
```

Without `gh`, install **Git Credential Manager**. It comes with Git for Windows. The next `git push` opens the browser.

With a **token**: create it on GitHub under Settings → Developer settings → Personal access tokens. Then type it **where Git asks for the password**.

- Prefer a **fine-grained** token: only the needed repositories, `Contents: Read and write`, and an end date.
- Changing files in `.github/workflows` needs the extra **Workflows** permission.
- If your company uses SSO, a classic token must also be **authorized** for the organisation.

### Where a credential helper keeps it

A **credential helper** is a program that gives Git the login. You can see the idea with a tiny one, which reads a variable:

```bash
export DEMO_TOKEN="example-not-real"
git config credential.helper '!f() { echo "username=x-access-token"; echo "password=$DEMO_TOKEN"; }; f'
printf 'protocol=https\nhost=github.com\n\n' | git credential fill
```

```text
protocol=https
host=github.com
username=x-access-token
password=example-not-real
```

| Helper | Keeps the login |
|---|---|
| `osxkeychain`, `manager`, `libsecret` | Encrypted, in the system. **Use these** |
| `cache` | In memory, for 15 minutes by default |
| `store` | In a **plain text** file. Avoid it |

**Never put a token in the URL** (`https://TOKEN@github.com/…`). It is saved in `.git/config`, and it appears in the shell history and in logs. If you find one there, revoke the token, then clean the URL:

```bash
git remote set-url origin https://github.com/yourname/shop.git
git config --unset credential.helper
```

## The SSH way

```text
git@github.com: Permission denied (publickey).
fatal: Could not read from remote repository.
```

```bash
# no-run  (creates a key and talks to GitHub)
ssh-keygen -t ed25519 -C "asha@example.com"   # set a passphrase
cat ~/.ssh/id_ed25519.pub                     # add THIS text on GitHub: Settings > SSH and GPG keys
ssh -T git@github.com                         # test: "Hi yourname! You've successfully authenticated..."
ssh-add -l                                    # which keys are loaded?
```

Then change the remote from HTTPS to SSH:

```bash
git remote set-url origin git@github.com:yourname/shop.git
git remote get-url origin
```

```text
git@github.com:yourname/shop.git
```

| SSH problem | Fix |
|---|---|
| Key exists, but is not used | `ssh-add ~/.ssh/id_ed25519` |
| Two accounts on one computer | One key per account, and a `Host` block for each in `~/.ssh/config` |
| Port 22 is blocked | Use host `ssh.github.com` with port 443 |
| `UNPROTECTED PRIVATE KEY FILE` | `chmod 600 ~/.ssh/id_ed25519` |
| `Host key verification failed` | Compare the fingerprint with the one in GitHub's documentation before you accept it |

Share only the `.pub` file. The other file is the secret.

## Other messages

| Message | Real reason |
|---|---|
| `Repository not found` | Wrong URL, **or** a private repository and the wrong account. GitHub does not tell you that it exists |
| `The requested URL returned error: 403` | The login is fine, but this account or token has no write permission |
| `Permission to X denied to Y` | You are signed in as **Y**. Remove the saved login, or use the other SSH key |
| `could not read Username ... terminal prompts disabled` | A script or CI job has no login set up |
| `SSL certificate problem` | A company proxy. Install its certificate; don't set `http.sslVerify false` |

`user.name` and `user.email` have **nothing** to do with the login. They are only text in your commits.

## In CI and on servers

- **GitHub Actions:** use the built-in `GITHUB_TOKEN`; `actions/checkout` sets it up. Give it only the rights you need with `permissions:`.
- **A server that only pulls:** a read-only **deploy key**, valid for one repository.
- Set `GIT_TERMINAL_PROMPT=0`, so that a job fails at once and does not wait for input.

## Common mistakes

- Trying the account password again and again.
- A token without an end date and with all rights.
- A token pasted into chat, code or a notebook. **Revoke it at once.**
- Running `sudo git push`. The root user has other keys and settings, and the files in `.git` then belong to root.

---

← [Common problems and fixes](05-common-problems-and-fixes.md) | [Section overview](README.md) · [Quick view](notes.md) | [Lock file errors](07-lock-file-errors.md) →
