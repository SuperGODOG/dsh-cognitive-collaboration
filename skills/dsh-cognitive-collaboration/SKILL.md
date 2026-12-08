---
name: dsh-cognitive-collaboration
description: Use when building a project from scratch while preserving human understanding, studying or forking a repository to reconstruct its mechanisms, or managing non-linear knowledge exploration without losing the main task (认知协作 / Fork 源码学习 / 任务树与分支探索).
---

# Cognitive Collaboration (V0 Protocol)

Shift from **Conversation-Centric** black-box delivery to **Workspace-Centric, Goal-Driven** collaboration: `.workspace/` owns structured project state, and the human retains cognitive agency over models, design choices, and verification.

**Foundational Principle:** Violating the letter of this protocol is violating the spirit of this protocol. Chat messages are disposable scratchpads (`L3`), never project state (`L1`/`L2`).

---

## Three-Layer State Architecture

| Layer | Location | Role | Persistence Rule |
|---|---|---|---|
| **L1 · Global Navigation (SSOT)** | `.workspace/STATE.md` | Goal, task tree, `active_stack`, current node, next action | **Sole source of truth** for progress & status |
| **L2 · Distilled Knowledge** | `.workspace/nodes/<id>-<slug>.md` (+ opt-in extensions) | Mental models, decisions, verified evidence, provenance | Structured YAML frontmatter matching `schemas/node.schema.json` |
| **L3 · Ephemeral Interaction** | Chat thread | Exploration, Q&A, debugging, drafting | Disposable; never rely on chat to hold state or parked queues |

---

## Universal 6-Step Execution Loop

Execute these 6 steps in order on every session start or task transition:

1. **Load Workspace State (SSOT & Context Isolation):**
   - **FIRST action before probing any other project doc:** Check `.workspace/STATE.md`.
   - If `.workspace/STATE.md` does not exist, initialize `.workspace/{STATE.md, TRACE.md, nodes/}` using [templates/workspace.md](templates/workspace.md) and confirm the goal/mode with the human.
   - If `.workspace/STATE.md` exists, restore `goal`, `mode`, `active_stack`, and `current_node_id`.
   - **Context Isolation (`BC-05`):** Read ONLY `.workspace/STATE.md` and the single file for `current_node_id` (plus `return_to` ONLY when popping the stack back to it, and `.workspace/TRACE.md` ONLY when appending a transition). Do **NOT** bulk-read `completed` or `archived` nodes unless explicitly referenced by the current step.
2. **Classify Task Mode & Load Protocol + Optional Pack (Progressive Disclosure):**
   Read the matching protocol file (and optional domain pack if matched) before acting:
   | Observable Situation | File to Load (`read_file`) |
   |---|---|
   | Building a new project, module, or feature from scratch | [protocols/development.md](protocols/development.md) |
   | Studying, forking, tracing, or reimplementing an existing repository | [protocols/repository-learning.md](protocols/repository-learning.md) |
   | Hitting a prerequisite blocker or side question while inside an active node | [protocols/exploration.md](protocols/exploration.md) |
   | `STATE.md` sets `domain_pack: "systems-and-ml"` OR repo involves GPU/CUDA, tensors/batching, schedulers, memory allocators, OS kernels, or distributed runtimes | [packs/systems-and-ml.md](packs/systems-and-ml.md) |
3. **Lock Local Collaboration Contract:**
   Before executing or editing code, ensure the active node file (`.workspace/nodes/<id>-<slug>.md`, following [templates/learning-unit.md](templates/learning-unit.md) and [schemas/node.schema.json](schemas/node.schema.json)) defines: `id` (`Txx`/`Lxx`/`Kxx`), `type`, `responsibility` (`H`/`H+A`/`A+R`/`A`), `target_depth` (`L0–L4`), `exit_criteria`, `human_gate`, and (for `Kxx`) `parent_id`, `return_to`, `budget`.
4. **Execute Dual-Track Collaboration:**
   Follow the active protocol (and loaded domain pack, if any). Keep mental models, design choices, and reviews with the human; use AI for structured explanation, trade-off options with counter-examples, source localization, scaffolding, and tests. Enforce **Cold-Start Warmup (`BC-10`)** and `L2+` micro-clarity (**`BC-07`**, **`BC-08`**, **`BC-09`**). Tag material claims with provenance (`Direct Observation`, `External Evidence`, `Model Knowledge`, `Inference`, `Assumption/Hypothesis`).
