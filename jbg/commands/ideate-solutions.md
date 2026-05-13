---
description: "Takes an Opportunity from the OST and generates 3–5 candidate Solutions, each with a hypothesis seed (XYZ form: 'If we ship X, then Y population will Z'). Forces divergence across at least 2 dimensions (e.g., direct fix / system-level fix / sidestep) so the team isn't anchored on the first idea. Light fit-check against GCD pillars, audience, and existing systems; recommends top 1–2 candidates for further pressure-testing via `explore-design-idea` or experiment design via `design-experiments`. Output is ready to hand to the OST mechanics skill (`opportunity-solution-tree --op add --layer solution` per chosen candidate) or added to the tree via `explore-ost`. Use when an Opportunity is in the OST and the team needs candidate Solutions to consider — *before* committing to one. Every phase requires `ExitPlanMode` approval before work begins. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal). Outputs to claudedocs/discovery/[slug]-solutions-[opportunity-id]-[YYYY-MM-DD].md."
---

# Ideating Solutions for an Opportunity

## Overview

This skill answers the question: *"Given this Opportunity, what could we build?"* It generates 3–5 candidate Solutions per Opportunity, each with a hypothesis seed for downstream validation, and recommends top candidates for pressure-testing or experimentation.

The skill enforces solution divergence — the first idea is rarely the best, and a single solution per opportunity skips the comparison that produces the best build call. Per Torres's framing: "Always generate at least 3 solutions per opportunity before choosing."

This skill **generates** candidates; it doesn't pressure-test them deeply (`explore-design-idea` does that), it doesn't design experiments to validate them (`design-experiments` does that), and it doesn't add them to the OST automatically (the caller decides which to add via `explore-ost` or `opportunity-solution-tree --op add`).

## When to use

Activate when the caller:

- Has an Opportunity in the OST (or is about to add one) and wants candidate Solutions before committing to any
- Says "what could we do about [opportunity]?" or "brainstorm solutions for [opportunity]"
- Is at the Solution layer of `explore-ost` and wants exploratory help generating candidates
- Has been anchored on a single Solution idea and wants alternatives surfaced

Do not use for:

- Pressure-testing a *specific* Solution proposal — that's `explore-design-idea`
- Designing the experiment to validate a Solution — that's `design-experiments`
- Generic feature ideation without an Opportunity to anchor — frame the Opportunity first via `assumption-mapping`, `signal-triage`, or `explore-ost` Opportunity-layer work
- Whole-game concept ideation — that's `brainstorm-game-concept`

## Required input

1. **Project slug** — required.
2. **Target Opportunity** — either:
   - The Opportunity's OST node ID (`OPP-NNN`) — skill reads it from the OST file
   - Or the Opportunity statement directly + parent Outcome statement for context
3. **Constraint context (optional)** — pillars, technology limits, capacity, locked-in commitments. Surfaced in fit-check; doesn't preclude generation but shapes the recommendation.

## Workflow

