# JBG Cowork Skills — Team Reference

A unified, **self-contained** game development command toolkit for Claude Cowork. **35 commands** in `commands/` — 28 atomic deliverable-producing workflows + 3 anchor-artifact orchestrators + 4 vendored utilities (`/jbg:council`, `/jbg:avoid-ai-writing`, `/jbg:business-panel`, `/jbg:spec-panel`) — organized across strategy, market research, discovery, data analytics, design, and execution for Jackbox Games. The 3 orchestrators map 1:1 to the toolkit's anchor artifacts (OST, GCD ecosystem, Product Strategy); whole-project runbooks and process-specific chains are deliberately not baked in. **No external plugin dependencies:** a slimmed 10-member `council-*` reasoning-lens roster + 15 PM/design specialist agents + `business-panel-experts` ship under `agents/`; the multi-perspective deliberation orchestrators and Avoid AI Writing are vendored under `commands/` (see `licenses/avoid-ai-writing-LICENSE.txt` for MIT attribution).

---

## Setup

Two steps. Both are one-time.

### 1. Install the plugin

Inside the **Claude Desktop app**:

1. Open **Cowork** in the sidebar.
2. Click **Customize** (top right).
3. Under **Personal Plugins**, click the **+** button.
4. Choose **Add Marketplace** and paste: `jbg-zuba/jbg-cowork-skills`
5. Once the marketplace loads, click **Install Plugin** on the `jbg` entry.

The plugin installs at user scope (available in every Cowork workspace) and also surfaces in Claude Code CLI, since both share the same plugin registry at `~/.claude/plugins/`.

Confirm it loaded by typing `/jbg:` in the Cowork sidebar — you should see 35 commands (28 atomic + 3 orchestrators + 4 vendored utilities; e.g., `/jbg:brainstorm-game-concept`, `/jbg:explore-gcd`, `/jbg:council`).

**To pull updates later:** revisit **Customize → Personal Plugins**, find `jbg-cowork-skills` in the marketplace list, and click **Update**.

### 2. Configure Global Instructions

The plugin ships with a `GLOBAL_INSTRUCTIONS.md` at the plugin root. Copy its contents into Cowork's Global Instructions so Claude knows when to reach for this plugin's commands:

1. Open `jbg-cowork-skills/jbg/GLOBAL_INSTRUCTIONS.md` and copy the full contents.
2. In Cowork, open **Settings → Claude Cowork → Global Instructions → Edit** and paste.
3. Save.

You only need to do this once per account. Commands are invoked explicitly via `/jbg:[command-name]`.

---

## What this is

This library gives you **structured workflows for the design and product-management work you already do** — drafting concepts, mapping systems, reviewing playtests, planning sprints, preparing launches. Each command is a specific kind of conversation Claude can run with you that produces a structured artifact (a doc, a plan, a review).

Commands are invoked as `/jbg:[command-name]` in Cowork (e.g., `/jbg:brainstorm-game-concept`).

**Two big ideas to know before you start:**

1. **Atomic commands** do one thing — produce one specific artifact (a Game Concept Document, a competitor analysis, a sprint plan). They're the building blocks.
2. **Orchestrator commands** chain atomic commands (`explore-ost`, `explore-gcd`, `build-product-strategy`). They handle the *sequence* and *handoffs* so you don't have to remember the right order.

When in doubt: start with an orchestrator if you're at a major project transition (new project, milestone, pivot). Reach for an atomic command if you have a specific artifact to produce.

### Socratic by default — pass `--depth` to tune

Most deliverable-producing commands in this library work *with* you, not just *for* you. They lead with clarifying questions (`AskUserQuestion`), invoke reasoning-lens agents at decision points (`council-feynman`, `council-socrates`, `council-kahneman`, `council-meadows`), and pause for a final collaborative review before locking the artifact.

Each of these commands accepts `--depth {fast | normal | deep}` (default: `normal`):

- **`--depth fast`** — minimal discovery, lighter lens invocations. Use when you've thought through the inputs already and want a quick draft.
- **`--depth normal`** (default) — full discovery preamble, refinement loop, collaborative final review. The right setting for most real work.
- **`--depth deep`** — adds business-panel-lens prompts (Christensen / Ries / Porter / Collins / Kim & Mauborgne / Meadows / Drucker) at synthesis. Use for high-stakes strategic artifacts and pre-publisher reviews.

`analyze-playtest` also supports an orthogonal `--express` flag that controls whether its embedded critique step runs. `--depth` and `--express` are independent.

The full pattern lives in `COMMAND_DESIGN_PATTERN.md` (named for historical reasons; covers the command-design pattern this toolkit uses).

---

## How to invoke

- **Slash command:** `/jbg:[command-name]` in the Cowork sidebar (e.g., `/jbg:brainstorm-game-concept`)
- **Reasoning lenses:** When a command needs a thinking lens (first-principles, assumption destruction, bias detection, systems effects), it invokes the appropriate `council-*` agent (`council-feynman`, `council-socrates`, `council-kahneman`, `council-meadows`, etc.) — 10 council members ship bundled under `agents/`.

