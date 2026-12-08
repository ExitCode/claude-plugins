# picard runs

This applies only if `<root>/.picard/` or `<root>/.claude/worktrees/` exists, `<root>` being the main checkout root where `handoff.md` lives. Otherwise skip it.

## Find them

1. **Open runs:** feature directories `<root>/.picard/<feature-dir>/` and `<root>/.claude/worktrees/*/.picard/<feature-dir>/` that hold a `PLAN.md` and no `RESULT.md`. A `RESULT.md` marks a finished run.
2. For each, read the `Branch:` line of `PLAN.md` (`Branch: <work branch> into <target>`; missing for a plan that was never started) and the task states with `grep -H '^Status:' <feature dir>/tasks/*.md` (`open`, `done`, `blocked`, `failed`).
3. **Kept worktrees:** the entries of `git worktree list --porcelain` whose `worktree` path lies under `<root>/.claude/worktrees/`. The directory name is the feature directory. A kept worktree counts even if its plan directory has a `RESULT.md`: a stopped worktree run writes one and can still be continued.

## Continue command

All run from the main checkout; the first matching row applies:

| Case | Command |
|---|---|
| Kept worktree under `<root>/.claude/worktrees/<feature-dir>` | `/picard:all-hands-battle-stations <feature-dir>` |
| `Branch: fix/…` | `/picard:engage <feature-dir>` |
| Any other `Branch:` line | `/picard:make-it-so <feature-dir>` |
| No `Branch:` line (a plan made by number-one) | `/picard:make-it-so <feature-dir>`, or `/picard:engage` / `/picard:all-hands-battle-stations` with it if the user prefers |

## Record

Under "Current focus", one item per run or kept worktree: feature directory, branch, task states (e.g. "3 done, 1 blocked, 2 open"), and the continue command. Drop items for runs that have finished since the last update.
