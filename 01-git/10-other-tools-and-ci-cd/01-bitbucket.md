# Bitbucket

> Part of **Other tools and CI/CD** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is

**Bitbucket** is a Git hosting service from **Atlassian**, the company behind Jira. It does the same main job as GitHub: private and public repositories, pull requests, access rights and CI/CD. Companies choose it mostly because they already use **Jira**.

| | Bitbucket Cloud | Bitbucket Data Center |
|---|---|---|
| Runs | At Atlassian | On your own servers |
| For | Most teams | Companies with strict rules |

In the past Bitbucket also hosted Mercurial. That ended in 2020; now it is **Git only**.

## Words

```text
 Workspace  (your company or team)
   +-- Project  (a group of repos)
         +-- Repository
```

| Bitbucket | GitHub |
|---|---|
| Workspace | Organization |
| Project | No exact match |
| Pull request | Pull request |
| Branch permissions / restrictions | Protected branches, rulesets |
| Pipelines (`bitbucket-pipelines.yml`) | Actions (`.github/workflows/`) |
| Jira issues | GitHub Issues |
| Repository access key | Deploy key |

## GitHub or Bitbucket?

| | Bitbucket | GitHub |
|---|---|---|
| Strong at | Jira links: branch, commit and deployment show in the issue | Open source, community, ready-made actions |
| Free plan | Up to 5 users per workspace | Not limited by the number of people |
| CI/CD | Pipelines | Actions |
| Finding public projects | Weak | Very strong |

Prices change, so look at the plans page before you decide for a team.

## Work with it

### 1. Log in with a key or a token

| Way | How |
|---|---|
| **SSH key** (recommended by Atlassian) | Add the public key in your personal settings. Address: `git@bitbucket.org:workspace/repo.git` |
| **API token** with scopes | HTTPS. It takes the place of the password |
| **Access token** | Belongs to one repo, project or workspace. Good for CI |

Your account password does not work for Git, and the older **app passwords** have been replaced by API tokens (Atlassian planned the final switch-off for summer 2026). Many tutorials still show app passwords.

For Git over HTTPS an API token needs the scopes `read:repository:bitbucket`, and `write:repository:bitbucket` to push. The user name is your Bitbucket user name, or the fixed word `x-bitbucket-api-token-auth`.

### 2. Create or connect a repository

In Bitbucket: **Create → Repository**. For an existing project, create it **without** a README, then:

```bash
# no-run  (needs an account)
git remote add origin git@bitbucket.org:myworkspace/shop.git
git push -u origin main
```

For a new project, clone it and start:

```bash
# no-run  (needs an account)
git clone git@bitbucket.org:myworkspace/shop.git
```

### 3. Daily work

The Git commands are the same everywhere. A local bare repo plays Bitbucket here:

```bash
git init -q --bare bitbucket.git
git clone -q bitbucket.git shop 2>/dev/null && cd shop
echo "tea" > items.txt && git add . && git commit -qm "Start" && git push -q origin main

git switch -q -c feature/SHOP-12-add-coffee
echo "coffee" >> items.txt
git commit -qam "SHOP-12 Add coffee"
git push -u origin HEAD 2>&1 | tail -2
```

```text
 * [new branch]      HEAD -> feature/SHOP-12-add-coffee
branch 'feature/SHOP-12-add-coffee' set up to track 'origin/feature/SHOP-12-add-coffee'.
```

`SHOP-12` is a **Jira issue key**. When Jira and Bitbucket are connected, the branch and commit appear in that issue. Then open a pull request on the website, get a review, and merge.

## A small pipeline

Turn on Pipelines in the repository settings, and add this file to the root of the repo:

```yaml
# file: bitbucket-pipelines.yml
image: node:24-alpine

pipelines:
  default:                 # every push to a branch without its own rule
    - step:
        name: Test
        caches:
          - node
        script:
          - npm ci
          - npm test
  branches:
    main:
      - step:
          name: Test
          caches:
            - node
          script:
            - npm ci
            - npm test
      - step:
          name: Deploy
          deployment: production
          trigger: manual
          script:
            - ./deploy.sh
```

Each step runs in a new container of the `image`. Put secrets into **repository variables** and mark them as secured.

## Move a repo to another host

`--mirror` copies all branches and tags. This works between any two hosts:

```bash
cd ..
git init -q --bare github.git                  # the empty new home
git clone -q --mirror bitbucket.git move.git
git -C move.git push -q --mirror ../github.git
git -C github.git branch
```

```text
  feature/SHOP-12-add-coffee
* main
```

Pull requests, issues and pipelines are **not** part of Git, so they don't move this way. Use the import tool of the new host.

Warning: `push --mirror` makes the target exactly equal. It **deletes** branches that exist only there. Use it only for an empty repo.

## Common mistakes

- Trying to log in with an app password from an old tutorial.
- Writing the Jira key wrong (`shop12`). It must look like `SHOP-12`.
- Creating the repo with a README and then pushing an existing project: rejected.

---

[Section overview](README.md) · [Quick view](notes.md) | [Mercurial, and Git vs Mercurial](02-mercurial.md) →

---

[Section overview](README.md) · [Quick view](notes.md) | [Mercurial, and Git vs Mercurial](02-mercurial.md) →
