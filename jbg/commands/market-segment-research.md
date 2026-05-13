---
description: "Three-phase exploratory customer-research pipeline for a game concept — Phase 1 Market Exploration with TAM/SAM/SOM sizing and 3–5 candidate segments, Phase 2 Behavioral Segmentation with narrative personas, Phase 3 Beachhead + Ideal Customer Profile (ICP) selection. Socratic, research-grounded, and depth-tunable: the agent thinks *with* the caller through `AskUserQuestion` discovery preambles, web/research grounding, and explicit thinking-lens invocations (`council-feynman`, `council-socrates`, `council-kahneman`, `council-meadows`) — producing one synthesis report. Every phase requires `ExitPlanMode` approval before work begins. Use when exploring market segments, sizing a market (TAM/SAM/SOM), identifying target audiences, building user personas, segmenting users behaviorally, choosing a first beachhead market, or defining an ICP. Supports `--phase {1|2|3|all}` (default: all) and `--depth {fast|normal|deep}` (default: normal). Outputs to `claudedocs/strategy_and_market/[slug]-[date].md`."
---

# Market & Segment Research

## Overview

This skill walks the customer-research funnel from broad-to-focal in three sequential phases, producing one punchy synthesis report. **It is exploratory by default — the agent thinks *with* the caller through Socratic dialogue, research grounding, and explicit critical-thinking lenses, not just *for* them.**

It replaces six prior skills (`market-segments`, `user-personas`, `user-segmentation`, `beachhead-segment`, `ideal-customer-profile`, `market-sizing`) by recognizing that they are phases of one workflow.

The output is a *synthesis*, not an exhaustive dump. The TL;DR carries the actionable punchline (SOM headline + beachhead + ICP); phase sections give just enough depth to defend the conclusions.

## When to use

Activate when the user wants to:

- Explore market segments or target audiences for a game concept
- Size a market (TAM/SAM/SOM) for a game concept or platform expansion
- Build user personas from research data, or inferred when no data exists
- Segment players by behavior, JTBD, or unmet needs
- Choose a first beachhead segment to launch into
- Define an ideal customer profile (ICP) for a launched or pre-launch game

Do not use for:

- Post-launch sentiment patterns — use `sentiment-analysis`
- Competitive landscape mapping — use `competitor-analysis`
- Customer journey design — use `engagement-flywheel`

## Required input

Pass via `$ARGUMENTS`:

1. **Game concept or product description** — required
2. **Project slug** — required for output filename (kebab-case)
3. **Research and market data** — optional. Surveys, interviews, playtest notes, analyst reports
4. **Phase flag** — optional. `--phase 1`, `--phase 2`, `--phase 3`, or `--phase all` (default)
5. **Depth flag** — optional. `--depth fast`, `--depth normal` (default), or `--depth deep`

If the slug is missing, ask once before starting.

## Phase parameter

Parse `$ARGUMENTS` for `--phase`:

- `--phase 1` → Market Exploration + Sizing
- `--phase 2` → Behavioral Segmentation + Personas
- `--phase 3` → Beachhead + ICP
- omitted or `--phase all` → run all three sequentially

## Depth parameter

Parse `$ARGUMENTS` for `--depth`:

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

- **`--depth fast`** → lighter research effort; skip business-panel-lens prompts; lighter thinking-lens invocations; produce draft with a single collaborative review at the end (not per-phase refinement)
- **`--depth normal`** (default) → full research; thinking-lens invocations at phase decision points; per-phase refinement loop ("what feels wrong, overconfident, or under-explored?"); collaborative final review
- **`--depth deep`** → everything in normal plus: business-panel-lens prompts at synthesis (1–2 most-relevant thinkers per phase); more aggressive research (consider `deep-research` agent for complex topics); propose `deep-research` agent involvement at each Plan Gate where domain complexity warrants it; mandatory explicit invocation of all relevant thinking lenses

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

**Research (when claims need grounding).** Use web search to ground sizing estimates, segment characteristics, and competitive context. For complex domains where shallow web search is insufficient, invoke the `deep-research` agent. Cite sources, label estimates vs data, surface H/M/L confidence.

**Thinking lenses (explicit invocations).** Pull in the relevant thinking-lens skills at the points called out in each phase below.

**Socratic refinement loop.** After each phase produces a draft, pause and ask the caller: "What feels wrong, overconfident, or under-explored?" Invite redirection before proceeding.

**Business-panel-lens prompts (deep mode only).** At synthesis, frame outputs through 1–2 most-relevant thinkers' lenses. For full multi-perspective review, use `/jbg:business-panel` after this skill completes.

**Final collaborative review.** Before writing the synthesis report file, summarize the load-bearing claims and ask: "Ready to lock this, or revise?"