Most commands write artifacts to the `game-design/` or `claudedocs/` directory in your Cowork workspace, organized by type:

```
game-design/
├── concepts/       (Game Concept Documents)
├── system-maps/    (system maps with dependency graphs)
├── loops/          (loop maps)
├── reviews/        (cross-document audits)
├── balance-reviews/  (conceptual balance audits)
├── sprints/        (sprint plans, design and implementation)
├── gate-checks/    (phase gate verdicts)
├── live-ops/       (live-service strategies)
├── prioritization/ (feature ranking reports)
└── explorations/   (pre-commitment idea exploration docs)
```

---

## Atomic vs Orchestrator Commands

**Atomic commands** produce one specific artifact through a guided conversation. They have:
- A defined input (slug, content, sometimes flags)
- A defined output (a markdown file at a specific path, or a verbal summary)
- A bounded conversation (5–8 phases or sections, then done)

**Orchestrator commands** chain atomic commands in sequence. They:
- Don't usually produce their own artifacts
- Invoke 2–10 atomic commands in dependency order
- Handle decision points between phases (continue / branch / stop)
- Make sure you don't skip a step or run things out of order

Both invoke the same way (`/jbg:[name]`). The split is conceptual: atomic commands are the building blocks; orchestrator commands are the workflows that chain them.

Use atomic commands when you know what you want to produce. Use orchestrator commands when you're at a transition and aren't sure what comes next.

---

# ATOMIC COMMANDS

## Strategy / Market / GTM (5 commands)

### `competitor-analysis`
**What:** Maps direct competitors and adjacent players, identifies strengths/weaknesses, surfaces differentiation opportunities.
**Inputs:** Market or platform identifier (e.g., "couch co-op party games on Steam"), prior research if any.
**Examples:**
- *"Run a competitor analysis on family-friendly party games for Switch."* → Direct competitors + adjacent + differentiators.
- *"Who else is making something similar to our concept?"* → Same skill, lighter-touch input.

### `engagement-flywheel`
**What:** Four-phase pipeline answering "how does this game build flywheel momentum?" — Phase 1 Customer Journey (linear stages, emotions, pains, aha moment, churn triggers), Phase 2 Growth Loops (which of viral/usage/collaboration/UGC/referral carry weight, with coefficients), Phase 3 Flywheel Momentum Synthesis (Strong/Latent/Missing verdict + leverage points), Phase 4 Cohort Validation (retention curves / feature adoption / churn patterns when data exists; measurement plan when not). Replaces the prior `customer-journey-map`, `growth-loops`, and `cohort-analysis` skills.
**Inputs:** Game concept + slug. Optional persona (or pulled from prior `market-segment-research` run), engagement/retention data. Optional `--phase {1|2|3|4|all}` flag (default: all).
**Outputs:** `claudedocs/strategy_and_market/[slug]-[date].md`
**Examples:**
- *"How does this game build flywheel momentum?"* → Full 4-phase pipeline with verdict.
- *"Map the player journey for a new mobile party game."* → `--phase 1` (linear journey only).
- *"What growth loops should we build into the live-service plan?"* → `--phase 2`.
- *"Cohort analysis on Q1 acquisition retention."* → `--phase 4` standalone with data.

### `market-segment-research`
**What:** Three-phase customer-research pipeline producing a single synthesis report — Phase 1 market framing + 3–5 candidate segments + **TAM/SAM/SOM sizing with top-down + bottom-up cross-check**, Phase 2 behavioral clusters + 2–3 narrative personas, Phase 3 beachhead pick + ICP. Replaces the prior `market-segments`, `user-personas`, `user-segmentation`, `beachhead-segment`, `ideal-customer-profile`, and `market-sizing` skills.
**Inputs:** Game concept + slug. Optional research and market data; uses web search for sizing benchmarks when not provided; flags inferences and uses `AskUserQuestion` to refine assumptions when data is sparse. Optional `--phase {1|2|3|all}` flag (default: all).
**Outputs:** `claudedocs/strategy_and_market/[slug]-[date].md`
**Examples:**
- *"Run market-segment research for our new family party game."* → Full 3-phase pipeline.
- *"Just size the market and give me candidate segments — `market-segment-research --phase 1` for the streaming-audience concept."* → Phase 1 produces TAM/SAM/SOM + segments.
- *"What's the SOM for a Switch couch co-op title in year 1?"* → `--phase 1` (sizing lives here now).
- *"Pick a beachhead and ICP based on what we already have — `--phase 3`."*

