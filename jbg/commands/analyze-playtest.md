---
description: "Structures raw playtest notes, observations, and survey data into actionable design insights — grouping feedback by system, separating what players said from what their behavior meant, identifying patterns across sessions, and producing a prioritized action list. Use when the user has playtest data to analyze, wants to synthesize feedback from multiple sessions, or needs to translate player comments into design decisions. Every phase requires `ExitPlanMode` approval before work begins. Outputs a markdown report to claudedocs/analytics/[slug]-playtest-[YYYY-MM-DD].md. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal). The existing `--express` flag remains, controlling bias-check scope; `--depth` controls Socratic discovery and thinking-lens depth."
---

# Analyzing a Playtest

## Overview

This skill turns raw playtest data into a structured design report. The core principle: **what players say is data; what players do is also data; they often disagree, and the disagreement is the most valuable signal.**

The output is a prioritized, system-grouped list of insights and recommended actions. It is not a transcript or a verbatim feedback dump — it is a synthesized analysis tied back to the project's design documents.

## When to use

Activate when the user:

- Has playtest notes, session recordings, survey results, or observation logs to process
- Says "analyze this playtest," "synthesize feedback," "what did players tell us"
- Has run a focused playtest on a specific feature or system
- Needs to translate player reactions into actionable design changes

Do not use for:

- Designing the playtest itself (test plan creation, recruiting, methodology) — out of scope
- Quantitative telemetry analysis at the data-engineering level — out of scope
- Deciding whether to make a design change based on the analysis → use `explore-design-idea` after this (set commitment level to "Decided pending review" for blocker findings)

## Required input

1. **Project slug** — required.
2. **Playtest context** — captured in five parts:
   - **Build / version** tested
   - **Session count** and approximate **player count**
   - **Audience** (internal team, target players, naive playtesters, mixed)
   - **Focus** (whole game, specific system, specific feature, free play)
   - **Format** (live-observed, remote, async survey, telemetry-supplemented)
3. **Raw data** — the user provides this. Could be:
   - Pasted notes
   - A summary the user delivers verbally
   - Session-by-session bullet points
   - Survey results
4. **Documents in scope** — read GCD and any briefs covering the systems under test, so observations can be tied back to design intent.

## Express mode (--express flag)

This skill normally runs `council-kahneman` in Phase 3 to scan the team's interpretations for confirmation bias, sunk cost, availability, planning fallacy, and overconfidence before generating actions. For low-volume or low-stakes playtests, invoke with `--express` to skip the bias check:

- The skill will warn before skipping: "Bias detection is the difference between playtest data improving the design and playtest data confirming the team's existing position. Confirm skip?"
- Use only when: (a) the playtest was very small (1-2 sessions) and the data is clearly directional, (b) the team explicitly ran a bias-check session separately, or (c) the playtest was internal-team-only and limitations are already acknowledged.
- Default mode (no flag) keeps the bias check. The friction is intentional.
- Express mode still produces the Quality Rating and Rigor Audit blocks; the Rigor Audit row for `council-kahneman` should be marked `skipped` with the reason.

## Agent consultation protocol (Pattern B)

This skill produces a structured playtest report whose findings split between mechanic/system findings (game-designer) and flow/onboarding findings (ux-designer). Per [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns), it orchestrates a consult when run at `--depth normal` or `--depth deep`. Multi-agent playtest analysis catches more across the said-vs-did-vs-meant translation than single-agent.

### Default roster (decision-makers)

| Agent | Decision owned | Findings type |
|---|---|---|
| `game-designer` | Mechanic / balance / system findings, said-vs-did discipline | Primary author |
| `ux-designer` | Flow / onboarding / friction findings | Flow-related findings |

### Context-derived candidates (proposed per-call, caller approves)

| Agent | When to include |
|---|---|
| `economy-designer` | When monetization or progression issues surface in the playtest |
| `live-ops-designer` | When retention/cadence implications surface (e.g., session-end behavior) |
| `community-manager` | When playtest crosses into community-feedback territory (recorded streamer / family-room play) |
| `producer` | When the action list needs explicit assignment / capacity review |
| `editorial-director` | When narrative/story friction surfaces |

### Dispatch

Parallel default. Both Defaults observe the playtest data in parallel; producer or invoking agent compiles the role-owned action list. The embedded `council-kahneman` lens fires across all agents' interpretations. Caller can override at the roster confirmation gate.

### Cost note

Default roster: 2 dispatches. Default + all context-derived: 7. Below the >10 confirmation gate. `--depth fast` suppresses Pattern B (skip-orchestration default — single-lens game-designer for quick post-playtest reads).

### Workflow gates added by this protocol

