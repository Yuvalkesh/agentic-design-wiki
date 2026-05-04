# M3 — Card

Source: https://m3.material.io/components/cards/overview

## 3 card variants

| Variant | Surface | Border | Elevation | Use for |
|---|---|---|---|---|
| **Elevated** | `surface-container-low` | none | level 1 (rests), level 2 (hover) | Standard cards on neutral backgrounds |
| **Filled** | `surface-container-highest` | none | level 0 | Cards on already-elevated surfaces |
| **Outlined** | `surface` | `outline-variant` 1dp | level 0 | Highest contrast — when cards must be unmistakably grouped |

## Spec

- Corner: `medium` (12dp).
- Padding: 16dp.
- Min size: none (cards adapt to content).
- Max width on mobile: full width minus 16dp margin per side.

## Anatomy

A card can contain:
1. Media (image, video) — full-bleed at top.
2. Content area — padded 16dp.
3. Action buttons — text or outlined buttons, 8dp from bottom edge.

## Layout patterns

| Pattern | Use |
|---|---|
| **Horizontal stack** | Phones — one column |
| **Grid** | Tablets/desktop — 2-4 columns |
| **Masonry** | Image-heavy content |

## Interactivity

- Whole-card click → file as `<a>` or `<button>` for accessibility.
- Card with action buttons → don't make the card itself clickable too (split target = confusion).

## Microcopy

- Title: 1-2 lines, no period.
- Subtitle: 1 line, supplementary info.
- Body: max 3 lines (truncate the rest).

## HTML skeleton

```jsx
<article class="md-card md-card--elevated">
  <img src="..." alt="..." class="md-card__media" />
  <div class="md-card__content">
    <h3 class="md-card__title">Title</h3>
    <p class="md-card__body">Body text up to three lines.</p>
  </div>
  <div class="md-card__actions">
    <button class="md-text-button">Action</button>
  </div>
</article>
```
