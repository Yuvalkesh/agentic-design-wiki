---
type: channel
name: figma-frame
surface_type: artifact
voice: [[figma-callout]]
audience: design + eng + PM reviewing a screen
cadence: per-project
last_updated: 2026-05-04
---

# Channel — Figma Frame

A single Figma frame published for review or hand-off.

## Audience

Design peers, engineers about to build it, PM about to ship it. They'll spend 30-90 seconds before forming an opinion.

## Format spec

- Frame title: `<screen-name> — <state>` (e.g., "Onboarding — empty inbox").
- Top-left callout: **Why this exists** (1-2 sentences).
- Top-right callout: **Open questions** (max 3).
- Bottom-left callout: **What this is NOT** (3 bullets max).
- Sticky on any AI-driven element: **Confidence + fallback**.

## Voice

[[figma-callout]] — direct, present-tense, no jargon.

## Patterns to use

- [[progressive-disclosure-for-ai]]
- [[confidence-as-color]]
- [[undo-first-design]]

## Patterns to avoid

- "Lorem ipsum" placeholder copy in frames going to crit.
- Nested auto-layouts more than 3 levels deep — refactor first.

## Quality gate (before sharing)

- [ ] Title states screen + state.
- [ ] "Why this exists" callout present.
- [ ] Any AI element has a confidence + fallback sticky.
- [ ] No `Lorem`, no `TBD`, no `Final`.
- [ ] Frame opens at 100% zoom and the full hierarchy is visible.