```
Ideate-Solutions Progress for [slug] / [opportunity-id]:
- [ ] Opportunity confirmed (statement + parent Outcome)
- [ ] Discovery preamble: JTBD, alternatives, what success looks like
- [ ] 3–5 candidate Solutions generated across ≥2 dimensions
- [ ] Hypothesis seeded for each candidate (XYZ form)
- [ ] Light fit-check per candidate
- [ ] Top 1–2 recommended with hand-off path
- [ ] Output written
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

### Phase 1: Opportunity Confirmation & Divergent Generation

**Objective:** Lock the Opportunity framing, run the JTBD/alternatives discovery preamble, then generate 3–5 candidate Solutions across ≥2 dimensions with a hypothesis seed for each.

**Plan must cover:**
- Opportunity source (OST node ID vs. direct statement) and parent Outcome
- Caller's Opportunity confidence (H/M/L) and whether to proceed if Low
- JTBD framing, player's current alternative, what success concretely looks like
- Reference-game patterns the caller wants anchored against
- Which divergence dimensions to force (direct / system / sidestep / pivot / reframe)
- Hypothesis seed shape: population, behavior change, Outcome-metric linkage
- **Default lens:** `council-rams` — "Have we generated candidates across ≥2 truly different dimensions, or are these all flavors of the same idea?"

**Work (after approval):**

*Confirm the Opportunity.* Read the Opportunity (from OST node or direct input). Surface to the caller:
- Opportunity statement (customer-framed: "I struggle to..." or "I wish I could...")
- Parent Outcome (so candidate Solutions can be evaluated for whether they actually serve the Outcome)
- Confidence level on the Opportunity (`H` / `M` / `L`)

If confidence is `L`, flag: "This Opportunity is low-confidence. Solutions ideated against a soft Opportunity may target the wrong thing. Continue, or surface more evidence first via `signal-triage` / `assumption-mapping`?"

*Discovery preamble (JTBD + alternatives).* Ask via `AskUserQuestion` (if not already covered in the plan):
- *What job is the player hiring the game to do, that this Opportunity blocks? (Christensen JTBD)*
- *What's the player's current alternative — what do they do when this Opportunity isn't addressed? Quit? Tolerate? Workaround?*
- *What does success look like? Concretely — not "they're happier" but "they take action X within Y minutes after Z."*
- *Are there existing patterns in reference games that already solve a similar Opportunity? Naming them anchors honest ideation.*

*Generate 3–5 candidate Solutions across ≥2 dimensions.* Force divergence. Generate candidates across at least 2 of these dimensions:

- **Direct fix** — solve the Opportunity head-on with the obvious feature
- **System-level fix** — solve a class of related Opportunities by changing an underlying system
- **Sidestep** — change the conditions that produced the Opportunity rather than solving it directly
- **Give-up-and-pivot** — accept the Opportunity is real but pivot scope away from where it bites
- **Reframe** — challenge the framing of the Opportunity itself (sometimes a "brilliant" Solution reveals the Opportunity was wrongly framed)

For each candidate:
- **Statement** — what we'd build/change
- **How it addresses the Opportunity** — explicit linkage
- **What it doesn't address** — honest about its limits

If only one candidate emerges naturally, push harder: "What's the version of this that an engineer would propose? A community manager? An economy designer? A player who hates this kind of solution?" Use `council-rams` thinking lens.

*Seed a hypothesis for each candidate.* Hypothesis seed format: **"If we ship [Solution], then [Y population] will [Z behavior change], measured by [metric or proxy]."**

Each hypothesis seed should be:
- **Specific about the population** — not "users," but "first-match players who quit before round 2"
- **Specific about the behavior change** — not "engage more," but "start a second match within 5 minutes"
- **Tied to the Outcome metric** — if the parent Outcome's metric is D7 retention, the hypothesis should connect to retention behavior

The hypothesis seed is *not* an experiment spec — it's the testable claim. Experiment design (sample size, kill criteria, etc.) happens downstream in `design-experiments`.

**Refinement (normal+):** "What feels wrong, overconfident, or under-explored about this candidate set — are these genuinely divergent, or just rebranded versions of the first idea?"

---

### Phase 2: Fit-Check & Recommendation

**Objective:** Run a light fit-check on each candidate against pillars / audience / systems / risk, then recommend the top 1–2 with hand-off paths.

**Plan must cover:**
- GCD pillars, target audience, existing systems the candidates touch
- Recommendation pattern (direct+system / safe+bold / address+reframe / other)
- Hand-off routes per candidate (pressure-test / design-experiments / add to OST)
- Critical inputs from Phase 1: locked candidate set + hypothesis seeds
- **Default lens:** `council-kahneman` — "Are we recommending these candidates because the fit-check earns it, or because they're the ones the team already wanted?"

**Work (after approval):**

*Light fit-check per candidate.* For each candidate, surface:
- **Pillar fit** — does it advance / undermine / not-touch the GCD pillars?
- **Audience fit** — does it match the target audience's tolerance, expectation, or surprise threshold?
- **System fit** — what existing systems does it touch? Does it require a new system?
- **Risk flag** — what's the headline risk if this Solution is wrong? (e.g., "could undermine the social pillar")

This is a fit-check, not a deep pressure-test. For deep pressure-testing of the chosen candidate(s), hand off to `explore-design-idea`.

*Recommend top 1–2.* Pick 1–2 candidates to recommend, with reasoning. Common patterns:

- **One direct + one system-level** — gives the team a tactical choice and a strategic choice
- **One safe + one bold** — gives a baseline and a high-upside option
- **One that addresses the Opportunity + one that reframes it** — surfaces whether the team is solving the right problem

Recommend a hand-off path per candidate:
- "**Pressure-test this:** route to `explore-design-idea` with commitment level 'Early idea' or 'Leaning toward'"
- "**Test this directly:** route to `design-experiments` if the hypothesis is testable as-is"
- "**Add to OST as 'proposed':** route to `explore-ost` Solution-layer add or `opportunity-solution-tree --op add --layer solution`"

**Refinement (normal+):** "Of the 5 candidates, which one would the team be most upset to lose if we cut to top 2? Of the recommended top 2, which one would you most regret if it failed silently?"

---

### Phase 3: Output

**Objective:** Write the candidate-solutions file to `claudedocs/discovery/[slug]-solutions-[opportunity-id]-[YYYY-MM-DD].md`.

**Plan must cover:**
- Final candidate set + recommended top 1–2 from Phase 2
- Output path confirmation
- Open Questions captured for downstream skills
- Any disagreements surfaced during agent consult (if Pattern B was run)

**Work (after approval):** Write the output file per the format below.

**Final review (normal+):** Summarize the recommended candidates + the strongest disagreement (if any) and confirm: "Ready to lock, or revise?"

## Output file format

```markdown
# Candidate Solutions — [Project Title]
## For Opportunity: [OPP-NNN] [opportunity statement]