### `revenue-strategy`
**What:** Three-phase pipeline answering "how does this product capture value?" — Phase 1 Strategic Frame (revenue-focused BMC subset, OR Lean Canvas for early-stage hypothesis testing — `--canvas {bmc|lean|auto}`), Phase 2 Monetization Models (3–5 candidate revenue models with audience fit, unit economics, risks, validation experiments), Phase 3 Pricing Strategy (model selection, tier design, value metric, competitive positioning, Van Westendorp price sensitivity, A/B experiments). Replaces the prior `business-model`, `lean-canvas`, `monetization-strategy`, and `pricing-strategy` skills.
**Inputs:** Game concept + slug. Optional canvas mode (`--canvas {bmc|lean|auto}`), prior `market-segment-research` outputs (ICP, SOM, beachhead), competitive pricing data, willingness-to-pay surveys. Optional `--phase {1|2|3|all}` flag (default: all).
**Outputs:** `claudedocs/strategy_and_market/[slug]-[date].md`
**Examples:**
- *"Build the revenue strategy for our new live-service party game."* → Full 3-phase pipeline with BMC + monetization options + pricing.
- *"BMC for our mobile party game with cosmetic shop monetization."* → `--phase 1 --canvas bmc`.
- *"Lean canvas for a new mobile word-game concept."* → `--phase 1 --canvas lean`.
- *"What monetization options should we consider for the new mobile title?"* → `--phase 2`.
- *"Pricing strategy for a $10–20 premium party game."* → `--phase 3`.

