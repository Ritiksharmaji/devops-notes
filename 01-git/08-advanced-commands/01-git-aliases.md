# Git aliases

> Part of **Advanced commands** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is and why it exists

A **Git alias** is a short name that you give to a longer Git command. You type `git lg`, and Git runs `git log --oneline --graph --all`.

Aliases save typing, but the bigger win is that you stop forgetting useful options. An alias is just a line in your Git config, so there is nothing to install.

## Two kinds of alias

| Kind | Written as | What Git runs |
|---|---|---|
| **Git alias** | `alias.st = status -sb` | `git status -sb` plus whatever you type after it |
| **Shell alias** | `alias.hello = !echo hi` | The text after `!`, in a shell, from the **top folder** of the repository |

## Create simple aliases

First a small repository to practise on.

```bash
git init -q shop && cd shop
echo "home" > index.html
git add . && git commit -qm "Add home page"
git switch -qc feature/cart
echo "cart" > cart.html
git add . && git commit -qm "Add cart page"
```

Use `git config --global alias.<name> "<command>"`. Leave out the word `git`.

```bash
git config --global alias.st "status -sb"
git config --global alias.sw "switch"
git config --global alias.lg "log --oneline --graph --all"
git config --global alias.last "log -1 --stat"
git config --global alias.unstage "restore --staged"

echo "more" >> cart.html
git st
git lg
```

```text
## feature/cart
 M cart.html
* 857c… Add cart page
* e61a… Add home page
```

- `--global` saves the alias in `~/.gitconfig`, so it works in every repository.
- Without `--global` it goes in this repository's `.git/config` only.

Extra words are added at the end. So `git last main` becomes `git log -1 --stat main`.

```bash
git last main
```

```text
    Add home page
 index.html | 1 +
 1 file changed, 1 insertion(+)
```

## The same thing in the config file

`git config --global --edit` opens the file. Many people find this easier to read and copy to a new laptop.

```text
[alias]
    st = status -sb
    sw = switch
    lg = log --oneline --graph --all
    last = log -1 --stat
    unstage = restore --staged
```

## Shell aliases with !

Start with `!` when you need a pipe, `&&`, two commands, or a program that is not Git.

```bash
git config --global alias.root '!pwd'
git config --global alias.count '!git log --oneline | wc -l | tr -d " "'
mkdir -p src/pages && cd src/pages
git root | sed 's|.*/||'
git count
cd ../..
```

```text
shop
2
```

`git root` was typed in `src/pages`, but it printed the top folder, `shop`.

### Using arguments

Git also adds your words to the **end** of a shell alias. To use them in the middle, wrap the code in a small function:

```bash
git config --global alias.save '!f() { git add -A && git commit -qm "$1" && git log -1 --oneline; }; f'
git save "Add delivery note to cart"
```

```text
1a48… Add delivery note to cart
```

How to read it: define a function `f`, then call `f`. Git appends your text, so the shell runs `f "Add delivery note to cart"`, and `$1` is the message.

If it grows past one line, make it a script instead. A program named `git-<name>` anywhere in your `PATH` can be called as `git <name>`:

```bash
mkdir -p "$HOME/bin"
printf '#!/bin/sh\necho "You are on: $(git branch --show-current)"\n' > "$HOME/bin/git-where"
chmod +x "$HOME/bin/git-where"
PATH="$HOME/bin:$PATH" git where
```

```text
You are on: feature/cart
```

## List and remove aliases

```bash
git config --get-regexp '^alias\.' | head -3
git config --global --unset alias.sw
git sw main || true
```

```text
alias.st status -sb
alias.sw switch
alias.lg log --oneline --graph --all
git: 'sw' is not a git command. See 'git --help'.

The most similar commands are
	switch
	show
	st
```

## A useful starter set

| Alias | Command | Use |
|---|---|---|
| `st` | `status -sb` | Short status with branch |
| `lg` | `log --oneline --graph --all` | See all branches as a graph |
| `last` | `log -1 --stat` | What did I just commit? |
| `unstage` | `restore --staged` | Take a file out of the staging area |
| `amend` | `commit --amend --no-edit` | Add staged changes to the last commit |
| `pushf` | `push --force-with-lease` | A safer force push after a rebase |

## Common mistakes

- **Writing `git` inside a normal alias.** `alias.st = git status` makes Git look for a command called `git git`. Only `!` aliases need the word `git`.
- **Double quotes around `$1` or `!`.** Your shell expands them before Git sees them. Use single quotes when you define the alias.
- **Trying to replace a built-in command.** Git ignores an alias named `commit` or `push`. Pick a new name.
- **Hiding a dangerous command behind two letters**, such as `reset --hard`. A typo then deletes work.
- **Using aliases in scripts or in team documents.** They exist only on your machine. Write the full command there.

---

[Section overview](README.md) · [Quick view](notes.md) | [Git submodules](02-git-submodules.md) →
