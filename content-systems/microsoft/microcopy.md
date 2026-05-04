# Microsoft — Microcopy (Buttons, Labels, Prompts)

Source: https://learn.microsoft.com/en-us/style-guide/

## Buttons

| Rule | Example |
|---|---|
| Verbs only | "Save", "Delete", "Continue" — not "OK" |
| 1-3 words | "Add file" — not "Add a new file to this project" |
| Sentence case | "Save changes" — not "Save Changes" |
| Mirror the headline verb | Headline "Delete this item?" → button "Delete" |

### Standard button vocabulary

| Action | Verb |
|---|---|
| Confirm | name the action ("Save", "Send", "Delete") |
| Cancel from destructive | "Keep", "Don't delete" |
| Cancel from non-destructive | "Cancel" (acceptable) |
| Move forward | "Continue", "Next" |
| Move back | "Back" |
| Close a dialog | "Close" or "Done" |
| Close + save | "Done" (implies save) |
| Close + discard | "Discard" or "Don't save" |

## Form labels

- **Always present** (no placeholder-only fields).
- **Sentence case**, no colon at end.
- **Noun phrase**, not a question. ("Email address" — not "What's your email?")
- **Required marker** with `*` or "(required)" — placed *after* the label.

## Helper text

- Below the field.
- 1 short sentence.
- Format hint: "We'll never share this." / "Use 8-32 characters."
- Becomes error text when validation fails.

## Tooltips

- 1 sentence. Max 12 words.
- Sentence case, no period (UI tooltip rule).
- Verb-first if it describes an action ("Search projects").
- Noun-first if it describes a thing ("Last edited Mar 14").

## Confirmation prompts

Standard pattern:

```
Headline: "Delete project?"           ← question, action verb
Body: "This can't be undone."         ← consequence
Confirm: "Delete"                     ← mirrors headline
Cancel: "Keep"                        ← what dismissing does
```

## Notification copy

- **Title:** what happened, past tense. ("Message sent")
- **Body (optional):** 1 sentence with detail.
- **Action (optional):** verb. ("Undo", "Reply", "View")

## Loading states

| Where | Copy |
|---|---|
| Button | "Saving..." (verb-ing, 3 dots) |
| Inline | "Loading projects..." |
| Page | (Skeleton state — no copy needed) |
| Long task | "Uploading 3 files (1 of 3)..." |

Never just "Please wait." Always say *what* you're doing.
