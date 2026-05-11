---
description: "Plans a sprint in one of two modes — design (default) for design-tier work like GCD/system map/loop map refinements, change explorations, playtest analyses, and design-decision work in the team's decision log; implementation for cross-functional engineering execution with phased plans, per-task acceptance criteria, verification steps, gate conditions, and risk register. Caller selects mode at invocation. Design mode is capacity-aware and dependency-respecting; implementation mode adapts phase scale (Simple/Standard/Complex) to feature complexity. Use when planning the next two weeks of design work OR when translating a spec into an engineering execution plan. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal)."
---

# Plan a Sprint

## Overview

This skill produces a **Sprint Plan** in one of two modes:

- **Design mode** (default): focused, capacity-aware list of design deliverables for a fixed time window — briefs, reviews, decisions, playtests. Designed for the PM/design team.
- **Implementation mode**: phased execution plan derived from a spec or design — phases, tasks with acceptance criteria, verification, gates, risk register. Designed for cross-functional handoff to engineering.

The caller picks the mode based on what they're planning. The two modes share the slug, capacity, and risk-surfacing discipline; they diverge in task structure and output template.

## When to use

Activate when the user:

- Says "plan our design sprint," "scope the next two weeks," "what should we design next" → **design mode**
- Says "plan the implementation," "translate this spec into a sprint plan," "what engineering work does this imply" → **implementation mode**
- Has a system map and wants to translate the design order into a time-boxed plan → design mode
- Has an approved PRD or design brief and is preparing engineering execution → implementation mode

Do not use for:

- Concept-level planning (which game to make) — different question entirely
- One-off task scheduling — sprint planning is for batches
- Detailed engineering architecture — that's downstream of this skill

## Required input

1. **Mode** — confirm at invocation: `design` (default) or `implementation`. If unclear, ask: "Are we planning design-tier work (briefs, reviews, decisions, playtests) or engineering execution from an approved spec?"
2. **Project slug** — required.
3. **Sprint metadata:**
   - **Sprint number** (sequential, default to next available)
   - **Duration** (days or weeks)
   - **Capacity** — number of contributors and approximate hours/week each (designers in design mode; engineers/designers/QA/PM in implementation mode)
4. **Mode-specific input:**
   - **Design mode** — Current state: GCD pillars and brief coverage, system map design order and risk flags, existing briefs and their Status fields, recent reviews / balance reports / playtest analyses (carryover items)
   - **Implementation mode** — Source artifact: an approved spec, design brief, or PRD; team composition (engineers, designers, QA, PM); deadline; relevant technical context (stack, existing patterns, dependencies on external systems or other teams)

## Recommended invoking agents (Pattern A only)

This skill produces a sprint plan whose decisions (capacity allocation, task ordering, risk register) are sprint-planning authority — **producer**'s primary deliverable. **Pattern B (orchestration) does NOT apply** — sprint plans are single-author by design; multi-agent participation would dilute scheduling authority. See [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns) for the pattern decision tree.

The skill can be invoked through these lenses:

- `producer` — *primary lens caller.* Both modes (design + implementation) default to producer. Owns capacity allocation, dependency-respecting task ordering, the risk register, and the cut decision when capacity is exceeded.
- `technical-director` — implementation-mode-specific lens. Emphasizes phased plan (Simple/Standard/Complex), technical breakdown, architecture-fit per task, dependency analysis on external systems.

Other agents provide capacity input (their own availability, task estimates) but do NOT author the sprint plan — they are inputs to producer's decisions, not co-authors. If a different agent needs a sprint-shaped artifact for their own domain (e.g., an art sprint), they invoke the skill with their lens and the skill structure adapts; the principle of single-author sprint plans still holds.

## Workflow

### Mode selection (do this first)

Confirm mode with the user before proceeding. If `design`, follow the **Design Mode** workflow below. If `implementation`, skip to **Implementation Mode** further down.

---

## Design Mode (default)

Copy this checklist and update as you progress:

```
Sprint Plan Progress for [slug] sprint NN (design mode):
- [ ] Mode confirmed: design
- [ ] Slug, sprint number, duration, capacity confirmed
- [ ] Current design state assessed
- [ ] Sprint goal articulated
- [ ] Candidate work items identified
- [ ] Items prioritized
- [ ] Capacity allocation completed
- [ ] Risks and dependencies surfaced
- [ ] Plan written
```

### Step 1 — Assess current state

Build a snapshot:

- **Pillar brief coverage** — for each GCD pillar, is there a brief? What's its status?
- **In-flight reviews** — open Critical / Major issues from the last `/jbg:spec-panel` review against the GCD ecosystem
- **In-flight balance findings** — open Concept-Blocking / Feel-affecting items from the last balance review
- **Open playtest actions** — Blocker / Significant items from the last playtest analysis
- **Pending decisions** — briefs with Key Decisions that should be recorded as DDRs but aren't

