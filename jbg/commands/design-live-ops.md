---
description: "Designs the **operational layer** of a live-service strategy: content cadence, seasonal structure, monetization rhythm, and content production load. Consumes the **gameplay macro-loop structure** (daily / weekly / seasonal / lifecycle) from `map-game-loops` rather than re-deriving it — this skill is the post-launch operational plan that runs *on top of* the loop map's macro-loop layer, adding production-cost annotation, monetization touchpoints, ethics flags, and risk surfacing per loop level. The gameplay-loop work itself (Return drivers, Reward Schedule Fit, Pillar Coverage) lives in `map-game-loops`; this skill should be invoked by the `live-ops-designer` agent after `map-game-loops` has been run with the live-ops lens. Operates from the GCD's monetization and success metrics sections plus the macro-loop output of `map-game-loops`; does not design individual events, mechanics, or content. Every phase requires `ExitPlanMode` approval before work begins. Use when the user asks to plan live ops, design a season, structure cadence, or build a content roadmap. Outputs a strategy document to game-design/live-ops/[slug]-live-ops-strategy.md. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal)."
---

# Designing Live-Ops Strategy

## Overview

This skill produces a **Live-Ops Strategy** — the post-launch content and engagement plan for a live-service game. It defines cadence, seasonal shape, retention hooks, and monetization rhythm at the strategic level.

This skill works at the *roadmap* level, not the *event-design* level. It tells the team "we run a 12-week season with a mid-season event," not "the mid-season event has these specific mechanics." Specific event content is downstream work outside this toolkit's first-pass scope.

## When to use

Activate when the user:

- Says "plan our live ops," "design a season," "what's our content roadmap"
- Has a GCD with a live-service monetization model (F2P, subscription, hybrid)
- Is preparing for launch or revising a post-launch content plan
- Wants to assess content production load against team capacity

Do not use for:

- Designing a specific event, season theme, or mechanic → out of scope for this toolkit's first pass; handle in your project's downstream design docs
- Premium / one-and-done games → live-ops strategy is mostly N/A
- Pricing or monetization formula decisions → those are separate strategic decisions, not live-ops cadence

## Required input

1. **Project slug** — required.
2. **GCD reference** — read `game-design/concepts/[slug]-concept.md`. Sections 7 (Monetization) and 8 (Success Metrics) are mandatory inputs. If the GCD's monetization is not live-service, ask the user whether to proceed (perhaps they're planning a pivot) or stop here.
3. **Team / production reality** — confirm with user:
   - Approximate content production capacity (artists, designers, narrative)
   - Existing post-launch commitments (years of content planned, publisher requirements)
   - Platform constraints (mobile certification windows, console submission cycles)

## Recommended invoking agents (Pattern A only)

This skill produces an operational live-service plan that is fundamentally **`live-ops-designer`'s primary deliverable**. The skill consumes already-decided business-model (from `revenue-strategy` outputs) and macro-loop structure (from `map-game-loops`); the operational layer on top is a single-domain artifact.

**Pattern B (orchestration) does NOT apply** — the artifact's decisions (cadence, season structure, content production load, ethics call) are live-ops-designer's by their agent definition. Other agents provide inputs but don't co-author. See [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns) for the pattern decision tree.

The skill can be invoked through these lenses:

- `live-ops-designer` — *primary lens caller.* This is their primary deliverable; the default invocation.
- `creative-director` — seasonal-narrative lens (when seasonal themes need pillar-fit review or when the creative arc across seasons is in scope)
- `economy-designer` — monetization-rhythm lens (when economy interactions across seasons / events / content drops are dominant)

The cross-domain inputs (production-cost annotation per macro-loop level, monetization touchpoints, ethics flags, risk surfacing) live within the artifact as annotations on top of the macro-loop map — they don't require multi-agent authorship. The live-ops-designer integrates inputs.

For loop-structure work (Return drivers, Reward Schedule Fit, Pillar Coverage), invoke `map-game-loops` *first* — that skill is Both-pattern and orchestrates the loop-structure consult. `design-live-ops` runs *on top of* the loop map's output.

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

---

## Workflow

Copy this checklist and update as you progress:

```
Live-Ops Strategy for [slug]:
- [ ] Slug confirmed; live-service model verified in GCD
- [ ] Production capacity and constraints captured
- [ ] Cadence chosen
- [ ] Seasonal structure designed
- [ ] Macro-loop reference confirmed (read from `map-game-loops` output, or invoke `map-game-loops` first if absent)
- [ ] Operational layer annotated onto each macro-loop level
- [ ] Monetization rhythm planned
- [ ] Content production load estimated
- [ ] Risks surfaced
- [ ] Strategy written
```

