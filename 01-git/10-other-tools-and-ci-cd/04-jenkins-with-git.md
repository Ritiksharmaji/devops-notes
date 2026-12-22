# Jenkins with Git

> Part of **Other tools and CI/CD** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is

**Jenkins** is an open-source automation server that you host yourself. With Git it does the classic CI job:

```text
 git push --> GitHub/GitLab --webhook--> Jenkins --git fetch--> workspace
                    ^                                             |
                    +------- result (green / red) <--- build, test, deploy
```

Jenkins needs three things: the **Git plugin** (in the suggested plugins), the `git` program on the machine that builds, and, for a private repo, **credentials**.

## Credentials: SSH key or token?

| | SSH key | HTTPS token |
|---|---|---|
| Repo address | `git@github.com:yourname/app.git` | `https://github.com/yourname/app.git` |
| Kind in Jenkins | **SSH Username with private key** | **Username with password** (the token is the password) |
| Rights | A **deploy key** opens one repo, read-only by default | A fine-grained token: chosen repos and rights, with an end date |
| Good for | One private repo | Several repos, networks without SSH |

Both kinds come from the Credentials plugin, which a normal installation already has. For a whole GitHub organization, a **GitHub App** is the cleanest way.

## Set up an SSH key

**1. Make a key only for Jenkins**, on any safe machine. Not your personal key:

```bash
ssh-keygen -q -t ed25519 -C "jenkins@ci" -N "" -f ./jenkins_key
ls jenkins_key*
```

```text
jenkins_key
jenkins_key.pub
```

**2. Public key → Git host.** On GitHub: repo → **Settings → Deploy keys → Add deploy key**, paste `jenkins_key.pub`. Leave "Allow write access" off if Jenkins only reads.

**3. Private key → Jenkins.** **Manage Jenkins → Credentials → (global) → Add Credentials**:

| Field | Value |
|---|---|
| Kind | SSH Username with private key |
| ID | `git-ssh` (you use this name in the pipeline) |
| Username | `git` |
| Private Key | Enter directly, paste the whole `jenkins_key` file |

Then delete the key file from your disk. Jenkins stores it encrypted.

**4. Host key.** Jenkins checks that the server is really GitHub. The default is a `known_hosts` file on the machine. Change it in **Manage Jenkins → Security → Git Host Key Verification Configuration**:

| Strategy | Meaning |
|---|---|
| Known hosts file | You keep the file up to date (default) |
| Accept first connection | Trust the first key, then require the same |
| Manually provided keys | Paste the host keys here: the strictest without files |
| No verification | Unsafe. Don't |

## Set up a token

Create a fine-grained token on GitHub with **Contents: read** for the repo. In Jenkins: kind **Username with password**, your user name, the token as password, ID `git-https`.

## The Jenkinsfile

Keep the pipeline **in the repo**. It is then versioned and reviewed like code:

```groovy
pipeline {
    agent any

    options {
        timeout(time: 15, unit: 'MINUTES')
        disableConcurrentBuilds()
    }

    stages {
        stage('Test') {
            steps {
                sh 'node --version'
                sh 'npm ci'
                sh 'npm test'
            }
        }
        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }
        stage('Deploy') {
            when { branch 'main' }
            steps {
                sh './deploy.sh'
            }
        }
    }

    post {
        failure { echo "Failed: ${env.GIT_COMMIT}" }
    }
}
```

There is no checkout step: a declarative pipeline from Git checks out the right commit by itself. `when { branch 'main' }` works in **multibranch** jobs.

To build in a container, use `agent { docker { image 'node:24-alpine' } }`. It needs the Docker Pipeline plugin and Docker on the agent.

### A second repo, or your own checkout

```groovy
checkout scmGit(
    branches: [[name: '*/main']],
    extensions: [cloneOption(shallow: true, depth: 1)],
    userRemoteConfigs: [[
        url: 'git@github.com:yourname/shared-scripts.git',
        credentialsId: 'git-ssh'
    ]]
)
```

### Push from a pipeline

For a tag or a version file, use the token only inside one block. The remote must be an `https://` address, and the token needs write access:

```groovy
withCredentials([gitUsernamePassword(credentialsId: 'git-https', gitToolName: 'Default')]) {
    sh 'git tag "build-$BUILD_NUMBER" && git push origin "build-$BUILD_NUMBER"'
}
```

Use **single quotes** around `sh` commands with secrets. In double quotes, Groovy puts the secret into the command text, where it can leak.

## Create the job

**New Item → Multibranch Pipeline** → add the Git or GitHub source → choose the credential → Save. Jenkins finds all branches with a `Jenkinsfile`. (A simple *Pipeline* job with "Pipeline script from SCM" builds one branch.)

## Start a build on push

| Way | How | Note |
|---|---|---|
| **Webhook** | GitHub → Settings → Webhooks → `https://jenkins.example.com/github-webhook/` (GitHub plugin) | At once. GitHub must be able to reach Jenkins |
| **Polling** | `triggers { pollSCM('H/5 * * * *') }` | Asks every 5 minutes. Works behind a firewall |

The `/` at the end of the webhook address is needed.

## Errors

| Message | Look at |
|---|---|
| `Permission denied (publickey)` | Public key not on the host, or wrong credential ID |
| `Host key verification failed` | The host key strategy above |
| `Authentication failed` (HTTPS) | Token expired, or a real password was used |
| `Couldn't find any revision to build` | The branch is `main`, the job says `master` |
| `git: not found` | Git is missing on the agent |

Test the access without Jenkins: `git ls-remote <url>` lists the branches if the login is right. It works with any repo:

```bash
git init -q app && git -C app commit -q --allow-empty -m "Start"
git ls-remote ./app | cut -f2
```

```text
HEAD
refs/heads/main
```

## Common mistakes

- Secrets in the Jenkinsfile. Use credentials and their ID.
- Your personal key in Jenkins. If you leave the company, all builds stop.
- Running builds on the Jenkins controller. Use agents, so a build can't touch Jenkins itself.
- A Jenkins open to the internet without updates. It holds all your keys.

---

← [Git vs SVN](03-git-vs-svn.md) | [Section overview](README.md) · [Quick view](notes.md) | [GitLab CI/CD](05-gitlab-ci-cd.md) →

---

← [Git vs SVN](03-git-vs-svn.md) | [Section overview](README.md) · [Quick view](notes.md) | [GitLab CI/CD](05-gitlab-ci-cd.md) →
