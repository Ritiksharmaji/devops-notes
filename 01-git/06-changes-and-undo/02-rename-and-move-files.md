# Renaming and moving files

> Part of **Changes and undo** (GeeksforGeeks Git tutorial). Notes are in my own words.

## One command for both

To Git, a rename and a move are the same: the path changes.

```text
git mv old-name.js new-name.js       rename
git mv cart.js src/cart.js           move
git mv a.js b.js src/                move several into a folder
```

```bash
git init -q shop
cd shop
printf 'line %s\n' 1 2 3 4 5 6 7 8 9 10 > cart.js
echo "help" > help.txt
git add .
git commit -q -m "Start"

git mv help.txt guide.txt
mkdir src
git mv cart.js src/
git status -s
```

```text
R  help.txt -> guide.txt
R  cart.js -> src/cart.js
```

`R` = renamed, already staged. Now commit:

```bash
git commit -m "Move cart to src, rename help to guide"
```

```text
[main 4c73…] Move cart to src, rename help to guide
 2 files changed, 0 insertions(+), 0 deletions(-)
 rename help.txt => guide.txt (100%)
 rename cart.js => src/cart.js (100%)
```

The target folder must exist. Git does not create it:

```bash
git mv guide.txt docs/guide.txt || true
```

```text
fatal: destination directory does not exist, source=guide.txt, destination=docs/guide.txt
```

## What git mv really does

It is a shortcut for three steps:

```bash
mv guide.txt manual.txt
git add manual.txt
git rm -q guide.txt
git status -s
```

```text
R  guide.txt -> manual.txt
```

The same `R`. So it does not matter if you rename in your editor or in the file manager; just stage **both** sides, the old path and the new one. `git add -A` does that.

If you stage only the new path, the commit contains **both** files: the new one is added, and the deletion of the old one is still waiting, not staged.

## Git does not store renames

A commit holds only a snapshot: these files, with this content. When you ask for a diff or log, Git **compares** the deleted and the added files. If they are at least **50 % similar**, it calls that a rename.

```bash
git commit -q -m "Rename guide to manual"
git mv src/cart.js src/basket.js
echo "line 11" >> src/basket.js
git add -A
git diff --staged -M --summary
```

```text
 rename src/{cart.js => basket.js} (89%)
```

The number is the similarity. If you rename **and** rewrite the file in one commit, the link is lost, and Git shows "deleted" plus "new file".

**Good habit:** one commit for the move, another for the edits. Review is easier, and history stays connected.

## History across a rename

A normal log of one path stops at the rename. Add `--follow`:

```bash
git commit -q -m "Rename cart to basket"
echo "without:"
git log --oneline -- src/basket.js
echo "with --follow:"
git log --oneline --follow -- src/basket.js
```

```text
without:
655f… Rename cart to basket
with --follow:
655f… Rename cart to basket
4c73… Move cart to src, rename help to guide
1a7e… Start
```

`--follow` works for one file only. `git blame` follows whole-file renames by itself.

## Only upper and lower case

Mac and Windows disks normally treat `Header.js` and `header.js` as the same file. Linux does not. So `import "./Header"` can work on your laptop and **fail in CI**. Rename with Git, so that it notices the change:

```bash
echo "h" > header.js
git add .
git commit -q -m "Add header"
git mv header.js Header.js
git status -s
```

```text
R  header.js -> Header.js
```

If a whole folder must change case, go through a temporary name: `git mv ui ui-tmp`, then `git mv ui-tmp UI`.

## Options

| Option | Use |
|---|---|
| `-n` | Dry run: show, don't do |
| `-f` | Overwrite the target if it exists. **The old target is lost** if it was not committed |
| `-k` | Skip files that can't be moved |
| `-v` | Print what is moved |

## Undo a rename

| When | Do |
|---|---|
| Not committed | `git mv new old` |
| Committed, not pushed | `git mv new old`, then `git commit --amend` |
| Pushed | `git mv new old` and a new commit, or `git revert <hash>` |

```bash
git mv Header.js header.js
git status -s
```

Nothing is printed: we are back at the start.

## On the GitHub website

Open the file, choose **edit** (the pencil) and change the name at the top. Type `folder/` in front to move it. Then commit. It is fine for one small file; imports in other files are not changed.

## Common mistakes

- Renaming a file and forgetting the imports that use it. Let the editor's "rename" do both, and run the build.
- `git mv` on an untracked file: `fatal: not under version control`. Use plain `mv`.
- Moving and rewriting in one commit.

---

← [git diff](01-git-diff.md) | [Section overview](README.md) · [Quick view](notes.md) | [git clean: remove untracked files](03-git-clean.md) →
