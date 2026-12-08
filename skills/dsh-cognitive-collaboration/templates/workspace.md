# Workspace Control Plane Templates

Use these exact templates when initializing `.workspace/` for any project.
**SSOT Rule:** `.workspace/STATE.md` is the **sole** source of truth for goal, task tree, progress status, and `active_stack`. Never create duplicate trackers (`learning/INDEX.md`, `TASKS.md`, `LEARNING_PROGRESS.md`, `STATUS.md`).

---

## 1. `.workspace/STATE.md` (Required — L1 Global Navigation & SSOT)

```markdown
---
schema_version: "1.0"
project: "<project-slug>"
goal: "<single-sentence measurable project or learning objective>"
mode: "development" # development | repository-learning
layout: "overlay"   # overlay | external-workspace | progressive-reconstruction | knowledge-graph
domain_pack: null   # optional clarity pack, e.g. "systems-and-ml" | null
upstream:
  url: null
  repo_path: null
  baseline_commit: null
active_stack: ["T01"]
current_node_id: "T01"
updated_at: "2026-01-15" # YYYY-MM-DD
---

# Workspace State

## Active Focus
- **Current Node:** [T01 — <Node Title>](nodes/T01-<slug>.md) (`active`, target `L2`, owner `H+A`)
- **Return Parent:** `ROOT` (or link to suspended parent node when `active_stack` depth > 1)
- **Human Gate Status:** `pending` | `approved` | `not_required`
- **Next Action:** <single concrete next step>

## Task & Knowledge Tree
<!-- Status enum: planned | active | suspended | blocked | pending_verification | completed | archived | abandoned -->
| ID | Type | Parent | Title | Status | Depth (Ver/Tgt) | Owner | Node File |
|---|---|---|---|---|---|---|---|
| T01 | task | — | <Node Title> | active | —/L2 | H+A | nodes/T01-<slug>.md |

## Key Invariants & Constraints
- <Project constraint or locked architectural decision — link to node file for full rationale>

## Deferred Queue
- [ ] <1-line parked question> — *origin: <node_id>, reason deferred: <out of current exit_criteria>*

## Optional Extensions Index
<!-- Create ONLY on demand. Extensions MUST NEVER store task progress, active_stack, or node status. -->
- [ ] `MAP.md` — Global module map (architecture, dependencies, data flow, entry points)
- [ ] `TRANSFER.md` — Cross-project generalizable patterns
- [ ] `PROVENANCE.md` — Aggregated Upstream / Human / AI contribution ledger
- [ ] `labs/` — Executable prediction, trace, or reimplementation experiments
```

---

## 2. `.workspace/TRACE.md` (Required — Event-Driven Trajectory Log)

**Maintenance Rules:**
- **Event-driven ONLY:** Append entries exclusively on `init`, `enter_branch`, `exit_branch`, `complete_node`, `replan`, `human_gate_decision`, or `badcase_flagged`. Never log turn-by-turn chat.
- **Links over copies:** Summarize outcome in 1 line and link to `nodes/<id>-<slug>.md` and `labs/` instead of pasting explanations.
- **Progressive archiving:** Move closed entries that no longer affect active decisions into `## Archived Trace` inside a `<details>` block.

```markdown
# Workspace Trace

<!-- Append newest transitions under Active Trace. Allowed events: init | enter_branch | exit_branch | complete_node | replan | human_gate_decision | badcase_flagged -->

## Active Trace

### YYYY-MM-DD | init | T01 — <Short Title>
- Parent: ROOT
- Status: active
- Reason: <Why this project or node started>
- Outcome: pending
- Evidence: pending
- Knowledge: nodes/T01-<slug>.md
- Return: ROOT

### YYYY-MM-DD | enter_branch | K01 — <Short Title>
- Parent: T01
- Status: active
- Reason: <Specific cognitive blocker preventing progress on Parent>
- Outcome: pending
- Evidence: pending
- Knowledge: nodes/K01-<slug>.md
- Return: T01

## Archived Trace

<details>
<summary>Archived transitions (closed, no longer affecting active decisions)</summary>

<!-- Move old closed entries here -->

</details>
```

---

## 3. Optional Extension Stubs (Create ONLY On Demand)

> **Hard Constraint:** None of these files may duplicate `status`, `active_stack`, or completion tracking from `STATE.md`.

### `.workspace/MAP.md` (Global Mental Map — Architecture & Anchors Only)

```markdown
# Global Cognitive Map

- **Upstream Commit / Snapshot:** `<commit-sha or local-head>`

| Module | Responsibility | Dependencies | Key Data Flow | Source Entry | Target Depth |
|---|---|---|---|---|---|
| `<module>` | `<1-line role>` | `<deps>` | `<input -> output>` | `<path:symbol>` | `L2` |
```

### `.workspace/TRANSFER.md` (Reusable Cross-Project Knowledge)

```markdown
# Transferable Knowledge

### <Pattern / Principle Name>
- **Source Node:** [L01](nodes/L01-<slug>.md)
- **Core Mechanism:** <Project-independent principle>
- **When It Applies / Breaks:** <Preconditions & failure modes>
- **Transfer Proof:** <Independent scenario or problem solved with this pattern>
```

### `.workspace/PROVENANCE.md` (Three-Party Contribution Ledger)

```markdown
# Provenance & Contribution Ledger

- **Upstream URL:** `<url or N/A (greenfield)>`
- **Baseline Commit SHA:** `<sha or N/A>`
- **Local Commits / Branches:** `<branch @ sha>`

| Task / Node | Upstream Existing | Human Contribution (`H`) | AI Contribution (`A`) | Verification Evidence |
|---|---|---|---|---|
| `L01` Execution Loop | Original loop implementation | Drew state machine, predicted edge cases, coded minimal loop | Call-chain localization, code review | `labs/lab01/` tests, commit `<sha>` |
```
