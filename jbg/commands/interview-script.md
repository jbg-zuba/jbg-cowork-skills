---
description: "Create a structured customer interview script with JTBD probing questions, warm-up, core exploration, and wrap-up sections. Follows The Mom Test principles — no leading questions, no pitching, focus on past behavior. Use when preparing for user interviews, creating interview guides, or planning discovery research. Every phase requires `ExitPlanMode` approval before work begins. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal). Outputs to `claudedocs/analytics/[slug]-interview-script-[YYYY-MM-DD].md`."
---

## Customer Interview Script

Create a structured interview script that surfaces real insights, not just opinions. Follows "The Mom Test" principles — ask about their life, not your idea.

### Domain Context

Customer interviews are one source in **Stage 1 (Explore)** of continuous discovery. Other sources: stakeholder interviews, usage analytics, data analytics, surveys, market trends, SEO/SEM analysis. The PM needs direct access to users, stakeholders, engineers, and designers — "without proxies." The **Product Trio** (PM + Designer + Engineer — Teresa Torres) should work together on discovery, not just the PM alone.

### Context

You are preparing a customer interview script for research on **$ARGUMENTS**.

If the user provides files (personas, hypothesis lists, product briefs, or previous interview notes), read them first.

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

### Phase 1: Script Authoring

**Objective:** Produce a Mom-Test-compliant interview script for $ARGUMENTS, structured across Opening / Warm-up / Core Exploration / Probing / Wrap-up with note-taking template.

**Plan must cover:**
- Research objectives — what specific questions the team needs answered
- Decisions this research will inform
- Assumptions / hypotheses being tested (and whose hypothesis they are)
- Persona / segment being interviewed and their context
- Interview length window and any time constraints on the script
- Past behavior the script most needs to surface (specific JTBD axis)
- Riskiest part of the product hypothesis (where deepest probes aim)
- **Default lens:** `council-kahneman` on each question — "Could this be answered with a compliment, a hypothetical, or a future-tense answer? If yes, rewrite past-tense and specific."

**Work (after approval):**

1. **Clarify research objectives**:
   - What specific questions does the team need answered?
   - What decisions will this research inform?
   - What assumptions need validation?

2. **Create the interview script** with these sections:

   ### Opening (2-3 min)
   - Introduce yourself and the purpose (learning, not selling)
   - Set expectations: "There are no right or wrong answers. We're here to learn from your experience."
   - Ask permission to record (if applicable)
   - Confirm time available

   ### Warm-Up: Context & Background (5 min)
   - "Tell me about your role and what a typical day/week looks like."
   - "How long have you been doing [activity related to the product area]?"
   - Goal: Build rapport and understand their context

   ### Core Exploration: Jobs to Be Done (15-20 min)

   **Current situation and behavior** (past tense, specific instances):
   - "Walk me through the last time you [did the thing we're exploring]. What happened?"
   - "What tools or methods did you use?"
   - "How long did it take? Who else was involved?"

   **Pain points and frustrations** (observe, don't lead):
   - "What was the hardest part about that?"
   - "If you could wave a magic wand, what would change?"
   - "What have you tried to solve this? What happened?"

   **Desired outcomes** (their words, not yours):
   - "What does 'good' look like for you in this area?"
   - "How would you know if this was working well?"

   **Willingness to pay / priority** (skin in the game):
   - "How much time/money do you currently spend on this?"
   - "Have you looked for a better solution? What did you find?"
   - "What would you give up to have this solved?"

   ### Probing Techniques
   Use these when you hit an interesting thread:
   - **"Tell me more about that"** — opens up any topic
   - **"Why?"** (asked gently, 2-3 times) — gets to root causes
   - **"Can you give me a specific example?"** — moves from opinions to facts
   - **"What happened next?"** — follows the story
   - **"How did that make you feel?"** — captures emotional intensity

   ### The Mom Test Rules
   - Ask about **their life**, not your idea
   - Ask about **the past**, not the future ("Would you use X?" is useless)
   - **Talk less, listen more** — aim for 80/20 split
   - **Never pitch** during the interview
   - Look for **strong emotions** — they signal real pain or delight
   - **Compliments are noise** — "That sounds cool!" tells you nothing

   ### Wrap-Up (3-5 min)
   - "Is there anything I didn't ask that you think is important?"
   - "Who else should I talk to about this?"
   - Thank them for their time
   - Share next steps (if any)

3. **Customize the script**: Adapt questions to the specific product area, persona, and research objectives. Add or remove sections based on the interview length available.

4. **Include a note-taking template**:
   ```
   Participant: [Name / ID]
   Date: [Date]
   Key Jobs: [What they're trying to accomplish]
   Current Solution: [What they use today]
   Biggest Pain: [Their #1 frustration]
   Desired Outcome: [What success looks like]
   Willingness to Pay: [How much they invest / would invest]
   Surprise Finding: [Something unexpected]
   Follow-up: [Next steps]
   ```

Save as markdown. Include both the script and the note-taking template.

**Refinement (normal+):** "Read every question and ask — could this be answered with a compliment, a hypothetical, or a future-tense answer? If yes, rewrite it past-tense and specific." Apply the Mom Test rules ruthlessly. Before locking, summarize the script structure + the riskiest question (most likely to lead the user) + the highest-leverage probe, and confirm: "Ready to lock, or revise?"

---

## Exploratory mode (`--depth`)

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md) — the agent works *with* the caller, not just *for* them. Mom-Test compliance is the load-bearing quality gate; `--depth` controls how aggressively the agent stress-tests for leading-question creep.

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

