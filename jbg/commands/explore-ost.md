---
description: Guided session that walks the caller through the 4 layers of an Opportunity Solution Tree (Outcome → Opportunity → Solution → Hypothesis) with CRUD-with-skill-hooks behavior at each layer. At each layer, the caller can list existing entries, add new ones, refine existing ones, or remove existing ones (with cascade-delete on the subtree). Each layer offers exploratory skills the caller can invoke when they don't know exactly what to add or how to refine. Calls the `opportunity-solution-tree` skill for tree-mechanics primitives, and routes to layer-specific skills (`define-outcomes`, `assumption-mapping`, `signal-triage`, `ideate-solutions`, `explore-design-idea`, `design-experiments`) at decision points. Use for guided OST sessions — typically at project kickoff, sprint reviews, post-launch feedback cycles, or whenever the OST needs deliberate refinement. For quick programmatic node operations, call `opportunity-solution-tree` directly with `--op {init|add|edit|remove}`.
---

# Exploring the OST — Guided Discovery Session

## Overview

This is the **primary entry point for working with the OST** in a deliberate session. It walks the caller through the 4 layers in order — **Outcome → Opportunity → Solution → Hypothesis** — and at each layer offers a CRUD-with-skill-hooks menu:

- **Add new** (single or multiple) — direct input *or* invoke a layer-specific skill to explore
- **Refine existing** (single or multiple) — direct input *or* invoke a layer-specific skill to refine
- **Remove existing** (single or multiple) — confirm + cascade-delete the subtree
- **Skip layer / done with this layer** — move to the next layer

The orchestrator does not duplicate the tree-mechanics — every node-level operation is performed by calling the `opportunity-solution-tree` skill with the appropriate `--op`. The orchestrator's job is workflow control: which layer, which operation, which skill to offer for exploratory help, which nodes to scope subsequent layers under.

For programmatic single-node operations from another skill or orchestrator, call `opportunity-solution-tree` directly.

## When to use

Activate when the caller:

- Says "let's build/refine the OST," "open a discovery session," "walk me through the OST"
- Is at project kickoff and wants the OST shaped before downstream work begins
- Is at a sprint review, milestone, or phase transition and the OST needs refresh
- Is processing post-launch feedback and wants to fold new opportunities into an existing tree
- Is at a phase transition where Outcomes, Opportunities, or Solutions need to be added, refined, or removed

Do not use for:

- Single-node quick-capture (you know exactly what to add, no exploratory help needed) — call `opportunity-solution-tree --op add` directly
- Read-only inspection of the tree — call `opportunity-solution-tree --op read`
- Validation of tree integrity — call `opportunity-solution-tree --op validate`
- Full project kickoff (positioning, business model, validation) — those flows live outside the toolkit's first-pass scope; run the relevant Strategy / Discovery skills directly

## Required input

1. **Project slug** — required; passed to OST skill and all routed skills
2. **Scope** — `product` / `feature: [name]` / `flow: [name]`; one OST per scope
3. **Layer flag (optional)** — `--layer {outcomes|opportunities|solutions|hypotheses|all}` (default: `all`). Allows callers to jump directly to one layer rather than walking all four.

## Workflow

```
Explore-OST Progress for [slug] / [scope]:
- [ ] Slug + scope confirmed
- [ ] Tree loaded (or initialized if first run)
- [ ] Layer 1: Outcome — CRUD operations
- [ ] Layer 2: Opportunity — scoped to selected Outcome(s); CRUD operations
- [ ] Layer 3: Solution — scoped to selected Opportunity(ies); CRUD operations
- [ ] Layer 4: Hypothesis — scoped to selected Solution(s); CRUD operations
- [ ] Session summary delivered
```

### Setup — Load or initialize the tree

Call `opportunity-solution-tree --op read --slug [slug] --scope [scope]`. Three branches:

