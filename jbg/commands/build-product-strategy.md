---
description: "Guided session that walks the caller through the 5 layers of building a complete Product Strategy artifact (Competitive context → Market understanding → Engagement model → Revenue model → Product Strategy synthesis) with use-existing/refresh/from-scratch/skip behavior at each layer. Routes to the Strategy & Market skills (`competitor-analysis`, `market-segment-research`, `engagement-flywheel`, `revenue-strategy`, `product-strategy`) as the layer-specific exploratory work; final output is the Product Strategy synthesis (vision + 9-section canvas + launch readiness) drawing on all upstream layers. Supports `--layer {competitive|market|engagement|revenue|synthesis|all}` (default: all) for direct layer jumps. Use for deliberate Product Strategy sessions — typically at project kickoff, pre-launch, quarterly strategic refresh, or after a major pivot. The toolkit doesn't bake in whole-project runbooks; for broader scope, chain Strategy / Discovery / Design skills directly alongside this orchestrator."
---

# Building a Product Strategy — Guided Session

## Overview

This is the **focused orchestrator for producing a complete Product Strategy artifact**. It walks the caller through 5 layers in dependency order — **Competitive → Market → Engagement → Revenue → Product Strategy synthesis** — and at each layer offers a use-existing-artifact / refresh / run-from-scratch / skip menu.

Each layer maps to one of the 5 Strategy & Market skills. The orchestrator's job is workflow control: which layer is in play, whether to invoke the skill (and at which phase), how to handle missing inputs the synthesis (Layer 5) will need.

**This orchestrator is for when the caller wants the Product Strategy artifact specifically** — focused, fast, and refreshable on demand. For OST work, run `/jbg:explore-ost`. For GCD ecosystem work, run `/jbg:explore-gcd`. The toolkit doesn't bake in whole-project runbooks; chain skills directly when broader scope is needed.

## When to use

Activate when the caller:

- Says "build the product strategy," "let's land the strategy," "produce a Product Strategy artifact"
- Is at project kickoff and needs the strategy artifact before downstream work commits
- Is pre-launch and needs to lock the strategy synthesis before launch readiness gates
- Is doing a quarterly strategic refresh (typical post-launch cadence)
- Has had a major pivot (audience shift, monetization model change, platform change) and the strategy needs re-derivation
- Has gaps — already has some Strategy artifacts but is missing others, and wants the orchestrator to fill them

Do not use for:

- Whole-project kickoff (Strategy + design + validation + launch) — out of scope; run the relevant Strategy / Discovery / Design / Execution skills directly
- Single-Strategy-skill runs (just need a competitor analysis) — call the skill directly
- Day-to-day Strategy refresh that doesn't need a synthesis re-run — call the affected skill directly with `--depth fast`
- Marketing-channel design, paid-acquisition planning, channel-specific messaging — out of scope for this product-development toolkit; defer to a marketing function

## Required input

1. **Project slug** — required; passed to the orchestrator and all routed skills
2. **Layer flag (optional)** — `--layer {competitive|market|engagement|revenue|synthesis|all}` (default: `all`). Allows callers to jump directly to one layer rather than walking all five.
3. **Refresh hint (optional)** — `--refresh-after [date]`. If set, any artifact older than the date counts as stale and the orchestrator recommends "Refresh" rather than "Use existing" for that layer.

## Workflow

```
Build-Product-Strategy Progress for [slug]:
- [ ] Slug confirmed
- [ ] Existing Strategy artifacts inventoried
- [ ] Layer 1: Competitive context
- [ ] Layer 2: Market understanding
- [ ] Layer 3: Engagement model
- [ ] Layer 4: Revenue model
- [ ] Layer 5: Product Strategy synthesis
- [ ] Session summary delivered
```

### Setup — Inventory existing Strategy artifacts

Inspect `claudedocs/strategy_and_market/[slug]-*.md` for prior runs. Surface to the caller:

- "Found prior strategy artifacts (most recent: `[file path]`, dated [date]). Layers covered: [Competitive / Market segments / Personas / Engagement journey / Growth loops / Revenue BMC / Pricing / Product vision / Strategy canvas / Launch readiness]."
- "No prior strategy artifacts found — this will be a from-scratch build."

If `--layer` was specified, jump directly to that layer's loop. Otherwise proceed in order through all 5.

If `--refresh-after [date]` was specified, mark any artifact older than that date as stale.

### Layer 1 — Competitive context

**Skill backing:** `competitor-analysis`

**Status check:** does a competitor analysis exist? Is it stale (per `--refresh-after`)?

