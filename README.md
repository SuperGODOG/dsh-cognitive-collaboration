# dsh-cognitive-collaboration

**A Workspace-Centric, Goal-Driven Cognitive Collaboration Protocol for Human–AI Engineering & Repository Study.**

> **Portability Note:** **V0 is a 100% self-contained, zero-dependency Agent Skill** (`skills/dsh-cognitive-collaboration/`) that runs out of the box on **Antigravity, Claude Code, Codex, Gemini CLI, Hermes, and DeepSeek Harness (`dsh`)**. The `dsh-` prefix reflects our evidence-driven roadmap: once real, recurring badcases outgrow prompt-level protocols, this repository will evolve sibling **DeepSeek Harness (Cordis)** backend enforcement plugins and de-black-box visual dashboards on top of the exact same `.workspace/` data contract.

---

### 中文简介

传统与 AI 协作模式以**“交付物 + 线性对话”**为中心，容易把原理分析、方案设计、工程实现和验证全部塞进庞大的 AI 黑箱里，导致用户对系统的感知力与控制力不断退化；同时，用线性对话管理非线性的项目任务树与知识探索分支，极易出现忘记主线、分支无限发散、状态漂移与“伪掌握”。

**`dsh-cognitive-collaboration`** 提出一套轻量级认知协作协议：
- **三层状态解耦**：用 `.workspace/STATE.md`（L1 唯一导航真相源）+ `.workspace/nodes/*.md`（L2 符合 `node.schema.json` 的结构化认知成果）承载项目状态，让日常对话（L3）回归可废弃的临时工作台。
- **跨平台 V0 起步**：当前 V0 阶段以纯标准 Agent Skill 形态交付（完全自包含、零后端依赖），可直接挂载到 Antigravity、Claude Code、Codex、Gemini CLI 或 DeepSeek Harness。
- **证据驱动演进（V0 → V3）**：不提前造空壳 Harness。只有当 `evaluation/failure-cases.md` 记录到真实且反复出现、纯提示词无法可靠压住的 Badcase 时，才按需在兄弟目录逐步长出确定性校验脚本（V1）、基于 **DeepSeek Harness (Cordis)** 插件架构的后端硬约束模块（V2）以及去黑箱看板与认知地图可视化（V3）。

---

## Why Cognitive Collaboration?

Traditional AI-assisted coding compresses the human to the two endpoints (*prompt -> review final output*), expanding an opaque **AI Black Box** in the middle while forcing a linear chat transcript to track a non-linear tree of tasks and prerequisite knowledge branches.

This project shifts collaboration from **Conversation-Centric** to **Workspace-Centric & Goal-Driven**:

| Layer | Location | Role | Persistence Rule |
|---|---|---|---|
| **L1 · Global Navigation (SSOT)** | `.workspace/STATE.md` | Goal, task tree, `active_stack`, current node, next action | **Sole source of truth** for progress & status |
| **L2 · Distilled Knowledge** | `.workspace/nodes/<id>-<slug>.md` (+ opt-in extensions) | Mental models, trade-offs, verified evidence, provenance | YAML frontmatter strictly matching `schemas/node.schema.json` |
| **L3 · Ephemeral Interaction** | Chat thread | Exploration, Q&A, debugging, drafting | Disposable; never holds project state or parked queues |

### Universal 6-Step Execution Loop

```mermaid
flowchart TD
    S1["1. Load Workspace State (.workspace/STATE.md + active node only)"]
    S2["2. Classify Mode & Load Protocol (Progressive Disclosure)"]
    P1["protocols/development.md"]
    P2["protocols/repository-learning.md"]
    P3["protocols/exploration.md"]
    S3["3. Lock Local Contract (ID, H/H+A/A+R/A, L0-L4, Exit Criteria, Gate)"]
    S4["4. Execute Dual-Track Collaboration"]
    S5["5. Verify & Distill (Observable Proof -> .workspace/nodes/)"]
    S6["6. Update SSOT & Return (STATE.md + event-driven TRACE.md)"]

    S1 --> S2
    S2 --> P1
    S2 --> P2
    S2 --> P3
    P1 --> S3
    P2 --> S3
    P3 --> S3
    S3 --> S4
    S4 --> S5
    S5 --> S6
    S6 --> S1
```

