# Skill — Generate Microcopy

## Purpose
Produce 1 or more UI strings (button label, tooltip, helper text, notification) that match the chosen content system.

## Inputs

**Required:**
- `content_system`
- `slot` — button | tooltip | helper | notification-title | notification-body | empty-state-headline | dialog-headline | dialog-confirm.
- `intent` — what the slot is for, in plain language ("save changes", "delete the file forever", "explain a setting").

**Optional:**
- `voice_override` — if you want a non-default tone (rare).
- `n` — how many alternatives to produce (default 3).

## Steps

1. **Load specs**
   - `content-systems/<content_system>/voice.md`.
   - `content-systems/<content_system>/microcopy.md`.

2. **Apply slot constraints**
   - button: verb, 1-3 words, sentence case, no period.
   - tooltip: noun-first or verb-first, ≤ 12 words, no period.
   - helper: format hint, 1 sentence, no period in single line.
   - notification-title: past tense, 1 line ("Message sent").
   - notification-body: 1 sentence detail.
   - empty-state-headline: declarative or imperative, ≤ 1 line.
   - dialog-headline: question or statement, action-implying.
   - dialog-confirm: mirrors headline verb, 1-2 words.

3. **Generate `n` alternatives**, ranked by:
   - Voice match (closest to system's voice).
   - Brevity.
   - Action-clarity.

4. **Apply the kill list**
   - Reject "click here", "OK", "submit", "please", "easy", "simple", "just".
   - Reject placeholder-only constructions.

5. **Mark each alternative**
   - ✅ best fit
   - ⚠️ acceptable but weaker
   - ❌ included only to show contrast (with rationale)

## Output format

```markdown
## Generated microcopy — <slot>

### Intent
> <intent>

### Alternatives
1. ✅ "<text>" — <why this is best>
2. ⚠️ "<text>" — <why this is acceptable but weaker>
3. ❌ "<text>" — <what's wrong with it>

### Slot constraints applied
- <constraint 1>
- <constraint 2>
```

## Quality gate

- [ ] Each alternative passes the slot's constraints.
- [ ] Best option has a rationale, not just "this is better".
- [ ] None of the alternatives use kill-listed phrases.
- [ ] Source files were read.
