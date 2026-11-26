# Conventional Commits

Commit messages follow the Conventional Commits format. For agentic work the history becomes a searchable record: an agent can find when and why a behaviour changed with `git log --grep` instead of reading diffs, and each commit is about one thing.

## Rules

- The first line has the form `<type>(<scope>): <description>`. The scope is optional.
- Types: `feat` for a new capability, `fix` for a bug fix, `refactor`, `perf`, `test`, `docs`, `style`, `build`, `ci`, `chore`, `revert`.
- The description is a short imperative phrase in lower case without a full stop: `fix(order): reject negative quantities`.
- A breaking change is marked with `!` after the type or scope, or with a `BREAKING CHANGE:` footer that says what breaks.
- A body, separated by a blank line, explains why the change was made when the first line does not make it obvious.
- One commit holds one logical change. If the message needs "and", it is two commits.
- The type is truthful: a commit that changes behaviour is not a `refactor` or a `chore`.

## As an agent

- Commit when you are asked to, and then in this format, with the scope the project's history already uses for that area.
- Keep unrelated changes out of the commit. If your working tree holds several logical changes, propose the split.
- To understand why code is the way it is, search the history by type and scope before reading widely.

## What a violation looks like

- A first line that does not match the format, or uses a type outside the list.
- Messages such as `wip`, `fix stuff`, `changes`, `review comments`.
- A commit that mixes unrelated changes, or whose type hides what it does.
- A breaking change without its marker.

## Checking

This is checkable mechanically from `git log --format=%s`. In a repository, check the recent history, about the last hundred commits on the default branch, and report the share that conforms with a few examples of those that do not. On a branch, check every commit from the base to `HEAD`. Merge commits and `fixup!` commits that will be squashed before the merge are not findings here.