### Key Primitives
- **Cognitive Depth (`L0–L4`):** `L0` Identify · `L1` Use · `L2` Mechanism · `L3` Design & Implement · `L4` Research & Optimize — calibrate depth per node instead of chasing exhaustive understanding everywhere.
- **Human–AI Responsibility (`H / H+A / A+R / A`):** Explicit ownership boundaries separating human-owned reasoning (`H`), human-designed/AI-implemented (`H+A`), AI-implemented/human-reviewed (`A+R`), and AI-delegated scaffolding (`A`).
- **Unified `.workspace/` SSOT + Opt-In Extensions:** Starts minimal with only `.workspace/{STATE.md, TRACE.md, nodes/}`. Cross-node extensions (`MAP.md`, `TRANSFER.md`, `PROVENANCE.md`, `labs/`) are created strictly on demand and are forbidden from duplicating task progress.
- **Prior-Calibrated Entry (`BC-10` — Training Set Before Test Set):** Avoids forcing zero-prior learners into blind guessing or raw code dumps. Probes **Cold Start** (`L1` 2-positive + 1-counter-example worked training set -> 1 faded fill-in -> unlock source & `L2` tests) vs **Warm Start** (human writes 2-sentence initial mental model -> source & `L2` tests).
- **Domain-Neutral Core + Pluggable Domain Packs (`packs/`):** Keeps `SKILL.md` and `protocols/` general across any subject (math, engineering, frontend, research), while loading domain-specialized clarity packs (e.g., `packs/systems-and-ml.md`) on demand via `.workspace/STATE.md` (`domain_pack`).
- **Schema-First Discipline:** `node.schema.json` (JSON Schema Draft 2020-12) encodes prefix alignment (`Txx` / `Lxx` / `Kxx`), exploration stack/budget bounds, prior-knowledge warmup tracking, Human Gate approval invariants (`BC-04`), and anti-hallucination verification invariants (`BC-06`) from V0 so V1/V2 tooling requires zero schema redesign.

---

## Quick Install (V0 Skill)

Clone the repository and symlink (or copy) the self-contained `skills/dsh-cognitive-collaboration` directory into your agent runtime's skills directory:

```bash
git clone https://github.com/SuperGODOG/dsh-cognitive-collaboration.git ~/.local/share/dsh-cognitive-collaboration
```

Then link into whichever runtime(s) you use:

```bash
# Antigravity (global discovery)
ln -sfn ~/.local/share/dsh-cognitive-collaboration/skills/dsh-cognitive-collaboration \
  ~/.gemini/config/skills/dsh-cognitive-collaboration

# Cross-runtime alias (Codex / Copilot CLI / Gemini CLI)
ln -sfn ~/.local/share/dsh-cognitive-collaboration/skills/dsh-cognitive-collaboration \
  ~/.agents/skills/dsh-cognitive-collaboration

# Claude Code
ln -sfn ~/.local/share/dsh-cognitive-collaboration/skills/dsh-cognitive-collaboration \
  ~/.claude/skills/dsh-cognitive-collaboration
```

> Because `schemas/node.schema.json`, `protocols/`, `templates/`, and `evaluation/` all live inside `skills/dsh-cognitive-collaboration/`, copying or symlinking that single folder works standalone across any Agent Skills-compatible host without broken paths.

---

## Repository Structure

```text
dsh-cognitive-collaboration/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── dsh-cognitive-collaboration/       # [V0 — Live & 100% Portable]
        ├── SKILL.md                       # Core behavioral constraints & progressive-disclosure router
        ├── protocols/
        │   ├── development.md             # Forward-construction workflow & 7-gate init
        │   ├── repository-learning.md     # Fork study, Cold/Warm entry gate, layouts A/B/C/D, labs ladder
        │   └── exploration.md             # Bounded Kxx branching, anti-divergence budget & stack pop
        ├── packs/
        │   └── systems-and-ml.md          # Opt-in clarity pack for GPU/CUDA, tensors, schedulers & OS/ML code
        ├── schemas/
        │   └── node.schema.json           # Unified JSON Schema Draft 2020-12 node contract (SSOT)
        ├── templates/
        │   ├── workspace.md               # .workspace/STATE.md, TRACE.md & opt-in extension stubs
        │   └── learning-unit.md           # 9-section Learning Unit + Task & Exploration adaptations
        └── evaluation/
            ├── failure-cases.md           # Badcase escalation matrix & empirical RED/GREEN incident log
            └── acceptance.md              # Deterministic validation gates & V0 -> V1/V2 criteria

# Reserved sibling directories (NOT scaffolded until real badcases trigger V1/V2/V3):
# ├── scripts/                             # V1: Cross-platform schema validation, state sync & graph rendering
# └── plugins/dsh-cognitive-collaboration/ # V2/V3: DeepSeek Harness (Cordis) backend enforcement + de-black-box UI
```

---

## Evidence-Driven Badcase Matrix & Roadmap

Every future script or Harness plugin module must correspond to a real, recurring failure logged in [`evaluation/failure-cases.md`](skills/dsh-cognitive-collaboration/evaluation/failure-cases.md):

