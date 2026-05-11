---
description: "Guided session that walks the caller through the 3 foundational layers of the GCD ecosystem (GCD → System map → Loop map) with use-existing/refine/re-do/skip behavior at each layer. Calls the Design skills (`brainstorm-game-concept`, `map-game-systems`, `map-game-loops`) at decision points. Supports `--layer {gcd|systems|loops|all}` (default: all) for direct layer jumps. Use for deliberate GCD-ecosystem sessions — project kickoff (handles the new-project case), milestone refresh, or whenever the foundational design artifacts need structured maintenance. Replaces the prior `kickstart-new-project` orchestrator."
---

# Exploring the GCD Ecosystem — Guided Session

## Overview

This is the **primary entry point for working with the GCD ecosystem** in a deliberate session. It walks the caller through 3 foundational layers in dependency order — **GCD → System map → Loop map** — and at each layer offers a use-existing / refine / re-do / skip menu.

The GCD ecosystem is the persistent foundational design package for a project. Like the OST in Discovery, it's iteratively maintained over months/years — GCD sections get refined, system-map entries get added/removed, loop maps get refreshed by phase.

The orchestrator does not duplicate skill logic — every artifact-level operation is performed by calling the appropriate Design skill. The orchestrator's job is workflow control: which layer is in play, which operation, which existing artifact to load, which skill to invoke.

**This orchestrator is for when the caller wants the foundational design ecosystem specifically** — focused, fast, and refreshable on demand. For Product Strategy work, run `/jbg:build-product-strategy`. For OST work, run `/jbg:explore-ost`. Strategy and Discovery skills can be invoked directly when needed; this toolkit doesn't bake in whole-project runbooks.

