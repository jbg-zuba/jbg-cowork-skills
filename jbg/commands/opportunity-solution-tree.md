---
description: "Tree-mechanics primitive for the Opportunity Solution Tree (OST) — the persistent backbone artifact of Discovery in this toolkit. Provides CRUD operations on a strict-tree OST file: `--op {init|read|add|edit|remove|validate}` with per-layer schemas (Outcome / Opportunity / Solution / Hypothesis). Mutating ops (init/add/edit/remove) require `ExitPlanMode` approval before writing to the OST file. Not an exploratory skill — for guided OST sessions with skill-routing per layer, use the `explore-ost` orchestrator command. Other skills and orchestrators call this skill directly for programmatic single-node operations. Outputs to `claudedocs/discovery/[slug]-ost-[scope].md` (one file per scope, one tree per outcome scope, maintained over months/years)."
---

## Opportunity Solution Tree (OST) — Mechanics

This skill is a **primitive** — it provides CRUD operations on the OST artifact and enforces tree integrity. It is not Socratic, not depth-tunable, and does not run a Pattern B agent consult. For a guided OST session that walks the caller through Outcome → Opportunity → Solution → Hypothesis layers with per-layer skill-hooks, use **`/jbg:explore-ost`** (orchestrator command).

This skill is intended for:

- **Programmatic node operations** invoked by other skills/orchestrators (e.g., a post-launch synthesis chain adding signal-shaped opportunities; `explore-ost` adds/edits/removes nodes during a guided session)
- **Quick captures** by users who already know what they want to add and don't need a guided walk
- **Tree integrity validation** on demand (called before milestone reviews or during catalog audits)

### Domain Context

The **Opportunity Solution Tree** (Teresa Torres, *Continuous Discovery Habits*) connects a desired Outcome to customer Opportunities, candidate Solutions, and testable Hypotheses. This toolkit treats Hypotheses as a 4th layer of the OST (canonically called "Experiments" by Torres but framed as "Hypotheses" here — the testable claim is the OST node, the experiment spec to test it lives outside the OST in `design-experiments` output).

**Layer model (strict tree):**

```
Outcome
  └── Opportunity
        └── Solution
              └── Hypothesis
```

Each child has exactly one parent. Cascade-delete removes the subtree rooted at the deleted node.

**Key principle preserved across operations:** opportunities are customer needs/pains/wants — not features. Solutions are candidate ways to address opportunities. Hypotheses are testable claims about whether a solution will produce the predicted change.

### Scope flexibility

OST is **scope-neutral**. One file per scope:

- **Product scope** — `claudedocs/discovery/[slug]-ost-product.md`. Outcome is a top-level KPI (D7 retention, Year-1 SOM, etc.).
- **Feature scope** — `claudedocs/discovery/[slug]-ost-feature-[name].md`. Outcome is feature-specific (time-to-first-multiplayer-match, feature adoption rate, etc.).
- **Flow scope** — `claudedocs/discovery/[slug]-ost-flow-[name].md`. Outcome is flow-specific (matchmaking-entry success rate, onboarding completion, etc.).

A project can have multiple OSTs alive simultaneously — typically one product-scope plus 0–N feature/flow trees. Trees are not auto-linked across scopes.

---

## Plan Gate Protocol (MANDATORY for mutating ops)

**This is the load-bearing contract of this command. Every mutating-op phase below begins with a Plan Gate. There are no exceptions.**

The OST is a persistent backbone artifact maintained over months / years. Even single-node operations are decisions about the tree's structure — that's why mutating ops gate before writing. Read-only ops (`--op read`, `--op validate`) are exempt because they do not modify the file.

Before any file-writing work in a mutating-op phase, you MUST execute these three steps in order:

**1. Ask unknowns first.** Use `AskUserQuestion` to resolve any load-bearing input you cannot determine through file inspection or caller-supplied parameters (e.g., missing required fields, ambiguous parent target, unclear layer choice). Cluster questions by concern. Skip this step only if there are genuinely no unknowns — never skip to be polite or to move faster.

