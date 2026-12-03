# Git JuniorPlus Interview Questions

Handle everyday collaboration, undo mistakes, and explain how a command changes the index, working tree, and history.

## Question 001

### Question
What is a fast-forward merge?

### Answer
When the current tip is an ancestor of the incoming tip, Git can advance the current branch to the incoming commit without creating a merge commit. `git merge --ff-only feature` requires that relationship or an already-integrated tip. This policy makes divergence visible to the person integrating.

## Question 002

### Question
How does a three-way merge combine divergent work?

### Answer
Git compares each tip with a merge base to identify changes made on each side. Independent changes can combine automatically. A regular successful merge of divergent branches creates a commit with the old current tip and the incoming tip as parents. Identical edits on both sides need not conflict.

## Question 003

### Question
How does rebasing a private branch differ from merging the target into it?

### Answer
Rebase reapplies the branch's changes on a new base, typically creating replacement commits with new parents and IDs. A merge joins the two existing histories through a merge commit when they have diverged. Rebasing private work can simplify review. Shared consumers of old IDs need coordination.

## Question 004

### Question
What is a squash merge, and what history does it leave?

### Answer
`git merge --squash feature` prepares the combined result in the index and working tree. When you commit it, the previous tip of the current branch is its only parent. The feature tip does not become an ancestor through that commit. That is why a branch can still appear unmerged even after all its changes have shipped.

## Question 005

### Question
A push was rejected as non-fast-forward. What should you inspect first?

### Answer
Fetch and compare your local branch with its remote-tracking ref. For example, `git log --left-right --oneline HEAD...origin/main` shows commits unique to either side. Decide whether to integrate them, switch targets, or coordinate an intentional rewrite. A rejected push alone is no reason to replace the remote tip.

## Question 006

### Question
How do you split unrelated edits to one tracked file into separate commits?

### Answer
Run `git add -p -- path/to/file`, stage the hunks for the first logical change, and inspect `git diff --cached`. Split or edit a hunk if changes touch neighboring lines. Commit that staged snapshot, then review and stage the remaining edits for the second commit.

## Question 007

### Question
How do you correct the last unpublished commit message?

### Answer
`git commit --amend -m "Corrected message"` creates a replacement tip. Check the index first because staged changes also enter the amended commit. If the commit was already reviewed or fetched, assess whether publishing a replacement is worth disrupting consumers of its old ID.

## Question 008

### Question
How do you reverse a faulty commit on a branch teammates already use?

### Answer
Prefer a new inverse commit when history must remain shared. Starting from a clean branch whose last ordinary commit is the one to undo, run the following.

```sh
git revert --no-edit HEAD
git log -2 --oneline
```

The old commit remains an ancestor. Review the resulting tree and run relevant tests because later changes or dependencies may affect the desired fix.

## Question 009

### Question
How do `reset --soft`, `--mixed`, and `--hard` differ on a checked-out branch?

### Answer
For a commit target, all three move the branch tip. Soft leaves the index and working tree as they were. Mixed also resets the index to the target. Hard additionally resets tracked working files and can remove untracked paths that obstruct checkout. Inspect the worktree and preserve needed edits before choosing a mode.

## Question 010

### Question
How can you temporarily set aside work including a newly created untracked file?

### Answer
`git stash push -u -m "Draft menu"` saves tracked edits and untracked files, then clears the saved changes from the working state. Apply the entry with `git stash apply` and inspect the result before dropping it. Ignored files require different handling, and applying onto changed code can conflict.

## Question 011

### Question
What is detached HEAD, and how do you keep commits made there?

### Answer
HEAD points directly to a commit instead of a branch. You can experiment and commit normally, but switching away may leave the tip without a named branch. While still there, create one with `git switch -c experiment`. If you have already switched, look for the old tip in the local reflog.

## Question 012

### Question
How can a reflog help you recover a branch tip after an accidental reset?

### Answer
`git reflog show HEAD` lists recently recorded local movements. Inspect the candidate commit with `git show` and create a new branch at its ID before deciding what to restore. Reflogs are local and expire, so recovery depends on the record and object still being available.

