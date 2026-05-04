# skills/

Agent recipes that produce design artifacts. Each skill is a markdown file your AI agent reads as instructions for a specific output (a button, a form, an empty state, a critique).

## Difference from `wiki/agents/`

- `wiki/agents/` defines **roles** (the design critic, the microcopy writer). They're personas your meta-agent calls.
- `skills/` defines **recipes** (generate a button, audit a flow, write an error). They're parameterized procedures any role can run.

Both layers are useful. Roles bring judgment; skills bring repeatability.

## Skill file structure

Every skill has the same shape:

```markdown
# Skill — <name>

## Purpose
One sentence on what this produces.

## Inputs
- Required input 1
- Required input 2
- Optional inputs

## Steps
1. ...
2. ...

## Output format
What the agent returns (HTML/JSX/Figma desc/markdown).

## Quality gate
Checks before declaring done.
```

## Currently loaded

| Skill | Produces |
|---|---|
| `generate-button.md` | A button component (HTML/JSX) in your chosen design system |
| `generate-form.md` | A multi-field form with validation copy |
| `generate-empty-state.md` | An empty state (visual + copy) |
| `generate-error-message.md` | An error message in your chosen content system |
| `generate-microcopy.md` | UI strings for buttons, labels, tooltips |
| `generate-onboarding-flow.md` | A 3-5 step onboarding flow with copy |
| `redline-design.md` | A critique of a design against a rubric |
| `audit-component.md` | An accessibility + voice audit of a component |

## How to invoke a skill

Tell your agent:

> Run skill `generate-button.md`. Inputs: design_system=material-design, content_system=microsoft, intent=primary CTA, label="Save changes". Output: JSX.

The agent reads the skill, fetches the listed inputs from `design-systems/` and `content-systems/`, and produces the output.

## Add your own

1. Create `skills/<skill-name>.md` using the structure above.
2. List the inputs your skill needs.
3. Reference the design/content systems by file path so the agent knows what to load.
4. Add a quality gate.
