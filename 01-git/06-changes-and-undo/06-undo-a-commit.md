# Undoing a commit, before and after a push

> Part of **Changes and undo** (GeeksforGeeks Git tutorial). Notes are in my own words.

## Decide first

```text
 Is the commit pushed?
   |-- no  --> reset or amend: it disappears from the branch
   |-- yes --> do others use this branch?
                 |-- yes (main, release)      --> git revert
                 |-- no  (only my feature)    --> reset + git push --force-with-lease
```

`git status -sb` helps: `ahead 1` means one commit is not pushed. The full list: `git log --oneline @{u}..`.

## Practice setup

```bash
git init -q --bare server.git
git clone -q server.git shop 2>/dev/null
cd shop
for f in home cart pay; do
  echo "$f" > $f.txt
  git add .
  git commit -q -m "Add $f"
done
git push -q -u origin main
```

## Not pushed yet

Asha commits debug code by mistake:

```bash
echo "debug" > debug.txt
git add .
git commit -q -m "Add debug"
git status -sb
```

```text
## main...origin/main [ahead 1]
```

**Keep the work** and take the commit away:

```bash
git reset HEAD~1
git status -sb
```

```text
## main...origin/main
?? debug.txt
```

The file is still there, untracked again. Now fix it and commit properly. If you want everything still staged, use `--soft`.

**Throw the work away too:**

```bash
git add .
git commit -q -m "Add debug"
git reset --hard HEAD~1
ls
```

```text
HEAD is now at 710b… Add pay
cart.txt
home.txt
pay.txt
```

Warning: `--hard` also deletes other uncommitted edits in tracked files. The commit itself can be found with `git reflog`.

| Undo | Command |
|---|---|
| The last commit | `git reset HEAD~1` |
| The last 3 commits | `git reset HEAD~3` |
| Everything that is not pushed | `git reset @{u}` |
| Only the message | `git commit --amend` |
| A commit in the middle | `git rebase -i <hash>~1` and `drop` it ([Advanced commands](../08-advanced-commands/README.md)) |
| The very first commit | `git update-ref -d HEAD`; files stay staged |

`HEAD~1` and `HEAD^` are the same here. `^` is a special character in some shells (Windows `cmd`, zsh with extended globs), so `~1` is easier.

### Committed on the wrong branch

You wanted a new branch, but committed on `main`:

```bash
echo "search" > search.txt
git add .
git commit -q -m "Add search"

git branch feature/search          # the new branch keeps the commit
git reset -q --keep HEAD~1         # main goes one step back
git log --oneline --all --graph
```

```text
* 38f1… Add search
* 710b… Add pay
* 116e… Add cart
* ea3c… Add home
```

Then `git switch feature/search` and go on.

## Already pushed: git revert

Now a bad commit is on the server, and colleagues have it.

```bash
echo "broken" > cart.txt
git commit -q -a -m "Change cart"
echo "faq" > faq.txt
git add .
git commit -q -m "Add faq"
git push -q
git log --oneline -3
```

```text
79e4… Add faq
4c1a… Change cart
710b… Add pay
```

The bad one is **not the last**. Revert it by hash (here `HEAD~1`):

```bash
git revert --no-edit HEAD~1
git push -q
git log --oneline -3
cat cart.txt
```

```text
[main a252…] Revert "Change cart"
 Date: …
 1 file changed, 1 insertion(+), 1 deletion(-)
a252… Revert "Change cart"
79e4… Add faq
4c1a… Change cart
cart
```

```text
 before:  ... <--- bad <--- faq                      <- main
 after:   ... <--- bad <--- faq <--- Revert "bad"    <- main
```

The history stays honest: the mistake and its correction are both visible. Colleagues only need `git pull`. In real life, leave out `--no-edit` and write **why** you revert.

| Revert | Command |
|---|---|
| Last commit | `git revert HEAD` |
| Any commit | `git revert <hash>` |
| A range, one revert commit each | `git revert <older>..<newer>` (without `<older>` itself) |
| A range in one commit | `git revert -n <older>..<newer>`, then `git commit` |
| A merge commit | `git revert -m 1 <merge-hash>` |
| Stop because of a conflict | `git revert --abort` |

### Conflicts

If later commits changed the same lines, Git asks you to solve it:

```bash
echo "cart v2" > cart.txt
git commit -q -a -m "Cart version 2"
echo "cart v3" > cart.txt
git commit -q -a -m "Cart version 3"
git revert --no-edit HEAD~1 || true
git status -s
git revert --abort
```

```text
Auto-merging cart.txt
CONFLICT (content): Merge conflict in cart.txt
error: could not revert 45de... Cart version 2
hint: After resolving the conflicts, mark them with
hint: "git add/rm <pathspec>", then run
hint: "git revert --continue".
hint: You can instead skip this commit with "git revert --skip".
hint: To abort and get back to the state before "git revert",
hint: run "git revert --abort".
hint: Disable this message with "git config set advice.mergeConflict false"
UU cart.txt
```

To finish instead of abort: edit the file, `git add`, then `git revert --continue`.

### Reverting a merge

A merge has two parents, so Git must know which side is the "main line". `-m 1` = the branch you were on when you merged.

```bash
git merge -q --no-ff -m "Merge search" feature/search
git revert HEAD || true
git revert --no-edit -m 1 HEAD
git log --oneline -2
ls
```

```text
error: commit 475f… is a merge but no -m option was given.
fatal: revert failed
[main b333…] Revert "Merge search"
 Date: …
 1 file changed, 1 deletion(-)
 delete mode 100644 search.txt
b333… Revert "Merge search"
475f… Merge search
cart.txt
faq.txt
home.txt
pay.txt
```

**Trap:** Git still thinks `feature/search` is merged. If you fix that branch and merge it again, only the **new** commits come in, not the old ones. First revert the revert (`git revert <hash of the revert>`), then merge.

On GitHub, the **Revert** button on a merged pull request makes a new pull request with such a revert.

## Pushed, but only on my own branch

On a feature branch that nobody else uses, you may rewrite:

```bash
git switch -q feature/search
echo "oops" > oops.txt
git add .
git commit -q -m "Oops"
git push -q -u origin feature/search

git reset -q --hard HEAD~1
git push --force-with-lease
git status -sb
```

```text
To /home/asha/work/server.git
 + 7507...38f1… feature/search -> feature/search (forced update)
## feature/search...origin/feature/search
```

Never do this on `main`. See [git push](../04-remote-repositories/README.md).

## A pushed secret

Undoing does not help enough. `revert` leaves the secret in the history. Even after a force push, others may have copied it, and the server may keep the old commit reachable by its hash.

1. **Revoke or change the secret now.** This is the real fix.
2. Then clean the history with `git filter-repo`, if it is needed.
3. Add the file to `.gitignore`.

## Undo the undo

| You did | Go back with |
|---|---|
| `git reset` | `git reset --keep ORIG_HEAD` at once, or find the hash in `git reflog` |
| `git commit --amend` | `git reset --soft HEAD@{1}` |
| `git revert` | `git revert <hash of the revert>` |

## Common mistakes

- `git checkout <old-hash>` to "undo". It only looks at the old state; the branch does not change.
- `git reset` on a pushed commit, then `git pull`. The commit comes straight back.
- Reverting the newest commit first when you revert several by hand is right; the oldest first often gives conflicts.

---

← [Undoing changes](05-undoing-changes.md) | [Section overview](README.md) · [Quick view](notes.md) | [git stash (my addition)](07-git-stash.md) →