This orchestrator **replaces the prior `kickstart-new-project` orchestrator.** The new-project case is handled here as a fresh-tree first run (no existing artifacts to refine; orchestrator walks each layer's "Re-do from scratch" path).

## When to use

Activate when the caller:

- Says "let's build the GCD," "open a design session," "refresh the design docs," "walk the GCD"
- Is at project kickoff and needs the foundational design package shaped before downstream work begins
- Is at a milestone refresh and needs to update GCD sections or refresh the system/loop maps
- Has gaps — already has some Design artifacts but is missing others, and wants the orchestrator to fill them deliberately

Do not use for:

- Whole-project kickoff that includes Strategy + Validation + Launch — out of scope; run the relevant Strategy / Discovery / Execution skills directly, plus `build-product-strategy` for the strategy synthesis
- Single-skill runs (just need the system map refreshed) — call `map-game-systems` directly
- Audits / health checks of existing design — run `/jbg:spec-panel` or `/jbg:council` against the GCD ecosystem instead
- Folding a decided-and-locked change into the design docs — run `explore-design-idea` at high commitment level to produce the impact analysis, then re-run this orchestrator on the affected layers

## Required input

1. **Project slug** — required; passed to all routed skills
2. **Layer flag (optional)** — `--layer {gcd|systems|loops|all}` (default: `all`). Allows callers to jump directly to one layer.
3. **Scope (optional, loop layer only)** — for the loop layer, scope can be `product` / `feature: [name]` / `flow: [name]` (multiple loop maps may exist per project). GCD and system map are project-scoped.

## Workflow

```
Explore-GCD Progress for [slug]:
- [ ] Slug confirmed
- [ ] Existing GCD-ecosystem artifacts inventoried
- [ ] Layer 1: GCD (foundation)
- [ ] Layer 2: System map
- [ ] Layer 3: Loop map
- [ ] Session summary delivered
```

### Setup — Inventory existing GCD-ecosystem artifacts

Inspect the canonical paths:

- GCD: `game-design/concepts/[slug]-concept.md`
- System map: `game-design/system-maps/[slug]-system-map.md`
- Loop maps: `game-design/loops/[slug]-loops-*.md` (one per scope)

Surface to the caller:

- "Found existing artifacts: GCD `[file]` (last touched [date]), system map `[file]`, [N] loop maps."
- "No existing artifacts found — this is a fresh project. The session will walk each layer's 'Re-do from scratch' path."

If `--layer` was specified, jump directly to that layer's loop. Otherwise proceed in order through all 3.

If `--layer` is on a layer whose parent layer has nothing (e.g., trying to refresh loops without a GCD), error gracefully: "Cannot work on loops — no GCD exists yet. Walk the GCD layer first or use `--layer all`."

### Layer 1 — GCD (foundation)

**Skill backing:** `brainstorm-game-concept` (8 sections: Premise, Player Fantasy, Genre/Market, Pillars, Audience, Tone, Monetization, Success Metrics)

**Status check:** does a GCD exist? Display section completeness if so.

**Menu (mandatory `AskUserQuestion`):**
- *Use existing GCD* — caller confirms; orchestrator notes the file location and proceeds
- *Refine specific sections* — caller picks which sections (multi-select supported); for each picked section, ask "do you know how to refine, or want to re-run that section's part of `brainstorm-game-concept`?" Apply refinements directly to the GCD file.
- *Re-do from scratch* — invoke `brainstorm-game-concept --slug [slug]` for a full re-author. Confirms before overwriting if a GCD exists.
- *Skip* — defer; orchestrator warns that downstream layers (system map, loop map) reference the GCD, so skipping creates dependency gaps

For *Re-do from scratch*: the new-project case lives here. No prior GCD → "Re-do from scratch" is the only meaningful option; orchestrator runs `brainstorm-game-concept` to produce the foundational artifact.

After Layer 1, move to Layer 2.

### Layer 2 — System map

**Skill backing:** `map-game-systems`

**Status check:** does a system map exist? Show pillar count, supporting-system count, dependency-graph integrity flag.

**Menu:**
- *Use existing*
- *Refine entries* — add new pillar/supporting system, edit existing, remove obsolete; multi-select supported
- *Re-do from scratch* — invoke `map-game-systems --slug [slug]` (re-derives from current GCD)
- *Skip*

For *Re-do from scratch* on a fresh project: derived from the just-authored GCD. For an existing project: re-derives from the current state of the GCD if Layer 1 made significant changes.

Move to Layer 3.

### Layer 3 — Loop map

**Skill backing:** `map-game-loops --phase {core|micro|macro|check|all} --scope {product|feature:[name]|flow:[name]}`

**Status check:** which loop maps exist (by scope)? Which phases have been completed per map?

**Scope-selection step:** "Which loop map are we working on?" — caller picks an existing scope or specifies a new one (`product`, `feature: [name]`, `flow: [name]`).

**Menu:**
- *Use existing (full pipeline complete for this scope)*
- *Refresh by phase* — re-run a specific phase (`--phase {core|micro|macro|check}`)
- *Re-do from scratch* — invoke `map-game-loops --phase all --scope [scope]`
- *Run integrity check* — invoke `map-game-loops --phase check` (the standalone integrity-check mode against an existing map)
- *Skip*

For multi-scope projects: ask whether to work on additional loop maps before ending the session.

### Wrap-up — Session summary

End with a verbal synthesis:

- "Explore-GCD session for `[slug]` complete."
- "Layers covered: [list with action taken — used existing / refined / re-done / skipped]"
- "GCD ecosystem state: GCD `[file]`, system map `[file]`, loop maps `[list]`."

Recommend next steps:

- "If significant refinements landed, run `/jbg:spec-panel` against the updated GCD ecosystem to catch consistency issues."
- "Schedule the next refresh on cadence — typically per-sprint or per-milestone for design work."

## Layer-to-skill routing summary

| Layer | Skill | Output path |
|---|---|---|
| 1. GCD (foundation) | `brainstorm-game-concept` | `game-design/concepts/[slug]-concept.md` |
| 2. System map | `map-game-systems` | `game-design/system-maps/[slug]-system-map.md` |
| 3. Loop map | `map-game-loops` | `game-design/loops/[slug]-loops-[scope].md` |

## Anti-patterns

Do not:

- Bypass the per-layer menu — every layer pass should give the caller use-existing / refine / re-do / skip
- Force every layer in every session — the `--layer` flag and "skip" option are first-class
- Generate a system map or loop map without first ensuring the GCD exists (Layer 1 dependency)
- Conflate this orchestrator with whole-project kickoff — this is GCD-ecosystem only
- Substitute this orchestrator for an audit — run `/jbg:spec-panel` against the GCD ecosystem with relevant dimensions in your prompt

## Log usage (mandatory final step)

Before the After-completion summary, append a single line to `game-design/.skill-usage-log.md` per the **Usage Log Entry block** (Block 3) in `STANDARD-METADATA.md`:

```
[YYYY-MM-DD] | explore-gcd | [project-slug] | [completed | abandoned | partial] | layers=[list] | ops=[N use-existing, N refine, N re-do, N skip]
```

If the caller abandoned the session mid-flow, log it as `abandoned` with which layer they exited at.

## After completion

Recommend in this order:

1. For significant refinements: "Run `/jbg:spec-panel` against the updated GCD ecosystem to catch consistency issues."
2. "Schedule the next `explore-gcd` session on cadence — per-sprint or per-milestone for active design work."
3. For pre-launch teams: "Run `pre-mortem` against the launch plan and `/jbg:spec-panel` for a multi-expert readiness review (external plugin); hand the synthesis to the marketing function for comms authoring."