## Recommended invoking agents (Pattern A)

This skill can be invoked by a single specialist agent's lens. The lens shifts what the segment research emphasizes:

- `head-of-product` — *primary lens caller.* Audience + sizing + beachhead is explicitly head-of-product's domain (genre-anchored segmentation, TAM/SAM/SOM rigor, beachhead pick, ICP).
- `creative-director` — strategic-positioning lens; emphasizes which segments fit creative pillars

For a quick lens-only run (no orchestration), use the **skip orchestration** option at the roster confirmation gate of the Pattern B protocol below. Phase-1-only sizing runs are common Pattern A use cases.

## Agent consultation protocol (Pattern B)

This skill produces an artifact that spans concerns owned by multiple specialists; per [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns), it orchestrates a consult when persona/cluster depth is critical (typically `--depth normal` or `--depth deep`).

### Default roster (decision-makers)

| Agent | Decision owned | Phase position |
|---|---|---|
| `head-of-product` | Market boundaries, sizing reconciliation, beachhead pick, ICP, synthesis lead | All; primary in 1 + 3 |
| `ux-designer` | Behavioral cluster differentiation, persona structural decisions | Primary in 2 |

### Context-derived candidates (proposed per-call, caller approves)

| Agent | When to include |
|---|---|
| `community-manager` | When existing community/segment behavior data exists — provides signal input |
| `game-designer` | When player-archetype lens meaningfully shapes cluster definitions |
| `editorial-director` | When persona humanization is load-bearing (e.g., narrative-driven IP) |

### Dispatch

Parallel default. Phase 1 (sizing) can run `head-of-product` solo for speed (a built-in Pattern A fallback). Phase 2 (clusters/personas) is where `ux-designer` is critical. Phase 3 returns to `head-of-product` lead. Caller can override at the roster confirmation gate.

### Cost note

Default roster: 2 agent dispatches. Default + all context-derived adds: 5. Well below the >10 confirmation gate. `--depth fast` suppresses Pattern B (skip-orchestration is the default — single-lens `head-of-product` run is the typical fast-mode shape); `--depth normal` invokes Default; `--depth deep` proposes Default + context-derived adds.

### Workflow gates added by this protocol

