# Git

100 interview questions and worked answers about Git. Branches such as `main` and `feature/menu`, tags such as `good` and `bad`, and the remote `origin` are example names. Substitute the corresponding refs in your repository. Use a disposable clone for exercises that rewrite history or discard edits.

| Level | Questions | Practice |
| --- | ---: | --- |
| [Junior](Junior.md) | 25 | Follow a file from the working tree into a commit, then publish a branch. |
| [JuniorPlus](JuniorPlus.md) | 25 | Integrate changes, resolve conflicts, undo mistakes, and recover a branch tip. |
| [Middle](Middle.md) | 25 | Compare commit ranges, move a patch series, bisect a regression, and work across repositories. |
| [Senior](Senior.md) | 25 | Design release policies, maintain large repositories, and test recovery and migration. |

### Reading paths

- **A commit contains the wrong edit.** Inspect the [staged and unstaged diffs](Junior.md#question-007), then choose between [amending unpublished work](JuniorPlus.md#question-007) and [reverting a published commit](JuniorPlus.md#question-008).
- **A regression appeared after integration.** Inspect the [merge against each parent](Middle.md#question-003), [bisect between known outcomes](Middle.md#question-010), or [search the release branch's first-parent history](Senior.md#question-021).
- **An upstream branch was rewritten.** Compare [commit ranges and tree diffs](Middle.md#question-001), recover a [previous local tip](JuniorPlus.md#question-012), and inspect the [expected value used by a push lease](Senior.md#question-019).

### Git documentation

The [revision syntax reference](https://git-scm.com/docs/gitrevisions) and [diff manual](https://git-scm.com/docs/git-diff) explain how the same notation is interpreted by history walks and tree comparisons. The manuals for [rebase](https://git-scm.com/docs/git-rebase), [bisect](https://git-scm.com/docs/git-bisect), and [push](https://git-scm.com/docs/git-push) cover replay, regression searches, and guarded ref updates.
