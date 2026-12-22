# Remote repositories — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [git remote](01-git-remote.md) | Names for the addresses of other copies |
| 2 | [origin and origin/main](02-origin-and-origin-main.md) | `origin` = a remote; `origin/main` = your last known state of its `main` |
| 3 | [git clone](03-git-clone.md) | Full copy plus `origin`, once per project |
| 4 | [fetch and pull](04-git-fetch-and-pull.md) | Fetch downloads; pull also merges or rebases |
| 5 | [git push](05-git-push.md) | Sends commits; only fast-forward is accepted |
| 6 | [Upstream branches](06-upstream-and-pushing-a-branch.md) | Connect a branch once, then plain `push` and `pull` |

```text
                 git fetch                  git merge / rebase
 server main  ------------->  origin/main  ------------------->  main  +  your files
      ^      \______________________ git pull ________________/   |
      +---------------------------- git push --------------------+
```

## Cheat sheet

```bash
# no-run  (templates)
git remote -v
git remote add origin git@github.com:yourname/shop.git
git remote set-url origin URL

git clone URL
git clone URL folder
git clone -b branch URL
git clone --depth 1 URL             # newest commit only
git clone --filter=blob:none URL    # big repo, daily work

git fetch --prune                     # safe: only looks
git log --oneline HEAD..@{u}          # what is new on the server
git log --oneline @{u}..              # what I have not pushed

git pull --ff-only
git pull --rebase
git pull --no-rebase                  # merge

git push -u origin HEAD               # first push of a branch
git push
git push --force-with-lease           # only on my own branch
git push origin --delete old-branch

git branch -vv                        # who tracks what
git branch -u origin/x                # set the upstream
```

Good settings:

```bash
# no-run  (changes your global Git settings)
git config --global push.autoSetupRemote true
git config --global fetch.prune true
git config --global pull.ff only              # or pull.rebase true
git config --global push.useForceIfIncludes true
```

## Which one when

| Situation | Use |
|---|---|
| See what is new, change nothing | `git fetch` |
| Update `main`, no own commits | `git pull --ff-only` |
| I have unpushed commits | `git pull --rebase` |
| Shared branch, keep all as it was | `git pull --no-rebase` |
| Push rejected, `fetch first` | Pull, then push |
| Push rejected after my own amend or rebase | `git push --force-with-lease` |
| CI needs only the files | `git clone --depth 1` |
| Backup or move of a repo | `git clone --mirror` |

## Traps to remember

- `origin main` (space) = remote and branch. `origin/main` (slash) = one local name.
- `origin/main` is a bookmark. It is old until you fetch.
- `clone -b` still downloads all branches. `--single-branch` does not.
- `--force` can delete a colleague's work. `--force-with-lease` checks first, but a background fetch weakens it; add `--force-if-includes`.
- Tags are not pushed by default.
- In a rebase, "ours" is the server's side.
- A branch made from `origin/main` tracks `origin/main`. Push it with `git push -u origin HEAD`.
- No password or token in a URL.

### One line to remember

**Fetch to look, pull to combine, push to share, and never force a branch that is not only yours.**

## Practice questions

**1. What is the difference between `git fetch` and `git pull`?**

<details><summary>Answer</summary>

`fetch` downloads commits and updates `origin/*`; your branch and files stay as they are. `pull` does a fetch and then merges or rebases your current branch.

</details>

**2. `git status` says "up to date with origin/main", but a colleague pushed an hour ago. Why?**

<details><summary>Answer</summary>

Status compares with your local copy `origin/main` and does not contact the server. Run `git fetch`, then `git status`.

</details>

**3. Your push is rejected with "fetch first". What happened, and what do you do?**

<details><summary>Answer</summary>

The server has commits that you don't have. Run `git pull --rebase` (or merge), solve conflicts, test, and push again. Don't use `--force`.

</details>

**4. Why is `--force-with-lease` safer than `--force`?**

<details><summary>Answer</summary>

It overwrites only if the server branch is still at the commit you last saw. If someone pushed in between, you get `stale info`. Because a background fetch updates what you "last saw", combine it with `--force-if-includes`.

</details>

**5. What does `-u` do in `git push -u origin feature`?**

<details><summary>Answer</summary>

It sets `origin/feature` as the upstream of your local `feature`. After that `git push`, `git pull` and the ahead/behind numbers work without arguments.

</details>

**6. `git pull` stops with "Need to specify how to reconcile divergent branches". What are the choices?**

<details><summary>Answer</summary>

Both sides have new commits. `--no-rebase` makes a merge commit, `--rebase` puts your local commits on top, and `--ff-only` refuses in this case. Set a default with `pull.rebase` or `pull.ff`.

</details>

**7. A CI job runs `git describe` and fails to find tags. The checkout uses depth 1. Explain.**

<details><summary>Answer</summary>

A shallow clone has only the newest commit, so older tagged commits are missing. Fetch the full history: `fetch-depth: 0` in `actions/checkout`, or `git fetch --unshallow --tags`.

</details>

**8. What is the difference between a clone and a fork?**

<details><summary>Answer</summary>

A clone is a copy on your computer, made by Git. A fork is a copy on the server under your account, a feature of GitHub and similar sites. Usually you fork, then clone your fork.

</details>
