# Skill — Audit Component

## Purpose
Audit a single component (existing or proposed) against design-system spec + content-system voice + accessibility rules. Produces a pass/fail with specific fixes.

## Inputs

**Required:**
- `design_system`
- `content_system`
- `component_kind` — button | card | text-field | dialog | snackbar | menu | etc.
- `artifact` — code or screenshot of the component.

**Optional:**
- `state` — which state is being audited (default | hover | focus | disabled | error). Default: all.

## Steps

1. **Load specs**
   - `design-systems/<design_system>/components/<component_kind>.md`.
   - All token files in `design-systems/<design_system>/tokens/`.
   - `content-systems/<content_system>/microcopy.md`.
   - `content-systems/<content_system>/accessibility.md`.

2. **Run the 5-axis check**

   | Axis | Pass criteria |
   |---|---|
   | **Spec compliance** | Matches the size, padding, corner, type per system component file. |
   | **Token use** | All colors, type, spacing, motion via tokens. No hardcoded values. |
   | **State coverage** | All states (default + requested) implemented and visually distinct. |
   | **Microcopy** | Labels match content system rules (verb, length, case). |
   | **Accessibility** | Semantic HTML, ARIA where needed, focus visible, contrast met, touch target met. |

3. **Per axis, produce:**
   - Pass / Fail.
   - Evidence line (specific selector, attribute, or coordinate).
   - Fix line (if Fail) — copy-paste-ready.

## Output format

```markdown
## Audit — <component_kind>

**Verdict:** PASS / FAIL (with N findings)

### Axis check
| Axis | Result | Evidence |
|---|---|---|
| Spec compliance | ✅ PASS | Height 40dp, padding 24dp ✓ per `button.md` |
| Token use | ❌ FAIL | `background: #6750A4` should be `var(--md-sys-color-primary)` |
| State coverage | ⚠️ PARTIAL | Hover present, focus ring missing |
| Microcopy | ✅ PASS | "Save changes" — verb, sentence case, 2 words ✓ |
| Accessibility | ❌ FAIL | Touch target 36dp; needs ≥48dp |

### Fixes
1. Replace `background: #6750A4` with `background: var(--md-sys-color-primary)`.
2. Add focus ring per `tokens/elevation.md` (state layer 12% on focus).
3. Wrap button in container with `min-height: 48px` to meet touch target.

### Re-audit instructions
After fixes, re-run this skill on the updated artifact.
```

## Quality gate

- [ ] All 5 axes scored.
- [ ] Every fail has a specific fix.
- [ ] No "could be better" — every finding is binary pass/fail.
- [ ] Source files were read.
