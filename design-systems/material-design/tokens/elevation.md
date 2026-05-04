# M3 — Elevation

Source: https://m3.material.io/styles/elevation/overview

## 6 elevation levels (0-5)

M3 expresses elevation in **two ways**:
1. **Tonal elevation** — surface color shifts toward primary as elevation increases (default in M3).
2. **Shadow elevation** — drop shadow (used as accent or for drag/lift cues).

| Level | dp | Tonal use | Shadow |
|---|---|---|---|
| 0 | 0 | Background, surface | none |
| 1 | 1 | Cards (resting), surface-container-low | subtle |
| 2 | 3 | Top app bar (scrolled), surface-container | small |
| 3 | 6 | FAB, snackbar, surface-container-high | medium |
| 4 | 8 | Navigation drawer, surface-container-highest | medium |
| 5 | 12 | Modal sheet, dialog | large |

## Rule of thumb

- Use **tonal elevation** by default in M3. Saves shadow rendering and reads cleaner in dark mode.
- Add **shadow** when the element lifts off the surface in response to interaction (drag, hover on desktop, picked-up state).

## What changed from M2 → M3

M2 used shadow for everything. M3 prefers color. If you generate code that pairs both for a resting state, that's M2 behavior — pick one.

## For agents

```css
/* M3 tonal elevation token */
background: var(--md-sys-color-surface-container);
/* Implies elevation level 2 */
```

```css
/* M3 shadow token (only when needed) */
box-shadow: var(--md-sys-elevation-3);
```

Don't write hardcoded `box-shadow: 0 2px 4px rgba(0,0,0,0.1)`. Use the token.
