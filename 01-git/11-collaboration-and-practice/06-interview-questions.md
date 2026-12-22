# Git interview questions (my addition)

> Part of **Collaboration and practice** (GeeksforGeeks Git tutorial). Notes are in my own words.

40 questions over all sections. Say your answer aloud first, then open it. A good answer has three parts: **what it is, why it exists, and one example from your own work.**

## Basics and setup

<details><summary>1. What is Git, and why is it called distributed?</summary>

Git is a version control system: it saves snapshots of a project and who changed what and why. **Distributed** means every clone has the full history. So you can commit, branch and search offline, and every clone is also a backup. In older central systems such as SVN, the history lives on the server.

</details>

<details><summary>2. What is the difference between Git and GitHub?</summary>

Git is the tool on your computer. GitHub is a website that hosts Git repositories and adds pull requests, issues, access rights and CI. Git works without GitHub; GitLab and Bitbucket are alternatives.

</details>

<details><summary>3. Does Git store differences or snapshots?</summary>

**Snapshots.** Each commit points to a tree with the state of all files. A file that did not change is not stored again; the same blob is reused. Git calculates diffs when you ask. Inside pack files it compresses similar objects as deltas, but that is only storage.

</details>

<details><summary>4. Which types of objects does Git have?</summary>

**Blob** (content of a file), **tree** (a folder: names, modes, hashes), **commit** (tree, parents, author, message) and **tag** (an annotated tag). Each is named by the hash of its content, so any change gives a new name.

</details>

<details><summary>5. Which settings do you make on a new computer?</summary>

`user.name` and `user.email` at least, because every commit stores them. Then `init.defaultBranch main`, an editor, and login by SSH key or a credential helper. Useful extras: `pull.rebase` or `pull.ff only`, `fetch.prune true`, `rerere.enabled true`. Config has three levels, and the closest one wins: local, global, system.

</details>

<details><summary>6. How do you log in to GitHub from the command line?</summary>

Not with the account password; GitHub stopped accepting it for Git in 2021. Use an **SSH key**, a **personal access token** over HTTPS (best a fine-grained one with an end date), or `gh auth login`, which sets it up for you.

</details>

## Daily work

<details><summary>7. Name the areas a change goes through.</summary>

Working tree, then **index** (staging area) with `git add`, then the local repository with `git commit`, then the remote with `git push`. The index lets you choose exactly what goes into the next commit.

</details>

<details><summary>8. A file is in `.gitignore` but still shows up as modified. Why?</summary>

It is already **tracked**. `.gitignore` works only for untracked files. Run `git rm --cached file` and commit; the file stays on your disk. If it held a secret, it is still in the history: change the secret.

</details>

<details><summary>9. What is the difference between `git add .`, `git add -A` and `git add -u`?</summary>

`-A` stages everything in the whole repository: new, changed and deleted. `.` does the same for the current folder and below. `-u` stages changed and deleted files, but **no new** ones. `git add -p` lets you choose single parts.

</details>

<details><summary>10. What makes a good commit?</summary>

One logical change that works alone. A short title in the imperative ("Add login check"), an empty line, then **why**. Small commits make review, `revert`, `blame` and `bisect` useful.

</details>

<details><summary>11. What does `git commit --amend` do, and when is it dangerous?</summary>

It replaces the last commit with a new one that includes the staged changes and a new message. The hash changes. If the commit was already pushed to a shared branch, others still have the old one, so use a new commit instead.

</details>

## Remotes

<details><summary>12. What is the difference between `git fetch` and `git pull`?</summary>

`fetch` downloads new commits and moves only `origin/…`. Your branches and files don't change. `pull` = `fetch` plus a merge or rebase into your current branch. `fetch` first and look, if you want no surprise.

</details>

<details><summary>13. What are `origin`, `origin/main` and an upstream branch?</summary>

`origin` is the default name of the remote you cloned from. `origin/main` is a remote-tracking branch: your local memory of the server's `main` at the last fetch or push. The **upstream** of a branch is the one `pull`, `push` and `status` compare with; `git push -u` sets it.

</details>

<details><summary>14. Your push is rejected as non-fast-forward. What do you do?</summary>

The server has commits you don't have. `git fetch`, look, then `git pull --rebase` (or merge), run the tests and push again. Not `--force`: it would delete the others' commits.

</details>

