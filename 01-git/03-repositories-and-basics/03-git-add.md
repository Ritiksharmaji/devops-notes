# git add and all its types

> Part of **Repositories and basic commands** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it does

`git add` copies the current content of files into the **staging area**. It chooses what goes into the next commit. It does not create a commit.

It works for three kinds of change: a **new** file, a **modified** file and a **deleted** file.

## Practice repo

Four files, then one change of each kind.

```bash
git init -q shop
cd shop
mkdir src
echo "home" > index.html
echo "old" > old.txt
echo "one" > src/app.js
echo "*.log" > .gitignore
git add .
git commit -q -m "Start"

echo "home v2" > index.html      # modified, in the root
rm old.txt                       # deleted
echo "two" > src/app.js          # modified, in src/
echo "new" > src/new.js          # new
echo "x" > .editorconfig         # new, name starts with a dot
echo "debug" > debug.log         # ignored
git status --short
```

```text
 M index.html
 D old.txt
 M src/app.js
?? .editorconfig
?? src/new.js
```

## Add by name

The safest habit: you know exactly what goes in.

```bash
git add index.html               # one file
git add src/app.js src/new.js    # several files
git status --short
```

```text
M  index.html
 D old.txt
M  src/app.js
A  src/new.js
?? .editorconfig
```

The letters moved to the left column: those files are staged. Take them out again for the next tests:

```bash
git restore --staged .
```

You can also give a folder (`git add src/`) or a pattern. Put the pattern in quotes, so that **Git** expands it and also searches sub-folders:

```bash
git add '*.js'
git status --short
git restore --staged .
```

```text
 M index.html
 D old.txt
M  src/app.js
A  src/new.js
?? .editorconfig
```

## git add . / -A / -u / *

These four are often mixed up. The dry run flag `-n` shows what each would do.

```bash
echo "== git add ."
git add -n .
echo "== git add -A"
git add -n -A
echo "== git add -u"
git add -n -u
```

```text
== git add .
add 'index.html'
remove 'old.txt'
add 'src/app.js'
add '.editorconfig'
add 'src/new.js'
== git add -A
add 'index.html'
remove 'old.txt'
add 'src/app.js'
add '.editorconfig'
add 'src/new.js'
== git add -u
add 'index.html'
remove 'old.txt'
add 'src/app.js'
```

In the **top folder**, `.` and `-A` do the same. `-u` leaves out the new files. The difference shows inside a sub-folder:

```bash
cd src
echo "== git add . (in src)"
git add -n .
echo "== git add -A (in src)"
git add -n -A
cd ..
```

```text
== git add . (in src)
add 'src/app.js'
add 'src/new.js'
== git add -A (in src)
add 'index.html'
remove 'old.txt'
add 'src/app.js'
add '.editorconfig'
add 'src/new.js'
```

`.` means "this folder and below". `-A` with no path means **the whole repository**, wherever you stand.

And the star:

```bash
git add * || true
git status --short
git restore --staged .
```

```text
The following paths are ignored by one of your .gitignore files:
debug.log
hint: Use -f if you really want to add them.
hint: Disable this message with "git config set advice.addIgnoredFile false"
M  index.html
 D old.txt
M  src/app.js
A  src/new.js
?? .editorconfig
```

`*` is expanded by the **shell**, before Git runs. So Git received the names `debug.log index.html src`:

- `debug.log` is ignored, and naming an ignored file is an error. The other names were still staged, but the command failed.
- `old.txt` no longer exists, so the shell can't list it: **the deletion is missed**.
- `.editorconfig` is skipped, because `*` does not match names that start with a dot (the default in bash and zsh).

Don't use `git add *`. Use `.` or `-A`.

| Command | New | Modified | Deleted | Area |
|---|---|---|---|---|
| `git add <file>` | Yes | Yes | Yes | What you name |
| `git add .` | Yes | Yes | Yes | Current folder and below |
| `git add -A` (`--all`) | Yes | Yes | Yes | Whole repo |
| `git add -u` (`--update`) | **No** | Yes | Yes | Whole repo |
| `git add *` | Not dotfiles | Yes | **No** at the top level | Names the shell finds |
| `git commit -a` | **No** | Yes | Yes | Whole repo, and commits at once |

