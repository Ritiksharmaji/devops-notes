# Advanced usage and fixes — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Export a project](01-export-a-project.md) | `archive` = files of one version; `bundle` = whole repository in one file |
| 2 | [Move commits to a new branch](02-move-commits-to-a-new-branch.md) | A branch is a name: add one, move the other |
| 3 | [Pack objects](03-pack-objects-and-storage.md) | Loose objects are packed together, with deltas |
| 4 | [Big repositories](04-big-repositories.md) | Partial clone, sparse checkout, LFS, maintenance |
| 5 | [Problems and fixes](05-common-problems-and-fixes.md) | Read the message, make a backup branch, then fix |
| 6 | [Authentication failed](06-authentication-failed.md) | No account passwords: credential manager, SSH key or token |
| 7 | [Lock files](07-lock-file-errors.md) | Look for a running Git first, then delete the one lock file |
| 8 | [git send-email](08-git-send-email.md) | Patches by email, for projects without pull requests |
| 9 | [Python](09-automate-git-with-python.md) | `subprocess.run([...])` with a list, and check the return code |
| 10 | [Google Colab](10-git-in-google-colab.md) | Temporary machine: token in Secrets, push before you leave |

## Cheat sheet

```bash
# no-run  (templates)
# export
git archive --format=zip --prefix=shop/ -o shop.zip v1.0.0
git bundle create shop.bundle --all
git clone shop.bundle shop

# commits on the wrong branch (not pushed)
git switch -c feature/x
git branch -f main origin/main

# storage
git count-objects -vH
git fsck
git fetch --refetch origin                     # download all objects again

# big repositories
git clone --filter=blob:none URL               # daily work
git clone --depth 1 URL                        # CI
git clone --filter=blob:none --sparse URL      # monorepo
git sparse-checkout set api docs
git lfs track "*.psd"
git maintenance start

# fixes
git branch backup                              # before any experiment
git reflog
git reset --soft HEAD~1                        # undo the commit, keep the work
git pull --rebase                              # push was rejected
git rm --cached app.log                        # stop tracking, keep the file
git add --renormalize .                        # line endings
git config --global rerere.enabled true

# login
printf 'protocol=https\nhost=github.com\n\n' | git credential reject
gh auth login
ssh -T git@github.com
git remote set-url origin git@github.com:yourname/shop.git

# lock
pgrep -fl '^git '
rm -f .git/index.lock                          # only when no Git is running
```

## Which clone when

| Clone | Has all commits | Has all file versions | Use |
|---|---|---|---|
| Normal | Yes | Yes | Default |
| `--filter=blob:none` | Yes | Downloaded when needed | Developers, big history |
| `--filter=tree:0` | Yes | Folders and files when needed | CI that needs the log |
| `--depth 1` | **No** | No | CI, one build |
| `--sparse` | Yes | Fewer folders on disk | Monorepo |

## Which login when

| Where | Use |
|---|---|
| Laptop | Credential manager, `gh auth login`, or an SSH key |
| Server that only pulls | Read-only deploy key |
| GitHub Actions | `GITHUB_TOKEN` |
| Colab, scripts | Fine-grained token, stored as a secret |

## Message → first thing to do

| Message | Do |
|---|---|
| `fetch first` / `non-fast-forward` | `git pull --rebase`, not `--force` |
| `divergent branches` | Choose: `--rebase` or `--no-rebase` |
| `would be overwritten` | Commit or stash |
| `unrelated histories` | Check `git remote -v` |
| `Authentication failed` | Delete the old saved login |
| `403` | Right login, no write permission |
| `Repository not found` | Wrong URL or wrong account |
| `index.lock: File exists` | Is another Git running? |

## Traps to remember

- Never send a zipped project folder: `.git` contains the whole history.
- `git reset --hard` deletes uncommitted work, and the reflog can't bring it back.
- After reverting commits on `main`, a later merge does not bring them back. Revert the revert.
- Commits are snapshots. Deltas exist only inside pack files.
- `git gc` does not remove a big file that old commits use.
- `--depth` and `--filter` do nothing useful with a plain local path. Use `file://`.
- Turn on LFS **before** you add the big file.
- A token in a remote URL is saved in `.git/config`.
- `user.name` and `user.email` are not a login.
- In scripts: `--porcelain` output, a list instead of `shell=True`, no `--force`.
- `!cd` in a notebook lasts one line; `%cd` stays.

### One line to remember

**Read the message, save your work under a name, and only then fix; almost everything committed can be found again.**

## Practice questions

**1. You made two commits on `main` by mistake and have not pushed. How do you move them to a new branch?**

<details><summary>Answer</summary>

`git switch -c feature/x`, then `git branch -f main origin/main`. The commits stay on the new branch, and `main` goes back to the server's state. No files are touched.

</details>

**2. A client wants the source code of version 2.1, without history. What do you run?**

<details><summary>Answer</summary>

`git archive --format=zip --prefix=app-2.1/ -o app-2.1.zip v2.1`. It has only committed files of that tag. Use `export-ignore` in `.gitattributes` to leave tests out.

</details>

**3. A repository has 10 years of history and cloning takes 20 minutes. What do you use as a developer, and what in CI?**

<details><summary>Answer</summary>

Developer: `git clone --filter=blob:none`, which has all commits and downloads old files when needed. CI: `--depth 1`, because the clone is used once.

</details>

**4. `git push` says "Password authentication is not supported", but your password is right. Why?**

<details><summary>Answer</summary>

GitHub does not accept account passwords for Git since August 2021. Remove the saved login, then sign in with a credential manager or `gh auth login`, or change the remote to SSH.

</details>

**5. You see `Unable to create '.git/index.lock': File exists`. What do you check before deleting it?**

<details><summary>Answer</summary>

If another Git process is running: a second terminal, the editor, a Git app, a hook. Wait or close it. Delete the file only when nothing is running, because two writers can damage the index.

</details>

**6. The push fails because of a 150 MB file. You delete the file, commit and push again, and it still fails. Why?**

<details><summary>Answer</summary>

The file is still in the earlier commit, and Git sends all commits. Remove it from those commits: `git reset --soft origin/main` and commit again, or `git rebase -i`. For large files that you need, use Git LFS.

</details>

**7. What is wrong with `os.system(f"git commit -m '{message}'")`?**

<details><summary>Answer</summary>

The message goes through a shell. A quote breaks the command, and special text can run other commands. It also ignores failures. Use `subprocess.run(["git", "commit", "-m", message], check=True)`.

</details>

**8. How do you push from Colab without putting the token in the notebook?**

<details><summary>Answer</summary>

Save a fine-grained token in Colab Secrets, read it with `userdata.get()`, put it in an environment variable, and set a Git credential helper that reads the variable. Never put it in the clone URL.

</details>
