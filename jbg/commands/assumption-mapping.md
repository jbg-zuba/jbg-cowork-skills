---
description: "Two-phase pipeline for surfacing and prioritizing risky assumptions at any scope (whole product, feature, or UX flow) — Phase 1 surfaces assumptions across 8 risk categories (Value, Usability, Viability, Feasibility, Ethics, GTM, Strategy & Objectives, Team) with the discovery preamble asking which categories apply to the stated scope, Phase 2 prioritizes via Impact × Risk matrix and seeds 1–2 experiment ideas for top items. Output is an OST-ready opportunity backlog (assumption-shaped opportunities) that feeds the persistent `opportunity-solution-tree`. Replaces the prior `identify-assumptions-new` and `prioritize-assumptions` skills, expanded to be scope-neutral (works for product validation, feature-level bets, and UX flow design). Use when validating a new concept, vetting a feature-level bet (e.g., 'should multiplayer be queue-based or browse-based?'), stress-testing a UX flow, or refreshing OST opportunities with assumption-shaped inputs. Every phase requires `ExitPlanMode` approval before work begins. Supports `--phase {1|2|all}` (default: all). Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal). Outputs to `claudedocs/discovery/[slug]-assumptions-[scope]-[YYYY-MM-DD].md`."
---

# Assumption Mapping

## Overview

This skill produces a **prioritized assumption map** — a list of the riskiest beliefs underlying a concept, feature, or UX flow, with each assumption rated for Impact and Risk, and the top-priority items seeded with experiment ideas.

It works at any scope:

- **Product** — pre-launch concept validation: "what could kill this product?"
- **Feature** — mid-production: "should multiplayer be queue-based or browse-based?"
- **UX flow** — mid-production or post-launch: "what's the ideal flow for getting into an online game?"

Output is an OST-ready opportunity backlog (assumption-shaped opportunities) that feeds the persistent `opportunity-solution-tree`.

## When to use

Activate when the user:

- Has a concept, feature, or UX flow with unvalidated bets
- Says "what could go wrong with this?" / "what assumptions are we making?"
- Needs to decide what to validate before committing build capacity
- Is preparing input for an OST update

Do not use for:

- Post-launch feedback synthesis from real users → use `signal-triage`
- Designing the experiments themselves → use `design-experiments` (often called next)
- Capturing decided trade-offs → document them in your project's decision log

## Required input

1. **Project slug** — required.
2. **Scope** — confirm one of:
   - `product` (whole concept)
   - `feature: [feature-name]` (e.g., `feature: online-multiplayer`)
   - `flow: [flow-name]` (e.g., `flow: matchmaking-entry`)
3. **Concept / feature / flow description** — what is the thing being assumption-mapped? 1–3 sentences.

## Methodology

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md). Phase 1 uses the 8-category risk framework (Value, Usability, Viability, Feasibility, Ethics, GTM, Strategy & Objectives, Team), extending Teresa Torres' 4 core product risks. Phase 2 uses Impact × Risk matrix scoring with **Impact = Opportunity Score × # Customers** (or qualitative when data is sparse) and **Risk = (1 - Confidence) × Effort to test**.

The skill consolidates the prior `identify-assumptions-new` (Phase 1) and `prioritize-assumptions` (Phase 2) skills, made scope-neutral so feature- and flow-level invocations work as well as whole-product invocations.

## Agent consultation protocol (Pattern B with dynamic roster)

This skill's roster is uniquely **driven by user input**. Per [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns), it orchestrates a consult when run at `--depth normal` or `--depth deep`. The mandatory Phase 1 category-selection question (the existing `AskUserQuestion` asking "which of the 8 categories apply?") drives the agent roster from user input.

### Default roster (always invoked)

| Agent | Decision owned | Phase position |
|---|---|---|
| `head-of-product` | Synthesis lead, Impact × Risk scoring discipline, prioritization, Value/Viability/GTM/Strategy categories | All; primary in Phase 2 |

Default = 1 agent. The roster expands dynamically based on which categories the user selects in Phase 1.

### Context-derived candidates (mapped from category selection)

The 8-category framework drives one-to-one agent mapping. When the user selects a category in Phase 1, the corresponding agent is proposed as a context-derived add at the roster gate.

| Category selected | Agent proposed |
|---|---|
| **Value** (gameplay-driven value claims) | `game-designer` |
| **Usability** | `ux-designer` |
| **Viability** (economy-shaped) | `economy-designer` |
| **Feasibility** | `technical-director` |
| **Ethics** (monetization-driven) | `live-ops-designer` |
| **Ethics** (community-driven) | `community-manager` |
| **Strategy & Objectives** (pillar-conflict-shaped) | `creative-director` |
| **Team** (capacity / risk register) | `producer` |

### Dispatch

Parallel default. Phase 1's category-selection question (existing) is the roster-selection mechanism; Pattern B's roster confirmation gate piggybacks on it ("based on your selection of categories X, Y, Z, I'd consult agents A, B, C — proceed?"). Phase 2 (Impact × Risk scoring) runs each category's agent in parallel on their category's assumptions; `head-of-product` synthesizes the matrix.

