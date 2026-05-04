# channels/

A **channel** is an output surface a designer ships to: Figma file, Linear ticket, Notion doc, Loom video, design review meeting, customer interview script, release note, etc.

## Frontmatter

```yaml
---
type: channel
name: <slug>
surface_type: artifact | meeting | doc | recording
voice: [[voice-name]]
audience: <one-line>
cadence: <weekly|per-project|on-demand>
last_updated: YYYY-MM-DD
---
```

## Body sections

1. **Audience** — who reads / watches / uses this surface.
2. **Format spec** — what fields, sections, length, file naming.
3. **Voice** — backlink to `[[voices/<name>]]`.
4. **Patterns to use** — backlinks.
5. **Patterns to avoid** — backlinks.
6. **Quality gate** — checklist before publishing.

## Examples to seed

- `figma-frame.md`
- `design-crit.md`
- `loom-walkthrough.md`
- `customer-interview.md`
- `linear-ticket.md`
- `release-note.md`
