# Git vs GitHub

> Part of **Introduction to Git** (GeeksforGeeks Git tutorial). Notes are in my own words.

## The short answer

**Git** is a tool on your computer that records versions. **GitHub** is an online service that stores Git repositories and adds teamwork around them. Git works without GitHub. GitHub makes no sense without Git.

```text
 your computer                      github.com
 +----------------------+           +-------------------------------+
 | Git                  |  push ->  | your repo (stored with Git)   |
 | commits, branches    |  <- fetch | + pull requests, issues,      |
 |                      |           |   Actions, access rights      |
 +----------------------+           +-------------------------------+
```

## Comparison

| | Git | GitHub |
|---|---|---|
| What | A version control program | A hosting website and service |
| Since | 2005, started by Linus Torvalds | 2008; owned by Microsoft since 2018 |
| Runs | On your machine | In the cloud (companies can host GitHub Enterprise Server) |
| Internet needed | No | Yes |
| Account needed | No | Yes, to push |
| Price | Free, open source | Free plan, and paid plans |
| Interface | Command line, and many GUI programs | Web page, `gh` command, desktop and mobile apps |
| Gives you | Commit, branch, merge, history | Pull requests, issues, reviews, CI/CD, releases, pages |
| Alternatives | Mercurial, SVN | GitLab, Bitbucket, Gitea, Azure Repos |

## Which one does it?

| Feature | Git | GitHub |
|---|---|---|
| Commit, branch, merge, rebase, tag | Yes | Some also as buttons |
| **Pull request** | No | Yes (GitLab says **merge request**) |
| **Fork** | No, but a clone is close | Yes: a copy under your account |
| Issues, project boards | No | Yes |
| Protected branches | No | Yes: rules on the server |
| CI/CD | No, only local hooks | GitHub Actions |
| Who may read or write | No | Yes |
| Release with files to download | Only tags | Yes |

So "I made a pull request in Git" is not quite right. You push a **branch** with Git, then open the pull request on **GitHub**.

## Git needs no GitHub

A folder is enough to share code:

```bash
git init -q --bare team.git            # plays the role of GitHub
git clone -q team.git asha 2>/dev/null
cd asha
echo "hello" > hi.txt && git add . && git commit -qm "Say hello"
git push -q origin main
git remote -v
```

```text
origin	/home/asha/work/team.git (fetch)
origin	/home/asha/work/team.git (push)
```

Moving to GitHub later only changes the address of the remote. The history stays the same:

```bash
git remote set-url origin git@github.com:yourname/team.git
git remote get-url origin
git log --format=%s
```

```text
git@github.com:yourname/team.git
Say hello
```

## The names on a commit

Your commits carry the name and email from your **Git config**, not from your GitHub login. GitHub connects a commit to your profile by the **email**. If the email is not in your GitHub account, the commit shows without your profile picture and doesn't count in your graph.

GitHub can give you a private address (`…@users.noreply.github.com`) in **Settings → Emails**, so your real one stays out of public history.

## Login to GitHub

Passwords for Git over HTTPS stopped working in 2021. Use one of these:

| Way | Remote address | Notes |
|---|---|---|
| **SSH key** | `git@github.com:yourname/app.git` | Set up once: see [Installation and setup](../02-installation-and-setup/README.md) |
| **Browser login** | `https://github.com/yourname/app.git` | Git Credential Manager or `gh auth login` saves a token |
| **Personal access token** | `https://…` | Typed in place of the password; prefer fine-grained tokens with an end date |

## GitHub, GitLab or Bitbucket?

| | GitHub | GitLab | Bitbucket |
|---|---|---|---|
| Known for | Open source, the biggest community | One tool from code to deployment | Works closely with Jira |
| CI/CD | GitHub Actions | GitLab CI/CD | Pipelines |
| Host it yourself | Enterprise Server (paid) | Yes, there is a free edition | Data Center (paid) |

More in [Other tools and CI/CD](../10-other-tools-and-ci-cd/README.md).

## Common mistakes

- "I committed, but it is not on GitHub." Run `git push`.
- Two copies of a file on the GitHub page and on your disk: an edit on the website is a commit on the server. `git pull` before you continue.
- Creating the GitHub repo **with** a README when you already have local commits. Then the first push is rejected. Create it empty.
- Thinking a private repo is a safe place for passwords. Every person and tool with access can read them.

---

← [README.md and Markdown](06-readme-and-markdown.md) | [Section overview](README.md) · [Quick view](notes.md)

---

← [README.md and Markdown](06-readme-and-markdown.md) | [Section overview](README.md) · [Quick view](notes.md)
