---
description: "Three-phase exploratory customer-research pipeline for a game concept — Phase 1 Market Exploration with TAM/SAM/SOM sizing and 3–5 candidate segments, Phase 2 Behavioral Segmentation with narrative personas, Phase 3 Beachhead + Ideal Customer Profile (ICP) selection. Socratic, research-grounded, and depth-tunable: the agent thinks *with* the caller through `AskUserQuestion` discovery preambles, web/research grounding, and explicit thinking-lens invocations (`council-feynman`, `council-socrates`, `council-kahneman`, `council-meadows`) — producing one synthesis report. Use when exploring market segments, sizing a market (TAM/SAM/SOM), identifying target audiences, building user personas, segmenting users behaviorally, choosing a first beachhead market, or defining an ICP. Supports `--phase {1|2|3|all}` (default: all) and `--depth {fast|normal|deep}` (default: normal). Outputs to `claudedocs/strategy_and_market/[slug]-[date].md`."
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

- **`--depth fast`** → minimal discovery; one `AskUserQuestion` only if critical input is missing; skip business-panel-lens prompts; lighter thinking-lens invocations; produce draft, single collaborative review at end
- **`--depth normal`** (default) → discovery preamble per phase (3–4 `AskUserQuestion` calls), explicit research integration via web search, thinking-lens invocations at decision points, Socratic refinement loop before locking each phase, collaborative final review
- **`--depth deep`** → everything in normal plus business-panel-lens prompts at synthesis (1–2 most-relevant thinkers per phase), more aggressive research (consider `deep-research` agent for complex topics), mandatory explicit invocation of all relevant thinking lenses

## Methodology

This skill is exploratory. The agent works *with* the caller, not just *for* them. The work proceeds through:

**Discovery (Socratic).** Each phase opens with `AskUserQuestion` calls that probe what's known vs. assumed, what's load-bearing, what feels uncertain. Cluster tightly (3–4 questions max per phase) on genuinely load-bearing assumptions.

**Research (when claims need grounding).** Use web search to ground sizing estimates, segment characteristics, and competitive context. For complex domains where shallow web search is insufficient, invoke the `deep-research` agent. Cite sources, label estimates vs data, surface H/M/L confidence.

**Thinking lenses (explicit invocations).** Pull in the relevant thinking-lens skills at the points called out below — don't rely on auto-fire alone.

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
3. **Output requirements** — the synthesis report includes:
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

**Goal:** Top-down view of the addressable player market — who's in it, how big it is, who's competing.

**Discovery preamble (normal+).** Before producing content, ask via `AskUserQuestion`:
- *What's the broadest possible boundary you'd defend for this market? What boundary would feel restrictive? Which boundary should we use, and why?*
- *What sizing source do you trust most for this genre/platform — and where do you know it's stale or biased?*
- *If TAM came in 10× smaller than you currently believe, what would that change about the project?*
- *Which competitor most worries you, and which one are you under-weighting?*

**Research integration (normal+).** Use web search for current industry data, analyst reports, platform revenue figures, and genre benchmarks. For complex / niche genres or new platforms, invoke the `deep-research` agent. Cite sources; label estimates vs data; surface H/M/L confidence.

**Thinking lenses (normal+).**
- `council-feynman` on sizing claims that depend on stacked assumptions ("X players × Y price × Z frequency" — challenge each factor independently)
- `council-socrates` before locking the segment list and TAM/SAM/SOM numbers
- `council-kahneman` if any segment is being elevated because it matches the team's existing instinct rather than the data

**Business-panel lenses (deep).**
- *Christensen (jobs-to-be-done):* "What job is each segment hiring this game to do? Are segments cleanly different on the job, or just on demographics?"
- *Drucker (customer focus):* "Who is the customer, really? Who is the *non*-customer, and what are we not learning by ignoring them?"

**Content to produce:**

