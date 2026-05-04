# voices/

A **voice** is the tone + lexical fingerprint for a surface (a Figma callout, a Linear ticket, a Loom script).

## Frontmatter

```yaml
---
type: voice
name: <slug>
surface: figma | linear | notion | loom | crit | doc
brand: <brand-or-personal>
last_updated: YYYY-MM-DD
---
```

## Body sections (mandatory)

1. **One-line voice statement** — what this voice sounds like in 12 words.
2. **Lexical fingerprint** — 5-10 words/phrases that *only this voice* uses.
3. **Forbidden phrases** — kill list specific to this surface.
4. **Sentence-rhythm rule** — short/long mix, pacing.
5. **Anchor examples** — 3 lines that exemplify the voice.

## Cross-references

Voices link to channels (`[[channel-name]]`), patterns (`[[pattern-name]]`), and lessons (`[[lesson-slug]]`).
