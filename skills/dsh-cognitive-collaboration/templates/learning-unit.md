# Node & Learning Unit Templates

Every file under `.workspace/nodes/<id>-<slug>.md` MUST begin with YAML frontmatter that strictly conforms to `schemas/node.schema.json`.
Choose the body layout matching `type` (`learning`, `task`, or `exploration`). Do not delete `[REQUIRED]` sections.

---

## 1. Learning Unit Node (`Lxx`, `type: learning`) — Primary 9-Section Template

```markdown
---
schema_version: "1.0"
id: "L01"
title: "Agent Execution Loop"
type: "learning"
mode: "repository-learning"
status: "active"
parent_id: null
return_to: null
children_ids: []
depends_on: []
target_depth: "L3"
verified_depth: null
prior_knowledge: "warm" # cold | warm | unknown
warmup_completed: false
responsibility: "H+A"
human_gate:
  required: true
  status: "pending"
  reviewed_at: null
  notes: null
exit_criteria:
  - "Human explains state transitions and error recovery without reading notes."
  - "Human predicts behavior on perturbed tool-error input and verifies against runtime trace."
  - "Human designs and implements a minimal execution loop independently."
verification:
  human_verified: false
  method: "none"
  evidence: []
  verified_at: null
source_anchors:
  upstream_commit: "<baseline-sha>"
  entry_points: ["src/agent/loop.py:run_loop"]
  files_and_symbols: ["src/agent/loop.py:AgentLoop", "src/agent/state.py:LoopState"]
  docs: ["README.md#architecture"]
provenance:
  upstream_existing: ["Original AgentLoop implementation"]
  human_contributions: []
  ai_contributions: []
  evidence_refs: []
artifacts: []
deferred_questions: []
reason: "Understand core control loop deeply enough to reimplement and extend."
outcome: ""
created_at: "2026-01-15" # YYYY-MM-DD
updated_at: "2026-01-15" # YYYY-MM-DD
---

# Learning Unit: L01 — Agent Execution Loop

## 1. Objective [REQUIRED]
- **Goal:** <What functional mechanism this unit targets and why it matters>
- **Parent Node:** `ROOT` (or `[Txx](...)`)
- **Target Depth:** `L3` (Design & Implement)
- **Exit Criteria:** Matches frontmatter `exit_criteria`.

## 2. Source Anchors [REQUIRED]
- **Upstream Commit:** `<sha>`
- **Entry Point:** `<file:line / symbol>`
- **Relevant Files & Symbols:** `<list>`
- **Related Docs:** `<links>`

## 3. Starting Gate: Cold-Start Training Set vs. Warm-Start Initial Model [REQUIRED — `BC-10`]
> **Protocol Gate:** Choose exactly one entry path based on `frontmatter.prior_knowledge`:
> - **Cold Start (`prior_knowledge: cold` — zero prior intuition):** Complete Stage A (1 governing Root Constraint + 2 worked positive examples + 1 failure counter-example, **no raw code/diagram dump**) -> Stage B (1 low-barrier Faded Fill-in check). Set `warmup_completed: true` when intuition converges, then unlock Section 4. *(Warmup != `L2` verification!)*
> - **Warm Start (`prior_knowledge: warm` — rough mental model exists):** Human writes their 2–3 sentence initial hypothesis BEFORE AI unveils full source mechanics. Incomplete or wrong guesses are expected and valuable.

<Warm-Start human initial model OR Cold-Start Stage A (2+1 examples) + Stage B faded check record>

## 4. Mechanism & Evidence [AI-Assisted]
> **Micro-Clarity Rules (`BC-07`, `BC-08` & `BC-09`):** On `L2+` units, fill all sub-slots below (plus active domain pack rules such as `packs/systems-and-ml.md` when applicable), repeat exact entity/symbol names (zero bare `it/this/它/这个/此时` across >= 2 entities), obey single-example premises strictly (`Switch Premise:` for alternate cases), and never append unbridged next-lesson teasers.

- **Assumed Baseline [REQUIRED for L2+]:** *Assumed known:* `<list>` · *Not assumed (will explain or defer):* `<list>`
- **Governing Root Constraint [REQUIRED for L2+]:** `<1 physical/logical hard constraint forcing this design; tie subsequent branches back to it>`
- **Scope & Layer Disambiguation [REQUIRED when lifecycle/resource terms appear — `BC-09`]:**
  - `<Exact System Layer + Subject>` + `<1-line X != Y contrast against adjacent layers>`
- **Inputs, Outputs & Responsibility:** <concise contract; define every new symbol in 1 line before using it>
- **Enclosing Control Flow & Exact State Mutations [REQUIRED for L2+]:** <minimal outer caller skeleton + exact mutated state anchored to `file:line`; no symbol-paraphrase shortcuts>
- **Why Not Naive? Design Bridge [REQUIRED when justifying an abstraction]:**
  - *Naive Alternative:* `<simpler data structure or direct flow>`
  - *Concrete Breakage:* `<exact failure mode or lost invariant>`
  - *Mechanism Bridge:* `<exact fields/methods of this abstraction that prevent that failure>`
- **Causal Step Chain (`Before -> Hidden Premise -> Operation [anchor] -> After / What Breaks`):** <explicit step-by-step chain obeying the example's stated premises strictly; use explicit `Switch Premise:` block for any alternate case>
- **Concrete Input Value Trace [REQUIRED for L2+]:** <walk 1 concrete input step-by-step; apply `packs/systems-and-ml.md` semantic word labels & explicit array axes when studying systems/ML runtimes>
- **Direct Observation / Source Evidence:** <code anchors, logs, runtime traces>
- **Unverified Inferences / Open Assumptions:** <explicitly tagged as Inference or Hypothesis>

## 5. Prediction & Verification [REQUIRED for L2+]
- **Prediction [Human]:** If we perturb `<input / state>`, what will happen?
- **Actual Observation:** <Result from running lab/test/trace; link `.workspace/labs/labXX/`>
- **Discrepancy:** <Where prediction differed from reality and what model bug it exposed>

## 6. Revised Mental Model [Human — REQUIRED Before Completion]
<Human's updated explanation in their own words after evidence/experiments>

## 7. Learning Gate & Verification Evidence [REQUIRED]
- [ ] Explains core flow without referencing notes
- [ ] Predicts key normal & failure behaviors accurately
- [ ] Locates authoritative source anchors independently
- [ ] Satisfies target depth (`L3`: minimal design/implementation verified)
- **Recorded Verification Evidence:** `<method + concrete proof pointer synced to frontmatter.verification>`

## 8. Deferred Questions
- <Parked tangent — do NOT expand inline; link to `STATE.md` Deferred Queue if cross-node>

## 9. Return & Next Step
- **Return Parent:** `ROOT` (or `<parent_id>`)
- **Next Node:** `<next_id or TBD>`
- **Provenance Summary:** Upstream / Human / AI roles synced to frontmatter `provenance`.
```

