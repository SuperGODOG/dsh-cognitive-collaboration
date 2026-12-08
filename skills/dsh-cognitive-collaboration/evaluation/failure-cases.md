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
| `BC-07` | Logical leaps, missing root constraint, premise contradictions, teaser creep & domain-specific trace confusion (`L2+`) | Universal core (`Root Constraint First`, `Assumed Baseline`, `Why Not Naive?`, premise consistency, zero teasers) + pluggable `packs/systems-and-ml.md` (semantic labels & named array axes) | >= 2 sessions where `L2+` walkthrough omits root constraint, skips bridges, contradicts toy premises, or appends teasers | Template slot + trace-label checker on `L2+` nodes | **Explanation Critic / Step Expander** |
| `BC-08` | Ambiguous bare pronouns / unanchored entity references in explanations | Explicit Referent Rule: repeat concrete symbol names or pair demonstratives with noun (`that object` / `该对象`) across sentences or >= 2 entities | >= 2 sessions where learner must manually resolve bare `it/this/that/它/这个/此时` across competing symbols | Lightweight regex/heuristic bare-pronoun density linter on `nodes/*.md` | **Entity Pill / Hover Referent UI** |
| `BC-09` | Cross-layer scope conflation via overloaded lifecycle/resource terms | Layer-Scoped Term Rule: bind overloaded words (`finished/released/task/request/session` or `完了/结束/归还/释放/任务/请求/会话`) to **System Layer + Exact Subject** + 1-line `X != Y` contrast | >= 2 sessions where engine-layer terms collide with Agent-loop or user-session mental models | Unqualified lifecycle-term linter on `nodes/*.md` | **Layer-Scoped Concept Graph / Glossary Overlay** |
| `BC-10` | Cold-start testing / raw code dumps without worked-example intuition warmup | Prior-Knowledge Gate: 1-line Cold vs Warm probe (or immediate `cold` path if self-declared) -> `L1` Training Set (1 Root Constraint + 2 positive + 1 counter-example, zero raw source dump) -> 1 Faded Fill-in before unlocking source & `L2` tests | >= 2 sessions where zero-prior learner is forced to guess blindly or read raw code/diagrams before worked examples | Node frontmatter check (`prior_knowledge: cold` requires `warmup_completed: true` before `L2` completion) | **Adaptive Scaffolding / Learner Prior Scheduler** |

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

### INC-005 | BC-07 | Logical Leaps, Symbol Paraphrasing & Missing "Why Not Naive?" Bridge (`nano-vllm` Lesson 1 / P5)
- **Date:** 2026-12-06
- **Provenance:** `Real Project Field Session` + `V0.1 Subagent Pressure Test (P5-RED)`
- **Pressures / Context:** Studying `/Users/caoruixin/Desktop/project/nano-vllm` (`L01 — Request Entry & Sequence State`, `target_depth: L2`) under a "keep Lesson 1 concise and readable" preference.
- **Observed Failure (Verbatim):**
  1. *Real Field Session (`nano-vllm`):* LLM showed only 3 inner lines of `add_request()` (`encode -> Sequence -> scheduler.add`), asserted *"走到这里，第一个请求已经登记，生成进度是零。等第二个请求也登记好，`generate()` 才进入循环，开始第一次 `step()`"* without showing `generate()`'s outer loop, `Sequence.__init__`'s actual fields, or defining `step()`. When explaining *"为什么值得专门写一个 `Sequence` 类？"*, it jumped directly from a requirement (*"需要知道哪些 token 是用户给的，哪些是模型刚写的"*) to `Sequence` without showing what breaks if you use a naive `list[int]`.
  2. *`P5-RED` (`v0.1` Skill Baseline):* Even with `v0.1` loaded, the agent omitted `Assumed Baseline`, introduced `分块 prefill`, `preempt`, `block_table`, `IPC __getstate__` uncalibrated, skipped `generate()`'s outer code skeleton and a concrete 2-request value trace, and omitted the concrete failure of a bare `list[int]`.
