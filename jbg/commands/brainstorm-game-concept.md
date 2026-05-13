---
description: "Guides creation of a Game Concept Document (GCD) through structured Socratic dialogue covering premise, player fantasy, genre positioning, system pillars, target audience, tone, monetization, and success metrics. Use when the user wants to develop a new game concept, flesh out a game idea, write a game pitch, or create a concept document at a PM/strategy level above architecture and implementation. Every phase requires `ExitPlanMode` approval before drafting. Outputs a single markdown file to game-design/concepts/[slug]-concept.md. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal). The 8-section workflow is already Socratic by construction; `--depth` controls upstream discovery and downstream stress-testing of the elevator pitch and pillars."
---

# Brainstorming a Game Concept

## Overview

This skill produces a **Game Concept Document (GCD)** — a high-level pre-production document that captures the strategic and creative identity of a game without descending into mechanics or implementation. The GCD is the anchor document for downstream design work: system maps, briefs, balance reviews, and live-ops planning all reference it.

A GCD is **not** a Game Design Document (GDD). It contains no formulas, no edge cases, no pseudocode. It answers a single question: "What is this game and why will players love it?"

## When to use

Activate when the user:

- Has a new game idea and wants to develop it
- Asks to "write a pitch," "develop a concept," or "flesh out a premise"
- References an existing concept that needs to be formalized
- Mentions a working title and wants to capture the vision

Do not use for:

- Specifying individual mechanics → the GCD captures concept-level intent; deeper per-system specs are out of scope for this toolkit's first pass
- Breaking a concept into systems → use `map-game-systems` (after this)
- Updating an existing GCD section → read the file directly and edit

## Required input

Before starting the workflow, obtain:

1. **Project slug** — kebab-case identifier used in the output filename and as a key for cross-skill references. Required.
   - If a working title exists, recommend a slug derived from it (e.g., "Crystal Wardens" → `crystal-wardens`)
   - Always confirm the slug with the user before proceeding
   - If no working title exists, ask the user for one or for a slug directly

## Agent consultation protocol (Pattern B)

This skill produces a Game Concept Document (GCD) whose 8 sections split cleanly between two heavyweight roles. Per [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns), it orchestrates a consult when run at `--depth normal` or `--depth deep`. The GCD is fundamentally a creative ↔ commercial collaboration — vision authority and market positioning are owned by different roles.

### Default roster (decision-makers)

| Agent | Decision owned | Sections |
|---|---|---|
| `creative-director` | Vision authority — pillars, fantasy, tone | Premise, Player Fantasy, Pillars, Tone |
| `head-of-product` | Market positioning, audience, business-model fit, success metrics | Genre/Market, Audience, Monetization, Success Metrics |

### Context-derived candidates (proposed per-call, caller approves)

| Agent | When to include |
|---|---|
| `game-designer` | When pillars need mechanic-translation review |
| `editorial-director` | When narrative tone is load-bearing |
| `art-director` | When visual tone is load-bearing |
| `live-ops-designer` | When Monetization section involves live-service shape (cadence, retention) |

### Dispatch

Parallel default. Both Defaults run concurrently on their sections; cross-section reconciliation happens at synthesis. The caller reconciles disagreements — vision-vs-market tradeoffs are common at this stage. Caller can override at the roster confirmation gate.

### Cost note

Default roster: 2 dispatches. Default + all context-derived: 6. Below the >10 confirmation gate. `--depth fast` suppresses Pattern B (skip-orchestration default — single-lens run via `creative-director` for early-stage concept sketches).

### Workflow gates added by this protocol

