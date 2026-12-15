```markdown
# Your First Documentation Project Using Git and Markdown

* **Diátaxis Quadrant:** Tutorial (Learning-Oriented)
* **Target Audience:** Beginners to version control and plain-text technical authoring who want to practice tracking documentation changes locally.
* **Author:** Raghul Balaaji A B *(Educational demonstration — created as a portfolio learning exercise)*

---

## Operating System & Environment Assumptions

This tutorial is written for **Windows 10 or Windows 11 using Windows PowerShell**, with **Git for Windows** installed.

* **Why plain-text Markdown and Git?** Technical documentation teams often store source files as plain text (such as `.md` or `.rst`) in a Git repository so writers can track edits line by line, revert mistakes, and review changes before publishing.
* **Scope Note:** This guide walks through local repository initialization, committing changes, and maintaining a `README.md` file on your own machine. Pushing to a remote host like GitHub is optional once you are comfortable with local commits.

## Before You Begin

1. **Git Installed:** Open **Windows PowerShell** and verify Git is installed by running:

   ```powershell
   git --version

```

You should see output similar to `git version 2.47.x.windows.1` (exact version numbers vary). If PowerShell reports that `git` is not recognized, install [Git for Windows](https://git-scm.com/download/win) and restart PowerShell.
2. **A Text Editor:** Any plain-text editor works (such as Notepad or Visual Studio Code). Avoid word processors like Microsoft Word, which add hidden formatting that breaks plain-text version control.

---

## Step 1: Create a Practice Workspace

Create a dedicated practice folder so your exercises stay separate from any other files on your computer.

In **Windows PowerShell**, run:

```powershell
mkdir C:\Users\$env:USERNAME\Documents\git-docs-practice
cd C:\Users\$env:USERNAME\Documents\git-docs-practice

```

### What just happened?

* `mkdir` creates a new directory at the path you specify. `$env:USERNAME` automatically inserts your current Windows username.
* `cd` ("change directory") moves your active PowerShell session into the new folder so subsequent commands run inside it.

**Checkpoint:** Run `pwd` (print working directory). PowerShell should display `C:\Users\<your-username>\Documents\git-docs-practice`.

---

## Step 2: Initialize a Local Git Repository

Turn your practice folder into a Git repository so Git can start tracking file snapshots (called **commits**).

Run:

```powershell
git init

```

### What just happened?

* `git init` creates a hidden `.git` subfolder inside your current directory. That `.git` folder stores your repository's commit history and configuration. It does not touch files outside your project folder.

**Checkpoint:** Run `git status`. Git should report that you are on a branch (commonly `main` or `master`) with `nothing to commit` (or no tracked files yet).

---

## Step 3: Configure Your Author Identity (If Not Already Set)

Git attaches a name and email address to every commit you record. If this is your first time using Git on this machine, set your local author details:

```powershell
git config user.name "Raghul Balaaji A B"
git config user.email "your-email@example.com"

```

### What just happened?

* `git config` reads and writes Git settings. Setting `user.name` and `user.email` ensures your commits have a clear author attribution. (Omit `--global` here if you only want these settings inside the current repository.)

**Checkpoint:** Run `git config --list` and confirm `user.name` and `user.email` appear in the output.

---

## Step 4: Create Your First Markdown Documentation File

Create a `docs` subfolder and write a short Markdown guide inside it.

Run:

```powershell
mkdir docs
@"
# Getting Started with the Widget CLI

This short guide explains how to check the tool version and view help text.

## Check the Version

Run the following command in your terminal:

```text
widget --version

```

## Next Steps

* See `docs/configuration.md` for environment options.
"@ | Out-File -FilePath .\docs\getting-started.md -Encoding utf8

```

### What just happened?
* `mkdir docs` creates a folder for documentation source files.
* `@" ... "@ | Out-File ... -Encoding utf8` writes a UTF-8 plain-text Markdown file named `getting-started.md` inside `docs\`. Markdown uses symbols like `#` for top-level headings, `##` for subheadings, and `*` for bullet lists.

**Checkpoint:** Run `git status`. Git should list `docs/` as an **untracked** file/folder—meaning Git sees the new file, but you have not told Git to save a snapshot of it yet.

---

## Step 5: Stage and Commit Your First Change

Git uses a two-step save process: **staging** (`git add`) selects which changes belong in the next snapshot, and **committing** (`git commit`) permanently records that snapshot in history.

Run:

```powershell
git add docs/getting-started.md
git commit -m "Add initial getting-started guide in Markdown"

```

### What just happened?

* `git add docs/getting-started.md` moves the file's current changes into the **staging area** (index).
* `git commit -m "..."` saves the staged snapshot to your local repository history with a descriptive message explaining *what* changed.

**Checkpoint:** Run `git log --oneline`. You should see your commit listed with a short commit ID and your message.

---

## Step 6: Edit the Document and Track the Difference

Documentation changes over time as products or processes evolve. Edit `docs\getting-started.md` to add a short note, then inspect what changed before committing again.

Run:

```powershell
Add-Content -Path .\docs\getting-started.md -Value "`n## Troubleshooting`n`nIf a command fails, confirm your spelling and check file permissions."
git diff

```

### What just happened?

* `Add-Content` appends new lines to the end of an existing file.
* `git diff` compares your current working file against the last committed version and highlights added (`+`) or removed (`-`) lines.

Now stage and commit the update:

```powershell
git add docs/getting-started.md
git commit -m "Add basic troubleshooting section to getting-started guide"

```

**Checkpoint:** Run `git status`. It should report `nothing to commit, working tree clean`.

---

## Step 7: Create and Maintain a `README.md`

A `README.md` at the root of a repository introduces the project and helps readers find key files.

Create `README.md` and commit it:

```powershell
@"
# Sample Documentation Repository

A practice repository for learning Markdown authoring and Git workflows.

## Documentation Files

* [Getting Started with the Widget CLI](docs/getting-started.md)
"@ | Out-File -FilePath .\README.md -Encoding utf8

git add README.md
git commit -m "Add README linking to getting-started guide"

```

### What just happened?

* Placing `README.md` in the root folder gives anyone opening the repository an immediate entry point and links to your documentation file using a relative path (`docs/getting-started.md`).

**Checkpoint:** Run `git log --oneline` to verify you now have three clean, descriptive commits in your local history.

---

## Summary of Commands Learned

| Command | Purpose |
| --- | --- |
| `git init` | Initializes a new local Git repository in the current folder. |
| `git status` | Shows modified, staged, and untracked files in your working directory. |
| `git add <file>` | Stages file changes for the next commit. |
| `git commit -m "<msg>"` | Records a permanent snapshot of staged changes with a message. |
| `git diff` | Displays line-by-line changes not yet staged. |
| `git log --oneline` | Shows a compact history of commits. |

## Where to Go Next

* **How-to Guides:** Once you know basic commits, teams use branches (`git branch` / `git switch`) and pull requests to propose edits without altering the main branch prematurely.
* **Explanation:** Learn how documentation frameworks (such as Sphinx with reStructuredText or static site generators) build HTML documentation from plain-text repository files.

```

```
