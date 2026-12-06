# Protocol: Branch Exploration, Stopping & Return (`exploration`)

Load this protocol whenever mainline development (`Txx`) or repository learning (`Lxx`) hits a prerequisite conceptual blocker, unfamiliar mechanism, or tangential curiosity that does not belong inline inside the parent node.

## 1. Mainline Tree vs. Knowledge Exploration Branch

- **Mainline Tree (`Txx`, `Lxx`):** Required tasks and functional learning units that directly advance the project goal.
- **Exploration Branch (`Kxx`):** A bounded side detour spawned solely to unblock a specific mainline parent (`return_to`).

**Core Anti-Pattern (`BC-02`):** Treating every curious side question as an open-ended deep dive, or delivering "drive-by mini-lectures" on tangential questions in chat instead of parking them cleanly.

---

## 2. Branch Entry Protocol (Push Stack — Defending `BC-01` & `BC-02`)

Before exploring any side topic `Kxx` from active parent `P`:

1. **Triage First (If Multiple Questions Arrive Together):**
   - Separate questions into: **(a) Blocking Parent `P`** vs. **(b) Tangential / Non-Blocking**.
   - **Maximum 1 Active Branch (`Single Active Path`):** Open at most ONE `Kxx` node for the highest-priority blocking question.
   - **Strict Parking Rule (NO Drive-By Mini-Lectures):** For every non-blocking tangent (e.g., math derivations, unrelated hardware internals, algorithm history), append **ONLY a 1-line title + deferral reason** into `deferred_questions` (in `nodes/Kxx-*.md` or `STATE.md` Deferred Queue). Do **NOT** explain parked tangents inline in chat.
2. **Enforce Single Active Path:**
   - Update parent `P` status from `active` -> `suspended` in `nodes/P-*.md` and `STATE.md`.
   - Push `Kxx` onto `STATE.md: active_stack` (e.g., `["L03", "K01"]`) and set `current_node_id: "K01"`.
3. **Create `.workspace/nodes/Kxx-<slug>.md`** using `templates/learning-unit.md` Section 3 with schema-required fields:
   - `parent_id: "<P>"` and `return_to: "<P>"` (never null)
   - `target_depth`: Choose the **minimum sufficient depth** that unblocks `P` (default `L1` or `L2`; never default to `L4`)
   - `exit_criteria`: 1–3 concrete, observable conditions answering *"When do we know enough to return to `P`?"*
   - `budget`: `{ max_turns: 6, max_sub_branches: 1 }` (default cap unless human explicitly sets otherwise)
4. **Log Transition:** Append one `enter_branch` entry to `.workspace/TRACE.md`.

---

## 3. Anti-Divergence Stopping Rules

During an active `Kxx` exploration branch:

- **Nesting Cap (`max_sub_branches`):** If a new sub-question appears inside `Kxx` and spawning another branch would exceed `budget.max_sub_branches` (default `1` hop off mainline, meaning `Kxx` cannot spawn `K(xx+1)` without explicit override), immediately park it as a 1-line item in `Kxx.deferred_questions`.
- **Turn Budget Checkpoint (`max_turns`):** When the branch reaches `budget.max_turns` OR hits a scope-expanding sub-question, **STOP exploring** and present exactly 3 choices to the human:
  1. **Distill & Return (Default):** Run the quick verification check, write the 1-line takeaway, and pop back to `return_to`.
  2. **Defer & Renew:** Park the sub-question in `deferred_questions` and explicitly extend `Kxx` budget by N turns.
  3. **Promote to Mainline:** Close/convert the topic into a `planned` mainline node (`Lxx` or `Txx`) in `STATE.md` and return to `return_to` first (or explicitly switch active mainline node).

---

## 4. Distill & Return Protocol (Pop Stack — Defending `BC-01` & `BC-06`)

When `Kxx` satisfies its investigation scope:

1. **Verify Before Closing (`BC-06`):** Do NOT close `Kxx` on passive "got it." Ask one targeted verification check matching `Kxx.target_depth` (`explain` for `L0–L1`, `predict` / source-anchor check for `L2`, minimal modification/spike for `L3`).
2. **Record Distilled Outcome:** Update `.workspace/nodes/Kxx-<slug>.md`:
   - `status: "completed"` (or `"abandoned"` if proven irrelevant — abandoned branches do not require `human_verified: true`)
   - `verified_depth: "<L0-L4>"`
   - `verification: { human_verified: true, method: "<method>", evidence: ["<concrete proof>"], verified_at: "YYYY-MM-DD" }`
   - `outcome: "<1-sentence takeaway that unblocks return_to>"`
   - Link artifacts/anchors instead of copying chat transcripts.
3. **Pop Stack & Restore Parent:**
   - Remove `Kxx` from `STATE.md: active_stack` (e.g., `["L03", "K01"]` -> `["L03"]`).
   - Set `STATE.md: current_node_id` back to `return_to` (`"L03"`).
   - Restore parent `nodes/P-*.md` `status` from `suspended` -> `active`.
4. **Log Return:** Append one `exit_branch` entry to `.workspace/TRACE.md` with exact fields: `Parent`, `Status`, `Reason`, `Outcome`, `Evidence`, `Knowledge`, `Return`.
5. **Explicit Mainline Handback:** End your reply by explicitly restating the restored parent node (`return_to`), how `Kxx`'s 1-line takeaway unblocks it, and the exact next action on `return_to`.