- **Tree exists** → load and display the current state (compact summary: count of Outcomes / Opportunities / Solutions / Hypotheses; list root Outcomes by ID + statement)
- **Tree does not exist** → ask: "No OST found for this scope. Initialize a new one? (y/n)"
  - If yes: this is a special case — the first Outcome must be defined before any other operation. Walk the caller through Outcome creation (see Layer 1 below, "Add new" branch); pass the resulting Outcome to `opportunity-solution-tree --op init` (which seeds the tree with that Outcome as root).
  - If no: end the session with a hand-off recommendation.
- **Layer flag specified and the layer's parent layer has nothing in it** → error gracefully ("Cannot work on Opportunities — no Outcomes exist yet. Walk the Outcome layer first or use `--layer all`.")

If `--layer` is specified, jump directly to that layer's loop (Step 2/3/4/5). Otherwise proceed in order.

### Layer 1 — Outcome

**List existing Outcomes** with their IDs, statements, status (active / paused / retired). If only one exists, display it; if multiple, list all.

**Menu (mandatory `AskUserQuestion`):**
- *Add new Outcome(s)*
- *Refine existing Outcome(s)*
- *Remove existing Outcome(s)*
- *Skip / done with this layer → move to Opportunities*

#### Operation: Add new Outcome(s)

Ask: "How many new Outcomes are we adding in this session?" (default 1; supports N).

For each new Outcome, ask: "Do you know what Outcome you want to add, or want to explore with a skill?"
- **Direct input** → take the Outcome statement + metric + time horizon + source from the caller. Apply a quick quality check (specific, measurable, time-bound, anchored). Confirm.
- **Explore with a skill** → invoke `define-outcomes --slug [slug] --scope [scope]` (the skill produces a candidate Outcome with rationale). Pass its output back; confirm with the caller.

Once each new Outcome is confirmed, call `opportunity-solution-tree --op add --layer outcome --slug [slug] --scope [scope] --statement [...] --metric [...] --time-horizon [...] --source [...]`.

#### Operation: Refine existing Outcome(s)

Ask: "Which Outcome(s) are we refining?" (multi-select supported). For each:

Ask: "Do you know how you want to refine this Outcome, or want to explore with a skill?"
- **Direct input** → take the field updates from the caller (statement / metric / time horizon / source). Confirm.
- **Explore with a skill** → invoke `define-outcomes --slug [slug] --scope [scope]` with the existing Outcome as input context. The skill re-evaluates whether the Outcome should be reframed; the caller chooses to apply or discard.

Apply via `opportunity-solution-tree --op edit --node [id] --slug [slug] --scope [scope] [field updates]`.

#### Operation: Remove existing Outcome(s)

Ask: "Which Outcome(s) are we removing?" (multi-select supported). For each, call `opportunity-solution-tree --op remove --node [id] --slug [slug] --scope [scope]`. The OST skill performs the cascade-delete confirmation step (lists every node about to be removed and requires explicit confirmation) — do not bypass it.

After each operation, loop back to the Layer 1 menu OR move to Layer 2 if caller indicates done.

### Layer 2 — Opportunity

**Scope-selection step:** Ask the caller which Outcome(s) the Opportunity work should sit under (multi-select supported — caller can refine Opportunities across multiple Outcomes in one session).

**List existing Opportunities** under the selected Outcome(s) with their IDs, statements, evidence source, confidence.

**Menu (mandatory `AskUserQuestion`):**
- *Add new Opportunity(ies)*
- *Refine existing Opportunity(ies)*
- *Remove existing Opportunity(ies)*
- *Skip / done with this layer → move to Solutions*

#### Operation: Add new Opportunity(ies)

For each new Opportunity, ask: "Do you know the Opportunity, or want to explore with a skill?"
- **Direct input** → take statement + evidence source + confidence. Verify customer-framing ("I struggle to..." / "I wish I could..."); reject feature-framing ("we should add a...").
- **Explore with a skill** → offer relevant skills based on data availability:
  - "**Pre-experience / no real users yet** → `assumption-mapping --scope [scope]` (surfaces opportunities by stress-testing assumptions across 8 risk categories)"
  - "**Post-experience / have signal data** → `signal-triage` (synthesizes feedback / sentiment / cohort data into opportunity backlog)"
  - "**Have customer interview data** → `summarize-interview` (already-recorded interviews) or `interview-script` (need to gather first)"
  - Caller picks one (or multiple); orchestrator invokes the chosen skill(s) and folds the resulting opportunity backlog in. Each surfaced opportunity becomes a candidate to add.

