# Introduction to Git — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Version control systems](01-version-control-systems.md) | Keep every version with who, when and why; local, centralized or distributed |
| 2 | [Introduction to Git](02-introduction-to-git.md) | Snapshots, stored as objects named by their hash |
| 3 | [Git features](03-git-features.md) | Cheap branches, offline work, integrity, reflog |
| 4 | [Repositories](04-git-repositories.md) | `.git` is the repository; servers use bare ones |
| 5 | [.gitignore](05-gitignore.md) | Keeps **untracked** files out |
| 6 | [README and Markdown](06-readme-and-markdown.md) | The front page of a repo |
| 7 | [Git vs GitHub](07-git-vs-github.md) | The tool vs the hosting service |

## Picture to remember

```text
 working tree --add--> staging area --commit--> local repo --push--> remote repo
                                                          <--fetch--

 branch --> commit --> tree --> blobs
              |
            parent commit
```

## Cheat sheet

```bash
# no-run  (templates)
git init                              # new repo here
git init --bare app.git               # server repo, no working files
git clone https://github.com/yourname/app.git

git cat-file -p HEAD                  # look at a commit object
git cat-file -p 'HEAD^{tree}'         # its folder listing
git rev-parse --show-toplevel         # root of this repo
git fsck                              # check the objects

git status --ignored                  # also show ignored files
git check-ignore -v debug.log            # which rule ignores it?
git rm --cached debug.log              # stop tracking, keep on disk
git add -f debug.log                   # add an ignored file on purpose
git config --global core.excludesFile '~/.gitignore_global'
```

## Which one when

| Question | Answer |
|---|---|
| Rule for the whole team? | `.gitignore`, committed |
| Rule only for me, one repo? | `.git/info/exclude` |
| Rule only for me, all repos? | Global ignore file |
| My computer or a server? | Non-bare / bare |
| History or teamwork feature? | Git / GitHub |

| | Centralized (SVN) | Distributed (Git) |
|---|---|---|
| History | On the server | In every clone |
| Commit offline | No | Yes |
| Server lost | Needs a backup | A clone can restore it |

## Pattern reminder

| Pattern | Meaning |
|---|---|
| `*.log` | At any depth |
| `build/` | Folders named `build`, any depth |
| `/build/` | Only next to this file |
| `docs/**/*.pdf` | Any depth inside `docs` |
| `!keep.log` | Exception; the last match wins |

## Traps to remember

- `git commit` is local. Only `git push` shares it.
- `.gitignore` does nothing for files that are **already tracked**.
- An exception fails if the **parent folder** is ignored. Use `uploads/*`, not `uploads/`.
- Deleting a file does not remove it from the history. A leaked key must be **changed**.
- Commits never change; `amend` and `rebase` make new ones.
- Hashes prove the content is intact, not who wrote it.
- Pushing to a checked-out branch of a non-bare repo is refused.
- Deleting `.git` deletes all history that was not pushed.

### One line to remember

**Git saves snapshots of the whole project on your machine; GitHub is one place to share them.**

## Practice questions

**1. What is the main difference between a centralized and a distributed VCS?**

<details><summary>Answer</summary>

In a centralized system the history is only on the server, and people check out one version. In a distributed one every clone has the full history, so you can commit and look at history offline, and a clone can restore a lost server.

</details>

**2. Name the four Git object types.**

<details><summary>Answer</summary>

Blob (file content), tree (folder listing), commit (snapshot + parents + author + message), tag (annotated tag).

</details>

**3. You edit a file, run `git add`, edit it again and commit. Which version is in the commit?**

<details><summary>Answer</summary>

The version at the time of `git add`. The second edit is still in the working tree and shows as modified.

</details>

**4. `.env` is in `.gitignore`, but `git status` still shows its changes. Why, and what do you do?**

<details><summary>Answer</summary>

It was tracked before the rule. Run `git rm --cached .env` and commit. The old content is still in the history, so change the secrets as well.

</details>

**5. Why does a shared server use a bare repository?**

<details><summary>Answer</summary>

A push moves a branch. With a working tree, the checked-out files would no longer match the branch, so Git refuses such a push. A bare repo has no working tree.

</details>

**6. Two files with the same content are in different folders. How many blobs are stored?**

<details><summary>Answer</summary>

One. A blob is named by its content. The two trees hold the names and point to the same blob.

</details>

**7. Is a pull request a Git feature?**

<details><summary>Answer</summary>

No. Git has branches and merges. Pull requests, reviews, issues and protected branches come from GitHub or a similar service.

</details>
