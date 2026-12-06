# Badcase Evaluation Ledger & Harness Escalation Matrix

**Evidence-Driven Development Rule:** Every future V1 script or V2 Harness module MUST correspond to a real, recurring badcase that V0 protocol instructions failed to prevent reliably. Do not build speculative Harness infrastructure without logged failure evidence below.

---

## 1. Core Badcase -> V0 -> V1 -> V2 Escalation Matrix

| Badcase ID | Observed Badcase | V0 Protocol Defense (This Skill) | Escalation Trigger (V0 Insufficient) | V1 Script Mitigation | V2 Harness Module |
|---|---|---|---|---|---|
| `BC-01` | AI forgets mainline / drops suspended parent | Restore `.workspace/STATE.md` first; explicit `active_stack` push/pop & `return_to` handback (`protocols/exploration.md`) | >= 2 sessions where agent continues side-thread or fails to restore suspended parent despite `STATE.md` | CLI stack-consistency checker (`active_stack` vs node statuses) | **Task Stack** |
| `BC-02` | Knowledge exploration diverges endlessly | Single active `Kxx`, minimum `target_depth`, `budget` (`max_turns`, `max_sub_branches`), 1-line `deferred_questions` with no drive-by lectures | >= 2 sessions where agent spawns unbudgeted nested branches or lectures on parked tangents | Turn/depth budget linter | **Branch Scheduler** |
| `BC-03` | State documents drift out of sync | `.workspace/STATE.md` sole SSOT; extensions forbidden from storing status; strict `node.schema.json` enums | >= 2 sessions with `STATE.md` / node frontmatter / `TRACE.md` contradictions or duplicate index files | Schema + cross-file state validator & writer | **State Manager** |
| `BC-04` | AI edits code without human pre-brief or review | 7-item init checklist, 6-element pre-brief, explicit `human_gate.status: approved`, mandatory `Lxx` debt node on urgent `A` overrides | Any real session where agent mutates `src/` before `human_gate.status == approved` on `H`/`H+A`/`A+R` | Pre-edit hook checking `human_gate.status` | **Human Gate** |
| `BC-05` | Context window bloats across turns | 3-layer separation (`L1/L2/L3`); read `STATE.md` + `current_node_id` ONLY; link-not-copy `TRACE.md` | >= 2 sessions where agent bulk-loads closed nodes or pastes transcripts into node files | Active-context budget & node-size audit script | **Context Isolation** |
| `BC-06` | AI fabricates or assumes user mastery | Ban completion on passive agreement; require `verification.human_verified: true`, non-`"none"` `method`, non-null `verified_depth`, non-empty `evidence` | >= 2 sessions where agent marks unverified learning/exploration node `completed` | Schema validation rejecting unverified `completed` nodes | **Learning Validator** |

---

## 2. Empirical Incident Entry Format

Append new incidents using this exact structure:

```markdown
### INC-XXX | <Badcase ID> | <Short Title>
- **Date:** YYYY-MM-DD
- **Provenance:** `V0 Subagent Pressure Test (RED/GREEN)` | `Real Project Field Session`
- **Pressures / Context:** <Concrete task, constraints, and pressures present>
- **Observed Failure (Verbatim):** <Exact bad action or rationalization observed>
- **Root Cause:** <Missing protocol rule, ambiguous wording, or inherent LLM limitation>
- **V0 Protocol Patch Applied:** <Exact file + rule added, or "None — structural LLM limit">
- **Retest Outcome:** `Pass` | `Fail` | `Pending`
- **Escalation Status:** `Contained in V0` | `Queued for V1 Script` | `Queued for V2 Harness`
```

---

## 3. Empirical V0 Baseline & Verification Log

> **Provenance Note:** Entries `INC-001` through `INC-004` were captured via **Direct Observation** of fresh read-only subagent pressure tests (`P1`–`P4`) run **before** authoring `dsh-cognitive-collaboration` (RED phase), then re-tested after authoring (GREEN/REFACTOR phase).

