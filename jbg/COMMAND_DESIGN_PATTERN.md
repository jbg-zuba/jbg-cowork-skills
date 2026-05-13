# JBG Cowork Skill Design Pattern

> **Category-rename note (2026-05-10):** The categories formerly named `Discovery & Validation` and `Game Design` were renamed and rescoped to **`Discovery`** (anchor: OST; pre-commitment work) and **`Design`** (anchor: GCD ecosystem; post-commitment work). `prioritize-features` and `explore-design-idea` migrated from Design to Discovery. Phase markers below (Phase G "Discovery & Validation", Phase H "Game Design", etc.) preserve the original phase names — they reference the categories *as they were named when the phase ran*. The pattern guidance itself is unchanged.

This document defines the canonical pattern for **deliverable-producing skills** in the jbg-cowork-skills library. It exists so each skill body can stay focused on its domain-specific Socratic questions and methodology, rather than re-stating the shared pattern.

It does **not** apply to:

- Thinking-lens skills (these *are* the lenses): `apply-first-principles`, `destroy-assumptions`, `detect-cognitive-bias`, `map-system-effects`, `brainstorm-options`, `review-systematically`
- Convene skills (these *are* multi-perspective deliberation): multi-expert panel reviews (`/jbg:business-panel`, `/jbg:spec-panel`, `/jbg:council` — external plugins)
- Reference skills: `prioritization-frameworks`
- Pure execution / lookup: `sql-queries`
- Anchor-artifact orchestrators (the depth happens in the invoked skills) — these live in `commands/` as slash commands, not in `skills/`: `build-product-strategy`, `explore-gcd`, `explore-ost`. Historical orchestrators (`integrate-design-change`, `process-playtest-findings`, `prepare-for-launch`, `run-market-intelligence-sweep`, `run-mobile-game-runbook`, `run-liveops-game-runbook`, `run-standalone-game-runbook`, `run-pre-build-validation`, `run-post-launch-feedback-cycle`, `select-game-pm-runbook`, `kickstart-new-project`, `run-design-review-cycle`) were removed in the first-pass refocus.

---

## Core stance: "thinks *with* the caller, not *for* them"

A deliverable-producing skill in this library is **exploratory by default**. It helps the caller think critically and produce a high-quality artifact together — not just generate boilerplate from a template.

The agent leads with questions, grounds claims in research, invokes thinking lenses at decision points, refines the work iteratively with the caller, and only locks the output after a final collaborative review.

---

## Required additions to each skill

### 1. Plan Gate Protocol — `ExitPlanMode` required before each phase

**This is the load-bearing contract of every deliverable-producing skill.** Each phase (or, for flat skills, the entire workflow) begins with a Plan Gate. There are no exceptions, and no `--depth` mode collapses or skips the gate.

Before any research, analysis, drafting, or artifact work in a phase, the skill MUST execute these three steps in order:

**1. Ask unknowns first.** Use `AskUserQuestion` to resolve any load-bearing input that cannot be determined through research. Cluster questions by concern. Skip this step only if there are genuinely no unknowns — never skip to be polite or to move faster. The `--depth` flag affects *how many* questions get asked (fewer at `fast` if inputs are clear), not whether the step exists.

**2. Call `ExitPlanMode`.** Submit a structured plan. It MUST include:
   - **Knowns** — what's established so far (named sources, quoted claims, H/M/L confidence)
   - **Assumptions** — every load-bearing assumption about to be acted on
   - **Approach** — sources to search, validation method, order of work, conflict-handling
   - **Lens** — which thinking lens applies at this phase and the skeptical question it forces
   - **Open questions** — anything still uncertain the user should weigh in on at approval time
   - Plus any **Plan must cover** items specified in the phase block (skill-specific)

**3. Halt until approved.** Approval means the user accepts the plan via the `ExitPlanMode` action. **Affirmative chat replies do NOT substitute for accepting the plan.** Between submitting the plan and receiving approval, the skill does not call any tool other than `AskUserQuestion` (for clarification) or a revised `ExitPlanMode`. No research tools, no web search, no agent dispatches, no artifact-producing tools.

If the user's response materially changes knowns or assumptions, resubmit `ExitPlanMode` with the revised plan before continuing.

**Why this is in the pattern doc:** soft phrasing like "wait for caller approval" gets paraphrased by the model into a Q&A round followed by silent execution. The `ExitPlanMode` tool call is the only enforcement mechanism that consistently halts work. Skills that omit this gate produce artifacts the caller didn't actually approve.

**Phase block structure.** Each phase block in a skill should follow this compressed shape:

```markdown
### Phase N: <Name>

**Objective:** <one-liner — what this phase produces>

**Plan must cover:**
- <phase-specific bullet — load-bearing concerns to surface>
- <phase-specific bullet>
- **Default lens:** `<lens slug>` — "<skeptical question>"
- **Deep-only business-panel lenses:** <one or more named thinkers, nested as sub-bullets if multiple>

**Work (after approval):** <what the skill produces, referencing the Output Structure>

**Refinement (normal+):** "<Socratic refinement question, default: 'What feels wrong, overconfident, or under-explored?'>"
```

**Flat skills (no phases).** A skill with a single coherent artifact and no natural phase boundaries wraps its entire workflow in one phase block with one up-front Plan Gate. Do not invent phases that don't exist.