### `product-strategy`
**What:** Three-phase pipeline producing product vision, strategy, and launch readiness — Phase 1 Product Vision (3–5 inspiring/achievable/emotional candidates, recommend one), Phase 2 9-section Strategy Canvas (vision, segments, costs, value props, trade-offs, metrics, growth, capabilities, defensibility), Phase 3 Launch Readiness (strategic success criteria, go/no-go gates, rollout shape, launch hypotheses). Replaces the prior `product-vision` and `gtm-strategy` skills (gtm's product-development-relevant pieces only — marketing channels, paid acquisition, channel-specific messaging, and PR coordination are explicitly out of scope and deferred to a marketing function).
**Inputs:** Concept + slug. Optional: prior `market-segment-research`, `revenue-strategy`, `engagement-flywheel` outputs. Optional `--phase {1|2|3|all}` flag (default: all).
**Outputs:** `claudedocs/strategy_and_market/[slug]-[date].md`
**Examples:**
- *"Build the full product strategy for [project]."* → Full 3-phase pipeline.
- *"Help me articulate the vision for [project] in a way that motivates the team."* → `--phase 1`.
- *"Build the product strategy canvas for [project]."* → `--phase 2`.
- *"What does launching successfully look like for [project]?"* → `--phase 3`.

---

## Discovery (7 commands)

> **Anchor artifact: the OST (4 layers — Outcome → Opportunity → Solution → Hypothesis).** Discovery skills operate on the Opportunity Solution Tree (Teresa Torres) or its inputs — work that's *still in motion*: outcomes being framed, opportunities being surfaced, candidate solutions being ideated, hypotheses being tested. The OST is persistent (one tree per scope, maintained over months/years). Each layer has its own exploratory skills, plus a tree-mechanics primitive (`opportunity-solution-tree`) that handles CRUD operations and a guided orchestrator (**`/jbg:explore-ost`** in `commands/`) that walks all layers with skill-routing per decision point.
>
> **Primary entry point: `/jbg:explore-ost`.** For deliberate OST sessions (project kickoff, sprint reviews, post-launch feedback cycles, phase transitions), start there. The orchestrator routes to the layer-specific skills below at decision points. For quick programmatic operations (single-node add/edit/remove), call `opportunity-solution-tree --op` directly.
>
> **The line to Design is fluid.** Locked opportunities migrate into the GCD ecosystem (Design); invalidated designs come back to the OST. Discovery and Design are state containers for the same underlying work — pre-commitment vs post-commitment. Qualitative-research instruments that *feed* Discovery (`interview-script`, `summarize-interview`) live in Data & Analytics; backlog ranking with framework selector (`prioritize-features`) lives in Execution.

### Outcome layer

#### `define-outcomes`
**What:** Helps the caller frame a high-quality Outcome statement for the OST. Pulls from available sources (GCD Section 8 success metrics, product-strategy Phase 3 launch readiness, post-launch metric drift, stakeholder priorities), drafts 2–3 candidate Outcomes, applies quality checks (specific / measurable / time-bound / anchored / honest / right-scope), and recommends one. Pattern B with head-of-product, game-designer, analytics-engineer.
**Inputs:** Project slug, scope (product / feature / flow), optional source hint.
**Outputs:** `claudedocs/discovery/[slug]-outcomes-derivation-[date].md` (derivation log) + an Outcome statement ready to feed `opportunity-solution-tree --op init` or `--op add --layer outcome`.
**Examples:**
- *"What outcome should we be optimizing for this new mobile concept?"* → fresh Outcome from GCD Section 8 + product-strategy.
- *"The current Outcome feels stale — re-frame it."* → existing Outcome refined.
- *"Post-launch retention dropped — what's the right Outcome now?"* → re-framed from cohort-analysis / sentiment-analysis output.

### Opportunity layer

#### `assumption-mapping`
**What:** Two-phase pipeline that surfaces and prioritizes risky assumptions at any scope (product, feature, or UX flow). Phase 1 surfaces assumptions across 8 risk categories (Value, Usability, Viability, Feasibility, Ethics, GTM, Strategy & Objectives, Team) — the discovery preamble asks which categories apply to the stated scope. Phase 2 prioritizes via Impact × Risk matrix and seeds experiment ideas for top items. Use **pre-experience** when no real users exist yet for the scope.
**Inputs:** Project slug, scope (`product` / `feature: [name]` / `flow: [name]`), concept-or-feature-or-flow description.
**Outputs:** `claudedocs/discovery/[slug]-assumptions-[scope]-[date].md`. OST-ready (assumption-shaped Opportunities; fold via `explore-ost --layer opportunities` or direct `opportunity-solution-tree --op add`).
**Examples:**
- *"What could go wrong with this mobile party-game concept?"* → `--scope product`
- *"Should multiplayer be queue-based or browse-based? Map the assumptions."* → `--scope feature: online-multiplayer`
- *"What are we assuming about the matchmaking-entry UX flow?"* → `--scope flow: matchmaking-entry`

#### `signal-triage`
**What:** Synthesizes post-launch / mid-production signals into a thematically-organized, prioritized Opportunity backlog ready for OST. Consumes any combination of: raw feature requests, `sentiment-analysis` output, `cohort-analysis` output, raw playtest notes. Surfaces contradictions across sources rather than hiding them. Use **post-experience** when real signal data is available.
**Inputs:** Project slug, outcome being optimized, signal sources available.
**Outputs:** `claudedocs/discovery/[slug]-signal-triage-[date].md`. OST-ready (signal-shaped Opportunities).
**Examples:**
- *"Process this month's community feedback into opportunities."*
- *"Synthesize Steam reviews + retention cohort + Discord feature requests into a unified backlog."*

### Solution layer

#### `ideate-solutions`
**What:** Takes an Opportunity and generates 3–5 candidate Solutions across at least 2 dimensions (direct fix / system-level / sidestep / pivot / reframe), each with a hypothesis seed in XYZ form ("If we ship X, then Y population will Z"). Light fit-check per candidate (pillar / audience / system / risk). Recommends top 1–2 for downstream pressure-testing or experiment design. Pattern B with game-designer, head-of-product, creative-director.
**Inputs:** Project slug, target Opportunity (OST node ID or statement + parent Outcome), optional constraint context.
**Outputs:** `claudedocs/discovery/[slug]-solutions-[opportunity-id]-[date].md`. Candidates ready to feed `explore-ost --layer solutions` or `opportunity-solution-tree --op add --layer solution`.
**Examples:**
- *"Players quit after first match — what could we do?"* → 3–5 candidates with hypothesis seeds.
- *"Brainstorm Solutions for OPP-007 from our product OST."* → reads Opportunity from tree, generates candidates.

#### `explore-design-idea`
**What:** Evaluate any design idea — net-new exploration *or* iteration on an existing design — through structured pressure-testing. The skill auto-calibrates phase depth based on **commitment level** (early idea / leaning toward / decided pending review / executing): early-stage runs emphasize variant generation and fit assessment; late-stage runs emphasize impact tracing across affected design docs (impact matrix, revision order, new decisions forced). Single unified workflow with 4 phases: Capture → Variants → Fit + Impact → Recommendation. Recommendation framing also calibrates: pre-commit produces Develop / Modify / Kill / Formalize; post-commit produces Proceed-as-planned / Scope-down / Pause-and-revisit. Embeds `brainstorm-options` mid-flow when variants are warranted. Post-commitment runs hand off into the Design ecosystem by re-running `/jbg:explore-gcd` on the affected layers, often paired with `map-system-effects` for 2nd-order effects.
**Inputs:** Project slug, idea short-name, the idea itself, commitment level (asked in Phase 1).
**Outputs:** `claudedocs/discovery/[slug]-explore-[short-name]-[date].md`
**Examples:**
- *"What if we added a pet-companion system to [project]?"* → Phase 1 captures commitment as "Early idea"; emphasis on variants + fit assessment; Develop/Modify/Kill verdict.
- *"We're pivoting from time-pressured to turn-based — map the impact."* → Phase 1 captures commitment as "Decided pending review"; emphasis on impact matrix + revision order; Proceed/Scope-down/Pause verdict.

### Hypothesis layer

#### `design-experiments`
**What:** Designs validation experiments for Hypotheses (the 4th OST layer). Rigor is auto-determined per item: pretotype rigor (Lean Startup XYZ-hypothesis pretotypes — landing pages, Wizard of Oz, Concierge MVPs) for items with no real users yet; production rigor (A/B test design with sample size, SRM, guardrails, kill criteria) for items with real users available. A single run can mix rigor levels — useful mid-production.
**Inputs:** Project slug, Hypotheses to validate (typically Hypothesis nodes from the OST or items from `assumption-mapping`), per-item user-availability context.
**Outputs:** `claudedocs/discovery/[slug]-experiments-[date].md`. Experiment spec is referenced from Hypothesis node via `experiment_ref` field; the spec itself lives outside the OST.
**Examples:**
- *"Design experiments for the seeded items from yesterday's assumption mapping."*
- *"Build A/B specs for the top 3 Hypotheses in our product OST."*

### Tree mechanics (primitive)

#### `opportunity-solution-tree`
**What:** Tree-mechanics primitive for the OST. Provides CRUD operations: `--op {init|read|add|edit|remove|validate}` with per-layer schemas (Outcome / Opportunity / Solution / Hypothesis). Strict-tree only (each child has exactly one parent; cascade-delete on remove). Not exploratory — for guided sessions with skill-routing per layer, use **`/jbg:explore-ost`** instead.
**Inputs:** Project slug, scope, `--op` + operation-specific parameters per layer schema.
**Outputs:** `claudedocs/discovery/[slug]-ost-[scope].md` (markdown with YAML node blocks; one tree per scope; dateless filename since the tree is updated in place over months/years).
**Examples:**
- *"Add this Opportunity to OPP-005's parent Outcome."* → `--op add --layer opportunity --parent OUT-001`
- *"Remove SOL-003 and everything under it."* → `--op remove --node SOL-003` (cascade confirmed interactively).
- *"Validate the product OST integrity before milestone review."* → `--op validate --scope product`

---

## Data & Analytics (7 commands)

### `ab-test-analysis`
**What:** Analyzes A/B test results with statistical significance, sample size validation, ship/extend/stop verdict.
**Inputs:** Experiment data, hypothesis, target metric.
**Outputs:** `claudedocs/analysis/[slug]-ab-test-[date].md`
**Examples:**
- *"Did the new tutorial flow A/B test reach significance?"*

### `sql-queries`
**What:** Generates SQL from natural language. Supports BigQuery, PostgreSQL, MySQL.
**Inputs:** Plain-English question, schema info.
**Outputs:** Generated SQL returned in conversation; optionally archive to `claudedocs/analysis/[slug]-sql-[topic]-[date].sql`.
**Examples:**
- *"Write a query to find players who completed onboarding but didn't return on D2."*

### `metrics-dashboard`
**What:** Defines a product-metrics dashboard — key metrics, data sources, visualization types, alert thresholds.
**Inputs:** Concept, success-metric goals (typically from GCD Section 8).
**Outputs:** `claudedocs/analysis/[slug]-metrics-dashboard-[date].md`
**Examples:**
- *"Spec the post-launch dashboard for the mobile title."*

### `cohort-analysis`
**What:** Computes cohort retention curves (D1/D7/D30/D90), feature adoption trends, churn patterns, and growth-loop health metrics from real engagement data — post-launch only. Updates the `engagement-flywheel` verdict (Strong / Latent / Missing) when data warrants. Restored as its own skill (it had been folded into `engagement-flywheel` Phase 4 during an earlier consolidation; the post-launch / data-driven nature fits Data & Analytics better).
**Inputs:** Slug + engagement data (cohort spreadsheets, retention numbers, feature usage logs, sharing/referral counts). Optional: prior `engagement-flywheel` run for explicit verdict revision.
**Outputs:** `claudedocs/analysis/[slug]-cohort-[date].md`
**Examples:**
- *"Cohort analysis on Q1 acquisition retention."*
- *"Validate the flywheel verdict for [project] now that we have 90 days of data."*
- *"What's the D7/D30 retention for the Twitch-acquired cohort vs the store-acquired cohort?"*

### `sentiment-analysis`
**What:** Analyzes user feedback (reviews, surveys, social) for sentiment patterns, JTBD signals, satisfaction themes.
**Inputs:** Raw feedback data, time period.
**Outputs:** `claudedocs/analysis/[slug]-sentiment-[date].md`
**Examples:**
- *"Analyze the last 30 days of Steam reviews for [title]."*
- *"What's the sentiment pattern in our Discord feedback this season?"*

### `analyze-playtest`
**What:** Structures playtest observations using said-vs-did-vs-meant translation, system-grouped findings, role-owned action list. Qualitative-data synthesizer — the playtest analog to `cohort-analysis` (quantitative) and the playtest peer of `sentiment-analysis` / `summarize-interview` (other qualitative synthesizers). Embeds `detect-cognitive-bias` to scan team interpretations. Supports `--express`. Output is consumed downstream by `signal-triage` (Discovery) for OST-ready opportunity surfacing; for Blocker findings warranting design changes, hand off to `explore-design-idea` at high commitment level.
**Inputs:** Project slug, playtest context (build, sessions, audience, focus, format), raw playtest data.
**Outputs:** `claudedocs/analysis/[slug]-playtest-[date].md`
**Examples:**
- *"Process the findings from yesterday's playtest."*
- *"What did the family playtest tell us about onboarding?"*

### `interview-script`
**What:** Creates a structured customer-interview script with JTBD probing, warm-up, core, wrap-up. Follows The Mom Test (no leading questions, no pitching, focus on past behavior). Qualitative-research instrument that feeds Discovery (the OST) via downstream synthesis.
**Inputs:** Research goal, target persona.
**Outputs:** `claudedocs/analysis/[slug]-interview-script-[date].md`
**Examples:**
- *"Build an interview script for talking to streamers about co-op games."*

### `summarize-interview`
**What:** Structures an interview transcript into JTBD-tagged summary with satisfaction signals and action items. Qualitative-research synthesis — output typically lands in Discovery's OST as new opportunities or evidence on existing ones.
**Inputs:** Interview transcript or notes.
**Outputs:** `claudedocs/analysis/[slug]-interview-summary-[date].md`
**Examples:**
- *"Summarize this interview from the family playtest."*

---

## Design (4 commands)

> **Anchor artifact: the GCD ecosystem (GCD + system map + loop map) + the live-ops layer on top.** Design skills produce the foundational design triad and the operational live-ops layer — work that's *been decided and locked in* and guides future production. The GCD names player fantasy, pillars, audience, tone, monetization, and success metrics; the system map and loop map decompose it structurally; `design-live-ops` plans the post-launch operational shape on top. **Cross-functional execution work** (sprint planning, gate audits, PRDs, roadmaps, risk analysis, backlog ranking) **lives in Execution.** **Review / audit work** is delegated to external panel-review skills (e.g., `/jbg:spec-panel`, `/jbg:council`) — pass game-specific dimensions in the prompt.
>
> **The line to Discovery is fluid** (see Discovery above). The GCD is the anchor that locked opportunities migrate *into*; if invalidated, the work returns to the OST. The three foundational Design skills (`brainstorm-game-concept`, `map-game-systems`, `map-game-loops`) produce the GCD-ecosystem artifacts through an exploratory activity — these are marked as bridges below.

### `brainstorm-game-concept`
*Bridge — exploratory activity that produces the foundational Design artifact (the GCD).*
**What:** Guides authoring of a Game Concept Document (GCD) through 8 sections: Premise, Player Fantasy, Genre/Market, Pillars, Audience, Tone, Monetization, Success Metrics.
**Inputs:** Project slug (kebab-case), working title, premise.
**Outputs:** `game-design/concepts/[slug]-concept.md`
**Examples:**
- *"I have an idea for a new family party game. Help me write the concept doc."*
- *"Walk me through a GCD for [working title]."*

### `map-game-systems`
*Bridge — exploratory mapping that produces a Design-canonical artifact (the system map).*
**What:** Decomposes a GCD into pillar systems + supporting systems + dependency graph (Mermaid) + risk-flagged design order. Sibling to `map-game-loops` — systems are nouns (implementation substrate); loops are verbs + time (player behavior).
**Inputs:** Project slug (must reference an existing GCD or capture premise inline).
**Outputs:** `game-design/system-maps/[slug]-system-map.md`
**Examples:**
- *"Map the systems for [project]."*
- *"What should we design first?"* → Skill builds the dependency graph and ranks design order.

### `map-game-loops`
*Bridge — exploratory mapping that produces a Design-canonical artifact (the loop map).*
**What:** Decomposes a game into its behavioral loop structure: **Core Loop** (2–3 primary verbs the player performs moment-to-moment, per Richard Carrillo's *The Role of a Great Game Designer* — verbs must pass the player-performs / present-tense / removing-breaks-pillar test), **Micro-loops** (5-step cyclical decomposition per verb: Trigger → Action → Result → Evaluation → Return), and **Macro-loops** (session, progression, lifecycle wrappers). Closes with a 6-item integrity check (Return Path / Upward Feed / Reward Schedule Fit / Session Exit / Loop Decay / Pillar Coverage), prioritized as Structural / Risk / Watch. The standalone `--phase check` runs the integrity check against an existing loop map — useful as a recurring design-review tool. Sibling to `map-game-systems`.
**Inputs:** Project slug, scope (`product` / `feature: [name]` / `flow: [name]`), GCD reference. Optional: existing system map (cross-referenced during integrity check).
**Outputs:** `game-design/loops/[slug]-loops-[scope].md`
**Examples:**
- *"What's the core loop of [project]? Are there 2 verbs or 3?"* → `--phase core`
- *"Map the loops for the new mobile party game from end to end."* → full pipeline
- *"Our retention is decaying mid-sprint — run a loop integrity check on the existing map."* → `--phase check`
- *"Map the multiplayer matchmaking loop, not the whole game."* → `--scope feature: online-multiplayer`

### `design-live-ops`
**What:** Strategic live-service plan — cadence, seasonal structure, retention loops (daily/weekly/seasonal), monetization rhythm, content production load, risks (hamster wheel, treadmill).
**Inputs:** Project slug, GCD with live-service monetization, team capacity context.
**Outputs:** `game-design/live-ops/[slug]-live-ops-strategy.md`
**Examples:**
- *"Design the live-ops strategy for [project]."*
- *"Plan the seasonal cadence for our live-service game."*

---

## Execution (5 commands)

> **Cross-functional PM execution tools** — specs, roadmaps, risk analysis, backlog ranking, sprint cadence, and gate transitions. These run *the project*, not the design itself. They consume design context from the GCD ecosystem but their output is execution-flavored (PRDs for cross-team review, sprint plans for the next two weeks, gate verdicts for phase transitions).

### `create-prd`
**What:** Creates a Product Requirements Document using an 8-section template (problem, objectives, segments, value props, solution, release planning, etc.). Cross-functional, for publisher/exec audience.
**Inputs:** Project slug, scope of what the PRD covers.
**Examples:**
- *"Write the PRD for [project] for the publisher review."*

### `outcome-roadmap`
**What:** Transforms an output-focused roadmap into outcome statements that describe user/business impact rather than feature lists. Quarter or year scale.
**Inputs:** Existing roadmap or initiative list.
**Examples:**
- *"Turn this Q3 feature list into an outcome roadmap."*

### `pre-mortem`
**What:** Risk analysis on a PRD or launch plan. Categorizes as Tigers (real), Paper Tigers (overblown), Elephants (unspoken).
**Inputs:** PRD, launch plan, or strategy doc.
**Examples:**
- *"Pre-mortem on our Q3 launch plan."*
- *"What are the Tigers we should be worrying about?"*

### `prioritize-features`
**What:** Scores and ranks a backlog of candidate items (features, opportunities, ideas) using a selected prioritization framework. Defaults to Jackbox's design-tier **4-axis** (Player Value × Strategic Fit × Design Complexity × Risk). Supports `--framework {4-axis|opportunity-score|ICE|RICE}` to swap rubrics; documents 5 additional reference frameworks (Kano, MoSCoW, Eisenhower, Impact vs Effort, Risk vs Reward, Weighted Decision Matrix) for manual application. Absorbs the prior `prioritization-frameworks` reference doc — one active skill instead of two.
**Inputs:** Project slug, backlog (5+ items), optional `--framework`, constraint context, framework-specific data (e.g., survey results for Opportunity Score).
**Outputs:** `game-design/prioritization/[slug]-priorities-[date].md` (template adapts to the framework's axes).
**Examples:**
- *"Rank these 12 features for our next milestone."* → defaults to 4-axis.
- *"Apply RICE to our live-ops content backlog."* → `--framework RICE`.
- *"We have customer survey data — what's the top opportunity?"* → `--framework opportunity-score`.
- *"Which prioritization framework should I use for this backlog?"* → walks through the selection table, then runs the chosen framework.

### `plan-sprint`
**What:** Plans a sprint in two modes: **design** (default — design-tier work, capacity-aware allocation, 70–80% cap) or **implementation** (engineering execution, phased plan, per-task acceptance criteria, risk register). Sits in Execution because the activity is *running the project on a cadence* regardless of which tier the sprint plans.
**Inputs:** Mode (`design` or `implementation`), project slug, sprint number, duration, capacity.
**Outputs:** Design → `game-design/sprints/[slug]-sprint-NN.md`; Implementation → `[slug]-sprint-NN-impl.md`
**Examples:**
- *"Plan our next design sprint."* → Design mode.
- *"Translate this PRD into an engineering sprint plan."* → Implementation mode.

---

## Reasoning lenses (bundled agents)

When a command needs a thinking lens, invoke the appropriate `council-*` agent — all 18 ship under `agents/` and are available as subagents:

- First-principles → `council-feynman`
- Assumption destruction → `council-socrates`
- Cognitive bias detection → `council-kahneman`
- Systems thinking & feedback loops → `council-meadows`
- User-centered options generation → `council-rams`
- Tail risk / antifragility → `council-taleb`
- Adversarial strategy → `council-sun-tzu`

Multi-expert panel reviews ship bundled too: `/jbg:spec-panel` (Wiegers / Adzic / Cockburn / Fowler / Nygard — vendored from SuperClaude), `/jbg:business-panel` (Christensen / Porter / Drucker / Godin / Kim & Mauborgne / Collins / Taleb / Meadows / Doumont — vendored from SuperClaude), `/jbg:council` (10-member historical-thinker deliberation across the bundled `council-*` roster).

For AI-writing audits, use `/jbg:avoid-ai-writing` (vendored — see `commands/avoid-ai-writing-LICENSE.md`).

---

# ORCHESTRATOR COMMANDS

> The 3 orchestrators live in `commands/` as flat slash-command `.md` files (one per command, e.g., `commands/explore-gcd.md`). They're invoked the same way as atomic skills — `/jbg:[name]` or natural language — but they're structurally separated from atomic skills because they chain other skills rather than producing their own artifact.

The 3 commands map 1:1 to the toolkit's anchor artifacts — the OST (Discovery), the GCD ecosystem (Design), and the Product Strategy synthesis (Strategy). Each is a guided multi-layer session for building or maintaining its anchor artifact. The toolkit deliberately doesn't include whole-project runbooks or process-specific orchestrators — chain skills directly in conversation when broader scope is needed.

**Every orchestrator logs its invocation** to `game-design/.skill-usage-log.md` so the team can see what's getting used and what isn't.

## Anchor-artifact orchestrators (3 commands)

### `explore-ost`
**What:** Guided OST session walking 4 layers (Outcome → Opportunity → Solution → Hypothesis) with CRUD-with-skill-hooks at each layer (add new / refine existing / remove existing — single or multi-select). Calls `opportunity-solution-tree` for tree-mechanics primitives and routes to `define-outcomes`, `assumption-mapping`, `signal-triage`, `interview-script` + `summarize-interview`, `ideate-solutions`, `explore-design-idea`, and `design-experiments` at decision points. Supports `--layer {outcomes|opportunities|solutions|hypotheses|all}` (default: all).
**When to use:** Deliberate OST sessions — project kickoff, sprint reviews, post-launch feedback cycles, phase transitions, whenever the OST needs structured refinement.
**Examples:**
- *"Let's open a discovery session for the new mobile concept."*
- *"Walk the OST for online-multiplayer — we just had a playtest."*
- *"Add Opportunities to OUT-002 only — `explore-ost --layer opportunities`."*

### `explore-gcd`
**What:** Guided 3-layer GCD-ecosystem session — GCD foundation → System map → Loop map — with use-existing/refine/re-do/skip per layer. Calls Design skills (`brainstorm-game-concept`, `map-game-systems`, `map-game-loops`) at decision points. Supports `--layer {gcd|systems|loops|all}` (default: all).
**When to use:** Deliberate GCD-ecosystem sessions — project kickoff (handles new-project case as fresh-tree first run), milestone refresh, integrating a major change, or whenever the foundational design artifacts need structured maintenance.
**Examples:**
- *"Let's open a design session for the new mobile concept."*
- *"Refresh the GCD's monetization section — `explore-gcd --layer gcd`."*
- *"Map the loops for the new feature — `explore-gcd --layer loops`."*

### `build-product-strategy`
**What:** Guided 5-layer Product Strategy session — Competitive context → Market understanding → Engagement model → Revenue model → Product Strategy synthesis. Per-layer menu: use existing artifact / refresh / run from scratch / skip. Routes to the 5 Strategy & Market skills (`competitor-analysis`, `market-segment-research`, `engagement-flywheel`, `revenue-strategy`, `product-strategy`); Layer 5 is the synthesis that integrates upstream layers into vision + 9-section canvas + launch readiness. Supports `--layer {competitive|market|engagement|revenue|synthesis|all}` (default: all).
**When to use:** Deliberate Product Strategy sessions — project kickoff, pre-launch, quarterly strategic refresh, after a major pivot.
**Examples:**
- *"Let's build the product strategy for [project]."*
- *"Quarterly strategy refresh — `build-product-strategy --slug [project]`."*
- *"Just refresh the revenue model — `build-product-strategy --layer revenue`."*

---

# Quick Start Scenarios

**"I have a new game idea."**
→ `explore-gcd` for the foundational design ecosystem. Pair with `explore-ost` to start framing outcomes / opportunities, and `build-product-strategy` for market + revenue + strategy synthesis if those matter at kickoff.

**"I'm in the middle of a project. We just decided to pivot a major mechanic."**
→ Run `explore-design-idea` at "Decided pending review" or "Executing" commitment level for impact analysis + `map-system-effects` for 2nd-order effects. Then re-run `explore-gcd` on the affected layers to fold the change in.

**"We just ran a playtest."**
→ `analyze-playtest` for structured findings. For Blockers warranting design changes, run `explore-design-idea` at "Decided pending review" commitment.

**"We're approaching a milestone. Are we in good shape?"**
→ `/jbg:spec-panel` against the GCD ecosystem (pass game-specific dimensions in your prompt).

**"We have a 'what if we added X?' idea."**
→ `explore-design-idea` (pre-commitment vetting).

**"We're 30 days from launch."**
→ `pre-mortem` against the launch plan, `/jbg:spec-panel` for a multi-expert readiness review, and `/jbg:council` for high-stakes pushback. Hand the synthesis to the marketing function for comms authoring.

**"We just shipped. Now what?"**
→ Monthly: `sentiment-analysis` (+ optional `cohort-analysis`) → `signal-triage` → `explore-ost --layer opportunities` to fold opportunities into the product OST → optionally `design-experiments` for production-rigor specs on top hypotheses.

**"I need to capture a design decision."**
→ Document in your project's decision log. For decided changes that ripple, run `explore-design-idea` (high commitment) + `map-system-effects` to surface impact before folding via `explore-gcd`.

**"I'm writing strategy work for a publisher pitch."**
→ `build-product-strategy` for the full synthesis, or individual Strategy skills (`product-strategy`, `revenue-strategy`, `market-segment-research`, `engagement-flywheel`, `competitor-analysis`) directly. Then `/jbg:business-panel` to stress-test.

**"I have a list of 30 feature ideas competing for our next milestone."**
→ `prioritize-features`.

**"I need to make a high-stakes call and want pushback."**
→ `/jbg:council` (multi-perspective deliberation across the bundled 10-member council).

---

*Last updated: 2026-05-08. Maintainer: Mike Zuba (mikezuba@jackboxgames.com).*
