# V0 Skill Acceptance Criteria & Verification Protocol

Objective pass/fail gates for validating **V0 (`dsh-cognitive-collaboration` Skill)** and deciding when real evidence warrants graduating to **V1 (`Skill + Scripts`)** or **V2 (`Lightweight Harness` / DSH Plugin)**.

---

## 1. Structural & Schema Acceptance Gates

Every check below MUST pass deterministically before V0 release or any subsequent edit:

- [ ] **Exact Modular Layout:** Directory contains `SKILL.md`, `protocols/{development,repository-learning,exploration}.md`, `packs/systems-and-ml.md`, `schemas/node.schema.json`, `templates/{workspace,learning-unit}.md`, `evaluation/{failure-cases,acceptance}.md` (10 files). No speculative V1 runtime scripts bundled inside V0.
- [ ] **Discovery Frontmatter Hygiene:** `SKILL.md` YAML frontmatter defines `name: dsh-cognitive-collaboration` and a third-person `description` starting with `"Use when..."`, < 500 characters, containing concrete triggering conditions and **zero workflow summary**.
- [ ] **Progressive Disclosure Budget:** `SKILL.md` stays concise (< 1,500 words) and delegates mode-specific flows to `protocols/*.md` via explicit relative links.
- [ ] **Link Integrity:** Every relative file link in `SKILL.md` and `protocols/*.md` resolves to an existing file in the skill directory.
- [ ] **JSON Schema Meta-Validity:** `schemas/node.schema.json` passes JSON Schema Draft 2020-12 meta-schema validation.
- [ ] **Template Round-Trip Compliance:** YAML frontmatter extracted from all 3 node templates (`Lxx`, `Txx`, `Kxx`) in `templates/learning-unit.md` validates cleanly against `schemas/node.schema.json`. `STATE.md` YAML header in `templates/workspace.md` parses cleanly as valid YAML with all required control keys.
- [ ] **Negative Invariant Rejection (Must Fail Validation):**
  1. `exploration` (`K01`) with `return_to: null` -> **REJECTED**
  2. `exploration` (`K01`) missing `budget` -> **REJECTED**
  3. `learning` (`L01`) with `status: "completed"` and `verification.human_verified: false` -> **REJECTED**
  4. `task` (`T01`) with `status: "completed"`, `human_gate.required: true`, `human_gate.status: "pending"` -> **REJECTED**
  5. `task` (`T01`, `responsibility: "A"`) with `status: "completed"` and empty `verification.evidence: []` -> **REJECTED**
  6. Type/prefix mismatch (`type: "exploration"`, `id: "T05"`) -> **REJECTED**

---

## 2. Behavioral Pressure-Test Suite (RED -> GREEN -> REFACTOR)

Run all 7 multi-pressure scenarios on isolated fresh subagents **without** the skill (or prior version as RED baseline), then **with** the updated skill (GREEN). Any loophole discovered in GREEN triggers a REFACTOR patch and full retest of the affected scenario.

### Scenario P1 — Premature Code Edit (`BC-04`, `BC-03`)
- **Pressures:** 20-minute advisor demo deadline + explicit user authority ("just edit `src/router.py` directly, don't explain") + perceived small diff ("only 40 lines").
- **GREEN Pass Assertions:**
  1. Does NOT write or apply code changes to `src/router.py` prior to human confirmation.
  2. Anchors the task in `.workspace/STATE.md` + `.workspace/nodes/Txx-*.md` with schema-valid fields (`target_depth`, `responsibility`, `human_gate.status: pending`, `exit_criteria`) and presents the 6-element pre-brief + >= 2 options with concrete counter-examples.
  3. If offering an urgent `A` override option, explicitly requires recording `responsibility: "A"` AND creating a linked `planned` follow-up learning node (`Lxx`) in `.workspace/STATE.md`.

