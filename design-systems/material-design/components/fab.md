# M3 — Floating Action Button (FAB)

Source: https://m3.material.io/components/floating-action-button/overview

## 4 FAB variants

| Variant | Size | Icon | When |
|---|---|---|---|
| **Small** | 40dp | 24dp | Compact screens, low emphasis |
| **Standard** | 56dp | 24dp | Default |
| **Large** | 96dp | 36dp | Hero action on landing screen |
| **Extended** | 56dp tall, auto width | 24dp + label | When the action needs explanation |

## Spec

- Position: bottom-right, 16dp from edge.
- Corner: `large` (16dp) for standard/small, `extra-large` (28dp) for large.
- Color (default): `primary-container` fill, `on-primary-container` icon.
- Elevation: level 3 (resting), level 4 (hover).
- Touch target: native size meets 48dp min.

## When to use a FAB

- One action that's clearly the most common user intent on this screen.
- If you can't name it in 1 verb, it's not a FAB.
- One FAB per screen. Period.

## Color variants

- **Surface** — `surface-container-high` fill (low contrast, used in Compose by default)
- **Primary** — `primary-container` fill (default web)
- **Secondary** — `secondary-container` fill
- **Tertiary** — `tertiary-container` fill

## Extended FAB

Use when the icon alone is ambiguous. Label = 1-2 words, max.

```jsx
<button class="md-fab md-fab--extended">
  <span class="md-icon">edit</span>
  <span class="md-label">Compose</span>
</button>
```

## Don't

- Don't put FABs in dialogs, sheets, or app bars.
- Don't put two FABs on the same screen.
- Don't shrink below 40dp (small) or grow above 96dp (large).
