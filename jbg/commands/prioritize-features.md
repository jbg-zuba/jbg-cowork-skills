---
description: "Scores and ranks a backlog of candidate items (features, opportunities, ideas) using a selected prioritization framework — defaults to Jackbox's design-tier 4-axis (Player Value × Strategic Fit × Design Complexity × Risk); supports `--framework {4-axis|opportunity-score|ICE|RICE}` for active rubric-swap. Documents 5 additional reference frameworks (Kano, MoSCoW, Eisenhower, Impact vs Effort, Risk vs Reward, Weighted Decision Matrix) for manual application. Use when the user has a list of candidate items to triage, needs to scope what goes into the next release, or wants a structured comparison across competing items. Outputs a markdown report to game-design/prioritization/[slug]-priorities-[YYYY-MM-DD].md. Every phase requires `ExitPlanMode` approval before work begins. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal). The skill has a built-in sanity check; `--depth` controls upstream discovery and downstream stress-testing of the cut line."
---

# Prioritizing a Backlog

## Overview

This skill ranks a backlog of candidate items — features, opportunities, ideas — using a selected prioritization framework, producing a defensible priority order with rationale. It answers "what should we work on next?" without falling into "loudest stakeholder wins" or "most recent idea wins."

The default framework is Jackbox's design-tier 4-axis (Player Value × Strategic Fit × Design Complexity × Risk) — design-level scoring that doesn't estimate engineering effort. Three additional active frameworks are supported via `--framework`: Opportunity Score, ICE, and RICE. Five more (Kano, MoSCoW, Eisenhower, Impact vs Effort, Risk vs Reward, Weighted Decision Matrix) are documented as reference for manual application.

The term "features" in this skill's name is shorthand. The skill works on any candidate-item backlog: features, opportunities (from `signal-triage` or `assumption-mapping`), product ideas, content items, even initiatives.

## When to use

Activate when the user:

- Says "help me prioritize," "rank these," "what should we work on next"
- Has 5+ candidate items competing for limited attention or capacity
- Is scoping a release, milestone, quarter, or sprint
- Needs to defend prioritization to stakeholders
- Wants to apply a specific framework (RICE, ICE, Opportunity Score) to a backlog

Do not use for:

- Single-item evaluation — just write a brief or open an `explore-design-idea`
- Engineering-level prioritization (story points, sprint capacity) — use `plan-sprint` for design sprint scope
- Strategic pivots — use `explore-design-idea` at "Decided pending review" commitment
- Choosing *which framework to use* without an actual backlog to rank — read the "Choosing a framework" section below as a standalone reference

## Required input

1. **Project slug** — required.
2. **Backlog** — at least 5 candidate items. The user provides them. Each item needs a short name and 1–2 sentences of description. If descriptions are missing, walk the user through capturing them.
3. **Framework** — passed via `--framework {4-axis|opportunity-score|ICE|RICE}`. Defaults to `4-axis`. If the user invokes without specifying, ask whether to use the default or choose another.
4. **Framework-specific context** — varies. See per-framework sections below.
5. **Constraint context** — confirm with user:
   - Is there a deadline forcing scope cuts?
   - Are there stakeholder commitments already locked in?
   - What's the team's tolerance for risk this release?

## Choosing a framework

If the user is unsure which framework to use, run this quick decision check via `AskUserQuestion` before scoring:

| If you have… | Best framework | Why |
|---|---|---|
| A GCD with pillars + a feature/idea backlog (Jackbox standard) | **4-axis** (default) | Design-level scoring tuned to Jackbox's pillar/fantasy framing |
| Customer survey data on Importance + Satisfaction per need | **Opportunity Score** | Customer-grounded; prioritizes *problems*, not solutions |
| A backlog of ideas, no real user data, need quick triage | **ICE** | Gut-feel scoring; fastest to apply; good for early-stage |
| A larger backlog where Reach matters (live games, multi-segment) | **RICE** | Adds customer Reach to ICE; more granular |
| Requirements with stakeholder commitments | Reference: **MoSCoW** | Must/Should/Could/Won't; project-management heritage |
| Initiatives with uncertainty | Reference: **Risk vs Reward** | 2×2 chart; for quick alignment |
| Trying to understand player expectations | Reference: **Kano Model** | Must-be / Performance / Attractive — for understanding, not prioritizing |

