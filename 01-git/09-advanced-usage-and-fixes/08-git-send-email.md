# Sending patches with git send-email

> Part of **Advanced usage and fixes** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is and why it exists

Some projects don't use pull requests. The Linux kernel, Git itself and others review **patches by email**: you send each commit as one email to a mailing list, people answer below your lines, and the maintainer applies the final version with `git am`.

Your normal mail program would break the patch: it wraps long lines, changes spaces or sends HTML. **`git send-email`** sends the files exactly as they are, through your mail provider's SMTP server.

```text
commits --format-patch--> 0001-*.patch --send-email--> SMTP server --> mailing list
                                                                          |
                                               maintainer: git am  <------+
```

How patches themselves work is in [Advanced commands](../08-advanced-commands/README.md).

## 1. Install

It is part of Git, but often a separate package, because it needs Perl.

```bash
# no-run  (installs software)
sudo apt install git-email        # Ubuntu, Debian
sudo dnf install git-email        # Fedora
git send-email -h | head -3       # is it there?
```

Git for Windows and Homebrew's Git normally include it.

## 2. Gmail needs an app password

Gmail does not accept your normal password here. You have two choices:

| | App password | OAuth 2.0 |
|---|---|---|
| What | A 16-character password for one program | A short-lived token |
| Needs | **2-Step Verification** turned on | A credential helper that can get the token |
| Security | Weaker: it works until you delete it | Better; Git's manual prefers it |
| Setup | Easy | More work |

To create one: Google Account → Security → 2-Step Verification → App passwords. Google shows it once.

- Google itself says that app passwords are not recommended when a better way exists. Use one only for this, and delete it when you stop.
- The option may be missing on work or school accounts, or with Advanced Protection.
- **Outlook.com** and Microsoft 365 don't accept app passwords for this any more; they need OAuth 2.0.

## 3. Configure

```bash
git init -q shop && cd shop
git config sendemail.smtpServer smtp.gmail.com
git config sendemail.smtpServerPort 465
git config sendemail.smtpEncryption ssl
git config sendemail.smtpUser yourname@gmail.com
git config sendemail.confirm always
git config --get-regexp '^sendemail'
```

```text
sendemail.smtpserver smtp.gmail.com
sendemail.smtpserverport 465
sendemail.smtpencryption ssl
sendemail.smtpuser yourname@gmail.com
sendemail.confirm always
```

Use `--global` for all repositories. `ssl` with port 465 and `tls` with port 587 both encrypt the connection.

**Don't save the password in the config.** `sendemail.smtpPass` is plain text. Without it, Git asks for the password, and your [credential helper](06-authentication-failed.md) can keep it in the system's safe storage. When it asks, type the app password, not your Google password.

## 4. Make the patches

```bash
echo "home" > index.html && git add . && git commit -qm "Add home page"
git switch -qc fix-title
echo "<title>Shop</title>" > index.html
git commit -qas -m "Add a page title

The browser tab was empty."
git format-patch main -o outbox
grep -E '^(From|Subject|Signed)' outbox/0001-*.patch | tail -3
```

```text
outbox/0001-Add-a-page-title.patch
From: Asha Verma <asha@example.com>
Subject: [PATCH] Add a page title
Signed-off-by: Asha Verma <asha@example.com>
```

`-s` added the `Signed-off-by` line, which many of these projects ask for. For several patches, add `--cover-letter` and write an introduction in the `0000` file.

## 5. Test without sending

`--dry-run` does everything except the sending. This one runs on any machine, because nothing is sent (it needs the `send-email` package from step 1):

```bash
git send-email --dry-run --confirm=never --to=list@example.com outbox/*.patch 2>&1 |
  grep -E '^(Dry|Server|From|To|Cc|Subject|Result)' || true
```

```text
Dry-OK. Log says:
Server: smtp.gmail.com
From: Asha Verma <asha@example.com>
To: list@example.com
Cc: Asha Verma <asha@example.com>
Subject: [PATCH] Add a page title
Result: OK
```

Check the addresses. Git adds people to **Cc** by itself, for example from the `Signed-off-by` lines. Turn that off with `--suppress-cc=all`.

## 6. Send

> **Warning.** An email can't be taken back, and mailing lists are public archives: your name and address stay there. Send it to yourself first.

```bash
# no-run  (sends real email)
git send-email --to=yourname@gmail.com outbox/*.patch         # first to yourself
git send-email --to=list@example.com --cc=maintainer@example.com outbox/*.patch
```

You should also be able to apply your own test mail: save it as a file and run `git am` in another branch.

### Second version after the review

```bash
# no-run  (sends real email)
git format-patch -v2 main -o outbox2
git send-email --to=list@example.com --in-reply-to='<message-id>' outbox2/*.patch
```

`-v2` writes `[PATCH v2]` in the subject. Say what changed since v1 below the `---` line in the patch: people can read it there, and `git am` leaves it out of the commit.

## Useful options

| Option | Meaning |
|---|---|
| `--to`, `--cc`, `--bcc` | Addresses |
| `--dry-run` | Show, don't send |
| `--annotate` | Open the patches in the editor before sending |
| `--compose` | Write an introduction mail now |
| `--confirm=always` | Ask before each mail |
| `--in-reply-to=<id>` | Answer inside an existing thread |

## Problems

| Error | Fix |
|---|---|
| `git: 'send-email' is not a git command` | Install `git-email` |
| `5.7.8 Username and Password not accepted` | Use an app password. Check that `smtpUser` is the full address |
| `Unable to initialize SMTP properly` | Wrong port or encryption, or a firewall blocks it |
| A Perl module is missing (`Net::SMTP::SSL`, `Authen::SASL`) | Install it with your package manager |
| The mail arrives, but `git am` fails | It was forwarded or copied, not sent with `send-email` |

## Common mistakes

- Saving the app password in `~/.gitconfig` and then publishing your dotfiles.
- Sending all patches again as a new thread. Use `-v2`.
- Not reading the project's contribution rules first. Each list has its own.
- Using it for a GitHub project. There, open a pull request.

---

← [Lock file errors](07-lock-file-errors.md) | [Section overview](README.md) · [Quick view](notes.md) | [Automating Git with Python](09-automate-git-with-python.md) →
