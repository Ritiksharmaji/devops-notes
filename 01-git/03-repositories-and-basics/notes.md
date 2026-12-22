# Repositories and basic commands — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Setting up a repository](01-setting-up-a-repository.md) | `git init` creates `.git`; `git clone` copies an existing repo |
| 2 | [States of a file](02-states-of-a-file.md) | Untracked → staged → committed → modified → staged ... |
| 3 | [git add](03-git-add.md) | Copies the current content into the staging area |
| 4 | [Staging area / index](04-staging-area-and-index.md) | The exact content of the next commit |
| 5 | [git commit](05-git-commit.md) | A snapshot + parent + author + message, named by a hash |
| 6 | [git status](06-git-status.md) | What is staged, changed and new; ahead or behind |
| 7 | [Edit to commit](07-save-a-file-from-edit-to-commit.md) | Edit, status, diff, add, commit, push |

```text
 working tree --git add--> staging area --git commit--> local repo --git push--> remote
```

## Cheat sheet

```bash
# no-run  (templates)
git init                         # new repo here
git init --bare server.git       # history only, to push to
git status                       # full     (-sb = short + branch)

git add file.js                  # one file
git add -A                       # everything in the repo
git add -u                       # tracked files only
git add -p                       # choose hunk by hunk
git restore --staged file.js     # unstage, keep the edit
git rm --cached file.js          # stop tracking, keep on disk

git diff                         # not staged
git diff --staged                # will be committed

git commit -m "Title"
git commit -am "Title"           # tracked changes, no git add needed
git commit --amend --no-edit     # put staged changes into the last commit
git commit --amend -m "Title"    # new message for the last commit
```

## git add types

| Command | New | Modified | Deleted | Area |
|---|---|---|---|---|
| `git add .` | Yes | Yes | Yes | This folder and below |
| `git add -A` | Yes | Yes | Yes | Whole repo |
| `git add -u` | No | Yes | Yes | Whole repo |
| `git add *` | Not dotfiles | Yes | Not at the top level | Shell decides. Avoid |
| `git commit -a` | No | Yes | Yes | Whole repo |

## Status codes

| Code | Meaning |
|---|---|
| `??` | Untracked |
| `A ` | New, staged |
| `M ` / ` M` | Modified: staged / not staged |
| `MM` | Staged, then edited again |
| `D ` / ` D` | Deleted: staged / not staged |
| `UU` | Conflict |

## Conventional Commits

| Title | Version |
|---|---|
| `fix: ...` | PATCH |
| `feat: ...` | MINOR |
| `feat!: ...` or `BREAKING CHANGE:` | MAJOR |
| `docs:`, `test:`, `refactor:`, `chore:`, `ci:` ... | None by itself |

## Traps to remember

- `git add` copies the file **as it is now**. Edit again → add again.
- `.gitignore` does not work on files that are already tracked. Use `git rm --cached`.
- `git rm --cached` is not "unstage". It stages a deletion.
- `-a` skips new files.
- `--amend` creates a **new** commit. Not on shared commits.
- "Up to date" in `git status` is only as fresh as your last `git fetch`.
- A deleted secret is still in old commits. Rotate it.
- The index is not empty after a commit; it equals the commit.

### One line to remember

**Edit, look (`status`, `diff`), choose (`add`), check (`diff --staged`), save (`commit`), share (`push`).**

## Practice questions

**1. You ran `git add app.js`, edited it again, and committed. What is in the commit?**

<details><summary>Answer</summary>

The version from the moment of `git add`. The later edit is still in the working tree, shown as modified. Run `git add` again and commit, or amend.

</details>

**2. What is the difference between `git add .` and `git add -A`?**

<details><summary>Answer</summary>

Both stage new, modified and deleted files. `.` covers the current folder and below. `-A` without a path covers the whole repository. In the top folder they are equal. (Before Git 2.0, `.` did not stage deletions.)

</details>

**3. `.env` is in `.gitignore`, but Git still shows it as modified. Why, and what do you do?**

<details><summary>Answer</summary>

It is already tracked. Run `git rm --cached .env` and commit. The old commits still contain it, so change the secrets as well.

</details>

**4. One file has a bug fix and a text change. How do you make two commits?**

<details><summary>Answer</summary>

`git add -p <file>`: answer `y` for the fix hunk and `n` for the text. Commit. Then add the rest and commit again. If both are in one hunk, use `s` to split or `e` to edit it.

</details>

**5. Why does the hash change after `git commit --amend`, even if only the message changed?**

<details><summary>Answer</summary>

The hash is calculated from the whole commit: tree, parent, author, committer, dates and message. A different message gives a different commit. The old one stays in the reflog for some time.

</details>

**6. What does `MM cart.js` mean in `git status -s`?**

<details><summary>Answer</summary>

The left `M`: a change is staged. The right `M`: the working file has another change that is not staged.

</details>

**7. What is a bare repository and why do servers use it?**

<details><summary>Answer</summary>

A repo with history but no working files. Nobody edits there, so a push can move its branches safely.

</details>

**8. `git diff` prints nothing, but you know you changed a file. Name three reasons.**

<details><summary>Answer</summary>

The change is already staged (`git diff --staged`), the file is untracked or ignored, or you did not save it in the editor.

</details>
