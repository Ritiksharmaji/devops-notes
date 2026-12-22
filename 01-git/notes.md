# Git — quick review

The whole of Git on one page. Each part links to its full notes. New here? Start from the [index](README.md).

## The big idea

Git stores **snapshots** of your project, called commits. Each commit knows its parent, so commits form a chain. Every clone has the full history, and GitHub is only one place to keep a copy.

```
working tree ──git add──► staging area ──git commit──► local repo ──git push──► remote
     ▲                         │                           │                      │
     └──── git restore ────────┘◄─ git restore --staged ───┘◄───── git fetch ─────┘
```

**A branch is only a name that points to a commit.** `HEAD` says where you are now. Most of Git makes sense once you see this.

## Every day

```bash
# no-run
git switch main && git pull          # start from the newest main
git switch -c feature/login          # new branch
# ...edit...
git status                           # what changed?
git diff                             # not staged yet
git add -p                           # choose the parts
git diff --staged                    # what will be committed
git commit -m "Add login form"
git push -u origin feature/login     # then open a pull request
```

Full notes: [basics](03-repositories-and-basics/README.md), [remotes](04-remote-repositories/README.md), [branching](05-branching-and-merging/README.md)

## How do I undo it?

| I want to… | Command | Loses work? |
|---|---|---|
| Unstage a file | `git restore --staged file` | No |
| Throw away my edits in a file | `git restore file` | **Yes** |
| Fix the last commit (not pushed) | `git commit --amend` | No |
| Undo the last commit, keep the changes | `git reset --soft HEAD~1` | No |
| Undo the last commit **and** the changes | `git reset --hard HEAD~1` | **Yes**: uncommitted edits are gone; the commit is in the reflog |
| Undo a commit that is already pushed | `git revert <hash>` | No |
| Put unfinished work away | `git stash` → `git stash pop` | No |
| Delete untracked files | `git clean -n`, then `git clean -fd` | **Yes** |
| Get a lost commit back | `git reflog` → `git branch rescue <hash>` | – |

**Committed work is almost always recoverable. Uncommitted work usually is not.** So commit often.

Full notes: [undo](06-changes-and-undo/README.md), [recovery](07-history-and-debugging/README.md)

## Pairs people mix up

| | First | Second |
|---|---|---|
| `fetch` / `pull` | Only downloads | Downloads, then merges or rebases |
| `merge` / `rebase` | Keeps history as it happened | Replays your commits, with new hashes |
| `reset` / `revert` | Moves the branch back | Adds a new opposite commit |
| `main` / `origin/main` | Your branch | Your last known state of the server's branch |
| Fork / clone | Copy on GitHub | Copy on your computer |
| Submodule / subtree | A pointer to another repo's commit | The other repo's files, copied in |
| Tag / branch | Stays on one commit | Moves with new commits |
| `~2` / `^2` | Two commits back | The **second parent** of a merge |

**Golden rule:** never rebase or amend commits that other people already use. On your own branch, push the result with `--force-with-lease`, not `--force`.

## A merge conflict

```
<<<<<<< HEAD
your branch's version
=======
the other branch's version
>>>>>>> feature
```

1. `git status` lists the files.
2. Edit each one to the right final text, and delete the markers.
3. `git add` the files, then `git commit` (in a rebase: `git rebase --continue`).
4. Lost? `git merge --abort` or `git rebase --abort`.

In a rebase the sides are swapped: `HEAD` is the branch you are rebasing **onto**.

## Look into the past

| Question | Command |
|---|---|
| What happened? | `git log --oneline --graph --all` |
| Who changed this line, and in which commit? | `git blame file` |
| When did this text appear or go away? | `git log -S "text"` |
| Which commit broke it? | `git bisect` |
| Where was I before? | `git reflog` |

## Working in a team

- **GitHub Flow:** short branch → pull request → review → merge. A good default for most teams.
- **Trunk-based:** very small changes into `main`, unfinished work behind feature flags.
- **Git Flow:** `develop` and release branches, for software with several supported versions.
- **Protect `main`:** pull request, review and passing checks needed; no force push.

Full notes: [collaboration](11-collaboration-and-practice/README.md), [CI/CD and other tools](10-other-tools-and-ci-cd/README.md)

## When it breaks

| Message | What to do |
|---|---|
| `rejected … fetch first` / `non-fast-forward` | `git pull --rebase`, then push again |
| `Need to specify how to reconcile divergent branches` | Choose `--rebase`, `--no-rebase` or `--ff-only` |
| `Authentication failed` | GitHub takes no account password: use an SSH key, token or credential manager |
| `index.lock: File exists` | Check that no Git is running, then delete that one file |
| `detached HEAD` | `git switch -c name` keeps your new commits |
| `refusing to merge unrelated histories` | Usually the wrong remote; check `git remote -v` first |
| `.gitignore` has no effect | The file is tracked already: `git rm --cached file` |
| A password was committed | **Change the password first**, then think about the history |

Full notes: [advanced usage and fixes](09-advanced-usage-and-fixes/README.md), [advanced commands](08-advanced-commands/README.md)

## Ten lines to remember

1. A commit is a snapshot with a parent.
2. A branch is a movable name.
3. Read `git status`: it often tells you the next command.
4. Small commits, with a message that says why.
5. `fetch` is always safe.
6. Not pushed: reset or amend. Pushed: revert.
7. Never rewrite history that others use.
8. `reflog` finds nearly everything you committed.
9. Never commit secrets, and rotate one that leaked.
10. Before something risky: `git branch backup`.

## Test yourself

[40 interview questions](11-collaboration-and-practice/06-interview-questions.md) with answers, and a [one-hour hands-on lab](11-collaboration-and-practice/07-hands-on-lab.md) with two people and one server.