This snapshot becomes the candidate pool for sprint scope.

### Step 2 — Articulate the sprint goal

Ask: "If this sprint is successful, what changes for the project?"

A good sprint goal is one sentence and outcome-oriented. Examples:

- "All pillar briefs reach Approved status."
- "Validate the combat loop with two playtest sessions and act on findings."
- "Ship a complete System Map and start drafting the highest-risk pillar brief."

If the user can't articulate a goal in one sentence, the sprint is unfocused — push back gently and force a single primary outcome.

### Step 3 — Identify candidate work items

From the snapshot, generate candidate items in these categories:

- **Author** — write a new brief, GCD section, system map, or live-ops strategy
- **Review** — run `/jbg:spec-panel` against the GCD ecosystem, or `explore-design-idea` for a specific design idea
- **Decide** — record a DDR for a pending decision
- **Validate** — plan or analyze a playtest
- **Communicate** — draft player comms or stakeholder update

For each candidate, note:

- **System / area** affected
- **Type** (Author / Review / Decide / Validate / Communicate)
- **Dependencies** — what must precede this
- **Estimated effort** — Small / Medium / Large (in designer-hours, not story points)
- **Why it matters this sprint** — link to the goal or to a carryover finding

### Step 4 — Prioritize

Rank candidates by:

1. **Goal-critical** — directly delivers the sprint goal
2. **Dependency-unblocking** — must happen for other work to proceed
3. **Carryover urgency** — Blocker findings from prior reviews or playtests
4. **Risk-reducing** — designing the highest-risk pillar from the system map first
5. **Value-additive** — improves the project but isn't urgent

Rank high to low. Items below the capacity line become next-sprint candidates, not silently dropped.

### Step 5 — Allocate to capacity

Convert estimated effort into hours. Sum against capacity. Aim for 70–80% of total capacity allocated to plan; reserve 20–30% for review cycles, ad-hoc requests, and the inevitable expansion of "Small" items into "Medium" ones.

If allocation exceeds capacity, do not silently shrink estimates. Either:

- Drop the lowest-priority item explicitly, or
- Renegotiate the sprint goal with the user

Document any item dropped with one line on why and where it goes (next sprint, backlog, abandoned).

### Step 6 — Surface risks and dependencies

For every Large item or High-risk pillar in scope, write a one-line risk note:

- "If the playtest is delayed, the next sprint can't start the change analysis until the data lands."
- "The economy brief depends on a Monetization decision that hasn't been made — flag for stakeholder discussion."

For cross-team dependencies (engineering, narrative, art), name them — even though they're outside this skill's scope to schedule.

---

## Implementation Mode

Copy this checklist and update as you progress:

```
Sprint Plan Progress for [slug] sprint NN (implementation mode):
- [ ] Mode confirmed: implementation
- [ ] Slug, sprint number, duration, capacity confirmed
- [ ] Source spec/PRD/brief confirmed
- [ ] Phase 1: Understand goal, team size, dependencies
- [ ] Phase 2: Choose phase scale (Simple / Standard / Complex)
- [ ] Phase 3: Generate per-task structure
- [ ] Phase 4: Phase gates + risk register + open decisions
- [ ] Plan written
```

### Phase 1 — Understand

Before generating the plan, confirm with the user:

1. **Primary goal** — what success looks like at the end of execution
2. **Team size and timeline** — engineers, designers, QA, PM; deadline or duration
3. **External dependencies** — other teams, third-party services, prior work that must be done first

If the user can't fully answer, estimate and **flag the assumption explicitly** in the output (don't bury it).

### Phase 2 — Choose phase scale

Match scale to feature complexity:

- **Simple feature** (one team, <2 weeks): use **2 phases** — Foundation + Verification
- **Standard feature** (2–4 weeks): use **3 phases** — Foundation + Core Behavior + Integration/Verification
- **Complex feature** (>1 month or multiple teams): use **4 phases** — Foundation + Core + Integration + Polish/Release

State which scale you're using and why before generating the plan. Confirm with the user before continuing.

### Phase 3 — Per-task structure

For every task in every phase, produce:

```
**Task [N]: [Task Name]**
- What: [one sentence]
- Who: [role — engineer, designer, PM, QA, narrative, art]
- Acceptance criteria:
  - [ ] [specific, testable criterion]
  - [ ] [...]
- Verification: [how to confirm — test command, manual check, review step, playtest]
- Dependencies: [prior tasks, or "none"]
- Effort: [S / M / L]
```