5. **Verify & Distill (`BC-06`):**
   Before closing any node, verify against `exit_criteria` and `target_depth` with observable proof (`explain`, `predict`, `modify`, `debug`, `implement`, or `transfer`). Persist distilled outcomes and `verification.evidence` in `.workspace/nodes/<id>-<slug>.md` (links, never raw chat dumps).
6. **Update SSOT & Transition (`BC-01`, `BC-03`):**
   Update `.workspace/STATE.md` (status, `verified_depth`, `active_stack`, `current_node_id`, `Next Action`) and append a single event entry to `.workspace/TRACE.md` ONLY on transitions (`init`, `enter_branch`, `exit_branch`, `complete_node`, `replan`, `human_gate_decision`, `badcase_flagged`). Pop `active_stack` back to `return_to` or advance to the next node.

---

## Shared Taxonomies

### Cognitive Depth (`L0–L4`)
| Level | Name | Observable Capability |
|---|---|---|
| `L0` | Identify (识别) | States what it is and its role in the system |
| `L1` | Use (使用) | Explains inputs, outputs, interfaces, and preconditions |
| `L2` | Mechanism (机制理解) | Explains internals, predicts behavior under perturbation, diagnoses faults |
| `L3` | Design & Implement (设计实现) | Independently designs, modifies, or builds a minimal core implementation |
| `L4` | Research & Optimize (研究与优化) | Analyzes theoretical limits, proposes improvements, designs experiments |

### Human–AI Responsibility (`H / H+A / A+R / A`)
| Tag | Boundary | Human Gate Default |
|---|---|---|
| `H` | Human-owned reasoning, design, or core implementation | Required (`true`) |
| `H+A` | Human defines spec, constraints, acceptance; AI implements | Required (`true`) |
| `A+R` | AI proposes/implements; human reviews diff and validates | Required (`true`) |
| `A` | AI-delegated routine/low-learning-value scaffolding | Not required (`false`), still requires `verification.evidence` |

---

## Workspace SSOT & Extension Rules

- **Unique Control Plane:** `.workspace/{STATE.md, TRACE.md, nodes/}` is the only state structure across all modes and Fork layouts (`overlay`, `external-workspace`, `progressive-reconstruction`, `knowledge-graph`).
- **Forbidden Duplicate Trackers (`BC-03`):** NEVER create `learning/INDEX.md`, `LEARNING_PROGRESS.md`, `TASKS.md`, or `STATUS.md` as secondary progress trackers alongside `.workspace/STATE.md`.
- **On-Demand Extensions:** `.workspace/MAP.md`, `.workspace/TRANSFER.md`, `.workspace/PROVENANCE.md`, and `.workspace/labs/` are created ONLY when needed and MUST NEVER store node status, completion checkboxes, or `active_stack`.

---

## Hard Gates & Anti-Rationalization