1. **Roster confirmation gate** — fires after the Phase 1 discovery preamble and before agent dispatch. Mandatory `AskUserQuestion` proposing Default roster + any context-derived adds, dispatch shape, and the skip-orchestration option (always offered).
2. **Open Question batching gate** — fires between agent return and synthesis. Mandatory `AskUserQuestion` if any agent surfaced Open Questions per the [Agent-Return Contract](../../COMMAND_DESIGN_PATTERN.md#agent-return-contract-the-no-assumptions-rule). Caller decides whether to answer / reduce scope / swap agents / abort.
3. **Plan Gate inheritance** — every dispatched agent operates under the Plan Gate Protocol defined above. The orchestrating skill either wraps the dispatch inside an already-approved plan (covering dispatch shape and what each agent will produce), or each dispatched agent runs its own Plan Gate before producing artifact-level work.
4. **Output requirements** — the synthesis report includes:
   - `## Contributing Agents` — which agents contributed, what each emphasized, who was proposed but skipped (and why)
   - `## Points of Disagreement` (when productive disagreement surfaced) — common location: head-of-product vs ux-designer on whether a behavioral cluster is meaningfully distinct or just a demographic overlay.

## Workflow

```
Market & Segment Research for [slug]:
- [ ] Concept and slug confirmed
- [ ] Depth mode set (fast | normal | deep)
- [ ] Research and market data inventoried
- [ ] Phase 1: Market Exploration + Sizing
- [ ] Phase 2: Behavioral Segmentation + Personas
- [ ] Phase 3: Beachhead + ICP
- [ ] Final collaborative review
- [ ] Synthesis report written to claudedocs/strategy_and_market/[slug]-[YYYY-MM-DD].md
```

### Phase 1 — Market Exploration + Sizing

**Objective:** Top-down view of the addressable player market — who's in it, how big it is, who's competing.

**Plan must cover:**
- What the broadest defensible boundary for this market is, what boundary would feel restrictive, and which one to use (the boundary choice is the most load-bearing assumption in Phase 1)
- What sizing sources the caller trusts most for this genre/platform, and where those sources are known to be stale or biased
- If TAM came in 10x smaller than the caller currently believes, what that would change about the project (calibrates how much sizing rigor matters)
- Which competitors most worry the caller, and which ones they're under-weighting
- What existing research, analyst reports, or internal data the caller has that should feed into sizing
- Whether geographic, platform, or price-tier boundaries apply
- Whether the caller has a prior market definition committed elsewhere (GCD, PRD, strategy docs) that this phase should be consistent with or deliberately challenge
- Research sources: current industry data, analyst reports, platform revenue figures, genre benchmarks; for niche genres or new platforms, flag whether `deep-research` is needed. Sizing must use both top-down and bottom-up (state reconciliation method)
- **Default lens:** `council-feynman` on sizing claims with stacked assumptions — "Strip 'X players × Y price × Z frequency' down and challenge each factor independently. Where would `council-socrates` say the segment list and TAM/SAM/SOM numbers are still resting on unstated premises? Where is `council-kahneman` warning that a segment is elevated because it matches team instinct rather than data?"
- **Deep-only business-panel lens:** Christensen (jobs-to-be-done) — "What job is each segment hiring this game to do? Are segments cleanly different on the job, or just on demographics?" / Drucker (customer focus) — "Who is the customer, really? Who is the *non*-customer, and what are we not learning by ignoring them?"

**Work (after approval):**

- **Market framing** — boundaries, problem space, audience scope
- **3–5 candidate segments** — name, JTBD, fit hypothesis, competitive intensity
- **TAM / SAM / SOM** — top-down + bottom-up reconciled (10x discrepancy = red flag, investigate before continuing)
- **Growth projection** over 2–3 years
- **Load-bearing assumptions** with H/M/L confidence and validation paths

**Refinement (normal+):** Before moving to Phase 2, surface: "Here's what's load-bearing in Phase 1: [the 3–5 most important claims]. What do you most want to push back on?"

### Phase 2 — Behavioral Segmentation + Persona Humanization

**Objective:** Group players by behavior, then humanize the strategically relevant groups.

**Plan must cover:**
- What behavioral patterns the caller has seen in players (or expects to see) but hasn't named yet
- Which persona, if it turned out to be the dominant one, would surprise the team most, and why
- What the persona actually wants from a session vs. what they'll tell you they want (the gap between stated and revealed preference is where the insight lives)
- For party games: whether the segmentation should focus on hosts (initiators/buyers), guests (joiners), or both (their behaviors diverge enough to warrant separate clusters)
- How Phase 1's candidate segments map to observable behaviors — which segments have clear behavioral signatures vs. which are still defined by demographics
- What data exists to ground the clusters (playtest notes, session analytics, store reviews, prior research) vs. what will need to be inferred
- Whether the caller has existing persona work or player-archetype models that this should build on or deliberately replace
- Research sources: behavioral patterns in the genre, retention benchmarks, social-context data, prior `market-segment-research` runs or playtest data. State how clusters will be validated as behaviorally distinct (not just demographic overlays)
- **Default lens:** `council-kahneman` on persona inferences — "Where is confirmation or availability bias persona-ifying the loudest voices? What would `council-feynman` say actually makes one cluster meaningfully different from another — behavior, not demographics?"
- **Deep-only business-panel lens:** Meadows (systems thinking) — "What feedback loops connect these clusters? Does success in one cluster feed or starve another?" / Christensen (JTBD) — "Each cluster is hiring the game for a job — name the job for each, and check whether the jobs are genuinely distinct."

**Work (after approval):**

- **Behavioral clusters** — at least 3, distinct on behavior + JTBD, not just demographics
- **2–3 personas** — humanizing the most strategically relevant clusters; quotes if data, flagged-as-inferred if not

**Refinement (normal+):** "Of these personas, which one feels least convincing to you? Why?"

### Phase 3 — Focal Selection (Beachhead + ICP)

**Objective:** Narrow to one launch target.

**Plan must cover:**
- If the caller could only target one cohort and had to fight to keep them, which one it is, and what it would cost the project to lose them
- Which segment the caller is tempted to pick because it's biggest vs. which because it's most defensible, and whether those are the same
- What disqualifiers the caller would defend most strongly (the criteria that make someone NOT a fit despite looking similar — assumptions buried in disqualifiers are often the most load-bearing)
- How the Phase 2 personas and clusters inform the beachhead pick — which persona is the beachhead persona?
- Whether the caller's beachhead intuition has been tested with anyone outside the core team
- What the caller knows about referral dynamics, willingness-to-pay, and competitive intensity within the candidate segments
- Whether there are strategic constraints on the beachhead choice (platform commitments, existing audience expectations, partner requirements, timeline constraints)
- What the expansion path looks like after the beachhead — does the pick enable or constrain future segment growth?
- Research sources: referral patterns, willingness-to-pay benchmarks, platform competitive intensity in candidate segments. State how beachhead criteria will be scored and validated
- **Default lens:** `council-socrates` on the disqualification criteria — "Assumptions buried in disqualifiers are often the most load-bearing. Which disqualifier, if wrong, would invert the beachhead pick?"
- **Deep-only business-panel lens:** Moore (Crossing the Chasm) — frame the choice as a chasm-crossing bet using the four-criteria scoring framework. / Christensen (disruption / adjacency) — "Is this beachhead a chasm-crossing bet, an adjacency expansion, or a disruption play? Different bets have different success criteria."

**Work (after approval):**

- **Beachhead segment** — scored against burning desire / willingness-to-pay-or-play / winnability / referral potential. One pick + one runner-up with rationale
- **ICP within the beachhead** — firmographics, JTBD (functional + emotional + social), top-5 pains, top-5 gains, **disqualification criteria**

**Refinement (normal+):** "If we got to launch and the beachhead retention was half what we expect, what would the postmortem say we missed in this phase?"

## Synthesis report

Single deliverable at `claudedocs/strategy_and_market/[slug]-[YYYY-MM-DD].md`. Use today's date.

**Final collaborative review (mandatory in normal+).** Before writing the file, summarize the load-bearing claims and ask: "Ready to lock this, or revise?"

Structure:

```markdown
# Market & Segment Research — [Concept Name]

*Generated [YYYY-MM-DD] · slug: [slug] · depth: [fast|normal|deep]*

## TL;DR

- **Beachhead:** [segment, one line]
- **ICP:** [one-line profile]
- **SOM (1–3 yr):** [range or point estimate] · **TAM headline:** [order-of-magnitude]
- **Most strategically important persona:** [name + one line]
- **Top 3 takeaways the team should act on:**
  1. [takeaway]
  2. [takeaway]
  3. [takeaway]

## Phase 1 — Market Exploration + Sizing

[Market framing · candidate-segment table · sizing table with reconciliation note · key assumptions H/M/L · growth drivers]

## Phase 2 — Behavioral Segmentation + Personas

[Behavioral cluster table · 2–3 persona cards]

## Phase 3 — Beachhead + ICP

[Beachhead pick + scoring · ICP definition + disqualifiers]

## Open questions / data gaps

[Inferences flagged; assumptions to validate via experiments or research]

## Deeper-dive paths

- Want a customer journey map and growth-loop verdict? → `engagement-flywheel`
- Want to design experiments to validate sizing/ICP assumptions? → `design-experiments` (pretotype rigor will apply at pre-launch)
- Want competitive landscape detail? → `competitor-analysis`
- Want to stress-test this with a multi-perspective panel? → `/jbg:business-panel`
```

## Best practices

- Lead with discovery questions, not template-filling. The agent's job is to help the caller think — not to produce boilerplate
- For Jackbox specifically, audience-as-future-buyer dynamics matter; surface them in Phase 1 segments and Phase 3 referral scoring
- Cite sources and label H/M/L confidence on numerical claims; estimates without sources are placeholders
- Use `AskUserQuestion` to validate risky inferences — silent inference produces hallucinated audiences and inflated TAMs
- The synthesis is the value, not the per-phase output

## Anti-patterns

- Skipping or compressing Plan Gates in normal/deep mode — the gate is where assumptions get caught
- Starting research or analysis before the caller approves the plan
- Producing all 5 standard segments when only 3 carry weight — bloat
- Reporting TAM/SAM/SOM with only top-down OR only bottom-up — no cross-check is no estimate
- Treating personas as decoration — they exist to drive strategic decisions
- Picking a beachhead by gut without scoring the four criteria
- Skipping the refinement loop and barreling forward — the loop is where critical thinking happens
- Asking questions the agent could answer through research — flag those for the research plan instead

## Log usage (mandatory final step)

Before the After-completion summary, append a single line to `game-design/.skill-usage-log.md` per the **Usage Log Entry block** (Block 3) in `STANDARD-METADATA.md`:

```
[YYYY-MM-DD] | market-segment-research | [project-slug] | [completed | abandoned | partial] | depth=[fast|normal|deep]
```

## After completion

Recommend:

- "Use the SOM, ICP, and beachhead in `revenue-strategy` to ground unit economics."
- "Validate the riskiest inferences (flagged in Open Questions) via `design-experiments`."
- "Refresh this report every 6–12 months — player markets shift faster than internal mental models."
- "For high-stakes strategy commitments (new IP, new platform, live-service pivot), follow with `/jbg:business-panel`."

---

### Further reading

- [Crossing the Chasm: The Ultimate Guide For PMs](https://www.productcompass.pm/p/crossing-the-chasm)
- [Market Research: Advanced Techniques](https://www.productcompass.pm/p/market-research-advanced-techniques)
- [User Interviews: The Ultimate Guide to Research Interviews](https://www.productcompass.pm/p/interviewing-customers-the-ultimate)
- [Jobs-to-be-Done Masterclass with Tony Ulwick and Sabeen Sattar](https://www.productcompass.pm/p/jobs-to-be-done-masterclass-with) (video course)
