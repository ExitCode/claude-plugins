# Check

When all tasks are done, dispatch one runner (`subagent_type: picard:runner`, `haiku`/`low`), with the scope your skill names for this step:

> Checks: `.picard/<feature-dir>/CHECKS.md`
>
> Run: <scope>

With `all` it runs every block A entry, then block B only if all of block A passed; with `block A` it runs only block A. It replies once with one line per entry. A slow entry (three times its expected duration or more, or a timeout) gets the same fix as a slow builder check (see `build.md` in this directory) before the review, then a re-run of that entry.

A re-run goes to the same runner with SendMessage within about 55 min of its last reply (`Run again: <scope>`), otherwise to a fresh runner with the `Checks:` line above and `Run: <scope>`. The scope is `block A`, `all` or entry IDs.