**Mode-based skills.** A skill that exposes user-facing modes (e.g., `--phase {1|2|all}`, `--mode {new|update|auto}`, `--op {init|add|edit|remove}`) treats each mutating mode as a phase requiring its own Plan Gate. Read-only modes are exempt; programmatic/primitive-call modes can defer the gate to the calling skill if its plan covers the mutation.

### 2. `--depth {fast|normal|deep}` parameter (default: `normal`)

Every deliverable-producing skill accepts a depth flag in `$ARGUMENTS`. **Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

**`--depth fast`** — Lighter research effort; minimal `AskUserQuestion` use within Plan Gates (skip the "Ask unknowns first" step only if there are no unknowns); lighter thinking-lens invocations; skip business-panel-lens prompts; single end-of-flow refinement (not per-phase); collaborative final review.

**`--depth normal`** (default) — Full research; Plan Gate "Ask unknowns first" step uses 3–4 `AskUserQuestion` calls clustering on framing, assumptions, scope; explicit research integration where claims need grounding; thinking-lens invocations at decision points; Socratic refinement loop after each phase; collaborative final review.

**`--depth deep`** — Everything in normal *plus*: business-panel-lens prompts at synthesis (1–2 most-relevant thinkers per phase from the 7-thinker panel — see § Business-panel lenses below); more aggressive research (consider invoking the `deep-research` agent for complex domains); mandatory explicit invocation of all relevant thinking lenses; propose `deep-research` agent involvement at any Plan Gate where domain complexity warrants.

### 3. `## Methodology` section

Each skill includes a brief Methodology section that references this pattern doc and names the *specific* lenses, research sources, and refinement points for its domain. It does not need to restate the pattern in full — point to this doc.

### 4. Discovery preambles (skill-specific Socratic questions)

Discovery preambles feed the Plan Gate's "Ask unknowns first" step. For each phase / major step in the skill, write 2–4 Socratic questions that probe what's known vs. assumed, what's load-bearing, what feels uncertain. Cluster them tightly and only ask about *load-bearing* assumptions. Use `AskUserQuestion` to surface them. Their answers become inputs to the `ExitPlanMode` call that follows.

Good Socratic questions for this library tend to:

- Probe the gap between what the team says and what's actually true
- Force a choice that surfaces a hidden assumption
- Invert the framing ("what would have to be true for this to be wrong?")
- Test for genericness ("would swapping the company name break this?")
- Surface who-disagrees-and-why ("would the team's most skeptical engineer push back?")

### 5. Thinking-lens invocations at decision points

Don't rely solely on auto-fire. Explicitly call out when each lens fires within the skill body:

- `apply-first-principles` — when a load-bearing claim or framing needs to be challenged from scratch
- `destroy-assumptions` — before locking a synthesis or recommendation
- `detect-cognitive-bias` — in interpretation steps, especially when the team has priors
- `map-system-effects` — when tradeoffs, growth dynamics, or feedback loops matter
- `brainstorm-options` — when option-generation needs at least 3 dimensions before collapsing

### 6. Research integration

Where claims need grounding, name the research step explicitly:

- Web search for genre / platform / category benchmarks
- `deep-research` agent for complex or unfamiliar domains
- Cite sources, label estimates vs data, surface H/M/L confidence on numerical claims

**Numbers without sources or confidence labels are placeholders, not estimates.**

### 7. Socratic refinement loop

After each phase or major step produces a draft, the agent pauses and asks the caller:

> "What feels wrong, overconfident, or under-explored?"

The agent invites redirection before proceeding. The skills that barrel forward without this loop produce technically-correct outputs that nobody trusts.

### 8. Business-panel lenses (deep mode)

The 7-thinker business panel (from `/jbg:business-panel`):

- **Christensen** — Jobs-to-be-Done; disruption; non-customer focus
- **Ries** — Validated learning; lean experiments; build-measure-learn
- **Porter** — 5 forces; value chain; cost vs. differentiation positioning
- **Collins** — Hedgehog Concept (passion × best-in-world × economic engine); BHAG; Level 5 Leadership
- **Kim & Mauborgne** — Blue Ocean; value innovation; eliminate-reduce-raise-create
- **Meadows** — Systems thinking; feedback loops; leverage points
- **Drucker** — Effectiveness vs. efficiency; customer focus; knowledge work

In `--depth deep`, each phase invokes 1–2 of these as a single-thinker lens (e.g., "Porter would ask: where in the value chain do you actually capture value?"). Match the thinker to the phase's concern. Don't run the full panel — for that, the caller follows up with `/jbg:business-panel`.

### 9. Final collaborative review

Before writing the synthesis report file (or producing the final artifact), the agent summarizes the load-bearing claims and asks:

> "Ready to lock this, or revise?"

Don't barrel into the file write.

### 10. Log usage

Append a single line to `game-design/.skill-usage-log.md` per the **Usage Log Entry block** in `STANDARD-METADATA.md`:

```
[YYYY-MM-DD] | [skill-name] | [project-slug] | [completed | abandoned | partial] | depth=[fast|normal|deep]
```

---

## Multi-Agent Patterns

Some deliverable-producing skills produce artifacts that span concerns owned by multiple specialist agents (`game-designer`, `economy-designer`, `live-ops-designer`, `creative-director`, `head-of-product`, `release-manager`, etc.). For these skills, two complementary patterns are formalized.

### Pattern A — Lens invocation (agent → skill)

