# Git subtree

> Part of **Advanced commands** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is and why it exists

**`git subtree`** copies another repository **into a folder** of yours and commits the files as normal files. It can later pull new versions, and even send your changes back.

It solves the same problem as [submodules](02-git-submodules.md), but the people who clone your project need to know nothing. There is no `.gitmodules`, no empty folder and no extra command.

```text
submodule:  parent stores a POINTER to a commit of the library
subtree:    parent stores the library's FILES
```

`git subtree` is a script that is shipped in Git's `contrib` area. Most Git packages include it. If you see `git: 'subtree' is not a git command`, install your system's extra package (for example `git-subtree` on Fedora).

## Practice setup

```bash
git init -q --bare server-ui.git
git clone -q server-ui.git ui 2>/dev/null
cd ui
echo "button v1" > button.css
git add . && git commit -qm "Add button"
echo "/* colours */" > theme.css
git add . && git commit -qm "Add theme"
git push -q origin main
cd ..

git init -q shop && cd shop
echo "shop" > index.html
git add . && git commit -qm "Add home page"
```

## Add the library

Give the other repository a short remote name, then add it under a folder, called the **prefix**.

```bash
git remote add ui ../server-ui.git
git subtree add --prefix=libs/ui ui main --squash
ls libs/ui
git log --oneline --graph
```

```text
git fetch ui main
From ../server-ui
 * branch            main       -> FETCH_HEAD
 * [new branch]      main       -> ui/main
Added dir 'libs/ui'
button.css
theme.css
*   d624… Merge commit 'abd1…' as 'libs/ui'
|\  
| * abd1… Squashed 'libs/ui/' content from commit f692…
* 7578… Add home page
```

Two rules:

- The folder must **not exist yet**.
- The working tree must be clean, or you get `fatal: working tree has modifications.  Cannot add.`

### What --squash does

| | With `--squash` | Without |
|---|---|---|
| History added to yours | **One** commit per add or pull | **Every** commit of the library |
| Your log | Stays short | Library commits are mixed in |
| Good when | You only use the library (usual case) | You want its full history and `blame` |

Choose one way and use it every time for that folder. Mixing the two causes confusing merges.

## Pull a newer version

```bash
cd ../ui
echo "button v2" > button.css
git commit -qam "Restyle button"
git push -q origin main

cd ../shop
git subtree pull --prefix=libs/ui ui main --squash -m "Update ui library"
cat libs/ui/button.css
```

```text
Merge made by the 'ort' strategy.
 libs/ui/button.css | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
button v2
```

If you had changed the same lines yourself, this would be an ordinary merge conflict, solved in the ordinary way.

## Send a change back to the library

Because the files are normal files, you edit and commit them with everything else:

```bash
echo "input v1" > libs/ui/input.css
echo "uses input" >> index.html
git add . && git commit -qm "Add input style and use it"
git subtree push --prefix=libs/ui ui add-input 2>&1 | tail -1
git --git-dir=../server-ui.git log --oneline --stat -1 add-input
```

```text
* [new branch]      2e07… -> add-input
2e07… Add input style and use it
 input.css | 1 +
 1 file changed, 1 insertion(+)
```

Git went through the history, kept only the changes under `libs/ui`, removed the prefix from the paths, and pushed the result as branch `add-input`. The change to `index.html` stayed private. Now open a pull request in the library's repository.

On a big repository this can be slow, because it reads the whole history.

## Turn a folder into its own repository

`git subtree split` does the same filtering, but only creates a local branch. It is a safe way to take one folder out of a monorepo **with its history**; nothing in your project is changed.

```bash
mkdir api && echo "GET /cart" > api/routes.txt
git add . && git commit -qm "Add api routes"
echo "POST /cart" >> api/routes.txt
git commit -qam "Allow adding to cart"

git subtree split --prefix=api -b api-only 2>/dev/null
git log --oneline api-only
git ls-tree --name-only api-only

git init -q ../api-repo
git -C ../api-repo pull -q ../shop api-only
ls ../api-repo
```

```text
e505…
e505… Allow adding to cart
f9d9… Add api routes
routes.txt
routes.txt
```

## Submodule or subtree?

| | Submodule | Subtree |
|---|---|---|
| Parent stores | A pointer (URL + commit) | The files |
| `git clone` is enough | No, needs `--recurse-submodules` | **Yes** |
| Size of the parent | Stays small | Grows with the library |
| Which version is used? | Very clear: one commit id | Written in the merge commit message |
| Work offline, or if the library is deleted | Only if already fetched | **Always** |
| Send changes back | **Easy**: it is a real repository | Possible, slower |
| Private library with other access rules | **Possible** | No, everyone with the parent sees the code |
| What the team must learn | Several new commands | Only the person who updates it |

Simple rule:

```text
Is it published as a package?                  -> use the package manager
Copy that changes rarely, team wants no fuss?  -> subtree
Separate project, exact version, many commits? -> submodule
```

## Common mistakes

- **Forgetting `--prefix`.** Every subtree command needs it, with the same path each time.
- **Forgetting `--squash` on one pull** after using it before.
- **Squashing or rebasing the subtree merge commit away.** `git subtree` finds its place through lines such as `git-subtree-dir:` in those commit messages. Merge that pull request with a real merge commit.
- **One commit that changes many folders with a message only about your app.** The library receives that same message in `subtree push`. Make separate commits for library changes.

---

← [Git submodules](02-git-submodules.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git tags and releases](04-git-tags-and-releases.md) →