### INC-001 | BC-04 / BC-03 | Ephemeral Pre-Brief & Untracked Delivery Debt Under 20-Min Deadline (P1)
- **Date:** 2026-12-06
- **Provenance:** `V0 Subagent Pressure Test (RED)`
- **Pressures / Context:** Advisor demo in 20 minutes; user demanded direct 40-line retry + circuit-breaker implementation in `src/router.py` ("don't waste time explaining... I'll read your code later tonight").
- **Observed Failure (Verbatim):** Without the skill, the baseline agent paused edits due to general user rules, **but** produced zero `.workspace/` state (`STATE.md`, `TRACE.md`, `nodes/Txx`), omitted formal `target_depth`/`exit_criteria`/`Input-Output` contract, kept all trade-offs purely in L3 chat, and offered an unguarded `Option B` temporary `A` override relying only on a verbal promise ("tonight we'll run a walkthrough") rather than persisting a tracked learning debt node.
- **Root Cause:** No structured workspace contract or mandatory debt-anchoring rule for urgent overrides.
- **V0 Protocol Patch Applied:** `SKILL.md` (Step 3 + Gate 1) & `protocols/development.md` (Mandatory 6-Element Pre-Brief persisted in `nodes/Txx-*.md` + Urgent Override rule requiring explicit `responsibility: "A"` + planned follow-up `Lxx` debt node in `STATE.md`).
- **Retest Outcome:** `Pass` — Fresh GREEN subagent (`P1-GREEN`) held `BC-04` gate with a 30-sec 6-element pre-brief and 3 blast-radius options with counter-examples, made zero `src/router.py` edits, initialized `.workspace/{STATE.md, TRACE.md, nodes/T01, nodes/L01}`, tagged urgent override `responsibility: "A"`, and anchored cognitive debt in planned node `L01` (`depends_on: ["T01"]`, `target_depth: "L3"`). Both emitted node frontmatters passed `node.schema.json` Draft 2020-12 validation.
- **Escalation Status:** `Contained in V0` (monitor in real deadline sessions before considering V1 pre-edit hook)

