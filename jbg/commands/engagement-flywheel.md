---
description: "Three-phase exploratory pipeline answering 'how does this game build flywheel momentum?' — Customer Journey (linear stages, emotions, pains, aha moment, churn triggers), Growth Loops (which of viral/usage/collaboration/UGC/referral carry weight, with estimated coefficients), Flywheel Momentum Synthesis (where the journey hands off to loops, leverage points, Strong/Latent/Missing verdict). Pre-launch / inferential / design-time work, Socratic and depth-tunable: discovery preambles, research grounding, explicit thinking-lens invocations (`council-feynman`, `council-socrates`, `council-kahneman`, `council-meadows`). **For post-launch validation with real engagement data — retention curves, feature adoption, churn patterns, loop-coefficient measurement, verdict revision — use `cohort-analysis` (Data & Analytics).** Replaces customer-journey-map and growth-loops. Use when mapping a player journey, designing growth mechanisms, or assessing whether engagement compounds. Supports `--phase {1|2|3|all}` (default: all) and `--depth {fast|normal|deep}` (default: normal). Outputs to `claudedocs/strategy_and_market/[slug]-[date].md`."
---

# Engagement Flywheel

## Overview

This skill answers **"How does this game build flywheel momentum?"** by walking the journey from one player's experience (linear) to population-level compounding (cyclical) to a flywheel verdict.

**Pre-launch / inferential / design-time work. Exploratory by default — the agent thinks *with* the caller through Socratic dialogue, research grounding, and explicit critical-thinking lenses.**

For post-launch validation with real data — actual retention curves, measured loop coefficients, churn patterns, verdict revision — pair with **`cohort-analysis`** (Data & Analytics). The lifecycle:

- *Pre-launch / design:* this skill (Phases 1–3) — infer the journey, loops, and verdict
- *Pre-launch / measurement planning:* `product-strategy --phase 3` (success criteria) + `metrics-dashboard` (operationalization)
- *Post-launch:* `cohort-analysis` validates the inferential verdict against real data

It replaces two prior skills (`customer-journey-map`, `growth-loops`):

- **Phase 1 — Customer Journey** maps one player's experience (the *micro*)
- **Phase 2 — Growth Loops** identifies how that journey hands off to *other* players (the *macro*)
- **Phase 3 — Flywheel Momentum Synthesis** scores how strongly journey + loops compound — Strong / Latent / Missing verdict

## When to use

Activate when the user wants to:

- Map the player journey (awareness → consideration → onboarding → engagement → retention → advocacy)
- Design or evaluate growth loops (viral, usage, collaboration, UGC, referral)
- Build product-led traction; reduce reliance on paid acquisition
- Assess whether engagement compounds — flywheel or linear funnel?

Do not use for:

- **Cohort retention math, feature adoption, churn from real data** — use `cohort-analysis`
- One-off A/B test interpretation — use `ab-test-analysis`
- Player feedback synthesis — use `sentiment-analysis` or `signal-triage`
- Live-service content cadence — use `design-live-ops`
- Pre-launch success-criteria definition — use `product-strategy --phase 3`

## Required input

Pass via `$ARGUMENTS`:

1. **Game concept / product description** — required
2. **Project slug** — required for output filename (kebab-case)
3. **Persona** — optional. Pull from prior `market-segment-research` if available
4. **Phase flag** — optional. `--phase {1|2|3|all}` (default: all)
5. **Depth flag** — optional. `--depth {fast|normal|deep}` (default: normal)

If the slug is missing, ask once before starting.

## Phase parameter

- `--phase 1` → Customer Journey
- `--phase 2` → Growth Loops
- `--phase 3` → Flywheel Synthesis (requires Phase 1 and 2 outputs, or a `cohort-analysis` report to refresh from)
- omitted or `--phase all` → all three sequentially

## Depth parameter

- **`--depth fast`** → minimal discovery; one `AskUserQuestion` only if critical input is missing; skip business-panel-lens prompts; lighter thinking-lens invocations; produce draft, single collaborative review at end
- **`--depth normal`** (default) → discovery preamble per phase (3–4 `AskUserQuestion` calls), explicit research integration, thinking-lens invocations, Socratic refinement loop before locking each phase, collaborative final review
- **`--depth deep`** → everything in normal plus business-panel-lens prompts at synthesis (1–2 most-relevant thinkers per phase), more aggressive research (consider `deep-research` agent), mandatory explicit invocation of all relevant thinking lenses

