# M3 — Snackbar

Source: https://m3.material.io/components/snackbar/overview

## When to use

- Brief, transient feedback after an action ("Message sent", "Item deleted").
- Optional one-tap reversal ("Item deleted — Undo").

## When NOT

- Critical information that must be acknowledged → **Dialog**.
- Persistent state info → **Banner** or in-page message.
- Blocking errors → **Dialog** or inline error.

## Spec

| Property | Value |
|---|---|
| Min height | 48dp |
| Max width | 568dp (single-line), 672dp (multi-line) |
| Padding | 16dp |
| Corner | `extra-small` (4dp) |
| Surface | `inverse-surface` (high contrast against page) |
| Text | `inverse-on-surface`, `body-medium` (14sp) |
| Action button | `inverse-primary` text |

## Position

- **Mobile:** bottom of screen, 16dp from edge, full-width minus 16dp margins.
- **Desktop:** bottom-left, 24dp from edges, max-width 568dp.

## Duration

| Length | Time |
|---|---|
| Short | 4 seconds |
| Long | 7 seconds |
| Indefinite | until dismissed (only with Action button) |

Pause auto-dismiss on hover/focus.

## Microcopy

- Message: max 2 lines. State the outcome, not the process. "Sent" not "Sending..."
- Action: 1 verb. "Undo", "Retry", "View".
- No CTA when the message is just confirmation.

## Don't

- Don't stack two snackbars. Replace.
- Don't put more than 1 action.
- Don't use for errors that need user attention longer than 7s.

## HTML skeleton

```jsx
<div class="md-snackbar" role="status" aria-live="polite">
  <span class="md-snackbar__label">Message sent</span>
  <button class="md-snackbar__action">Undo</button>
</div>
```
