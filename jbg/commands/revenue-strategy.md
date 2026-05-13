---
description: "Three-phase exploratory pipeline answering 'how does this product capture value?' — Phase 1 Strategic Frame (revenue-focused BMC subset OR Lean Canvas — `--canvas {bmc|lean|auto}`), Phase 2 Monetization Models (3–5 candidates with audience fit, unit economics, risks), Phase 3 Pricing Strategy (model selection, tier design, value metric, Van Westendorp price sensitivity). Socratic, research-grounded, depth-tunable: discovery preambles, web-search grounding, explicit thinking-lens invocations (`council-feynman`, `council-socrates`, `council-kahneman`, `council-meadows`). Every phase requires `ExitPlanMode` approval before work begins. Replaces business-model, lean-canvas, monetization-strategy, and pricing-strategy. Use when designing a business model, generating a Business Model Canvas (BMC), generating a Lean Canvas, exploring monetization options (freemium, subscription, F2P, premium, marketplace, ads), setting pricing strategy, evaluating willingness to pay, or analyzing price elasticity. Supports `--phase {1|2|3|all}` (default: all), `--canvas {bmc|lean|auto}` for Phase 1 (default: auto), and `--depth {fast|normal|deep}` (default: normal). Outputs to `claudedocs/strategy_and_market/[slug]-[date].md`."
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

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

- **`--depth fast`** → lighter research effort; skip business-panel-lens prompts; lighter thinking-lens invocations; produce draft with a single review at the end (not per-phase refinement)
- **`--depth normal`** (default) → full research; thinking-lens invocations at phase decision points; per-phase refinement loop ("what feels wrong, overconfident, or under-explored?"); collaborative final review
- **`--depth deep`** → everything in normal plus: business-panel-lens prompts at synthesis (1–2 most-relevant thinkers per phase); more aggressive research (consider `deep-research` agent); propose `deep-research` agent involvement at each Plan Gate where domain complexity warrants it; mandatory explicit invocation of all relevant thinking lenses

## Methodology

This skill is exploratory. The agent works *with* the caller, not just *for* them.

### Plan Gate Protocol (MANDATORY, every phase, every depth)

**This is the load-bearing contract of this command. Every phase below begins with a Plan Gate. There are no exceptions.**

Before any research, analysis, drafting, or artifact work in a phase, you MUST execute these three steps in order:

**1. Ask unknowns first.** Use `AskUserQuestion` to resolve any load-bearing input you cannot determine through research. Cluster questions by concern. Skip this step only if there are genuinely no unknowns — never skip to be polite or to move faster.

**2. Call `ExitPlanMode`.** Submit a structured plan. It MUST include all of:
   - **Knowns** — what's established so far (named sources, quoted claims, H/M/L confidence)
   - **Assumptions** — every load-bearing assumption you're about to act on
   - **Approach** — sources you'll search, validation method, order of work, how you'll handle conflicting data
   - **Lens** — which thinking lens applies at this phase and the skeptical question it forces
   - **Open questions** — anything still uncertain the user should weigh in on at approval time
   - Plus any **Plan must cover** items specified in the phase block below

**3. Halt until approved.** Approval means the user accepts the plan via the `ExitPlanMode` action. **Affirmative chat replies do NOT substitute for accepting the plan.** Between submitting the plan and receiving approval, do not call any tool other than `AskUserQuestion` (for clarification) or a revised `ExitPlanMode`. Do not call research tools, web search, file reads beyond what the plan already covers, agent dispatches, or any artifact-producing tool.

If the user's response materially changes your knowns or assumptions, resubmit `ExitPlanMode` with the revised plan before continuing.

**Pattern B subagents inherit this contract.** Any agent dispatched as part of this command's roster operates under the same Plan Gate — they must call `ExitPlanMode` for their phase of work, or the dispatching agent must wrap their work inside an already-approved plan that explicitly covers what each agent will produce.

### Supporting methodology (applied within each phase after gate approval)

**Research (when claims need grounding).** Web search for genre/platform monetization patterns, competitive pricing, willingness-to-pay benchmarks. For complex domains, invoke `deep-research`. Cite sources, label H/M/L confidence.

**Thinking lenses (explicit invocations).** Pull in lenses at decision points called out in each phase below.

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
3. **Plan Gate inheritance** — every dispatched agent operates under the Plan Gate Protocol defined above. The orchestrating skill either wraps the dispatch inside an already-approved plan (covering dispatch shape and what each agent will produce), or each dispatched agent runs its own Plan Gate before producing artifact-level work.
4. **Output requirements** — the synthesis report includes:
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

**Objective:** Sketch the business shape so monetization and pricing have a frame.

