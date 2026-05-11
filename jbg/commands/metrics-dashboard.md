---
description: "Define and design a product metrics dashboard with key metrics, data sources, visualization types, and alert thresholds. Use when creating a metrics dashboard, defining KPIs, setting up product analytics, or building a data monitoring plan. Socratic and depth-tunable — supports `--depth {fast|normal|deep}` (default: normal). Outputs to `claudedocs/analysis/[slug]-metrics-dashboard-[YYYY-MM-DD].md`."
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

1. **Identify the metrics framework** — organize metrics into layers:

   **North Star Metric**: The single metric that best captures core value delivery

   **Input Metrics** (3-5): The levers that drive the North Star

   **Health Metrics**: Guardrails that ensure overall product health

   **Business Metrics**: Revenue, cost, and unit economics

2. **For each metric, define**:

   | Metric | Definition | Data Source | Visualization | Target | Alert Threshold |
   |---|---|---|---|---|---|
   | [Name] | [Exact calculation: numerator/denominator, time window] | [Where the data comes from] | [Line chart / Bar / Number / Funnel] | [Goal value] | [When to trigger an alert] |

3. **Design the dashboard layout**:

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

4. **Set review cadence**:
   - **Daily**: Operational health (errors, latency, critical flows)
   - **Weekly**: Input metrics and engagement trends
   - **Monthly**: North Star, business metrics, OKR progress
   - **Quarterly**: Strategic review and metric recalibration

5. **Define alerts**:
   - What thresholds trigger investigation?
   - Who gets alerted and through what channel?
   - What's the expected response time?

6. **Recommend tools** based on the user's context:
   - Amplitude, Mixpanel, PostHog for product analytics
   - Looker, Metabase, Mode for SQL-based dashboards
   - Datadog, Grafana for operational health

Think step by step. Save the dashboard specification as a markdown document.

---

## Exploratory mode (`--depth`)

This skill follows the [JBG Cowork Skill Design Pattern](../../COMMAND_DESIGN_PATTERN.md) — the agent works *with* the caller, not just *for* them. Dashboard design fails most often when teams instrument vanity metrics that *feel* important; `--depth` controls how aggressively the agent applies the Yoskovitz "behavior-changing" test.

Pass `--depth {fast|normal|deep}` in `$ARGUMENTS` (default: `normal`).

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
3. **Output requirements** — the dashboard spec includes:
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
