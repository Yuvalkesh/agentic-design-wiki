# Skill — Generate Error Message

## Purpose
Produce an error message that follows the chosen content system's error formula, sized for the right channel.

## Inputs

**Required:**
- `content_system`
- `error_kind` — input-validation | network | permissions | not-found | server | rate-limit | payment | unknown.
- `severity` — field | section | action | app | critical.
- `context` — 1-line description of what the user was doing.

**Optional:**
- `technical_detail` — error code or stack trace (will go in a "Details" expand, not body).
- `recovery_steps` — array of suggested actions.

## Steps

1. **Load specs**
   - `content-systems/<content_system>/error-messages.md` for the formula.
   - `content-systems/<content_system>/voice.md` for tone.

2. **Apply the 4-part formula** (per the loaded content system):
   1. What happened (plain language, 1 sentence).
   2. Why (only if user can act on it).
   3. How to fix (specific verb).
   4. Where to learn more (link, optional).

3. **Map severity → channel + length:**
   | Severity | Channel | Max length |
   |---|---|---|
   | field | inline below input | 1 sentence |
   | section | banner above section | 1-2 sentences |
   | action | snackbar (reversible) or dialog (blocking) | 1-2 sentences |
   | app | persistent banner top of app | 2-3 sentences |
   | critical | dialog with explicit confirm | 2-3 sentences + recovery steps |

4. **Apply the kill list**
   - No "Oops" / "Whoops" for serious errors.
   - No "Sorry" as the entire message.
   - No "Please" prefix.
   - No raw error codes in body (move to Details).
   - No blame ("You entered..." → "The password didn't match").

5. **Suggest recovery**
   - If `recovery_steps` provided, format as bullets after the main message.
   - If not, propose 1-2 based on `error_kind` (e.g., network → "Check your connection. Try again.").

## Output format

```markdown
## Generated error message

**Kind:** <error_kind>
**Severity:** <severity>
**Channel:** <inline | banner | snackbar | dialog>

### Message
> <main message, 1-3 sentences>

### Recovery steps
- <step 1>
- <step 2>

### Details (collapsed)
<technical_detail if provided, monospace>

### A11y notes
- Use role="alert" or aria-live="polite" depending on severity.
- For dialog severity: focus on least-destructive action by default.
```

## Quality gate

- [ ] Message follows the 4-part formula.
- [ ] No banned phrases ("Oops", "Sorry" alone, "Please" before instructions).
- [ ] Specific recovery action included.
- [ ] Doesn't blame the user.
- [ ] Length matches severity.
- [ ] Tone matches severity (no jokes in payment failures).
- [ ] Source files were read.