For each candidate Opportunity to add, call `opportunity-solution-tree --op add --layer opportunity --parent [parent-outcome-id] --slug [slug] --scope [scope] --statement [...] --evidence-source [...] --confidence [...]`.

#### Operation: Refine existing Opportunity(ies)

Same pattern: direct input OR offer the same set of skills (assumption-mapping for re-stress-testing assumptions; signal-triage for re-checking against fresh signal; interview-* for new qualitative data).

Apply via `opportunity-solution-tree --op edit --node [id]`.

#### Operation: Remove existing Opportunity(ies)

Per Outcome layer pattern: confirm via OST skill's cascade-delete (Solutions and Hypotheses under the removed Opportunity will also be deleted).

### Layer 3 — Solution

**Scope-selection step:** Ask which Opportunity(ies) the Solution work should sit under (multi-select supported).

**List existing Solutions** under the selected Opportunity(ies) with their IDs, statements, status (proposed / in-design / shipped / killed).

**Menu (mandatory `AskUserQuestion`):**
- *Add new Solution(s)*
- *Refine existing Solution(s)*
- *Remove existing Solution(s)*
- *Skip / done with this layer → move to Hypotheses*

#### Operation: Add new Solution(s)

For each new Solution, ask: "Do you know the Solution, or want to explore with a skill?"
- **Direct input** → take statement + status (default: `proposed`).
- **Explore with a skill** → offer:
  - "**Generate candidate Solutions for this Opportunity** → `ideate-solutions --slug [slug]` (produces 3–5 candidates with hypothesis seeds)"
  - "**Pressure-test a specific Solution proposal** → `explore-design-idea` (commitment level Early idea / Leaning toward)"
  - Caller picks; orchestrator invokes; each surfaced candidate becomes a Solution to add.

Per candidate, call `opportunity-solution-tree --op add --layer solution --parent [parent-opportunity-id] --slug [slug] --scope [scope] --statement [...] --status proposed`.

If `ideate-solutions` produced hypothesis seeds, capture them — they become candidate Hypothesis nodes in Layer 4.

#### Operation: Refine existing Solution(s)

Direct input OR `explore-design-idea` (commitment level: Decided pending review or Executing — for impact tracing of an in-flight Solution).

#### Operation: Remove existing Solution(s)

Per pattern: cascade-delete confirms via OST skill.

### Layer 4 — Hypothesis

**Scope-selection step:** Ask which Solution(s) the Hypothesis work should sit under (multi-select supported).

**List existing Hypotheses** under the selected Solution(s) with their IDs, statements, status (untested / in-experiment / validated / falsified).

**Menu (mandatory `AskUserQuestion`):**
- *Add new Hypothesis(es)*
- *Refine existing Hypothesis(es)*
- *Remove existing Hypothesis(es)*
- *Skip / done with this layer → end session*

#### Operation: Add new Hypothesis(es)

For each, ask: "Do you know the Hypothesis, or want to explore with a skill?"
- **Direct input** → take statement (XYZ form: "If we ship X, then Y population will Z") + evidence-required + status (default: `untested`). Verify XYZ-form discipline.
- **Explore with a skill** → offer:
  - "**Hypothesis seeds carried from `ideate-solutions`** (if Layer 3 invoked ideate-solutions, surface those seeds as ready-to-add candidates)
  - "**Design an experiment to test this Hypothesis** → `design-experiments --slug [slug]` (produces an executable experiment spec; the experiment artifact lives outside the OST but the Hypothesis node gets `experiment_ref` populated)"

Per candidate, call `opportunity-solution-tree --op add --layer hypothesis --parent [parent-solution-id] --slug [slug] --scope [scope] --statement [...] --evidence-required [...] --status untested`.

