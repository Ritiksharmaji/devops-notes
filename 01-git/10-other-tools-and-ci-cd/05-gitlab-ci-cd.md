# GitLab CI/CD

> Part of **Other tools and CI/CD** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is

**GitLab CI/CD** is built into GitLab. You put a file named **`.gitlab-ci.yml`** in the root of the repo. Each push then starts a **pipeline**.

```text
 git push --> GitLab reads .gitlab-ci.yml --> pipeline
                                               stage build:  [job]
                                               stage test:   [job] [job]   (in parallel)
                                               stage deploy: [job]
                    jobs run on a --> GitLab Runner
```

| Word | Meaning |
|---|---|
| **Pipeline** | One full run |
| **Stage** | A group of jobs. Stages run one after another |
| **Job** | A list of commands (`script`) |
| **Runner** | The program that takes jobs and runs them |
| **Executor** | **How** the runner runs a job: shell, Docker, Kubernetes… |
| **Artifact** | Files a job saves for later jobs or for download |
| **Cache** | Files kept to make the next run faster |

## Runners

gitlab.com has ready **hosted runners**, so you can start without a setup. For your own GitLab, a private network or special hardware you install a runner.

```bash
# no-run  (Ubuntu server)
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" -o script.deb.sh
less script.deb.sh                 # read it before you run it
sudo bash script.deb.sh
sudo apt install gitlab-runner
```

Create the runner in GitLab (project → **Settings → CI/CD → Runners**), choose its tags there, and copy the token. It starts with `glrt-`.

```bash
# no-run  (needs a GitLab account)
sudo gitlab-runner register --non-interactive \
  --url "https://gitlab.com/" \
  --token "$RUNNER_TOKEN" \
  --executor "docker" \
  --docker-image "alpine:3.22" \
  --description "my-docker-runner"
```

Older tutorials use `--registration-token`. That way is deprecated and planned for removal in GitLab 20.0. On Windows the program is `.\gitlab-runner.exe`, started from an administrator PowerShell.

## Shell or Docker executor?

| | Shell | Docker |
|---|---|---|
| Runs | Directly on the runner machine, as user `gitlab-runner` | In a new container per job |
| Tools (Java, .NET, gcc) | You install them on the machine | They come with the `image:` |
| Clean start | No, files and tools stay | Yes |
| Several versions | Hard | Simple: another image |
| `services:` (a test database) | No | Yes |
| Several jobs at once | Can disturb each other | Fine |
| Security | A job can touch the whole user account | Isolated, unless you use privileged mode |
| Status | Maintenance only, no new features | Active |

**Take Docker.** Use shell only for simple trusted work on one machine, for example a deployment on that server.

The difference in the file is small. Shell: no `image`, but a **tag** to pick the right machine. Docker: an `image`.

```yaml
# shell executor
build-on-server:
  tags: [linux-shell]
  script:
    - java -version          # must be installed on that machine
    - mvn -B package
---
# docker executor
build-in-container:
  image: maven:3-eclipse-temurin-25
  script:
    - mvn -B package
```

(Two examples in one block; a real file has no `---` here.)

## C / C++

The program and its test, which you can run at home first:

```c
// file: sum.c
int sum(int a, int b) { return a + b; }
```

```c
// file: test_sum.c
#include <assert.h>
#include <stdio.h>
int sum(int a, int b);
int main(void) {
    assert(sum(2, 3) == 5);
    puts("all tests passed");
    return 0;
}
```

```bash
printf 'test_sum: sum.c test_sum.c\n\t$(CC) -Wall -Wextra -o $@ sum.c test_sum.c\n\ntest: test_sum\n\t./test_sum\n\n.PHONY: test\n' > Makefile
make -s test
```

```text
all tests passed
```

The pipeline runs the same commands. `gcc` images contain `make`:

```yaml
# file: .gitlab-ci.yml
stages: [build, test]

default:
  image: gcc:15

build:
  stage: build
  script:
    - make test_sum
  artifacts:
    paths: [test_sum]
    expire_in: 1 day

test:
  stage: test
  script:
    - ./test_sum
```

The `test` job gets the program from `build` through the **artifact**. Without it, the second container would be empty except for the Git files.

With the shell executor: remove `default: image`, add `tags`, and install the tools once with `sudo apt install build-essential`.

## Java

```yaml
stages: [test, package]

default:
  image: maven:3-eclipse-temurin-25
  cache:
    key:
      files: [pom.xml]
    paths: [.m2/repository]

variables:
  MAVEN_OPTS: "-Dmaven.repo.local=$CI_PROJECT_DIR/.m2/repository"

test:
  stage: test
  script:
    - mvn -B test
  artifacts:
    when: always
    reports:
      junit: target/surefire-reports/TEST-*.xml

package:
  stage: package
  script:
    - mvn -B package -DskipTests
  artifacts:
    paths: [target/*.jar]
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

- The cache must be **inside the project folder**, so Maven's local repository is moved there.
- `reports: junit` shows failed tests in the merge request.
- `rules`: build the package only on the default branch.
- With shell, install JDK and Maven on the runner, and the cache is less important, because files stay.

## .NET

```yaml
stages: [build, test, publish]

default:
  image: mcr.microsoft.com/dotnet/sdk:10.0
  cache:
    key: nuget
    paths: [.nuget/packages]

variables:
  NUGET_PACKAGES: "$CI_PROJECT_DIR/.nuget/packages"

build:
  stage: build
  script:
    - dotnet build --configuration Release

test:
  stage: test
  script:
    - dotnet test --configuration Release

publish:
  stage: publish
  script:
    - dotnet publish src/Api --configuration Release --output publish
  artifacts:
    paths: [publish/]
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

.NET 10 is the long-term version. Each job builds again, because containers start clean; that is simple and safe for a small project.

The tutorial uses a **Windows runner with the shell executor**: install the .NET SDK on the machine, register with `--executor shell`, and the scripts run in PowerShell. You need that only for things like the old .NET Framework. Modern .NET builds on Linux.

## Variables and secrets

GitLab gives you ready variables: `CI_COMMIT_SHORT_SHA`, `CI_COMMIT_BRANCH`, `CI_DEFAULT_BRANCH`, `CI_PROJECT_DIR`, `CI_REGISTRY_IMAGE`.

Your secrets go to **Settings → CI/CD → Variables**. Use **Masked** (hidden in logs) and **Protected** (only on protected branches).

## Artifact or cache?

| | Artifact | Cache |
|---|---|---|
| For | Results: programs, reports | Downloads: Maven, npm, NuGet |
| Goes to | Later stages, and people | The next pipelines |
| Can you rely on it? | Yes, until it expires | No, it may be empty |

## Common mistakes

- Pipeline is **stuck**: no runner has the tag of the job, or no runner is active.
- Copying `sudo apt install …` from a shell job into a Docker job. Most images have no `sudo`, and you are root there already.
- A tab in YAML. Use spaces. GitLab has a **pipeline editor** that checks the file.
- Giving a public project a shell runner: strangers can run commands on your machine.
- `latest` images. Name a version, so the build doesn't change alone.

---

← [Jenkins with Git](04-jenkins-with-git.md) | [Section overview](README.md) · [Quick view](notes.md) | [A private Git server with Gitea](06-gitea.md) →

---

← [Jenkins with Git](04-jenkins-with-git.md) | [Section overview](README.md) · [Quick view](notes.md) | [A private Git server with Gitea](06-gitea.md) →
