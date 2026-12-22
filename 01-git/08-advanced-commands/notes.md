# Advanced commands — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Aliases](01-git-aliases.md) | Short names for commands; `!` runs a shell command |
| 2 | [Submodules](02-git-submodules.md) | A pointer to one exact commit of another repository |
| 3 | [Subtree](03-git-subtree.md) | A copy of another repository in a folder, as normal files |
| 4 | [Tags and releases](04-git-tags-and-releases.md) | A fixed name for a commit; annotated tags for versions |
| 5 | [Hooks](05-git-hooks.md) | Scripts that Git runs before or after an action |
| 6 | [Patches](06-git-patches.md) | A change as a text file: `apply` for diffs, `am` for commits |
| 7 | [Prune and gc](07-git-prune-and-gc.md) | Cleans objects that nothing points to; the reflog protects them first |
| 8 | [Changing history](08-changing-history.md) | Amend, rebase -i, fixup: only for commits that are yours alone |
| 9 | [Leaked secrets](09-leaked-secrets-and-filter-repo.md) | Rotate first, rewrite only if you must |

## Cheat sheet

```bash
# no-run  (templates)
# aliases
git config --global alias.lg "log --oneline --graph --all"
git config --global alias.root '!pwd'

# submodules
git submodule add URL libs/ui
git clone --recurse-submodules URL
git submodule update --init --recursive        # after clone or pull
git submodule update --remote libs/ui          # take the newest version

# subtree
git subtree add  --prefix=libs/ui REMOTE main --squash
git subtree pull --prefix=libs/ui REMOTE main --squash
git subtree push --prefix=libs/ui REMOTE my-branch
git subtree split --prefix=api -b api-only

# tags
git tag -a v1.2.0 -m "Wish list"
git push origin v1.2.0
git push --follow-tags
git tag -d v1.2.0; git push origin --delete v1.2.0
git describe

# hooks
git config core.hooksPath .githooks
git commit --no-verify                         # skips the local checks

# patches
git diff > x.patch;  git apply --check x.patch;  git apply x.patch
git format-patch main -o out/;  git am --3way out/*.patch
git am --continue                              # or --skip, --abort

# clean-up
git prune --dry-run
git gc
git fetch --prune                              # old origin/* names only

# history (your own commits only)
git commit --amend --no-edit
git rebase -i main
git commit --fixup COMMIT; git rebase -i --autosquash main
git reset --hard ORIG_HEAD                     # undo the rebase
git push --force-with-lease
```

## Which one when

| Need | Use |
|---|---|
| Library published as a package | Package manager, not Git |
| Separate project at an exact version, many commits back | Submodule |
| Rarely changing copy, clone must just work | Subtree |
| Mark a release | Annotated tag |
| Private bookmark | Lightweight tag |
| Fast feedback before a commit | Local hook |
| A rule that nobody can skip | CI + branch protection, or a server hook |
| Send unfinished work as a file | `git diff` → `git apply` |
| Send commits as files, keep the author | `git format-patch` → `git am` |
| Fix the last commit | `git commit --amend` |
| Clean several commits before a pull request | `git rebase -i` |
| Undo a commit on a shared branch | `git revert` |
| Remove a file from all history | `git filter-repo` |

## Submodule vs subtree

| | Submodule | Subtree |
|---|---|---|
| Parent stores | URL + commit id | The files |
| Plain `git clone` is enough | No | Yes |
| Repository size | Small | Grows |
| Send changes back | Easy | Possible, slower |

## Traps to remember

- An empty submodule folder means: run `git submodule update --init --recursive`.
- Push the submodule **before** the parent.
- A submodule is on a **detached HEAD**. Switch to a branch before you commit there.
- `git push` does **not** send tags. And never move a published tag.
- A hook file needs the exact name, no extension, and `chmod +x`.
- `.git/hooks` is not cloned. Share hooks with `core.hooksPath`, Husky or pre-commit.
- `git prune` deletes objects; `git fetch --prune` deletes old remote names. Different things.
- Lost commits are normally safe for about 30 days in the reflog, only on **your** machine.
- In `rebase -i` the oldest commit is at the **top**.
- After a rebase, don't `git pull` to "fix" the rejected push. Use `--force-with-lease`.
- Deleting a secret in a new commit does not remove it from the history.

### One line to remember

**Rewrite freely what only you have, never what others have, and rotate a leaked secret before anything else.**

## Practice questions

**1. Your teammate clones the project and `libs/ui` is empty. Why, and what should they run?**

<details><summary>Answer</summary>

`libs/ui` is a submodule. The parent stores only a pointer, and a plain clone does not fetch it. Run `git submodule update --init --recursive`, or clone with `--recurse-submodules`.

</details>

**2. What is the difference between a lightweight and an annotated tag?**

<details><summary>Answer</summary>

A lightweight tag is only a name for a commit. An annotated tag is its own object with the tagger, date and message, and it can be signed. `git describe` and `git push --follow-tags` use annotated tags, so use them for releases.

</details>

**3. The team has a `pre-commit` hook, but badly formatted code still reaches `main`. How?**

<details><summary>Answer</summary>

Local hooks are optional: the person may never have turned them on, or used `--no-verify`. Run the same check in CI and make it required by branch protection.

</details>

**4. You receive `0001-fix-login.patch`, made with `git format-patch`. Do you use `git apply` or `git am`?**

<details><summary>Answer</summary>

`git am`. It creates a commit with the original author, date and message. `git apply` would only change the files.

</details>

**5. You ran `git rebase -i` and one good commit disappeared. How do you get it back?**

<details><summary>Answer</summary>

The old commits still exist. Right after the rebase, `git reset --hard ORIG_HEAD` goes back (save uncommitted changes first). Later, find the commit with `git reflog` and run `git cherry-pick <id>` or `git branch rescue <id>`.

</details>

**6. An AWS key was pushed to a public repository ten minutes ago. What do you do, in order?**

<details><summary>Answer</summary>

Create a new key and disable the old one at once. Check the logs for use of the old key. Remove it from the code and read it from the environment. Then decide about a rewrite with `git filter-repo`; with a dead key it is usually not needed. Finally add `.gitignore` and secret scanning.

</details>

**7. Why is `--force-with-lease` better than `--force`?**

<details><summary>Answer</summary>

It pushes only if the server branch is still where your `origin/…` branch says. If a teammate pushed something you have not fetched, it refuses. `--force` would overwrite their commits without a word.

</details>

**8. `git gc` did not make your 2 GB repository smaller. Why?**

<details><summary>Answer</summary>

gc removes only **unreachable** objects and packs the rest. A big file in an old commit is still reachable. Remove it from the history with `git filter-repo --strip-blobs-bigger-than`, force-push, and have everyone clone again.

</details>