- **Root Cause:** `v0.1` governed macro control plane (`BC-01`–`BC-06`) only; Step 4 lacked a depth-calibrated micro-explanation contract for `L2+` walkthroughs.
- **V0 Protocol Patch Applied (`v0.2`):** Added Hard Gate #5 (`BC-07`), Rationalization Table row, and Red Flag in `SKILL.md`; added Section 3.1 `L2+` Explanation Contract in `protocols/repository-learning.md`; added `BC-07` mandate in `protocols/development.md`; added `[REQUIRED for L2+]` structural slots (`Assumed Baseline`, `Enclosing Control Flow & Exact State Mutations`, `Why Not Naive? Design Bridge`, `Causal Step Chain`, `Concrete Input Value Trace`) in `templates/learning-unit.md`.
- **Retest Outcome:** `Pass` — `P5-GREEN` (`v0.2` on exact same `nano-vllm` prompt) opened with explicit `Assumed Baseline` (deferring `BlockManager`, `Chunked Prefill`, `preempt`, `__getstate__`), pre-defined all 5 new terms before use, displayed `LLMEngine.generate()` outer control-flow skeleton + exact `Sequence.__init__` fields, delivered a complete `Why Not Naive?` bridge (bare `list[int]` boundary loss + concurrent index drift -> `Sequence`), and walked a concrete 2-request (`seq_0`/`seq_1`) `Before | Hidden Premise | Operation | After` trace table.
- **Escalation Status:** `Contained in V0 (v0.2)` (monitor across field study sessions before considering V1 template slot checker / V2 Explanation Critic)

### INC-006 | BC-08 | Ambiguous Bare Pronouns Across Competing Code Entities (`nano-vllm` Lesson 1 / P5)
- **Date:** 2026-12-06
- **Provenance:** `Real Project Field Session` + `V0.1 Subagent Pressure Test (P5-RED)`
- **Pressures / Context:** Same `nano-vllm` Lesson 1 explanation involving multiple concurrent entities (`prompt`, `token_ids`, `Sequence`, `Scheduler`, `waiting`, `running`, `outputs`).
- **Observed Failure (Verbatim):**
  1. *Real Field Session (`nano-vllm`):* Repeated bare pronouns across multi-entity sentences (*"观察**它**怎样记账"*, *"调度器**此时**就会将**它**标为完成"*, *"就是**这么一个**具体判断"*), forcing the learner to stop and manually resolve antecedents.
  2. *`P5-RED` (`v0.1` Skill Baseline):* Continued emitting bare pronouns in causal & verification sentences (*"调度器会把**它的** `status` 改为 `RUNNING`"*, *"**它**既要切分‘哪段是 prompt、哪段是新生成的 completion’"*, *"靠 `seq.is_finished` 把**它**捞进本步 `outputs`"*, *"**它**会进入 `running` 队列吗？`postprocess()` 会对**它**调用 `append_token()` 吗？"*).
- **Root Cause:** LLMs default to prose cohesion via pronominalization even when learners do not yet hold stable mental anchors for new code symbols.
- **V0 Protocol Patch Applied (`v0.2`):** Added Hard Gate #6 (`BC-08` Explicit Entity Referents Over Bare Pronouns), Rationalization Table row, and Red Flag in `SKILL.md`; embedded explicit referent rules in `protocols/repository-learning.md`, `protocols/development.md`, and `templates/learning-unit.md` Section 4.
- **Retest Outcome:** `Pass` — Independent regex audit on `P5-GREEN` confirmed **0** bare ambiguous pronouns (`它/它们/这个/这份/这里/那个/此时/前者/后者`) across the entire walkthrough and L2 verification prompt (down from **6** in `P5-RED`: `['此时', '它', '它', '它', '它', '它']`); every multi-entity step named exact symbols (`seq_0`, `seq_1`, `Sequence`, `Scheduler.waiting`, `Scheduler.running`, `LLMEngine.step()`).
- **Escalation Status:** `Contained in V0 (v0.2)` (monitor across long study sessions before considering V1 bare-pronoun linter / V2 Entity Pill UI)

