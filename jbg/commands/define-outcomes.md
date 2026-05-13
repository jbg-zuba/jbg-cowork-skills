---
description: "Helps the caller frame a high-quality Outcome statement for the OST — the top layer of the Opportunity Solution Tree. Pulls from available sources (GCD Section 8 success metrics, product-strategy Phase 3 launch readiness, post-launch metric drift, stakeholder priorities) to produce 2–3 candidate Outcome statements, applies quality checks (specific / measurable / time-bound / tied to player fantasy or business goal), and recommends one. Every phase requires `ExitPlanMode` approval before work begins. Output is ready to hand to the OST mechanics skill (`opportunity-solution-tree --op init` or `--op add --layer outcome`) or to be added to the tree via `explore-ost`. Use when starting a new OST scope, when an existing Outcome feels vague or stale, at phase transitions (concept → MVP → launch → post-launch), or when post-launch metric drift demands a re-framed Outcome. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal). Outputs a derivation log to claudedocs/discovery/[slug]-outcomes-derivation-[YYYY-MM-DD].md for traceability."
---

# Defining an Outcome

## Overview

The Outcome is the top layer of the OST — the measurable result the team is pursuing at a given scope (product, feature, flow). A good Outcome is specific, measurable, time-bound, and tied to either player fantasy delivery or business viability. A bad Outcome ("improve engagement," "make the game better") collapses the OST: the Opportunities below it become directionless because they're not actually mapped to a target.

This skill helps the caller frame an Outcome that *won't* collapse the tree. It surfaces candidate Outcomes from available sources, applies quality checks, and produces a recommended Outcome ready to feed the OST.

## When to use

Activate when the caller:

- Is opening a new OST scope (product / feature / flow) and needs an Outcome for the root
- Has an existing Outcome that feels vague, aspirational, or unmeasurable
- Is at a phase transition (concept → MVP, MVP → launch, launch → post-launch) where the Outcome that mattered yesterday isn't the right one for tomorrow
- Has post-launch metric drift (retention dropped, monetization stalled, sentiment shifted) demanding a re-framed Outcome
- Says "what should we be optimizing right now?" or "what outcome should the OST be tracking?"

Do not use for:

- Breaking down a known Outcome into Opportunities — that's `assumption-mapping` (pre-experience) or `signal-triage` (post-experience)
- Setting business strategy goals at the company level — that's `product-strategy --phase 3`
- Defining a single metric to monitor without OST context — that's `metrics-dashboard`

## Required input

