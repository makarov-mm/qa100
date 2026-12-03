# Git Junior Interview Questions

Follow a change from the working tree to a commit and then to a shared repository.

## Question 001

### Question
What does Git let you do when you are offline?

### Answer
In an ordinary full clone, you can inspect local history, create branches, compare snapshots, and make commits without a network connection. Those commits remain in your repository until you transfer them. Fetching changes from someone else's server or pushing your own changes requires access to that remote.

## Question 002

### Question
How do Git and a repository hosting service differ?

### Answer
Git is the version-control system that stores commits and updates references. A hosting service can hold a remote Git repository and add code review, permissions, and CI. Two local repositories can exchange commits directly even when neither has a hosting account.

## Question 003

### Question
When would you use `git init` and when would you use `git clone`?

### Answer
Use `git init` to create a repository in a new or existing directory. Existing files still need to be added and committed. Use `git clone` to start from another repository's history and refs. A normal clone also creates a working tree and configures a remote usually named `origin`.

## Question 004

### Question
What are the working tree, index, and HEAD?

### Answer
The working tree contains the files you edit. The index, also called the staging area, holds the proposed next snapshot. `HEAD` identifies the current checkout, usually through a branch. You can have three different versions of one file at once: committed, staged, and edited again.

## Question 005

### Question
What does `git status --short` tell you about a file marked `MM`?

### Answer
The first column describes the index relative to HEAD, and the second describes the working tree relative to the index. `MM` on an ordinary tracked file means one change is staged and further edits are unstaged. A normal commit would include only the staged version.

## Question 006

### Question
What exactly does `git add` stage?

### Answer
It updates the index with the selected path's content at that moment. If you edit the file again, Git keeps the previously staged version until you add the new edits. Specifying a path such as `git add -- notes.txt` makes the intended scope explicit.

## Question 007

### Question
How do you review both staged and unstaged edits before committing?

### Answer
For a tracked file named `notes.txt`, review both boundaries.

```sh
git diff -- notes.txt
git diff --cached -- notes.txt
```

The first diff compares the working copy with the index. The second compares the index with HEAD. A clean first diff can therefore coexist with a nonempty second diff.

## Question 008

### Question
What information does a commit record?

### Answer
A commit refers to the project tree and its parent commits, and records a message plus author and committer metadata. The first commit has no parent. The commit ID identifies the commit object, so changing the message can give it a new ID even when all file contents are identical.

## Question 009

### Question
How do you make a commit containing just one of two changed files?

### Answer
Stage only the intended file, inspect `git diff --cached`, then run `git commit -m "Describe the change"`. Review the entire staged diff because previously staged files would also be included. The other file's unstaged edits stay in the working tree.

## Question 010

### Question
What does a branch name point to?

### Answer
A local branch is a movable reference to a commit. Later commits made while that branch is checked out advance its tip. Forking a branch starts another reference at an existing commit and does not duplicate the whole project directory.

## Question 011

### Question
How do you start a feature branch and check which branch is active?

### Answer
From the commit that should become the starting point, run these commands. Choose a new branch name.

```sh
git switch -c feature/menu
git branch --show-current
```

The first command creates and switches to the branch in one step. The second prints its name. Creating the branch by itself makes no commit.

## Question 012

### Question
Why might Git refuse to switch branches when you have uncommitted changes?

### Answer
Updating files for the destination could overwrite your local edits. Inspect `git status`, then save the work in a commit or stash if needed. If the edits can be carried across without being overwritten, Git may allow the switch and leave them present on the other branch.

## Question 013

### Question
What is a remote, and does `origin` mean the authoritative repository?

### Answer
A remote is a named configuration for accessing another repository. `origin` is the conventional name created by clone and can refer to a personal fork. Inspect `git remote -v` to see the configured fetch and push URLs before publishing.

## Question 014

### Question
What is the difference between `main` and `origin/main`?

### Answer
`main` is a local branch you can advance by committing. `origin/main` is a locally stored remote-tracking ref recording a known state of the branch on origin. The server may have moved since your last fetch. Read the actual configured branch names for the repository.

## Question 015

### Question
What does `git fetch origin` change?

### Answer
It transfers needed objects and updates the local refs selected by the remote's fetch configuration, ordinarily including remote-tracking branches. A normal fetch leaves your current local branch and working files in place. You can inspect the incoming commits before integrating them.

## Question 016

### Question
What does `git pull --ff-only` do on a tracking branch?

### Answer
It fetches and attempts to fast-forward to the configured upstream. If both sides have new commits and neither tip contains the other, it stops without integrating them. The updated remote-tracking refs remain available to inspect before choosing a merge or rebase.

## Question 017

### Question
How do you publish a new local branch and set its upstream?

### Answer
With `feature/menu` checked out and permission to create it on origin, run `git push -u origin feature/menu`. On success the local branch tracks the remote branch, enabling useful ahead/behind reporting and convenient later pulls. Remote policies can still require review before integration.

## Question 018

### Question
How do you read a compact picture of local branch history?

### Answer
`git log --oneline --graph --decorate --all` shows commit summaries, parent connections, and local reference labels. Look for the labels on the tips and follow graph edges toward their shared ancestors. The view reflects refs present locally, so fetch first when remote freshness matters.

## Question 019

### Question
How do you inspect the change introduced by one ordinary commit?

### Answer
Use `git show <commit>` to read its metadata, message, and usually its patch against its parent. To inspect just the stored contents of a file at that commit, use `git show <commit>:path/to/file`. Neither command changes your checkout.

## Question 020

### Question
What belongs in a project's `.gitignore`?

### Answer
Add patterns for untracked artifacts that contributors should usually leave out, such as a build directory. A tracked file continues to be tracked after its name is added. If it should become local-only, review whether removing it from the index is appropriate for every checkout.

## Question 021

### Question
How do you unstage a file while keeping the edits on disk?

### Answer
In a repository with an existing HEAD commit, use `git restore --staged -- notes.txt`. This restores the index entry from HEAD and leaves the working file intact. If the file was newly added, it becomes untracked again unless an ignore rule hides it.

## Question 022

### Question
How do you discard only the unstaged edit to a tracked file?

### Answer
First inspect `git diff -- notes.txt`. If the edit really is disposable, `git restore --worktree -- notes.txt` copies the index version into the working tree. A previously staged edit survives. Uncommitted text overwritten this way may have no copy in Git.

## Question 023

### Question
What is a merge conflict, and when is it resolved?

### Answer
It occurs when Git needs a human decision to combine changes, for example when both branches replaced the same line differently. Edit the file to the intended result, stage it, and finish the merge. Removing conflict markers alone does not mark the index entry resolved.

## Question 024

### Question
What is a tag used for?

### Answer
A tag gives a commit a stable name, commonly a release version. A lightweight tag is just a reference. An annotated tag adds a tag object with a message and tagger metadata and can carry a signature. Push the intended tag explicitly when publishing a release.

## Question 025

### Question
How do you find out which exact change you are about to send for review?

### Answer
Fetch the target, inspect the commits unique to your branch, and compare the branch with its merge base with the target. For a feature targeting `origin/main`, `git log --oneline origin/main..HEAD` lists commits and `git diff origin/main...HEAD` shows the branch-side changes. Uncommitted edits are absent from both.
