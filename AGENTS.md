# Agent instructions

## Project documentation
- Start with [docs/README.md](docs/README.md) and the linked project guides.
- Treat documentation as part of implementation. Keep it accurate in the same
  change whenever behavior, interfaces, architecture, configuration, or
  developer workflows change.
- Never commit signing keys, credentials, or machine-specific `local.properties`.

## Shared documentation standard

This repository uses the shared Globalskills `documentation-standard` skill
for documentation quality and lifecycle rules. Before creating, updating,
reviewing, or reorganizing project documentation, load and follow that skill
from the local agent skill system. Its canonical source is
https://github.com/mariuszmarzec/globalskills/tree/master/skills/documentation-standard.

If the skill is unavailable, report the missing prerequisite and do not claim
to have applied the standard. If documentation changes are required for the
task, treat the missing skill as a blocker rather than guessing. Globalskills
owns the shared standard; this repository owns its documentation and source
of truth. Do not copy the full skill into this repository or impose a
one-size-fits-all documentation layout.

If `.specification/config.yaml` enables Full SDD, also load and follow the
Globalskills `specification-driven-development` skill. Full SDD approval and
traceability gates take precedence; Soft SDD must never weaken them.

## Soft documentation sync
For every change, check which documented behavior or workflow it affects.
Update the relevant page in the same change when it would otherwise become
incomplete or misleading. A behavior-neutral refactor needs no docs edit if
the docs remain correct; state why in the completion summary. Prefer linking
to canonical API docs and source files over duplicating them. Do not invent
unverified behavior.

Before finishing, report tests/verification and the documentation paths changed
(or why no update was required).
