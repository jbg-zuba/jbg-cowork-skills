---
description: "Three-phase exploratory pipeline answering 'how does this game build flywheel momentum?' — Customer Journey (linear stages, emotions, pains, aha moment, churn triggers), Growth Loops (which of viral/usage/collaboration/UGC/referral carry weight, with estimated coefficients), Flywheel Momentum Synthesis (where the journey hands off to loops, leverage points, Strong/Latent/Missing verdict). Pre-launch / inferential / design-time work, Socratic and depth-tunable: discovery preambles, research grounding, explicit thinking-lens invocations (`council-feynman`, `council-socrates`, `council-kahneman`, `council-meadows`). Every phase requires `ExitPlanMode` approval before work begins. **For post-launch validation with real engagement data — retention curves, feature adoption, churn patterns, loop-coefficient measurement, verdict revision — use `cohort-analysis` (Data & Analytics).** Replaces customer-journey-map and growth-loops. Use when mapping a player journey, designing growth mechanisms, or assessing whether engagement compounds. Supports `--phase {1|2|3|all}` (default: all) and `--depth {fast|normal|deep}` (default: normal). Outputs to `claudedocs/strategy_and_market/[slug]-[date].md`."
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

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

- **`--depth fast`** → lighter research effort; skip business-panel-lens prompts; lighter thinking-lens invocations; produce draft with a single collaborative review at the end (not per-phase refinement)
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

**Research (when claims need grounding).** Web search for genre journey patterns, retention benchmarks, loop coefficients in similar products. For complex domains, invoke `deep-research`. Cite sources, label estimates vs data, surface H/M/L confidence.

**Thinking lenses (explicit invocations).** Pull in relevant lenses at the points called out in each phase below.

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
3. **Plan Gate inheritance** — every dispatched agent operates under the Plan Gate Protocol defined above. The orchestrating skill either wraps the dispatch inside an already-approved plan (covering dispatch shape and what each agent will produce), or each dispatched agent runs its own Plan Gate before producing artifact-level work.
4. **Output requirements** — the synthesis report includes:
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

**Objective:** Map one player's linear experience, end to end.

**Plan must cover:**
- Which persona anchors this journey (host vs. guest vs. streamer vs. viewer — their journeys diverge, and mapping the wrong one wastes the phase)
- Where the caller suspects the actual aha moment is, and how that differs from where they'd put it on paper
- What the social ignition moment is in this game (when the *group* lights up), and whether it's baked into the design or players have to find it
- Where players actually drop off vs. where the team assumes they drop off
- What prior data exists (playtest notes, store reviews, session analytics, prior journey maps) that should ground the work
- Whether the team has mapped this journey before, and if so, what changed since the last version
- Research sources: genre journey patterns, party-game session-length benchmarks, social-streaming dynamics, prior playtest data, store reviews
- **Default lens:** `council-feynman` on stage definitions — "Is each stage genuinely distinct, or is the team importing a generic SaaS funnel? Where would `council-kahneman` say confirmation bias makes the team assume the experience matches their internal model?"
- **Deep-only business-panel lens:** Christensen (JTBD per stage) — "What job is the player hiring this stage of the experience to do? Is the stage actually doing that job?" / Drucker (customer focus) — "Are we describing the player's experience or the team's experience of designing the player's experience?"

**Work (after approval):** Produce persona-anchored journey table (Stage / Touchpoint / Action / Emotion / Pain / Opportunity), with aha moment, social ignition moment, and churn triggers explicitly named.

**Refinement (normal+):** "Which stage in this journey do you trust least? Why?"

### Phase 2 — Growth Loops

**Objective:** Identify how completed-journey players bring more players into new journeys.

