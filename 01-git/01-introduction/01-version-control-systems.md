# Version control systems

> Part of **Introduction to Git** (GeeksforGeeks Git tutorial). Notes are in my own words.

## The problem

Without a tool, people save versions by copying: `report-final.zip`, `report-final-2.zip`, `report-really-final.zip`. Soon nobody can answer simple questions:

- Which copy is the newest?
- What changed between two copies, and **who** changed it?
- Why was it changed?
- Two people edited the same file. How do we join both edits?

A **version control system** (VCS) answers these. It stores every saved version of your files together with the author, the date and a message. You can compare versions, go back to an old one, and work on several things at the same time.

## The words you need

| Word | Meaning |
|---|---|
| **Repository** (repo) | The place where all versions are stored |
| **Working copy** | The normal files you edit now |
| **Commit** | One saved version, with author, date and message |
| **History** | All commits, in order |
| **Branch** | A separate line of work |
| **Merge** | Joining two lines of work |
| **Conflict** | Two edits touch the same lines, so a person must choose |

## Three types

### 1. Local

The versions live in a small database on **your own computer**. RCS is the classic example. It keeps the history of single files.

```text
 your computer
 +-------------------------+
 | file  <--  versions 1-3 |
 +-------------------------+
```

Good for one person. No teamwork, and if the disk dies, the history dies.

### 2. Centralized

One **server** holds the history. Each person downloads only the files of one version. Subversion (SVN), Perforce and CVS work this way.

```text
            server (all history)
           /         |          \
      checkout    checkout    checkout
       Asha        Ravi         Meera
   (one version) (one version) (one version)
```

Teamwork is possible and the admin controls access in one place. But the server is a **single point of failure**: when it is down, nobody can commit, and most history commands need the network.

### 3. Distributed

Every person has a **full copy** of the repository, with all history. Git and Mercurial work this way.

```text
            shared server (full history)
           /            |             \
     push/pull      push/pull      push/pull
       Asha            Ravi           Meera
   (full history)  (full history)  (full history)
```

You commit, compare and branch on your own machine, with no network. You talk to the server only to share. The server is an agreement, not a technical need: any copy can become the new server.

### Comparison

| | Local | Centralized | Distributed |
|---|---|---|---|
| Where is the history? | Your disk | The server | Every clone, and the server |
| Teamwork | No | Yes | Yes |
| Commit offline | Yes | No | Yes |
| If the server is lost | No server | History is lost without a backup | Restore it from a clone |
| Very big binary files | – | Often easier: you download one version | The full history is downloaded, unless you use [Git LFS or a partial clone](../09-advanced-usage-and-fixes/README.md) |
| Lock a file while editing | – | Built in | Not in Git itself; Git LFS has locks |
| Examples | RCS | SVN, Perforce, CVS | **Git**, Mercurial |

## See "distributed" for yourself

A folder can play the server. Asha pushes to it, Ravi clones it, and then the server is destroyed.

```bash
git init -q --bare server.git
git clone -q server.git asha 2>/dev/null
cd asha
echo "v1" > app.txt && git add app.txt && git commit -qm "Add app"
echo "v2" > app.txt && git commit -qam "Update app"
git push -q origin main
cd ..
git clone -q server.git ravi
rm -rf server.git              # the server is gone
cd ravi
git log --format='%an: %s'
```

```text
Asha Verma: Update app
Asha Verma: Add app
```

Ravi never wrote these commits, but he has them all. He can build a new server from his copy:

```bash
cd ..
git clone -q --bare ravi server.git
git -C server.git log --format='%s' main
```

```text
Update app
Add app
```

A clone is still **not a full backup plan**. It has only the branches that the server had when you last fetched. Local settings, hooks and stashes are not part of a clone.

## Common mistakes

- Using cloud folders (Drive, Dropbox) as version control. They sync files, but have no commits, messages or merges. Don't put a live Git repo in such a folder either: the sync can damage `.git`.
- Thinking "distributed" means "no server". Teams nearly always agree on one shared repository.
- Saving only "finished" work. Commit small steps, so you can go back to any of them.

---

[Section overview](README.md) · [Quick view](notes.md) | [Introduction to Git](02-introduction-to-git.md) →

---

[Section overview](README.md) · [Quick view](notes.md) | [Introduction to Git](02-introduction-to-git.md) →