**Plan must cover:**
- Which BMC blocks are actually free to design for this product vs. inherited from Jackbox defaults (inherited blocks don't need re-litigation, but they do need explicit acknowledgment)
- Whether the structural cost position (low-cost vs. unique-value) is a deliberate choice or drift, and what position the caller would actually defend
- Which canvas mode fits: established/refining (BMC subset) or hypothesis-testing/new (Lean Canvas), and what makes it ambiguous if it is
- What value proposition the caller would defend if a player asked "why this game over the alternative?"
- What prior context exists (market-segment-research ICP, competitor pricing data, willingness-to-pay surveys, prior revenue strategy docs) that should feed into the frame
- Whether there are organizational constraints on revenue model (platform agreements, publisher terms, brand commitments) that narrow the solution space before analysis begins
- What the caller's honest assessment is of the cost structure: what's fixed, what scales, where the team has visibility vs. where costs are estimated
- Research sources: BMC/Lean Canvas examples in the genre, prior `market-segment-research` for Customer Segments and Value Propositions
- **Default lens:** `council-feynman` on the value prop — "Strip analogies; what is the player actually getting? Where would `council-socrates` push back on 'inherited' blocks — even inherited assumptions are sometimes wrong for *this* product — and where is `council-kahneman` warning that the team misreads its own cost position?"
- **Deep-only business-panel lenses:**
  - Porter (5 forces / value chain) — "Where in the value chain do you actually capture value? Where does it leak to platform/publisher/audience?"
  - Drucker (customer focus) — "If you described your customer in one sentence, would the team agree? Disagree?"

**Work (after approval):** BMC revenue-focused subset OR full Lean Canvas, with inherited blocks noted (BMC mode) or all 9 blocks specified (Lean mode).

**Refinement (normal+):** "Of the blocks here, which one are you least certain about?"

### Phase 2 — Monetization Models

**Objective:** Brainstorm 3–5 distinct revenue model options, recommend 1–2 to validate first.

**Plan must cover:**
- Which monetization models the caller instinctively avoids, and why (taste, ethics, competitive concern, or something else — the avoidance logic reveals constraints the analysis needs to respect or challenge)
- Which model players would choose if asked outright (often not the right answer, but worth knowing as a baseline)
- If Jackbox had to pivot to live-service tomorrow, which model would fit this product best, and why that isn't the model now
- What unit economics threshold (LTV/CAC, gross margin, break-even timeline) makes a model non-viable for this team
- How Phase 1's strategic frame constrains the model options — which models are structurally incompatible with the canvas blocks?
- What the caller's ethical boundaries are on monetization (loot boxes, FOMO mechanics, pay-to-win, aggressive time-gating) — these are constraints, not afterthoughts
- Whether the team has shipped a different monetization model before and what they learned from it
- What the caller knows about the audience's price sensitivity and spending patterns in this genre
- Research sources: genre monetization patterns, F2P/battle-pass/cosmetics-shop benchmarks; for party-game-specific monetization (premium-with-packs is historical default but live-service variants are emerging), flag whether `deep-research` is needed for Jackbox-adjacent patterns
- **Default lens:** `council-kahneman` on model preferences — "Teams default to what they've shipped, not necessarily what fits this product. Where would `council-feynman` challenge each unit-economics multiplier independently?"
- **Deep-only business-panel lenses:**
  - Christensen (JTBD-aligned monetization) — "Does the model align with the job the player is hiring this game to do? Or does it interrupt the job?"
  - Kim & Mauborgne (value innovation) — "Is there a model that breaks the current cost-vs-value tradeoff in this category?"
  - Ries (validated learning) — "Which model has the cheapest experiment to validate? Run that one first."

**Work (after approval):** 3–5 model cards (skip non-fitting models). For each: mechanics for this product, audience fit, unit economics estimate (H/M/L), risks, competitive position, validation experiment. Recommend 1–2 to test first.

**Refinement (normal+):** "Of these models, which recommendation would the team's most cynical critic push back on hardest? What's their best argument?"

### Phase 3 — Pricing Strategy

**Objective:** Pick one model and price it tactically.

**Plan must cover:**
- What price point the caller would defend in front of their most cynical critic, and why that price rather than 50% lower or higher
- What players would feel paying double the planned price, half, or free (each reveals something about the price-value relationship)
- Whether pricing is a one-shot commitment (premium-with-packs) or iterative (live-service/F2P) — this changes how confident the price needs to be at launch
- What competitor pricing has been most informative, not because the caller is matching it, but because it reveals market expectations
- Which monetization model from Phase 2 the caller wants to price (or whether this is still contested — if so, the gate should resolve it before pricing work begins)
- Whether the caller has any willingness-to-pay data (surveys, prior launches, A/B tests, analogous products) or whether all WTP estimates will be inferred
- What platform pricing constraints apply (minimum prices, regional pricing norms, platform fee structures, bundle requirements)
- Whether there are tiers/SKUs the caller is already committed to vs. open to designing from scratch
- What the caller's risk tolerance is on launch pricing: conservative (lower price, iterate up) vs. aggressive (higher price, discount if needed)
- Research sources: competitor pricing tiers + what's included, genre pricing conventions, platform/regional pricing norms; if pricing data is sparse, flag whether `deep-research` is needed; state whether Van Westendorp will be estimated or based on actual survey data
- **Default lens:** `council-socrates` on willingness-to-pay estimates — "These are often the most overconfident numbers in the analysis. Where is `council-kahneman` flagging that anchoring bias has the team converging on a familiar price point?"
- **Deep-only business-panel lenses:**
  - Porter (competitive pricing) — "Where in the price-value matrix are you sitting? Is that where you want to be, or where you ended up?"
  - Ries (pricing experiments) — "What's the cheapest way to validate willingness-to-pay before commit?"

**Work (after approval):** Pricing model selection, tier design (if applicable), value metric, competitive map, Van Westendorp findings (or estimation method if no survey), experiment plan, recommendation table.

**Refinement (normal+):** "If we got 6 months post-launch and revenue was 60% of plan — would the issue be the price point or the model? Why?"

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

- Skipping or compressing Plan Gates in normal/deep mode — the gate is where assumptions get caught
- Starting research or analysis before the caller approves the plan
- Producing a BMC or Lean Canvas with empty or generic blocks
- Phase 2 brainstorm with all 8 standard models forced — bloat
- A pricing recommendation without competitive context
- Reporting unit economics without source or confidence labels
- Skipping the refinement loop and barreling forward
- Asking questions the agent could answer through research — flag those for the research plan instead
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