**Plan must cover:**
- Which loop types the caller believes are structurally available to this product (viral, usage, collaboration, UGC, referral, audience-as-future-buyer)
- Which loop types are structurally available but have never been activated, and what's blocking activation (design, instrumentation, or incentive)
- For Jackbox products: how strong the audience-as-future-buyer dynamic is here, and what weakens it for this specific product
- If the caller had to pick one loop and ignore the others, which one they genuinely bet on, and why
- What the caller's realistic estimate is for the strongest loop's coefficient, and what 0.7x of that means for viability
- Whether any loops interact (feed each other, compete for attention, or cannibalize)
- What Phase 1's journey map revealed about natural handoff points where one player's completed journey could trigger another's
- Research sources: loop coefficient benchmarks in the genre, viral coefficient norms for similar mechanics; for Jackbox/party-game streaming-driven dynamics, flag whether `deep-research` agent is needed
- **Default lens:** `council-meadows` on loop interactions — "Which loops feed each other vs. compete for the same player attention? Where would `council-kahneman` flag overestimated coefficients (planning fallacy, optimism bias), and where would `council-feynman` ask whether the assumed loop trigger is really there, or just a hope?"
- **Deep-only business-panel lens:** Meadows (systems thinking) — "Where in the loop is the leverage point? A small change *where* would change the coefficient most?" / Ries (validated learning) — "What's the cheapest experiment that would tell us this loop coefficient is real?"

**Work (after approval):** Produce five-loop fit-scan summary, then weight-carrying loops with trigger / mechanism / estimated coefficient (H/M/L) / cycle time / leverage / risk. Skip non-fitting loops.

**Refinement (normal+):** "Of these loops, which estimated coefficient feels overconfident? Which feels conservative?"

### Phase 3 — Flywheel Momentum Synthesis

**Objective:** Score whether journey + loops compound, and where the leverage lives.

**Plan must cover:**
- Where in the journey the caller suspects the flywheel actually breaks (the weakest link)
- Whether this is a Strong, Latent, or Missing flywheel in the caller's current estimation, and whether different team members would answer differently (the disagreement is diagnostic)
- What single intervention would most shift the verdict by one level (e.g., Latent → Strong)
- How the Phase 1 journey and Phase 2 loops actually connect: where does a completed journey hand off to a growth loop, and where are there gaps or friction in that handoff?
- Whether the caller has any comparable products in mind whose compounding pattern (or failure to compound) is instructive
- What the caller considers the 2-3 load-bearing assumptions underneath their current flywheel intuition
- Whether there's existing data (even partial) that could ground the verdict, or whether this is purely inferential
- Research sources: industry benchmarks for flywheel verdicts in comparable products; for high-stakes verdicts, flag whether `deep-research` should find comparable products' compounding patterns
- **Default lens:** `council-socrates` before locking — "Every Strong/Latent/Missing call has 2–3 load-bearing assumptions; what are they, and which one breaking would invert the verdict?"
- **Deep-only business-panel lens:** Collins (Hedgehog Concept) — "Where do passion + best-in-the-world capability + economic engine all overlap in this flywheel? That's the leverage point." / Meadows (leverage points) — "The smallest change that produces the biggest flywheel shift — where is it? Often it's not where the team thinks."

**Work (after approval):** Produce journey-loop attachment map, leverage-point analysis (top 1–3 with reasoning), Strong / Latent / Missing verdict defended in 2–3 sentences.

**Refinement (normal+):** "If the launch went sideways and someone asked 'why didn't we see this coming?' — which assumption in this verdict would be the answer?"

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

- Skipping or compressing Plan Gates in normal/deep mode — the gate is where assumptions get caught
- Starting research or analysis before the caller approves the plan
- Mapping the journey for a generic player rather than a specific persona
- Producing all 5 growth-loop writeups when only 1–2 carry weight
- A flywheel verdict without explicit journey-loop attachment — that's a guess, not a synthesis
- Treating pre-launch loop coefficients as measured numbers
- Skipping the refinement loop and barreling forward
- Asking questions the agent could answer through research — flag those for the research plan instead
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
