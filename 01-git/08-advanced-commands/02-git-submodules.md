# Git submodules

> Part of **Advanced commands** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is and why it exists

A **submodule** is a Git repository placed inside another Git repository. The outer one (the **parent** or superproject) does not store the inner files. It stores only two things:

1. The **URL** and folder of the inner repository, in a file called `.gitmodules`.
2. The **exact commit** of the inner repository to use.

```text
shop (parent repo)                 ui-lib (its own repo)
 ├─ index.html                      A---B---C   main
 ├─ .gitmodules   (URL + path)          ^
 └─ libs/ui  ── "use commit B" ─────────┘
```

Use it when a separate project must be used **at a fixed version**, and it has its own history, its own team or its own access rules. If the library is on npm, Maven or another package registry, use the package manager instead: it is simpler.

## Set up a practice "server"

Two bare repositories play the role of GitHub: one library and one app.

```bash
git init -q --bare server-ui.git
git init -q --bare server-shop.git

git clone -q server-ui.git ui 2>/dev/null
cd ui
echo "button v1" > button.css
git add . && git commit -qm "Add button"
git push -q origin main
cd ..

git clone -q server-shop.git shop 2>/dev/null
cd shop
echo "shop" > index.html
git add . && git commit -qm "Add home page"
git push -q origin main
```

## Add a submodule

```bash
git -c protocol.file.allow=always submodule add ../server-ui.git libs/ui
git status --short
cat .gitmodules
```

```text
Cloning into '/path/to/shop/libs/ui'...
done.
A  .gitmodules
A  libs/ui
[submodule "libs/ui"]
	path = libs/ui
	url = ../server-ui.git
```

**Why `-c protocol.file.allow=always`?** Since a security fix in 2022 (Git 2.38.1), Git does not clone submodules from a **local path** by default. Without the option you get:

```text
fatal: transport 'file' not allowed
```

A submodule URL comes from a file in the repository, so a bad repository could have pointed it at private folders on your disk. We trust our own practice folder, so we allow it **for one command**. Don't set it globally. With normal `https://` or SSH URLs you never need it:

```bash
# no-run  (needs network)
git submodule add https://github.com/yourname/ui-lib.git libs/ui
```

Commit it like any other change:

```bash
git commit -qm "Add ui library as submodule"
git push -q origin main
git ls-tree HEAD libs/
git submodule status
```

```text
160000 commit 814a…	libs/ui
 814a… libs/ui (heads/main)
```

Mode `160000` and the word `commit` show that `libs/ui` is not a folder for the parent. It is a **pointer to a commit**, called a gitlink.

## Clone a project that has submodules

A normal clone gives you an **empty** folder. This surprises everybody once.

```bash
cd ..
git clone -q server-shop.git shop-asha
cd shop-asha
ls libs/ui | wc -l | tr -d ' '
git submodule status
```

```text
0
-814a… libs/ui
```

The `-` at the start means "not initialised yet". Fill it:

```bash
git -c protocol.file.allow=always submodule update --init --recursive
cat libs/ui/button.css
git -C libs/ui status | head -1
```

```text
Submodule 'libs/ui' (/path/to/server-ui.git) registered for path 'libs/ui'
Cloning into '/path/to/shop-asha/libs/ui'...
done.
Submodule path 'libs/ui': checked out '814a…'
button v1
HEAD detached at 814a…
```

- `--init` copies the URL from `.gitmodules` into your own `.git/config`.
- `--recursive` also handles submodules inside submodules.
- In one step: `git clone --recurse-submodules <url>`.

Note **"HEAD detached"**: the submodule is on a commit, not on a branch. That is correct, because the parent asked for one exact commit.

## Update to a newer version of the library

The library gets a new commit:

```bash
cd ../ui
echo "button v2" > button.css
git commit -qam "Restyle button"
git push -q origin main
```

Nothing changes in the shop until **you** decide to move the pointer:

```bash
cd ../shop
git -c protocol.file.allow=always submodule update --remote libs/ui
git diff --submodule=log
git commit -qam "Update ui library"
git push -q origin main
```

```text
   814a…..0a3b…  main       -> origin/main
Submodule path 'libs/ui': checked out '0a3b…'
Submodule libs/ui 814a…..0a3b…:
  > Restyle button
```

`--remote` fetches and checks out the newest commit of the library's tracked branch. The parent commit then records the new pointer, so everybody gets the same version.

Your teammate pulls. `git pull` alone moves only the pointer, so the submodule files must be updated too:

```bash
cd ../shop-asha
git pull -q
git submodule status
git -c protocol.file.allow=always submodule update --init --recursive
cat libs/ui/button.css
```

```text
+814a… libs/ui (heads/main)
Submodule path 'libs/ui': checked out '0a3b…'
button v2
```

The `+` means "the checked-out commit is not the one that the parent wants". To avoid the extra step, use `git pull --recurse-submodules`, or turn it on for most commands with `git config --global submodule.recurse true` (it does not cover `git clone`).

Practising with local paths? A pull that has to fetch **new submodule commits** can stop with the same `transport 'file' not allowed` message. Run it as `git -c protocol.file.allow=always pull`. With a normal `https://` or SSH address you don't need this.

## Change code inside a submodule

Order matters: **library first, parent second**.

```bash
cd libs/ui
git switch -q main                 # leave the detached HEAD first
git pull -q
echo "input v1" > input.css
git add . && git commit -qm "Add input style"
git push -q origin main
cd ../..
git add libs/ui
git commit -qm "Use ui library with input style"
git push -q --recurse-submodules=check origin main
git log --oneline -1
```

```text
ee27… Use ui library with input style
```

`--recurse-submodules=check` refuses the parent push if the submodule commit is not on its server. Without that check, others get an error such as `not our ref`, because the parent points to a commit that exists only on your laptop.

## Remove a submodule

```bash
git rm -q libs/ui
git commit -qm "Remove ui submodule"
rm -rf .git/modules/libs/ui
git config --remove-section submodule.libs/ui || true
git status --short | wc -l | tr -d ' '
```

```text
0
```

`git rm` removes the folder and its entry in `.gitmodules`. The other two lines clean up your local copy of the library's history.

## Command summary

| Command | What it does |
|---|---|
| `git submodule add <url> <path>` | Add a library |
| `git clone --recurse-submodules <url>` | Clone the parent and fill the submodules |
| `git submodule update --init --recursive` | Check out the commits that the parent wants |
| `git submodule update --remote <path>` | Move to the newest library commit |
| `git submodule status` | `-` not initialised, `+` different commit |
| `git submodule foreach '<cmd>'` | Run a command in each submodule |
| `git submodule sync` | Use a changed URL from `.gitmodules` |

## Common mistakes

- **Cloning without `--recurse-submodules`**, then getting "file not found" in the build. In CI, turn on the submodule option of the checkout step.
- **Committing on a detached HEAD** in the submodule. The next `submodule update` moves away from your work. Run `git switch main` first. If it already happened, `git reflog` inside the submodule shows the commit.
- **Pushing the parent before the library.**
- **`git add .` after an unplanned submodule change.** You move the version for everybody. Look for `libs/ui` in `git status`.
- **Private submodules in CI.** The token for the parent often has no access to the second repository.

---

← [Git aliases](01-git-aliases.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git subtree](03-git-subtree.md) →
