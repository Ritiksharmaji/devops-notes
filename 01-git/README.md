# Git

Full Git notes in my own words, in the order of the [GeeksforGeeks Git tutorial](https://www.geeksforgeeks.org/git/git-tutorial/).

> **How far these are tested:** the local Git examples were run on Git 2.56 in throwaway folders, with a local bare repository playing the server. Steps that need an account or another tool (GitHub, GitLab, Jenkins, Heroku, Mercurial, SVN) were **not** run; most start with `# no-run`.

Short on time? Read [`notes.md`](notes.md), the whole of Git on one page.

## Sections

| # | Section | What you learn | Quick view |
|---|---|---|---|
| 01 | [Introduction to Git](01-introduction/README.md) | What version control is, how Git stores data, `.gitignore`, README files | [notes](01-introduction/notes.md) |
| 02 | [Installation and setup](02-installation-and-setup/README.md) | Install, first settings, SSH keys, the command line, your own server | [notes](02-installation-and-setup/notes.md) |
| 03 | [Repositories and basic commands](03-repositories-and-basics/README.md) | From an edited file to a commit | [notes](03-repositories-and-basics/notes.md) |
| 04 | [Remote repositories](04-remote-repositories/README.md) | Clone, fetch, pull, push | [notes](04-remote-repositories/notes.md) |
| 05 | [Branching and merging](05-branching-and-merging/README.md) | Branches, merge, conflicts, rebase, squash, forks | [notes](05-branching-and-merging/notes.md) |
| 06 | [Changes and undo](06-changes-and-undo/README.md) | Compare, move, clean, undo, stash | [notes](06-changes-and-undo/notes.md) |
| 07 | [History and debugging](07-history-and-debugging/README.md) | Search the history, find lost commits and bugs | [notes](07-history-and-debugging/notes.md) |
| 08 | [Advanced commands](08-advanced-commands/README.md) | Aliases, submodules, tags, hooks, patches, rewriting history | [notes](08-advanced-commands/notes.md) |
| 09 | [Advanced usage and fixes](09-advanced-usage-and-fixes/README.md) | Big repositories, common errors and how to fix them | [notes](09-advanced-usage-and-fixes/notes.md) |
| 10 | [Other tools and CI/CD](10-other-tools-and-ci-cd/README.md) | Bitbucket, SVN, Jenkins, GitLab CI, GitHub Actions | [notes](10-other-tools-and-ci-cd/notes.md) |
| 11 | [Collaboration and practice](11-collaboration-and-practice/README.md) | Pull requests, branching strategies, 40 questions, a hands-on lab | [notes](11-collaboration-and-practice/notes.md) |

## All topics

### 01. Introduction to Git

- [Version control systems](01-introduction/01-version-control-systems.md)
- [Introduction to Git](01-introduction/02-introduction-to-git.md)
- [Git features](01-introduction/03-git-features.md)
- [What is a Git repository?](01-introduction/04-git-repositories.md)
- [.gitignore](01-introduction/05-gitignore.md)
- [README.md and Markdown](01-introduction/06-readme-and-markdown.md)
- [Git vs GitHub](01-introduction/07-git-vs-github.md)

### 02. Installation and setup

- [Installing Git (and the npm question)](02-installation-and-setup/01-install-git.md)
- [First configuration, levels and line endings](02-installation-and-setup/02-first-configuration.md)
- [SSH keys and signed commits (my addition)](02-installation-and-setup/03-ssh-keys-and-signed-commits.md)
- [Using Git on the command line](02-installation-and-setup/04-git-on-the-command-line.md)
- [Git Bash on Windows](02-installation-and-setup/05-git-bash.md)
- [Your own Git server on Ubuntu](02-installation-and-setup/06-git-server-on-ubuntu.md)

### 03. Repositories and basic commands

- [Setting up a repository, `git init`](03-repositories-and-basics/01-setting-up-a-repository.md)
- [States of a file](03-repositories-and-basics/02-states-of-a-file.md)
- [`git add` and all its types](03-repositories-and-basics/03-git-add.md)
- [Staging area and the index](03-repositories-and-basics/04-staging-area-and-index.md)
- [`git commit`](03-repositories-and-basics/05-git-commit.md)
- [`git status`](03-repositories-and-basics/06-git-status.md)
- [Saving a file, from edit to commit](03-repositories-and-basics/07-save-a-file-from-edit-to-commit.md)

### 04. Remote repositories

- [`git remote`](04-remote-repositories/01-git-remote.md)
- [What `origin` and `origin/main` mean](04-remote-repositories/02-origin-and-origin-main.md)
- [`git clone`](04-remote-repositories/03-git-clone.md)
- [`git fetch` and `git pull`](04-remote-repositories/04-git-fetch-and-pull.md)
- [`git push`](04-remote-repositories/05-git-push.md)
- [Upstream branches and pushing a branch](04-remote-repositories/06-upstream-and-pushing-a-branch.md)

### 05. Branching and merging

- [What is a branch?](05-branching-and-merging/01-what-is-a-branch.md)
- [Creating and switching branches](05-branching-and-merging/02-create-and-switch-branches.md)
- [Pushing, renaming and deleting branches](05-branching-and-merging/03-push-rename-and-delete-branches.md)
- [Git merge](05-branching-and-merging/04-git-merge.md)
- [Merge conflicts, step by step](05-branching-and-merging/05-merge-conflicts.md)
- [Merge strategies](05-branching-and-merging/06-merge-strategies.md)
- [Git rebase](05-branching-and-merging/07-git-rebase.md)
- [Git squash](05-branching-and-merging/08-git-squash.md)
- [Cherry-pick (my addition)](05-branching-and-merging/09-cherry-pick.md)
- [Git fork](05-branching-and-merging/10-git-fork.md)

### 06. Changes and undo

- [`git diff`](06-changes-and-undo/01-git-diff.md)
- [Renaming and moving files](06-changes-and-undo/02-rename-and-move-files.md)
- [`git clean`, removing untracked files](06-changes-and-undo/03-git-clean.md)
- [Adding an empty directory](06-changes-and-undo/04-add-an-empty-directory.md)
- [Undoing changes: restore, reset, revert, amend](06-changes-and-undo/05-undoing-changes.md)
- [Undoing a commit, before and after a push](06-changes-and-undo/06-undo-a-commit.md)
- [`git stash` (my addition)](06-changes-and-undo/07-git-stash.md)

### 07. History and debugging

- [Git log](07-history-and-debugging/01-git-log.md)
- [Customizing the output of git log](07-history-and-debugging/02-customize-git-log.md)
- [Git show](07-history-and-debugging/03-git-show.md)
- [Refs and the reflog](07-history-and-debugging/04-refs-and-reflog.md)
- [Recovering lost commits](07-history-and-debugging/05-recovering-lost-commits.md)
- [Git blame](07-history-and-debugging/06-git-blame.md)
- [The working tree and the index in depth](07-history-and-debugging/07-working-tree-and-index.md)
- [Git worktree (my addition)](07-history-and-debugging/08-git-worktree.md)
- [Git bisect (my addition)](07-history-and-debugging/09-git-bisect.md)
- [Debugging Git itself](07-history-and-debugging/10-debugging-git.md)
- [Searching for errors with Git](07-history-and-debugging/11-searching-for-errors.md)

### 08. Advanced commands

- [Git aliases](08-advanced-commands/01-git-aliases.md)
- [Git submodules](08-advanced-commands/02-git-submodules.md)
- [Git subtree, and submodule vs subtree](08-advanced-commands/03-git-subtree.md)
- [Git tags and releases](08-advanced-commands/04-git-tags-and-releases.md)
- [Git hooks](08-advanced-commands/05-git-hooks.md)
- [Patches](08-advanced-commands/06-git-patches.md)
- [Git prune and gc](08-advanced-commands/07-git-prune-and-gc.md)
- [Changing history](08-advanced-commands/08-changing-history.md)
- [Leaked secrets and git filter-repo](08-advanced-commands/09-leaked-secrets-and-filter-repo.md)

### 09. Advanced usage and fixes

- [Exporting a project (archive, bundle)](09-advanced-usage-and-fixes/01-export-a-project.md)
- [Moving the latest commits to a new branch](09-advanced-usage-and-fixes/02-move-commits-to-a-new-branch.md)
- [Pack objects and how storage works](09-advanced-usage-and-fixes/03-pack-objects-and-storage.md)
- [Handling big repositories](09-advanced-usage-and-fixes/04-big-repositories.md)
- [Common Git problems and fixes](09-advanced-usage-and-fixes/05-common-problems-and-fixes.md)
- [Authentication failed](09-advanced-usage-and-fixes/06-authentication-failed.md)
- [Lock file errors](09-advanced-usage-and-fixes/07-lock-file-errors.md)
- [Sending patches with git send-email](09-advanced-usage-and-fixes/08-git-send-email.md)
- [Automating Git with Python](09-advanced-usage-and-fixes/09-automate-git-with-python.md)
- [Git in Google Colab](09-advanced-usage-and-fixes/10-git-in-google-colab.md)

### 10. Other tools and CI/CD

- [Bitbucket, and working on it with Git](10-other-tools-and-ci-cd/01-bitbucket.md)
- [Mercurial, and Git vs Mercurial](10-other-tools-and-ci-cd/02-mercurial.md)
- [Git vs SVN](10-other-tools-and-ci-cd/03-git-vs-svn.md)
- [Jenkins with Git: SSH key, credentials, Jenkinsfile](10-other-tools-and-ci-cd/04-jenkins-with-git.md)
- [GitLab CI/CD for C/C++, Java and .NET](10-other-tools-and-ci-cd/05-gitlab-ci-cd.md)
- [Private Git server with Gitea](10-other-tools-and-ci-cd/06-gitea.md)
- [Deploying with Git: Heroku static site, Django, alternatives](10-other-tools-and-ci-cd/07-deploying-with-git.md)
- [GitHub with Claude](10-other-tools-and-ci-cd/08-github-with-claude.md)
- [GitHub Actions (my addition)](10-other-tools-and-ci-cd/09-github-actions.md)

### 11. Collaboration and practice

- [Collaboration in Git](11-collaboration-and-practice/01-collaboration-in-git.md)
- [The forking workflow and your first open source pull request](11-collaboration-and-practice/02-forking-workflow-and-first-pull-request.md)
- [Branching strategies](11-collaboration-and-practice/03-branching-strategies.md)
- [Pull requests and code review](11-collaboration-and-practice/04-pull-requests-and-code-review.md)
- [Protected branches](11-collaboration-and-practice/05-protected-branches.md)
- [Git interview questions (my addition)](11-collaboration-and-practice/06-interview-questions.md)
- [Hands-on lab: one feature, two people (my addition)](11-collaboration-and-practice/07-hands-on-lab.md)