- **Market framing** — boundaries, problem space, audience scope
- **3–5 candidate segments** — name, JTBD, fit hypothesis, competitive intensity
- **TAM / SAM / SOM** — top-down + bottom-up reconciled (10× discrepancy = red flag, investigate before continuing)
- **Growth projection** over 2–3 years
- **Load-bearing assumptions** with H/M/L confidence and validation paths

**Refinement loop (normal+).** Before moving to Phase 2, surface: "Here's what's load-bearing in Phase 1: [the 3–5 most important claims]. What do you most want to push back on?"

### Phase 2 — Behavioral Segmentation + Persona Humanization

**Goal:** Group players by behavior, then humanize the strategically relevant groups.

**Discovery preamble (normal+).** Ask via `AskUserQuestion`:
- *What behavioral pattern have you seen in players (or expect to see) but haven't named yet?*
- *Which persona, if it turned out to be the dominant one, would surprise the team most? Why?*
- *What does the persona actually want from a session vs. what they'll tell you they want?*
- *For party games specifically: are we segmenting hosts (initiators / buyers) or guests (joiners) or both? Their behaviors diverge — which is the strategic focus?*

**Research integration (normal+).** Web search for behavioral patterns in the genre, retention benchmarks, social-context data. Pull from prior `market-segment-research` runs or playtest data when available.

**Thinking lenses (normal+).**
- `council-kahneman` on persona inferences (especially confirmation and availability bias — the team often persona-ifies the loudest voices)
- `council-feynman` on what makes one cluster meaningfully different from another (behavior, not demographics)

**Business-panel lenses (deep).**
- *Meadows (systems thinking):* "What feedback loops connect these clusters? Does success in one cluster feed or starve another?"
- *Christensen (JTBD):* "Each cluster is hiring the game for a job — name the job for each, and check whether the jobs are genuinely distinct."

**Content to produce:**

- **Behavioral clusters** — at least 3, distinct on behavior + JTBD, not just demographics
- **2–3 personas** — humanizing the most strategically relevant clusters; quotes if data, flagged-as-inferred if not

**Refinement loop (normal+).** "Of these personas, which one feels least convincing to you? Why?"

### Phase 3 — Focal Selection (Beachhead + ICP)

**Goal:** Narrow to one launch target.

**Discovery preamble (normal+).** Ask via `AskUserQuestion`:
- *If we could only target one cohort and had to fight to keep them, which one is it? What would it cost the project to lose them?*
- *Which segment are you tempted to pick because it's biggest, and which because it's most defensible? Are those the same?*
- *What disqualifier — the criterion that makes someone NOT a fit despite looking similar — would you defend most strongly?*

**Research integration (normal+).** Validate beachhead criteria via web search on referral patterns, willingness-to-pay benchmarks, platform competitive intensity in the chosen segment.

**Thinking lenses (normal+).**
- `council-socrates` on the disqualification criteria — assumptions buried in disqualifiers are often the most load-bearing

**Business-panel lenses (deep).**
- *Moore (Crossing the Chasm):* the four-criteria scoring framework is already in use; explicitly frame the choice as a chasm-crossing bet.
- *Christensen (disruption / adjacency):* "Is this beachhead a chasm-crossing bet, an adjacency expansion, or a disruption play? Different bets have different success criteria."

**Content to produce:**

- **Beachhead segment** — scored against burning desire / willingness-to-pay-or-play / winnability / referral potential. One pick + one runner-up with rationale
- **ICP within the beachhead** — firmographics, JTBD (functional + emotional + social), top-5 pains, top-5 gains, **disqualification criteria**

**Refinement loop (normal+).** "If we got to launch and the beachhead retention was half what we expect, what would the postmortem say we missed in this phase?"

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

- Skipping discovery preambles in normal/deep mode — the questions are the point
- Producing all 5 standard segments when only 3 carry weight — bloat
- Reporting TAM/SAM/SOM with only top-down OR only bottom-up — no cross-check is no estimate
- Treating personas as decoration — they exist to drive strategic decisions
- Picking a beachhead by gut without scoring the four criteria
- Skipping the refinement loop and barreling forward — the loop is where critical thinking happens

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
