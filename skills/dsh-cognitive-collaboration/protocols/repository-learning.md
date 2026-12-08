# Protocol: Fork Learning & Repository Reconstruction (`repository-learning`)

Load this protocol when studying, forking, tracing, or reimplementing an existing codebase.

## 1. Core Loop: Reverse Understanding

```text
Existing Repository (Code & Docs)
  -> Behavioral Observation (Run & Trace)
  -> Principle Reconstruction (Hypothesize & Anchor to Source)
  -> Initial Mental Model [Human]
  -> Prediction & Verification (Perturb -> Observe -> Fix Model)
  -> Modify & Refactor / Minimal Reimplementation
  -> Knowledge Transfer (Project-Independent Principles)
```

**Core Anti-Pattern:** Never generate an encyclopedic file-by-file walkthrough of the repository. Preserve only four high-signal information pillars:
1. **Navigation:** Where am I, what is suspended, what is next? (`.workspace/STATE.md`, `.workspace/TRACE.md`)
2. **Mental Model:** How do I currently understand this mechanism? (`.workspace/nodes/Lxx-*.md`, opt-in `.workspace/MAP.md`)
3. **Evidence:** Which exact source anchors or runtime lab outputs confirm or falsify my model? (`source_anchors`, opt-in `.workspace/labs/`)
4. **Transfer:** Which generalized principles survive outside this codebase? (opt-in `.workspace/TRANSFER.md`)

---

## 2. Workspace Layout Selection (Schemes A / B / C / D)

On repository-learning initialization, confirm which workspace layout fits the goal and record it in `.workspace/STATE.md` (`layout` + `upstream`). Regardless of layout, **`.workspace/{STATE.md, TRACE.md, nodes/}` remains the sole state plane**.

| Scheme | `layout` Value | Directory Shape | When to Choose |
|---|---|---|---|
| **A: Learning Overlay (Default)** | `overlay` | `repo/{src/, ..., .workspace/}` | Personal fork study, source tracing, small labs; shortest relative source anchors. Add `.workspace/` to `.git/info/exclude` if keeping fork git history clean. |
| **B: External Learning Workspace** | `external-workspace` | `workspace/{upstream-repo/, .workspace/, experiments/, reimplementation/}` | Must keep upstream clone untouched, comparing multiple versions/commits, or paper/full reimplementation. Set `upstream.repo_path` in `STATE.md`. |
| **C: Progressive Reconstruction** | `progressive-reconstruction` | `reconstruction/{.workspace/, 01-minimal-system/, 02-core-mechanism/, ...}` | Primary goal is mastering framework/algorithm design by rebuilding incrementally from a minimal working kernel. |
| **D: Cross-Project Knowledge Graph** | `knowledge-graph` | Shared external concept vault linking project maps | **Opt-in only — NEVER initial default.** Use only after multiple completed projects justify cross-repo indexing and version maintenance. |

**SSOT Prohibition (`BC-03`):** Do NOT create `learning/INDEX.md`, `learning/TASKS.md`, or `LEARNING_PROGRESS.md` alongside `.workspace/STATE.md`. If a user asks whether to create `learning/INDEX.md` for browsing, explain that `.workspace/STATE.md` already serves as the single index and creating a second index causes state drift.

---

## 3. Functional Learning Units (`nodes/Lxx-*.md`) & Prior-Knowledge Gate (`BC-10`)

- **Organize by Functional Sub-Goal, Not Folders:** Create learning units around mechanisms (e.g., `L01-execution-loop.md`, `L02-tool-dispatch.md`), not mechanically one file per source directory.
- **Instantiate the 9-Section Template:** Every `Lxx` file uses `templates/learning-unit.md` Section 1 with strict `schemas/node.schema.json` YAML frontmatter.
- **Cold-Start vs. Warm-Start Entry Gate (`BC-10` — Prior-Knowledge Routing):**
  - **If `prior_knowledge` is unknown:** Ask 1 single question before starting: *"For this unit, are you **Cold Start** (no intuition yet — see 2 worked positive + 1 counter-example first, no raw source dump) or **Warm Start** (rough mental model ready — write a 2-sentence hypothesis first)?"*
  - **Path A — Cold Start (`prior_knowledge: "cold"`):** Trigger immediately if the user chooses Cold Start **or** already states they have zero intuition / cannot read the code or diagram yet. Do **NOT** demand an `Initial Mental Model` guess, do **NOT** spin up an extra `Kxx` branch just for basic `L1` warmup, and do **NOT** dump raw source line numbers or multi-module architecture diagrams yet:
    1. **Stage A · `L1` Training Set (Strictly capped at 2 positive + 1 counter-example):** Present (a) **1 governing Root Constraint** in plain language, (b) **2 minimal worked positive examples** stepping through the concept with concrete everyday/semantic values, and (c) **1 worked counter-example** deliberately breaking the Root Constraint to show the exact failure.
    2. **Stage B · Faded Example Check (Validation Set):** Present an 80%-completed example leaving **1 low-barrier blank** for the human to complete in plain words (do not grade on source-code identifiers). If stuck, give at most **1** targeted contrast example.
    3. **Unlock Boundary:** Passing Stage B sets `warmup_completed: true` and unlocks **Stage C (Source Anchors & Mechanism)** — it does **NOT** satisfy `L2` verification (`BC-06` still requires Stage D independent prediction/verification).
  - **Path B — Warm Start (`prior_knowledge: "warm"`):** Prompt the human to fill Section 3 (**Initial Mental Model `[Human]`**, 2–3 sentences) BEFORE unveiling full source mechanics, then proceed to Stage C (Source Anchors & Mechanism) -> Stage D (`L2+` Test Set).
