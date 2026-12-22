# git clean: remove untracked files

> Part of **Changes and undo** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it does

`git clean` deletes **untracked** files from your disk: build output, temporary files, things you never added. Tracked files are not touched.

**Warning: there is no undo.** Git never had these files, so the reflog can't help, and they don't go to the trash. Always do a dry run first.

```text
 git restore .   ->  resets TRACKED files
 git clean       ->  deletes UNTRACKED files
```

## Practice setup

```bash
git init -q shop
cd shop
echo "home" > index.html
printf 'dist/\n.env\n*.log\n' > .gitignore
git add .
git commit -q -m "Start"

echo "x" > notes.tmp                             # untracked file
mkdir -p draft dist
echo "x" > draft/idea.md                         # untracked folder
echo "x" > dist/app.js                           # ignored folder
echo "x" > debug.log                             # ignored
echo "KEY=demo" > .env                           # ignored, and you need it!
git status -s --ignored
```

```text
?? draft/
?? notes.tmp
!! .env
!! debug.log
!! dist/
```

## Dry run first: -n

```bash
echo "== -n"
git clean -n
echo "== -nd"
git clean -nd
echo "== -ndX"
git clean -ndX
echo "== -ndx"
git clean -ndx
```

```text
== -n
Would remove notes.tmp
== -nd
Would remove draft/
Would remove notes.tmp
== -ndX
Would remove .env
Would remove debug.log
Would remove dist/
== -ndx
Would remove .env
Would remove debug.log
Would remove dist/
Would remove draft/
Would remove notes.tmp
```

| Flag | Meaning |
|---|---|
| `-n` | Only show |
| `-f` | Really delete |
| `-d` | Untracked **folders** too |
| `-X` (big) | **Only** ignored files |
| `-x` (small) | Untracked **and** ignored files |
| `-e <pattern>` | Except these |
| `-i` | Interactive menu |
| `-q` | Quiet |

**Look at `.env` in the list.** `-x` and `-X` both delete it. The same goes for local databases, uploads and IDE settings that are ignored.

## Without -f nothing happens

```bash
git clean || true
```

```text
fatal: clean.requireForce is true and -f not given: refusing to clean
```

This protection is on by default (`clean.requireForce`). Leave it on.

## Delete

First untracked files and folders:

```bash
git clean -fd
ls -A
```

```text
Removing draft/
Removing notes.tmp
.env
.git
.gitignore
debug.log
dist
index.html
```

Then the build output, but keep `.env`:

```bash
git clean -ndX -e '!.env'
git clean -fdX -e '!.env'
ls -A
```

```text
Would remove debug.log
Would remove dist/
Removing debug.log
Removing dist/
.env
.git
.gitignore
index.html
```

The exclude logic with `-X` is reversed, and easy to get wrong. With `-X`, Git deletes what is **ignored**. `-e '!.env'` adds the rule "`.env` is not ignored", so it stays. With the small `-x` you write it the normal way:

```bash
mkdir -p dist
echo x > dist/app.js
git clean -fdx -e .env
ls -A
```

```text
Removing dist/
.env
.git
.gitignore
index.html
```

## Only a part

```bash
mkdir -p src/tmp
echo x > src/tmp/a.txt
echo x > keep.txt
git clean -fd src/
git status -s
```

```text
Removing src/
?? keep.txt
```

`git clean` works from the **current folder** down. In a sub-folder it does not touch the rest of the repo.

## Interactive

```bash
# no-run  (interactive)
git clean -id
```

It lists the files and gives a menu: clean all, filter by pattern, select by numbers, ask for each, quit. This is the safest way for a messy folder.

## Everything back to the last commit

```bash
# no-run  (LOSES all uncommitted work: edits, staged changes and new files)
git reset --hard
git clean -fd
```

A softer way is `git stash -u`. It gives the same clean folder, but you can bring everything back. See [git stash](07-git-stash.md).

## Good to know

- An untracked folder that is itself a Git repo is skipped. It needs `-ff`. That is a second safety step, because its history would be deleted too.
- To rebuild `node_modules`, just delete that folder and run `npm ci`.
- Files you see all the time and never want in Git belong in `.gitignore`, not in `git clean`.

Cleaning other things has other commands:

| Clean up | Command |
|---|---|
| Names of deleted server branches | `git fetch --prune` |
| Merged local branches | `git branch -d <name>` |
| Old internal Git objects | `git maintenance run` |

## Common mistakes

- `git clean -fdx` copied from a forum: `.env` and the local database are gone.
- Mixing up `-x` and `-X`.
- Thinking that `git reset --hard` also removes new files. Untracked files stay.
- Forgetting `-d` and wondering why folders remain.

---

← [Renaming and moving files](02-rename-and-move-files.md) | [Section overview](README.md) · [Quick view](notes.md) | [Adding an empty directory](04-add-an-empty-directory.md) →
