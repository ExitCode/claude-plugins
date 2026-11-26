# GitHub Flow

There is one long-lived branch, main, and it is always deployable. All work happens on short-lived branches off main and returns through a pull request. A single line of integration keeps the distance between written and released code small.

## Rules

- Main is always in a releasable state. Nothing is committed to it directly.
- Every change starts on a new branch off the current main, with a descriptive name such as `feat/order-export` or `fix/login-timeout`.
- A branch holds one piece of work and lives for days, not weeks. Larger work is split into steps that can each be merged.
- The branch is pushed early and a pull request is opened, as a draft if the work is unfinished.
- A pull request is merged only after review and with green checks.
- After the merge the branch is deleted, and main is deployed or deployable.
- There are no long-lived `develop`, release or environment branches.

## As an agent

- If you are asked to commit while on main, point that out and ask whether to create a branch, instead of committing to main.
- Keep a branch to the one piece of work it was created for. Work that belongs elsewhere is named in your report.
- Pushing, opening or merging a pull request and deleting a branch happen only when the user asks for them. These steps are visible to others and are the user's to trigger.

## What a violation looks like

- Long-lived branches besides main, or branches that have been open and diverging for weeks.
- Commits made directly on main, without a pull request.
- A branch that collects several unrelated pieces of work.
- Merged branches that were never deleted.
- A branch not started from main, or a branch name that says nothing about the work.

## Checking

Only part of this is visible in the repository. Checkable: the remote branches and their age (`git for-each-ref --sort=committerdate refs/remotes`), long-lived branches by name, and on a branch its name, its base and whether it holds one piece of work. Not visible in the repository: whether pull requests were reviewed and checks were green. Don't guess at those; say that they were not assessed. When this principle is combined with a rebase flow, merge commits are absent by design, so their absence says nothing about pull requests.
