---
description: "Synthesize post-launch / mid-production signals into a thematically-organized, prioritized opportunity backlog ready for the persistent `opportunity-solution-tree`. Consumes raw feature requests + (optional) `sentiment-analysis` outputs + (optional) `cohort-analysis` outputs + (optional) raw playtest notes, with graceful 1-source fallback (single-source themes are flagged for low confidence). Produces opportunities (not features), grouped by theme, prioritized by Opportunity Score (Importance × (1 − Satisfaction)) × Reach, with rationale and Open Questions per top opportunity. Surfaces contradictions across sources rather than hiding them. Replaces the prior `analyze-feature-requests` skill, expanded to handle multi-source synthesis. Use when reviewing community feedback, processing playtest signals, or refreshing the OST opportunity layer with real-data signals. Every phase requires `ExitPlanMode` approval before work begins. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal). Outputs to `claudedocs/discovery/[slug]-signal-triage-[YYYY-MM-DD].md`."
---

# Signal Triage

## Overview

This skill answers "what's actually going on with the product, organized?" It takes the **noise** of post-launch (or mid-production playtest) signals and produces a **prioritized opportunity backlog** that's ready to feed into the opportunity-solution-tree.

The skill consumes whichever signal sources exist — feature requests, sentiment-analysis output, cohort-analysis output, raw playtest notes — and synthesizes across them. It works with one source or many; with three sources, the synthesis catches patterns no single source surfaces.

The output is **opportunities, not features**. Opportunities are framed from the customer's perspective ("Players struggle to..." / "Players abandon when...") and ranked by Opportunity Score × Reach.

## When to use

Activate when the user:

- Has community feedback, reviews, surveys, or feature requests to process
- Says "process this month's feedback," "what are players actually asking for," "synthesize this playtest data"
- Wants to refresh the opportunity layer of an existing OST with real-data signals
- Is preparing input for `opportunity-solution-tree` Phase 2

Do not use for:

- Pre-launch concept validation (no real users yet) → use `assumption-mapping`
- Designing experiments → use `design-experiments`
- Standalone sentiment analysis on raw text → use `sentiment-analysis` (this skill consumes its output)
- Standalone retention math → use `cohort-analysis` (this skill consumes its output)

## Required input

1. **Project slug** — required.
2. **Outcome being optimized** — what's the desired outcome these signals should map to? (e.g., "increase D7 retention to 40%", "reduce time-to-first-multiplayer-match to <60s", "improve community sentiment on monetization changes")
3. **Signal sources** — at least one, ideally more:
   - **Feature requests** — list, spreadsheet, support tickets, Discord exports
   - **Sentiment analysis output** — typically a recent `sentiment-analysis` run
   - **Cohort analysis output** — typically a recent `cohort-analysis` run
   - **Raw playtest notes** — for mid-production teams using playtest data as their signal

## Methodology

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md). The Opportunity-not-feature framing comes from Teresa Torres / *Continuous Discovery Habits*. Opportunity Score = Importance × (1 − Satisfaction), normalized 0–1 (Dan Olsen, *The Lean Product Playbook*); Reach = approximate number of customers affected.

The skill replaces the prior `analyze-feature-requests` skill, expanded to handle multi-source synthesis instead of feature-requests-only triage. Single-source invocations are still supported (with a low-confidence flag).

## Agent consultation protocol (Pattern B)

This skill produces an artifact whose value comes from synthesis across signal types each owned by a different specialist. Per [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns), it orchestrates a consult when run at `--depth normal` or `--depth deep`. Each Default agent owns a distinct signal-interpretation call no other agent can authoritatively make.

### Default roster (decision-makers)

