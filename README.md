<p align="center">
  <img src="plugins/picard/assets/icon.png" alt="picard logo: a lowercase p whose bowl is a planet with a gold orbit and moon" width="512" height="512">
</p>

# picard

A Claude Code plugin that bundles eight user-invoked commands, named after phrases of Captain Picard.

| Command | Argument | What it does |
| --- | --- | --- |
| `/picard:make-it-so` | `[feature or requirement \| feature-dir]` | Full flow: one planning pass, builder subagents per task on the cheapest suitable model, a Haiku check runner, one review, then integration of the temporary work branch into the branch the run started on. Also continues a plan made by `number-one`. |
| `/picard:engage` | `[problem to fix \| feature-dir]` | Hotfix: always a `fix/<slug>` work branch, checks block A only, a review limited to the fix site (the diff since Base and its surroundings), then integration (autosquash and fast-forward, never a push). |
| `/picard:all-hands-battle-stations` | `[feature, requirement or problem \| feature-dir]` | make-it-so for a feature or engage for a fix, but in a git worktree of its own under `.claude/worktrees/<feature-dir>`, so that several sessions can run in one project at once. It fast-forwards into the branch the main checkout is on, then removes the worktree. |
| `/picard:number-one` | `[feature or requirement]` | Planning only: the planner writes `.picard/<feature-dir>/`; no work branch, no builders, no integration. Continue it with `/picard:make-it-so <feature-dir>`. |
| `/picard:run-level-one-diagnostic` | none | Checks the repository, or the diff of the current branch, against eleven engineering principles for agentic coding using analyst subagents, and writes a report. |
| `/picard:tea-earl-gray-hot` | none | Makes those principles binding in the project (the setup for the diagnostic). |
| `/picard:you-have-the-bridge` | `[extra guidance]` | Writes or updates `handoff.md` at the root of the main checkout, so a new session can continue the work. |
| `/picard:report` | none | Reads `handoff.md`, checks it against git and the project, briefs you and proposes the command to continue open picard runs. Changes nothing. |

Plans and task state live under `.picard/` in the project.

`make-it-so`, `engage` and `all-hands-battle-stations` dispatch the planner, builder, runner and reviewer; `number-one` dispatches only the planner; `run-level-one-diagnostic` dispatches the analyst.

## Agents

The orchestrator passes `model` and `effort` on every dispatch. The Model and Effort columns are fallback defaults: the frontmatter values, used only when a dispatch passes none. The Range column shows what the orchestrator picks within.

| Agent | Model (fallback) | Effort (fallback) | Range | Cache TTL |
| --- | --- | --- | --- | --- |
| planner (also used by number-one) | opus | high | `opus`/`medium` to `opus`/`xhigh`, or `fable`/`high` to `fable`/`xhigh` | 5m |
| builder | opus | medium | `sonnet`/`medium` to `fable`/`high`; `xhigh` only with a one-line justification in the plan; retry ladder up to `fable`/`max` | 5m |
| runner | haiku | low | fixed: `haiku`/`low` | 1h |
| reviewer | opus | high | `opus`/`high` or `opus`/`xhigh`; re-check at `opus`/`medium`, which is also the form engage uses for its fix-site review | 5m |
| analyst | opus | medium | `opus`/`medium` or `sonnet`/`medium`, chosen per principle group | 5m |

`max` is used only on explicit request or as last retry step.

The `run-level-one-diagnostic` skill, not the make-it-so orchestrator, chooses model and effort for `picard:analyst`.

## Prerequisites

- git (2.31 or newer for `all-hands-battle-stations`)
- bash (Git Bash on Windows): the agents run bash commands
- Claude Code v2.1.292 or newer (per-call `effort`; `cacheTtl` itself needs v2.1.248)
- for `all-hands-battle-stations`: the `EnterWorktree` and `ExitWorktree` tools, which Claude Code removes while `permissions.blockWritesOutsideWorkingDirectories` is on
- access to the haiku, sonnet, opus and fable models

## Install

From GitHub:

```bash
claude plugin marketplace add ExitCode/claude-plugins
claude plugin install picard@exitcode-claude-plugins
```

Or in one step, from Claude Code 2.1.275 on: `/plugin install picard --marketplace ExitCode/claude-plugins`.

From a local clone:

```bash
claude plugin marketplace add "<path to clone>" --scope user
claude plugin install picard@exitcode-claude-plugins --scope user
```

## Update

```bash
claude plugin marketplace update exitcode-claude-plugins
claude plugin update picard@exitcode-claude-plugins
```

Then restart Claude Code or run `/reload-plugins`. With a local clone, the plugin loads in place from the directory, so edits and branch switches take effect at the next session start or `/reload-plugins`.

## Uninstall

```bash
claude plugin uninstall picard@exitcode-claude-plugins --scope user
claude plugin marketplace remove exitcode-claude-plugins
```

## Usage

