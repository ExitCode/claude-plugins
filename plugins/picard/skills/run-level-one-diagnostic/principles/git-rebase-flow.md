# Git rebase flow

A branch is brought up to date by rebasing it onto main, and it reaches main without a merge commit. The history of main stays linear, which makes it readable, bisectable and easy to revert.

## Rules

- To pick up changes from main, the branch is rebased onto main. Main is not merged into the branch.
- A branch is integrated by fast-forward, rebase-merge or squash-merge, so that main gets no merge commits.
- Before review and before integration, the branch's commits are tidied: each remaining commit is a coherent step that builds and passes its tests. Fixup and work-in-progress commits are squashed into the commits they belong to.
- Rewriting history is limited to one's own unmerged branch. After a rebase, the push uses `--force-with-lease`, never a plain force push.
- The history of main is never rewritten.

## As an agent

These rules describe how the team's history is shaped. Carrying them out is the user's decision, because rewriting history and pushing are hard to undo and affect other people's work.

- Don't rebase, amend, squash, reset, force-push or push on your own initiative. Do it only when the user asks for exactly that, or leave it to the user.
- When you are asked to commit, add new commits. If a change belongs to an earlier commit of the branch, make it a `fixup!` commit so the user can squash it.
- If the branch is behind main, contains merge commits or needs tidying, say so and name the commands the user could run.
- Before a history rewrite you were asked to do, state what will change and make sure the old state can be recovered.

## What a violation looks like

- Merge commits on main, or merge commits from main inside a feature branch.
- A branch that is behind main when it is proposed for integration.
- `fixup!`, `squash!` or `wip` commits that reach main.
- Commits in a branch that only repair an earlier commit of the same branch.

## Checking

This is checkable from history. In a repository, count merge commits in the recent history of the default branch with `git log --merges --first-parent`, and look for `fixup!` or `wip` subjects there. On a branch, look for merge commits between the base and `HEAD`, count how far the branch is behind the default branch with `git rev-list --count HEAD..origin/<default branch>`, and check whether its commits are coherent steps. A branch that is still being worked on may contain fixup commits; note them as something to tidy before the merge.
