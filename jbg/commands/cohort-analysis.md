---
description: "Compute cohort retention curves (D1/D7/D30/D90), feature adoption trends, churn patterns, and growth-loop health metrics from real engagement data — post-launch only. Updates the engagement-flywheel verdict (Strong / Latent / Missing) when data warrants. Socratic, depth-tunable: discovery preambles on cohort cuts and interpretation, research grounding on benchmarks, explicit thinking-lens invocations (`council-feynman`, `council-socrates`, `council-kahneman`, `council-meadows`). Use when analyzing retention by cohort, studying feature adoption over time, investigating churn patterns, validating loop coefficients with real data, or revisiting a flywheel verdict from a prior `engagement-flywheel` run. Supports `--depth {fast|normal|deep}` (default: normal). Outputs to `claudedocs/analysis/[slug]-cohort-[YYYY-MM-DD].md`."
---

# Cohort Analysis

## Overview

This skill computes retention curves, feature adoption trends, churn patterns, and growth-loop health metrics from real engagement data. **Post-launch only — requires data.** Exploratory: the agent thinks *with* the caller about which cohort cuts matter, what the data is saying, and which Phase 3 verdict shifts deserve a verdict revision.

It pairs with three pre-launch skills:

- `engagement-flywheel` (pre-launch / inferential journey + loops + verdict)
- `product-strategy --phase 3` (success criteria definition)
- `metrics-dashboard` (operationalization)

## When to use

Activate when the user wants to:

- Compute cohort retention curves (D1 / D7 / D30 / D90)
- Analyze feature adoption trends over time
- Investigate churn patterns by cohort or lifecycle stage
- Validate growth-loop coefficients (viral, referral, share-rate) against real data
- Revisit and revise the flywheel verdict from a prior `engagement-flywheel` run

Do not use for:

- Pre-launch / no-data analysis — use `engagement-flywheel` (Phases 1–3); `product-strategy --phase 3`; `metrics-dashboard`
- A/B test analysis — use `ab-test-analysis`
- Player feedback synthesis — use `sentiment-analysis` or `signal-triage`
- One-off SQL queries — ask Claude directly

## Required input

Pass via `$ARGUMENTS`:

1. **Project slug** — required for output filename (kebab-case)
2. **Engagement data** — required: cohort spreadsheets, retention numbers, feature usage logs, store funnel data, sharing/referral counts, social-stream audience data
3. **Prior `engagement-flywheel` run** — optional but valuable: pulls prior verdict for explicit revision; pulls pre-launch coefficient estimates for comparison
4. **Cohort segmentation hints** — optional: how cohorts should be cut (acquisition channel, persona type, monetization tier, content drop, season)
5. **Depth flag** — optional. `--depth {fast|normal|deep}` (default: normal)

If engagement data is missing, **stop**. Direct the user to `product-strategy --phase 3` (success criteria) + `metrics-dashboard` (operationalization) + `engagement-flywheel` (inferential pre-launch).

## Depth parameter

- **`--depth fast`** → minimal discovery; one `AskUserQuestion` only if cohort cuts are unclear; lighter thinking-lens invocations; produce computed report, single review at end
- **`--depth normal`** (default) → discovery preamble on cohort cuts and interpretation framing (3–4 `AskUserQuestion` calls), web-search grounding for benchmarks, thinking-lens invocations on data interpretation, Socratic refinement before locking the verdict update, collaborative final review
- **`--depth deep`** → everything in normal plus business-panel-lens prompts at synthesis (1–2 thinkers most relevant to retention/loop dynamics), more aggressive benchmark research (consider `deep-research` for emerging-platform comparables)

## Methodology

**Discovery (Socratic).** Open with `AskUserQuestion` on cohort cuts and interpretation framing. The data already exists; the question is *which cuts* and *how to interpret*.

**Research (when claims need grounding).** Web search for genre/platform retention benchmarks, viral coefficient norms, churn pattern comparables. For unusual platforms or party-game-specific metrics, invoke `deep-research`.

**Thinking lenses (explicit invocations).**
- `council-kahneman` — most cohort analysis goes wrong here. Confirmation bias makes the team see what they expected. Anchoring on the first cohort cut. Hindsight bias when interpreting data the team already has priors on
- `council-feynman` — "what does D7 retention actually measure?" If the metric definition has been quietly drifting, the analysis is corrupted upstream
- `council-meadows` — for loop-coefficient interpretation, map how the measured loops feed/starve each other. Aggregate growth can hide churning components

**Socratic refinement loop.** Before locking the verdict update, pause and ask: "Is this verdict shift defensible to a skeptical engineer? What's the one data point that, if measured wrong, would flip the answer?"

**Business-panel-lens prompts (deep mode).**
- *Meadows (systems thinking):* "What feedback loop is the data revealing? Is it the loop you designed, or a different one that emerged?"
- *Ries (validated learning):* "What hypothesis did this data validate or invalidate? If neither cleanly, the experiment design needs work."

**Final collaborative review.** Before writing the file, summarize the verdict shift (if any) and ask: "Ready to lock this, or revise?"