- **fast** — lighter discovery; default lens may be skipped if no caller concern triggers it; produce script with light Mom-Test review, single review at end
- **normal** (default) — discovery preamble below, line-by-line Mom-Test compliance check before locking, collaborative final review
- **deep** — everything in normal plus aggressive bias-hunting in question phrasing, business-panel lens (Christensen JTBD), and explicit "what won't this script teach us" stress-test

### Discovery preamble (normal+)

Before entering Phase 1's Plan Gate, ask via `AskUserQuestion`. These answers feed directly into Phase 1's plan:

- *What decision will this research inform? Without a decision attached, scripts drift toward "interesting but unactionable."*
- *Whose hypothesis are we trying to confirm? Awareness of confirmation pressure makes Mom-Test discipline easier.*
- *What's the past behavior we most want to surface? Future-tense or hypothetical questions ("would you use…?") are useless — past-tense and specific is the goal.*
- *What's the riskiest part of the product hypothesis? That's where the script's deepest probes should aim.*

### Thinking lenses (normal+)

- `council-kahneman` on each question — leading framing, anchoring, social-desirability pressure
- `council-socrates` on the persona — every interview script implicitly assumes things about who the user is and how they talk

### Business-panel lens (deep)

- *Christensen (JTBD):* "Each core-exploration question should help reveal the *job* the user is hiring a solution to do. If the question only reveals what they currently use, you're surfacing competitors, not the job."

### Refinement & final review

After drafting the script, pause: "Read every question and ask — could this be answered with a compliment, a hypothetical, or a future-tense answer? If yes, rewrite it past-tense and specific." Apply the Mom Test rules ruthlessly. Before writing/locking the final output, summarize the script structure + the riskiest question (most likely to lead the user) + the highest-leverage probe, and confirm: "Ready to lock, or revise?"

When logging usage, suffix the log line with `depth=[fast|normal|deep]`.

---

## Recommended invoking agents (Pattern A only)

This skill's artifact (a structured Mom-Test-compliant interview script) is **genre-thin** — its sections (Opening / Warm-up / Core / Probing / Wrap-up) don't split into authority-by-section. Multiple specialist agents can legitimately invoke this skill with their lens active, but each call produces one self-contained script. **Pattern B (orchestration) does NOT apply** — adding a second agent doesn't add a section; it would just produce a separate script. See [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns) for the pattern decision tree.

The skill can be invoked through any of these lenses:

- `head-of-product` — *primary lens caller.* Discovery interview lens; emphasizes JTBD probing, willingness-to-pay, audience-fit signals, comparable-titles questioning.
- `game-designer` — playtest follow-up interview lens; emphasizes specific past-gameplay behavior, mechanic-friction probing, fun-state language preservation.
- `ux-designer` — usability test follow-up lens; emphasizes flow-specific past behavior, friction-point capture, task-completion stories.
- `community-manager` — community-feedback interview lens; emphasizes participation history, social-context probing, community-driven motivation.

The Mom-Test discipline at the core of this skill (no leading questions, past-tense focus, no pitching, ask about their life not your idea) applies regardless of lens. The lens shifts what the script asks about, not what makes it a good script.

---

### Further Reading

- [User Interviews: The Ultimate Guide to Research Interviews](https://www.productcompass.pm/p/interviewing-customers-the-ultimate)
- [Continuous Product Discovery Masterclass (CPDM)](https://www.productcompass.pm/p/cpdm) (video course)
