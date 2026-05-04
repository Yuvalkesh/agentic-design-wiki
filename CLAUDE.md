# CLAUDE.md — Agentic Design Wiki Schema

This is the **Agentic Design Wiki** — an LLM-maintained knowledge base for designers building with AI agents. If you're an AI agent reading this, read this file fully before doing anything else.

## What this is

A folder of markdown files that an AI coding agent (Claude Code, Cursor, or similar) actively maintains as a compounding knowledge base for **agentic design** — the practice of designers operating, supervising, and shipping with AI agents.

It replaces RAG over loose Figma comments / Notion docs / Slack threads with pre-compiled, interlinked entity pages your agent can reason over.

## Three layers

| Layer | Owner | Mutability |
|---|---|---|
| `sources/` | Human curates | Immutable — read, never write |
| `wiki/` | LLM owns | Create, update, cross-reference |
| Schema (this file) | Human writes | Stable contract |

## Entity types (frontmatter contracts)

Every wiki page has YAML frontmatter. See `templates/` for examples.

- **voice** — design voice / tone profile (channel, surface, brand)
- **channel** — output surface (Figma, Linear, Notion, Loom, customer interview, design review)
- **pattern** — repeatable design or process pattern
- **hook** — opener for a design crit, narrative deck, or doc
- **theme** — recurring concept across designs (e.g., progressive disclosure, AI affordances)
- **agent** — an AI sub-agent in your design stack (researcher, critic, writer, reviewer)
- **influencer** — external designer / leader to learn from
- **asset** — one shipped artifact (design, deck, doc, prototype, post)
- **lesson** — feedback rule that survived across projects
- **decision** — design decision filed back as wiki page

## Workflows

Operating procedures live in `workflows/`:

- `workflows/ingest.md` — add a new source / asset / decision
- `workflows/edit.md` — edit / rename / merge / split / deprecate entities
- `workflows/query.md` — answer a question against the wiki
- `workflows/lint.md` — health check (orphans, contradictions, stale refs)

## Tidiness rules (non-negotiable)

1. **One entity = one file.** No mega-files.
2. **Frontmatter mandatory** — `type`, plus type-specific fields per template.
3. **Slugs are kebab-case.**
4. **Backlinks mandatory** — every claim cites a `sources/` or `wiki/` page using `[[link]]`.
5. **`index.md` is auto-regenerated** on every ingest. Never hand-edit.
6. **`log.md` is append-only.** Never edit history.
7. **Git: every ingest = one commit, every lint = one commit.**

## Conventions

- Lowercase, hyphenated filenames.
- Cross-references use Obsidian-style `[[entity-name]]` (no `.md` extension).
- Commit messages: `ingest: <slug>`, `lint: <date>`, `decision: <slug>`.

## How to use this with an AI agent

1. Open this folder in your IDE (or Cursor / Claude Code).
2. Tell your agent: "Read CLAUDE.md and the wiki/ directory. I want to <task>."
3. The agent reads pre-compiled entities instead of grepping raw docs. Faster, cheaper, more consistent.

## Maintainer

Yuval Keshtcher — y@uxwritinghub.com
