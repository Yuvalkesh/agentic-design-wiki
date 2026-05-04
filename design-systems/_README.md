# design-systems/

Reference design systems your AI agent can read when generating UI.

Each design system gets its own subfolder. Files inside use the schema described per system's `_README.md`.

## Currently loaded

- `material-design/` — Google's Material Design 3 (M3) — principles, design tokens, and core components.

## Coming soon

- `apple-hig/` — Apple Human Interface Guidelines.
- `fluent/` — Microsoft Fluent 2.
- `polaris/` — Shopify Polaris.

## How agents use this

When a `skills/` recipe (e.g., `generate-button.md`) takes a `design_system` parameter, your agent:
1. Reads the system's `_README.md` to learn its conventions.
2. Reads the relevant `tokens.md` + `components/<name>.md`.
3. Produces output (HTML, JSX, Figma description, microcopy) that obeys the chosen system.

## Add your own

1. Create `design-systems/<your-system>/`.
2. Drop a `_README.md` describing the system + the file structure.
3. Add `principles.md`, `tokens.md`, `components/`.
4. Cite primary docs (`https://m3.material.io`, `https://developer.apple.com/design/`, etc.) in every file.

## Don't fork the docs

Don't copy entire spec pages. Summarize what an AI agent needs to make a *correct* component on first try, and link to the source for the full spec.