## Agent consultation protocol (Pattern B)

This skill produces a cohort-analysis report whose decisions split between statistical interpretation (analytics-engineer's domain) and verdict revision on the upstream `engagement-flywheel` artifact (head-of-product's domain — same authority as the original flywheel verdict). Per [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns), it orchestrates a consult when run at `--depth normal` or `--depth deep`. Cross-skill verdict-revision authority must remain consistent with `engagement-flywheel`'s Default roster on the head-of-product side.

### Default roster (decision-makers)

| Agent | Decision owned | Section |
|---|---|---|
| `analytics-engineer` | Retention math, churn pattern detection, cohort segmentation, statistical-significance calls on observed differences | Math layer |
| `head-of-product` | Verdict revision (Strong / Latent / Missing on the engagement-flywheel artifact), commercial-promise alignment of observed retention | Verdict layer |

### Context-derived candidates (proposed per-call, caller approves)

| Agent | When to include |
|---|---|
| `live-ops-designer` | When game has live-service shape — growth-loop health interpretation, content-drop-aligned retention reads, post-launch hypothesis validation. *Default-promotable:* for live-service games this agent essentially functions as a third Default; for premium one-shot games, context-derived. |
| `game-designer` | When feature-adoption interpretation needs gameplay context (which mechanics correlate with retention) |
| `community-manager` | When churn pattern interpretation needs qualitative context (was this churn linked to a community-perception event?) |

### Dispatch

Parallel default. `analytics-engineer` computes the math; `head-of-product` reads the verdict. Cross-fire when verdict is contested ("the math shows X, the verdict-implication is Y"). Caller can override at the roster confirmation gate.

### Cost note

Default roster: 2 dispatches. Default + all context-derived: 5. Below the >10 confirmation gate. `--depth fast` suppresses Pattern B (skip-orchestration default — single-lens analytics-engineer run for fast retention reads).

### Workflow gates added by this protocol

