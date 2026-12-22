# README.md and Markdown

> Part of **Introduction to Git** (GeeksforGeeks Git tutorial). Notes are in my own words.

## What it is

**`README.md`** is the front page of a repository. GitHub, GitLab and Bitbucket show it below the file list. A visitor should learn in one minute: what is this, how do I run it, how can I help.

`.md` means **Markdown**: plain text with a few signs for headings, lists and links. It is readable even without rendering, and Git shows clean line-by-line diffs for it.

On GitHub, the README can be in `.github/`, the root, or `docs/`. If there are several, that is the order in which GitHub picks one. Every sub-folder can have its own README too.

## A useful structure

| Part | Question it answers |
|---|---|
| Name + one sentence | What is this? |
| Screenshot or demo link | What does it look like? |
| Requirements | What must I install first? |
| Install and run | Which commands, in order? |
| Configuration | Which environment variables? |
| Tests | How do I check my change? |
| Contributing | How do I send a change? |
| Licence | May I use it? |

Without a licence file, other people have no clear right to use your code, even if the repo is public.

```bash
git init -q tasks-api && cd tasks-api
```

```markdown
<!-- file: README.md -->
# Tasks API

A small REST API for to-do lists, written in Node.js.

![Task list page](docs/screen.png)

## Requirements

- Node.js 24 or newer
- PostgreSQL 17

## Run it

~~~bash
npm install
cp .env.example .env
npm start
~~~

Then open <http://localhost:3000>.

## Settings

| Variable | Default | Meaning |
|---|---|---|
| `PORT` | `3000` | Port of the server |
| `DATABASE_URL` | none | PostgreSQL connection |

## To do

- [x] Create and list tasks
- [ ] Login

## Licence

[MIT](LICENSE)
```

```bash
git add README.md && git commit -qm "Add README"
git show --stat --format='%s' HEAD
```

```text
Add README

 README.md | 36 ++++++++++++++++++++++++++++++++++++
 1 file changed, 36 insertions(+)
```

## Markdown in one table

| You want | You write |
|---|---|
| Heading, level 1 to 6 | `# Title` … `###### Small` |
| **Bold**, *italic*, ~~strike~~ | `**bold**`, `*italic*`, `~~strike~~` |
| Paragraph | An empty line between texts |
| Line break | Two spaces, or a `\`, at the end of the line |
| Bullet list | `- item` (indent for a sub-item) |
| Numbered list | `1. item` |
| Link | `[text](https://example.com)` |
| Link to a file | `[Guide](docs/guide.md)` |
| Link to a heading | `[Run it](#run-it)` |
| Image | `![what it shows](docs/pic.png)` |
| Quote | `> text` |
| Line | `---` with an empty line before it |
| Inline code | `` `npm start` `` |
| Code block | Three backticks or `~~~` before and after |
| Show a sign as text | `\*not italic\*` |

A single line end does **not** start a new line in a README. And `---` directly under a text turns the text into a heading, so leave an empty line.

## GitHub extras

GitHub uses **GitHub Flavored Markdown** (GFM). It adds:

| Extra | Example |
|---|---|
| Colours in code blocks | Language after the backticks: `js`, `java`, `bash` |
| Tables | As above |
| Task lists | `- [ ] open`, `- [x] done` |
| Automatic links | `https://…` becomes a link |
| Mentions and references | `@name`, `#42` in issues, pull requests and comments |
| Maths | `$a^2 + b^2$` |
| Diagrams | A code block with the language `mermaid` |
| Notes | `> [!NOTE]`, `> [!WARNING]` |
| Folded text | HTML `<details><summary>…</summary>` |

GitHub also builds a table of contents from your headings, in the menu of the README. Other sites support only a part of these.

## Other files with a special meaning on GitHub

| File | Used for |
|---|---|
| `LICENSE` | Shown at the side of the repo |
| `CONTRIBUTING.md` | Linked when somebody opens an issue or pull request |
| `CODE_OF_CONDUCT.md` | Rules for the community |
| `SECURITY.md` | How to report a security problem |
| `.github/pull_request_template.md` | First text of each pull request |

A public repo with the **same name as your account** (`yourname/yourname`) shows its README on your profile page.

## Common mistakes

- Install steps that were never tried on a clean machine. Clone your own repo in a new folder and follow them.
- Absolute links to your own files. Relative links keep working in forks and branches.
- Real keys in the example settings.
- Images with no text between `[ ]`. Screen readers need it.
- Wrong upper or lower case in a path. It works on macOS and fails on GitHub.

---

← [.gitignore](05-gitignore.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git vs GitHub](07-git-vs-github.md) →

---

← [.gitignore](05-gitignore.md) | [Section overview](README.md) · [Quick view](notes.md) | [Git vs GitHub](07-git-vs-github.md) →
