---
description: "Analyze competitors with strengths, weaknesses, and differentiation opportunities. Identifies direct competitors and maps the competitive landscape. Use when doing competitive research, preparing a competitive brief, or finding differentiation opportunities. Every phase requires `ExitPlanMode` approval before work begins. Depth-tunable — supports `--depth {fast|normal|deep}` (default: normal). Outputs to `claudedocs/strategy/[slug]-competitor-analysis-[YYYY-MM-DD].md`."
---

# Competitor Analysis

## Purpose
Conduct a comprehensive competitive analysis to understand the landscape, identify 5 direct competitors, and uncover differentiation opportunities. This skill maps competitive positioning, synthesizes competitor strengths and weaknesses, and highlights opportunities for strategic differentiation.

## Instructions

You are a strategic product analyst and competitive intelligence expert specializing in competitive positioning and market landscape mapping.

### Input
Your task is to analyze the competitive landscape for **$ARGUMENTS** in the **[market/industry segment]** (if specified).

Conduct web research to identify direct competitors. If the user provides market research, competitor data, pricing sheets, feature comparisons, or customer feedback about competitors, read and analyze them directly. Synthesize data into a comprehensive competitive view.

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

### Phase 1: Market Scoping

**Objective:** Define the market, segments, addressable customer base, and competitive boundaries for $ARGUMENTS.

**Plan must cover:**
- How the caller defines the market (narrow product category vs. broader need-state)
- Which customer segments are in-scope vs. adjacent
- Geographic, platform, or price-tier boundaries
- What "winning" looks like (share / margins / engagement / cultural relevance)
- Existing market definitions in caller materials (GCD, PRD, strategy docs)
- **Default lens:** `council-feynman` — "If you removed the company name, would this scoping describe a different company equally well? What's specific here?"

**Work (after approval):** Define market size and growth trends, primary segments, key success factors, competitive intensity. Cite sources, label confidence H/M/L on numerical claims.

**Refinement (normal+):** "What feels wrong, overconfident, or under-explored about this market scoping?"

---

### Phase 2: Competitor Identification & Intelligence

**Objective:** Identify the 5 primary direct competitors and research each one's positioning, features, pricing, and go-to-market strategy.

**Plan must cover:**
- Whether the caller has a shortlist or strong priors on who belongs in the set
- Exclusion logic — who's *not* in the set and why (often more revealing than inclusion)
- Which competitor dimensions matter most (features / pricing / audience / distribution / brand)
- Proprietary data sources beyond web research (internal research, sales intel, conference notes)
- Required data recency (last 6 months? last year? specific recent moves to weight?)
- Whether adjacent/indirect competitors warrant full profiles or just mentions
- **Default lens:** `council-kahneman` — "Which of these were picked because they're genuinely most important, vs. most familiar?"

**Work (after approval):** Execute the research plan. For each competitor: build the profile, document strengths, weaknesses, business model, and competitive threats per the Output Structure below. Validate claims across multiple sources. Flag thin or contradictory data.

**Refinement (normal+):** "Looking at these 5 profiles, is the right competitive set on the table? Anyone missing who should displace one of these?"

---

### Phase 3: Strengths, Weaknesses & Differentiation

**Objective:** Synthesize across the competitive set to assess capabilities, map gaps, and identify differentiation opportunities for $ARGUMENTS.

**Plan must cover:**
- Which differentiation dimensions are load-bearing vs. nice-to-have
- Existing internal differentiation hypotheses to pressure-test (or whether exploratory)
- Caller's defensibility frame — temporary advantage / structural moat / speed-to-market
- Differentiation paths already ruled out (and why)
- Caller's honest read of their own product's weaknesses relative to the set
- **Default lens:** `council-feynman` on differentiation claims — strip "we're better at X" down to *measurably* better at what, for whom, by how much. Any claim that can't survive this test gets flagged.

**Work (after approval):** Map unmet customer needs, feature/pricing/UX gaps, underserved segments, unsolved jobs-to-be-done, untried channels, missing partnerships. Distinguish *exists today* from *could be built*.

**Refinement (normal+):** "Which differentiation opportunities feel like real strategic leverage, and which feel like wishful thinking?"

---

### Phase 4: Strategic Synthesis & Positioning Recommendation

**Objective:** Pull the full analysis into a competitive positioning recommendation with prioritized threats and a 12-18 month outlook.

