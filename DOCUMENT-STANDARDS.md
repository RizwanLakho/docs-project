# Documentation Standards

## Every document starts with this header

```
---
Author: <who wrote/owns it>
Version: <semantic-ish, e.g. 1.0, 1.1, 2.0>
Status: Draft | In Review | Locked | Superseded
Dependencies: <other doc paths this one assumes/builds on, or "None">
Last Updated: <date>
Review Status: <e.g. "Reviewed by product owner", "Pending review">
---
```

## Version Bump Rules
- **Patch-level change** (typo, clarification, no meaning change): same
  version, just update `Last Updated`.
- **Meaningful content change that doesn't break dependents** (added detail,
  new example): bump minor (1.0 → 1.1).
- **Change that breaks something a dependent doc assumed** (schema field
  renamed, endpoint contract changed): bump major (1.x → 2.0) and check
  every doc listing this one in its `Dependencies` field for needed updates.

## Status Meanings
- **Draft** — actively being written, not safe to build against yet.
- **In Review** — content-complete, awaiting sign-off.
- **Locked** — safe to build against; changes require the version-bump
  discipline above, not silent edits.
- **Superseded** — replaced by a newer doc; kept for history, linked from
  its replacement.

## Why This Exists
With 15+ interdependent documents, "which version of the DB schema did the
API doc assume?" becomes a real question within months, not years. The
`Dependencies` field is what lets you trace: if `02-database` bumps to
2.0, grep every doc's `Dependencies` field for `02-database` and check
those first.