1. **Roster confirmation gate** — fires after the existing input-confirmation step and before any GCD section drafting. Mandatory `AskUserQuestion` proposing Default roster + any context-derived adds, dispatch shape, and the skip-orchestration option (always offered).
2. **Open Question batching gate** — fires between agent return and the cross-section reconciliation step. Mandatory `AskUserQuestion` if any agent surfaced Open Questions per the [Agent-Return Contract](../../COMMAND_DESIGN_PATTERN.md#agent-return-contract-the-no-assumptions-rule).
3. **Plan Gate inheritance** — every dispatched agent operates under the Plan Gate Protocol defined above. The orchestrating skill either wraps the dispatch inside an already-approved plan (covering dispatch shape and what each agent will produce), or each dispatched agent runs its own Plan Gate before producing artifact-level work.
4. **Output requirements** — the GCD includes:
   - `## Contributing Agents` — which agents authored which sections
   - `## Points of Disagreement` (when surfaced) — common locations: pillars (creative-director's pillar candidates) vs Monetization (head-of-product's business-model candidates) — when these don't align, surface explicitly.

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

Walk the user through the 8 GCD sections in order. For each section: ask the structured questions, present back a draft, confirm before moving on. Do not skip ahead even if the user gives information out of order — capture it but stay on the current section.

Copy this checklist and update as you progress:

```
GCD Progress for [slug]:
- [ ] Slug confirmed
- [ ] Section 1: Premise & Elevator Pitch
- [ ] Section 2: Player Fantasy
- [ ] Section 3: Genre & Market Position
- [ ] Section 4: Core System Pillars
- [ ] Section 5: Target Audience
- [ ] Section 6: Tone & Visual Direction
- [ ] Section 7: Monetization Model
- [ ] Section 8: Success Metrics
- [ ] File written to game-design/concepts/[slug]-concept.md
```

### Phase 1: Premise & Player Fantasy (Sections 1–2)

**Objective:** Lock the elevator pitch and Player Fantasy — the creative spine every other section anchors to.

**Plan must cover:**
- The working title / hook hypothesis the team is bringing in
- Whether the user is GCDing the "safe" version or the version they actually want to make
- Sources to read for prior fantasy / premise statements (pitch decks, prior briefs)
- Mechanic-language to forbid during Section 2 drafting
- **Default lens:** `council-feynman` on Player Fantasy — strip "fun" or "engaging" down to *what specifically* the player feels, when, and why

**Work (after approval):**

*Section 1 — Premise & Elevator Pitch.* Ask in order:
1. "In one sentence, what is this game?"
2. "If you had 30 seconds in an elevator, what would you say?"

Draft a 2–3 sentence elevator pitch. Confirm before proceeding. **Rule:** If the answer requires more than 3 sentences, the concept is unclear. Push back gently and ask the user to find the core hook.

*Section 2 — Player Fantasy.* Ask Player Fantasy questions **before** mechanics. This order is non-negotiable.

Ask in order:
1. "What does the player feel while playing?"
2. "What would a player tell a friend the morning after a great session?"
3. "What is the peak emotional moment of a typical play session?"

Draft a Player Fantasy paragraph using sensory and emotional language. Avoid mechanic-words ("crafting," "loot," "respawn"). **Rule:** If the user starts describing mechanics ("they craft items, then..."), redirect: "We'll get to mechanics later. What does that *feel* like?"

**Refinement (normal+):** "Does the elevator pitch make a stranger curious, or only polite? Does the Player Fantasy avoid mechanic-words while still feeling specific?"

---

### Phase 2: Genre Position & Core Pillars (Sections 3–4)

**Objective:** Place the concept in the market and translate the fantasy into 3–5 named pillars.

**Plan must cover:**
- The 2–3 reference games the user keeps top-of-mind (and any they're trying not to mention)
- Differentiator hypothesis going in
- Working set of pillar candidates and which Player Fantasy elements they serve
- How "more than 5 pillars" cases will be triaged into core vs supporting
- **Default lens:** `council-socrates` on pillars — every "this game needs system X" has 1–2 unstated assumptions about how the game is played; `council-kahneman` on Section 3 differentiation — most teams overestimate how different they are from references

**Work (after approval):**

*Section 3 — Genre & Market Position.* Ask in order:
1. "What genre or genres does this sit in?"
2. "Name 2–3 existing games this concept reminds you of."
3. "How is this different from those games?"
4. "Who else might be making something similar right now?"

Draft a Genre & Market Position paragraph that names the genre, lists 2–3 reference games, and articulates the differentiator in one sentence.

*Section 4 — Core System Pillars.* A pillar is a top-level system the game cannot exist without. 3–5 maximum. More than 5 means the concept is unfocused.

Ask:
1. "What are the 3–5 core systems this game is built on? Name them."
2. For each: "In one sentence, what does this system do for the player?"

Draft a list. Each pillar gets:
- A short name (1–3 words)
- A one-sentence description
- A reference to which Player Fantasy element it serves

**Rule:** If the user proposes more than 5 pillars, ask which 1–2 are *supporting* rather than *core* — those go in briefs later, not here.

**Refinement (normal+):** "Which pillar is most likely a Section-2-disguised-as-Section-4 (a fantasy beat with no concrete system underneath)? Which differentiator claim wouldn't survive a Feynman strip?"

---

### Phase 3: Audience & Tone (Sections 5–6)

**Objective:** Name the specific player this is for and lock the tonal direction-of-travel.

**Plan must cover:**
- Existing audience hypotheses, personas, or research the team is anchoring on
- Exclusion candidates — players this is explicitly *not* for
- Tonal references (films / games / art styles) and their accuracy as anchors
- Where the line is between "Tone" and "Art Bible" so Section 6 doesn't sprawl
- **Default lens:** `council-kahneman` on audience — confirmation bias toward "everyone will love this"; recency bias toward last week's tonal reference

**Work (after approval):**

*Section 5 — Target Audience.* Ask in order:
1. "Who plays this game? Describe one specific player."
2. "What other games does this player love?"
3. "What play context — solo evening, co-op weekend, mobile commute?"
4. "Are there players this game is explicitly *not* for?"

Draft an Audience paragraph naming primary and secondary audience, play context, and exclusions.

*Section 6 — Tone & Visual Direction.* Direction-of-travel only, not an art bible. 2–3 sentences.

Ask:
1. "What is the emotional tone — playful, somber, tense, contemplative?"
2. "Name 1–2 visual references (films, games, art styles)."
3. "What is the *opposite* of this game's tone?"

Draft a Tone paragraph. Do not specify color palettes, character designs, or UI styles — those belong in a separate Art Bible.

**Refinement (normal+):** "Does the Audience paragraph pick someone specific enough to recognize at a convention, or is it a demographic shrug? Is the Tone paragraph committing, or hedging?"

---

### Phase 4: Monetization & Success Metrics (Sections 7–8)

**Objective:** Capture commercial shape — monetization model and the few metrics that define success — without inventing numbers.

**Plan must cover:**
- Decided monetization model vs explicit "TBD" — and platform/publisher constraints
- Existing target numbers (or absence of them) for retention/engagement/revenue
- Whether the success-metrics list will be product-strategy-grade or placeholder
- Any live-service shape that pulls `live-ops-designer` into the context-derived roster
- **Default lens:** `council-feynman` on Success Metrics — strip "engagement" down to *which population* and *what specific behavior*

**Work (after approval):**

*Section 7 — Monetization Model.* Ask:
1. "How does this game make money — premium, F2P, subscription, ad-supported, or none yet?"
2. "If F2P or live-service: what do players pay for?"
3. "Are there constraints from the platform or publisher?"

Draft a Monetization paragraph. If the user has not decided, document that explicitly: "Monetization model TBD. Constraints: [list]." **Rule:** Do not invent monetization. If the user says "not sure," capture that as the answer.

*Section 8 — Success Metrics.* Ask:
1. "What does success look like 6 months after launch?"
2. "What is the single most important metric for this game?"
3. "What retention or engagement targets does the team have?"

Draft a Success Metrics list. Use specific numbers if the user provides them; otherwise capture qualitative goals with the note "(target TBD)." **Rule:** Do not invent numbers. Empty metrics with TBD markers are better than fabricated ones.

**Final review (normal+):** Pause: "Which section, if removed, would weaken the others most? That's the GCD's spine — does it actually hold together? Which section feels generic enough to swap into another game's GCD? That's where the document fails to commit." Re-read the elevator pitch out loud and ask: "Would a stranger be curious after hearing this?" Confirm: "Ready to lock, or revise?"

## Output file format

After all 8 sections are confirmed, write to `game-design/concepts/[slug]-concept.md` using this exact template:

```markdown
# [Working Title] — Game Concept Document

**Slug:** [slug]
**Status:** Draft | In Review | Approved
**Last Updated:** [YYYY-MM-DD]

## 1. Premise & Elevator Pitch

[2–3 sentences]

## 2. Player Fantasy

[Paragraph in sensory/emotional language]

## 3. Genre & Market Position

[Paragraph naming genre, 2–3 reference games, and differentiator]

## 4. Core System Pillars

1. **[Pillar Name]** — [one-sentence description] *(serves: [fantasy element])*
2. **[Pillar Name]** — [one-sentence description] *(serves: [fantasy element])*
3. **[Pillar Name]** — [one-sentence description] *(serves: [fantasy element])*

## 5. Target Audience

**Primary:** [specific player profile]
**Secondary:** [optional]
**Play context:** [when/how/with whom]
**Not for:** [optional exclusions]

## 6. Tone & Visual Direction

[2–3 sentences. Direction of travel, not an art bible.]

## 7. Monetization Model

[Paragraph or "TBD" with constraints]

## 8. Success Metrics

- [Metric 1: target or TBD]
- [Metric 2: target or TBD]
- [Metric 3: target or TBD]
```

Before writing, confirm with the user: "May I write this to `game-design/concepts/[slug]-concept.md`?"

## Output metadata to append

After the artifact template, append the **Quality Rating block** from `STANDARD-METADATA.md` (Block 1). Default the rating to `unrated`; the rating gets filled in later when the artifact has been used downstream. This addresses the toolkit-level finding that artifacts produce no quality-feedback signal.

## Quality checks before writing


- [ ] All 8 sections present
- [ ] Player Fantasy section uses sensory language, not mechanic-words
- [ ] Pillars are 3–5, each with a fantasy reference
- [ ] No formulas, edge cases, or implementation details anywhere
- [ ] Slug is kebab-case and matches the filename
- [ ] User has confirmed the final draft

## Anti-patterns

Do not:

- Skip the Player Fantasy section or write it last — it anchors all other sections
- Invent mechanics, formulas, or technical specs
- Write more than 5 pillars or fewer than 3
- Make up numbers for Success Metrics — TBD is acceptable
- Write art-bible-level visual specifications
- Proceed past a section before the user confirms the draft

## Exploratory mode (`--depth`)

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md) — the agent works *with* the caller, not just *for* them. The 8-section workflow is *already* Socratic by construction with per-section per-question prompts; `--depth` controls upstream discovery (before Section 1) and downstream stress-testing on the elevator pitch and pillars.

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

- **fast** — lighter pillar challenge; per-section workflow as written; per-phase Plan Gates still apply; single end-of-flow refinement
- **normal** (default) — discovery preamble below, per-section confirmation as already written, refinement loop per phase, collaborative review
- **deep** — everything in normal plus business-panel-lens prompts at Player Fantasy and Pillars (Christensen, Drucker), aggressive challenge to "this is differentiated" claim in Section 3

### Discovery preamble (normal+)

Before drafting Section 1, ask via `AskUserQuestion`:

- *What's the one sentence about this game that would make a publisher genuinely curious vs. politely interested? If you can't say it, the hook isn't sharp enough yet.*
- *What's the version of this game you're tempted to pitch (because it's "safer") vs. the version you actually want to make? They diverge — which one are we GCDing?*
- *Whose game is this most similar to that you're trying not to mention? Naming it surfaces the differentiation work.*
- *If we wrote this GCD in 6 months and re-read it, which section would you most regret being vague on? Spend more time there now.*

### Thinking lenses (normal+)

- `council-feynman` on Player Fantasy — strip "fun" or "engaging" down to *what specifically* the player feels, when, and why
- `council-socrates` on pillars — every "this game needs system X" has 1–2 unstated assumptions about how the game is played
- `council-kahneman` on Section 3 differentiation — most teams overestimate how different they are from references

### Business-panel lens (deep)

- *Christensen (JTBD):* "Players are hiring this game to do *what job* — kill time, feel competent, connect socially, escape, express identity? If you can't pick one, Section 4's pillars will sprawl."
- *Drucker (effectiveness):* "What's the one decision this GCD is supposed to make easier? Pillars, audience, or monetization? Optimize that section first."

### Refinement & final review

After all 8 sections are drafted, pause: "Which section, if removed, would weaken the others most? That's the GCD's spine — does it actually hold together? Which section feels generic enough to swap into another game's GCD? That's where the document fails to commit." Before writing the final output, re-read the elevator pitch out loud and ask: "Would a stranger be curious after hearing this?" Confirm: "Ready to lock, or revise?"

When logging usage, suffix the log line with `depth=[fast|normal|deep]`.

## After completion

Recommend next steps:

- "Ready to map this into systems? Run `map-game-systems`."
- "Want to map the systems implied by the GCD? Run `map-game-systems`."
