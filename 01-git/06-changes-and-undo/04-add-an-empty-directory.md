# Adding an empty directory

> Part of **Changes and undo** (GeeksforGeeks Git tutorial). Notes are in my own words.

## Why Git ignores empty folders

Git tracks **files**. A folder exists in Git only as part of a file's path. No file, no folder.

```bash
git init -q shop
cd shop
mkdir -p uploads logs
git add .
git status
```

```text
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

You created two folders, and Git sees nothing. A colleague who clones the project won't have them, and an app that writes to `logs/` may crash.

There is no Git option for this. The answer is always the same: put a small file inside.

## Way 1: a placeholder, .gitkeep

```bash
touch uploads/.gitkeep
git add uploads/.gitkeep
git commit -q -m "Keep the uploads folder"
git ls-files
```

```text
uploads/.gitkeep
```

`.gitkeep` is **not a Git feature**. It is only a well-known name that tells people why the empty file is there. Any name works.

Use it when the folder will get **real, tracked files** later. Then you can delete `.gitkeep`.

## Way 2: a .gitignore inside the folder

For `logs/`, `uploads/` or `tmp/` you usually want the folder in Git, but **never its content**:

```bash
cat > logs/.gitignore <<'RULES'
*
!.gitignore
RULES
git add logs
git commit -q -m "Keep the logs folder, ignore its content"

echo "error" > logs/app.log
git status -s
git ls-files
```

```text
logs/.gitignore
uploads/.gitkeep
```

- `*` ignores everything in this folder.
- `!.gitignore` makes an exception for the file itself.

Status is empty although `app.log` exists. This is exactly what we want.

## The same with the main .gitignore

If you like all rules in one place, ignore the **content** (`/*`), not the folder:

```bash
mkdir -p tmp
touch tmp/.gitkeep
printf 'tmp/*\n!tmp/.gitkeep\n' > .gitignore
echo "x" > tmp/cache.bin
git add .
git status -s
```

```text
A  .gitignore
A  tmp/.gitkeep
```

**Trap:** with `tmp/` (no star) the exception does not work. Git does not look inside an ignored folder at all.

```bash
git rm -q --cached tmp/.gitkeep
printf 'tmp/\n!tmp/.gitkeep\n' > .gitignore
git check-ignore -v tmp/.gitkeep
```

```text
.gitignore:1:tmp/    tmp/.gitkeep
```

## Test it like a colleague

```bash
git restore --staged .
rm .gitignore
git clone -q . ../copy
ls -A ../copy ../copy/logs
```

```text
../copy:
.git
logs
uploads

../copy/logs:
.gitignore
```

## Which one when

| Situation | Choose |
|---|---|
| Folder will hold tracked files later | `.gitkeep` |
| Folder is for files made at run time | `.gitignore` inside it |
| Say what the folder is for | A short `README.md` inside it |
| Only your program needs it | Let the program create it: `mkdir -p logs`, or `fs.mkdirSync("logs", { recursive: true })` |

The last one is often the best. It also works in a container or a fresh server.

---

← [git clean: remove untracked files](03-git-clean.md) | [Section overview](README.md) · [Quick view](notes.md) | [Undoing changes](05-undoing-changes.md) →
