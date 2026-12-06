# Protocol: From-Scratch Development (`development`)

Load this protocol when building a new project, subsystem, or significant feature where preserving human architectural ownership and verified understanding is an explicit goal.

## 1. Core Loop: Forward Construction

```text
Problem (Requirements)
  -> Cognitive Model (Working Principles)
  -> Design (Trade-offs & Decisions)
  -> Engineering Artifacts (src/, tests/, results/)
  -> Verification Feedback Loop (revise design & mental model with observed evidence)
```

Never skip directly from **Problem** to **Engineering Artifacts**. Code is the output of a verified mental model and explicit human decision, not a black-box substitute for them.

---

## 2. Project Initialization Checklist (7 Mandatory Gates)

Before editing or generating production source files in a new development workspace, complete and persist all 7 items in `.workspace/STATE.md` (and initial node files):

1. **Audit Prior Actions:** Inspect existing files and audit any prior AI-generated changes or assumptions already present in the repository.
2. **Define Goal & Deliverables:** Record the measurable final objective and concrete outputs in `.workspace/STATE.md` frontmatter (`goal`).
3. **Establish Working-Principle Model:** Co-build a plain-language system principle diagram (ASCII or Mermaid) explaining how components interact and how failures propagate.
4. **Decompose Modules & Dependencies:** Break the system into clear modules with explicit boundaries and dependency edges.
5. **Build the Project Task Tree:** Populate `.workspace/STATE.md` with structured task nodes (`T01`, `T02`, ...), each assigned a realistic `target_depth` (`L0–L4`).
6. **Assign Human–AI Responsibilities:** Explicitly tag every task node as `H`, `H+A`, `A+R`, or `A` and set `human_gate.required` (`true` for all `H`, `H+A`, `A+R` code-mutating tasks).
7. **Define Acceptance & Evaluation Criteria:** Specify observable pass/fail tests or experiment metrics in each task's `exit_criteria`.

---

## 3. Mandatory Subtask Pre-Brief (6 Elements Before Code Edits)

Before writing or modifying source code on any `H`, `H+A`, or `A+R` task node, create/update `.workspace/nodes/Txx-<slug>.md` (using `templates/learning-unit.md` Section 2) and present the 6-element pre-brief:

1. **Why:** Why this subtask exists and how it advances the parent goal.
2. **What:** Exact scope, affected files, and explicit non-goals.
3. **Principle:** Plain-language explanation of how the mechanism works. For `L2+` subtasks, apply **Anti-Leap (`BC-07`)**, **Explicit-Referent (`BC-08`)**, and **Layer-Scoped Terms (`BC-09`)**: declare a 1–2 line `Assumed Baseline`, justify abstractions via `Naive -> Breakage -> Bridge`, trace semantic-labeled values with named array axes under consistent premises (no unbridged teasers), repeat exact symbol names instead of bare pronouns, and bind overloaded lifecycle words (`finished/released/task/request/session`) to explicit System Layer + Subject + `X != Y` contrast.
4. **Input / Output:** Concrete interfaces, data contracts, and error/failure modes.
5. **Responsibility:** Exact `H / H+A / A+R / A` split and whether a Human Gate blocks code edits or completion.
6. **Acceptance:** Concrete verification command, test case, or observable behavior proving correctness.

**HARD GATE (`BC-04`):** Do NOT mutate project source files (`src/`, `tests/`, configs) until the human explicitly confirms the pre-brief and design selection, updating `human_gate.status: approved` in `nodes/Txx-*.md`.

---

## 4. Dual-Track Collaboration Rules

| Track | Human Owns | AI Provides |
|---|---|---|
| **Principles** | Mental model, questioning assumptions | Clear explanation, diagrams, provenance tags |
| **Design** | Choosing between alternatives & constraints | 2–3 concrete options with plain-language trade-offs and **concrete failure counter-examples** |
| **Implementation** | Core prototypes (`H`), spec/constraints (`H+A`), diff review (`A+R`) | Boilerplate/scaffolding (`A`), spec-driven implementation (`H+A`), targeted hints (`H`) |
| **Verification** | Reviewing results, predicting edge cases, interpreting experiments | Running tests, collecting measurements, surfacing anomalies |

### Handling Urgent Deadlines / Delivery-Mode Overrides

If the user faces a real deadline (e.g., live demo in 20 minutes) and explicitly requests an emergency `A` (AI-delegated) override on a learning-critical core component:
1. Still spend <= 60 seconds presenting the risk/blast-radius trade-off (e.g., smaller safe patch vs full feature vs demoing as-is) and get explicit 1-line human authorization before editing.
2. Never disguise emergency `A` code as `H` or `H+A`. Record `responsibility: "A"` in `nodes/Txx-*.md` and `provenance`.
3. **Mandatory Debt Anchor:** Immediately add a planned follow-up learning node (`Lxx`, `status: planned`, `target_depth: L2` or `L3`) in `.workspace/STATE.md` linked via `depends_on: [Txx]` so cognitive debt is tracked in L1 SSOT instead of relying on an unrecorded promise to "read it tonight."

---

## 5. Verification, Completion & Artifact Boundaries

- **Implementation != Verified Correctness:** Run real tests/checks and paste concrete evidence into `verification.evidence` (e.g., exact pytest command + pass count).
- **No Unverified Mastery (`BC-06`):** On `H`, `H+A`, and `A+R` tasks, do not set `status: completed` until `human_gate.status: approved`, `verification.human_verified: true`, and `verified_depth` is backed by a real human check (`explain`, `predict`, `modify`, `debug`, or `implement`).
- **Unified `.workspace/` Layout:**
  - Control plane & task rationale live exclusively in `.workspace/{STATE.md, TRACE.md, nodes/Txx-*.md}`.
  - Production code and tests live in `src/`, `tests/`, `results/`.
  - Create `.workspace/PROVENANCE.md` only on demand when summarizing contributions across multiple tasks.
  - If an outward-facing `docs/DESIGN.md` or `docs/PRINCIPLES.md` is needed for external readers, export it as a snapshot from `.workspace/nodes/` — never maintain it as a second live status tracker.
- **State Transition:** On completing `Txx` (or spawning a side branch `Kxx` via `protocols/exploration.md`), update `.workspace/STATE.md` and append a single transition event to `.workspace/TRACE.md`.
