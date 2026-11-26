# Navigable structure

The codebase is laid out predictably, and the project instructions say where things live and how a change is checked. An agent starts every task without memory of the project. What it cannot find from a map it has to find by searching and reading, and that exploration is the largest avoidable cost of agentic work.

## Rules

- The project instructions contain a short map: the main areas, what lives in each, and for each recurring kind of change a reference example to imitate. The map is updated when the structure changes.
- They name the commands to build, test and lint, including how to run a single test or a single module, so that a change can be checked narrowly.
- The same kind of thing is in the same kind of place under the same naming scheme in every module.
- Names are searchable. A concept is spelled the same way everywhere, and a file is named after what it contains.
- Files and modules stay small enough to be read in one go. A module can be understood from its own files plus the interfaces of its neighbours.
- Generated code, vendored code and build output are marked or excluded, so that they are not read or edited by mistake.

## As an agent

- Start from the map and the reference example, not from a search across the repository. Read what your task touches and stop there.
- Put new code where the existing scheme says it goes, named like its neighbours.
- When your task changes the structure, update the map in the same change.
- If the map was missing, wrong or silent on what you needed, say so in your report, so it can be corrected once instead of being rediscovered by every agent.

## What a violation looks like

- No map in the project instructions, or one that names paths that no longer exist.
- No documented way to run a narrow check, only the full suite.
- The same kind of thing placed or named differently from module to module.
- Very large files that hold several unrelated things.
- One concept under several spellings, or names assembled at runtime that a search cannot find.

## Checking

In a repository, verify that the paths and commands named in the project instructions exist (read the build files; don't run commands that change state), compare the layout of the modules with each other, and list the largest files. On a branch, check that the diff puts new code where the scheme says, and that a structural change comes with an update of the map.
