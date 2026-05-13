---
description: "Evaluate any design idea — net-new exploration or iteration on an existing design — through structured pressure-testing. The skill auto-calibrates phase depth based on **commitment level** (early idea / leaning toward / decided pending review / executing): early-stage runs emphasize variant generation and fit assessment; late-stage runs emphasize impact tracing across affected design docs (impact matrix, revision order, new decisions forced). Single unified workflow with 4 phases: Capture → Variants → Fit + Impact → Recommendation. Recommendation framing also calibrates: pre-commitment produces Develop / Modify / Kill / Formalize; post-commitment produces Proceed-as-planned / Scope-down / Pause-and-revisit. Replaces the prior `analyze-design-change` skill, which handled only the post-commitment case as a separate workflow. Use whenever you have a design idea (new feature, mechanic, system, or modification of any existing design) and want a structured artifact that captures fit, system / loop touch, balance / risk, impact, and a defensible recommendation. Every phase requires `ExitPlanMode` approval before work begins. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal). The skill invokes `council-rams` mid-flow when variants are warranted; `--depth` controls how aggressively the recommendation is stress-tested against motivated reasoning. Outputs to `claudedocs/discovery/[slug]-explore-[short-name]-[YYYY-MM-DD].md`."
---

# Exploring a Design Idea

## Overview

This skill evaluates a **design idea** through structured exploration and pressure-testing. The idea can be:

- **Net-new** — "what if we added co-op mode?" / "I have an idea for a new boss type"
- **An iteration** — "what if we changed matchmaking from queue-based to lobby-browse?" / "we're pivoting from time-pressured to turn-based"
- **A decided change** — "we're committing to free-to-play; map the impact"

The same skill, the same workflow, the same artifact. What changes is **how deeply each phase runs**, calibrated to **commitment level**:

- **Early idea** → heavy variant generation, deep fit assessment, light impact tracing, recommendation framed as Develop / Modify / Kill / Formalize
- **Decided change** → light variant generation, focused fit + conflict check, deep impact matrix + revision order, recommendation framed as Proceed-as-planned / Scope-down / Pause-and-revisit
- **Anywhere in between** → hybrid weighting; recommendation captures both frames if warranted

The output is a thinking artifact, not a brief or a final decision. It produces enough structure for a defensible Develop/Modify/Kill verdict (when pre-commit) or a defensible "what changes downstream and in what order" plan (when post-commit).

## When to use

Activate when the user:

- Says "what if," "I have an idea for," "could we add" — exploring something new
- Says "we're pivoting from X to Y," "impact of removing X," "what if we change" — iterating on an existing design
- Wants to vet an idea against the existing GCD before investing in briefs or DDRs
- Has decided on a change and needs to know which docs to update and in what order
- Needs a defensible record of why an idea was developed, modified, killed, or proceeded with

Do not use for:

- A brand-new whole-game concept → use `explore-gcd` or `brainstorm-game-concept`
- Routine prioritization across many features → use `prioritize-features`
- Capturing the rationale of an already-made decision (no design exploration needed) → document in your project's decision log directly
- Formal post-decision integration (chains this skill + DDR + brief revisions) → use `/jbg:explore-gcd` (refine the affected GCD layer) (meta-skill)

## Required input

1. **Project slug** — required; must reference an existing GCD.
2. **Idea short-name** — kebab-case, used in filename (e.g., `pet-companions`, `queue-vs-browse-multiplayer`, `f2p-pivot`).
3. **GCD reference** — read `game-design/concepts/[slug]-concept.md` to ground the exploration.
4. **System map reference** (optional) — read `game-design/system-maps/[slug]-system-map.md` if it exists.
5. **Loop map reference** (optional) — read `game-design/loops/[slug]-loops-product.md` if it exists. The loop map sharpens System / Loop Touch in Phase 3.
6. **Brief and DDR references** (optional) — for high-commitment cases, read all briefs and DDRs for the slug to surface impact across the design corpus.

