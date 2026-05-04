# M3 — Switch

Source: https://m3.material.io/components/switch/overview

## When to use

- An immediate, persistent on/off setting.
- The change takes effect right away (no Save button required).

## When NOT to use

- A choice in a form that requires Submit → use **Checkbox**.
- A multi-state setting → use **Segmented Button** or **Radio**.

## Spec

| Property | Value |
|---|---|
| Track size | 52×32dp |
| Thumb (off) | 16dp |
| Thumb (on) | 24dp |
| Thumb (pressed) | 28dp |
| Touch target | 48×48dp (visual smaller, hit area larger) |

## Colors

| State | Track | Thumb |
|---|---|---|
| Off | `surface-container-highest` | `outline` |
| On | `primary` | `on-primary` |
| Off + disabled | `surface-container-highest` 12% | `on-surface` 38% |
| On + disabled | `on-surface` 12% | `surface` 100% |

## Layout

- Switch on the right of the label (Western LTR).
- Label uses `body-large`, subtitle (if any) uses `body-medium` `on-surface-variant`.
- Tap target = entire row, not just the switch.

## Microcopy

- Label = noun phrase. "Notifications", "Auto-save".
- Don't write the state in the label ("Notifications: On"). The switch shows state.
- Subtitle (optional): one short sentence describing what flips.

## Don't

- Don't use a switch when "Save" is required afterwards.
- Don't use a switch for destructive actions (use confirmation pattern instead).
- Don't put a switch where a checkbox is conventional (terms acceptance, multi-select).

## HTML skeleton

```jsx
<label class="md-switch-row">
  <span class="md-switch-row__label">Notifications</span>
  <input type="checkbox" role="switch" class="md-switch" />
</label>
```
