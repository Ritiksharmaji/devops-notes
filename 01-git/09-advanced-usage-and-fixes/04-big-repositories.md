# Handling big repositories

> Part of **Advanced usage and fixes** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is and why it exists

A repository can be big in three ways, and each has its own answer:

| Big because of | You notice | Answer |
|---|---|---|
| **Long history** | Clone takes minutes | Partial clone, shallow clone |
| **Many files** (monorepo) | `git status` and the editor are slow | Sparse checkout |
| **Large files** (video, models, PSD) | Every clone downloads gigabytes | Git LFS |

## Practice server

```bash
git init -q seed && cd seed
mkdir -p web api docs
for i in 1 2 3 4 5 6; do
  head -c 100000 /dev/urandom > web/banner.png
  echo "route $i" >> api/routes.txt
  echo "page $i" >> docs/guide.md
  echo "shop" > README.md
  git add . && git commit -qm "Release $i"
done
cd ..
git clone -q --bare seed server.git
git --git-dir=server.git config uploadpack.allowFilter true   # GitHub and GitLab already allow it
url="file://$PWD/server.git"
```

`file://` matters in this exercise. With a plain local path, Git copies the files and ignores `--depth` and `--filter`.

## Partial clone: all commits, files when needed

```bash
git clone -q "$url" full
git clone -q --filter=blob:none "$url" partial
du -sh full/.git partial/.git
git -C partial log --oneline | wc -l | tr -d ' '
git -C partial rev-list --objects --all --missing=print | grep -c '^?'
```

```text
708K	full/.git
232K	partial/.git
6
15
```

- All 6 commits are there, so `log`, `merge` and new branches work normally.
- The old file versions are missing. Git downloads one when a command needs it, for example `git show HEAD~3:web/banner.png`.
- **This is the best choice for daily work** on a big repository.

| Filter | Leaves out | For |
|---|---|---|
| `--filter=blob:none` | Old file contents | Developers |
| `--filter=blob:limit=1m` | Only files bigger than 1 MB | A few big files |
| `--filter=tree:0` | Old folders and files | CI builds, then delete the clone |

Commands such as `git blame` need many old versions, so they are slow the first time and need the network. New Git versions have `git backfill` to download the missing files in big groups.

## Shallow clone: only the newest commits

```bash
git clone -q --depth 1 "$url" shallow
cd shallow
git log --oneline
git fetch -q --deepen 2 && git log --oneline | wc -l | tr -d ' '
git fetch -q --unshallow && git log --oneline | wc -l | tr -d ' '
cd ..
```

```text
f18d… Release 6
3
6
```

- Good for **CI**: build once and throw away. GitHub's `actions/checkout` uses depth 1 by default.
- Bad for daily work: `git log`, `blame`, `describe` and finding a merge base give wrong or no answers, because the history is cut.
- `--depth` also means **one branch only**. Add `--no-single-branch` for the others.

### One branch only

```bash
git clone -q --single-branch --branch main "$url" one-branch
git -C one-branch config remote.origin.fetch
```

```text
+refs/heads/main:refs/remotes/origin/main
```

This gives the full history of one branch. It helps only when other branches have a lot of extra data.

## Sparse checkout: only some folders on disk

You work on the API, and the monorepo has 200 folders.

```bash
git clone -q --filter=blob:none --sparse "$url" mono
cd mono
ls
git sparse-checkout set api docs
ls
git sparse-checkout list
```

```text
README.md
api
docs
README.md
api
docs
```

- `--sparse` starts with only the files in the top folder.
- `set` replaces the list, `add` adds folders, and `disable` brings everything back.
- Together with `--filter=blob:none`, the content of `web` is **not even downloaded**.
- Commits still contain the whole project. The hidden folders are not deleted.

```bash
git sparse-checkout disable
ls
cd ..
```

```text
api
docs
README.md
web
```

## Git LFS: large files outside the history

**Git LFS** (Large File Storage) is an extension. Git stores a small text **pointer**, and the real file is on a separate LFS server. A clone downloads only the versions that you check out.

```bash
# no-run  (needs git-lfs and a server that supports it)
brew install git-lfs             # Ubuntu: sudo apt install git-lfs
git lfs install                  # once per user

git lfs track "*.psd"            # writes a rule to .gitattributes
git add .gitattributes design.psd
git commit -m "Add design file"
git push origin main
git lfs ls-files
```

The pointer looks like this:

```text
version https://git-lfs.github.com/spec/v1
oid sha256:4d7a…
size 73400320
```

- **Track before you add.** `git lfs track` does not change files that are already committed. For those, `git lfs migrate import --include="*.psd"` rewrites the history, with all the warnings from [Changing history](../08-advanced-commands/README.md).
- LFS has storage and download limits on hosting plans. Check yours.
- Everybody, and CI, needs LFS installed. Otherwise they see the small pointer text instead of the image.

On GitHub, a normal file above 50 MiB gives a warning, and one above **100 MiB is refused**. Files that are not source code are often better in object storage such as S3, in a package registry, or attached to a release.

## Keep it fast: git maintenance

```bash
# no-run  (changes your user config and adds a background job)
git maintenance start            # run in the repository, once
git maintenance stop
```

`start` registers the repository and lets the system scheduler do small jobs: fetch objects in advance every hour, and pack loose objects every day. You can run the clean-up by hand too:

```bash
cd full
git maintenance run --task=commit-graph --task=loose-objects --task=incremental-repack
ls .git/objects/info
```

```text
commit-graphs
```

The **commit-graph** file makes `git log --graph` and similar commands faster.

Settings for many files:

| Setting | Effect |
|---|---|
| `git config core.fsmonitor true` | A small background program watches the files, so `git status` does not check each one (macOS, Windows; Linux only in recent versions) |
| `git config core.untrackedCache true` | Remembers which folders have no new files |
| `git config feature.manyFiles true` | Turns on several options for repositories with many files |

`scalar clone <url>`, which comes with Git, does most of this for you: partial clone, sparse checkout, background maintenance and these settings.

## Which one when

```text
CI job, used once                     -> shallow clone (--depth 1)
Developer, long history               -> partial clone (--filter=blob:none)
Developer, monorepo, few folders      -> partial clone + sparse checkout
Large binary files that change        -> Git LFS
Large file committed by mistake       -> git filter-repo, then .gitignore
Everything together, very big         -> scalar clone
```

## Common mistakes

- **Shallow clone for daily work.** Use a partial clone.
- **Testing `--depth` with a local path** and seeing no difference. Use `file://`.
- **Committing first and turning on LFS later.** The big file stays in the history.
- **CI steps that need history** (`git describe`, changelog, "changed since main") with depth 1. Set `fetch-depth: 0`.
- **Splitting the repository into many as the first idea.** Try the options above before that.

---

← [Pack objects and storage](03-pack-objects-and-storage.md) | [Section overview](README.md) · [Quick view](notes.md) | [Common problems and fixes](05-common-problems-and-fixes.md) →
