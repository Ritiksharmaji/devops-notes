# Common Git problems and fixes

> Part of **Advanced usage and fixes** (GeeksforGeeks Git tutorial). Notes are in my own words.

## Before you fix anything

1. **Read the whole message.** Git often prints the next command in a `hint:` line.
2. Run `git status`. It tells you if a merge, rebase or cherry-pick is still open.
3. Not sure? Make a safety name: `git branch backup`. Then nothing committed can be lost.
4. Committed work is almost always recoverable with `git reflog`. **Uncommitted** work is not. So commit or stash before you try a fix.

## Quick table

### Commits

| Problem | Fix |
|---|---|
| Wrong message on the last commit | `git commit --amend -m "New message"` |
| Forgot a file in the last commit | `git add file`, then `git commit --amend --no-edit` |
| Undo the last commit, keep the work | `git reset --soft HEAD~1` |
| Undo a pushed commit | `git revert <id>` |
| Commits on the wrong branch | [Moving commits to a new branch](02-move-commits-to-a-new-branch.md) |
| Wrong author name or email | `git commit --amend --reset-author --no-edit`, after fixing `user.email` |
| Commits lost after a reset or rebase | `git reflog`, then `git branch rescue <id>` |

### Files

| Problem | Fix |
|---|---|
| Throw away changes in one file | `git restore file` (**they are gone for good**) |
| Take a file out of staging | `git restore --staged file` |
| Bring back a deleted file | `git restore file`, or from an old commit: `git restore --source=<id> file` |
| `.gitignore` does not work for a file | It is already tracked: `git rm --cached file`, then commit |
| Every line shows as changed | Line endings or file mode: see below |
| `Filename too long` (Windows) | `git config --global core.longpaths true` |

### Branches and remotes

| Message | Meaning | Fix |
|---|---|---|
| `not a git repository` | You are in the wrong folder | `cd` to the project, or `git init` |
| `src refspec main does not match any` | No commit yet, or the branch has another name | Commit first; check `git branch` |
| `! [rejected] ... (fetch first)` | The server has commits that you don't | `git pull --rebase`, then push |
| `Need to specify how to reconcile divergent branches` | Both sides have new commits, and Git wants a choice | `git pull --rebase` or `git pull --no-rebase` |
| `refusing to merge unrelated histories` | The two repositories have no common commit | See below |
| `The current branch X has no upstream branch` | First push of this branch | `git push -u origin X` |
| `Your local changes ... would be overwritten` | Unsaved work is in the way | Commit or `git stash`, then repeat |
| `You are in 'detached HEAD' state` | You are on a commit, not a branch | `git switch -c new-name` to keep new commits |
| `remote origin already exists` | The name is in use | `git remote set-url origin <url>` |
| `GH001: Large files detected` | A file above GitHub's 100 MiB limit | Remove it from the commits, not only from the folder: see below |
| `detected dubious ownership` | The folder belongs to another user | Fix the owner. If you trust it: `git config --global --add safe.directory <path>` |
| `Authentication failed` | Wrong or missing token | [Authentication errors](06-authentication-failed.md) |
| `index.lock: File exists` | Another Git is running, or crashed | [Lock file errors](07-lock-file-errors.md) |

Now the ones that need more than one line.

## Practice setup

```bash
git init -q --bare server.git
git clone -q server.git asha 2>/dev/null
cd asha
printf 'home\ncart\n' > menu.txt
git add . && git commit -qm "Add menu" && git push -q origin main
cd .. && git clone -q server.git ravi
```

## 1. Push rejected, and divergent branches

Ravi pushes first. Asha has her own new commit.

```bash
cd ravi && echo "ravi" > ravi.txt && git add . && git commit -qm "Add Ravi's page" && git push -q
cd ../asha && echo "asha" > asha.txt && git add . && git commit -qm "Add Asha's page"
git push 2>&1 | head -3 || true
git pull 2>&1 | grep fatal || true
```

```text
To /path/to/server.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to '/path/to/server.git'
fatal: Need to specify how to reconcile divergent branches.
```

Nobody did anything wrong. Take the new commits and put yours on top:

```bash
git pull -q --rebase
git push -q
git log --oneline
```

```text
5428… Add Asha's page
7ca3… Add Ravi's page
1243… Add menu
```

Choose once for all repositories: `git config --global pull.rebase true`. Never use `git push --force` for this error; it would delete Ravi's commit.

## 2. Local changes would be overwritten

```bash
cd ../ravi && git pull -q
echo "coupons" >> menu.txt && git commit -qam "Add coupons to menu" && git push -q
cd ../asha
echo "wish list" >> menu.txt                    # not committed
git pull 2>&1 | grep -A2 '^error' || true
```

```text
error: Your local changes to the following files would be overwritten by merge:
	menu.txt
Please commit your changes or stash them before you merge.
```

```bash
git stash -q
git pull -q
git stash pop 2>&1 | grep CONFLICT || true
printf 'home\ncart\ncoupons\nwish list\n' > menu.txt     # solve it by hand
git add menu.txt && git commit -qm "Add wish list to menu"
git stash drop -q
```

```text
CONFLICT (content): Merge conflict in menu.txt
```

Both people had changed the end of the file, so `stash pop` gave a conflict. In this case Git **keeps** the stash entry. Drop it yourself after you solved the conflict. If the changes don't overlap, `stash pop` just works.

## 3. The same conflict again and again

If you rebase a long branch often, you may solve one conflict many times. **rerere** ("reuse recorded resolution") remembers your solution.

