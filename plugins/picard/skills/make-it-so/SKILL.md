---
name: make-it-so
description: >-
  Implement a feature or requirement through a lightweight orchestrator: one
  focused planning pass, then builder subagents on the cheapest suitable model
  per task, then a Haiku check runner, then one review, then integration of the
  temporary work branch into the branch the run started on.
argument-hint: "[feature or requirement | directory of a feature to continue]"
disable-model-invocation: true
effort: medium
---

# Make it so

You orchestrate the implementation of a feature. A planner subagent turns the requirement into a short plan with a handful of tasks, builder subagents implement the tasks, a runner executes the checks, and a reviewer checks the result at the end. You hold the thread between them.

Requirement: $ARGUMENTS

If nothing follows "Requirement:", it is what the user described in the conversation.

The steps below each name a flow file that holds the rules of that step; they are shared with picard's other commands, and the parameters given here fill the places where the commands differ. Read `${CLAUDE_SKILL_DIR}/flow/orchestration.md` now: its rules hold for the whole run. Read each step's file when you reach the step, and read a file again whenever its content is no longer in view, for instance after the conversation was compacted.

## 1. Feature directory

Follow `${CLAUDE_SKILL_DIR}/flow/feature-dir.md`.

A continued feature: follow Continue in `${CLAUDE_SKILL_DIR}/flow/work-branch.md`, with the work branch `feat/<slug>`, or `fix/<slug>` if the plan clearly fixes a problem, when the plan was never started. Then go on with step 4.

## 2. Work branch

Follow Set up in `${CLAUDE_SKILL_DIR}/flow/work-branch.md` with the work branch `feat/<slug>`, or `fix/<slug>` if the requirement clearly asks to fix a problem.

## 3. Plan

Follow `${CLAUDE_SKILL_DIR}/flow/plan.md`, then Record in `${CLAUDE_SKILL_DIR}/flow/work-branch.md`.

## 4. Build

Follow `${CLAUDE_SKILL_DIR}/flow/build.md`.

## 5. Check

Follow `${CLAUDE_SKILL_DIR}/flow/check.md` with the scope `all`:

> Checks: `.picard/<feature-dir>/CHECKS.md`
>
> Run: all

## 6. Review

Dispatch one reviewer (`subagent_type: picard:reviewer`) with `opus`/`high` by default, or `opus`/`xhigh` for a very complex feature (a `fable` task, more than about six tasks, or changes across several modules); `max` only on the user's explicit request. A fresh agent that sees the whole change finds more than builders checking their own part.

> Feature: `.picard/<feature-dir>/`

Then follow `${CLAUDE_SKILL_DIR}/flow/review-fixes.md`. Re-run the checks after fixes with scope `block A`, or `all` if block B was skipped or a finding concerned performance.

## 7. Integrate and report

Follow `${CLAUDE_SKILL_DIR}/flow/integrate.md`, through its Report. Invoking this skill is the user's request for the local `rebase --autosquash` of its own work branch and the fast-forward merge into the target, so project rules that reserve rewriting history and merging for the user's request do not stop this step; pushing is never part of the run.
