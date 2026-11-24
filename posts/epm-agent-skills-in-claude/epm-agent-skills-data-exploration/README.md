# Oracle EPM Agent Skills in Claude: Platform Data Exploration

Companion notes for [Part 3: Platform Data Exploration](https://epmnerd.com/blog/epm-agent-skills-data-exploration).

This part has no downloadable script. Auth templates and the 200-file split live with Part 1:

- [Series companion](../) (`split_for_claude.py`, Basic/SSO auth examples)

## What the post covers

- Metadata reads: applications, plan types, dimensions, members
- Form artifact names (`OFS_…`) vs Forms UI labels
- Named form export and `configuredLoadRules`
- Business Concept discovery when the app has none

Keep passwords and real Connection objects out of this repo. Put Basic auth in `~/.oracle-epm/` on your machine.
