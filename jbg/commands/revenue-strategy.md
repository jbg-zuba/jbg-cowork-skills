---
description: "Three-phase exploratory pipeline answering 'how does this product capture value?' — Phase 1 Strategic Frame (revenue-focused BMC subset OR Lean Canvas — `--canvas {bmc|lean|auto}`), Phase 2 Monetization Models (3–5 candidates with audience fit, unit economics, risks), Phase 3 Pricing Strategy (model selection, tier design, value metric, Van Westendorp price sensitivity). Socratic, research-grounded, depth-tunable: discovery preambles, web-search grounding, explicit thinking-lens invocations (`council-feynman`, `council-socrates`, `council-kahneman`, `council-meadows`). Replaces business-model, lean-canvas, monetization-strategy, and pricing-strategy. Use when designing a business model, generating a Business Model Canvas (BMC), generating a Lean Canvas, exploring monetization options (freemium, subscription, F2P, premium, marketplace, ads), setting pricing strategy, evaluating willingness to pay, or analyzing price elasticity. Supports `--phase {1|2|3|all}` (default: all), `--canvas {bmc|lean|auto}` for Phase 1 (default: auto), and `--depth {fast|normal|deep}` (default: normal). Outputs to `claudedocs/strategy_and_market/[slug]-[date].md`."
---

# Revenue Strategy

## Overview

This skill answers **"How does this product capture value?"** by walking from strategic frame to monetization options to tactical pricing. **Exploratory by default — the agent thinks *with* the caller through Socratic dialogue, research grounding, and explicit critical-thinking lenses.**

It replaces four prior skills (`business-model`, `lean-canvas`, `monetization-strategy`, `pricing-strategy`):

- **Phase 1 — Strategic Frame** sketches the relevant blocks of the business (BMC subset or Lean Canvas)
- **Phase 2 — Monetization Models** brainstorms 3–5 candidate revenue models
- **Phase 3 — Pricing Strategy** picks one model and prices it tactically

## When to use

Activate when the user wants to:

- Design or document a business model (BMC or Lean Canvas)
- Brainstorm monetization options (freemium, subscription, F2P with cosmetics, premium with DLC, marketplace, ads, battle pass)
- Choose between F2P and premium for a game
- Set or revise pricing — model selection, tiers, value metric, price points
- Evaluate willingness to pay or price elasticity
- Validate that the whole revenue picture hangs together as a viable business

Do not use for:

- Holistic product strategy beyond revenue — use `product-strategy`
- Marketing channel design / paid acquisition / launch comms — out of scope (defer to a marketing function)
- Live-service content cadence — use `design-live-ops`
- Stress-testing an existing business model with a panel — use `/jbg:business-panel` after this skill

## Required input

Pass via `$ARGUMENTS`:

1. **Game concept / product description** — required
2. **Project slug** — required for output filename (kebab-case)
3. **Stage signal** — optional. New venture / hypothesis-testing → `--canvas lean`. Established / per-product → `--canvas bmc`. Default `--canvas auto`
4. **Existing context** — optional. Prior `market-segment-research` (ICP, SOM, beachhead), competitive pricing data, willingness-to-pay surveys
5. **Phase flag** — optional. `--phase {1|2|3|all}` (default: all)
6. **Depth flag** — optional. `--depth {fast|normal|deep}` (default: normal)

If the slug is missing, ask once before starting.

## Phase parameter

- `--phase 1` → Strategic Frame (BMC subset or Lean Canvas)
- `--phase 2` → Monetization Models (3–5 options)
- `--phase 3` → Pricing Strategy (one tactical recommendation)
- omitted or `--phase all` → all three sequentially

## Canvas parameter (Phase 1 only)

- `--canvas bmc` → revenue-focused BMC subset (4 active blocks + 5 inherited)
- `--canvas lean` → full Lean Canvas (9 blocks)
- `--canvas auto` → infer from context. Default to BMC subset for established companies / per-product work; Lean Canvas for new-venture / hypothesis testing. Ask via `AskUserQuestion` if genuinely ambiguous

## Depth parameter

- **`--depth fast`** → minimal discovery; one `AskUserQuestion` only if critical input is missing; skip business-panel-lens prompts; lighter thinking-lens invocations; produce draft, single review at end
- **`--depth normal`** (default) → discovery preamble per phase (3–4 `AskUserQuestion` calls), explicit research, thinking-lens invocations, Socratic refinement loop before locking each phase, collaborative final review
- **`--depth deep`** → everything in normal plus business-panel-lens prompts at synthesis (1–2 most-relevant thinkers per phase), more aggressive research (consider `deep-research` agent), mandatory explicit invocation of all relevant thinking lenses

