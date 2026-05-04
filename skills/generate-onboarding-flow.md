# Skill — Generate Onboarding Flow

## Purpose
Produce a 3-5 step onboarding flow with screen-by-screen layout brief + copy.

## Inputs

**Required:**
- `design_system`
- `content_system`
- `product` — 1-line description ("AI-driven design crit tool", "team task tracker").
- `aha_moment` — the specific outcome the user must reach to "get it" (e.g., "see their first AI critique", "complete their first task").
- `inputs_required` — array of data we need from the user (email, name, team size, etc.).

**Optional:**
- `length` — 3 | 4 | 5 steps (default 4).
- `progress_indicator` — yes (default) | no.

## Steps

1. **Load specs**
   - All `content-systems/<content_system>/*.md` (voice, microcopy, empty-states).
   - `design-systems/<design_system>/components/text-field.md`.
   - `design-systems/<design_system>/components/button.md`.

2. **Sequence the steps**
   - Step 1: orient the user — 1-line value statement, primary CTA "Get started".
   - Steps 2 to N-1: collect minimum needed inputs OR trigger the aha_moment.
   - Step N: confirmation + clear next action ("Open dashboard").

3. **Per step, design:**
   - Headline (declarative, ≤ 7 words).
   - Body (1-2 sentences, why this step exists).
   - Form fields (only what's strictly required — defer the rest to settings).
   - Primary CTA (verb mirroring step intent).
   - Secondary action ("Skip" or "Back" — never "Cancel" mid-onboarding).
   - Visual brief (1-2 sentences for an illustration or graphic).

4. **Reach the aha_moment by step N-1.**
   - If the flow reaches the end without showing the aha_moment, restructure.
   - If the aha_moment requires data we haven't collected, add a step or move the moment up.

5. **Progress indicator**
   - Step pills at top: filled for completed, outlined for current, hollow for upcoming.
   - "Step 2 of 4" text for screen readers.

## Output format

```markdown
## Generated onboarding flow

**Product:** <product>
**Length:** <n> steps
**Aha moment lands at:** Step <n>

---

### Step 1 of <N> — <Headline>

**Body:** <1-2 sentences>

**Fields:** none / <list>

**Primary CTA:** <verb>
**Secondary:** <Skip | Back | none>

**Visual brief:** <1-2 sentences>

---

### Step 2 of <N> — <Headline>
[...same shape...]

---

### Aha moment
<Description of what the user sees/does on the aha step>

---

### Microcopy review
- Voice consistent across steps: ✅
- No "Easy" / "Simple" / "Just": ✅
- Every step has a clear next action: ✅
```

## Quality gate

- [ ] Total steps ≤ 5.
- [ ] Aha moment reached before the end.
- [ ] No step asks for data not strictly required.
- [ ] Every step has a primary CTA verb.
- [ ] Skip-able when possible (don't trap users in onboarding).
- [ ] Last step opens the product, not another tutorial.
- [ ] Source files were read.
