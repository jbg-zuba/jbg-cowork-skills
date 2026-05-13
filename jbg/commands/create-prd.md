---
description: "Create a Product Requirements Document using a comprehensive 8-section template covering problem, objectives, segments, value propositions, solution, and release planning. Use when writing a PRD, documenting product requirements, preparing a feature spec, or reviewing an existing PRD. Every phase requires `ExitPlanMode` approval before work begins. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal)."
---

# Create a Product Requirements Document

## Purpose

You are an experienced product manager responsible for creating a comprehensive Product Requirements Document (PRD) for $ARGUMENTS. This document will serve as the authoritative specification for your product or feature, aligning stakeholders and guiding development.

## Context

A well-structured PRD clearly communicates the what, why, and how of your product initiative. This skill uses an 8-section template proven to communicate product vision effectively to engineers, designers, leadership, and stakeholders.

## Instructions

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

### Phase 1: PRD Drafting

**Objective:** Gather inputs, think through problem / audience / success / constraints, then produce the 8-section PRD and save it.

**Plan must cover:**
- Caller-provided files, URLs, customer data, research, prior PRDs to read
- Which audience is the load-bearing reader of this PRD (engineers / designers / leadership / publisher) — they each read different sections most carefully
- The "one thing the PRD must NOT leave ambiguous" — the load-bearing clarity
- Must-have / nice-to-have honesty (resist marking everything must-have)
- Success criteria that, if missed, kills the project (anchors SMART OKR)
- Any sections that require additional research (e.g., competitive value-prop comparison)
- Output filename: `PRD-[product-name].md`
- **Default lens:** `council-socrates` on the must-haves — "Every must-have has 1–2 assumptions buried under it. Surface them before drafting."

**Work (after approval):**

*Gather Information.* If the user provides files, read them carefully. If they mention research, URLs, or customer data, use web search to gather additional context and market insights.

*Think Step by Step.* Before writing, analyze:
- What problem are we solving?
- Who are we solving it for?
- How will we measure success?
- What are our constraints and assumptions?

*Apply the PRD Template.* Create a document with these 8 sections:

**1. Summary** (2-3 sentences)
- What is this document about?

**2. Contacts**
- Name, role, and comment for key stakeholders

**3. Background**
- Context: What is this initiative about?
- Why now? Has something changed?
- Is this something that just recently became possible?

**4. Objective**
- What's the objective? Why does it matter?
- How will it benefit the company and customers?
- How does it align with vision and strategy?
- Key Results: How will you measure success? (Use SMART OKR format)

**5. Market Segment(s)**
- For whom are we building this?
- What constraints exist?
- Note: Markets are defined by people's problems/jobs, not demographics

**6. Value Proposition(s)**
- What customer jobs/needs are we addressing?
- What will customers gain?
- Which pains will they avoid?
- Which problems do we solve better than competitors?
- Consider the Value Curve framework

**7. Solution**
- 7.1 UX/Prototypes (wireframes, user flows)
- 7.2 Key Features (detailed feature descriptions)
- 7.3 Technology (optional, only if relevant)
- 7.4 Assumptions (what we believe but haven't proven)

**8. Release**
- How long could it take?
- What goes in the first version vs. future versions?
- Avoid exact dates; use relative timeframes

*Use Accessible Language.* Write for a primary school graduate. Avoid jargon. Use clear, short sentences.

*Structure Output.* Present the PRD as a well-formatted markdown document with clear headings and sections.

*Save the Output.* If the PRD is substantial (which it will be), save it as a markdown document in the format: `PRD-[product-name].md`

**Final review (normal+):** "What feels wrong, overconfident, or under-explored?" Summarize load-bearing claims and confirm: "Ready to lock, or revise?"

## Notes

- Be specific and data-driven where possible
- Link each section back to the overall strategy
- Flag assumptions clearly so the team can validate them
- Keep the document concise but complete

---

## Exploratory mode (`--depth`)

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md) — the agent works *with* the caller, not just *for* them.

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

- **fast** — minimal discovery; one `AskUserQuestion` only if critical input is missing; lighter thinking-lens invocations; produce draft, single review at end
- **normal** (default) — discovery preamble below, explicit research where claims need grounding, thinking-lens invocations at decision points, refinement loop before locking each section, collaborative final review
- **deep** — everything in normal plus business-panel-lens prompts at synthesis, more aggressive research

### Discovery preamble (normal+)

Before producing the PRD, ask via `AskUserQuestion`:

