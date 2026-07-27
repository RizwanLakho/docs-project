---
Author: Rizwan (product owner) + Claude (drafting assistant)
Version: 1.0
Status: Locked (Architecture Freeze v1.0)
Dependencies: 01-architecture/system-architecture.md
Last Updated: 2026-07-27
Review Status: Reviewed by product owner
---

# API Conventions

## Versioning
All routes prefixed `/api/v1/...`. A breaking change to any endpoint's
request/response shape requires a new version prefix (`/api/v2/...`) for
that route — never a silent breaking change on `v1`.

## Standard Response Envelope
```json
{
  "success": true,
  "code": "OK",
  "message": "human-readable, optional",
  "data": { }
}
```
Errors use the same envelope with `success: false` and a stable `code`
(e.g. `AUTH_INVALID_TOKEN`, `ENTITLEMENT_REQUIRED`, `VALIDATION_ERROR`) —
the frontend should branch on `code`, never on `message` text.

## Auth
JWT access + refresh token pair. Access token in `Authorization: Bearer`
header. Refresh rotation on use (old refresh token invalidated once a new
one is issued).

## Entitlement Gating
A single middleware checks `subscription_tier` against a per-route config
before the controller runs. Every premium-gated route (Avatar, Compatibility,
Palm, Reports, Unlimited Chat) uses this same middleware — no per-controller
gating logic.

## Rate Limiting
Per-user and per-IP limits enforced at the API gateway/middleware layer,
not per-controller. Full quota table is a pending doc
(`rate-limiting-and-quotas.md`) — written once real usage patterns from
early testing inform sensible limits, rather than guessed numbers now.

## Endpoint List (v1)

```
POST   /api/v1/auth/register
POST   /api/v1/auth/login
POST   /api/v1/auth/refresh
POST   /api/v1/birth-details
GET    /api/v1/birth-details/:id
POST   /api/v1/birth-chart/:birthDetailsId
GET    /api/v1/horoscope?sign=&period=
POST   /api/v1/dream
POST   /api/v1/avatar/:birthChartId
POST   /api/v1/chat
POST   /api/v1/compatibility
POST   /api/v1/palm-scan
POST   /api/v1/report/:type
GET    /api/v1/subscription/status
POST   /api/v1/subscription/webhook
```
Admin endpoints are a separate prefix (`/api/v1/admin/...`), documented in
`admin-endpoints.md` (pending, written alongside the Admin Dashboard build).

## Pagination
List endpoints (e.g. chat_history, notifications) use cursor-based
pagination (`?cursor=&limit=`), not offset-based — avoids skip/duplicate
issues under concurrent writes.

## Status

Locked as of Architecture Freeze v1.0 for: versioning scheme, response
envelope, auth mechanism, and entitlement-gating pattern. Per-endpoint
request/response body schemas are written just-in-time per endpoint
(matching the Master Index build-order recommendation).
