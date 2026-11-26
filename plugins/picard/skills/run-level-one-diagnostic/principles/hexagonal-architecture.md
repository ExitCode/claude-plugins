# Hexagonal architecture (ports and adapters)

The application core defines the interfaces it needs (ports); everything that talks to the outside world implements or calls them (adapters). For agentic work this gives every kind of code a predictable place, so an agent knows where to look and where to put a change without exploring, and it keeps the core testable in seconds without infrastructure.

## Rules

- Dependencies point inwards. Adapters depend on the core; the core never depends on an adapter, a framework's transport or persistence types, or a vendor SDK.
- The core states what it needs from the outside as ports it owns: repository interfaces, gateways, publishers. Adapters implement them.
- Driving adapters (REST controllers, message consumers, CLI, scheduled jobs) translate an incoming request into a call on the core and translate the result back. They contain no business logic.
- Driven adapters (persistence, clients for other systems, messaging) implement ports and contain no business decisions.
- Transport and storage formats (DTOs, database entities, API schemas) stay in the adapters. They are mapped to the core's model at the boundary.
- Wiring happens in one place at the edge, by dependency injection or configuration.

## As an agent

- Decide first which side your change is on: a business decision goes into the core, a translation into an adapter. Read only that side plus the port between them.
- When the core needs something from outside, use an existing port or add one to the core; don't import the adapter.
- Test core logic against the port with a test double, not against real infrastructure.
- If the module you work in does not have this shape, follow its existing structure for your change and report the gap. Introducing ports and adapters across a module is a task of its own.

## What a violation looks like

- An import in the core that names a web framework, an ORM, an HTTP client or a concrete adapter.
- A controller or consumer that reaches a repository or another system directly, bypassing the core.
- A port whose signature exposes an adapter's types, such as a query object of the ORM or an HTTP response.
- Business decisions inside an adapter.
- Core logic that can only be tested with the real infrastructure running.

## Checking

Dependency direction is checkable from imports: list what the core packages import. In a repository, do this for each module and look at a few adapters for logic. On a branch, check the imports the diff adds and where it places new code.