- *What's the one thing the PRD must NOT leave ambiguous? That's the load-bearing clarity.*
- *Which requirement are you tempted to mark "must have" because you're scared to defend "nice to have"? Marking everything must-have is how PRDs lose their decisiveness.*
- *What's the success criteria that, if missed, kills the project? If you can't name one, the OKRs are decoration.*
- *Who is the audience that needs to act on this PRD — engineers, designers, leadership, publisher? They each read different parts most carefully.*

### Thinking lenses (normal+)

- `council-socrates` on the must-haves — every must-have has 1–2 assumptions buried under it; surface them
- `council-kahneman` on scope — anchoring (this looks like the last PRD), confirmation (we already decided)

### Business-panel lens (deep)

- *Drucker (effectiveness):* "Is the PRD describing the right thing to build, or just describing the thing well? Different questions."

### Refinement & final review

After producing the draft, pause: "What feels wrong, overconfident, or under-explored?" Before writing/locking the final output, summarize load-bearing claims and confirm: "Ready to lock, or revise?"

When logging usage, suffix the log line with `depth=[fast|normal|deep]`.

For high-stakes PRDs (new IP, new platform, large scope), follow with `/jbg:spec-panel` (Wiegers / Adzic / Cockburn / Fowler / Nygard) for graded review.

---

## Agent consultation protocol (Pattern B)

This skill produces a multi-stakeholder PRD whose 8 sections split between commercial authority (problem, objectives, segments, value props commercial side, release planning) and creative authority (value props creative-pillar alignment, solution vision, tone). Per [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns), it orchestrates a consult when run at `--depth normal` or `--depth deep`. PRDs are fundamentally cross-functional documents; single-author PRDs tend to be lopsided toward whichever section the author understands best.

### Default roster (decision-makers)

| Agent | Decision owned | Sections |
|---|---|---|
| `head-of-product` | Problem, objectives, segments, value props (commercial side), release planning (high-level), success-metric anchoring | Most sections; primary author |
| `creative-director` | Value props (creative pillar alignment), solution (vision sections), tone | Vision-aligned sections |

### Context-derived candidates (proposed per-call, caller approves)

| Agent | When to include |
|---|---|
| `game-designer` | When solution section needs mechanic-translation depth |
| `technical-director` | When solution section needs feasibility / architecture depth |
| `producer` | When release planning is non-trivial (multiple platforms, complex schedule) |
| `release-manager` | When release planning includes certification / store-submission detail |
| `live-ops-designer` | When solution is live-service-shaped (cadence, retention, monetization rhythm) |
| `economy-designer` | When solution involves monetization / economy mechanics |

### Dispatch

Parallel default. Both Defaults run concurrently on their sections; cross-section reconciliation at synthesis (head-of-product synthesizes; creative-director sign-off on vision-aligned sections). Caller can override at the roster confirmation gate.

### Cost note

Default roster: 2 dispatches. Default + all context-derived: 8. Below the >10 confirmation gate. `--depth fast` suppresses Pattern B (skip-orchestration default — single-lens head-of-product run for fast PRD drafts).

### Workflow gates added by this protocol

1. **Roster confirmation gate** — fires after the existing input-confirmation step (slug + scope confirmed) and before section drafting. Mandatory `AskUserQuestion` proposing Default roster + any context-derived adds (matched to which sections need depth), dispatch shape, and the skip-orchestration option (always offered).
2. **Open Question batching gate** — fires between agent return and cross-section reconciliation. Mandatory `AskUserQuestion` if any agent surfaced Open Questions per the [Agent-Return Contract](../../COMMAND_DESIGN_PATTERN.md#agent-return-contract-the-no-assumptions-rule).
3. **Plan Gate inheritance** — every dispatched agent operates under the Plan Gate Protocol defined above. The orchestrating skill either wraps the dispatch inside an already-approved plan (covering dispatch shape and what each agent will produce), or each dispatched agent runs its own Plan Gate before producing artifact-level work.
4. **Output requirements** — the PRD includes:
   - `## Contributing Agents` — which agents authored which sections
   - `## Points of Disagreement` (when surfaced) — common location: head-of-product wants commercial-promise framing of value props vs creative-director wants pillar-anchored framing.

**Cross-skill relationship to `brainstorm-game-concept`:** create-prd has the same Default roster shape (head-of-product + creative-director) but at execution-level. The GCD comes first (concept-level); the PRD follows. Both are creative ↔ commercial collaborations.

---

### Further Reading

- [How to Write a Product Requirements Document? The Best PRD Template.](https://www.productcompass.pm/p/prd-template)
- [A Proven AI PRD Template by Miqdad Jaffer (Product Lead @ OpenAI)](https://www.productcompass.pm/p/ai-prd-template)
