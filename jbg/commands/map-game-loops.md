---
description: "Decomposes a game into its behavioral loop structure: Core Loop (2–3 primary verbs the player performs moment-to-moment, per Richard Carrillo's *The Role of a Great Game Designer*), Micro-loops (cyclical sub-verb sequences — Trigger → Action → Result → Evaluation → Return), and Macro-loops (session, progression, and lifecycle wrappers that make the core loop worth returning to). Closes with a Loop Integrity Check testing whether loops connect, return, and reinforce across levels. The complement to `map-game-systems`: systems are the implementation substrate (nouns); loops are the player-behavior pattern over time (verbs + cycles). A team can have a perfect system map and no clarity on its core loop. Use after a GCD exists, alongside or after `map-game-systems`. Every phase requires `ExitPlanMode` approval before work begins. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal). Supports `--phase {core|micro|macro|check|all}` (default: all) and `--scope {product | feature: [name] | flow: [name]}` (default: product). The standalone `--phase check` runs the 7-item integrity check against an existing loop map file — useful as a design-review tool for teams who suspect their loop is decaying. Outputs to `claudedocs/design/[slug]-loops-[scope].md`."
---

# Mapping Game Loops

## Overview

This skill produces a **Loop Map** — a behavioral model of what the player repeatedly does and why they keep doing it. It is the complement to the system map: systems are the *implementation substrate* that loops run on; loops are the *player-behavior pattern* that systems enable.

A Loop Map answers:

- "What does the player do for 30 seconds?" (Micro-loop)
- "What does the player do for 15 minutes?" (Core Loop)
- "What does the player do across a session? Across 10 sessions?" (Macro-loop)

If any of those are unclear, the design has a structural gap this skill is built to expose.

**Core framework:** Carrillo's 2–3 primary verbs as the spine of the core loop. Each verb must be performable by the player (not the game), statable in present tense, and traceable to a GCD pillar.

**Not the same as `map-game-systems`.** Systems are nouns; loops are verbs plus time. A game can have a perfect system map and no clarity on its core loop. Run this skill to find the verbs; run `map-game-systems` to find the implementation structure those verbs require.

## When to use

Activate when the user:

- Has a GCD and needs to name the core loop in 2–3 verbs
- Suspects their loop hierarchy is broken ("players lose interest faster than expected")
- Is proposing a new feature and its loop-level placement is unclear (micro vs. core vs. macro)
- Is preparing for a playtest and needs an observational frame tied to loop levels
- Has a system map already and wants to verify systems have corresponding loop coverage

Do not use for:

- System architecture or dependency ordering → use `map-game-systems`
- Reward formula tuning or numeric balance → out of scope; for conceptual balance review, run `/jbg:council` with `game-designer` + `economy-designer` + `live-ops-designer`
- Business-level growth loops (viral, referral, audience-as-buyer) → use `engagement-flywheel`
- Concept-level work before a GCD exists → use `brainstorm-game-concept` first

## Required input

1. **Project slug** — kebab-case; matches existing GCD if one exists.
2. **Scope** — `--scope {product | feature: [name] | flow: [name]}` (default: `product`).
3. **Phase** — `--phase {core | micro | macro | check | all}` (default: `all`).
4. **GCD location** — read `claudedocs/design/[slug]-concept.md` if it exists. If not, ask whether to run `brainstorm-game-concept` first or to proceed with a verbal premise (flagged in the output as "no GCD reference").
5. **System map (optional)** — if `claudedocs/design/[slug]-system-map.md` exists, read it before Phase 1. Cross-reference systems against loop elements during Phase 4.

## Recommended invoking agents

This skill is **lens-aware** — multiple specialist agents can invoke it from their domain perspective, each emphasizing different aspects of the loop map. The artifact produced is the same; what changes is which questions get asked most insistently and which sections get the most rigor.

