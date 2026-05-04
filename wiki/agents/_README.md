# agents/

The **AI sub-agents** in your design stack. Each one is a focused operator your meta-agent (Claude Code, etc.) hands a task to.

## Frontmatter

```yaml
---
type: agent
name: <slug>
role: critic | researcher | writer | reviewer | builder | curator
status: active | drafting | retired
last_updated: YYYY-MM-DD
---
```

## Body sections (mandatory)

1. **Role description** — what this agent owns.
2. **System prompt / persona** — the actual instructions.
3. **Inputs it expects.**
4. **Outputs it produces.**
5. **Hand-offs** — which other agents it triggers.
6. **Quality gate** — how to know its output is good enough.

## Seed agents

- `design-critic.md` — applies rubric-based critique.
- `ux-researcher.md` — synthesizes interview + analytics into themes.
- `microcopy-writer.md` — drafts UI strings against voice.
- `accessibility-reviewer.md` — checks WCAG + cognitive load.
- `competitive-scanner.md` — pulls and tags competitor patterns weekly.
- `decision-historian.md` — files decisions to `wiki/decisions/`.