```bash
git config rerere.enabled true
git switch -qc feature && echo "title: Shop!" > title.txt && git add . && git commit -qm "Feature title"
git switch -q main && echo "title: Store" > title.txt && git add . && git commit -qm "Main title"

git merge feature 2>&1 | tail -2 || true
echo "title: Store!" > title.txt && git add . && git commit -qm "Merge feature"
git reset -q --hard HEAD~1                       # pretend we must do it again
git merge feature 2>&1 | tail -2 || true
cat title.txt
```

```text
Recorded preimage for 'title.txt'
Automatic merge failed; fix conflicts and then commit the result.
Recorded resolution for 'title.txt'.
Resolved 'title.txt' using previous resolution.
Automatic merge failed; fix conflicts and then commit the result.
title: Store!
```

The second time, the file already has the right content. Check it, `git add` it and commit. Turn it on for all projects with `--global`.

```bash
git add . && git commit -qm "Merge feature"
```

## 4. .gitignore does not work

```bash
echo "log line" > app.log && git add . && git commit -qm "Add log by mistake"
echo "*.log" > .gitignore && git add . && git commit -qm "Ignore logs"
echo "more" >> app.log
git status --short
git rm -q --cached app.log && git commit -qm "Stop tracking the log"
git status --short; ls app.log
```

```text
 M app.log
app.log
```

`.gitignore` works only for **untracked** files. `--cached` removes the file from Git and keeps it on your disk. For your teammates, their next pull deletes the file.

## 5. Unrelated histories

You ran `git init` locally and also created the GitHub repository **with** a README. Now there are two first commits.

```bash
cd ..
git init -q --bare new-server.git
git clone -q new-server.git tmp 2>/dev/null
(cd tmp && echo "# Shop" > README.md && git add . && git commit -qm "Initial commit" && git push -q origin main)

git init -q local && cd local
echo "code" > app.js && git add . && git commit -qm "Add app"
git remote add origin ../new-server.git
git pull --no-rebase origin main 2>&1 | tail -1 || true
git pull -q --no-rebase --no-edit --allow-unrelated-histories origin main
git log --oneline --graph
```

```text
fatal: refusing to merge unrelated histories
*   f0f0… Merge branch 'main' of ../new-server
|\  
| * f629… Initial commit
* 355c… Add app
```

Use this flag only when you know why there are two histories. If it appears in an old project, you probably have the wrong remote: check `git remote -v`. To avoid it, create the GitHub repository **empty**.

## 6. A big file blocks the push

GitHub refuses the push even after you deleted the file, because it is still in an **older commit**. Remove it from the commits that are not pushed yet:

```bash
git push -q -u origin main
head -c 200000 /dev/urandom > demo.mp4
git add . && git commit -qm "Add video"
echo "v2" >> app.js && git commit -qam "Update app"
git rm -q demo.mp4 && git commit -qm "Remove video"

git reset -q --soft origin/main                 # keep the work, drop the three commits
git commit -qm "Update app"
git log --oneline origin/main..
git rev-list --objects origin/main.. | grep -c mp4 || true
```

```text
1e91… Update app
0
```

One clean commit, and no video in it. To keep separate commits, use `git rebase -i` instead. If the file was pushed long ago, see [Leaked secrets and filter-repo](../08-advanced-commands/README.md).

## 7. Every file shows as changed

- **Line endings.** Windows uses CRLF, Linux and Mac use LF. Fix it for the whole team with a `.gitattributes` file and one commit:

```bash
printf 'line one\r\nline two\r\n' > notes.txt
git add notes.txt && git commit -qm "Add notes with CRLF"
echo "* text=auto" > .gitattributes
git add --renormalize . && git add .gitattributes
git commit -qm "Normalize line endings"
git ls-files --eol notes.txt
```

```text
i/lf    w/crlf  attr/text=auto        	notes.txt
```

`i/lf` means that the file is now saved with LF inside Git.

- **File mode.** If `git diff` shows only `old mode 100644 / new mode 100755`, a copy or a Windows drive changed the permissions. Use `git config core.fileMode false` in that clone.

## 8. Renaming only the case of a file

Mac and Windows usually see `Cart.js` and `cart.js` as the same file; Linux doesn't. The app works on your laptop and fails in CI. Rename through Git:

```bash
echo "cart" > Cart.js && git add . && git commit -qm "Add Cart"
git mv Cart.js cart.js
git commit -qm "Rename Cart.js to cart.js"
git ls-files | grep -i cart
```

```text
warning: in the working copy of 'notes.txt', CRLF will be replaced by LF the next time Git touches it
cart.js
```

## 9. Something broke, but which commit?

Use `git bisect`: you mark one good and one bad commit, and Git finds the guilty one by halving the range. See [History and debugging](../07-history-and-debugging/README.md).

## See what Git is doing

```bash
GIT_TRACE=1 git status --short 2>&1 | grep -o 'trace:.*'
git config --show-origin user.email | sed 's|.*/|file:.../|'
```

```text
trace: built-in: git status --short
file:.../.gitconfig	asha@example.com
```

| Tool | Shows |
|---|---|
| `GIT_TRACE=1 git …` | The commands that Git runs |
| `GIT_CURL_VERBOSE=1 git …` | The HTTP talk with the server |
| `GIT_SSH_COMMAND="ssh -v" git …` | Which SSH key is tried |
| `git config --list --show-origin` | Which file each setting comes from |

Look for private data in such output before you post it anywhere.

## Common mistakes

- **Copying `git reset --hard` or `push --force` from a forum** without knowing what they delete.
- **Deleting the folder and cloning again** as the first idea. Local branches, stashes and unpushed commits are lost.
- **Doing many "fixes" in a row.** Stop after the first surprise and look at `git status` and `git reflog`.

---

← [Big repositories](04-big-repositories.md) | [Section overview](README.md) · [Quick view](notes.md) | [Authentication failed](06-authentication-failed.md) →