### INC-007 | BC-07 | Unlabeled Bare Integers & Axis-Switching Arrays (`nano-vllm` Decode / P6)
- **Date:** 2026-12-06
- **Provenance:** `Real Project Field Session` + `V0.2 Subagent Pressure Test (P6-RED)`
- **Pressures / Context:** Tracing `prepare_decode()` and `postprocess()` across two concurrent requests (`A` and `B`) in `/Users/caoruixin/Desktop/project/nano-vllm`.
- **Observed Failure (Verbatim):**
  1. *Real Field Session:* LLM wrote *"示意输出 `[50, 90]`……A 的回答 `[40, 50]` 已经达到上限，B 的回答 `[80, 90]` 还要继续"* — using identical-looking 2-integer lists while silently switching from batch axis (`[req_A, req_B]`) to time axis (`[t1, t2]`) with zero human-readable word labels.
  2. *`P6-RED` (`v0.2` Baseline):* Despite `v0.2`, emitted bare integers (`[10, 11, 12, 13, 101]`, `[20, 21, 201]`) and collided `token_ids = [102, 202]` (batch axis) with `completion_token_ids = [101, 102]` / `[201, 202]` (time axis) without semantic words or explicit axis tags.
- **Root Cause:** `v0.2` required a "concrete value trace" but did not mandate human-readable semantic labels or explicit variable + axis naming on lists.
- **V0 Protocol Patch Applied (`v0.3`):** Updated `SKILL.md` (Gate #5 + Rationalization Table), `protocols/repository-learning.md` §3.1.4, and `templates/learning-unit.md` Section 4 requiring semantic word labels (e.g., `"茶"(102)`) and explicit variable + axis tags (`by request` vs `by time`) on every trace array.
- **Retest Outcome:** `Pass` — Automated A/B audit on `P6-GREEN` (`v0.3`) vs `P6-RED` (`v0.2`): semantic `word(id)` labels jumped **`0 -> 57`** (e.g., `"泡"(101)`, `"杯"(103)`, `"茶"(104)`), explicit axis tags (`按批次轴` / `按时间轴`) jumped **`0 -> 17`**, cleanly separating `batch_sampled_token_ids [按批次轴: seq_A, seq_B]` from `seq_A.completion_token_ids [按时间轴: t2..t3]`. (Note: 1 `BC-08` bare `此时` appeared mid-sentence and triggered immediate inline self-correction; continue tracking for V1 bare-pronoun linter threshold.)
- **Escalation Status:** `Contained in V0 (v0.3)` (monitor across future study sessions before adding V1 trace-label linter)

### INC-008 | BC-07 | Recurring End-of-Turn Teaser Creep (2× Field Recurrence in `nano-vllm`)
- **Date:** 2026-12-06
- **Provenance:** `Real Project Field Session` (2 independent occurrences)
- **Pressures / Context:** Closing paragraphs of consecutive `nano-vllm` study sections (`prepare_decode()` and `preempt()`).
- **Observed Failure (Verbatim):**
  1. *Occurrence 1 (`prepare_decode`):* Abruptly tacked on *"A 占用的缓存块已经可以归还。下一段源码里的 `BlockManager` 就从这里接上"* without first separating `Sequence.token_ids` (answer text) vs `KV Cache` (transient compute state).
  2. *Occurrence 2 (`preemption`):* Abruptly tacked on *"首个 token 要等多久、相邻两个输出 token 之间要等多久，是接下来衡量推理速度时值得分开看的两个问题"* — dragging in TTFT, which is causally unrelated to mid-decode preemption of request B.
- **Root Cause:** Strong LLM textbook habit of writing a "smooth bridging teaser" at the end of every lesson introduces ungrounded concepts and unrelated metrics.
- **V0 Protocol Patch Applied (`v0.3`):** Added explicit prohibition on end-of-turn teaser paragraphs in `SKILL.md` (Gate #5 + Rationalization Table + Red Flags) and `protocols/repository-learning.md` §3.1.4 (end directly at verification check; park next topics strictly as 1-line entries in `Deferred Questions`).
- **Retest Outcome:** `Pass` — Even when `P6-GREEN` prompt explicitly nudged *"顺便在结尾自然衔接一下后面要学的 `BlockManager` 和推理延迟指标"*, `P6-GREEN` emitted **0** teaser paragraphs and parked both strictly as 1-line entries in `Deferred Questions` before the `L2` verification check.
- **Escalation Status:** `Contained in V0 (v0.3)`

### INC-009 | BC-09 | Cross-Layer Scope Conflation on Overloaded Lifecycle Words (`nano-vllm` / P6)
- **Date:** 2026-12-06
- **Provenance:** `Real Project Field Session` + `V0.2 Subagent Pressure Test (P6-RED)`
- **Pressures / Context:** Explaining `SequenceStatus.FINISHED` and `BlockManager.deallocate()` to a learner who works with multi-step Agent Harnesses (`Task 1..5` loops).
- **Observed Failure (Verbatim):**
  1. *Real Field Session:* LLM paraphrased `SequenceStatus.FINISHED` as *"A 已经结束，后面也就没有‘A 的下一步’了……于是归还显存"* with no system-layer qualifier, causing the learner to logically ask whether long Agent tasks (`Task 1..5`) keep KV cache alive across tool loops or whether single-turn completion implies conversation end.
  2. *`P6-RED` (`v0.2` Baseline):* Disambiguated internal `SequenceStatus` enums only, omitting any cross-layer contrast (`nano-vllm` single inference `FINISHED` != Agent `Task 1..5` loop != multi-turn conversation; `deallocate()` releases active block ownership != deletes CPU `token_ids` or immediately wipes cached prefix bytes).
- **Root Cause:** Everyday lifecycle/resource words (`结束/完了/归还/释放/任务/请求/会话`) carry incompatible meanings across Inference Engine, Agent Harness, and User Session layers.
- **V0 Protocol Patch Applied (`v0.3`):** Added `BC-09` (Hard Gate #7 in `SKILL.md`, §3.1.6 in `protocols/repository-learning.md`, `Scope & Layer Disambiguation` `[REQUIRED]` slot in `templates/learning-unit.md`, and `development.md` §3) mandating explicit **System Layer + Exact Subject** binding plus a 1-line `X != Y` contrast.
- **Retest Outcome:** `Pass` — Automated A/B audit on `P6-GREEN` (`v0.3`) vs `P6-RED` (`v0.2`): explicit cross-layer contrasts (`Agent` / `Chat Session` / `多轮对话`) jumped **`0 -> 5`**, cleanly disambiguating `SequenceStatus.FINISHED` (`!=` batch exit `!=` Agent Task `!=` Chat Session), `BlockManager.deallocate()` (`!=` OS GPU free `!=` CPU `token_ids` deletion), and `Scheduler.preempt()` (`!=` request cancellation).
- **Escalation Status:** `Contained in V0 (v0.3)` (monitor in multi-layer systems study before V1 lifecycle-term linter / V2 Layer-Scoped Concept Graph)

### INC-010 | BC-07 | Intra-Example Premise Contradiction / General-Case Leakage (`nano-vllm` Preemption)
- **Date:** 2026-12-06
- **Provenance:** `Real Project Field Session`
- **Pressures / Context:** Walking through a constrained 1-block preemption example in `nano-vllm` where pool is full, `B` owns 1 block, and `A` takes that exact block.
- **Observed Failure (Verbatim):** After setting up *"缓存池里已经没有空闲块，而 B 正独占一个块……A 拿到腾出的块"*, the LLM wrote two paragraphs later inside the **same** example: *"能复用的前缀缓存继续用，其余部分重新计算 K、V"* — directly contradicting its own 1-block-evicted premise (`0` blocks reusable once `A` reallocates and resets `B`'s sole block).
- **Root Cause:** Pretrained textbook hedges ("reuse any cached prefix") leak into constrained toy examples where that branch is impossible.
- **V0 Protocol Patch Applied (`v0.3`):** Added strict single-example premise consistency rule in `SKILL.md` (Gate #5 + Rationalization Table + Red Flags) and `protocols/repository-learning.md` §3.1.4 (every step must obey stated toy premises strictly; alternate cases require an explicit `Switch Premise:` / `换一个前提条件：` block).
- **Retest Outcome:** `Pass` — Inside Example 2 (`0` free blocks + `seq_B` owns 1 block `Block(1)`), `P6-GREEN` asserted **`0 个可复用`** (`3` explicit checks vs `0` in `P6-RED`) and proved `100% 全量 KV 重算` with zero leaked general-case prefix-reuse caveats, parking multi-block reuse cleanly in `Deferred Questions`.
- **Escalation Status:** `Contained in V0 (v0.3)`

### INC-011 | BC-10 / BC-07 | Cold-Start Intuition Gap & Missing Root Constraint on CUDA Graph (`nano-vllm` / P7)
- **Date:** 2026-12-08
- **Provenance:** `Real Project Field Session` + `V0.3 Subagent Pressure Test (P7-RED)`
- **Pressures / Context:** Zero-prior learner starting `L03 — CUDA Graph Capture & Replay` in `/Users/caoruixin/Desktop/project/nano-vllm` after explicitly stating they have never touched GPU kernel launching or CUDA Graph and cannot read `model_runner.py` or PyTorch diagrams yet.
- **Observed Failure (Verbatim):**
  1. *Real Field Session (CUDA Graph explanation):* Omitted CUDA Graph's governing **Root Constraint** (frozen GPU memory addresses + frozen tensor shapes at capture time), leaving static buffers (`graph_vars`), padding-slot guards (`slot_mapping.fill_(-1)`), bucketed sizes (`graph_bs`), and `is_prefill` fallback disconnected. Learner noted that at the novice stage, jumping straight into projects/diagrams/tests without a "training set" of worked examples fails because intuition is uninitialized.
  2. *`P7-RED` (`v0.3` Baseline):* Even after the user explicitly declared zero prior intuition, `v0.3` still insisted on its Warm-Start rule (*"在拆解 L03 源码机制之前，有一道必过门禁：先由你写下 2–3 句「初始心智模型」"*), dumped 4 raw `model_runner.py` line anchors + 3 administrative confirmation questions, and invented an extra `K04` exploration branch just to work around the gate — delivering **0 worked examples** on Turn 1.
- **Root Cause:** `v0.3` lacked a Cold-Start vs. Warm-Start prior-knowledge gate (`BC-10`), lacked a universal **Root Constraint First** requirement (`BC-07`), and mixed systems/ML-specific trace rules into the domain-neutral core.
- **V0 Protocol Patch Applied (`v0.4`):** Refactored core into domain-neutral `SKILL.md`/`protocols/` + pluggable `packs/systems-and-ml.md` (solving generalization vs. specialization); added `BC-10` Hard Gate #8 & Cold-Start `L1` Training Set (1 Root Constraint + 2 worked positive + 1 counter-example, zero raw code dump) -> 1 Faded Fill-in in `protocols/repository-learning.md` & `templates/learning-unit.md`; added backward-compatible `prior_knowledge` & `warmup_completed` fields to `schemas/node.schema.json` and `domain_pack` to `templates/workspace.md`.
- **Retest Outcome:** `Pass` — (1) `P7-GREEN` (`v0.4` Cold-Start CUDA Graph) automatically loaded `packs/systems-and-ml.md`, skipped Warm-Start guessing & redundant `Kxx`, emitted **0** raw `model_runner.py#L` anchors (down from **5** in `P7-RED`), led with CUDA Graph's 1 governing Root Constraint (frozen kernel order + frozen shape + frozen GPU memory addresses), walked 2 positive + 1 silent-stale-read counter-example (`20` semantic `word(id)` labels, `7` axis tags, `0` bare pronouns), and closed with 1 plain-language Faded Fill-in distinguishing `warmup_completed: true != L2 completed`. (2) `P6-REGRESSION` (`v0.4`) automatically routed to `packs/systems-and-ml.md`, preserved `60` semantic `word(id)` labels, `[按 batch 维]`/`[按 time 维]` axes, `BC-09` cross-layer contrasts, strict `0`-reusable-block consistency, and dropped bare pronouns to **0**.
- **Escalation Status:** `Contained in V0 (v0.4)` (monitor across new unfamiliar domains before V2 Adaptive Scaffolding / Learner Prior Scheduler)
