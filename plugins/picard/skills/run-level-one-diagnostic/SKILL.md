---
name: run-level-one-diagnostic
description: >-
  Check the repository (on the main branch) or the current branch's diff
  against the engineering principles for agentic coding that are binding in
  this project.
disable-model-invocation: true
effort: medium
---

# Run level one diagnostic

Argument: $ARGUMENTS

If an argument was given, answer in one line that the diagnosis is `/picard:run-level-one-diagnostic` and the setup is `/picard:tea-earl-gray-hot`, and stop.

Read `${CLAUDE_SKILL_DIR}/catalog.md` first: it lists the principles, the binding file and what "in force" means. Check how well the code follows the principles that are in force. Nothing in the project is changed except the report file.

## Diagnose

You coordinate. The analysis itself runs in subagents, so that the code they read does not stay in your context.

Determine which principles are in force. If none is, tell the user in a sentence that the project has no binding principles yet and that `/picard:tea-earl-gray-hot` establishes them, and stop there. Don't ask about adopting principles in this mode.

Find out where you are: `git branch --show-current` for the current branch, `git symbolic-ref --short refs/remotes/origin/HEAD` for the default branch, with its `origin/` prefix removed (fall back to `main` or `master`). Below, the default branch is always this bare name.

Analysts are this plugin's agent `picard:analyst`, which carries the analyst brief as its system prompt. Dispatch them in one message so they work concurrently, and set `subagent_type`, `model` and `effort` on each call. They may run in the background and reply by notification: assemble the report only once every analyst has replied, and never poll or read the result file of an analyst that is still running. They are grouped by what they have to read, not one per principle: principles of the same group look at the same code, and one agent per principle would read it several times over. Use `opus` at effort `medium` for the architecture and code groups and `sonnet` at effort `medium` for tests and git; these levels are requested by this skill. Leave out a group none of whose principles is in force.

Create a temporary directory with `mktemp -d` for the analysts' result files. If `cygpath` exists, convert the path with `cygpath -m` and use that form everywhere, so that the analysts' Write tool and your `cat` address the same directory. Each analyst gets this prompt:

> Scope: <the whole repository | the changes on branch `<name>` since `<merge base>`>
>
> Principles: <for each, its name and the absolute path of its criteria file>
>
> <only where it applies: which project instructions take precedence over a criteria file>
>
> Write your result to `<temporary directory>/<group>.md`.

The criteria file for a principle is `docs/principles/<file>` in the project when it exists, otherwise `${CLAUDE_SKILL_DIR}/principles/<file>`. Pass it as an absolute path, since analysts cannot resolve skill variables. Where the project instructions are more specific than the criteria file, they take precedence; say so in the prompt if it applies.

Each analyst writes its findings to its result file and replies with one line per principle: verdict and number of findings. Assemble the report without reading the result files back: write the header with the Write tool, then append the result files with `cat <temporary directory>/*.md >> <report>`. The header holds the date, the commit, the scope, and a table with one row per principle in force: verdict, number of major and minor findings, or the reason it was not assessed.

### On the default branch

The scope is the whole repository. Dispatch one analyst per group. If the repository has clearly separate parts, such as a backend and a frontend, you may split the architecture and code groups by part.

The report goes to `L1-diagnostic.md` in the project root. Tell the user the outcome very briefly: one line per principle with its verdict, and the path of the report.

### On any other branch

The scope is everything this branch changes and nothing else. The base is `git merge-base HEAD origin/<default branch>` (the local default branch if there is no remote). The changes are the diff from that base to the working tree, including uncommitted and untracked files, and the commits from the base to `HEAD`. Leave out earlier `L1-*.md` reports.

If the diff is small (up to about 600 changed lines), dispatch a single analyst on `opus` at effort `medium` for all principles in force, since every group would read the same diff. Otherwise dispatch per group.

The report goes to `L1-<branch name>-diagnostic.md` in the project root, with `/` in the branch name replaced by `-`. Read the finished report once and give the user a detailed account: the verdict for each principle, every finding with its location and why it violates the principle, and what should be fixed before the branch is merged.