## Methodology

This skill is exploratory. The agent works *with* the caller, not just *for* them.

**Discovery (Socratic).** Each phase opens with `AskUserQuestion` calls probing what's known vs. assumed. Cluster tightly (3–4 questions max per phase) on load-bearing assumptions.

**Research (when claims need grounding).** Web search for genre journey patterns, retention benchmarks, loop coefficients in similar products. For complex domains, invoke `deep-research`. Cite sources, label estimates vs data, surface H/M/L confidence.

**Thinking lenses (explicit invocations).** Pull in relevant lenses at the points called out below.

**Socratic refinement loop.** After each phase produces a draft, pause and ask: "What feels wrong, overconfident, or under-explored?" Invite redirection.

**Business-panel-lens prompts (deep mode).** At synthesis, frame outputs through 1–2 most-relevant thinkers' lenses. For full review, follow with `/jbg:business-panel`.

**Final collaborative review.** Before writing the synthesis report file, summarize load-bearing claims and ask: "Ready to lock this, or revise?"

## Agent consultation protocol (Pattern B)

This skill produces an artifact that spans concerns owned by multiple specialists; per [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns), it orchestrates a consult when run at `--depth normal` or `--depth deep`.

### Default roster (decision-makers)

| Agent | Decision owned | Phase position |
|---|---|---|
| `head-of-product` | Flywheel verdict (Strong/Latent/Missing), cross-phase reconciliation, synthesis lead | All; primary in 3 |
| `ux-designer` | Journey stage definitions, aha moment, churn triggers | Primary in 1 |
| `live-ops-designer` | Which growth loops carry weight, coefficient H/M/L, leverage points | Primary in 2 |

### Context-derived candidates (proposed per-call, caller approves)

| Agent | When to include |
|---|---|
| `community-manager` | When audience-as-future-buyer / streaming-driven referral loops are in play (frequent for Jackbox) — provides community-behavior input |
| `economy-designer` | When monetization-driven loops (battle pass, content cadence) are in the loop set — owns incentive-shape decisions |
| `game-designer` | When player-fantasy / aha-moment alignment is genuinely uncertain — owns player-experience decisions |
| `editorial-director` | When emotional journey shape is load-bearing (narrative-heavy products) |

### Dispatch

Parallel within phase, sequential across phases (Phase 1 → 2 → 3). Each phase's agent contributions inform the next. Caller can override to fully parallel or fully sequential at the roster confirmation gate.

### Cost note

Default roster: 3 agent dispatches per phase = ~3–9 across the full pipeline. Default + all context-derived adds: ~7. Below the >10 confirmation gate. `--depth fast` suppresses Pattern B (skip-orchestration is the default — single-lens run via `head-of-product` for journey-only quick runs is the typical fast-mode shape); `--depth normal` invokes Default; `--depth deep` proposes Default + context-derived adds.

### Workflow gates added by this protocol

