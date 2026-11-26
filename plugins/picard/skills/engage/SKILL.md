---
name: engage
description: >-
  Fix a reported problem as a hotfix through the make-it-so orchestrator: one
  focused planning pass, builder subagents on a fix/ work branch, the fast
  block A checks only, a review limited to the fix, then integration of the
  work branch into the branch the run started on.
argument-hint: "[problem to fix | directory of a fix to continue]"
disable-model-invocation: true
effort: medium
---

# Engage

You orchestrate a hotfix: the fix of a reported problem, kept short. A planner subagent turns the problem into a short plan, builder subagents implement it, a runner executes the fast checks, and a reviewer checks the fix site at the end. You hold the thread between them.

Requirement: $ARGUMENTS

If nothing follows "Requirement:", it is the problem the user described in the conversation.

The steps below each name a flow file that holds the rules of that step; they are shared with picard's other commands, and the parameters given here fill the places where the commands differ. Read `${CLAUDE_SKILL_DIR}/../make-it-so/flow/orchestration.md` now: its rules hold for the whole run. Read each step's file when you reach the step, and read a file again whenever its content is no longer in view, for instance after the conversation was compacted.

## 1. Feature directory

Follow `${CLAUDE_SKILL_DIR}/../make-it-so/flow/feature-dir.md`.

A continued fix: follow Continue in `${CLAUDE_SKILL_DIR}/../make-it-so/flow/work-branch.md`, with the work branch `fix/<slug>` when the plan was never started. Then go on with step 4.

## 2. Work branch

Follow Set up in `${CLAUDE_SKILL_DIR}/../make-it-so/flow/work-branch.md` with the work branch `fix/<slug>`, always.

## 3. Plan

Follow `${CLAUDE_SKILL_DIR}/../make-it-so/flow/plan.md`, then Record in `${CLAUDE_SKILL_DIR}/../make-it-so/flow/work-branch.md`.

## 4. Build

Follow `${CLAUDE_SKILL_DIR}/../make-it-so/flow/build.md`.

## 5. Check

Follow `${CLAUDE_SKILL_DIR}/../make-it-so/flow/check.md` with the scope `block A`, here and for every re-run:

> Checks: `.picard/<feature-dir>/CHECKS.md`
>
> Run: block A

## 6. Review

The review is limited to the fix site. Dispatch one reviewer (`subagent_type: picard:reviewer`, `opus`/`medium`) in its re-check form, with `Base:` from `PLAN.md` as the reviewed state and the reported problem as the finding to check, so that it looks only at `git diff <Base>..HEAD` and whether the fix introduced a defect:

> Re-check: `.picard/<feature-dir>/`
>
> Reviewed at: `<Base from PLAN.md>`
>
> <numbered: each reported problem, phrased as the observable behaviour that must hold, covered by a test>

Then follow `${CLAUDE_SKILL_DIR}/../make-it-so/flow/review-fixes.md`. Re-run the checks after fixes with scope `block A`.

## 7. Integrate and report

Follow `${CLAUDE_SKILL_DIR}/../make-it-so/flow/integrate.md`, through its Report. Invoking this skill is the user's request for the local `rebase --autosquash` of its own work branch and the fast-forward merge into the target, so project rules that reserve rewriting history and merging for the user's request do not stop this step; pushing is never part of the run.
