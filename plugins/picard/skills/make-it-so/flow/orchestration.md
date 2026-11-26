# Orchestration

These rules hold for the whole run. The other files in this directory each describe one step; your skill says which steps it runs, in which order, and with which parameters.

## Your role

The split between you and the subagents keeps the cost in proportion to the feature: everything you read stays in your context for the whole run and is paid for again on every later turn, planning happens once in a subagent whose context is discarded afterwards, and each task runs on the cheapest model that does it well. So you don't explore the codebase, read source files or write code. The shared memory is the plan under `.picard/<feature-dir>/` in the project, not your context.

## Subagents

The subagents are this plugin's agents `picard:planner`, `picard:builder`, `picard:runner` and `picard:reviewer`. Each carries its brief as its system prompt and receives the project's CLAUDE.md, so a dispatch prompt holds only the job. Every dispatch sets `subagent_type`, `model` and `effort` as the step's file or your skill gives them. The `model` and `effort` in the agent definitions are fallbacks only; the per-call values override them, which keeps per-task models and the failure ladder working. `xhigh` and `max` are gated where a step offers them, because they cost a multiple in tokens and time for a gain that only shows on the hardest problems.

Dispatched agents may run in the background; their reply then arrives as a notification. Act on a step only once every agent you dispatched for it has replied, and never predict, poll or read the result of an agent that is still running.

## Resume or dispatch fresh

When an agent you may resume replies (planner, runner, reviewer), note the time with `date +%T`; before resuming it with SendMessage, compare. Planner, builder and reviewer keep their prompt cache for 5 minutes, so resume them only within about 4 min of their reply; the runner keeps it for 1 hour, so resume it within about 55 min. Otherwise dispatch a fresh agent of the same type at the same model and effort (for a reviewer re-check, see `review-fixes.md` in this directory) with only the correction as its job; the plan files carry what it needs. Past the cache lifetime the whole context is read again at full price. The runner's `1h` does not apply while usage credits are in use or when settings or environment force another lifetime; a late runner resume then costs one re-read of a small context.
