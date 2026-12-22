# The forking workflow and your first open source pull request

> Part of **Collaboration and practice** (GeeksforGeeks Git tutorial). Notes are in my own words.

## Why a fork?

You found a bug in a public project, but strangers can't push to it. So you work in **your own copy** and offer the change. The owner looks at it and decides. That is how nearly all open source projects on GitHub work.

```text
  octo/shop (upstream)  <------ pull request ------  asha/shop (origin, your fork)
        |                                                    ^
        | git fetch upstream                                 | git push origin fix/...
        v                                                    |
        +------------------>  your computer  ----------------+
```

You **pull from upstream** and **push to origin**. What a fork is, and how to make one: [Git fork](../05-branching-and-merging/README.md).

## Find something to do

- Best: a project **you use**, with a problem you had yourself.
- Issues with the labels `good first issue` or `help wanted`. On GitHub, `github.com/<owner>/<repo>/contribute` lists them.
- Documentation: a wrong command, a missing step, a dead link. Small, useful and quickly accepted.

Before you write code:

1. Read `CONTRIBUTING.md`, `README.md` and the code of conduct.
2. Is the project alive? Look at the date of the last merged pull requests.
3. Is someone already on it? Search issues **and** open pull requests.
4. For anything bigger than a small fix, **ask first** in the issue. Nobody likes to refuse finished work.

## Step by step

Two local bare repositories play the GitHub side. First the original project and your fork:

```bash
git init -q seed && cd seed
printf '# Shop\n\nInstal with npm ci.\n' > README.md
git add . && git commit -qm "First version"
cd ..
git clone -q --bare seed upstream.git
git clone -q --bare upstream.git fork.git          # = the Fork button
```

**1. Clone your fork and add upstream**

```bash
git clone -q fork.git shop && cd shop
git remote add upstream ../upstream.git
git fetch -q upstream
git branch -r
```

```text
  origin/HEAD -> origin/main
  origin/main
  upstream/HEAD -> upstream/main
  upstream/main
```

**2. Make a branch from upstream's main**

```bash
git switch --no-track -c fix/readme-typo upstream/main
```

```text
Switched to a new branch 'fix/readme-typo'
```

Never work on `main` of your fork. Keep it as a clean copy.

**3. Make the change, and only this change**

```bash
sed -i.bak 's/Instal /Install /' README.md && rm README.md.bak
git diff --word-diff
git commit -qam "Fix typo in the install step"
```

```text
diff --git a/README.md b/README.md
index 0cd3115..80f16b1 100644
--- a/README.md
+++ b/README.md
@@ -1,3 +1,3 @@
# Shop

[-Instal-]{+Install+} with npm ci.
```

Run the project's tests and linter. Follow **their** style, not yours. Some projects want a signed-off commit (`git commit -s`), which says you have the right to give this code.

**4. Is upstream newer now? Then rebase**

```bash
cd ../seed && echo "MIT License" > LICENSE && git add . && git commit -qm "Add license"
git push -q ../upstream.git main
cd ../shop
git fetch -q upstream
git rebase -q upstream/main
git log --oneline
```

```text
c0974cc (HEAD -> fix/readme-typo) Fix typo in the install step
c1fe326 (upstream/main, upstream/HEAD) Add license
a4e7dc2 (origin/main, origin/HEAD, main) First version
```

**5. Push to your fork**

```bash
git push -u origin fix/readme-typo
```

```text
To /home/asha/work/fork.git
 * [new branch]      fix/readme-typo -> fix/readme-typo
branch 'fix/readme-typo' set up to track 'origin/fix/readme-typo'.
```

On GitHub this message also has a link to open the pull request.

**6. Open the pull request**

On the website: **Compare & pull request**. Check that the base is `octo/shop: main` and the compare side is `asha/shop: fix/readme-typo`. Or:

```bash
# no-run  (needs a GitHub account)
gh pr create --repo octo/shop --base main \
  --title "Fix typo in the install step" \
  --body "Changes 'Instal' to 'Install' in the README. Fixes #42."
```

Leave **Allow edits by maintainers** on, so they can make small corrections on your branch.

**7. Answer the review**

Push more commits to the **same branch**. The pull request updates itself; don't open a new one. If they ask for one clean commit, squash and push again:

```bash
echo "Needs Node 22 or newer." >> README.md
git commit -qa --fixup HEAD
GIT_SEQUENCE_EDITOR=true git rebase -q -i --autosquash upstream/main
git push --force-with-lease 2>&1 | tail -1
git log --oneline upstream/main..
```

```text
 + c0974cc...34852d9 fix/readme-typo -> fix/readme-typo (forced update)
34852d9 (HEAD -> fix/readme-typo, origin/fix/readme-typo) Fix typo in the install step
```

**8. After the merge: clean up and sync**

We play the maintainer with a squash merge:

```bash
cd ../seed && git fetch -q ../fork.git fix/readme-typo
git merge -q --squash FETCH_HEAD >/dev/null && git commit -qm "Fix typo in the install step (#43)"
git push -q ../upstream.git main

cd ../shop
git switch -q main
git fetch -q upstream
git merge -q --ff-only upstream/main
git push -q origin main
git push -q origin --delete fix/readme-typo
git branch -D fix/readme-typo
git log --oneline
```

```text
Deleted branch fix/readme-typo (was 34852d9).
ea3968d (HEAD -> main, upstream/main, upstream/HEAD, origin/main, origin/HEAD) Fix typo in the install step (#43)
c1fe326 Add license
a4e7dc2 First version
```

`-D` is needed because after a squash merge Git doesn't see your commit in `main`.

On GitHub, **Sync fork** does the fetch, merge and push for the server side. With the CLI: `gh repo sync asha/shop -b main`.

## A good first pull request

| Do | Don't |
|---|---|
| One topic, small diff | Fix, reformat and rename all at once |
| Say **what** and **why**, link the issue | "Update README" with no text |
| Add a test for a bug fix | "Works for me" |
| Be polite and patient; people do this in their free time | Ask for a review every day |
| Accept a "no" with thanks | Argue about style |

Understand every line you send, also if an AI tool helped you write it. Many projects have rules about such code; read them.

## Pull request from a fork: special points

- **CI may wait.** For first-time contributors a maintainer often must approve the workflow run.
- **Secrets are not given** to workflows that run for pull requests from forks (`pull_request` event). A failing deploy step is then not your fault.
- For maintainers: be very careful with the event `pull_request_target`. It runs with access to secrets, so never use it to check out and run a stranger's code.

To try someone's pull request on your computer: `gh pr checkout 43`, or without `gh`: `git fetch upstream pull/43/head:pr-43`.

## Common mistakes

- Working on the fork's `main`. Then the next sync conflicts, and all later pull requests contain old commits.
- Cloning the original instead of the fork. Rename the remote and add your fork; nothing is lost.
- A pull request with 40 changed files because the editor reformatted them.
- Merging `main` into the branch many times. A rebase keeps the diff clean, if the project has no other rule.

---

← [Collaboration in Git](01-collaboration-in-git.md) | [Section overview](README.md) · [Quick view](notes.md) | [Branching strategies](03-branching-strategies.md) →
