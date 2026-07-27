---
Author: Rizwan (product owner) + Claude (drafting assistant)
Version: 1.0
Status: Locked (Architecture Freeze v1.0)
Dependencies: 01-architecture/system-architecture.md, 04-knowledge-engine/knowledge-engine-spec.md
Last Updated: 2026-07-27
Review Status: Reviewed by product owner
---

# Database Schema — Overview

Full per-table field-level docs are pending (`table-*.md` files, see Master
Index) and should be written before implementation of each specific table,
not all upfront — this overview is the locked contract: table names,
relationships, and which module owns each table. Field-level detail can
evolve without breaking anything that depends on this overview.

## Tables

```
users
  → owns: birth_details, subscriptions, chat_history, dreams, avatars,
    compatibility, reports, palm_scans, notifications

birth_details
  → belongs to: users
  → owns: birth_charts
  → supports multiple profiles per user (self, partner, etc. — via `label`)

birth_charts
  → belongs to: birth_details
  → owns: planet_positions
  → stores canonical chart_json (see calculation-engine-spec.md Section 9)

planet_positions
  → belongs to: birth_charts

horoscopes
  → belongs to: users (or generic, keyed by sign — see caching note below)

dreams
  → belongs to: users

avatars
  → belongs to: users, birth_charts

compatibility
  → belongs to: users
  → references two birth_details rows (person A, person B)

reports
  → belongs to: users
  → references source module records (traceability)

subscriptions
  → belongs to: users

notifications
  → belongs to: users

chat_history
  → belongs to: users, grouped by session_id

palm_scans
  → belongs to: users

knowledge_entries          -- NEW in v2, supersedes single knowledge_base table
knowledge_entry_history     -- see knowledge-engine-spec.md
knowledge_sources

prompt_templates            -- see prompt-engine-spec.md

orb_rules                   -- see calculation-engine-spec.md Section 3

progressed_charts           -- reserved, not built in v1

ai_usage_log                 -- see 11-cost-optimization (pending)
```

## Design Rules That Apply to Every Table

- Every table has `created_at`; tables that get updated post-creation have
  `updated_at`.
- Anything user-generated and premium-gated (avatars, reports, compatibility,
  palm_scans) stores enough reference data to reconstruct what was shown,
  not just a cached blob — needed for support/dispute resolution.
- `birth_details.tob_known` (boolean) is load-bearing: house-dependent
  calculations must check this flag, never assume a default time (see
  calculation-engine-spec.md Section 2.3).

## Caching Implication (affects schema, not just runtime)

Generic daily horoscopes are cacheable per `sign:date:period` — this means
`horoscopes` rows can be shared read-only across all users of a sign,
rather than duplicated per user. Confirm this in the per-table doc when
written (`table-horoscopes.md`) rather than assuming a per-user row schema
by default.

## Status

Locked as of Architecture Freeze v1.0 at the level of: table list,
ownership relationships, and the rules above. Field-by-field schemas for
each table are written just-in-time, per table, right before that table's
migration is implemented — this is deliberate (see Master Index build-order
recommendation), not an oversight.