---

## 2. Development Task Node (`Txx`, `type: task`) — Forward-Construction Adaptation

Use this frontmatter and body when `mode: development`.

```markdown
---
schema_version: "1.0"
id: "T01"
title: "Tool Retry Policy with Bounded Backoff"
type: "task"
mode: "development"
status: "active"
parent_id: null
return_to: null
children_ids: []
depends_on: []
target_depth: "L2"
verified_depth: null
responsibility: "H+A"
human_gate:
  required: true
  status: "pending"
  reviewed_at: null
  notes: null
exit_criteria:
  - "Human approves 6-element pre-brief and selects retry policy option."
  - "Transient errors retry with bounded backoff; 4xx validation errors fail fast."
  - "Automated mock-failure tests pass and human reviews diff."
verification:
  human_verified: false
  method: "none"
  evidence: []
  verified_at: null
provenance:
  upstream_existing: []
  human_contributions: []
  ai_contributions: []
  evidence_refs: []
artifacts: ["src/router.py", "tests/test_router.py"]
deferred_questions: []
reason: "Prevent transient tool failures from aborting agent turns."
outcome: ""
created_at: "2026-01-15" # YYYY-MM-DD
updated_at: "2026-01-15" # YYYY-MM-DD
---

# Task Node: T01 — Tool Retry Policy with Bounded Backoff

## 1. Subtask Pre-Brief [REQUIRED Before Code Edits]
- **Why:** <Purpose and link to project objective>
- **What:** <Exact problem scope and non-goals>
- **Principle:** <Plain-language working mechanism>
- **Input / Output:** <Concrete interfaces, error classes, state changes>
- **Responsibility:** `H+A` (Human decides retryable set & failure mode; AI implements + writes tests; Human reviews diff)
- **Acceptance:** <Observable pass/fail checks>

## 2. Design Options & Trade-offs [REQUIRED]
| Option | Mechanism | Benefits | Costs / Failure Counter-Example |
|---|---|---|---|
| Option A | <approach> | <pros> | <concrete failure case> |
| Option B | <approach> | <pros> | <concrete failure case> |

- **Human Decision & Rationale:** <Recorded once approved; update `human_gate.status: approved`>

## 3. Implementation & Verification Evidence
- **Changed Files:** `<paths>`
- **Test / Experiment Results:** `<exact command + observed output>`
- **Human Review & Understanding Check:** `<method + concrete proof synced to frontmatter.verification>`

## 4. Deferred Questions & Follow-Up Debt
- <Any deferred features or follow-up `Lxx` learning debt nodes created>
```

