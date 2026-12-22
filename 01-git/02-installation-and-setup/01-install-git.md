# Installing Git

> Part of **Installation and setup** (GeeksforGeeks Git tutorial). Notes are in my own words.

## Is it already there?

```bash
git --version
command -v git        # which program runs
```

If you see a version, you have Git. Is it recent enough? `git switch` and `git restore` need 2.23, SSH commit signing needs 2.34. Old versions also miss security fixes, so update from time to time.

## macOS

| Way | Command | Note |
|---|---|---|
| **Homebrew** | `brew install git` | Easy to update: `brew upgrade git` |
| Xcode tools | `xcode-select --install` | Apple's build; often an older version |
| MacPorts | `sudo port install git` | If you use MacPorts already |

After a Homebrew install, open a new terminal. If `command -v git` still prints `/usr/bin/git`, Homebrew's folder is not first in your `PATH`.

The old double-click installer for macOS is no longer updated, so skip it.

## Windows

Install **Git for Windows**. It brings Git, **Git Bash** (a Linux-like shell), and **Git Credential Manager** for browser logins.

```bash
# no-run  (Windows, in PowerShell)
winget install --id Git.Git -e --source winget
```

Or download the installer from `git-scm.com`. The questions that matter:

| Question | Good answer |
|---|---|
| Default editor | One you know, such as VS Code, not Vim if you can't leave it |
| Name of the first branch | Override it with `main` |
| PATH | "Git from the command line and also from 3rd-party software" |
| Line endings | See [First configuration](02-first-configuration.md#line-endings) |
| Credential helper | Git Credential Manager |

If you code inside **WSL**, install Git there as well (the Linux way). Keep the project in the Linux file system: work across the border is slow.

## Linux

| System | Command |
|---|---|
| Ubuntu, Debian | `sudo apt update && sudo apt install git` |
| Fedora, RHEL | `sudo dnf install git` |
| Arch | `sudo pacman -S git` |
| openSUSE | `sudo zypper install git` |
| Alpine (in Docker images) | `apk add git` |

A long-term Ubuntu release keeps the version it started with. For the newest one, the Git project names this PPA:

```bash
# no-run  (Ubuntu, needs sudo)
sudo add-apt-repository ppa:git-core/ppa
sudo apt update && sudo apt install git
```

## "Install Git with npm"?

The tutorial has a page about this. Be careful with the words:

- `npm install git` does **not** install Git. That package is a very old, unrelated Node library.
- npm **uses** the Git that you already have, when a dependency comes from a Git address:

```bash
# no-run  (needs the network)
npm install github:yourname/my-lib#v1.2.0       # a tag, branch or commit
npm install git+ssh://git@github.com/yourname/my-lib.git
```

- To run Git from Node code, `simple-git` is a common package. It also calls the installed `git` program.

So install Git with your system's package manager, never with npm.

## In a container

Small images have no Git. Add it only where you need it, usually in a build stage: see [Dockerfile notes](../../03-docker/README.md).

## Graphical programs

GitHub Desktop, the Git panel in VS Code or IntelliJ, `gitk` and `git gui` are fronts for the same repository. You can mix them with the command line. Learn the commands first: servers and CI have no windows.

## Common mistakes

- Two Gits on one machine (Apple's and Homebrew's; Windows and WSL). They can read different configuration. Check with `command -v git`.
- Running `sudo git …` in your project. Files then belong to root, and later commands fail with "permission denied".
- `git: command not found` directly after an install: open a new terminal.

---

[Section overview](README.md) · [Quick view](notes.md) | [First configuration](02-first-configuration.md) →

---

[Section overview](README.md) · [Quick view](notes.md) | [First configuration](02-first-configuration.md) →
