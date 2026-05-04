# Skill — Generate Empty State

## Purpose
Produce an empty state (illustration suggestion + headline + body + optional CTA) matching the design + content systems.

## Inputs

**Required:**
- `design_system`
- `content_system`
- `surface` — what's empty ("inbox", "projects list", "search results").
- `cause` — why it's empty: first-time | filter-result | post-action.
- `cta_action` — verb to recover (or `none`).

**Optional:**
- `tone` — default | celebratory | neutral.

## Steps

1. **Load specs**
   - `content-systems/<content_system>/empty-states.md` for the formula.
   - `design-systems/<design_system>/tokens/typography.md` for the headline/body type roles.

2. **Apply the empty-state formula**
   - **What this is for** (only if first-time and the user might not know).
   - **What to do next** (1 sentence with the CTA verb).
   - **Why it's empty** (only if it adds clarity, e.g., "No results match 'foo'").

3. **Match cause to phrasing**
   - first-time → "Your <surface> is empty. <CTA> to get started."
   - filter-result → "No <surface> match <filter>. <Adjust> the filter or <clear>."
   - post-action → "Nothing here. New <items> will show up automatically."

4. **CTA**
   - If `cta_action != none`, run `generate-button.md` with `intent=primary`.
   - Otherwise, skip the button — the surface stays passive.

5. **Visual brief**
   - Suggest a light illustration (not a sad face, not a broken icon).
   - Position: above the headline, max 200×200dp.
   - Don't suggest stock illustrations — describe a small custom mark.

## Output format

```markdown
## Generated empty state

**Surface:** <surface>
**Cause:** <cause>

### Headline
> <one sentence, sentence case, no period unless multiple sentences>

### Body
> <one sentence supporting context — or omit>

### CTA
- Variant: primary
- Label: "<verb>"

### Illustration brief
<2-3 sentences describing a custom illustration — shape, color hint, mood>

### Code
```<format>
<full empty state markup>
```
```

## Quality gate

- [ ] Headline ≤ 1 sentence.
- [ ] No "Oops" / "Whoops".
- [ ] CTA verb matches the surface (e.g., "New project" for projects).
- [ ] Doesn't include unimplemented features ("Coming soon!").
- [ ] Doesn't use sad imagery cues.
- [ ] Source files were read.
