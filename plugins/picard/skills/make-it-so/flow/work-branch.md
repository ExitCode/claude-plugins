# Work branch

The feature is built on a temporary local work branch, so the branch the run started on (the target) stays untouched until the feature has passed its checks and review.

## Set up

For a new feature, with the work branch name your skill gives:

1. If the branch already exists, ask the user whether to continue the feature it belongs to (by its directory name) or to choose another name.
2. Check `git status --short`, ignoring untracked directories under `.picard/`. If the working tree is not clean, ask the user now how to handle the pending changes (e.g. commit them first as a separate baseline). Builders commit per task and cannot do that cleanly on top of foreign uncommitted changes, and asking later would stall the run.
3. The current branch becomes the target; on a detached HEAD, ask the user for one.
4. Once the tree is clean, run `git switch -c <work branch>` (local only).

## Record

Append `Branch: <work branch> into <target branch>` and `Base: <git rev-parse HEAD>` to the end of `PLAN.md` unless present; a continued run and the fixup commits rely on them.

## Continue

For a continued feature (the requirement is the name of an existing feature directory):

1. Read its `PLAN.md`.
2. With a `Branch:` line, the feature was started: switch to that branch unless already on it, since the committed tasks live there; if that fails, ask the user.
3. Without a `Branch:` line, the plan was made but never started: set up the work branch now as in Set up above, with the slug being the feature directory's name minus its date prefix and the branch prefix your skill gives, then record it as in Record above.
4. Get the task states with `grep -H '^Status:' .picard/<feature-dir>/tasks/*.md`.
5. Only for a feature that was started: a task that is still open may have been interrupted midway, so tell its builder that an earlier attempt may have left changes in the working tree.
