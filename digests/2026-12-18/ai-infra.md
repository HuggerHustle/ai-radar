# AI Infrastructure Digest 2026-12-18

> Generated: 2026-12-18 00:24 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Digest
**Date:** 2026-12-18 | **Projects:** vLLM, SGLang, llama.cpp, Ollama, LiteLLM, Unsloth

---

## 1. Ecosystem Overview

The AI infrastructure stack continues to stratify clearly along layer boundaries, with each project consolidating around its natural domain: vLLM and SGLang as datacenter serving engines, llama.cpp and Ollama as local/edge runtimes, LiteLLM as the gateway/control plane, and Unsloth as the fine-tuning/training surface. Today's activity shows **two dominant gravitational pulls**: (a) **RL/post-training and agentic workload integration** moving from "patched-in" to first-class across vLLM, SGLang, and Unsloth; and (b) **hardware-diversity hardening** as ROCm (gfx950/gfx1201/gfx1151), Intel XPU, SM12x NVFP4, and Apple Silicon all demand divergent kernel paths. Meanwhile, stability reports cluster around the same fault lines everywhere — memory leaks and quant-format refusals (Ollama, LiteLLM), KV-cache correctness (llama.cpp, Unsloth), and backend-specific nondeterminism (llama.cpp SYCL/Vulkan, SGLang ROCm). No major version releases landed today; the field is in a consolidation-and-hardening phase rather than a feature-launch phase.

---

## 2. Activity Comparison

