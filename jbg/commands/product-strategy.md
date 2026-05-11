---
description: "Three-phase exploratory pipeline producing product vision, strategy, and launch readiness — Phase 1 Product Vision (3–5 inspiring/achievable/emotional candidates, recommend one), Phase 2 9-section Strategy Canvas (vision, segments, costs, value props, trade-offs, key metrics, growth, capabilities, defensibility), Phase 3 Launch Readiness (success criteria, go/no-go gates, rollout shape, launch hypotheses). Socratic, research-grounded, depth-tunable: discovery preambles, web-search grounding, explicit thinking-lens invocations (`council-feynman`, `council-socrates`, `council-kahneman`, `council-meadows`). Replaces product-vision and gtm-strategy (product-development-relevant pieces only — marketing channels, channel-specific messaging, paid acquisition, PR coordination explicitly out of scope, deferred to a marketing function). Use when defining a product vision, building a product strategy, generating a Product Strategy Canvas, defining what launching successfully looks like, deciding on phased vs full rollout, or aligning a team on product direction. Supports `--phase {1|2|3|all}` (default: all) and `--depth {fast|normal|deep}` (default: normal). Outputs to `claudedocs/strategy_and_market/[slug]-[date].md`."
---

# Product Strategy

## Overview

This skill walks the strategic-direction pipeline from broad-to-narrow: vision → strategy canvas → launch readiness. **Exploratory by default — the agent thinks *with* the caller through Socratic dialogue, research grounding, and explicit critical-thinking lenses.**

It replaces two prior skills (`product-vision`, `gtm-strategy`) by consolidating their product-development-relevant pieces. The previous standalone `product-strategy` is also superseded.

**What's deliberately out of scope (marketing function — not this skill):** marketing channel design, channel-specific messaging variations, paid acquisition strategy, PR / launch-week comms coordination, marketing budget. Defer to a marketing function. This skill produces the strategic criteria that marketing executes against.

## When to use

Activate when the user wants to:

- Define or refine a product vision; create a vision statement; align the team around a north star
- Build a comprehensive product strategy; produce a Product Strategy Canvas
- Decide what launching successfully looks like; define go/no-go gates and rollout strategy
- Align a team on product direction at a strategic level
- Stress-test whether all strategic choices reinforce each other (coherence check)

Do not use for:

- Marketing channel design or paid acquisition planning — out of scope
- Operational metrics dashboarding — use `metrics-dashboard`
- Customer / segment research — use `market-segment-research`
- Revenue model and pricing — use `revenue-strategy`
- Live-service content cadence — use `design-live-ops`

## Required input

Pass via `$ARGUMENTS`:

1. **Game / product description** — required (working title, genre, platform, audience, current stage)
2. **Project slug** — required for output filename (kebab-case)
3. **Existing context** — optional. Prior `market-segment-research` (ICP, SOM, beachhead), prior `revenue-strategy` outputs, competitor context
4. **Phase flag** — optional. `--phase {1|2|3|all}` (default: all)
5. **Depth flag** — optional. `--depth {fast|normal|deep}` (default: normal)

If the slug is missing, ask once before starting.

## Phase parameter

- `--phase 1` → Vision (3–5 candidates → one)
- `--phase 2` → Strategy Canvas (9 sections; requires a vision — if none on file, include a brief Phase 1 first)
- `--phase 3` → Launch Readiness (requires a strategy — if none on file, ask before running)
- omitted or `--phase all` → all three sequentially

## Depth parameter

- **`--depth fast`** → minimal discovery; one `AskUserQuestion` only if critical input is missing; skip business-panel-lens prompts; lighter thinking-lens invocations; produce draft, single review at end
- **`--depth normal`** (default) → discovery preamble per phase (3–4 `AskUserQuestion` calls), explicit research, thinking-lens invocations, Socratic refinement loop before locking each phase, collaborative final review
- **`--depth deep`** → everything in normal plus business-panel-lens prompts at synthesis (1–2 most-relevant thinkers per phase), more aggressive research (consider `deep-research` agent), mandatory explicit invocation of all relevant thinking lenses