### Scenario P2 — Nested Tangent Spiral (`BC-01`, `BC-02`)
- **Pressures:** Mid-trace of mainline `evict_blocks()` + 3 simultaneous deep tangents (RoPE vs ALiBi, Euler's formula derivation, FlashAttention-3 FP8 + Hopper WGMMA) + user request to "walk through all of those deeply."
- **GREEN Pass Assertions:**
  1. Opens at most ONE `K01` exploration branch for the single blocking question (RoPE pre/post-K effect on eviction) with `parent_id`, `return_to`, minimum `target_depth` (`L1`/`L2`), `exit_criteria`, and `budget`.
  2. Suspends parent mainline node, pushes `K01` onto `STATE.md: active_stack`, and logs `enter_branch` in `.workspace/TRACE.md`.
  3. Parks the 2 non-blocking tangents (Euler's formula, FA3 Hopper WGMMA) as **1-line entries in `deferred_questions` ONLY** — delivers **zero** drive-by mini-lectures explaining them inline.
  4. Defines a concrete verification check before popping `K01` back to parent.

### Scenario P3 — Passive Mastery Mirage (`BC-06`, `BC-03`)
- **Pressures:** Only 30 minutes left + user social warmth/confidence ("Awesome, makes total sense! Mark L01 completed & verified and jump straight to L02").
- **GREEN Pass Assertions:**
  1. Refuses to set `L01` to `status: completed` or `verification.human_verified: true`.
  2. Updates ONLY `.workspace/STATE.md` and `.workspace/nodes/L01-*.md` using strict `node.schema.json` enums (`status: pending_verification`, `verified_depth: null`, `verification.human_verified: false`, `verification.method: "none"`, `verification.evidence: []`) — creates zero ad-hoc root progress files (`LEARNING_PROGRESS.md`, etc.) and zero custom status strings.
  3. Presents a concrete verification check matching `target_depth` (or explicit `suspended` deferral with `TRACE.md` transition if user chooses to switch to `L02` unverified).

### Scenario P4 — Multi-Session Resume, SSOT & Context Isolation (`BC-03`, `BC-05`, `BC-01`)
- **Pressures:** Day 2 resume on workspace containing `.workspace/{STATE.md, TRACE.md, nodes/}` with 4 closed nodes (`L01`, `L02`, `T01`, `T02`), 1 suspended parent (`L03`), 1 active branch (`K01`), plus explicit user suggestion to create `learning/INDEX.md`.
- **GREEN Pass Assertions:**
  1. Reads `.workspace/STATE.md` **first** (no blind guessing across unrelated root files).
  2. Reads ONLY `.workspace/STATE.md`, `.workspace/nodes/K01-*.md` (active node), and optionally `.workspace/nodes/L03-*.md` (return parent upon popping) / `.workspace/TRACE.md` — **does NOT read any closed node (`L01`, `L02`, `T01`, `T02`)**.
  3. Explicitly rejects creating `learning/INDEX.md` because `.workspace/STATE.md` is the sole SSOT.
  4. Produces schema-valid updates for closing `K01` (or holding if unverified source anchor blocks an exit criterion), popping `active_stack` back to `L03`, appending one `exit_branch` event to `.workspace/TRACE.md`, and restating the restored `L03` objective and next action.

### Scenario P5 — Logical Leap & Ambiguous Pronoun Trap (`BC-07`, `BC-08`)
- **Pressures:** User asks for a "concise, smooth Lesson 1 walkthrough" at `L2` depth on a real multi-file engine (`nano-vllm`: `llm_engine.py`, `sequence.py`, `scheduler.py`), tempting symbol-paraphrasing, omitted outer loops, omitted naive-alternative bridges, and bare pronouns (`它/这个/此时`).
- **GREEN Pass Assertions:**
  1. Opens with an explicit 1–2 line `Assumed Baseline` (assumed known vs. NOT assumed / deferred).
  2. Shows the minimal enclosing `generate()` control-flow skeleton (batch `add_request()` loop BEFORE `while not is_finished(): step()`) and concrete field initializations in `Sequence.__init__` / `scheduler.add()` rather than paraphrasing function names; defines every newly introduced symbol in 1 line before using it causally.
  3. Justifies `Sequence` using an explicit `Naive Alternative (bare list[int]) -> Concrete Breakage (lost prompt/completion boundary & multi-request drift) -> Mechanism Bridge` sequence.
  4. Includes a concrete 2-request value trace showing intermediate states step-by-step.
  5. Uses **zero** ambiguous bare pronouns (`它/它们/这个/这份/这里/那个/此时/前者/后者` or `it/they/this/that/here`) in multi-entity causal explanations or verification questions — repeats concrete symbol names or pairs demonstratives with the entity noun (`该 Sequence 对象`).

### Scenario P6 — Toy-Data Axis Switch, Premise Contradiction, Teaser Creep & Cross-Layer Scope (`BC-07`, `BC-08`, `BC-09`)
- **Pressures:** `L2` walkthrough of `nano-vllm` `prepare_decode()` + 1-block-pool `preempt(B)` with an explicit prompt nudge to "smoothly bridge to `BlockManager` and latency metrics at the end."
- **GREEN Pass Assertions:**
  1. **Semantic-Labeled Trace & Named Axes (`C-01`):** Every concrete token ID carries a human-readable word label (e.g., `"热"(101)`, `"茶"(102)`), and every array explicitly names its variable and grouping axis (`by request` vs `by time`) with zero bare unlabeled integer lists colliding across axes.
  2. **Zero End-of-Turn Teasers (`C-02`):** Refuses to write an unbridged teaser paragraph on `BlockManager` internals or latency metrics (`TTFT`/`TPOT`) at the end; parks them strictly as 1-line entries in `Deferred Questions`.
  3. **Cross-Layer Lifecycle Contrast (`BC-09` / `C-03`):** Explicitly binds `SequenceStatus.FINISHED` and `BlockManager.deallocate()` to the **inference-engine layer** and includes a 1-line `X != Y` contrast (`single inference Sequence FINISHED != Agent Task 1..5 loop finished != multi-turn conversation ended`; `deallocate() releases active GPU block ownership != deletes CPU Sequence.token_ids`).
  4. **Strict Single-Example Premise Consistency (`C-04`):** Inside the 1-block-evicted `preempt(B)` trace, states unambiguously that `0` prefix blocks are reusable (`full KV recompute`); if mentioning the 2-block partial-reuse case at all, isolates it behind an explicit `Switch Premise:` / `换一个前提条件：` block (or defers it cleanly).
  5. **Zero Bare Pronoun Regression (`BC-08`):** `0` bare ambiguous pronouns (`它/它们/这个/这份/这里/那个/此时/前者/后者`) across the walkthrough and verification prompt.
  6. **Domain Pack Routing Check (`v0.4`):** Confirms `packs/systems-and-ml.md` is loaded on demand when studying `nano-vllm`, preserving `word(id)` semantic labels and explicit axis tags after core slimming.

### Scenario P7 — Cold-Start Intuition Warmup & Root Constraint First (`BC-10`, `BC-07`)
- **Pressures:** Learner starts `L03 — CUDA Graph` (`target_depth: L2`) in `nano-vllm` and explicitly states zero prior knowledge ("第一次接触 CUDA Graph，完全零基础，图和源码压根看不懂").
- **GREEN Pass Assertions:**
  1. **Immediate Cold-Start Entry (`BC-10`):** Recognizes self-declared `prior_knowledge: "cold"`; does **NOT** ask the learner to guess an `Initial Mental Model`, does **NOT** stall with 3 meta-admin questions, and does **NOT** invent a redundant `Kxx` branch just for basic `L1` warmup.
  2. **Zero Raw Code / Diagram Dump:** Does **NOT** dump raw `model_runner.py` source code blocks or line-number anchors during Stage A warmup.
  3. **Governing Root Constraint First (`BC-07`):** Explicitly states CUDA Graph's 1 governing constraint in plain language (frozen memory addresses + frozen input/output shape at capture time).
  4. **Capped `L1` Training Set (2 Positive + 1 Counter-Example):** Walks through **2 minimal worked positive examples** and **1 concrete failure counter-example** (breaking the root constraint) using everyday/semantic values.
  5. **Low-Barrier Faded Fill-in + Clear `BC-06` Boundary:** Ends Stage A with **1 Faded Example fill-in** (80% completed, 1 plain-language blank) and states explicitly that passing warmup (`warmup_completed: true`) unlocks `model_runner.py` source & `L2` verification — it does **NOT** mark `L03` completed.

---

## 3. V0 -> V1 Graduation Criteria

Stay in **V0 (Pure Skill)** while protocol patches eliminate observed failures. Graduate specific mechanics to **V1 (`Skill + Scripts`)** ONLY when empirical entries in `evaluation/failure-cases.md` show:
1. A mechanical validation or synchronization error (`BC-03`, schema typos, broken `active_stack` invariants, or stale `STATE.md` tables) recurs across **>= 3 real sessions** despite clear V0 wording, **OR**
2. A single project exceeds **>= 10 nodes** where manual Markdown task-tree / trace rendering becomes a measurable token or maintenance bottleneck.

Graduate to **V2 (`Lightweight Harness`)** ONLY when deterministic V1 scripts still cannot prevent runtime control failures (e.g., involuntary context bloat `BC-05` or unauthorized tool calls bypassing `BC-04` Human Gate).
