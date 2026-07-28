---
description: "Define and design a product metrics dashboard with key metrics, data sources, visualization types, and alert thresholds. Use when creating a metrics dashboard, defining KPIs, setting up product analytics, or building a data monitoring plan. Every phase requires `ExitPlanMode` approval before work begins. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal). Outputs to `claudedocs/analytics/[slug]-metrics-dashboard-[YYYY-MM-DD].md`."
---

## Product Metrics Dashboard

Design a comprehensive product metrics dashboard with the right metrics, visualizations, and alert thresholds.

### Context

You are designing a metrics dashboard for **$ARGUMENTS**.

If the user provides files (existing dashboards, analytics data, OKRs, or strategy docs), read them first.

### Domain Context

**Metrics vs KPIs vs NSM**: Metrics = all measurable things. KPIs = a few key quantitative metrics tracked over a longer period. North Star Metric = a single customer-centric KPI that is a leading indicator of business success.

**4 criteria for a good metric** (Ben Yoskovitz, *Lean Analytics*): (1) Understandable — creates a common language. (2) Comparative — over time, not a snapshot. (3) Ratio or Rate — more revealing than whole numbers. (4) Behavior-changing — the Golden Rule: "If a metric won't change how you behave, it's a bad metric."

**8 metric types**: Vanity vs Actionable (only actionable metrics change behavior), Qualitative vs Quantitative (WHAT vs WHY — you need both; never stop talking to customers), Exploratory vs Reporting (explore data to uncover unexpected insights), Lagging vs Leading (leading indicators enable faster learning cycles, e.g. customer complaints predict churn).

**5 action steps**: (1) Audit metrics against the 4 good-metric criteria. (2) Update dashboards — ensure all key metrics are good ones. (3) Identify vanity metrics — be careful how you use them. (4) Classify leading vs lagging indicators. (5) Pick one problem and dig deep into the data.

