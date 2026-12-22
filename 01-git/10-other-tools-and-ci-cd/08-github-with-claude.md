# GitHub with Claude

> Part of **Other tools and CI/CD** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is

**Claude** is an AI model from Anthropic. The tutorial lists two pages about connecting it with GitHub. There are several ways, and they do different things:

| Way | Where it runs | What it can do |
|---|---|---|
| **GitHub in a Claude chat or project** | claude.ai | Reads files of a chosen branch, to answer questions |
| **Claude Code** | Your terminal, editor or the desktop app | Reads and changes your local repo, runs commands, commits, opens pull requests |
| **Claude Code GitHub Action** | Your GitHub Actions runners | Answers `@claude` in issues and pull requests, or runs on events |
| **Code Review** | Anthropic's servers | Reviews pull requests alone (Team and Enterprise plans) |

These products change fast. The current docs are at `code.claude.com/docs`.

## 1. Files in a chat

In a chat: **+ → Add from GitHub**, then choose a repo or paste its address. In a project, add files to the project knowledge and press **Sync** after changes.

It takes only file names and content of **one branch**. Commits, pull requests and issues are not included. For a private repo, the Claude GitHub App needs access.

## 2. Claude Code on your machine

Claude Code works in your local clone, with the `git` you already have. With the GitHub CLI (`gh`) installed and logged in, it can also work with pull requests and issues.

```bash
# no-run  (needs an account)
gh auth login
cd my-project
claude
```

Then ask in normal words: "Why does the login test fail?", "Commit this with a clear message", "Open a pull request". It asks for permission before it changes files or runs commands, depending on your settings.

Good habits:

- Start with a clean `git status` and an own branch. Then `git diff` shows exactly what it changed, and you can throw it away.
- Put project rules (how to test, code style) in a **`CLAUDE.md`** file in the root of the repo.

## 3. @claude in issues and pull requests

The quick way, from inside Claude Code in your repo:

```text
/install-github-app
```

You must be **admin** of the repo. It installs the **Claude GitHub App**, saves a key as a repository secret, and prepares a pull request with the workflow file. After you merge it, write a comment such as `@claude fix the failing date test`.

The workflow, in short:

```yaml
# file: .github/workflows/claude.yml
name: Claude Code
on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]

jobs:
  claude:
    if: contains(github.event.comment.body, '@claude')
    runs-on: ubuntu-latest
    timeout-minutes: 20
    permissions:
      contents: write
      pull-requests: write
      issues: write
      id-token: write
      actions: read
    steps:
      - uses: actions/checkout@v6
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

- By default only people with **write access** can start it.
- With a Claude subscription, use `claude_code_oauth_token` in place of the API key. `claude setup-token` creates that token.
- If you add a `prompt:`, it runs without a mention, for example on a schedule.
- It costs twice: GitHub Actions minutes, and API tokens or your subscription's usage. `timeout-minutes` and `--max-turns` in `claude_args` set limits.

## 4. Reviews

`/code-review` in Claude Code reviews your branch before you push. The managed **Code Review** comments on pull requests by itself; an owner of the Claude organization turns it on. A review with no findings does not prove that the code is right. A person still decides.

## Safety

- The GitHub App asks for wide rights (code, issues, pull requests, workflows). Install it **only for the repos you choose**.
- Keys belong in **GitHub Secrets**, never in the workflow file.
- Text in issues and pull requests comes from strangers. It can contain hidden orders for an AI tool ("prompt injection"). Keep the write-access rule, give few permissions, and protect `main` with a required review.
- Read every change before you merge it. You are responsible for the code, not the tool.
- Don't give any AI tool production secrets or customer data that it doesn't need.

## Common mistakes

- Thinking the chat integration can push code. It only reads files.
- `@claude` gets no answer: app not installed, secret missing, workflow file not yet on the default branch, or the person has no write access.
- Vague requests. "Fix the 500 error in `POST /orders` when the cart is empty, and add a test" works better than "fix bugs".

---

← [Deploying with Git](07-deploying-with-git.md) | [Section overview](README.md) · [Quick view](notes.md) | [GitHub Actions (my addition)](09-github-actions.md) →

---

← [Deploying with Git](07-deploying-with-git.md) | [Section overview](README.md) · [Quick view](notes.md) | [GitHub Actions (my addition)](09-github-actions.md) →
