# Other tools and CI/CD — quick view

## Topics at a glance

| # | Topic | In one line |
|---|---|---|
| 1 | [Bitbucket](01-bitbucket.md) | Atlassian's Git host; strong with Jira; SSH keys or API tokens |
| 2 | [Mercurial](02-mercurial.md) | Distributed like Git, simpler, no staging area |
| 3 | [Git vs SVN](03-git-vs-svn.md) | Local commits vs commits straight to one server |
| 4 | [Jenkins](04-jenkins-with-git.md) | Own server; credentials by ID; pipeline in a `Jenkinsfile` |
| 5 | [GitLab CI/CD](05-gitlab-ci-cd.md) | `.gitlab-ci.yml`; runners take jobs; prefer the Docker executor |
| 6 | [Gitea](06-gitea.md) | A small private GitHub |
| 7 | [Deploying with Git](07-deploying-with-git.md) | Push to a remote that builds and runs the app |
| 8 | [GitHub with Claude](08-github-with-claude.md) | Chat reads files; Claude Code and `@claude` change them |
| 9 | [GitHub Actions](09-github-actions.md) | Workflows in `.github/workflows/` |

## The CI/CD idea

```text
 push --> webhook/event --> runner: checkout --> build --> test --> deploy (only main)
                                                    |
                              red = stop, and the pull request can't be merged
```

## CI tools side by side

| | GitHub Actions | GitLab CI/CD | Jenkins | Bitbucket Pipelines |
|---|---|---|---|---|
| File | `.github/workflows/*.yml` | `.gitlab-ci.yml` | `Jenkinsfile` | `bitbucket-pipelines.yml` |
| Machine | Runner | Runner + executor | Agent | Container per step |
| Secrets | Actions secrets | CI/CD variables | Credentials | Secured variables |
| You host it? | Optional | Optional | Always | Optional |

## Version control side by side

| | Git | Mercurial | SVN |
|---|---|---|---|
| Type | Distributed | Distributed | Centralized |
| Staging area | Yes | No | No |
| Commit offline | Yes | Yes | No |
| Version name | Hash | Hash + local number | `r1042` |
| Branch | Pointer | Named branch or bookmark | Folder copy |
| Download only | `git fetch` | `hg pull` | – |
| Undo local edits | `git restore` | `hg revert` | `svn revert` |

## Cheat sheet

```bash
# no-run  (templates)
git ls-remote git@github.com:yourname/app.git      # does the login work?

git clone --mirror git@old.example.com:app.git     # move a repo: all branches and tags
git -C app.git push --mirror git@new.example.com:app.git

ssh-keygen -t ed25519 -C "jenkins@ci" -f jenkins_key

sudo gitlab-runner register --non-interactive --url "https://gitlab.com/" \
  --token "$RUNNER_TOKEN" --executor docker --docker-image alpine:3.22

heroku create my-app
git push heroku main
heroku logs --tail
heroku rollback
```

## Which one when

| Situation | Take |
|---|---|
| Code on GitHub / GitLab / Bitbucket | The CI of that host |
| Special machines, closed network, many old jobs | Jenkins |
| GitLab runner: shell or Docker? | Docker; shell only for simple trusted jobs |
| Files for a **later job** | Artifact |
| Downloads for the **next run** | Cache |
| Static site | GitHub Pages or another static host |
| Private Git host for a small team | Gitea |
| Huge binary files, locks, rights per folder | SVN can still fit |

## Traps to remember

- Bitbucket **app passwords** are replaced by API tokens.
- `hg pull` = `git fetch`. `svn revert` ≠ `git revert`.
- `push --mirror` deletes what exists only in the target.
- Jenkins: the private key goes into Jenkins, the **public** key to the Git host. Don't switch host key checking off.
- GitLab runner tokens start with `glrt-`; `--registration-token` is the old way.
- A stuck GitLab job usually has a **tag** that no runner has.
- Heroku has **no free plan**. A dyno's disk is lost at each restart.
- `git push heroku feature:main` deploys another branch.
- In workflows, pass outside text through `env`, never directly into `run`.
- Old image or `latest` in CI: name a version.

### One line to remember

**Every CI/CD tool does the same thing: a Git push starts a clean machine that builds, tests and deploys what is written in one file of the repo.**

## Practice questions

**1. Why does a CI job need a checkout, and why is there none in many Jenkinsfiles?**

<details><summary>Answer</summary>

The machine starts empty. GitHub Actions needs `actions/checkout`. A declarative Jenkins pipeline from Git does the checkout by itself, and so does a GitLab job.

</details>

**2. What is the difference between the shell and the Docker executor in GitLab?**

<details><summary>Answer</summary>

Shell runs commands directly on the runner machine, with the tools installed there and files left from old jobs. Docker runs each job in a new container from an image: clean, isolated, any version. Docker is the better default.

</details>

**3. The GitLab job `test` can't find the program that `build` made. Why?**

<details><summary>Answer</summary>

The jobs run in different containers. `build` must save the program as an **artifact**. A cache is not reliable for this.

</details>

**4. Jenkins says `Host key verification failed`. What is the correct fix?**

<details><summary>Answer</summary>

Give Jenkins the server's host key: a `known_hosts` file, "Manually provided keys", or "Accept first connection". Don't choose "No verification", because then a fake server is not noticed.

</details>

**5. Name three differences between Git and SVN.**

<details><summary>Answer</summary>

Git is distributed, SVN centralized. A Git commit is local, an SVN commit goes to the server. Git branches are pointers, SVN branches are folder copies. SVN can also check out one folder, lock files, and give rights per folder.

</details>

**6. A colleague follows an old guide: free Heroku plan, `runtime.txt`, `runserver` in the Procfile. What do you change?**

<details><summary>Answer</summary>

There is no free plan (Eco or Basic). Use a `.python-version` file and `gunicorn` as the web process. Add a `release` line for migrations.

</details>

**7. Why is `run: echo "${{ github.event.issue.title }}"` dangerous?**

<details><summary>Answer</summary>

The title is put into the script before the shell starts. Somebody can write a title that contains commands. Put it in `env:` and use `"$TITLE"`.

</details>

**8. Who can start Claude with `@claude` in a public repo?**

<details><summary>Answer</summary>

By default only people with write access. That matters, because issues and comments come from strangers, and each run costs money and can change code.

</details>
