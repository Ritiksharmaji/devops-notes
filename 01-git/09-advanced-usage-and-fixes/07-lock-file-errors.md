# Lock file errors

> Part of **Advanced usage and fixes** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What a lock file is

When Git changes an important file, it first creates a second file with `.lock` at the end. For the staging area this is `.git/index.lock`. It has two jobs:

1. **"Busy" sign.** Another Git process sees it and stops, so two processes don't write at the same time.
2. **Safe write.** The new content goes into the lock file. When it is complete, Git renames it to the real name. So a crash never leaves a half-written index.

```text
git add  ->  create index.lock  ->  write new index into it  ->  rename to index
                                         |
                                    crash here = index.lock stays behind
```

## The error

```bash
git init -q shop && cd shop
echo "home" > index.html
touch .git/index.lock              # pretend that a Git process crashed
git add index.html || true
```

```text
fatal: Unable to create '/path/to/shop/.git/index.lock': File exists.

Another git process seems to be running in this repository, or the lock file may be stale
```

The message gives the two possible reasons: Git is **still running**, or the file is **stale** (left behind).

## Fix it, in this order

**1. Is Git really running?** Look for:

- another terminal with an open commit message or a rebase,
- your editor or a Git app (VS Code, IntelliJ, GitHub Desktop, Sourcetree) that refreshes in the background,
- a long `git gc`, or a hook that is still working.

```bash
pgrep -fl '^git ' || echo "no git process is running"
ls -l .git/index.lock | awk '{print "size:", $5}'
```

On Windows: `tasklist | findstr git`. Often it is enough to **wait a few seconds** and try again.

**2. Close the other program** normally: finish or abort the commit, close the Git app.

**3. Only when nothing is running, delete the lock file:**

```bash
rm -f .git/index.lock
git add index.html
git status --short
```

```text
A  index.html
```

Your files and commits are not touched. You lose only the operation that crashed, so run that command again.

> **Warning.** Don't delete the lock while Git is working. Two processes can then write at the same time and damage the index. And delete only the one file from the message, never the whole `.git` folder.

## Other lock files

The message always shows the full path. Read it, because it is not always the index.

```bash
git commit -qm "Add home page"
touch .git/refs/heads/main.lock
git commit --allow-empty -m "Second" 2>&1 | head -1 || true
rm .git/refs/heads/main.lock
git commit -q --allow-empty -m "Second" && git log --oneline | wc -l | tr -d ' '
```

```text
fatal: cannot lock ref 'HEAD': Unable to create '/path/to/shop/.git/refs/heads/main.lock': File exists.
2
```

| Lock file | Protects | Left behind by |
|---|---|---|
| `.git/index.lock` | The staging area | `add`, `commit`, `switch`, `merge`, `stash` |
| `.git/HEAD.lock` | The current branch | `switch`, `commit` |
| `.git/refs/heads/<branch>.lock` | One branch | `commit`, `fetch`, `push` |
| `.git/packed-refs.lock` | The list of packed branches and tags | `gc`, deleting branches |
| `.git/config.lock` | The settings | `git config`, `git remote add` |
| `.git/shallow.lock` | A shallow clone's border | `fetch --depth` |

In a **worktree** or a **submodule**, `.git` is a file and not a folder. Ask Git for the right path:

```bash
git worktree add -q ../shop-fix -b fix
cd ../shop-fix
git rev-parse --git-path index.lock
```

```text
/path/to/shop/.git/worktrees/shop-fix/index.lock
```

## "Cannot lock ref" without a crash

This looks similar, but has another reason: a branch name can't be a **file and a folder** at the same time.

```bash
git branch feature
git branch feature/cart || true
```

```text
fatal: cannot lock ref 'refs/heads/feature/cart': 'refs/heads/feature' exists; cannot create 'refs/heads/feature/cart'
```

Rename or delete one of the two. If the clash is with an old remote branch, `git fetch --prune` (or `git remote prune origin`) helps.

## If it happens all the time

- **Two tools at once**: an editor with auto-fetch, and a script. Let the script wait and try again.
- **CI:** two jobs use the same folder. Give each job its own clone or worktree.
- **The project is in Dropbox, OneDrive or iCloud.** Move it out.
- **Permissions:** if you once used `sudo git`, files belong to root. The message is then `Permission denied`, not `File exists`. Fix the owner with `sudo chown -R "$(whoami)" .git`.
- **The disk is full.** Git can't write the lock file; free some space.

For read-only commands in scripts, `git --no-optional-locks status` avoids taking the lock at all.

## Common mistakes

- Deleting the lock file at once, without looking for a running process.
- Putting `rm -f .git/index.lock` at the start of a script. It hides the real problem and can damage the index.
- Restarting the computer. It works, but only because it ended the other process.

---

← [Authentication failed](06-authentication-failed.md) | [Section overview](README.md) · [Quick view](notes.md) | [git send-email](08-git-send-email.md) →