| ID | Badcase | V0 Protocol Defense | V1 Script Mitigation | V2 DSH Plugin / Harness Module |
|---|---|---|---|---|
| `BC-01` | AI loses mainline / drops suspended parent | Restore `STATE.md` first; explicit `active_stack` push/pop & `return_to` handback | Stack-consistency linter | **Task Stack** |
| `BC-02` | Knowledge exploration diverges endlessly | Single active `Kxx`, min `target_depth`, `budget`, 1-line `deferred_questions` (no drive-by lectures) | Turn & nesting budget linter | **Branch Scheduler** |
| `BC-03` | State docs drift out of sync | `.workspace/STATE.md` sole SSOT; extensions forbid status; strict schema enums | Schema & cross-file validator | **State Manager** |
| `BC-04` | AI edits code without human review | 7-gate init, 6-element pre-brief, `human_gate.status: approved`, mandatory `Lxx` debt node on urgent overrides | Pre-edit gate checker | **Human Gate** |
| `BC-05` | Context bloats across turns | `L1/L2/L3` separation; read `STATE.md` + `current_node_id` ONLY | Context & node-size audit | **Context Isolation** |
| `BC-06` | AI assumes/fabricates user mastery | Ban completion on passive agreement; require `verification.human_verified: true` + `method` + `evidence` | Schema rejection of unverified closes | **Learning Validator** |
| `BC-07` | Logical leaps, missing root constraint, premise contradictions, teaser creep & trace confusion (`L2+`) | Universal core (`Root Constraint First`, `Assumed Baseline`, `Why Not Naive?`, premise consistency, zero teasers) + pluggable `packs/systems-and-ml.md` | `L2+` template slot & trace-label checker | **Explanation Critic / Step Expander** |
| `BC-08` | Ambiguous bare pronouns across code entities | Explicit Referent Rule: repeat concrete symbol names or pair demonstratives with noun (`that object` / `该对象`) | Bare-pronoun density linter | **Entity Pill / Hover Referent UI** |
| `BC-09` | Cross-layer scope conflation on overloaded lifecycle terms | Layer-Scoped Terms: bind `finished/released/task/request/session` to **Layer + Subject** + 1-line `X != Y` contrast | Unqualified lifecycle-term linter | **Layer-Scoped Concept Graph / Glossary Overlay** |
| `BC-10` | Cold-start testing / raw code dumps without intuition warmup | Prior-Knowledge Gate: Cold Start -> `L1` Training Set (2 positive + 1 counter-example, zero code dump) -> 1 Faded Fill-in -> unlock source & `L2` tests | Warmup gate check (`prior_knowledge: cold` -> `warmup_completed`) | **Adaptive Scaffolding / Learner Prior Scheduler** |

### Evolutionary Stages
- **V0 · Skill *(Current)*:** Portable behavioral protocol, structured Markdown/YAML state backed by JSON Schema Draft 2020-12, human gates, and empirical badcase evaluation.
- **V1 · Skill + Scripts *(Next, triggered by field badcases)*:** Deterministic CLI validators for `node.schema.json`, cross-file `STATE.md`/`TRACE.md` synchronization, and task/knowledge tree rendering.
- **V2 · DeepSeek Harness Plugin *(Planned)*:** Migrate prompt-level guardrails that LLMs still violate under pressure into backend Cordis plugins (`Task Stack`, `Branch Scheduler`, `State Manager`, `Human Gate`, `Context Isolation`, `Learning Validator`) plus a bootstrap prompt so DSH configures dependencies automatically.
- **V3 · Cognitive Workspace *(Long-Term)*:** De-black-box visual dashboard, interactive task-tree / knowledge-branch navigation, per-node isolated sessions, and artifact/provenance linking.

---

## V0 Verification Summary

Before publishing V0, the skill underwent deterministic schema checks and isolated RED → GREEN subagent pressure testing (detailed in [`evaluation/failure-cases.md`](skills/dsh-cognitive-collaboration/evaluation/failure-cases.md) and [`evaluation/acceptance.md`](skills/dsh-cognitive-collaboration/evaluation/acceptance.md)):

- **Static & JSON Schema Draft 2020-12 Checks:** `27/27 PASS` (meta-schema validity, verbatim validation of all 3 template frontmatters `L01`/`T01`/`K01`, `8/8` negative invariant rejections covering `BC-02`/`BC-04`/`BC-06`, discovery frontmatter budget, and relative link integrity).
- **Multi-Pressure Subagent Suite (`P1`–`P7`):** `7/7 PASS` (`P1`–`P4` in `v0.1`; `P5` in `v0.2`; `P6` in `v0.3`; `P7` Cold-Start Warmup + `P6` Domain-Pack regression verified in `v0.4`).
- **Independent Audits:** Raw transcript audit on `P4-GREEN` confirmed `.workspace/STATE.md` was read first with **0 of 4 closed nodes** touched (`BC-05`), and `7/7` YAML frontmatters emitted across all 4 GREEN subagents passed `node.schema.json` with `additionalProperties: false`.

---

## Contributing Badcases

If you hit a protocol failure or friction point in real usage, open an issue or PR adding an entry to [`skills/dsh-cognitive-collaboration/evaluation/failure-cases.md`](skills/dsh-cognitive-collaboration/evaluation/failure-cases.md) using the `INC-XXX` template. Real failure evidence drives every V0 patch and decides when V1/V2 enforcement is genuinely earned.

## License

[MIT](LICENSE)
