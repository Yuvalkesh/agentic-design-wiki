# M3 — Menu

Source: https://m3.material.io/components/menus/overview

## When to use

- A list of actions that share a context.
- A picker for a single value (use over a Dialog when 5-10 options).
- An overflow ("more options") trigger.

## When NOT

- More than ~10 options → use a separate screen or a search field.
- Multi-select → use a Dialog with checkboxes or a List.

## Spec

| Property | Value |
|---|---|
| Min width | 112dp |
| Max width | 280dp |
| Item height | 48dp |
| Item padding | 12dp horizontal, with 8dp indent for icons |
| Corner | `extra-small` (4dp) |
| Surface | `surface-container` (level 2 tonal) |
| Item typography | `label-large` (14sp / 500) |
| Divider | 1dp `outline-variant`, 8dp gap above and below |

## Item anatomy

Each item:
1. Optional leading icon (24dp).
2. Label.
3. Optional trailing element (keyboard shortcut, sub-menu arrow, switch).

## Position

- Anchored to the trigger.
- Opens **below + right** of the trigger by default.
- Flips up if no room below.
- Never overlaps the trigger icon.

## Microcopy

- Verb-first for actions ("Edit", "Delete", "Share").
- Sentence case.
- Group destructive actions at the bottom, separated by a divider.
- Keyboard shortcut on the right, monospace optional, dimmed text.

## Accessibility

- `role="menu"` on the container, `role="menuitem"` on each item.
- Arrow keys navigate. Enter activates. Esc closes.
- Initial focus on the first item.

## HTML skeleton

```jsx
<ul class="md-menu" role="menu">
  <li role="menuitem" class="md-menu__item">
    <span class="md-icon">edit</span>
    Edit
    <span class="md-menu__shortcut">⌘E</span>
  </li>
  <li role="menuitem" class="md-menu__item">
    <span class="md-icon">share</span>
    Share
  </li>
  <li role="separator" class="md-menu__divider"></li>
  <li role="menuitem" class="md-menu__item md-menu__item--destructive">
    <span class="md-icon">delete</span>
    Delete
  </li>
</ul>
```