| Agent | Decision owned | Phase position |
|---|---|---|
| `head-of-product` | Signal-to-opportunity translation, theme grouping, opportunity prioritization, contradiction surfacing, synthesis lead | All; primary in Steps 2–4 |
| `community-manager` | Interpretation of raw community signals (squeaky-wheel vs broad), sentiment-cluster validation, qualitative-source bias detection | Primary in Steps 1–2 (qualitative sources) |
| `analytics-engineer` | Interpretation of cohort-analysis signals, statistical-significance calls, quantitative-source bias detection | Primary in Steps 1–2 (quantitative sources) |

### Context-derived candidates (proposed per-call, caller approves)

| Agent | When to include |
|---|---|
| `ux-designer` | When signals point to flow / onboarding / UX issues |
| `game-designer` | When signals point to mechanic / balance / difficulty issues |
| `live-ops-designer` | When signals are about content cadence / monetization reception |
| `editorial-director` | When signals are about story / world / character reception |

### Dispatch

Parallel within phase. Phase 1 (sources + signal translation) runs all Defaults in parallel — each agent processes the signal types they own. Phase 2 (theme grouping + scoring) is led by `head-of-product` with all contributions in context.

### Cost note

Default roster: 3 dispatches. Default + all context-derived: 7. Below the >10 confirmation gate. **Single-source fallback** preserved: when only one signal source exists, the corresponding Default agent is the only one invoked (e.g., feature-requests-only → `community-manager` solo + `head-of-product` for synthesis). `--depth fast` suppresses Pattern B (single-lens run via `head-of-product`).

### Workflow gates added by this protocol

