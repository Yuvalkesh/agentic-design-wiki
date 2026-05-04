# M3 — Chip

Source: https://m3.material.io/components/chips/overview

## 4 chip variants

| Variant | Use for |
|---|---|
| **Assist** | Smart action suggestion in context ("Turn on Wi-Fi", "Add to calendar") |
| **Filter** | Multi-select filters in a search/list |
| **Input** | User-entered values (tags, recipients) |
| **Suggestion** | Quick reply suggestions ("Yes", "Maybe", "Reply later") |

## Spec

| Property | Value |
|---|---|
| Height | 32dp |
| Touch target | 48×48dp |
| Corner | `small` (8dp) |
| Padding | 16dp horizontal |
| Typography | `label-large` (14sp / 500) |
| Icon size | 18dp leading, 18dp trailing |

## Visual styles

- **Outlined (default for Assist/Filter/Input):** transparent fill, `outline` border.
- **Elevated:** `surface-container-low` fill, level 1 elevation.
- **Selected (Filter only):** `secondary-container` fill, `on-secondary-container` text + check icon leading.

## Microcopy

- 1-3 words. Sentence case.
- Verbs for Assist + Suggestion. Nouns for Filter + Input.
- Don't repeat the field name. (In a "Topics" filter, the chips are "Design", "AI", "Engineering" — not "Topic: Design".)

## Accessibility

- Filter chips behave like checkboxes (`role="checkbox"`).
- Input chips need a "Remove" button (`aria-label="Remove tag-name"`).
- Touch target = 48dp even though visual = 32dp.

## HTML skeleton

```jsx
<!-- Filter chip -->
<button role="checkbox" aria-checked="true" class="md-chip md-chip--filter md-chip--selected">
  <span class="md-icon">check</span>
  Design
</button>

<!-- Input chip -->
<span class="md-chip md-chip--input">
  yuval@example.com
  <button aria-label="Remove yuval@example.com">×</button>
</span>
```