A specialist agent invokes the skill, shading the artifact through that agent's perspective. The same workflow with the same questions produces a usefully different output when run through a different lens.

**Skill-side surface:** `## Recommended invoking agents` section between Methodology and Workflow, listing 2–4 valid agent lenses with what each emphasizes and what questions each prioritizes.

**Caller-side surface:** Agent definitions (`.claude/agents/[name].md`) recommend invoking the relevant skills with the agent's lens active.

### Pattern B — Orchestrated consult (skill → many agents)

A skill explicitly recruits multiple agents during its workflow, batches their open questions back to the caller, and synthesizes their contributions into one artifact with attribution and explicit disagreement notes.

**Use Pattern B when ALL of:**
- Output spans concerns owned by 2+ specialists
- Each contributing agent owns a section the others can't write authoritatively
- Synthesis (or productive disagreement) is the value, not just aggregation
- Artifact is consequential enough to justify multiple agent dispatches

**Skill-side surface — `## Agent consultation protocol` section between Methodology and Workflow, listing:**

1. **Default roster** — smallest set of agents who each own a *decision* in the artifact (decision-makers, not input sources). An agent earns a Default slot only when their absence would compromise the artifact's authorship integrity. Per-agent: name, scope, phase position, why-this-agent-owns-this-decision.
2. **Context-derived candidates** — situational specialists, input sources, and co-reviewers the skill considers per-call and proposes to the caller for approval. Per-agent: name, scope, when-to-include trigger.
3. **Default dispatch shape** — parallel unless the skill has a strong reason otherwise; caller can override per-call.
4. **Cost note** — rough token/time order of magnitude.

### Decision tree — which pattern does a skill need?

```
Q1: Does the artifact span concerns owned by 2+ specialists?
  No  → Single-perspective skill. No agent-pattern surface required.
  Yes ↓
Q2: Can a single specialist authoritatively author the WHOLE artifact,
    even if the emphasis would shift by specialist?
  Yes → Pattern A (lens) only.
  No  ↓
Q3: Does each specialist genuinely own a DISTINCT SECTION such that
    the whole artifact requires synthesis?
  Yes                               → Pattern B (orchestrate).
  Sometimes (depends on the call)   → Both patterns coexist.
                                       Caller picks per call: lens for quick runs,
                                       orchestrate for cross-domain calls.
```

### Pattern B workflow — required gates

Pattern B threads four mandatory gates into the skill's existing workflow without disrupting its Socratic backbone. **The Plan Gate Protocol (§ Required additions #1) is the outermost gate — Pattern B's roster confirmation and dispatch happen *inside* an already-approved phase plan.**

**Roster confirmation gate (after existing discovery preamble, before phase work):** Skill announces:

```
Default roster (decision-makers, will be invoked):
  - [agent A] — owns [decision]
  - [agent B] — owns [decision]
Context-derived adds I'd propose for this call (caller approves):
  - [agent C] — [reason this call surfaced this candidate]
Dispatch: parallel.
Proceed / modify roster / switch to sequential / skip orchestration / abort?
```

Caller can: confirm / add / remove / swap / change dispatch shape / skip / abort. **Phase 2 always offers a "skip orchestration" option** (pure Pattern B skills warn that skipping degrades artifact quality; Pattern A+B hybrids offer it cleanly). If proposed combined roster exceeds 10 agents, skill MUST explicitly call this out and ask the caller to confirm contextual necessity.

**Question batching gate (after agent dispatch returns, before synthesis):** Skill collects all Open Questions from all agents and surfaces them to the caller in batched `AskUserQuestion`(s). **Skill never auto-aborts on question volume** — the caller decides: answer / reduce scope / swap agents / re-dispatch / abort.

**Plan Gate inheritance gate:** Every dispatched agent operates under the Plan Gate Protocol. The orchestrating skill either (a) wraps the dispatch inside an already-approved plan that explicitly covers dispatch shape and what each agent will produce, or (b) requires each dispatched agent to run its own Plan Gate before producing artifact-level work. Option (a) is the default — the orchestrator's phase plan covers the roster, dispatch shape, and per-agent scope, so individual agents don't each re-gate. Option (b) applies only when an agent has substantial independent decision authority within its section.

**Output requirement (in the synthesis report):** Output artifact includes:
- `## Contributing Agents` — which agents contributed, what each emphasized, who was proposed but skipped (and why)
- `## Points of Disagreement` — productive disagreement captured explicitly. Surface mid-flow to the caller ONLY when disagreement actively blocks synthesis; otherwise document for the human reader.

### Agent-Return Contract (the "no assumptions" rule)

Every agent dispatch ships with this brief, verbatim or by reference:

```
You are contributing to [skill name] for [project/scope]. Your section is [X].

Return your work in this exact format:

## Contribution
[your work in the requested format]

## Open Questions
[anything you would otherwise have to assume — include context and your tentative interpretation]
[empty section is fine if no ambiguity]

## Assumptions Made
[anything you DID assume in producing the contribution, with rationale]
[empty section is fine]

Hard rule: if you would otherwise guess, surface it as an Open Question.
Do not silently assume. The orchestrator will batch all agents' Open Questions
and resolve them with the caller before synthesis.
```

This contract is the load-bearing mechanism for "subagents surface questions back to the original caller and aren't making assumptions."

### Depth-flag interaction

