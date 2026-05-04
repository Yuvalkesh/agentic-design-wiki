# decisions/

Filed design + process decisions. One file per decision.

## Filename convention

`YYYY-MM-DD-<short-slug>.md` — e.g., `2026-05-15-collapse-onboarding-into-empty-state.md`.

## Frontmatter

```yaml
---
type: decision
name: <slug>
date: YYYY-MM-DD
status: active | reversed | superseded
authors: [<name1>, <name2>]
---
```

## Body sections

1. **Decision** — what we decided, in one sentence.
2. **Context** — what triggered the decision.
3. **Options considered** — list with one-line pros/cons each.
4. **Choice + reasoning** — why we picked it.
5. **Reversal criteria** — what would make us undo this.
6. **Backlinks** — affected assets, related decisions, lessons.
