# Integrate

Integrate only if block A (and block B, if it ran) passed and no review finding is open; otherwise keep the branch and go to Report below. You run the git commands yourself; conflicts go to a builder. Your skill states the authorisation for the local history rewrite and the merge, and its limits.

1. `git status --short` shows nothing outside `.picard/`; otherwise stop and tell the user.
2. `git -c sequence.editor=: rebase -i --autosquash <target>`, which folds the fixup commits into the commits they correct.
3. On conflicts, dispatch one builder (`picard:builder`, `opus`/`medium`). If it fails, run `git rebase --abort`, keep the branch and tell the user.

   > Resolve the conflicts of a rebase.
   >
   > Feature: `.picard/<feature-dir>/`, rebasing onto `<target>`
   >
   > Resolve each conflict keeping the intent of both sides, stage, and continue with `git -c core.editor=true rebase --continue` until the rebase finishes; never skip or abort.

4. If the target moved or a builder resolved conflicts, re-run the checks with scope `block A` (as in `check.md` in this directory), because the code under test changed; if it fails, keep the branch and tell the user.
5. Write `RESULT.md` (see Report below). Unless `git check-ignore -q .picard/<feature-dir>/` succeeds, commit the plan directory with `git add -- .picard/<feature-dir>/` and then `git commit -m "<message>" -- .picard/<feature-dir>/`.
6. `git switch <target>`, `git merge --ff-only <work branch>`, `git branch -d <work branch>`.

## Report

Tell the user what was built, what the checks showed, whether the feature was integrated or why not, where the result deviates from the plan, and what is open. Name the feature directory. Take the facts from the subagents' reports; if a check was not run or failed, say so. Persist the same report in `.picard/<feature-dir>/RESULT.md`, in step 5 above when integrating.
