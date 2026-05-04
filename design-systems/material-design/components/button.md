# M3 — Button

Source: https://m3.material.io/components/buttons/overview

## 5 button variants

| Variant | When to use | Visual |
|---|---|---|
| **Filled** | Highest emphasis, primary action | `primary` fill, `on-primary` text |
| **Tonal** | Medium emphasis (secondary primary) | `secondary-container` fill |
| **Elevated** | Medium emphasis on busy surfaces | `surface-container-low` fill + shadow |
| **Outlined** | Medium emphasis, less prominent | transparent fill, `outline` border |
| **Text** | Lowest emphasis (dialog actions, inline) | transparent everything |

## Spec

| Property | Value |
|---|---|
| Height | 40dp |
| Min width | 48dp (touch target) |
| Padding | 24dp horizontal (12dp for text variant) |
| Corner | `full` (pill, 20dp radius for 40dp height) |
| Typography | `label-large` (14sp / 500) |
| Icon size | 18dp (when present) |
| Icon spacing | 8dp from label |

## States

| State | Filled | Outlined |
|---|---|---|
| Default | `primary` bg | `outline` border |
| Hover | +8% state layer | +8% state layer |
| Focus | +12% state layer + focus ring | +12% state layer + focus ring |
| Pressed | +12% state layer | +12% state layer |
| Disabled | `on-surface` 12% bg, `on-surface` 38% text | `outline` 12% border, `on-surface` 38% text |

## Choosing the variant

Decision tree:
- Is this the **single most important action** on the screen? → **Filled**
- Is it secondary to a filled button? → **Tonal** (or Outlined if surface is colorful)
- Is the surface visually busy or full of cards? → **Elevated**
- Is it inline with text or a low-emphasis dialog action? → **Text**

Never put two filled buttons on the same screen unless they're equally weighted (rare).

## Microcopy

- Verbs only. "Save", "Delete", "Continue".
- Max 3 words.
- Sentence case (M3 default), not Title Case.
- Never "OK" / "Cancel" — name the action.

## Accessibility

- Min touch target: 48×48dp (visual size 40dp + invisible padding).
- Focus ring required on keyboard focus.
- `aria-label` if icon-only.

## HTML/JSX skeleton

```jsx
<button class="md-filled-button">
  <span class="md-icon">add</span>
  <span class="md-label">Create</span>
</button>
```

```css
.md-filled-button {
  height: 40px;
  padding: 0 24px;
  border-radius: 20px;
  background: var(--md-sys-color-primary);
  color: var(--md-sys-color-on-primary);
  font: var(--md-sys-typescale-label-large);
  border: none;
  cursor: pointer;
}
```
