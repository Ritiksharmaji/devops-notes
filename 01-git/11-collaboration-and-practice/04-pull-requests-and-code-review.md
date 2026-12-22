# Pull requests and code review

> Part of **Collaboration and practice** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What is a pull request?

A **pull request** (PR; in GitLab **merge request**) says: "Please merge my branch into yours. Here is the change, let's talk about it." It is a feature of the website, not of Git. It has a description, the commits, the diff, comments, test results, and a merge button.

Reviews find bugs, but that is only half. They also **spread knowledge**: two people now know this code.

## What a pull request shows

It shows what your branch changed **since it left main**: the three-dot diff. You can see the same before you open it:

```bash
git init -q shop && cd shop
printf 'export function total(items) {\n  return items.reduce((s, i) => s + i.price, 0);\n}\n' > cart.js
git add . && git commit -qm "Add total"
git switch -q -c fix/quantity
printf 'export function total(items) {\n  return items.reduce((s, i) => s + i.price * i.qty, 0);\n}\n' > cart.js
git commit -qam "Count the quantity in the total"
git switch -q main && echo "docs" > README.md && git add . && git commit -qm "Add readme"
git switch -q fix/quantity

git log --oneline main..HEAD
git diff --stat main...HEAD
git diff --check main...HEAD && echo "no whitespace problems"
```

```text
74f279e (HEAD -> fix/quantity) Count the quantity in the total
 cart.js | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
no whitespace problems
```

`README.md` is not in the list, because it came to `main` later.

## Open a good one

1. **Review yourself first.** Read the diff like a stranger. Remove debug lines and accidental files.
2. **Keep it small.** A few hundred changed lines at most. Split big work: first the refactoring, then the feature.
3. **Write the description** for someone who doesn't know the topic:

```text
Title:  Count the quantity in the cart total

What    The total ignored item.qty.
Why     Customers with 3 pens paid for 1. Fixes #142.
How     Multiply price by quantity in total().
Test    npm test -- cart; or add 3 pens to the cart, total is 30.
Risk    Only the cart. Invoices use another function.
```

`Fixes #142` (also `Closes`, `Resolves`) links the issue. GitHub closes it when the pull request is merged into the **default branch**.

4. Not ready? Open it as a **draft**. It can't be merged, and code owners are not asked yet.
5. Add screenshots for changes in the UI.

With the GitHub CLI:

```bash
# no-run  (needs a GitHub account)
gh pr create --draft --fill
gh pr checks --watch
gh pr ready
gh pr review 43 --approve
gh pr merge 43 --squash --delete-branch
```

A file `.github/pull_request_template.md` puts your headings into every new pull request.

## Review someone's code

Look in this order. The first points matter most:

| Question | Example |
|---|---|
| Does it solve the right problem? | Read the issue first |
| Is it correct? | Empty list, null, two users at once, time zones |
| Is it safe? | Input checked, no secrets, access rights, SQL parameters |
| Are there tests that would **fail without** the change? | |
| Can others understand it in a year? | Names, size of functions |
| Does it fit the rest of the code? | |
| Style | Leave it to the formatter |

Try it when reading is not enough: `gh pr checkout 43`, or a [worktree](../07-history-and-debugging/README.md), so your own work stays open.

End with one of three: **Comment**, **Approve**, or **Request changes**.

**How to write comments:** talk about the code, not the person. Say why. Ask when you aren't sure. Mark small wishes as optional.

| Not so good | Better |
|---|---|
| "This is wrong." | "If `items` is empty, this returns `undefined`. Should it be 0?" |
| "Why didn't you use a map?" | "A `Map` would avoid the second loop here. What do you think?" |
| "Rename this." | "nit: `count` would be clearer than `c`." |

"nit" means a detail that shouldn't block the merge. In GitHub, a ` ```suggestion ` block in a comment lets the author accept your change with one click. And say it when something is good.

## When you get a review

- Answer every comment: changed, or why not.
- During the review, push **new commits** instead of rewriting, so the reviewer sees what is new. Squash at the end.
- Long discussion? Talk for five minutes, then write the result in the pull request.
- It is about the code. Not about you.

## The three merge buttons

| Button | Result on `main` | Good when |
|---|---|---|
| **Create a merge commit** | All commits plus a merge commit (`--no-ff`) | The single commits are clean and useful |
| **Squash and merge** | One new commit | One PR = one change. Popular default |
| **Rebase and merge** | All commits, copied, in a straight line | Clean commits, no merge commits wanted |

Rebase and merge on GitHub always creates **new hashes**. So after both "squash" and "rebase", don't continue on the old branch. Many teams allow only one button in the settings.

**Auto-merge** merges by itself once all rules are met. A **merge queue** tests each pull request together with the ones before it, for repositories with very many merges.

## Update a branch that is behind

```bash
git rebase -q main
git log --oneline --graph
git diff --stat main...HEAD
```

```text
* 49726e8 (HEAD -> fix/quantity) Count the quantity in the total
* 04b8a33 (main) Add readme
* 0917a0b Add total
 cart.js | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

Then `git push --force-with-lease`. The **Update branch** button on GitHub does it on the server, with a merge or a rebase; run `git pull` afterwards.

## Take back a merged pull request

GitHub has a **Revert** button on merged pull requests; it opens a new pull request with the opposite change. By hand: `git revert <commit>` for a squash, `git revert -m 1 <merge>` for a merge commit.

## Common mistakes

- 2,000 lines and "please review quickly". Nobody can. You get "LGTM" and bugs.
- Letting reviews wait for days. A team rule such as "first answer within one working day" helps.
- Approving without reading.
- Fixing five other things "while I'm here". Open a second pull request.

---

← [Branching strategies](03-branching-strategies.md) | [Section overview](README.md) · [Quick view](notes.md) | [Protected branches](05-protected-branches.md) →
