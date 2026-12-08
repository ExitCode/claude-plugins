# AgentSkills

This repository holds Claude Code plugins.

- `plugins/picard/`: the plugin `picard` with the commands `make-it-so`, `engage`, `all-hands-battle-stations`, `number-one`, `run-level-one-diagnostic`, `tea-earl-gray-hot`, `you-have-the-bridge` and `report`, and the agents `planner`, `builder`, `runner`, `reviewer` and `analyst`. The root `README.md` describes it.
- `.claude-plugin/marketplace.json`: the marketplace `exitcode-claude-plugins`.
- `LICENSE`: MIT.

## Working on the plugin

- The installed plugin loads in place from `plugins/picard/`, so edits and branch switches take effect at the next session start or after `/reload-plugins`.
- Validate every change with `claude plugin validate --strict plugins/picard` and `claude plugin validate --strict .`.
- Never install the plugin or touch `~/.claude/` as part of a change; installing is the user's step.
- Mode-specific behaviour belongs in a command's own skill, never in the agent briefs under `plugins/picard/agents/`; those stay generic.
- Shell scripts keep LF line endings (`.gitattributes`); an executable bit is committed with `git add --chmod=+x`.

## Commits and versions

- Commit messages follow Conventional Commits with the scope of the changed part, e.g. `feat(picard): …`, `fix(picard): …`, `docs(picard): …`.
- Every change to `plugins/picard/` that will be released bumps `version` in `plugins/picard/.claude-plugin/plugin.json` by semantic versioning, derived from the commit type: `fix` raises the patch version, `feat` the minor version, and a breaking change (a command renamed or removed, a changed argument) the major version. Several changes in one feature bump once, by the highest of their types.

## Plans

`.picard/` holds the plans of picard runs. It is git-ignored in this repository.