- **Target Depth Calibration (`L0–L4`):** Do NOT default to `L4` for every module. Assign `L0`/`L1` to peripheral glue, `L2` to important supporting mechanisms, and `L3`/`L4` exclusively to core mechanisms aligned with the project goal.

### 3.1 Domain-Neutral `L2+` Explanation Contract (`BC-07`, `BC-08` & `BC-09`)

While `L0`/`L1` may stay interface-level, every mechanism walkthrough at **`L2`, `L3`, or `L4`** MUST satisfy six domain-neutral structural requirements. *(When `STATE.md` sets `domain_pack: "systems-and-ml"` or the codebase involves GPU/CUDA, tensors/batching, schedulers, allocators, OS kernels, or distributed runtimes, ALSO load [../packs/systems-and-ml.md](../packs/systems-and-ml.md).)*

1. **`Assumed Baseline` Header (1–2 lines):** Explicitly list prerequisites assumed known vs. NOT assumed. Defer out-of-scope advanced mechanisms instead of dropping them unexplained.
2. **Root Constraint First:** Before listing implementation rules or helper calls, state the **1 governing hard constraint** that forces the design to exist, and tie subsequent branches/guards directly back to it.
3. **Define Before Use & `Why Not Naive?` Bridge:** Define every new term/symbol in 1 line before using it causally. Whenever justifying why an abstraction exists, state: **(a) Naive Alternative** -> **(b) Concrete Breakage** -> **(c) Mechanism Bridge**.
4. **Premise-Consistent Concrete Trace & Zero End-of-Turn Teasers (`BC-07`):**
   - Walk **1 concrete example** step-by-step (`Before -> Hidden Premise -> Operation [anchor] -> After / What Breaks`).
   - **Strict Single-Example Premise Consistency:** Every step inside an example MUST obey that example's stated premises strictly; NEVER leak general textbook caveats that contradict the example's own boundary conditions. To show an alternate boundary case, start a separate clearly labeled **`Switch Premise:` / `换一个前提条件：`** block.
   - **Zero End-of-Turn Teaser Paragraphs:** End directly at the verification check; NEVER tack on a "smooth transition paragraph" introducing next-lesson modules or causally unrelated metrics. Park next topics strictly as 1-line entries in `Deferred Questions`.
5. **Zero Ambiguous Bare Pronouns (`BC-08`):** Across sentences or whenever >= 2 entities/symbols are in scope (including inside verification questions), repeat exact entity/symbol names or pair demonstratives with the noun (`that object`, `该对象`). Never write bare `it/they/this/that/here/former/latter` or `它/它们/这个/这份/这里/那个/此时/前者/后者`.
6. **Cross-Layer Lifecycle Scope Binding (`BC-09`):** Whenever using overloaded lifecycle or resource terms (`finished / done / paused / released / returned / task / request / session` or `完了 / 结束 / 完成 / 暂停 / 释放 / 归还 / 任务 / 请求 / 会话`), bind **System Layer + Exact Subject** AND state a 1-line **`X != Y` Boundary Contrast** against easily confused adjacent layers.

---

## 4. Depth-Matched Labs Ladder (`.workspace/labs/` — On Demand)

Reading source code and AI explanations alone is passive input. Turn core source mechanisms into manipulable experimental objects according to `target_depth`:

| `target_depth` | Required Verification Activity | `.workspace/labs/` Needed? |
|---|---|---|
| `L0` Identify | Human states component role and boundary in own words (`explain`) | No |
| `L1` Use | Human explains I/O, interfaces, and preconditions (`explain` / `debug`) | No |
| `L2` Mechanism | **Prediction & Trace:** Human predicts behavior under perturbed input/edge case, then verifies via trace/test (`predict`) | Optional (`labXX-prediction/`) |
| `L3` Design & Implement | **Modify or Minimal Reimplementation:** Human modifies upstream behavior or builds a minimal standalone spike independently (`modify` / `implement`) | Yes (`labXX-reimplementation/`) |
| `L4` Research & Optimize | **Limit & Experiment:** Analyze theoretical limits, propose improvement, run comparative experiment (`transfer` / `implement`) | Yes (`labXX-experiment/`) |

---

## 5. Three-Party Provenance (`Upstream / Human / AI`)

Fork learning involves **three** parties, not two:
- **Upstream:** Original author's code, design, and tests (always record `upstream.url` and `upstream.baseline_commit` in `STATE.md`).
- **Human:** Mental models, predictions, experiment hypotheses, designs, modifications, and reimplementations.
- **AI:** Source localization, call-chain tracing, scaffolded test scripts, code review, and auxiliary analysis.

Keep provenance lightweight: record per-node provenance in `nodes/Lxx-*.md` frontmatter, and create `.workspace/PROVENANCE.md` (single 5-column table from `templates/workspace.md`) only on demand when an overview across multiple units is needed.

---

## 6. Opt-In Cross-Node Extensions & Completion Gate

- Create `.workspace/MAP.md` only once 2+ modules require a shared dependency/data-flow map; never store node status inside `MAP.md`.
- Create `.workspace/TRANSFER.md` when extracting project-independent architectural patterns validated by `transfer` checks.
- **Completion Gate (`BC-06`):** Passive agreement ("makes sense, I get it") MUST NOT move `Lxx` to `completed`. Keep `status: pending_verification` with `verified_depth: null` and `verification.human_verified: false` until the human completes a check matching `target_depth` (or explicitly chooses to suspend `Lxx` as unverified debt while switching nodes).
- **Side Branches:** Whenever tracing `Lxx` hits a prerequisite conceptual blocker (math, language semantics, alternative algorithm), load and follow `protocols/exploration.md` to push a bounded `Kxx` branch instead of derailing `Lxx`.
