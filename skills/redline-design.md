# Skill — Redline Design

## Purpose
Produce a critique of a design (Figma frame, screenshot, or HTML) against a written rubric, with specific fixes.

## Inputs

**Required:**
- `design_system`
- `content_system`
- `artifact` — Figma link, screenshot path, or HTML/JSX code.
- `intent` — 1-line description of what the design is for.

**Optional:**
- `rubric` — custom rubric. If omitted, default rubric below applies.
- `severity_floor` — only flag issues at or above this severity (low | medium | high).

## Steps

1. **Load specs**
   - All token files in `design-systems/<design_system>/tokens/`.
   - `content-systems/<content_system>/microcopy.md`.
   - `content-systems/<content_system>/accessibility.md`.

2. **Load `wiki/agents/design-critic.md`** if it exists — borrow its rubric structure.

3. **Score the artifact against the default rubric** (or the supplied one):

   | Dimension | What to check |
   |---|---|
   | Token use | Does it use design-system tokens vs hardcoded values? |
   | Color contrast | All text meets 4.5:1 (or 3:1 for large)? |
   | Touch target | All interactive ≥ 48×48dp? |
   | Voice consistency | Microcopy matches content system? |
   | Action clarity | Every CTA has a verb? Sentence case? |
   | AI affordances | Any AI element has confidence + undo + fallback? |
   | Accessibility | Semantic HTML, alt text, labels, focus order? |
   | Cognitive load | ≤ 7 distinct actions per screen? |

4. **Produce 5-10 redlines, each:**
   - Specific location (coordinates, selector, or callout).
   - What's wrong (1 sentence, evidence-based).
   - Specific fix (copy-paste-ready when possible).
   - Severity (low | medium | high).

5. **Rank by impact × effort**, not order encountered.

6. **Flag blockers**
   - Any AI element without a fallback or undo path → blocker.
   - Any text below 4.5:1 contrast → blocker.
   - Any interactive < 48dp tap target → blocker.

## Output format

```markdown
## Redline — <artifact name>

**Intent:** <intent>
**Score (avg):** <n>/10

### Rubric scores
| Dimension | Score | Evidence |
|---|---|---|
| Token use | 7/10 | Header uses raw #6750A4 — should be `--md-sys-color-primary` |
| Contrast | 9/10 | Body text at 4.7:1 ✓ |
| ... | ... | ... |

### Redlines
1. **[high] Header** — Hardcoded color `#6750A4`. Replace with `var(--md-sys-color-primary)`.
2. **[medium] CTA "OK"** — Replace with the action verb ("Save changes").
3. ...

### Blockers
- AI suggestion at line 42 has no undo path — file as blocker.

### Hand-offs
- Microcopy fixes → run `generate-microcopy.md` for items 2, 5, 7.
- A11y deep-check → hand to `wiki/agents/accessibility-reviewer.md`.
```

## Quality gate

- [ ] Every score has specific evidence.
- [ ] Every redline has a copy-paste-ready fix.
- [ ] Blockers are flagged separately from low-severity issues.
- [ ] Source files were read.
