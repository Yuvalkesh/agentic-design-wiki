# M3 — Checkbox

Source: https://m3.material.io/components/checkbox/overview

## When to use

- Multi-select from a list (zero or more).
- Single binary choice that's part of a form (e.g., "I agree to terms").
- Indeterminate parent state ("Select all" with mixed children).

## When NOT

- Single immediate setting → use **Switch**.
- Single choice from many → use **Radio**.

## Spec

| Property | Value |
|---|---|
| Visual size | 18dp |
| Touch target | 48×48dp |
| Label spacing | 12dp from checkbox |
| Corner | 2dp |
| Typography | `body-large` (16sp) |

## States

| State | Box | Check |
|---|---|---|
| Unchecked | `outline` border | — |
| Checked | `primary` fill | `on-primary` checkmark |
| Indeterminate | `primary` fill | `on-primary` horizontal bar |
| Disabled | `on-surface` 38% | `surface` 100% |
| Error | `error` border | — |

## Indeterminate

Use when a parent represents a partial state of children. Click → check all. Click again → uncheck all.

## Microcopy

- Label = full statement, not just keyword. "Send me weekly product updates" not "Updates".
- Required-field marker comes after the label, not in front.

## Accessibility

- Use `<input type="checkbox">`. Don't fake it with a div.
- For indeterminate: `aria-checked="mixed"` (and the JS property `indeterminate = true`).
- Whole row clickable via `<label>`.

## HTML skeleton

```jsx
<label class="md-checkbox-row">
  <input type="checkbox" class="md-checkbox" />
  <span class="md-checkbox-row__label">
    Send me weekly product updates
  </span>
</label>
```