**Project:** [slug]
**Date:** [YYYY-MM-DD]
**Parent Outcome:** [OUT-NNN] [outcome statement]
**Opportunity confidence:** [H / M / L]

## Discovery context

- **Job-to-be-done:** [...]
- **Player's current alternative:** [...]
- **Success looks like:** [...]
- **Reference patterns from prior games:** [...]

## Candidate Solutions

### Candidate A — [short name]
- **Dimension:** [direct fix / system-level / sidestep / pivot / reframe]
- **Statement:** [What we'd build/change]
- **Addresses Opportunity:** [explicit linkage]
- **Doesn't address:** [honest limits]
- **Hypothesis seed:** "If we ship [...], then [Y population] will [Z behavior change], measured by [metric]."
- **Pillar fit:** [advances / undermines / not-touch — which pillars]
- **Audience fit:** [...]
- **System fit:** [touches X, requires Y new system]
- **Risk flag:** [headline risk if wrong]

[Repeat for B, C, D, E]

## Recommended top 1–2

### Recommended: Candidate [letter]
**Why this one:** [...]
**Hand-off:** [pressure-test via explore-design-idea / test directly via design-experiments / add to OST]

### Recommended: Candidate [letter]
**Why this one:** [...]
**Hand-off:** [...]

## Open questions

- [Things the caller needs to confirm before locking the recommendations]

## Hand-off

- Pressure-test the recommended candidate(s): `/jbg:explore-design-idea`
- Add chosen candidate(s) to OST: `/jbg:explore-ost` (guided) or `opportunity-solution-tree --op add --layer solution`
- Once added to OST, design experiments for the hypothesis seeds: `/jbg:design-experiments`
```

## Anti-patterns

Do not:

- Produce one candidate Solution and call it done — always generate ≥3
- Produce 3 candidates that are flavors of the same idea — force divergence across dimensions
- Recommend a candidate without a hypothesis seed — untestable Solutions degrade the OST
- Skip the fit-check — even a great Solution that violates the GCD's pillars will get killed downstream
- Pressure-test deeply in this skill — that's `explore-design-idea`'s job; this skill generates candidates
- Add candidates to the OST automatically — the caller decides which to add (the OST should reflect deliberate choices)

## Agent consultation protocol (Pattern B)

This skill produces candidate Solutions where each candidate represents a different perspective on how to address the Opportunity. The Product Trio (PM + Designer + Engineer per Torres) is the canonical multi-perspective frame; this skill maps the Trio onto the toolkit's agent roster and adds creative-fit perspective.

### Default roster (decision-makers)

| Agent | Decision owned |
|---|---|
| `game-designer` | Solution candidates from gameplay perspective; system-level vs direct framings |
| `head-of-product` | Strategic-fit synthesis; recommendation; whether the candidate serves the parent Outcome |
| `creative-director` | Pillar-fit and player-fantasy-fit; whether the candidate honors the GCD's promise |

### Context-derived candidates (proposed per-call, caller approves)

| Agent | When to include |
|---|---|
| `technical-director` | When candidates have meaningful engineering-feasibility variance (use this when ideating against a feature/system Opportunity) |
| `ux-designer` | When the Opportunity is flow-shaped or interaction-bound |
| `live-ops-designer` | When candidates touch retention loops, cadence, or post-launch behavior |
| `economy-designer` | When candidates touch monetization or in-game economy |
| `community-manager` | When candidates have significant community-perception risk |
| `analytics-engineer` | When hypothesis seeds need metric-tractability review |

### Dispatch

Parallel default. All 3 Defaults ideate independently in parallel (the divergence is the point); `head-of-product` synthesizes candidates and produces the recommendation. Caller can override at the roster confirmation gate.

### Cost note

Default roster: 3 dispatches. Default + all context-derived: 9. Below the >10 confirmation gate. `--depth fast` suppresses Pattern B (skip-orchestration default — single-lens `game-designer` for fast candidate generation).

### Workflow gates added by this protocol

1. **Roster confirmation gate** — fires after the Phase 1 discovery-preamble portion and before candidate generation. Mandatory `AskUserQuestion` proposing Default roster + context-derived adds, dispatch shape, and the skip-orchestration option.
2. **Open Question batching gate** — fires between agent return and Phase 2 recommendation. Mandatory `AskUserQuestion` if any agent surfaced Open Questions per the [Agent-Return Contract](../../COMMAND_DESIGN_PATTERN.md#agent-return-contract-the-no-assumptions-rule).
3. **Plan Gate inheritance** — every dispatched agent operates under the Plan Gate Protocol defined above. The orchestrating skill either wraps the dispatch inside an already-approved plan (covering dispatch shape and what each agent will produce), or each dispatched agent runs its own Plan Gate before producing artifact-level work.
4. **Output requirements** — the solutions file includes:
   - `## Contributing Agents` — which agents proposed which candidates
   - `## Points of Disagreement` (when surfaced) — common location: `game-designer` favors a system-level fix; `head-of-product` favors a direct fix that ships sooner. Capture so the caller's choice is informed.

## Exploratory mode (`--depth`)

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md). Solution-divergence is *already* exploratory; `--depth` controls how aggressively the skill stress-tests the chosen Opportunity framing and the recommended Solutions.

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