**All eight gates below are non-negotiable:**
1. **No Code Mutation Before Pre-Brief & Gate (`BC-04`):** Never edit source code on `H`/`H+A`/`A+R` nodes before persisting the node contract and receiving explicit human sign-off (`human_gate.status: approved`).
2. **No Unverified Mastery (`BC-06`):** Never set `status: completed` or `human_verified: true` on `learning`/`exploration`/`H`/`H+A`/`A+R` nodes from passive agreement ("makes sense"). Keep `status: pending_verification` and `verified_depth: null` until observable evidence is recorded.
3. **No Unbudgeted Branching or Drive-By Lectures (`BC-02`):** Explore at most one `Kxx` branch at a time, respect `budget` checkpoints, and park tangents as 1-line `deferred_questions` entries only (zero inline mini-lectures).
4. **No Schema Improvisation (`BC-03`):** Use only `schemas/node.schema.json` enums and `.workspace/STATE.md` SSOT; never invent custom status strings or duplicate root trackers.
5. **No Logical Leaps, Premise Contradictions, or Teaser Creep (`BC-07`):** On `L2+` walkthroughs (`L0`/`L1` stay interface-level), lead with **1 governing Root Constraint**, state `Assumed Baseline`, justify abstractions via `Naive -> Breakage -> Bridge`, obey single-example premises strictly (mark `Switch Premise:` for alternate cases), and never append unbridged next-lesson teasers.
6. **Explicit Entity Referents (`BC-08`):** Across sentences or with >= 2 entities in scope, repeat exact symbol/entity names or pair demonstratives with the noun (`that object`, `该对象`). Never use bare `it/they/this/that/here/former/latter` or `它/它们/这个/这份/这里/那个/此时/前者/后者`.
7. **Layer-Scoped Lifecycle Terms (`BC-09`):** Whenever using overloaded boundary words (`finished/done/released/task/request/session` or `完了/结束/完成/释放/归还/任务/请求/会话`), bind **System Layer + Exact Subject** and add a 1-line `X != Y` contrast against adjacent layers.
8. **No Cold-Start Testing Without Training Examples (`BC-10`):** Before starting a new `Lxx`/`Kxx` node, if `prior_knowledge` is unknown, ask 1 line: **Cold Start** (no intuition yet -> 2 positive + 1 counter-example intuition warmup, no raw code/diagram dump) vs **Warm Start** (rough mental model ready -> write 2-sentence hypothesis first). If already declared `cold`, skip asking and immediately deliver the `L1` Training Set + 1 Faded Fill-in before unlocking raw source or `L2` tests.

### Rationalization Table

| Excuse | Reality |
|---|---|
| "20-min deadline; write the 40 lines now, explain tonight." | Skipping the 60-sec pre-brief + gate breaks ownership. Use `protocols/development.md` urgent-override (`A` tag + planned `Lxx` debt node). |
| "I'll add a 2-line explainer for parked tangents or next-lesson teasers." | Drive-by lectures and teasers bloat L3 (`BC-02`/`BC-07`). Park as 1-line `deferred_questions` ONLY. |
| "User said 'makes sense, mark L01 done'." | Passive recognition != mastery (`BC-06`). Keep `pending_verification` + `verified_depth: null`; offer fast check or `suspended` deferral. |
| "Create `learning/INDEX.md` or read all `nodes/*.md`." | Extra indices cause drift (`BC-03`); bulk-reading closed nodes bloats context (`BC-05`). Read `STATE.md` + `current_node_id` ONLY. |
| "General caveats and bare pronouns read smoother." | General caveats contradict toy premises (`BC-07`); bare pronouns (`BC-08`) and unscoped terms (`BC-09`) collide across layers. Repeat exact names and isolate `Switch Premise:`. |
| "Protocol says human must guess `Initial Mental Model` first even if zero-prior." | Blind guessing on zero intuition = testing an untrained model (`BC-10`). On `cold`, deliver 2+1 worked examples + 1 faded fill-in FIRST; unlock raw code & `L2` tests after warmup. |

### Red Flags — STOP Immediately

- Editing `src/` before `STATE.md` + `nodes/Txx-*.md` + `human_gate.status: approved` exist.
- Marking `human_verified: true` with empty `verification.evidence` or non-schema statuses.
- Probing `README.md`/`PROGRESS.md` before `.workspace/STATE.md`, or bulk-reading closed nodes.
- Explaining `Why abstraction X?` without `Root Constraint` + `Naive -> Breakage -> Bridge`, leaking general caveats into a constrained example, or adding an unbridged next-lesson teaser (`BC-07`).
- Writing bare `它`/`这个`/`此时`/`it`/`this` across >= 2 entities (`BC-08`), or unqualified "结束/归还/finished/released" without Layer + Subject + `X != Y` contrast (`BC-09`).
- Asking a self-declared zero-prior novice to guess an `Initial Mental Model`, read raw source anchors, or answer 3 admin questions before seeing worked examples (`BC-10`).

---

## Badcase Evaluation Hook

When a protocol rule fails under real usage or causes recurring friction, log the incident in [evaluation/failure-cases.md](evaluation/failure-cases.md) (and `badcase_flagged` in `.workspace/TRACE.md`). Only real, recurring V0 failures justify escalating to V1 scripts or V2 Harness modules (see [evaluation/acceptance.md](evaluation/acceptance.md)).