1. **Project slug** — required.
2. **Scope** — `product` / `feature: [name]` / `flow: [name]`. Drives which Outcome candidates are appropriate (a flow-scope Outcome shouldn't be a product-scope KPI).
3. **Source hint (optional)** — where the Outcome should be grounded:
   - `GCD` — pull from Section 8 (Success Metrics) of the Game Concept Document
   - `product-strategy` — pull from Phase 3 (Launch Readiness) success criteria
   - `metrics` — pull from cohort-analysis / sentiment-analysis output (post-launch)
   - `stakeholder` — pull from leadership / publisher / partner ask
   - If omitted, the skill asks which sources are available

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

## Workflow

```
Define-Outcome Progress for [slug] / [scope]:
- [ ] Slug, scope, source hint confirmed
- [ ] Discovery preamble: what's prompting this?
- [ ] Sources surveyed for candidate Outcomes
- [ ] 2–3 candidate Outcome statements drafted
- [ ] Quality checks applied per candidate
- [ ] Recommended Outcome with rationale
- [ ] Derivation log written
```

### Phase 1: Discovery & Source Survey

**Objective:** Establish what's prompting the Outcome work and inventory the candidate sources (GCD / product-strategy / current metrics / stakeholder priorities).

**Plan must cover:**
- Trigger (new scope / refinement / phase transition / metric drift / stakeholder ask) and whether this is refining an existing Outcome
- Which sources will be read (and which are explicitly absent — flag with the "No GCD found at..." pattern)
- If refining an existing Outcome: what's wrong with the current statement (vague / wrong metric / wrong horizon / stale)
- Scope flag (product / feature / flow) and how it constrains source weighting
- **Default lens:** `council-kahneman` on source selection — confirmation bias toward the source that supports a pre-existing answer; recency bias toward the most recent metric drift

**Work (after approval):**

*Discovery preamble.* Ask via `AskUserQuestion`:
- *What's prompting the need for an Outcome right now? New project? Phase transition? Metric problem? Stakeholder ask?*
- *Which sources do you want to draw from? GCD Section 8 / product-strategy / current metrics / stakeholder priorities?*
- *Is there an existing Outcome you're refining, or a fresh one being born?*

If refining an existing Outcome, also ask:
- *What's wrong with the current statement? Vague? Wrong metric? Wrong time horizon? Stale because the project shifted?*

*Survey sources.* Pull from each available source:

- **GCD Section 8 (Success Metrics)** — the GCD's authored success metrics are the canonical Outcome candidates for product scope. Read the section; surface 1–2 candidate Outcomes from it.
- **product-strategy Phase 3 (Launch Readiness)** — strategic success criteria from product strategy. Often more rigorously framed than GCD metrics.
- **Current metrics state** (cohort-analysis / sentiment-analysis if post-launch) — what's the actual metric drift telling us we should be optimizing?
- **Stakeholder priorities** — what has leadership / publisher / partner asked the team to move?

If a source isn't available, flag explicitly: "No GCD found at `game-design/concepts/[slug]-concept.md`; skipping that source."

**Refinement (normal+):** "Which source is the team over-weighting because it tells them what they already want to hear?"

---

### Phase 2: Candidate Drafting & Quality Test

**Objective:** Draft 2–3 candidate Outcome statements with real variation, then run the Outcome Quality Test against each.

**Plan must cover:**
- Variation axes to span across candidates (player-facing vs business-facing; short vs long horizon; discovery vs launch vs post-launch)
- The Outcome Quality Test dimensions and how each will be judged (Specific / Measurable / Time-bound / Anchored / Honest / Right scope)
- Threshold for "kill or rewrite" (≥2 quality-check failures)
- Whether Pattern B agents are dispatched in this phase — `head-of-product`, `game-designer`, `analytics-engineer` reviewing candidates in parallel
- **Default lens:** `council-feynman` on Outcome statements — strip "engagement" / "growth" / "satisfaction" down to *which population* and *what specific behavior change*

**Work (after approval):**

*Draft 2–3 candidate Outcome statements.* Each candidate should include:

- **Statement** — one sentence, specific
- **Metric** — the measurable indicator (with target value if possible)
- **Time horizon** — when this should be achievable / measurable
- **Source** — which source surfaced this candidate
- **Why this one** — what makes it a contender

Surface candidates that legitimately differ — not three flavors of the same Outcome. Aim for variation across:
- *Player-facing vs business-facing* (retention vs ARPDAU)
- *Short-horizon vs long-horizon* (D7 vs Year-1)
- *Discovery-phase vs launch-phase vs post-launch* (concept validation vs adoption vs sustained engagement)

*Apply quality checks.* For each candidate, run the **Outcome Quality Test:**

| Check | Pass criteria | Common failure |
|---|---|---|
| **Specific** | Names the population + behavior change | "Improve engagement" (no population, no behavior) |
| **Measurable** | Has a metric the team can actually track | "Players love the game" (no metric) |
| **Time-bound** | States when the outcome should be measurable | "Eventually..." |
| **Anchored** | Tied to player fantasy from GCD OR business viability | A metric chosen for vanity, not anchored |
| **Honest** | The team has a path to influence this metric (vs hoping) | "Become #1 on Steam" (mostly outside the team's control) |
| **Right scope** | Matches the scope flag (product / feature / flow) | A product-KPI used as a flow Outcome |

Document failures explicitly. If a candidate fails ≥2 checks, recommend killing or rewriting it.

**Refinement (normal+):** "Which candidate did we draft to look good against the Quality Test rather than to genuinely test a different strategic choice?"

---

### Phase 3: Recommendation & Derivation Log

**Objective:** Recommend one Outcome with rationale, confirm with caller, and write the derivation log.

**Plan must cover:**
- Ranking criteria across candidates (Quality Test scores, strategic leverage, telemetry feasibility, runner-up note)
- What kinds of Opportunities the chosen Outcome should drive (sets reader expectations for the OST below it)
- Open questions to flag (e.g., telemetry assumed but not confirmed)
- Hand-off targets (`explore-ost` / `opportunity-solution-tree --op init` / `--op add --layer outcome`)
- File path confirmation for `claudedocs/discovery/[slug]-outcomes-derivation-[YYYY-MM-DD].md`
- **Default lens:** `council-kahneman` on the chosen recommendation — is this winning because the evidence supports it, or because it's the one the team already preferred?

**Work (after approval):**

*Recommend one.* Surface the recommended Outcome with:
- The statement, metric, time horizon, source
- Why it ranks above the other candidates
- What the OST team should expect this Outcome to drive (which kinds of Opportunities will fit under it)
- Open questions (if any — e.g., "Outcome assumes we have telemetry for this metric. Confirm that exists.")

Ask the caller: "Lock this Outcome and write the derivation log? Or revise?"

*Write the derivation log.* Output file: `claudedocs/discovery/[slug]-outcomes-derivation-[YYYY-MM-DD].md`. The log captures:
- Context (what prompted this run)
- All candidate Outcomes considered
- Quality-check results per candidate
- The recommended Outcome with rationale
- Hand-off note: what to do with this Outcome (route to `explore-ost` or `opportunity-solution-tree --op init` / `--op add --layer outcome`)

**Final review (normal+):** Pause: "If we lock this Outcome and the OST grows under it for 3 months, what's the risk we'll regret the framing? Is there a candidate we shelved that we should re-examine?" Summarize the recommended Outcome + the runner-up + the strongest disagreement (if any) and confirm: "Ready to lock, or revise?"

## Output file format

```markdown
# Outcome Derivation — [Project Title] — [Scope]

**Project:** [slug]
**Scope:** [product | feature: [name] | flow: [name]]
**Date:** [YYYY-MM-DD]
**Prompted by:** [new scope / refinement / phase transition / metric drift / stakeholder ask]

## Context

[1–2 sentences on why this Outcome is being framed now]

## Candidate Outcomes

### Candidate A
- **Statement:** [...]
- **Metric:** [...]
- **Time horizon:** [...]
- **Source:** [GCD / product-strategy / metrics / stakeholder]
- **Quality checks:** [pass/fail per dimension; brief note]

[Repeat for B, C]

## Recommended Outcome

[Statement + metric + time horizon + source]

**Rationale:** [why this one]

**Expected Opportunity space:** [what kinds of Opportunities should fit under this Outcome]

## Open questions

- [Anything the caller needs to confirm before locking]

## Hand-off

Add to OST via `/jbg:explore-ost` (guided) or `opportunity-solution-tree --op init` (new tree) / `--op add --layer outcome` (additional Outcome under an existing tree).
```

## Anti-patterns

Do not:

- Recommend an Outcome that fails ≥2 quality checks — re-frame instead
- Stitch together "consensus" from contradictory sources — surface the contradiction (it's important Discovery signal)
- Produce one candidate when two would surface a real strategic choice
- Over-anchor on the GCD when post-launch metric drift is telling a different story
- Conflate the Outcome (the *what*) with the Opportunities (the *why we'll get there*)

## Agent consultation protocol (Pattern B)

This skill produces an Outcome that constrains the entire OST below it — every Opportunity, Solution, and Hypothesis maps back to it. A wrong Outcome propagates errors through the tree. Per [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns), it orchestrates a consult when run at `--depth normal` or `--depth deep`.

### Default roster (decision-makers)

| Agent | Decision owned |
|---|---|
| `head-of-product` | Strategic alignment; whether the Outcome serves the project's commercial position |
| `game-designer` | Player-fantasy alignment; whether the Outcome is anchored to delivering the GCD's player promise |
| `analytics-engineer` | Metric tractability; whether the team can actually measure this Outcome with available telemetry |

### Context-derived candidates (proposed per-call, caller approves)

| Agent | When to include |
|---|---|
| `creative-director` | When the Outcome involves pillar interpretation or brand positioning |
| `live-ops-designer` | When the Outcome is retention/cadence-shaped (D7, D30, seasonal) |
| `economy-designer` | When the Outcome is monetization-shaped (ARPDAU, conversion, attach rate) |
| `community-manager` | When the Outcome is sentiment- or community-shaped |
| `producer` | When time-horizon and capacity feasibility are load-bearing |

### Dispatch

Parallel default. All 3 Defaults review candidates in parallel; `head-of-product` synthesizes the recommendation. Caller can override at the roster confirmation gate.

### Cost note

Default roster: 3 dispatches. Default + all context-derived: 8. Below the >10 confirmation gate. `--depth fast` suppresses Pattern B (skip-orchestration default — single-lens `head-of-product` for fast Outcome frames during quick captures).

### Workflow gates added by this protocol

1. **Roster confirmation gate** — fires after Phase 1 (Discovery & Source Survey) and before Phase 2 (Candidate Drafting). Mandatory `AskUserQuestion` proposing Default roster + any context-derived adds, dispatch shape, and the skip-orchestration option.
2. **Open Question batching gate** — fires between agent return and Phase 3 (Recommendation & Derivation Log). Mandatory `AskUserQuestion` if any agent surfaced Open Questions per the [Agent-Return Contract](../../COMMAND_DESIGN_PATTERN.md#agent-return-contract-the-no-assumptions-rule).
3. **Plan Gate inheritance** — every dispatched agent operates under the Plan Gate Protocol defined above. The orchestrating skill either wraps the dispatch inside an already-approved plan (covering dispatch shape and what each agent will produce), or each dispatched agent runs its own Plan Gate before producing artifact-level work.
4. **Output requirements** — the derivation log includes:
   - `## Contributing Agents` — which agents reviewed which candidates
   - `## Points of Disagreement` (when surfaced) — common location: `head-of-product` favors a business-facing Outcome (ARPDAU); `game-designer` favors a player-facing one (retention). Surface the disagreement so the caller's choice is informed.

## Exploratory mode (`--depth`)

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md). The Outcome Quality Test is *already* exploratory; `--depth` controls upstream source-honesty and downstream pressure-testing.

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

- **fast** — single-lens (head-of-product); skip Pattern B; per-phase Plan Gates still apply; may produce one candidate with brief quality check rather than 2–3; single end-of-flow refinement
- **normal** (default) — full discovery preamble, Pattern B agent consult, 2–3 candidates with full quality checks, refinement loop on the recommendation
- **deep** — everything in normal plus business-panel-lens prompts at synthesis (Christensen JTBD on whether the Outcome maps to a player job; Drucker on whether the Outcome is the *right* thing to be effective at, not just the easy thing to measure)

### Thinking lenses (normal+)

- `council-feynman` on Outcome statements — strip "engagement" / "growth" / "satisfaction" down to *which population* and *what specific behavior change*
- `council-kahneman` on source selection — confirmation bias toward the source that supports a pre-existing answer; recency bias toward the most recent metric drift

### Business-panel lens (deep)

- *Christensen (JTBD):* "Does this Outcome correspond to a job players are hiring the game to do? An Outcome disconnected from a player job will produce Opportunities the team can't act on."
- *Drucker (effectiveness):* "Are you doing the right thing, or doing things right? An Outcome can be hyper-measurable and totally wrong."

### Refinement & final review

After producing the recommendation, pause: "If we lock this Outcome and the OST grows under it for 3 months, what's the risk we'll regret the framing? Is there a candidate we shelved that we should re-examine?" Before writing the derivation log, summarize the recommended Outcome + the runner-up + the strongest disagreement (if any) and confirm: "Ready to lock, or revise?"

When logging usage, suffix the log line with `depth=[fast|normal|deep]`.

## After completion

Recommend:

- "Add this Outcome to the OST via `/jbg:explore-ost` (guided) or `opportunity-solution-tree --op init` (new tree) / `--op add --layer outcome` (additional Outcome under an existing tree)."
- "Once the Outcome is in the tree, the natural next step is surfacing Opportunities under it — use `assumption-mapping` (pre-experience) or `signal-triage` (post-experience), or `explore-ost` to walk the layer with skill-routing."
- "Re-run this skill at the next phase transition or when post-launch metric drift suggests the Outcome is no longer the right one."