1. **Roster confirmation gate** — fires after the Phase 1 discovery preamble and before agent dispatch. Mandatory `AskUserQuestion` proposing Default roster + any context-derived adds, dispatch shape, and the skip-orchestration option (always offered; `--depth fast` defaults to skip).
2. **Open Question batching gate** — fires between agent return and synthesis (within each phase, OR aggregated across phases when running `--phase all`). Mandatory `AskUserQuestion` if any agent surfaced Open Questions per the [Agent-Return Contract](../../COMMAND_DESIGN_PATTERN.md#agent-return-contract-the-no-assumptions-rule). Caller decides whether to answer / reduce scope / swap agents / abort.
3. **Output requirements** — the synthesis report includes:
   - `## Contributing Agents` — which agents contributed per phase, what each emphasized, who was proposed but skipped (and why)
   - `## Points of Disagreement` (when productive disagreement surfaced) — common locations: live-ops-designer vs head-of-product on flywheel verdict (Latent vs Missing); game-designer vs ux-designer on aha-moment placement.

## Workflow

```
Engagement Flywheel for [slug]:
- [ ] Concept and slug confirmed
- [ ] Depth mode set
- [ ] Persona identified (or from market-segment-research)
- [ ] Phase 1: Customer Journey
- [ ] Phase 2: Growth Loops
- [ ] Phase 3: Flywheel Momentum Synthesis
- [ ] Final collaborative review
- [ ] Synthesis report written to claudedocs/strategy_and_market/[slug]-[YYYY-MM-DD].md
```

### Phase 1 — Customer Journey

**Goal:** Map one player's linear experience, end to end.

**Discovery preamble (normal+).** Ask via `AskUserQuestion`:
- *Where do you suspect the actual aha moment is — and how does that differ from where you'd put it on paper?*
- *For party games specifically: are we mapping the host's journey (initiates, browses store, buys) or the guest's (joins someone else's session)? Their journeys diverge — which is the strategic focus?*
- *What's the social ignition moment in this game — when the *group* lights up? Is it baked into the design, or do players have to find it?*
- *Where do players actually drop off, vs. where the team assumes they drop off?*

**Research integration (normal+).** Web search for genre journey patterns, party-game session-length benchmarks, social-streaming dynamics. Pull from prior playtest data or store reviews if available.

**Thinking lenses (normal+).**
- `council-feynman` on stage definitions — is each stage genuinely distinct, or is the team importing a generic SaaS funnel?
- `council-kahneman` on inferred emotions — confirmation bias makes the team assume the experience matches their internal model

**Business-panel lenses (deep).**
- *Christensen (JTBD per stage):* "What job is the player hiring this stage of the experience to do? Is the stage actually doing that job?"
- *Drucker (customer focus):* "Are we describing the player's experience or the team's experience of designing the player's experience?"

**Content to produce:** persona-anchored journey table (Stage / Touchpoint / Action / Emotion / Pain / Opportunity), with aha moment, social ignition moment, and churn triggers explicitly named.

**Refinement loop (normal+).** "Which stage in this journey do you trust least? Why?"

### Phase 2 — Growth Loops

**Goal:** Identify how completed-journey players bring more players into new journeys.

**Discovery preamble (normal+).** Ask via `AskUserQuestion`:
- *Which loop type is structurally available to this product but you've never activated? What's blocking activation — design, instrumentation, or incentive?*
- *For Jackbox specifically: how strong is the audience-as-future-buyer dynamic here? What weakens it for this product?*
- *If you had to pick one loop and ignore the others, which one do you genuinely bet on? Why that one?*
- *What's the realistic loop coefficient for the strongest loop, and what would 0.7× of that mean for the project's viability?*

**Research integration (normal+).** Web search for loop coefficient benchmarks in the genre, viral coefficient norms for similar mechanics. For Jackbox specifically, party-game / streaming-driven dynamics have unusual structure — the `deep-research` agent helps when the structure isn't well-documented in standard sources.

**Thinking lenses (normal+).**
- `council-meadows` on loop interactions — which loops feed each other vs. compete for the same player attention?
- `council-kahneman` on coefficient estimates — teams habitually overestimate (planning fallacy, optimism bias)
- `council-feynman` on the assumed loop trigger — is the trigger really there, or is it a hope?

**Business-panel lenses (deep).**
- *Meadows (systems thinking):* "Where in the loop is the leverage point? A small change *where* would change the coefficient most?"
- *Ries (validated learning):* "What's the cheapest experiment that would tell us this loop coefficient is real?"

**Content to produce:** five-loop fit-scan summary, then weight-carrying loops with trigger / mechanism / estimated coefficient (H/M/L) / cycle time / leverage / risk. Skip non-fitting loops.

**Refinement loop (normal+).** "Of these loops, which estimated coefficient feels overconfident? Which feels conservative?"

### Phase 3 — Flywheel Momentum Synthesis

**Goal:** Score whether journey + loops compound, and where the leverage lives.

**Discovery preamble (normal+).** Ask via `AskUserQuestion`:
- *Where in the journey do you suspect the flywheel actually breaks? What's the weakest link?*
- *Is this a Strong, Latent, or Missing flywheel — and would different members of the team answer that differently? If yes, why?*
- *What single intervention would most shift the verdict by one level (e.g., Latent → Strong)?*

**Research integration (normal+).** Validate the verdict against industry benchmarks. For high-stakes verdicts, invoke `deep-research` to find comparable products' compounding patterns.

**Thinking lenses (normal+).**
- `council-socrates` before locking — every Strong/Latent/Missing call has 2–3 load-bearing assumptions; surface them

**Business-panel lenses (deep).**
- *Collins (Hedgehog Concept):* "Where do passion + best-in-the-world capability + economic engine all overlap in this flywheel? That's the leverage point."
- *Meadows (leverage points):* "The smallest change that produces the biggest flywheel shift — where is it? Often it's not where the team thinks."

**Content to produce:** journey-loop attachment map, leverage-point analysis (top 1–3 with reasoning), Strong / Latent / Missing verdict defended in 2–3 sentences.

**Refinement loop (normal+).** "If the launch went sideways and someone asked 'why didn't we see this coming?' — which assumption in this verdict would be the answer?"

## Synthesis report

Single deliverable at `claudedocs/strategy_and_market/[slug]-[YYYY-MM-DD].md`.

**Final collaborative review (normal+).** Before writing the file, summarize load-bearing claims and ask: "Ready to lock this, or revise?"

Structure:

```markdown
# Engagement Flywheel — [Concept Name]

*Generated [YYYY-MM-DD] · slug: [slug] · depth: [fast|normal|deep]*

## TL;DR

- **Flywheel verdict (inferential, pre-launch):** [Strong / Latent / Missing] — [one-sentence rationale]
- **Highest-leverage moment:** [stage or loop trigger + why]
- **Top loop carrying weight:** [loop type + estimated coefficient with H/M/L]
- **Biggest churn risk:** [stage + cause]
- **Top 3 actions to strengthen the flywheel:**
  1. [action]
  2. [action]
  3. [action]

## Phase 1 — Customer Journey

[Persona-anchored journey table; aha moment; social ignition; churn triggers]

## Phase 2 — Growth Loops

[Five-loop fit-scan; weight-carrying loops with mechanics, coefficients, leverage, risk]

## Phase 3 — Flywheel Momentum Synthesis

[Journey-loop attachment map; leverage-point analysis; **verdict** with defense]

## Open questions / data gaps

[Inferences flagged; assumptions to validate via experiments or post-launch cohort analysis]

## Deeper-dive paths

- Want experiments to test the flywheel assumptions? → `design-experiments` (rigor auto-determined per item — pretotype for pre-launch items, production for live-game items)
- Want segments and ICP feeding this journey? → `market-segment-research`
- Want a metrics dashboard for the flywheel signals? → `metrics-dashboard`
- Want strategic launch success criteria? → `product-strategy --phase 3`
- **Post-launch with data:** validate and refresh this verdict from real cohort metrics → `cohort-analysis`
```

## Best practices

- Lead with discovery questions, not template-filling
- Anchor Phase 1 in a specific persona, not a generic player
- Phase 2 should skip non-weight-carrying loops; do not force a writeup for every type
- For Jackbox products, evaluate audience-of-stream-becomes-future-buyer first
- The flywheel verdict in Phase 3 must be defended with specific journey-loop attachments and coefficient reasoning
- Label all coefficients as estimates (H/M/L confidence); the real numbers come from `cohort-analysis` post-launch

## Anti-patterns

- Skipping discovery preambles in normal/deep mode
- Mapping the journey for a generic player rather than a specific persona
- Producing all 5 growth-loop writeups when only 1–2 carry weight
- A flywheel verdict without explicit journey-loop attachment — that's a guess, not a synthesis
- Treating pre-launch loop coefficients as measured numbers
- Skipping the refinement loop and barreling forward
- Running this skill post-launch when real engagement data exists — `cohort-analysis` is the right tool

## Log usage (mandatory final step)

Before the After-completion summary, append a single line to `game-design/.skill-usage-log.md`:

```
[YYYY-MM-DD] | engagement-flywheel | [project-slug] | [completed | abandoned | partial] | depth=[fast|normal|deep]
```

## After completion

Recommend:

- "If verdict is Latent: design experiments to test the named leverage points — `design-experiments` (rigor auto-determined: pretotype if no live data, production if live game)."
- "If verdict is Missing and that's strategically a problem: revisit monetization and content cadence — `design-live-ops` and `revenue-strategy --phase 2`."
- "Define the launch success criteria the verdict will be measured against — `product-strategy --phase 3`."
- "Operationalize the loop-health and retention signals into a tracked dashboard — `metrics-dashboard`."
- "**Post-launch:** validate and refresh this inferential verdict against real cohort data — `cohort-analysis`."

---

### Further reading

- [User Journey Mapping 101](https://www.productcompass.pm/p/user-journey-mapping-101)
- [Funnel Analysis 101: How to Track and Optimize Your User Journey](https://www.productcompass.pm/p/funnel-analysis)
- [Product-Led Growth 101, Part 1/2](https://www.productcompass.pm/p/product-led-growth-101-12)
- [How to Design a Value Proposition Customers Can't Resist?](https://www.productcompass.pm/p/how-to-design-value-proposition-template)
