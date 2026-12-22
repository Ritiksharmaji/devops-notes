# Creating and switching branches

> Part of **Branching and merging** (GeeksforGeeks Git tutorial). Notes are in my own words.

## The commands

| I want to | Command | Old way |
|---|---|---|
| Create a branch, stay here | `git branch cart` | same |
| Switch to a branch | `git switch cart` | `git checkout cart` |
| Create **and** switch | `git switch -c cart` | `git checkout -b cart` |
| Create from another point | `git switch -c fix main` | `git checkout -b fix main` |
| Go back to the last branch | `git switch -` | `git checkout -` |
| Look at an old commit | `git switch --detach <commit>` | `git checkout <commit>` |

## Try it

```bash
git init -q shop && cd shop
echo "v1" > app.txt && git add . && git commit -qm "First version"

git switch -c feature/search
echo "search" > search.txt && git add . && git commit -qm "Add search"
git switch main
git switch -
```

```text
Switched to a new branch 'feature/search'
Switched to branch 'main'
Switched to branch 'feature/search'
```

By default a new branch starts at your **current commit**. This is the source of a very common mistake: you are on `feature/search`, you create `fix/typo`, and now the fix contains the unfinished search work too. Name the start point to be safe:

```bash
git switch -c fix/typo main
git log --oneline
```

```text
Switched to a new branch 'fix/typo'
2b9a8b3 (HEAD -> fix/typo, main) First version
```

Only the commit from `main` is there. In a team, start from the newest server version: `git fetch` and then `git switch -c fix/typo origin/main`. (Add `--no-track` if you don't want `origin/main` as the upstream.)

## switch or checkout?

`git checkout` does two very different jobs:

1. `git checkout cart` switches **branches**. This is safe.
2. `git checkout -- app.txt` throws away your changes in a **file**. This can't be undone.

One typing mistake could lose work. So Git 2.23 (2019) split it into two clear commands:

| Job | New | Old |
|---|---|---|
| Move between branches | `git switch` | `git checkout <branch>` |
| Restore files | `git restore <file>` | `git checkout -- <file>` |

`checkout` still works and is in many tutorials and scripts, so learn to read it. In your own work use `switch` and `restore`. A nice extra: `git switch <commit>` refuses unless you say `--detach`, so you can't enter detached HEAD by accident.

```bash
git switch "$(git rev-parse main)" || true
```

```text
fatal: a branch is expected, got commit '2b9a8b37767cda12f4bb02cc2cea22969d1a96bb'
hint: If you want to detach HEAD at the commit, try again with the --detach option.
```

## Switching with unsaved changes

Uncommitted changes belong to your **folder**, not to a branch. So Git does one of two things.

**No clash: the changes come with you.** `M` means the file is modified:

```bash
git switch -q main
echo "note" >> app.txt
git switch feature/search
git switch -q main
```

```text
Switched to branch 'feature/search'
M	app.txt
```

**Clash: Git refuses**, because switching would overwrite your work:

```bash
git restore app.txt
git switch -q feature/search
echo "v2 from search" > app.txt && git commit -qam "Change app in search"
git switch -q main
echo "my unsaved edit" > app.txt
git switch feature/search || true
```

```text
error: Your local changes to the following files would be overwritten by checkout:
	app.txt
Please commit your changes or stash them before you switch branches.
Aborting
```

Your choices:

| Choice | Command |
|---|---|
| Save it properly | `git commit -am "WIP: ..."` |
| Put it aside for later | `git stash`, then `git stash pop` when you are back |
| Try to carry it over and merge it | `git switch -m <branch>` |
| **Throw it away (can't be undone)** | `git switch --discard-changes <branch>` |

```bash
git stash
git switch feature/search
git switch -q main
git stash pop
```

```text
Saved working directory and index state WIP on main: 2b9a8b3 First version
Switched to branch 'feature/search'
On branch main
```

After `stash pop` your edit is back in `app.txt`. More on stash in [Changes and undo](../06-changes-and-undo/README.md).

## List branches

```bash
git restore app.txt
git branch -v
git branch --merged main
git branch --no-merged main
```

```text
  feature/search 3466e99 Change app in search
  fix/typo       2b9a8b3 First version
* main           2b9a8b3 First version
  fix/typo
* main
  feature/search
```

| Command | Shows |
|---|---|
| `git branch` | Local branches |
| `git branch -r` | Remote-tracking branches |
| `git branch -a` | Both |
| `git branch -vv` | With upstream and "ahead/behind" |
| `git branch --merged main` | Already inside `main`: safe to delete |
| `git branch --no-merged main` | Still has its own commits |
| `git branch --sort=-committerdate` | Newest work first |
| `git branch --show-current` | Just the name, good for scripts |

## Get a colleague's branch

After a fetch, `git switch <name>` is enough. If no local branch has that name but **exactly one** remote has, Git creates a local one that follows it:

```bash
cd .. && git clone -q --bare shop server.git
git clone -q server.git laptop && cd laptop
git switch feature/search
```

```text
Switched to a new branch 'feature/search'
branch 'feature/search' set up to track 'origin/feature/search'.
```

## Good names

Use short lower-case words with hyphens, and a prefix for the type: `feature/user-login`, `fix/empty-cart`, `docs/readme`. Many teams add the ticket: `fix/PROJ-142-empty-cart`.

Not allowed: spaces, `..`, `~`, `^`, `:`, `?`, `*`, `[`, a name starting with `-`. Also, `feature` and `feature/login` can't both exist, because Git treats `/` like a folder.

```bash
git branch "my new branch" || true
git branch feature || true
```

```text
fatal: 'my new branch' is not a valid branch name
hint: See 'git help check-ref-format'
hint: Disable this message with "git config set advice.refSyntax false"
fatal: cannot lock ref 'refs/heads/feature': 'refs/heads/feature/search' exists; cannot create 'refs/heads/feature'
```

## Common mistakes

- Creating a branch from the wrong branch. Give the start point.
- `git branch cart` and then committing at once. You are still on the old branch. Use `git switch -c`.
- Committing to `main` by mistake. Not pushed yet? Create the branch now with `git branch cart`, then move `main` back with `git reset --keep origin/main`. See [Advanced usage and fixes](../09-advanced-usage-and-fixes/README.md).

---

← [What is a branch?](01-what-is-a-branch.md) | [Section overview](README.md) · [Quick view](notes.md) | [Pushing, renaming and deleting branches](03-push-rename-and-delete-branches.md) →
