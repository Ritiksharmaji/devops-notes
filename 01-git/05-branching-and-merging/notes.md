# Branching and merging — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [What is a branch?](01-what-is-a-branch.md) | A name that points to a commit; HEAD says where you are |
| 2 | [Create and switch](02-create-and-switch-branches.md) | `git switch -c name main` |
| 3 | [Push, rename, delete](03-push-rename-and-delete-branches.md) | Local and server branches are separate things |
| 4 | [Merge](04-git-merge.md) | Fast-forward moves the pointer; three-way makes a merge commit |
| 5 | [Merge conflicts](05-merge-conflicts.md) | Edit, `git add`, commit; or `--abort` |
| 6 | [Merge strategies](06-merge-strategies.md) | `ort` is the default; `-X ours` is not `-s ours` |
| 7 | [Rebase](07-git-rebase.md) | Replays your commits on a new base, with new hashes |
| 8 | [Squash](08-git-squash.md) | Many commits become one |
| 9 | [Cherry-pick](09-cherry-pick.md) | Copies one commit to this branch |
| 10 | [Fork](10-git-fork.md) | Your server-side copy of someone's repository |

## Cheat sheet

```bash
# no-run  (templates)
# branches
git switch -c feature/x main          # create from main and go there
git switch -                          # previous branch
git branch -vv                        # upstream, ahead/behind, gone
git branch -m new-name                # rename the current one
git branch -d x                       # delete if merged (-D: force)
git push -u origin feature/x          # first push
git push origin --delete feature/x    # delete on the server
git fetch --prune                     # forget names deleted there

# merge
git merge feature/x                   # into the current branch
git merge --no-ff feature/x           # always a merge commit
git merge --ff-only origin/main       # never a merge commit
git merge --abort
git log --oneline main..feature/x     # what would come in?
git diff main...feature/x             # what a pull request shows

# conflicts
git status
git restore --ours file               # or --theirs
git add file && git merge --continue

# rebase and squash
git rebase main                       # stand on the feature branch
git rebase --continue                 # or --skip, --abort
git rebase -i main                    # pick, reword, squash, fixup, drop
git commit --fixup COMMIT           # then: git rebase -i --autosquash main
git merge --squash feature/x && git commit
git push --force-with-lease           # after rewriting your own branch

# copy a commit
git cherry-pick -x COMMIT
```

## Which one when

| I want to | Use |
|---|---|
| Finish a feature, keep its commits visible | `merge --no-ff` |
| Finish a feature as one commit | Squash merge |
| Bring the newest `main` into **my own** branch | `rebase origin/main` |
| Bring the newest `main` into a **shared** branch | `merge origin/main` |
| Clean up WIP commits before review | `rebase -i` |
| Put one bug fix on a release branch | `cherry-pick -x` |
| Contribute without write access | Fork + pull request |
| Undo a merge, not pushed | `reset --keep ORIG_HEAD` |
| Undo a merge, already pushed | `revert -m 1 <merge>` |

## Merge and rebase side by side

```text
start:   A --- B --- E      main        merge:   A --- B --- E --- M
                \                                       \         /
                 C --- D    feature                      C ----- D

                                        rebase:  A --- B --- E --- C' --- D'
```

## Traps to remember

- A new branch starts where **you stand**, not at `main`. Name the start point.
- Merge and rebase change the **current** branch.
- In a rebase, "ours" is the base and "theirs" is **your** commit.
- `git add` marks a conflict as solved even when the markers are still there.
- After a rebase: `push --force-with-lease`, not `pull`.
- After a squash merge, `branch -d` refuses, and the old branch should not be used again.
- `-s ours` throws away the other branch's work.
- After reverting a merge, merging again brings nothing back until you revert the revert.
- Commits made in detached HEAD need a branch before you leave.

### One line to remember

**A branch is only a pointer: merge joins histories, rebase rewrites yours, so rebase only what nobody else has.**

## Practice questions

**1. What really happens when you create a branch?**

<details><summary>Answer</summary>

Git writes one new name with the hash of the current commit. No files are copied. When you commit on it, that name moves to the new commit.

</details>

**2. When is a merge a fast-forward, and how do you prevent it?**

<details><summary>Answer</summary>

When the current branch has no new commits since the other one started, so the pointer can simply move forward. `--no-ff` forces a merge commit.

</details>

**3. You are on `main` and `git merge feature` reports a conflict in `app.js`. What are your steps?**

<details><summary>Answer</summary>

`git status` to see the files, open `app.js`, decide between or combine the two parts, delete the markers, run the tests, `git add app.js`, `git commit` (or `git merge --continue`). To give up: `git merge --abort`.

</details>

**4. Explain the golden rule of rebase.**

<details><summary>Answer</summary>

Don't rebase commits that others already have. Rebase replaces them with new commits, so other people's work still stands on the old ones, and the same changes appear twice when they pull.

</details>

**5. Why does `git branch -d feature` say "not fully merged" after you pressed Squash and merge on GitHub?**

<details><summary>Answer</summary>

The squash created one new commit. The branch's own commits are not in `main`, and Git checks commits, not content. Check that the pull request is merged and use `-D`.

</details>

**6. What is the difference between `git diff main..feature` and `git diff main...feature`?**

<details><summary>Answer</summary>

Two dots compare the two tips, so newer changes on `main` show up as if `feature` removed them. Three dots compare `feature` with the merge base: only what `feature` changed. A pull request shows the three-dot view.

</details>

**7. Production runs `release/2.1`. A fix is already on `main` between unfinished features. What do you do?**

<details><summary>Answer</summary>

`git switch release/2.1`, `git cherry-pick -x <fix>`, run the tests, push, and tag a new version. Merging `main` would bring the unfinished features too.

</details>

**8. You ran `git branch -D idea` and need it back.**

<details><summary>Answer</summary>

Git printed `Deleted branch idea (was <hash>)`. Run `git branch idea <hash>`. If the message is gone, find the hash with `git reflog`.

</details>
