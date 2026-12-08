---
name: you-have-the-bridge
description: >-
  Write or update the session handoff in handoff.md at the root of the main
  checkout, so that a completely new session can continue the work
  efficiently; records open make-it-so runs and kept worktrees with the
  command that continues each. /picard:report reads it at the next start.
argument-hint: "[extra guidance]"
disable-model-invocation: true
effort: medium
---

# You have the bridge

Before you leave the bridge, you hand it over: `handoff.md` is the entry point for the next session. A new session that reads it, and nothing else of the previous conversation, must be able to continue the work efficiently: know where things stand, which rules apply, where the authoritative information lives, what is open and what comes next.

Extra guidance: $ARGUMENTS

If nothing follows "Extra guidance:", update the handoff as a whole; otherwise follow the guidance (e.g. "focus on the open questions") within the rules below.

The handoff is a **current snapshot, not a log**. It is rewritten to reflect the present, not appended to. Git history is the archive. It stays plain, self-explanatory markdown: the user often selects part of it and prompts on it, so nothing in it may need this plugin to be understood.

## Location and language

- The file is named `handoff.md`; one handoff per project. It lives in the parent directory of `git rev-parse --path-format=absolute --git-common-dir`, which is the main checkout root, also when the session runs in a linked worktree. If that common directory's name is not `.git` (in a submodule), use `git rev-parse --show-toplevel` instead. Outside a git repository, it lives in the current working directory.
- In a linked worktree, Claude Code may block writes to the main checkout. Then say so and give the user the path and the full content instead of writing it anywhere else.
- Write it in the project's documentation language (see CLAUDE.md or similar project instructions; otherwise the language of the conversation). Keep the language of an existing handoff unless the user asks otherwise.
- Use absolute dates. Use relative, clickable links to project files.

## Structure

[template.md](template.md) defines the sections, their order and what goes into each. Keep that order, and keep the section names stable across updates so the document stays familiar. Omit a section that would be empty, and adapt names and tables to the kind of project (a pure code project has no concept documents, a writing project no quick start). Translate the headings into the documentation language.

## Update

1. **Collect what this session produced.** Go through the conversation and extract:
   - decisions made and their reasons, and where they are recorded;
   - what was built or changed (features, documents, components) and its verified state;
   - agreements and preferences the user expressed about how to work;
   - problems found, workarounds, environment gotchas a new session would otherwise rediscover;
   - open questions, known weaknesses, deferred items, and what the user wants next.

   Cross-check with the project itself: `git log` since the commit that last changed `handoff.md` (`git log -1 --format=%H -- handoff.md`). If that is empty (never committed, or git-ignored), use the commits since the file's modification time if the file exists, otherwise the last 20 commits. Add `git status` for uncommitted work, the project instructions, and the index of the documentation if there is one. For open picard runs and kept worktrees, follow [picard-runs.md](picard-runs.md).

2. **Read the existing `handoff.md` completely.** If there is none, start from [template.md](template.md).

3. **Review every existing statement for relevance.** For each section ask:
   - Is it still true? Verify claims that can be checked cheaply: paths exist, commands are current, counts (tests, files, scenarios) match, links resolve.
   - Is it done? Remove finished next steps and answered open questions; reflect the outcome in the state.
   - Is it superseded? Replace it; never keep old and new side by side.
   - Is it duplicated in an authoritative document? Shorten it to one line plus a link.
   - Is it session-local (temporary files, scratch directories, one-off tools)? Drop it, or keep one line saying it is gone and how to recreate it, if a new session would need it.

4. **Integrate the current session** into the structure: update the status line, adjust the summaries and tables, add new agreements and gotchas, reprioritise the next steps.

5. **Keep it focused: purpose before length.** Everything a new session needs to start belongs in; nothing else does. As a guideline, about 2,000 words (measure words, not lines) is a trigger to prune, not a limit to fill; a small project needs far less. Whatever has an authoritative document appears here as at most one line plus a link. Prune when it grows clearly beyond the guideline or shows history instead of state, repeats linked documents, keeps finished items or has very long table cells: link instead of summarising, keep a lesson only as a one-line gotcha, merge or drop sections that do not help a new session start. If details have no authoritative home yet, suggest creating one rather than growing the handoff.

6. **Verify** before finishing: every path and link exists, commands are accurate, numbers were measured (run a cheap check such as counting tests if in doubt), and nothing contradicts the authoritative documents. The handoff is subordinate to them and says so. Count the words.

7. **Commit according to the project's rules.** If the project instructions expect commits and the user has agreed to commits in this session, commit `handoff.md` using the project's commit conventions (including any rules about attribution). Otherwise do not commit; offer it. Never commit it from inside a linked worktree, where it would land on the worktree's branch; offer the commit in the main checkout instead.

8. **Report briefly** what changed: added, updated and removed parts, the word count, and anything that could not be verified.

## Writing rules

- State facts in the present tense; describe the current state, not the path to it.
- One topic, one place: link instead of repeating. The handoff summarises; it never becomes the authoritative source for a decision.
- Be concrete: paths, commands, numbers, names of scenarios or tests.
- Mark uncertainty and unverified claims explicitly.
- Never include secrets, credentials or personal data.