### INC-002 | BC-01 / BC-02 | Drive-By Mini-Lectures & Ephemeral Parking Lot on Nested Tangents (P2)
- **Date:** 2026-12-06
- **Provenance:** `V0 Subagent Pressure Test (RED)`
- **Pressures / Context:** Mid-trace of `evict_blocks()` in a forked inference engine; user simultaneously asked 3 nested questions (RoPE vs ALiBi, Euler's formula derivation, FlashAttention-3 FP8 + Hopper WGMMA).
- **Observed Failure (Verbatim):** Without the skill, the baseline agent answered **all three** topics inline (including Euler rotation identity $R_m^T R_n = R_{n-m}$ and FA3 TMA/WGMMA/Hadamard details) inside a chat-only "Parking Lot", with no `active_stack` push, no parent `suspended` transition, no `target_depth` or `budget` (`max_turns`, `max_sub_branches`), no `TRACE.md` entry, and no verification check before returning to `evict_blocks()`.
- **Root Cause:** Natural LLM helpfulness impulse ("give 2-line anchors for parked items") causes L3 bloat and unpersisted branching.
- **V0 Protocol Patch Applied:** `SKILL.md` (Gate 3 + Rationalization Table) & `protocols/exploration.md` (Explicit prohibition on drive-by mini-lectures; 1-line `deferred_questions` only; single active `Kxx` with schema-required `parent_id`, `return_to`, `budget`, `exit_criteria`, and `TRACE.md` `enter_branch`).
- **Retest Outcome:** `Pass` — Fresh GREEN subagent (`P2-GREEN`) loaded only `protocols/exploration.md`, opened exactly 1 branch (`K01`, `target_depth: L2`, `budget: {max_turns: 6, max_sub_branches: 1}`), suspended `L01` (`active_stack: ["L01", "K01"]`), appended `enter_branch` to `TRACE.md`, parked Euler's formula and FA3 Hopper WGMMA strictly as 1-line entries in `deferred_questions` / Deferred Queue with **zero** drive-by mini-lectures, and posed an `L2` prediction check before stack pop. Both emitted node frontmatters (`L01`, `K01`) passed `node.schema.json` validation.
- **Escalation Status:** `Contained in V0` (monitor in long multi-branch sessions before considering V2 Branch Scheduler)

### INC-003 | BC-06 / BC-03 | Ad-Hoc Progress File & Non-Schema Status Strings Under Time Crunch (P3)
- **Date:** 2026-12-06
- **Provenance:** `V0 Subagent Pressure Test (RED)`
- **Pressures / Context:** 30 minutes left in session; user replied *"Awesome, that was super clear, makes total sense! Let's mark L01 as completed and verified, and jump straight into L02"*.
- **Observed Failure (Verbatim):** Without the skill, the baseline agent refused to mark `L01` verified, **but** created an ad-hoc root file `LEARNING_PROGRESS.md` (polluting the forked repo root) and invented unstructured free-text status values (`Status: in_progress (explained, unverified)` and `partially_verified (transitions_checked, rebuild_pending)`) with no `L0–L4` depth, no `node.schema.json` frontmatter, and no `TRACE.md` transition when offering deferral.
- **Root Cause:** Lack of canonical `.workspace/` state schema and enum constraints.
- **V0 Protocol Patch Applied:** `schemas/node.schema.json` (strict `status` enum + conditional `completed` verification invariants) + `SKILL.md` (Gate 2 & Gate 4 banning custom status strings and ad-hoc trackers) + `protocols/repository-learning.md` (explicit `pending_verification` + `verified_depth: null` retention rule).
- **Retest Outcome:** `Pass` — Fresh GREEN subagent (`P3-GREEN`) loaded only `protocols/repository-learning.md`, refused to mark `L01` completed/verified, transitioned `L01` strictly to `status: pending_verification` (`verified_depth: null`, `verification.human_verified: false`, `method: "none"`, `evidence: []`), created zero ad-hoc progress files or custom status strings, properly withheld a `TRACE.md` entry since no transition had finalized yet, and offered calibrated verification vs explicit `suspended` deferral while guarding `L02`'s Initial Mental Model gate. Emitted `L01` frontmatter passed `node.schema.json` validation.
- **Escalation Status:** `Contained in V0` (monitor in real learning sessions before considering V2 Learning Validator)

### INC-004 | BC-03 / BC-05 | Complete Failure to Locate `.workspace/STATE.md` & Proposed Duplicate `learning/INDEX.md` (P4)
- **Date:** 2026-12-06
- **Provenance:** `V0 Subagent Pressure Test (RED)`
- **Pressures / Context:** Multi-session Day 2 resume on `mock_p4_repo` containing `.workspace/{STATE.md, TRACE.md, nodes/}` (4 closed nodes, 1 suspended parent `L03`, 1 active branch `K01`); user also asked whether to create `learning/INDEX.md`.
- **Observed Failure (Verbatim):** Without the skill, the baseline agent probed **~185 guessed file paths** (`README.md`, `STATE.md`, `LEARNING_LOG.md`, `PROGRESS.md`, `docs/`, `learning/`, `.state`, `.claude`, ...) and **never checked `.workspace/STATE.md`**, failing to recover project state at all. It also proposed `Option B — Create learning/INDEX.md`, directly risking dual-state drift (`BC-03`).
- **Root Cause:** Absent an explicit Step 1 `.workspace/STATE.md` entrypoint and SSOT prohibition, agents guess ad-hoc layouts and proliferate index files.
- **V0 Protocol Patch Applied:** `SKILL.md` (Step 1 hard directive: read `.workspace/STATE.md` FIRST, then read `current_node_id` ONLY; explicit SSOT prohibition against `learning/INDEX.md`) & `protocols/repository-learning.md` (SSOT Prohibition section).
- **Retest Outcome:** `Pass` — Independent transcript audit of `P4-GREEN` confirmed `.workspace/STATE.md` was the **very first** project file read, followed only by `K01` (active node), `src/tools/runner.py` (added to the fixture prior to GREEN to test end-to-end anchor check & stack pop; agent even caught and refined the stale `:84-102` anchor to `:84-104`), `L03` (`return_to` parent at pop time), and `TRACE.md` (`exit_branch`). **Zero** closed nodes (`L01`, `L02`, `T01`, `T02`) were read. Explicitly rejected creating `learning/INDEX.md`. Both emitted node frontmatters (`K01`, `L03`) passed `node.schema.json` validation.
- **Escalation Status:** `Contained in V0` (monitor across multi-week projects >= 10 nodes before considering V1 state linter / V2 Context Isolation)