**Menu (mandatory `AskUserQuestion`):**
- *Use existing* — caller confirms the existing artifact is current; orchestrator notes its location and proceeds
- *Refresh* — re-run `competitor-analysis` against the current state (typical for quarterly refresh, after a competitor releases something significant, or after entering a new platform/market)
- *Run from scratch* — first time at this scope; full competitor-analysis run
- *Skip* — defer; orchestrator warns that Layer 5 synthesis will lack competitive grounding for the "defensibility" section of the canvas

For *Refresh* or *Run from scratch*: invoke `competitor-analysis --slug [slug]`. Pass any depth hint the caller specifies (`--depth fast` for quick refresh, `--depth normal` default, `--depth deep` for high-stakes pre-launch).

Capture the output file path. Move to Layer 2.

### Layer 2 — Market understanding

**Skill backing:** `market-segment-research --phase {1|2|3|all}`

**Phase recap:**
- Phase 1: market framing + 3–5 candidate segments + TAM/SAM/SOM sizing
- Phase 2: behavioral clusters + 2–3 narrative personas
- Phase 3: beachhead segment + ICP

**Status check:** which phases have been completed? Is the most recent run stale?

**Menu:**
- *Use existing (full pipeline complete)* — proceed
- *Use existing through Phase N, refresh from Phase N+1* — partial use; refresh remaining phases
- *Refresh from Phase 1* — full re-run
- *Run from scratch (`--phase all`)* — first-time full run
- *Skip* — Layer 5 synthesis warning: missing audience and segment grounding

For runs: invoke `market-segment-research --slug [slug] --phase [N|all]`. Phase outputs accumulate to the same synthesis file at `claudedocs/strategy_and_market/[slug]-[date].md`.

Move to Layer 3.

### Layer 3 — Engagement model

**Skill backing:** `engagement-flywheel --phase {1|2|3|all}`

**Phase recap:**
- Phase 1: Customer Journey (stages, emotions, pains, aha moment, churn triggers)
- Phase 2: Growth Loops (viral / usage / collaboration / UGC / referral; coefficients)
- Phase 3: Flywheel Momentum Synthesis (Strong / Latent / Missing verdict + leverage points)

**Status check:** which phases done? Stale?

**Menu:** same shape as Layer 2.

For runs: invoke `engagement-flywheel --slug [slug] --phase [N|all]`. Note: post-launch validation of the engagement model uses `cohort-analysis` (Data & Analytics) — not invoked here, but recommended in session summary if the project is post-launch.

Move to Layer 4.

### Layer 4 — Revenue model

**Skill backing:** `revenue-strategy --phase {1|2|3|all} --canvas {bmc|lean|auto}`

**Phase recap:**
- Phase 1: Strategic Frame (revenue-focused BMC OR Lean Canvas, per `--canvas`)
- Phase 2: Monetization Models (3–5 candidates with audience fit, unit economics, risks)
- Phase 3: Pricing Strategy (model selection, tier design, value metric, Van Westendorp)

**Status check:** which phases done? Stale? Which canvas?

**Menu:** same shape as Layer 2 + canvas selection if Phase 1 needs (re-)running:
- *Use existing canvas (BMC or Lean)* — proceed
- *Switch canvas type* — re-run Phase 1 with the other canvas type (typical when shifting from early-stage to growth-stage, or vice versa)

For runs: invoke `revenue-strategy --slug [slug] --phase [N|all] --canvas [bmc|lean|auto]`.

Move to Layer 5.

### Layer 5 — Product Strategy synthesis

**Skill backing:** `product-strategy --phase {1|2|3|all}`

**Phase recap:**
- Phase 1: Product Vision (3–5 candidates that are inspiring / achievable / emotional, recommend one)
- Phase 2: 9-section Strategy Canvas (vision, segments, costs, value props, trade-offs, key metrics, growth, capabilities, defensibility)
- Phase 3: Launch Readiness (success criteria, go/no-go gates, rollout shape, launch hypotheses)

This is **the synthesis layer** — it consumes outputs from Layers 1–4 and produces the integrated Product Strategy artifact. Inputs:

- **Vision (Phase 1):** drawn from market-understanding (Layer 2) personas + revenue model (Layer 4) value capture + competitive differentiation (Layer 1)
- **Strategy Canvas (Phase 2):**
  - *Segments* ← Layer 2 (market-segment-research)
  - *Value props* ← Layer 2 personas + Layer 4 monetization
  - *Trade-offs* ← Layer 1 competitive positioning + Layer 4 model choice
  - *Key metrics* ← Layer 3 engagement model + Layer 4 revenue model
  - *Growth* ← Layer 3 growth loops
  - *Defensibility* ← Layer 1 competitive analysis
  - *Capabilities, costs, vision* ← team + Layer 4
