# M3 — Navigation Bar

Source: https://m3.material.io/components/navigation-bar/overview

## When to use

- Top-level navigation on **mobile**.
- 3-5 destinations.

## When NOT

- More than 5 destinations → use **Navigation Drawer**.
- Tablet/desktop → use **Navigation Rail** or **Drawer**.
- Inside a section (use **Tabs** instead).

## Spec

| Property | Value |
|---|---|
| Height | 80dp |
| Position | Bottom of screen, fixed |
| Surface | `surface-container` |
| Item width | Equal across bar |
| Icon size | 24dp |
| Label | `label-medium` (12sp / 500) |
| Active indicator | 64×32dp pill, `secondary-container` fill |

## States

| State | Icon | Label |
|---|---|---|
| Inactive | `on-surface-variant`, outlined | `on-surface-variant` |
| Active | `on-secondary-container`, filled | `on-surface` (always shown) |

## Active indicator

A pill behind the icon, 64×32dp, `secondary-container` color. Slides between items on switch.

## Labels

- **Always show** the active label.
- **Always show** all labels (M3 default — improves usability vs hidden M2 style).
- 1-2 words max.

## Microcopy

- Each label = noun. "Home", "Search", "Profile". Not "Go home" or "Search now".
- Don't repeat "page" or "screen" — implied.

## Accessibility

- Use `<nav>` semantic.
- Each item is `<a>` or `<button>` with the destination name.
- Active item has `aria-current="page"`.

## HTML skeleton

```jsx
<nav class="md-nav-bar">
  <a class="md-nav-bar__item md-nav-bar__item--active" aria-current="page">
    <span class="md-icon">home</span>
    <span class="md-nav-bar__label">Home</span>
  </a>
  <a class="md-nav-bar__item">
    <span class="md-icon">search</span>
    <span class="md-nav-bar__label">Search</span>
  </a>
  <!-- ... -->
</nav>
```
