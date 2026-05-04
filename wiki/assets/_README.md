# assets/

Each shipped artifact (a design, a deck, a doc, a prototype, a post, a Loom) gets its own folder.

## Folder convention

```
assets/<YYYY-MM-DD>-<slug>/
├── <slug>.md           # asset entity (frontmatter + index)
├── source.md           # the canonical artifact (or link)
├── brief.md            # what this was solving
├── crit-notes.md       # critique against rubric
├── decision-log.md     # design decisions made
└── *.{png,pdf,html}    # actual artifacts
```

## Asset entity frontmatter

```yaml
---
type: asset
channel: [[channel-name]]
date: YYYY-MM-DD
status: shipped | drafting | killed
voice: [[voice-name]]
patterns: [[[pattern-1]], [[pattern-2]]]
themes: [[[theme-1]]]
icp_tag: <one-tag>
perf:
  metric: null
  sample_size: 0
source: ./source.md
last_lint: YYYY-MM-DD
---
```

## When to create

Every time a designer or agent ships something. Even drafts that get killed — file the decision.
