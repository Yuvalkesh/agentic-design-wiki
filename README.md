# Agentic Design Wiki

A starter knowledge base for designers building with AI agents.

A folder. Markdown files. Your AI agent reads them, writes to them, and ships from them. No vector DB. No SaaS. No subscription. The same architecture Figma adopted for their canvas Skills.

> **Heads up:** This is a *starter*. The seed entries (3 patterns, 3 agents, 1 influencer) are examples. Replace them with your own as you go. The schema is the product, not the contents.

---

## What this is

This wiki is the operating layer between you and your AI design agents. Every entity an agent might need — a voice profile, a pattern, a critique rubric, a sub-agent persona — lives here as one markdown file.

When you ask Claude Code (or Cursor, or your own setup) to "draft microcopy for this screen," your agent reads the relevant voice profile + pattern + lesson — and produces output that's already on-brand on the first try.

**Why a folder, not a SaaS:**

- You own the data forever, in plain text, in git.
- Diff-able, branchable, mergeable — like code.
- Your agent reads it cheaper and faster than RAG over Notion.
- It compounds: every project adds entries the next project benefits from.
- Free.

---

## What's inside

```
.
├── CLAUDE.md            ← schema. Read this first if you're an AI.
├── principles.md        ← cross-surface design substrate
├── README.md            ← you are here
├── index.md             ← auto-regenerated table of contents
├── log.md               ← append-only history
├── sources/             ← raw inputs (immutable)
├── wiki/                ← LLM-owned entities
│   ├── voices/          ← tone profiles per surface
│   ├── channels/        ← Figma frame, design crit, Loom, etc.
│   ├── patterns/        ← repeatable design + process moves
│   ├── hooks/           ← openers for crits, decks, docs
│   ├── themes/          ← recurring concepts
│   ├── agents/          ← your AI sub-agents
│   ├── influencers/     ← designers worth studying
│   ├── assets/          ← shipped artifacts (one folder each)
│   ├── lessons-teaching/← feedback rules that survived
│   └── decisions/       ← filed design decisions
├── design-systems/      ← reference design systems (Material Design 3 loaded)
│   └── material-design/
│       ├── principles.md
│       ├── tokens/      ← color, typography, spacing, elevation, shape, motion
│       └── components/  ← Button, FAB, Card, Text Field, Switch, Checkbox,
│                          Snackbar, Nav Bar, Top App Bar, Dialog, Chip, Menu
├── content-systems/     ← reference content systems (Microsoft Style Guide loaded)
│   └── microsoft/
│       ├── voice.md
│       ├── top-10.md
│       ├── microcopy.md
│       ├── error-messages.md
│       ├── empty-states.md
│       ├── terminology.md
│       ├── accessibility.md
│       └── bias-free.md
├── skills/              ← agent recipes that produce design artifacts
│   ├── generate-button.md
│   ├── generate-form.md
│   ├── generate-empty-state.md
│   ├── generate-error-message.md
│   ├── generate-microcopy.md
│   ├── generate-onboarding-flow.md
│   ├── redline-design.md
│   └── audit-component.md
├── workflows/           ← ingest / edit / query / lint procedures
└── templates/           ← skeletons for each entity type
```

### What `design-systems/`, `content-systems/`, and `skills/` actually do

These are the **library** layer — reference material your agent reads when it generates real artifacts.

- **design-systems/** — third-party systems loaded as markdown. Your agent reads them when it needs to produce a button, a card, a dialog, etc. Currently ships with **Material Design 3** (full token set + 12 core components). Add Apple HIG, Fluent, or your own internal system the same way.

- **content-systems/** — same idea but for words. Voice, terminology, microcopy, error patterns, accessibility writing rules. Currently ships with **Microsoft Writing Style Guide** highlights.

- **skills/** — parameterized recipes that combine the two. `generate-button.md` takes `design_system=material-design` + `content_system=microsoft` + `intent=primary` + `label="Save changes"` and produces correct, accessible JSX on the first try. Eight skills shipped (button, form, empty state, error, microcopy, onboarding, redline, audit).

---

## Get started in 5 minutes

### 1. Get the folder

```bash
git clone https://github.com/Yuvalkesh/agentic-design-wiki.git
cd agentic-design-wiki
```

### 2. Install Obsidian (free)

[Download Obsidian](https://obsidian.md), open the cloned folder as a vault. You get the graph view, backlinks, and search for free.

### 3. Install your AI coding agent

Pick one:

- **[Claude Code](https://claude.com/claude-code)** — Anthropic's CLI. The setup this wiki was built for.
- **[Cursor](https://cursor.sh)** — IDE-native, also reads the folder fine.
- **Any other agent** — works as long as it can read markdown + follow `CLAUDE.md`.

### 4. Tell your agent the rules

Open the folder in your agent. Tell it:

> Read `CLAUDE.md` and the `wiki/` directory. From now on, every change you make follows the schema in `CLAUDE.md`. Use `[[backlinks]]`, write frontmatter, and append to `log.md` after every change.

### 5. Run your first task

Try one of these:

> Run skill `skills/generate-button.md`. Inputs: design_system=material-design, content_system=microsoft, intent=primary, label="Save changes", output_format=jsx. Save the output as a file.

> Run skill `skills/generate-empty-state.md` for an empty projects list. design_system=material-design, content_system=microsoft, cause=first-time, cta_action="Create project".

> Run skill `skills/audit-component.md` against this button: `<button>OK</button>`. design_system=material-design, content_system=microsoft, component_kind=button.

> Critique this Figma frame using the `wiki/agents/design-critic.md` agent. Output `crit-notes.md` in the asset folder.

> I want to study a new designer. Add a profile for [name] under `wiki/influencers/` using the influencer template. Pull their last 10 posts from LinkedIn.

---

## How to make it yours

### Add your own voice

Copy `templates/asset.md` style. Make a new file in `wiki/voices/` per brand or surface. Rename `figma-callout.md` if it doesn't match how you write.

### Add your own agents

Look at `wiki/agents/design-critic.md` as a model. Each agent is one markdown file with:
- Role
- System prompt (the actual instructions)
- Inputs / outputs
- Hand-offs to other agents
- Quality gate

### Add your own patterns

Whenever you make the same design move twice, file it under `wiki/patterns/`. After 3 uses, it earns a name.

### Ingest a real source

Drop a transcript, an interview, or a doc into `sources/`. Run the `workflows/ingest.md` procedure with your agent. It produces entities in `wiki/` and cites back to the source.

---

## How this connects to my newsletter

I write about agentic design + content design at **[agent.uxwritinghub.com](https://agent.uxwritinghub.com/)**.

Every Tuesday: one story about a real agent someone built, one technique you can try tonight, and the receipts behind whether it worked.

[**Subscribe to Agentic Content Design →**](https://agent.uxwritinghub.com/)

---

## Workshops + 1:1

I run workshops on building this kind of system end-to-end (Hebrew + English).

If you want to run an internal workshop, build a custom wiki for your design team, or just pair on getting one of these set up: **y@uxwritinghub.com**.

---

## License + attribution

MIT. Steal it, fork it, adapt it. If you ship something with it, I'd love to see it — drop me an email.

If you build a public version of your own wiki, attribution back here is appreciated but not required.

---

## Maintainer

**Yuval Keshtcher** — founder of UX Writing Hub. 17 years in content design. Builds AI content + design systems every day.

- Email: y@uxwritinghub.com
- Newsletter: [agent.uxwritinghub.com](https://agent.uxwritinghub.com/)
- LinkedIn: [/in/yuvalkeshtcher](https://www.linkedin.com/in/yuvalkeshtcher)
