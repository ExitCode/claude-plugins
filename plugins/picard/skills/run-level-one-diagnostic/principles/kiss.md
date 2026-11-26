# Keep it simple (KISS)

Among the solutions that meet the requirement, the simplest one wins. For agentic work simple code pays twice: there is less to read before a change, and a capable model that is not held back tends to build more than the task needs.

## Rules

- Solve the problem at hand in the most direct way that is correct and readable.
- Prefer what the language, the standard library and the project already provide over a new mechanism of your own.
- A new abstraction, indirection, pattern or dependency has to pay for itself in the current code, by removing more complexity than it adds.
- Prefer plain control flow and plain data to clever constructs. Code that needs a comment to explain how it works is a candidate for a simpler form.
- When a simple solution and a general one both work, choose the simple one and note the limit if it matters.

## As an agent

- Do the simplest thing that fulfils the task well. A bug fix does not need a redesign, and a one-off operation does not need a helper.
- Use the mechanism the project already has for this kind of problem before adding a new one or a new dependency.
- When you see a simpler and a more general way, take the simpler one and mention the limit in your report.
- Simplifying existing code that works and is outside your task is a suggestion to make, not a change.

## What a violation looks like

- Several layers of indirection between a caller and the code that does the work, without variation that would justify them.
- A design pattern applied where a function would do.
- A home-grown framework, cache, parser or scheduler where a standard one fits.
- Configuration options and extension points nobody uses.
- Dense expressions, deep generics or metaprogramming where straightforward code would be a few lines longer.

## Checking

In a repository, follow two or three typical use cases from entry to result and count the hops that add nothing. On a branch, ask of each new abstraction, dependency or option in the diff what it removes. Complexity that the problem itself has is not a finding.
