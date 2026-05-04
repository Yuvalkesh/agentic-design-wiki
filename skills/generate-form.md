# Skill — Generate Form

## Purpose
Produce a multi-field form with label, helper, error, and submit copy that matches the chosen design + content systems.

## Inputs

**Required:**
- `design_system`
- `content_system`
- `fields` — array of `{name, type, required, format_hint?}`. Types: text, email, password, number, select, checkbox, radio, textarea, file.
- `submit_intent` — what the form does ("Sign up", "Save changes", "Add member").
- `output_format` — html | jsx | all.

**Optional:**
- `layout` — single-column (default) | two-column.
- `cancel_action` — label for the secondary button (or `none`).

## Steps

1. **Load specs**
   - `design-systems/<design_system>/components/text-field.md` (and similar per field type).
   - `design-systems/<design_system>/components/button.md`.
   - `content-systems/<content_system>/microcopy.md`.
   - `content-systems/<content_system>/error-messages.md`.

2. **Per field, produce:**
   - **Label** — sentence case noun, no question.
   - **Helper text** (if `format_hint`) — 1 sentence in `content-systems` voice.
   - **Required marker** — per content-system rule.
   - **Validation rules** — derived from `type` + `required`.
   - **Error message** — for each rule, written in 4-part formula from `error-messages.md`.

3. **Submit + cancel buttons**
   - Run skill `generate-button.md` for each.
   - Submit = primary, label = `submit_intent`.
   - Cancel = text variant, label = `cancel_action` (or omit).

4. **Layout structure**
   - Single column: stack all fields, full-width inputs.
   - Two-column: pair short related fields (city + state), keep full-width for textarea/email.

5. **Add accessibility**
   - Each input wrapped by `<label for>`.
   - Required fields: `aria-required="true"`.
   - Error region: `aria-live="polite"` for inline errors.
   - Form-level error: `role="alert"` at top.

## Output format

```markdown
## Generated form

**Submit intent:** <intent>
**Field count:** <n>

### Microcopy review
| Field | Label | Helper | Errors |
|---|---|---|---|
| email | Email address | We'll never share this. | "Email must include @" / "Email is required" |

### Code
```<format>
<full form code>
```

### Accessibility checklist
- [x] Every field has a label.
- [x] Required fields announced.
- [x] Errors paired with fields by id.
- [x] Submit announces loading state.
```

## Quality gate

- [ ] No `placeholder=` used as the only label.
- [ ] Every field has helper or context.
- [ ] Errors follow the content system's error formula.
- [ ] Submit button verb mirrors the form's purpose.
- [ ] Tab order is logical (top-to-bottom, left-to-right).
- [ ] Source files were read (not invented).