Acceptance criteria must be testable. "Looks good" is not an acceptance criterion. "Player can complete the tutorial in under 8 minutes on first attempt" is.

Order tasks within each phase by dependency, then by risk-reduction (highest-risk-first within a tier).

### Phase 4 — Phase gates, risks, open decisions

**Phase gates** — what must be true before moving from one phase to the next:

- After Phase 1: [specific exit condition]
- After Phase 2: [specific exit condition]
- (etc.)

**Risk register** — top 3 risks with mitigations:

1. [risk] — [mitigation]
2. [risk] — [mitigation]
3. [risk] — [mitigation]

**Open decisions** — choices that must be made before or during execution, with owner:

- [decision] — *Owner: [role]*

---

## Output file format

### Design mode

Write to `game-design/sprints/[slug]-sprint-NN.md` (zero-pad NN to 2 digits):

```markdown
# Design Sprint NN — [Working Title]

**Project:** [slug]
**Sprint:** NN
**Window:** [start date] – [end date] ([duration])
**Designer capacity:** [N designers × M hours/week = total hours]
**Goal:** [one sentence]

## Sprint Goal

[Restate goal with one paragraph of context]

## Carryover from last sprint

[Items continuing from previous sprint, or "None"]

## Sprint Backlog

| # | Title | Type | System / Area | Effort | Dependencies | Why this sprint |
|---|---|---|---|---|---|---|
| 1 | [title] | [Author/Review/Decide/Validate/Communicate] | [area] | [S/M/L] | [list] | [reason] |

## Capacity Allocation

- **Total capacity:** [hours]
- **Allocated:** [hours] ([%])
- **Reserve:** [hours] ([%])

## Dropped from scope (deferred to sprint NN+1 or backlog)

- [Item] — [reason for deferral, where it goes]

## Risks

- [Risk 1 — what it threatens, mitigation if any]
- [Risk 2]

## Cross-Team Dependencies

- [Dependency on engineering / narrative / art / external — what's needed and by when]

## Definition of Sprint Done

- [ ] [Specific exit criterion 1, tied to the goal]
- [ ] [Specific exit criterion 2]
- [ ] [Specific exit criterion 3]
```

Confirm: "May I write this to `game-design/sprints/[slug]-sprint-NN.md`?"

### Implementation mode

Write to `game-design/sprints/[slug]-sprint-NN-impl.md` (zero-pad NN; `-impl` suffix distinguishes from design-mode files):

```markdown
# Implementation Sprint NN — [Working Title]

**Project:** [slug]
**Sprint:** NN (implementation)
**Source artifact:** [path to spec/PRD/brief]
**Window:** [start date] – [end date] ([duration])
**Team capacity:** [breakdown by role × hours/week]
**Phase scale:** [Simple / Standard / Complex] — [N phases]
**Goal:** [one sentence]

## Goal

[Restate goal with one paragraph of context]

## Assumptions Flagged

[Any items the user couldn't fully answer in Phase 1, captured here so they don't get forgotten]

## Phase 1: [Phase Name]

**Exit gate:** [specific condition that must be true before Phase 2 starts]

### Task 1: [Name]
- What: [one sentence]
- Who: [role]
- Acceptance criteria:
  - [ ] [criterion]
  - [ ] [criterion]
- Verification: [how to confirm]
- Dependencies: [list, or none]
- Effort: [S/M/L]

### Task 2: [...]

## Phase 2: [Phase Name]

(same structure)

## Phase 3 / 4 (if applicable)

(same structure)

## Risk Register

1. **[Risk]** — Mitigation: [action]
2. **[Risk]** — Mitigation: [action]
3. **[Risk]** — Mitigation: [action]

## Open Decisions

- [Decision needed] — *Owner: [role]* — *Decision deadline: [when]*

## Cross-Team Dependencies

- [Dependency on team / external — what's needed and by when]
```

Confirm: "May I write this to `game-design/sprints/[slug]-sprint-NN-impl.md`?"

## Output metadata to append

After the artifact template, append the **Quality Rating block** from `STANDARD-METADATA.md` (Block 1). Default the rating to `unrated`; the rating gets filled in later when the artifact has been used downstream. This addresses the toolkit-level finding that artifacts produce no quality-feedback signal.

## Quality checks before writing


### Design mode
- [ ] Sprint goal is one outcome-oriented sentence
- [ ] Every backlog item has type, system, effort, dependencies, and a "why this sprint" rationale
- [ ] Allocated hours ≤ 80% of capacity
- [ ] Items dropped from scope are explicitly listed with destination
- [ ] Definition of Sprint Done tracks back to the sprint goal
- [ ] No engineering tasks, story points, or programmer assignments

