# Git prune and gc

> Part of **Advanced commands** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is and why it exists

Git saves every version of every file as an **object** in `.git/objects`. When you amend, rebase, reset or delete a branch, the old commits are not deleted. They only lose their name. Git calls them **unreachable**: no branch, tag or reflog entry leads to them.

```text
before:  A---B---C   main

git reset --hard A

after:   A           main
          \
           B---C     no branch points here, but the reflog still does
```

- **`git prune`** deletes unreachable objects.
- **`git gc`** ("garbage collection") is the full clean-up: it packs objects, removes old reflog entries, and runs prune for you.

**You almost never need `git prune` yourself.** Git runs maintenance on its own after commands like commit, merge and fetch, when enough has collected. This topic is mainly about knowing **how long your lost work is safe**.

## The safety times

| Setting | Default | Meaning |
|---|---|---|
| `gc.reflogExpire` | 90 days | Normal reflog entries |
| `gc.reflogExpireUnreachable` | 30 days | Reflog entries of commits that are no longer on the branch |
| `gc.pruneExpire` | 2 weeks | `git gc` deletes an unreachable object only if it is at least this old |

So a commit that you "lost" in a reset is normally findable for **about 30 days** with `git reflog`.

## See it happen

```bash
git init -q shop && cd shop
echo "v1" > app.txt && git add . && git commit -qm "Version 1"
echo "v2" > app.txt && git commit -qam "Version 2"
echo "v3" > app.txt && git commit -qam "Version 3"
git tag -a keep -m "test" HEAD~2 && git tag -d keep >/dev/null
lost=$(git rev-parse HEAD)
git reset -q --hard HEAD~1

git log --oneline
git prune --dry-run --verbose
```

```text
3f21… Version 2
5887… Version 1
6108… tag
```

`--dry-run` shows what would be deleted. Version 3 is **not** in the list (only a small unused tag is), because the reflog still remembers the commit. So plain `git prune` can't touch it.

You can still get it back:

```bash
git reflog
git branch rescue "$lost"
git log --oneline -1 rescue
git branch -D rescue
```

```text
3f21… HEAD@{0}: reset: moving to HEAD~1
d106… HEAD@{1}: commit: Version 3
3f21… HEAD@{2}: commit: Version 2
5887… HEAD@{3}: commit (initial): Version 1
d106… Version 3
Deleted branch rescue (was d106…).
```

## Delete it for real

> **Warning.** The next block removes the safety net. After it, nothing in this repository can bring the lost commits back. Run it only in a practice folder, or when you really need the data gone.

```bash
git reflog expire --expire=now --all
git fsck --unreachable --no-reflogs | sort
git prune --expire=now --verbose | wc -l | tr -d ' '
git cat-file -t "$lost" || true
```

```text
unreachable blob 29ef…
unreachable commit d106…
unreachable tag 6108…
unreachable tree 84d7…
4
fatal: git cat-file: could not get object info
```

The commit, its folder (tree) and its file (blob) are gone.

`git gc --prune=now` does the prune part and also packs the rest. It is dangerous while another Git process is writing to the same repository, because a brand new object can look unreachable for a moment. That is why the default waits two weeks.

## git gc and git maintenance

```bash
git count-objects -v | grep -E '^(count|in-pack|packs)'
git gc --quiet
git count-objects -v | grep -E '^(count|in-pack|packs)'
```

```text
count: 6
in-pack: 0
packs: 0
count: 0
in-pack: 6
packs: 1
```

`count` is the number of loose objects (one file each). After gc, they are together in one **pack** file, which is smaller and faster. How packing works is in [Advanced usage and fixes](../09-advanced-usage-and-fixes/README.md).

| Command | Use |
|---|---|
| `git gc` | Clean up and pack now. Safe with the default times |
| `git gc --auto` | Only if there is enough to do. Git's old way of automatic clean-up |
| `git gc --aggressive` | Repacks everything with more effort. Slow, and rarely worth it |
| `git maintenance run` | The newer command, with separate tasks |
| `git maintenance start` | Runs small tasks in the background on a schedule. Good for big repositories |

## Not the same: pruning remote branches

The word "prune" is also used for something harmless and much more common: removing local names of branches that were deleted **on the server**.

```bash
cd ..
git clone -q --bare shop server.git
git --git-dir=server.git branch old-feature main
git clone -q server.git shop2 && cd shop2
git --git-dir=../server.git branch -qD old-feature     # someone deletes it on the server
git branch -r
git fetch --prune
git branch -r
```

```text
  origin/HEAD -> origin/main
  origin/main
  origin/old-feature
From /path/to/server
 - [deleted]         (none)     -> origin/old-feature
  origin/HEAD -> origin/main
  origin/main
```

| Command | Deletes |
|---|---|
| `git prune` | Unreachable **objects** in `.git/objects` |
| `git fetch --prune` | Old `origin/…` names. Your own local branches stay |
| `git remote prune origin` | The same, without fetching |
| `git worktree prune` | Records of worktree folders that no longer exist |

Make it automatic: `git config --global fetch.prune true`.

## Common mistakes

- **Copying `reflog expire --expire=now` + `gc --prune=now` from the internet** to "make the repository smaller". It saves little and removes your undo history.
- **Expecting gc to shrink a repository that has a big file in its history.** The file is still reachable from old commits. You must rewrite the history: see [Leaked secrets and filter-repo](09-leaked-secrets-and-filter-repo.md).
- **Thinking that a local prune cleans the server.** GitHub keeps its own copy of the objects.
- **Waiting too long** to recover a lost commit. Look in the reflog the same day.

---

← [Patches](06-git-patches.md) | [Section overview](README.md) · [Quick view](notes.md) | [Changing history](08-changing-history.md) →
