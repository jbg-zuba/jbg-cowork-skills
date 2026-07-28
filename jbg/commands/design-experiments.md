---
description: "Design validation experiments with rigor determined per item — items with no real users yet get Lean Startup XYZ-hypothesis pretotypes (landing pages, explainer videos, pre-orders, Wizard of Oz, Concierge MVPs); items with real users available get rigorous A/B test design (sample-size validation, SRM checks, guardrail metrics, risk mitigation). A single run can mix rigor levels — useful mid-production when validating both shipped-feature changes (production rigor) and pre-launch concept extensions (pretotype rigor) in the same session. Every phase requires `ExitPlanMode` approval before work begins. Produces an executable experiment spec per assumption/opportunity input: hypothesis, method, primary metric, success threshold, kill criterion, sample-size or skin-in-the-game requirement, and confidence note flagging where the design is fragile. Replaces the prior `brainstorm-experiments-new` and `brainstorm-experiments-existing` skills. Use after `assumption-mapping` (pre-launch / mid-production assumptions) or after `opportunity-solution-tree` Phase 4 (post-launch hypothesis seeds) to harden experiment ideas into executable specs. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal). Outputs to `claudedocs/discovery/[slug]-experiments-[YYYY-MM-DD].md`."
---

# Design Experiments

## Overview

This skill produces **executable experiment specs**. Rigor is determined per item based on whether real users exist for testing that specific item:

- **Pretotype rigor** — Lean Startup XYZ-hypothesis pretotypes when no real users exist for the item. Methods: landing pages, explainer videos, email campaigns, pre-orders, Wizard of Oz, Concierge MVPs. Goal: skin-in-the-game signals with minimal build effort.
- **Production rigor** — Rigorous A/B test design when real users are available for the item. Methods: A/B tests with proper sample size, fake doors, feature stubs, technical spikes. Goal: statistically valid evidence with risk mitigation for production exposure.

A single run can mix rigor levels — useful mid-production when some items are about shipped features (production rigor) and others are about pre-launch concept extensions (pretotype rigor). The skill applies the appropriate methodology per item; the output report contains both spec formats clearly labeled.

Both rigor levels produce: hypothesis, method, primary metric, success threshold, kill criterion, and a confidence/risk note.

## When to use

Activate when the user:

- Has assumptions or opportunities that need validation
- Says "design experiments to test this," "what's the cheapest way to validate," "build A/B specs"
- Just finished `assumption-mapping` (pretotype rigor often) or `opportunity-solution-tree` Phase 4 (production rigor often)
- Needs to harden lightweight experiment hypotheses into executable specs

Do not use for:

- Surfacing what to test → use `assumption-mapping` (pre-launch / mid-production) or `signal-triage` (post-launch)
- Analyzing the results → use `ab-test-analysis` (production results); capture the verdict in your project's decision log

## Required input

1. **Project slug** — required.
2. **Items to validate** — list of assumptions or opportunities. Typically from `assumption-mapping` or OST Phase 4. Each item needs:
   - Description
   - Why this matters
   - Confidence in the current belief (Low/Medium/High)
   - **Whether real users are available for this item** (drives rigor choice — see Step 1)
3. **Constraints** — for items that will receive production rigor:
   - User base size and traffic available for split tests
   - Test duration acceptable
   - Risk tolerance — how much production exposure is acceptable for this test?

## Methodology

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md).

**Pretotype methodology** (Alberto Savoia, *The Right It* + Eric Ries, *The Lean Startup*):