## Methodology

This skill is exploratory. The agent works *with* the caller, not just *for* them.

**Discovery (Socratic).** Each phase opens with `AskUserQuestion` calls probing what's known vs. assumed. Cluster tightly (3–4 max per phase) on load-bearing assumptions.

**Research (when claims need grounding).** Web search for genre/platform monetization patterns, competitive pricing, willingness-to-pay benchmarks. For complex domains, invoke `deep-research`. Cite sources, label H/M/L confidence.

**Thinking lenses (explicit invocations).** Pull in lenses at decision points called out below.

**Socratic refinement loop.** After each phase produces a draft, pause and ask: "What feels wrong, overconfident, or under-explored?"

**Business-panel-lens prompts (deep mode).** At synthesis, frame outputs through 1–2 most-relevant thinkers. For full review, follow with `/jbg:business-panel`.

**Final collaborative review.** Before writing the file, summarize load-bearing claims and ask: "Ready to lock this, or revise?"

## Agent consultation protocol (Pattern B)

This skill produces an artifact that spans concerns owned by multiple specialists; per [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns), it orchestrates a consult when run at `--depth normal` or `--depth deep`. Phase-1-only quick BMC sketches can run lens-only via skip-orchestration.

### Default roster (decision-makers)

| Agent | Decision owned | Phase position |
|---|---|---|
| `head-of-product` | Strategic frame (BMC/Lean Canvas), business viability call, synthesis lead | 1 + cross-phase |
| `economy-designer` | Monetization mechanics, price-point tuning, unit economics | 2 + 3 |
| `live-ops-designer` | Cadence-based monetization, battle-pass shape, season economy, **ethics call on monetization** | 2 + 3 |

The ethics-of-monetization call is owned by `live-ops-designer` per their agent definition ("ethical monetization review"). Community signal feeds the call but does not own it.

### Context-derived candidates (proposed per-call, caller approves)

| Agent | When to include |
|---|---|
| `analytics-engineer` | When Phase 3 includes price-test design (Van Westendorp, A/B) — owns experiment-design decisions |
| `community-manager` | When community-perception signals inform monetization choice (provides input, not the ethics call) |
| `creative-director` | When monetization model needs explicit alignment with creative pillars |

### Dispatch

Parallel within phase. Phase 1 = `head-of-product` lead (+ optional `creative-director`). Phase 2 = `economy-designer` + `live-ops-designer` parallel (+ optional `community-manager`). Phase 3 = `economy-designer` lead (+ optional `analytics-engineer`). `head-of-product` synthesizes between phases. Caller can override at the roster confirmation gate.

### Cost note

Default roster: 3 agent dispatches per orchestrating phase = ~3–9 across the full pipeline. Default + all context-derived adds: 6. Below the >10 confirmation gate. `--depth fast` suppresses Pattern B (skip-orchestration is the default — single-lens `head-of-product` BMC sketch is the typical fast-mode shape); `--depth normal` invokes Default; `--depth deep` proposes Default + context-derived adds.

### Workflow gates added by this protocol

