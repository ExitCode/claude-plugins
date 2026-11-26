# Test-driven development (TDD)

Behaviour is specified by a failing test before the code that provides it is written. For agentic work the tests are the failure signal: an agent can only deliver a dependable result when it can run a check that fails if the change is wrong. A test written first has been seen to fail, and it is not shaped after the implementation it is supposed to check.

## Rules

- New behaviour starts with a test that fails for the right reason, followed by the simplest code that makes it pass, followed by refactoring while the tests stay green.
- A bug fix starts with a test that reproduces the bug.
- Tests state behaviour through the public interface of the unit, not its internals, so that refactoring does not break them.
- Tests are fast and independent of each other. Business logic is testable without a database, network or framework, so that a single test can be run in seconds.
- A change is not finished while its tests are missing, failing or disabled.

## As an agent

- Write the test for the behaviour your task asks for, see it fail, then implement.
- Run the narrowest check that exercises your change, a single test class or module, and report its actual result. Leave the full suite to the end of the task or to whoever asked for it.
- A failing test is information. Don't weaken, skip or delete a test to get to green; if the test is wrong, say why.
- Add tests for your task's behaviour, sized like the neighbouring tests. Missing tests for code you did not touch are something to report, not to write.

## What a violation looks like

- Business logic that was added or changed without a test that would fail if the logic were wrong.
- Tests that assert nothing meaningful, or that mirror the implementation through mocks of everything around it.
- Disabled or skipped tests without a stated reason.
- Logic that can only be tested by starting infrastructure, because it is tangled with it.

## Checking

The order in which test and code were written is not visible in a snapshot, and only weakly in history. Judge by the result: is each behaviour covered by a test that specifies it, and can that test be run on its own? In a repository, look at where business logic lives and whether tests exist for it. On a branch, every behavioural change in the diff should come with a test in the diff.