For case studies and more detail: [Are You Tracking the Right Metrics?](https://www.productcompass.pm/p/are-you-tracking-the-right-metrics) by Ben Yoskovitz

### Instructions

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

### Phase 1: Metric Selection & Definitions

**Objective:** Lock the metric framework (North Star + Inputs + Health + Business) and produce a complete per-metric definition table.

**Plan must cover:**
- Whose dashboard this is (exec / PM / ops / designer) — drives which metrics belong
- North Star candidate vs. what the team actually optimizes for (when these diverge, the dashboard codifies the wrong incentives)
- Input metrics (3–5 levers that drive the North Star)
- Health metrics (guardrails)
- Business metrics (revenue / cost / unit economics)
- For each metric, the Yoskovitz behavior-changing test: "What decision changes if this moves? If none, it's vanity — cut or move to a different surface."
- Data sources available + any caller-provided files (OKRs, strategy docs, existing dashboards)
- **Default lens:** `council-feynman` on each metric — "Strip 'this is important' down to *what specifically* it measures and *what action* it triggers."

**Work (after approval):**

*Identify the metrics framework* — organize metrics into layers:

**North Star Metric**: The single metric that best captures core value delivery

**Input Metrics** (3-5): The levers that drive the North Star

**Health Metrics**: Guardrails that ensure overall product health

**Business Metrics**: Revenue, cost, and unit economics

*For each metric, define*:

| Metric | Definition | Data Source | Visualization | Target | Alert Threshold |
|---|---|---|---|---|---|
| [Name] | [Exact calculation: numerator/denominator, time window] | [Where the data comes from] | [Line chart / Bar / Number / Funnel] | [Goal value] | [When to trigger an alert] |

**Refinement (normal+):** "Of the listed metrics, which one is most likely to be ignored within a month? Re-examine — is it decision-driving or status-displaying? Cut or move the status-displaying ones."

---

### Phase 2: Dashboard Layout, Cadence, Alerts & Output

**Objective:** Design the dashboard layout, set review cadence, define alert mechanics, recommend tools, and save the dashboard specification.

**Plan must cover:**
- Critical inputs from Phase 1: locked metric set + per-metric definitions
- Layout priorities (what sits at the top, what's collapsed)
- Review cadence per metric tier (daily ops, weekly inputs, monthly North Star + business, quarterly strategic)
- Alert mechanics — thresholds that trigger investigation, owners, channels, response time
- Tool recommendation criteria (Amplitude / Mixpanel / PostHog vs Looker / Metabase / Mode vs Datadog / Grafana)
- Output path: `claudedocs/analytics/[slug]-metrics-dashboard-[YYYY-MM-DD].md`
- **Default lens:** `council-meadows` on alert thresholds — "Aggressive thresholds cause alarm fatigue; loose thresholds hide problems. What behavior does each alert threshold incentivize?"

**Work (after approval):**

*Design the dashboard layout*:

```
┌─────────────────────────────────────────────┐
│  NORTH STAR: [Metric] — [Current Value]     │
│  Trend: [↑/↓ X% vs last period]             │
├──────────────────┬──────────────────────────┤
│  Input Metric 1  │  Input Metric 2          │
│  [Sparkline]     │  [Sparkline]             │
├──────────────────┼──────────────────────────┤
│  Input Metric 3  │  Input Metric 4          │
│  [Sparkline]     │  [Sparkline]             │
├──────────────────┴──────────────────────────┤
│  HEALTH: [Latency] [Error Rate] [NPS]       │
├─────────────────────────────────────────────┤
│  BUSINESS: [MRR] [CAC] [LTV] [Churn]        │
└─────────────────────────────────────────────┘
```

*Set review cadence*:
- **Daily**: Operational health (errors, latency, critical flows)
- **Weekly**: Input metrics and engagement trends
- **Monthly**: North Star, business metrics, OKR progress
- **Quarterly**: Strategic review and metric recalibration

*Define alerts*:
- What thresholds trigger investigation?
- Who gets alerted and through what channel?
- What's the expected response time?

*Recommend tools* based on the user's context:
- Amplitude, Mixpanel, PostHog for product analytics
- Looker, Metabase, Mode for SQL-based dashboards
- Datadog, Grafana for operational health

Think step by step. Save the dashboard specification as a markdown document.

**Final review (normal+):** Summarize the North Star + 3 input metrics + which metrics are *load-bearing for decisions* (not status), and confirm: "Ready to lock, or revise?"

---

## Exploratory mode (`--depth`)

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md) — the agent works *with* the caller, not just *for* them. Dashboard design fails most often when teams instrument vanity metrics that *feel* important; `--depth` controls how aggressively the agent applies the Yoskovitz "behavior-changing" test.

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

**Depth affects research aggressiveness and lens use only. The Plan Gate Protocol applies identically at every depth — there is no "fast gate" or "collapsed gate".**

- **fast** — minimal discovery; one `AskUserQuestion` if North Star and product context are unclear; lighter vanity-metric audit; produce dashboard, single review at end
- **normal** (default) — discovery preamble below, explicit vanity-vs-actionable check on every metric, refinement loop before locking, collaborative final review
- **deep** — everything in normal plus business-panel-lens prompts (Drucker on effectiveness), aggressive challenge to "we should track everything"

### Discovery preamble (normal+)

Before identifying metrics, ask via `AskUserQuestion`:

- *For each metric you're tempted to add — what decision would change if it moved? If "none," it's vanity. The Yoskovitz test is the most important question.*
- *What metric is the team currently tracking that no one looks at? That's evidence dashboards drift toward instrumentation theater — design against it.*
- *Whose dashboard is this — exec, PM, ops, designer? Each role needs different metrics; trying to serve all roles in one dashboard usually serves none.*
- *What's the team's North Star candidate vs. what they actually optimize for? When those diverge, the dashboard codifies the wrong incentives.*

### Thinking lenses (normal+)

- `council-feynman` on each metric — strip "this is important" down to *what specifically* it measures and what action it triggers
- `council-kahneman` — anchoring on metrics inherited from prior dashboards, availability bias on metrics that are easy to instrument
- `council-meadows` on alert thresholds — what behavior do alerts incentivize? Aggressive thresholds cause alarm fatigue; loose thresholds hide problems

### Business-panel lens (deep)

- *Drucker (effectiveness):* "What gets measured gets managed — but only if the measurement triggers action. Which metrics on this dashboard are *decision-driving* vs. *status-displaying*? Cut or move the latter."

### Refinement & final review

After producing the dashboard, pause: "Of the listed metrics, which one is most likely to be ignored within a month? Which one's threshold will trigger so often that the team mutes the alert? Re-examine those." Before writing/locking the final output, summarize the North Star + 3 input metrics + which metrics are *load-bearing for decisions* (not status), and confirm: "Ready to lock, or revise?"

When logging usage, suffix the log line with `depth=[fast|normal|deep]`.

---

## Agent consultation protocol (Pattern B)

This skill produces a dashboard spec whose decisions split between metric selection (which metrics matter — head-of-product's domain via GCD Success Metrics) and dashboard format (data sources, visualization types, alert thresholds — analytics-engineer's domain). Per [COMMAND_DESIGN_PATTERN.md § Multi-Agent Patterns](../../COMMAND_DESIGN_PATTERN.md#multi-agent-patterns), it orchestrates a consult when run at `--depth normal` or `--depth deep`. Without head-of-product, the dashboard would be technically valid but strategically off; without analytics-engineer, the dashboard wouldn't be implementable.

### Default roster (decision-makers)

| Agent | Decision owned | Section |
|---|---|---|
| `analytics-engineer` | Data sources, visualization types, alert thresholds, dashboard spec format | Spec format + technical layer |
| `head-of-product` | Which metrics matter for product strategy (Success Metrics from GCD), commercial-promise alignment of metric set | Metric selection |

### Context-derived candidates (proposed per-call, caller approves)

| Agent | When to include |
|---|---|
| `live-ops-designer` | When game has live-service shape — operational health metrics (cadence health, retention by content drop, monetization rhythm) |
| `game-designer` | When balance / progression metrics are in scope (mechanic-tuning observability) |
| `ux-designer` | When funnel / flow metrics are in scope (onboarding, friction-point detection) |
| `community-manager` | When sentiment / community-health metrics are part of the dashboard |

### Dispatch

Parallel default. `head-of-product` selects the metric set; `analytics-engineer` specs the dashboard format around that selection. Caller can override at the roster confirmation gate.

### Cost note

Default roster: 2 dispatches. Default + all context-derived: 6. Below the >10 confirmation gate. `--depth fast` suppresses Pattern B (skip-orchestration default — single-lens analytics-engineer run is the typical fast-mode shape).

### Workflow gates added by this protocol

1. **Roster confirmation gate** — fires after the existing input-confirmation step (concept + success-metric goals confirmed) and before metric selection. Mandatory `AskUserQuestion` proposing Default roster + any context-derived adds (matched to which metric categories are in scope), dispatch shape, and the skip-orchestration option (always offered).
2. **Open Question batching gate** — fires between agent return and dashboard spec compilation. Mandatory `AskUserQuestion` if any agent surfaced Open Questions per the [Agent-Return Contract](../../COMMAND_DESIGN_PATTERN.md#agent-return-contract-the-no-assumptions-rule).
3. **Plan Gate inheritance** — every dispatched agent operates under the Plan Gate Protocol defined above. The orchestrating skill either wraps the dispatch inside an already-approved plan (covering dispatch shape and what each agent will produce), or each dispatched agent runs its own Plan Gate before producing artifact-level work.
4. **Output requirements** — the dashboard spec includes:
   - `## Contributing Agents` — which agents contributed metric selection vs spec format
   - `## Points of Disagreement` (when surfaced) — common location: head-of-product wants strategic metrics that analytics-engineer says are unmeasurable with current telemetry; surface the gap explicitly so the team can decide whether to instrument.

---

### Further Reading

- [The Ultimate List of Product Metrics](https://www.productcompass.pm/p/the-ultimate-list-of-product-metrics)
- [The North Star Framework 101](https://www.productcompass.pm/p/the-north-star-framework-101)
- [The Product Analytics Playbook: AARRR, HEART, Cohorts & Funnels for PMs](https://www.productcompass.pm/p/the-product-analytics-playbook-aarrr)
- [AARRR (Pirate) Metrics: The 5-Stage Framework for Growth](https://www.productcompass.pm/p/aarrr-pirate-metrics)
- [The Google HEART Framework: Your Guide to Measuring User-Centric Success](https://www.productcompass.pm/p/the-google-heart-framework)
- [Funnel Analysis 101: How to Track and Optimize Your User Journey](https://www.productcompass.pm/p/funnel-analysis)
- [Are You Tracking the Right Metrics?](https://www.productcompass.pm/p/are-you-tracking-the-right-metrics)
- [Continuous Product Discovery Masterclass (CPDM)](https://www.productcompass.pm/p/cpdm) (video course)