### Implementation mode
- [ ] Phase scale matches feature complexity (Simple / Standard / Complex)
- [ ] Every task has all 6 fields (What, Who, Acceptance, Verification, Dependencies, Effort)
- [ ] All acceptance criteria are testable (no "looks good"-style criteria)
- [ ] Phase gates are specific exit conditions, not vague "phase 1 complete"
- [ ] Risk register names exactly 3 top risks with mitigations
- [ ] Open decisions each have a named owner and decision deadline
- [ ] Assumptions flagged in Phase 1 are captured in the "Assumptions Flagged" section

## Anti-patterns

### Design mode
- Pad the sprint with "stretch goals" — under-promise, over-deliver beats the reverse
- Allocate 100% of capacity — there is no such thing as a sprint without surprises
- Silently drop items to fit capacity — surface the cuts
- Plan engineering work in design mode — switch to implementation mode if engineering is in scope
- Skip the cross-team dependency section — design rarely lives alone
- Reuse a generic sprint goal — every sprint should have a specific outcome

### Implementation mode
- Use vague acceptance criteria ("feels good," "works as expected") — every criterion must be testable
- Skip Phase 1 (Understand) and jump to tasks — without confirmed goal/team/dependencies, the plan is fiction
- Use the same scale for every feature — match scale to complexity honestly
- Bury assumptions in task descriptions — surface them in the "Assumptions Flagged" section
- Treat phase gates as suggestions — they are exit conditions, not aspirations
- Skip the risk register because "we'll figure it out" — pre-naming risks is half of mitigating them

## Exploratory mode (`--depth`)

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md) — the agent works *with* the caller, not just *for* them. Sprint planning fails most often through capacity-optimism and "stretch goal" creep; `--depth` controls how aggressively the agent resists those.

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

- **fast** — minimal discovery; one `AskUserQuestion` per mode if context is unclear; lighter risk-register stress; produce plan, single review at end
- **normal** (default) — discovery preamble below (mode-specific), refinement loop on capacity allocation and risk register, collaborative final review
- **deep** — everything in normal plus aggressive risk-stress on every Large item on the sprint goal, business-panel lens at synthesis

### Discovery preamble (normal+)

**Design mode** — before generating candidate items, ask via `AskUserQuestion`:

- *What's the sprint the team WANTS to plan vs. the sprint they actually have capacity for? They diverge — surface that gap before scoping.*
- *Which carryover item from last sprint is the team avoiding? Avoidance is a signal — the work is harder than estimated, blocked, or politically loaded.*
- *Is the sprint goal driven by the project's needs or by the team's preferences? If the highest-leverage work is uncomfortable, that's the goal.*
- *What did last sprint over-commit on? Patterns predict this sprint's blind spot.*

**Implementation mode** — before generating phases, ask via `AskUserQuestion`:

- *Which acceptance criterion in the source spec is hardest to make testable? That's where the spec is hiding ambiguity.*
- *What's the team's history of hitting estimates on this kind of work? Be honest about the prior — planning fallacy is universal.*
- *Which task has the most unstated dependencies? Cross-team or third-party dependencies are where sprints go to die.*
- *Of the 3 risks you'll list, which one is the team most uncomfortable acknowledging? Discomfort is the signal.*

### Thinking lenses (normal+)

- `council-kahneman` on capacity — planning fallacy, optimism bias, sunk-cost on pre-existing commitments
- `council-socrates` on dependencies — "we just need X to land" usually has 2 unstated assumptions about timing or quality

### Business-panel lens (deep)

- *Drucker (effectiveness):* "What's the one outcome this sprint must deliver to be worth running? If you can't name it, the sprint is activity, not progress."

### Refinement & final review

After producing the plan, pause: "Of the items below the cut line, which one would the team most regret deferring? Of the items above, which one is the team most likely to descope mid-sprint? Re-examine asymmetric scoping." For implementation mode: "Of the 3 listed risks, which one is the team's biggest blind spot — the one most likely to ship?" Before writing/locking the final output, summarize the goal + the load-bearing item + the top risk, and confirm: "Ready to lock, or revise?"

When logging usage, suffix the log line with `depth=[fast|normal|deep]`.

## After completion

### Design mode
- "If carryover items grew, run `explore-design-idea` (at 'Decided pending review' commitment) on whatever forced the expansion."
- "Document any in-sprint pivots in your project's decision log."

### Implementation mode
- "At each phase gate, verify the exit condition is met before opening the next phase."
- "If a task's acceptance criteria can't be tested, return to the source spec and clarify before continuing."
- "If risks materialize, document the response in your project's decision log."
- "If the implementation reveals the spec needs revision, run `explore-design-idea` (at 'Decided pending review' commitment) rather than silently adjusting tasks."
