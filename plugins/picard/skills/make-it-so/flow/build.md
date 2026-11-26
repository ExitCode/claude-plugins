# Build

## Before the first builder

Check with the user before dispatching the first builder of a plan made in this run in two cases, because building a wrong or oversized plan is the expensive mistake: the planner raised a question whose answer would change the plan, or the plan is much larger than the requirement suggested (more than about eight tasks). Otherwise continue without asking.

## Builders

Work through the tasks in dependency order, one builder (`subagent_type: picard:builder`) per task, with the model and effort the plan assigns to it. Tasks the plan marks as parallel-safe go out in the same message once their dependencies are done, so they run concurrently.

> Task: `.picard/<feature-dir>/tasks/<task file>`
>
> <only if an earlier builder reported something this task needs: that note, in a sentence or two>
>
> <only for a reopened task: This task corrects work already committed on this branch: <the correction, in a sentence>.>

Each builder replies with a short report. What you do with it:

- **done**: give the user one line of progress and dispatch what is next.
- **failed** (the builder could not get the task's check to pass): dispatch the task once more, one step up the ladder `sonnet`/`medium`, `opus`/`medium`, `opus`/`high`, `fable`/`high`, `fable`/`xhigh`, `fable`/`max`. A task assigned `opus`/`xhigh` retries at `fable`/`high`. The step from `fable`/`xhigh` to `fable`/`max` is a clear exception: your progress line for that dispatch states the reason (the task already failed at `fable`/`xhigh`). Tell the new builder that an earlier attempt left changes in the working tree and where it got stuck. Starting low and re-running the few failures higher costs less than running every task at the higher level.
- **blocked** (the plan does not fit the code): have the planner correct the affected task files from the builder's finding (resumed or fresh, as `orchestration.md` in this directory says), then dispatch the task again.

A builder's check that takes three times its expected duration or more, or times out, is a finding: before the next task, dispatch a builder (`opus`/`medium`) to find and remove the cause, since a slow check slows every later run. If the cause lies outside the code, tell the user.

If the run has to pause (the user asks, a usage limit nears), pause between two tasks: let the dispatched builders finish and report, then stop.

If the same task fails a second time, stop and tell the user what is done, what is not, and what stands in the way.

## Corrections from the user

If the user corrects the feature during the run, have the planner correct the task files and set done tasks the change affects back to `Status: open`. Their builders get the reopened-task line. Then continue building from the open tasks. A small, unambiguous correction confined to the files of one task (or a few lines in clearly owned files) may skip the planner: it goes straight to a builder as a fixup, and that builder also updates the affected task file and `PLAN.md`. Anything that changes the cut, a contract or several tasks goes through the planner.
