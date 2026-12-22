# Pack objects: how Git stores data

> Part of **Advanced usage and fixes** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is and why it exists

Git keeps **every version** of every file. If each version were a full copy forever, repositories would be huge. So Git stores data in two ways:

| | Loose object | Pack file |
|---|---|---|
| What | One compressed file per object | Many objects in one file |
| Made when | `git add`, `git commit` | `git gc`, maintenance, push, fetch, clone |
| Stores | The full content | Full content **or a delta** (only the difference to a similar object) |
| Where | `.git/objects/ab/cdef…` | `.git/objects/pack/pack-….pack` + `.idx` |

You don't have to do anything for this. But it explains why big binary files hurt, why a push says "Delta compression", and how to repair a broken repository.

## The four object types

```text
tag    -> commit -> tree (folder) -> blob (file content)
                 -> parent commit
```

An object's id is a hash of its content. The same content always has the same id, so a file that did not change between two commits is stored **once**.

```bash
git init -q shop && cd shop
echo "hello" > a.txt
cp a.txt b.txt
git add . && git commit -qm "Two equal files"
git ls-tree HEAD
find .git/objects -type f | wc -l | tr -d ' '
```

```text
100644 blob ce01…	a.txt
100644 blob ce01…	b.txt
3
```

Two files, one blob. The 3 objects are: one commit, one tree, one blob.

## Watch the packing

Make a text file of about 130 KB, and change one line in each of ten commits.

```bash
awk 'BEGIN{srand(7); for(i=1;i<=5000;i++) printf "product-%d;%d;%d\n", i, rand()*1000000, rand()*1000000}' > products.csv
git add . && git commit -qm "Add products"
for i in 1 2 3 4 5 6 7 8 9 10; do
  echo "product-new-$i;1;1" >> products.csv
  git commit -qam "Add product $i"
done

git count-objects -vH | grep -E '^(count|size|in-pack|size-pack):'
git gc --quiet
echo "--- after gc"
git count-objects -vH | grep -E '^(count|size|in-pack|size-pack):'
```

```text
count: 36
size: 672.00 KiB
in-pack: 0
size-pack: 0 bytes
--- after gc
count: 0
size: 0 bytes
in-pack: 36
size-pack: 51.98 KiB
```

Before: every version is a full (compressed) copy. After: one full copy and ten very small differences.

Look inside the pack:

```bash
git verify-pack -v .git/objects/pack/pack-*.idx | grep ' blob ' | sort -k3 -n -r | head -4 | cut -c1-4,41-
```

```text
e46a blob   132957 48582 1821
c001 blob   13 25 50977 1 e46a…
9298 blob   13 25 51102 1 e46a…
72f5 blob   13 25 50726 1 e46a…
```

The columns are: id, type, **size**, **size in the pack**, position. A line with two more columns is a **delta**: how deep the chain is, and the id of its base object. The newest version is normally the full one, because you read it most often.

## git pack-objects

`git pack-objects` is the low-level command that makes a pack. `git gc`, `git repack` and `git push` use it. You never need it daily, but here is what it does: it reads object ids and writes a `.pack` and an `.idx` file.

```bash
git rev-list --objects HEAD~2..HEAD | cut -d' ' -f1 | git pack-objects -q ../recent | cut -c1-4
ls .. | sed 's/-[0-9a-f]*\./-<hash>./'
```

```text
127a
recent-<hash>.idx
recent-<hash>.pack
recent-<hash>.rev
shop
```

The other side opens it with `git unpack-objects` or `git index-pack`. That is how a push travels, and it is why you see lines like these (with notes on the right):

```text
Enumerating objects: 5, done.          which objects does the server miss?
Delta compression using up to 8 threads
Compressing objects: 100% (3/3), done. find small differences
Writing objects: 100% (3/3), 300 bytes send one pack
```

## What makes a pack big?

| Cause | Why | What to do |
|---|---|---|
| Images, videos, zip files, `.jar` | Already compressed, so a delta saves almost nothing. Each version costs its full size | [Git LFS](04-big-repositories.md), or don't commit them |
| Build output, `node_modules` | Many files that change often | `.gitignore` |
| A big file that was deleted later | Old commits still need it | [`git filter-repo`](../08-advanced-commands/README.md) |
| Many small packs | One per fetch | `git maintenance run` or `git gc` |

Find the biggest files in the whole history:

```bash
head -c 300000 /dev/urandom > photo.jpg
git add . && git commit -qm "Add photo"
git rm -q photo.jpg && git commit -qm "Remove photo"

git rev-list --objects --all |
  git cat-file --batch-check='%(objecttype) %(objectsize:disk) %(rest)' |
  grep '^blob' | sort -k2 -n -r | head -3
```

```text
blob 300113 photo.jpg
blob 48582 products.csv
blob 25 products.csv
```

`photo.jpg` was removed, but it still takes the most space.

## Check and repair

`git fsck` reads all objects and checks their ids. Here we break a repository on purpose:

```bash
cd ..
git clone -q --bare shop server.git
cd shop
git remote add origin ../server.git
echo "new" > new.txt && git add . && git commit -qm "Add new file"
git push -q origin main
id=$(git rev-parse HEAD:new.txt)
rm -f ".git/objects/$(echo "$id" | cut -c1-2)/$(echo "$id" | cut -c3-)"    # damage!
git fsck 2>&1 | tail -2 || true
```

```text
missing blob 3e75…
```

Because the server has all objects, download them again:

```bash
git fetch -q --refetch origin
git fsck && echo "repository is healthy"
```

```text
repository is healthy
```

If a repository is damaged:

1. **Copy the whole folder first.** Work on the copy.
2. Run `git fsck` to see what is missing.
3. Get the objects from a healthy copy: `git fetch --refetch`, or a teammate's clone.
4. Often it is faster to make a **new clone** and copy your changed files into it.

Never delete files in `.git/objects/pack` by hand.

## Common mistakes

- **Thinking that Git stores differences.** Commits are full snapshots. Deltas are only a way to save space inside packs.
- **Running `git gc --aggressive` often.** It takes long and usually wins little.
- **Expecting gc to remove a big old file.** It is still part of the history.
- **Keeping `.git` in Dropbox, OneDrive or iCloud.** Sync programs can damage it. Push to a remote instead.

---

← [Moving commits to a new branch](02-move-commits-to-a-new-branch.md) | [Section overview](README.md) · [Quick view](notes.md) | [Big repositories](04-big-repositories.md) →
