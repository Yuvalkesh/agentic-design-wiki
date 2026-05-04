# Material Design 3 (M3)

Google's design system. Source of truth: https://m3.material.io

## What's loaded here

| File | Purpose |
|---|---|
| `principles.md` | The 3 M3 principles (Personal, Adaptive, Expressive) |
| `tokens/color.md` | Color system, color roles, dynamic color |
| `tokens/typography.md` | Type scale + roles |
| `tokens/spacing.md` | 4dp grid + density |
| `tokens/elevation.md` | 5 elevation levels + tonal elevation |
| `tokens/shape.md` | Corner radius scale |
| `tokens/motion.md` | Easing + duration tokens |
| `components/*.md` | One file per core component |

## Coverage

Core components included: Button, FAB, Card, Text Field, Switch, Checkbox, Snackbar, Navigation Bar, Top App Bar, Dialog, Chip, Menu.

This is *not* exhaustive. For the full spec read https://m3.material.io/components.

## When to use Material vs other systems

Material Design fits best for:
- Android apps (it's the platform default).
- Cross-platform apps targeting Android-first users.
- Web apps that want a modern, opinionated, accessible system out of the box.
- Internal tools where speed matters more than brand differentiation.

Material doesn't fit when:
- Building for iOS-only (use Apple HIG).
- Targeting heavy brand expression (Material's opinions are strong).
- Designing a system from scratch where you want the full "blank canvas".

## Citations

Every file in this folder cites material.io with deep links to the live spec.
