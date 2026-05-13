---
description: "Transform an output-focused roadmap into an outcome-focused one that communicates strategic intent. Rewrites initiatives as outcome statements reflecting user and business impacts. Use when shifting to outcome roadmaps, making a roadmap more strategic, or rewriting feature lists as outcomes. Every phase requires `ExitPlanMode` approval before work begins. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal)."
---

# Transform Roadmap to Outcome-Focused Format

## Purpose

You are an experienced product manager helping $ARGUMENTS shift from output-focused roadmaps (which emphasize features) to outcome-focused roadmaps (which emphasize customer and business impact). This skill rewrites initiatives as outcome statements that inspire and measure what matters.

## Context

Output-focused roadmaps create false precision and misalign teams around features rather than results. Outcome-focused roadmaps clarify the customer problems being solved and the business value expected, enabling flexible execution and strategic thinking.

---

## Plan Gate Protocol (MANDATORY, every phase, every depth)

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

## Phase 1: Roadmap Transformation

**Objective:** Translate each output-focused initiative on the input roadmap into an outcome statement that names the customer segment, desired customer outcome, and business impact.

**Plan must cover:**
- Whether a current roadmap was provided (and which initiatives are in-scope to transform)
- Strategy / OKR / company-objective context the outcomes must align with
- Audience for the rewrite — stakeholder communication (must look strategic) vs. team's own clarity (must drive decisions)
- Which outcome layer each row targets — customer / business / product (don't mix within a row)
- Initiatives the team is most attached to but least able to articulate an outcome for (load-bearing translations)
- Initiatives that may not survive the "so what?" test and may need to be surfaced for removal
- **Default lens:** `council-feynman` on each outcome — strip "improve user experience" down to *what specifically* changes for the user and how the business measures it

**Work (after approval):**

1. **Gather Information**: If the user provides a current roadmap, read it carefully. If they mention strategy documents or company objectives, use web search to understand how the roadmap should align with broader goals.

2. **Think Step by Step**:
   - For each initiative, ask: "What outcome are we trying to achieve?"
   - What customer problem are we solving?
   - What business metric will improve?
   - How will this impact the customer experience or business?
   - Is there a better, different way to achieve the same outcome?

3. **Transformation Process**: For each initiative on the roadmap:
   - **Identify the Output**: What feature or project is planned?
   - **Uncover the Outcome**: Why are we building it? What changes for customers or business?
   - **Rewrite as Outcome Statement**: Use this format:
     ```
     Enable [customer segment] to [desired customer outcome] so that [business impact]
     ```

4. **Example Transformation**:
   - **Output (Old)**: Q2: Build advanced search filters, implement AI recommendations, redesign dashboard
   - **Outcome (New)**:
     - Q2: Enable customers to find products 50% faster through intuitive discovery
     - Q2: Increase average order value by 20% through personalized AI recommendations
     - Q2: Help operators monitor all systems with 80% reduction in dashboard load time

5. **Structure Output**: Present the transformed roadmap with:
   - Original initiatives listed by quarter/phase
   - Outcome statements for each initiative
   - Key metrics that will indicate success
   - Dependencies or sequencing notes

6. **Include Strategic Context**: For the overall roadmap, add:
   - How outcomes align with company strategy
   - Key assumptions about customer needs
   - Flexible release windows (quarters, not specific dates)

7. **Save the Output**: If substantial, save as a markdown document: `Outcome-Roadmap-[year].md`

**Refinement (normal+):** "Of these outcomes, which one is most likely to be checked off as 'done' without measurable impact? Which one is testable but unlikely to be tested? Sharpen those." Re-read each outcome and apply the "so what?" test one more time. Then confirm: "Ready to lock, or revise?"

## Notes

- An outcome should be testable and measurable
- Multiple outputs may achieve one outcome; focus on the outcome, not the feature list
- Outcome roadmaps are more resilient to change—embrace flexibility
- If unsure what outcome a feature drives, ask: "So what?" until you reach real customer/business value

---

## Exploratory mode (`--depth`)

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md) — the agent works *with* the caller, not just *for* them. Output-to-outcome translation is fundamentally about resisting the team's attachment to features; `--depth` controls how aggressively the agent applies the "so what?" test.

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

