---
description: "Analyze A/B test results with statistical significance, sample size validation, confidence intervals, and ship/extend/stop recommendations. Use when evaluating experiment results, checking if a test reached significance, interpreting split test data, or deciding whether to ship a variant. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal). Outputs to `claudedocs/analysis/[slug]-ab-test-[YYYY-MM-DD].md`."
---

## A/B Test Analysis

Evaluate A/B test results with statistical rigor and translate findings into clear product decisions.

### Context

You are analyzing A/B test results for **$ARGUMENTS**.

If the user provides data files (CSV, Excel, or analytics exports), read and analyze them directly. Generate Python scripts for statistical calculations when needed.

### Instructions

1. **Understand the experiment**:
   - What was the hypothesis?
   - What was changed (the variant)?
   - What is the primary metric? Any guardrail metrics?
   - How long did the test run?
   - What is the traffic split?

2. **Validate the test setup**:
   - **Sample size**: Is the sample large enough for the expected effect size?
     - Use the formula: n = (Z²α/2 × 2 × p × (1-p)) / MDE²
     - Flag if the test is underpowered (<80% power)
   - **Duration**: Did the test run for at least 1-2 full business cycles?
   - **Randomization**: Any evidence of sample ratio mismatch (SRM)?
   - **Novelty/primacy effects**: Was there enough time to wash out initial behavior changes?

3. **Calculate statistical significance**:
   - **Conversion rate** for control and variant
   - **Relative lift**: (variant - control) / control × 100
   - **p-value**: Using a two-tailed z-test or chi-squared test
   - **Confidence interval**: 95% CI for the difference
   - **Statistical significance**: Is p < 0.05?
   - **Practical significance**: Is the lift meaningful for the business?

   If the user provides raw data, generate and run a Python script to calculate these.

4. **Check guardrail metrics**:
   - Did any guardrail metrics (revenue, engagement, page load time) degrade?
   - A winning primary metric with degraded guardrails may not be a true win

5. **Interpret results**:

   | Outcome | Recommendation |
   |---|---|
   | Significant positive lift, no guardrail issues | **Ship it** — roll out to 100% |
   | Significant positive lift, guardrail concerns | **Investigate** — understand trade-offs before shipping |
   | Not significant, positive trend | **Extend the test** — need more data or larger effect |
   | Not significant, flat | **Stop the test** — no meaningful difference detected |
   | Significant negative lift | **Don't ship** — revert to control, analyze why |

6. **Provide the analysis summary**:
   ```
   ## A/B Test Results: [Test Name]

   **Hypothesis**: [What we expected]
   **Duration**: [X days] | **Sample**: [N control / M variant]

   | Metric | Control | Variant | Lift | p-value | Significant? |
   |---|---|---|---|---|---|
   | [Primary] | X% | Y% | +Z% | 0.0X | Yes/No |
   | [Guardrail] | ... | ... | ... | ... | ... |

   **Recommendation**: [Ship / Extend / Stop / Investigate]
   **Reasoning**: [Why]
   **Next steps**: [What to do]
   ```

Think step by step. Save as markdown. Generate Python scripts for calculations if raw data is provided.

---

## Exploratory mode (`--depth`)

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md) — the agent works *with* the caller, not just *for* them. A/B test interpretation is unusually high-stakes for sloppy-thinking; depth tuning controls how aggressively the agent stress-tests the team's interpretation.

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

- **fast** — minimal discovery; one `AskUserQuestion` if hypothesis or guardrails are unclear; produce stats + recommendation, single review at end
- **normal** (default) — discovery preamble below, explicit bias-check before locking the recommendation, refinement loop, collaborative final review
- **deep** — everything in normal plus business-panel-lens prompts at recommendation, more aggressive stress-testing for p-hacking and selection bias

### Discovery preamble (normal+)

Before producing the analysis, ask via `AskUserQuestion`:

- *Was the primary metric chosen before the test ran, or after looking at data? "After" means you may be reading noise as signal.*
- *Is anyone on the team emotionally invested in shipping the variant? Watch for motivated reasoning when interpreting marginal p-values.*
- *Were there other tests running concurrently on overlapping audiences? Interaction effects can produce false wins or false losses.*
- *What's the cost of being wrong? A 5% false-positive on a low-stakes UI tweak is fine; the same on a pricing change is not.*

### Thinking lenses (normal+)

- `council-kahneman` — confirmation bias on positive variants, optimism bias on "trending positive" non-significant results
- `council-feynman` on the recommendation — strip "p < 0.05, ship it" down to *what specifically* changed in player behavior and whether that's the change you wanted

### Business-panel lens (deep)

- *Ries (validated learning):* "What did this test teach beyond ship/no-ship? An experiment with no learning beyond the binary outcome is a wasted test — what's the next experiment this implies?"

### Refinement & final review

After producing the recommendation, pause: "If we ran this same test again next quarter, would we expect the same result? If not, what's the source of instability — and is shipping the right move given that?" Before locking the final output, summarize the recommendation + the strongest case against it (devil's advocate), and confirm: "Ready to lock, or revise?"

When logging usage, suffix the log line with `depth=[fast|normal|deep]`.

---

## Recommended invoking agents (Pattern A only)

This skill produces a statistical analysis with ship/extend/stop verdict — fundamentally **`analytics-engineer`'s primary deliverable**. **Pattern B (orchestration) does NOT apply** — significance and sample-size validation are statistical work, and the verdict follows directly from the statistical reading + guardrail metric review. Multi-agent participation would dilute statistical authority. See [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns) for the pattern decision tree.

The skill can be invoked through these lenses:

- `analytics-engineer` — *primary lens caller.* Statistical rigor, guardrail metric interpretation, verdict authoring. Default for any A/B analysis.
- `head-of-product` — *strategic-fit lens.* Emphasizes whether the verdict aligns with commercial promise (e.g., a statistically-significant uplift on a metric that wasn't strategically core).
- `game-designer` — *mechanic-test interpretation lens.* Emphasizes whether the test result reflects mechanic-design intent.
- `ux-designer` — *flow-test interpretation lens.* Emphasizes whether the test result reflects flow-design intent.

The verdict (ship / extend / stop) follows directly from the statistical analysis regardless of lens. Different lenses shift which secondary patterns get highlighted — does the team need this as a shipping decision (head-of-product) or as a learning artifact (game-designer / ux-designer)?

This skill complements `design-experiments` (which produces the test spec); `ab-test-analysis` is the post-test analysis side. The pair forms a closed loop on production-rigor experiment work.

---

### Further Reading

- [A/B Testing 101 + Examples](https://www.productcompass.pm/p/ab-testing-101-for-pms)
- [Testing Product Ideas: The Ultimate Validation Experiments Library](https://www.productcompass.pm/p/the-ultimate-experiments-library)
- [Are You Tracking the Right Metrics?](https://www.productcompass.pm/p/are-you-tracking-the-right-metrics)
