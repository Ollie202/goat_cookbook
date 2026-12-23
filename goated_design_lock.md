---
name: goated-design-lock
description: Preserve an approved UI direction across coding agents by turning visual decisions into repository-owned source of truth before implementation continues.
---

# Goated Design Lock

*23 December 2026*

Use this whenever a visual direction has been approved and another coding agent will implement or continue the frontend.

> **A screenshot in chat is not a design system. Put the visual truth in the repository before handing off.**

## The recurring failure

```text
approved visual in chat
→ coding agent only receives prose
→ words like “clean”, “premium”, “simple”, “liquid glass” get reinterpreted
→ layout, spacing, mascot and hierarchy drift
→ generic vibecoded UI
```

The fix is to remove interpretation from the handoff.

## Minimum design lock

For a short build, add only what is needed:

```text
DESIGN.md
public/approved-assets...
optional design/reference image when available
```

Do not create a large design documentation tree.

## DESIGN.md must state concrete things

```text
TARGET VIEWPORT
Exact laptop/desktop size used for the approved screen.

INFORMATION HIERARCHY
What the eye should understand first, second, third.

LAYOUT
Sidebar width/proportion, hero height, content columns, card density.

VISUAL LANGUAGE
Background, accent colors, border/shadow strength, radius, typography scale.

LOCKED ASSETS
Logo, mascot, illustrations, icons that must be reused rather than recreated.

DO NOT
Specific drift patterns: giant hero, random charts, new cards, extra gradients, new nav items, mascot recreation, etc.
```

Prefer measurable instructions over adjectives.

Bad:

> Make it premium and simple.

Better:

> Hero is ~23% of viewport height. Greeting stays on one line at laptop widths. Active workflow must be visible above the fold. Yellow is accent-only.

## Asset rule

If the approved UI contains a custom mascot, logo, illustration or distinctive visual:

1. save it as a real repo asset;
2. reference that asset from the frontend;
3. tell coding agents not to recreate it from CSS/divs unless explicitly requested.

A recreated asset is a new design decision.

## Agent rule

`AGENTS.md` should say:

```text
Read DESIGN.md before frontend work.
Visual structure is locked.
Integration work must not redesign the product.
Functionality may change; layout hierarchy may not unless explicitly approved.
Use approved assets rather than recreating them.
```

## Handoff rule

Before giving the repo to another agent:

1. confirm the approved visual direction is represented inside the repo;
2. confirm custom assets are present;
3. make the coding agent read `DESIGN.md` first;
4. tell it to preserve functionality while matching the locked composition;
5. require it to compare the rendered result against the locked proportions before stopping.

## When redesign is allowed

Only redesign when:

- the user explicitly requests it;
- the approved layout prevents required functionality;
- real device/accessibility evidence shows a problem;
- the current design cannot support the required demo.

Do not redesign because the coding agent prefers a different component library or dashboard pattern.

## Core principle

> **Once a visual direction is approved, creativity moves from “what should this screen look like?” to “how do we implement the approved screen cleanly?”**