Old articles say that `git add .` ignores deletions. That was true before **Git 2.0** (2014), not now.

## git add -p: stage part of a file

You fixed a bug and also changed some text in the same file. Two topics should be two commits. **`-p`** (`--patch`) shows each block of changes, a **hunk**, and asks.

```bash
git add -A
git commit -q -m "Update pages"
printf 'line %s\n' 1 2 3 4 5 6 7 8 9 10 11 12 > notes.txt
git add notes.txt
git commit -q -m "Add notes"
printf 'line %s\n' 1 FIX 3 4 5 6 7 8 9 10 TEXT 12 > notes.txt

printf 'y\nn\n' | git add -p notes.txt
```

```text
diff --git a/notes.txt b/notes.txt
index 624b..af64… 100644
--- a/notes.txt
+++ b/notes.txt
@@ -1,5 +1,5 @@
 line 1
-line 2
+line FIX
 line 3
 line 4
 line 5
(1/2) Stage this hunk [y,n,q,a,d,k,K,j,J,g,/,e,p,P,?]? @@ -8,5 +8,5 @@ line 7
 line 8
 line 9
 line 10
-line 11
+line TEXT
 line 12
(2/2) Stage this hunk [y,n,q,a,d,K,J,g,/,e,p,P,?]?
```

Normally you type the answers. Here `printf` typed `y` for the first hunk and `n` for the second.

```bash
git status --short
git diff --staged | grep '^+line'
git commit -q -m "Fix line 2"
git diff | grep '^+line'
```

```text
MM notes.txt
+line FIX
+line TEXT
```

Only the fix was committed. The text change is still waiting in the file.

| Key | Meaning |
|---|---|
| `y` / `n` | Stage this hunk / skip it |
| `s` | Split it into smaller hunks |
| `e` | Edit the hunk by hand |
| `a` / `d` | Stage / skip this and all the rest **of this file** |
| `q` | Quit; keep what you already staged |
| `?` | Help |

`git add -p` is also a good self-review. You read every line before it goes in. A file that is untracked does not appear in it: use `git add -N` first.

## Less common options

| Option | Use |
|---|---|
| `-n` (`--dry-run`) | Show only, stage nothing |
| `-v` | Print each file added |
| `-i` | Interactive menu. `-p` is one entry of it |
| `-e` | Open the diff in the editor and stage what you leave in it |
| `-f` | Add a file although it is ignored |
| `-N` (`--intent-to-add`) | Register a new file with no content, so `git diff` and `-p` see it |
| `--chmod=+x run.sh` | Mark as executable, also from Windows |
| `--renormalize` | Stage tracked files again with the current line-ending rules |
| `--sparse` | Allow adding files outside a sparse checkout |

```bash
echo "echo hi" > run.sh
git add -N run.sh
git status --short run.sh
git diff --stat run.sh
git add --chmod=+x run.sh
git ls-files --stage run.sh
```

```text
 A run.sh
 run.sh | 1 +
 1 file changed, 1 insertion(+)
100755 8b2f… 0    run.sh
```

Mode `100755` means executable; a normal file is `100644`.

## Take it back

```bash
git restore --staged run.sh
git status --short
```

```text
 M notes.txt
?? run.sh
```

The file itself is not touched. The older form, `git reset run.sh`, does the same. In a brand-new repo with no commit yet, use `git rm --cached <file>`.

## Which one when

| Situation | Use |
|---|---|
| Everything you did belongs to one commit | `git status`, then `git add -A` |
| Only edits to known files, ignore stray new ones | `git add -u` |
| Mixed work | `git add <files>` or `git add -p` |

## Common mistakes

- `git add .` without a look at `git status`. This is how `.env` files leak.
- Editing after `git add`: the new edit is not staged.
- `git add` on an empty folder does nothing. Git tracks files only.

---

← [States of a file](02-states-of-a-file.md) | [Section overview](README.md) · [Quick view](notes.md) | [Staging area and the index](04-staging-area-and-index.md) →