## Methodology

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md). The agent works *with* the caller, not just *for* them.

**Auto-calibration mechanism:** in Phase 1, the discovery preamble explicitly probes commitment level. Phases 2–4 read that level and adjust depth and framing accordingly. This mirrors the `design-experiments` rigor-auto-determination pattern: the skill is smart enough to figure out what's needed without forcing the user into a `--stage` flag.

**Commitment levels:**

- **Early idea** — half-formed thought, team open to Kill, no investment yet
- **Leaning toward** — team likes it, has discussed informally, no DDR or brief work done
- **Decided pending review** — team has committed in principle but wants to surface impact before integrating
- **Executing** — change is being applied; this run produces an impact record after the fact

The skill does not require a specific commitment level — it asks and adapts. Mixed cases (e.g., "we've decided we want some version of this, but haven't picked which variant") are handled by running both variant generation and impact tracing at moderate depth.

**Replaces** the prior `analyze-design-change` skill. That skill's capabilities (impact matrix, revision-order top-down, new decisions surfaced) are now Phase 3 outputs that scale up when commitment is high.

## Recommended invoking agents (Pattern A)

This skill explores ANY design idea and is **lens-aware** — different specialists invoke for ideas in their domain. For low-commitment / single-domain ideas, Pattern A (lens-only) is sufficient and is the default fast-mode shape.

- `game-designer` (default) — gameplay / mechanic ideas
- `economy-designer` — economy / monetization / progression ideas
- `live-ops-designer` — live-service / cadence / retention ideas
- `ux-designer` — UI / flow / accessibility ideas
- `editorial-director` — narrative / world / tone ideas
- `art-director` — visual identity ideas
- `creative-director` — vision / pillar-shaped ideas
- `head-of-product` — business-model / audience-shaped ideas

For high-commitment ideas (Phase 1 commitment level = "Decided pending review" or "Executing") and / or cross-domain ideas, Pattern B (orchestrated consult below) activates with an impact-driven dynamic roster.

## Agent consultation protocol (Pattern B with dynamic, impact-driven roster)

This skill's roster is uniquely **driven by impact reach** — what the idea actually touches across the project's design surface. Per [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns), it orchestrates a consult when run at `--depth normal` or `--depth deep`. The Phase 3 Impact + Fit step is what surfaces the cross-domain reach; the roster proposed at the roster gate maps that reach to specialists.

### Default roster (always invoked)

| Agent | Decision owned | Phase position |
|---|---|---|
| (invoking agent) — typically `game-designer` | Variants generation, primary fit assessment, recommendation framing | All phases |

Default = 1 agent (the invoking lens). The roster expands dynamically based on what the idea touches in Phase 3 Impact tracing.

### Context-derived candidates (impact-driven)

| Agent | When to include (impact area) |
|---|---|
| `economy-designer` | When idea touches economy / monetization / progression |
| `live-ops-designer` | When idea touches cadence / retention / live-service |
| `ux-designer` | When idea touches UI / flow / accessibility |
| `editorial-director` | When idea touches narrative / world / tone |
| `art-director` | When idea touches visual identity |
| `creative-director` | For high-commitment ideas (pillar-conflict review) — typically when commitment level is "Decided pending review" or "Executing" |
| `head-of-product` | For ideas affecting commercial promise / business model |
| `producer` | For high-commitment ideas (schedule impact on Phase 3 revision order) |
| `technical-director` | When idea has significant feasibility implications |

### Commitment-level interaction with depth flag

- **"Early idea" + `--depth fast`** → Pattern A (lens-only); skip-orchestration is the default
- **"Leaning toward" + `--depth normal`** → Pattern B with Default + 1–2 most-impacted context-derived
- **"Decided pending review" / "Executing" + `--depth normal+`** → Pattern B with Default + impact-matrix-driven full context-derived set (this is when Phase 3 impact tracing has real teeth)

