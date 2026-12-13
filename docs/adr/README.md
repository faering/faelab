# Architecture decisions

One short file per decision (an ADR, architecture decision record): `NNNN-kebab-title.md`.
Don't edit a decision once accepted. To change one, add a new ADR that supersedes it and
update the old one's status.

| ADR | Decision | Status |
|-----|----------|--------|
| [0001](0001-cd-runs-only-after-ci.md) | CD runs only after CI succeeds: one pipeline chained with `needs` | Proposed |
| [0002](0002-build-once-promote-by-digest.md) | Build once, promote the same image by digest | Proposed |
| [0003](0003-health-checked-deploys-with-rollback.md) | Health-checked deploys with automatic rollback (blue/green to revisit) | Proposed |
| [0004](0004-staging-auto-production-on-approval.md) | Staging deploys automatically, production on the user's approval, same digest | Proposed |

Template:

```markdown
# NNNN. Title
Status: Proposed, Accepted or Superseded by NNNN. Date: YYYY-MM-DD.

## Context
## Decision
## Alternatives
## Consequences
## Revisit when
## Sources
```
