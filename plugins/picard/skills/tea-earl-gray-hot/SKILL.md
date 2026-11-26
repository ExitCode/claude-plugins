---
name: tea-earl-gray-hot
description: >-
  Make the engineering principles for agentic coding binding in this project
  (the setup for the level one diagnostic).
disable-model-invocation: true
effort: medium
---

# Tea, Earl Grey, hot

Argument: $ARGUMENTS

If an argument was given, answer in one line that the diagnosis is `/picard:run-level-one-diagnostic` and the setup is `/picard:tea-earl-gray-hot`, and stop.

Read `${CLAUDE_SKILL_DIR}/../run-level-one-diagnostic/catalog.md` first: it lists the principles, the binding file and what "in force" means. Make sure the principles the team works by are written down where agents are bound by them. Nothing is analysed.

## Setup

Decide for each principle whether it is already in force. Leave existing wording as it is. A principle listed in the binding file as not adopted is settled too and is not asked about again.

Ask the user about all remaining principles in one go: which of them should become binding for this project. AskUserQuestion with multi-select options fits this well; a question needs two to four options, so spread the principles over questions along the groups of the table, and combine groups where one would be left with a single principle, for instance tests with code. What the user does not select is declined. If the project has neither `AGENTS.md` nor `CLAUDE.md`, ask in the same step which one to create.

For the principles the user adopts:

1. Run `mkdir -p docs/principles`, then copy the principle's file into the project with `cp "${CLAUDE_SKILL_DIR}/../run-level-one-diagnostic/principles/<file>" docs/principles/`, keeping the quotes because the path may contain spaces. Copying keeps you from writing the text out again. Change a sentence afterwards only where it contradicts something the project instructions already say.
2. Add the principle to the section "Engineering principles" in the binding file: one line per principle, using the line from the table and a link to its file.

If the section is missing, create it with this introduction. If it exists without the second paragraph, add that paragraph.

```markdown
## Engineering principles

These principles are binding for every change, by people and agents. Read the linked file before work it applies to.

They apply to the code a change adds or modifies. Code outside the task is not analysed, restructured or cleaned up because it falls short of a principle; name it in your report instead. Rewriting history (rebase, amend, squash), pushing and merging happen only when the user asks for them.
```

The second paragraph is in the binding file itself, not in a linked file, because it has to hold in every session: without it an agent that reads a principle may start repairing unrelated code or tidying history while it is supposed to implement a feature.

For the principles the user declines, add their names to a single line "Not adopted:" at the end of that section, so that the decision is recorded and the next setup does not ask again.

The binding file is loaded into every agent session, which is why the section holds this introduction and one line per principle, and all detail stays in the linked files.

Leave the changes uncommitted. Tell the user briefly which principles are now in force, which were declined, and which files changed. You may close by suggesting `/picard:run-level-one-diagnostic`.
