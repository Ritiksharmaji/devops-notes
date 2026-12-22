# History and debugging — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Git log](01-git-log.md) | Show and filter commits |
| 2 | [Customize git log](02-customize-git-log.md) | Your own format with `%h %an %s` |
| 3 | [Git show](03-git-show.md) | One commit, tag or old file in detail |
| 4 | [Refs and reflog](04-refs-and-reflog.md) | Names for hashes, and a diary of your moves |
| 5 | [Recovering lost commits](05-recovering-lost-commits.md) | Find the hash, give it a branch |
| 6 | [Git blame](06-git-blame.md) | Which commit changed this line last |
| 7 | [Working tree and index](07-working-tree-and-index.md) | Three copies: disk, index, HEAD |
| 8 | [Worktree](08-git-worktree.md) | Two branches open in two folders |
| 9 | [Bisect](09-git-bisect.md) | Binary search for the commit that broke it |
| 10 | [Debugging Git itself](10-debugging-git.md) | `GIT_TRACE`, `fsck`, config origins |
| 11 | [Searching for errors](11-searching-for-errors.md) | `git grep`, `log -S`, `log -G` |

## Cheat sheet

```bash
# no-run  (templates)
# look
git log --oneline --graph --all
git log --author=Ravi --since="2 weeks ago" -- src/
git log --follow -p -- file             # through renames
git log origin/main..HEAD               # not pushed yet
git log --format="%h %as %an %s"
git show COMMIT                       # message and diff
git show HEAD~3:path/file               # the file as it was
git shortlog -sn --no-merges

# search
git grep -n "text"
git log -S"text" --all                  # added or removed
git log -G"regex" -p                    # any changed line that matches
git blame -w -L 10,20 file
git log -L 10,20:file

# find the bad commit
git bisect start BAD GOOD
git bisect run ./test.sh
git bisect reset

# rescue
git reflog
git branch rescue HASH
git fsck --no-reflogs --unreachable

# second folder
git worktree add -b hotfix ../shop-hotfix main
git worktree remove ../shop-hotfix

# Git itself
git config list --show-origin
GIT_TRACE=1 git push
git fsck
```

## Which one when

| Question | Command |
|---|---|
| What happened lately? | `log --oneline --graph` |
| What is in this commit? | `show` |
| Why is this line here? | `blame`, then `show` |
| Where did this line go? | `log -S` |
| Since when is it broken? | `bisect` |
| Where was I before this mess? | `reflog` |
| Is the repository damaged? | `fsck` |

## log or reflog?

| | `git log` | `git reflog` |
|---|---|---|
| Shows | History of the **project** | Moves of **your** HEAD and branches |
| Shared by push and clone | Yes | No, only local |
| Shows commits after `reset --hard` | No | Yes |
| Kept | As long as a branch has them | 90 days; 30 if unreachable |

## Which areas does it change?

| Command | Branch | Index | Disk |
|---|---|---|---|
| `restore file` | – | – | Yes |
| `restore --staged file` | – | Yes | – |
| `reset --soft` | Yes | – | – |
| `reset` (mixed) | Yes | Yes | – |
| `reset --hard` | Yes | Yes | **Yes, edits lost** |

## Traps to remember

- `HEAD~1` is the parent, `HEAD@{1}` is your last position, `HEAD^2` is the second parent of a merge.
- `--grep` searches messages; `-S` and `-G` search code.
- `git restore file` takes the **index** version, not the last commit.
- The reflog can't bring back what you never committed, stashed or staged.
- `gc --prune=now` destroys the safety net.
- End every bisect with `git bisect reset`. Use exit code 125 for "can't test".
- A worktree has no `node_modules` and no `.env`.
- "Dangling" objects in `fsck` are normal.

### One line to remember

**If it was committed, it can be found: the reflog knows where you were, and `log -S`, `blame` and `bisect` know who changed what.**

## Practice questions

**1. You ran `git reset --hard HEAD~3` on the wrong branch. How do you get the commits back?**

<details><summary>Answer</summary>

`git reflog` shows the position before the reset, usually `HEAD@{1}`. Run `git branch rescue <hash>` and check it, or `git reset --hard <hash>`. Changes that were not committed are lost.

</details>

**2. What is the difference between `git log -S"foo"` and `git log -G"foo"`?**

<details><summary>Answer</summary>

`-S` finds commits where the number of `foo` in a file changed: it was added or removed. `-G` finds commits where any added or removed line matches, so also edits of a line that still contains `foo`.

</details>

**3. `git blame` shows the formatter commit on every line. What now?**

<details><summary>Answer</summary>

Use `git blame -w`, or put the commit's full hash in `.git-blame-ignore-revs` and set `blame.ignoreRevsFile`. GitHub reads that file name too.

</details>

**4. `git status -s` shows `MM app.js`. What will a commit contain?**

<details><summary>Answer</summary>

The version you staged, not the one on disk. The file was changed again after `git add`. Run `git add app.js` once more if you want the newest version.

</details>

**5. 500 commits lie between a good and a bad version. How many tests does bisect need, about?**

<details><summary>Answer</summary>

About 9, because each test halves the list (2⁹ = 512). With `git bisect run` you don't do them by hand.

</details>

**6. Can a colleague use your reflog to recover something?**

<details><summary>Answer</summary>

No. The reflog is local to each clone, and is never pushed. You must recover it yourself, or they look in their own reflog.

</details>

**7. You need to fix `main` but your feature is half done and the dev server is running. What do you use?**

<details><summary>Answer</summary>

`git worktree add -b hotfix ../shop-hotfix main`. You get a second folder with `main`, and nothing changes in the first.

</details>

**8. `git push` hangs without a message. How do you find out why?**

<details><summary>Answer</summary>

`git ls-remote origin` to test the connection, then `GIT_TRACE=1 git push`, and `GIT_SSH_COMMAND="ssh -v"` for SSH or `GIT_CURL_VERBOSE=1` for HTTPS.

</details>