### Phase 1: Cadence & Seasonal Structure

**Objective:** Choose a cadence the team can actually sustain and sketch the season shape that fits it.

**Plan must cover:**
- GCD reference confirmed and Section 7 (live-service model verified) read
- Team production capacity (artists / designers / narrative) and existing post-launch commitments
- Platform constraints (mobile cert windows, console submission cycles, subscription billing)
- Aspirational-vs-realistic cadence delta — to be flagged as a risk if mismatched
- Player-fantasy alignment with season shape (contemplative games shouldn't have hype-cycle pacing)
- **Default lens:** `council-kahneman` — teams default to the cadence of competitors, not the cadence the team can actually sustain

**Work (after approval):**

*Cadence.* Cadence is how often the live game changes meaningfully for players.

Ask:
1. "How often do you want a new player-facing change — weekly, biweekly, monthly, seasonal?"
2. "What's the team's realistic production cadence?"
3. "Is there a platform-imposed cadence (mobile cert windows, subscription billing)?"

Recommend a cadence that matches the slowest of: team capacity, platform constraints, audience expectations. Document any mismatch between *aspirational* cadence and *realistic* cadence as a risk.

Common cadences:

- **Weekly drops** — high engagement, very high production load. Usually only for established teams.
- **Biweekly drops** — common for live shooters and competitive games.
- **Monthly drops** — common for narrative or RPG live services.
- **Seasonal (every 2–3 months)** — common for battle-pass-driven games.

*Seasonal structure.* A season is the largest unit of live-ops planning. Define:

- **Length** — typical 8–12 weeks
- **Theme structure** — does each season have a distinct theme? Is there a metanarrative across seasons?
- **Opening, middle, end shape** — what hooks at the start, what sustains attention through the middle, what brings players back at the end?
- **Mid-season beats** — events, mini-updates, or content drops within the season

Sketch a season as a timeline:

```
Week 1-2: Season launch — new content, hype window
Week 3-5: Mid-season grind — daily/weekly engagement carries
Week 6: Mid-season event — re-engagement spike
Week 7-9: Late grind — final progression push
Week 10-11: Climax event — narrative payoff or competitive finale
Week 12: Wind-down + next season tease
```

Adjust shape based on the player fantasy. A contemplative game shouldn't have hype-cycle pacing; a competitive game shouldn't have slow narrative arcs.

**Refinement (normal+):** "What feels wrong, overconfident, or under-explored about this cadence + season shape?"

---

### Phase 2: Operational Layer over Macro-Loops

**Objective:** Annotate the existing macro-loop structure from `map-game-loops` with the operational concerns live-ops owns — without redesigning the loops themselves.

**Plan must cover:**
- Whether `game-design/loops/[slug]-loops-product.md` exists. **If not, stop and recommend running `map-game-loops` first.** A live-ops plan without a loop map is operating on guesses.
- The macro-loop levels (Session / Progression / Lifecycle + any daily/weekly/seasonal sub-tier hooks) to be annotated
- Any Loop Decay Risks flagged by `map-game-loops` that the operational layer must answer
- Annotation dimensions per loop: operational hook, production cost (S/M/L team-weeks), monetization touchpoint, ethics flag (absence-punishment), failure mode, player-fantasy connection
- **Default lens:** `council-meadows` on retention loops — daily / weekly / seasonal loops interact; mapping the interactions surfaces hidden dependencies

**Work (after approval):**

This step **does not redesign the loops** — that work lives in `map-game-loops`. Instead, this step takes the existing macro-loop structure (Session / Progression / Lifecycle, plus any sub-tier daily/weekly/seasonal hooks) and annotates each layer with the operational concerns live-ops owns.

**If `game-design/loops/[slug]-loops-product.md` does not exist:** stop and recommend running `map-game-loops` first (with the `live-ops-designer` agent active for the live-ops lens). A live-ops plan without a loop map is operating on guesses about what brings players back.

**If the loop map exists:** read the Macro-Loops section. For each macro-loop level (and any explicit daily / weekly / seasonal hooks the team identified within the session/progression layers), capture:

- **Operational hook** — the specific live-ops content or event that activates this loop level (daily challenge, weekly featured mode, seasonal battle pass)
- **Production cost per cycle** — Small / Medium / Large in team-weeks
- **Monetization touchpoint** — does this loop level tie to revenue (battle pass progression, store rotation tied to weekly cycle)? Be explicit; "no" is a valid answer.
- **Ethics flag** — does the operational hook punish absence (FOMO mechanics, exclusive limited-time rewards, lapsed-progress-lost)? Surface this. Live-ops hooks that punish absence generate short-term engagement and long-term churn.
- **Failure mode** — what happens to retention if production slips and this loop level loses its scheduled content?
- **Player-fantasy connection** — pulled from the loop map; verify the operational hook still serves it after layering ops on top.

**Rule:** Live-ops loops that punish absence (lose progress, lose access) generate short-term engagement and long-term churn. Surface this trade-off explicitly per loop level.

**Rule:** If `map-game-loops` flagged a Loop Decay Risk for any macro level, the operational layer needs a content / cadence answer to it. A live-ops plan that doesn't address an existing loop integrity finding is design debt.

**Refinement (normal+):** "Which retention loop would survive a content-production downturn? If all loops require new content, the team has a treadmill, not retention loops."

---

### Phase 3: Monetization Rhythm, Production Load & Risks

**Objective:** Connect monetization to a temporal pattern, estimate sustainable production load, and surface explicit live-ops risks.

**Plan must cover:**
- GCD Section 7 monetization model (battle-pass / store / currencies / subscription / etc.)
- Per-season deliverable inventory and producer-role assignments (art / design / narrative)
- Sustainability assessment per deliverable (Yes / No / Risk), with the goodwill-vs-revenue tradeoff named
- Common risk patterns to scan (hamster wheel, treadmill, monetization drift, platform fragility, audience exhaustion)
- Open questions to fold into the artifact
- **Default lens:** `council-meadows` on monetization rhythm — economy and engagement loops interact; aggressive monetization can starve the retention loops that fund it

**Work (after approval):**

*Monetization rhythm.* Connect the GCD's monetization model to a temporal pattern.

For battle-pass / season-pass models:

- One pass per season, priced consistently
- Free track meaningful but not fully comparable to paid track
- Pass length matches season length

For store / cosmetics:

- Rotation cadence (daily / weekly / event-tied)
- Featured-item rhythm (rare highlights vs constant churn)
- Sale windows tied to major calendar moments

For currencies:

- Earn rates that respect the daily/weekly loop without making the store irrelevant
- Avoid more than 2 distinct paid currencies (player confusion compounds quickly)

Always document the trade-off being made: more aggressive monetization buys revenue at the cost of player goodwill.

*Content production load.* Estimate ongoing production load:

- Per season: how much new content (cosmetics, narrative, balance changes) is committed?
- Who produces it? (Art capacity, design capacity, narrative capacity)
- Is the load sustainable across the planned content years?

Surface gaps as risks. A 12-week season requiring 6 weeks of art production is unsustainable.

*Risks.* Common live-ops risks to surface explicitly:

- **Hamster wheel** — engagement loops dominate intrinsic appeal; player fantasy degrades
- **Content treadmill** — production can't keep up with cadence; quality drops
- **Monetization drift** — store pressure crowds out gameplay focus
- **Platform fragility** — single-platform live-ops vulnerability (cert delays, policy changes)
- **Audience exhaustion** — same loop repeated for 18+ months without evolution

**Final review (normal+):** Pause: "What feels wrong, overconfident, or under-explored?" Summarize the cadence + capacity reality + retention-loop hooks and confirm: "Ready to lock, or revise?"

## Output file format

Write to `game-design/live-ops/[slug]-live-ops-strategy.md`:

```markdown
# Live-Ops Strategy — [Working Title]

**Project:** [slug]
**Last Updated:** [YYYY-MM-DD]
**Status:** Draft | In Review | Approved

## Live-Service Model

[Pulled from GCD Section 7 — paraphrase here for context]

## Cadence

- **Player-facing cadence:** [weekly / biweekly / monthly / seasonal]
- **Production cadence:** [reality check]
- **Cadence risk:** [if mismatch, describe]

## Seasonal Structure

- **Season length:** [N weeks]
- **Theme structure:** [single theme / metanarrative arc / variety]
- **Season shape:**

```
Week 1-2: [Phase] — [what happens]
Week 3-5: [Phase] — [what happens]
Week 6: [Phase] — [what happens]
...
```

## Operational Layer over Macro-Loops

**Loop map reference:** `game-design/loops/[slug]-loops-product.md`

For each macro-loop level identified in the loop map (and any sub-tier daily / weekly / seasonal hooks the team has within the session and progression layers), annotate the operational concerns:

### [Loop level — e.g., Daily / Weekly / Seasonal / Progression / Lifecycle]

- **Operational hook:** [the live-ops content or event activating this level]
- **Production cost per cycle:** [S / M / L in team-weeks]
- **Monetization touchpoint:** [tied to revenue how, or "none"]
- **Ethics flag:** [does this punish absence? Y/N + description]
- **Failure mode:** [retention impact if production slips]
- **Player-fantasy connection:** [pulled from loop map's macro-loop section — verify intact under ops layer]
- **Loop Decay Risk addressed?** [if `map-game-loops` flagged a Risk at this level, what does the operational layer do about it?]

(Repeat per loop level.)

## Monetization Rhythm

- **Battle pass / season pass:** [details, or N/A]
- **Store rotation:** [cadence and approach]
- **Currencies:** [list, with role of each]
- **Sale calendar:** [tied to which moments]
- **Trade-off acknowledged:** [revenue vs goodwill]

## Content Production Load

| Per-season deliverable | Producer role | Effort estimate | Sustainable? |
|---|---|---|---|
| [item] | [role] | [S/M/L weeks] | [Yes/No/Risk] |

## Risks

- [Risk 1] — [mitigation if any]
- [Risk 2]

## Open Questions

- [Question 1]
- [Question 2]

## Connection to Success Metrics

[Pull GCD Section 8 metrics. For each, name how this live-ops strategy moves it.]
```

Confirm: "May I write this to `game-design/live-ops/[slug]-live-ops-strategy.md`?"

## Output metadata to append

After the artifact template, append the **Quality Rating block** from `STANDARD-METADATA.md` (Block 1). Default the rating to `unrated`; the rating gets filled in later when the artifact has been used downstream. This addresses the toolkit-level finding that artifacts produce no quality-feedback signal.

## Quality checks before writing


- [ ] Cadence reality-checked against team capacity
- [ ] Each retention loop has a player fantasy connection, not just an engagement hook
- [ ] Each retention loop has a graceful failure mode
- [ ] Monetization rhythm includes the goodwill trade-off acknowledgment
- [ ] Content production load explicitly marked sustainable / unsustainable per item
- [ ] Risks include at least one of the common patterns (hamster wheel, treadmill, etc.)

## Anti-patterns

Do not:

- Design specific events or season themes (out of scope for this skill — that's downstream design work)
- Recommend monetization tactics that punish absence — flag them as risks instead
- Plan more than 4 seasons of content concretely; high uncertainty after that
- Skip the failure-mode field on loops — punishing live-ops loops are the most common churn driver
- Treat live-ops engagement and player fantasy as separate concerns — they must align

## Exploratory mode (`--depth`)

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md) — the agent works *with* the caller, not just *for* them.

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

- **fast** — lighter thinking-lens invocations; per-phase Plan Gates still apply; single end-of-flow refinement
- **normal** (default) — discovery preamble below, per-phase refinement loop, collaborative final review
- **deep** — everything in normal plus business-panel-lens prompts (especially Meadows on retention-loop dynamics), more aggressive research on genre cadence benchmarks

### Discovery preamble (normal+)

Before producing the strategy, ask via `AskUserQuestion`:

- *What cadence is the team actually capable of sustaining for 12 months? Be honest, not aspirational. The mismatch between aspirational and realistic cadence is the #1 live-ops risk.*
- *Which retention loop would survive a content-production downturn? If all your loops require new content, you don't have retention loops — you have a treadmill.*
- *What's the most likely failure mode — content drought, treadmill burnout, or monetization fatigue? Different failures have different mitigations.*
- *Is the live-ops cadence in service of the player fantasy, or is the player fantasy being warped to fit the cadence? (The trap is the second.)*

### Thinking lenses (normal+)

- `council-meadows` on retention loops — daily / weekly / seasonal loops interact; mapping the interactions surfaces hidden dependencies
- `council-kahneman` — teams default to the cadence of competitors, not the cadence the team can actually sustain

### Business-panel lens (deep)

- *Meadows (systems thinking):* "The retention loops are feedback loops. Where's the leverage point in this system? Often it's not where the team thinks — small changes to *what* the daily loop rewards can move retention more than larger changes to seasonal content."

### Refinement & final review

After producing the strategy, pause: "What feels wrong, overconfident, or under-explored?" Before writing/locking the final output, summarize the cadence + capacity reality + retention-loop hooks and confirm: "Ready to lock, or revise?"

When logging usage, suffix the log line with `depth=[fast|normal|deep]`.

## After completion

Recommend:

- "If `map-game-loops` was not run before this skill, run it now — the live-ops plan should reference a real macro-loop structure, not a guessed one. Invoke `map-game-loops` with the `live-ops-designer` agent active for the live-ops lens."
- "Capture monetization commitments in your project's decision log."
- "Hand off launch communication to the marketing function — out of scope for this toolkit."
