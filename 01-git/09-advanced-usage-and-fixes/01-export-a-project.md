# Exporting a Git project

> Part of **Advanced usage and fixes** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is and why it exists

Sometimes you must give the project to somebody without giving them a clone: a zip for a client, source code for an audit, a folder for a server that has no Git.

Zipping the project folder by hand is a bad idea. The zip then contains `.git` (the **whole history**), `node_modules`, and maybe your `.env` file.

| Goal | Command | History inside? |
|---|---|---|
| Only the files of one version | **`git archive`** | No |
| The whole repository in one file, for offline use | **`git bundle`** | Yes |
| A full copy on a server | `git clone --mirror` | Yes |

## Setup

```bash
git init -q shop && cd shop
mkdir src tests
echo "home" > src/index.html
echo "test 1" > tests/home.test.js
echo "SECRET=example" > .env
echo ".env" > .gitignore
git add . && git commit -qm "Add home page"
git tag -a v1.0.0 -m "First release"
echo "cart" > src/cart.html
git add . && git commit -qm "Add cart"
```

## git archive

```bash
git archive --format=zip --prefix=shop-1.0.0/ -o ../shop-1.0.0.zip v1.0.0
unzip -Z1 ../shop-1.0.0.zip
```

```text
shop-1.0.0/
shop-1.0.0/.gitignore
shop-1.0.0/src/
shop-1.0.0/src/index.html
shop-1.0.0/tests/
shop-1.0.0/tests/home.test.js
```

- `v1.0.0` is what to export: a tag, a branch, a commit or `HEAD`. `cart.html` is newer than the tag, so it is not there.
- Only **committed** files are exported. So `.env`, `node_modules` and unsaved changes can't get in.
- `--prefix` puts everything in one folder. Don't forget the `/` at the end.
- The format comes from the file name too: `-o shop.tar.gz` works without `--format`.

### Only one folder

```bash
git archive -o ../src.tar.gz HEAD src
tar -tzf ../src.tar.gz
```

```text
src/
src/cart.html
src/index.html
```

### Straight into another folder

Useful in a deploy script. No archive file is written.

```bash
mkdir ../release
git archive HEAD | tar -x -C ../release
ls -A ../release
```

```text
.gitignore
src
tests
```

### Leave files out

The receiver does not need tests or `.gitignore`. Mark them with `export-ignore` in `.gitattributes`:

```bash
printf 'tests export-ignore\n.gitignore export-ignore\n.gitattributes export-ignore\n' > .gitattributes
git add .gitattributes && git commit -qm "Do not export tests"
git archive HEAD | tar -t
```

```text
src/
src/cart.html
src/index.html
```

The attributes are read from the exported commit, so commit the file first.

GitHub uses the same feature for its **Download ZIP** button and for "Source code (zip)" on a release page.

## Export the staged files

`git checkout-index` copies files from the **staging area**, before you commit them:

```bash
echo "coupons" > src/coupon.html
git add src/coupon.html
git checkout-index --all --prefix=../staged-copy/
ls ../staged-copy/src
```

```text
cart.html
coupon.html
index.html
```

The `/` at the end of the prefix is needed here as well.

## git bundle: the repository as one file

A **bundle** contains commits, branches and tags in a single file. Git can clone and fetch from it like from a server. Use it to move a project through a USB stick, or as a simple backup.

```bash
git bundle create ../shop.bundle --all 2>/dev/null
git bundle verify ../shop.bundle 2>&1 | tail -2
cd ..
git clone -q shop.bundle shop-offline
git -C shop-offline log --oneline
```

```text
The bundle records a complete history.
The bundle uses this hash algorithm: sha1
a3b1… Do not export tests
e312… Add cart
573b… Add home page
```

Later, send only the new commits:

```bash
cd shop
git commit -qm "Add coupons"
git bundle create ../update.bundle HEAD~1..main 2>/dev/null
cd ../shop-offline
git pull -q ../update.bundle main
git log --oneline -1
```

```text
64ab… Add coupons
```

The receiver must already have the commit before the range (`HEAD~1` here). `git bundle verify` tells you if something is missing.

## Common mistakes

- **Sending the zipped project folder.** `.git` shows every old version, including secrets that were "deleted".
- **Expecting submodules or Git LFS content in the archive.** Submodule folders are empty in `git archive`.
- **Forgetting the `/`** in `--prefix`. `--prefix=shop` gives names like `shopsrc/index.html`.
- **Expecting `git log` to work in an exported folder.** It has no history. Write the version in a file if the program must show it.
- **Using a bundle as the only backup** on the same disk.

---

[Section overview](README.md) · [Quick view](notes.md) | [Moving commits to a new branch](02-move-commits-to-a-new-branch.md) →
