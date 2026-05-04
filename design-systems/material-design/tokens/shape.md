# M3 — Shape

Source: https://m3.material.io/styles/shape/overview

## Corner radius scale

| Token | Radius | Use for |
|---|---|---|
| `none` | 0dp | Edge-to-edge containers |
| `extra-small` | 4dp | Snackbars, tooltips |
| `small` | 8dp | Chips, text fields |
| `medium` | 12dp | Cards (default), menus |
| `large` | 16dp | Dialogs, FAB |
| `extra-large` | 28dp | Bottom sheets, large surfaces |
| `full` | 50% (pill) | Buttons, FAB, badges |

## Asymmetric shapes

M3 supports per-corner control. Common patterns:

- **Bottom sheet:** `extra-large` top corners, `none` bottom corners.
- **Side sheet:** `extra-large` on inner corners, `none` on outer.
- **List item:** `none` everywhere except edges (rounded only at first/last).

## Rule of thumb

- Default to `medium` (12dp) for cards.
- Use `full` (pill) for buttons in expressive themes.
- Match the surface scale: large surfaces (sheets, dialogs) → larger radius.

## For agents

```css
/* M3 shape tokens */
border-radius: var(--md-sys-shape-corner-medium);
```

Asymmetric:
```css
border-radius:
  var(--md-sys-shape-corner-extra-large)
  var(--md-sys-shape-corner-extra-large)
  0
  0;
```
