# M3 — Color

Source: https://m3.material.io/styles/color/system/overview

## Two-axis design

M3 color is built on **roles** (semantic) × **tones** (numeric, 0-100). Pick the role, the tone is automatic per light/dark mode.

## Core color roles

Every M3 theme defines these roles. Use the role, never the raw hex.

| Role | Use for | Pair with |
|---|---|---|
| `primary` | Most prominent component (FAB, key button) | `on-primary` |
| `on-primary` | Text/icons on primary | `primary` |
| `primary-container` | Standout fills, highlights | `on-primary-container` |
| `on-primary-container` | Text/icons on primary container | `primary-container` |
| `secondary` | Less prominent components | `on-secondary` |
| `secondary-container` | Standout fills, less prominent | `on-secondary-container` |
| `tertiary` | Contrasting accents (badges, callouts) | `on-tertiary` |
| `error` | Error states only | `on-error` |
| `error-container` | Error backgrounds | `on-error-container` |
| `background` | App background | `on-background` |
| `surface` | Component containers | `on-surface` |
| `surface-variant` | Inactive/disabled surfaces | `on-surface-variant` |
| `outline` | Borders, dividers | — |
| `outline-variant` | Subtle dividers | — |

## Surface containers (M3 only — new in M3)

Used for elevation-via-color rather than shadow.

| Role | Tone (light) | Tone (dark) |
|---|---|---|
| `surface-dim` | 87 | 6 |
| `surface` | 98 | 6 |
| `surface-bright` | 98 | 24 |
| `surface-container-lowest` | 100 | 4 |
| `surface-container-low` | 96 | 10 |
| `surface-container` | 94 | 12 |
| `surface-container-high` | 92 | 17 |
| `surface-container-highest` | 90 | 22 |

## Dynamic color

M3's killer feature: extract a seed color from the user's wallpaper, derive all roles algorithmically.

**For agents:** never assume a fixed color. Always express output in terms of roles. The compositor decides the hex.

## Contrast rules

- Body text: contrast ≥ 4.5:1 against its surface.
- Large text (≥ 18pt regular or 14pt bold): ≥ 3:1.
- Non-text UI (icons, borders): ≥ 3:1.
- M3 always pairs `xxx` with `on-xxx` such that contrast meets these. Use the pairs.

## Quick reference for agents

```css
/* WRONG */
background: #6750A4;
color: white;

/* RIGHT */
background: var(--md-sys-color-primary);
color: var(--md-sys-color-on-primary);
```
