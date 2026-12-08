# Domain Pack: Systems & ML Runtimes (`systems-and-ml`)

Load this optional clarity pack on top of the domain-neutral core whenever `.workspace/STATE.md` sets `domain_pack: "systems-and-ml"` OR the repository/topic involves **LLM inference engines, GPU/CUDA kernels, tensors/batching, schedulers, memory allocators/pools, OS kernels, or distributed runtimes**.

This pack keeps domain-specific clarity rules **out** of the general core (`SKILL.md` / `protocols/`) while preventing recurring micro-black-box failures observed in systems & ML code study.

---

## 1. Hardware & Runtime Root Constraint First (`BC-07`)

Before walking through helper functions or data structures in a systems/ML codebase, explicitly state the **1 governing physical or runtime constraint** that forces the design to exist:
- Examples: *"CUDA Graph freezes fixed GPU memory addresses and fixed tensor shapes at capture time"*; *"Decode computes 1 token per request, making per-step model-weight HBM bandwidth the bottleneck"*; *"Paged KV blocks map non-contiguous physical slots to logical token sequences."*
- Connect every subsequent buffer, padding value (`-1`, `0`), or fallback branch (`if is_prefill`) directly back to that root constraint.

---

## 2. Semantic-Labeled Numeric Traces & Explicit Tensor/Array Axes (`BC-07`)

Never trace multi-request or multi-step runtime state using bare unlabeled integers (`[50, 90]`, `[101, 102]`) or unnamed arrays that silently switch grouping axes:
1. **Attach Human-Readable Semantic Labels to Every ID:** Write `"泡"(101)`, `"杯"(103)`, `"茶"(104)` (or semantic token/request/block labels) instead of bare integers `101`, `103`, `104`.
2. **Name Variable + Grouping Axis on Every Array/Tensor:** Explicitly annotate whether each list/tensor groups **by batch/request** or **by time/sequence step** (e.g., `batch_sampled_token_ids [by batch: seq_A="茶"(104), seq_B="和"(207)]` vs. `seq_A.completion_token_ids [by time: t2="杯"(103), t3="茶"(104)]`).
3. **Keep Coordinates Consistent Across Examples:** When contrasting two scenarios (e.g., normal decode vs. full-pool preemption), reuse the same `block_size` scale and explicitly name the single perturbed variable.

---

## 3. Enclosing Loop, Exact Field Mutations & Storage-Tier Separation (`BC-07`, `BC-09`)

1. **Enclosing Caller Skeleton First:** Before explaining a helper (`add_request`, `prepare_decode`, `preempt`, `capture_cudagraph`), show the minimal outer execution loop (`generate() -> step() -> schedule() -> run_model() -> postprocess()`).
2. **Exact Field & Container Mutations:** Never paraphrase a method name (*"registers the request with progress zero"*). Name the exact fields and containers mutated (`seq.token_ids`, `seq.num_prompt_tokens`, `Scheduler.waiting.append(seq)`, `Block.ref_count -= 1`, `graph_vars["slot_mapping"].fill_(-1)`) anchored to `file:line`.
3. **Explicit Storage & Execution Tier Boundaries (`BC-09`):** Always separate easily conflated systems tiers:
   - **CPU host state vs. GPU device memory/cache:** e.g., `Sequence.token_ids` (durable text history in CPU RAM) != GPU KV Cache blocks (transient attention compute buffer).
   - **Allocator pool vs. OS/driver memory:** e.g., `BlockManager.deallocate()` returns `block_id` to `free_block_ids` (allowing future overwrite) != freeing GPU memory back to CUDA/OS != wiping bytes immediately.
   - **Engine request vs. Harness task vs. User session:** e.g., inference `SequenceStatus.FINISHED` != outer Agent multi-step Task finished != multi-turn Chat Session ended.
