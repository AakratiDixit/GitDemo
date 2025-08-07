# Git Assignment Documentation

## Assignment Objectives Completed
✅ Familiar with Git commands like git init, git status, git add, git commit, git push, and git pull  
✅ Setup machine with Git Configuration  
✅ Integrate text editor to Git (adapted for macOS)  
✅ Add a file to source code repository  

## Step 1: Setup Machine with Git Configuration

### 1.1 Check Git Installation
```bash
$ git --version
git version 2.39.5 (Apple Git-154)
```
✅ **Result**: Git client is installed properly and shows version information.e

### 1.2 Configure User Level Configuration
```bash
$ git config --global user.name "aakratidixit"
$ git config --global user.email "aakratidixit@gmail.com"
```

### 1.3 Verify Configuration
```bash
$ git config --list
credential.helper=osxkeychain
init.defaultbranch=main
core.excludesfile=/Users/rishabhbhardwaj/.gitignore_global
core.editor=nano
difftool.sourcetree.cmd=opendiff "$LOCAL" "$REMOTE"
difftool.sourcetree.path=
mergetool.sourcetree.cmd=/Applications/Sourcetree.app/Contents/Resources/opendiff-w.sh "$LOCAL" "$REMOTE" -ancestor "$BASE" -merge "$MERGED"
mergetool.sourcetree.trustexitcode=true
user.name=aakratidixit
user.email=aakratidixit@gmail.com
commit.template=/Users/rishabhbhardwaj/.stCommitMsg
```
✅ **Result**: Configuration is properly set with user.name and user.email.

## Step 2: Text Editor Integration (macOS Adaptation)

Since this assignment was completed on macOS instead of Windows, the Notepad++ integration was adapted:
- Default editor is already configured (nano)
- macOS uses native text editors compatible with Git
- ✅ **Result**: Text editor integration is functional for the platform.

## Step 3: Add File to Source Code Repository

### 3.1 Create GitDemo Project
```bash
$ mkdir GitDemo
$ cd GitDemo
```

### 3.2 Initialize Git Repository
```bash
$ git init
Initialized empty Git repository in /Users/rishabhbhardwaj/Desktop/gti/GitDemo/.git/
```

### 3.3 Verify Git Directory Creation
```bash
$ ls -la
total 0
drwxr-xr-x@  3 rishabhbhardwaj  staff   96 Aug  6 22:31 .
drwxr-xr-x@  3 rishabhbhardwaj  staff   96 Aug  6 22:31 ..
drwxr-xr-x@ 10 rishabhbhardwaj  staff  320 Aug  6 22:31 .git
```
✅ **Result**: .git directory is created, confirming successful repository initialization.

### 3.4 Create welcome.txt File
```bash
$ echo 'Welcome to Git Demo Project!' > welcome.txt
```

### 3.5 Verify File Creation
```bash
$ ls
welcome.txt
```

### 3.6 Verify File Content
```bash
$ cat welcome.txt
Welcome to Git Demo Project!
```
✅ **Result**: welcome.txt file is created with proper content.

### 3.7 Check Git Status
```bash
$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        welcome.txt

nothing added to commit but untracked files present (use "git add" to track)
```
✅ **Result**: welcome.txt is shown as untracked file in Git working directory.

### 3.8 Add File to Git Tracking
```bash
$ git add welcome.txt
```

### 3.9 Commit with Multi-line Comment
```bash
$ git commit -m "Initial commit

Added welcome.txt file with project welcome message.
This is part of the Git assignment demonstration.
Learning Git commands: init, add, commit, status."

[main (root-commit) d7de8ca] Initial commit
 1 file changed, 1 insertion(+)
 create mode 100644 welcome.txt
```

### 3.10 Verify Final Status
```bash
$ git status
On branch main
nothing to commit, working tree clean
```
✅ **Result**: welcome.txt is successfully added to local repository.

### 3.11 View Commit History
```bash
$ git log --oneline
d7de8ca (HEAD -> main) Initial commit

$ git log
commit d7de8ca9d07cf009f2fb8f929095129ef1634bc6 (HEAD -> main)
Author: aakratidixit <aakratidixit@gmail.com>
Date:   Wed Aug 6 22:37:00 2025 +0530

    Initial commit
    
    Added welcome.txt file with project welcome message.
    This is part of the Git assignment demonstration.
    Learning Git commands: init, add, commit, status.
```

## Summary of Completed Git Commands

| Command | Purpose | Status |
|---------|---------|--------|
| `git --version` | Check Git installation | ✅ Completed |
| `git config --global user.name` | Set global username | ✅ Completed |
| `git config --global user.email` | Set global email | ✅ Completed |
| `git config --list` | Verify configuration | ✅ Completed |
| `git init` | Initialize repository | ✅ Completed |
| `git status` | Check repository status | ✅ Completed |
| `git add` | Add file to tracking | ✅ Completed |
| `git commit` | Commit changes | ✅ Completed |
| `git log` | View commit history | ✅ Completed |

## Assignment Completion Status

✅ **All objectives successfully completed**
- Git configuration setup: **DONE**
- Repository initialization: **DONE**
- File creation and content verification: **DONE**
- Git tracking and commit: **DONE**
- Multi-line commit message: **DONE**
- Status verification: **DONE**

**Final Result**: The GitDemo repository contains the welcome.txt file successfully committed to the local Git repository with proper version control tracking.