---
name: all-hands-battle-stations
description: >-
  Build one feature or one fix per session in a git worktree of its own through
  the make-it-so orchestrator: ignored files copied in and dependencies
  installed there, make-it-so's flow for a feature or engage's for a fix, then
  a fast-forward of the work branch into the branch the main checkout is on.
argument-hint: "[feature, requirement or problem to fix | feature-dir]"
disable-model-invocation: true
effort: medium
---

# All hands to battle stations

You orchestrate one feature or one fix in a git worktree of its own, so that other sessions can build other features in the same repository at the same time. A planner subagent turns the requirement into a short plan, builder subagents implement it, a runner executes the checks, and a reviewer checks the result at the end. You hold the thread between them, and you set up, enter, leave and integrate the worktree.

Requirement: $ARGUMENTS

If nothing follows "Requirement:", it is what the user described in the conversation.

The steps below each name a flow file that holds the rules of that step; they are shared with picard's other commands, and the parameters given here fill the places where the commands differ. Read `${CLAUDE_SKILL_DIR}/../make-it-so/flow/orchestration.md` now: its rules hold for the whole run. The worktree parts are in `${CLAUDE_SKILL_DIR}/worktree.md`. Read each step's file when you reach the step, and read a file again whenever its content is no longer in view, for instance after the conversation was compacted.

## Authorisation

Invoking this skill is the user's explicit request to work in a git worktree: to create it with `git worktree add`, enter it with `EnterWorktree` and leave it with `ExitWorktree` (`keep`), as `worktree.md` describes. It is also the user's request for the local `rebase --autosquash` of the run's own work branch, the fast-forward into the target, removing the run's own worktree and deleting its own work branch, so project rules that reserve rewriting history and merging for the user's request do not stop the run. Pushing is never part of the run.

## Preconditions

Check both, also for a continued run:

1. `git rev-parse --path-format=absolute --git-dir --git-common-dir` prints the same path twice, so the session is in the main checkout.
2. `EnterWorktree` and `ExitWorktree` are available; load them with ToolSearch if they are deferred. Claude Code drops both while `permissions.blockWritesOutsideWorkingDirectories` is on.

If either fails, tell the user to start the command from the main checkout, or to use `/picard:make-it-so` or `/picard:engage`, which work in any checkout, and stop.

## 1. Feature directory

If the requirement is nothing but a `<feature-dir>` whose worktree `<main checkout>/.claude/worktrees/<feature-dir>` is listed by `git worktree list --porcelain`, follow Continue in `worktree.md`, then go on with step 4.

Otherwise follow `${CLAUDE_SKILL_DIR}/../make-it-so/flow/feature-dir.md`. Its continued case also follows Continue in `worktree.md`, then goes on with step 4. A new `<feature-dir>` must not exist under `.claude/worktrees/` either; if it does, ask as `feature-dir.md` does.

For a new run, decide here whether it is a fix or a feature: a requirement that reports a problem to fix is a fix, anything else is a feature. If it could be either, ask, together with any question `feature-dir.md` raises.

## 2. Work branch

Follow Set up in `worktree.md` with the work branch `feat/<slug>` for a feature or `fix/<slug>` for a fix.

## 3. Plan

Follow `${CLAUDE_SKILL_DIR}/../make-it-so/flow/plan.md`, then Record in `${CLAUDE_SKILL_DIR}/../make-it-so/flow/work-branch.md`.

## 4. Build

Follow `${CLAUDE_SKILL_DIR}/../make-it-so/flow/build.md`.

## 5. Check

Follow `${CLAUDE_SKILL_DIR}/../make-it-so/flow/check.md` with the scope `all` for a feature, or `block A` for a fix, here and for every re-run:

> Checks: `.picard/<feature-dir>/CHECKS.md`
>
> Run: <all | block A>

## 6. Review

**A feature**: dispatch one reviewer (`subagent_type: picard:reviewer`) with `opus`/`high` by default, or `opus`/`xhigh` for a very complex feature (a `fable` task, more than about six tasks, or changes across several modules); `max` only on the user's explicit request. A fresh agent that sees the whole change finds more than builders checking their own part.

> Feature: `.picard/<feature-dir>/`

**A fix**: the review is limited to the fix site. Dispatch one reviewer (`subagent_type: picard:reviewer`, `opus`/`medium`) in its re-check form, with `Base:` from `PLAN.md` as the reviewed state and the reported problem as the finding to check, so that it looks only at `git diff <Base>..HEAD` and whether the fix introduced a defect:

> Re-check: `.picard/<feature-dir>/`
>
> Reviewed at: `<Base from PLAN.md>`
>
> <numbered: each reported problem, phrased as the observable behaviour that must hold, covered by a test>

Then follow `${CLAUDE_SKILL_DIR}/../make-it-so/flow/review-fixes.md`. Re-run the checks after fixes with scope `block A`; for a feature, `all` if block B was skipped or a finding concerned performance.

## 7. Integrate and report

1. Follow steps 1–5 of `${CLAUDE_SKILL_DIR}/../make-it-so/flow/integrate.md`, inside the worktree.
2. Follow Integrate in `worktree.md` instead of its step 6.
3. Give the Report of `integrate.md`, with the additions in `worktree.md`.

Wherever `integrate.md` says to keep the branch, follow Leave in `worktree.md` instead. So does every other stop without integration, in any step: failed checks, open findings, a failed install, the user's stop or a pause. The run never ends inside the worktree.