**2. Call `ExitPlanMode`.** Submit a structured plan. It MUST include all of:
   - **Knowns** — what's established so far (file existence / state, parent node identity, layer position, supplied fields)
   - **Assumptions** — every load-bearing assumption you're about to act on (default status values, parent-layer inference, ID-allocation expectation)
   - **Approach** — file path, exact mutation to perform, integrity re-validation step, history-line written
   - **Lens** — which thinking lens applies at this phase and the skeptical question it forces
   - **Open questions** — anything still uncertain the user should weigh in on at approval time
   - Plus any **Plan must cover** items specified in the phase block below

**3. Halt until approved.** Approval means the user accepts the plan via the `ExitPlanMode` action. **Affirmative chat replies do NOT substitute for accepting the plan.** Between submitting the plan and receiving approval, do not call any tool other than `AskUserQuestion` (for clarification) or a revised `ExitPlanMode`. Do not write to the OST file or any artifact-producing tool.

If the user's response materially changes your knowns or assumptions, resubmit `ExitPlanMode` with the revised plan before continuing.

**Programmatic / chained invocations.** When this skill is called by another skill or orchestrator (e.g., `signal-triage` chaining a batch of `--op add` calls, or `explore-ost` adding a node during a guided session), the Plan Gate is satisfied by the calling skill's already-approved plan IF that plan explicitly covers the OST mutation (operation, layer, parent, field values). If the calling skill's plan does not cover the mutation in advance, this skill must run its own Plan Gate before writing. Read-only ops (`--op read`, `--op validate`) never require a Plan Gate.

**Per-op gate applicability:**

| Op | Plan Gate required? |
|---|---|
| `init` | yes (creates new file — see Phase: Init) |
| `add` | yes (writes a node — see Phase: Add) |
| `edit` | yes (mutates fields — see Phase: Edit) |
| `remove` | yes — and additionally the existing in-op confirmation step (see Phase: Remove) |
| `read` | no |
| `validate` | no |

---

## Operations API

Invocation: `$ARGUMENTS` includes `--op <operation>` plus operation-specific parameters. Default if `--op` is omitted: error with usage hint pointing to `explore-ost` for guided work.

### `--op init` — Phase: Init (Plan Gate required)

Create a new OST file for a given scope.

**Required parameters:**
- `--slug <project-slug>`
- `--scope <product | feature:[name] | flow:[name]>`
- `--outcome <statement>` — the root Outcome's statement
- `--metric <metric>` — the measurable metric tied to the outcome
- `--time-horizon <horizon>` — when this outcome should be measurable (e.g., "Q3 2026", "30 days post-launch")
- `--source <source>` — where the outcome came from (e.g., "GCD Section 8", "product-strategy Phase 3", "post-launch metric drift", "stakeholder mandate")

**Plan must cover (before writing):**
- Resolved target file path and absence-check result
- The root Outcome statement, metric, time horizon, and named source
- Whether this OST is intended as a long-lived backbone (months / years) and any cross-scope coordination

**Behavior:**
1. Compute target file path from slug + scope.
2. If file exists, abort with error: "OST already exists at [path]. Use `--op read` to inspect or `--op add` to extend."
3. Generate root Outcome node with ID `OUT-001`.
4. Write file with header + the single Outcome node + empty Opportunity / Solution / Hypothesis sections.
5. Return: created file path + root node ID.

### `--op read` — read-only (no Plan Gate)

Read the current state of an OST and return its parsed structure.

**Required parameters:**
- `--slug <project-slug>`
- `--scope <product | feature:[name] | flow:[name]>`

**Optional parameters:**
- `--node <id>` — return only the specified node and its subtree
- `--layer <outcomes|opportunities|solutions|hypotheses>` — return only nodes at the specified layer

**Behavior:**
1. Load the OST file. If absent, return error: "No OST exists for slug=[slug] scope=[scope]. Use `--op init` to create one."
2. Parse all nodes. Validate parent references resolve.
3. Return structure (in conversation): tree summary + node-by-node listing matching any filter.

### `--op add` — Phase: Add (Plan Gate required)

Add a single new node to the tree.

**Required parameters:**
- `--slug <project-slug>`
- `--scope <product | feature:[name] | flow:[name]>`
- `--layer <outcome|opportunity|solution|hypothesis>` — which layer to add at
- `--parent <id>` — parent node ID. Required for `opportunity`, `solution`, `hypothesis`. For `outcome`: omit (a tree can have multiple Outcomes at the root if `explore-ost` is operating in multi-outcome mode).
- Layer-specific fields (see Per-Layer Schemas below)

