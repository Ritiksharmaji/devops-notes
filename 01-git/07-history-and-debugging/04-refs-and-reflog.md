# Refs and the reflog

> Part of **History and debugging** (GeeksforGeeks Git tutorial). Notes are in my own words.

## Refs: names for hashes

A **ref** is a name that stands for a commit hash. Branches, tags and remote-tracking branches are all refs. They differ only by their folder:

| Full name | Short name | What |
|---|---|---|
| `refs/heads/main` | `main` | Local branch |
| `refs/remotes/origin/main` | `origin/main` | Remote-tracking branch |
| `refs/tags/v1.0` | `v1.0` | Tag |
| `refs/stash` | `stash` | Newest stash entry |

```bash
git init -q shop && cd shop
echo 1 > app.txt && git add . && git commit -qm "One"
echo 2 > app.txt && git commit -qam "Two"
git tag v1.0
git switch -q -c feature
echo 3 > app.txt && git commit -qam "Three"
git for-each-ref
git symbolic-ref HEAD
```

```text
a34535109b62d34a4974432373f1f65b303c218b commit	refs/heads/feature
d83ce20c011f0abd964d2d21cdb3f31f822fbbab commit	refs/heads/main
d83ce20c011f0abd964d2d21cdb3f31f822fbbab commit	refs/tags/v1.0
refs/heads/feature
```

`HEAD` is a **symbolic ref**: it holds the name of another ref, not a hash. Some other special names:

| Name | Set by | Points to |
|---|---|---|
| `HEAD` | `switch`, `commit`… | Where you are |
| `ORIG_HEAD` | `merge`, `rebase`, `reset` | Where the branch was before |
| `FETCH_HEAD` | `fetch` | What was just fetched |
| `MERGE_HEAD` | A merge in progress | The other side |
| `CHERRY_PICK_HEAD` | A cherry-pick in progress | The commit being copied |

`git rev-parse` turns any name into a hash:

```bash
for name in main feature v1.0 HEAD~1; do echo "$name = $(git rev-parse --short $name)"; done
```

```text
main = d83ce20
feature = a345351
v1.0 = d83ce20
HEAD~1 = d83ce20
```

If a tag and a branch have the same name, Git warns that the name is ambiguous. Say `heads/x` or `tags/x`, or better, avoid it.

Refs may be stored as files in `.git/refs`, in `.git/packed-refs`, or in the newer **reftable** format. So read them with commands, not with `cat`.

## The reflog: a diary of your moves

`git log` shows the history of the **project**. The **reflog** shows the history of **your pointer**: every time HEAD or a branch moved, Git wrote it down.

```bash
git switch -q main
git merge -q feature
git commit -q --amend -m "Three, better text"
git reset -q --hard HEAD~1
git reflog
```

```text
d83ce20 (HEAD -> main, tag: v1.0) HEAD@{0}: reset: moving to HEAD~1
7626a95 HEAD@{1}: commit (amend): Three, better text
a345351 (feature) HEAD@{2}: merge feature: Fast-forward
d83ce20 (HEAD -> main, tag: v1.0) HEAD@{3}: checkout: moving from feature to main
a345351 (feature) HEAD@{4}: commit: Three
d83ce20 (HEAD -> main, tag: v1.0) HEAD@{5}: checkout: moving from main to feature
d83ce20 (HEAD -> main, tag: v1.0) HEAD@{6}: commit: Two
5e41a20 HEAD@{7}: commit (initial): One
```

Read it from the bottom up. `HEAD@{0}` is now, `HEAD@{1}` is one move ago. The commit "Three, better text" is on no branch now, but its hash is still here. **That is your safety net.**

Each branch has its own reflog, and it is often easier to read:

```bash
git reflog show main
git log --oneline --walk-reflogs -2 main
```

```text
d83ce20 (HEAD -> main, tag: v1.0) main@{0}: reset: moving to HEAD~1
7626a95 main@{1}: commit (amend): Three, better text
a345351 (feature) main@{2}: merge feature: Fast-forward
d83ce20 (HEAD -> main, tag: v1.0) main@{3}: commit: Two
5e41a20 main@{4}: commit (initial): One
d83ce20 (HEAD -> main, tag: v1.0) main@{0}: reset: moving to HEAD~1
7626a95 main@{1}: commit (amend): Three, better text
```

## Ask by number or by time

| Name | Meaning |
|---|---|
| `HEAD@{2}` | Two **moves** ago |
| `HEAD~2` | Two **parents** back. Not the same! |
| `main@{1}` | Where `main` was before its last move |
| `main@{yesterday}`, `main@{2.hours.ago}` | By time |
| `@{-1}` | The previous **branch** (like `git switch -`) |
| `@{upstream}` or `@{u}` | The upstream of the current branch |

```bash
git diff --stat main 'main@{1}'
git log --oneline -1 'HEAD@{1}'
git rev-parse --abbrev-ref '@{-1}'
```

```text
 app.txt | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
7626a95 Three, better text
feature
```

Put quotes around names with `{}`: some shells give them a special meaning.

`git reflog --date=iso` shows times instead of numbers.

## Undo with the reflog

```bash
git reset --hard 'main@{1}'
git log --oneline
```

```text
HEAD is now at 7626a95 Three, better text
7626a95 (HEAD -> main) Three, better text
d83ce20 (tag: v1.0) Two
5e41a20 One
```

The commit is back. **`reset --hard` deletes uncommitted changes**, and those are not in the reflog. A gentler way is to make a new branch: `git branch rescue 'main@{1}'`. More cases are in [Recovering lost commits](05-recovering-lost-commits.md).

## Limits of the reflog

- It is **local**. It is not pushed and not cloned. A fresh clone has an almost empty reflog.
- It knows only **committed** things (and stashes, in their own reflog).
- Entries expire: by default after **90 days**, or after **30 days** if the commit can't be reached from the branch any more. Then `git gc` may delete the commits.
- A **deleted branch** loses its own reflog. The HEAD reflog still shows the commits you visited.
- A **bare** repository (a server) keeps no reflog by default.

| Setting | Default |
|---|---|
| `gc.reflogExpire` | 90 days |
| `gc.reflogExpireUnreachable` | 30 days |

**Dangerous:** `git reflog expire --expire=now --all` followed by `git gc --prune=now` deletes your safety net for good. You need it only to remove data on purpose.

## Common mistakes

- Looking for a colleague's push in **your** reflog. It holds only your own moves.
- Counting wrong because you typed another command in between. Every switch and commit moves the numbers. **Use the hash** from the list.
- Mixing up `HEAD@{1}` and `HEAD~1`.

---

← [Git show](03-git-show.md) | [Section overview](README.md) · [Quick view](notes.md) | [Recovering lost commits](05-recovering-lost-commits.md) →
