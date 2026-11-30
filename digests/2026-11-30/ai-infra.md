# AI Infrastructure Digest 2026-11-30

> Generated: 2026-11-30 02:37 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project AI Infrastructure Report — 2026-11-30

## 1. Ecosystem Overview

The AI infrastructure stack is in a **deep optimization phase rather than a feature-release phase**: none of the five projects shipped a tagged release in the last 24 hours, yet aggregate activity is very high (vLLM: 76 issues / 448 PRs; SGLang: 46 issues / ~500 PRs; LiteLLM: 58 issues / 360 PRs). Effort has bifurcated along two axes — **kernel-level and cache-level throughput work** in the serving engines (vLLM, SGLang, llama.cpp) and **protocol/API correctness and gateway consolidation** at the edges (LiteLLM, llama.cpp's Anthropic compat, vLLM's Rust frontend). A second axis is **hardware and architecture diversification**: Intel XPU/CPU and Ascend NPU paths are maturing in SGLang, WebGPU/Metal/SYCL/HIP paths in llama.cpp, and MLX/CUDA in Ollama. A third signal is **subtle correctness regressions** concentrated in reasoning parsers, multimodal batching, and quantized-tensor handling — the kind of bugs that surface only when serving heterogeneous traffic at scale. Meanwhile, training/fine-tuning tooling (Unsloth) is pushing FSDP2, MoE parallelism, and RL-loop determinism, widening the gap between inference-optimized and training-optimized stacks.

## 2. Activity Comparison