<details><summary>15. What is the difference between `--force` and `--force-with-lease`?</summary>

Both overwrite the server branch. `--force-with-lease` first checks that it is still where you last saw it, and refuses if someone pushed in between. Use it after rebasing **your own** branch.

</details>

<details><summary>16. What is a bare repository?</summary>

One without a working tree: only the content of `.git`. Servers use it, because nobody edits there, and a push can't clash with checked-out files. Made with `git init --bare`.

</details>

## Branching and merging

<details><summary>17. What is a branch technically?</summary>

A movable name for one commit. Committing moves it forward. Creating one writes a single reference, so it is instant and costs almost nothing.

</details>

<details><summary>18. What is HEAD, and what is a detached HEAD?</summary>

HEAD says where you are. Normally it points to a branch. In **detached HEAD** it points directly to a commit, for example after `git switch --detach v1.0`. New commits there belong to no branch; make one with `git switch -c name` to keep them.

</details>

<details><summary>19. Explain fast-forward and three-way merge.</summary>

If the current branch has no new commits, Git only moves its pointer: fast-forward. If both sides have commits, Git compares both tips with their merge base and creates a merge commit with two parents. `--no-ff` forces a merge commit, `--ff-only` forbids it.

</details>

<details><summary>20. How do you solve a merge conflict?</summary>

`git status` shows the files. In each, look at both sides (and the base with `zdiff3`), understand why both changed it, write the right result, remove the markers. Then test, `git add`, and `git merge --continue`. `git merge --abort` goes back.

</details>

<details><summary>21. Merge or rebase: when do you use which?</summary>

**Rebase** my own branch on the newest `main` to get a straight, clean history. **Merge** to bring finished work into shared branches, because it doesn't change existing commits. Never rebase commits others have built on.

</details>

<details><summary>22. What is an interactive rebase?</summary>

`git rebase -i main` shows my commits as a list. I can reorder, `reword`, `squash`, `fixup`, `edit` or `drop` them. I use it to turn WIP commits into a few clear ones before the review.

</details>

<details><summary>23. What is the difference between a squash merge and a normal merge?</summary>

A squash merge puts the whole branch on `main` as **one new commit with one parent**. History is short, but the single commits and the link to the branch are gone. A normal merge keeps all commits and adds a merge commit.

</details>

<details><summary>24. What is cherry-pick good for?</summary>

Copying single commits to another branch, mostly a bug fix from `main` to a release branch. The copy has a new hash; `-x` notes the original. For whole features, merge instead.

</details>

## Undo and rescue

<details><summary>25. Explain `git reset --soft`, `--mixed` and `--hard`.</summary>

All move the branch to another commit. `--soft` keeps index and files, so the changes are staged. `--mixed` (default) also resets the index; changes stay in the files. `--hard` resets the files too: **uncommitted work is lost**.

</details>

<details><summary>26. What is the difference between reset and revert?</summary>

`reset` moves the branch back and so removes commits from it: only for commits that are not shared. `revert` adds a new commit with the opposite change: safe for pushed branches.

</details>

<details><summary>27. How do you undo a commit that is already on the shared `main`?</summary>

`git revert <hash>` and push, best through a pull request. For a merge commit, `git revert -m 1 <hash>`. If the branch should come back later, revert the revert first.

</details>

<details><summary>28. You deleted a branch that was not merged. Can you get it back?</summary>

Yes. The commits still exist. The hash is in the message of `git branch -D` or in `git reflog`. Then `git branch name <hash>`. Entries for unreachable commits are kept 30 days by default.

</details>

<details><summary>29. What is `git stash`, and what are its traps?</summary>

It puts uncommitted changes aside and gives a clean tree; `git stash pop` brings them back. Traps: untracked files need `-u`, `pop` can conflict (then the stash is kept), and old stashes are forgotten. For more than a few hours, commit on a branch.

</details>

## History and advanced commands

<details><summary>30. A bug appeared somewhere in the last 300 commits. How do you find the commit?</summary>

`git bisect start <bad> <good>` and test the middle commit each time; about 9 tests are enough. With a script that returns 0 or 1, `git bisect run ./test.sh` does it alone. Exit code 125 skips a commit that can't be tested.

</details>

<details><summary>31. How do you find out who removed a function, and why?</summary>

