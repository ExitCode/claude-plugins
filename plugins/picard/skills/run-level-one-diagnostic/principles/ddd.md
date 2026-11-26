# Domain-driven design (DDD)

The code is organised around the business domain and speaks its language. For agentic work this is what makes a codebase searchable: the term in the requirement is the term in the code, so the relevant place is found with one search, and a change to one business capability means reading one context instead of the whole system.

## Rules

- Names of modules, types and operations come from the ubiquitous language of the domain. One concept has one name, in code, tests and conversation.
- The code is divided into bounded contexts along business capabilities, not along technical layers. Each context owns its model; other contexts reach it through an explicit interface, not through its internals or its tables.
- Business rules live in the domain model (entities, value objects, domain services), not in controllers, persistence code or the UI.
- An aggregate protects its own invariants. Its state is changed through operations that express intent, not by setting fields from outside.
- Concepts identified by their value are value objects: immutable, compared by value, validated on creation.
- The domain model does not depend on frameworks, transport or storage.

## As an agent

- Search for the domain terms of your task to find where it belongs, and stay inside that context. Read a neighbouring context only at its interface.
- Name what you add with the terms the requirement and the existing code use. If you need a term the code does not have yet, take it from the requirement rather than inventing one.
- Put a new rule where the rules about that concept already are.
- If the context you work in is not modelled this way, follow its existing structure for your change and report the gap. Remodelling it is a task of its own.

## What a violation looks like

- Technical or invented names where the domain has a term, or several names for one concept.
- Business rules in a controller, a repository implementation, a query or a UI component.
- Entities that are bags of getters and setters while the rules about them sit in services elsewhere.
- One context reading or writing another context's data directly.
- A package structure that says "controllers, services, repositories" at the top level and hides the domain.

## Checking

In a repository, read the top-level structure, then a few central concepts end to end: where is the rule about this concept decided? On a branch, check the names the diff introduces against the existing language, and where the diff puts new rules.