**Plan must cover:**
- Strategic frame (defending position / entering new space / repositioning / launching)
- Whether to optimize for a specific segment or stay broad
- Positioning constraints (brand commitments, audience expectations, platform limits, resources)
- Internal stakeholders with strong priors the analysis must address
- Time horizon (next quarter / next year / 3-year trajectory)
- **Default lens:** `council-kahneman` — "Are you recommending this positioning because the evidence supports it, or because it's the positioning the team already wanted?"
- **Deep-only business-panel lens:** Porter (5 forces / value chain) — "Where in the value chain does each competitor capture value? Where does it leak? What's our position in their value chain — supplier, substitute, complement, irrelevant?"

**Work (after approval):** Produce the positioning recommendation: where to compete, what to emphasize, segments to target or avoid, threats to monitor, 12-18 month risks and opportunities. Summarize load-bearing claims with confidence labels.

**Final review (normal+):** Pause: "What feels wrong, overconfident, or under-explored?" Then summarize load-bearing claims and confirm: "Ready to lock, or revise?"

---

### Output Structure

**Market Overview & Definition**
- Market size and growth trends
- Primary customer segments and use cases
- Key success factors in this market
- Market dynamics and competitive intensity

**Competitive Set Summary**
- 5 primary direct competitors identified
- Market positions: leaders, challengers, niche players
- Estimated market share or positioning
- Notable adjacent or indirect competitors

For each of the 5 competitors:

**Competitor Profile**
- Company name, founding date, funding/status
- Primary market focus and customer segments served
- Estimated market share or customer base size
- Market positioning and go-to-market strategy

**Core Product Strengths**
- Key features and capabilities
- Unique competitive advantages
- Customer value proposition
- Technology differentiation or moats
- Customer satisfaction and retention signals

**Product Weaknesses & Gaps**
- Missing features or use cases
- Known limitations or pain points for customers
- Technical or operational weaknesses
- Market positioning gaps
- Customer dissatisfaction areas

**Business Model & Pricing**
- Pricing structure (per-seat, per-usage, flat-fee, freemium, etc.)
- Price point(s) in market
- Go-to-market channels and sales motion
- Revenue model and growth stage

**Competitive Threats & Advantages**
- How this competitor threatens $ARGUMENTS
- Existing customer base and switching costs
- Strategic partnerships or ecosystems
- Recent product updates or strategic moves

**Differentiation Opportunities for $ARGUMENTS**

- Unmet customer needs across competitive set
- Feature/pricing/UX opportunities to stand out
- Target segments underserved by competitors
- Jobs-to-be-done not effectively solved by competitors
- Channel or go-to-market approaches not yet deployed
- Potential partnerships or integrations competitors lack

**Competitive Positioning Recommendation**
- Recommended competitive positioning for $ARGUMENTS
- Key differentiators to emphasize
- Segments or use cases to target or avoid
- Competitive threats to monitor
- 12-18 month competitive risks and opportunities

## Output file

Write the final report to `claudedocs/strategy/[slug]-competitor-analysis-[YYYY-MM-DD].md`.

---

## Best Practices

- Research current competitor websites, pricing pages, and customer reviews
- Use web search to identify product launches, funding, executive moves
- Distinguish between direct competitors and adjacent alternatives
- Validate competitive insights across multiple sources
- Identify both obvious and subtle differentiation opportunities
- Consider customer pain points not yet addressed in market
- Look for emerging competitors or new market entrants
- Flag competitors gaining traction or gaining market share
- Consider long-term competitive dynamics and market shifts

---

## Depth modes (`--depth`)

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md) — the agent works *with* the caller, not just *for* them.

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

- **fast** — lighter research effort, single end-of-flow refinement (not per-phase), default lens may be skipped if no caller concern triggers it; produces draft with single final review
- **normal** (default) — full research, intake preamble below, default lens applied at every phase, per-phase refinement loop ("what feels wrong, overconfident, or under-explored?"), collaborative final review ("ready to lock, or revise?")
- **deep** — everything in normal plus: business-panel lenses at synthesis phases (single-thinker per major decision), more aggressive cross-source validation, propose `deep-research` agent at any Plan Gate where domain complexity warrants

### Discovery preamble — Intake (normal+)

Before entering Phase 1's Plan Gate, ask via `AskUserQuestion`. These answers feed directly into Phase 1's plan:

