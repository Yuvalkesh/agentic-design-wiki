---
type: pattern
name: confidence-as-color
category: ui
maturity: stable
last_updated: 2026-05-04
---

# Pattern — Confidence as Color

Encode model confidence as a *visual* property of the AI output, not a separate label.

## When to use

- AI suggestions inline (autocomplete, smart replies, generated cells).
- Agent outputs the user will accept/reject piecewise.
- Anywhere "the user needs to know which parts to double-check first."

## How

| Confidence | Color cue | UI state |
|---|---|---|
| High (>0.85) | Default text color | Inline, no badge |
| Medium (0.6-0.85) | Soft yellow underline | Hoverable explanation |
| Low (<0.6) | Soft red underline + icon | Click to inspect or replace |

## Pitfalls

- Don't color the *background* — it dominates the page.
- Don't use traffic-light red/yellow/green directly — softens better as accent underlines.
- Confidence thresholds must be tested, not chosen by feel.

## Related patterns

- [[progressive-disclosure-for-ai]]
- [[undo-first-design]]