1. **Roster confirmation gate** — fires after the existing input-confirmation step (slug + engagement data confirmed) and before retention computation. Mandatory `AskUserQuestion` proposing Default roster + any context-derived adds (live-ops-designer is the most common add for live-service games), dispatch shape, and the skip-orchestration option (always offered).
2. **Open Question batching gate** — fires between agent return and verdict-update synthesis. Mandatory `AskUserQuestion` if any agent surfaced Open Questions per the [Agent-Return Contract](../../COMMAND_DESIGN_PATTERN.md#agent-return-contract-the-no-assumptions-rule).
3. **Output requirements** — the cohort-analysis report includes:
   - `## Contributing Agents` — which agents contributed math vs verdict
   - `## Points of Disagreement` (when surfaced) — common location: analytics-engineer "the cohort difference is statistically significant but small in absolute terms" vs head-of-product "the difference matters for commercial-promise even if small"; surface explicitly.

**Cross-skill interaction:** When this run revises the `engagement-flywheel` artifact's verdict, that artifact should be updated in place (similar to OST `--mode update`). The Default roster matches engagement-flywheel's relevant Defaults on the head-of-product side, ensuring verdict-revision authority is consistent across the two skills.

## Workflow

```
Cohort Analysis for [slug]:
- [ ] Slug confirmed
- [ ] Depth mode set
- [ ] Engagement data inventoried
- [ ] Prior engagement-flywheel verdict (if any) on file
- [ ] Cohort cuts decided (Discovery preamble)
- [ ] Retention curves computed
- [ ] Feature adoption trends computed
- [ ] Churn patterns mapped to lifecycle stage
- [ ] Loop health metrics computed
- [ ] Verdict update (if prior verdict exists)
- [ ] Final collaborative review
- [ ] Report written to claudedocs/analysis/[slug]-cohort-[YYYY-MM-DD].md
```

### Discovery preamble (normal+)

Before computing, ask via `AskUserQuestion`:

- *What cohort cuts haven't you tried that might surface insight? Acquisition channel, persona type, content drop, season — the cuts that go unused are often the most informative.*
- *Which cohort do you most expect to deliver, and which are you neglecting? Both biases are at work — surface them now.*
- *What's your prior on D7 / D30 retention for this product? How confident are you (H/M/L), and what would shift you?*
- *Is the goal validating an existing hypothesis (`engagement-flywheel` verdict) or finding new patterns? Different framings, different cuts.*

### Compute and surface

**Retention curves by cohort.** D1, D7, D30, D90. Compare cohorts. Surface meaningful divergence. Compare to genre/platform benchmarks (web search; cite sources; H/M/L confidence on benchmarks).

**Feature adoption trends.** Adoption curves; acceleration / flattening points; features tied to retention delta.

**Churn patterns.** Churn-by-stage map; tie to journey stages from prior `engagement-flywheel` if available.

**Loop health metrics.** Viral coefficient over time, referral conversion, share-rate per active session. **Compare measured numbers to `engagement-flywheel` Phase 2 estimates if available** — the divergence is the load-bearing signal.

**Cohort that best matches the ICP.** From `market-segment-research` if available. Surface that cohort's curves first.

### Verdict update

If a prior `engagement-flywheel` run exists with Strong / Latent / Missing verdict:

**Thinking lenses (normal+).**
- `council-socrates` — every verdict shift has 2–3 assumptions; surface them
- `council-kahneman` — anchoring on the prior verdict makes shifts feel bigger or smaller than they are
- `council-feynman` — what does the data actually measure? Strip away the team's interpretation

Document the verdict shift in 2–3 sentences with reasoning. The verdict update is the load-bearing output of this skill — it feeds back into `engagement-flywheel --phase 3` for strategic synthesis refresh.

**Refinement loop (normal+).** "If the team disagreed on this verdict shift, what would the disagreement be about — the data, the cohort cuts, or the framing?"

## Synthesis report

Single deliverable at `claudedocs/analysis/[slug]-cohort-[YYYY-MM-DD].md`. Use today's date.

**Final collaborative review (normal+).** Before writing the file, summarize the verdict shift and load-bearing data points. Ask: "Ready to lock this, or revise?"

Structure:

```markdown
# Cohort Analysis — [Concept Name]

*Generated [YYYY-MM-DD] · slug: [slug] · depth: [fast|normal|deep]*

## TL;DR

- **Updated flywheel verdict:** [Strong / Latent / Missing — with revision reasoning if changed from prior]
- **Healthiest cohort:** [cohort name + key metric]
- **Biggest churn risk in data:** [stage + cause]
- **Loop health summary:** [headline number — e.g. "Viral coefficient measured 0.7 vs estimated 1.2 pre-launch"]
- **Top 3 actions from cohort findings:**
  1. [action]
  2. [action]
  3. [action]

## Retention curves by cohort

[Table: cohort / D1 / D7 / D30 / D90, with genre/platform benchmark column]

## Feature adoption trends

[Adoption curves; acceleration/flattening points]

## Churn patterns

[Churn-by-stage map; tied to journey stages from `engagement-flywheel` Phase 1 if available]

## Loop health

[Viral coefficient over time, referral conversion, share-rate]
[Comparison to engagement-flywheel Phase 2 estimates: estimated X / measured Y / divergence Z]

## Verdict update

[Strong/Latent/Missing update with reasoning, or "no change with reasoning"]

## Open questions / data gaps

[Inferences flagged; instrumentation gaps surfaced]

## Deeper-dive paths

- Want to refresh the strategic flywheel synthesis with these findings? → `engagement-flywheel --phase 3` (passing this report as input)
- Want experiments to test new hypotheses? → `design-experiments` (production rigor will apply since real users are available)
- Want operational dashboards for these signals? → `metrics-dashboard`
- Want player feedback alongside this data? → `sentiment-analysis` and `signal-triage`
- Want to revisit revenue/monetization based on retention findings? → `revenue-strategy --phase 2`
```

## Best practices

- **Always cohort-cut the data** — aggregate retention is much less informative than cohort-segmented retention
- Compare measured loop coefficients to prior `engagement-flywheel` estimates — divergence is the signal
- For the cohort that best matches the ICP, surface its curves first
- Flag instrumentation gaps explicitly — "the team needs this metric but it's not in the data" is a finding worth surfacing
- Cite genre/platform benchmarks; label H/M/L confidence
- Surface temporal trends, not just current snapshots — cohorts shift fast in the first 90 days post-launch

## Anti-patterns

- Aggregate retention without cohort cuts — cohorts are the entire point
- Reporting numbers without sources or confidence labels on benchmarks
- Skipping the verdict update when a prior `engagement-flywheel` run exists
- Treating one cohort window as definitive — surface temporal trends
- Skipping discovery preambles in normal/deep mode — the cohort-cut decisions are where insight comes from
- Skipping the refinement loop and locking a verdict shift the team isn't aligned on

## Log usage (mandatory final step)

Before the After-completion summary, append a single line to `game-design/.skill-usage-log.md`:

```
[YYYY-MM-DD] | cohort-analysis | [project-slug] | [completed | abandoned | partial] | depth=[fast|normal|deep]
```

## After completion

Recommend:

- "Refresh the strategic flywheel synthesis — `engagement-flywheel --phase 3`, passing this report's verdict update as input."
- "If verdict shifted toward Missing or Latent, revisit `revenue-strategy` and `design-live-ops` for monetization / content adjustments."
- "If churn is concentrated in a specific journey stage, design experiments via `design-experiments` (production rigor)."
- "Refresh this analysis monthly during early post-launch (first 90 days), then quarterly."

---

### Further reading

- [Cohort Analysis 101: How to Reduce Churn and Make Better Product Decisions](https://www.productcompass.pm/p/cohort-analysis)
- [Funnel Analysis 101: How to Track and Optimize Your User Journey](https://www.productcompass.pm/p/funnel-analysis)
- [Product-Led Growth 101, Part 1/2](https://www.productcompass.pm/p/product-led-growth-101-12)
