# Git in Google Colab

> Part of **Advanced usage and fixes** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is and why it exists

**Google Colab** runs Python notebooks in the browser, on a computer in Google's cloud. Git is useful there for two things: get code from a repository into the notebook, and save your work back.

Two facts explain everything below:

1. The machine is **temporary**. When the session ends, everything in `/content` is deleted, also your clone and your Git settings. Only pushed work survives.
2. A notebook is a **file that you share**, and it stores the output of each cell. Any token you type or print there is shared too.

Nothing here can be tested without a Google account, so the blocks are templates.

## Commands in a notebook

| Write | Does |
|---|---|
| `!git status` | Runs one shell command |
| `%cd shop` | Changes the folder **for all later cells** |
| `!cd shop` | Changes it only for that one line. Useless alone |
| `%%bash` in the first line | The whole cell is a shell script |

Git is already installed. Check with `!git --version`. If it is missing: `!apt-get install -y git`.

## A public repository

No login needed. In a cell:

```text
!git clone --depth 1 https://github.com/yourname/shop.git
%cd shop
!ls
```

`--depth 1` gets only the newest version, which is faster. Leave it out if you want to work with the history.

When you run the cell again, you get `destination path 'shop' already exists`. Use this instead:

```text
%cd /content
![ -d shop ] && git -C shop pull || git clone https://github.com/yourname/shop.git
%cd shop
```

## A private repository, or push: use Colab Secrets

### 1. Make a small token

On GitHub, create a **fine-grained** token: **only this repository**, permission `Contents: Read and write` (or read-only, if you only clone), and a short end date.

### 2. Save it in Colab Secrets

Click the **key icon** on the left side, add a secret with the name `GITHUB_TOKEN`, paste the token, and switch on access for this notebook.

Secrets belong to **your account**, not to the notebook. If you share the notebook, others don't get the value.

### 3. Give it to Git without writing it anywhere

```python
# Works only inside Colab
import os
import subprocess
from google.colab import userdata

os.environ["GITHUB_TOKEN"] = userdata.get("GITHUB_TOKEN")   # don't print it

# Git asks this helper for the login. The config stores the NAME of the variable, not the token.
helper = '!f() { echo username=x-access-token; echo "password=$GITHUB_TOKEN"; }; f'
subprocess.run(
    ["git", "config", "--global", "credential.https://github.com.helper", helper],
    check=True,
)
```

Now clone and push as usual:

```bash
# no-run  (inside Colab, as a %%bash cell)
cd /content
git clone https://github.com/yourname/shop.git
cd shop
git config user.name "Asha Verma"
git config user.email "asha@example.com"

git switch -c colab-experiment
cp ../result.csv data/
git add data/result.csv
git commit -m "Add training result"
git push -u origin colab-experiment
```

`user.name` and `user.email` must be set again in **every new session**, because the machine is new.

### What many tutorials do, and why it is wrong

```text
!git clone https://yourname:ghp_xxxxxxxx@github.com/yourname/shop.git      <- DON'T
```

- The token is in the notebook, in its revision history in Drive, and in every copy.
- Git also saves the URL with the token in `.git/config`.
- If the notebook goes to a public repository, the token is public.

If you did this: **revoke the token on GitHub first**, then clean the notebook.

## Save the notebook itself

The open notebook is in Google Drive, **not** in your clone in `/content`. So `git add` does not find it. Use the menu: **File → Save a copy in GitHub**. Colab asks for access to your GitHub account, and then you choose the repository, the branch and the commit message.

You can also open a notebook from GitHub: **File → Open notebook → GitHub**.

### Clear the output first

An `.ipynb` file is JSON with code, output and images. Outputs make huge diffs and may show private data. Before you commit: **Edit → Clear all outputs**. On your own computer, the tool `nbstripout` does it automatically as a Git filter.

## Keep a clone between sessions?

You can mount Google Drive and clone into it:

```python
from google.colab import drive

drive.mount("/content/drive")   # then: %cd /content/drive/MyDrive
```

It works, but Git is slow there, because it handles thousands of small files. A better plan is a fresh clone in `/content` and a **push at the end** of each session. Keep big data and models in Drive or a bucket, not in Git.

## Common mistakes

- **Token in a cell or in the URL.** Use Secrets.
- **`print(token)`, or `!git remote -v` with a token in the URL.** The output is saved in the notebook.
- **`!cd shop` and then `!git status`:** "not a git repository". Use `%cd`.
- **Closing the tab before the push.** The work is gone with the machine.
- **`git push` waits or fails with `could not read Username`.** No login was set up; run the secrets cell again.
- **Running a stranger's notebook** with your secret switched on. Their code can read it, so read the code first.

---

← [Automating Git with Python](09-automate-git-with-python.md) | [Section overview](README.md) · [Quick view](notes.md)
