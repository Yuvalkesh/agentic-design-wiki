# M3 — Text Field

Source: https://m3.material.io/components/text-fields/overview

## 2 variants

| Variant | Surface | Border | When |
|---|---|---|---|
| **Filled** | `surface-container-highest` | bottom indicator only | Compact, less visual chrome |
| **Outlined** | transparent | full border | Forms, settings (default for web) |

## Spec

| Property | Value |
|---|---|
| Height | 56dp (single-line) |
| Padding | 16dp horizontal, 8dp vertical |
| Corner | `extra-small` (4dp) for both variants |
| Label typography | `body-small` (12sp) when floated, `body-large` (16sp) when resting |
| Input typography | `body-large` (16sp) |
| Helper text | `body-small` (12sp), 16dp below |

## Required parts

1. **Label** — always present, floats above on focus / value.
2. **Input area** — the editable text.
3. **Helper text** — under the field. Use for hints, character count, errors.

Optional: leading/trailing icon, prefix/suffix text, supporting tooltip.

## States

| State | Visual |
|---|---|
| Resting | `on-surface-variant` text + label |
| Focused | `primary` border (outlined) or bottom indicator (filled), `primary` label |
| Filled (not focused) | label floated to top, value showing |
| Error | `error` border + label + helper text + `error` icon trailing |
| Disabled | 38% opacity throughout |

## Microcopy

- **Label:** noun, sentence case ("Email address"). Not "Enter your email address."
- **Placeholder:** AVOID. Placeholders disappear and hurt accessibility. Use the label only.
- **Helper text (resting):** brief format hint or context. ("We'll never share this.")
- **Error message:** specific + actionable. ("Email must include @" not "Invalid input.")

## Validation timing

- On submit: always.
- On blur: if the field has format requirements (email, phone, password).
- On every keystroke: only for length counters and password strength meters.

## Accessibility

- Label MUST be a `<label for>` on the input.
- `aria-describedby` on the input, pointing to the helper text element.
- `aria-invalid="true"` when in error state.
- Error message MUST appear inside the helper-text region, not as a standalone toast.

## HTML skeleton

```jsx
<div class="md-text-field md-text-field--outlined">
  <label for="email" class="md-text-field__label">Email address</label>
  <input id="email" type="email" class="md-text-field__input"
         aria-describedby="email-helper" />
  <p id="email-helper" class="md-text-field__helper">We'll never share this.</p>
</div>
```