- **Launch Readiness (Phase 3):** integrates everything above

**Pre-flight check:** before invoking `product-strategy`, confirm the Layers 1–4 inputs are sufficient. Surface gaps:

- "Layer 1 was skipped — defensibility section will be light."
- "Layer 2 Phase 3 was not run — Strategy Canvas's segment focus will be candidate segments only, not the beachhead/ICP."
- etc.

**Menu:**
- *Run full synthesis (`--phase all`)* — recommended for a complete Product Strategy artifact
- *Run only Phase 1 (Vision)* — when the caller just wants the vision frame
- *Run only Phase 2 (Strategy Canvas)* — when vision exists and the canvas needs refresh
- *Run only Phase 3 (Launch Readiness)* — when canvas exists and launch readiness is the focus
- *Skip / end session* — caller picks up later

For runs: invoke `product-strategy --slug [slug] --phase [N|all]`. Output is the integrated Product Strategy artifact, written to / appended into `claudedocs/strategy_and_market/[slug]-[date].md`.

### Wrap-up — Session summary

End with a verbal synthesis:

- "Build-Product-Strategy session for `[slug]` complete."
- "Layers covered: [list with action taken — used existing / refreshed / from scratch / skipped]"
- "Final artifact: `claudedocs/strategy_and_market/[slug]-[date].md`"
- "Sections of the Strategy Canvas that landed strongly: [list]"
- "Sections that may be light or missing inputs (skipped layers): [list]"

Recommend next steps:

- "If Layer 5 synthesis revealed a CRITICAL strategic risk, run `/jbg:business-panel` for a 7-thinker review."
- "If Layer 3 (engagement) was inferential, validate post-launch with `cohort-analysis`."
- "Schedule the next refresh on cadence — typically quarterly for live games, semi-annually for premium projects."

## Layer-to-skill routing summary

| Layer | Skill | Phases (if applicable) |
|---|---|---|
| 1. Competitive context | `competitor-analysis` | — |
| 2. Market understanding | `market-segment-research` | `--phase {1|2|3|all}` |
| 3. Engagement model | `engagement-flywheel` | `--phase {1|2|3|all}` |
| 4. Revenue model | `revenue-strategy` | `--phase {1|2|3|all} --canvas {bmc|lean|auto}` |
| 5. Product Strategy synthesis | `product-strategy` | `--phase {1|2|3|all}` |

## Anti-patterns

Do not:

- Skip the per-layer menu — every layer pass should give the caller use-existing / refresh / from-scratch / skip
- Force every layer in every session — the `--layer` flag and "skip" option are first-class
- Invoke Layer 5 synthesis without surfacing the impact of skipped layers (warn explicitly)
- Re-run all phases of a skill when the caller only wants to refresh one phase — respect partial-use options
- Conflate this orchestrator with the runbooks (`run-standalone-/liveops-/mobile-game-runbook`) — those are whole-project; this is Strategy artifact only
- Substitute this orchestrator for `/jbg:business-panel` — that's a separate critique step that can run *after* this orchestrator produces the artifact

## Log usage (mandatory final step)

Before the After-completion summary, append a single line to `game-design/.skill-usage-log.md` per the **Usage Log Entry block** (Block 3) in `STANDARD-METADATA.md`:

```
[YYYY-MM-DD] | build-product-strategy | [project-slug] | [completed | abandoned | partial] | layers=[list of layers covered] | actions=[N used-existing, N refreshed, N from-scratch, N skipped]
```

If the caller abandoned the session mid-flow, log it as `abandoned` with which layer they exited at. The log is the toolkit's only observability mechanism — silent runs produce no learning.

## After completion

Recommend in this order:

1. For the final Product Strategy artifact: "Hand to leadership / publisher / cross-functional team for review."
2. If CRITICAL risks surfaced in Layer 5: "Run `/jbg:business-panel` for 7-thinker stress-test against the strategy synthesis."
3. If pre-launch and Layer 5 Phase 3 (Launch Readiness) is in scope: "Run `pre-mortem` against the launch plan and `/jbg:spec-panel` for a multi-expert readiness review (external plugin). Hand the synthesis to the marketing function for comms authoring."
4. If post-launch: "Schedule cohort validation of the Engagement model via `cohort-analysis` (Data & Analytics) once 30+ days of data are available."
5. "Re-run this orchestrator on cadence: quarterly for live games, semi-annually for premium, ad-hoc for major pivots."