- **fast** — minimal discovery (one `AskUserQuestion` if Opportunity context is unclear); single-lens (game-designer); skip Pattern B; produce 3 candidates with brief fit-check; recommend 1
- **normal** (default) — full discovery preamble, Pattern B agent consult, 3–5 candidates across ≥2 dimensions, hypothesis seeds + fit-check per candidate, recommend top 1–2 with reasoning
- **deep** — everything in normal plus business-panel-lens prompts at synthesis (Christensen JTBD on whether each candidate maps to a player job; Ries on whether each candidate's hypothesis is testable cheaply)

### Thinking lenses (normal+)

- `council-rams` is the natural lens for Phase 1's candidate-generation work — explicitly invoke it to generate across ≥2 dimensions
- `council-feynman` on the Opportunity — strip "players want X" down to *what unmet need* is underneath; this often reveals candidate Solutions the team hadn't considered
- `council-kahneman` on candidate ranking — anchoring on the first candidate generated, halo effect from a flashy Solution, sunk-cost on previously-explored ideas

### Business-panel lens (deep)

- *Christensen (JTBD):* "Each candidate Solution should help the player do *what specific job*? A candidate that doesn't connect to a job is decoration."
- *Ries (validated learning):* "For each top candidate, what's the cheapest experiment that would tell us whether the hypothesis is true? If you can't design one, the hypothesis isn't yet testable."

### Refinement & final review

After producing the candidates, pause: "Of the 5 candidates, which one would the team be most upset to lose if we cut to top 2? Of the recommended top 2, which one would you most regret if it failed silently? Re-examine the asymmetry." Before writing the output file, summarize the recommended candidates + the strongest disagreement (if any) and confirm: "Ready to lock, or revise?"

When logging usage, suffix the log line with `depth=[fast|normal|deep]`.

## After completion

Recommend:

- "Pressure-test the recommended Solution candidate(s) via `/jbg:explore-design-idea` (commitment level: Early idea or Leaning toward) before committing."
- "Add chosen candidate(s) to the OST as 'proposed' Solutions via `/jbg:explore-ost` Solution-layer add, or `opportunity-solution-tree --op add --layer solution`."
- "Once a Solution is added, design experiments for its hypothesis seed via `/jbg:design-experiments`."
- "If none of the candidates feel right, the Opportunity may be wrongly framed — re-run `assumption-mapping` or `signal-triage` to surface a better Opportunity."