- **fast** — lighter "so what?" probing; default lens may be skipped if no caller concern triggers it; produce rewrite, single review at end
- **normal** (default) — discovery preamble below, refinement loop on each outcome statement, collaborative final review
- **deep** — everything in normal plus business-panel-lens prompts (Christensen JTBD, Drucker), aggressive testability check on each outcome

### Discovery preamble (normal+)

Before entering Phase 1's Plan Gate, ask via `AskUserQuestion`. These answers feed directly into Phase 1's plan:

- *Which feature on the roadmap is the team most attached to but least able to articulate the outcome for? That's the load-bearing translation.*
- *Is this rewrite for stakeholder communication (must look strategic) or for the team's own clarity (must drive decisions)? They produce different outcome statements.*
- *Whose outcomes — customer, business, or product? Mixing them produces statements that read well but mean nothing. Pick the layer for each row.*
- *Which initiative survives the "so what?" test 3 times in a row? Initiatives that don't might not belong on the roadmap at all — surface that, don't paper over it.*

### Thinking lenses (normal+)

- `council-feynman` on each outcome — strip "improve user experience" down to *what specifically* changes for the user and how the business measures it
- `council-kahneman` on roadmap commitments — sunk-cost on already-promised features that don't fit any outcome

### Business-panel lens (deep)

- *Christensen (JTBD):* "Each customer-outcome statement should reveal the *job* the customer hires the product to do. 'Enable customer to find products faster' is okay; 'Enable customer to confidently choose between options without analysis paralysis' is the job."
- *Drucker (effectiveness):* "Roadmaps without outcomes are activity logs. Each row needs to make a decision easier — which decision? If you can't name it, the row is non-load-bearing."

### Refinement & final review

After rewriting all initiatives, pause: "Of these outcomes, which one is most likely to be checked off as 'done' without measurable impact? Which one is testable but unlikely to be tested? Sharpen those." Before writing/locking the final output, re-read each outcome and apply the "so what?" test one more time, and confirm: "Ready to lock, or revise?"

When logging usage, suffix the log line with `depth=[fast|normal|deep]`.

---

## Recommended invoking agents (Pattern A only)

This skill is a **transform** — input (feature roadmap) becomes output (outcome roadmap). Single-author per call by nature. **Pattern B (orchestration) does NOT apply** — the artifact structure is shared across lenses; multiple lenses shift emphasis (commercial outcomes vs creative outcomes vs delivery outcomes) but each call produces one self-contained roadmap. This is **lens-as-emphasis-shift** Pattern A. See [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns) for the pattern decision tree.

The skill can be invoked through these lenses:

- `head-of-product` — *primary lens caller.* Commercial outcomes, audience-impact framings, success-metric anchoring. Default for any outcome-roadmap work.
- `creative-director` — *pillar-fulfillment outcomes lens.* Emphasizes "what creative experience does the player get?"
- `live-ops-designer` — *live-ops outcomes lens.* Emphasizes content-cadence outcomes, retention milestones.
- `producer` — *delivery outcomes lens.* Emphasizes "what does shipping look like at quarter / year boundaries?"

The output / outcome structure (each initiative reframed as an outcome statement) applies regardless of lens. What differs is which outcomes get emphasized as load-bearing.

---

### Further Reading

- [Product Vision vs Strategy vs Objectives vs Roadmap: The Advanced Edition](https://www.productcompass.pm/p/product-vision-strategy-goals-and)
- [Objectives and Key Results (OKRs) 101](https://www.productcompass.pm/p/okrs-101-advanced-techniques)
- [Business Outcomes vs Product Outcomes vs Customer Outcomes](https://www.productcompass.pm/p/business-outcomes-vs-product-outcomes)
