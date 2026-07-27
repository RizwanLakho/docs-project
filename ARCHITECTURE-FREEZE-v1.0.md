---
Author: Rizwan (product owner)
Version: 1.0
Status: Locked
Dependencies: All documents listed below
Last Updated: 2026-07-27
Review Status: Declared by product owner
---

# Architecture Freeze v1.0

## Declaration

As of this date, the following documents are **Locked**. Implementation
begins against them. Further documentation is written only when real
development need surfaces it — not speculatively ahead of the code.

## Locked Documents

| Doc | Version | Path |
|---|---|---|
| System Architecture | 1.0 | `01-architecture/system-architecture.md` |
| Database Schema Overview | 1.0 | `02-database/schema-overview.md` |
| API Conventions | 1.0 | `03-api/api-conventions.md` |
| Knowledge Engine Spec | 1.0 | `04-knowledge-engine/knowledge-engine-spec.md` |
| AI Prompt Engine Spec | 1.0 | `05-ai-prompt-engine/prompt-engine-spec.md` |
| Astrology Calculation Engine Spec | 1.0 | `14-astrology-engine/calculation-engine-spec.md` |
| Architecture Decision Records | 1.0 | `15-adr/adr-index.md` |
| Feature Specification Template | 1.0 | `16-feature-spec-template/feature-spec-template.md` |
| Design Token System | 1.0 | `17-design-system/design-tokens.md` |

Nine documents. Everything else in the Master Index remains intentionally
unwritten until its trigger condition is met (a table is about to be
migrated, an endpoint is about to be built, a screen is about to be
designed, content is about to be authored).

## What This Unlocks

Per the roadmap milestone order, implementation starts at **Milestone 1 —
Authentication**, followed by Milestone 2 (User Profile + Birth Details) and
Milestone 3 (Subscription/Entitlement scaffolding), all of which build
directly against the locked API Conventions and Database Schema Overview
above.

## What Would Break the Freeze

Per `00-overview/DOCUMENT-STANDARDS.md`: any change to a locked document
that breaks an assumption another document made requires a version bump and
a check of every doc that lists the changed one in its `Dependencies`
field — not a silent edit. If a locked decision turns out to be wrong once
real code is written against it, that's normal — write a new ADR (or bump
the doc's major version) rather than treating the freeze as unchangeable.
The freeze is against *scope creep*, not against *correcting a mistake*.

## Deferred by Design (not forgotten)

- Product Design Bible — write after first real screens exist (Milestone 4-5)
- AI Knowledge Authoring Guide — write right before content authoring starts (Milestone 6-9)
- AI Orchestrator spec, Avatar Generation Engine spec, PDF Report Composer spec — write immediately before each is implemented (Milestones 7, 11, 10 respectively)
- Per-table DB schemas, per-endpoint API schemas, per-screen UI specs, per-feature docs (using the locked Feature Spec Template) — written just-in-time, one per unit of work, not batched upfront
- QA Manual, DevOps Guide, Growth/Monetization/Analytics/ASO/Localization/Backup/Security/Release Management docs — real modules for a mature product, correctly out of scope until there's a product to operate, grow, or secure
