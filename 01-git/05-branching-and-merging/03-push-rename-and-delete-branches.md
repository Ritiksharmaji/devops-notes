# Pushing, renaming and deleting branches

> Part of **Branching and merging** (GeeksforGeeks Git tutorial). Notes are in my own words.

A branch you create lives only on your computer until you push it. And a branch on the server stays there until someone deletes it. **Local and remote branches are separate things**, so each has its own command.

## Set up a practice server

A **bare repository** (one with no working files) can play the role of GitHub:

```bash
git init -q --bare server.git
git clone -q server.git laptop 2>/dev/null && cd laptop
echo "v1" > app.txt && git add . && git commit -qm "First version"
git push -q -u origin main
```

## Push a new branch

```bash
git switch -q -c feature/login
echo "login" > login.txt && git add . && git commit -qm "Add login"
git push || true
```

```text
fatal: The current branch feature/login has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin feature/login

To have this happen automatically for branches without a tracking
upstream, see 'push.autoSetupRemote' in 'git help config'.
```

Git doesn't know which server branch belongs to this one. Tell it once with `-u` (`--set-upstream`):

```bash
git push -u origin feature/login
git status -sb
```

```text
To /home/asha/work/server.git
 * [new branch]      feature/login -> feature/login
branch 'feature/login' set up to track 'origin/feature/login'.
## feature/login...origin/feature/login
```

From now on plain `git push` and `git pull` work on this branch. To make the first push easy for every new branch, set this once:

```bash
git config --global push.autoSetupRemote true
```

Some more forms:

| Command | Meaning |
|---|---|
| `git push origin HEAD` | Push the current branch under the same name |
| `git push origin local-name:server-name` | Push under a **different** name |
| `git branch -u origin/feature/login` | Set the upstream without pushing |

## Rename a branch

```bash
git branch -m feature/sign-in
git branch -vv
```

```text
* feature/sign-in 77b629f [origin/feature/login] Add login
  main            5a75b04 [origin/main] First version
```

Only the **local** name changed. It still follows the old name on the server. A server branch can't be renamed by Git: push the new name and delete the old one.

```bash
git push -q -u origin feature/sign-in
git push origin --delete feature/login
git branch -a
```

```text
To /home/asha/work/server.git
 - [deleted]         feature/login
* feature/sign-in
  main
  remotes/origin/feature/sign-in
  remotes/origin/main
```

`git branch -m old new` renames a branch you are not on. On GitHub you can also rename a branch on the website; it then moves open pull requests to the new name for you.

## Delete a local branch

You can't delete the branch you stand on, so switch away first.

```bash
git switch -q main
git branch -d feature/sign-in
```

```text
warning: deleting branch 'feature/sign-in' that has been merged to
         'refs/remotes/origin/feature/sign-in', but not yet merged to HEAD
Deleted branch feature/sign-in (was 77b629f).
```

Look closely: Git deleted it **with a warning**. The work is in `origin/feature/sign-in`, so it is safe there, but it is not in `main` yet.

If the commits are nowhere else, `-d` refuses:

```bash
git switch -q -c experiment
echo "x" > x.txt && git add . && git commit -qm "Try something"
git switch -q main
git branch -d experiment || true
```

```text
error: the branch 'experiment' is not fully merged
hint: If you are sure you want to delete it, run 'git branch -D experiment'
hint: Disable this message with "git config set advice.forceDeleteBranch false"
```

| Option | Meaning |
|---|---|
| `-d` | Delete only if the work is merged into its upstream (or into HEAD if it has none). **Safe** |
| `-D` | Delete anyway. **Can lose commits** |

**After a squash merge**, `-d` also refuses, even though the change is in `main`. Git sees different commits. Check that the pull request was merged, then use `-D`.

## Get a deleted branch back

`-D` removes only the pointer. The commits stay for a while, and Git prints the hash:

```bash
git branch -D experiment
git reflog -3
git branch experiment "$(git rev-parse 'HEAD@{1}')"
git log --oneline -1 experiment
```

```text
Deleted branch experiment (was c73b657).
5a75b04 (HEAD -> main, origin/main) HEAD@{0}: checkout: moving from experiment to main
c73b657 HEAD@{1}: commit: Try something
5a75b04 (HEAD -> main, origin/main) HEAD@{2}: checkout: moving from main to experiment
c73b657 (experiment) Try something
```

Use the hash from the "was …" message: `git branch experiment <hash>`. If the message is gone, `git reflog` still has it.

## Delete a remote branch

```bash
git push origin --delete feature/sign-in
```

```text
To /home/asha/work/server.git
 - [deleted]         feature/sign-in
```

The old form is `git push origin :feature/sign-in` ("push nothing into that name"). It does the same.

This deletes the branch **for everyone**. Colleagues who have a local copy keep it, and one of them can push it again. GitHub also shows a "Restore branch" button on the merged or closed pull request.

## Clean up old remote-tracking names

When a **colleague** deletes a branch on the server, your `origin/…` name stays until you prune. Let's act as the colleague:

```bash
git push -q origin main:old-idea
git fetch -q
git --git-dir=../server.git branch -D old-idea
git branch -r
git fetch --prune
git branch -r
```

```text
Deleted branch old-idea (was 5a75b04).
  origin/HEAD -> origin/main
  origin/main
  origin/old-idea
From /home/asha/work/server
 - [deleted]         (none)     -> origin/old-idea
  origin/HEAD -> origin/main
  origin/main
```

Make it automatic with `git config --global fetch.prune true`. Pruning removes only `origin/…` names, **never your local branches**. Local branches whose server branch is gone show `[origin/…: gone]` in `git branch -vv`.

To delete every local branch already merged in `main` (look at the list first):

```bash
git branch feature/done main
git branch --merged main --format='%(refname:short)' | grep -vx main
git branch --merged main --format='%(refname:short)' | grep -vx main | xargs git branch -d
```

```text
feature/done
Deleted branch feature/done (was 5a75b04).
```

## Summary

| Goal | Command |
|---|---|
| Push and connect | `git push -u origin <branch>` |
| Rename local | `git branch -m <new>` |
| Delete local (safe / force) | `git branch -d <b>` / `git branch -D <b>` |
| Delete on the server | `git push origin --delete <b>` |
| Forget names deleted on the server | `git fetch --prune` |

## Common mistakes

- Deleting only the local branch and wondering why it is still on GitHub, or the other way round.
- Typing `git branch -D` by habit. Use `-d` first; it checks for you.
- `git branch -d origin/feature`. That is a remote-tracking name. To delete the real one use `git push origin --delete feature`.

---

← [Creating and switching branches](02-create-and-switch-branches.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git merge](04-git-merge.md) →
