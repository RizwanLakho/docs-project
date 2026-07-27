---
Author: Rizwan (product owner) + Claude (drafting assistant)
Version: 1.0
Status: Locked (Architecture Freeze v1.0)
Dependencies: None (foundational)
Last Updated: 2026-07-27
Review Status: Reviewed by product owner
---

# System Architecture

## Diagram

```
┌─────────────┐      ┌──────────────────┐      ┌─────────────────┐
│  Flutter    │◄────►│  Node/Express API │◄────►│   PostgreSQL     │
│  Mobile App │      │  (REST, versioned)│      │   (source data)  │
└─────────────┘      └──────┬───────────┘      └─────────────────┘
                             │
              ┌──────────────┼──────────────────────┐
              ▼              ▼                       ▼
      ┌───────────────┐ ┌───────────┐        ┌────────────────┐
      │ Deterministic │ │  Redis     │        │  AI Gateway     │
      │ Engine Layer  │ │  Cache /   │        │  (LLM + Image)  │
      │ (Ephemeris,   │ │  Queue     │        │  provider-      │
      │ Palm CV,      │ │ (BullMQ)   │        │  agnostic       │
      │ Knowledge DB) │ └───────────┘        │  wrapper         │
      └───────────────┘                       └────────────────┘
                                                       │
                                              ┌─────────────────┐
                                              │ S3-Compatible   │
                                              │ Storage         │
                                              │ (avatars,       │
                                              │ reports, scans) │
                                              └─────────────────┘
```

## Core Architectural Rule

The **Deterministic Engine Layer** computes facts (astronomy via the
Astrology Calculation Engine, palm-line detection, knowledge lookups). The
**AI Gateway** only turns facts into human-readable language or images. The
AI Gateway never receives raw ambiguous instructions ("interpret this
chart") — it always receives structured, pre-computed data plus a
Knowledge Engine excerpt, and is told to explain *that*, nothing more
(full detail in `05-ai-prompt-engine/prompt-engine-spec.md`).

This is the rule every other locked document assumes. If this rule is ever
relaxed for a specific feature, that's significant enough to warrant its own
ADR (see `15-adr/adr-index.md`), not a silent exception.

## Components

| Component | Responsibility |
|---|---|
| Flutter App | UI, client-side state, offline caching of already-fetched content |
| Node/Express API | Auth, request routing, entitlement gating, orchestration between Engine Layer and AI Gateway |
| PostgreSQL | System of record — users, birth data, charts, knowledge entries, subscriptions |
| Redis | Response/computation cache (see `caching-strategy.md`, pending) + BullMQ job queue |
| Deterministic Engine Layer | Astrology Calculation Engine, Palm CV pipeline, Knowledge Engine reads |
| AI Gateway | Provider-agnostic wrapper around LLM (OpenAI/Gemini) and image-gen (OpenAI Images/Flux) calls, built from the seven-block Prompt Engine template |
| S3-Compatible Storage | Avatars, generated PDF reports, uploaded palm-scan images |

## Service Communication (v1)

For v1, all components above run as a modular monolith inside one Node
backend (in-process calls between modules, not separate deployed services)
except where a genuine reason exists to split early (none identified yet
for v1). The `07-backend-services` module map describes the *logical*
service boundaries (Auth/Astrology/AI/Palm/Avatar/Notification/Payment) that
the code should already be organized around internally, so that a future
split into real microservices — if usage ever justifies it — is a
deployment change, not a rewrite.

## Status

Locked as of Architecture Freeze v1.0. Changes after this point require a
new ADR explaining what changed and why, per the versioning standard in
`00-overview/DOCUMENT-STANDARDS.md`.
