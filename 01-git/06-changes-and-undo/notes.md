# Changes and undo — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [git diff](01-git-diff.md) | Which lines changed, between any two states |
| 2 | [Rename and move](02-rename-and-move-files.md) | `git mv`; Git detects renames by similarity |
| 3 | [git clean](03-git-clean.md) | Deletes untracked files, with no undo |
| 4 | [Empty directory](04-add-an-empty-directory.md) | Git tracks files only: use `.gitkeep` or an inner `.gitignore` |
| 5 | [Undoing changes](05-undoing-changes.md) | `restore` = files, `reset` = branch, `revert` = new opposite commit |
| 6 | [Undoing a commit](06-undo-a-commit.md) | Not pushed: reset. Pushed: revert |
| 7 | [git stash](07-git-stash.md) | A drawer for unfinished work |

## Which undo when

| Situation | Command | Loses work? |
|---|---|---|
| Drop edits in a file | `git restore file` | **Yes** |
| Unstage | `git restore --staged file` | No |
| File from an old commit | `git restore --source=HASH file` | Edits in that file |
| Delete untracked files | `git clean -nd`, then `-fd` | **Yes, for ever** |
| Fix the last commit | `git commit --amend` | No |
| Undo last commit, keep it staged | `git reset --soft HEAD~1` | No |
| Undo last commit, keep the edits | `git reset HEAD~1` | No |
| Undo last commit and its content | `git reset --hard HEAD~1` | **Yes** |
| Undo a pushed commit | `git revert HASH` | No |
| Undo a pushed merge | `git revert -m 1 HASH` | No |
| Get a lost commit back | `git reflog`, `git reset --hard HASH` | – |

## reset modes

| Mode | Branch | Staging | Files |
|---|---|---|---|
| `--soft` | Back | – | – |
| `--mixed` (default) | Back | Reset | – |
| `--hard` | Back | Reset | **Reset** |

## Cheat sheet

```bash
# no-run  (templates)
git diff                         # not staged
git diff --staged                # will be committed
git diff HEAD                    # both
git diff main...feature          # what the branch adds
git diff --stat                  # summary (--name-status, --word-diff, -w)

git mv old.js src/new.js
git log --follow -- src/new.js   # history across renames

git clean -nd                    # dry run, always first
git clean -fd                    # untracked files and folders
git clean -fdX                   # only ignored files (.env too!)

git stash push -u -m "message"   # -u = new files too
git stash list
git stash pop                    # take back and remove
git stash apply 'stash@{1}'      # take back and keep
```

## Traps to remember

- An edit that was never staged can't be recovered by Git.
- `git clean -x` **and** `-X` delete `.env`.
- `reset --hard` leaves untracked files alone, but takes all other uncommitted work.
- `git revert HASH` undoes **that one commit**. It does not go back to it.
- `reset` on a pushed commit + `git pull` = the commit is back.
- After reverting a merge, revert the revert before you merge the branch again.
- `git stash` skips new files without `-u`, and lives only on your computer.
- `tmp/` + `!tmp/.gitkeep` does not work. Write `tmp/*`.
- In `git diff`, use three dots to review a branch.
- A pushed secret must be changed, not only removed.

### One line to remember

**Not pushed: reset or amend. Pushed: revert. Unsure: `git status`, then `git stash -u`. Lost: `git reflog`.**

## Practice questions

**1. What is the difference between `git reset` and `git revert`?**

<details><summary>Answer</summary>

`reset` moves the branch back, so commits disappear from it. Use it for local commits. `revert` adds a new commit with the opposite change; history stays. Use it for shared commits.

</details>

**2. Explain `--soft`, `--mixed` and `--hard`.**

<details><summary>Answer</summary>

All three move the branch. `--soft` does nothing else: the changes are staged. `--mixed` also resets the staging area: the changes are unstaged edits. `--hard` also resets the files: the changes are gone from disk.

</details>

**3. You ran `git reset --hard HEAD~2` and need the commits. What now?**

<details><summary>Answer</summary>

Run `git reflog`, find the entry before the reset, and `git reset --hard <hash>` or `git branch rescue <hash>`. Edits that were not committed are not covered.

</details>

**4. A bad commit is on `main`, with five good ones after it. How do you undo it?**

<details><summary>Answer</summary>

`git revert <hash>` of the bad commit and push. The other five stay. Solve a conflict if later commits touched the same lines.

</details>

**5. You committed to `main` but wanted a feature branch. Nothing is pushed.**

<details><summary>Answer</summary>

`git branch feature`, then `git reset --keep HEAD~1` on `main`, then `git switch feature`.

</details>

**6. `git diff main..feature` shows files as deleted that nobody deleted. Why?**

<details><summary>Answer</summary>

Two dots compare the two tips. The files were added on `main` after the branch was made. Use `main...feature` to see only what the branch changed.

</details>

**7. How do you remove build output but keep `.env`, when both are ignored?**

<details><summary>Answer</summary>

`git clean -ndx -e .env` as a dry run, then `git clean -fdx -e .env`. Note that `-x` also removes normal untracked files. Or simply delete the build folder.

</details>

**8. Why is an empty folder missing after a clone?**

<details><summary>Answer</summary>

Git stores files, and folders only as part of their paths. Add a `.gitkeep`, or a `.gitignore` with `*` and `!.gitignore`.

</details>