- `/picard:make-it-so <requirement>` plans and implements a requirement.
- `/picard:make-it-so <feature-dir>` continues the feature in that `.picard/` directory, including a plan made by `/picard:number-one`.
- `/picard:engage <problem>` fixes a reported problem as a hotfix on a `fix/<slug>` branch.
- `/picard:engage <feature-dir>` continues a fix in that directory.
- `/picard:all-hands-battle-stations <requirement or problem>` builds a feature or fixes a problem in a worktree of its own.
- `/picard:all-hands-battle-stations <feature-dir>` continues the feature or fix in that directory, including a plan made by `/picard:number-one`.
- `/picard:number-one <requirement>` only plans; review or edit the plan, then build it with `/picard:make-it-so <feature-dir>`.
- `/picard:run-level-one-diagnostic` checks the repository or the current branch and writes a report.
- `/picard:tea-earl-gray-hot` makes the principles binding in the project.
- `/picard:you-have-the-bridge [extra guidance]` writes or updates `handoff.md` for the next session.
- `/picard:report` briefs you from `handoff.md` at the start of a new session.

## Parallel sessions

`/picard:all-hands-battle-stations` lets several sessions build in one project at once. Start one session per feature or fix, each in the main checkout. The command creates the worktree `.claude/worktrees/<feature-dir>` on a `feat/<slug>` or `fix/<slug>` branch and works there.

- `.worktreeinclude`: the same file and syntax that Claude Code uses; only git-ignored files are copied into the worktree. List `.claude/settings.local.json` too if local permission rules should apply there, because the session takes its project settings from the worktree.
- Install command: taken from the project instructions, otherwise from the lockfiles in the repository root, otherwise none. Name it in `CLAUDE.md` for anything else, such as a monorepo.
- Outcomes: with the main checkout on the target and clean, the target is fast-forwarded; with the main checkout on another branch, the target ref is updated; in both cases the worktree and the work branch are removed. With pending changes on the target, the worktree is removed but the branch kept, and the report gives the two commands to fast-forward it yourself. A failed check or an open finding stops the run and keeps the worktree. If the target moved meanwhile, the work is rebased and re-checked once.
- A kept worktree is named in the report. Continue it with `/picard:all-hands-battle-stations <feature-dir>` from the main checkout, which also works for a plan made by `number-one`.
- Add `.claude/worktrees/` to `.gitignore`. Otherwise make-it-so and engage, started in the main checkout, see the worktrees as pending changes, and test runners or linters run there may pick up the worktrees' files.
- In a linked worktree the command stops; use make-it-so or engage there.

## Handoff

`/picard:you-have-the-bridge` writes `handoff.md` at the root of the main checkout (also when run in a linked worktree): a current snapshot for the next session. Open make-it-so runs and kept worktrees are listed under "Current focus". `/picard:report` is an optional cold-start briefing: it reads `handoff.md`, checks it against git and the project and proposes the command to continue open runs. Selecting part of `handoff.md` and prompting works just as well.

## Level-one diagnostic

`/picard:tea-earl-gray-hot` adopts the principles into the project's `CLAUDE.md`/`AGENTS.md`, copies the principle files to `docs/principles/` and leaves all changes uncommitted.

`/picard:run-level-one-diagnostic` writes `L1-diagnostic.md` on the default branch, or `L1-<branch>-diagnostic.md` on another branch, into the project root, uncommitted.

The principles: TDD, DDD, hexagonal architecture, separation of concerns, navigable structure, KISS, DRY, YAGNI, conventional commits, GitHub Flow, git rebase flow.

Using the commands together: under GitHub Flow, start `/picard:make-it-so`, `/picard:engage` or `/picard:all-hands-battle-stations` from a feature branch, since they fast-forward their work branch into the branch they started on.

## For maintainers

`engage`, `number-one` and `all-hands-battle-stations` share make-it-so's step files in `plugins/picard/skills/make-it-so/flow/`; `all-hands-battle-stations` keeps its worktree steps in its own `worktree.md`. The mode of each command lives in its own skill, never in the agent briefs.

`you-have-the-bridge` keeps `template.md` and `picard-runs.md` in its skill directory; `report` reads them.

The version in `plugins/picard/.claude-plugin/plugin.json` follows semantic versioning, derived from the commit type: `fix` raises the patch version, `feat` the minor version, and a breaking change (a command renamed or removed, a changed argument) the major version.

## Notes

The cache TTLs and the per-dispatch `model` and `effort` can be overridden by `FORCE_PROMPT_CACHING_5M`, `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL`, the `subagentPromptCacheTtl` setting and `CLAUDE_CODE_SUBAGENT_MODEL_FORCE`. `1h` is ignored while usage credits are in use.

The environment variable `CLAUDE_CODE_EFFORT_LEVEL` overrides both the per-call and the frontmatter effort.

---

Not affiliated with or endorsed by Paramount or CBS Studios. Star Trek and related marks are trademarks of their respective owners.

Licensed under the MIT License, see `LICENSE`.

*The naming (the plugin `picard`, the commands "Make it so", "Engage", "All hands, battle stations", "Number One", "Level one diagnostic" and "Tea, Earl Grey, hot") is an homage to the great, sadly late Sir Patrick Stewart, a true gentleman.*
