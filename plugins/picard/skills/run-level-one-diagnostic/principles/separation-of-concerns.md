# Separation of concerns (SoC)

Each unit of code deals with one concern, and different concerns live in different units. For agentic work this keeps a change small: a change to one concern touches one place, the agent has to read only that place, and it cannot break an unrelated concern by accident.

## Rules

- Delivery (HTTP, UI, messaging), business logic and persistence are separate units with explicit interfaces between them.
- A function either decides something or carries something out. Computation is kept apart from input and output where the language allows it.
- Cross-cutting concerns such as logging, authorisation, transactions and validation of input are handled in one consistent way, not scattered through business code.
- Configuration is separate from code, and data is separate from its presentation.
- A unit knows as little as possible about how its neighbours work inside.

## As an agent

- Before you add code to a unit, check that it belongs to that unit's concern. If it does not, put it where that concern lives or create that place.
- Handle a cross-cutting concern the way the project already does; don't introduce a second mechanism.
- Rely on a neighbouring unit's interface, not on how it works inside, so you don't have to read its internals.
- A unit that already mixes concerns is extended as carefully as the task allows and reported. Splitting it up is a task of its own unless your task cannot be done cleanly without it.

## What a violation looks like

- A function that parses a request, applies business rules, runs a query and formats the response.
- A UI component that contains business rules or builds persistence queries.
- SQL or HTTP details in the middle of business logic.
- The same cross-cutting concern solved differently in each place.
- A unit whose description needs "and" between unrelated things.

## Checking

In a repository, look at the largest and most frequently changed files first; mixed concerns collect there. On a branch, ask for each changed unit which concerns the diff adds to it.
