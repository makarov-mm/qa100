# Git Middle Interview Questions

Read a commit graph, choose an integration strategy, and recover evidence when history or a test result is surprising.

## Question 001

### Question
Why do two-dot and three-dot notation mean different things in `log` and `diff`?

### Answer
`git log A..B` selects commits reachable from B but not A. `git log A...B` selects commits unique to either side. `git diff A B` or `git diff A..B` compares the endpoint trees. `git diff A...B` compares a merge base with B, making it directional.

## Question 002

### Question
How do you determine whether a specific fix commit is in a release by ancestry?

### Answer
`git merge-base --is-ancestor fix release` exits 0 when fix is reachable from release and 1 when it is not. Treat other exit codes as errors. A cherry-picked or squashed equivalent can deliver the change with a different ID, so a negative ancestry test alone cannot establish that the bug persists.

## Question 003

### Question
What are the parents of a merge commit and how do you compare against each?

### Answer
For a regular two-parent merge, the first parent is the old tip of the branch where the merge was made and the second is the merged tip. To inspect what a merge named `integration` added relative to each parent, compare its tree twice.

```sh
git diff 'integration^1' integration
git diff 'integration^2' integration
```

Differences can include manual conflict resolutions that were in neither parent.

## Question 004

### Question
How can you inspect both versions of a conflicted file without relying on markers?

### Answer
`git ls-files -u -- file.txt` lists unmerged index entries. In a typical content conflict, `git show :1:file.txt` shows the base, `:2:file.txt` the current side, and `:3:file.txt` the other side. Some conflicts lack a stage, for example when a path was added or deleted on one side.

## Question 005

### Question
Why do “ours” and “theirs” surprise people during rebase?

### Answer
A rebase checks out the new base and replays topic commits onto it. During a normal replay conflict, stage 2 (“ours”) is the history built on the new base and stage 3 (“theirs”) is the topic change being replayed. Inspect both contents and the intended change before accepting an entire side.

## Question 006

### Question
How can you use interactive rebase to polish a private series of commits?

### Answer
Run `git rebase -i <base>` and select actions such as reword, edit, fixup, or reorder. A fixup folds a later change into the preceding entry. Test the final tree and meaningful intermediate commits because reordering can change which assumptions hold. Preserve an old tip if you need to compare series.

## Question 007

### Question
How does `rebase --onto` move only the second part of a stacked branch?

### Answer
Suppose `topic-b` was built on `topic-a`, and the saved ref `old-a` still names A's tip where B began. `git rebase --onto main old-a topic-b` replays the B-only commits onto main in a simple linear stack. Use the actual fork boundary and verify that B no longer requires unmerged A changes.

## Question 008

### Question
How do you compare a revised patch series with its previous version?

### Answer
Keep references to both versions and run `git range-diff old-base..old-tip new-base..new-tip`. It matches likely corresponding patches and highlights changes between them, including reordered or dropped commits. Also compare final behavior because patch pairing is a heuristic.

## Question 009

### Question
How does reverting a merge affect a later attempt to merge the same feature?

### Answer
`git revert -m 1 <merge>` creates an inverse against the first parent's view. The original feature commits remain ancestors, so merging the old branch again does not automatically restore their content. Decide whether to revert the revert or build corrected changes on current history.

## Question 010

### Question
How do you start and finish a binary search for a regression?

### Answer
Choose an ancestor known to pass and a descendant known to fail the same check. With those commits tagged `good` and `bad`, start the search as follows.

```sh
git bisect start bad good
```

Test each selected checkout and mark it with `git bisect good` or `git bisect bad` until a culprit is reported. Use `git bisect reset` to return to the original checkout and inspect the candidate's patch.

## Question 011

### Question
How should an automated `git bisect run` test report an unbuildable revision?

### Answer
Return 0 for good, 1–127 except 125 for bad, and 125 for skip. Check that the script distinguishes setup failures from the regression being investigated. Skips near the boundary can leave several candidates. Re-run the test on the reported commit and its relevant parent to confirm the transition.

## Question 012

### Question
What do `git log -S` and `git log -G` answer?

### Answer
`-Stext` finds patches where the number of occurrences of the specified string changes in a file. `-G<regex>` examines added or removed lines matching the pattern. Moving a matching line within one file can leave its count unchanged while still showing up with `-G`.