1. **Roster confirmation gate** — fires after the Phase 1 discovery preamble and before agent dispatch. Mandatory `AskUserQuestion` proposing Default roster + any context-derived adds, dispatch shape, and the skip-orchestration option (always offered).
2. **Open Question batching gate** — fires between agent return and synthesis. Mandatory `AskUserQuestion` if any agent surfaced Open Questions per the [Agent-Return Contract](../../COMMAND_DESIGN_PATTERN.md#agent-return-contract-the-no-assumptions-rule). Caller decides whether to answer / reduce scope / swap agents / abort.
3. **Output requirements** — the synthesis report includes:
   - `## Contributing Agents` — which agents contributed per phase, what each emphasized, who was proposed but skipped (and why)
   - `## Points of Disagreement` (when productive disagreement surfaced) — common locations: economy-designer vs live-ops-designer on F2P-vs-premium tradeoffs; live-ops-designer vs head-of-product on monetization ethics; creative-director vs economy-designer on how aggressive monetization can be without breaking pillars.

## Workflow

```
Revenue Strategy for [slug]:
- [ ] Concept and slug confirmed
- [ ] Depth mode set
- [ ] Stage signal identified (canvas mode set)
- [ ] Existing context inventoried
- [ ] Phase 1: Strategic Frame
- [ ] Phase 2: Monetization Models
- [ ] Phase 3: Pricing Strategy
- [ ] Final collaborative review
- [ ] Synthesis report written to claudedocs/strategy_and_market/[slug]-[YYYY-MM-DD].md
```

### Phase 1 — Strategic Frame

**Goal:** Sketch the business shape so monetization and pricing have a frame.

**Discovery preamble (normal+).** Ask via `AskUserQuestion`:
- *Which BMC blocks are you actually free to design for this product, vs inheriting from Jackbox defaults? Be honest — the inherited ones don't need to be re-litigated.*
- *Is your structural cost position (low-cost vs unique-value) a deliberate choice, or just where the team ended up? If it's drift, what's the actual position you'd defend?*
- *For the canvas mode (BMC subset vs Lean Canvas): which stage is this project in — established/refining (BMC) or hypothesis-testing/new (Lean)? If unclear, what makes it ambiguous?*
- *What's the value proposition you'd defend if a player asked "why this game over the alternative?"*

**Research integration (normal+).** Web search for BMC / Lean Canvas examples in the genre. Pull from prior `market-segment-research` for Customer Segments and Value Propositions.

**Thinking lenses (normal+).**
- `council-feynman` on the value prop — strip analogies; what is the player actually getting?
- `council-socrates` on inherited blocks — even "inherited" assumptions are sometimes wrong for *this* product
- `council-kahneman` on cost position — teams often misread their own positioning

**Business-panel lenses (deep).**
- *Porter (5 forces / value chain):* "Where in the value chain do you actually capture value? Where does it leak to platform/publisher/audience?"
- *Drucker (customer focus):* "If you described your customer in one sentence, would the team agree? Disagree?"

**Content to produce:** BMC revenue-focused subset OR full Lean Canvas, with inherited blocks noted (BMC mode) or all 9 blocks specified (Lean mode).

**Refinement loop (normal+).** "Of the blocks here, which one are you least certain about?"

### Phase 2 — Monetization Models

**Goal:** Brainstorm 3–5 distinct revenue model options, recommend 1–2 to validate first.

**Discovery preamble (normal+).** Ask via `AskUserQuestion`:
- *Which monetization model do you instinctively avoid? Why — taste, ethics, competitive concern, or something else?*
- *Which model would players choose if asked outright? (Note: that's often not the right answer — but worth knowing.)*
- *If Jackbox had to pivot to live-service tomorrow, which model would fit this product best? Why isn't that the model now?*
- *What's the unit economics threshold (LTV/CAC, gross margin, break-even timeline) below which the model doesn't work for this team?*

**Research integration (normal+).** Web search for genre monetization patterns, F2P / battle-pass / cosmetics-shop benchmarks. For party-game-specific monetization (which is unusual — premium-with-packs is the historical default but live-service variants are emerging), invoke `deep-research` for current Jackbox-adjacent patterns.

**Thinking lenses (normal+).**
- `council-kahneman` on model preferences — teams default to what they've shipped, not necessarily what fits this product
- `council-feynman` on unit economics — challenge each multiplier independently

**Business-panel lenses (deep).**
- *Christensen (JTBD-aligned monetization):* "Does the model align with the job the player is hiring this game to do? Or does it interrupt the job?"
- *Kim & Mauborgne (value innovation):* "Is there a model that breaks the current cost-vs-value tradeoff in this category?"
- *Ries (validated learning):* "Which model has the cheapest experiment to validate? Run that one first."

**Content to produce:** 3–5 model cards (skip non-fitting models). For each: mechanics for this product, audience fit, unit economics estimate (H/M/L), risks, competitive position, validation experiment. Recommend 1–2 to test first.

**Refinement loop (normal+).** "Of these models, which recommendation would the team's most cynical critic push back on hardest? What's their best argument?"

### Phase 3 — Pricing Strategy

**Goal:** Pick one model and price it tactically.

**Discovery preamble (normal+).** Ask via `AskUserQuestion`:
- *What price point would you defend in front of your most cynical critic? Why that price and not 50% lower or higher?*
- *What would players feel paying double the planned price? Half? Free? Each tells you something about the price-value relationship.*
- *Is pricing here a one-shot commitment (premium-with-packs) or iterative (live-service / F2P)? The answer changes everything about how confident the price needs to be at launch.*
- *What competitor pricing has been most informative — not because you're matching it, but because it reveals what the market expects?*

**Research integration (normal+).** Web search for competitor pricing tiers + what's included, genre pricing conventions, current platform/regional pricing norms. If pricing data is sparse, use `deep-research` for nuanced market intelligence.

**Thinking lenses (normal+).**
- `council-socrates` on willingness-to-pay estimates — these are often the most overconfident numbers in the analysis
- `council-kahneman` — anchoring bias makes the team converge on a familiar price point

**Business-panel lenses (deep).**
- *Porter (competitive pricing):* "Where in the price-value matrix are you sitting? Is that where you want to be, or where you ended up?"
- *Ries (pricing experiments):* "What's the cheapest way to validate willingness-to-pay before commit?"

**Content to produce:** pricing model selection, tier design (if applicable), value metric, competitive map, Van Westendorp findings (or estimation method if no survey), experiment plan, recommendation table.

**Refinement loop (normal+).** "If we got 6 months post-launch and revenue was 60% of plan — would the issue be the price point or the model? Why?"

## Synthesis report

Single deliverable at `claudedocs/strategy_and_market/[slug]-[YYYY-MM-DD].md`.

**Final collaborative review (normal+).** Before writing the file, summarize load-bearing claims and ask: "Ready to lock this, or revise?"

Structure:

```markdown
# Revenue Strategy — [Concept Name]

*Generated [YYYY-MM-DD] · slug: [slug] · canvas: [bmc-subset | lean] · depth: [fast|normal|deep]*

## TL;DR

- **Recommended monetization model:** [model + one-line rationale]
- **Recommended price:** [headline price/range + value metric]
- **Viability verdict:** [Viable / Marginal / Not Viable] — defended in one line via LTV/CAC or equivalent
- **Top 3 actions to validate before commit:**
  1. [action]
  2. [action]
  3. [action]

## Phase 1 — Strategic Frame ([BMC subset | Lean Canvas])

[For BMC subset: 4 active blocks + 5 inherited notes / For Lean: 9 blocks]

## Phase 2 — Monetization Models

[3–5 model cards (skip non-fitting); recommended 1–2 to test first with rationale]

## Phase 3 — Pricing Strategy

[Pricing recommendation table; tiers/SKUs/value metric; competitive map; price sensitivity findings; experiment plan]

## Open questions / data gaps

[Inferences flagged; assumptions to validate]

## Deeper-dive paths

- Want to stress-test with multi-perspective panel? → `/jbg:business-panel`
- Want experiments to validate pricing/monetization assumptions? → `design-experiments` (rigor auto-determined per item)
- Want full product strategy beyond revenue? → `product-strategy`
- Want engagement compounding the revenue depends on? → `engagement-flywheel`
```

## Best practices

- Lead with discovery questions, not template-filling
- Anchor Phase 1's Customer Segments / Value Propositions in the ICP from `market-segment-research` when available
- For BMC subset, be explicit about which blocks are inherited
- Phase 2 should skip non-fitting models; do not force a writeup for every standard model
- Cite sources and label H/M/L confidence on unit economics and pricing benchmarks
- For Jackbox specifically, premium-with-packs is the historical default; pivots to live-service variants need their own validation

## Anti-patterns

- Skipping discovery preambles in normal/deep mode
- Producing a BMC or Lean Canvas with empty or generic blocks
- Phase 2 brainstorm with all 8 standard models forced — bloat
- A pricing recommendation without competitive context
- Reporting unit economics without source or confidence labels
- Skipping the refinement loop and barreling forward
- Skipping `/jbg:business-panel` review for high-stakes monetization shifts (live-service pivot, new platform, new IP)
- Treating pricing as a one-shot decision

## Log usage (mandatory final step)

Before the After-completion summary, append a single line to `game-design/.skill-usage-log.md`:

```
[YYYY-MM-DD] | revenue-strategy | [project-slug] | [completed | abandoned | partial] | depth=[fast|normal|deep]
```

## After completion

Recommend:

- "Stress-test this revenue strategy via `/jbg:business-panel` before commit — especially for live-service pivots, new platforms, or new IP."
- "Validate the riskiest pricing or monetization assumptions via `design-experiments`."
- "If LTV / CAC / retention assumptions are load-bearing, pair this with `engagement-flywheel` to validate the engagement underpinning of the model."
- "Refresh this report when prices move, content cadence changes, or after meaningful retention shifts — every 6–12 months for stable products, more often for live-service."

---

### Further reading

- [Business Model Canvas Examples: Google Maps, Airbnb, Uber](https://www.productcompass.pm/p/business-model-canvas-examples)
- [Startup Canvas: Product Strategy and a Business Model for a New Product](https://www.productcompass.pm/p/startup-canvas)
- [Product Pricing Strategies 101](https://www.productcompass.pm/p/product-pricing-strategies-101)
- [The AI Product Pricing Masterclass](https://www.productcompass.pm/p/ai-product-pricing) (video course)
