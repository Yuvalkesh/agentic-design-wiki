# M3 — Top App Bar

Source: https://m3.material.io/components/top-app-bar/overview

## 4 variants

| Variant | Height | Use |
|---|---|---|
| **Center-aligned** | 64dp | Brand-forward, simple screens |
| **Small** | 64dp | Default for content-dense screens |
| **Medium** | 112dp (collapses to 64dp on scroll) | Hero title for sub-screens |
| **Large** | 152dp (collapses to 64dp on scroll) | Hero title with prominence |

## Spec

| Property | Value |
|---|---|
| Surface (resting) | `surface` |
| Surface (scrolled) | `surface-container` (level 2 tonal) |
| Title typography | `title-large` (22sp) for small/center; `headline-medium`/`headline-small` for medium/large |
| Padding | 16dp horizontal |
| Icon size | 24dp |
| Max trailing icons | 3 |

## Anatomy

1. Leading icon (back, menu, close) — 24dp, 16dp from left edge.
2. Title — left-aligned (small) or centered (center-aligned variant).
3. Trailing icons (search, more, etc.) — max 3.

## Scroll behavior

- **Small/Center:** stays fixed at top, surface tints when content scrolls under.
- **Medium/Large:** title shrinks to small variant on scroll up.

## Microcopy

- Title = current screen name, sentence case, max 2 words ideally.
- Don't repeat the app name in every screen's bar.
- Trailing icon labels (in tooltips): verb-first ("Search", "Refresh", "More options").

## Accessibility

- Leading icon = `<button>` with `aria-label`.
- Title = `<h1>` for the screen.
- App bar lives inside `<header>`.

## HTML skeleton

```jsx
<header class="md-app-bar md-app-bar--small">
  <button class="md-icon-button" aria-label="Back">
    <span class="md-icon">arrow_back</span>
  </button>
  <h1 class="md-app-bar__title">Inbox</h1>
  <button class="md-icon-button" aria-label="Search">
    <span class="md-icon">search</span>
  </button>
  <button class="md-icon-button" aria-label="More options">
    <span class="md-icon">more_vert</span>
  </button>
</header>
```
