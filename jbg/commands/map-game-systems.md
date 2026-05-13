---
description: "Decomposes a game concept into a system map showing pillar systems, supporting systems, their dependencies, and a recommended design order with risk flags. Use after a Game Concept Document exists, or when the user asks to map design dependencies, identify what to design first, or break a concept into systems. Outputs a markdown file with a Mermaid dependency diagram and prioritized design queue to game-design/system-maps/[slug]-system-map.md. Every phase requires `ExitPlanMode` approval before work begins. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal)."
---

# Mapping Game Systems

## Overview

This skill produces a **System Map** — a structured decomposition of a game concept into named systems, their dependencies, and a recommended design order. The output is a planning artifact for the design team: it tells the PM which briefs to write first and surfaces dependency risks before they cost work.

A System Map is downstream of the Game Concept Document and upstream of individual Design Briefs.

## When to use

Activate when the user:

- Has a GCD (or premise) and asks "what do I design first?"
- Says "map the systems," "what's the dependency order," "decompose this"
- Wants to understand how parts of the game relate before specifying them

Do not use for:

- Building the systems themselves → out of scope for this toolkit's first pass; handle in your project's downstream design docs
- Concept-level work → use `brainstorm-game-concept`
- Engineering architecture, class diagrams, or data schemas → out of scope for this skill set

## Required input

1. **Project slug** — must match an existing GCD if one exists. If no GCD exists, recommend a slug from the working title and confirm.
2. **GCD location check** — read `game-design/concepts/[slug]-concept.md` if it exists. If not, ask the user to either run `brainstorm-game-concept` first, or provide a quick verbal premise inline.

## Recommended invoking agents (Pattern A)

This skill is **lens-aware** — multiple specialist agents can invoke it from their domain perspective, each emphasizing different aspects of the system map. Sibling to `map-game-loops` (which has the same pattern). The artifact produced is the same; what changes is which questions get asked most insistently and which sections get the most rigor.

- `game-designer` (default) — primary lens. System decomposition, dependencies, design order from gameplay perspective.
- `creative-director` — pillar-fit lens; emphasizes which systems serve which pillars and which systems are pillar-orphans
- `technical-director` — dependency-integrity lens; emphasizes implementation dependencies, technical risk in design order, architecture-fit per system
- `economy-designer` — economy-systems-emphasis lens (when economy is dominant in scope)
- `editorial-director` — narrative-systems-emphasis lens (when narrative is dominant)

For a quick lens-only run (no orchestration), use the **skip orchestration** option at the roster confirmation gate of the Pattern B protocol below.

## Agent consultation protocol (Pattern B)

This skill produces a system decomposition that benefits from parallel input across game-design, technical, and creative authority. Per [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns), it orchestrates a consult when run at `--depth normal` or `--depth deep`.

### Default roster (decision-makers)

| Agent | Decision owned | Section |
|---|---|---|
| `game-designer` | System decomposition, supporting systems, design order | Throughout; primary author |
| `technical-director` | Implementation dependencies, technical risk in design order | Dependency graph + design order |
| `creative-director` | Pillar alignment review on pillar systems | Pillar systems section |

### Context-derived candidates (proposed per-call, caller approves)

| Agent | When to include |
|---|---|
| `economy-designer` | When economy systems are prominent |
| `ux-designer` | When UI/UX systems are prominent |
| `art-director` | When visual systems are prominent |
| `audio-director` | When audio systems are prominent |
| `editorial-director` | When narrative systems are prominent |
| `live-ops-designer` | When live-service systems are in play |
| `producer` | When schedule-risk lens on design order is critical |

### Dispatch

Parallel default. game-designer leads decomposition; technical-director adds dependency-integrity layer; creative-director reviews pillar alignment. Caller can override at the roster confirmation gate.

### Cost note

Default roster: 3 dispatches. Default + all context-derived: 10 (at the >10 gate boundary if all selected). `--depth fast` suppresses Pattern B (skip-orchestration default — single-lens game-designer run is the typical fast-mode shape).

### Workflow gates added by this protocol