1. **Roster confirmation gate** — fires after the existing playtest-context-confirmation step and before said-vs-did-vs-meant translation. Mandatory `AskUserQuestion` proposing Default roster + any context-derived adds (matched to what the playtest covered — e.g., a monetization-focused playtest pulls economy-designer), dispatch shape, and the skip-orchestration option (always offered).
2. **Open Question batching gate** — fires between agent return and the action-list compilation. Mandatory `AskUserQuestion` if any agent surfaced Open Questions per the [Agent-Return Contract](../../COMMAND_DESIGN_PATTERN.md#agent-return-contract-the-no-assumptions-rule).
3. **Plan Gate inheritance** — every dispatched agent operates under the Plan Gate Protocol defined above. The orchestrating skill either wraps the dispatch inside an already-approved plan (covering dispatch shape and what each agent will produce), or each dispatched agent runs its own Plan Gate before producing artifact-level work.
4. **Output requirements** — the playtest report includes:
   - `## Contributing Agents` — which agents observed which finding types
   - `## Points of Disagreement` (when surfaced) — common location: game-designer's "the mechanic worked, players misunderstood it" vs ux-designer's "the flow failed to teach the mechanic" — same observation, different ownership; surface both.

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
Playtest Analysis for [slug]:
- [ ] Slug and playtest context confirmed
- [ ] Raw data captured
- [ ] Relevant briefs and GCD sections read
- [ ] Observations grouped by system
- [ ] Said-vs-meant translations applied
- [ ] Patterns across sessions identified
- [ ] Findings prioritized
- [ ] Bias check on interpretations (council-kahneman)
- [ ] Action list produced
- [ ] Open questions for next playtest captured
- [ ] Report written
```

### Phase 1: Setup & Raw Capture

**Objective:** Confirm playtest context, capture observations verbatim, and group them against the existing system map.

**Plan must cover:**
- Playtest context (build/version, sessions, players, audience, focus, format) and any vagueness needing pushback
- Volume and structure of raw data (one block vs session-by-session for >20 observations)
- Which briefs / GCD sections / system map will be read to ground observations
- How "Surfaces an undocumented system" cases will be flagged
- **Default lens:** capture-only — no interpretation in this phase

**Work (after approval):**

*Capture playtest context.* Walk through the five context fields. If the user has them in a header or test plan, summarize them back. If they're vague, push for specifics — "internal team" is a different audience than "naive playtesters" and the analysis differs.

*Capture raw data.* Take in observations as the user provides them. If the volume is large (>20 distinct observations), suggest grouping the input session-by-session rather than as one block. For each observation, capture:

- **What was observed or said** — verbatim where possible
- **Which player or session** — for cross-referencing
- **Type** — said (verbal feedback) / did (behavior) / felt (emotional reaction, often inferred)

Do not yet interpret. Just capture.

*Group by system.* Tie each observation to a system from the system map (or a brief, if briefs exist). If an observation doesn't fit any documented system, flag it as **"Surfaces an undocumented system"** — playtest may have revealed a gap in the design docs.

**Refinement (normal+):** "What feels wrong, overconfident, or under-explored about this capture and grouping?"

---

### Phase 2: Translate & Pattern

**Objective:** Apply said-vs-did-vs-meant discipline to each observation and surface cross-session patterns.

**Plan must cover:**
- Which observations are highest-signal candidates for translation work
- Common translation pitfalls to watch (solution-language, ambiguous "too hard," silence-as-signal)
- Pattern dimensions to cross-check (recurrence, player-type splits, session arc, said-meant gaps)
- Whether Pattern B agents (game-designer / ux-designer split) are dispatched for this phase
- **Default lens:** `council-feynman` on "what did the player mean?" — strip the team's interpretation and ask what the observation alone tells you

**Work (after approval):**

*Apply said-vs-meant translation.* For each observation, especially "said" items, ask:

- **What did the player say?** — verbatim
- **What did the player do?** — behavior at the moment they said it (or didn't say it)
- **What did they probably mean?** — interpretive, but always reasoned

Common translation patterns to watch for:

- "I want X" — player names a solution. Look behind it for the underlying problem.
- "It's too hard" — could mean too punishing, too unclear, too unfair, or genuinely too hard. Distinguish.
- "It's confusing" — usually a UI/onboarding problem, sometimes a deeper system clarity problem.
- Silence on a feature the team thought was a highlight — usually means the feature didn't land. Note the absence.
- Strong emotional reactions (laughter, frustration, lean-forward) — high-signal even when verbal feedback is mild.

**Rule:** Said and Meant must be distinguished in the output. Conflating them costs the team good design data.

*Identify patterns.* Across sessions, look for:

- **Recurring observations** — same thing flagged by 2+ players is a strong signal
- **Player-type splits** — does feedback diverge by skill level, prior genre experience, or play style?
- **Session-arc patterns** — do players hit the same wall at the same point? Same delight at the same moment?
- **Said-meant gaps** — places where what players said and what they did consistently diverged

**Refinement (normal+):** "Which translations or patterns feel under-supported by the data? Which feel like the team's preferred reading?"

---

### Phase 3: Prioritize & Bias Check

**Objective:** Assign priority to each finding and run the mandatory `council-kahneman` bias scan on the team's interpretations before any actions are generated.

**Plan must cover:**
- Priority bands (Blocker / Significant / Polish / Watch-list) and how borderline calls will be handled
- Whether `--express` is active and the warning protocol if so
- Specific bias dimensions to scan (confirmation, sunk cost, availability, planning fallacy, overconfidence)
- How debiased findings will be re-integrated before Phase 4
- **Default lens:** `council-kahneman` (mandatory unless `--express` with confirmed skip)

**Work (after approval):**

*Prioritize findings.* Each finding gets a priority:

- **Blocker** — design assumption disproven; pillar or core loop affected. Demands attention before continuing.
- **Significant** — affects feel or pacing materially; likely fix this sprint.
- **Polish** — real but small; address opportunistically.
- **Watch-list** — single observation, low frequency, may not generalize. Re-test before acting.

*Bias check on interpretations (mandatory before action list).* Before generating the action list, invoke `council-kahneman` against the team's interpretations from Phase 2 and the priority assignments above. Playtest data is ambiguous; the team's reading of it is the next-most-likely place a project goes off course.

Specifically scan for:

- **Confirmation bias** — Is the team weighting observations that support their preferred design and discounting ones that contradict it? Quote specific interpretive moves where this is happening.
- **Sunk cost** — Is the team rationalizing why an already-built feature performed poorly rather than considering a redesign?
- **Availability** — Is one vivid player reaction (a tester who got loudly frustrated, a tester who lit up at one moment) being treated as representative when frequency data doesn't support it?
- **Planning fallacy** — Are the proposed actions accounting for the time/scope they'll actually require?
- **Overconfidence** — Are findings stated with more certainty than the data supports?

For each detected bias, surface the specific interpretation, name the bias, and propose a debiased version. Update the affected findings before proceeding to Phase 4.

This step is the difference between playtest data improving the design and playtest data confirming the team's existing position.

**Refinement (normal+):** "Which of these debiased findings does the team most resist? That resistance is itself a finding."

---

### Phase 4: Actions & Open Questions

**Objective:** Convert prioritized, debiased findings into a recommended action list and capture the questions for the next playtest.

**Plan must cover:**
- Which findings (Blocker / Significant) will generate action items vs which roll to watch-list
- Owner-role conventions (designer / UI / narrative / programmer team) — never name individuals
- Which briefs / GCD sections / DDRs each action will connect to
- Criteria for "open question" — what's genuinely unanswered vs answered-but-low-confidence
- **Default lens:** `council-meadows` on cross-cutting patterns — which systems are co-failing or co-delighting? (normal+)

**Work (after approval):**

*Generate action list.* For each Blocker and Significant finding, produce a recommended action with:

- **Action** — what to do
- **Owner** — who should drive it (designer, narrative, UI, programmer team — name the role, not a person)
- **Connects to** — which brief / GCD section / DDR

For Polish findings, a one-line suggestion is enough. Watch-list items become test design notes for the next playtest.

*Capture open questions.* What did this playtest *not* answer? What questions does it raise that the next test should target? These become the seed for the next playtest plan.

**Final review (normal+):** Pause: "What feels wrong, overconfident, or under-explored?" Summarize load-bearing findings (especially Blockers) and confirm: "Ready to lock, or revise?"

## Output file format

Write to `claudedocs/analytics/[slug]-playtest-[YYYY-MM-DD].md`:

```markdown
# Playtest Analysis — [Working Title]

**Project:** [slug]
**Playtest date:** [YYYY-MM-DD]
**Build / version:** [version]
**Sessions / players:** [N sessions, M players]
**Audience:** [internal / target players / naive / mixed]
**Focus:** [whole game / specific system / specific feature]
**Format:** [live-observed / remote / async / telemetry-supplemented]

## Summary

- **Blocker findings:** [count]
- **Significant findings:** [count]
- **Polish findings:** [count]
- **Watch-list items:** [count]

[One paragraph: overall takeaway. What's the single most important thing the team should know?]

## Findings by System

### [System Name]

**Connects to:** [brief or GCD section]

#### Finding: [short title]

- **Said:** [verbatim or close paraphrase]
- **Did:** [behavior at the moment]
- **Meant (interpretive):** [reasoned interpretation]
- **Frequency:** [how many sessions / players]
- **Priority:** [Blocker / Significant / Polish / Watch-list]

[Repeat per finding, grouped by system]

## Cross-Cutting Patterns

[Patterns that span multiple systems or sessions]

## Said vs. Meant: Notable Translations

[The handful of observations where the gap between what was said and what was meant is most informative — often the highest-leverage insights]

## Recommended Actions

| Action | Owner | Priority | Connects To |
|---|---|---|---|
| [action] | [role] | [Blocker/Sig] | [doc reference] |

## Open Questions for Next Playtest

- [Question 1]
- [Question 2]

## Methodology Notes

[Anything about the playtest setup that affects how the data should be weighted — e.g., "internal team only, so naive-player friction not represented"]
```

Confirm: "May I write this to `claudedocs/analytics/[slug]-playtest-[YYYY-MM-DD].md`?"

## Output metadata to append

After the artifact template, append two metadata blocks from `STANDARD-METADATA.md`:

1. **Quality Rating block** (Block 1) — default `unrated`; filled in later when the artifact is used downstream.
2. **Rigor Audit block** (Block 2) — one row per embedded critique that ran during this skill. Mark each `substantive` / `shallow` / `misleading` honestly. False rigor is more dangerous than no rigor — a `shallow` mark is a flag for human follow-up, not just a metric.

## Quality checks before writing


- [ ] Every finding tied to a specific system (or flagged as surfacing an undocumented one)
- [ ] Said and Meant fields distinct on every interpretive finding — not collapsed
- [ ] Patterns span 2+ sessions or are explicitly flagged as single-session
- [ ] Priority assigned to every finding
- [ ] Action list owners are roles (designer, UI, narrative), not vague ("the team")
- [ ] Open Questions are specific enough to design the next playtest around
- [ ] Methodology Notes flag any audience or format limits on the data

## Anti-patterns

Do not:

- Conflate "said" with "meant" — keep the columns distinct
- Treat one player's strong opinion as a pattern — frequency matters
- Recommend actions outside what the data supports
- Drop low-priority observations entirely — capture them on the watch-list for the next test
- Hide methodology limits — internal-team playtests are not naive-player playtests, and the report should say so
- Generate findings the data doesn't support to "round out" the report

## Exploratory mode (`--depth`)

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md) — the agent works *with* the caller, not just *for* them. Note: `--depth` is *orthogonal* to the existing `--express` flag. `--express` controls whether the Phase 3 bias check runs; `--depth` controls how Socratic the surrounding analysis is.

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate". The mandatory `council-kahneman` bias check in Phase 3 also applies at every depth unless `--express` is set per the warning protocol above.**

- **fast** — minimal discovery; lighter thinking-lens invocations beyond the mandatory Phase 3 bias check; per-phase Plan Gates still apply; single end-of-flow refinement
- **normal** (default) — discovery preamble below, refinement loop per phase, collaborative final review
- **deep** — everything in normal plus business-panel-lens prompts at synthesis, more aggressive cross-pattern analysis (consider `deep-research` agent if comparing this playtest to genre/audience benchmarks)

### Discovery preamble (normal+)

Before producing findings, ask via `AskUserQuestion`:

- *What did players SAY vs DO? Where do they diverge? The divergence is usually the load-bearing signal.*
- *Which finding are you most tempted to dismiss because it doesn't fit the design intent? That tension is often where the real insight is.*
- *What did the team see during the sessions that nobody is talking about now? Often the strongest signals are the ones the team isn't comfortable surfacing.*
- *Is this playtest's audience (internal / target / naive / mixed) the right audience to be drawing these conclusions from?*

### Thinking lenses (normal+ — beyond mandatory Phase 3 bias check)

- `council-feynman` on "what did the player mean?" — strip the team's interpretation and ask what the observation alone tells you (Phase 2 default lens)
- `council-kahneman` on the team's reading (Phase 3 covers this — see existing `--express` discussion)
- `council-meadows` on cross-cutting patterns — which systems are co-failing or co-delighting? (Phase 4 default lens)

### Business-panel lens (deep)

- *Drucker (customer focus):* "Are we describing what the player experienced, or what the team experienced of watching the player? Different things, often confused."

### Refinement & final review

After producing the action list, pause: "What feels wrong, overconfident, or under-explored?" Before writing/locking the final output, summarize the load-bearing findings (especially Blockers) and confirm: "Ready to lock, or revise?"

When logging usage, suffix the log line with `depth=[fast|normal|deep]`.

## After completion

Recommend:

- For Blocker findings: "Map the impact of acting on these — run `explore-design-idea` at 'Decided pending review' commitment level."
- For unresolved questions: "Plan the next playtest's focus around these."
- For findings that imply design decisions: "Document the rationale in your project's decision log once decisions are made."