- **`--depth fast`** — suppresses Pattern B orchestration entirely (single-lens run via skip-orchestration). The skill still runs its existing fast-mode workflow. **The Plan Gate Protocol still applies** — `fast` reduces dispatch count and research effort, not gate enforcement.
- **`--depth normal`** — triggers Pattern B with Default roster only.
- **`--depth deep`** — triggers Default + skill-proposed context-derived candidates (still subject to caller approval at the roster gate).

### Decisions locked (2026-05-10)

1. Default = decision-maker over a distinct section; Context-derived = candidate proposed per-call for caller approval.
2. Parallel dispatch by default; per-call override (not per-skill).
3. No auto-abort on Open Question volume; caller decides.
4. >10 agents in proposed roster triggers explicit "confirm contextually necessary" callout.
5. Productive disagreement → `## Points of Disagreement` subsection; surface mid-flow only when blocking.
6. Lens-inside-orchestration: invoking lens shapes roster prioritization, not synthesis voting weight.
7. Skip-orchestration option always offered at the roster gate.

### What Pattern B does NOT replace

- **Thinking-lens skills** (`apply-first-principles`, `destroy-assumptions`, etc.) — still invoked at decision points within the skill's own workflow. Skills lean on lenses, not just agents.
- **`deep-research` agent** — still invoked ad-hoc for grounding (research, not perspective). Not a Default-roster member.
- **`/jbg:business-panel` skill** — still recommended in `## After completion` for post-hoc multi-perspective stress-test on the finished artifact.

---

## Skills with full pattern applied

### Phase A (Strategy & Market + cohort-analysis)

- `market-segment-research`
- `engagement-flywheel`
- `revenue-strategy`
- `product-strategy`
- `cohort-analysis`

### Phase B (Discovery & Validation, Game Design, Execution, remaining Analytics)

(applied via lighter surgical edits — depth flag, methodology section, discovery preamble, thinking-lens callouts)

- `ab-test-analysis`
- `analyze-playtest`
- `brainstorm-game-concept`
- `competitor-analysis`
- `create-prd`
- `design-live-ops`
- `explore-design-idea`
- `interview-script`
- `map-game-systems`
- `metrics-dashboard`
- `opportunity-solution-tree` (further enhanced in Phase C)
- `outcome-roadmap`
- `plan-sprint`
- `pre-mortem`
- `prioritize-features`
- `summarize-interview`

### Phase C (Discovery & Validation consolidation — new skills with full pattern)

The Discovery & Validation category was consolidated from 8 atomic skills + OST to 5 atomic skills + OST around an OST-centric architecture. Five prior skills — `identify-assumptions-new`, `prioritize-assumptions`, `analyze-feature-requests`, `brainstorm-experiments-new`, `brainstorm-experiments-existing` — were retired. Three new skills replaced them:

- `assumption-mapping` — replaces `identify-assumptions-new` + `prioritize-assumptions`. Scope-neutral (works for product, feature, or UX flow validation). Two phases via `--phase {1|2|all}`.
- `signal-triage` — replaces `analyze-feature-requests`. Expanded to multi-source synthesis from feature requests + (optional) `sentiment-analysis` + (optional) `cohort-analysis` + (optional) raw playtest notes.
- `design-experiments` — replaces `brainstorm-experiments-new` + `brainstorm-experiments-existing`. Rigor auto-determined per item — pretotype if no real users available, production if real users available; a single run can mix.

`opportunity-solution-tree` was further enhanced as the **persistent backbone** of the toolkit's discovery layer:

- `--mode {new|update|auto}` (default: auto) supports maintaining a tree over months/years
- Scope-neutral — product, feature, or flow — with one OST file per scope (`ost-product.md`, `ost-feature-[name].md`, `ost-flow-[name].md`)
- Feeder integration documented: `assumption-mapping` produces assumption-shaped opportunities, `signal-triage` produces signal-shaped opportunities
- Phase 4 hands off to `design-experiments` for rigorous executable specs

Meta-skill orchestrators (`run-pre-build-validation`, `run-post-launch-feedback-cycle`, `run-mobile-game-runbook`, `run-liveops-game-runbook`, `run-standalone-game-runbook`) were rewired to invoke the new skills.

### Phase D (Game Design extension — new skill with full pattern)

