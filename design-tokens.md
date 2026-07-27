---
Author: Rizwan (product owner) + Claude (drafting assistant)
Version: 1.0
Status: Locked (Architecture Freeze v1.0)
Dependencies: None (foundational, referenced by all future UI work)
Last Updated: 2026-07-27
Review Status: Reviewed by product owner
---

# Design Token System

## Why This Is Locked Now, Not Deferred

Everything else in the "still pending" pile (Product Design Bible, AI
Knowledge Authoring Guide, per-screen UI specs) is correctly deferred until
real screens or real content exist to write about — writing them now would
be guessing. Design Tokens are different: they're the one design artifact
that's genuinely **schema-like**, the same category as the DB schema or API
contract. The moment Flutter code starts and someone hardcodes `Color(0xFF...)`
inline in a widget instead of referencing a token, retrofitting consistency
across 100 screens later is exactly the expensive-to-change-after-the-fact
problem the freeze is meant to prevent. So: lock the values now, in both
Figma and Flutter, even before the Product Design Bible (the *rationale*
document) is written.

## Token Set (v1.0)

```json
{
  "colors": {
    "background": "#0B1020",
    "surface": "#131A2A",
    "primary": "#D4AF37",
    "secondary": "#5E8BFF",
    "success": "#2ECC71",
    "warning": "#F39C12",
    "error": "#E74C3C",
    "textPrimary": "#F5F6FA",
    "textSecondary": "#9AA3B2",
    "border": "#232B3E"
  },
  "radius": {
    "sm": 8,
    "md": 16,
    "lg": 24,
    "pill": 999
  },
  "spacing": {
    "xs": 4,
    "sm": 8,
    "md": 16,
    "lg": 24,
    "xl": 32
  },
  "elevation": {
    "flat": 0,
    "raised": 2,
    "overlay": 8
  }
}
```

These specific values are a starting proposal, not gospel — worth a quick
pass in Figma before locking the exact hex codes if you want to sanity-check
them against real screens first. What should not move once you start
building is the **shape** of this file (categories: colors, radius, spacing,
elevation, and typography scale below) — that's what both Flutter and Figma
need to agree on structurally so a token renamed once updates everywhere,
instead of hunting through 100 screens.

## Typography Scale (add before first screen is built)
```json
{
  "typography": {
    "displayLarge": { "size": 32, "weight": 700 },
    "headingLarge": { "size": 24, "weight": 700 },
    "headingMedium": { "size": 20, "weight": 600 },
    "bodyLarge": { "size": 16, "weight": 400 },
    "bodyMedium": { "size": 14, "weight": 400 },
    "caption": { "size": 12, "weight": 400 }
  }
}
```
Font family itself is a Product Design Bible decision (brand voice), not a
structural one — this scale works with whatever family gets chosen.

## Usage Contract

- **Flutter**: generate a `theme/tokens.dart` (or equivalent ThemeExtension)
  from this JSON — do not let widgets reference raw hex/px values.
- **Figma**: import as Figma Variables/Styles from the same JSON — designers
  and engineers reference the same source file, not two hand-maintained
  copies that drift.
- **Single source of truth**: this JSON file itself. Both Flutter and Figma
  outputs are generated *from* it, not maintained independently.

## What's Still Deferred (correctly, per the freeze)

- **Product Design Bible** — brand philosophy, color *psychology* rationale,
  glassmorphism-vs-neumorphism, animation rules, haptics, sound design. This
  is genuinely better written once 2-3 real screens exist to anchor the
  decisions in something concrete, rather than as abstract rules nobody's
  tested. Recommend writing it right after the first Dashboard/Horoscope
  screens are built (Milestone 4-5 in the roadmap), not before.
- **AI Knowledge Authoring Guide** — style/tone guidance for whoever writes
  the actual `career`/`love`/`health`/`finance` content into
  `knowledge_entries`. The *schema* for this is already locked
  (`knowledge-engine-spec.md`); the authoring guide is process guidance for
  content writers and is most useful written immediately before that content
  work starts (Milestone 6-9, when Horoscope/Compatibility/Dream need real
  authored entries) — writing it now, with no content written yet, risks
  the same guessing problem as writing screen specs before screens exist.
