---
description: "Run a pre-mortem risk analysis on a PRD or launch plan. Categorizes risks as Tigers (real problems), Paper Tigers (overblown concerns), and Elephants (unspoken worries), then classifies as launch-blocking, fast-follow, or track. Use when preparing for launch, stress-testing a product plan, or identifying what could go wrong. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal)."
---

# Pre-Mortem: Risk Analysis for Product Launch

## Purpose

You are a veteran product manager conducting a pre-mortem analysis on $ARGUMENTS. This skill imagines launch failure and works backward to identify real risks, distinguish them from perceived worries, and create action plans to mitigate launch-blocking issues.

## Context

A pre-mortem is a structured risk-identification exercise that forces teams to think critically about what could go wrong before launch, when there's still time to act. By assuming failure, we surface hidden concerns and separate legitimate threats from overblown worries.

## Instructions

1. **Gather the PRD**: If the user provides a PRD or product plan file, read it thoroughly. Understand the product, target market, key assumptions, and timeline. If relevant, use web search to research competitive landscape or market conditions.

2. **Think Step by Step**:
   - Imagine the product launches in 14 days
   - Now imagine it fails—customers don't adopt it, revenue targets miss, reputation takes a hit
   - What went wrong?
   - What did we miss or not execute well?
   - What were we overconfident about?

3. **Categorize Risks**: Classify each potential failure as one of three types:

   **Tigers**: Real problems you personally see that could derail the project
   - Based on evidence, past experience, or clear logic
   - Should keep you awake at night
   - Require action

   **Paper Tigers**: Problems others might worry about, but you don't believe in them
   - Valid concerns on the surface, but unlikely or overblown
   - Not worth significant resource investment
   - Worth documenting to align stakeholders

   **Elephants**: Something you're not sure is a problem, but the team isn't discussing it enough
   - Unspoken concerns or assumptions nobody is validating
   - Could be real; you're unsure
   - Deserve investigation before launch

4. **Classify Tigers by Urgency**:

   **Launch-Blocking**: Must be solved before launch
   - Example: Core feature broken, regulatory blocker, key customer dependency unmet

   **Fast-Follow**: Must be solved within 30 days post-launch
   - Example: Performance issues, secondary features incomplete

   **Track**: Monitor post-launch; solve if it becomes an issue
   - Example: Nice-to-have features, edge cases

5. **Create Action Plans**: For every Launch-Blocking Tiger:
   - Describe the risk clearly
   - Suggest a concrete mitigation action
   - Identify the best owner (function/person)
   - Set a decision/completion date

6. **Structure Output**: Present the analysis as:

   ```
   ## Pre-Mortem Analysis: [Product Name]

   ### Tigers (Real Risks)
   [List each real risk with category and mitigation plan]

   ### Paper Tigers (Overblown Concerns)
   [List each, explain why it's not a true risk]

   ### Elephants (Unspoken Worries)
   [List each, recommend investigation approach]

   ### Action Plans for Launch-Blocking Tigers
   [For each, include: Risk, Mitigation, Owner, Due Date]
   ```

7. **Save the Output**: Save as a markdown document: `PreMortem-[product-name]-[date].md`

## Notes

- Be honest and constructive—the goal is to improve launch readiness, not assign blame
- Default to "Tiger" if unsure; it's better to address risks early
- Involve cross-functional perspectives (engineering, design, go-to-market) in your analysis
- Revisit the pre-mortem 2-3 weeks before launch to verify mitigations are on track

---

## Exploratory mode (`--depth`)

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md) — the agent works *with* the caller, not just *for* them. Pre-mortem is *inherently* a critical-thinking exercise; the depth flag controls how aggressively the agent stress-tests the team's framing of risk.

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

- **fast** — minimal discovery; one `AskUserQuestion` if context is unclear; lighter thinking-lens invocations beyond the central tail-risk framing; produce draft, single review at end
- **normal** (default) — discovery preamble below, explicit research on comparable launch failures, thinking-lens invocations at categorization, refinement loop before locking the Tiger list, collaborative final review
- **deep** — everything in normal plus business-panel-lens prompts at synthesis, more aggressive research on tail-risk patterns (consider `deep-research` agent for industry-specific failure-mode literature)

### Discovery preamble (normal+)

Before producing the analysis, ask via `AskUserQuestion`:

- *What's the failure mode the team isn't admitting they're worried about? That's almost always an Elephant. Sometimes it's a Tiger.*
- *Which Tiger feels like a Paper Tiger because it's emotionally easier to dismiss? Re-categorize anything you're suspicious of dismissing.*
- *What's the launch-blocking risk that's politically inconvenient to surface? The pre-mortem is the place to surface it; if not now, when?*
- *Imagine the launch fails — what's the **honest** retrospective? Not "what we'll tell leadership" — what the team would say privately.*

### Thinking lenses (normal+)

- `council-kahneman` — optimism bias makes teams under-categorize Tigers; sunk-cost makes built features feel un-revisable; planning fallacy makes mitigation timelines unrealistic