- XYZ Hypothesis: "At least X% of Y will do Z"
- YODA principle (Your Own Data) over ODP (Others' Data and Practice) — never rely on market reports as primary evidence
- Skin-in-the-game over opinions — measure behavior, not stated intent
- Pretotype methods: landing pages, explainer videos, pre-orders, Wizard of Oz, Concierge MVPs

**Production methodology**:

- Sample size formula: n = (Z²α/2 × 2 × p × (1−p)) / MDE²
- Minimum power: 80%
- Sample Ratio Mismatch (SRM) check on randomization
- Guardrail metrics (revenue, retention, error rate) alongside primary metrics
- Novelty / primacy effects accounted for in test duration (typically ≥1 full business cycle)

This skill replaces the prior `brainstorm-experiments-new` (now applied as pretotype rigor) and `brainstorm-experiments-existing` (now applied as production rigor). Removing the standalone skills (and the previously proposed `--rigor` flag) lets a single run mix rigor levels when the input batch genuinely contains both kinds of items.

## Agent consultation protocol (Pattern B)

This skill produces experiment specs whose rigor levels are owned by different specialists. Per [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns), it orchestrates a consult when run at `--depth normal` or `--depth deep`. A single run can mix rigor levels — both Default agents are typically active.

### Default roster (decision-makers)

| Agent | Decision owned | Phase position |
|---|---|---|
| `head-of-product` | XYZ hypothesis (audience + behavior + threshold), pretotype method choice, success threshold, kill criterion framing | Primary on pretotype-rigor items |
| `analytics-engineer` | Sample-size validation, SRM design, guardrail metric selection, statistical-power decisions, kill-criterion thresholds | Primary on production-rigor items |

### Context-derived candidates (proposed per-call, caller approves)

| Agent | When to include |
|---|---|
| `ux-designer` | When experiments test UX flow changes — owns flow-instrumentation decisions |
| `game-designer` | When experiments test gameplay mechanics — owns mechanic-instrumentation and balance-impact assessment |
| `live-ops-designer` | When experiments are about content cadence / monetization changes |
| `community-manager` | When pretotype experiments use community-validation channels (Discord polls, beta cohorts) |

### Dispatch

Parallel default. Step 1 (per-item rigor sort — existing) gates which Default agent owns which items. Step 2 (per-item design) parallelizes across rigor levels — `head-of-product` processes pretotype items, `analytics-engineer` processes production items. Caller can override at the roster confirmation gate.

### Cost note

Default roster: 2 dispatches. Default + all context-derived: 6. Well below the >10 confirmation gate. `--depth fast` suppresses Pattern B (skip-orchestration default — `head-of-product` solo for lightweight pretotype work).

### Workflow gates added by this protocol

1. **Roster confirmation gate** — fires after Phase 1 (Rigor Sort) and before Phase 2 (Per-Item Design). Mandatory `AskUserQuestion` proposing Default roster (`head-of-product` for any pretotype items present + `analytics-engineer` for any production items present) + context-derived adds, dispatch shape, and the skip-orchestration option (always offered).
2. **Open Question batching gate** — fires between agent return and final synthesis. Mandatory `AskUserQuestion` if any agent surfaced Open Questions per the [Agent-Return Contract](../../COMMAND_DESIGN_PATTERN.md#agent-return-contract-the-no-assumptions-rule).
3. **Plan Gate inheritance** — every dispatched agent operates under the Plan Gate Protocol defined above. The orchestrating skill either wraps the dispatch inside an already-approved plan (covering dispatch shape and what each agent will produce), or each dispatched agent runs its own Plan Gate before producing artifact-level work.
4. **Output requirements** — the experiment spec output includes:
   - `## Contributing Agents` — which agents contributed per rigor level, per item
   - `## Points of Disagreement` (when surfaced) — common location: `head-of-product` argues for pretotype rigor on an item; `analytics-engineer` argues for production rigor based on user availability. Surface the disagreement so the caller chooses.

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

### Phase 1: Rigor Sort

**Objective:** Confirm the input batch and assign rigor (pretotype vs production) per item based on whether real users exist for testing *that specific item*.

**Plan must cover:**
- The full item list to validate (assumptions or opportunities from `assumption-mapping` / OST Phase 4)
- For each item: real-user availability hypothesis (drives rigor choice)
- Whether the batch will be mixed rigor (some items pretotype, some production) — to be flagged to the user explicitly
- Any user-supplied inline rigor calls to confirm rather than re-derive
- Production constraints to surface for items going production-rigor: user-base size, traffic available, test duration ceiling, risk tolerance
- **Default lens:** none mandated here — Phase 1 is classification, not design

**Work (after approval):**

For each item to validate, confirm whether real users are available **for that specific item**:

- "Do you have real users to test this on?" — Yes → production rigor. No → pretotype rigor.

If the input batch will mix rigor levels (some items production, some pretotype), call that out explicitly so the user understands the output report will contain both spec formats. This is normal mid-production behavior — don't force the user to artificially batch.

If the user has already provided rigor inline (per item or for the whole batch), confirm and proceed.

**Refinement (normal+):** "Is there an item we classified as pretotype that *almost* has real users — i.e., should be promoted to production rigor with a smaller cohort? Or vice versa, a production item we should de-risk via pretotype first?"

---

### Phase 2: Per-Item Experiment Design

**Objective:** Produce an executable experiment spec for each item at the rigor assigned in Phase 1.

**Plan must cover:**
- Per-item rigor confirmed from Phase 1 (pretotype / production split)
- Pretotype methods being considered per pretotype item (landing page / explainer video / email / pre-order / Wizard of Oz / Concierge)
- Production methods being considered per production item (A/B / fake door / feature stub / technical spike)
- Sample-size assumptions to be stated per production item (baseline conversion rate, MDE, power target ≥80%)
- Kill-criterion drafting protocol (force a specific killable threshold per item — confirmation theater is the default failure mode)
- Guardrail metrics per production item (at least 1 of: revenue / retention / error rate / latency)
- Whether Pattern B agents dispatch in parallel: `head-of-product` on pretotype items, `analytics-engineer` on production items
- **Default lens:** `council-socrates` on each hypothesis — XYZ has 2–3 buried assumptions per "X%" / "Y" / "Z"; `council-kahneman` on success thresholds — anchoring on round numbers, motivated reasoning when the team wants the bet to ship

**Discovery preamble (normal+):** Before submitting the Plan Gate, ask via `AskUserQuestion`:

- *Of these items to validate, which one would you most want to skip designing an experiment for? Reluctance is the signal — that's the most informative test.*
- *What result would make you kill the bet? If "no result would," the experiment is theater.*
- *(Pretotype):* Are you measuring behavior (skin-in-the-game) or opinions (clicks, signups, surveys)? Soft signals lie more often than they tell the truth.
- *(Production):* Is the team emotionally invested in shipping the variant? Confirmation pressure distorts threshold-setting and metric choice.

**Work (after approval):**

For each item to validate, produce an experiment spec. Use the appropriate template below.

#### Pretotype rigor (no real users available for the item)

For each item:

1. **XYZ Hypothesis** — "At least X% of Y will do Z"
   - **X%** — the percentage threshold (force a specific number; push back on round-number anchoring without justification)
   - **Y** — the specific target market (specific enough to pick 5 of them out of a crowd)
   - **Z** — the behavior measured (skin-in-the-game over soft signals)
2. **Method** — landing page / explainer video / email / pre-order / Wizard of Oz / Concierge / etc.
3. **Build effort** — hours / days
4. **Primary metric** — what gets measured
5. **Success threshold** — the X% in the hypothesis
6. **Kill criterion** — at what result do we abandon the bet? *(Force this — without it, the experiment is confirmation theater.)*
7. **Confidence note** — Low / Medium / High, with a one-line note on where the design is most fragile

#### Production rigor (real users available for the item)

For each item:

1. **Hypothesis** — "If we change [variant] from [control], primary metric [name] will improve by [MDE]"
2. **Method** — A/B test / fake door / feature stub / technical spike / etc.
3. **Sample size** — computed from formula, with assumptions for baseline conversion rate, MDE, and power explicitly stated
4. **Test duration** — minimum to wash out novelty / primacy effects (typically ≥1 full business cycle)
5. **Primary metric** — with definition (numerator / denominator, time window)
6. **Guardrail metrics** — at least 1 (revenue, retention, error rate, latency)
7. **Randomization plan** — split %, audience filter, SRM check method
8. **Kill criterion** — at what result do we ship control? When do we extend?
9. **Risk mitigation** — production exposure cap, rollback plan if the variant is harmful
10. **Confidence note** — Low / Medium / High, with one line on where the design is fragile

### Business-panel lens (deep)

- *Ries (validated learning):* "What's the leap-of-faith assumption this test addresses? If you can succeed without that being true, you're testing the wrong thing."
- *Christensen (JTBD)* (pretotype only): "Y is hiring this product to do *what job*? If you can't articulate the job, the experiment will measure the wrong outcome."

**Refinement & final review:** After producing experiment specs, pause:

- "Which experiment is most likely to give an ambiguous result? Sharpen its kill criterion."
- "Which experiment most resembles confirmation theater? Re-examine its threshold."
- *(Production):* "If the team's most rigorous engineer reviewed this sample-size calc, would they push back? On what?"

Before writing/locking the final output, summarize the top 1–3 highest-leverage experiments + which kill criterion is weakest, and confirm: "Ready to lock, or revise?"

When logging usage, suffix the log line with `depth=[fast|normal|deep] count=[N] rigor-mix=[Np/Mr]` (where N is pretotype count and M is production count; for pure-rigor runs, one will be 0).

## Depth modes (`--depth`)

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

- **fast** — `--depth fast` suppresses Pattern B (skip-orchestration default — `head-of-product` solo for lightweight pretotype work); lighter thinking-lens invocations; per-phase Plan Gates still apply; single end-of-flow refinement
- **normal** (default) — discovery preamble, Pattern B agent consult, thinking lenses at design, per-phase refinement loop
- **deep** — everything in normal plus business-panel-lens prompts at synthesis (Ries on validated learning, Christensen on JTBD for pretotype items)

## Output file format

Write to `claudedocs/discovery/[slug]-experiments-[YYYY-MM-DD].md`:

````markdown
# Experiment Specs — [Slug]

**Project:** [slug]
**Date:** [YYYY-MM-DD]
**Items validated:** [count]
**Rigor distribution:** [N pretotype, M production]

## Experiment N: [Item being validated]

*(Pretotype rigor)*

- **XYZ Hypothesis:** At least [X%] of [Y] will [Z]
- **Method:** [landing page / video / email / pre-order / Wizard of Oz / Concierge / etc.]
- **Build effort:** [hours / days]
- **Primary metric:** [...]
- **Success threshold:** [X%]
- **Kill criterion:** [...]
- **Confidence note:** [Low / Med / High — where the design is fragile]

*(Production rigor)*

- **Hypothesis:** [...]
- **Method:** [A/B / fake door / feature stub / spike / etc.]
- **Sample size:** [computed n, with baseline / MDE / power assumptions stated]
- **Test duration:** [...]
- **Primary metric:** [definition: numerator / denominator / time window]
- **Guardrail metrics:** [list]
- **Randomization plan:** [split %, audience, SRM check method]
- **Kill criterion:** [...]
- **Risk mitigation:** [production exposure cap, rollback plan]
- **Confidence note:** [...]

(Repeat per item)

## Execution Order Recommendation

1. [Experiment with highest leverage and lowest cost]
2. ...

## Open Questions

- [Anything the team couldn't fully specify]

## OST / Validation Integration

If these experiments came from `opportunity-solution-tree` Phase 4, fold the kill / success criteria back into OST after execution. If they came from `assumption-mapping`, results should update the assumption confidence ratings and may flow into a new OST opportunity layer for second-order effects.
````

## Output metadata to append

After the artifact template, append the **Quality Rating block** from `STANDARD-METADATA.md` (Block 1). Default `unrated`.

## Quality checks before writing

- [ ] Rigor is appropriate **per item** to whether real users exist for testing that item (mixed-rigor runs are valid; misclassified items are not)
- [ ] Every experiment has a kill criterion (no "if it fails we'll figure out next steps")
- [ ] *(Production)* Sample size is computed with assumptions stated, not just asserted
- [ ] *(Production)* At least one guardrail metric beyond the primary
- [ ] *(Pretotype)* Method tests behavior (skin-in-the-game), not just opinions
- [ ] Each experiment ties back to a specific assumption / opportunity input
- [ ] Confidence notes flag where each experiment's design is fragile

## Anti-patterns

Do not:

- Apply pretotype methodology to items that have real users available — production rigor is required for those (the skin-in-the-game signal is real-user behavior, not pretotype proxies)
- Apply production methodology to items that have no users yet — sample-size formulas don't work without users
- Design production experiments without sample size — that's not a spec, it's a wish
- Use opinion-measuring methods at pretotype rigor (surveys saying "would you buy this?") — measure behavior
- Skip kill criteria — every experiment must be killable
- Set thresholds at round numbers (10%, 20%) without justification — anchoring is endemic
- Design production tests on novel / primacy-effect-prone metrics without accounting for duration

## After completion

Recommend:

- "After execution, run `ab-test-analysis` (production rigor) for statistical interpretation."
- "Document the Go / No-Go verdict in your project's decision log."
- "Fold validated / falsified results back into the project's `opportunity-solution-tree` to update opportunity status."