### Dispatch

Parallel default. Phase 1 (Capture) runs the invoking agent solo. Phase 2 (Variants) can stay solo for low-commitment runs OR pull in 1–2 context-derived agents for cross-lens variant generation. Phase 3 (Fit + Impact) is where dispatch typically widens — the impact matrix surfaces affected systems, each owned by a specialist; agents are dispatched in parallel to assess fit + surface revision-order implications. Phase 4 (Recommendation) returns to the invoking agent for synthesis.

### Cost note

Default = 1; typical normal-mode invocation at "Leaning toward" commitment = 3–4; high-commitment + `--depth deep` = 5–7. Below the >10 confirmation gate. `--depth fast` suppresses Pattern B (skip-orchestration default — Pattern A lens-only).

### Workflow gates added by this protocol

1. **Roster confirmation gate** — fires after Phase 1 (Capture) — when commitment level and idea-touch surface are known — and before Phase 2 (Variants). Mandatory `AskUserQuestion` proposing the impact-driven roster ("based on commitment level X and impact areas Y, Z, I'd consult agents A, B — proceed?"), dispatch shape, and the skip-orchestration option (always offered).
2. **Open Question batching gate** — fires between Phase 3 (Fit + Impact) agent return and Phase 4 (Recommendation). Mandatory `AskUserQuestion` if any agent surfaced Open Questions per the [Agent-Return Contract](../../COMMAND_DESIGN_PATTERN.md#agent-return-contract-the-no-assumptions-rule).
3. **Plan Gate inheritance** — every dispatched agent operates under the Plan Gate Protocol defined above. The orchestrating skill either wraps the dispatch inside an already-approved plan (covering dispatch shape and what each agent will produce), or each dispatched agent runs its own Plan Gate before producing artifact-level work.
4. **Output requirements** — the exploration artifact includes:
   - `## Contributing Agents` — which agents contributed (mapped from impact areas), what each emphasized
   - `## Points of Disagreement` (when surfaced) — common location: high-commitment idea where economy-designer says "monetization fit is fine" but creative-director says "pillar conflict is structural" — surface both; the recommendation framing (Develop / Modify / Kill / Formalize for pre-commit, Proceed / Scope-down / Pause for post-commit) explicitly accommodates disagreement.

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
Idea Exploration Progress for [slug] / [short-name]:
- [ ] Slug, short-name, GCD confirmed
- [ ] System map and loop map read if present
- [ ] Phase 1: Capture (idea + source + commitment level)
- [ ] Phase 2: Variants (depth auto-calibrated by commitment)
- [ ] Phase 3: Fit + Impact (depth auto-calibrated by commitment)
- [ ] Phase 4: Recommendation (framing auto-calibrated by commitment)
- [ ] Final collaborative review
- [ ] File written
```

### Phase 1 — Capture

**Objective:** Capture the idea verbatim, its source, and (load-bearing) the commitment level. Don't evaluate yet.

**Plan must cover:**
- The idea statement in 1–2 sentences (verbatim capture before explanation)
- Commitment level — early idea / leaning toward / decided pending review / executing (the calibration backbone)
- Source — playtest / stakeholder / designer pitch / market shift / internal exploration
- Whose work is invalidated or depended on by this idea, and whether they're in the conversation
- GCD, system map, and loop map references that will ground the exploration

**Mandatory discovery preamble (all depth levels) via `AskUserQuestion`:**

1. *"In two sentences, what is the idea? Capture it before explaining."*
2. *"What's the commitment level here — early idea, leaning toward, decided pending review, or already executing? The answer changes how we evaluate. Be honest: 'leaning toward' is the most common, and pretending it's an 'early idea' to feel safer leads to soft assessments."*
3. *"Where did this come from — playtest, stakeholder, designer pitch, market shift, internal exploration? Source affects how charitable to be in evaluation."*
4. *"Whose work gets invalidated if this proceeds, or whose work depends on this not changing? That person's perspective on impact is load-bearing — are they in the conversation?"*

**Work (after approval):** Capture for the output:
- Idea description (verbatim)
- Source
- **Commitment level** (used downstream for phase calibration)
- Motivation: problem solved, opportunity taken, or pressure addressed

**Refinement (normal+):** "What feels wrong, overconfident, or under-explored about the capture — especially the commitment level?"

### Phase 2 — Variants (auto-calibrated)

**Objective:** Surface variants of the idea so the evaluation isn't anchored on the first phrasing.

**Plan must cover:**
- Commitment level captured in Phase 1 and what variant depth that implies (heavy / light / skip)
- Whether prior variant exploration already happened (e.g., from a playtest analysis) that makes this redundant
- Whether `council-rams` should be invoked for variant generation
- Caller priors on which variant axis to emphasize (smaller / larger / inverse / execution-shape)

**Work (after approval):** Behavior by commitment level:

- **Early idea / Leaning toward** — *Heavy.* Invoke `council-rams` to generate 2–3 variants:
  - **Smaller / lighter** — minimum-viable version of this idea
  - **Larger / fuller** — maximalist version
  - **Inverse** — opposite framing (sometimes the better idea is hiding in the inverse)
  
  Surface variants and ask: *"Which version (or combination) do you want to evaluate? We can run fit + impact against multiple versions if helpful."*

- **Decided pending review / Executing** — *Light.* Briefly note execution variants ("are there sub-decisions about how to roll this out — full / phased / per-feature?"). Skip if the user has already settled the variant.

- *Skip the variants step entirely* if the user has already explored multiple variants before invoking this skill (e.g., the idea came from a playtest analysis or a prior exploration that generated options).

This step exists because exploring a single rigid version of an idea often produces a "kill" or "scope-down" verdict on a salvageable concept — a smaller or reframed version might fit perfectly.

**Refinement (normal+):** "Is there a variant axis we haven't considered — one the team is avoiding because it threatens a sacred-cow element?"

### Phase 3 — Fit + Impact (auto-calibrated)

**Objective:** Assess fit against the GCD; trace touch on systems and loops; produce a balance / risk snapshot; and (when commitment is high) build an impact matrix with revision order.

**Plan must cover:**
- Commitment level and what depth that implies for fit vs. impact-matrix work
- Which GCD sections, system map, loop map, briefs, and DDRs are in-scope for impact tracing
- Which specialist agents the impact reach implies (and whether to dispatch them per Pattern B roster gate)
- How conflicts and forced new decisions will be surfaced vs. deferred
- Caller's honest read on idea-attachment (charitable evaluation vs. skeptical)
- **Default lens:** `council-socrates` on fit and impact claims — "What's the unverified assumption inside 'serves Player Fantasy X' or 'won't affect document Y'?"

**Work (after approval):**

**3a. Fit assessment** *(heavy when pre-commit; lighter when post-commit since fit was already considered when the change was decided)*

Compare against GCD Sections 2 (Player Fantasy), 4 (Pillars), and 5 (Audience). Ask:

- *"Does this idea serve a Player Fantasy element from the GCD? Which one?"*
- *"Does it advance a pillar, support a pillar, or sit outside the pillars entirely?"*
- *"Does it serve the named audience, or pull toward a different audience?"*
- *"Does it conflict with anything in the GCD — tone, monetization model, success metrics?"*

Capture findings as bullets. Be honest about conflicts; "no conflict" is a valid answer if the assessment is clean.

**3b. System / Loop Touch** *(consistent depth regardless of commitment)*

Read the system map and loop map (if either exists) and ask:

- *"Which existing systems would this idea touch?"*
- *"Would it require any new systems? If yes, sketch their names."*
- *"Would it modify any pillar's behavior in the loop map (core verbs, micro-loops, macro-loops)?"*
- *"Would the loop integrity check still pass after the change? Or does this break a Return Path / Upward Feed / Reward Schedule Fit?"*

Light mapping, not a full system or loop map update. Capture as a list, not a graph.

**3c. Balance / Risk Snapshot** *(consistent depth regardless of commitment)*

Run a quick balance pressure-test (against the 6 conceptual balance dimensions — reward structure, progression pacing, resource economy, player-type coverage, motivation balance, degenerate strategies), focused on what's relevant:

- **Reward structure** — does this idea introduce new rewards? Do they fit existing motivation balance?
- **Player type coverage** — does it serve a player type already over-served, or a neglected one?
- **Degenerate strategy risk** — does this create an obvious dominant path?

Plus risk dimensions:

- **Scope risk** — Small (a brief or two), Medium (multiple briefs + balance work), Large (touches pillars, requires re-mapping)
- **Confidence risk** — Low (well-understood pattern), Medium (novel application), High (no clear reference)

A snapshot, not a full audit. Two or three sentences per dimension.

**3d. Impact Matrix** *(light when pre-commit; heavy when post-commit — this is what the prior `analyze-design-change` skill produced)*

For each affected document in the project's design corpus, capture:

- **Document** — file path
- **Section** — specific section or field affected
- **Affected because** — link to the change (e.g., "depends on removed system X" / "Player Fantasy element shifts" / "monetization model changes")
- **Severity** — **High** (must change before design moves forward) / **Medium** (should change this sprint) / **Low** (worth noting)
- **Suggested action** — what to do to align the document

For early-idea runs, this matrix can be a sentence ("System map and brief X would need light touch-up; no DDR conflicts."). For decided-change runs, this is the load-bearing output and should cover GCD, system map, loop map (if present), every brief, every DDR — explicitly.

**3e. Revision Order** *(post-commit only; skip when pre-commit)*

If commitment is high and the change is happening, propose top-down revision order:

1. **Concept level first** — if the GCD is changing, update it before anything else
2. **System map second** — re-derive from the new concept
3. **Loop map third** (if present) — re-derive from the new system architecture
4. **Briefs fourth** — align each affected brief with the new concept / map / loops
5. **DDRs last** — supersede affected DDRs, citing the new context

Within each level, update highest-severity items first.

**3f. New Decisions Surfaced** *(emerges when commitment is high; light coverage when pre-commit)*

The change/idea itself is one decision. Flag any *new* decisions the change forces — for example, "removing system X means we now need to decide how feature Y is delivered," which is its own DDR.

**Refinement (normal+):** "Which severity ratings in the impact matrix is the team most tempted to soften to make the change look cheaper than it is?"

### Phase 4 — Recommendation (auto-calibrated framing)

**Objective:** Make a defensible recommendation with a one-paragraph rationale.

**Plan must cover:**
- Commitment level and which recommendation frame applies (Develop / Modify / Kill / Formalize vs. Proceed / Scope-down / Pause)
- Findings from Phase 3 that pull toward each candidate verdict
- Runner-up candidate verdict and its strongest case (mandatory to articulate)
- Whether the recommendation is honest evaluation or advocacy
- **Default lens:** `council-kahneman` — sunk-cost, confirmation bias, endowment effect, planning fallacy on revision order

**Work (after approval):**

**Framing by commitment level:**

**Pre-commitment (Early idea / Leaning toward):**

- **Develop further** — clear fit, manageable risk; recommend folding into the GCD ecosystem via `explore-gcd` (refine the affected layer), possibly preceded by a deeper balance review via `/jbg:council` with `game-designer` + `economy-designer` + `live-ops-designer`
- **Modify, then revisit** — fit problem or balance concern that's solvable; describe the modification and recommend re-running this skill on the modified version
- **Kill** — conflicts with the GCD, fails balance, or carries unjustifiable risk; document the reasoning so the team has a record (avoiding zombie ideas that resurface)
- **Formalize via integration** — informally validated through this exploration and ready for `/jbg:explore-gcd` (refine the affected GCD layer) (this happens when the exploration itself was the final check before committing)

**Post-commitment (Decided pending review / Executing):**

- **Proceed-as-planned** — impact is bounded, revision order is clear, no new blocking decisions
- **Scope-down** — full change is too expensive or surfaces too many forced new decisions; describe a smaller version that captures the intent at lower cost
- **Pause-and-revisit** — impact analysis surfaced a load-bearing issue (deep conflict, missing prerequisite, blocking dependency); pause and resolve before integrating

**Hybrid (ambiguous middle):**

If commitment is mixed (e.g., "we want some version of this but haven't picked which") combine frames: e.g., *"Modify [variant A] then proceed; specifically, scope-down to the lighter variant from Phase 2 and execute via `/jbg:explore-gcd` (refine the affected GCD layer)."*

**Always articulate the runner-up.** If recommending Develop, what's the strongest case for Modify? If recommending Proceed-as-planned, what's the case for Scope-down?

**Refinement (normal+):** "Does this rationale read as honest evaluation or as advocacy? What's the strongest case against the chosen verdict?"

## Output file format

Write to `claudedocs/discovery/[slug]-explore-[short-name]-[YYYY-MM-DD].md`.

Confirm before writing: *"May I write this to `claudedocs/discovery/[slug]-explore-[short-name]-[YYYY-MM-DD].md`?"*

````markdown
# Design Idea Exploration: [Idea name in human form]

**Project:** [slug]
**Idea slug:** [short-name]
**Date:** [YYYY-MM-DD]
**Source:** [playtest / stakeholder / designer pitch / market / internal exploration / other]
**Commitment level:** [Early idea / Leaning toward / Decided pending review / Executing]
**Recommendation:** **[Develop further / Modify / Kill / Formalize / Proceed-as-planned / Scope-down / Pause-and-revisit]**

---

## The Idea

[2 sentences captured verbatim from the user]

**Motivation:** [problem solved, opportunity taken, or pressure addressed]

---

## Variants Considered

[For pre-commit: 2–3 variants from `council-rams`. For post-commit: brief note or "Variant locked: [the chosen execution path]." Skip section if no variants generated.]

- **[Variant A — smaller / lighter]:** [description]
- **[Variant B — larger / fuller]:** [description]
- **[Variant C — inverse / reframed]:** [description]

**Variant chosen for evaluation:** [name + one-sentence reason]

---

## Fit with Concept

- **Player Fantasy alignment:** [GCD Section 2 reference + assessment]
- **Pillar relationship:** [advances X / supports X / outside pillars]
- **Audience alignment:** [serves named audience / drifts toward different audience]
- **Conflicts:** [list, or "None"]

---

## System / Loop Touch

**Existing systems affected:**
- [list]

**New systems implied:**
- [list, or "None"]

**Pillar / loop behavior changes:**
- [list, or "None"]

**Loop integrity impact:** [does this break Return Path / Upward Feed / Reward Schedule Fit / Pillar Coverage? Or "No loop integrity impact."]

---

## Balance / Risk Snapshot

- **Reward structure impact:** [2–3 sentences]
- **Player type coverage:** [2–3 sentences]
- **Degenerate strategy risk:** [2–3 sentences]
- **Scope risk:** [Small / Medium / Large] — [why]
- **Confidence risk:** [Low / Medium / High] — [why]

---

## Impact Matrix

*(Light coverage at pre-commit; heavy coverage when commitment is high.)*

| Document | Section | Affected because | Severity | Suggested action |
|---|---|---|---|---|
| [file path] | [section] | [reason] | High / Medium / Low | [action] |

---

## Revision Order (post-commit only)

1. **[Concept level]** — [why first / specifics]
2. **[System map]** — [why / specifics]
3. **[Loop map]** — [why / specifics, if loop map exists]
4. **[Briefs]** — [list affected, in priority order]
5. **[DDRs]** — [list affected]

---

## New Decisions This Forces

- [Decision 1 — recommend recording as a DDR]
- [Decision 2]
- [or "None — the change does not force new decisions beyond itself"]

---

## Recommendation

**[Recommendation verdict]**

[One-paragraph rationale connecting Phase 3 findings to the recommendation. Include the runner-up: "If the team disagrees with [verdict], the strongest alternative is [runner-up] because [reason]."]

### Next steps

*(Choose the section that matches the verdict.)*

**If Develop further:**
- [Fold into the GCD ecosystem via `explore-gcd --layer {gcd|systems|loops}` for the affected layer]
- [If balance risk is Medium or High, run `/jbg:council` with `game-designer` + `economy-designer` + `live-ops-designer` for a balance review first]

**If Modify, then revisit:**
- Proposed modification: [what to change]
- Re-run `explore-design-idea` once the modification is concrete.

**If Kill:**
- Reason for killing: [the blocking concern]
- This record exists so the idea is not silently re-proposed without addressing the blocker.

**If Formalize / Proceed-as-planned:**
- Run `/jbg:explore-gcd` (refine the affected GCD layer) next, citing this exploration as input.

**If Scope-down:**
- Reduced version proposed: [description]
- Re-run `explore-design-idea` on the scoped-down version, then `/jbg:explore-gcd` (refine the affected GCD layer) if it lands.

**If Pause-and-revisit:**
- Blocking issue: [describe]
- Resolve before `/jbg:explore-gcd` (refine the affected GCD layer).

---

## Open Questions

- [Things the user couldn't fully answer]
````

## Output metadata to append

After the artifact template, append two metadata blocks from `STANDARD-METADATA.md`:

1. **Quality Rating block** (Block 1) — default `unrated`; filled in later when the artifact is used downstream.
2. **Rigor Audit block** (Block 2) — one row per embedded critique that ran during this skill (e.g., `council-rams`, `council-socrates`). Mark each `substantive` / `shallow` / `misleading` honestly. False rigor is more dangerous than no rigor.

## Quality checks before writing

- [ ] Idea captured verbatim, not editorialized
- [ ] Commitment level explicitly stated (used to calibrate downstream sections)
- [ ] Fit assessment cites specific GCD sections, not vague impressions
- [ ] System / Loop Touch lists are concrete (named systems / verbs, not "stuff")
- [ ] Balance / Risk snapshot covers all relevant dimensions
- [ ] Scope and confidence risk both assessed
- [ ] Impact matrix coverage matches commitment level (light for pre-commit; heavy for post-commit)
- [ ] Revision order present when commitment is high; absent (or "N/A — pre-commit") when low
- [ ] Recommendation matches the evidence — no Develop on a Kill-shaped exploration; no Proceed-as-planned on a Pause-shaped impact analysis
- [ ] Runner-up recommendation is articulated explicitly
- [ ] Kill recommendations include the blocking concern (so the record prevents zombie re-proposals)

## Anti-patterns

Do not:

- Skip the commitment-level question — it is the load-bearing input that calibrates the rest of the skill
- Run a full balance review or change analysis here when commitment is low — keep the snapshot light at pre-commit
- Skip the impact matrix or revision order when commitment is high — that's the load-bearing output for decided changes
- Skip the Kill / Pause-and-revisit recommendation when warranted — exploration must be willing to say no, and post-commit reviews must be willing to say "stop"
- Recommend Develop / Proceed-as-planned without a clear pillar/fantasy connection — that's how scope creeps
- Conflate "I personally like this idea" with "this fits the concept" — the GCD is the standard
- Soften severity in the impact matrix to make a decided change look cheaper than it is
- Make the change yourself — analysis and recommendation only; integration is `/jbg:explore-gcd` (refine the affected GCD layer)'s job
- Write more than 3 pages for early-idea runs (exploration is light by design); decided-change runs may legitimately be longer to cover the impact matrix

## Exploratory mode (`--depth`)

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md) — the agent works *with* the caller, not just *for* them.

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

- **fast** — minimal discovery; one `AskUserQuestion` if commitment level or idea is unclear; lighter Kill / Pause-defensibility check; produce recommendation, single review at end. The commitment-level probe is still mandatory at fast — it's the calibration backbone.
- **normal** (default) — full discovery preamble, refinement loop before locking the recommendation, collaborative final review.
- **deep** — everything in normal plus aggressive Kill / Pause-and-revisit stress-test ("would a senior designer at a respected studio kill this? what's the strongest case for Pause, even if the recommendation is Proceed?"), business-panel-lens prompts on motivation and impact framing.

### Discovery preamble (normal+)

In addition to the mandatory commitment-level probe in Phase 1, ask via `AskUserQuestion`:

- *Whose idea / change is this, and how attached are they? Idea-attachment changes how charitable to be in evaluation.*
- *Has a similar idea been killed (or a similar change been reverted) before in this project? If yes, what's different now — or are we re-proposing a zombie?*
- *Is the team genuinely open to "Kill" / "Pause-and-revisit" as an outcome, or is the exploration secretly seeking justification to proceed? Honest framing here saves a lot of waste.*
- *What feature / system is this idea most in tension with — and would the team accept that tradeoff if surfaced?*

### Thinking lenses (normal+)

- `council-kahneman` on the recommendation — sunk-cost (the team has already discussed it), confirmation bias (looking for fit, not conflict), endowment effect (it's "our" idea now), planning fallacy on revision order
- `council-socrates` on the fit assessment and impact matrix — "serves Player Fantasy element X" often hides assumptions about how players *currently* engage with X; "won't affect document Y" usually has 1+ unverified assumptions
- `council-meadows` (post-commit) — second-order effects (how does the change propagate through dependencies?) are the heart of the impact matrix

### Business-panel lens (deep)

- *Christensen (JTBD):* "What new job does this idea let players hire the game to do? If it doesn't add a job — or if it adds a job that conflicts with the current one — that's a fit problem the GCD won't catch."
- *Meadows (systems, post-commit):* "Where does this change create a feedback loop — reinforcing (the change forces more changes) or balancing (the change settles back)? Reinforcing cascades are where teams get surprised."

### Refinement & final review

After choosing the recommendation, pause:

- "If our recommendation is Develop, what's the strongest case for Modify? If Modify, what's the case for Kill? If Kill, what's the case for Develop with conditions?"
- *(Post-commit):* "If our recommendation is Proceed-as-planned, what would a skeptical engineer say after reading the impact matrix? Is severity being soft-pedaled?"

Always articulate the runner-up. Before writing/locking the final output, re-read the rationale and ask: *"Does this read as honest evaluation or as advocacy?"* Confirm: *"Ready to lock, or revise?"*

When logging usage, suffix the log line with `depth=[fast|normal|deep] commitment=[early|leaning|decided|executing]`.

## After completion

Recommend the path implied by the recommendation:

- **Develop further:** "Fold into the GCD ecosystem — run `explore-gcd` to refine the affected layer."
- **Modify, then revisit:** "Once the modification is concrete, re-run this skill on the modified version."
- **Kill:** "Done. Record kept so the idea isn't silently re-proposed."
- **Formalize:** "Run `/jbg:explore-gcd` (refine the affected GCD layer) next, citing this exploration as input. The meta-skill will chain this exploration's impact matrix + a DDR + a brief revision plan."
- **Proceed-as-planned:** "Run `/jbg:explore-gcd` (refine the affected GCD layer) next. The impact matrix here feeds directly into its workflow."
- **Scope-down:** "Re-run `explore-design-idea` on the scoped-down variant. If the scoped version passes, run `/jbg:explore-gcd` (refine the affected GCD layer) on it."
- **Pause-and-revisit:** "Resolve the blocking issue before integration. Document the resolution decision in your project's decision log, then re-run this skill."
