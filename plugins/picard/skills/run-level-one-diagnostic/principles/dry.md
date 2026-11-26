# Don't repeat yourself (DRY)

Every piece of knowledge has a single authoritative place in the system. For agentic work this matters in both directions: a rule that exists once is changed completely by changing one place, and an agent that does not know the codebase is the most likely author of a second copy.

## Rules

- A business rule, a calculation, a validation or a format definition is implemented once and used from there.
- DRY is about knowledge, not about text. Two pieces of code that look alike but express different rules, and would change for different reasons, are not duplication and stay separate.
- Duplication is removed once the shared concept is understood. A rough guide: tolerate the second occurrence, extract at the third.
- What can be derived is derived, not maintained by hand in parallel: generated types from a schema, constants used by both code and tests, documentation that points to the source instead of copying it.

## As an agent

- Before you write a helper, a validation or a constant, search for an existing one and use it. A targeted search for the term costs far less than a second implementation that later drifts.
- When you change a rule, search for other places that implement the same rule and report them if they are outside your task.
- Don't build a shared abstraction for two cases that only look alike; a little duplication is cheaper than a wrong abstraction.
- Duplication you find in code your task does not touch is reported, not merged.

## What a violation looks like

- The same rule implemented in several places, for example a validation in the frontend, the controller and the service, each slightly different.
- Copied blocks that differ in a name or a constant.
- The same literal value or format string defined in several files.
- Parallel structures that must be edited together, with nothing enforcing it.
- The opposite error also counts: an abstraction that forces unrelated cases through one function with flags, because they looked similar once.

## Checking

In a repository, search for repeated literals, near-identical functions and rules that appear on both sides of a boundary. On a branch, check whether the diff introduces a copy of something that already exists in the codebase, or a second copy inside the diff itself. Duplication in tests that keeps each test readable on its own is usually not a finding.