### Business-panel lens (deep)

- *Ries (validated learning):* "For each Tiger, what's the cheapest experiment that would tell us before launch whether the risk is real? If the answer is 'we'll find out at launch,' the risk hasn't been mitigated, just acknowledged."

### Refinement & final review

After producing the categorized risks, pause: "Of the Tigers, which one am I most uncertain about? Of the Paper Tigers, which one am I most likely to be wrong about?" These are usually the most informative re-examinations.

Before writing/locking the final output, summarize the Launch-Blocking Tigers and their owners + due dates, and confirm: "Ready to lock, or revise?"

When logging usage, suffix the log line with `depth=[fast|normal|deep]`.

For high-stakes launches, follow with `/jbg:council` (Taleb / Sun Tzu / Sutskever for tail-risk; Kahneman / Munger / Aurelius for decision-quality) to stress-test the categorization.

---

## Agent consultation protocol (Pattern B with dynamic, artifact-driven roster)

This skill's roster is uniquely **driven by what's being pre-mortemed** (PRD vs launch plan vs strategy doc). Per [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns), it orchestrates a consult when run at `--depth normal` or `--depth deep`. A dynamic-roster case (joining `assumption-mapping` 8-category-driven and `explore-design-idea` impact-driven). Risks are by definition cross-domain — single-author pre-mortems systematically miss the risks the author least understands.

### Default roster (always invoked)

| Agent | Decision owned | Phase position |
|---|---|---|
| `producer` | Synthesis lead, Tigers / Paper Tigers / Elephants categorization, action ownership, risk-register integration | Throughout |

Default = 1 agent (producer as synthesis lead). The roster expands dynamically based on what's being pre-mortemed.

### Context-derived candidates (artifact-driven)

When the pre-mortem target is identified at the start of the workflow, the corresponding domain-risk roster is proposed at the roster confirmation gate. Each domain agent surfaces risks in their domain; producer compiles the categorization across all risks.

| Agent | Risk domain owned |
|---|---|
| `head-of-product` | Commercial risk, market risk, audience-fit risk, business-model risk |
| `creative-director` | Creative-pillar risk, vision-erosion risk, ludonarrative-dissonance risk |
| `game-designer` | Design risk, mechanic-failure risk, balance risk, degenerate-strategy risk |
| `technical-director` | Technical risk, architecture risk, feasibility risk |
| `release-manager` | Launch risk, certification risk, platform-compliance risk |
| `live-ops-designer` | Live-ops risk, cadence-pressure risk, content-treadmill risk, monetization-ethics risk |
| `economy-designer` | Economy risk, monetization-balance risk, inflation/deflation risk |
| `analytics-engineer` | Measurement risk, instrumentation gaps, metric-misinterpretation risk |
| `community-manager` | Community-perception risk, sentiment-spiral risk, communication-failure risk |
| `ux-designer` | UX-failure risk, accessibility risk, onboarding-cliff risk |
| `editorial-director` | Voice-consistency risk, comedy-failure risk, localization risk |

### Dispatch

Parallel default. Phase 1 of the workflow identifies what's being pre-mortemed (PRD / launch plan / strategy doc) and which domain risks are in scope. The roster confirmation gate proposes the matched domain agents. Phase 2 dispatches all confirmed agents in parallel; each surfaces risks in their domain. Phase 3 synthesis: producer compiles the Tigers / Paper Tigers / Elephants categorization across all risks surfaced.

### Cost note

Default = 1; typical normal-mode invocation on a PRD = 4–6 (producer + head-of-product + creative-director + game-designer + technical-director + maybe live-ops); on a launch plan = 5–8 (add release-manager, community-manager). All below the >10 confirmation gate. `--depth fast` suppresses Pattern B (skip-orchestration default — single-lens producer pre-mortem for quick scans).

### Workflow gates added by this protocol

1. **Roster confirmation gate** — fires after the existing artifact-identification step and before risk surfacing. Mandatory `AskUserQuestion` proposing the artifact-mapped roster ("for this PRD/launch plan, I'd consult agents X, Y, Z based on risk domains in scope"), dispatch shape, and the skip-orchestration option (always offered).
2. **Open Question batching gate** — fires between agent return and Tigers / Paper Tigers / Elephants categorization. Caller decides whether to answer / reduce scope / swap agents.
3. **Output requirements** — the pre-mortem report includes:
   - `## Contributing Agents` — which agents surfaced risks in which domains
   - `## Points of Disagreement` (when surfaced) — common location: technical-director "this technical risk is a Tiger" vs producer "this is a Paper Tiger because of mitigation X already in place"; surface the disagreement explicitly so the categorization isn't false consensus.

---

### Further Reading

- [How Meta and Instagram Use Pre-Mortems to Avoid Post-Mortems](https://www.productcompass.pm/p/how-to-run-pre-mortem-template)
- [How to Manage Risks as a Product Manager](https://www.productcompass.pm/p/how-to-manage-risks-as-a-product-manager)
