# M3 — Motion

Source: https://m3.material.io/styles/motion/overview

## Two-axis design

Every motion combines a **duration** with an **easing curve**.

## Duration tokens

| Token | ms | Use for |
|---|---|---|
| `short-1` | 50 | Selection state changes (hover) |
| `short-2` | 100 | Small element fades |
| `short-3` | 150 | Small element movements |
| `short-4` | 200 | Small/medium movements |
| `medium-1` | 250 | Medium element movements |
| `medium-2` | 300 | Medium element transitions |
| `medium-3` | 350 | Medium element with travel |
| `medium-4` | 400 | Larger transitions |
| `long-1` | 450 | Container transformations |
| `long-2` | 500 | Container transformations |
| `long-3` | 550 | Long animations |
| `long-4` | 600 | Long animations |
| `extra-long-1` | 700 | Extra-long transitions |
| `extra-long-2` | 800 | (use sparingly) |
| `extra-long-3` | 900 | (use sparingly) |
| `extra-long-4` | 1000 | (use sparingly) |

## Easing curves

| Token | Bezier | Use for |
|---|---|---|
| `standard` | (0.2, 0, 0, 1) | Most transitions (default) |
| `standard-decelerate` | (0, 0, 0, 1) | Element entering screen |
| `standard-accelerate` | (0.3, 0, 1, 1) | Element exiting screen |
| `emphasized` | (0.2, 0, 0, 1) | Important transitions, attention |
| `emphasized-decelerate` | (0.05, 0.7, 0.1, 1) | Important element entering |
| `emphasized-accelerate` | (0.3, 0, 0.8, 0.15) | Important element exiting |
| `legacy` | (0.4, 0, 0.2, 1) | M2 compatibility (avoid) |

## Common combinations

| Action | Duration | Easing |
|---|---|---|
| Hover state | `short-1` | `standard` |
| Button press | `short-2` | `standard` |
| Snackbar enter | `medium-1` | `standard-decelerate` |
| Snackbar exit | `short-3` | `standard-accelerate` |
| Dialog open | `medium-2` | `emphasized-decelerate` |
| Dialog close | `short-4` | `emphasized-accelerate` |
| FAB transform | `long-2` | `emphasized` |
| Page transition | `long-1` to `long-2` | `emphasized` |

## Reduced motion

Honor `prefers-reduced-motion: reduce` — drop animations to ≤ 50ms or replace with crossfade. Required for WCAG 2.3.3.

## For agents

```css
/* M3 motion tokens */
transition: opacity var(--md-sys-motion-duration-medium-2)
                    var(--md-sys-motion-easing-emphasized-decelerate);
```

Don't write `transition: 0.3s ease`. Use the tokens.