### Cost note

Default = 1 dispatch (`head-of-product`). Typical normal-mode invocation = 4–6 dispatches based on category breadth. Maximum (all 8 categories selected, both Ethics flavors active) = 9 dispatches. Below the >10 confirmation gate even at maximum. `--depth fast` suppresses Pattern B (single-lens `head-of-product` run with category survey only).

### Workflow gates added by this protocol

1. **Roster confirmation gate** — fires after the existing Phase 1 category-selection question, before agent dispatch. Mandatory `AskUserQuestion` proposing the Defaults + the agents implied by selected categories, dispatch shape, and the skip-orchestration option (always offered). The proposal text explicitly maps category → agent for transparency.
2. **Open Question batching gate** — fires between agent return and Phase 2 prioritization. Mandatory `AskUserQuestion` if any agent surfaced Open Questions per the [Agent-Return Contract](../../COMMAND_DESIGN_PATTERN.md#agent-return-contract-the-no-assumptions-rule).
3. **Plan Gate inheritance** — every dispatched agent operates under the Plan Gate Protocol defined above. The orchestrating skill either wraps the dispatch inside an already-approved plan (covering dispatch shape and what each agent will produce), or each dispatched agent runs its own Plan Gate before producing artifact-level work.
4. **Output requirements** — the assumption-map output includes:
   - `## Contributing Agents` — which agents contributed (mapped from category selection), what each emphasized
   - `## Points of Disagreement` (when surfaced) — common locations: Ethics category often surfaces `live-ops-designer` vs `community-manager` disagreement on whether a monetization assumption is ethical-by-design or community-perception-dependent.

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

Pass `--phase {1|2|all}` in `$ARGUMENTS` (default: `all`).

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

### Phase 1 — Surface assumptions

**Objective:** Surface assumptions across the categories applicable to the stated scope, capturing description, confidence, and why-it-matters for each.

**Plan must cover:**
- Which of the 8 categories apply to the scope (mandatory category-selection preamble below)
- Which category the team feels most confident about (confident categories are usually under-examined)
- Which assumption the team would most resist hearing called out as risky (load-bearing — surface first)
- Existing materials and priors that should ground surfacing
- **Default lens:** `council-socrates` — "What load-bearing assumption sits beneath each surface assumption the team named?"

**Mandatory discovery preamble (always, even at `--depth fast`):** the 8 categories don't all apply at every scope. Ask via `AskUserQuestion`:

- *Which of these 8 categories apply to your scope?* (Multi-select. Recommended defaults: `product` = all 8; `feature` = Value / Usability / Feasibility, sometimes Viability; `flow` = Value / Usability / Feasibility.)
- *Which category does the team feel most confident about?* (Confidence is a signal — confident categories are usually under-examined.)
- *Which assumption would the team most resist hearing called out as risky?* (That's the load-bearing one — surface it first.)

**Work (after approval):** For each selected category, walk the user through 2–4 surfacing questions, capturing each assumption with:

- **Description** — one sentence, active voice ("Players will use the queue rather than browse manually")
- **Confidence rating** — Low / Medium / High
- **Why this matters at this scope** — one line tying the assumption to the success of the product / feature / flow

Aim for 3–8 assumptions per applicable category. Stop when the team is repeating themselves.

**Refinement (normal+):** "What feels wrong, overconfident, or under-explored about this assumption inventory? Which category did we under-surface?"

### Phase 2 — Prioritize and seed experiments

**Objective:** Score each surfaced assumption on Impact × Risk, place into the matrix, and seed 1–2 experiment ideas for High-Impact / High-Risk items.

**Plan must cover:**
- Which assumption the team would most regret deferring (tell on Impact under-rating)
- Which High-Confidence ratings are familiarity-driven vs. evidence-driven
- Political weight on each High-Impact assumption — anyone benefiting from a low-risk score?
- How Impact and Risk will be operationalized for this run (quantitative vs. qualitative)
- **Default lens:** `council-kahneman` on confidence ratings — Dunning-Kruger, anchoring, motivated reasoning.

**Work (after approval):** For each surfaced assumption, score:

- **Impact** — value created (or destroyed) if validated/falsified. Use Opportunity Score × # affected when data exists; qualitative High / Medium / Low otherwise.
- **Risk** — (1 − Confidence) × Effort to test. Higher confidence + lower effort = lower risk.

Place each assumption in the Impact × Risk matrix:

|                | Low Risk          | High Risk         |
|----------------|-------------------|-------------------|
| **Low Impact** | Defer             | Reject            |
| **High Impact**| Proceed (low-risk win, monitor) | **Test it**       |

For each High-Impact / High-Risk assumption (the "Test it" quadrant):

- Seed 1–2 experiment ideas (one-line description per idea — actual experiment design happens in `design-experiments`)
- Identify the **cheapest belief-flipping test** — the minimum-effort test that would shift the team's belief

**Refinement (normal+):** "Which High-Confidence assumption would the team most resist if a peer challenged it? Which Low-Impact assumption might be Higher-Impact from the customer's frame?"

### Discovery preamble (normal+, beyond Phase 1's mandatory categories preamble)

After Phase 1's category-selection preamble, before Phase 2 prioritization, ask via `AskUserQuestion`:

- *Which assumption would the team most regret deferring? That's a tell on Impact under-rating.*
- *Which assumption is the team rating high-confidence because it's familiar, not because it's well-evidenced?*
- *What's the political weight on each High-Impact assumption — does anyone benefit from it being scored low-risk?*

### Thinking lenses (normal+)

- `council-socrates` — meta-level. Assumptions stack; surface the load-bearing layer beneath each surface assumption.
- `council-kahneman` on confidence ratings — Dunning-Kruger, anchoring, motivated reasoning.

### Business-panel lens (deep)

- *Porter (5 forces) on Strategy & Objectives:* "Which force most threatens this scope — new entrants, substitutes, supplier power, buyer power, or rivalry? Substitutes are the most-missed."
- *Ries (validated learning):* "What's the cheapest test that would flip the team's belief on the load-bearing assumption? If you can't construct one, the assumption isn't actionable yet."

### Refinement & final review

After producing the matrix, pause:

- "Which High-Confidence assumption would the team most resist if a peer challenged it? Confidence-resistance is informative."
- "Which Low-Impact assumption might be Low-Impact only in the team's frame, but Higher-Impact from a customer's frame?"

Before writing/locking the final output, summarize the top 3–5 to test + which assumption the team is most overconfident on, and confirm: "Ready to lock, or revise?"

When logging usage, suffix the log line with `depth=[fast|normal|deep] phase=[N|all] scope=[product|feature:X|flow:Y]`.

## Output file format

Write to `claudedocs/discovery/[slug]-assumptions-[scope]-[YYYY-MM-DD].md` (where `[scope]` is `product`, `feature-[name]`, or `flow-[name]`):

````markdown
# Assumption Map — [Slug] / [Scope]

**Project:** [slug]
**Scope:** [product / feature: [name] / flow: [name]]
**Date:** [YYYY-MM-DD]
**Categories applied:** [list of 1–8 categories]
**Concept / feature / flow:** [1–3 sentence description]

## Assumption Inventory

### [Category Name]

1. **[Assumption description]** — Confidence: [Low/Medium/High]
   - Why this matters at this scope: [...]
2. ...

(Repeat per applicable category)

## Prioritization Matrix

| Assumption | Impact | Risk | Quadrant | Action |
|---|---|---|---|---|
| [...] | High | High | Test it | Seed experiment(s) |
| [...] | High | Low | Proceed | (Low-risk win — proceed with monitoring) |
| [...] | Low | High | Reject | Drop |
| [...] | Low | Low | Defer | Park |

## Seeded Experiments (for High-Impact / High-Risk items)

### [Assumption]
- **Experiment idea 1:** [one-line description]
- **Experiment idea 2:** [optional second idea]
- **Cheapest belief-flipping test:** [the minimum-effort test that would shift the team's belief]

(Repeat per top-priority assumption — the actual experiment specs live in `design-experiments`)

## Open Questions

- [Things the team couldn't yet answer about specific assumptions]

## OST Integration

The High-Impact assumptions in this map are **assumption-shaped opportunities** for `opportunity-solution-tree`. Recommended next step: open or update the project's OST and add these as opportunities, then run `design-experiments` for the seeded experiments. The skill will determine pretotype vs. production rigor per item based on whether real users are available; a single run can mix both rigor levels.
````

## Output metadata to append

After the artifact template, append the **Quality Rating block** from `STANDARD-METADATA.md` (Block 1). Default the rating to `unrated`; the rating gets filled in later when the artifact has been used downstream.

## Quality checks before writing

- [ ] Selected categories are justified for the stated scope (not just defaults)
- [ ] Each assumption has confidence rating + why-it-matters note
- [ ] Each High-Impact / High-Risk assumption has at least one seeded experiment idea
- [ ] Cheapest belief-flipping test is identified for each top-priority assumption
- [ ] OST integration recommendation is concrete (not vague "consider OST")

## Anti-patterns

Do not:

- Run all 8 categories at feature or flow scope without confirming applicability
- Score Impact and Risk in isolation from the user — confirm each
- Mark an assumption High-Impact without a customer or business reason (game-design taste isn't enough)
- Skip Phase 2 — surfacing without prioritizing produces a list nobody acts on
- Design full experiments here — that's `design-experiments`'s job

## After completion

Recommend:

- "Open or update the project's `opportunity-solution-tree` and fold these top-priority assumptions in as opportunities."
- "Run `design-experiments` for the seeded experiments. The skill auto-determines pretotype vs. production rigor per item based on whether real users are available."
- "If this is the first assumption pass for this scope, consider scheduling a follow-up after the next experiment cycle."
