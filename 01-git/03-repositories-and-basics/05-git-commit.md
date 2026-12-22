# git commit

> Part of **Repositories and basic commands** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What a commit is

A **commit** is a saved snapshot of all tracked files, taken from the staging area. It also stores:

| Part | Example |
|---|---|
| **Tree** | The complete project at that moment, not only the changes |
| **Parent** | The commit before it. A merge has two or more, the first commit none |
| **Author** and date | Who wrote the change |
| **Committer** and date | Who created this commit object (differs after a rebase, for example) |
| **Message** | Why |

Its ID is a **hash** of all of this. Change anything, even the message, and you get a **different commit**.

```text
 A <--- B <--- C        each commit points back to its parent
               ^
             main  <- HEAD
```

A commit is **local**. Others see it after `git push`.

Git does not store full copies again and again: an unchanged file is shared between commits, and packing compresses the rest.

## Make one

```bash
git init -q shop
cd shop
echo "home" > index.html
git add index.html
git commit -m "Add home page"
```

```text
[main (root-commit) b932…] Add home page
 1 file changed, 1 insertion(+)
 create mode 100644 index.html
```

Read it: branch `main`, first commit (`root-commit`), short hash, then the size of the change. Look inside:

```bash
git cat-file -p HEAD | sed -E 's/[0-9]+ [+-][0-9]{4}$/<time>/'
```

```text
tree d5ad…
author Asha Verma <asha@example.com> <time>
committer Asha Verma <asha@example.com> <time>

Add home page
```

### Useful forms

| Command | What it does |
|---|---|
| `git commit` | Opens your editor for a longer message |
| `git commit -m "Title" -m "Body"` | Title and body, with an empty line between |
| `git commit -am "Msg"` | Stages all **tracked** changes, then commits |
| `git commit -v` | Shows the diff in the editor while you write |
| `git commit <file> -m "Msg"` | Commits only that file, whatever else is staged |
| `git commit -p` | Pick hunks, then commit |
| `git commit --amend` | Replace the last commit |
| `git commit --allow-empty -m "Msg"` | No changes, for example to start a CI run again |
| `git commit --date="2026-01-15 10:00"` | Set the author date |
| `git commit -S` | Sign the commit |
| `git commit --no-verify` | Skip the `pre-commit` and `commit-msg` hooks. Avoid it |

If you leave the editor with an empty message, Git cancels the commit.

Nothing staged? Then nothing is committed:

```bash
echo "home v2" > index.html
git commit -m "Update" || true
```

```text
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
    modified:   index.html

no changes added to commit (use "git add" and/or "git commit -a")
```

```bash
git commit -a -m "Update home page" -m "The old text was only a placeholder."
git log -1 --format=%B
```

```text
[main 835e…] Update home page
 1 file changed, 1 insertion(+), 1 deletion(-)
Update home page

The old text was only a placeholder.
```

## Good commit messages

You write it once; people read it many times, usually when something is broken. The diff already shows **what** changed. The message should say **why**.

```text
Limit login attempts to 5 per minute      <- title: about 50 characters, no full stop
                                          <- empty line: tools need it
Bots were trying thousands of passwords.  <- body: why, wrapped at about 72
Counting per IP and per account, because
one office shares a single IP.

Closes #142                               <- link to the task
```

- Write the title as an order: "Add", "Fix", "Remove". It should complete "If applied, this commit will ...".
- **One topic per commit.** If the title needs "and", split it with `git add -p`.
- Each commit should build and pass the tests. Then `git bisect` and `git revert` work well.

| Weak | Better |
|---|---|
| `fix` | `Fix empty cart crash on checkout` |
| `changes` | `Move tax rules into their own module` |
| `final final 2` | `Remove unused checkout styles` |

## Conventional Commits

A popular standard for titles, so that **tools** can read them too:

```text
<type>(<optional scope>): <description>
```

```text
feat(cart): add coupon field
fix(api): return 404 for unknown order
docs: explain local setup
feat(api)!: remove the v1 orders endpoint

BREAKING CHANGE: use /v2/orders instead.
```

| Type | Meaning | Version change ([SemVer](https://semver.org)) |
|---|---|---|
| `fix` | Bug fix | PATCH 1.4.2 → 1.4.3 |
| `feat` | New feature | MINOR 1.4.2 → 1.5.0 |
| `!` or `BREAKING CHANGE:` | Old users must change something | MAJOR 1.4.2 → 2.0.0 |
| `docs`, `test`, `refactor`, `perf`, `style`, `build`, `ci`, `chore` | Other work | None by itself |

Tools such as semantic-release use it to choose the version and write the changelog. commitlint can reject wrong titles. `style` is for code formatting, not CSS design.

It is a team choice, not a Git rule. Follow what the project uses.

## Fix the last commit: --amend

**Forgot a file:**

```bash
echo "body {}" > style.css
echo "<link href=style.css>" >> index.html
git commit -q -a -m "Ad styles"
git status --short
git log --oneline -1

git add style.css
git commit -q --amend --no-edit
git status --short
git log --oneline -1
```

```text
?? style.css
bb5e… Ad styles
fe78… Ad styles
```

**Wrong message:**

```bash
git commit -q --amend -m "Add styles"
git log --oneline
```

```text
ec5d… Add styles
835e… Update home page
b932… Add home page
```

There is still one "Add styles" commit, but its hash changed each time. Amend does not edit a commit. It builds a **new** one and moves the branch to it:

```text
 before:  A <--- B              after:  A <--- B'   <- main
                 ^ main                   \
                                            B   (no branch; still in the reflog)
```

| Goal | Command |
|---|---|
| Add staged changes, keep the message | `git commit --amend --no-edit` |
| New message | `git commit --amend -m "..."` |
| Correct the author | `git commit --amend --author="Asha Verma <asha@example.com>" --no-edit` |
| Date = now | `git commit --amend --date=now --no-edit` |

**Warning:** don't amend a commit that others already have. You would have to force-push, and their history would no longer match. Make a normal new commit instead. Also, `--amend` takes everything that is staged, so check `git status` first.

Amended by mistake? The old commit is in the reflog:

```bash
git reset --soft HEAD@{1}
git log -1 --format=%s
```

```text
Ad styles
```

## Common mistakes

- Expecting `-a` to include new files.
- One huge commit at the end of the day.
- Committing secrets. A later commit that deletes the file does not remove it from history.
- Amending or rebasing commits that are already shared.
- Commits not linked to your GitHub profile: `user.email` is not an address of your account.

---

← [Staging area and the index](04-staging-area-and-index.md) | [Section overview](README.md) · [Quick view](notes.md) | [git status](06-git-status.md) →