---

## 3. Exploration Branch Node (`Kxx`, `type: exploration`) — Bounded Detour Adaptation

Use this lightweight template when stepping off mainline (`protocols/exploration.md`). `parent_id`, `return_to`, and `budget` are **schema-required**.

```markdown
---
schema_version: "1.0"
id: "K01"
title: "RoPE Pre- vs Post-Rotation Key Caching Impact"
type: "exploration"
mode: "exploration"
status: "active"
parent_id: "L01"
return_to: "L01"
target_depth: "L2"
verified_depth: null
responsibility: "H+A"
human_gate:
  required: false
  status: "not_required"
  reviewed_at: null
  notes: null
exit_criteria:
  - "Human explains whether cached K is pre- or post-RoPE in this repo and how eviction affects position offsets."
verification:
  human_verified: false
  method: "none"
  evidence: []
  verified_at: null
budget:
  max_turns: 6
  max_sub_branches: 1
source_anchors:
  upstream_commit: null
  entry_points: []
  files_and_symbols: []
  docs: []
artifacts: []
deferred_questions:
  - "Full Euler-formula derivation of RoPE rotation matrix (not needed to edit eviction loop)"
reason: "Unblock L01 eviction policy design by clarifying positional side-effects of dropping KV blocks."
outcome: ""
created_at: "2026-01-15" # YYYY-MM-DD
updated_at: "2026-01-15" # YYYY-MM-DD
---

# Exploration Branch: K01 — RoPE Pre- vs Post-Rotation Key Caching Impact

## 1. Blocker, Budget & Exit Criteria [REQUIRED]
- **Parent / Return To:** `[L01](L01-<slug>.md)`
- **Minimum Sufficient Depth:** `L2`
- **Budget:** `max_turns: 6`, `max_sub_branches: 1`
- **Exit Criteria:** Matches frontmatter `exit_criteria`.

## 2. Minimum Mechanism & Direct Evidence
- **Core Mechanism (only what unblocks Parent):** <concise, provenance-tagged>
- **Code / Doc Evidence:** <verified paths or explicitly flagged as Model Knowledge pending check>

## 3. Verification Check [Human — REQUIRED Before Popping Stack]
- **Check Prompt:** <Targeted prediction or explanation check matching `target_depth`>
- **Human Response & Evidence:** <Recorded before marking `completed`>

## 4. Distilled Takeaway & Deferred Questions
- **1-Line Takeaway for Parent:** <Synced to frontmatter `outcome` and `TRACE.md`>
- **Deferred Questions (1-line titles only — NO inline lectures):** Synced to frontmatter `deferred_questions`.

## 5. Return Action
- Pop `K01` from `STATE.md: active_stack`, restore `L01` to `active`, append `exit_branch` to `TRACE.md`.
```