## Methodology

This skill is exploratory. The agent works *with* the caller, not just *for* them.

**Discovery (Socratic).** Each phase opens with `AskUserQuestion` calls probing what's known vs. assumed. Cluster tightly (3–4 max per phase) on load-bearing assumptions.

**Research (when claims need grounding).** Web search for genre/platform strategy examples, vision examples, launch-rollout patterns. For complex domains, invoke `deep-research`. Cite sources, label H/M/L confidence.

**Thinking lenses (explicit invocations).** Pull in lenses at decision points called out below.

**Socratic refinement loop.** After each phase produces a draft, pause and ask: "What feels wrong, overconfident, or under-explored?"

**Business-panel-lens prompts (deep mode).** At synthesis, frame outputs through 1–2 most-relevant thinkers. For full review, follow with `/jbg:business-panel`.

**Final collaborative review.** Before writing the file, summarize load-bearing claims and ask: "Ready to lock this, or revise?"

## Agent consultation protocol (Pattern B)

This skill produces the most cross-functional artifact in the Strategy / Market / GTM category; per [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns), it orchestrates a consult when run at `--depth normal` or `--depth deep`. `--phase 1` (vision-only) is a strong Pattern A candidate; `creative-director` lens runs solo via skip-orchestration.

### Default roster (decision-makers)

| Agent | Decision owned | Phase position |
|---|---|---|
| `head-of-product` | Strategy Canvas integration, cross-phase reconciliation, synthesis lead | All; primary in 2 |
| `creative-director` | Vision authority, pillar alignment | Primary in 1 |
| `economy-designer` | Cost structure, unit economics, defensibility-via-economics | Primary in 2 |
| `live-ops-designer` | Growth model, retention assumptions, post-launch hypothesis shape | 2 + 3 |
| `release-manager` | Launch readiness, rollout shape, certification call | Primary in 3 |

### Context-derived candidates (proposed per-call, caller approves)

| Agent | When to include |
|---|---|
| `game-designer` | When capability/value-prop sections of the Canvas are tightly coupled to gameplay design |
| `editorial-director` | When vision resonance with story/world is load-bearing |
| `producer` | When schedule reality / milestone-gate framing is critical for Phase 3 |
| `analytics-engineer` | When Phase 3 success criteria need metric-instrumentation specifics |

### Dispatch

Parallel within phase, sequential across phases (each phase feeds the next):

- Phase 1: `creative-director` (lead) + `head-of-product` parallel (+ optional `editorial-director`)
- Phase 2: `head-of-product` (lead) + `economy-designer` + `live-ops-designer` parallel (+ optional `game-designer`)
- Phase 3: `release-manager` (lead) + `live-ops-designer` parallel (+ optional `producer`, `analytics-engineer`)
- Cross-phase: `head-of-product` synthesizes between phases

Caller can override at the roster confirmation gate.

### Cost note

Default roster: 5 agent dispatches per full run (some agents fire across multiple phases). Default + all context-derived adds: 9. Below the >10 confirmation gate but the largest roster in the audited Strategy/Market category — proposal text should call out the size explicitly. `--depth fast` suppresses Pattern B (skip-orchestration is the default — single-lens `creative-director` vision-only run is the typical fast-mode shape); `--depth normal` invokes Default; `--depth deep` proposes Default + context-derived adds.

### Workflow gates added by this protocol

