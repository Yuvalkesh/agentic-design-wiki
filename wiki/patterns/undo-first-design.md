---
type: pattern
name: undo-first-design
category: ux
maturity: stable
last_updated: 2026-05-04
---

# Pattern — Undo-First Design

Design the undo path before the action path. If undo is hard, the action is too risky to ship.

## When to use

- Any agent-driven mutation (auto-tagging, auto-replying, auto-archiving).
- Any destructive UI move (bulk delete, batch send, "apply to all").
- Any AI-generated content replacing user content.

## When not to use

- Truly idempotent reads.
- Outputs that are inherently auditable elsewhere (a generated email saved as draft is already undoable).

## Test

If you can't write the undo flow in 2 sentences, rewrite the action.

## Related patterns

- [[confidence-as-color]]
- [[red-team-your-own-design]]

## Lesson promoted from

- [[lesson-undo-or-dont-ship]]