**Plan must cover (before writing):**
- Target layer and confirmed parent node ID + parent layer match
- All required layer-specific field values (per Per-Layer Schemas)
- For `opportunity`: customer-framing check — is the statement a customer need/pain/want, not a feature?
- Allocated ID (or note that allocation happens at write time)
- For programmatic invocations: confirmation that the calling skill's plan already covered this exact mutation

**Behavior:**
1. Load OST file. Error if absent.
2. Validate `--parent` exists at the layer above the target. Error if mismatch (e.g., trying to add a Solution under an Outcome directly).
3. Generate new ID for the layer (next available `OPP-NNN`, `SOL-NNN`, `HYP-NNN`, `OUT-NNN`).
4. Append the node under its parent in the file structure.
5. Re-validate tree integrity.
6. Return: created node ID + summary.

### `--op edit` — Phase: Edit (Plan Gate required)

Edit fields on an existing node.

**Required parameters:**
- `--slug <project-slug>`
- `--scope <product | feature:[name] | flow:[name]>`
- `--node <id>` — the ID of the node to edit
- One or more layer-specific field flags to update

**Plan must cover (before writing):**
- Existing node state (loaded values for the fields being changed)
- Each field being changed: old value → new value
- Confirmation that no required field is being cleared (required fields can change, not be cleared)
- Reason for the edit (for the Edit History entry)

**Behavior:**
1. Load OST file. Error if absent or node not found.
2. Apply field updates. Required fields cannot be cleared (only changed).
3. Append a one-line entry to the node's `## Edit History` block (timestamp + brief summary).
4. Re-validate tree integrity.
5. Return: updated node summary.

### `--op remove` — Phase: Remove (Plan Gate required + in-op confirmation)

Remove a node and cascade-delete its subtree (strict tree — all descendants are removed).

**Required parameters:**
- `--slug <project-slug>`
- `--scope <product | feature:[name] | flow:[name]>`
- `--node <id>` — the ID of the node to remove

**Plan must cover (before writing):**
- Target node and the full computed subtree (every descendant ID about to be removed)
- Reason for removal (for the Tree History line)
- Whether any descendant has `experiment_ref` set or other external links that would be broken
- Acknowledgement that the in-op confirmation step is still required after plan approval — Plan Gate approval does not bypass the destructive-action confirmation

