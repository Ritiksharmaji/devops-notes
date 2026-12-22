# Leaked secrets and git filter-repo

> Part of **Advanced commands** (GeeksforGeeks Git tutorial). Notes are in my own words.

## The problem

Someone commits a `.env` file with a database password. They delete it in the next commit. Is it safe now? **No.** Git keeps every version.

```bash
git init -q shop && cd shop
echo "home" > index.html && git add . && git commit -qm "Add home page"
echo "DB_PASSWORD=example-not-real" > .env
git add . && git commit -qm "Add settings"
git rm -q .env && git commit -qm "Remove settings file"

ls -A
git log --oneline --all -- .env
git log --all -p -S "DB_PASSWORD" --format=%s | grep -E '^[-+]DB'
```

```text
.git
index.html
629c… Remove settings file
fcc7… Add settings
-DB_PASSWORD=example-not-real
+DB_PASSWORD=example-not-real
```

The file is not in the folder, but anyone with a clone can read the password. `-S "text"` finds the commits that added or removed a text.

## What to do: rotate first

**Rotate** means: create a new secret and switch off the old one.

```text
1. ROTATE   make a new key/password, switch the old one OFF      <- the real fix
2. CHECK    read the access logs: was the old one used?
3. CLEAN    remove it from the code; read it from the environment
4. REWRITE  only if it is worth it (see below)
5. PREVENT  .gitignore, secret scanning, a pre-commit check
```

Why rotation comes first:

- Bots scan public repositories all the time. Treat a pushed secret as **already copied**.
- Rewriting history doesn't reach clones, forks, CI logs and caches.
- When the old key is dead, the text in the history can't hurt you.

GitHub's own guide says the same: after you revoke or rotate a secret, you **usually don't need to rewrite history**. Rewrite for things that can't be rotated, such as personal data or a private document, or to remove a huge file.

## Case 1: not pushed yet

Only your laptop has it, so this is easy. If the secret was in the **last** commit:

```bash
echo "API_KEY=example-not-real" > keys.txt
echo "pay()" > pay.js
git add . && git commit -qm "Add payment"

git rm -q --cached keys.txt        # out of the commit, still on your disk
echo "keys.txt" >> .gitignore
git add .gitignore
git commit -q --amend --no-edit
git show --stat --format=%s
```

```text
Add payment

 .gitignore | 1 +
 pay.js     | 1 +
 2 files changed, 2 insertions(+)
```

For older commits, remove them with `git rebase -i` (see [Changing history](08-changing-history.md)). Here both `.env` commits are dropped:

```bash
GIT_SEQUENCE_EDITOR='sed -i.bak -E "/(Add settings|Remove settings file)/s/^pick/drop/"' git rebase -q -i --root
git log --oneline
git log --oneline -- .env | wc -l | tr -d ' '
git log --oneline --reflog -- .env | wc -l | tr -d ' '
```

```text
45cb… Add payment
ad0d… Add home page
0
2
```

The branch is clean (`0`), but the **reflog** still leads to the old commits (`2`). They are not pushed, and Git deletes them later. To delete them now, see the warning in [Git prune and gc](07-git-prune-and-gc.md).

Did the secret ever leave the machine: a push, a chat, a CI log? Then rotate it too.

## Case 2: already pushed, and it must go

First rotate. Then use **`git filter-repo`**, the tool that the Git project recommends. It is a separate program (Python), not part of Git.

> **Warning.** This gives a new id to every commit from the first changed one onwards, and it can't be undone on the server after the push. Agree on a time with your team, merge or close open pull requests, and keep a backup copy in a safe place.

```bash
# no-run  (needs git-filter-repo and a remote repository)
brew install git-filter-repo          # or: pip install git-filter-repo

git clone https://github.com/yourname/shop.git shop-clean   # always a FRESH clone
cd shop-clean

# A. remove a file from the whole history
git filter-repo --sensitive-data-removal --invert-paths --path .env

# B. or replace a text everywhere
echo 'the-old-password==>REMOVED' > ../replace.txt
git filter-repo --sensitive-data-removal --replace-text ../replace.txt

# check, then replace everything on the server
git log --all --oneline -- .env       # should print nothing
git push --force --mirror origin
```

| Option | Meaning |
|---|---|
| `--path X` | Keep **only** X |
| `--invert-paths` | Turn it around: keep everything **except** those paths |
| `--replace-text file` | Lines like `old==>new`. Without `==>`, the text becomes `***REMOVED***` |
| `--strip-blobs-bigger-than 10M` | Remove big files from the history |
| `--analyze` | Only write a report: which files take the most space? |
| `--sensitive-data-removal` | Extra help for this case; needs version 2.47 or newer |

- Without `--sensitive-data-removal`, the tool removes the `origin` remote, so that you can't push by accident. Add it again with `git remote add origin <url>`.
- If the file had another name earlier, add a `--path` for that name too.
- `--mirror` replaces **all** branches and tags. Pushes to `refs/pull/…` fail on GitHub; that is expected.
- Branch protection must allow the force push for that moment. Turn it back on afterwards.

### After the push

1. **Everyone makes a new clone.** One `git pull` and `git push` from an old clone brings the secret back.
2. **Forks** keep the old commits. Ask their owners.
3. On GitHub, the old commits can still be opened by their id, or through pull requests. For data that can't be rotated, contact GitHub Support.
4. Commit signatures are lost, and links to old commit ids break.

## What about filter-branch and BFG?

| Tool | Status |
|---|---|
| `git filter-branch` | Old and built in. Slow, and easy to use wrongly. Its own help page tells you to use `filter-repo` |
| BFG Repo-Cleaner | A Java tool for the simple cases: big files and passwords |
| **`git filter-repo`** | Today's choice |

Many tutorials still show `filter-branch --index-filter ...`. Don't start with it.

## Prevent the next one

```bash
printf '.env\n.env.*\n!.env.example\n*.pem\n' >> .gitignore
echo "DB_PASSWORD=" > .env.example
echo "DB_PASSWORD=example-not-real" > .env
git add . && git status --short
git check-ignore -v .env
```

```text
A  .env.example
M  .gitignore
.gitignore:2:.env	.env
```

- **`.gitignore` before the first commit**, and an `.env.example` with names but no values.
- **Never `git add .` blindly.** Read `git status` first.
- **A secret scanner** such as gitleaks, or `detect-private-key` from the pre-commit project, as a [hook](05-git-hooks.md) and in CI.
- **GitHub push protection** blocks pushes that contain known key formats.
- Keep real secrets in a secret manager or in CI secrets, and prefer keys that expire.

`.gitignore` does not affect a file that is **already tracked**. Run `git rm --cached .env` once, and commit.

## Common mistakes

- Rewriting history for an hour while the key **still works**.
- Deleting the file in a new commit and calling it done.
- Making the repository private and not changing the key.
- Running `filter-repo` in your daily clone. It refuses if the clone is not fresh; don't answer with `--force`.
- Posting the secret in the issue or ticket about the leak.

---

← [Changing history](08-changing-history.md) | [Section overview](README.md) · [Quick view](notes.md)