- **`game-designer` (default)** — core gameplay perspective. Emphasizes Phase 1 (Core Loop verb identification) and Phase 2 (Micro-loop Return drivers). Asks: "is the moment-to-moment play fun?"
- **`economy-designer`** — reward schedule and micro-loop feeds. Emphasizes Phase 2 (Result and Return steps — what state changes per cycle) and the Reward Schedule Fit integrity check in Phase 4. Asks: "does each iteration produce something at the right cadence and scarcity for sustained motivation?"
- **`live-ops-designer`** — post-launch macro-loop perspective. Emphasizes Phase 3 (Macro-loops — session / progression / lifecycle) and the Loop Decay Risk + Session Exit Criteria integrity checks in Phase 4. Asks: "what brings the player back across sessions, and how does the operational content layer ride on top?" After running `map-game-loops` from this lens, the live-ops-designer typically follows with `design-live-ops` to plan the operational layer.
- **`narrative-designer` / `art-director`** (when present) — narrative and aesthetic implications of loops. Emphasizes Phase 3 arc events (Cook's loops-vs-arcs) and the Player-Fantasy connection in Phase 1.

Multiple agents may run this skill in sequence on the same project, each producing complementary annotations on the loop map. The output file is updated in place across runs (similar to OST persistent-tree mode), with each run's lens noted in a `## Lens Notes` section at the top.

For the library-wide pattern this exemplifies, see `COMMAND_DESIGN_PATTERN.md`: **skills produce artifacts; agents bring perspectives**. A single skill can be invoked from multiple agent lenses.

## Methodology

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md). The agent works *with* the caller, not just *for* them.

**Loop vocabulary:**

- **Core Loop** — 2–3 primary verbs. The thing the player is always, fundamentally doing.
- **Micro-loop** — the cyclical sequence within a single core verb. 5-step structure: Trigger → Action → Result → Evaluation → Return.
- **Macro-loop** — session, progression, and lifecycle wrappers. What drives the player back after the core loop ends.

**Arc acknowledgment** (Daniel Cook, *Loops and Arcs*): narrative-heavy or episodic games may have completion-arc moments that break the cycle at the macro level. These are documented alongside macro-loops as "arc events" — they are not loops, but they affect macro-loop return motivation.

**Verb test (mandatory at all depth levels):** for each proposed core verb, apply all three:

1. Player performs it (not the game)
2. Statable in present tense ("[Player] does X")
3. Removing it breaks at least one GCD pillar

Verbs that fail are reclassified — if they belong to the micro level, note that. If they are system-level nouns disguised as verbs ("crafting"), push back explicitly until the player action is named.

**Thinking lenses (normal+):**

- `council-feynman` fires in Phase 1 to strip "fun" claims down to specific player verbs
- `council-socrates` fires before locking any phase output, especially Return drivers in Phase 2
- `council-kahneman` fires in Phase 1 discovery preamble — teams overestimate loop clarity
- `council-meadows` fires in Phase 3 (micro-to-macro feed analysis) and Phase 4 (Upward Feed integrity check)

**Business-panel lenses (deep mode):**

- Phase 1 *(Christensen, JTBD):* "What job is the player hiring this core verb to do — progress, express, compete, connect, escape, escape from boredom? If two verbs serve the same job, one is probably redundant at the core level."
- Phase 3 *(Meadows, systems):* "In the session macro-loop, is the feedback reinforcing (the more you play, the more you want to play) or balancing (natural equilibrium that caps engagement)? Which is intentional? Reinforcing loops without a balancing counterpart produce burnout; balancing loops without a reinforcing core produce stagnation."

**References:**

- **Richard Carrillo** (*The Role of a Great Game Designer*) — 2–3 core verbs, the primary spine
- **Daniel Cook** ("Loops and Arcs") — the arc/loop distinction; cited for narrative/episodic games
- **Raph Koster** (*A Theory of Fun*) — fun as the act of mastering a pattern; connects to micro-loop structure (the return driver is the unmastered pattern)
- **Jesse Schell** (*The Art of Game Design*) — the "lens of the loop" framing
- **Amy Jo Kim** — social game loops and player journeys; relevant for party/social games
- **Donella Meadows** — feedback loops as systems; reinforcing vs. balancing distinction at the macro level
- **Richard Bartle** (player types) — used in the Macro-loop phase as a coverage check for player-type diversity (Achievers / Explorers / Socializers / Killers)

## Agent consultation protocol (Pattern B)

