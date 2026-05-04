---
type: pattern
name: progressive-disclosure-for-ai
category: ux
maturity: stable
last_updated: 2026-05-04
---

# Pattern — Progressive Disclosure for AI

Surface AI-generated content one layer at a time. Default to summary; let the user open the layers underneath.

## When to use

- Outputs that are long (research summaries, agent plans, generated copy).
- Outputs that need verification (citations, sources, sub-decisions).
- Any agent action with side effects — show the plan before the act.

## When not to use

- Time-critical UI (search-as-you-type, chat replies).
- Elements where the disclosure becomes the friction (don't hide the only useful action).

## Anatomy

1. **Glance layer** — one-line summary + 1 primary action.
2. **Inspect layer** — expandable: structured fields, citations, confidence.
3. **Trace layer** — opt-in: full agent transcript / chain-of-thought / token usage.

## Related patterns

- [[confidence-as-color]]
- [[undo-first-design]]
- [[agent-handoff-pattern]]

## Example assets

- [[2026-05-15-research-summary-card]] (placeholder for the first asset using this pattern)
