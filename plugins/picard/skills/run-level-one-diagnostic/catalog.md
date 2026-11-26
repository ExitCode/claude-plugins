# Principle catalog

## The principles

| Principle | File | Line for the binding file | Group |
| --- | --- | --- | --- |
| TDD | `tdd.md` | Behaviour is specified by a failing test before it is implemented. | tests |
| DDD | `ddd.md` | The code is organised around the business domain and speaks its language. | architecture |
| Hexagonal architecture | `hexagonal-architecture.md` | The core depends on ports it defines; adapters depend on the core, never the reverse. | architecture |
| Separation of concerns | `separation-of-concerns.md` | Each unit has one concern; delivery, business logic and persistence don't mix. | architecture |
| Navigable structure | `navigable-structure.md` | The codebase is laid out predictably, and these instructions say where things live and how a change is checked. | architecture |
| DRY | `dry.md` | Every piece of knowledge has one authoritative place; search before you write. | code |
| KISS | `kiss.md` | The simplest solution that meets the requirement wins. | code |
| YAGNI | `yagni.md` | Nothing is built for a requirement that does not exist yet. | code |
| Conventional Commits | `conventional-commits.md` | Commit messages follow the Conventional Commits format. | git |
| Git rebase flow | `git-rebase-flow.md` | Branches are rebased onto main; the history of main stays linear. | git |
| GitHub Flow | `github-flow.md` | Work happens on short-lived branches off an always deployable main and is merged by pull request. | git |

The detailed text for each principle is in `principles/` next to this file. The set is chosen for agentic coding: each principle either makes results dependable or lets an agent find its way with less reading, and each file says how an agent applies it while working on a task.

The binding file is `AGENTS.md` or `CLAUDE.md` in the project root. If both exist and one points to the other, the rules live in the one pointed to. A principle is in force when the binding file, or a file it links to, makes it a rule: an agent reading the project instructions would know it has to apply the principle, whatever the wording.
