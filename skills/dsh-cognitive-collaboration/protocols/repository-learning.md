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

## 3. Functional Learning Units (`nodes/Lxx-*.md`)

- **Organize by Functional Sub-Goal, Not Folders:** Create learning units around mechanisms (e.g., `L01-execution-loop.md`, `L02-tool-dispatch.md`, `L03-error-recovery.md`), not mechanically one file per source directory.
- **Instantiate the 9-Section Template:** Every `Lxx` file uses `templates/learning-unit.md` Section 1 with strict `schemas/node.schema.json` YAML frontmatter.
- **Human Initial Model First (Mandatory Scaffolding Gate):**
  - Before delivering a full mechanism walkthrough, prompt the human to fill Section 3 (**Initial Mental Model `[Human]`**) — even a rough 2-sentence guess or hypothesis.
  - Only after capturing their initial model, deliver Section 4 (**Mechanism & Evidence**) anchored to verified `file:line` symbols (`Direct Observation`), explicitly separating observed code from `Inference` or `Model Knowledge`.
- **Target Depth Calibration (`L0–L4`):** Do NOT default to `L4` for every module. Assign `L0`/`L1` to peripheral glue, `L2` to important supporting mechanisms, and `L3`/`L4` exclusively to core mechanisms aligned with the project goal.

### 3.1 `L2+` Explanation Contract (`BC-07` & `BC-08`)

While `L0`/`L1` may stay interface-level, every mechanism walkthrough at **`L2`, `L3`, or `L4`** MUST satisfy four structural requirements (avoiding both hidden leaps and textbook bloat):

1. **`Assumed Baseline` Header (1–2 lines):** Explicitly list prerequisites assumed known vs. NOT assumed (e.g., *"Assumed: Python list/dict & class attributes. Not assumed: KV-cache paging or chunked prefill."*). Any advanced concept outside this unit's scope (e.g., preemption, IPC `__getstate__`) is deferred instead of dropped unexplained.
2. **Enclosing Control Flow & Exact Field Mutations (No Symbol-Paraphrase Shortcuts):**
   - Show the minimal enclosing caller skeleton (e.g., `generate()` batch-registering via `add_request()` BEFORE entering `while not is_finished(): step()`) before zooming into a helper function.
   - Show the **exact mutated fields** (`self.token_ids = list(prompt)`, `self.num_prompt_tokens = len(prompt)`) instead of paraphrasing function names (*"creates a record with progress zero"*).
   - Define every newly introduced symbol/term in 1 line before using it in a causal step.
3. **`Why Not Naive?` Design Bridge:** Whenever justifying why a class, data structure, or abstraction exists, NEVER jump straight from requirement -> abstraction. Always state: **(a) Naive Alternative** (e.g., a bare `list[int]` per request) -> **(b) Concrete Breakage** (loses prompt/completion boundary after appending tokens; parallel lists drift when concurrent requests finish out of order) -> **(c) Mechanism Bridge** (how the class/abstraction fixes that exact breakage).
4. **Concrete Value Trace + Explicit Referents (`BC-08`):**
   - Trace **1 concrete input** (e.g., 2 short concrete requests) through the exact intermediate states (`Before -> Hidden Premise -> Operation [file:line] -> After / What Breaks`).
   - **Zero Ambiguous Bare Pronouns (`BC-08`):** Across sentences or whenever >= 2 code objects/states are in scope, repeat the exact symbol name (`` `Sequence` ``, `` `Scheduler.waiting` ``, `` `seq.token_ids` ``) or pair demonstratives with the noun (`that Sequence`, `该 Sequence 对象`). Never write bare `it/they/this/that/here/former/latter` or `它/它们/这个/这份/这里/那个/此时/前者/后者` for code entities.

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
