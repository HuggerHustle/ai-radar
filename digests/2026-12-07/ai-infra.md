# AI Infrastructure Digest 2026-12-07

> Generated: 2026-12-07 02:26 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Digest, 2026-12-07

---

## 1. Ecosystem Overview

Activity across the ecosystem remains concentrated on **reliability hardening of disaggregated serving and hybrid-attention architectures**, not on headline feature launches — no project shipped a release in the last 24 hours. The dominant technical fault line is **KV-cache management under heterogeneous and quantized workloads**: slab allocation in vLLM, NUMA-placed HiCache pools in SGLang, sparse FA for quantized K/V in llama.cpp, and cross-run cache invalidation in Ollama all point the same direction. Simultaneously, a **second hardware tier is maturing** — Blackwell (SM100/SM120), Intel XPU/SYCL, AMD RDNA, Ascend NPU, and Apple MLX — with the inevitable correctness/regression tax that brings. On the commercial side, gateway concerns (LiteLLM's Rust rewrite, spend durability) and training-side quantization correctness (Unsloth's FP8/INT8 merges) are converging on the same operator pain: **observability and billing integrity under failure**.

---

## 2. Activity Comparison

| Project | Layer | Issues (active) | PRs (updated) | Releases (24h) | Notable cadence signal |
|---|---|---|---|---|---|
| **vLLM** | Serving engine | 97 | 500 | None | Highest PR churn; P/D-disaggregation + KV-connector RFCs dominate |
| **SGLang** | Serving engine | ~30 + tracker | Multiple | None | 1.0 stability tracker (#50045); 3 flaky tests flagged |
| **llama.cpp** | Local runtime | 74 | ~10 merged builds | **10 builds** (b13030–b13041) | Fastest release cadence; backend-focused |
| **Ollama** | Local runtime | ~25 | Several fix PRs same-day | None | Near real-time fixes; MLX quality issues |
| **LiteLLM** | Gateway | ~20 | 25-part Rust rewrite opening | None | Architectural inflection point |
| **Unsloth** | Fine-tuning | ~10 | ~15 PRs (danielhanchen) | None | Beta engine hold signal (#21790) |

**Takeaways:** vLLM carries ~5× the PR volume of any peer; llama.cpp is the only project shipping daily; LiteLLM is the only project contemplating a **language-level rewrite**; Unsloth is the highest PR-author-concentration (single author, ~15 PRs).

---

## 3. Model Support Race

| Model / Arch | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **Qwen4 / Qwen4-35B-A3B** | XPU TP2 monokernel (#72307) | Ascend 950 day-0 (#55298) | CUDA fusions (b13036); draft-MTP crash | Cloud request only (#20220) | MLX unsupported (#21543) |
| **GLM-5.3-Flash** | (GLM-5.3 refs) | **TPU7x cookbook** (#55862) | — | Homebrew breakage | — |
| **DeepSeek V4.1** | **ROCm mono-decode** (#72023) | Flash on B300 (#55774) | SWA prefill skip (#33578) | — | — |
| **Mamba2 / SSM** | **INT8/FP8 SSM cache** (#52962) | GDN ReplaySSM SM100 (#55046) | — | — | — |
| **Multimodal (Idefics3/SmolVLM)** | mm_device_do_normalize (#71746) | — | WeMM-Video audio (#32829) | — | — |
| **MiniCPM-V 4.5** | — | Accuracy regression (#55849) | — | — | — |
| **Nemotron / Luciole** | — | — | `nemotron_h_moe` requested | MLX forward path (#19567) | — |
| **FP8 tensor support** | Native | W4AFP8 MoE SM90 (#40538) | **Metal native F8_E4M3** (b13030) | Requested (#14156) | FP8→LoRA merge fixes |
| **Inkling-2-Mini** | — | **Pre-Hopper A100** (#53269) | — | MLX cache reuse bug | — |

**Who's ahead:** vLLM leads on **breadth of accelerator-quantized architectures** (XPU, ROCm, FP8/INT8 SSM). SGLang leads on **non-NVIDIA platform coverage** (TPU7x, Ascend 950, RDNA3/4). llama.cpp leads on **Apple Silicon native FP8**. Notably, **Qwen4 is the universal test case** — every project has an open bug or bring-up PR against it, suggesting it's the de-facto architecture stress test this cycle. Ollama is the notable laggard: Qwen4 is not hosted on its cloud, and MLX `qwen4_moe` fails to load.

---

## 4. Performance Frontier

Optimization effort is distributed but converges on five themes:

| Theme | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **KV cache** | Slab allocation for heterogeneous blocks (#71224); Gemma4 global-layer dedup — **37.5% fewer KV values** (#68778) | HiCache NUMA placement (#54342) | Sparse FA for quantized K/V (#33682/#33776); q4_0/q8_0 tile kernel (#31234) | MLX prompt-cache reuse gaps (#20209) | — |
| **Batching / determinism** | Async pre-alloc; batch-invariance 2–3× penalty on A100 (#71487) | Batch-invariant matmul extended to **SM80** (#52746) | — | — | — |
| **Quantization** | FP8_e4m3 per-tensor KV (#67560) | QSA sparse FP8 chunk-prefill (#41461) | FP8 Metal; hexagon mixed-quant MUL_MAT_NX | FP8 requested | INT8/FP8 merge correctness |
| **Distributed serving** | P/D-disaggregation (Mooncake, NixlPush); ECCpuConnector admission | MegaMoE token budgets per SP rank (#52807) | — | — | FSDP2 chunked `lm_head` (#21936) |
| **Kernels** | Fused q/k-norm+RoPE (nondeterminism source) | GDN tcgen05 kernel (43.9 µs/layer → target) | CUDA im2col, SIGMOID→SCALE→DSV4_HC_POST fusion; **HIP DPP wave reductions** | — | cuDNN attention re-enable on H100 (#21937); Ulysses NCCL guard (#21924) |

**Frontier signal:** **Quantized-KV serving** is the single highest-leverage open workstream — three projects have active PRs there, and it gates long-context memory economics. **Determinism** is the emerging second axis: both vLLM and SGLang are extending batch-invariant paths to A100/SM80, aimed squarely at RL rollout reproducibility.

---

## 5. Layer Positioning

```
┌─────────────────────────────────────────────────────────────────┐
│  GATEWAY / CONTROL PLANE                                        │
│  LiteLLM — routing, budget, guardrails, MCP bridging,           │
│  multi-provider abstraction. Now attempting Rust rewrite.       │
├─────────────────────────────────────────────────────────────────┤
│  SERVING ENGINE (datacenter, multi-GPU, disaggregated)          │
│  vLLM (breadth, P/D-disagg)  │  SGLang (stability, non-NV)      │
├─────────────────────────────────────────────────────────────────┤
│  LOCAL RUNTIME (single-node, edge, desktop)                     │
│  llama.cpp (ggml, daily builds)  │  Ollama (wraps llama.cpp,MLX)│
├─────────────────────────────────────────────────────────────────┤
│  TRAINING / FINE-TUNING                                         │
│  Unsloth — LoRA, FSDP2, quantized-base merging, Studio agent UX │
└─────────────────────────────────────────────────────────────────┘
```

- **vLLM vs SGLang** is a genuine architectural fork: vLLM optimizes for **feature velocity and disaggregation primitives**; SGLang is deliberately slowing for **1.0 stability, explicit-over-silent config, and non-NVIDIA breadth**. Decisions here are now about governance philosophy, not raw capability.
- **llama.cpp vs Ollama** is upstream/downstream: Ollama wraps llama.cpp (and MLX) and inherits its regressions — e.g. the Qwen3.8 perf regression (#21835) and Strix Halo Vulkan crash (#33827) both propagate upward.
- **LiteLLM is uniquely exposed to language migration risk** — the 25-part Rust rewrite is the largest single architectural bet in this digest.
- **Unsloth is the only training-layer project here**, and its Studio product is quietly becoming an **agent host**, not just a fine-tuning tool.

---

## 6. Trend Signals

**For agent & application developers:**

1. **Hybrid-attention KV management is the new correctness frontier.** Gemma4 `attention_k_eq_v` dedup (vLLM), hybrid-SWA radix livelock (SGLang #41579), Mamba state-page inflation (vLLM slab allocation) — all are hybrid-architecture-specific. If you serve hybrid models, **validate KV cache behavior under concurrency**, not just throughput.

2. **P/D-disaggregation is entering standardization churn.** vLLM's MooncakeConnector RFC (#60523) and NixlPushMode inventory (#48633) signal API churn is coming. Orchestrators (llm-d, Dynamo) should pin connector interfaces and plan migration windows.

3. **Billing and spend integrity is a live production risk.** LiteLLM's two open spend-buffer durability bugs (restart-window and DB-failure-window undercounts) mean **chargebacks can silently drift**. Move to Postgres/Redis-backed ledgers.

4. **Silent data loss is pervasive in multimodal paths.** SGLang drops audio parts with HTTP 200 (#55761); llama.cpp leaks `conversation_id` into MCP tool arguments (#33818); Ollama's Web Search can dump megabyte payloads (#20225). **Validate at the gateway boundary — you cannot trust the engine to reject what it can't parse.**

5. **Determinism vs throughput is now an explicit trade-off.** vLLM's A100 batch-invariance 2–3× penalty (#71487) and SGLang's SM80 batch-invariant matmul (#52746) together say: **RL/eval fleets on A100 must budget 2–3× decode cost for reproducibility.**

6. **Non-NVIDIA is no longer a footnote.** Ascend 950, TPU7x, Intel XPU/Battlemage, AMD RDNA3/4, Snapdragon NPU, and Apple MLX all have active bring-up in this digest. **Portability is becoming a procurement criterion**, and homogeneity assumptions are increasingly costly.

7. **Agent hostification is spreading.** Unsloth's per-project skills/tools (#21841), file-backed instructions (#21827), and MCP directory (#21932) mirror LiteLLM's MCP guardrail expansion — both projects are racing to own the **agent runtime surface**, not just the model-serving surface.

**What to watch next 7 days:** whether vLLM lands the `VLLM_MAX_STOP_STRINGS` change (application-visible tightening), whether llama.cpp bisects the 0.9.0→1.0.0 7900 XTX regression (#33883), and whether LiteLLM's Rust rewrite opens for merge given its 25-part dependency chain.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-07

## 1. Today's Highlights

No releases landed in the last 24h, but issue/PR activity remains high (97 issues, 500 PRs updated). The dominant themes are **P/D-disaggregation and KV-connector reliability** (MooncakeConnector RFC, NixlPushMode roadmap, async pre-allocation in the scheduler) and a cluster of **correctness/perf regressions on newer hardware** (DGX Spark/GB10 memory exhaustion, SM120 MoE fragmentation, A100 batch-invariance collapse). On the perf side, work continues on **slab-based KV cache allocation** for heterogeneous block sizes and **ROCm DeepSeek V4.1 mono-decode** improvements.

---

## 2. Releases & Breaking Changes

No new releases in the last 24h. One notable **behavior tightening** (not yet merged):

- **Default stop-string limit raised 4 → 8** — PR [#71380](https://github.com/vllm-project/vllm/pull/71380) proposes raising `VLLM_MAX_STOP_STRINGS` from 4 to 8 after security hardening (#54721) accidentally tightened an input bound beyond intent. Applications passing >4 stop strings should track this; applications still relying on the old, unbounded behavior should explicitly set the env var.

---

## 3. New Model & Hardware Support

- **Qwen4 on Intel XPU** — PR [#72307](https://github.com/vllm-project/vllm/pull/72307) enables TP2 monokernel decode on dual Intel Battlemage GPUs (fused attention + hyper-connections + MoE per rank), including pinned BF16 PLE shards.
- **Idefics3 / SmolVLM multimodal** — PR [#71746](https://github.com/vllm-project/vllm/pull/71746) adds `mm_device_do_normalize` support, moving pixel normalization onto the accelerator instead of CPU.
- **Mamba2 with INT8/FP8 SSM cache** — PR [#52962](https://github.com/vllm-project/vllm/pull/52962) adds `int8`/`fp8` to `--mamba-ssm-cache-dtype` for FlashInfer ReplaySSM decode (Triton prefill).
- **Terratorch pooling models on V2 engine** — PR [#56805](https://github.com/vllm-project/vllm/pull/56805) (closed) extends Prithvi/TerraMind support to the V2 runner.
- **JetSpec++ speculative draft** — PR [#72086](https://github.com/vllm-project/vllm/pull/72086) adds experimental support integrated with vLLM verification (Qwen3.8-27B, BF16/FP8 targets).

---

## 4. Performance & Optimization

- **Slab-based KV cache allocation** — PR [#71224](https://github.com/vllm-project/vllm/pull/71224) allows KV cache groups to have differently sized blocks, eliminating the current practice of inflating attention block size to match Mamba state pages. This directly addresses the partial-block prefix-caching RFC ([#69082](https://github.com/vllm-project/vllm/issues/69082)) and heterogeneous block-size pressure in hybrid models.
- **ROCm DeepSeek V4.1 mono-decode** — PR [#72023](https://github.com/vllm-project/vllm/pull/72023) rebases onto per-tensor fp8_e4m3 KV (#67560) and adds merged K2+K1, DSpark draft fusions, step glue, and a fused LM head for faster mono decode on AMD.
- **Gemma 4 global-layer KV dedup** — RFC [#68778](https://github.com/vllm-project/vllm/issues/68778) proposes storing one KV row per head/token when `attention_k_eq_v` holds: **37.5% fewer global KV values**, read via overlapping views by the stock attention kernel.
- **ECCpuConnector admission control** — PR [#71936](https://github.com/vllm-project/vllm/pull/71936) introduces request-level capacity admission to bound CPU cache thrash under concurrent multimodal workloads.
- **Async CPU tier pre-fault** — RFC [#66570](https://github.com/vllm-project/vllm/issues/66570) targets the ~117s pre-fault + 12s pinning startup cost observed with a 280 GiB tier per rank on GLM-5.3/16×H100.
- **MFU weight-byte reporting** — PR [#65143](https://github.com/vllm-project/vllm/pull/65143) lets out-of-tree quantization configs report their own weight byte size, fixing MFU/MBU estimation gaps.

---

## 5. Stability & Regressions

Ranked by severity:

1. **SM120 fused-MoE illegal memory access** — [#72074](https://github.com/vllm-project/vllm/issues/72074): Qwen4-35B-A3B NVFP4 TP2 on 2×RTX 5060 Ti (sm_120) crashes in `qsa_select_paged_decode` during decode warmup. No fix PR yet. Related consolidation RFC: [#71480](https://github.com/vllm-project/vllm/issues/71480).
2. **DGX Spark (GB10) OOM despite free memory** — [#56824](https://github.com/vllm-project/vllm/issues/56824): engine startup collapses host memory on unified-memory GB10, `NV_ERR_NO_MEMORY` with ~22 GiB MemAvailable. Also see the startup memory-profiling assertion conflict in [#56830](https://github.com/vllm-project/vllm/issues/56830).
3. **Long-prefill decode starvation on 2×GB10** — [#62574](https://github.com/vllm-project/vllm/issues/62574): 100k-token prefill repeatedly starves concurrent short requests even with P/D interleaving; documented 4×98k-prefill OOM boundary.
4. **Greedy output non-determinism across restarts** — [#58899](https://github.com/vllm-project/vllm/issues/58899): even with `VLLM_BATCH_INVARIANT=1`, the q/k-norm+RoPE fused kernel picks its reduction config by timing, changing greedy tokens between restarts. Also **A100 batch-invariance 2–3× decode slowdown** ([#71487](https://github.com/vllm-project/vllm/issues/71487)) due to missing tuned matmul config for SM 8.0.
5. **Qwen3.5 MTP crash under CUDA MPS** — [#69047](https://github.com/vllm-project/vllm/issues/69047): illegal memory access when two engines share an H200 with MPS (method=mtp, k=3, v0.33.0).
6. **TP worker wedge in GDN `layer_norm_fwd`** — [#65387](https://github.com/vllm-project/vllm/issues/65387): permanent hang with idle GPUs on Qwen3.5 + MTP, v0.29.0.
7. **DFlash spec-decode block_size mismatch** — [#72100](https://github.com/vllm-project/vllm/issues/72100) (withdrawn by reporter, but the underlying `num_speculative_tokens < block_size` corruption risk was confirmed before withdrawal).
8. **KV load policy correctness** — [#49250](https://github.com/vllm-project/vllm/issues/49250): `kv_load_failure_policy="recompute"` returns wrong output on synchronous connector rejection (V2 runner).
9. **Stale weight-checker verdicts** — [#71443](https://github.com/vllm-project/vllm/issues/71443): `/weight_checker` verdicts lack candidate/update identity, so a stale `match=true` can be applied after new weights are installed.
10. **LoRA empty-list crash** — PR [#71759](https://github.com/vllm-project/vllm/pull/71759) fixes unhandled `StopIteration` in `_create_merged_loras_inplace` for empty LoRA sets.

---

## 6. What This Means for Application Developers

- **Don't run production on sm_120 (RTX 50-series) yet** if you depend on fused MoE or NVFP4 — multiple open corruption/crash reports, and the backend matrix is still fragmented pending [#71480](https://github.com/vllm-project/vllm/issues/71480).
- **Batch invariance is not yet a free lunch.** If you need bit-reproducible greedy outputs for RL rollouts or evals, be aware of the A100 2–3× decode penalty and the RoPE/kernel-config nondeterminism ([#58899](https://github.com/vllm-project/vllm/issues/58899)). The `zero-mismatch-rl` recipe pointer in PR [#66550](https://github.com/vllm-project/vllm/pull/66550) is the practical starting point.
- **Agent gateway operators** should watch PR [#65424](https://github.com/vllm-project/vllm/issues/65424) (in-flight request dedup for chat completions) — this addresses the common retry-after-timeout duplicate generation pattern.
- **RL trainers** should track the fault-tolerance lifecycle RFC ([#69590](https://github.com/vllm-project/vllm/issues/69590)) and the frontend rollout-output cost tracking ([#57479](https://github.com/vllm-project/vllm/issues/57479)); both target the read-back overhead of token ids + top-k logprobs that dominates rollout-facing cost.
- **P/D-disaggregation users on non-CUDA platforms** (Ascend, etc.) will see the most impact from the MooncakeConnector RFC ([#60523](https://github.com/vllm-project/vllm/issues/60523)) and the NixlPushMode reliability inventory ([#48633](https://github.com/vllm-project/vllm/issues/48633)) — plan for connector API churn if you're behind an orchestration layer like llm-d or Dynamo.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-07

## 1. Today's Highlights
The SGLang 1.0 release tracker (#50045) continues to drive the project toward a stability-focused milestone, with maintainers hardening existing functionality and replacing silent config changes with explicit errors. CI health remains a concern: the tracking issue (#17050) reports 3 flaky tests as of today, while a long tail of GLM-5.3-Flash and Qwen-family bugs are being triaged and closed as inactive. On the performance side, several PRs landed or advanced targeting MoE kernels, HiCache NUMA placement, and tokenizer process CPU usage.

## 2. Releases & Breaking Changes
- No new releases in the last 24h.
- **SGLang 1.0 upgrade path (roadmap)** — #50045: 1.0 is positioned as a stability release; upgrading from 0.5.x may require changes. Silent configuration changes will be replaced by errors that name the offending setting, and a 1.x compatibility policy is being defined. Developers pinning to 0.5.x should review the upgrade notes before moving. [link](https://github.com/sgl-project/sglang/issues/50045)

## 3. New Model & Hardware Support
- **Qwen4-35B-A3B on Ascend 950 (arch35)** — #55298: Day-0 bring-up roadmap for FP8 block-quantized and BF16 variants (MTP and non-MTP) on NPU. [link](https://github.com/sgl-project/sglang/issues/55298)
- **GLM-5.3-Flash on TPU7x** — #55862: Cookbook recipe added for the Agentic Long-Context deployment, sourced from SemiAnalysis InferenceX. [link](https://github.com/sgl-project/sglang/pull/55862)
- **Inkling-2-Mini on pre-Hopper (A100/SM80)** — #53269: Work to enable the model on A100 by removing Hopper/Blackwell-only CUTE kernels, PDL launches, and FA4 assertions. [link](https://github.com/sgl-project/sglang/pull/53269)
- **AMD RDNA3/RDNA4 (gfx1100/gfx1201)** — #46900: CI and upstreaming plan for running SGLang on consumer Radeon hardware. [link](https://github.com/sgl-project/sglang/issues/46900)
- **W4AFP8 MoE on SM90** — #40538: FlashInfer CUTLASS MoE path for W4AFP8 checkpoints. [link](https://github.com/sgl-project/sglang/pull/40538)

## 4. Performance & Optimization
- **Tokenizer process CPU usage** — #55774: Capping torch intra-op threads in the tokenizer process cuts CPU from 8.7–8.8 cores to 1.6 cores for Qwen3-VL-4B on H200, and from 10.2–10.5 to 0.9 cores for DeepSeek-V4.1 Flash on B300, with TTFT/throughput unchanged or slightly improved. [link](https://github.com/sgl-project/sglang/pull/55774)
- **GDN ReplaySSM verify on SM100** — #55046: New tcgen05 kernel targeting the 43.9 µs/layer Triton cost on GB300 at batch 64 for Qwen3.8-Flash-Next. [link](https://github.com/sgl-project/sglang/pull/55046)
- **Marlin MoE memory** — #55861: Defers `intermediate_cache2` allocation and runs relu2/silu in place for non-gated activations, avoiding duplicate buffers. [link](https://github.com/sgl-project/sglang/pull/55861)
- **HiCache host pool NUMA placement** — #54342: Places pinned HiCache host pools on the GPU's NUMA node, addressing cases where process binding is skipped. [link](https://github.com/sgl-project/sglang/pull/54342)
- **Batch-invariant matmul on SM80** — #52746: Extends segmented split-K bf16 matmul to NVIDIA SM80 for `--enable-deterministic-inference`. [link](https://github.com/sgl-project/sglang/pull/52746)
- **QSA sparse chunk-prefill FP8 pipeline** — #41461: Defers FP8 KV widening to the Triton dot boundary for Qwen3.8-Flash-Next-FP8. [link](https://github.com/sgl-project/sglang/pull/41461)
- **MegaMoE token budgets** — #52807: Sizes token budgets per SP-MoE rank under attention data parallelism. [link](https://github.com/sgl-project/sglang/pull/52807)

## 5. Stability & Regressions
Ranked by severity:

1. **Qwen3-VL concurrent large-image OOM kills server** — #55738 (OPEN): Concurrent large images are encoded in a single ViT forward, OOMing the scheduler and terminating the server. No fix PR referenced. [link](https://github.com/sgl-project/sglang/issues/55738)
2. **Hybrid-SWA + radix cache admission livelock** — #41579 (CLOSED, inactive): With a tight SWA pool, the scheduler can stop admitting requests indefinitely (1 waiting, 0 running, GPU idle). Reproduced on MiMo-V2.6-Flash. [link](https://github.com/sgl-project/sglang/issues/41579)
3. **DP scheduler rank permanently stalls after near-KV-capacity cancellation** — #39271 (CLOSED, inactive): A cancelled near-capacity request can wedge a DP rank. [link](https://github.com/sgl-project/sglang/issues/39271)
4. **Qwen4 `--mamba-ssm-dtype bfloat16` silently switches GDN prefill backend** — #55769 (OPEN): On SM90, FlashInfer is silently swapped for Triton with no log line — a diagnosability regression. [link](https://github.com/sgl-project/sglang/issues/55769)
5. **`tool_choice="required"` drops legacy `definitions`** — #55707 (OPEN): Draft-07 style tools using `#/definitions/...` refs fail grammar compilation. [link](https://github.com/sgl-project/sglang/issues/55707)
6. **Audio parts silently dropped for non-audio models** — #55761 (OPEN): Returns HTTP 200 with no audio features — silent data loss for multimodal clients. [link](https://github.com/sgl-project/sglang/issues/55761)
7. **GLM-5.3-Flash MoE weight-load crash under `flashinfer_trtllm`** — #36711 (CLOSED): IndexError in `logical_to_all_physical` when shared-expert fusion is disabled. [link](https://github.com/sgl-project/sglang/issues/36711)
8. **Kimi-K3 TP16 decode hang on 4×4 GB200** — #39568 (CLOSED): Cookbook image hangs in the first decode step. [link](https://github.com/sgl-project/sglang/issues/39568)
9. **NPU import breakage in `fused_a_gemm`** — #55860 (OPEN): `get_device_sm()` returns `None` on NPU, raising `TypeError` at `fp8` import. Fix PR open. [link](https://github.com/sgl-project/sglang/pull/55860)
10. **MiniCPM-V 4.5 accuracy regression** — #55849 (OPEN): Resampler 2D pos_embed swap and chat template `enable_thinking` handling cause ~7.8 pp MMMU and ~11.1 pp olmOCR drops vs HF/vLLM. Fix PR open. [link](https://github.com/sgl-project/sglang/pull/55849)
11. **Inline base64 media rejects line-wrapped/unpadded payloads** — #55783 (OPEN): 400 errors for gateway-forwarded `data:` URLs. Fix PR open. [link](https://github.com/sgl-project/sglang/pull/55783)

## 6. What This Means for Application Developers
- **Plan for 1.0 migration now.** If you pin to 0.5.x, review #50045's upgrade notes; silent config fallbacks are being converted to hard errors, which will surface latent misconfigurations in production.
- **Multimodal serving needs guardrails.** Two open bugs (#55738, #55761) show that large concurrent images can crash the server and unsupported audio parts are silently discarded with a 200 — validate inputs at your gateway and monitor for OOM.
- **Tool-calling with legacy JSON Schema is fragile.** If your tools use draft-07 `#/definitions/...` refs, `tool_choice="required"` will fail grammar compilation (#55707). Normalize schemas to `$defs` upstream.
- **Deterministic inference is broadening.** #52746 extends batch-invariant matmul to SM80, useful for reproducible evals and RL rollouts on A100 fleets.
- **Tokenizer CPU is no longer a bottleneck.** #55774 makes high-concurrency multimodal deployments much cheaper on host CPU — relevant if you co-locate many tokenizer processes on shared nodes.
- **Watch the Rust API stack.** #51333 tracks post-merge fixes for the 15-PR Rust API stack (#49734–#49748); if you build custom gateways, expect API surface refinements.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-07

## 1. Today's Highlights

The project landed ten builds (b13030–b13041) in 24 hours, dominated by backend work: native FP8 (F8_E4M3) support in Metal, a first step toward Intel XMX acceleration in SYCL, and multiple CUDA kernel optimizations for the qwen4exp architecture. On the server side, two quick merges fixed multimodal template handling and added Anthropic-style named tool calling. Meanwhile, 74 issues were active, with concentrated reports of Vulkan/coopmat crashes on Strix Halo and correctness problems in quantized K/V paths.

## 2. Releases & Breaking Changes

No breaking API or config changes today. Notable builds:

- **b13041** — `server`: fix for templates dropping the media marker ([#33933](https://github.com/ggml-org/llama.cpp/pull/33933)). Directly addresses the class of bug reported in [#27249](https://github.com/ggml-org/llama.cpp/issues/27249), where the randomized media marker leaked via `/props` and made quoting conversations un-tokenizable.
- **b13040** — `server`: add named tool support for Anthropic ([#33931](https://github.com/ggml-org/llama.cpp/pull/33931)). Bridges the Anthropic↔OAI conversion path with #31564-style named tools; pairs with #31922's `tool_choice: none` handling.
- **b13039** — `sycl`: XMX enablement 1/4, XMX compat layer ([#32728](https://github.com/ggml-org/llama.cpp/pull/32728)). First in a four-PR series; expect follow-ups before Intel XMX provides end-to-end gains.

## 3. New Model & Hardware Support

- **Metal: native F8_E4M3** ([b13030](https://github.com/ggml-org/llama.cpp/releases), [#33533](https://github.com/ggml-org/llama.cpp/pull/33533)) — dequantization plus kernels for `MUL_MAT`, `MUL_MAT_ID`, `GET_ROWS`, `CPY`, `ADD`, and `FLASH_ATTN_EXT`. Unaligned-k matmuls fall back to mat-vec. Removes the need to convert FP8 checkpoints on Apple Silicon.
- **RISC-V: RVV dot products for F16 and F8_E4M3** ([#33440](https://github.com/ggml-org/llama.cpp/pull/33440), open) — fills paths that currently fall back to scalar loops or chunked conversion after #31854.
- **ggml-freetpu backend** ([#33715](https://github.com/ggml-org/llama.cpp/pull/33715), open) — initial F32 `MUL_MAT`-only external accelerator backend; quants and `MUL_MAT_ID` to follow.
- **mtmd: WeMM-Video audio encoder** ([#32829](https://github.com/ggml-org/llama.cpp/pull/32829), open) — arch `wemm_audio`; official GGUFs ship the weights but there is currently no loader.
- **hexagon: mixed quant types in fused `MUL_MAT_NX`** ([b13032](https://github.com/ggml-org/llama.cpp/releases)).
- **Vulkan: `LIGHTNING_INDEXER` on fp16-less devices** ([#33937](https://github.com/ggml-org/llama.cpp/pull/33937), open) — f32 tile variant for e.g. Polaris/GCN4 with RADV.
- **`nemotron_h_moe`** tensor support requested ([#30798](https://github.com/ggml-org/llama.cpp/issues/30798), open, no PR).

## 4. Performance & Optimization

**Landed:**
- **CUDA im2col speedup when IC·KH·KW is small** ([b13037](https://github.com/ggml-org/llama.cpp/releases), [#33791](https://github.com/ggml-org/llama.cpp/pull/33791)).
- **CUDA: fused 3-op SIGMOID→SCALE→DSV4_HC_POST for qwen4exp** ([b13036](https://github.com/ggml-org/llama.cpp/releases), [#33707](https://github.com/ggml-org/llama.cpp/pull/33707)).
- **HIP: DPP path for `warp_prefix_inclusive_sum`** ([b13035](https://github.com/ggml-org/llama.cpp/releases), [#32867](https://github.com/ggml-org/llama.cpp/pull/32867)) — RDNA/GCN wave-level primitive instead of shared-memory reduction.

**In review / open:**
- **CUDA sparse FA decode for a q8_0 K/V cache** ([#33682](https://github.com/ggml-org/llama.cpp/pull/33682)) and **sparse FA for quantized K/V generally** ([#33776](https://github.com/ggml-org/llama.cpp/issues/33776)) — qwen4exp QSA layers currently run the dense path with a q4_0 cache. This is the highest-leverage qwen4exp optimization in flight.
- **CUDA tile kernel reading q4_0/q8_0 K/V as stored** ([#31234](https://github.com/ggml-org/llama.cpp/pull/31234)).
- **Radix-select TOP_K in the CUB fallback for wide rows** ([#28671](https://github.com/ggml-org/llama.cpp/pull/28671), merged today) — replaces segmented radix sort of full rows in the QSA indexer on CCCL < 3.2.
- **SYCL multi-token MoE MMVQ (`ne12 ≤ 8`)** ([#33903](https://github.com/ggml-org/llama.cpp/pull/33903), open). Today, speculative/MTP verification batches fall back to `grouped_dequant_gemm`; this is a meaningful draft-mode win if it lands.
- **Reusing the large prefill scratch as an MoE decode cache** ([#33473](https://github.com/ggml-org/llama.cpp/pull/33473), open) — targets the `-cmoe`/`-ncmoe` regime where a large `-ub` (≈3.8 GB at `-ub 8192` for Qwen3.8) otherwise wastes VRAM during decode.
- **Vulkan: re-fuse qwen4exp SIGMOID→SCALE→hc_post** ([#33710](https://github.com/ggml-org/llama.cpp/pull/33710), open) — restores the fusion lost after #31028; fixes [#33711](https://github.com/ggml-org/llama.cpp/issues/33711).
- **DeepSeek 4.1: skip post-layer-20 SWA-window tokens in prefill** ([#33578](https://github.com/ggml-org/llama.cpp/pull/33578), open).
- **HIP: propagate `only_lane0_is_used` to block reduce, native wave64** ([#33926](https://github.com/ggml-org/llama.cpp/pull/33926), open).

**Regression watch:** [#33883](https://github.com/ggml-org/llama.cpp/issues/33883) reports 0.9.0 → 1.0.0 halving throughput on Qwen3.8-27B with a 7900 XTX (55→20 tok/s decode, 800→300 tok/s prefill), reproduced on both ROCm and Vulkan. This is a release-over-release regression, not a per-commit one — worth bisecting before the next point release.

## 5. Stability & Regressions

Ranked roughly by severity and reproducibility:

1. **Vulkan gfx1151 (Strix Halo) `0xC0000409` on multi-token decode steps** ([#33827](https://github.com/ggml-org/llama.cpp/issues/33827), closed, with repro + tracing patch). `Qwen4-35B-A3B` hits a silent `__fastfail` whenever a decode step has >1 token; `GGML_VK_DISABLE_COOPMAT=1` is a workaround. Highest-impact new report.
2. **CUDA illegal memory access with draft-MTP depth ≥ 2 on Qwen4-35B-A3B** ([#33673](https://github.com/ggml-org/llama.cpp/issues/33673), open). Replay path; affects speculative decoding on qwen4exp specifically. No fix PR linked.
3. **`conversation_id` and internal fields leaking into MCP tool-call arguments** ([#33818](https://github.com/ggml-org/llama.cpp/issues/33818), open). Breaks any MCP server with a strict schema; related to [#33746](https://github.com/ggml-org/llama.cpp/issues/33746) (`list_commands: unknown argument 'conversation_id'`). Application-facing correctness bug.
4. **Vulkan/Qwen4 empty output after ~23k-token prompt on Intel iGPU** ([#33763](https://github.com/ggml-org/llama.cpp/issues/33763), closed). Reported as "every later request returns empty or `((( (` until restart" — slot corruption after long prefill.
5. **Flash attention garbage at long context on gfx1201/RDNA4, head_dim 256** ([#30884](https://github.com/ggml-org/llama.cpp/issues/30884), open, 6 comments). Immediate high-confidence EOS on first token; corruption in prefill.
6. **RAM-backed prompt cache cross-restores unrelated conversations under concurrent load** ([#27148](https://github.com/ggml-org/llama.cpp/issues/27148), open). With `--cache-ram`/`--cache-idle-slots` enabled by default, this is a data-leakage class of bug, not just a correctness glitch.
7. **SYCL `LIGHTNING_INDEXER` NaN/inf for q4_0/q4_1/q5_1 K** ([#33634](https://github.com/ggml-org/llama.cpp/issues/33634), open). Reproduced in two identical oneAPI image builds; fix proposed in [#33906](https://github.com/ggml-org/llama.cpp/pull/33906) (`sycl-id-queries-range` → `size_t`) and [#33585](https://github.com/ggml-org/llama.cpp/pull/33585) (signed Q8 on HIP).
8. **ngram-mod slot collisions without key check** ([#33542](https://github.com/ggml-org/llama.cpp/issues/33542), open). Silent draft-token corruption; `hash % size` with no key validation.
9. **MSVC build fix for test-mtmd-model** ([b13034](https://github.com/ggml-org/llama.cpp/releases), [#33811](https://github.com/ggml-org/llama.cpp/pull/33811)).
10. **Qwen4-35B-A3B silent crash on Windows with long Chinese prompts** ([#33789](https://github.com/ggml-org/llama.cpp/issues/33789), open, CUDA 12.4 builds).
11. **`tool_choice: required` / `response_format` 400s with `add_space_prefix: true`** ([#33018](https://github.com/ggml-org/llama.cpp/issues/33018), open, +20 👍). Schema-constrained generation unusable for affected models; highest-upvoted open issue today.
12. **`conversation_id` leak** and **speclogprob 0.0** ([#27972](https://github.com/ggml-org/llama.cpp/issues/27972)) remain open from prior weeks.

## 6. What This Means for Application Developers

- **Anthropic-compatible agents:** b13040 makes named tool calling work through the Anthropic→OAI conversion. If you route Claude-style tool definitions into llama-server, rebuild.
- **Multimodal templates:** b13041 addresses a media-marker handling class of bug. If you run `--mmproj` servers and see 400 "Failed to tokenize prompt" after quoting a prior exchange, upgrade.
- **MCP integrations:** if your MCP servers enforce strict JSON schemas, be aware of [#33818](https://github.com/ggml-org/llama.cpp/issues/33818) — internal fields (`conversation_id`) can appear in tool arguments. Mitigation: relax schema validation, or pin a build before the regression and monitor the issue.
- **Speculative decoding:** on qwen4exp + CUDA, keep draft-MTP depth at 1 until [#33673](https://github.com/ggml-org/llama.cpp/issues/33673) is resolved; on SYCL, watch [#33903](https://github.com/ggml-org/llama.cpp/pull/33903), which will make verification batches (2–8 tokens) far cheaper once merged.
- **AMD Strix Halo / gfx1151:** if you serve Qwen4-35B-A3B on Vulkan, set `GGML_VK_DISABLE_COOPMAT=1` as a stopgap ([#33827](https://github.com/ggml-org/llama.cpp/issues/33827)), and expect a fusion fix via [#33710](https://github.com/ggml-org/llama.cpp/pull/33710) in the next few days.
- **Concurrent multi-tenant serving:** the prompt-cache cross-talk in [#27148](https://github.com/ggml-org/llama.cpp/issues/27148) is a confidentiality issue, not just correctness. If you run untrusted users against one server, consider disabling `--cache-ram`/`--cache-idle-slots` until patched.
- **Self-hosted quantized-K/V workloads:** the pair of PRs [#31234](https://github.com/ggml-org/llama.cpp/pull/31234) (tile kernel) and [#33682](https://github.com/ggml-org/llama.cpp/pull/33682) (sparse decode) will be the meaningful memory/latency wins for long-context serving; both are still open, so do not benchmark against them yet.
- **Throughput regression before upgrading:** if you are on 0.9.0 with a 7900 XTX on Qwen3.8-27B, hold off on 1.0.0 and follow [#33883](https://github.com/ggml-org/llama.cpp/issues/33883) — the reported loss is roughly 2–3× in both prefill and decode.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-07

## 1. Today's Highlights

No releases landed in the last 24h, but the tracker is unusually active with **MLX runner quality issues** (whitespace blowups, prompt-cache reuse, panics) and **new fix PRs arriving in near real-time** — notably grammar bounding ([#20235](https://github.com/ollama/ollama/pull/20235)), Qwen4 thinking-tag recovery ([#20231](https://github.com/ollama/ollama/pull/20231)), and `id_slot` forwarding for parallel inference ([#20228](https://github.com/ollama/ollama/pull/20228)). A **cold-load regression on 0.40.21** ([#20219](https://github.com/ollama/ollama/issues/20219)) is the item to watch if you're on DGX Spark or large MoE models.

## 2. Releases & Breaking Changes

No releases in the last 24h. Two config-level notes worth tracking:

- **Context-length precedence clarified** — server default → `OLLAMA_CONTEXT_LENGTH` → Modelfile `num_ctx` → API request options. The loaded value is not surfaced anywhere, which is causing silent deviations in production ([#18229](https://github.com/ollama/ollama/issues/18229)).
- **Homebrew macOS install now MLX-only** — `brew install ollama` since 4.19 only runs MLX models; non-MLX models (GLM 4.7 Flash, Translategemma) fail. The DMG build is unaffected ([#20232](https://github.com/ollama/ollama/issues/20232)).

## 3. New Model & Hardware Support

- **FP8 (F8_E4M3) tensor type request** for text models — motivated by MoE releases like `Qwen/Qwen3-Coder-Next-FP8` that ship FP8 for precision at lower memory ([#14156](https://github.com/ollama/ollama/issues/14156)).
- **Sharded GGUF pulls from Hugging Face** — currently every multi-part tag fails manifest validation before transfer; PR open to support split GGUF ([#17743](https://github.com/ollama/ollama/pull/17743)).
- **Dense Nemotron + Luciole tokenization in MLX runner** — `NemotronForCausalLM` unregistered; PR adds forward path plus Split/Metaspace tokenizer pipeline ([#19567](https://github.com/ollama/ollama/pull/19567)).
- **Qwen4 on Ollama Cloud** requested — no Qwen models currently hosted since `qwen3.5:397b` retired 2026-09-25 ([#20220](https://github.com/ollama/ollama/issues/20220)).

## 4. Performance & Optimization

- **Vulkan RDNA1 (RX 5700 XT) prompt processing 13× slower than upstream llama.cpp** — 40 t/s vs ~540 t/s; generation ~17% slower ([#19747](https://github.com/ollama/ollama/issues/19747)).
- **Cold-load regression on 0.40.21** — `qwen3.5:122b-a10b` (81.4 GB GGUF, 50/50 GPU split) went from ~20–29s to ~50–51s vs 0.40.19 on DGX Spark; direct-IO loader suspected ([#20219](https://github.com/ollama/ollama/issues/20219)).
- **MLX JSON grammar emits unbounded whitespace** — thousands of newline/space tokens before content, ~50s per call; xgrammar rule lacks `max_whitespace_cnt`. Fix PR bounds whitespace ([#20234](https://github.com/ollama/ollama/issues/20234) / [#20235](https://github.com/ollama/ollama/pull/20235)).
- **`OLLAMA_NUM_PARALLEL>1` forces full prompt re-processing** — conversations migrate between slots, so hybrid/SWA models re-read 39–50k tokens at ~250 t/s (2.5–4 min). PR forwards `id_slot` to llama-server ([#20227](https://github.com/ollama/ollama/issues/20227) / [#20228](https://github.com/ollama/ollama/pull/20228)).
- **MLX hybrid prompt-cache reuse** — `inkling-2-mini` and `qwen3.8:27b` re-read up to 8k tokens per follow-up turn ([#20209](https://github.com/ollama/ollama/issues/20209), [#19952](https://github.com/ollama/ollama/issues/19952)).
- **`OLLAMA_GPU_OVERHEAD` ignored by llama-server fit target** — merged fix includes overhead MiB plus projector pad ([#18680](https://github.com/ollama/ollama/pull/18680), fixes [#18679](https://github.com/ollama/ollama/issues/18679)).

## 5. Stability & Regressions

Ranked by severity:

1. **MLX runner panic under long agentic sessions** — `[metal::malloc] Resource limit (499000) exceeded` with `qwen4:35b-a3b-nvfp4`, HTTP 500 ([#20216](https://github.com/ollama/ollama/issues/20216)). No fix PR yet.
2. **`llama3.3` OOM on second run** — first run succeeds; subsequent run fails with "model requires more system memory (39.4 GiB) than available (30.0 GiB)" ([#13556](https://github.com/ollama/ollama/issues/13556)). Likely memory not released between runs.
3. **MLX `inkling-2-mini` kernel panic** on M2 Pro/macOS 26.1 — cannot load `custom_kernel_relative_attention_bf16_probabilities` ([#19900](https://github.com/ollama/ollama/issues/19900)).
4. **Qwen4 normal-EOS without `` returns entire response as thinking** — empty answer content despite valid raw output. **Fix PR open** ([#20230](https://github.com/ollama/ollama/issues/20230) / [#20231](https://github.com/ollama/ollama/pull/20231)).
5. **Qwen3.5 4B thinking-only responses** in long conversations on 0.40.2 with `num_ctx:65536` ([#18916](https://github.com/ollama/ollama/issues/18916)).
6. **Structured output corruption** — nullable string field filled with JSON punctuation (`"} , "`) at temp 0 with `gemma4:e4b` ([#20223](https://github.com/ollama/ollama/issues/20223), closed).
7. **macOS Desktop Web Search exceeds context** — 1,000,046-byte result dumped into `/api/chat`, HTTP 400 on `qwen3.8:27B`. **Fix PR open** ([#20225](https://github.com/ollama/ollama/issues/20225) / [#20226](https://github.com/ollama/ollama/pull/20226)).
8. **Windows illegal-instruction crash** loading `qwen3.8:27b` (`exit status 0xc000001d`) ([#20212](https://github.com/ollama/ollama/issues/20212)).
9. **`ollama launch` context-window lookup fails** for `:latest:local`-style refs ([#20021](https://github.com/ollama/ollama/issues/20021), closed).
10. **`think: false` dropped before reaching `/api/chat`** on desktop ([#20221](https://github.com/ollama/ollama/issues/20221), closed).
11. **Qwen3.5 tool parser drops trailing partial calls** on empty final chunk — **fix PR open** ([#18872](https://github.com/ollama/ollama/pull/18872)).

## 6. What This Means for Application Developers

- **Pin your versions if you're on 0.40.21.** The cold-load regression ([#20219](https://github.com/ollama/ollama/issues/20219)) is a real latency hit for large MoE models; 0.40.19 remains the safer floor until the loader is reverted or patched.
- **Avoid `OLLAMA_NUM_PARALLEL>1` on hybrid/SWA models until [#20228](https://github.com/ollama/ollama/pull/20228) lands** — full prompt re-processing on slot migration can turn a chat turn into minutes. If you must run parallel, keep conversations short or disable hybrid models.
- **Bound your tool outputs yourself.** The Web Search overflow ([#20225](https://github.com/ollama/ollama/issues/20225)) shows the app layer will happily forward megabyte-scale results into context; truncate and paginate at the agent level regardless of the incoming fix.
- **Structured output is not yet bulletproof on MLX.** The whitespace bug ([#20234](https://github.com/ollama/ollama/issues/20234)) and punctuation corruption ([#20223](https://github.com/ollama/ollama/issues/20223)) both hit production grammar paths — validate JSON before downstream use, and consider `num_predict` caps as a stopgap.
- **Thinking-tag handling on Qwen4 is fragile.** Until [#20231](https://github.com/ollama/ollama/pull/20231) ships, parse responses defensively: if `content` is empty and `thinking` is non-empty with `done_reason:"stop"`, treat `thinking` as the answer.
- **If you're on Homebrew macOS, migrate to the DMG** unless you're fully MLX ([#20232](https://github.com/ollama/ollama/issues/20232)).

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-07

## 1. Today's Highlights

No new releases landed in the last 24h, but the tracker stayed busy: a notable **throughput regression** between v1.110.3 and v1.112.1 was reported (median latency at 60 req/s rises 1.01s → 1.68s with a 1s mock upstream), and a **spend-buffer durability class of bugs** continues to accumulate (in-memory buffers dropped on shutdown, dequeued batches lost on failed DB writes). On the PR side, a 25-part **Rust rewrite of the gateway** began opening for review, and guardrail coverage was extended to MCP tool calls, video, and image generation requests.

## 2. Releases & Breaking Changes

No new releases in the last 24h. Two upgrade-relevant items from the issue tracker:

- **Gemini (vertex_ai) pass-through regression in v1.81.3** — broke between v1.81.0 and v1.81.3-stable; pass-through endpoints misroute through default fallbacks. Closed/stale. [Issue #20727](https://github.com/BerriAI/litellm/issues/20727)
- **OpenTelemetry error after v1.87.0 upgrade** — new `attributes.user_api_key_budget_reset_at` field mapped as `text` conflicts with existing OpenSearch index mappings. Closed. [Issue #29583](https://github.com/BerriAI/litellm/issues/29583)

## 3. New Model & Hardware Support

- **Bedrock Converse silently drops `reasoning_effort`** for non-Anthropic/Nova2/GPT-OSS models (e.g., Qwen3 on Bedrock) — OPEN. [Issue #34105](https://github.com/BerriAI/litellm/issues/34105)
- **Feature request: native Sarvam AI STT (Saaras) / TTS (Bulbul)** for Indian-language voice apps on OpenAI-style audio endpoints. OPEN. [Issue #52452](https://github.com/BerriAI/litellm/issues/52452)
- **GPT-5 Pro / GPT-5.4 Mini/Nano context-window corrections** — GPT-5 Pro fields were swapped (should be 400K input / 128K output); Mini/Nano `max_input_tokens` fixed. PR CLOSED. [PR #30938](https://github.com/BerriAI/litellm/pull/30938)

## 4. Performance & Optimization

- **Proxy throughput regression v1.110.3 → v1.112.1** — ~0.67s added per call at 60 req/s (1 worker, 1s mock upstream); identical behavior at 30 req/s, suggesting queuing/backpressure change. No fix PR referenced. OPEN. [Issue #56532](https://github.com/BerriAI/litellm/issues/56532)
- **`GET /team/list` batched key queries** — one key query per team replaced with a single query; 351 teams went 1.4s → 0.1s locally. This is a re-land of a fix lost earlier (#23152). PR OPEN. [PR #56510](https://github.com/BerriAI/litellm/pull/56510)
- **Anthropic prompt-cache miss on follow-up turns (Vertex AI)** — request body ordering puts conversation before system/tools, defeating prefix caching; PRs move messages after system/tools. OPEN. [PR #47121](https://github.com/BerriAI/litellm/pull/47121), [PR #36079](https://github.com/BerriAI/litellm/pull/36079)

## 5. Stability & Regressions

Ranked by severity:

1. **MCP stdio cancellation pins event loop at 100% CPU and leaks server process** (v1.104.0–v1.105.1) — cancelling an in-flight `tools/call` on a stdio MCP server hangs the proxy core indefinitely. No fix PR linked. OPEN. [Issue #46657](https://github.com/BerriAI/litellm/issues/46657)
2. **HTTP 429 on `/v1/messages` drops `retry-after`** that `/v1/chat/completions` preserves — clients can't back off correctly on Anthropic-style endpoints. CLOSED. [Issue #46630](https://github.com/BerriAI/litellm/issues/46630)
3. **Streaming `stream_options.include_usage=true` collapses tool-call argument deltas into an end-of-stream burst** — breaks incremental tool rendering. CLOSED/stale. [Issue #38926](https://github.com/BerriAI/litellm/issues/38926)
4. **In-memory spend buffers dropped on proxy shutdown** — `update_spend`/`update_daily_tag_spend` apscheduler jobs are not flushed; billing undercount after restarts. OPEN. [Issue #34805](https://github.com/BerriAI/litellm/issues/34805)
5. **Spend queue loses dequeued batches on DB write failure** — drains before commit, no restore on failure (main queue; daily recovery doesn't cover it). OPEN. [Issue #35531](https://github.com/BerriAI/litellm/issues/35531)
6. **`pass_through_endpoints` + `forward_headers: true` leaks proxy `Authorization` upstream** and fails to strip `x-pass-` prefix, contradicting docs. CLOSED. [Issue #32202](https://github.com/BerriAI/litellm/issues/32202)
7. **`/v1/models` returns duplicate entries** when multiple deployments share a `model_name`. OPEN. [Issue #56669](https://github.com/BerriAI/litellm/issues/56669)
8. **Responses API bridge doesn't fire for router wildcard deployments** — responses-only models 404 on chat completions. OPEN. [Issue #35879](https://github.com/BerriAI/litellm/issues/35879)
9. **Codestral FIM streaming drops provider-reported usage**, falls back to local estimate. OPEN. [Issue #56514](https://github.com/BerriAI/litellm/issues/56514)
10. **Redis-unreachable slot release leaks `max_parallel_requests` for up to an hour** → spurious 429s below limit. Fix PR OPEN. [PR #56793](https://github.com/BerriAI/litellm/pull/56793)
11. **`video_url` token counting raises** → `/utils/token_counter` 400s and context-window fallbacks never fire. Fix PR OPEN. [PR #37817](https://github.com/BerriAI/litellm/pull/37817)
12. **Two Headroom guardrails: second instance's `headroom_retrieve` rejected** due to per-request hash ownership. OPEN. [Issue #53728](https://github.com/BerriAI/litellm/issues/53728)
13. **Model Armor skipped video/image generation prompts entirely** (no `messages` field) — guardrail bypass. Fix PR OPEN. [PR #56795](https://github.com/BerriAI/litellm/pull/56795)

## 6. What This Means for Application Developers

- **If you're on v1.112.x with high-RPS synchronous traffic, benchmark before/after** — the 60 req/s latency regression is real and unexplained; if you're latency-sensitive, pin to v1.110.3 until triaged. [Issue #56532](https://github.com/BerriAI/litellm/issues/56532)
- **Audit billing durability if you rely on spend tracking.** Two open issues mean restart- and DB-failure-window spend can silently vanish; if you're using `use_spend_logs_ledger: false` without a Redis transaction buffer, undercounts are possible. Prefer PostgreSQL/Redis-backed spend logging for production cost controls.
- **Don't enable `forward_headers: true` on pass-through endpoints without verifying header scrubbing** — the reported key-leak behavior (proxy `Authorization` forwarded upstream) is a credential-exposure class bug; rotate keys if you've been running it.
- **429 handling is inconsistent across API surfaces** — if you're calling `/v1/messages` (Anthropic-compatible), implement your own backoff since `retry-after` may be missing; `/v1/chat/completions` behaves correctly.
- **Streaming tool-call consumers should be defensive** — the `include_usage` argument-collapse bug means parsers must tolerate argument deltas arriving in one final chunk rather than incrementally.
- **MCP operators: monitor proxy CPU around client disconnects** if you run stdio-based MCP servers; the cancellation path can spin a core indefinitely until the fix lands. [Issue #46657](https://github.com/BerriAI/litellm/issues/46657)
- **Watch the Rust rewrite PRs** ([#56790](https://github.com/BerriAI/litellm/pull/56790) onward, 25 parts, merge-in-order) — if adopted, this is a major architectural shift for the gateway; worth tracking if you depend on proxy internals, custom callbacks, or Python plugin hooks.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-07

## 1. Today's Highlights

No new releases landed in the last 24 hours, but PR activity is heavy: Daniel Han (danielhanchen) opened ~15 PRs covering FSDP2 chunked `lm_head` training, FP8→LoRA merge fixes, cuDNN attention re-enablement on H100, INT8 full-finetune safety gates, and multiple AMD/XPU/ROCm path fixes. On the issue side, a llama.cpp update has triggered an urgent regression (#21790, 7 comments), and multi-GPU support remains the loudest user ask — both for Studio inference (#21812, #21809) and LoRA finetuning (#5764).

## 2. Releases & Breaking Changes

None in the last 24h. Note for operators tracking beta channel: Studio is currently on `v0.1.929-beta` / package `2026.12.3`, bundled with `llama.cpp b13019` ([#21790](https://github.com/unslothai/unsloth/issues/21790)). If you pin to llama.cpp builds independently, verify the pinned revision against Studio's expectations — see §5.

## 3. New Model & Hardware Support

- **[Qwen4-35B-A3B on MLX](https://github.com/unslothai/unsloth/issues/21543)** — `qwen4_moe` architecture not yet supported by the bundled MLX runtime; load fails on macOS.
- **[Snapdragon NPU via llama.cpp/HTP](https://github.com/unslothai/unsloth/issues/21488)** — community build compiling against Qualcomm HTP + AdrenoCL SDKs reportedly works; author seeking upstream guidance (parent: [#1794 NPU support](https://github.com/unslothai/unsloth/issues/1794), closed).
- **[Basalt inference engine request for Windows Studio](https://github.com/unslothai/unsloth/issues/21630)** — user reports materially faster than stock llama.cpp; no commitment yet.
- **[MTPLX: MTP speculative decoding on Apple Silicon](https://github.com/unslothai/unsloth/issues/20796)** — feature request to bring the 1.4×–2.2× MTP speedup to Macs, currently CUDA-only.
- **[MiniMax-H3-Image GGUF on AMD ROCm](https://github.com/unslothai/unsloth/pull/21928)** — fix in review to route loads through the mirror Vulkan `sd.cpp` build when the installed build predates `minimax-h3-image`.
- **[Studio diffusion masked attention → cuDNN on sm86/sm90](https://github.com/unslothai/unsloth/pull/21933)** — extends the existing sm100 routing to RTX 3090-class and H100, gated on torch ≥ 2.14.

## 4. Performance & Optimization

- **[Keep cuDNN attention for masked head_dim 256 on H100](https://github.com/unslothai/unsloth/pull/21937)** — the current `fix_cudnn_sdpa_d256_masked_backward` guard is dropped on SM90 (the NaN dQ only reproduces on SM100), recovering efficient attention for Gemma-4-style `head_dim=256` layers on H100.
- **[2-card FLUX.3 Klein denoiser split](https://github.com/unslothai/unsloth/pull/21929)** — Ulysses-style token split now parallelizes the denoiser for N=1 guidance-free renders instead of leaving it on one card.
- **[Ulysses NCCL graph registration guard](https://github.com/unslothai/unsloth/pull/21924)** — disables NCCL graph buffer registration on NCCL < 2.32.3 to avoid corrupt P2P IPC imports with `expandable_segments:True` (Unsloth default).
- **[MiniMax-H3 fp32-strict denoiser](https://github.com/unslothai/unsloth/pull/21923)** — trades ~1.2% video speed (124-frame clip: 95.4s → 96.6s on A100-80) for per-step velocity error of 0.0147 vs fp32 (from 0.0156). TF32 off by default on the default tier.
- **[Packed/block-compile on pre-Ampere (T4/V100)](https://github.com/unslothai/unsloth/pull/21911)** — opt-in `UNSLOTH_PACKED_BLOCK_EFFICIENT=1` keeps padding-free rows on compiled decoder blocks; closed but relevant to teams on older GPUs.
- **[gfx1151 MoE autotune LDS fit](https://github.com/unslothai/unsloth/pull/21926)** — pretuned 4-stage forward tiles overflowed LDS on Triton 3.8+; shortlist now only includes tiles that compile.

## 5. Stability & Regressions

Ranked by severity:

1. **[#21790 — Urgent bug after llama.cpp update](https://github.com/unslothai/unsloth/issues/21790)** (OPEN, 7 comments, 👍4) — regression in beta `v0.1.929-beta`/`2026.12.3` following the bump to `llama.cpp b13019`. No fix PR visible yet. If you're on beta, treat this as a hold signal for the engine update.
2. **[#21835 — Qwen3.8 27B perf regression on newer versions](https://github.com/unslothai/unsloth/issues/21835)** (OPEN) — tracks upstream [ggml-org/llama.cpp#33883](https://github.com/ggml-org/llama.cpp/issues/33883); perf degradation is inherited from llama.cpp, not Unsloth itself.
3. **[#21801 — Studio backend hangs during terminal tool calls](https://github.com/unslothai/unsloth/issues/21801)** (OPEN) — backend unresponsive 3× on Linux shortly after terminal tool calls; watchdog restarts, state restored on restart. Agent users: avoid unsupervised long-lived sessions.
4. **[#21869 — `fast_lora` parallel-block + 2D/3D shape bugs](https://github.com/unslothai/unsloth/issues/21869)** (OPEN) | **fix PR [#21909](https://github.com/unslothai/unsloth/pull/21909)** — `apply_lora_qkv` overwrites shared `hidden_states` in parallel blocks (FalconH1), 2D `[N,D]` inputs fail backward, 3D slices fail `.view()`. Fix in review.
5. **[#21763 — ROCm: `bnb_shim` aborts under rocprofiler](https://github.com/unslothai/unsloth/issues/21763)** (OPEN) — second `libamdhip64.so` load via rocprofiler. Affects AMD profiling workflows only; fix not yet posted.
6. **[#21711 — Qwen4 hangs on "Finding a GPU layer split"](https://github.com/unslothai/unsloth/issues/21711)** (CLOSED) — resolved.
7. **[#21521 — `{{$time}}` in system prompt defeats KV cache reuse](https://github.com/unslothai/unsloth/issues/21521)** (CLOSED) — every message invalidates prefix cache; closed, but worth auditing your own prompt templates.
8. **[#19768 — Windows Strix Halo UMA reservation undercounts GPU memory](https://github.com/unslothai/unsloth/issues/19768)** (OPEN) — BIOS carve-out accounting; related chain #17605/#17607/#18805.
9. **[#16878 — Blender MCP SDK 2.3.0 incompatibility](https://github.com/unslothai/unsloth/issues/16878)** (CLOSED) — resolved in v0.1.915-beta.

Additional correctness/quality PRs in flight: **[FP8 base dequantize for `merge_and_unload`](https://github.com/unslothai/unsloth/pull/21931)** (fixes `RuntimeError: Promotion for Float8 Types is not supported`), **[layer-wise FP8→int8 LoRA base conversion](https://github.com/unslothai/unsloth/pull/21925)** (avoids silently swapping an FP8 repo for its 16-bit sibling), **[INT8 full-FT refuses float32 on no-bf16 GPUs](https://github.com/unslothai/unsloth/pull/21927)** (T4), **[FSDP2 chunked lm_head follow-ups](https://github.com/unslothai/unsloth/pull/21936)**, and **[bf16 stochastic rounding trace fix](https://github.com/unslothai/unsloth/pull/21939)**.

## 6. What This Means for Application Developers

- **Hold on the beta engine bump.** If you're running `v0.1.929-beta` with `llama.cpp b13019` in production, watch [#21790](https://github.com/unslothai/unsloth/issues/21790) before promoting to more nodes. The Qwen3.8 perf regression ([#21835](https://github.com/unslothai/unsloth/issues/21835)) is upstream but directly affects serving SLOs — benchmark your specific model/quant mix after the next bump.
- **Multi-GPU is the open frontier.** Both Studio inference users ([#21812](https://github.com/unslothai/unsloth/issues/21812), [#21809](https://github.com/unslothai/unsloth/issues/21809) — 6×V100 using only 3) and finetuners ([#5764](https://github.com/unslothai/unsloth/issues/5764)) are hitting single-card ceilings. If your deployment script relies on `device_map` parity between Python and Studio, document that divergence internally.
- **Agent framework surface is expanding.** Project-scoped skills/tools ([#21841](https://github.com/unslothai/unsloth/issues/21841)), file-backed project instructions with variable interpolation ([#21827](https://github.com/unslothai/unsloth/issues/21827)), MCP directory listing ([#21932](https://github.com/unslothai/unsloth/issues/21932)), and a `search_conversation` availability fix ([#21920](https://github.com/unslothai/unsloth/issues/21920) / PR [#21934](https://github.com/unslothai/unsloth/pull/21934)) all point to Studio becoming a more opinionated agent host. Plan for per-project state isolation rather than global tool state.
- **Audit prompt templates for cache busters.** The `{{$time}}` issue ([#21521](https://github.com/unslothai/unsloth/issues/21521)) is a clean example of a one-line template change silently costing full prompt re-processing on every turn. If you use timestamp/environment variables in system prompts, measure prefix-cache hit rate before and after.
- **If you fine-tune on FP8 bases or INT8, read the merge PRs.** [FP8 merge](https://github.com/unslothai/unsloth/pull/21931) and [FP8→int8 conversion](https://github.com/unslothai/unsloth/pull/21925) fix silent failures and silent swaps respectively — both worth cherry-picking once merged if you ship adapters on quantized bases.
- **AMD/Mac users: incremental, not blocked.** ROCm profiling ([#21763](https://github.com/unslothai/unsloth/issues/21763)) and MLX `qwen4_moe` ([#21543](https://github.com/unslothai/unsloth/issues/21543)) remain open; Snapdragon NPU ([#21488](https://github.com/unslothai/unsloth/issues/21488)) is community-validated but not upstream. Treat edge accelerators as bring-your-own-build for now.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*