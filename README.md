# Basic Git Commands Guide

Git is a distributed version control system that helps you track changes in your code. Here are the essential commands you'll use regularly:

## 1. `git init`
**Purpose:** Initializes a new Git repository in your current directory.

**Usage:**
```bash
git init
```

**Example:**
```bash
# Create a new project directory
mkdir my-project
cd my-project

# Initialize Git repository
git init
# Output: Initialized empty Git repository in /path/to/my-project/.git/
```

---

## 2. `git clone`
**Purpose:** Creates a copy of an existing remote repository on your local machine.

**Usage:**
```bash
git clone <repository-url>
```

**Examples:**
```bash
# Clone a GitHub repository
git clone https://github.com/username/repository.git

# Clone into a specific folder name
git clone https://github.com/username/repository.git my-folder

# Clone a specific branch
git clone -b branch-name https://github.com/username/repository.git
```

---

## 3. `git status`
**Purpose:** Shows the current state of your working directory and staging area. Displays which files are modified, staged, or untracked.

**Usage:**
```bash
git status
```

**Example Output:**
```bash
git status

# Output:
On branch main
Your branch is up to date with 'origin/main'.

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   index.html

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        new-file.js

no changes added to commit (use "git add" and/or "git commit -a")
```

---

## 4. `git add`
**Purpose:** Stages changes (new files, modifications, deletions) to be included in the next commit.

**Usage:**
```bash
git add <file-name>
```

**Examples:**
```bash
# Add a specific file
git add index.html

# Add multiple files
git add index.html style.css script.js

# Add all files in current directory
git add .

# Add all files in the repository
git add -A

# Add all files with a specific extension
git add *.js

# Interactively stage changes
git add -p
```

---

## 5. `git commit`
**Purpose:** Records the staged changes to the repository with a descriptive message.

**Usage:**
```bash
git commit -m "Your commit message"
```

**Examples:**
```bash
# Commit with a message
git commit -m "Add user authentication feature"

# Commit with a detailed message (opens editor)
git commit

# Stage all tracked files and commit in one step
git commit -am "Fix bug in login form"

# Amend the last commit (add forgotten changes or fix message)
git commit --amend -m "Updated commit message"
```

**Best Practices for Commit Messages:**
- Use present tense ("Add feature" not "Added feature")
- Be descriptive but concise
- First line should be 50 characters or less
- Start with a capital letter

---

## 6. `git push`
**Purpose:** Uploads your local commits to a remote repository (like GitHub).

**Usage:**
```bash
git push <remote> <branch>
```

**Examples:**
```bash
# Push to the default remote (origin) and branch
git push

# Push to origin and main branch explicitly
git push origin main

# Push and set upstream tracking
git push -u origin main

# Push a new branch to remote
git push origin feature-branch

# Force push (use with caution!)
git push --force origin main

# Push all branches
git push --all
```

---

## 7. `git pull`
**Purpose:** Fetches changes from a remote repository and merges them into your current branch.

**Usage:**
```bash
git pull <remote> <branch>
```

**Examples:**
```bash
# Pull from the default remote and branch
git pull

# Pull from origin's main branch
git pull origin main

# Pull with rebase instead of merge
git pull --rebase

# Pull from a specific remote
git pull upstream main
```

---

## Common Workflow Example

Here's how these commands work together in a typical workflow:

```bash
# 1. Clone a repository
git clone https://github.com/username/my-project.git
cd my-project

# 2. Check current status
git status

# 3. Make changes to files (edit code in your editor)

# 4. Check status again to see what changed
git status

# 5. Stage your changes
git add .

# 6. Commit your changes
git commit -m "Add new feature"

# 7. Pull latest changes from remote (good practice before pushing)
git pull origin main

# 8. Push your changes to remote
git push origin main
```

---

## Quick Reference Table

| Command | What It Does |
|---------|-------------|
| `git init` | Create a new local repository |
| `git clone <url>` | Copy a remote repository locally |
| `git status` | Check what's changed/staged |
| `git add <file>` | Stage files for commit |
| `git commit -m "msg"` | Save staged changes with a message |
| `git push` | Upload commits to remote repository |
| `git pull` | Download and merge remote changes |

---

## Additional Helpful Commands

```bash
# View commit history
git log

# View condensed commit history
git log --oneline

# See differences in files
git diff

# Create a new branch
git branch feature-name

# Switch to a branch
git checkout feature-name

# Create and switch to a new branch
git checkout -b feature-name
```

These basic commands will cover most of your day-to-day Git needs! Practice them regularly, and they'll become second nature.