1. **Roster confirmation gate** — fires after Phase 1 source confirmation and before signal translation. Mandatory `AskUserQuestion` proposing Default roster + any context-derived adds, dispatch shape, and the skip-orchestration option (always offered).
2. **Open Question batching gate** — fires between agent return and Phase 2 theme grouping. Mandatory `AskUserQuestion` if any agent surfaced Open Questions per the [Agent-Return Contract](../../COMMAND_DESIGN_PATTERN.md#agent-return-contract-the-no-assumptions-rule).
3. **Plan Gate inheritance** — every dispatched agent operates under the Plan Gate Protocol defined above. The orchestrating skill either wraps the dispatch inside an already-approved plan (covering dispatch shape and what each agent will produce), or each dispatched agent runs its own Plan Gate before producing artifact-level work.
4. **Output requirements** — the synthesis report includes:
   - `## Contributing Agents` — which agents contributed per signal type, what each emphasized
   - `## Points of Disagreement` (when surfaced) — common location: `community-manager` says "broad pattern across qualitative sources" while `analytics-engineer` says "small cohort but high churn impact." Capture the disagreement explicitly — it's signal, not noise.

## Workflow

---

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

---

### Phase 1: Source Confirmation & Signal Translation

**Objective:** Confirm the available signal sources and the outcome being optimized; translate every signal into customer-perspective opportunities (not features).

**Plan must cover:**
- Outcome being optimized (concrete, measurable)
- Signal sources available + whether this is single-source (flag bias explicitly) or multi-source
- Translation protocol: feature requests → underlying customer need; sentiment → abandonment / frustration framing; cohort → behavioral-wall framing
- Source-specific bias risks (squeaky-wheel for feature-requests, loud moments for sentiment, missing qualitative texture for cohort-only)
- Caller materials that could inform translation (interview snippets, support transcripts, playtest notes)
- **Default lens:** `council-feynman` on each signal — "Strip the surface request down to the underlying job. What's the player actually trying to do?"

**Work (after approval):**

*Confirm sources and outcome.* Confirm what signal sources are available and the outcome being optimized. If only one source exists, state explicitly that this is a single-source triage and patterns may be biased toward that source's bias (e.g., feature-requests-only over-indexes squeaky-wheel customers; sentiment-only over-indexes loud emotional moments; cohort-only misses qualitative texture).

*Translate signals into opportunities.* For each signal source, walk through the items and translate them into customer-perspective opportunities:

- A feature request "I want a daily login bonus" → opportunity "Players struggle to feel rewarded for returning to the game"
- A sentiment cluster "frustration with matchmaking wait times" → opportunity "Players abandon when matchmaking takes too long"
- A cohort finding "D7 drops sharply at level 8" → opportunity "Players hit a difficulty wall at level 8 that breaks engagement"

**Rule:** Never translate a feature request directly into a feature in the backlog. Always extract the underlying customer need.

**Refinement (normal+):** "Which signal would the team most want to dismiss as 'not representative'? Resistance is informative. Which translation feels like it's smuggling in a feature instead of surfacing a job?"

---

### Phase 2: Theme Grouping, Scoring & Output

**Objective:** Group the translated opportunities into 3–7 themes, score and prioritize via Opportunity Score × Reach, surface contradictions across sources, and write the signal-triage report.

**Plan must cover:**
- Critical inputs from Phase 1: locked outcome + translated opportunities + source-bias flags
- Theme rubric: customer-perspective phrased, non-overlapping, tied to the outcome; cap 3–7
- Single-source themes flagged for low confidence
- Scoring protocol: Importance × (1 − Satisfaction) × Reach; how Reach will be estimated and labeled (qualitative vs. absolute)
- How contradictions across sources will be surfaced (not hidden)
- Output path: `claudedocs/discovery/[slug]-signal-triage-[YYYY-MM-DD].md`
- **Default lens:** `council-kahneman` on scoring — squeaky-wheel, recency, availability, confirmation. Live-game signal triage is a bias minefield.

**Work (after approval):**

*Group by theme.* Cluster opportunities into 3–7 themes. Themes should be:

- Customer-perspective phrased
- Distinguishable from one another (no overlap)
- Tied to the stated outcome

For each theme, capture which signal sources contributed. Single-source themes are flagged for low confidence.

*Score and prioritize.* For each opportunity, score:

- **Importance** — how much does this matter to the customers it affects? (1–10, normalized 0–1)
- **Satisfaction** — how well is this currently solved? (1–10, normalized 0–1; lower = bigger gap)
- **Reach** — approximately how many customers are affected? (qualitative or absolute)
- **Opportunity Score** = Importance × (1 − Satisfaction) × Reach

Rank top 5–10 opportunities. Note where confidence is low (single-source, small-reach, or contradictory signals).

*Write the report* to `claudedocs/discovery/[slug]-signal-triage-[YYYY-MM-DD].md` per the Output file format below.

**Final review (normal+):** Summarize the top 3 + a contrarian-pick from below the cut + any contradictions surfaced across sources, and confirm: "Ready to lock, or revise?"

### Depth modes (`--depth`)

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

- **fast** — minimal discovery; single-lens (`head-of-product`); skip Pattern B; lighter contradiction surfacing; single final review
- **normal** (default) — full discovery preamble below, Pattern B agent consult, full theme grouping + scoring + refinement loop
- **deep** — everything in normal plus business-panel-lens prompts at synthesis and aggressive cross-source contradiction interrogation

### Discovery preamble (normal+)

Before Phase 2 scoring, ask via `AskUserQuestion`:

- *What pattern across signals are you seeing but haven't named yet? Unnamed patterns are usually the most informative.*
- *Which voice is over-represented vs. what the silent majority is doing? Squeaky-wheel and selection bias are the #1 failure modes here.*
- *Which signal would the team most want to dismiss as "not representative"? Resistance is informative.*
- *Is there a contradiction between sources (e.g., feature-requests asks for X, cohort says X-users have higher retention than Y-users)? Contradictions are gold — surface them, don't hide them.*

### Thinking lenses (normal+)

- `council-kahneman` — squeaky-wheel, recency, availability, confirmation. Live-game signal triage is a bias minefield.
- `council-feynman` on each signal — strip the surface request down to the underlying job.
- `council-socrates` on the outcome → opportunity mapping — "this opportunity advances the outcome" usually has 1–2 unstated assumptions.
- `council-meadows` on top opportunities — addressing one opportunity often reveals second-order effects on others.

### Business-panel lens (deep)

- *Christensen (JTBD):* "Each opportunity should map to a customer job. If you can't articulate the job, the opportunity is too vague."
- *Drucker (effectiveness):* "Of these opportunities, which one would deliver the biggest movement on the stated outcome? That's where to focus."

### Refinement & final review

After producing the ranked backlog, pause:

- "Of the top 5, which one is most likely a vocal-minority artifact?"
- "Which opportunity below the top 5 might be under-rated because it lacks a loud advocate?"
- "Which of these does the team have the strongest opinion about already? That opinion may be wrong."

Before writing/locking the final output, summarize the top 3 + a contrarian-pick from below the cut + any contradictions surfaced across sources, and confirm: "Ready to lock, or revise?"

When logging usage, suffix the log line with `depth=[fast|normal|deep] sources=[N]`.

## Output file format

Write to `claudedocs/discovery/[slug]-signal-triage-[YYYY-MM-DD].md`:

````markdown
# Signal Triage — [Slug]

**Project:** [slug]
**Date:** [YYYY-MM-DD]
**Outcome being optimized:** [stated outcome]
**Signal sources used:** [list of sources, with note on which were missing or thin]

## Source Confidence

- **Multi-source themes:** [count] (higher confidence)
- **Single-source themes:** [count] (lower confidence — flag for follow-up)
- **Contradictions surfaced:** [count, with one-line description each]

## Theme Map

### Theme 1: [name in customer-perspective phrasing]

- **Sources contributing:** [feature-requests / sentiment / cohort / playtest]
- **Opportunities in this theme:**
  1. [Opportunity description] — Importance: [X], Satisfaction: [Y], Reach: [Z], Score: [composite]
  2. ...

(Repeat per theme)

## Top 5–10 Prioritized Opportunities

| Rank | Opportunity | Theme | Importance | Satisfaction | Reach | Score | Confidence |
|---|---|---|---|---|---|---|---|
| 1 | [...] | [...] | [...] | [...] | [...] | [...] | [High/Med/Low] |

## Contradictions Across Sources

- [Surfaced contradiction 1 — what each source says + a hypothesis about why they diverge]
- ...

## Open Questions

- [Open question 1]

## OST Integration

These opportunities are **signal-shaped opportunities** for `opportunity-solution-tree`. Recommended next step: open or update the project's OST and fold the top opportunities in as the opportunity layer for the stated outcome. Then move to OST Phase 3 (solutions) and Phase 4 (experiments). For experiment-ready opportunities, run `design-experiments` — production rigor will apply since real users are available for these signals.
````

## Output metadata to append

After the artifact template, append the **Quality Rating block** from `STANDARD-METADATA.md` (Block 1). Default `unrated`.

## Quality checks before writing

- [ ] Outcome is stated and concrete
- [ ] All available signal sources were consumed
- [ ] Single-source themes are flagged for low confidence
- [ ] Contradictions between sources are surfaced (not hidden)
- [ ] Opportunities are customer-perspective, not features
- [ ] Top opportunities have Opportunity Score computed
- [ ] OST integration recommendation is concrete

## Anti-patterns

Do not:

- Translate feature requests into features in the backlog (always opportunities)
- Hide contradictions between sources to make the report cleaner
- Score Reach without acknowledging when it's an estimate
- Mix opportunities from different scopes (whole-product vs. feature-specific) without flagging
- Write opportunities in team-perspective language ("we should add X")
- Skip the source-confidence section — single-source patterns lie

## After completion

Recommend:

- "Open or update the project's `opportunity-solution-tree` and fold the top opportunities in."
- "Run `design-experiments` for the experiment-ready opportunities (production rigor will apply since real users are available)."
- "If contradictions were surfaced, those may need a deeper dive — consider `cohort-analysis` for retention-related contradictions or scheduling user interviews via `interview-script`."
