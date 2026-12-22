# Collaboration in Git

> Part of **Collaboration and practice** (GeeksforGeeks Git tutorial). Notes are in my own words.

## The idea

In Git everybody has a **complete repository** on their own computer. You work and commit alone, even offline. Collaboration means **exchanging commits**, normally through one shared repository (GitHub, GitLab, Bitbucket, or your own server).

```text
              shared repository (origin)
               ^   |           ^   |
          push |   | fetch     |   | push / fetch
               |   v           |   v
             Asha's clone    Ravi's clone
```

Nobody sees your commits until you push. You don't see theirs until you fetch.

## Three ways to work together

| Model | Who can push to the main repository? | Typical |
|---|---|---|
| **Alone** | Only you; the server is backup and second computer | Personal projects |
| **Shared repository** | Every team member, on branches | Companies |
| **Fork and pull request** | Only the maintainers | Open source |

## Give people access

On GitHub: **Settings → Collaborators** in a personal repository. The person gets an invitation and must accept it. In an **organization** you make teams and give each repository a role:

| Role | Can |
|---|---|
| Read | See, clone, open issues and pull requests |
| Triage | Also manage issues and pull requests |
| Write | Also push, and merge pull requests |
| Maintain | Also manage the repository, without the dangerous settings |
| Admin | Everything |

Give the smallest role that is enough. And give each person their **own** account: a shared login makes `blame` and every audit useless.

## A day in a team

Let's play it with a local server and two people:

```bash
git init -q --bare server.git
git clone -q server.git asha 2>/dev/null; git clone -q server.git ravi 2>/dev/null
git -C ravi config user.name "Ravi Nair"; git -C ravi config user.email ravi@example.com

cd asha
echo "# Shop" > README.md && git add . && git commit -qm "Start project"
git push -q -u origin main
cd ../ravi && git pull -q && git log --oneline
```

```text
eacb2de (HEAD -> main, origin/main, origin/HEAD) Start project
```

**1. Start from the newest main, on a new branch:**

```bash
cd ../asha
git fetch -q
git switch -q --no-track -c feature/cart origin/main
echo "cart" > cart.txt && git add . && git commit -qm "Add cart"
git push -q -u origin feature/cart
```

**2. Meanwhile Ravi's work gets into main:**

```bash
cd ../ravi
echo "Run: npm start" >> README.md && git commit -qam "Explain how to start"
git push -q
```

**3. Asha refreshes her branch before the review:**

```bash
cd ../asha
git fetch -q
git log --oneline HEAD..origin/main
git rebase -q origin/main
git push --force-with-lease 2>&1 | tail -1
git log --oneline --graph
```

```text
7ff52ba (origin/main, origin/HEAD) Explain how to start
 + 847ce39...6f7b6e1 feature/cart -> feature/cart (forced update)
* 6f7b6e1 (HEAD -> feature/cart, origin/feature/cart) Add cart
* 7ff52ba (origin/main, origin/HEAD) Explain how to start
* eacb2de (main) Start project
```

**4. Pull request, review, merge.** Here the merge is done by hand:

```bash
git switch -q main && git pull -q --ff-only
git merge -q --no-ff feature/cart -m "Merge feature/cart"
git push -q
git push -q origin --delete feature/cart && git branch -d feature/cart
```

```text
Deleted branch feature/cart (was 6f7b6e1).
```

**5. Everybody updates:**

```bash
cd ../ravi && git pull -q --prune && git log --oneline --graph
```

```text
*   624d251 (HEAD -> main, origin/main, origin/HEAD) Merge feature/cart
|\
| * 6f7b6e1 Add cart
|/
* 7ff52ba Explain how to start
* eacb2de Start project
```

## When a push is rejected

Two people push to the same branch. The second one gets this:

```bash
echo "a" > a.txt && git add . && git commit -qm "Ravi: add a" && git push -q
cd ../asha
echo "b" > b.txt && git add . && git commit -qm "Asha: add b"
git push || true
```

```text
To /home/asha/work/server.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to '/home/asha/work/server.git'
```

It is not an error in your work. The server has a commit you don't have. Get it, put yours on top, push again:

```bash
git pull -q --rebase
git push -q
git log --oneline -3
```

```text
2952a65 (HEAD -> main, origin/main, origin/HEAD) Asha: add b
27df4d0 Ravi: add a
624d251 Merge feature/cart
```

**Never answer this message with `--force`.** You would delete Ravi's commit from the server.

## Tools around Git

| Tool | For |
|---|---|
| **Issues / Boards** | What should be done, by whom |
| **Pull request** (GitLab: **merge request**) | Discuss and review a branch before the merge |
| **Checks (CI)** | Tests run by themselves for each push |
| **CODEOWNERS** | Who must review which folder |
| **CONTRIBUTING.md, README.md** | How to start, which rules apply |
| **Issue and PR templates** | Nobody forgets the important facts |
| **Releases and tags** | What was delivered, and when |

GitHub, GitLab and Bitbucket all have these; only names and prices differ.

## Good habits

- **Small** branches and pull requests. Push at least once a day.
- **One topic per commit**, with a message that explains *why*.
- `git fetch` before you start and before you ask for a review.
- Put rules into **tools** (formatter, linter, CI), not into arguments.
- Never commit secrets. Use `.gitignore`, `.env.example` and secret scanning.
- Same line endings for everyone: a `.gitattributes` file with `* text=auto`.

Several authors on one commit? Add a line at the end of the message, after an empty line. GitHub shows both people:

```text
Add discount rules

Co-authored-by: Ravi Nair <ravi@example.com>
```

## Common mistakes

- Everyone commits directly to `main`. One bad push stops the whole team.
- Working for two weeks without pushing. No backup, no review, big conflicts.
- Rebasing a branch that a colleague also uses, without telling them.

---

[Section overview](README.md) · [Quick view](notes.md) | [The forking workflow and your first open source pull request](02-forking-workflow-and-first-pull-request.md) →
