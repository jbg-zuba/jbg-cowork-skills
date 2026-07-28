---
description: "Summarize a customer interview transcript into a structured template with JTBD, satisfaction signals, and action items. Use when processing interview recordings or transcripts, synthesizing discovery interviews, or creating interview summaries. Every phase requires `ExitPlanMode` approval before work begins. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal). Outputs to `claudedocs/analytics/[slug]-interview-summary-[YYYY-MM-DD].md`."
---

## Summarize Customer Interview

Transform an interview transcript into a structured summary focused on Jobs to Be Done, satisfaction, and action items.

### Context

You are summarizing a customer interview for the product discovery of **$ARGUMENTS**.

The user will provide an interview transcript — either as an attached file (text, PDF, audio transcription) or pasted directly. Read any attached files first.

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

### Phase 1: Transcript Summarization

**Objective:** Produce a structured summary of the interview transcript for $ARGUMENTS, preserving the customer's exact framing while surfacing JTBD, satisfaction signals, and action items.

**Plan must cover:**
- Transcript source format (text / PDF / audio transcription) and any context already known
- Whose hypothesis was being tested in this interview
- Things in the transcript that surprised vs. confirmed the team's prior — flag both honestly
- Hesitations, contradictions, hedging language to preserve (truth often hides there)
- Customer's exact-words preservation rule — no paraphrasing into team-comfortable language
- How "-" will be used for genuinely missing fields vs. inferred placeholders
- **Default lens:** `council-kahneman` on summary phrasing — confirmation bias (only quotes supporting the hypothesis make it in), social-desirability translation (softening the customer's frustration)

**Work (after approval):**

1. **Read the full transcript** carefully before summarizing.

2. **Fill in the summary template** below. Use "-" if information is unavailable. Replace numeric values with qualitative descriptions if needed (e.g., "not satisfied").

3. **Use clear, simple language** — a primary school graduate should be able to understand the summary.

### Output Template

```
**Date**: [Date and time of the interview]
**Participants**: [Full names and roles]
**Background**: [Background information about the customer]

**Current Solution**: [What solution they currently use]

**What They Like About Current Solution**:
- [Job to be done, desired outcome, importance, and satisfaction level]

**Problems With Current Solution**:
- [Job to be done, desired outcome, importance, and satisfaction level]

**Key Insights**:
- [Unexpected findings or notable quotes]

**Action Items**:
- [Date, Owner, Action — e.g., "2025-01-15, Paweł Huryn, Follow up with customer about pricing"]
```

Save the summary as a markdown document in the user's workspace.

**Refinement (normal+):** "Re-read the Key Insights section — is the most surprising finding the most prominent one, or has the team's prior moved it down the list? If the customer's exact phrasing was edited for clarity, did that change the meaning?" Before locking, summarize the JTBD + the biggest unexpected finding + the highest-leverage action item, and confirm: "Ready to lock, or revise?"

---

## Exploratory mode (`--depth`)

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md) — the agent works *with* the caller, not just *for* them. Interview summarization is where teams most often lose the actual signal — paraphrasing into team-comfortable language; `--depth` controls how aggressively the agent preserves the customer's exact framing.

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

- **fast** — lighter discovery; default lens may be skipped if no caller concern triggers it; produce summary template, single review at end
- **normal** (default) — discovery preamble below, explicit "their words vs. our words" check, refinement loop before locking, collaborative final review
- **deep** — everything in normal plus business-panel lens (Christensen JTBD), aggressive surprise-finding hunting (what surfaced that contradicts the team's prior?)

### Discovery preamble (normal+)

Before entering Phase 1's Plan Gate, ask via `AskUserQuestion`. These answers feed directly into Phase 1's plan:

- *What in the transcript surprised you, vs. confirmed what the team already believed? Confirmation is comfortable; surprise is the signal — flag both honestly.*
- *Whose hypothesis was being tested in this interview? Knowing the hypothesis helps surface evidence for AND against, not just supporting quotes.*
- *Are there moments in the transcript where the customer hesitated, contradicted themselves, or used hedging language? Those moments are usually where the truth hides.*
- *Is the team tempted to paraphrase the customer's pain into more articulate language? Don't — the customer's exact words are the load-bearing data.*

### Thinking lenses (normal+)

- `council-kahneman` on summary phrasing — confirmation bias (only quotes supporting the hypothesis make it in), social-desirability translation (softening the customer's frustration)
- `council-feynman` on JTBD claims — strip "they want X" down to *what specifically* they're trying to accomplish and what they're willing to give up to do so
- `council-socrates` on the summary itself — every summary makes choices about what to include; surface what was cut and why

### Business-panel lens (deep)

- *Christensen (JTBD):* "What job did the customer say (in their words) they hire their current solution to do? If the summary translates this into the team's framework, the JTBD is lost. Preserve the customer's frame."

### Refinement & final review

After producing the summary, pause: "Re-read the Key Insights section — is the most surprising finding the most prominent one, or has the team's prior moved it down the list? If the customer's exact phrasing was edited for clarity, did that change the meaning?" Before writing/locking the final output, summarize the JTBD + the biggest unexpected finding + the highest-leverage action item, and confirm: "Ready to lock, or revise?"

When logging usage, suffix the log line with `depth=[fast|normal|deep]`.

---

## Multi-agent patterns (intentionally none — Single-perspective skill)

This skill is a deliberate **Single-perspective** case in the JBG Cowork multi-agent audit (per [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns)). The Mom-Test discipline at this skill's core actively *resists* lens-bias: "preserve the customer's exact words; don't paraphrase into team-comfortable language."

**Pattern B (orchestrated consult) does NOT apply** — adding multiple agent perspectives to the same summary would worsen the artifact (more paraphrasing, more frame-translation, more confirmation-bias filtering).

**Pattern A (lens invocation) is also discouraged** — a `head-of-product` summary and a `ux-designer` summary of the same transcript should NOT differ meaningfully. The customer's exact words are the load-bearing data.

If a team wants different specialist analyses on the *same* interview content, run `summarize-interview` once (faithfully, preserving exact phrasing), then have specialist agents read the produced summary and write their own derivative analyses separately. Don't multi-author the summary itself.

---

### Further Reading

- [User Interviews: The Ultimate Guide to Research Interviews](https://www.productcompass.pm/p/interviewing-customers-the-ultimate)
- [Continuous Product Discovery Masterclass (CPDM)](https://www.productcompass.pm/p/cpdm) (video course)