The existing `## Recommended invoking agents` section above documents Pattern A (lens invocation). For deep cross-domain runs — especially `--phase all` covering core + micro + macro + integrity check — Pattern B orchestrates the multi-agent consult formally. Per [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns).

### Default roster (decision-makers)

| Agent | Decision owned | Phase position |
|---|---|---|
| `game-designer` | Core Loop verbs, Micro-loops per verb, primary author | Phases core + micro |
| `live-ops-designer` | Macro-loops (session/progression/lifecycle), Loop Decay Risk integrity | Phase macro + check |
| `economy-designer` | Reward Schedule Fit integrity, micro-loop reward feeds | Micro + check |

### Context-derived candidates (proposed per-call, caller approves)

| Agent | When to include |
|---|---|
| `ux-designer` | Return Path / Session Exit integrity for `--scope flow:` runs |
| `editorial-director` | When narrative arcs intersect with macro-loops (Cook's loops-vs-arcs) |
| `head-of-product` | When Pillar Coverage involves commercial-promise framing |
| `art-director` | When aesthetic implications of loops are in scope |

### Dispatch

Parallel by phase. `--phase core` and `--phase micro` typically run game-designer solo (lens-only is common — Pattern A from the section above). `--phase macro` and `--phase check` invoke live-ops-designer + economy-designer alongside game-designer in parallel. `--phase all` runs the full Default roster across phases, sequentially across phases, parallel within.

### Cost note

Default roster: 3 dispatches when all phases active; 1 (game-designer solo) for Pattern A lens-only runs. Default + all context-derived: 7. Below the >10 confirmation gate. `--depth fast` suppresses Pattern B (Pattern A lens-only is the default fast-mode shape).

### Workflow gates added by this protocol

1. **Roster confirmation gate** — fires after the existing input confirmation and before agent dispatch. Mandatory `AskUserQuestion` proposing Default roster + context-derived adds (e.g., `ux-designer` for `flow:` scope), dispatch shape, and the skip-orchestration option (always offered — Pattern A lens-only is a common skip).
2. **Open Question batching gate** — fires between agent return and the integrity check synthesis. Mandatory `AskUserQuestion` if any agent surfaced Open Questions per the [Agent-Return Contract](../../COMMAND_DESIGN_PATTERN.md#agent-return-contract-the-no-assumptions-rule).
3. **Plan Gate inheritance** — every dispatched agent operates under the Plan Gate Protocol defined above. The orchestrating skill either wraps the dispatch inside an already-approved plan (covering dispatch shape and what each agent will produce), or each dispatched agent runs its own Plan Gate before producing artifact-level work.
4. **Output requirements** — the loop-map output adds (alongside the existing `## Lens Notes` section per Pattern A):
   - `## Contributing Agents` — which agents contributed per phase, what each emphasized (extends `## Lens Notes` for Pattern B runs)
   - `## Points of Disagreement` (when surfaced) — common location: economy-designer vs game-designer on whether the Reward Schedule Fit is "tuning later" vs "structurally broken at the loop level."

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

Copy this checklist and update as you progress:

```
Loop Map Progress for [slug] / scope: [scope]:
- [ ] Slug, scope, depth, phase confirmed
- [ ] GCD read (or premise captured inline, flagged)
- [ ] System map read if available
- [ ] Phase 1: Core Loop
- [ ] Phase 2: Micro-loops
- [ ] Phase 3: Macro-loops
- [ ] Phase 4: Loop Integrity Check
- [ ] Final collaborative review
- [ ] File written
```

Pass `--phase {core|micro|macro|check|all}` in `$ARGUMENTS` (default: `all`). Each phase can also run standalone — `--phase check` is especially useful for design review against an existing loop map file.

### Phase 1 — Core Loop

**Objective:** Name 2–3 primary verbs with no hedging. Produce the spine of the loop map.

**Plan must cover:**
- GCD pillars and player-fantasy elements that each candidate verb must trace to
- Whether the verbs being mapped are aspired vs. the verbs the player actually performs in session 1
- The verb test (player-performs / present-tense / removing-breaks-pillar) and how it will be applied
- Existing system map (if present) and how systems will be cross-referenced
- **Default lens:** `council-feynman` — "Strip each verb to its simplest statement. Is 'builds' hiding three verbs (places, combines, optimizes) or one?"

**Discovery preamble (normal+) via `AskUserQuestion`:**

1. *"If your game had only three buttons — one verb per button — what would they be? Name them before explaining them."*
2. *"Which of those verbs does the player perform in the first 60 seconds of a session? If the answer is 'none yet — there's a tutorial first,' you have just described an aspired loop, not the actual one."*
3. *"What does the player have at the end of one cycle that they did not have at the start? If the answer is 'just the experience of having played,' there is no return driver yet."*
4. *"If you removed one of these verbs, which GCD pillar would collapse? Any verb that cannot be traced to a pillar is either decorative or a micro-loop activity."*
5. *"What is the version of the core loop you are tempted to describe because it sounds impressive, versus the version the player will actually perform in the first session? Which one are we mapping?"*

**Work (after approval):** Apply the verb test (mandatory at all depth levels) to each candidate verb. Apply thinking lenses:

- `council-feynman`: strip each verb to its simplest statement. "Builds" is often hiding "places, combines, optimizes" — are those three verbs or one?
- `council-kahneman`: teams anchor on the verbs they wanted to build, not the verbs the player will actually perform. Surface the gap.

**Business-panel lens (deep):** Christensen JTBD on each verb (see Methodology).

**Phase 1 output:** Named core loop (2–3 verbs). For each verb: present-tense statement, GCD pillar trace, player fantasy element served, verb test result (Pass / Partial — partial passes are documented but not blocking).

**Refinement (normal+):** *"If a player read this list and had never seen the game, would they know what they would be doing? If not, the verbs are too abstract — name the more specific version."*

### Phase 2 — Micro-loops

**Objective:** For each core verb, produce a 5-step cyclical decomposition. Find the return driver or flag its absence.

**Plan must cover:**
- The core verbs locked in Phase 1 and which will get a 5-step decomposition
- Trigger sources to consider (player decision / world event / timer / resource state)
- How Return drivers will be classified (Driven / Intrinsic / Absent)
- Whether the system map will be cross-referenced for the Result step
- **Default lens:** `council-socrates` on the Return step — "What is actually pulling the player back to this verb? Is it the system, or is the team assuming the player will self-motivate?"

**Discovery preamble (normal+) via `AskUserQuestion`:**

1. *"For each core verb: what triggers one cycle? Is the trigger a player decision, a world event, a timer, or a resource state?"*
2. *"After the player acts, what changes — and how fast do they see it? The gap between action and visible result is where micro-loops break."*
3. *"What question does the player ask themselves after one cycle? 'Did that work?' / 'What comes next?' / 'Can I do better?' — the question reveals the return driver."*
4. *"Is there a cycle the player can terminate early — and if so, what decides when they stop? If nothing decides, you have a procedure, not a loop."*

**Work (after approval):** Decomposition structure (per core verb — apply uniformly, do not substitute genre archetypes):

```
[Verb] Micro-loop:
  Trigger:     [what initiates this cycle]
  Action:      [what the player does — the verb]
  Result:      [immediate visible state change]
  Evaluation:  [what the player assesses — the "did that work?" moment]
  Return:      [what drives re-entry — unresolved state, new resource, curiosity gap]
```

The **Return step is the structural requirement**. If it is empty or reads "nothing — the player just plays again," the micro-loop has no cyclical driver. Flag this explicitly: it does not mean the game is broken, but it means player engagement depends entirely on intrinsic motivation for that verb, with no mechanical reinforcement.

**Rigor ceiling:** one decomposition pass per core verb. 5–10 bullets total per verb, not a full system spec. The goal is to find broken feedback, not to spec interactions.

**Thinking lenses (normal+):**

- `council-socrates` on the Return step: *"What is actually pulling the player back to this verb? Is it the system, or is the team assuming the player will self-motivate?"*
- `council-meadows` on Result: *"Which systems produce the visible state change? If the result feeds multiple systems, name which ones — this is where micro-loops interact with the system map."*

**Refinement loop (normal+):** After each micro-loop decomposition, ask: *"Where does the player get bored with this verb? The answer is usually in the Evaluation step — if evaluation never produces surprise, the loop decays."*

**Phase 2 output:** One 5-step decomposition per core verb. Return drivers labeled **Driven** (mechanical return) / **Intrinsic** (player self-motivates — flag for watch) / **Absent** (no driver identified — flag explicitly). Any micro-loop with no return driver receives a "Loop Fragility" flag.

### Phase 3 — Macro-loops

**Objective:** Document the session, progression, and lifecycle wrappers. Identify where macro-loops connect to the core loop. Flag the boundary with `engagement-flywheel`.

**Plan must cover:**
- Session shape vs. progression vs. lifecycle — which level the caller has clarity on and which is fuzziest
- Whether the game is narrative/episodic (arc events required) or open-ended
- For party / social games: solo-player version vs. social-best version
- Bartle player-type coverage as the progression check
- Boundary with `engagement-flywheel` (social/viral mechanics are business-level)
- **Default lens:** `council-meadows` — "What in the core loop produces the session's escalating tension? If nothing feeds the session shape, the macro-loop is decorative."

**Discovery preamble (normal+) via `AskUserQuestion`:**

1. *"What triggers a session to end — from the player's perspective? Is it a designed signal, a time limit, a completion event, or player fatigue? If the answer is 'player fatigue,' you have no exit criteria."*
2. *"What does the player have after a session that they did not have before — that makes the next session different? If the answer is 'nothing,' the progression macro-loop is absent."*
3. *"After 5 sessions, does the player experience the core loop differently than they did in session 1? If yes, what changed and what drove the change? If no, what is motivating sessions 2 through 5?"*
4. *"Is there a designed end state for this game — a point at which the player has 'completed' their relationship with it — or is indefinite retention the goal? Both are valid; neither should be unstated."*

**Work (after approval):** Three macro-loop levels:

**Session macro-loop** — covers one play session end-to-end. What does the player do to enter? How does the session escalate? What is the session's designed resolution (win state, story beat, natural stopping point)? What leaves the player wanting to play again? *For party games:* map the host journey and the guest journey separately if they diverge — they almost always do.

**Progression macro-loop** — covers how the player changes across sessions. XP, unlocks, skill development, narrative progression, social bonds. What drives the return on Day 2? Day 7? Bartle's player-type taxonomy becomes a coverage check here: does the progression macro-loop serve **Achievers** (tracks progress), **Explorers** (unlocks discovery), **Socializers** (deepens relationships), and **Killers** (sharpens competition) in proportion to the GCD audience?

**Lifecycle macro-loop (or arc)** — covers the designed player journey from first session to retirement. Is there a completion event (Cook's "arc") that ends the cycle? If so, document it. Is the lifecycle open-ended? If so, what sustains engagement past the point of content exhaustion?

**Social loop note (party / social games):** if a gameplay mechanic brings players together within a session in a way that increases future sessions (inviting friends, streaming, shared stories), document it here as a gameplay loop element. Add the explicit note: *"The growth coefficient this social moment enables is a business-level concern in `engagement-flywheel --phase 2`, not a gameplay design concern. Document both separately."*

**Thinking lenses (normal+):**

- `council-meadows` on the core-to-session connection: *"What in the core loop produces the session's escalating tension? If nothing in the core loop feeds the session shape, the macro-loop is decorative."*

**Business-panel lens (deep):** Meadows on session-level feedback shape (see Methodology).

**Arc check (mandatory if narrative/episodic):** *"Is there a completion moment at any macro level that is one-directional — a boss defeated, a story finished, a mastery achieved — that the player cannot 'undo' and return to? If yes, document it as an arc event alongside the macro-loop it interrupts."*

**Refinement loop (normal+):** *"Where does the macro-loop depend on content that has not been designed yet? Flag those as open dependencies — they are a design risk if production scope is tight."*

**Phase 3 output:** Three-level macro-loop description (session / progression / lifecycle), social loop note if applicable, arc events documented separately, Bartle coverage check for progression.

### Phase 4 — Loop Integrity Check

**Objective:** Test whether the loop hierarchy actually works as a connected system. Produce a prioritized findings list.

**Plan must cover:**
- Standalone vs. inline use: if `--phase check`, the prior loop map file at `claudedocs/design/[slug]-loops-[scope].md` is the input
- The seven integrity checks (Return Path / Upward Feed / Reward Schedule Fit / Session Exit Criteria / Loop Decay Risk / Pillar Coverage / Progress Changes Play) and their order
- The invert-reasoning frame: "What would have to be true for this loop structure to fail structurally?"
- Priority classification scheme (Structural / Risk / Watch)
- **Default lens:** `council-socrates` on every Structural finding — "What would have to be true for this finding to be wrong? Is there a design intent we missed?"

**Standalone use:** when invoked as `--phase check` and a prior output exists at `claudedocs/design/[slug]-loops-[scope].md`, read that file before running. This makes Phase 4 useful as a recurring design-review tool for teams who suspect their loop has decayed mid-production.

**Invert-reasoning invocation (all depth levels):** before running the seven checks, ask: *"What would have to be true for this loop structure to fail — not at the micro level, but structurally? What is the load-bearing assumption the whole hierarchy rests on?"* This frames the check as adversarial diagnosis, not rubber-stamping.

**Work (after approval):** Seven integrity checks:

1. **Return Path** — Does each micro-loop's Return step produce a state that drives re-entry into that verb? Label each: **Driven** (mechanical return) / **Intrinsic** (player self-motivates) / **Absent** (no driver identified). *Absent* is a finding; *Intrinsic* is a flag worth watching.

2. **Upward Feed** — Does each micro-loop produce something the core loop consumes? Does the core loop produce something the session macro-loop consumes? Trace the chain. Breaks are structural disconnects — label the break point and describe what is missing.

3. **Reward Schedule Fit** — Does the reward type at each level match the intended player state? Core verbs typically benefit from variable-ratio or discovery-driven rewards; progression macro-loops typically benefit from predictable milestone rewards. Mismatches are findings, not blockers — document and recommend review.

4. **Session Exit Criteria** — Is there a designed signal telling the player a session has ended? "Player gets tired" is not a criterion. For party games, the exit criterion is often social (the host closes the app) — name who initiates it and what signals it.

5. **Loop Decay Risk** — If the player performs only the core loop for 2× the intended session count without a macro-loop returning, what happens to motivation? Name the decay mechanism. If the answer is "nothing changes," the core loop is isolated from its progression context.

6. **Pillar Coverage** — For each GCD pillar: does at least one loop element correspond to it? For each loop element: can it be traced to a pillar? Orphaned loop elements are scope creep candidates; pillars with no loop coverage are aspirational but undesigned.

7. **Progress Changes Play** — Name one decision a player makes differently because of the last round, and one because of the last session. If progression is cosmetic, say so and name what brings players back instead (new content, the people in the room, the host starting another game). Cosmetic progression is a valid choice for a party game; leaving it unstated is the finding.

**Priority classification per finding:**

- **Structural** — breaks the loop at the connection point; requires design attention before playtest
- **Risk** — loop will work but may decay or underperform; plan to observe in playtest
- **Watch** — single concern, may not generalize; note for future review

**Thinking lenses (normal+):**

- `council-socrates` on every Structural finding: *"What would have to be true for this finding to be wrong? Is there a design intent we missed?"*
- `council-kahneman`: teams often argue against Structural findings because they disrupt investment. Surface the argument before the caller makes it: *"This finding may be uncomfortable because [system] was already designed. The question is whether the loop structure supports it, not whether the system is well-designed."*

**Refinement loop (normal+):** *"Of the Structural findings, which one is the team most likely to deprioritize because it feels hard to fix? That is the one to address first."*

**Phase 4 output:** Seven-check findings table. Each finding has: check name / loop level / description / priority / recommended response.

### Final collaborative review (normal+)

Before writing the output file, summarize the load-bearing claims: core verbs, key return drivers, macro-loop connections, and any Structural integrity findings. Ask:

> "Which of these feels most uncertain? Which feels most likely to change once the game is playable?"

Then confirm: *"Ready to lock this, or revise?"*

When logging usage, suffix the log line with `depth=[fast|normal|deep] phase=[N|all] scope=[product|feature:X|flow:Y]`.

## Output file format

Write to `claudedocs/design/[slug]-loops-[scope].md` (where `[scope]` is `product`, `feature-[name]`, or `flow-[name]`).

Confirm before writing: *"May I write this to `claudedocs/design/[slug]-loops-[scope].md`?"*

````markdown
# [Working Title] — Loop Map

**Slug:** [slug]
**Scope:** [product / feature: [name] / flow: [name]]
**GCD reference:** claudedocs/design/[slug]-concept.md
**System map reference:** claudedocs/design/[slug]-system-map.md (or: none)
**Last Updated:** [YYYY-MM-DD]
**Depth:** [fast | normal | deep]

---

## Core Loop

*The 2–3 primary verbs the player performs moment-to-moment.*

| Verb | Pillar | Player Fantasy | Verb Test |
|---|---|---|---|
| [Player verb 1] | [GCD pillar] | [fantasy element] | Pass / Partial |
| [Player verb 2] | [GCD pillar] | [fantasy element] | Pass / Partial |
| [Player verb 3 (if present)] | [GCD pillar] | [fantasy element] | Pass / Partial |

**Core loop summary:** [One sentence. *"The player [verb 1], [verb 2], and [verb 3] in a cycle that produces [return driver]."*]

---

## Micro-loops

*Cyclical decomposition of each core verb.*

### [Verb 1]

| Step | Description |
|---|---|
| Trigger | [what initiates the cycle] |
| Action | [what the player does] |
| Result | [immediate visible state change] |
| Evaluation | [what the player assesses] |
| Return | [what drives re-entry] |

**Return driver status:** Driven / Intrinsic / Absent
**Loop Fragility flag:** [If Absent or Intrinsic — describe the risk; otherwise: None]

### [Verb 2]

[Same structure]

---

## Macro-loops

### Session macro-loop

*One play session end-to-end.*

- **Entry:** [how a session begins]
- **Escalation:** [how the session builds]
- **Resolution:** [designed exit event or natural stopping point]
- **Re-entry driver:** [what leaves the player wanting another session]
- **Exit criteria:** [what signals the session is over, from the player's perspective]
- **Party / social note:** [if applicable — host vs. guest journey divergence, social ignition moment]

### Progression macro-loop

*How the player changes across sessions.*

- **Session 1 → Session 2 delta:** [what changes]
- **D7 motivation:** [what drives return after one week]
- **Bartle coverage:** Achievers [Y/N] / Explorers [Y/N] / Socializers [Y/N] / Killers [Y/N]
- **Gaps in coverage:** [player types the progression does not serve — note if intentional]

### Lifecycle macro-loop

*The designed player arc from first session to retirement.*

- **End state:** [designed completion point, or open-ended retention goal]
- **Content dependency:** [loop elements that require volume of content to sustain]
- **Arc events:** [one-directional completion moments that interrupt the lifecycle loop, or: None]
- **Flywheel boundary:** [social or viral mechanics better analyzed in `engagement-flywheel`]

---

## Loop Hierarchy Diagram

```mermaid
graph TD
    subgraph Macro
        S[Session: Entry → Escalation → Resolution]
        P[Progression: D1 → D7 → D30]
    end
    subgraph Core
        V1[Verb 1]
        V2[Verb 2]
    end
    subgraph Micro
        V1M[V1: Trigger → Act → Result → Eval → Return]
        V2M[V2: Trigger → Act → Result → Eval → Return]
    end

    V1M -->|feeds| V1
    V2M -->|feeds| V2
    V1 -->|produces| S
    V2 -->|produces| S
    S -->|resets into| P
```

---

## Loop Integrity Check

| Check | Level | Finding | Priority | Recommended Response |
|---|---|---|---|---|
| Return Path | Micro: [Verb 1] | [finding] | Structural / Risk / Watch | [action] |
| Upward Feed | Core → Session | [finding] | [priority] | [action] |
| Reward Schedule Fit | Core / Macro | [finding] | [priority] | [action] |
| Session Exit Criteria | Session | [finding] | [priority] | [action] |
| Loop Decay Risk | Core | [finding] | [priority] | [action] |
| Pillar Coverage | All levels | [finding] | [priority] | [action] |
| Progress Changes Play | Core / Progression | [finding] | [priority] | [action] |

**Structural findings count:** [N]
**Risk findings count:** [N]
**Watch findings count:** [N]

---

## Open Questions

- [Questions the team could not answer during this session]

---

## Arc Events (if any)

- [One-directional completion moments documented separately from loops]
````

## Output metadata to append

After the artifact template, append the **Quality Rating block** from `STANDARD-METADATA.md` (Block 1). Default the rating to `unrated`.

## Quality checks before writing

- [ ] Core loop names 2–3 verbs, each passing the verb test (or partial pass documented)
- [ ] Every core verb traces to a GCD pillar
- [ ] Every micro-loop has a Return step labeled Driven / Intrinsic (flagged) / Absent (flagged)
- [ ] Macro-loop has all three levels (session / progression / lifecycle); missing levels noted as "not yet designed"
- [ ] Mermaid diagram is syntactically valid and shows all three loop levels with feed arrows
- [ ] Integrity check covers all seven items with priority classifications
- [ ] Flywheel boundary noted if social loops are present
- [ ] Arc events documented separately from loops (if any)
- [ ] No system specs, formulas, or numeric values

## Anti-patterns

Do not:

- Name more than 3 core verbs without a documented rationale for the exception
- Accept "the crafting loop" (a system noun) as a verb — push back until the player action is named
- Describe a session macro-loop that depends on other players to *function* without also describing the solo-player version (party games can require others for the *best* version, not for the loop to work at all)
- Treat tutorial as pre-loop — it must be the core loop with training wheels, or flag the gap explicitly
- Produce loop elements that cannot be traced to a GCD pillar (orphaned scope)
- Conflate social / viral growth mechanics with gameplay loops — name the boundary and route to `engagement-flywheel`
- Design systems inside this skill — only map the loops
- Accept "player fatigue" as a session exit criterion
- Make the verb test optional at any depth level — it is the intellectual backbone of Phase 1
- Use genre archetype templates ("combat sub-loop," "economy sub-loop") — apply the uniform 5-step decomposition (Trigger → Action → Result → Evaluation → Return) to every verb regardless of genre

## Exploratory mode (`--depth`)

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md). The agent works *with* the caller, not just *for* them.

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

- **fast** — minimal discovery preambles (one `AskUserQuestion` per phase only if a critical input is missing); verb test still mandatory; integrity check runs all seven items; produce map, single review at end
- **normal** (default) — full discovery preambles per phase, refinement loops between phases, collaborative final review
- **deep** — everything in normal plus business-panel-lens prompts (Christensen in Phase 1, Meadows in Phase 3), aggressive Return-driver stress testing in Phase 2, mandatory explicit invocation of all relevant thinking lenses

## After completion

Recommend handoffs based on what was found:

- *"The loop map is now the observational frame for your next playtest. Run `analyze-playtest` afterward and use loop levels as the grouping dimension for findings — which micro-loop produced the friction, which macro-loop produced the drop-off."*

- *"Structural integrity findings need design resolution before they become playtest variables. Refine the affected loop element via `map-game-loops --phase {core|micro|macro}` or capture the resolution in the GCD via `brainstorm-game-concept` (refine specific section)."*

- *"If the session or progression macro-loop implies social / viral dynamics, the business-level growth analysis belongs in `engagement-flywheel --phase 2`. Run it after this loop map is locked."*

- *"The loop map surfaces which systems each loop level requires. If a system map does not yet exist, run `map-game-systems` — cross-reference the two outputs to verify system coverage."*

- *"Once loop structure is locked, conceptual reward schedule fit can be audited more rigorously. Run `/jbg:council` with `game-designer` + `economy-designer` + `live-ops-designer` to assess motivation balance, player type coverage, and degenerate strategy risks against this loop structure."*

- *"If a macro-level concern surfaced (loop decay risk, missing exit criteria, content dependency), document the resolving design decision in your project's decision log so the rationale is preserved for future review."*