**Behavior:**
1. Load OST file. Error if absent or node not found.
2. Compute the subtree (the node + all descendants).
3. **Confirm with the caller** before deletion: list every node about to be removed and require explicit confirmation. (This is the only place this skill performs interactive confirmation — it's a destructive operation.)
4. Remove the subtree from the file.
5. Re-validate tree integrity.
6. Append a single line to the file's `## Tree History` section: `[YYYY-MM-DD] | removed | [node-id] + [N] descendants | [optional reason from caller]`.
7. Return: count of nodes removed + their IDs.

### `--op validate` — read-only (no Plan Gate)

Run a tree integrity check without modifying the file.

**Required parameters:**
- `--slug <project-slug>`
- `--scope <product | feature:[name] | flow:[name]>`

**Behavior:**
1. Load OST file.
2. Check: every non-root node has a resolvable parent; every node has all required fields per its layer; no duplicate IDs; layer transitions are correct (Opportunity parent is Outcome; Solution parent is Opportunity; Hypothesis parent is Solution).
3. Return: PASS or list of integrity errors with node IDs.

---

## Per-Layer Schemas

### Outcome

| Field | Required | Notes |
|---|---|---|
| `id` | yes (auto) | `OUT-NNN` |
| `statement` | yes | What outcome are we pursuing? Should be specific and measurable. |
| `metric` | yes | The measurable indicator (e.g., "D7 retention ≥ 40%") |
| `time_horizon` | yes | When this should be measurable |
| `source` | yes | Where the outcome came from |
| `status` | yes (default `active`) | `active` / `paused` / `retired` |

### Opportunity

| Field | Required | Notes |
|---|---|---|
| `id` | yes (auto) | `OPP-NNN` |
| `parent_outcome` | yes | ID of the Outcome this maps to |
| `statement` | yes | Customer-framed: "I struggle to..." or "I wish I could..." |
| `evidence_source` | yes | `assumption` / `signal` / `interview` / `inferred` |
| `confidence` | yes | `H` / `M` / `L` |
| `notes` | no | Free text |

### Solution

| Field | Required | Notes |
|---|---|---|
| `id` | yes (auto) | `SOL-NNN` |
| `parent_opportunity` | yes | ID of the Opportunity this addresses |
| `statement` | yes | What we'd build/change |
| `status` | yes (default `proposed`) | `proposed` / `in-design` / `shipped` / `killed` |
| `notes` | no | Free text |

### Hypothesis

| Field | Required | Notes |
|---|---|---|
| `id` | yes (auto) | `HYP-NNN` |
| `parent_solution` | yes | ID of the Solution this hypothesis tests |
| `statement` | yes | XYZ form: "If we ship X, then Y population will Z" |
| `evidence_required` | yes | What would prove or disprove it |
| `status` | yes (default `untested`) | `untested` / `in-experiment` / `validated` / `falsified` |
| `experiment_ref` | no | If `design-experiments` has produced an experiment spec for this hypothesis, the path to that file |

---

## File Format

Each OST file is markdown with YAML front-matter blocks per node. The format is parseable by both humans and tools.

```markdown
# OST — [Project Title] — [Scope]

**Slug:** [slug]
**Scope:** [product | feature: [name] | flow: [name]]
**Initialized:** [YYYY-MM-DD]
**Last touched:** [YYYY-MM-DD]

## Outcomes

```yaml
- id: OUT-001
  statement: "Increase 7-day retention to 40%"
  metric: "D7 retention rate"
  time_horizon: "30 days post-launch"
  source: "GCD Section 8"
  status: active
```

## Opportunities

```yaml
- id: OPP-001
  parent_outcome: OUT-001
  statement: "Players quit after the first match because they don't know what to do next"
  evidence_source: signal
  confidence: H
```

## Solutions

```yaml
- id: SOL-001
  parent_opportunity: OPP-001
  statement: "Add a post-match next-action prompt"
  status: proposed
```

## Hypotheses

```yaml
- id: HYP-001
  parent_solution: SOL-001
  statement: "If we add a post-match next-action prompt, then 60% of first-match players will start a second match within 5 minutes"
  evidence_required: "Behavioral telemetry on second-match-start time, segmented by first-match exit path"
  status: untested
```

## Tree History

[YYYY-MM-DD] | initialized | OUT-001 | source: GCD Section 8
[YYYY-MM-DD] | added | OPP-001 under OUT-001
[YYYY-MM-DD] | added | SOL-001 under OPP-001
```

(The triple-backtick YAML blocks are illustrative — the actual file uses one block per layer, with all nodes at that layer as a YAML list.)

---

## Anti-patterns

Do not:

- Run a guided OST authoring session through this skill — that's `explore-ost`'s job. This skill is a primitive.
- Skip the Plan Gate on any mutating op (`init` / `add` / `edit` / `remove`) when invoked directly. When chained from another skill, the calling skill's plan must explicitly cover the mutation.
- Skip the confirmation step on `--op remove` — cascade-delete is destructive and the in-op confirmation is required in addition to the Plan Gate.
- Add a node without validating its parent exists at the layer above
- Edit a node's required fields to empty values — required fields can change but not be cleared
- Manually edit OST files in ways that break ID uniqueness or the parent chain — use `--op edit` and `--op validate`

## When to use which skill

- **You want to add/edit/remove a single specific node and you know exactly what you want** → call this skill directly with `--op {add|edit|remove}`
- **You want a guided session that asks what you want to do and offers exploratory skills at decision points** → use `/jbg:explore-ost`
- **You want to read or audit the tree** → call this skill with `--op {read|validate}`
- **You're processing opportunities programmatically** (e.g., chaining `signal-triage` output into OST updates) → call this skill directly with `--op add` per opportunity

---

### Further Reading

- [The Extended Opportunity Solution Tree](https://www.productcompass.pm/p/the-extended-opportunity-solution-tree)
- [What Is Product Discovery? The Ultimate Guide Step-by-Step](https://www.productcompass.pm/p/what-exactly-is-product-discovery)
- [Continuous Product Discovery Masterclass (CPDM)](https://www.productcompass.pm/p/cpdm) (video course)
