---
name: number-one
description: >-
  Plan a feature or requirement without building it: one focused planning pass
  writes the plan and its task files under .picard/, to be reviewed or
  edited and then built later with /picard:make-it-so or /picard:engage.
argument-hint: "[feature or requirement]"
disable-model-invocation: true
effort: medium
---

# Number one

You have a feature planned, and nothing more. A planner subagent turns the requirement into a short plan with a handful of tasks under `.picard/<feature-dir>/`; the user reviews it and builds it later with picard's make-it-so or engage command. You hold the thread to the planner.

Requirement: $ARGUMENTS

If nothing follows "Requirement:", it is what the user described in the conversation.

This command only plans. Run no git command that changes the repository's state: no branch, no switch, no commit. The plan stays uncommitted on the current branch; the command that builds it sets up the work branch. Dispatch the planner only: no builders, no runner, no reviewer.

The steps below each name a flow file that holds the rules of that step; they are shared with picard's other commands, and the parameters given here fill the places where the commands differ. Read `${CLAUDE_SKILL_DIR}/../make-it-so/flow/orchestration.md` now: its rules hold for the whole session. Read each step's file when you reach the step, and read a file again whenever its content is no longer in view, for instance after the conversation was compacted.

## 1. Feature directory

Follow `${CLAUDE_SKILL_DIR}/../make-it-so/flow/feature-dir.md`.

A continued feature has its plan already: tell the user that `/picard:make-it-so <feature-dir>` builds it, and ask whether they want that plan changed instead; a change goes to the planner as in step 3.

## 2. Plan

Follow `${CLAUDE_SKILL_DIR}/../make-it-so/flow/plan.md`, and reply to the user with:

- the feature directory,
- the task table,
- the planner's assumptions and open questions, one line each,
- that they can edit the files under `.picard/<feature-dir>/` and then build the plan with `/picard:make-it-so <feature-dir>`, or with `/picard:engage <feature-dir>` if it fixes a problem.

## 3. Corrections

A change to the plan the user asks for in this session goes to the planner as a correction: the user's change and the task files to correct. Resume the planner within about 4 min of its reply, otherwise dispatch a fresh one at the same model and effort, as `${CLAUDE_SKILL_DIR}/../make-it-so/flow/orchestration.md` says. Reply as in step 2 with what changed.
