# Worktree

The feature is built on a temporary local work branch in a worktree of its own, `<main checkout>/.claude/worktrees/<feature-dir>`, so the main checkout and its branch (the target) stay untouched until the feature has passed its checks and review, and other sessions can work beside it. `<main checkout>` is the output of `git rev-parse --show-toplevel` in the main checkout. Run every command against the main checkout from that root, since the session may have started in a subdirectory and the pathspecs below are relative.

While the session is in the worktree, Claude Code blocks writes and git commands against the main checkout, so everything that touches it runs before `EnterWorktree` or after `ExitWorktree`. Use `ExitWorktree` only with `keep`: never `remove`, never `discard_changes`, and never `git worktree remove --force`.

## Set up

For a new feature, with the work branch name your skill gives. Settle the questions first, so the run then proceeds without stalling:

1. If the branch already exists, ask the user whether to continue the feature it belongs to (by its directory name) or to choose another name.
2. Check `git status --short -- . ':(exclude).picard' ':(exclude).claude/worktrees'`. Pending changes are not part of the worktree, and on the target they would leave the fast-forward at the end to the user; ask whether to commit them first or to go on without them.
3. The current branch becomes the target; on a detached HEAD, ask the user for one.
4. Determine the install command, in this order, and ask now only if the candidates leave it unclear:
   1. the command the project instructions (CLAUDE.md and what it links to) give for installing dependencies or setting up a checkout;
   2. otherwise, for each lockfile in the repository root, its package manager's install in the variant that leaves the lockfile unchanged (e.g. `npm ci`, `uv sync --locked`), since the install must not change tracked files;
   3. otherwise, no install.

   Dependencies are installed, never copied or linked: a copied `.venv` holds absolute paths, and a linked `node_modules` would be shared by parallel sessions.

Then the work:

5. `git worktree add -b <work branch> "<main checkout>/.claude/worktrees/<feature-dir>"`, which branches from HEAD, the target.
6. If `.worktreeinclude` exists in the root, copy the git-ignored files it matches into the worktree. The command needs bash and GNU tools (`xargs -r`, `cp --parents`); keep the quotes, since paths may contain spaces:

   ```bash
   git ls-files -z --others --ignored --exclude-from=.worktreeinclude -- . ':(exclude).picard' | git check-ignore -z --stdin | xargs -0 -r cp --parents -t "<worktree>"
   ```

7. Only for a plan made by number-one: move it into the worktree with `mkdir -p "<worktree>/.picard"` and `mv ".picard/<feature-dir>" "<worktree>/.picard/"`. Move it, never copy it: a copy left behind would block the fast-forward if `.picard/` is not ignored.
8. `EnterWorktree` with `path` set to the worktree's absolute path.
9. Run the install command in the worktree, in the foreground with a 10 min timeout, then check that `git status --short` is still clean, since `integrate.md` step 1 would otherwise stop the integration. On a failure or a dirty tree, show the user and ask whether to go on or to stop; stopping is Leave below.

## Continue

For a continued feature (the requirement is the name `<feature-dir>`), one of three cases:

1. `git worktree list --porcelain` lists `<main checkout>/.claude/worktrees/<feature-dir>`: the run was started here. `EnterWorktree` with its `path`; copy and install are skipped, since they ran at setup. Read `.picard/<feature-dir>/PLAN.md`; the prefix of its `Branch:` line says whether it is a feature (`feat/`) or a fix (`fix/`). Then follow Continue steps 4–5 in `../make-it-so/flow/work-branch.md` (relative to this file).
2. `.picard/<feature-dir>/PLAN.md` in the main checkout has no `Branch:` line: the plan was made (by number-one) but never started. The slug is the directory's name minus its date prefix; read from the plan whether it fixes a problem (`fix/<slug>`) or not (`feat/<slug>`), and ask if that is unclear. Follow Set up above, including the move in step 7, then Record in `work-branch.md`, then Continue steps 4–5 in `work-branch.md` inside the worktree.
3. That `PLAN.md` has a `Branch:` line: it belongs to a make-it-so or engage run in the main checkout. Tell the user to continue it with that command, and stop.

## Integrate

In place of step 6 of `integrate.md`, once steps 1–5 passed in the worktree:

1. `ExitWorktree` with `keep`.
2. In the main checkout's root, depending on its state (the status command of Set up step 2):
   - on `<target>` and clean: `git merge --ff-only <work branch>`;
   - on `<target>` but not clean: no merge. Keep the branch, and give the user `git merge --ff-only <work branch>` and `git branch -d <work branch>` to run once the changes are settled;
   - on any other branch or a detached HEAD: `git fetch . <work branch>:<target>`, which fast-forwards a branch that is not checked out.
3. If the fast-forward is refused because `<target>` moved, `EnterWorktree` with the worktree's `path` again and repeat `integrate.md` from step 1, where step 5 commits only if the plan directory changed, then this list, once. On a second refusal or any other failure, keep the worktree and the branch, and tell the user. On an `index.lock` error, wait a moment and retry.
4. If `integrate.md` step 5 did not commit the plan directory (it is ignored), move it back with `mkdir -p .picard` and `mv "<worktree>/.picard/<feature-dir>" .picard/`. Move it, never copy it.
5. `git worktree remove "<worktree>"`. Then delete the branch: `git branch -d <work branch>` after the merge, `git branch -D <work branch>` after the fetch, since `-d` refuses a branch that is not merged into HEAD. In the not-clean case, keep the branch. If the removal fails, keep the branch too and give the user both commands.

Keep this order: a refused fast-forward thus leaves an intact worktree to retry in.

`RESULT.md` was written in `integrate.md` step 5, before the fast-forward. If the integration then ends differently, say so in the reply, and correct `RESULT.md` where it lands if the plan directory is ignored. Outside the worktree, `.picard/` resolves to the main checkout, so address the worktree's plan directory by its absolute path.

## Leave

For every stop without integration:

1. Write `RESULT.md` (the Report of `integrate.md`) into the worktree's plan directory, by its absolute path if the session has already left.
2. `ExitWorktree` with `keep`, unless the session has already left.
3. Report.

## Report additions

Add to the Report of `integrate.md`:

- while the worktree is kept: its path, the work branch, and that `/picard:all-hands-battle-stations <feature-dir>` from the main checkout continues it;
- the install command that ran, or that none ran, and whether `.worktreeinclude` files were copied;
- the two commands, when the fast-forward was left to the user.
