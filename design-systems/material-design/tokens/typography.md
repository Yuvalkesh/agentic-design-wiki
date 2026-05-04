# M3 — Typography

Source: https://m3.material.io/styles/typography/type-scale-tokens

## Type scale

M3 has 5 categories × 3 sizes = 15 type roles. Use roles, not raw sizes.

| Category | Large | Medium | Small | Use for |
|---|---|---|---|---|
| **Display** | 57sp | 45sp | 36sp | Hero text, marketing |
| **Headline** | 32sp | 28sp | 24sp | Section headers |
| **Title** | 22sp | 16sp / 500 | 14sp / 500 | Card titles, app bars |
| **Body** | 16sp | 14sp | 12sp | Paragraph text, descriptions |
| **Label** | 14sp / 500 | 12sp / 500 | 11sp / 500 | Buttons, chips, captions |

`/500` = medium weight, otherwise regular (400).

## Tracking (letter-spacing)

| Role | Tracking |
|---|---|
| Display Large | -0.25 |
| Display Medium / Small | 0 |
| Headline (all) | 0 |
| Title Large | 0 |
| Title Medium | +0.15 |
| Title Small | +0.1 |
| Body Large | +0.5 |
| Body Medium | +0.25 |
| Body Small | +0.4 |
| Label Large | +0.1 |
| Label Medium | +0.5 |
| Label Small | +0.5 |

## Default font

**Roboto** (variable, all weights). M3 supports brand-fonts via the `Roboto Flex` substitution path. Code/mono: **Roboto Mono**.

## Line-height

M3 line heights are fixed per role (e.g., Body Large = 24sp, Headline Large = 40sp). Ratios are *not* uniform across the scale — they're tuned per role for readability.

## Practical rules for agents

- **Buttons** = `label-large`. Always.
- **Inputs** = `body-large`.
- **Body paragraphs** = `body-medium` (mobile) / `body-large` (desktop).
- **Top app bar title** = `title-large`.
- **Snackbar text** = `body-medium`.
- **Don't pile on weight changes.** M3 uses size + tracking to create hierarchy, not weight.

## Quick reference for agents

```css
/* M3 typography tokens */
font: var(--md-sys-typescale-body-medium);
/* This sets size, weight, line-height, tracking in one shot */
```
