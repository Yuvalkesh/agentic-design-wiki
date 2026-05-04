# content-systems/

Reference content systems your AI agent reads when writing UI strings, microcopy, error messages, empty states, and product writing.

A **content system** is the verbal counterpart to a design system. It defines voice, terminology, and patterns at the same level of rigor that a design system defines color and spacing.

## Currently loaded

- `microsoft/` — Microsoft Writing Style Guide highlights (voice, terminology, microcopy, accessibility writing).

## Coming soon

- `apple/` — Apple Style Guide.
- `google/` — Google Developer Documentation Style Guide.
- `mailchimp/` — Mailchimp Content Style Guide.
- `gov-uk/` — GOV.UK plain-English style.

## How agents use this

When a `skills/` recipe (e.g., `generate-error-message.md`) takes a `content_system` parameter, your agent:
1. Reads the system's `_README.md` to learn its conventions.
2. Reads the relevant pattern files (`voice.md`, `error-messages.md`, etc.).
3. Produces output that obeys the chosen system.

If both a `design_system` and `content_system` are passed (e.g., generate a snackbar with M3 visual + Microsoft microcopy), the agent layers them — design system wins on visual, content system wins on words.

## Add your own

1. Create `content-systems/<your-system>/`.
2. Add `_README.md` describing the system.
3. Cover at minimum: `voice.md`, `terminology.md`, `error-messages.md`, `empty-states.md`, `accessibility.md`.
4. Cite primary docs in every file.

## Don't fork the docs

Same rule as design systems — summarize for an AI agent, link to the source for the long form.
