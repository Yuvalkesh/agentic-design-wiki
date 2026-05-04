# M3 — Dialog

Source: https://m3.material.io/components/dialogs/overview

## 2 variants

| Variant | When |
|---|---|
| **Basic** | Confirmations, simple choices, brief info. |
| **Full-screen** | Complex tasks (e.g., editing a long form on mobile). |

## When to use

- Confirmation before a destructive action.
- A choice that interrupts the user's flow on purpose.
- A short task that's faster as a modal than a new screen.

## When NOT

- Just to deliver info → use **Snackbar** or inline message.
- Long forms on desktop → use a separate page.
- Anything dismissible by a tap-outside that affects state — destructive flows need explicit confirm.

## Spec (basic dialog)

| Property | Value |
|---|---|
| Min width | 280dp |
| Max width | 560dp |
| Padding | 24dp |
| Corner | `extra-large` (28dp) |
| Surface | `surface-container-high` (level 3 tonal) |
| Scrim (background dim) | `scrim` 32% |

## Anatomy

1. **Icon** (optional) — 24dp, top-center or top-left.
2. **Headline** — `headline-small` (24sp).
3. **Body text** — `body-medium` (14sp).
4. **Action buttons** — text or outlined, right-aligned, max 2.

## Action button rules

- Always 2 max.
- Right-aligned (LTR), with confirm rightmost.
- Confirm button: filled or text. Cancel: text always.
- Verbs only ("Delete", "Save", not "OK").
- Destructive action: name the destruction. "Delete photo" not "Confirm".

## Microcopy

- **Headline:** state the question or outcome. "Delete this item?"
- **Body:** consequences. "This can't be undone."
- **Confirm button:** mirror the headline verb. "Delete"
- **Cancel button:** never "Cancel" alone for destructive actions — say what dismissing does. "Keep" or "Don't delete".

## Accessibility

- `role="dialog"`, `aria-modal="true"`.
- `aria-labelledby` → headline ID.
- Focus traps inside dialog. Esc closes. Initial focus on the *least destructive* action.
- Screen reader announces headline + body on open.

## HTML skeleton

```jsx
<div class="md-dialog" role="dialog" aria-modal="true" aria-labelledby="dlg-title">
  <h2 id="dlg-title" class="md-dialog__headline">Delete this item?</h2>
  <p class="md-dialog__body">This can't be undone.</p>
  <div class="md-dialog__actions">
    <button class="md-text-button">Keep</button>
    <button class="md-filled-button">Delete</button>
  </div>
</div>
```
