# Git Senior Interview Questions

Design team workflows, reason about repository internals, and verify recovery and release guarantees.

## Question 001

### Question
How would you choose between merge commits, squash merging, and rebasing for a team?

### Answer
Start with how the team reviews, reverts, and traces releases. Merge commits retain feature topology. A squash gives one rollback unit at the cost of individual ancestry on the target. Rebasing can retain a readable linear series but replaces commit identities. Document which branches may be rewritten and test the policy on a real hotfix scenario.

## Question 002

### Question
Why can CI pass on a feature branch but fail immediately after integration?

### Answer
Other changes may alter the target between the last check and the merge. Build the actual proposed integration with an identified target tip. A merge queue can serialize or batch candidates, invalidate checks when their base changes, and attach results to the tested commit or verified tree.

## Question 003

### Question
What proves which source revision produced a release artifact?

### Answer
Record the full commit object ID, build inputs, toolchain identity, and artifact digest together in trusted build metadata. An annotated or signed tag can name the release source. A tag name alone can be moved unless policy prevents it, and the same source can produce different artifacts under different build conditions.

## Question 004

### Question
What does verifying a signed tag establish, and what needs independent verification?

### Answer
Verification checks that the tag object and its target reference were signed by the corresponding key under the selected trust configuration. Bind that key to an authorized releaser, and verify that the build actually used the referenced commit. A valid tag signature alone says nothing about test results or the resulting binary's contents.

## Question 005

### Question
How do blobs, trees, commits, and refs fit together when inspecting a release?

### Answer
A blob contains file content. A tree associates entry names and modes with objects, including subtrees. A commit names the root tree, parents, and metadata. A ref supplies a mutable name. In an ordinary repository with a tracked `notes.txt` at its root, compare the object types directly.

```sh
git cat-file -t HEAD
git cat-file -t 'HEAD^{tree}'
git cat-file -t HEAD:notes.txt
```

The three lines report commit, tree, and blob. A filename comes from its tree entry.

## Question 006

### Question
Why can the same file content exist in many revisions without a separate logical blob for each revision?

### Answer
Git identifies objects by a hash of their typed content. Reusing the same blob ID lets many trees reference identical bytes. Packfiles may additionally compress related objects using deltas. Logical snapshot structure and the on-disk choice of compression are separate, so a commit is still a snapshot even when its objects are delta-compressed.

## Question 007

### Question
How does reachability determine whether an old commit can be recovered?

### Answer
Start from refs, reflogs where available, and other retained roots, then follow object links. A deleted branch can leave commits reachable through another branch or tag. An unreachable object can remain until maintenance expires or prunes it. Create a rescue ref while it is available and use independent backups for longer recovery guarantees.

## Question 008

### Question
How would you investigate reports of a corrupt repository while preserving recovery options?

### Answer
Work on a copy or snapshot and preserve the original object store. Use `git fsck --full` to identify missing links or invalid objects and distinguish these from merely dangling objects. Compare with a trusted clone or backup, recover missing objects, then recheck refs and integrity before returning the repaired copy to service.

## Question 009

### Question
What should a repository backup restore test cover?

### Answer
Restore into an isolated location and verify required branch and tag tips and representative old objects. For a hosted project, also test separate data such as pull requests, permissions, LFS objects, submodule repositories, or release artifacts according to scope. A successful clone tests only the refs and objects it receives.

## Question 010

### Question
When can a bundle serve as an offline transfer, and what do incremental bundles depend on?

### Answer
A Git bundle carries selected refs and their reachable objects, optionally excluding history the receiver already has. Verify the bundle in the recipient repository with `git bundle verify`. A missing prerequisite prevents use of an incremental bundle. Test the complete chain and separately transfer any external LFS contents.

## Question 011

### Question
How do shallow clone, partial clone, and sparse checkout address different bottlenecks?

### Answer
Shallow clone limits commit history. Partial clone can defer selected objects, for example blobs under `--filter=blob:none`, when the server supports filtering. Sparse checkout limits populated working-tree paths. These can be combined, but querying old history, fetching missing blobs while offline, and building a sparse tree have distinct constraints.

## Question 012

### Question
How would you choose an optimization for a slow monorepo checkout?

### Answer
Measure initial object transfer, object count, working-tree population, and later status or history queries separately. A commit-graph may accelerate history walks, while narrowing a checkout reduces filesystem work. Benchmark representative clean clones and daily incremental operations before imposing sparse patterns or a maintenance schedule.

## Question 013

### Question
How would you diagnose a repository that stays huge after a large binary is deleted?

