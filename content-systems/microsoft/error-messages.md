# Microsoft — Error Messages

Source: https://learn.microsoft.com/en-us/style-guide/a-z-word-list-term-collections/term-collections/error-messages

## The 4-part error formula

Every error message answers in this order:

1. **What happened** (1 short sentence)
2. **Why it happened** (only if the user can act on it; otherwise omit)
3. **How to fix it** (specific, action-oriented)
4. **(Optional) Where to learn more** (link, if helpful)

## Example

❌ Bad: "Error 504. Network timeout."

✅ Good: "We couldn't reach the server. Check your internet connection and try again."

## Tone rules

- **No "Sorry"** as the whole message. Apologize only when MS is at fault, and only briefly.
- **No "Oops"** / "Whoops" — too cute for serious errors.
- **No "Please"** before instructions in errors. ("Try again" not "Please try again".)
- **No technical codes** in user-facing message body. Put them in a "Details" expand.

## Phrasing rules

| ❌ | ✅ |
|---|---|
| "An unexpected error occurred." | "Something went wrong on our end." |
| "Invalid input." | "Email address must include @." |
| "Operation failed." | "We couldn't save your changes. Try again." |
| "Access denied." | "You don't have permission to view this. Ask the owner to share it." |
| "Login failed." | "Your password is incorrect. Try again or reset it." |
| "Unable to process." | "We can't process this payment. Check the card details and try again." |

## Severity → channel

| Severity | Channel |
|---|---|
| Field-level (single input) | Inline below the field |
| Section-level (form-wide) | Banner at top of form |
| Action-level (after submit) | Snackbar (if reversible) or Dialog (if blocking) |
| App-level (lost connection) | Banner at top of app, persistent until resolved |
| Critical (data loss risk) | Dialog with explicit confirm to dismiss |

## What to NEVER do

- Don't blame the user. ("You entered the wrong password" → "The password didn't match.")
- Don't hide the error reason. ("Something went wrong" without any detail → useless.)
- Don't stack errors. (Show field-level OR form-level, not both.)
- Don't auto-dismiss errors that need user action.

## Checklist (paste into your review)

- [ ] States what happened in plain language.
- [ ] Suggests a specific next step.
- [ ] Free of technical jargon (or jargon is in a "Details" expand).
- [ ] Doesn't blame the user.
- [ ] Tone matches severity (don't joke in a payment failure).
- [ ] Less than 2 sentences when possible.
- [ ] Tested with screen reader.
