# You aren't gonna need it (YAGNI)

Nothing is built for a requirement that does not exist yet. For agentic work this sets the edge of a task: the request defines what is delivered, and everything built beyond it has to be reviewed, tested and read by every later agent without anyone having asked for it.

## Rules

- Implement what the current requirement needs, completely, and nothing beyond it.
- No parameters, options, hooks, feature flags or generic types for cases that nobody has asked for.
- No abstraction over a single case. Introduce the interface when the second implementation or a real need for substitution appears.
- No backwards-compatibility layer or fallback for a situation that cannot occur.
- Code that is no longer used is removed, not kept in case it is needed again.
- This is not a licence for careless work: what is built is built properly, and a design is kept easy to extend by keeping it simple, not by building the extension in advance.

## As an agent

- Deliver every behaviour the task asks for, and stop there. Something else worth doing is a follow-up to name in your report.
- Where the task is ambiguous, implement the reading its wording and the surrounding code support best, say which one you took, and don't build for the other readings as well.
- Don't add error handling, validation or fallbacks for states the callers cannot produce. Validate at the system's boundaries.
- Remove what your own change makes unused. Unused code elsewhere is reported, not removed.

## What a violation looks like

- Unused parameters, configuration switches, public methods or endpoints.
- Interfaces, factories or plugin mechanisms with exactly one implementation and no test double.
- Comments or names announcing a future use: "for later", "in case we need".
- Handling of inputs or states that the callers cannot produce.
- Dead code and unreachable branches.

## Checking

In a repository, look for unused code and single-implementation abstractions; tooling for unused symbols helps where the project has it. On a branch, compare the diff with what the task required: does it add capability beyond it? Where the requirement is not known, judge only what is evidently unused.