If `design-experiments` was invoked, edit the new Hypothesis node to add `experiment_ref` pointing to the experiment spec file.

#### Operation: Refine existing Hypothesis(es)

Direct input (typically updating status as experiments complete: `in-experiment` → `validated` / `falsified`) OR `design-experiments` (re-design the experiment if the original was inconclusive).

#### Operation: Remove existing Hypothesis(es)

Per pattern: cascade-delete (Hypotheses are leaves so no descendants — but the experiment artifact in `experiment_ref` is *not* deleted, it's left in place as historical record).

### Wrap-up — Session summary

End with a verbal synthesis:

- "OST session for `[slug]` / `[scope]` complete."
- "Outcomes touched: [list of IDs and operations applied]"
- "Opportunities touched: [list]"
- "Solutions touched: [list]"
- "Hypotheses touched: [list]"
- "Tree file: `claudedocs/discovery/[slug]-ost-[scope].md` (last touched [YYYY-MM-DD])"

Recommend next steps based on what was done:

- "Hypotheses added without experiments yet → run `design-experiments` for the priority ones"
- "Solutions added with commitment-level concerns → run `explore-design-idea` for deeper pressure-test"
- "If you added Outcomes that need Opportunity backlogs surfaced → run `assumption-mapping` (pre-experience) or `signal-triage` (post-experience)"
- "Schedule the next OST refresh on cadence — typically per-sprint or per-milestone"

## Layer-to-skill routing summary

| Layer | "Explore with a skill" options |
|---|---|
| Outcome | `define-outcomes` |
| Opportunity | `assumption-mapping` (pre-experience) · `signal-triage` (post-experience) · `interview-script` + `summarize-interview` (qualitative gather) |
| Solution | `ideate-solutions` (generate candidates) · `explore-design-idea` (pressure-test candidate) |
| Hypothesis | `design-experiments` (turn hypothesis into testable experiment spec) |

## Anti-patterns

Do not:

- Bypass the per-layer menu — every layer pass should give the caller add/refine/remove/skip
- Force every layer in every session — the `--layer` flag and the "skip / done with this layer" option are first-class
- Generate Solutions or Hypotheses without first selecting the Opportunity / Solution they sit under
- Skip the cascade-delete confirmation — the OST skill enforces this; do not call `--op remove` with auto-confirm
- Add nodes from ideated candidates without the caller's explicit pick — surface candidates, let caller choose
- Conflate this orchestrator's role with whole-project kickoff — this is OST-only; for project-level work, run Strategy / Discovery / Design skills directly

## Log usage (mandatory final step)

Before the After-completion summary, append a single line to `game-design/.skill-usage-log.md` per the **Usage Log Entry block** (Block 3) in `STANDARD-METADATA.md`:

```
[YYYY-MM-DD] | explore-ost | [project-slug] | [completed | abandoned | partial] | layers=[outcomes,opportunities,...] | ops=[N add, N edit, N remove]
```

If the caller abandoned the session mid-flow, log it as `abandoned` with which layer they exited at. The log is the toolkit's only observability mechanism — silent runs produce no learning.

## After completion

Recommend in this order:

1. For Hypotheses without experiments: "Run `design-experiments` for the priority Hypotheses to produce executable experiment specs."
2. For Solutions added as `proposed` that warrant deeper pressure-test before commitment: "Run `explore-design-idea` (commitment level: Leaning toward / Decided pending review)."
3. For Outcomes that lack Opportunity coverage: "Run `assumption-mapping` (pre-experience) or `signal-triage` (post-experience) to surface Opportunities under those Outcomes."
4. "Schedule the next `explore-ost` session on cadence — per-sprint, per-milestone, or per-content-drop for live games."
5. For post-launch teams: "On a monthly cadence, run `sentiment-analysis` → `signal-triage` → re-run this orchestrator (`--layer opportunities`) to fold new signal-shaped opportunities into the tree. Optionally hand top hypotheses to `design-experiments` for production-rigor specs."
