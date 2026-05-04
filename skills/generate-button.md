# Skill — Generate Button

## Purpose
Produce a button component (HTML, JSX, or Figma description) that matches the chosen design system AND content system.

## Inputs

**Required:**
- `design_system` — e.g., `material-design`. Path: `design-systems/<name>/`.
- `content_system` — e.g., `microsoft`. Path: `content-systems/<name>/`.
- `intent` — primary | secondary | tertiary | destructive | text-only.
- `label` — the verb the user sees (e.g., "Save changes").
- `output_format` — html | jsx | figma | all.

**Optional:**
- `icon` — name of a leading icon (e.g., "save").
- `state` — default | loading | disabled | error.
- `width` — auto | full | fixed-px.

## Steps

1. **Load design system specs**
   - Read `design-systems/<design_system>/components/button.md` for variant + sizing + colors.
   - Read `design-systems/<design_system>/tokens/color.md` for the role to use.
   - Read `design-systems/<design_system>/tokens/typography.md` for the type role.
   - Read `design-systems/<design_system>/tokens/spacing.md` for padding.
   - Read `design-systems/<design_system>/tokens/shape.md` for corner radius.
   - Read `design-systems/<design_system>/tokens/motion.md` for hover/press transitions.

2. **Map intent → variant**
   - primary → highest-emphasis variant in the system (e.g., M3 Filled).
   - secondary → next-emphasis (e.g., M3 Tonal or Outlined).
   - tertiary → low-emphasis (e.g., M3 Text).
   - destructive → primary variant + error color role.
   - text-only → text variant.

3. **Validate label against content system**
   - Read `content-systems/<content_system>/microcopy.md`.
   - Check: verb-first? sentence case? ≤ 3 words? mirrors the action it triggers?
   - If fails, propose 2 alternatives + flag the original.

4. **Produce code**
   - Match `output_format`.
   - Use design-system token references, not hardcoded hex/px.
   - Include all states (default + the requested state).

5. **Add accessibility scaffolding**
   - 48dp+ touch target (or whatever the system mandates).
   - `aria-label` if icon-only.
   - Disabled state via `disabled` attribute, not just CSS.

## Output format

Default output:

```markdown
## Generated button

**Variant:** <Filled | Tonal | etc.>
**Label validated:** ✅ / ⚠️ (with note)

### Code
```<format>
<code>
```

### Token references used
- color: `--md-sys-color-primary`
- typography: `--md-sys-typescale-label-large`
- ...

### Accessibility checklist
- [x] Touch target ≥ 48dp
- [x] Sentence case
- [x] Verb-first label
- [x] aria-label present (if icon-only)
```

## Quality gate

- [ ] Code uses design-system tokens (no hardcoded colors/sizes).
- [ ] Label passes content-system microcopy rules.
- [ ] All requested states are rendered.
- [ ] Touch target meets minimum.
- [ ] Source files were read (not invented).

## Example invocation

> Run skill `generate-button.md`. Inputs: design_system=material-design, content_system=microsoft, intent=primary, label="Save changes", output_format=jsx, icon=save.