## Question 013

### Question
How do you apply a single fix from another branch?

### Answer
`git cherry-pick <commit>` applies the change introduced by that commit to the current branch and usually records a new commit. Check for prerequisite changes and run the relevant tests. If the patch conflicts, resolve and continue or use `git cherry-pick --abort` to abandon the operation.

## Question 014

### Question
How do you identify unresolved paths during a merge?

### Answer
`git status` summarizes conflicts and `git diff --name-only --diff-filter=U` lists unresolved paths. Resolve each path's intended file content or deletion, stage the decision, and check both the staged result and tests before `git merge --continue`.

## Question 015

### Question
How can you back out of an in-progress merge or rebase?

### Answer
Use `git status` to identify the operation. `git merge --abort` attempts to reconstruct the pre-merge state. `git rebase --abort` returns to the original branch position from the start of the rebase. Beginning with unrelated edits already present can complicate recovery, particularly for a merge.

## Question 016

### Question
What is an upstream branch and how do you inspect it?

### Answer
It is the configured branch used by commands such as argument-free pull and status comparisons. `git branch -vv` shows upstreams and available ahead/behind information. A branch can track a different name, and its push destination can be configured independently.

## Question 017

### Question
When does Git detect a file rename?

### Answer
Commits store trees of paths and contents. Diff and merge machinery can infer a rename from a deletion and a similar addition. `git mv` conveniently updates the working tree and index, but `git diff -M` can also detect a move made with ordinary filesystem tools.

## Question 018

### Question
Why can a file still appear after you add an ignore pattern?

### Answer
A tracked file remains visible to Git. For an untracked path, the pattern may be overridden, scoped to another directory, or miss the actual spelling. `git check-ignore -v -- path` identifies the matching rule for an ignored untracked path. Use `git ls-files -- path` to check tracking.

## Question 019

### Question
How do you compare a file against another branch without switching branches?

### Answer
For a committed file at the same path on both tips, use `git diff main HEAD -- path/to/file`. To read the file directly from the other branch, use `git show main:path/to/file`. These commands leave local edits untouched.

## Question 020

### Question
How can you find commits that changed a specific file?

### Answer
`git log -- path/to/file` limits history by path. For a single file that moved, try `git log --follow -- path/to/file`. Rename detection is heuristic and history simplification can hide relevant context, so inspect older names and merge parents when tracing a difficult change.

## Question 021

### Question
How should you use `git blame` when investigating confusing behavior?

### Answer
Use the annotated lines to find a candidate commit, then open its patch and message and follow the history before it. The most recent editor may only have reformatted or moved the line. The useful outcome is understanding the reason for the behavior and finding a regression test.

## Question 022

### Question
How do you distinguish a pull request from a Git branch?

### Answer
A branch is a Git ref. A pull request is a hosting-service record proposing integration, often with comments, approvals, and checks. Pushing new commits to its source branch typically updates the review. Cloning the repository does not by itself copy the review discussion.

## Question 023

### Question
How do you list commits present on a feature branch but absent from main?

### Answer
With local refs named `main` and `feature/menu`, use these read-only commands.

```sh
git log --oneline main..feature/menu
git diff main...feature/menu
```

A commit reachable from both tips is excluded from the log. The diff starts at a merge base, so main-only edits since the branches diverged are absent from this branch-side patch.

## Question 024

### Question
How do you keep an urgent fix independent from unfinished feature work?

### Answer
Start the fix at the intended release or main tip. If your working tree contains unrelated edits, a second worktree can keep them in place: `git worktree add -b fix/menu ../menu-fix main`. Commit and test the fix in that directory, then integrate through the normal review process.

## Question 025

### Question
What makes a small commit useful to reviewers and future debugging?

### Answer
Group a coherent change with its directly related tests. Explain why behavior changes when the patch itself only shows how. For example, keep a broad whitespace cleanup separate from a one-line parsing fix so review, revert, and bisect can isolate the behavior change.