| Project | Issues touched (24h) | PRs touched (24h) | Release status | Notes |
|---|---|---|---|---|
| **vLLM** | 138 | 500 | No release | Dominated by kernel/backend work + RL RFCs; config-surface cleanup in flight |
| **SGLang** | Multiple (roadmap-heavy) | Heavy (mem_cache, digest, unified-radix) | No release | Two roadmap issues with 30+ comments (§39499, §53203) |
| **llama.cpp** | Active | Active | **11 builds in 24h** (b13411–b13435) | Highest release velocity of the group |
| **Ollama** | Active | Active | **v0.40.24-rc0** | MolmoWeb2 support; quant-loader hard-reject regressions |
| **LiteLLM** | Active | Active (security backport series PRs #59546–#59551) | **v1.113.6, v1.112.8** (+6 backport branches) | Two patch releases; P1 memory-leak issue open |
| **Unsloth** | Active | Active (Studio PR wave) | **v0.1.936-beta** (+0.933→0.935 churn) | 26 app connectors; high version churn |

**Reading:** llama.cpp and Ollama lead on release cadence; LiteLLM leads on patch/backport discipline; vLLM and SGLang carry the most PR throughput by volume. Unsloth is the most volatile — four betas in the window with version-specific regressions.

---

## 3. Model Support Race

| Project | New models shipped/announced today | Architectures in flight |
|---|---|---|
| **vLLM** | Intel XPU Inkling 2 (#70721); L40S FP8 blockwise config; SM12x NVFP4 | Qwen3.8-Flash-Next, Qwen3.8-2.4T-A95B, ERNIE 5.5, DeepSeek-V4 family, ViT full CUDA Graph |
| **SGLang** | Block-diffusion/dLLM roadmap (#39499); Physical AI/Robotics stack (#53203); Apple Silicon MLX path | dVLA, WAM, world models, sparse-attention frontier models via OOT plugin RFC |
| **llama.cpp** | **Aion Instruct (landed)**; Mistral NemoChonk Nano/Flash (conv+vision+DSA+MTP); Granite Docling V2; Qwen4-EXP hardening | NemoChonk MTP-in-main-GGUF; T-Head PPU backend request |
| **Ollama** | **MolmoWeb2 (2B/4B/9B/27B)** — browser agents | `box`/`boxes` types for d1-2B/Omni; OpenAI audio endpoints |
| **LiteLLM** | Gemini Decision 2 on Vertex; 0G Private Computer (TEE); Gemini Live translation | Vertex AI coverage expansion; A2A protocol fidelity |
| **Unsloth** | oMLX/Splash on macOS (request); Intel NPU coexistence (closed) | GLM 5.3 Flash on NIM; DGX Spark/GB10 aarch64 |

**Who is ahead:** vLLM leads on *datacenter breadth* (multiple hardware backends × multiple frontier model families), llama.cpp leads on *conversion velocity* (landed Aion + NemoChonk pipeline in one window), and Ollama is fastest to *productize* a novel modality (MolmoWeb2 browser-agent, screenshot-driven). SGLang is making the boldest *category bet* — diffusion-language models and robotics — but those are roadmap, not shipped.

---

## 4. Performance Frontier

| Optimization axis | Most active project(s) | Representative work |
|---|---|---|
| **KV cache / paged attention** | vLLM, SGLang, llama.cpp | NIXL bidirectional pull (#75138), prefix-cache snapshot mode (#74749); SGLang unified mem_cache retraction backup (#58896); llama.cpp KV-exhaustion preempt-and-recompute (#33562), shared-prefix reuse across slots (#32358) |
| **Quantization** | vLLM, llama.cpp, Ollama, Unsloth | SM12x NVFP4, L40S FP8 blockwise; llama.cpp degrade-one delta-KL auto-allocation (#33794); Ollama refusing NVFP4/FP8 without per-tensor scale; Unsloth INT8-ConvRot on Turing (#24281) |
| **Batching / scheduling** | vLLM, SGLang | vLLM adaptive prefill time budget (#67811); SGLang DP routing eager-fallback cost warning (#53431); llama.cpp preempt-not-error |
| **Distributed serving** | vLLM, SGLang, LiteLLM | vLLM TP=8 hang (#41530), PD disaggregation (NIXL, Mooncake); SGLang PD-disagg last-KV-send (#58966), hicache L1→L2→L3 (#53712); LiteLLM shared_session cross-talk fix (#59543) |
| **Kernels (backend-specific)** | vLLM, llama.cpp, Unsloth | ROCm MoE `masked_fill_` in-place (#73653), RDNA3 W4A16 grouped GEMM (#68201), Triton tensor-descriptor adoption (#42545); llama.cpp RDNA3 MMQ register-spill fix (#31751), Metal Gate/Up/SwiGLU fusion (#34973); Unsloth FlexAttention backward split, 22% faster / 4.9 GiB less at 32K (#24267) |
| **CPU/MoE threading** | llama.cpp, Unsloth | Unsloth M5 Pro/Max "Super + half Performance cores" threading (#24257) |

**Concentration pattern:** The **KV-cache layer is the hottest shared frontier** across all serving engines — every project touched it today. **Quantization is the second axis**, but the emphasis diverges: vLLM/llama.cpp optimize it, Ollama is *refusing* unsupported formats, and Unsloth is *adapting* loads to avoid re-quantization. Kernel work is heavily backend-fragmented — no project has a single unified kernel path across ROCm/NVIDIA/Intel/Apple.

---

## 5. Layer Positioning

| Layer | Project(s) | Primary job | Today's signal |
|---|---|---|---|
| **Datacenter serving engine** | **vLLM, SGLang** | High-throughput multi-tenant inference; TP/EP, PD-disaggregation, prefix caching | Both pushing toward RL/post-training and agent-interleaved-turn workloads; kernel backends diversifying (NVIDIA/ROCm/XPU) |
| **Local / edge runtime** | **llama.cpp, Ollama** | Single-node or small-fleet inference; GGUF-centric; hardware-agnostic | llama.cpp = conversion engine + reference kernels; Ollama = consumer product layer (MolmoWeb2, agent runtime) |
| **LLM gateway / control plane** | **LiteLLM** | Routing, auth, spend tracking, guardrails, provider translation across clouds | Cost telemetry blind spots, memory leaks, and multi-tenant isolation are the current pain; backport series shows enterprise LTS focus |
| **Fine-tuning / training** | **Unsloth** | LoRA/QLoRA fine-tuning, Studio UI, data prep | Pivoting hard into **agentic tool surface** (26 connectors, @mention skills) — blurring the training/serving boundary |
| **Router (specialized)** | sgl-router (within SGLang) | Gateway loopback over `sglang.api.v1`, llm-d integration | RFC #55024 signals SGLang moving up the stack to compete at the gateway layer |

**Key observation:** The boundaries are softening. Unsloth is absorbing agent runtime features; SGLang is building a router; vLLM is shipping a Rust frontend (#68784) and `GrpcLlm` external-gateway topology (#71356). LiteLLM's moat is ecosystem breadth (providers, guardrails, spend), not raw inference perf — and that moat is being tested by engines growing their own frontends.

---

## 6. Trend Signals

**Trend 1 — RL/post-training is becoming first-class, not patched-in.**
vLLM's RFC cluster (#69590 fault tolerance, #75289 vocab-parallel top-k logprob, #74114 weight-checker, #68777 monkey-patch elimination) is the clearest signal that the serving engine is being redesigned around post-training loop requirements. SGLang's block-diffusion and Physical AI roadmaps extend the same logic to non-AR generation. **Watch:** RL framework integration stability will move from "expect to patch vLLM" to "expect vLLM to patch yourself" — a meaningful shift for teams building on TRL/OpenRLHF/verl.

**Trend 2 — Agentic workloads are reshaping the cache layer.**
Interleaved-turn prefix reuse (vLLM #75394, #74749), prompt-sharing across slots (llama.cpp #32358), and HiCache routing correctness (SGLang #48261) all target the *same* agent loop pattern: many short turns reusing a long system/lore prefix. Unsloth's lorebook-induced 99.9% → 4.3% prefix-cache collapse (#24132) is the counterexample — small edits to cached prefixes can wipe reuse. **Watch:** prefix-cache *invalidation semantics* are becoming a first-class API concern; expect more explicit cache-miss diagnostics.

**Trend 3 — Quant-format fragmentation is now a compatibility risk.**
Ollama's hard rejection of NVFP4/FP8 GGUFs without per-tensor scale (#20637) and F8_E4M3 (#20636), alongside llama.cpp's changing auto-quant type allocation (#33794), means **quant formats are no longer portable across runtimes by default**. Enterprises pinning quantized weights need a validation matrix per runtime × per quant type. **Watch:** expect an explicit "quant compat" spec or conformance suite to emerge.

**Trend 4 — Hardware diversification is the top source of hard failures.**
SM80/A100 DSA hard-fail (vLLM #66960), RDNA4 head_dim=256 FA breakage (llama.cpp #30884), RDNA wave32 KV corruption (SGLang #58514), gfx1151 determinism shortfall (#48968), and AMD/Windows MoE throughput regressions (Unsloth #22854, #24172) all share a pattern: **one backend path was removed or assumed for another**. **Watch:** backend-conditional feature availability matrices are becoming a deployment-planning necessity, not an afterthought.

**Trend 5 — Gateway-layer operational debt is compounding.**
LiteLLM's P1 memory leak (~28–72 KiB/req, #58546), Prisma reconnect failures (#26886), and the six-branch security backport series indicate that the control plane is now the **highest-risk component** in many stacks — not the inference engines. **Watch:** for teams at scale, gateway memory profiling and per-request cost accounting should be first-class observability, not an afterthought.

**Trend 6 — Config-surface cleanup is coming.**
vLLM's env-var-to-config migration RFC (#25700), SGLang's error-suppression fix for `--max-prefill-tokens` (#54479), Ollama's `OLLAMA_HOST` scheme case-sensitivity bug (#20612), and llama.cpp's `llama serve` → service-mode behavioral break (#34350) all point to the same maturity moment: **the "env-var-and-flags" era is ending**. **Watch:** expect breaking config migrations across 2027; bake a "config snapshot + diff" step into upgrade runbooks now.

**What application/agent developers should do this week:**
1. **Pin versions before upgrading** if you serve NVFP4/FP8 (Ollama), run v1.114.0 with `-latest` aliases (LiteLLM), or are on AMD/Pascal hardware (Unsloth, Ollama).
2. **Treat prefix-cache invalidation as a design constraint**, not an optimization — volatile content belongs *after* the cached prefix.
3. **Audit tool-call parsers** for delimiter-in-argument truncation (Ollama's fix PR wave) and reasoning-tag injection (Unsloth #23604 — a prompt-injection-shaped risk).
4. **Assume gateway is the leak risk** — set memory headroom and RSS-based autoscaling on LiteLLM proxy pods.
5. **For agent workloads with interleaved turns**, SGLang and vLLM are both shipping the primitives you need; track nightly images rather than waiting for tagged releases.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-18

## 1. Today's Highlights

No releases landed in the last 24 hours, but activity remains high: 138 issues and 500 PRs were touched. Thematically, the day is dominated by **multi-backend kernel work** (ROCm gfx950/gfx1201 MoE and KV-cache optimization, Intel XPU model bring-up, NVIDIA SM12x NVFP4), **KV-connector / disaggregation maturity** (NIXL bidirectional pull, Mooncake fault isolation, prefix-cache snapshot mode), and a growing cluster of **RL/post-training integration RFCs** (aux outputs, fault tolerance, weight-checker architecture, patch burn-down).

## 2. Releases & Breaking Changes

None. No new releases were published in the last 24 hours. One documentation-level policy decision worth noting for integrators: the `--lm-head-config` proposal is being replaced by `--quantization-config.lm_head` / `draft_lm_head` ([#68711](https://github.com/vllm-project/vllm/issues/68711)), and the environment-variable reduction RFC continues to progress ([#25700](https://github.com/vllm-project/vllm/issues/25700)) — both signal that config-surface cleanup, not immediate breakage, is the current direction.

## 3. New Model & Hardware Support

- **Intel XPU — Inkling 2**: Standalone XPU implementation (`Inkling2LoopForConditionalGeneration`, DSpark, vision encoder, Xe2 attention) with NVFP4/MXFP8 MoE, added without modifying the NVIDIA path. [PR #70721](https://github.com/vllm-project/vllm/pull/70721)
- **Transformers backend — ERNIE 5.5 / DeepSeek-V4 family**: RFC tracking backend gaps for sparse and compressed-attention models (`--model-impl transformers`). [Issue #72770](https://github.com/vllm-project/vllm/issues/72770)
- **ViT full CUDA Graph**: RFC tracker targeting Qwen3-VL, Qwen3.5, GLM-V, Kimi K2.5 vision towers in production serving. [Issue #38175](https://github.com/vllm-project/vllm/issues/38175)
- **SM80/A100 sparse attention regression**: Since the Triton MLA-sparse fallback was removed, DeepSeek-V3.2 / GLM-5.x DSA models hard-fail at engine init on Ampere with no selectable backend. [Issue #66960](https://github.com/vllm-project/vllm/issues/66960) — see Section 5.
- **Quantization coverage**: FP8 blockwise config added for NVIDIA L40S (E=128, N=768) exercised by Qwen3-30B-A3B-FP8 at TP=1. [PR #75393](https://github.com/vllm-project/vllm/pull/75393); PRQ/NVFP4 on SM12x continues in a combined PR. [PR #72785](https://github.com/vllm-project/vllm/pull/72785)

## 4. Performance & Optimization

**Landed or in-review, with numbers where available:**

- **ROCm MoE micro-optimization**: `masked_fill` → `masked_fill_` for in-place route-major permuted index fill removes one redundant `__amd_rocclr_copyBuffer` per MoE layer per decode step. [PR #73653](https://github.com/vllm-project/vllm/pull/73653)
- **Qwen3.8-Flash-Next on MI355X (gfx950)**: Ongoing tracker for GatedDeltaNet + QuerySparse Attention + MXFP4 MoE; lands as stacked PRs. [Issue #59575](https://github.com/vllm-project/vllm/issues/59575)
- **Qwen3.8-2.4T-A95B on MI355X**: Parallel optimization tracker. [Issue #57149](https://github.com/vllm-project/vllm/issues/57149)
- **Amazon-FMR Ergo MXFP4 on gfx950**: TP8 + EP8, DSpark k=8 performance plan. [Issue #73716](https://github.com/vllm-project/vllm/issues/73716)
- **fused CuTeDSL MoE backend for Qwen3.8-Flash-Next NVFP4** on DEP2/4/8, enabled by default. [PR #72606](https://github.com/vllm-project/vllm/pull/72606)
- **RDNA3 W4A16 MoE**: WMMA grouped GEMM for int4-weight MoE prefill and batched decode (`--moe-backend rdna3_int4`) for batches ≥ 16 tokens, Triton WNA16 below that. [PR #68201](https://github.com/vllm-project/vllm/pull/68201)
- **L40S FP8 blockwise config** reduces MoE kernel latency for Qwen3-30B-A3B-FP8. [PR #75393](https://github.com/vllm-project/vllm/pull/75393)
- **Batch invariance**: Active tracker for determinism work stemming from Thinking Machines' nondeterminism analysis. [Issue #27433](https://github.com/vllm-project/vllm/issues/27433)

**In-progress infrastructure:**

- **NIXL KV-connector**: Bidirectional pull with CPU buffers on CUDA ([PR #75138](https://github.com/vllm-project/vllm/pull/75138)); reuse of staged host prefixes across interleaved turns ([PR #75394](https://github.com/vllm-project/vllm/pull/75394)).
- **Prefix-cache snapshot mode** (`--prefix-caching-mode snapshot`): opt-in unified attention+Mamba cache indirection. [PR #74749](https://github.com/vllm-project/vllm/pull/74749)
- **Adaptive prefill time budget**: Opt-in prompt-time admission, disabled by default. [PR #67811](https://github.com/vllm-project/vllm/pull/67811)
- **Triton tensor-descriptor adoption** for vLLM kernels. [Issue #42545](https://github.com/vllm-project/vllm/issues/42545)
- **CI Docker layer restructuring**: Stack of PRs to slash per-commit pull size (e.g., −1.7 GB / 10.9 GB) and share layers between CUDA test and release images. [#69985](https://github.com/vllm-project/vllm/pull/69985), [#69986](https://github.com/vllm-project/vllm/pull/69986), [#69987](https://github.com/vllm-project/vllm/pull/69987), [#75351](https://github.com/vllm-project/vllm/pull/75351)

## 5. Stability & Regressions

Ranked by severity:

1. **TP=8 worker hang → EngineDeadError (DeepSeek-V4-Pro, MTP speculative decoding)** — Sampler RPC timeout on tensor-parallel workers; hard failure with no recovery. [Issue #41530](https://github.com/vllm-project/vllm/issues/41530)
2. **SM80/A100 DSA sparse models hard-fail at engine init** — No selectable backend since the Triton fallback removal; affects DeepSeek-V3.2, GLM-5.x. [Issue #66960](https://github.com/vllm-project/vllm/issues/66960)
3. **Extensible KV cache — ~44% decode slowdown on gfx1201 (Radeon AI PRO R9700, Gemma-4 W4A16)** — Reported regression vs. baseline. [Issue #69742](https://github.com/vllm-project/vllm/issues/69742)
4. **Mooncake EC reservation failure cascades** — One failed image reservation can drop the rest of the batch, losing images from other requests. Fix PR open. [PR #75336](https://github.com/vllm-project/vllm/pull/75336)
5. **DeepSeek-V4 load failure on RTX PRO 6000 (Blackwell, cu130)** — Image-specific; tagged stale but unresolved. [Issue #40821](https://github.com/vllm-project/vllm/issues/40821)
6. **FlashInfer CuTeDSL warmup on autotune cache hit** — Cached winners not warmed, risking first-request latency spikes. Fix PR open. [PR #72627](https://github.com/vllm-project/vllm/pull/72627)
7. **Tiered offloading: incorrect transfer-time computation** — Per-task times summed despite overlap; current consumers mask it via `n_tasks=1`. Fix PR open. [PR #75131](https://github.com/vllm-project/vllm/pull/75131)
8. **KV offload `/dev/shm` leak after crash** — Orphaned regions surviving process death. Cleanup PR open. [PR #73343](https://github.com/vllm-project/vllm/pull/73343)

Also noted: DeepSeek-V4-Flash garbled output was **closed** ([Issue #43416](https://github.com/vllm-project/vllm/issues/43416)).

## 6. What This Means for Application Developers

- **If you serve Qwen3.8-Flash-Next or Qwen3.8-2.4T on MI355X**, expect meaningful MoE and attention gains in the near term — the AMD optimization trackers are active and landing as incremental PRs, so watch nightly images rather than waiting for a tagged release.
- **Do not deploy sparse-attention DeepSeek-V3.2 / GLM-5.x on A100/SM80 today** — this is a hard init failure, not a graceful fallback. Pin to an image predating the Triton fallback removal or serve these models on Hopper/Ada.
- **RL / post-training teams**: several RFCs directly target your pain — fault tolerance for RL workloads ([#69590](https://github.com/vllm-project/vllm/issues/69590)), vocab-parallel top-k logprob delivery ([#75289](https://github.com/vllm-project/vllm/pull/75289)), weight-checker architecture ([#74114](https://github.com/vllm-project/vllm/issues/74114)), and a tracker to eliminate monkey-patches in RL frameworks ([#68777](https://github.com/vllm-project/vllm/issues/68777)). This is the clearest signal that vLLM is investing in making RL integration first-class rather than patched-in.
- **Multi-turn agent workloads with KV offloading**: the NIXL prefix-reuse and prefix-cache snapshot work ([#75394](https://github.com/vllm-project/vllm/pull/75394), [#74749](https://github.com/vllm-project/vllm/pull/74749)) targets exactly the interleaved-turn and mixed attention/Mamba scenarios where prefix caches currently miss. Worth tracking if your agent loop hits cache misses on long conversations.
- **Config hygiene**: if you rely on environment variables for backend selection (attention backend, all2all kernel, KV layout), note the ongoing RFC to migrate these to first-class configs. Start planning migrations now to avoid a churn-heavy upgrade later.
- **Gateway/sidecar deployments**: the `GrpcLlm` / `--remote-generation-url` work ([#71356](https://github.com/vllm-project/vllm/issues/71356)) and the Rust frontend ramp ([#68784](https://github.com/vllm-project/vllm/issues/68784)) indicate that stateless-frontend-in-front-of-external-gateway architectures are becoming a supported, not incidental, topology.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-18

## Today's Highlights
The most active threads today are the two roadmap issues driving SGLang's next frontiers: **block-diffusion serving ([#39499](https://github.com/sgl-project/sglang/issues/39499), 35 comments)** and **Diffusion Physical AI / Robotics serving ([#53203](https://github.com/sgl-project/sglang/issues/53203), 33 comments)**. On the correctness side, a long-running DSpark CUDA Graph family of bugs on TP8 closed out ([#31023](https://github.com/sgl-project/sglang/issues/31023), [#33356](https://github.com/sgl-project/sglang/issues/33356)), while a cluster of AMD/ROCm wavesize and determinism bugs opened. The PR queue is dominated by performance work on **mem_cache retraction, multimodal digest threading, and unified-radix-cache** from the metamergebot bot and mickqian.

## Releases & Breaking Changes
No new releases in the last 24h. Notable config-relevant PRs in flight:

- **[#54479](https://github.com/sgl-project/sglang/pull/54479)** — Fixes regression from #52964 where an explicit `--max-prefill-tokens` below the chunk size was being silently overwritten. If you set a small prefill budget deliberately, track this.
- **[#58549](https://github.com/sgl-project/sglang/pull/58549)** (closed) — Adds `--metrics-server-port` to serve Prometheus `/metrics` on a dedicated port, decoupling scraping from the inference API port. Useful for mesh/proxy deployments.
- **[#55024](https://github.com/sgl-project/sglang/issues/55024)** — RFC: completing `sgl-router` gateway loopback over `sglang.api.v1`, motivated by `llm-d` Coordinator-style external gateways.

## New Model & Hardware Support

- **Block-diffusion / dLLM serving roadmap** — [#39499](https://github.com/sgl-project/sglang/issues/39499) continues #14199; crash/wrong-result fixes prioritized before new features. Full-sequence models get baseline compatibility.
- **Physical AI / Robotics** — [#53203](https://github.com/sgl-project/sglang/issues/53203) proposes a unified stack across `multimodal_gen`, `miles_diffusion`, and `miles` for dVLA, WAM, and interactive world models.
- **Apple Silicon** — [#32321](https://github.com/sgl-project/sglang/issues/32321) redesign: Torch-owned SRT path with an exported whole-model MLX region. Implementation PR: [#36164](https://github.com/sgl-project/sglang/pull/36164).
- **AMD RDNA / wave32** — [#58514](https://github.com/sgl-project/sglang/issues/58514): `hisparse` KV-cache kernel hardcodes `WARP_SIZE=64` under `USE_ROCM`, handing two tokens the same device-buffer slot on RDNA wave32 targets. **[#48968](https://github.com/sgl-project/sglang/issues/48968)**: `--enable-deterministic-inference` fails at startup on gfx1151 (Strix Halo) — batch-invariant matmul needs 99 KB LDS vs 64 KB available.
- **Out-of-tree hardware plugins** — [#55973](https://github.com/sgl-project/sglang/issues/55973) RFC for zero-patch frontier-model onboarding (gpt-oss, llama4, exaone4, gemma4, qwen3.5, deepseek-v3.2-dsa, deepseek-v4) so OOT hardware plugins don't require per-model patches.

## Performance & Optimization

- **Multimodal encoder dtype cast** — [#58980](https://github.com/sgl-project/sglang/pull/58980) (closed): Skips the encoder-dtype cast for media outside the current extend; avoids re-casting history images in multi-turn chats.
- **BLAKE3 digest threading** — [#58961](https://github.com/sgl-project/sglang/pull/58961): Caps parallel digest at 4 threads above 2 MiB, avoiding Rayon pool-per-process overhead on small image/video leaves.
- **Unified KV mem_cache** — [#58896](https://github.com/sgl-project/sglang/pull/58896): Retraction backup/restore without a device-wide host sync (avoids waiting for in-flight forward). [#58889](https://github.com/sgl-project/sglang/pull/58889): Packs unified-memory ends on device around rows a network transfer still holds.
- **PD disagg last KV send** — [#58966](https://github.com/sgl-project/sglang/pull/58966) (closed): Queues host index copies of the last KV send before forward launches under the overlap scheduler.
- **Encoders / EPD** — [#57367](https://github.com/sgl-project/sglang/pull/57367): Caps torch intra-op threads to cgroup CPU quota in standalone `--encoder-only` workers (extends #55774 to EPD).
- **Pipeline parallel prefill** — [#58879](https://github.com/sgl-project/sglang/pull/58879): Sizes non-first-stage prefill graph proxy buffers to per-rank rows instead of global token bucket.
- **Deterministic attention** — [#54777](https://github.com/sgl-project/sglang/pull/54777): Adds FlashInfer batch-invariant attention to close the prefill/decode-invariance gap in deterministic inference.
- **DP routing** — [#53431](https://github.com/sgl-project/sglang/issues/53431): Decode batches above the largest captured CUDA graph (48 on 24 GB GPUs) run eagerly at ~15x cost (31 ms vs 2 ms with LoRA). Worth tuning `max_running_requests` on consumer GPUs.
- **hicache/linker roadmap** — [#53712](https://github.com/sgl-project/sglang/issues/53712): L1→L2→L3 data movement performance tracking, next steps dated 2026-12-15.

## Stability & Regressions (ranked by severity)

1. **[#45345](https://github.com/sgl-project/sglang/issues/45345)** — Startup OOM with `--tokenizer-worker-num 32` + auto-selected CUDA VMM transport on 2-node MNNVL (Kimi-K3, v0.5.22). Blocks deployment.
2. **[#36943](https://github.com/sgl-project/sglang/issues/36943)** (closed) — `--enable-symm-mem`: all TP schedulers deadlock silently in `ncclCommWindowRegister` (blocking UDS `recvmsg`, no timeout) when symm-mem pool grows at runtime.
3. **[#58514](https://github.com/sgl-project/sglang/issues/58514)** — AMD RDNA: `hisparse` KV-cache kernel corrupts slot assignment on wave32.
4. **[#54161](https://github.com/sgl-project/sglang/issues/54161)** — Device memory outside the KV/mamba pool grows monotonically on a hybrid Mamba/GDN embedding server (v0.5.23); only restart reclaims.
5. **[#58802](https://github.com/sgl-project/sglang/issues/58802)** — ROCm gfx1200: `test_glm_fp32_weights_bit_exact_on_rocm` fails bit-exactness beyond small batches.
6. **[#48968](https://github.com/sgl-project/sglang/issues/48968)** — AMD RDNA: `--enable-deterministic-inference` fails at startup (LDS shortfall).
7. **[#38645](https://github.com/sgl-project/sglang/issues/38645)** (closed) — PD-disagg decode retraction crash in `get_cpu_copy` with CUDA device-side assert on DCP > 1.
8. **[#45367](https://github.com/sgl-project/sglang/issues/45367)** (closed) — Kimi-K3 DCP a2a garbled decode on 2-node NVIDIA GPU; `NCCL_GRAPH_REGISTER=0` restores output.
9. **[#44932](https://github.com/sgl-project/sglang/issues/44932)**, **[#44931](https://github.com/sgl-project/sglang/issues/44931)** (closed) — gpt-oss `/v1/messages` HTTP 500 with thinking block in history; `/v1/chat/completions` drops replayed reasoning because the template reads `thinking` but SGLang forwards `reasoning_content`.
10. **[#35241](https://github.com/sgl-project/sglang/issues/35241)** (closed) — Generation health checks mutating DP user-routing state, collapsing long-prefill throughput. Resolved.
11. **[#31023](https://github.com/sgl-project/sglang/issues/31023)**, **[#33356](https://github.com/sgl-project/sglang/issues/33356)** (closed) — DSpark compact target-verify / large decode CUDA Graph TP8 correctness and illegal-memory issues. Root causes tied out in **[#34297](https://github.com/sgl-project/sglang/issues/34297)** roadmap; fix in PR [#31195](https://github.com/sgl-project/sglang/pull/31195).
12. **[#17050](https://github.com/sgl-project/sglang/issues/17050)** — CI tracking: as of 2026-12-18 00:02 UTC, **2 broken, 5 flaky, 907 recently fixed** on scheduled `main`.

## What This Means for Application Developers

- **Agent / reasoning replay**: if you build on `/v1/chat/completions` with gpt-oss, don't rely on reasoning replay yet — the template/field mismatch ([#44931](https://github.com/sgl-project/sglang/issues/44931)) means replayed thinking is silently dropped. Prefer stripping thinking from history or wait for the fix.
- **Structured outputs**: keep an eye on **[#57870](https://github.com/sgl-project/sglang/issues/57870)** (Grammar-as-a-Drafter). If you serve tools with rigid grammars (e.g., JSON with ordered keys), speculative drafting from the grammar could materially cut decode cost once landed.
- **PD disaggregation latency**: **[#58699](https://github.com/sgl-project/sglang/issues/58699)** proposes deferred decode KV allocation + late decode DP placement — relevant if your prefill queues dominate tail latency under high concurrency.
- **Deterministic inference on AMD/consumer GPUs**: both `--enable-deterministic-inference` on RDNA ([#48968](https://github.com/sgl-project/sglang/issues/48968)) and decode batches above the captured CUDA graph on 24 GB cards ([#53431](https://github.com/sgl-project/sglang/issues/53431)) are current sharp edges. Audit your `max_running_requests` and graph capture ranges before benchmarking.
- **Metrics/monitoring**: **[#58549](https://github.com/sgl-project/sglang/pull/58549)** will let you keep `/metrics` off the authenticated inference port — plan for it if you scrape from outside the service mesh.
- **HiCache under routing**: **[#48261](https://github.com/sgl-project/sglang/pull/48261)** fixes a host-tier hit returning another request's MoE routing rows — important if you use HiCache with routed-expert models.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-18

## 1. Today's Highlights

Release velocity remains high (11 builds in 24h), with the MoE cache path getting renewed attention: a new `--moe-cache-fit` flag auto-derives expert-cache arguments, while a separate open issue reports `LLAMA_MOE_CACHE_IN_GRAPH=1` corrupting Qwen4 output. Model support expanded to Aion Instruct (landed) and Mistral NemoChonk Nano/Flash (conversion + MTP in progress). Stability reports are dominated by long-standing backend correctness issues — RDNA4 FlashAttention with `head_dim=256`, SYCL nondeterminism, and Vulkan reranker scoring — none with merged fixes yet.

## 2. Releases & Breaking Changes

- **b13435** — `common`: new `--moe-cache-fit` flag. It fills unspecified MoE cache arguments before params are resolved, so it must be set consistently with any explicit `--moe-cache-mib` values. ([b13435](https://github.com/ggml-org/llama.cpp/releases))
- **b13433** — `models`: Aion Instruct conversion + runtime support. ([#34205](https://github.com/ggml-org/llama.cpp/pull/34205))
- **b13432 / b13418 / b13417** — CUDA/ggml warning fixes, RDNA3 MMQ register-spill fix, noncontiguous input support for argmax/cross-entropy. ([#34896](https://github.com/ggml-org/llama.cpp/pull/34896), [#31751](https://github.com/ggml-org/llama.cpp/pull/31751), [#34591](https://github.com/ggml-org/llama.cpp/pull/34591))
- **b13415** — `quantize`: automatic type allocation now uses degrade-one delta-KL with `--keep-bpw-state`. Default quant selection behavior may shift for existing recipes; re-validate BPW targets. ([#33794](https://github.com/ggml-org/llama.cpp/pull/33794))
- **b13414** — Vulkan: shaderc compiled with optimizations even in debug builds (CI-only impact). ([#34988](https://github.com/ggml-org/llama.cpp/pull/34988))
- **b13413 / b13412 / b13411** — Metal memory-range intersection fix, Gate/Up/SwiGLU fusion, ggml-alloc zero-size block fix. ([#34985](https://github.com/ggml-org/llama.cpp/pull/34985), [#34973](https://github.com/ggml-org/llama.cpp/pull/34973), [#34898](https://github.com/ggml-org/llama.cpp/pull/34898))

**Heads-up (not yet merged):** PR [#34350](https://github.com/ggml-org/llama.cpp/pull/34350) changes `llama serve` to service mode (multiple models sharing port 9931); legacy behavior moves to `llama-server`. If you script against `llama serve`, track this.

## 3. New Model & Hardware Support

- **Aion Instruct** — conversion and runtime merged. ([#34205](https://github.com/ggml-org/llama.cpp/pull/34205))
- **Mistral NemoChonk Nano 95B-A7B / Flash 422B-A24B** — conversion, vision, DSA, MTP support. PR [#35052](https://github.com/ggml-org/llama.cpp/pull/35052) folds the MTP head into the main GGUF so `--spec-type draft-mtp` works without `-md`; `--no-mtp` opts out. Recurrent replay for rejected drafts in GDP layers under review ([#35025](https://github.com/ggml-org/llama.cpp/pull/35025)).
- **IBM Granite Docling V2 (2B/500M)** — GGUF conversion + `mtmd` multimodal inference. ([#33607](https://github.com/ggml-org/llama.cpp/pull/33607))
- **Qwen4-EXP** — loader hardening against overlapping PLE head ranges. ([#34916](https://github.com/ggml-org/llama.cpp/pull/34916))
- **T-Head Zhenwu PPU backend** — feature request for a new accelerator backend. ([#34775](https://github.com/ggml-org/llama.cpp/issues/34775))
- **ARM64 builds** — fallback to `-march=armv8-a` when `-mcpu=native` rejects extension modifiers. ([#35050](https://github.com/ggml-org/llama.cpp/pull/35050))

## 4. Performance & Optimization

- **RDNA3 MMQ J=32 kernel** — eliminated register spills via constexpr unroll count. ([#31751](https://github.com/ggml-org/llama.cpp/pull/31751))
- **Metal** — Gate/Up/SwiGLU fusion enabled. ([#34973](https://github.com/ggml-org/llama.cpp/pull/34973))
- **Memory-constrained mmap loads** — `MADV_POPULATE_READ` on Linux reportedly cuts Qwen4-35B-A3B Q8 TTFT on a 24GB box from ~10 min to ~3 min. ([#34869](https://github.com/ggml-org/llama.cpp/pull/34869))
- **OpenCL** — lazy compilation of GQA=8/GQA=4/c8 FlashAttention decode variants avoids unused kernel builds. ([#34946](https://github.com/ggml-org/llama.cpp/pull/34946))
- **KV cache exhaustion** — preempt-and-recompute instead of erroring out; ~2x throughput in testing. ([#33562](https://github.com/ggml-org/llama.cpp/pull/33562))
- **Prompt sharing across slots** — one slot may reuse another busy slot's prompt prefix, so N identical system prompts are prefilled once. ([#32358](https://github.com/ggml-org/llama.cpp/pull/32358))
- **Build time** — `common_params_parser_init()` optimization disabled to cut compile time, notably under ASan. ([#35051](https://github.com/ggml-org/llama.cpp/pull/35051))

## 5. Stability & Regressions

Ranked by severity; **none of the top items have a merged fix as of this digest.**

1. **CUDA/HIP FA garbage output at long context, gfx1201 (RDNA4), head_dim=256** — immediate EOS on prefill; corrupt logits, not a decode bug. Affects Qwen3.8-27B-class models. OPEN. ([#30884](https://github.com/ggml-org/llama.cpp/issues/30884))
2. **MoE cache correctness** — `LLAMA_MOE_CACHE_IN_GRAPH=1` produces wrong results on Qwen4. Directly relevant to today's `--moe-cache-fit` work. OPEN. ([#34508](https://github.com/ggml-org/llama.cpp/issues/34508))
3. **SYCL nondeterminism** — bit-identical inputs give different oneDNN BF16 GEMM outputs; greedy Qwen4-35B-A3B diverges run-to-run (self-KLD 0.008). Vulkan control is deterministic. OPEN. ([#33941](https://github.com/ggml-org/llama.cpp/issues/33941))
4. **CUDA 13.1 build regression** — `"invalid argument"` in `ggml_cuda_mul_mat_q` (mmq.cu:344) on sm_86/sm_89; b12919 works. CLOSED. ([#33687](https://github.com/ggml-org/llama.cpp/issues/33687))
5. **CUDA compile failure since b13379** — `ggml/src/ggml-cuda/internal-ops.cu` on Debian Trixie. OPEN, 4 comments today. ([#34981](https://github.com/ggml-org/llama.cpp/issues/34981))
6. **Vulkan reranker nondeterminism** — ModernBERT `hs-rerank-1` returns wrong/nondeterministic `/v1/rerank` scores on RADV gfx1036. OPEN. ([#33338](https://github.com/ggml-org/llama.cpp/issues/33338))
7. **Cross-backend KLD** — Qwen4-35B-A3B shows ~4x higher divergence between backends/builds than Qwen3.6, not Vulkan-specific. OPEN. ([#34491](https://github.com/ggml-org/llama.cpp/issues/34491))
8. **MoE cache hit rate collapse** — down to 0.6% at one token of slots since #30637, still on master. OPEN. ([#31421](https://github.com/ggml-org/llama.cpp/issues/31421))
9. **Memory blow-up** — Ternary-Bonsai-2.5-27B-PTQ1_0-mtp consumes excessive RAM/VRAM. OPEN. ([#34934](https://github.com/ggml-org/llama.cpp/issues/34934))
10. **Vulkan perf regression** — RX 6600 slowdown in recent builds; CLOSED as stale, but worth pinning a known-good build if you're on Polaris. ([#24066](https://github.com/ggml-org/llama.cpp/issues/24066))

## 6. What This Means for Application Developers

- **If you serve MoE models:** the new `--moe-cache-fit` simplifies sizing, but pair it with a validation pass — issue #34508 shows the in-graph MoE cache path can silently corrupt output, and #31421 shows hit rates can crater under multi-slot load. Benchmark your actual slot concurrency before trusting cache gains.
- **If you run multi-slot servers:** PR #32358 (shared-prefix KV reuse) and #33562 (preempt instead of 400) are the two changes most likely to move your p95 latency and error rate. Both are open — test on a branch if you have a shared-system-prompt workload.
- **Speculative decoding users:** the NemoChonk MTP-in-main-GGUF change ([#35052](https://github.com/ggml-org/llama.cpp/pull/35052)) removes the `-md` second-model requirement for that family. Adaptive draft length is still just a request ([#34109](https://github.com/ggml-org/llama.cpp/issues/34109)).
- **Backend selection matters more than usual right now.** SYCL is nondeterministic (bad for evals/regression tests), RDNA4 FA breaks at head_dim=256, and Vulkan reranker scores are unstable. For reproducibility-sensitive pipelines, prefer CPU/CUDA and pin builds; for rerankers on RADV, verify scores against a reference.
- **Quantization pipelines:** the new degrade-one delta-KL auto-allocation ([#33794](https://github.com/ggml-org/llama.cpp/pull/33794)) can change chosen types. If you have hard BPW or size budgets, re-run and diff the output tensor types rather than assuming identical results.
- **Watch the `llama serve` change** ([#34350](https://github.com/ggml-org/llama.cpp/pull/34350)) if your deployment tooling wraps that command — service mode on port 9931 is a behavioral break, not a flag.

---
*Note: PRs in this dataset report `Comments: undefined` (count not exposed), so prioritization above is based on recency, scope, and linked issues rather than discussion volume.*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-18

## 1. Today's Highlights

Ollama shipped **v0.40.24-rc0**, headlined by first-class support for **Ai2's MolmoWeb2** browser-agent family (2B/4B/9B/27B) that drives websites by reading screenshots. The issue tracker is dominated by **llama.cpp/MLX runner regressions and quant-format refusals** (NVFP4/FP8 GGUFs, F8_E4M3 metadata) and a clustering of **CUDA OOM/illegal-memory-access** failures on constrained or unusual hardware. On the PR side, work continues on a **native agent runtime for `ollama run`** and broader **xgrammar-constrained tool calling** for local MLX models.

## 2. Releases & Breaking Changes

- **v0.40.24-rc0** released — adds MolmoWeb2. Pull with `ollama pull molmoweb2:9b`. ([release notes](https://github.com/ollama/ollama/releases))
- **Quant compatibility break (since 0.40.2x):** NVFP4/FP8 GGUFs lacking a per-tensor `.scale` tensor are now **refused outright** — `"requires a weight scale ... re-convert the model"`. This is a hard load failure, not a warning. ([#20637](https://github.com/ollama/ollama/issues/20637))
- **Go GGUF reader rejects `GGML_TYPE_F8_E4M3` (type 43)** before llama.cpp is invoked — `"unsupported tensor ... size overflows"`. ([#20636](https://github.com/ollama/ollama/issues/20636))
- **API behavior note:** `reasoning_effort:"xhigh"` on Qwen4 GGUFs is rewritten to `"max"` and returns **HTTP 500** when Go metadata read fails. ([#20598](https://github.com/ollama/ollama/issues/20598))
- No migration guide published, but teams pinning NVFP4/FP8 models should validate on 0.40.2x before upgrading past 0.40.22.

## 3. New Model & Hardware Support

- **MolmoWeb2** (Ai2) — open browser agents in 2B/4B/9B/27B, screenshot-driven web task completion. ([library](https://ollama.com/library/molmoweb2), [release](https://github.com/ollama/ollama/releases))
- **Request:** support `box`/`boxes` types for **d1-2B / d1-Omni-2B** (llama.cpp already supports them); `text`/`date`/`number` pending upstream. ([#20617](https://github.com/ollama/ollama/issues/20617))
- **Documented OpenAI audio endpoints** in OpenAPI (speech generation, transcription, translation, streamed transcripts). ([PR #20390](https://github.com/ollama/ollama/pull/20390))
- Integration guides refreshed to drop retired cloud tags (`deepseek-v4.1-flash:cloud`) across Copilot CLI, Droid, Hermes, OpenClaw, Pi, Roo Code. ([PR #20248](https://github.com/ollama/ollama/pull/20248))

## 4. Performance & Optimization

- **MLX (Metal) kernel fusion** for Qwen4 / 3.8 Flash: MXFP8 single-row input projections share one launch; hyper-connection `silu` and stream-mix folded into projection epilogues. Decode is launch-count bound, so this directly targets decode throughput. ([PR #20339](https://github.com/ollama/ollama/pull/20339))
- **CPU (Zen 2 / Ryzen 5 4600H):** generic `ggml-cpu-haswell` build uses slow **PDEP for IQ1_S/IQ1_M** because the upstream compile-time guard misses this target (no Zen macro defined). CPU-only IQ1 throughput impact. ([#20624](https://github.com/ollama/ollama/issues/20624))
- **Constrained tool calling via xgrammar** for local MLX models — improves small-model tool-call validity, warns before falling back. ([PR #20256](https://github.com/ollama/ollama/pull/20256))
- **Agent runtime additions** land in `ollama run`: read files, edit, run tests without a separate coding agent. ([PR #20443](https://github.com/ollama/ollama/pull/20443))

## 5. Stability & Regressions (ranked by severity)

**Critical — memory / crashes**
- **MLX history grows past physical RAM:** 64 GB Mac went 23 GB → 70 GB RSS and 4.6 GB → 37 GB swap in 13 min of short conversations; requests slow 2–3×. Renamed classic leak pattern. ([#19886](https://github.com/ollama/ollama/issues/19886))
- **MLX Metal resource exhaustion** during long DeepSeek V4.1 Flash generation — unevaluated cache state, panic in `metal::malloc`. ([#20605](https://github.com/ollama/ollama/issues/20605))
- **MLX panic:** `"speculation: cache restore to N failed"` when prefilling large prompts on qwen4_moe. ([#20594](https://github.com/ollama/ollama/issues/20594))
- **CUDA illegal memory access + Xid 31** running `nemotron-3-nano:4b` on DGX Spark; inference paused. ([#20628](https://github.com/ollama/ollama/issues/20628))

**High — load / correctness regressions**
- **0.40.23 regression on Pascal (GTX 1060, sm_61):** `qwen3:32b` crashes ~90s into load with `"too many resources requested for launch"`; **0.40.22 works**. Clear regression. ([#20619](https://github.com/ollama/ollama/issues/20619))
- **llama-server GPF in `std::regex`** during `--fit` (Qwen4-35B-A3B / qwen3-coder) plus NULL deref in libcuda with ≥2 Qwen4 layers on GPU (0.40.22, single 16 GB GPU). ([#20601](https://github.com/ollama/ollama/issues/20601))
- **NVFP4/FP8 GGUFs without per-tensor scale refused** post-llama.cpp update. ([#20637](https://github.com/ollama/ollama/issues/20637))
- **GGUF F8_E4M3 rejected at metadata read.** ([#20636](https://github.com/ollama/ollama/issues/20636))
- **`inkling-2-mini:26b-a5b` CUDA OOM** during KV cache alloc on 8 GB VRAM + 32 GB RAM. ([#20582](https://github.com/ollama/ollama/issues/20582))

**Medium — protocol / parsing**
- **Tool-call parser gaps across many models.** Qwen3-coder drops `<tool_call>` when written after text ([#20608](https://github.com/ollama/ollama/issues/20608)); OLMo3/DeepSeek3/Cogito/DeepSeek V4.1/Qwen3-VL/Cohere truncate calls when args contain closing markers — **fix PRs open** ([#20499](https://github.com/ollama/ollama/pull/20499), [#20498](https://github.com/ollama/ollama/pull/20498), [#20497](https://github.com/ollama/ollama/pull/20497), [#20496](https://github.com/ollama/ollama/pull/20496)); Nemotron 3 Ultra 500s on tool markup ([#20643](https://github.com/ollama/ollama/pull/20643)); Gemma 4 commentary shown as thinking ([PR #20044](https://github.com/ollama/ollama/pull/20044)).
- **`OLLAMA_HOST` scheme case-sensitive:** `HTTPS://example.com` falls through to port 11434 instead of 443. **Fix PRs open** ([#20612](https://github.com/ollama/ollama/issues/20612) → [PR #20646](https://github.com/ollama/ollama/pull/20646)).
- **`reasoning_effort:"xhigh"` → HTTP 500** on Qwen4 GGUF ([#20598](https://github.com/ollama/ollama/issues/20598)).
- **Request handler hangs forever / fd leak in CLOSED** when a client disconnects while queued behind another model's load. ([#20632](https://github.com/ollama/ollama/issues/20632))
- **Vision input:** progressive JPEGs from Android phones fail to decode with `bad huffman code` → HTTP 400 (stb_image regression). ([#20626](https://github.com/ollama/ollama/issues/20626))
- **macOS app file upload** drops `.m`/`.mm`/`.cxx` silently (missing from `TEXT_FILE_EXTENSIONS`). **Fix PR open** ([#20535](https://github.com/ollama/ollama/issues/20535) → [PR #20645](https://github.com/ollama/ollama/pull/20645)).
- **Security/ops:** Docker examples publish the unauthenticated API on `0.0.0.0:11434`, bypassing UFW/firewalld — docs PR to bind localhost open. ([PR #20644](https://github.com/ollama/ollama/pull/20644)); bundled Go toolchain flagged with a high CVE in 0.40.21. ([#20609](https://github.com/ollama/ollama/issues/20609))
- **Cloud passthrough:** interrupted upstream responses can return empty 200 or partial answers marked complete — fix aborts via `net/http` with a 502 before first byte. ([PR #20566](https://github.com/ollama/ollama/pull/20566))
- **Longstanding (still open, 122 👍):** macOS/Windows auto-launch at login; PR exists. ([#162](https://github.com/ollama/ollama/issues/162))

## 6. What This Means for Application Developers

- **Pin before you upgrade if you serve NVFP4/FP8.** The quant loader now hard-rejects GGUFs lacking per-tensor scale tensors and F8_E4M3 tensors. Validate your model blobs on a non-prod host before rolling 0.40.2x+ forward.
- **Treat 0.40.23 as a rollback target on Pascal-era GPUs.** `qwen3:32b` loading regression is a clear 0.40.22 → 0.40.23 break; keep a pinned 0.40.22 binary for sm_61 fleets.
- **MLX is not yet leak-safe for long-running convo servers.** The history/RSS blow-up and Metal exhaustion during long DeepSeek generations mean you should cap session length or recycle the runner on Apple Silicon until fixes land.
- **Beware tool-call parsers under adversarial text.** Multiple parsers truncate calls when arguments contain closing markers. If you proxy model output through your own validation, prefer structured function-calling endpoints and treat mid-argument delimiters as untrusted. Many fix PRs are in flight — upgrade when merged.
- **Normalize host config.** Lowercase your `OLLAMA_HOST` scheme, or apply PR #20646, to avoid silently connecting to `:11434` instead of `:443`.
- **Constrain tool calls for small models.** xgrammar integration (PR #20256) materially improves small-model function-call validity — relevant for on-device agents.
- **Watch the native agent runtime (PR #20443)** — it makes `ollama run` a viable embedded agent loop without a separate coding agent, useful for CI/automation harnesses.
- **Take the Docker localhost PR (20644) seriously** if you ship container examples: the default `-p 11434:11434` bypasses host firewalls on an unauthenticated API.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-18

## 1. Today's Highlights

Two patch releases landed on the stable and LTS lines (v1.113.6, v1.112.8) with cosign-verified images, while the security-hardening patch series (`shrey-berri`, PR #59546–#59551) is being backported across five release branches simultaneously — covering guardrail billing, request-body alignment, spend-log formatting, and MCP sign-in validation across `main`, `rc/1.115.0`, `stable/1.114.x`, `stable/1.113.x`, `stable/1.112.x`, and `lts/1.108.x`. The dominant operational theme in the issue tracker is **proxy stability under load**: multiple independent reports of worker RAM growth, Prisma reconnect failures, and connection-handling bugs in the HTTP layer. On the feature side, work continues on hot-reloading bucket-backed configs and expanding Vertex AI coverage.

## 2. Releases & Breaking Changes

- **v1.113.6** and **v1.112.8** published. Both carry cosign verification instructions (`ghcr.io/berriai/litellm:vX.Y.Z`), which is now the standard release path. No API or config-breaking changes described in the release notes themselves.
- **Alias regression in v1.114.0** — PR [#59338](https://github.com/BerriAI/litellm/pull/59338) fixes a behavioral break introduced in v1.114.0 where `-latest` model names were rewritten to the provider's versioned model *before* `router_settings.model_group_alias` could apply. Operators who map `-latest` aliases should either wait for this fix or pin below v1.114.0.
- **Model info routes changed semantics** — PR [#59506](https://github.com/BerriAI/litellm/pull/59506) now reports *billed* prices and their source (litellm_params / model_info / cost map) instead of raw cost-map rates. Tooling that parses these routes to compute expected spend should re-check its assumptions.
- **Config hot-reload (in progress)** — PR [#58935](https://github.com/BerriAI/litellm/pull/58935) lets S3/GCS-backed configs be re-read per-worker on the existing 30s reload interval, applying model/credential/settings/env changes without restart.

## 3. New Model & Hardware Support

- **Gemini Decision 2 on Vertex AI** — PR [#59020](https://github.com/BerriAI/litellm/pull/59020) wires `gemini-decision-2` through `litellm.decisions`, `litellm.systemone`, `/v1/decisions`, and `/v1/systemone`, using standard GCP credentials (service account, ADC, workload identity) so Vertex-only deployments no longer need an AI Studio key.
- **0G Private Computer** — PR [#52499](https://github.com/BerriAI/litellm/pull/52499) adds `0g` as a named OpenAI-compatible provider (chat, responses, messages), including TEE-hosted models behind a single key.
- **Gemini Live translation config** — PR [#41408](https://github.com/BerriAI/litellm/pull/41408) exposes `translationConfig` to Gemini Live realtime setup, fixing sessions that silently forced English or closed the socket on Vertex.

## 4. Performance & Optimization

No throughput or latency benchmarks landed today. The relevant memory work is tracked as a *regression*, not an optimization:

- **v1.113.1 proxy worker leak** — Issue [#58546](https://github.com/BerriAI/litellm/issues/58546) reports ~28–72 KiB **per request** anonymous RSS growth (`anon_mmap` + heap) persisting even after removing `encrypted_content_affinity` (which neutralized the `_cache_subscribers` `weakref.finalize` leak from #58092 and the `OptionalChecks.set()` churn from #58206). This is P1 and quantifiable — the number scales linearly with request volume and will OOM pods.
- **Long-running RAM exhaustion** — Issue [#27954](https://github.com/BerriAI/litellm/issues/27954) (8 👍) describes pods reaching max RAM and crashing over time; no fix PR referenced, but likely the same class as #58546.

## 5. Stability & Regressions

Ranked by severity:

1. **P1 — Proxy worker RSS leak persists in v1.113.1** — [#58546](https://github.com/BerriAI/litellm/issues/58546). ~28–72 KiB/req. No fix PR yet; the two prior leaks were only partial causes. Highest-impact item today for anyone running the proxy at volume.
2. **Prisma reconnection failures** — [#26886](https://github.com/BerriAI/litellm/issues/26886) (12 👍, open since April). Query engine crashes cause periodic proxy instability. Long-standing, still unresolved.
3. **Heavy RAM usage → OOM crash** — [#27954](https://github.com/BerriAI/litellm/issues/27954) (8 👍). Related to #58546, no fix linked.
4. **`litellm.Timeout` / `APITimeoutError` on frequent requests** — [#58751](https://github.com/BerriAI/litellm/issues/58751), reported since v1.110 across a month of use.
5. **Bedrock spend undercount on client disconnect** — [#13245](https://github.com/BerriAI/litellm/issues/13245) *(closed)*. Non-streaming Bedrock calls that outlive a client disconnect were not billed. Relevant if you do cost attribution.
6. **Google GenAI streaming: first-chunk drop not retried** — [#45457](https://github.com/BerriAI/litellm/issues/45457) *(closed)*. When Vertex returned 200 then closed before the first SSE event, `num_retries` was never applied — a real reliability gap for streaming clients.
7. **Prisma AIRS / A2A guardrail error shape** — PR [#56646](https://github.com/BerriAI/litellm/pull/56646) fixes guardrail-blocked streamed A2A responses sending an object instead of a string (A2A client libs reject it).
8. **Zscaler AI Guard streaming settings ignored** — PR [#59002](https://github.com/BerriAI/litellm/pull/59002) — streamed responses were sent to the client live and only scanned every 5 chunks prior to this fix.
9. **Realtime guardrails not applied** — PR [#59271](https://github.com/BerriAI/litellm/pull/59271) adds `pre_call` hook guardrails (hide-secrets, Model Armor, custom) to realtime text/tool output; translation sessions are now refused when such a guardrail applies.
10. **`shared_session` cross-talk** — PR [#59543](https://github.com/BerriAI/litellm/pull/59543): two callers with different `shared_session` objects shared the first caller's connector/proxy/trace config. Silently wrong networking config — relevant for multi-tenant deployments.

Lower-severity translation/format bugs also updated today: `is_error` dropped in Anthropic→OpenAI `tool_result` ([#44979](https://github.com/BerriAI/litellm/issues/44979)), `function.strict` dropped on Anthropic tools ([#51230](https://github.com/BerriAI/litellm/issues/51230)), root `anyOf`/`$ref` stripped from union tool schemas ([#43157](https://github.com/BerriAI/litellm/issues/43157)), `temperature`/`max_tokens`/`top_p` silently dropped in `A2AConfig` ([#45944](https://github.com/BerriAI/litellm/issues/45944)), and `id` stripped from JSON-RPC pass-through bodies ([#49479](https://github.com/BerriAI/litellm/issues/49479), closed).

## 6. What This Means for Application Developers

- **Budget memory headroom now.** The P1 leak (#58546) compounds per request. If you run the proxy in Kubernetes, set memory limits with headroom and monitor for restart-driven OOM before upgrading to v1.113.x lines. Autoscaling on RSS is advisable until a fix lands.
- **Cost telemetry has known blind spots.** The Bedrock disconnect undercount (#13245) and the closed cache-hit token/spend question (#39057) mean your spend dashboards can disagree with provider invoices. Don't rely on LiteLLM spend as the sole billing source for budget enforcement.
- **Anthropic tool-calling fidelity is not guaranteed.** `strict: true`, `is_error`, and union schemas are all silently stripped or dropped in translation paths today. If you depend on schema-enforced tool use against Claude, validate client-side until these are resolved.
- **Pin versions if you use `-latest` aliases.** The v1.114.0 alias rewrite regression (#59338) can route and *bill* against the wrong model group; the fix exists but backport timing should be confirmed for your branch.
- **Multi-tenant session isolation matters.** If you pass `shared_session` objects, check #59543 before relying on per-caller proxy/trace config.
- **Backport branches are actively maintained.** The six-branch security series (#59546–#59551) means fixes reach LTS lines, but expect merge-order noise; verify which branch your deployment tracks before assuming a fix is present.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-18

## 1. Today's Highlights

Unsloth shipped **v0.1.936-beta**, introducing a major platform shift: **26 app connectors** (GitHub, Notion, Linear, Google Workspace, Telegram, etc.) with per-model tool permissions and `@mention` skill invocation, plus 11 Christmas/Winter themes. In parallel, `danielhanchen` landed a substantial Studio PR wave covering **M5 Pro/Max CPU-expert threading**, **MTP slot sizing for Qwen3.8**, and **shared-memory GPU context sizing**. A cluster of Studio correctness bugs from the same author's auditor account (`Max-Reisinger`) surfaced across `studio/backend/core/*`, pointing to concurrency and parsing issues in tool-healing, job management, and data-recipe validators.

## 2. Releases & Breaking Changes

- **v0.1.936-beta** — "Connect Apps + Christmas Themes 🎄" ([link](https://github.com/unslothai/unsloth/releases)). Adds 26 first-party app connectors and skill `@mention` syntax in chat. The connect-apps framework implies a new MCP-style tool-permission surface; models are now scoped to allowed tools. Migration note: existing MCP configurations may need re-verification — see issue #23779 (Blender MCP not executing despite "ready" state), now closed.
- **v0.1.933-beta → v0.1.934-beta → v0.1.935-beta** rollout in the same window; version churn is high and several bugs are version-specific (see §5).

## 3. New Model & Hardware Support

- **oMLX / Splash inference engines on macOS (Apple Silicon)** — feature request open, 8 👍: [#21528](https://github.com/unslothai/unsloth/issues/21528). Tiered RAM + SSD paging; would diversify the macOS local runtime beyond llama.cpp/MLX.
- **Intel NPU coexistence with GPU chat model (Strix Halo)** — currently fails to load a second model on the NPU alongside a GPU chat model: [#23749](https://github.com/unslothai/unsloth/issues/23749) (closed).
- **AMD/NVIDIA NIM routing** — GLM 5.3 Flash on NVIDIA NIM stalls between processing steps: [#23890](https://github.com/unslothai/unsloth/issues/23890) (open, no fix PR yet).
- **Linux ARM64 (DGX Spark, GB10)** — Studio web UI issue filed on Ubuntu 24.04 aarch64: [#23967](https://github.com/unslothai/unsloth/issues/23967).

## 4. Performance & Optimization

- **Inkling 2 FlexAttention backward split** ([PR #24267](https://github.com/unslothai/unsloth/pull/24267)): splits attention backward on full-attention layers, claiming **up to 22% faster and 4.9 GiB less memory at 32K**. Root cause: `rel_logits` treated as a captured buffer while requiring gradient.
- **M5 Pro/Max CPU-expert threading** ([PR #24257](https://github.com/unslothai/unsloth/pull/24257)): switches to "Super plus half the Performance cores" — llama.cpp default only reads `hw.perflevel0.physicalcpu` (6 of 18 cores on M5 Max). Fixes MoE expert under-threading.
- **Auto context sizing on shared-memory GPUs and Metal** ([PR #24261](https://github.com/unslothai/unsloth/pull/24261)): DeepSeek-V4.1-Flash UD-IQ1_S (217 GB, 103 GB lazy Engram table) was getting only 8192-token context on gfx1151 / RTX Spark / 128 GB M5 Max. Now sizes from resident-only memory.
- **Qwen3.8 MTP serving slots** ([PR #24275](https://github.com/unslothai/unsloth/pull/24275)): keeps 2–3 draft slots when the cost is under 5% of context, instead of collapsing to 1 slot and shrinking target context.
- **Qwen-Image-2.1-Turbo INT8-ConvRot on Turing** ([PR #24281](https://github.com/unslothai/unsloth/pull/24281)): avoids re-quantising 14.2 GB of dense DiT shards at every load by reading the hosted INT8 build directly.
- **ROCm LTX-2.5 weight staging** ([PR #24259](https://github.com/unslothai/unsloth/pull/24259)): fixes `TextEncoderWorkerError` code -11 on RX 9060 XT + 15 GiB host by staging file-mapped weights through anonymous memory.
- **Reported regression (open)**: RX 6800 XT Qwen4-35B-A3B IQ3_XXS dropped from **49 t/s → 18–20 t/s** after the v0.1.933 llama.cpp bump — [#22854](https://github.com/unslothai/unsloth/issues/22854) (open, 17 comments, no fix PR linked). **Windows + AMD**: 13–34 tok/s vs ~79 tok/s when experts are pinned in RAM — [#24172](https://github.com/unslothai/unsloth/issues/24172) (open).

## 5. Stability & Regressions

Ranked by severity:

**High**
- **Tool-call healing executes rehearsed calls**: literal ` thinking` inside a tool argument swallows the next think block and triggers unintended tool execution — [#23604](https://github.com/unslothai/unsloth/issues/23604) (open). This is a correctness/safety bug in `studio/backend/core/tool_healing.py`.
- **Lorebook breaks prefix cache**: adding an "After character" entry to a 130K-token GGUF chat dropped prefix reuse from **99.9% → 4.3%**, starting requests with zero cached tokens — [#24132](https://github.com/unslothai/unsloth/issues/24132) (closed).

**Medium**
- **JobManager leaks finished-job events into successor job** — `_handle_event` emits terminal events outside `self._lock` — [#23607](https://github.com/unslothai/unsloth/issues/23607) (open).
- **OXC local-callable validator ignores all `target_columns` after the first** — `_build_oxc_validation_function` only reads `df.columns[0]` — [#23611](https://github.com/unslothai/unsloth/issues/23611) (open).
- **Hermes session re-import drops turns after a second `/undo`** — revision computation collision — [#23605](https://github.com/unslothai/unsloth/issues/23605) (open).
- **Gemma 3n backward crash**: keeping a `store_full_length_kv` layer out of gradient checkpointing — [#23492](https://github.com/unslothai/unsloth/issues/23492) (closed).
- **Custom provider excluded from `continue_final_message` auto-continue** — replies silently stop at token cap — [#23874](https://github.com/unslothai/unsloth/issues/23874) (closed).
- **Vision collator crash on NumPy/torch images** with `with_format("torch")` image loss in prompt/completion rows — [#24085](https://github.com/unslothai/unsloth/issues/24085) (closed).
- **Image generation disables other tools** (web search etc.) — [#24083](https://github.com/unslothai/unsloth/issues/24083) (closed).

**Low / Platform-specific**
- Linux KDE Wayland + NVIDIA: semi-transparent overlapping panels — [#23920](https://github.com/unslothai/unsloth/issues/23920) (closed).
- Linux built-in browser hang: `WebKitNetworkProcess` crashes in bundled `libsoup` (v0.1.934) — [#23656](https://github.com/unslothai/unsloth/issues/23656) (closed).
- macOS MLX: fully cached Qwen4-35B-A3B-MLX-4bit fails with "Remote code present (auto_map) but could not be downloaded" — [#24023](https://github.com/unslothai/unsloth/issues/24023) (closed).
- Windows desktop window height drift on restart — [#24247](https://github.com/unslothai/unsloth/issues/24247), fix in [PR #24273](https://github.com/unslothai/unsloth/pull/24273) (open).
- Synthetic data kit double-brackets already-bracketed IPv6 hosts — [#24141](https://github.com/unslothai/unsloth/issues/24141) (closed).
- Computer use hangs at "working..." after first screenshot — [#23940](https://github.com/unslothai/unsloth/issues/23940) (open).
- Voice cloning issue (RTX 3080 Ti, Win 11) — [#24149](https://github.com/unslothai/unsloth/issues/24149) (closed).

**Test/CI hygiene**
- CPU `rest` shard at 2100 s pytest cap; shard rebalancing in [PR #24266](https://github.com/unslothai/unsloth/pull/24266) (open).
- Grandchild kill test poll loop made bounded — [PR #24274](https://github.com/unslothai/unsloth/pull/24274) (closed).

## 6. What This Means for Application Developers

- **Connect-apps + `@mention` skills is a new integration surface.** If you're building agents on Unsloth Desktop, model tool permissions are now explicit and per-app. Audit your connector allow-lists after upgrading — silent tool denial is a documented UX bug being fixed ([PR #24279](https://github.com/unslothai/unsloth/pull/24279) surfaces "Denied tool" status and explains local MCP reachability errors).
- **Beware the tool-healing ` thinking` bug (#23604)** if you rely on reasoning-tagged tool calls. It can trigger rehearsed calls from prior context — a prompt-injection-shaped risk. Consider disabling tool healing until patched.
- **Prompt-prefix caching is fragile under lorebook edits.** Small system-prompt insertions can wipe 95%+ of cache reuse (#24132). For character/lorebook apps, inject volatile content *after* the cached prefix or invalidate deliberately.
- **AMD and older-NVIDIA users should pin known-good versions.** The llama.cpp bump in the 0.1.933 line caused a 2.5× throughput regression on RX 6800 XT and 2–6× regression on Windows + RX 7900 GRE when experts aren't RAM-locked. If you're on ROCm, consider `LLAMA_ARG_*` expert-pinning workarounds until #22854 and #24172 land.
- **Apple Silicon MoE users get real gains** from #24257 and #24261 — M5 Pro/Max and 128 GB unified-memory hosts should re-run context auto-sizing benchmarks after upgrade.
- **Version churn is aggressive.** Multiple regressions are version-specific (0.1.933 → 0.1.935). For production fleets, prefer a two-week soak before advancing past a pinned minor.

---
*All links reference `github.com/unslothai/unsloth`.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*