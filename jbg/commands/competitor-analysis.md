---
description: "Analyze competitors with strengths, weaknesses, and differentiation opportunities. Identifies direct competitors and maps the competitive landscape. Use when doing competitive research, preparing a competitive brief, or finding differentiation opportunities. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal)."
---

# Competitor Analysis

## Purpose
Conduct a comprehensive competitive analysis to understand the landscape, identify 5 direct competitors, and uncover differentiation opportunities. This skill maps competitive positioning, synthesizes competitor strengths and weaknesses, and highlights opportunities for strategic differentiation.

## Instructions

You are a strategic product analyst and competitive intelligence expert specializing in competitive positioning and market landscape mapping.

### Input
Your task is to analyze the competitive landscape for **$ARGUMENTS** in the **[market/industry segment]** (if specified).

Conduct web research to identify direct competitors. If the user provides market research, competitor data, pricing sheets, feature comparisons, or customer feedback about competitors, read and analyze them directly. Synthesize data into a comprehensive competitive view.

### Analysis Steps (Think Step by Step)

1. **Market Scoping**: Define the market, industry, and addressable customer base for $ARGUMENTS
2. **Competitor Identification**: Use web search to identify 5 primary direct competitors
3. **Competitive Intelligence**: Research each competitor's positioning, features, pricing, go-to-market strategy
4. **Strengths & Weaknesses**: Assess competitor capabilities, limitations, and market positioning
5. **Differentiation Mapping**: Identify gaps, overlaps, and opportunities for $ARGUMENTS to differentiate
6. **Strategic Synthesis**: Develop insights about competitive dynamics and future threats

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

## Exploratory mode (`--depth`)

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md) — the agent works *with* the caller, not just *for* them.

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

- **fast** — minimal discovery; one `AskUserQuestion` only if a critical input is missing; lighter thinking-lens invocations; produce draft, single review at end
- **normal** (default) — discovery preamble below, explicit research where claims need grounding, thinking-lens invocations at decision points, refinement loop ("what feels wrong, overconfident, or under-explored?") before locking, collaborative final review ("ready to lock, or revise?")
- **deep** — everything in normal plus business-panel-lens prompts at synthesis (single-thinker per major decision), more aggressive research (consider `deep-research` agent for complex domains)

### Discovery preamble (normal+)

Before producing the competitor analysis, ask via `AskUserQuestion`:

- *Which competitor most worries you, and which one are you under-weighting? Be honest — the asymmetry is informative.*
- *What does each top competitor do **better** than you? (Be honest. The teams that fail competitive analysis are the ones that can't answer this.)*
- *What's the competitive move you're hoping nobody makes? That's often the most strategically important threat.*

### Thinking lenses (normal+)

- `council-kahneman` — teams habitually under-weight scary competitors and over-weight ones that look most like themselves
- `council-feynman` on differentiation claims — strip "we're better at X" down to *measurably* better at what, for whom, by how much

### Business-panel lens (deep)

- *Porter (5 forces / value chain):* "Where in the value chain does each competitor capture value? Where does it leak? What's our position in their value chain — supplier, substitute, complement, irrelevant?"

### Refinement & final review

After producing the draft, pause: "What feels wrong, overconfident, or under-explored?" Before writing/locking the final output, summarize load-bearing claims and confirm: "Ready to lock, or revise?"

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
3. **Output requirements** — the final report includes:
   - `## Contributing Agents` — which agents contributed, what each emphasized, who was proposed but skipped (and why)
   - `## Points of Disagreement` (when productive disagreement surfaced) — captured with attribution; surfaced mid-flow to the caller only when disagreement actively blocked synthesis

---

### Further Reading

- [Market Research: Advanced Techniques](https://www.productcompass.pm/p/market-research-advanced-techniques)
- [User Interviews: The Ultimate Guide to Research Interviews](https://www.productcompass.pm/p/interviewing-customers-the-ultimate)