### Answer
Removing the file at the tip leaves historical blobs reachable through earlier commits or tags. Inventory reachable large objects and inspect the refs that retain their history. Choose retention, future large-file handling, and any coordinated rewrite separately. Packing alone cannot discard objects still required by reachable history.

## Question 014

### Question
What happens when a team begins tracking an existing binary path with Git LFS?

### Answer
A committed pointer can replace the binary in new Git snapshots while LFS stores the real payload separately. Consumers need the pointer, object, access, and client integration. Existing reachable commits can still contain the original binary until separately migrated. Test a fresh clone and backup restore before assuming the migration is complete.

## Question 015

### Question
How do you plan a necessary rewrite of a shared repository's history?

### Answer
Identify affected refs and external consumers, agree on a write freeze or guarded cutover, and test the transformation on a separate copy. Verify intended tree differences, ref mappings, release references, and a fresh clone. Coordinate how developers migrate local work and prevent old refs from being accidentally republished.

## Question 016

### Question
A credential was committed and then deleted in the next commit. What must the team do?

### Answer
Revoke or rotate the credential first and check its actual use through the owning service. Removing it at the branch tip leaves old copies accessible. Assess refs, forks, caches, artifacts, and logs with the responsible owners before deciding on history cleanup. Verify the replacement works and the exposed credential no longer does.

## Question 017

### Question
How can automation update a local ref without overwriting a concurrent change?

### Answer
Use the expected old object ID as the third argument in `git update-ref <ref> <new-oid> <old-oid>`. The update fails if the value no longer matches. On failure reread the ref and reconsider the operation. For coordinated all-or-nothing changes to multiple local refs, use the transaction support of `git update-ref --stdin`.

## Question 018

### Question
How do you publish related refs together while guarding against competing writers?

### Answer
Check server support for `git push --atomic` when a release branch and tag must move as one transaction. Atomicity ensures all requested updates succeed together or none do. Enforce separate preconditions such as expected old values, fast-forward rules, and tag protections. Test the failure path when one update is rejected.

## Question 019

### Question
Why can a background fetch weaken a force-with-lease workflow?

### Answer
A bare `--force-with-lease` can use a remote-tracking ref as its expected value. A background fetch may update that ref to work the author never reviewed, allowing replacement of that newer tip. Capture the full reviewed old ID and use `--force-with-lease=refs/heads/topic:<expected-oid>` for the intended branch. A lease checks identity, not team approval.

## Question 020

### Question
How do you verify that a backport is complete when the release branch has different surrounding code?

### Answer
Identify the behavior and prerequisites in the original change. Cherry-pick or adapt it on the release branch, record the source ID where useful, and run a test that fails before and passes after the backport. Similar patch IDs or a clean cherry-pick cannot demonstrate that the older runtime behaves correctly.

## Question 021

### Question
How would you bisect a regression that appears only on integration builds?

### Answer
Define a reproducible test and confirm it at the chosen good and bad endpoints. For a mainline integration regression, `git bisect start --first-parent bad good` can isolate the merge that first broke that line. Compare the merge with each parent, then investigate branch commits or the conflict resolution itself.

## Question 022

### Question
When should a repository policy run in local hooks, on the server, or in CI?

### Answer
A local hook gives fast feedback but is not a universal enforcement point. Enforce non-negotiable ref policies where updates are accepted, and require CI results tied to the exact candidate when behavior must be tested. Verify how web merges, command-line pushes, bots, and emergency exceptions pass through those controls.

## Question 023

### Question
How do you choose between a submodule, a subtree, and a versioned package for a dependency?

### Answer
A submodule pins an external Git commit and preserves a separate repository workflow. A subtree includes source in the parent checkout but requires an update strategy. A package can simplify consumers while moving trust and retention requirements to a registry. Test upgrades, offline builds, and recovery of old releases for the chosen approach.

## Question 024

### Question
How would you interpret a release changelog built with `--first-parent`?

### Answer
It follows the first parent at each merge, which can expose integration points on a consistently maintained release branch. Feature commits behind merge commits may be absent from the log even though their changes shipped. For a user-facing changelog, reconcile these integration records with squash commits, reverts, release notes, and the actual tree difference.

## Question 025

### Question
How would you validate a migration between Git hosting providers?

### Answer
Compare a manifest of intended branch and tag names and object IDs, including peeled targets of annotated tags when relevant. Rehearse a fresh clone, CI checkout, authorized push, and a rejected protected-branch update. Transfer hosting metadata and external objects through their own mechanisms, then reconcile final changes at cutover.