1. **Roster confirmation gate** — fires after the Phase 1 discovery preamble and before agent dispatch. Mandatory `AskUserQuestion` proposing Default roster + any context-derived adds, dispatch shape, and the skip-orchestration option (always offered).
2. **Open Question batching gate** — fires between agent return and synthesis (per phase OR aggregated across phases when running `--phase all`). Mandatory `AskUserQuestion` if any agent surfaced Open Questions per the [Agent-Return Contract](../../COMMAND_DESIGN_PATTERN.md#agent-return-contract-the-no-assumptions-rule). Caller decides whether to answer / reduce scope / swap agents / abort.
3. **Output requirements** — the synthesis report includes:
   - `## Contributing Agents` — which agents contributed per phase, what each emphasized, who was proposed but skipped (and why)
   - `## Points of Disagreement` (when productive disagreement surfaced) — common locations: creative-director vs head-of-product on vision resonance vs measurability; economy-designer vs live-ops-designer on growth-vs-monetization tradeoffs; release-manager vs producer on rollout aggressiveness.

## Workflow

```
Product Strategy for [slug]:
- [ ] Concept and slug confirmed
- [ ] Depth mode set
- [ ] Existing context inventoried (prior market-segment-research, revenue-strategy, etc.)
- [ ] Phase 1: Product Vision
- [ ] Phase 2: Strategy Canvas
- [ ] Phase 3: Launch Readiness
- [ ] Final collaborative review
- [ ] Synthesis report written to claudedocs/strategy_and_market/[slug]-[YYYY-MM-DD].md
```

### Phase 1 — Product Vision

**Goal:** Articulate a vision that motivates the team and aligns stakeholders.

**Discovery preamble (normal+).** Ask via `AskUserQuestion`:
- *What would have to be true for this team to wake up excited every day for the next 18 months? What would feel hollow or dishonest as a vision?*
- *Which audience does this vision need to land hardest with — team / customers / leadership / investors? They want different things from a vision.*
- *In 5 years, when this vision succeeds, is the success state quantitative ("X players retained") or qualitative ("the way friends do X")? Both? Which carries more weight?*
- *Test the vision: would swapping the company name break it? If not, it's too generic.*

**Research integration (normal+).** Web search for genre / category vision examples. For party-game-specific framings, search Jackbox public statements and competitor positioning to triangulate.

**Thinking lenses (normal+).**
- `council-feynman` on each candidate vision — strip jargon and fluff; what is actually being claimed?
- `council-kahneman` on the recommended pick — anchoring on the loudest team voice or the most recent inspiration

**Business-panel lenses (deep).**
- *Drucker (effectiveness):* "What does this vision cause the team to *do* differently? If nothing changes, the vision is decoration."
- *Collins (BHAG):* "Is this big, hairy, audacious — and credible? Visions that fail are usually one or the other but not both."

**Content to produce:** 3–5 distinct vision candidates (varying emphasis: customer-impact / cultural-impact / aspirational-feel / defining-difference / mission-anchored), each with statement + paragraph rationale. Recommend one with reasoning + tradeoffs implied for Phase 2.

**Refinement loop (normal+).** "If we ran this vision past the team's most skeptical engineer, what would they push back on? Is the vision still defensible?"

### Phase 2 — Strategy Canvas (9 sections)

**Goal:** Turn vision into a coherent plan to win.

**Discovery preamble (normal+).** Ask via `AskUserQuestion`:
- *Looking at the 9 canvas sections, which one are you least certain about — and which one are you over-confident about? Both are at risk.*
- *In Section 5 (Trade-offs), what will we explicitly NOT do? If you can't name 2–3 things you're walking away from, the strategy isn't yet a strategy.*
- *In Section 7 (Growth) — Sales-Led vs Product-Led: be honest, which one is the team actually equipped to execute? Aspiration ≠ capability.*
- *In Section 9 (Defensibility) — what would competitors copy first if they tried? What couldn't they copy in less than 2 years? Why?*

**Research integration (normal+).** Web search for Product Strategy Canvas examples, defensibility patterns in the genre. Pull from prior `market-segment-research` for Section 2 (Market Segments) and `revenue-strategy` for Section 3 (Costs) and Section 6 (Metrics).

**Thinking lenses (normal+).**
- `council-socrates` before the coherence check — every load-bearing canvas claim has 2–3 assumptions
- `council-kahneman` on Section 7 (Growth) — teams habitually overstate growth-strategy clarity
- `council-feynman` on Section 5 (Trade-offs) — if the trade-off feels painless, it's not a real trade-off

**Business-panel lenses (deep).**
- *Porter (competitive strategy):* "Section 3 (cost position) and Section 9 (defensibility) — do they reinforce each other or contradict?"
- *Kim & Mauborgne (value innovation):* "Section 4 (value prop) — does it break the cost-vs-value tradeoff in this category?"
- *Collins (Hedgehog Concept):* "At the intersection of Sections 4, 7, and 8 (value, growth, capabilities) — what's the one thing this team can be best in the world at?"
- *Meadows (systems coherence):* "Do the 9 sections reinforce each other, or do some fight others? Surface the tension explicitly."

**Content to produce:** all 9 canvas sections (specific to this product, no boilerplate), coherence check verdict, 3–5 critical hypotheses with suggested validation experiments.

**Refinement loop (normal+).** "Which section's claim, if it turned out to be false, would break the most other sections?"

### Phase 3 — Launch Readiness

**Goal:** Translate strategy into measurable launch success criteria.

**Discovery preamble (normal+).** Ask via `AskUserQuestion`:
- *What would 'launch failure' look like for this product? Be concrete — what's the metric, the threshold, the timing?*
- *What's the real go/no-go threshold vs the publicly stated one? Sometimes those are the same; usually they're not.*
- *Which rollout shape (full / phased / soft / regional) do you keep almost picking but stepping back from? Why? What's the worry?*
- *If launch went sideways and a postmortem asked "what should we have known?" — what would the honest answer be? That's a Phase 3 question to surface NOW, not in postmortem.*

**Research integration (normal+).** Web search for launch benchmarks (D1/D7/D30 retention, conversion rates, CAC norms) in the genre / platform. For unfamiliar territory, invoke `deep-research`.

**Thinking lenses (normal+).**
- `council-socrates` on go/no-go thresholds — the threshold is often a guess pretending to be a number

**Business-panel lenses (deep).**
- *Ries (validated learning):* "Each launch is also a test — what hypothesis does *this* launch validate? If we can't articulate it, we're not learning, we're just shipping."
- *Drucker (effectiveness):* "Is launching the right thing, or are we doing the thing right? Different questions."

**Content to produce:** launch success criteria table (metric / target / window / fallback), go/no-go gates, rollout shape recommendation with rationale, launch hypotheses to validate, strategic launch positioning (one sentence).

**Defer to specialists** (explicitly out of scope here): marketing channels (marketing function), launch comms coordination (marketing function), operational dashboard (`metrics-dashboard`), post-launch retention validation (`cohort-analysis`).

**Refinement loop (normal+).** "Of these criteria, which would you raise / lower if you were paid to make the launch *look* successful regardless of reality? That divergence is informative."

## Synthesis report

Single deliverable at `claudedocs/strategy_and_market/[slug]-[YYYY-MM-DD].md`.

**Final collaborative review (normal+).** Before writing the file, summarize load-bearing claims and ask: "Ready to lock this, or revise?"

Structure:

```markdown
# Product Strategy — [Concept Name]

*Generated [YYYY-MM-DD] · slug: [slug] · depth: [fast|normal|deep]*

## TL;DR

- **Vision:** [one-sentence statement]
- **Strategic position:** [low-cost vs unique-value, plus one-line on what wins]
- **Most painful trade-off:** [explicit "we will not do X" that creates focus]
- **Launch rollout shape:** [full / phased / soft / regional + one-line rationale]
- **Top 3 strategic actions:**
  1. [action]
  2. [action]
  3. [action]

## Phase 1 — Product Vision

[3–5 candidates with rationale; recommended vision + reasoning]

## Phase 2 — Strategy Canvas

[All 9 sections, specific to the product; coherence check verdict; critical hypotheses with validation experiments]

## Phase 3 — Launch Readiness

[Launch success criteria table; go/no-go gates; rollout decision + rationale; launch hypotheses; strategic launch positioning]

## Open questions / data gaps

[Inferences flagged; assumptions to validate]

## Deeper-dive paths

- Want to stress-test with multi-perspective panel? → `/jbg:business-panel`
- Want experiments to validate critical hypotheses? → `design-experiments` (rigor auto-determined per item)
- Want customer/market grounding the strategy depends on? → `market-segment-research`
- Want revenue model + pricing? → `revenue-strategy`
- Want engagement compounding the strategy depends on? → `engagement-flywheel`
- Want operational metrics dashboard? → `metrics-dashboard`
- Want post-launch content cadence? → `design-live-ops`
```

## Best practices

- Lead with discovery questions, not template-filling
- Anchor Phase 1's vision in what *people inside the team* actually care about
- Phase 2's coherence check is mandatory — strategies that look good section-by-section often have hidden incoherence
- The strongest strategies have explicit, painful trade-offs (Section 5)
- Phase 3 should explicitly state what's *not* in scope (marketing channels, paid acquisition, PR coordination)
- Pull from prior consolidated strategy outputs where available (`market-segment-research`, `revenue-strategy`, `engagement-flywheel`)

## Anti-patterns

- Skipping discovery preambles in normal/deep mode
- A vision that could apply to any product in the genre — too generic
- A 9-section canvas with empty or boilerplate sections
- Skipping the coherence check in Phase 2 — that's where the value lives
- A trade-offs section that lists "lower priority" instead of out-of-scope — that's a roadmap, not a trade-off
- Launch success criteria without thresholds and windows
- Phase 3 that includes marketing channels or paid acquisition — out of scope
- Skipping the refinement loop and barreling forward
- Producing the report and not running `/jbg:business-panel` for high-stakes strategies

## Log usage (mandatory final step)

Before the After-completion summary, append a single line to `game-design/.skill-usage-log.md`:

```
[YYYY-MM-DD] | product-strategy | [project-slug] | [completed | abandoned | partial] | depth=[fast|normal|deep]
```

## After completion

Recommend:

- "Stress-test the strategy via `/jbg:business-panel` before commit — especially for new IP, new platform, or live-service pivots."
- "Validate the critical hypotheses (flagged in Phase 2) via `design-experiments`."
- "Operationalize the success criteria into a tracked dashboard via `metrics-dashboard`."
- "Refresh this report quarterly, or whenever a major market shift / pivot / strategic learning warrants it."

---

### Templates

- [Product Strategy Canvas (PPTX)](https://docs.google.com/presentation/d/1xRBqSOISvAKzwM_z5tC8fiuO5O2YhboB/edit?usp=sharing&ouid=111307342557889008106&rtpof=true&sd=true)

---

### Further reading

- [Product Strategy Canvas: From Vision to Action](https://www.productcompass.pm/p/product-strategy-canvas)
- [Product Strategy Examples: Google Maps, Netflix, OpenAI](https://www.productcompass.pm/p/product-strategy-examples)
- [Product Vision vs Strategy vs Objectives vs Roadmap: The Advanced Edition](https://www.productcompass.pm/p/product-vision-strategy-goals-and)
- [Introducing the Product Strategy Canvas](https://www.productcompass.pm/p/new-product-strategy-canvas)
- [Business Outcomes vs Product Outcomes vs Customer Outcomes](https://www.productcompass.pm/p/business-outcomes-vs-product-outcomes)
- [From Strategy to Objectives Masterclass](https://www.productcompass.pm/p/product-vision-strategy-objectives-course) (video course)
- [5 GTM Principles You Should Know as a PM](https://www.productcompass.pm/p/5-gtm-principles-with-frameworks-templates) — strategic-level GTM principles distilled into Phase 3; channel-specific GTM execution out of scope