## Question 013

### Question
What can `git rerere` reuse when a long-lived branch hits the same conflict repeatedly?

### Answer
With rerere enabled, Git records conflicted content and the resolution you supplied. A later matching conflict can reuse that resolution. Review the resulting diff and tests because the same textual conflict can now have a different semantic answer.

## Question 014

### Question
How should you use a linked worktree for parallel testing?

### Answer
A linked worktree has its own checkout, index, and HEAD, while sharing objects and most refs with the main repository. Use a distinct branch or detached checkout for the parallel run. Inspect registrations with `git worktree list` and remove a finished clean worktree using `git worktree remove <path>`.

## Question 015

### Question
How do attributes prevent inconsistent line endings across platforms?

### Answer
A versioned `.gitattributes` defines path-specific treatment, such as `*.sh text eol=lf`. Text normalization can change the stored representation independently of a user's checkout settings. Apply an agreed policy in a dedicated change and inspect `git add --renormalize .` results before committing.

## Question 016

### Question
When would you use `git format-patch` with `git am` instead of `git diff` with `git apply`?

### Answer
Format-patch exports a commit series with authorship and messages, and am creates commits from that mail-formatted series. An ordinary diff describes content changes and apply normally applies them without committing. A reconstructed commit can have a different ID despite retaining author and message.

## Question 017

### Question
How do you discover which remote refs an unusual clone actually fetches?

### Answer
Inspect `git config --get-all remote.origin.fetch`. A conventional mapping takes remote heads into local refs under `refs/remotes/origin/`. A single-branch clone or custom refspec may fetch fewer refs. An absent remote-tracking ref is not proof that the server lacks the branch.

## Question 018

### Question
Why does deleting a local remote-tracking branch not delete the server's branch?

### Answer
They are separate refs in separate repositories. Fetching can recreate the local one while the remote still advertises it. `git fetch --prune origin` cleans obsolete destinations of the configured fetch refspecs. Inspect custom refspecs first, especially if tags map into a shared local namespace.

## Question 019

### Question
Why is `git push --force-with-lease` preferable to an unconditional force for an agreed rewrite?

### Answer
A lease makes replacement conditional on the remote ref still having an expected value. With an implicit expectation Git usually consults a local remote-tracking ref, which a background fetch can refresh. For a reviewed rewrite, record the exact expected old object ID and use an explicit lease for that one ref.

## Question 020

### Question
How would you recover just one old file into the working tree for inspection?

### Answer
Choose a known commit, then use `git restore --source=<commit> --worktree -- path` in a clean worktree or after preserving local edits. Inspect the diff and stage it only if you intend to keep it. For read-only inspection, `git show <commit>:path` avoids writing anything.

## Question 021

### Question
When is a shallow clone a poor fit for a CI job?

### Answer
A depth-limited clone can omit the merge base or an older passing revision needed for changelog generation or bisect. In CI, confirm both refs and enough history are present before comparing. Deepen or unshallow the clone as appropriate, and fetch the target ref if it was never included.

## Question 022

### Question
How does a submodule pin a dependency, and why can it fail for another developer?

### Answer
The superproject stores a gitlink naming an exact commit in another repository, plus configuration such as a URL in `.gitmodules`. Publish the referenced dependency commit where consumers can fetch it before publishing the superproject update. A local checkout with extra objects can conceal a missing remote commit.

## Question 023

### Question
What makes a `git clean` preview valuable in a build directory?

### Answer
`git clean -nd` lists untracked files and directories that would be removed with corresponding force options. Ignored files require different flags, so preview with matching scope before any removal. Git normally has no copy of an untracked file to restore. A fresh disposable worktree is often simpler for a clean build.

## Question 024

### Question
How do you tell whether two branches contain equivalent patches with different IDs?

### Answer
`git cherry -v upstream topic` classifies topic commits by patch equivalence against upstream. This can reveal a cherry-picked fix that an ancestry test missed. Read the actual diff and run tests because squashing, conflict resolutions, and context differences complicate a one-to-one mapping.

## Question 025

### Question
What should you verify when a merge succeeds without textual conflicts?

### Answer
Build and run tests at the resulting merge tip, particularly where both branches changed the same interface indirectly. One branch may rename a configuration key while another introduces a caller using the old name in a different file. Git can merge those files cleanly and still produce a broken program.