1. **Roster confirmation gate** — fires after the existing GCD-location check and before decomposition. Mandatory `AskUserQuestion` proposing Default roster + any context-derived adds (matched to systems mentioned in the GCD), dispatch shape, and the skip-orchestration option (always offered).
2. **Open Question batching gate** — fires between agent return and dependency-graph synthesis. Mandatory `AskUserQuestion` if any agent surfaced Open Questions per the [Agent-Return Contract](../../COMMAND_DESIGN_PATTERN.md#agent-return-contract-the-no-assumptions-rule).
3. **Plan Gate inheritance** — every dispatched agent operates under the Plan Gate Protocol defined above. The orchestrating skill either wraps the dispatch inside an already-approved plan (covering dispatch shape and what each agent will produce), or each dispatched agent runs its own Plan Gate before producing artifact-level work.
4. **Output requirements** — the system map includes:
   - `## Contributing Agents` — which agents contributed, what each emphasized
   - `## Points of Disagreement` (when surfaced) — common location: technical-director vs game-designer on whether a "supporting system" is actually a critical foundation that must be designed earlier in the order.

## Workflow

Copy this checklist and update as you progress:

```
System Map Progress for [slug]:
- [ ] Slug confirmed and GCD located (or premise captured inline)
- [ ] Pillar systems extracted
- [ ] Supporting systems identified
- [ ] Dependencies mapped
- [ ] Risk flags assigned
- [ ] Design order proposed
- [ ] File written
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

### Phase 1: System Decomposition

**Objective:** Locate or capture the concept, extract pillar systems from the GCD, and identify the supporting systems that serve them.

**Plan must cover:**
- Whether the GCD exists at `game-design/concepts/[slug]-concept.md` or premise is captured inline
- Pillar list source and whether the caller wants to confirm/edit before extraction
- Cap on supporting systems (default ~10–12) and which cross-cutting systems (save / UI / audio / settings / accessibility) are in-scope
- Any "supporting systems" the caller suspects might actually be hidden pillars
- **Default lens:** `council-feynman` on pillar definitions — "Strip 'this is a pillar' down to the player-fantasy element it serves. If the link is decorative, it's not a pillar."

**Work (after approval):**

*Locate or capture the concept.* If `game-design/concepts/[slug]-concept.md` exists: read it, extract the Pillars section, and confirm the pillar list with the user.

If not: ask "Do you want to run `brainstorm-game-concept` first, or proceed with a quick verbal premise?" If proceeding inline: capture premise + 3–5 pillar names in 2 minutes of dialogue. Flag in the output that no GCD reference exists.

*Extract pillar systems.* Pillar systems come directly from the GCD's Section 4 (Core System Pillars). They are non-negotiable — the game cannot exist without them.

For each pillar, capture:

- **Name** (matches GCD)
- **One-line description**
- **Player Fantasy element it serves**

*Identify supporting systems.* Supporting systems exist to serve pillars. Examples: a save system supports persistence; a UI system supports every other system; a tutorial supports onboarding into pillars.

Ask the user:
1. "For each pillar, what supporting systems does it require?"
2. "Are there cross-cutting systems — save, UI, audio cueing, settings, accessibility?"

For each supporting system, capture:

- **Name**
- **Which pillar(s) it serves**
- **One-line purpose**

Cap supporting systems at ~10–12 for the first pass. More can be added later.

**Refinement (normal+):** "Of these supporting systems, is any one actually a hidden pillar the GCD didn't name? Is any pillar actually decorative if you strip its fantasy claim?"

---

### Phase 2: Dependencies & Risk

**Objective:** Map the dependency graph between systems (surfacing circular dependencies) and assign risk flags to each system.

**Plan must cover:**
- Critical inputs from Phase 1: locked pillar + supporting-system list
- How dependencies will be captured (directed `A → B` claims, source of truth)
- Risk-flag rubric (Low / Medium / High) and the inheritance rules (pillar referenced by 3+ supporting → Medium; pillar in differentiator sentence → Medium; "novel" → High)
- How to handle circular dependencies (which system gets provisional design, which gets revisited)
- **Default lens:** `council-meadows` — "Dependencies are a system map. Where does System A's failure cascade into B and C? Those cascades sharpen the risk flags."

**Work (after approval):**

*Map dependencies.* For each system (pillar and supporting), ask:

- "What other systems must exist before this one can be designed?"

Capture as a directed graph: `System A → depends on → System B`.

**Watch for circular dependencies.** If A depends on B and B depends on A, surface it explicitly: "These two systems are circular. One needs to be designed with provisional assumptions about the other, then revisited."

*Assign risk flags.* For each system, ask the user to flag risk:

- **Low** — well-understood pattern, similar to systems in reference games
- **Medium** — has some novel aspects, requires playtesting to validate
- **High** — central to differentiation, no clear reference, likely to require multiple design iterations

If the user is unsure, propose a flag based on:

- Pillars referenced by 3+ supporting systems → at least Medium
- Pillars named in the GCD's differentiator sentence → at least Medium
- Anything the user described as "novel" or "first of its kind" → High

**Refinement (normal+):** "Of the Low-risk flags, which one might be hiding novelty? Of the High-risk flags, which one might be over-flagged because the team's anxious rather than because the system is genuinely novel?"

---

### Phase 3: Design Order & Output

**Objective:** Order the systems topologically + risk-weighted + pillar-first, confirm the order with the user, and write the system map file.

**Plan must cover:**
- Ordering rules (topological → risk-weighted → pillar-first) and any caller exceptions
- Critical inputs from Phase 2: dependency graph + risk flags
- Output path: `game-design/system-maps/[slug]-system-map.md`
- Whether circular-dependency resolutions are documented in-line or as open questions
- **Default lens:** `council-rams` on ordering tradeoffs — "If we could only design 3 systems before a milestone playtest, which 3 — and what does that tell us about the order?"

**Work (after approval):**

*Propose design order.* Order systems by:

1. **Topological** — dependencies first
2. **Risk-weighted** — within a tier, design High-risk systems first to fail fast
3. **Pillar-first** — never design a supporting system before its pillar

Present the proposed order to the user. Confirm before writing.

*Write the system map* to `game-design/system-maps/[slug]-system-map.md` per the Output file format below.

**Final review (normal+):** Summarize the design order + which pillar carries the most differentiation risk, and confirm: "Ready to lock, or revise?"

## Output file format

Write to `game-design/system-maps/[slug]-system-map.md`:

````markdown
# [Working Title] — System Map

**Slug:** [slug]
**Concept reference:** game-design/concepts/[slug]-concept.md
**Last Updated:** [YYYY-MM-DD]

## Pillar Systems

| System | Description | Serves Fantasy | Risk |
|---|---|---|---|
| [Name] | [one line] | [fantasy element] | [Low/Med/High] |

## Supporting Systems

| System | Serves Pillars | Purpose | Risk |
|---|---|---|---|
| [Name] | [pillar names] | [one line] | [Low/Med/High] |

## Dependency Graph

```mermaid
graph TD
    A[Pillar 1] --> B[Supporting System]
    C[Pillar 2] --> B
    A --> D[Supporting System]
```

## Recommended Design Order

1. **[System Name]** — Risk: [Med] — [why this comes first]
2. **[System Name]** — Risk: [High] — [why this comes second]
3. ...

## Circular Dependencies

[If any: list with proposed resolution. If none: "None identified."]

## Open Questions

- [Things the user couldn't answer yet]
````

Confirm: "May I write this to `game-design/system-maps/[slug]-system-map.md`?"

## Output metadata to append

After the artifact template, append the **Quality Rating block** from `STANDARD-METADATA.md` (Block 1). Default the rating to `unrated`; the rating gets filled in later when the artifact has been used downstream. This addresses the toolkit-level finding that artifacts produce no quality-feedback signal.

## Quality checks before writing


- [ ] Every pillar from the GCD is present
- [ ] Supporting systems each reference at least one pillar
- [ ] Mermaid graph is syntactically valid
- [ ] Design order respects topology (no system listed before its dependencies)
- [ ] Circular dependencies surfaced explicitly, not hidden
- [ ] Risk flags justified

## Anti-patterns

Do not:

- Design any system inside this skill — only map them
- Estimate engineering effort or implementation complexity
- Produce code architecture, class diagrams, or data schemas
- Add systems not connected to a pillar
- Hide circular dependencies — surface them with a recommended resolution

## Exploratory mode (`--depth`)

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md) — the agent works *with* the caller, not just *for* them.

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

- **fast** — minimal discovery; one `AskUserQuestion` if pillars or game type are unclear; lighter dependency probing; produce map, single review at end
- **normal** (default) — discovery preamble below, refinement loop on dependency graph and risk flags, collaborative final review
- **deep** — everything in normal plus aggressive risk-flag stress-testing on High-risk pillars, and consider explicit `council-rams` for ordering tradeoffs before locking

### Discovery preamble (normal+)

Before extracting pillar systems, ask via `AskUserQuestion`:

- *Which pillar would the team be most reluctant to design first because it's scariest? That's usually the right one — fail fast.*
- *Is there a pillar in the GCD that the team treats as decided but actually depends on an unstated assumption? Surface that before mapping.*
- *Are any "supporting systems" actually a hidden pillar the GCD didn't name? Sometimes the most important system is one that doesn't fit the pillar story.*
- *What system, if it didn't work, would invalidate two or more pillars? That's a structural risk worth flagging High even if individual reasons say Medium.*

### Thinking lenses (normal+)

- `council-meadows` is the natural lens — dependencies *are* a system map, but extending to feedback loops (system A's failure cascades into B and C) sharpens risk flags
- `council-socrates` on dependency claims — "this needs that to exist first" usually has a softer alternative ("provisional version of that")
- `council-kahneman` on risk-flag assignment — anchoring on "we built something similar before" can hide the parts that are genuinely novel

### Refinement & final review

After producing the map, pause: "Of the Low-risk flags, which one might be hiding novelty? Of the High-risk flags, which one might be over-flagged because the team's anxious rather than because the system is genuinely novel?" Re-examine the asymmetry. Before writing/locking the final output, summarize the design order + which pillar carries the most differentiation risk, and confirm: "Ready to lock, or revise?"

When logging usage, suffix the log line with `depth=[fast|normal|deep]`.

## After completion

Recommend:

- "Want to map the player-behavior loops over these systems? Run `map-game-loops`."
- "Want the *behavioral* counterpart to this structural map? Run `map-game-loops` — it decomposes the game into the 2–3 player verbs that define the core loop, plus micro-loops within each verb and macro-loops above (session / progression / lifecycle). Systems are nouns; loops are verbs + time. Cross-referencing the two reveals systems with no corresponding loop coverage (legitimate infrastructure or scope creep) and loop elements with no system support (aspirational but undesigned)."