Common confusion: **Opportunity Score** is for *customer-problem* prioritization (you've surveyed real users). It is not the right tool for "rank these 15 feature ideas the designers pitched." Use 4-axis or ICE for that.

**Core principle from Dan Olsen:** *Prioritize problems (opportunities), not features.* Where you have customer signal, use Opportunity Score. Where you don't, the 4-axis Strategic Fit + Player Value pair stands in for it.

---

## Framework: 4-axis (default — Jackbox design-tier)

Each item gets scored 1–5 on each axis. Higher scores are better in all cases.

### Axis 1: Player Value

How much does this item improve the player's experience?

- **5** — Directly delivers a Player Fantasy element from the GCD; players who try the game without this feel something is missing
- **4** — Strong enhancement to a pillar system; meaningful experiential lift
- **3** — Useful improvement; players notice but don't depend on it
- **2** — Minor convenience or polish; players appreciate but rarely mention
- **1** — Negligible player-perceivable impact

### Axis 2: Strategic Fit

How well does this item serve the project's strategic goals — pillars, audience, monetization, success metrics?

- **5** — Advances multiple GCD pillars or unlocks a success metric directly
- **4** — Advances one pillar clearly
- **3** — Aligned with strategy but not advancing a specific pillar
- **2** — Tangentially related to strategy
- **1** — Off-strategy; would only be done because someone wants it

### Axis 3: Design Complexity

How hard is this item to *design well* (specify, balance, document)? This is design difficulty, not engineering effort.

- **5** — Trivial to design; the brief almost writes itself
- **4** — Standard pattern; a designer can write the brief in a few hours
- **3** — Some interaction matrix work needed; brief takes a sprint week
- **2** — Cross-cutting design implications; multiple briefs needed; balance work non-trivial
- **1** — Genuinely hard design problem; multiple iterations and playtests likely

### Axis 4: Risk

What's the chance this item fails to land — players reject it, balance falls apart, or it undermines an existing pillar? **Higher score = lower risk** (consistent with other axes).

- **5** — Very low risk; well-understood pattern, similar to features in reference games
- **4** — Low risk; novel application of a known pattern
- **3** — Medium risk; requires playtest validation but no fundamental unknowns
- **2** — High risk; unknown how players will respond; could affect adjacent systems
- **1** — Very high risk; central to differentiation, no clear reference, may force rework if it doesn't land

### Composite formula (4-axis)

```
Score = (Player Value × 1.0) + (Strategic Fit × 1.0) + (Design Complexity × 0.7) + (Risk × 0.7)
```

Weights are intentional: Player Value and Strategic Fit drive whether an item *should* exist; Complexity and Risk drive whether it can be delivered well. Both groups matter, but value and fit slightly outweigh execution concerns.

Maximum possible score: 5 + 5 + 3.5 + 3.5 = 17.

### Required framework-specific context (4-axis)

- GCD pillars, audience, monetization model, success metrics — drives Strategic Fit
- Player Fantasy section of the GCD — anchors Player Value scoring
- Reference games / known patterns — anchors Risk scoring

---

## Framework: Opportunity Score (Dan Olsen, *The Lean Product Playbook*)

Customer-grounded framework that prioritizes *problems*, not solutions. Requires real customer survey data on Importance and Satisfaction per need.

### Scoring (Opportunity Score)

For each need (not feature), capture two ratings, normalized to 0–1:

- **Importance** — how important is solving this need to the customer? (0 = not important, 1 = critically important)
- **Satisfaction** — how satisfied are customers with current solutions? (0 = completely unsatisfied, 1 = completely satisfied)

### Three related formulas

- **Current value** = Importance × Satisfaction
- **Opportunity Score** = Importance × (1 − Satisfaction)
- **Customer value created** = Importance × (S2 − S1), where S1 = satisfaction before, S2 = satisfaction after

High Importance + low Satisfaction = highest Opportunity Score = best opportunities.

Plot on an Importance vs Satisfaction chart — upper-left quadrant (high importance, low satisfaction) is the sweet spot.

### Required framework-specific context (Opportunity Score)

- Customer survey data with Importance and Satisfaction ratings per need — without this, the framework can't be applied honestly. Flag and offer to use 4-axis or ICE as a fallback if data is missing.
- Target customer segment (so the team interprets the ratings against the right audience)

### When the data is approximate

If you only have proxy data (review sentiment, support ticket counts, qualitative interviews) rather than a structured survey, use it but explicitly flag the confidence as Low. State assumptions: "Treating Discord complaints as Importance proxy; treating absence of public alternatives as Low Satisfaction proxy."

---

## Framework: ICE (Impact × Confidence × Ease)

Quick-triage framework. Useful when there's no customer survey data and the team needs to rank ideas fast.

### Scoring (ICE)

Each item gets scored 1–10 on each factor. Higher scores are better.

- **Impact** — if this works, how much does it move the goal? 1 = negligible, 10 = transformative.
- **Confidence** — how confident are we it'll work as expected? 1 = wild guess, 10 = near-certain. Accounts for risk.
- **Ease** — how easy is it to implement? 1 = months of cross-team work, 10 = trivial. Accounts for cost.

### Composite formula (ICE)

```
Score = Impact × Confidence × Ease
```

Max possible: 1000. Higher = prioritize first.

### Required framework-specific context (ICE)

- The goal the team is optimizing (anchors Impact scoring)
- Recent execution velocity (anchors Ease scoring)

### Anti-pattern (ICE)

The team scores Confidence too high on every idea because nobody wants to look uncertain. Ask: "If we ran this, what's the realistic chance it fails to move the goal?" Confidence below 5 should be common for early ideas.

---

## Framework: RICE ((Reach × Impact × Confidence) / Effort)

Splits ICE's Impact into Reach + per-customer Impact. Useful for larger teams that need more granularity, or for live games where Reach (how many players this touches) varies dramatically across features.

### Scoring (RICE)

- **Reach** — number of customers affected in a given period (per quarter, per month, etc.). Use an absolute number.
- **Impact** — value per customer (often the Opportunity Score for that customer's need, or a 1–3 / 1–5 scale: minimal / medium / massive)
- **Confidence** — 0–100% (or 0–1). How confident are we in the Reach and Impact estimates?
- **Effort** — person-months (or person-sprints). Absolute.

### Composite formula (RICE)

```
Score = (Reach × Impact × Confidence) / Effort
```

Higher = prioritize first. Unit is "value per person-month."

### Required framework-specific context (RICE)

- Player population estimate (anchors Reach)
- Team capacity (anchors Effort estimates and the cut line)
- Time period for Reach (per-quarter is typical for live games)

### Anti-pattern (RICE)

Effort estimates become aspirational. Ask: "What's the worst realistic case, including hidden interactions with adjacent systems?" Double the optimistic estimate if past releases consistently overran.

---

## Reference: 5 additional frameworks (manual application)

These are documented for users who want to apply them but don't get an active rubric in this skill. Pick one, apply it manually, then use the output template (below) adapted to its columns.

### Eisenhower Matrix
Urgent vs Important 2×2. For individual PM task management, not strategic backlog prioritization.

### Impact vs Effort
2×2 chart. Simple visual triage. Not rigorous for strategic decisions but useful for quick stakeholder alignment.

### Risk vs Reward
Like Impact vs Effort but accounts for uncertainty on both axes. Useful when initiatives have mixed risk profiles.

### Kano Model
Categorizes features as Must-be / Performance / Attractive / Indifferent / Reverse. **For understanding player expectations, not directly for prioritizing.** Use it as a lens *before* a prioritization run to ensure each tier is represented.

### Weighted Decision Matrix
Generic: define criteria with weights, score each option, multiply, sum. Useful when stakeholders need explicit buy-in on weights. Less prescriptive than the named frameworks above.

### MoSCoW (Must / Should / Could / Won't)
Project-management origin (DSDM, agile delivery). **Caution:** "Must" is often used as a political move ("everyone has Musts") which collapses the framework. Useful for requirements scoping with a strong product owner who can enforce the Won't tier.

### Templates (Google Drive links)

- [Opportunity Score intro (PDF)](https://drive.google.com/file/d/1ENbYPmk1i1AKO7UnfyTuULL5GucTVufW/view)
- [Importance vs Satisfaction Template — Dan Olsen (Google Slides)](https://docs.google.com/presentation/d/1jg-LuF_3QHsf6f1nE1f98i4C0aulnRNMOO1jftgti8M/edit#slide=id.g796641d975_0_3)
- [ICE Template (Google Sheets)](https://docs.google.com/spreadsheets/d/1LUfnsPolhZgm7X2oij-7EUe0CJT-Dwr-/edit?usp=share_link&ouid=111307342557889008106&rtpof=true&sd=true)
- [RICE Template (Google Sheets)](https://docs.google.com/spreadsheets/d/1S-6QpyOz5MCrV7B67LUWdZkAzn38Eahv/edit?usp=sharing&ouid=111307342557889008106&rtpof=true&sd=true)

### Further reading

- [The Product Management Frameworks Compendium + Templates](https://www.productcompass.pm/p/the-product-frameworks-compendium)
- [Kano Model: How to Delight Your Customers Without Becoming a Feature Factory](https://www.productcompass.pm/p/kano-model-how-to-delight-your-customers)
- [Continuous Product Discovery Masterclass (CPDM)](https://www.productcompass.pm/p/cpdm) (video course)

---

## Agent consultation protocol (Pattern B)

This skill produces a multi-axis ranking where each axis has different decision authority — the textbook multi-perspective synthesis case. Per [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns), it orchestrates a consult when run at `--depth normal` or `--depth deep`. Single-author rankings tend to overweight whichever dimension that author understands best.

### Default roster (decision-makers)

Roster adapts to the selected framework. The dominant pattern across all frameworks:

| Agent | Decision owned | Frameworks |
|---|---|---|
| `head-of-product` | Strategic/Impact dimension, prioritization synthesis | All |
| `game-designer` | Player Value / Player-side Impact, Design Complexity | 4-axis primarily; ICE/RICE where impact has a gameplay dimension |
| `producer` | Risk/Confidence/Effort dimension, Cut line application based on capacity | All |

For **Opportunity Score**, swap `game-designer` for `analytics-engineer` (Satisfaction interpretation) when survey data is the input.

### Context-derived candidates (proposed per-call, caller approves)

| Agent | When to include |
|---|---|
| `creative-director` | When Strategic Fit involves pillar-conflict review (4-axis) |
| `technical-director` | When Design Complexity / Effort needs engineering-effort breakdown |
| `live-ops-designer` | When Risk / Confidence includes live-ops dimension (cadence pressure, content commitments) |
| `economy-designer` | When items touch monetization/economy axis weighting |
| `analytics-engineer` | When the framework uses survey or telemetry data (Opportunity Score, RICE Reach) |

### Dispatch

Parallel default. All Defaults score in parallel on their dimensions; `head-of-product` synthesizes the weighted composite and applies the cut line in collaboration with `producer`. Caller can override at the roster confirmation gate.

### Cost note

Default roster: 3 dispatches. Default + all context-derived: 8. Below the >10 confirmation gate. `--depth fast` suppresses Pattern B (skip-orchestration default — single-lens `producer` or `head-of-product` run for fast triage).

### Workflow gates added by this protocol

1. **Roster confirmation gate** — fires after framework selection and input confirmation, before per-axis scoring. Mandatory `AskUserQuestion` proposing Default roster + context-derived adds (framework-aware), dispatch shape, and the skip-orchestration option (always offered).
2. **Open Question batching gate** — fires between agent return and weighted-composite synthesis. Mandatory `AskUserQuestion` if any agent surfaced Open Questions per the [Agent-Return Contract](../../COMMAND_DESIGN_PATTERN.md#agent-return-contract-the-no-assumptions-rule).
3. **Plan Gate inheritance** — every dispatched agent operates under the Plan Gate Protocol defined above. The orchestrating skill either wraps the dispatch inside an already-approved plan (covering dispatch shape and what each agent will produce), or each dispatched agent runs its own Plan Gate before producing artifact-level work.
4. **Output requirements** — the prioritization report includes:
   - `## Framework Used` — which framework was applied + why (defaulted, requested by user, switched mid-run)
   - `## Contributing Agents` — which agents scored which dimensions
   - `## Points of Disagreement` (when surfaced) — common location: head-of-product (high Strategic/Impact) vs producer (high Risk / low Confidence) on the same item; surface explicitly so the cut-line decision is informed.

---

## Workflow

Copy this checklist and update as you progress:

```
Prioritization Progress for [slug]:
- [ ] Slug, backlog, and constraints confirmed
- [ ] Framework selected (default: 4-axis)
- [ ] Framework-specific context loaded
- [ ] Roster confirmed
- [ ] Each item scored on all framework axes
- [ ] Composite ranking computed
- [ ] Sanity check pass (do rankings match intuition? if not, why?)
- [ ] Recommended cut line proposed
- [ ] Risks and dependencies surfaced
- [ ] Report written
```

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

### Phase 1: Framework Selection & Input Lock

**Objective:** Capture the backlog, lock the framework (default 4-axis), and load framework-specific context (pillars, customer data, capacity, etc.).

**Plan must cover:**
- Backlog source and minimum-5-items check
- Framework choice (4-axis default, or opportunity-score / ICE / RICE) and *why this framework fits the data the caller actually has* (avoid Opportunity Score without survey data)
- Framework-specific context: pillars / audience / Player Fantasy for 4-axis; Importance/Satisfaction survey for Opportunity Score; goal + velocity for ICE; player population + capacity + time period for RICE
- Constraints: deadline, locked-in stakeholder commitments, risk tolerance
- Whether any "missing axis" (stakeholder commitment, marketability, strategic option value) should be added upfront
- **Default lens:** `council-kahneman` — "Are we picking this framework because the data fits, or because it's familiar / fashionable / what we used last time?"

**Work (after approval):**

*Capture items + framework.* For each item, capture:

- **Name** — short, kebab-case is fine
- **Description** — 1–2 sentences
- **Source** — where the idea came from (GCD, playtest, stakeholder, designer pitch, OST opportunity)

If the user has fewer than 5 items, ask whether prioritization is the right tool — fewer than that, just discuss directly.

If `--framework` is not specified, ask which framework. If user is unsure, walk through the "Choosing a framework" decision table above.

**Refinement (normal+):** "Is the chosen framework right for the data you have? Is there a missing axis you'd rather declare now than discover during scoring?"

---

### Phase 2: Score & Sanity Check

**Objective:** Score each item on the selected framework's axes, compute the composite ranking, and run the sanity check against intuition to catch missing axes.

**Plan must cover:**
- Critical inputs from Phase 1: locked framework + backlog + constraints
- Scoring protocol (propose score + rationale, caller confirms or overrides)
- Composite formula for the selected framework
- Sanity-check questions to ask after composite (mismatches with gut → missing axis?)
- Common missing factors to test: stakeholder commitment / dependency unblocking / marketability / strategic option value
- **Default lens:** `council-kahneman` on scoring — anchoring on first item scored, halo effect, motivated reasoning by author

**Work (after approval):**

*Score on framework axes.* Walk through each item on each axis defined by the selected framework. Always discuss the score with the user:

- State your proposed score with one-sentence rationale
- Ask the user to confirm or adjust
- Capture the user's reasoning if they override

Do not score in isolation. The user's domain knowledge usually outranks general inference.

*Compute composite ranking.* Apply the framework's composite formula. Rank items by composite score, descending.

*Sanity check.* Before locking the ranking, ask the user:

- "Does this ranking match your gut? If not, where is it wrong?"
- "Is there an item ranked low that you'd be uncomfortable cutting?"
- "Is there an item ranked high that you'd hesitate to commit to?"

A mismatch between the score and intuition usually means an axis was scored wrong, or an axis is missing. Common missing factors:

- **Stakeholder commitment** — already promised to publisher, partner, or community
- **Dependency unblocking** — low value alone but unblocks 3 other items
- **Marketability** — appears in trailers, screenshots, store page
- **Strategic option value** — preserves a future direction even if current value is modest

If a missing factor is structural (recurring across many items), document it as an additional axis with explicit scoring; don't just adjust the rank silently.

**Refinement (normal+):** "Of the high-ranked items, which one feels over-scored on Strategic Fit / Impact by sympathy? Of the low-ranked items, which one is the team most reluctant to cut?"

---

### Phase 3: Cut Line, Risks & Output

**Objective:** Propose the cut line based on constraints, surface risks and dependencies for in-scope items, and write the prioritization report.

**Plan must cover:**
- Constraint that drives the cut (capacity / deadline / risk tolerance / political)
- Critical inputs from Phase 2: locked ranking + sanity-checked composite + any added axes
- How ties at the cut line will be handled (group together, don't split)
- Dependency-conflict surfacing (items above the line that depend on items below)
- Risk/Confidence/Complexity flags that require sprint scheduling
- Output path: `game-design/prioritization/[slug]-priorities-[YYYY-MM-DD].md`
- **Default lens:** `council-feynman` on cut-line defense — "If a senior PM defended this ranking to a publisher, would the cut line survive the missing-axis question?"

**Work (after approval):**

*Propose a cut line.* Based on constraint context, propose a cut line:

- "Above this line: in scope for [release / milestone]"
- "Below this line: deferred to next [release / milestone]"
- "Below this line: parked indefinitely"

Don't draw the line in the middle of a tie. If two items have the same composite, group them above or below together with a note.

*Surface risks and dependencies.* For each item above the cut line:

- Does it depend on another in-scope item?
- Does it depend on an item *below* the cut line?
- Does it have a Risk/Confidence/Complexity score that means the brief itself is non-trivial work needing sprint scheduling?

These become inputs to `plan-sprint`.

*Write the report* to `game-design/prioritization/[slug]-priorities-[YYYY-MM-DD].md` per the Output file format below.

**Final review (normal+):** Summarize the top 3 + the cut-line conflict + the missing axis (if any) + the framework choice and confirm: "Ready to lock, or revise?"

---

## Output file format

Write to `game-design/prioritization/[slug]-priorities-[YYYY-MM-DD].md`. The template adapts to the selected framework — only the Ranking table columns change.

```markdown
# Backlog Prioritization — [Working Title]

**Project:** [slug]
**Date:** [YYYY-MM-DD]
**Framework:** [4-axis | Opportunity Score | ICE | RICE | other]
**Constraints:** [deadline / capacity / locked-in commitments / risk tolerance]

## Summary

- **Items evaluated:** [count]
- **Above cut line:** [count]
- **Deferred:** [count]
- **Parked:** [count]

## Framework Used

[Why this framework was selected. If defaulted, say so. If user switched mid-run, capture the reason.]

## Ranking

### If 4-axis:

| Rank | Item | Player Value | Strategic Fit | Design Complexity | Risk | Composite | Status |
|---|---|---|---|---|---|---|---|
| 1 | [name] | 5 | 5 | 4 | 4 | 15.6 | In scope |

### If Opportunity Score:

| Rank | Need / Item | Importance | Satisfaction | Opportunity Score | Status |
|---|---|---|---|---|---|
| 1 | [name] | 0.9 | 0.2 | 0.72 | In scope |

### If ICE:

| Rank | Item | Impact | Confidence | Ease | Score | Status |
|---|---|---|---|---|---|---|
| 1 | [name] | 8 | 7 | 6 | 336 | In scope |

### If RICE:

| Rank | Item | Reach | Impact | Confidence | Effort | Score | Status |
|---|---|---|---|---|---|---|---|
| 1 | [name] | 50000 | 3 | 0.8 | 2 | 60000 | In scope |

## Per-Item Rationale

### [Item name]

- **Description:** [1–2 sentences]
- **[Axis 1]:** [score] — [rationale]
- **[Axis 2]:** [score] — [rationale]
- **[Axis 3]:** [score] — [rationale]
- **[Axis 4]:** [score] — [rationale, if applicable to framework]
- **Composite:** [number]
- **Status:** [In scope / Deferred / Parked]
- **Dependencies:** [other items this depends on, or none]

[Repeat per item]

## Cut Line Reasoning

[Why the line lands where it does — capacity, deadline, risk tolerance]

## Risks Above the Line

- [Item X has Risk/Confidence/Complexity score Y — needs early validation]

## Dependencies on Deferred / Parked Items

- [Item A depends on Item B, which is below the line — flag as conflict]

## Contributing Agents

[Per agent consultation protocol: which agents scored which axes]

## Points of Disagreement

[If any: surface explicit disagreements between agents on specific items]

## Open Questions

- [Things the user couldn't yet answer about an item's value, fit, complexity, risk, or framework-specific input]

## Recommended Next Steps

1. [Next action — typically: brief the top-ranked items]
2. [Next action]
3. [Re-prioritize after playtest / milestone if needed]
```

Confirm: "May I write this to `game-design/prioritization/[slug]-priorities-[YYYY-MM-DD].md`?"

## Output metadata to append

After the artifact template, append the **Quality Rating block** from `STANDARD-METADATA.md` (Block 1). Default the rating to `unrated`; the rating gets filled in later when the artifact has been used downstream. This addresses the toolkit-level finding that artifacts produce no quality-feedback signal.

## Quality checks before writing


- [ ] Framework selection captured + rationale
- [ ] Every item scored on all framework axes
- [ ] Every score has a one-sentence rationale
- [ ] For 4-axis: Strategic Fit scores cite a specific GCD pillar or success metric where applicable
- [ ] For Opportunity Score: confidence on Importance/Satisfaction data flagged (survey / proxy / inferred)
- [ ] Composite arithmetic checked (framework's correct formula)
- [ ] Sanity check completed — mismatches with user intuition resolved or documented
- [ ] Cut line reasoning explicit
- [ ] Dependencies on deferred items flagged
- [ ] No engineering effort estimates anywhere (unless framework is RICE, which uses person-months)

## Anti-patterns

Do not:

- Score items in isolation from the user — always confirm
- Use 4-axis Design Complexity as a proxy for engineering effort — they're different
- Use Opportunity Score on a backlog where you have no real customer survey data — switch to 4-axis or ICE and flag the absence of data
- Adjust scores silently to match a desired ranking — surface the missing axis instead
- Draw the cut line through a tie — group ties together
- Recommend cutting items the user can't actually cut (locked-in commitments) — flag the conflict instead
- Score Risk (4-axis) on the inverted scale — high score = low risk in this skill
- Switch frameworks mid-run without capturing why in Framework Used

## Exploratory mode (`--depth`)

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md) — the agent works *with* the caller, not just *for* them. The Phase 2 sanity check is *already* exploratory; `--depth` controls upstream discovery (constraint-honesty, framework-honesty) and downstream stress-testing of the cut line.

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

- **fast** — minimal discovery; one `AskUserQuestion` if constraint context is unclear; condensed Phase 2 sanity check; produce ranking, single review at end
- **normal** (default) — discovery preamble below, full Phase 2 sanity-check loop, refinement loop on cut line, collaborative final review
- **deep** — everything in normal plus aggressive interrogation of "stakeholder commitment" and "marketability" missing-axis candidates, business-panel-lens prompts, consider chaining `/jbg:business-panel` if the ranking will drive a major release decision

### Discovery preamble (normal+)

Before scoring items, ask via `AskUserQuestion`:

- *Which item is the team most attached to but least able to defend on value? That's the item most likely to over-score on Strategic Fit / Impact by sympathy.*
- *Whose voice is loudest in the backlog — designers, leadership, community, publisher? Loudness biases scoring; name it now to resist it during scoring.*
- *What's the constraint that's actually driving this prioritization — calendar, capacity, political? Honest framing here changes which axis dominates.*
- *Is the chosen framework right for the data you have? (Opportunity Score without survey data is the classic mismatch.)*
- *Is there an item you'd score top-tier value on that the team has already decided not to do? If yes, that's a strategy disconnect worth surfacing.*

### Thinking lenses (normal+)

- `council-kahneman` on scoring — anchoring on first item scored, halo effect, motivated reasoning by author
- `council-feynman` on value claims — strip "players will love this" / "this will move the metric" down to *which player / which metric* and *what specifically* changes

### Business-panel lens (deep)

- *Christensen (JTBD):* "Each high-ranked item should help players hire the game to do *what job*? Items that don't add a job are usually polish — score them honestly on Player Value / Impact."
- *Drucker (effectiveness):* "If you cut everything below the line and shipped only the top 3, would the project still be the project? If yes, the cut is honest. If no, the line is wrong."

### Refinement & final review

After producing the ranking, pause: "Of the deferred items, which one would you most regret deferring if it turned out to be a winner? Of the in-scope items, which one will the team be most tempted to cut mid-sprint? Re-examine the asymmetry." For the cut line itself: "Would a senior PM defending this ranking to a publisher feel comfortable, or look for the missing axis?" Before writing/locking the final output, summarize the top 3 + the cut-line conflict + the missing axis (if any) + the framework choice and confirm: "Ready to lock, or revise?"

When logging usage, suffix the log line with `framework=[4-axis|opportunity-score|ICE|RICE|other] depth=[fast|normal|deep]`.

## After completion

Recommend:

- "Schedule the top-ranked items into a sprint — run `plan-sprint` to slot them in."
- "Schedule the briefs into a sprint — run `plan-sprint`."
- "If a stakeholder challenges the ranking, the per-item rationale is the defense."
- "Re-run prioritization after the next milestone or playtest cycle — context will have shifted."
- "If new data arrives (survey, telemetry, playtest) that fits Opportunity Score / RICE better than the framework you used, re-run with `--framework` switched."