| Project | Issues updated (24h) | PRs updated (24h) | Releases (24h) | Notable release-adjacent changes |
|---|---|---|---|---|
| **vLLM** | 76 | 448 | None | Envvar→CLI migration (#25700, #70669); `--dump-config` requested (#70265) |
| **SGLang** | 46 | ~500 | None | CI trim: −239 test files, ~5,023 cases dropped (#53964) |
| **llama.cpp** | (~6 open bug threads surfaced) | (~8 landed/open PRs highlighted) | **b12844 → b12855** (12 builds) | Anthropic `/v1/messages` `timings` (#30244); `--json-schema` chat-parsing fix (#31862) |
| **Ollama** | (multiple, ~15+ bug threads) | (~10 fix PRs open/closed) | None | MLX prefix-cache fix PRs #20023/#19964; Inkling 2 Mini CUDA #19909 |
| **LiteLLM** | 58 | 360 | None | Rust gateway metrics (#53712); Prisma 1.111.0 startup blocker (#54951) |
| **Unsloth** | 13 | ~15 (Daniel Han burst) | None | FSDP2 fp16 all-gather #20340; nvfp4 beta regression #20277 |

**Read:** vLLM and SGLang are the highest-throughput codebases by PR churn; llama.cpp is the only project shipping builds daily (12 in 24h); Ollama and Unsloth are in stabilization/iteration cycles; LiteLLM is mid-migration to a Rust gateway.

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **Kimi K3.1** | — | ✅ megakernel bindings (#53970, #53968, #53967) | — | — | — |
| **MiniCPM5 MoE** | — | ✅ Intel XPU monokernel (#53490) | ✅ full runtime + conversion (#32644) | — | — |
| **Inkling 2 Mini** | — | — | ✅ SYCL GDN replay in flight (#33339) | ✅ CUDA backend (#19909) | — |
| **Qwen3.5 / hybrid SSM** | ✅ MTP (with bug #69047) | ✅ MLX radix cache fix (#51532) | — | — | — |
| **Gemma 4** | RFC for global-layer KV sharing (#68778) | — | ⚠️ Vulkan QAT regression (#33246) | ⚠️ MTP warm-start work (#20004) | — |
| **GLM-4.5 / GLM-5.x** | ⚠️ SM80 DSA hard-fail (#66960) | ✅ Intel CPU GLM-4 family (#48578) | — | — | — |
| **MiniMax-H3 (image/video)** | — | — | — | — | ✅ Studio image misclassification (#20307); L4 video cold-start (#20345) |
| **GigaChat 4 (708B MoE)** | — | — | 🔜 in-flight (#32767) | — | — |
| **DeepSeek-V3.2 sparse MLA** | ⚠️ no A100 backend (#66960) | ✅ Ascend NPU C8 index cache (#53662) | — | — | — |

**Leaders:**
- **SGLang** is furthest ahead on frontier-model *decode* paths (Kimi K3.1 megakernels) and on **non-NVIDIA fleets** (Intel XPU/CPU + Ascend NPU).
- **llama.cpp** owns breadth: it's the only project with working **local** support for MiniCPM5 MoE and is closest on GigaChat 4.
- **Ollama** is the only consumer runtime with an active **Inkling 2 Mini CUDA** backend, signaling that architecture will be first-class on NVIDIA desktop/workstation GPUs.
- **vLLM** is publishing *RFC-level* architecture read support (Gemma 4 KV sharing, ViT CUDA Graph) rather than shipping new models today — a "consolidation, not expansion" pattern.

## 4. Performance Frontier

| Optimization domain | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **Kernels (norm/rotary/GEMM)** | ⭐ Fused RMSNorm+FP8/INT8 (#70706); QK-Norm 9.69× (#70707); vectorized RoPE 2.10× (#70705); QuACK GEMM fusions (#70712/13) | ⭐ Kimi K3.1 megakernel, logit-scale skip, sparse-verify binding | ⭐ AVX-VNNI Q4_K 4-bit GEMM (#33343); AVX-512 IQ2/3 kernels up to 2.3× (#33331) | ⭐ Inkling Metal attention prologue (#19995) | 🟡 Tile-level sparse GEMM not primary focus |
| **KV cache / prefix caching** | ⭐ CPU KV-offload LRU fix (#69540); promotion semantics RFC (#66782); **Mamba prefix caching hit-rate bug (#68779)** | ⭐ Radix cache CoW fix for hybrid-SSM on MLX (#51532); HiCache attach hang risk (#53849) | ⭐ `f32` KV cache support in `llama-bench` (#32831) | ⭐ **MLX prefix-cache over-eviction regression** (8191 → 19,493 tokens targeted fix) | — |
| **Batching / scheduling** | ⭐ Scheduler slot accounting (#69316); Agentic scheduler roadmap | ⭐ SamplingBatchInfo single-writer stacked PRs | — | ⭐ Batched drafting & recurrent replay (#19769) | — |
| **Quantization** | ⭐ FP8/INT8 fused kernels; W4A16 AWQ on Hopper/ROCm | ⭐ Intel XPU online FP8 MoE; Intel CPU W8A8; Ascend INT8/FP8 KPool | ⭐ Scaled-quant MoE on WebGPU (#33266) — **but Vulkan regression (#33263, 50–70% slowdown)** | ⭐ Inkling NVFP4/MXFP8 gathers | 🟡 nvfp4 GGUF loader regression (#20277) |
| **Distributed serving** | RL post-training ergonomics (#70525); `--fully-sharded-loras` fix (#68665) | Blackwell trtllm MLA draft-verify in-graph (#53967); supernode L1/L2 KV sharing (#43098) | Multi-GPU MoE placement bug (#33040) | — | ⭐ FSDP2 fp16 all-gather −23% step (#20340); TP/EP deterministic MoE (#20346); 1F1B planner (#20335) |
| **Long-context / sparse** | Sparse-MLA SM80 fail (#66960) | HiSparse roadmap closed (#28874) | #32741 sparse-tile tuning (RDNA/CDNA) | — | — |

**Pattern:** All four serving projects are attacking **the same six hotspots from different angles** — fused norm/quant, vectorized RoPE, MoE quantization, KV cache reuse, in-graph metadata movement, and MoE parallelism. Unsloth's effort is the outlier: distributed-training step-time, gradient accumulation, and RL determinism, not inference throughput.

## 5. Layer Positioning

| Layer | Project | Role | Current strategic direction |
|---|---|---|---|
| **Datacenter serving engine** | **vLLM** | High-throughput, general-purpose LLM serving; reference for the broader industry | Maturing operational surface (Rust frontend, CLI config); deep kernel work; chunked Mamba prefix caching |
| **Datacenter serving engine (performance-tuned)** | **SGLang** | Latency-optimized serving; frontier-model decode specialist | Megakernel integration for Kimi K3.1; multi-vendor hardware (Intel/Ascend) expansion; router-aware KV sharing |
| **Local / edge runtime** | **llama.cpp** | Portable GGUF inference across nearly every accelerator | Anthropic API parity; `--json-schema` correctness; WebGPU/Metal/HIP/SYCL sparse kernels |
| **Consumer / desktop runtime** | **Ollama** | Turnkey local model delivery with cloud passthrough | MLX (Apple) + CUDA (NVIDIA) parity for new archs; Studio feature bugs surfacing now |
| **Gateway / router** | **LiteLLM** | Cross-provider unified API; spend/cost tracking; A2A agent routing | **Rust gateway migration** (metrics, model-id reads, cost logic) to reduce Python hot-path cost |
| **Training / fine-tuning** | **Unsloth** | Efficient SFT, GRPO, QAT; Studio UI for practitioners | FSDP2 scaling, MoE tensor/expert parallelism, RL-loop concurrency |

**Key insight:** The stack is now materially *layered* — LiteLLM sits above vLLM/SGLang as a multi-provider facade; llama.cpp and Ollama compete as *local* runtimes but Ollama wraps llama.cpp with a managed model registry and cloud passthrough; Unsloth sits below the serving layer, producing the adapters and quantized checkpoints the others serve. Today's activity confirms **no project is trying to be a full-stack solution** — integration happens via adjacent components (Unsloth → vLLM LoRA fixes #68665, #68777).

## 6. Trend Signals

**Six trends extracted from today's activity:**

1. **Anthropic-API parity is becoming a first-class compatibility target.** llama.cpp's `timings` object on `/v1/messages` (#30244) and LiteLLM's Anthropic streaming fixes (#55091, #36540) show `/v1/messages` is treated as a peer to the OpenAI schema, driven by Claude Code / agentic client demand.

2. **Multi-vendor hardware acceleration has crossed the "experimental" line.** SGLang shipped Intel XPU online FP8 MoE (#52960), Intel CPU AMX-FP8 MLA (#51259), and Ascend NPU INT8/FP8 KPool (#53662) in a single day. llama.cpp's SYCL/HIP/WebGPU work (#33154, #30370, #33192) and Ollama's Metal↔CUDA porting (#19909) reinforce the same direction.

3. **KV cache re-use is the single hottest correctness surface.** Four of five projects have an active KV-cache-related bug or fix (vLLM #68779 hybrid Mamba 0% hits, Ollama MLX over-eviction, SGLang HiCache attach hang #53849, llama.cpp `f32` KV parser #32831). Long-context agentic workloads depend on this directly.

4. **Rust (or Rust-adjacent) rewrites of hot-path components are underway in gateways and frontends.** LiteLLM's Prometheus and model-id moves into Rust (#53712, #55075); vLLM's envvar→CLI migration on the Rust frontend (#25700, #70669). Expect lower per-request Python overhead and more consistent configuration semantics within a quarter.

5. **Quantization safety is the emerging risk category.** llama.cpp's `ggml_nbytes` overflow on quantized tensors (#33264, GHSA-96jg validation bypass), Unsloth's nvfp4 loader regression (#20277), and SGLang's mxfp4 SM120 bug (#53571) are three distinct quantization-related failure modes in one day. **Re-convert, validate, and pin**: quantized artifacts are the least-tested surface right now.

6. **RL post-training is being pulled into the serving stack.** vLLM is opening upstream APIs to replace verl/SkyRL/AReaL/TRL monkey patches (#70525, #68777), and Unsloth is adding AsyncGRPO (#20342) and CPU AdamW under grad accumulation (#20338). The serving engine and the trainer are converging on shared primitives.

**What agent / application developers should watch:**

- **Correctness over throughput, for now.** Three high-severity cross-cutting bugs hit agent pipelines directly: SGLang multimodal batch cross-contamination (#53918), Ollama's Cloud `beam` dropping `tool_calls` (#19804), and LiteLLM's Claude Code MCP tool-search 500s (#36540). Validate output↔input pairing, tool-call round-trips, and structured-output bodies in CI before trusting any version bump.
- **Pin aggressively; releases are not the risk — betas are.** Unsloth nvfp4 (#20277), Ollama 0.40.18 MLX (#19962), and LiteLLM 1.111.0 + Prisma (#54951) are all upgrade-path hazards with no landed fixes.
- **Response shape is not yet normalized across providers.** LiteLLM's `usage`-field leakage (#38967), Gemini thought-signature bleeding into `/v1/responses` (#38270), and `--completion-template` "None" injection in SGLang (#53766) all argue for **gateway-side response normalization and prompt hygiene** as production requirements, not nice-to-haves.
- **Frontier-model decode is a moving target.** Kimi K3.1 users on Blackwell are being actively rewarded by SGLang's megakernel work; if your workload is small-batch, low-latency on that model, it's the platform to test.
- **Non-NVIDIA deployment is now viable for evaluation.** Intel XPU/CPU and Ascend NPU coverage in SGLang plus SYCL/HIP coverage in llama.cpp make cost-sensitive fleets worth a benchmark cycle this quarter — but expect to own your own regression tests, since SGLang just trimmed ~5,023 CPU unit cases from upstream CI (#53964).

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-11-30

## Today's Highlights
No new releases in the last 24h, but the repo is highly active: 76 issues and 448 PRs updated. The day's center of gravity is kernel-level performance work — a cluster of CUDA fast-path PRs from one author targeting RMSNorm/quant fusion and rotary embeddings — plus continued maturation of KV offloading, RL post-training ergonomics, and the Rust frontend. Stability-wise, several correctness bugs in reasoning parsers, hybrid Mamba prefix caching, and KV connectors remain open.

## Releases & Breaking Changes
No new releases in the last 24h. In-flight, non-breaking-but-notable config direction:
- **Envvar → CLI migration** continues under #25700. PR #70669 replaces `VLLM_KEEP_ALIVE_ON_ENGINE_DEATH` with `--keep-alive-on-engine-death` on the Rust frontend. [PR #70669](https://github.com/vllm-project/vllm/pull/70669)
- **Requested**: `vllm serve --dump-config <yaml>` to emit resolved startup settings loadable via `--config` — not yet implemented. [Issue #70265](https://github.com/vllm-project/vllm/issues/70265)

## New Model & Hardware Support
- **Mamba prefix caching across all prefill chunks**: PR #70469 extends internal-checkpoint export to every eligible prefill chunk (not just the final one), implementing RFC #70060. [PR #70469](https://github.com/vllm-project/vllm/pull/70469)
- **Mamba prefix-cache migration tracker**: #69699 proposes consolidating the split-prefill and internal-checkpoint paths. [Issue #69699](https://github.com/vllm-project/vllm/issues/69699)
- **Gemma 4 global-layer KV sharing**: RFC #68778 proposes storing one 640-value row per head/token instead of 1,024 (`attention_k_eq_v`), read by the stock attention kernel. [Issue #68778](https://github.com/vllm-project/vllm/issues/68778)
- **ViT full CUDA Graph tracker** (#38175) remains open for multimodal models (Qwen3-VL, GLM-V, Kimi K2.5). [Issue #38175](https://github.com/vllm-project/vllm/issues/38175)
- **LoRA fix for fully-sharded merged-column layers**: PR #68665 restores LoRA weights on 3+ output-slice `MergedColumnParallelLinear` layers (Mamba2/ShortConv `in_proj` in NemotronH, Granite-4.0-H, LFM2). [PR #68665](https://github.com/vllm-project/vllm/pull/68665)

## Performance & Optimization
- **Fused RMSNorm + FP8/INT8 quant, single-pass register-resident kernel** (PR #70706): replaces 3-pass global-memory + 4KB shared-memory path for `group_size` 64/128. [PR #70706](https://github.com/vllm-project/vllm/pull/70706)
- **Small-hidden RMSNorm (QK-Norm) multi-row sub-warp fast path** (PR #70707): claims up to **9.69x** speedup for hidden sizes 64/128/256. [PR #70707](https://github.com/vllm-project/vllm/pull/70707)
- **Vectorized 16-bit rotary embedding** (PR #70705): 128-bit vectorized 2D head tiling, claims up to **2.10x** in-place speedup. [PR #70705](https://github.com/vllm-project/vllm/pull/70705)
- **QuACK GEMM fusion on SM90**: PR #70713 fuses unquantized MLP `gate_up` GEMM + SiLU-and-mul; PR #70712 adds a QuACK W4A16 AWQ kernel for Hopper. [PR #70713](https://github.com/vllm-project/vllm/pull/70713) · [PR #70712](https://github.com/vllm-project/vllm/pull/70712)
- **ROCm W4A16 deep-K skinny GEMM on gfx12** (PR #68060): chunked HIP kernel avoids Triton fallback for batch 3–5 `down_proj`-like layers. [PR #68060](https://github.com/vllm-project/vllm/pull/68060)
- **CPU KV-offload LRU stalls removed** (PR #69540): eliminates O(n) heap compaction over millions of host-tier chunks. [PR #69540](https://github.com/vllm-project/vllm/pull/69540)
- **KV offload promotion semantics** (RFC #66782): request-level promotions decided at promotion time and pinned until load, fixing stale budgets/over-commit. [Issue #66782](https://github.com/vllm-project/vllm/issues/66782)

## Stability & Regressions
Ranked by severity:
1. **Illegal memory access** — Qwen3.5-family MTP (k=3), two engines on one H200 under CUDA MPS, v0.33.0. [Issue #69047](https://github.com/vllm-project/vllm/issues/69047)
2. **Engine kill on SM75** — full-graph replay with ≥2 concurrent sequences under MRV2 spec-decode; logits diverge from PIECEWISE. [Issue #61233](https://github.com/vllm-project/vllm/issues/61233)
3. **SM80 DSA hard-fail** — sparse-MLA (DeepSeek-V3.2 / GLM-5.x) has no selectable backend on A100 since Triton fallback removal; fails at engine init. [Issue #66960](https://github.com/vllm-project/vllm/issues/66960)
4. **0% prefix-cache hits** — hybrid Mamba + DFlash splits on `block_size` (64) instead of Mamba block (4544). [Issue #68779](https://github.com/vllm-project/vllm/issues/68779)
5. **Reasoning parser correctness** — `qwen3` parser leaks special tokens into `content` with `enable_thinking: false`; Gemma4 streaming returns empty `content` with full output in `reasoning`. [Issue #70373](https://github.com/vllm-project/vllm/issues/70373) · [Issue #49717](https://github.com/vllm-project/vllm/issues/49717)
6. **KV connector negative match count** — `ExampleConnector` can return negative matched tokens; fix PR #70715 open. [PR #70715](https://github.com/vllm-project/vllm/pull/70715)
7. **Scheduler slot accounting** — resumed streaming sessions not counted against worker slot limit; fix PR #69316 open. [PR #69316](https://github.com/vllm-project/vllm/pull/69316)
8. **ARM CPU W4A8 gpt-oss-20b** produces garbled output. [Issue #59457](https://github.com/vllm-project/vllm/issues/59457)

## What This Means for Application Developers
- **No release to adopt today**; plan for upcoming envvar→CLI flag migrations and watch #70265 if you template `vllm serve` configs.
- **Streaming reliability**: if you use reasoning models behind proxies/tunnels, note the open SSE keep-alive request (#47647) — idle periods can still trigger timeout-based disconnects. [Issue #47647](https://github.com/vllm-project/vllm/issues/47647)
- **Reasoning/tool-call parsing**: two open parser bugs affect `content` extraction; validate outputs if you rely on `reasoning-parser qwen3` or Gemma4 streaming in production.
- **LoRA/RL workflows**: if you run RL post-training (verl, SkyRL, AReaL, TRL) or use `--fully-sharded-loras`, track #70525 and #68777 — upstream APIs are being built to replace monkey patches. [Issue #70525](https://github.com/vllm-project/vllm/issues/70525) · [Issue #68777](https://github.com/vllm-project/vllm/issues/68777)
- **Mamba/hybrid models**: prefix caching is being extended but currently has a hit-rate bug (#68779); measure cache effectiveness before relying on it for long-document workloads.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-11-30

## 1. Today's Highlights
No releases shipped in the last 24h, but the issue tracker and PR queue are highly active (46 issues updated, ~500 PRs touched). The dominant themes today are **Kimi K3.1 mega-kernel integration** (a burst of `kernel_plugins` PRs landing decode/verify bindings), **Intel XPU/Ascend NPU enablement**, and an ongoing **CI overhaul** trimming thousands of low-signal CPU unit tests. Several correctness bugs surfaced in sampling, multimodal batching, and hybrid SSM caching paths.

## 2. Releases & Breaking Changes
- **No new releases** in the last 24h.
- **CI/test surface change (potential local-dev impact):** PR [#53964](https://github.com/sgl-project/sglang/pull/53964) (CLOSED) trims the per-commit CPU unit suite — deleting 239 test files and dropping ~5,023 low-signal cases from 743 files. If you maintain downstream tests copied from SGLang's CPU suite, expect those cases to disappear from upstream and verify your own coverage independently.

## 3. New Model & Hardware Support
- **Intel XPU — MiniCPM5 monokernel decode + DSpark K7:** PR [#53490](https://github.com/sgl-project/sglang/pull/53490) adds opt-in resident decode for MiniCPM5-15B-A2.5B on Xe2, avoiding repeated per-layer launches at small batch sizes.
- **Intel XPU — online FP8 MoE quantization:** PR [#52960](https://github.com/sgl-project/sglang/pull/52960) quantizes MoE experts during load instead of post-load, cutting the BF16→FP8 peak memory spike (relevant for unquantized checkpoints).
- **Intel CPU — W8A8 FP8 GEMM/MoE + DeepSeek MLA (AMX-FP8):** PR [#51259](https://github.com/sgl-project/sglang/pull/51259) extends CPU inference to FP8 GEMM, MoE, and MLA.
- **Intel CPU — GLM4 family:** PR [#48578](https://github.com/sgl-project/sglang/pull/48578) enables GLM-4.5 MoE and GLM4V/GLM4V-MoE CPU inference with the missing quant, routing, and vision TP paths.
- **Ascend NPU — C8 INT8/FP8 KPool index cache + HiCache:** PR [#53662](https://github.com/sgl-project/sglang/pull/53662) adds quantized KPool index caches (INT8 per-row FP16 scales; FP8 per-row FP32 + Hadamard) for GLM-5.3-Flash.
- **Ascend NPU — unified operator registry:** PR [#53527](https://github.com/sgl-project/sglang/pull/53527) routes 33 TorchNPU operators through `sgl-kernel-npu`, enabling per-generation kernel selection.
- **Apple MLX/Metal — hybrid-SSM radix cache fix:** PR [#51532](https://github.com/sgl-project/sglang/pull/51532) fixes init/allocation/CoW for unified radix cache on hybrid-SSM models (e.g., Qwen3.5) on MLX.
- **XPU MoE offload RFC:** Issue [#46520](https://github.com/sgl-project/sglang/issues/46520) proposes Lookahead Expert Scheduling + SSD tier for iGPU and single-GPU MoE offload, building on Paged Experts.

## 4. Performance & Optimization
- **Kimi K3.1 lm_head via megakernel binding:** PR [#53970](https://github.com/sgl-project/sglang/pull/53970) replaces a cuBLAS split-K GEMM (`nvjet_sm103_tst_64x8_64x16`, 1120 CTAs) + splitKreduce with a fused megakernel path — two launches collapsed into one for a 147 MB HBM-bound vocab-shard read.
- **Skip identity logit scale:** PR [#53969](https://github.com/sgl-project/sglang/pull/53969) avoids launching an elementwise kernel every decode/verify step when `logit_scale == 1.0` (Kimi K3/K3-linear defaults).
- **Sampling hot-path cleanup (stacked series):** PRs [#53657](https://github.com/sgl-project/sglang/pull/53657), [#53664](https://github.com/sgl-project/sglang/pull/53664), [#53695](https://github.com/sgl-project/sglang/pull/53695) make `SamplingBatchInfo` single-writer, keep the watermark stage logit-only, and write each request's `logit_bias` once at admission (eliminating a per-step zeroed `[bs, vocab]` fp32 allocation + copy).
- **trtllm MLA draft-verify metadata in-graph (Blackwell):** PR [#53967](https://github.com/sgl-project/sglang/pull/53967) moves DFlash draft target-verify attention metadata prep off the eager host path into the CUDA graph, removing pre-replay host launches.
- **K3.1 sparse-verify binding:** PR [#53968](https://github.com/sgl-project/sglang/pull/53968) packs the MLA + DSA indexer "query front" into one GEMM with split DCP merge for the sparse verify step.
- **Agentic cache scheduling roadmap (Q4):** Issue [#43098](https://github.com/sgl-project/sglang/issues/43098) continues supernode-wide L1/L2 KV sharing with router-side cache-location awareness.
- **HiSparse roadmap** (Issue [#28874](https://github.com/sgl-project/sglang/issues/28874)) was closed as inactive; the long-context sparse-attention effort appears to have concluded — worth watching for a successor effort.

## 5. Stability & Regressions
Ranked by severity:

1. **Multimodal batch cross-contamination (HIGH):** Issue [#53918](https://github.com/sgl-project/sglang/issues/53918) — native `/generate` image batches occasionally return *another image's description* under the correct `meta_info.id`. Correctness/safety-critical for OCR, screenshot, and computer-use pipelines. No fix PR cited yet.
2. **Dynamic HiCache attach hangs ranks (HIGH):** Issue [#53849](https://github.com/sgl-project/sglang/issues/53849) — `attach_hicache_storage_wrapped` / `attach_storage_backend` can hang healthy ranks when any rank is locally non-idle or fails backend creation.
3. **CUDA coredump tracker still active (HIGH, ongoing):** Issue [#26340](https://github.com/sgl-project/sglang/issues/26340) is up to 391 comments — the auto-collected coredump feed remains the primary signal for GPU-side crashes.
4. **`--enable-return-routed-experts` crash on ERNIE-4.5-VL (MEDIUM):** Issue [#53934](https://github.com/sgl-project/sglang/issues/53934) — startup crash from `moe_k` vs `num_experts_per_tok` config mismatch, plus misplaced rows for mixed text/image batches. Related fixes #50850/#51153 target Gemma 4 but not this config variant.
5. **Hybrid SWA + state radix cache prefix misses (MEDIUM):** Issue [#53149](https://github.com/sgl-project/sglang/issues/53149) — sliding-window windows outlive prompt-end checkpoint windows on stateless nodes, causing full prefix misses in multi-turn workloads (Inkling-2-Mini / DGX Spark).
6. **`--completion-template` inserts literal "None" (MEDIUM):** Issue [#53766](https://github.com/sgl-project/sglang/issues/53766) — `/v1/completions` requests without a suffix get the string `"None"` injected into the prompt. Silent prompt corruption.
7. **mxfp4 SM120 CUTLASS preprocessing bug (MEDIUM):** Issue [#53571](https://github.com/sgl-project/sglang/issues/53571) — assumes GPT-OSS pair-wise w13 rows and hardcodes SwiGLU scalars; affects non-GPT-OSS mxfp4 models on SM120.
8. **`--page-size` validation gap (LOW):** Issue [#53828](https://github.com/sgl-project/sglang/issues/53828) — non-positive values bypass validation and crash startup internally.
9. **Metal `sglang-kernel` build failure (LOW):** Issue [#53958](https://github.com/sgl-project/sglang/issues/53958) — cannot build for Metal.
10. **CI health snapshot:** Issue [#17050](https://github.com/sgl-project/sglang/issues/17050) reports 11 broken, 16 flaky, 914 recently fixed on `main` as of 2026-11-30 02:12 UTC. A new AMD PR-test failure tracker opened: Issue [#45847](https://github.com/sgl-project/sglang/issues/45847).
11. **Batch of `[inactive]` bugs closed today** (worth scanning if you filed them): [#41654](https://github.com/sgl-project/sglang/issues/41654) (max-total-tokens TypeError), [#41923](https://github.com/sgl-project/sglang/issues/41923) (cuda-graph prefill bucket rounding), [#41828](https://github.com/sgl-project/sglang/issues/41828) (PEFT bias lora_only corruption), [#40948](https://github.com/sgl-project/sglang/issues/40948) (Triton load_binary driver lockup on GB10), [#37834](https://github.com/sgl-project/sglang/issues/37834) (linear-replayssm 4.7x TTFT), [#41882](https://github.com/sgl-project/sglang/issues/41882) (multicast SIGFPE on WSL2).

## 6. What This Means for Application Developers
- **Multimodal batching is not yet safe for correctness-critical apps.** If you batch images through `/generate` or `/v1/responses` (computer-use, OCR, screenshot agents), pin a known-good revision and validate output↔input pairing. Issue [#53918](https://github.com/sgl-project/sglang/issues/53918) and the `/v1/responses` image-flattening fix ([#52650](https://github.com/sgl-project/sglang/pull/52650)) both affect this surface.
- **Prompt hygiene matters right now.** The `--completion-template` "None" injection ([#53766](https://github.com/sgl-project/sglang/issues/53766)) means raw `/v1/completions` callers should strip/verify prefixes until a fix lands. Similarly, `tool_choice="none"` currently leaks tools into DSV3.2 prompts ([#53073](https://github.com/sgl-project/sglang/pull/53073)).
- **Multi-turn agentic workloads on SLW/hybrid models should watch prefix-cache behavior.** The Issue [#53149](https://github.com/sgl-project/sglang/issues/53149) miss pattern directly inflates TTFT and cost per turn. If you use HiCache storage attach, be aware of the hang scenario in [#53849](https://github.com/sgl-project/sglang/issues/53849) — attach only while ranks are idle.
- **Kimi K3.1 + Blackwell users get the most short-term wins.** The `kernel_plugins` stack ([#53967](https://github.com/sgl-project/sglang/pull/53967), [#53968](https://github.com/sgl-project/sglang/pull/53968), [#53970](https://github.com/sgl-project/sglang/pull/53970)) and the logit-scale skip ([#53969](https://github.com/sgl-project/sglang/pull/53969)) target decode-path launch overhead — most relevant for low-latency, small-batch serving.
- **Non-NVIDIA paths are maturing.** If you're on Intel XPU/CPU or Ascend NPU, native FP8/MoE/MLA support and unified operator registries are landing now — good time to evaluate alternative fleets for cost-sensitive inference.
- **CI test trimming means less upstream guardrail for CPU edge cases.** If you rely on SGLang's CPU unit suite as a compatibility signal, budget for your own regression tests around CPU/quant paths.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-11-30

## 1. Today's Highlights

Today's release train (b12844–b12855) is dominated by **Anthropic API compatibility** — `/v1/messages` responses now carry a `timings` object on both non-streaming and the final `message_delta` of streaming responses (#30244) — plus **`--json-schema` now properly threads through chat-template parsing** (#31862), fixing a long-standing grammar/reasoning-template mismatch. On the kernel side, **MiniCPM5 MoE lands** (#32644) and WebGPU gains meaningful prefill acceleration for flash attention (#33192) alongside the delayed weight-scale support for MUL_MAT/MUL_MAT_ID (#33266), which directly unblocks scaled-quant MoE experts on WebGPU.

## 2. Releases & Breaking Changes

Released in the last 24h (b12844 → b12855):

- **[b12855 / #30244](https://github.com/ggml-org/llama.cpp/pull/30244)** — `server`: `timings` object added to Anthropic `/v1/messages` (non-streaming and final `message_delta`), matching the existing OpenAI chat/Responses behavior. **Client-visible schema addition**; tooling like llama-swap can now read prompt/generation timing on the Anthropic path.
- **[b12853 / #31862](https://github.com/ggml-org/llama.cpp/pull/31862)** — `server`: `--json-schema` is now passed into chat parsing instead of being compiled into a grammar up front. Fixes #29006 and supersedes #31809/#29066. **Behavioral change** for anyone relying on the old schema-derived grammar: the grammar is no longer built ahead of the generation prompt, so reasoning rules and prompt-aware parsing now apply.
- **[b12854 / #32831](https://github.com/ggml-org/llama.cpp/pull/32831)** — `common`: KV-cache arg parser shared with `llama-bench`; `llama-bench` now supports `f32` caches (previously silently unsupported due to duplicated parsing code).
- **[b12849 / #33227](https://github.com/ggml-org/llama.cpp/pull/33227)** — `hip`: fix `CU_CHECK` macro shadowing that caused an infinite loop with the VMM pool.
- **[b12844 / #33275](https://github.com/ggml-org/llama.cpp/pull/33275)** — `gemma4`: corrected 12B model size label (cosmetic).

No config-migration requirements; all changes are additive or fix-only.

## 3. New Model & Hardware Support

- **MiniCPM5 MoE** — [b12847 / #32644](https://github.com/ggml-org/llama.cpp/pull/32644): full runtime + conversion support, including DSpark startup options and preserved HF BOS handling. Related in-flight work recovers MiniCPM5 XML tool calls for the Responses API ([#32746](https://github.com/ggml-org/llama.cpp/pull/32746)).
- **WebGPU / scaled-quant MoE experts** — [b12845 / #33266](https://github.com/ggml-org/llama.cpp/pull/33266): MUL_MAT and MUL_MAT_ID now apply weight scale on WebGPU. Since #28898 such ops were rejected by `supports_op`, so NVFP4 experts and Gemma 4's Q8_0 experts were being refused or falling back to CPU.
- **WebGPU flash-attn prefill** — [b12846 / #33192](https://github.com/ggml-org/llama.cpp/pull/33192): faster prefill for `flash_attn`.
- **GCN HIP sparse fattn** — [b12852 / #30370](https://github.com/ggml-org/llama.cpp/pull/30370): sparse flash-attention tile kernel for GCN-class AMD via HIP.
- **CUDA/HIP sparse-tile tuning** — [#32741](https://github.com/ggml-org/llama.cpp/pull/32741) (open): masking kernel optimized for 16-byte loads, more loads in flight, row count in registers, LDS staging; enables and tunes the sparse tile path for RDNA2/3/4 and CDNA1.
- **In progress, not yet landed:** GigaChat 4 (708B-A41B MoE, DSA + GDN hybrid) [#32767](https://github.com/ggml-org/llama.cpp/pull/32767); Spark2.5 DSpark draft support [#31372](https://github.com/ggml-org/llama.cpp/pull/31372); BERT dense output projections for Sentence Transformers embeddings [#33280](https://github.com/ggml-org/llama.cpp/pull/33280); SYCL Gated DeltaNet pending-token replay [#33339](https://github.com/ggml-org/llama.cpp/pull/33339), which previously forced GDN layers onto CPU during speculative decoding.

## 4. Performance & Optimization

- **CPU, 4-bit GEMM:** AVX-VNNI path for `ggml_gemm_q4_K_8x8_q8_K` on Alder Lake+ CPUs that lack AVX-512 — 4-bit weights unpacked once and reused across 16 rows ([#33343](https://github.com/ggml-org/llama.cpp/pull/33343), open).
- **CPU, IQ2/IQ3:** AVX-512 VBMI/VNNI `vec_dot` kernels for IQ2_XXS/XS/S and IQ3_XXS/S, **1.15×–2.3× faster than AVX2** with bit-identical results ([#33331](https://github.com/ggml-org/llama.cpp/pull/33331), open).
- **SYCL, IQ3_S decode:** ESIMD DMMV with optional SLM staging — e.g. IQ3_S, m=17408, n=1, k=5120: ~184 µs/run on master (per PR benchmark table) ([#33154](https://github.com/ggml-org/llama.cpp/pull/33154), open).
- **WebGPU:** prefill speedup for flash attention ([#33192](https://github.com/ggml-org/llama.cpp/pull/33192)); GDN replay split into its own pipeline ([#33289](https://github.com/ggml-org/llama.cpp/pull/33289)).
- **HIP/CUDA:** sparse-tile fattn masking kernel optimizations and RDNA3/4 + CDNA1 tuning ([#32741](https://github.com/ggml-org/llama.cpp/pull/32741)).
- **Known open regression:** Vulkan scaled `MUL_MAT_ID` falls back to CPU for Gemma 4 `ffn_down_exps` since #28898 — reported at **50–70% slowdown** ([#33263](https://github.com/ggml-org/llama.cpp/issues/33263)), and Gemma 4 QAT on Vulkan shows **~60% prefill / ~37% decode drop** since the same commit ([#33246](https://github.com/ggml-org/llama.cpp/issues/33246)).

## 5. Stability & Regressions

Ranked by severity:

1. **`ggml_nbytes()` integer overflow on quantized tensors** ([#33264](https://github.com/ggml-org/llama.cpp/pull/33264), fix PR open) — `ne[0]*nb[0]/blck_size` in unsigned `size_t` wraps for `ne[0]` just above `2^64/type_size`, returning a few bytes for ~10^17-element tensors. This is a **GHSA-96jg validation bypass** and the most serious item today.
2. **Vulkan MoE regression since #28898** — scaled `MUL_MAT_ID` unsupported on Vulkan, `ffn_down_exps` falls back to CPU ([#33263](https://github.com/ggml-org/llama.cpp/issues/33263)); also manifests as Gemma 4 QAT slowdown ([#33246](https://github.com/ggml-org/llama.cpp/issues/33246)). Partial mitigation exists for WebGPU ([#33266](https://github.com/ggml-org/llama.cpp/pull/33266)); no Vulkan fix PR yet.
3. **Vulkan MoE decode underutilizes bandwidth on RDNA4** — engine ~92% busy but only ~25% of typed bandwidth; observed 50–67 tok/s against a ~260–280 tok/s roofline ([#33270](https://github.com/ggml-org/llama.cpp/issues/33270)).
4. **Inkling 2 / Ling 3.x RoPE layout mismatch** — `bailingmoe3` rotates half-split pairs while the model uses adjacent pairs, causing repetition loops at long context; 5 👍 and rising ([#33079](https://github.com/ggml-org/llama.cpp/issues/33079)).
5. **Multi-GPU MoE placement** — default split and `--fit` put all physical weights on device 0; `--n-cpu-moe` only unloads device 0 ([#33040](https://github.com/ggml-org/llama.cpp/issues/33040)).
6. **Vulkan 64-byte alignment assertion** on Intel Arc with Inkling-2-Mini DSpark drafter (`-ngld 99`), first request crashes ([#33228](https://github.com/ggml-org/llama.cpp/issues/33228)).
7. **SYCL `test-backend-ops` failures** — CONV_2D, CPY, ROLL, FLASH_ATTN_EXT ([#28384](https://github.com/ggml-org/llama.cpp/issues/28384)).
8. **Hexagon host hang** after `htp_main_thread` exits on `dspqueue_peek` `AEE_ENOMORE` (v75) ([#30309](https://github.com/ggml-org/llama.cpp/issues/30309)).
9. **`--reasoning-budget` re-arms per thinking block** — budget resets instead of accumulating, so models can think indefinitely ([#32836](https://github.com/ggml-org/llama.cpp/issues/32836)).
10. **Router-mode keep-alive breakage** — child's `Connection: close` is forwarded, causing "other side closed" for keep-alive clients ([#32666](https://github.com/ggml-org/llama.cpp/issues/32666)).
11. **Vulkan/MoltenVK FLASH_ATTN_EXT wrong results** when head size isn't a multiple of subgroup size (RDNA1 + MoltenVK) — closed/stale, but the shuffle-disable workaround remains required ([#30166](https://github.com/ggml-org/llama.cpp/issues/30166)).
12. **CUDA `ggml_unary_inplace`** overwrites out-of-slice padding and skips strided rows across 21 unary ops on H100/L4 ([#33199](https://github.com/ggml-org/llama.cpp/issues/33199)).

Also closed today: ROCm VMM `CU_CHECK` spin-forever (#32105, fixed by b12849), and the `X-Conversation-Id` uncapped resumable-stream memory DoS (#29498).

## 6. What This Means for Application Developers

- **Anthropic-compatible clients get parity.** If you route agents through `/v1/messages`, you can now read per-request `timings` exactly as on the OpenAI paths — useful for latency dashboards and gateway-side load shedding ([#30244](https://github.com/ggml-org/llama.cpp/pull/30244)).
- **Structured output is now prompt-aware.** With `--json-schema` routed through chat parsing, schema-constrained generation respects the actual chat template and reasoning rules. If you had workarounds for schemas breaking under thinking models, they can likely be removed ([#31862](https://github.com/ggml-org/llama.cpp/pull/31862)).
- **MiniCPM5 MoE is usable now**, including startup tuning flags and Responses-API XML tool-call recovery in flight ([#32644](https://github.com/ggml-org/llama.cpp/pull/32644), [#32746](https://github.com/ggml-org/llama.cpp/pull/32746)).
- **Vulkan users on Gemma 4 QAT or scaled-expert MoE should hold or test carefully.** The scaled `MUL_MAT_ID` fallback is a real throughput cliff today; WebGPU has the fix, Vulkan does not. Regression tests against a pre-#28898 build are advisable.
- **Router-mode deployments:** if your gateway uses HTTP keep-alive, watch #32666 — it can surface as intermittent connection resets.
- **Security-conscious deployments:** track #33264; a quantized-tensor size overflow that bypasses a GHSA-96jg check is worth prioritizing once merged.
- **Speculative decoding on SYCL** is still partial — GDN replay ops force CPU fallback until #33339 lands.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-11-30

## 1. Today's Highlights

No new releases landed in the last 24 hours, but the project is deep in a stabilization cycle around the 0.40.18 MLX runner: multiple PRs are targeting prefix-cache over-eviction on Apple Silicon (#20023, #19964, #20012). In parallel, a CUDA backend for Inkling 2 Mini (#19909) and several Metal performance patches signal active expansion of the model/backend matrix. A cluster of parser and renderer correctness fixes (Gemma 4 tool calls, Qwen3-Coder/OLMo3 system messages, phi4-mini JSON) rounds out the day.

## 2. Releases & Breaking Changes

No new releases in the last 24h.

Open API-compat items worth tracking (not breaking yet, but distinct behavior changes):
- **`max_tokens` deprecation**: OpenAI-compat endpoint still lacks `max_completion_tokens` support — [issue #7125](https://github.com/ollama/ollama/issues/7125) (open since 2024, 12 👍).
- **`/v1/chat/completions` error formatting**: wrong-typed `messages` returns raw Go decoder text instead of validator errors — [issue #20005](https://github.com/ollama/ollama/issues/20005), fix PR [#20011](https://github.com/ollama/ollama/pull/20011).
- **`ollama launch` context-window lookup** fails for `:latest:local`-style refs — [issue #20021](https://github.com/ollama/ollama/issues/20021).

## 3. New Model & Hardware Support

- **Inkling 2 Mini CUDA backend** — ports Metal fast paths to discrete NVIDIA GPUs, with an SM120/121 NVFP4 (4-over-6) activation kernel, BF16 tensor-core expert gathers (`qmm_sm80`), and a generic-graph fallback. PR [#19909](https://github.com/ollama/ollama/pull/19909).
- **Video input through llama-server** — adds `videos` fields to the native API, inline `video_url` on the OpenAI-compatible path, and desktop attachments for local multimodal GGUFs. PR [#12962](https://github.com/ollama/ollama/pull/12962).
- **QQ2/Q2_0 resolution bug** — `hf.co/…:Q2_0` pulls `PQ2_0.gguf` via substring match and then fails with a tensor-size overflow. Issue [#19976](https://github.com/ollama/ollama/issues/19976).

## 4. Performance & Optimization

- **MLX prefix cache retention** — `mlxrunner` PRs [#20023](https://github.com/ollama/ollama/pull/20023), [#19964](https://github.com/ollama/ollama/pull/19964), and the closed [#20012](https://github.com/ollama/ollama/pull/20012) target the same regression: an append-only Qwen conversation plateaued at 8,191 cached tokens on `main`; the new branches reach **19,493 cached tokens** on the final turn across both runs. Root cause in [#19994](https://github.com/ollama/ollama/issues/19994) is that retention accounting counts the live KV cache three times.
- **Inkling 2 Mini Metal attention prologue** — reduces threadgroup barriers from 5 (query-only heads) / 9 (QKV heads) via a shader patch. PR [#19995](https://github.com/ollama/ollama/pull/19995).
- **Gemma 4 MTP warm chat TTFT** — experimental path emits the first token with the target model and normal sampler, then resumes speculative decoding on the next step. PR [#20004](https://github.com/ollama/ollama/issues/20004) (issue), related layout-copy fix [#20003](https://github.com/ollama/ollama/issues/20003).
- **Batched Inkling target verification** — reuses expert route metadata across output tiles in wide NVFP4/MXFP8 gathers, runs short target projections in a single tiled dispatch. PR [#20016](https://github.com/ollama/ollama/pull/20016).
- **Batched drafting & recurrent replay** — shares draft forwards/vocab projections across concurrent requests for DFlash2, MTP, and Inkling DSpark. PR [#19769](https://github.com/ollama/ollama/pull/19769).

## 5. Stability & Regressions (ranked by severity)

1. **MLX prefix-cache over-eviction (0.40.18, macOS)** — long chats on 64 GB Macs keep only the first 8,191 tokens despite ~17 GiB free; every turn re-prefills. Issues [#19962](https://github.com/ollama/ollama/issues/19962), [#19819](https://github.com/ollama/ollama/issues/19819). **Fix PRs open**: [#20023](https://github.com/ollama/ollama/pull/20023), [#19964](https://github.com/ollama/ollama/pull/19964).
2. **Windows RTX 5090 runner disconnect during tool calling** — HTTP 500 on `/tokenize` under Open WebUI with native tool-calling. Issue [#19439](https://github.com/ollama/ollama/issues/19439), 16 comments, no fix PR yet.
3. **JSON-schema regression on Windows ROCm (0.40.17 → 0.40.18)** — `Unexpected empty grammar stack after accepting piece: @ (31)`, returns HTTP 200 with empty body. Issue [#19918](https://github.com/ollama/ollama/issues/19918).
4. **OOM regression in 0.4.17** — models that loaded on 0.40.15 now OOM. Issue [#19851](https://github.com/ollama/ollama/issues/19851).
5. **Cloud `beam` drops tool_calls (regression ~Nov 19–20)** — any `tools` array yields empty content, no tool calls. Issue [#19804](https://github.com/ollama/ollama/issues/19804); regression test PR [#20014](https://github.com/ollama/ollama/pull/20014).
6. **Cloud `glm-5.3` endless reasoning / task abort** — works via official Z.AI, fails via Ollama Cloud. Issue [#18193](https://github.com/ollama/ollama/issues/18193) (closed).
7. **Renderer/system-message drop** — Qwen3-Coder, OLMo3, OLMo3-Think renderers keep only the first system message. Issue [#19975](https://github.com/ollama/ollama/issues/19975).
8. **Gemma 4 parenthesized tool calls dropped** — `call:get_budget({})` parsed to empty content, no `tool_calls`. Issue [#20022](https://github.com/ollama/ollama/issues/20022), fix PR [#20025](https://github.com/ollama/ollama/pull/20025).
9. **phi4-mini malformed JSON** for multi-turn `tool_calls` history (missing `}` and `,`). Issue [#19997](https://github.com/ollama/ollama/issues/19997).
10. **`ollama ps` / `/api/ps` misreports size and "100% GPU"** on Windows (RTX 5070 Ti) when the model spills to RAM. Issue [#19996](https://github.com/ollama/ollama/issues/19996), fix PR [#20013](https://github.com/ollama/ollama/pull/20013).
11. **`ollama launch openclaw` clobbers JSON5 config** — replaces `~/.openclaw/openclaw.json` (comments, trailing commas) with an Ollama-only file. Issue [#20018](https://github.com/ollama/ollama/issues/20018), fix PR [#20019](https://github.com/ollama/ollama/pull/20019).
12. **AutoTrust decision models ignore noul `criteria`** — score/noul text never reaches the model. Issue [#19949](https://github.com/ollama/ollama/issues/19949), fix PR [#19968](https://github.com/ollama/ollama/pull/19968).
13. **CLI speech streaming buffers CRLF input** — no paragraph/sentence emission before EOF with Windows line endings. Issue [#20020](https://github.com/ollama/ollama/issues/20020), fix PR [#20026](https://github.com/ollama/ollama/pull/20026).
14. **Modelfile round-trip corrupts `"""` in multiline values**. Issue [#20007](https://github.com/ollama/ollama/issues/20007) (closed), fix PR [#20008](https://github.com/ollama/ollama/pull/20008) (closed).
15. **`seroval` CVEs (CVE-2026-104846, CVE-2026-59940)** in `app/ui/app` — dependency bump PR [#20010](https://github.com/ollama/ollama/pull/20010) (closed).

Also notable: **macOS admin-account "Restart to update"** still broken since Aug 2025 — [issue #11972](https://github.com/ollama/ollama/issues/11972), 28 comments. And a design discussion on **provider-side GPU admission control** for co-tenanted workloads — [issue #19957](https://github.com/ollama/ollama/issues/19957).

## 6. What This Means for Application Developers

- **Pin your macOS version if you rely on long-context MLX chats.** The 0.40.18 cache-eviction bug silently degrades multi-turn latency on 64 GB Macs; the fix is not yet landed, so upgrading is not recommended until #20023 merges.
- **Tool-calling on Windows + NVIDIA is fragile right now.** If you're on RTX 50-series with Open WebUI or another native tool-calling client, expect intermittent 500s on `/tokenize` (#19439) and JSON-schema failures on ROCm (#19918). Prefer `0.40.15`-era builds or route tool calls through a non-Ollama runtime until fixes ship.
- **Guard your tool-call parsing.** Gemma 4 can emit `call:name({})` and phi4-mini can emit malformed `tool_calls` history JSON; both are being patched, but defensive parsing on the client side is warranted today.
- **Cloud passthrough is not a drop-in for local.** `beam:cloud` currently drops tool calls entirely under any `tools` array (#19804) — if your agent depends on function calling, keep it on a local model or a direct provider until the regression test in #20014 lands with a fix.
- **Multi-system-message prompts are unsafe on several renderers.** Qwen3-Coder and OLMo3 variants silently discard later system turns (#19975). If you're appending system instructions mid-conversation, consolidate them into the first system message.
- **Inkling 2 Mini is coming to CUDA.** The backend in #19909 is the leading signal that this architecture will be a first-class citizen on NVIDIA hardware alongside Metal — worth planning for if you're standardizing agent workloads on a single model family.
- **Expect movement on `ollama launch` and OpenClaw integration.** The JSON5 config clobber (#20018) and `:latest:local` context-window lookup (#20021) are both user-visible for anyone wiring Ollama into IDE agents; fixes are queued.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-11-30

## 1. Today's Highlights

No new releases landed in the last 24h, but the issue tracker remains extremely active (58 updated issues, 360 updated PRs). The dominant themes are **Rust gateway maturation** (Prometheus metrics migration, native model-id reads, cost discount config) and **cross-provider translation correctness** — Gemini/Vertex pass-through regressions, `/v1/responses` field leakage, and Anthropic streaming retry semantics all saw activity today. A notable cluster of A2A gateway bugs (spend logging, SSRF validation coverage, JSON-RPC envelope conformance) was also refreshed.

## 2. Releases & Breaking Changes

No releases in the last 24h. Two upgrade-path issues worth noting for operators on recent versions:

- **1.111.0 proxy with DB fails to start on prisma 0.15** — `prisma.builder` import missing; backport of #54416 to 1.111.x requested. ([#54951](https://github.com/BerriAI/litellm/issues/54951))
- **Gemini (vertex_ai) pass-through regression between v1.81.0 and v1.81.3** — default fallbacks applied incorrectly; still open and stale. ([#20727](https://github.com/BerriAI/litellm/issues/20727))

## 3. New Model & Hardware Support

- **GMI Cloud `tencent/hy4-flash`** added to the cost map (1M max input; 7e-08 / 2.81e-07 per-token in/out). ([#53484](https://github.com/BerriAI/litellm/pull/53484))
- **Grounder search provider** proposed as a new web-search backend for agent tooling. ([#55132](https://github.com/BerriAI/litellm/pull/55132))
- **0G Private Computer** proposed as a named OpenAI-compatible provider (`0g/<model>` for chat and responses). ([#52499](https://github.com/BerriAI/litellm/pull/52499))
- **Amazon Nova & Maritalk streaming** fixed via `acompletion` forwarding on the `openai_like` route. ([#55133](https://github.com/BerriAI/litellm/pull/55133))

## 4. Performance & Optimization

- **Prometheus metrics recording moved into the Rust gateway** — gateway logger + `prometheus` crate, stacked on the proxy failure-hook metadata fix. Native Rust metrics should reduce Python-side overhead on the hot path. ([#53712](https://github.com/BerriAI/litellm/pull/53712), [#53712 follow-up #55118](https://github.com/BerriAI/litellm/pull/55118), [#55070](https://github.com/BerriAI/litellm/pull/55070))
- **Streaming usage rebuild skipped when token counting is disabled** — avoids partial usage reconstruction overhead mid-stream, validated against a controlled 20,000-chunk cut. ([#54820](https://github.com/BerriAI/litellm/pull/54820))
- **Claude Code model-id lookups consolidated into a single Rust crate** with native reads, reducing Python round-trips on headless runs. ([#55075](https://github.com/BerriAI/litellm/pull/55075), [#54974](https://github.com/BerriAI/litellm/pull/54974))

## 5. Stability & Regressions

Ranked by severity:

1. **1.111.0 proxy won't start with DB configured** (prisma 0.15 `No module named 'prisma.builder'`) — blocks any pip-installed deployment on 1.111.0 with a database. Backport PR requested. ([#54951](https://github.com/BerriAI/litellm/issues/54951))
2. **Gemini thought signatures / foreign function-call IDs leak via `/v1/responses`** into non-Gemini providers — cross-provider tool-calling corruption; open. ([#38270](https://github.com/BerriAI/litellm/issues/38270))
3. **Gemini reasoning content leaks into `output_text`** at `reasoning.effort=medium|high`, breaking strict `json_schema` outputs. ([#36929](https://github.com/BerriAI/litellm/issues/36929))
4. **Provider-specific `usage` fields leak into the response body** — response shape varies by which deployment served the request under failover; contract instability for clients. ([#38967](https://github.com/BerriAI/litellm/issues/38967))
5. **Anthropic `/v1/messages` → Responses transform drops `tool_result` blocks containing `tool_reference`** — breaks Claude Code deferred MCP tool search with 500s after retries. ([#36540](https://github.com/BerriAI/litellm/issues/36540))
6. **Anthropic stream retried after `message_start`** — fix PR open to stop retrying once stream commitment begins. ([#55091](https://github.com/BerriAI/litellm/pull/55091))
7. **A2A spend logs silently drop calls** reusing a JSON-RPC `id` (PK collision with `skip_duplicates`); related JSON-RPC envelope and SSRF-validation gaps also open. ([#49424](https://github.com/BerriAI/litellm/issues/49424), [#49869](https://github.com/BerriAI/litellm/issues/49869), [#49622](https://github.com/BerriAI/litellm/issues/49622))
8. **Tag spend counters not reseeded from durable DB** — stale cache can understate balances or double-count under concurrency. ([#35538](https://github.com/BerriAI/litellm/issues/35538))
9. **Callable callback reuse crashes SDK requests after first call** — fix PR open. ([#55129](https://github.com/BerriAI/litellm/pull/55129))
10. **Bedrock rerank ignored `return_documents`** (closed) and **cost-based routing ignored `cache_read_input_token_cost`** (closed) — both resolved today. ([#38006](https://github.com/BerriAI/litellm/issues/38006), [#38064](https://github.com/BerriAI/litellm/issues/38064))

## 6. What This Means for Application Developers

- **Pin your Prisma and proxy versions together.** If you run LiteLLM with a database, avoid upgrading blindly to 1.111.0 until the prisma backport lands — startup will fail.
- **Response-shape instability is a real hazard** if you route across providers with failover enabled (issues #38967, #38270). Normalize `usage` and strip provider-private fields client-side rather than trusting pass-through, especially on `/v1/responses`.
- **Claude Code / MCP tool-search users on non-Anthropic backends** should expect intermittent 500s on turns invoking `ToolSearch` until #36540 is fixed.
- **A2A and spend-tracking users**: audit logs for dropped rows (JSON-RPC id collisions) and do not expose `/v1/agents` broadly — `static_headers` are returned unmasked to admins (#49430).
- **On the positive side**, the Rust gateway work (native metrics, native model-id reads, cost-discount application) trends toward lower Python overhead and more consistent cost accounting — worth tracking for teams running high-throughput proxy fleets.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-11-30

## 1. Today's Highlights

No new releases landed, but the PR queue is extremely active: Daniel Han (danielhanchen) merged or opened ~15 optimization PRs in 24h covering FSDP2 sharding, optimizer state offload, GRPO correctness, pipeline parallelism, and MoE tensor/expert parallelism. Several correctness and test-infrastructure bugs on `main` (encoding guards, risky-loader lint, faked ROCm arch) were fixed same-day. On the user side, 13 issues were updated, dominated by Studio UI/RAG bugs and one potentially serious `nvfp4` GGUF loading regression between `v0.1.919-beta` → `v0.1.925-beta`.

---

## 2. Releases & Breaking Changes

No releases in the last 24h. However, one **user-visible regression across betas** deserves attention:

- **[#20277](https://github.com/unslothai/unsloth/issues/20277) — `nvfp4` GGUF load failure after upgrade.** A model that loaded on `v0.1.919-beta` now fails on `v0.1.925-beta` with:
  `tensor 'blk.0.attn_qkv.weight' of type nvfp4 requires a weight scale, but 'blk.0.attn_qkv.scale' is missing; re-convert the model`
  This looks like a loader/scale-handling change in the beta line. No fix PR referenced yet — **verify your nvfp4 GGUFs before rolling forward**.

---

## 3. New Model & Hardware Support

- **[#20307](https://github.com/unslothai/unsloth/issues/20307)** — MiniMax-H3-Image GGUF is incorrectly flagged `image-diffusion-unsupported` and hidden from the Studio Images catalog, yet loads and generates fine on Apple Silicon. Metadata/allowlist bug rather than a true capability gap.
- **[#20345](https://github.com/unslothai/unsloth/pull/20345)** — MiniMax-H3 **video** cold-start improvements on L4 (see §4); part of the ongoing H3 video support rollout in Studio.
- **[#20337](https://github.com/unslothai/unsloth/pull/20337)** — Test harness fix so faked CUDA archs also drop the `+rocm` tag; prevents ROCm hosts from being misclassified by `_gemv_rows_cap` / `is_rocm_torch`. Improves ROCm CI fidelity.
- **[#20347](https://github.com/unslothai/unsloth/pull/20347)** — QAT distillation gains opt-in `candidate_k` (teacher top-K KD), requires `unsloth-zoo#3027` (`fused_linear_jsd(..., candidate_k=K)`).

---

## 4. Performance & Optimization

Concrete numbers from landed/in-flight PRs:

- **[#20348](https://github.com/unslothai/unsloth/pull/20348) — Optimizer state zero-copy offload** (`UNSLOTH_OFFLOAD_OPTIMIZER_STATE_ZERO_COPY=1`): skips the device ring staging for pinned host optimizer state. Opt-in.
- **[#20340](https://github.com/unslothai/unsloth/pull/20340) — FSDP2 fp16 all-gather of fp32 decoder Linears.** On Kaggle 2×T4: **−23% s/step (Qwen3-1.7B)**, **−12% (0.6B)**, bitwise unchanged.
- **[#20329](https://github.com/unslothai/unsloth/pull/20329) — FSDP2 layer-major gradient accumulation windows.** With `grad_accum=N`, cuts `2·N·L` all-gathers to one per unit per pass.
- **[#20346](https://github.com/unslothai/unsloth/pull/20346) — TP/EP MoE sorted accumulate.** Fixes non-determinism in TP=2 / EP=2 (Inkling-2-Mini on 2×T4); runs now bit-for-bit repeatable.
- **[#20351](https://github.com/unslothai/unsloth/pull/20351) & [#20345](https://github.com/unslothai/unsloth/pull/20345) — MiniMax-H3 video cold start −17.9% on L4** by reading the text encoder into page cache while int8 GEMM/attention races run.
- **[#20342](https://github.com/unslothai/unsloth/pull/20342) — AsyncGRPO concurrent reward grading** in the rollout loop (removes serialization on slow env graders like OpenAI-backed ones).
- **[#20338](https://github.com/unslothai/unsloth/pull/20338) — CPU AdamW step under grad accumulation** (`UNSLOTH_CPU_OPTIMIZER_STEP=1`), keeps no GPU gradient resident.
- **[#20344](https://github.com/unslothai/unsloth/pull/20344) / [#20330](https://github.com/unslothai/unsloth/pull/20330)** — `UNSLOTH_GC_KEEP_LAYERS="auto"` margin now sized against fraction-capped memory, not full card.
- **[#20335](https://github.com/unslothai/unsloth/pull/20335) — Interleaved 1F1B keep-layers planner** for ranks holding multiple pipeline stages.

---

## 5. Stability & Regressions (ranked by severity)

1. **HIGH — [#20277](https://github.com/unslothai/unsloth/issues/20277): nvfp4 GGUF load failure** on `v0.1.925-beta`. Breaks previously working models; no fix PR yet.
2. **HIGH — [#20305](https://github.com/unslothai/unsloth/issues/20305): Context-length compaction can lose the entire conversation** on very long turns (Studio web UI, Manjaro). Data-loss class bug; no fix yet.
3. **MEDIUM — [#20045](https://github.com/unslothai/unsloth/issues/20045) (CLOSED): MLX model picker loaded local unquantized FP16 with 4-bit runtime quantization** in Studio — silent precision/behavior mismatch. Now closed.
4. **MEDIUM — [#20349](https://github.com/unslothai/unsloth/issues/20349) / PR [#20350](https://github.com/unslothai/unsloth/pull/20350): Studio RAG indexes PowerPoint chart dates as Excel serial numbers.** Fix PR open (1900/1904 epoch handling).
5. **LOW — Main-branch CI red items, fixed same-day:**
   - [#20351](https://github.com/unslothai/unsloth/pull/20351) — encoding guards in Studio H3 video (`/proc/self/maps`, `smaps` as UTF-8 + surrogateescape).
   - [#20343](https://github.com/unslothai/unsloth/pull/20343) — layer-major FSDP2 trainer worker report as UTF-8.
   - [#20341](https://github.com/unslothai/unsloth/pull/20341) — risky-loader lint (dynamic `__import__`) in `_layer_major_fsdp2.py`.
   - [#20337](https://github.com/unslothai/unsloth/pull/20337) — faked CUDA archs leaking ROCm tag to hosts.
6. **LOW — UX/functional issues:** [#20155](https://github.com/unslothai/unsloth/issues/20155) chat image swap unreachable without an image model loaded; [#19590](https://github.com/unslothai/unsloth/issues/19590) offscreen start (closed); [#20193](https://github.com/unslothai/unsloth/issues/20193) Arch Linux native packaging; [#20240](https://github.com/unslothai/unsloth/issues/20240) LAN/Remote restart + VPN address refresh; [#20284](https://github.com/unslothai/unsloth/issues/20284) time-zone offset in chat timestamps (fix PR [#20352](https://github.com/unslothai/unsloth/pull/20352) open).

---

## 6. What This Means for Application Developers

- **Pin your beta, especially for nvfp4.** If you ship quantized nvfp4 GGUFs, hold at `v0.1.919-beta` until #20277 is resolved, or re-convert with a scale-aware tool. Validate in CI before upgrading.
- **Long-chat apps should defend against #20305.** If you run agents with hour-long turns, keep server-side conversation state or backups — Studio’s compaction path can currently drop the whole turn history.
- **FSDP2 / multi-GPU users get real wins.** −23% step time on T4 sharded runs (#20340) and deterministic TP/EP MoE (#20346) are worth rebasing onto if you train on non-bf16 accelerators or need reproducible runs.
- **RL/agent trainers:** AsyncGRPO now grades rewards concurrently (#20342) — beneficial for environments with slow external graders. GRPO KL correctness fix (#20332) means fresh-adapter KL is now ~0 as expected, so your early-training metrics will shift.
- **Studio as a platform is maturing but rough at edges.** RAG parsers, image/video catalogs, LAN/VPN access, and timestamp UX all have open bugs — plan for version pinning and expect churn in the `unsloth studio` surface.
- **ROCm users:** CI fidelity improvements (#20337) mean regressions on AMD will be caught earlier; still validate local builds against your HIP version.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*