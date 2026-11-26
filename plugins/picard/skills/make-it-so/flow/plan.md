# Plan

Dispatch one planner (`subagent_type: picard:planner`) with model and effort chosen by the requirement: `opus`/`medium` when it is small and unambiguous (one area, one or two tasks foreseeable); `opus`/`high` by default; `opus`/`xhigh` for a large, risky change across modules (a migration, concurrency); `fable`/`high` when the architecture is open across several domains; `fable`/`xhigh` for a complex, open problem (open architecture across domains that is also large or risky). Use `max` only on the user's explicit request in the prompt.

> Requirement: <the user's wording, plus any clarifications>
>
> Write the plan to `.picard/<feature-dir>/`.

The planner replies with the task table, its assumptions and any open questions. Show the user the table in a few lines, together with the directory name, which is what they pass to continue this feature later or after an interruption.
