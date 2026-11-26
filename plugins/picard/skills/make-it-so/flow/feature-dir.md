# Feature directory

The user decides whether this run continues a feature or starts one, so you never search `.picard/` for a plan that might match.

If the requirement is nothing but the name `<feature-dir>` of an existing directory under `.picard/`, it continues that feature: the planning is paid for. Go on as your skill says for a continued feature.

Anything else is a new feature. Choose a short kebab-case slug for it and the feature directory `<feature-dir>` = `<yyyy-mm-dd>-<slug>` with today's date from `date +%F`. If the directory `.picard/<feature-dir>/` already exists, ask the user whether to continue that feature (by its directory name) or to plan this one under another name.

If the requirement leaves open *what* is wanted in a way that would change the plan, ask the user now: a question costs nothing here and a whole plan later. Questions about *how* belong to the planner.
