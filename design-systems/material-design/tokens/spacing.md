# M3 — Spacing

Source: https://m3.material.io/foundations/layout/understanding-layout/spacing

## The 4dp grid

Every gap, padding, margin = multiple of **4dp**.

Most common values: 4, 8, 12, 16, 24, 32, 48, 64.

## Component-internal padding

| Component | Padding |
|---|---|
| Button (filled, tonal, outlined) | 24dp horizontal, 10dp vertical |
| Button (text) | 12dp horizontal, 10dp vertical |
| Card | 16dp |
| Text field (filled, outlined) | 16dp horizontal, 8dp vertical |
| Top app bar | 16dp horizontal |
| List item (one-line) | 16dp horizontal, 8dp vertical |
| Dialog | 24dp |
| Snackbar | 16dp |

## Touch target

**48×48dp minimum** for any interactive element. Visual size can be smaller; the tap target must be 48dp.

## Density

M3 supports **3 density levels**: default (mobile-first), compact (-1), and dense (-2). Compact reduces internal padding by 4dp per side. Dense reduces by 8dp per side.

Use density to pack more content in tools (admin dashboards, IDEs). Don't use density for consumer apps.

## Margins (page-level)

| Breakpoint | Margin |
|---|---|
| Compact (<600dp) | 16dp |
| Medium (600-840dp) | 24dp |
| Expanded (840-1240dp) | 24dp |
| Large (1240-1440dp) | 24dp |
| Extra-large (>1440dp) | 24dp |

## Gutters (between columns)

| Breakpoint | Gutter |
|---|---|
| Compact | 16dp |
| Medium / Expanded / Large / XL | 24dp |

## For agents

- Default to 16dp for component-internal padding.
- Default to 24dp between major sections.
- Touch target is non-negotiable: 48×48dp.
- If you ever write `padding: 7px` or `margin: 13px`, you broke the grid. Round to a multiple of 4.