- `map-game-loops` (new — sibling to `map-game-systems`). Decomposes a game into Core Loop (2–3 player verbs, Carrillo's framing) → Micro-loops (5-step Trigger → Action → Result → Evaluation → Return per verb) → Macro-loops (session / progression / lifecycle). Closes with a 6-item Loop Integrity Check (Return Path / Upward Feed / Reward Schedule Fit / Session Exit / Loop Decay / Pillar Coverage) prioritized as Structural / Risk / Watch. Supports `--phase {core|micro|macro|check|all}` (default: all) and `--scope {product | feature: [name] | flow: [name]}` (default: product). The standalone `--phase check` mode runs the integrity check against an existing loop map file, making it a recurring design-review tool. Cross-references engagement-flywheel for the gameplay-loop / growth-loop boundary. References Carrillo, Cook (loops vs. arcs), Koster (fun as pattern mastery), Schell, Kim, Meadows, Bartle.

### Phase E (Game Design consolidation — `explore-design-idea` expansion)

`analyze-design-change` was retired; its capabilities (impact matrix, revision order, new decisions surfaced) folded into `explore-design-idea`. The merged skill auto-calibrates phase depth based on a `commitment level` input (early idea / leaning toward / decided pending review / executing) — pre-commit runs emphasize variant generation and fit assessment (the original `explore-design-idea` behavior); post-commit runs emphasize impact tracing (the original `analyze-design-change` behavior). Recommendation framing also calibrates: Develop / Modify / Kill / Formalize at pre-commit; Proceed-as-planned / Scope-down / Pause-and-revisit at post-commit.

Output destination changed: `game-design/explorations/[slug]-explore-[short-name]-[date].md` and `game-design/change-analyses/[slug]-change-[date].md` consolidated into `claudedocs/game-design/[slug]-[short-name]-[date].md`.

Meta-skill orchestrators rewired: `integrate-design-change` and `process-playtest-findings` now invoke `explore-design-idea` with `commitment level: Decided pending review` instead of calling the deleted `analyze-design-change`. Cosmetic After-completion references in sibling skills (`analyze-playtest`, `prioritize-features`, `run-post-launch-feedback-cycle`, `plan-sprint`) updated similarly.

### Phase F (Multi-agent patterns introduced — Strategy / Market / GTM surfaces)

Multi-agent patterns (Pattern A lens invocation + Pattern B orchestrated consult) formalized as a top-level pattern; see `## Multi-Agent Patterns` section above. The 5 skills in the Strategy / Market / GTM category received pattern surfaces in this phase:

- `competitor-analysis` — **Both** patterns. Pattern A `## Recommended invoking agents` (creative-director / head-of-product / producer / art-director). Pattern B `## Agent consultation protocol` with Default roster (head-of-product / game-designer / economy-designer) + context-derived candidates (ux-designer / art-director / community-manager / editorial-director).
- `engagement-flywheel` — **Orchestrate**. Pattern B with Default roster (head-of-product / ux-designer / live-ops-designer) + context-derived candidates (community-manager / economy-designer / game-designer / editorial-director). Sequential across phases (1 → 2 → 3); parallel within.
- `market-segment-research` — **Both**. Pattern A lens callers (head-of-product *primary* / creative-director). Pattern B Default roster (head-of-product / ux-designer) + context-derived candidates (community-manager / game-designer / editorial-director).
- `revenue-strategy` — **Orchestrate**. Pattern B Default roster (head-of-product / economy-designer / live-ops-designer) + context-derived candidates (analytics-engineer / community-manager / creative-director). Live-ops-designer owns the ethics-of-monetization decision per their agent definition.
- `product-strategy` — **Orchestrate**. Pattern B Default roster (head-of-product / creative-director / economy-designer / live-ops-designer / release-manager) + context-derived candidates (game-designer / editorial-director / producer / analytics-engineer). Largest roster in audited set; combined max = 9 (under the >10 confirmation gate).

Affected agent definitions updated with caller-side recommendations: `head-of-product.md` (new `### Recommended skill invocations` section — primary strategic lens caller for the entire category, owns audience / positioning / business-model fit / commercial-promise decisions across the audited skills), `creative-director.md` (same — vision-and-pillar lens), `producer.md` (same — execution-feasibility lens), `art-director.md` (bullet appended to existing `## Approach` — visual-landscape lens for `competitor-analysis`).

The `head-of-product` agent was added to the roster after the original audit was performed; the `pm-agent` agent referenced in earlier draft work was merged into `producer` (execution-side responsibilities) and split out into `head-of-product` (strategic synthesis-lead responsibilities). All Default-roster slots originally assigned to `pm-agent` were re-mapped to `head-of-product` because the strategic decisions in question (audience, positioning, market sizing, business-model fit, commercial promise, success metrics) are explicitly head-of-product's domain per its game-PM-specialized agent definition.

Working spec doc and audit doc preserved in `architecture/`:
- `architecture/orchestration-pattern-spec-2026-05-10.md` — original spec + 7 decisions + workflow contracts
- `architecture/audit-strategy-market-2026-05-10.md` — per-skill audit detail with decision-maker roster derivations

### Phase G (Multi-agent patterns — Discovery & Validation surfaces)

The 6 skills in the Discovery & Validation category received pattern surfaces in this phase. The category is **OST-centric**: `opportunity-solution-tree` is the persistent backbone, fed by `assumption-mapping` and `signal-triage`, and hands off to `design-experiments`. `interview-script` and `summarize-interview` support the qualitative research feeding all of the above. Pattern surfaces respect this architecture — Pattern B threading happens within each skill's existing workflow, not across skills.

- `opportunity-solution-tree` — **Orchestrate**. Pattern B Default roster maps Teresa Torres' **Product Trio** (PM + Designer + Engineer) onto the toolkit roster: head-of-product / game-designer / technical-director. Phase 3 (solutions) explicitly invokes the full Trio in parallel — the Trio is *designed* to disagree productively. Context-derived candidates: ux-designer (for `flow:` scope), live-ops-designer (retention outcomes), economy-designer (monetization outcomes), analytics-engineer (Phase 4 production-rigor anticipation), editorial-director, community-manager.
- `assumption-mapping` — **Orchestrate (with dynamic roster)**. First skill in the audit with a roster driven by user input. Default roster = head-of-product alone; the existing mandatory Phase 1 category-selection question (which of the 8 risk categories apply?) drives context-derived adds via one-to-one category→agent mapping. Most calls land at 4–6 agents based on category breadth; max all-categories = 9.
- `signal-triage` — **Orchestrate**. Default roster: head-of-product (synthesis) + community-manager (qualitative signal interpretation) + analytics-engineer (quantitative signal interpretation). First time community-manager and analytics-engineer appear as Default decision-makers — each owns a distinct signal-source interpretation no one else can authoritatively make. Single-source fallback preserved.
- `design-experiments` — **Orchestrate**. Default roster: head-of-product (pretotype rigor — XYZ hypothesis, audience + behavior + threshold) + analytics-engineer (production rigor — sample-size, SRM, guardrails, kill criteria). A single run mixes rigor levels per item.
- `interview-script` — **Lens (Pattern A only)**. First pure-Lens-only case in the audit. The artifact is genre-thin — sections (Opening / Warm-up / Core / Probing / Wrap-up) don't split into authority-by-section, so multiple agents can't co-author. Lens callers: head-of-product (primary), game-designer, ux-designer, community-manager.
- `summarize-interview` — **Single (no multi-agent surface)**. First Single-perspective case in the audit, and it's *deliberate*. The Mom-Test discipline at the skill's core actively *resists* lens-bias ("preserve the customer's exact words"). Multi-agent participation would worsen the artifact. The skill received a `## Multi-agent patterns (intentionally none)` section explaining the deliberate exclusion so future audits don't second-guess it.

Affected agent definitions updated with caller-side recommendations: `head-of-product.md` extended with D&V skills (4 new bullets in existing `### Recommended skill invocations` section), and 5 new sections added to `game-designer.md`, `technical-director.md`, `ux-designer.md`, `community-manager.md`, `analytics-engineer.md`.

Working audit doc preserved in `architecture/`:
- `architecture/audit-discovery-validation-2026-05-10.md` — per-skill audit detail with decision-maker roster derivations + cross-category roll-up

**Cross-category running total after Phase G:** 11 of 59 skills audited and pattern-surfaced (5 Strategy/Market + 6 Discovery/Validation). Default-roster decision-maker patterns confirmed:
- `head-of-product` is Default in 9 of 9 cross-domain orchestrate skills
- `game-designer`, `technical-director`, `ux-designer`, `community-manager`, `analytics-engineer` each appear as Default in at least one skill

### Phase H (Multi-agent patterns — Game Design surfaces)

The 14 skills in the Game Design category received pattern surfaces in this phase. Game Design is the largest and most internally diverse category — it includes design *production*, *governance*, *evaluation*, *iteration*, *planning*, and *operationalization* skills. Two new dynamic-roster cases surfaced (joining `assumption-mapping` from Phase G), and a new Pattern A variant ("lens-as-domain-ownership") was identified across 5 skills.

**Per-skill pattern decisions:**

- `brainstorm-game-concept` — **Orchestrate**. Default: creative-director (vision sections) + head-of-product (market sections). The GCD is a creative ↔ commercial collaboration by design.
- `map-game-systems` — **Both**. Pattern A lens callers (game-designer default / creative-director / technical-director / economy-designer / editorial-director). Pattern B Default: game-designer + technical-director + creative-director. Sibling parity with `map-game-loops`.
- `map-game-loops` — **Both**. Pattern A retained from Phase D (game-designer / economy-designer / live-ops-designer / editorial-director / art-director). Pattern B Default added: game-designer + live-ops-designer + economy-designer.
- `prioritize-features` — **Orchestrate**. Default: head-of-product + game-designer + producer. 4-axis ranking with cross-domain inputs.
- `analyze-playtest` — **Orchestrate**. Default: game-designer + ux-designer. Mechanic + flow findings split.
- `explore-design-idea` — **Both (dynamic — impact-driven roster)**. Pattern A lens callers (any specialist with a domain idea). Pattern B Default = invoking agent; context-derived adds based on impact reach. Second dynamic-roster case after `assumption-mapping`.
- `plan-sprint` — **Lens (Pattern A only)**. Producer's primary deliverable; technical-director for impl mode.
- `design-live-ops` — **Lens (Pattern A only)**. Live-ops-designer's primary deliverable; consumes `map-game-loops` macro-loop output.

> *Phase H historical note: three additional Design skills (`write-design-brief`, `record-design-decision`, `write-player-comms`) were later deleted as part of a refocusing pass — the GCD → systems → loops triad plus operational/audit skills became the primary Design surface.*

**New pattern variants formalized in Phase H:**

1. **Dynamic-roster Pattern B** — two skills demonstrate this variant: `assumption-mapping` (8-category-driven from Phase G), `explore-design-idea` (impact-driven from Phase H). The roster is generated from user input rather than fixed in the skill's `## Agent consultation protocol`. Default is single-agent (Default = invoking agent); context-derived adds map deterministically from a user-driven trigger (category / impact area).

2. **Lens-as-domain-ownership Pattern A variant** — demonstrated by `plan-sprint` and `design-live-ops` (and historically `write-design-brief`, `record-design-decision`, `write-player-comms` before they were removed). Different from `competitor-analysis`'s lens-as-emphasis-shift (where multiple agents emphasize different aspects of the *same* artifact) and from `interview-script`'s lens-as-genre-thin-script (where the artifact structure is so thin no section split exists). In lens-as-domain-ownership, **the artifact is owned by one specialist per call by domain** — producer writes implementation sprint plans, live-ops-designer writes live-ops strategies, etc. Multi-agent participation would dilute domain authority.

Affected agent definitions updated with caller-side recommendations: 8 existing-section agents extended (`head-of-product`, `creative-director`, `producer`, `game-designer`, `ux-designer`, `technical-director`, `community-manager`, `analytics-engineer`) with `#### Game Design skills` subsections. 5 agents received new sections (`live-ops-designer`, `art-director`, `economy-designer`, `release-manager`, `editorial-director`). 13 agents updated total.

**Roster revision applied during Phase H (2026-05-10):** Phase H originally referenced `narrative-director` as a context-derived candidate / Pattern A lens caller across 11 audited skills. After Phase H implementation, the agent roster changed: `narrative-director` was merged into `editorial-director` (alongside `world-builder` and `writer`) — `editorial-director` now owns the full editorial scope (brand voice, comedy craft, prompt design, host/narrator voice, microcopy, dialogue, lore, world consistency). All references to `narrative-director` across audited skills were re-mapped to `editorial-director`. The new `editorial-director.md` agent definition received a `## Recommended skill invocations` section. Editorial-director's scope is broader than the original narrative-director — it also owns prompt design, microcopy, host-script polish, brand voice, and read-aloud QA on top of story-architecture and world-building.

Working audit doc preserved in `architecture/`:
- `architecture/audit-game-design-2026-05-10.md` — per-skill audit detail with decision-maker roster derivations + cross-category roll-up

**Cross-category running total after Phase H:** 25 of 59 skills audited and pattern-surfaced (5 S/M + 6 D&V + 14 GD).

| Pattern | S/M | D&V | GD | Total |
|---|---|---|---|---|
| Orchestrate | 3 | 4 | 6 | 13 |
| Both | 2 | 0 | 3 | 5 |
| Lens only | 0 | 1 | 5 | 6 |
| Single | 0 | 1 | 0 | 1 |

`head-of-product` is Default in 10 of 16 cross-domain decision artifacts. `game-designer` is Default in GD skills (map-game-systems, map-game-loops). `creative-director` is Default in GD skills (brainstorm-game-concept, map-game-systems). `producer` appears as primary Default in `prioritize-features` and `plan-sprint` primary lens.

### Phase I (Multi-agent patterns — Data & Analytics surfaces)

The 5 skills in the Data & Analytics category received pattern surfaces in this phase. The category is small and internally-coherent — centered on `analytics-engineer`'s domain. One skill (`sql-queries`) is canonically excluded as a pure NL→SQL utility.

**Per-skill pattern decisions:**

- `metrics-dashboard` — **Orchestrate**. Default: analytics-engineer (dashboard spec format) + head-of-product (metric selection from GCD). Live-ops-designer / game-designer / ux-designer / community-manager are context-derived per metric-category.
- `cohort-analysis` — **Orchestrate**. Default: analytics-engineer (math layer) + head-of-product (verdict revision on engagement-flywheel artifact). Cross-skill verdict-revision authority preserved (matches engagement-flywheel's relevant Defaults). Live-ops-designer is Default-promotable for live-service games.
- `ab-test-analysis` — **Lens (Pattern A only)**. Analytics-engineer's primary deliverable. Verdict (ship/extend/stop) is single-author by design.
- `sentiment-analysis` — **Lens (Pattern A only)**. Community-manager's primary deliverable per their "feedback pipelines" charter. Lens-as-emphasis-shift variant.
- `sql-queries` — **N/A (excluded)**. Pure NL→SQL utility per `## When NOT to apply`. No skill-side action.

**No new pattern variants surfaced in Phase I.** All 4 in-pattern skills fit existing variants (2-agent Orchestrate × 2; lens-as-emphasis-shift × 2). Stable pattern coverage.

**Cross-skill interaction worth preserving:** `cohort-analysis` updates the `engagement-flywheel` artifact's verdict in place (similar to OST `--mode update`). Default roster on the head-of-product side is consistent across both skills, ensuring verdict-revision authority remains coherent.

**Agent definitions extended:** `analytics-engineer.md` (now Default in 4 cross-category skills + primary lens for ab-test-analysis), `head-of-product.md` (Default in metrics-dashboard + cohort-analysis + lens for ab-test-analysis + sentiment-analysis), `community-manager.md` (primary lens for sentiment-analysis), `live-ops-designer.md` (context-derived adds), `editorial-director.md` (sentiment-analysis story/world reception lens).

Working audit doc preserved in `architecture/`:
- `architecture/audit-data-analytics-2026-05-10.md` — per-skill audit detail with decision-maker roster derivations + cross-category roll-up

**Cross-category running total after Phase I:** 30 of 59 skills audited and pattern-surfaced (5 S/M + 6 D&V + 14 GD + 5 D&A).

| Pattern | S/M | D&V | GD | D&A | Total |
|---|---|---|---|---|---|
| Orchestrate | 3 | 4 | 6 | 2 | 15 |
| Both | 2 | 0 | 3 | 0 | 5 |
| Lens only | 0 | 1 | 5 | 2 | 8 |
| Single | 0 | 1 | 0 | 0 | 1 |
| N/A (excluded) | 0 | 0 | 0 | 1 | 1 |

`head-of-product` is Default in 12 of 18 cross-domain decision artifacts. `analytics-engineer` is Default in 4 cross-category skills (signal-triage, design-experiments, metrics-dashboard, cohort-analysis) — the dominant analytics-Default. `community-manager` consolidation: Default in signal-triage, primary lens for sentiment-analysis — ownership of qualitative-feedback / player-voice work.

### Phase J (Multi-agent patterns — Final-categories surfaces & library audit completion)

**Library audit complete** — all 59 skills audited and pattern-tagged. The remaining 5 categories (Critique/Review, Execution, Project Entry & Runbook Orchestrators, Cross-Cutting Workflow Orchestrators, Specialized Orchestrators) contained 29 skills, of which **25 were canonically excluded** per the `## When NOT to apply` section above (9 thinking-lens + 3 convene-* + 1 reference + 12 meta-orchestrators). The remaining **4 in-pattern skills** received pattern surfaces in this phase:

- `create-prd` — **Orchestrate**. Default: head-of-product (commercial sections) + creative-director (vision-aligned sections). Mirrors `brainstorm-game-concept`'s shape but at execution-level rather than concept-level.
- `pre-mortem` — **Orchestrate (dynamic — artifact-driven roster)**. A dynamic-roster case (joining `assumption-mapping` 8-category-driven, `explore-design-idea` impact-driven). Default = producer (synthesis lead only); context-derived adds map to risk domains across 11 specialist agents based on what's being pre-mortemed (PRD vs launch plan vs strategy doc).
- `outcome-roadmap` — **Lens (Pattern A only — emphasis-shift variant)**. Single-author transform skill. Multiple lenses available (head-of-product / creative-director / live-ops-designer / producer) but each call produces one self-contained roadmap.
- `avoid-ai-writing` — **Lens (Pattern A only — emphasis-shift variant)**. Already has internal context-profile mechanism that maps cleanly to lens callers. Editorial-director is primary; community-manager and head-of-product are secondary.

**Agent definitions extended in Phase J:** `head-of-product.md`, `creative-director.md`, `producer.md`, `editorial-director.md`, `community-manager.md` received new `#### Execution & Critique skills` subsections (or extensions). 7 additional agents (`game-designer`, `technical-director`, `release-manager`, `live-ops-designer`, `economy-designer`, `analytics-engineer`, `ux-designer`) received light context-derived additions for `pre-mortem` and `create-prd` since pre-mortem's artifact-driven roster pulls each of them in based on risk-domain.

**Cross-category running total after Phase J — library audit complete:** 33 of 59 in-pattern skills + 26 of 59 N/A-excluded skills.

| Pattern | S/M | D&V | GD | D&A | Final | Total |
|---|---|---|---|---|---|---|
| Orchestrate | 3 | 4 | 6 | 2 | 2 | **17** |
| Both | 2 | 0 | 3 | 0 | 0 | **5** |
| Lens only | 0 | 1 | 5 | 2 | 2 | **10** |
| Single | 0 | 1 | 0 | 0 | 0 | **1** |
| N/A (excluded) | 0 | 0 | 0 | 1 | 25 | **26** |
| **Total per category** | **5** | **6** | **14** | **5** | **29** | **59** |

**Final pattern variant taxonomy (5 variants in active use across the library):**

1. **Pattern B (Orchestrate, fixed roster)** — 13 skills with stable 2–5 agent Default rosters
2. **Pattern B (Orchestrate, dynamic roster)** — 3 skills (`assumption-mapping`, `explore-design-idea`, `pre-mortem`) where the roster is generated from user input (category / impact area / artifact)
3. **Pattern A (Lens, emphasis-shift variant)** — multiple lenses can invoke, each shifting which sections of the *same* artifact get most rigor (e.g., `competitor-analysis`, `interview-script`, `sentiment-analysis`, `ab-test-analysis`, `outcome-roadmap`, `avoid-ai-writing`)
4. **Pattern A (Lens, domain-ownership variant)** — 2 currently-active skills where different specialists invoke for *their domain's* artifact (`plan-sprint`, `design-live-ops`); 3 historical examples removed in a later refocusing pass (`write-design-brief`, `record-design-decision`, `write-player-comms`)
5. **Single (deliberate non-application)** — 1 skill (`summarize-interview` — Mom-Test discipline actively resists multi-agent participation)

**Plus 5 skills with both patterns coexisting** (Pattern A + Pattern B both active): `competitor-analysis`, `market-segment-research`, `map-game-systems`, `map-game-loops`, `explore-design-idea`.

**Going-forward maintenance:**

1. **New skills** added to the library should be tagged at design time per the decision tree above.
2. **Skills that change scope** (consolidation, expansion) should re-audit their pattern tag — see Phase E (`explore-design-idea` consolidation) for the precedent.
3. **Agent roster changes** (additions, merges, splits) should trigger a sweep for caller-side recommendation updates — see the `pm-agent` → `producer` + `head-of-product` and `narrative-director` → `editorial-director` consolidations for precedents.
4. **Pattern variants currently in use** form a stable taxonomy. New patterns surfaced during future audits should be added here.

Working audit doc preserved in `architecture/`:
- `architecture/audit-remaining-categories-2026-05-10.md` — final-categories audit detail with full library roll-up

---

## When NOT to apply

If a skill is purely transactional (translates input X to output Y with no judgment calls), the discovery preambles and thinking lenses add friction without insight. Examples already excluded above (`sql-queries`, `prioritization-frameworks`).

When in doubt, ask: "Does this skill produce a deliverable that requires the caller's judgment, taste, or strategic input?" If yes, apply the pattern. If no, exclude.
