# Review fixes

This step follows the reviewer's first reply; your skill says how that review is dispatched and which scope the checks are re-run with after fixes.

When the reviewer replies, note `git rev-parse HEAD` as the reviewed state `<sha>`. If it only fixed trivial things, re-run block A before integrating. For defects it reports, dispatch a builder (`picard:builder`, `opus`/`medium`):

> Feature: `.picard/<feature-dir>/`
>
> <the findings>
>
> These fixes correct work already committed on this branch.

Then re-run the checks (as in `check.md` in this directory) with the scope your skill names, then have the findings re-checked: by the same reviewer with SendMessage within about 4 min of its reply, otherwise by a fresh reviewer (`picard:reviewer`) at `opus`/`medium`, since the job is narrow.

> Re-check: `.picard/<feature-dir>/`
>
> Reviewed at: `<sha>`
>
> <the findings>

The reviewer checks only those findings against `git diff <sha>..HEAD` and the new results, plus whether the fixes introduced a defect, and replies in its usual form. One round of this; what is still open afterwards goes to the user.