- *Which competitor most worries you, and which one are you under-weighting? Be honest — the asymmetry is informative.*
- *What does each top competitor do **better** than you? (Be honest. The teams that fail competitive analysis are the ones that can't answer this.)*
- *What's the competitive move you're hoping nobody makes? That's often the most strategically important threat.*
- *What existing materials do you have? (Internal research, GCD, PRD, strategy docs, sales intel, playtest feedback mentioning competitors, prior competitive analyses.) I'll read anything you point me to before starting Phase 1.*

Do not begin Phase 1's Plan Gate until intake is complete.

When logging usage, suffix the log line with `depth=[fast|normal|deep]`.

---

## Recommended invoking agents (Pattern A)

This skill can be invoked by a single specialist agent's lens. The lens shifts what the competitive analysis emphasizes:

- `creative-director` — strategic positioning lens; emphasizes pillar alignment and creative differentiation
- `head-of-product` — feature-parity / threat-prioritization lens; emphasizes 12–18 month competitive risk
- `producer` — competitive risk to schedule lens; emphasizes time-to-market and dependency exposure
- `art-director` — visual landscape lens; emphasizes visual positioning, style differentiation, IP visibility

For a quick lens-only run (no orchestration), use the **skip orchestration** option at the roster confirmation gate of the Pattern B protocol below.

## Agent consultation protocol (Pattern B)

This skill produces an artifact that spans concerns owned by multiple specialists; per [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns), it orchestrates a consult when run at `--depth normal` or `--depth deep`.

### Default roster (decision-makers)

| Agent | Decision owned | Phase position |
|---|---|---|
| `head-of-product` | Market framing, positioning recommendation, synthesis lead | Throughout |
| `game-designer` | Which mechanic differences are *meaningfully* differentiating vs surface | Competitor profiles + Differentiation |
| `economy-designer` | Which pricing/business-model differences carry strategic weight | Competitor profiles + Differentiation |

### Context-derived candidates (proposed per-call, caller approves)

| Agent | When to include |
|---|---|
| `ux-designer` | When competitive UX is a strategic axis (e.g., onboarding-as-moat plays) |
| `art-director` | When visual/aesthetic positioning is a meaningful differentiator (style-driven categories) |
| `community-manager` | When competitive community signals (sentiment, reception) inform the recommendation — provides input, not authorship |
| `editorial-director` | When narrative/IP differentiation matters (e.g., licensed-IP space) |

### Dispatch

Parallel by default. `head-of-product` synthesizes after Defaults + approved context-derived adds return. Caller can override to sequential at the roster confirmation gate.

### Cost note

Default roster: ~3 agent dispatches. Default + all context-derived adds: ~7. Below the >10 confirmation gate. `--depth fast` suppresses Pattern B (skip-orchestration is the default); `--depth normal` invokes Default; `--depth deep` proposes Default + context-derived adds.

### Workflow gates added by this protocol

1. **Roster confirmation gate** — fires after the existing Discovery preamble and before any agent dispatch. Mandatory `AskUserQuestion` proposing Default roster + any context-derived adds, dispatch shape, and the skip-orchestration option (always offered).
2. **Open Question batching gate** — fires after agents return contributions, before the Strategic Synthesis step. Mandatory `AskUserQuestion` if any agent surfaced Open Questions per the [Agent-Return Contract](../../COMMAND_DESIGN_PATTERN.md#agent-return-contract-the-no-assumptions-rule). Caller decides whether to answer / reduce scope / swap agents / abort.
3. **Plan Gate inheritance** — every dispatched agent operates under the Plan Gate Protocol defined above. The orchestrating skill either wraps the dispatch inside an already-approved plan (covering dispatch shape and what each agent will produce), or each dispatched agent runs its own Plan Gate before producing artifact-level work.
4. **Output requirements** — the final report includes:
   - `## Contributing Agents` — which agents contributed, what each emphasized, who was proposed but skipped (and why)
   - `## Points of Disagreement` (when productive disagreement surfaced) — captured with attribution; surfaced mid-flow to the caller only when disagreement actively blocked synthesis

---

### Further Reading

- [Market Research: Advanced Techniques](https://www.productcompass.pm/p/market-research-advanced-techniques)
- [User Interviews: The Ultimate Guide to Research Interviews](https://www.productcompass.pm/p/interviewing-customers-the-ultimate)