`git log -S"functionName" -- path` lists the commits that added or removed the text. `git blame` can't help, since deleted lines are not in the file. Then `git show <hash>` and read the message or the pull request.

</details>

<details><summary>32. What is the difference between a lightweight and an annotated tag?</summary>

A lightweight tag is only a name for a commit. An **annotated** tag (`git tag -a`) is its own object with author, date and message, and can be signed. Use annotated tags for releases. Tags are not pushed by a normal push: `git push origin v1.0`.

</details>

<details><summary>33. What are Git hooks?</summary>

Scripts that Git runs at certain moments, for example `pre-commit` for the linter or `pre-push` for tests. They live in `.git/hooks` and are not cloned, so teams share them with `core.hooksPath` or a tool like Husky. They can be skipped with `--no-verify`, so real rules belong in CI or on the server.

</details>

<details><summary>34. Submodule or subtree?</summary>

A **submodule** stores only a link to an exact commit of another repository: clear separation, but everyone needs `git clone --recurse-submodules`. A **subtree** copies the other project into a folder: easy for users, more work to send changes back. Often a normal package (npm, Maven) is better than both.

</details>

<details><summary>35. A password was pushed to a public repository. What do you do, in which order?</summary>

1. **Change or revoke the password at once**; treat it as stolen. 2. Check the logs for misuse. 3. Remove it from the code; use environment variables or a secret manager. 4. If needed, clean the history with `git filter-repo`, force-push, and have everyone clone again. Copies in forks and caches can remain, so step 1 is the one that counts. 5. Turn on secret scanning with push protection.

</details>

<details><summary>36. The repository is huge and slow. What can you do?</summary>

Find the reason with `git count-objects -vH`. Clone less: `--filter=blob:none`, `--depth 1` for CI, `git sparse-checkout`. Put big files in **Git LFS**, remove old ones with `git filter-repo`. Run `git maintenance start`, and use `core.fsmonitor` for a slow `status`.

</details>

## Teamwork and CI/CD

<details><summary>37. Compare Git Flow, GitHub Flow and trunk-based development.</summary>

**GitHub Flow**: only `main` plus short branches with pull requests; good for most web projects. **Git Flow**: `main`, `develop`, release and hotfix branches; for planned versions. **Trunk-based**: everyone merges to `main` at least daily, unfinished work hides behind feature flags; needs strong tests.

</details>

<details><summary>38. What do you look at in a code review?</summary>

First: does it solve the right problem, is it correct in edge cases, is it safe? Then tests, readability and fit. Style is the formatter's job. I comment on the code, not the person, give reasons, and mark details as "nit".

</details>

<details><summary>39. How do you protect `main`?</summary>

A ruleset or branch protection: only through pull requests, at least one approval, required green checks, no force push, no deletion, and no bypass for admins. CODEOWNERS for sensitive folders. Client hooks are only a convenience.

</details>

<details><summary>40. How are Git and CI/CD connected?</summary>

A push or pull request triggers the pipeline, by webhook on Jenkins or built in on GitHub Actions and GitLab. It checks out exactly that commit, builds and tests it, and reports the result, which can block the merge. A merge to `main` or a tag then starts the deployment. The commit hash is a good image tag, because you always know what is running.

</details>

## Quick differences

| Pair | Short answer |
|---|---|
| fetch / pull | Download / download and join |
| merge / rebase | Joins histories / rewrites yours |
| reset / revert | Moves back / adds the opposite |
| restore / reset | Files / the branch |
| `HEAD~1` / `HEAD@{1}` | Parent / last position |
| clone / fork | To my computer / to my account on the server |
| `-d` / `-D` | Checks if merged / deletes anyway |
| `-S` / `-G` | Text added or removed / any changed line that matches |
| tag / branch | Stays / moves |

## Tips for the interview

- Draw the commits. Four circles and two names explain rebase better than ten sentences.
- Say what is **safe on shared branches**. That is what the interviewer wants to hear in most undo questions.
- Prepare one true story: a conflict you solved, a commit you rescued, a bug you found with bisect.
- Don't know an option? Say how you would find it: `git help <command>`.
- Practise the commands in the [hands-on lab](07-hands-on-lab.md).

---

← [Protected branches](05-protected-branches.md) | [Section overview](README.md) · [Quick view](notes.md) | [Hands-on lab: one feature, two people (my addition)](07-hands-on-lab.md) →
