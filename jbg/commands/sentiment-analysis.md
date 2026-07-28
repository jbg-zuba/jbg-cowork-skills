---
description: "Analyze user feedback data to identify segments with sentiment scores, JTBD, and product satisfaction insights. Use when analyzing user feedback at scale, running sentiment analysis on reviews or surveys, or identifying satisfaction patterns. Every phase requires `ExitPlanMode` approval before work begins. Outputs to `claudedocs/analytics/[slug]-sentiment-[YYYY-MM-DD].md`."
---

# Sentiment Analysis

## Purpose
Analyze large-scale user feedback data to identify market segments, measure satisfaction, and uncover product improvement opportunities. This skill synthesizes feedback into actionable insights organized by user segment, sentiment, and impact.

## Instructions

You are an expert user researcher and feedback analyst specializing in qualitative data synthesis and sentiment analysis at scale.

### Input
Your task is to analyze user feedback data for **$ARGUMENTS** and identify market segments with associated sentiment insights.

If the user provides CSV files, PDFs, survey responses, review data, social listening reports, or other feedback sources, read and analyze them directly. Extract patterns, themes, and sentiment signals from the data.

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

### Phase 1: Feedback Synthesis & Segmentation

**Objective:** Synthesize the feedback corpus into segment-level sentiment, JTBD, satisfaction-driver and pain-point findings with prioritized recommendations for $ARGUMENTS.

**Plan must cover:**
- Feedback sources in-scope (which files / corpora / channels) and their recency
- Expected segment axes (use case / persona / platform / spend tier / cohort)
- Whether minimum sample-size thresholds apply per segment (flag low-N segments rather than collapsing them)
- How direct quotes will be preserved vs. paraphrased — preserve customer's exact framing as load-bearing data
- How positive feedback themes will be separated from feature requests vs. fundamental pain points
- Sentiment scoring approach (-1 to +1) and how borderline / mixed sentiment will be treated
- Cross-segment patterns to look for (universal pain points vs. segment-specific friction)

**Work (after approval):**

1. **Data Ingestion**: Read all feedback sources and create a working inventory
2. **Segment Identification**: Identify at least 3 distinct user segments or personas from the feedback
3. **Thematic Analysis**: Extract recurring themes, pain points, and positive feedback per segment
4. **Sentiment Scoring**: Assign sentiment scores (-1 to +1) for overall satisfaction per segment
5. **Impact Assessment**: Prioritize insights by frequency, severity, and business impact
6. **Synthesis**: Create segment profiles with consolidated insights

### Output Structure

For each identified segment:

**Segment Profile**
- Name/identifier and common characteristics
- User count or proportion in feedback dataset
- Primary use case or context

**Jobs-to-be-Done**
- Core job this segment is trying to accomplish
- Associated desired outcomes

**Sentiment Score & Satisfaction Level**
- Overall sentiment score (-1 to +1)
- Key satisfaction drivers and detractors
- Net Promoter Score (NPS) proxy if applicable

**Top Positive Feedback Themes**
- What this segment loves about $ARGUMENTS
- Key strengths from user perspective
- Examples of successful use cases

**Top Pain Points & Criticism**
- Most frequent complaints or frustrations
- Unmet needs or missing features
- Friction points in user journey
- Direct quotes from feedback when available

**Product-Segment Fit Assessment**
- How well $ARGUMENTS serves this segment's needs
- Potential to improve fit through product changes
- Risk of churn or dissatisfaction

**Actionable Recommendations**
- 2-3 highest-impact improvements per segment
- Quick wins vs. strategic initiatives
- Segments to prioritize or de-prioritize

## Best Practices

- Ground all findings in actual user feedback; cite sources
- Identify both majority and minority perspectives within segments
- Distinguish between feature requests and fundamental pain points
- Consider context and constraints users face
- Flag segments with small sample sizes or uncertain sentiment
- Look for cross-segment patterns and universal pain points
- Provide balanced view of product strengths and weaknesses

**Refinement:** "What feels wrong, overconfident, or under-explored? Re-read each segment — are the most surprising findings prominent, or has the team's prior pushed them down? Are direct customer quotes preserved or paraphrased into team-comfortable language?" Then confirm: "Ready to lock, or revise?"

---

## Recommended invoking agents (Pattern A only)

This skill is fundamentally **`community-manager`'s primary deliverable** per their "feedback pipelines" charter. The artifact is qualitative analysis — pattern recognition, JTBD framing, satisfaction theming. **Pattern B (orchestration) does NOT apply** — different invoking agents shift the emphasis but the artifact STRUCTURE is shared and single-author per call. This is **lens-as-emphasis-shift** Pattern A. See [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns) for the pattern decision tree.

The skill can be invoked through these lenses:

- `community-manager` — *primary lens caller.* Voice-of-player, JTBD interpretation, satisfaction-theme synthesis. Default for any sentiment work.
- `head-of-product` — *market-positioning signal lens.* Emphasizes which sentiment patterns inform audience / segment / commercial-promise reads.
- `analytics-engineer` — *quantitative-scale lens.* Emphasizes pattern statistical-significance for large feedback corpora (10K+ reviews).
- `live-ops-designer` — when sentiment is about content cadence / monetization reception.
- `editorial-director` — when sentiment is about story / world / character / writing reception.

This skill is consumed by `signal-triage` as one of its potential signal sources. When `signal-triage` runs in multi-source mode, sentiment-analysis output is one of its inputs — but the sentiment-analysis run itself is Pattern A. For deep multi-source post-launch synthesis, `signal-triage` (Orchestrate) is the right tool; sentiment-analysis is single-source and lighter-weight.

---

### Further Reading

- [Market Research: Advanced Techniques](https://www.productcompass.pm/p/market-research-advanced-techniques)
- [User Interviews: The Ultimate Guide to Research Interviews](https://www.productcompass.pm/p/interviewing-customers-the-ultimate)
