---
name: report
description: >-
  Read the session handoff in handoff.md at the start of a session, check it
  against git and the project, and brief the user on where the work stands
  and where it continues, including the command for each open make-it-so run
  or kept worktree. Changes nothing.
disable-model-invocation: true
effort: medium
---

# Report

The officer reports to the bridge: read the handoff a previous session left, check it against reality, and brief the user. This command changes nothing: no edits, no commits, no work on a next step.

## Location

`handoff.md` lives in the parent directory of `git rev-parse --path-format=absolute --git-common-dir`, which is the main checkout root, also when the session runs in a linked worktree. If that common directory's name is not `.git` (in a submodule), use `git rev-parse --show-toplevel` instead. Outside a git repository, it lives in the current working directory.

## Steps

1. Read `handoff.md` completely, and the project instructions if they are not loaded yet. If there is none, say so and offer to create one with `/picard:you-have-the-bridge`, and stop. Where you need to know which section holds what (the handoff may use translated headings), see `../you-have-the-bridge/template.md` (relative to this file).
2. **Check it against reality:**
   - commits made after the last change to `handoff.md` that it does not reflect (`git log -1 --format=%H -- handoff.md`; if that is empty, the commits since the file's modification time);
   - uncommitted changes (`git status`);
   - whether key paths from the quick start still exist;
   - if a test command is documented and cheap, run it and compare the result with the stated figures;
   - open picard runs and kept worktrees, found as in `../you-have-the-bridge/picard-runs.md` (relative to this file), against those under "Current focus": runs finished since, new ones, changed task states.
3. **Brief the user** in a few lines:
   - where the project stands (three to five bullets);
   - discrepancies between handoff and reality, if any;
   - for each open picard run or kept worktree: feature directory, task states and the command that continues it;
   - the proposed next steps from the handoff;
   - open questions that need the user's decision.
4. Do not start working on a next step until the user chooses one, unless they already said what to do. If the discrepancies are significant, offer to update the handoff with `/picard:you-have-the-bridge`.
