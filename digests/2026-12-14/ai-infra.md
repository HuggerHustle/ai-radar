# AI Infrastructure Digest 2026-12-14

> Generated: 2026-12-14 09:27 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Ecosystem
**Date: 2026-12-14**

---

## 1. Ecosystem Overview

The AI infrastructure ecosystem is in a hardware- and model-diversification phase rather than a release phase: **none of the six projects shipped a release in the last 24 hours**, yet all six show intense PR/issue activity concentrated on correctness, memory bandwidth, and multi-backend parity. The dominant story is the **Qwen4 family** (Qwen4-35B-A3B, Qwen3.8-Flash-Next, Qwen3.6-35B-A3B) — it appears in the most volatile regressions across vLLM, llama.cpp, SGLang, and Unsloth simultaneously, particularly on MoE, hybrid attention (GDN/KDA), and speculative decoding paths. Second, the ecosystem is bifurcating along **accelerator lines**: AMD ROCm, Intel/SYCL, Ascend NPU, Cambricon MLU, and RISC-V all surface in today's digests — while NVIDIA (SM90/SM120/SM121) remains the reference tuning target. Third, **KV cache and offloading mechanics** are now the primary correctness battleground in serving engines (KV quant, P/D disaggregation, prefix cache, host-backed experts), while gateways (LiteLLM) and local runtimes (Ollama) are still fighting foundational issues — silent blob corruption, guardrail gaps, stream error propagation.

---

## 2. Activity Comparison

| Project | Layer | Notable Issues Today | Notable PRs Today | Release Status | Dominant Theme |
|---|---|---|---|---|---|
| **vLLM** | Serving engine (datacenter) | 8+ ranked, incl. #72828 (HiSparse prefix cache), #73166 (ROCm QuickReduce) | 6+ (DFlash2 fusion, Ergo MoE, NVFP4) | None (v0.33.0 active) | KV offload / P/D correctness, Rust frontend |
| **SGLang** | Serving engine (datacenter) | 8 ranked, incl. #42508 (scheduler double-free), #57735 (grammar bitmask) | 5+ (startup latency cluster, #58002–58005) | None | Cold-start, MoE, AMD/NPU expansion |
| **llama.cpp** | Local runtime (edge/desktop) | 14 ranked, incl. #34491 (Qwen4 KLD), #34508 (MoE cache), #31538 (Vulkan iGPU) | 6+ (fused KV dequant, spec-dec buffers) | None (`1.1.1-dev`) | Multi-backend correctness, Qwen4 regressions |
| **Ollama** | Local runtime (consumer) | 9 ranked, incl. #20349 (blob corruption), #17131 (goroutine leak) | 6+ (MLX MXFP8, SSE errors, cache bound) | None (0.40.22 era) | Cache correctness, MLX/macOS |
| **LiteLLM** | LLM gateway / proxy | 47 issues touched, 12 ranked incl. #58423 (cache-control fail-open) | 6+ (universal wheels, 1.112 backport) | None (1.112 series) | Proxy correctness, streaming accounting |
| **Unsloth** | Fine-tuning / training | 10 ranked, incl. #22854 (perf regression 49→20 t/s) | 8+ (GGUF merge fixes, GRPO ref model) | None (v0.1.933-beta) | Post-training correctness, ROCm perf |

**Observations:**
- **LiteLLM** had by far the highest issue throughput (47 touched), but ~half were `stale`-tagged triage — a signal of community backlog, not new defects.
- **llama.cpp** and **Unsloth** had the highest *severity* of open issues (silent corruption, silent wrong weights).
- **vLLM** and **SGLang** show the most *architectural* activity — this is where P/D disaggregation, sparse attention, and hardware backend roadmaps are being laid down.

---

## 3. Model Support Race

**New architectures referenced today:**

| Model / Arch | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **DeepSeek-V4.1 / V4 family** (MegaAttention, sparse indexer) | ✅ tracking + RFC | ✅ effort-control routing RFC | — | — | — |
| **GLM-5.3-Flash** (mHC, sparse) | ✅ (regression) | ✅ (regression) | — | — | — |
| **Qwen4 / Qwen3.8-Flash-Next** | ✅ (SM121, GDN) | ✅ (MI355X GDN) | ✅ (QSA, Vulkan) | ✅ (MXFP8/Metal) | ✅ (MXFP8 kernels, regressions) |
| **Nemotron Bolt / Shortcut** | ✅ (Hopper) | — | — | ✅ (renderer) | — |
| **Gemma 4** | ✅ (MTP fix) | — | — | — | — |
| **ERNIE 5.5 Flash / DSA** | ✅ (RFC) | — | — | — | — |
| **gpt-oss / llama4 / exaone4** | — | 🟡 (zero-patch RFC) | — | — | — |
| **Kimi-K3** | — | ✅ (AMD TP8) | — | — | — |
| **FLUX.3 Klein** | — | — | — | — | ✅ (sm89) |

**Who's ahead:**
- **vLLM** is the clear leader on **frontier model bring-up** — it has active tracking for DeepSeek-V4.1, GLM-5.3-Flash, ERNIE 5.5, Nemotron, and a `transformers` backend RFC for sparse/compressed attention models that can't yet be served.
- **SGLang** is the leader on **hardware breadth** — RDNA3/4, T-Head, Cambricon, Ascend NPU, RDNA iGPU, plus an RFC to allow out-of-tree hardware plugins to onboard new models without patching SGLang.
- **llama.cpp** is the leader on **local/consumer quant coverage** — Q2_0 MoE, MoE tensor parallelism, Hexagon NPU ops.
- **Unsloth** is unique in targeting **fine-tuning model support** (MXFP8, FLUX.3, Strix Halo, Snapdragon NPU).
- **Ollama** is the narrowest — model availability is a function of llama.cpp, and its notable additions (Nemotron Bolt, video input) are integrations, not new arch support.

**Bottom line:** if you need frontier datacenter model support, vLLM and SGLang are the front-runners. If you need broad hardware/accelerator coverage, SGLang is pulling ahead. If you need local consumer quant support, llama.cpp remains the reference.

---

## 4. Performance Frontier

Where optimization effort is concentrated today:

| Carrier | vLLM | SGLang | llama.cpp | Ollama | Unsloth | LiteLLM |
|---|---|---|---|---|---|---|
| **KV cache** | UltraQuant scale fix, offload tiering, HiSparse | NVFP8 sparse KV offload, MLA E5M2 | Fused dequant in MMA FA, KV cache quant policy | — | ROCm KV cache f16 policy | — |
| **Batching / scheduling** | — | Breakable-prefill CUDA graphs, DP routing by reasoning effort | Sparse FA prompt batches | — | — | — |
| **Quantization** | NVFP4, FP8, UltraQuant | FP8, NVFP4 | Q2_0, IQ2/IQ3, f8_e4m3 | — | MXFP8, int8 rotation | — |
| **Distributed serving** | Multi-node DP, DP attention | TP8 startup, CRIU, P/D unification | MoE cache + TP, RPC SUPPORTS_OP | — | — | vLLM `/health` routing |
| **Kernels** | CuTe skinny GEMM, FlashMLA, DMerge | GDN prefill, Triton | Vulkan/HIP/Vulkan/Metal kernels | MXFP8 Metal kernels | — | — |
| **Startup** | — | 🟢 CRIU, persisted CUDA graphs (cold start cluster) | — | — | — | — |
| **Networking** | — | NCCL reorder, mm_feature_transport | — | — | — | — |

**Key signals:**
- **KV cache is the #1 optimization axis across every serving engine**, now defined less by "how much can you fit" and more by "what's the correct lifecycle of offloaded, quantized, and disaggregated KV."
- **Quantization is splitting into two frontiers**: sub-4-bit local (llama.cpp Q2_0/IQ2/IQ3) and datacenter FP8/FP4/NVFP4 (vLLM, SGLang). UltraQuant's c≈0.2 fix is a rare *cross-cutting* quant improvement.
- **Startup latency is a new SGLang-specific frontier** — CRIU restore + persisted CUDA graphs (PRs #58002–58005) target serverless/autoscaling.
- **AMD ROCm is a recurring *anti-pattern* today**: vLLM QuickReduce acceptance collapse, Unsloth 49→20 t/s regression, llama.cpp HIP flash attention not reaching matrix cores, ROCm KV quant lacking decode kernels.

---

## 5. Layer Positioning

| Layer | Projects | Role |
|---|---|---|
| **High-throughput serving engine** | **vLLM, SGLang** | Datacenter GPU serving; P/D disaggregation, KV offloading, advanced parallelism, Rust frontends, hardware roadmaps. |
| **Local / edge runtime** | **llama.cpp, Ollama** | Consumer and edge inference; quantized weights, multi-backend (CPU/Vulkan/Metal/CUDA/HIP/SYCL); GGUF ecosystem. |
| **LLM gateway / proxy** | **LiteLLM** | Routing, cost accounting, guardrails, MCP, vLLM/SGLang fleet management, provider abstraction. |
| **Fine-tuning / post-training** | **Unsloth** | LoRA/QLoRA, GRPO/RLOO, MLX speculative decoding, export to GGUF/safetensors; overlaps with vLLM/SGLang for RL rollouts. |

**Interactions to note:**
- **vLLM and SGLang are adjacent, not interchangeable.** vLLM is ahead on model coverage; SGLang is ahead on hardware breadth and cold-start. Many deployments run both behind an external router.
- **LiteLLM is the only project in the set that operates *above* the engines** — its vLLM `/health` routing proposal (#58482) shows the gateway becoming a smarter fleet controller.
- **Ollama is a distribution layer on top of llama.cpp**, not a competitor — its differentiators (MLX, easy install, `/api`, Hub) are UX, not kernel.
- **Unsloth is the only training-layer project**, and its most interesting current bug (#23475 — GRPO reference model built from checkpoint instead of in-memory policy) is a real RL-alignment correctness issue, not a serving concern.
- **llama.cpp and vLLM are aligning on features** (speculative decoding, MoE offload, KV quant) but for different target audiences — a sign of the field's "one architecture, two deployment surfaces" consolidation.

---

## 6. Trend Signals

**1. Qwen4 series is a live risk for production — treat it as "gray, not green."**
- llama.cpp: KLD divergence (#34491), MoE cache wrong outputs (#34508), CUDA OOM (#34308), Vulkan token spam (#34525), ROCm OOM (#34093).
- vLLM: SM121 tuning (still landing), DSpark OOM on DeepSeek-V4.1.
- Unsloth: GGUF export failing on PLE/ngram tensors (#22973).
- **Watch:** if you're on Qwen4, pin a known-good build and validate across backends before shipping.

**2. Silent corruption is a recurring, under-defended class.**
- Ollama: corrupted blob loads silently (#20349).
- Unsloth: LoRA merge double-applies MoE expert weights (PR #23472).
- llama.cpp: `LLAMA_MOE_CACHE_IN_GRAPH=1` produces wrong Qwen4 results (#34508); RVV vec_dot silent corruption at VLEN 512/1024 (#34484).
- SGLang: grammar bitmask silent row-stride corruption (#57735).
- **Watch:** validate outputs against a reference model, not just for crashes. Track checksums in your model registry.

**3. Speculative decoding is not universally safe.**
- vLLM ROCm QuickReduce BF16→FP16 cast destroys acceptance (#73166).
- llama.cpp: logprobs all 0.0 under spec decoding (#27972); ngram-mod acceptance collapses 79% → 10.9% on JSON tool calls (#33299).
- **Watch:** if agents parse logprobs or rely on structured JSON tool calls, validate spec decoding behavior or disable it.

**4. KV cache is now a correctness surface, not just a memory one.**
- vLLM HiSparse hybrid cache loss (#72828); SGLang hybrid GDN radix-cache logprob drift (#41351); Ollama KV cache invalidated on reasoning-level switch (#20253).
- Unsloth: llama.cpp's ROCm cannot decode quantized KV efficiently, so f16 @ 64K is chosen over q8_0 @ >64K.
- **Watch:** treat KV cache configuration as a versioned, tested artifact — not a runtime knob.

**5. Cross-vendor hardware expansion is real, but parity is not.**
- SGLang (AMD RDNA, Ascend, Cambricon, T-Head) and vLLM (AMD, ROCm, SM90/120/121) are both expanding, but ROCm-specific correctness regressions today (vLLM QuickReduce, llama.cpp HIP MMA, Unsloth perf) show the gap.
- **Watch:** if you're deploying on AMD or non-NVIDIA, budget for a validation pass in every engine upgrade — and prefer the engine whose roadmaps you're tracking (SGLang for AMD consumer, vLLM for datacenter).

**6. Gateways are becoming policy engines, not transparent proxies.**
- LiteLLM: guardrails missed tool-call arguments (#41265), cache-control permission fail-open (#58423), Aporia modify/rephrase verdicts not enforced (#41097).
- **Watch:** for compliance/PII-critical workloads, verify guardrails are enforced on *every* message surface (tool calls, history, streaming), not just the user prompt.

**7. Reasoning-control fields are a new integration hazard.**
- LiteLLM: `reasoning_effort` dropped on Bedrock non-Anthropic (#34105), `reasoning_text`/`reasoning_content` dropped across bridges (#40654, #41049).
- Ollama: `think:"high"` silently runs `medium` on qwen3.8 (#18632).
- **Watch:** normalize reasoning fields against each model's advertised schema; test end-to-end through the specific route you'll use.

**8. Fix velocity is the signal of project health, not feature velocity.**
- **vLLM** and **SGLang** are landing architectural fixes with clear owners (HiSparse fix #73859, Rust frontend parity #44280).
- **Unsloth** is shipping correctness patches for silent training bugs (#23471, #23472, #23475).
- **Ollama** has two high-severity open issues with *no fix PR referenced* (#20349, #17131) — a risk signal for its consumer base.
- **llama.cpp** has ~14 open regressions across backends with no consolidated fix.

**9. What to do this week (recommendations, ordered by impact):**
- **Pin versions.** No releases today; the current state is a dense field of in-flight correctness fixes.
- **Audit Qwen4/MoE deployments** — the highest-risk combination in this digest.
- **Verify KV cache and spec-dec behavior** in your specific engine + hardware combination.
- **Prefer explicit-model-filename or versioned pulls** over substring tags (Ollama #19976).
- **Track gateway guardrail coverage** if your workload is compliance-sensitive (LiteLLM).
- **Plan for gateway/engine packaging changes** in LiteLLM (universal wheels, #58472) — verify `uv` and `litellm-core` pins in CI.

---

*Report compiled from 2026-12-14 project digests for vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth. Cross-references and PR/issue numbers are as reported in the source digests.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-14

## 1. Today's Highlights

No new releases were cut in the last 24h, but activity is heavily concentrated on **KV offloading / P/D disaggregation correctness** (MooncakeConnector, OffloadingConnector layouts, HiSparse + hybrid models) and the **Rust frontend roadmap** toward feature parity with the Python API server. Two notable correctness items surfaced today: a HiSparse prefix-cache regression on GLM-5.3-Flash hybrid models ([#72828](https://github.com/vllm-project/vllm/issues/72828)) and a QuickReduce BF16→FP16 cast that destroys speculative-decoding acceptance on ROCm ([#73166](https://github.com/vllm-project/vllm/issues/73166)). Quantization research also continues to sharpen with a proposed UltraQuant scale-constant fix claiming 40–56% KL reduction for KV quant.

## 2. Releases & Breaking Changes

None in the last 24h. No new versions, deprecations, or migration notes to report.

## 3. New Model & Hardware Support

- **[RFC] Transformers backend for sparse/compressed attention models** — ERNIE 5.5 Flash, DeepSeek-V4 family, DSA/mHC variants (`--model-impl transformers` currently can't serve these). [#72770](https://github.com/vllm-project/vllm/issues/72770)
- **DeepSeek V4.1 tracking issue** — MegaAttention, sparse logits indexer, DeepSelect, Mega mHC and Mega gate kernels landed; GVR2 still open. [#57448](https://github.com/vllm-project/vllm/issues/57448)
- **[RFC] Native FlashMLA MegaAttention + Compact KV Cache for DeepSeek-V4.1 on Hopper (SM90)** — target is 64 local query heads, 1 KV head, attention TP1, including DP attention. [#72338](https://github.com/vllm-project/vllm/issues/72338)
- **Nemotron Shortcut on Hopper** — PR enables Hopper sparse-attention kernels, NVFP4 routed experts, and a CAKE path for FP16 recurrent state in GDP layers. [#73752](https://github.com/vllm-project/vllm/pull/73752)
- **FlashInfer GDN prefill on SM8.x** — `auto`/unset now picks FlashInfer instead of Triton for GDN prefill. [#63284](https://github.com/vllm-project/vllm/pull/63284)
- **SM121 (GB10) skinny GEMM plans for Qwen3 dense shapes** — tuned CuTe kernels to replace suboptimal cuBLAS GEMV paths at decode. [#71129](https://github.com/vllm-project/vllm/pull/71129)
- **ROCm/Muse Spark monokernel** — FP8 dense weights and FP8 (e4m3) KV cache for decoder + DSpark drafter. [#71788](https://github.com/vllm-project/vllm/pull/71788)

## 4. Performance & Optimization

- **Ergo MoE activation sparsity** (experimental, SM90) — exploits exact-zero FFN channels from ReLU-family activations to skip work. [#73735](https://github.com/vllm-project/vllm/pull/73735)
- **DFlash2 candidate selector fusion** — fuses edge scoring and sequence walk to avoid writing `[B, K, top_k, top_k]` FP32 (~3.75 MB/step at B=256, K=15, top_k=16) to HBM. [#74216](https://github.com/vllm-project/vllm/pull/74216)
- **KV offload primary-tier capping** — new stat bounds store usage of a small CPU primary tier so long requests don't starve promotions from the secondary tier. [#72869](https://github.com/vllm-project/vllm/pull/72869)
- **UltraQuant scale constant fix** — proposes `c ≈ 0.2` instead of `0.156` before the UE8M0 snap, claiming 40–56% lower KV-quantization KL at zero cost. [#67176](https://github.com/vllm-project/vllm/issues/67176)
- **PyNvVideoCodec 3.0.0** — decode video from memory instead of temp files; drops the temp-file workaround. [#74096](https://github.com/vllm-project/vllm/pull/74096)

## 5. Stability & Regressions

Ranked by severity:

1. **HiSparse hybrid prefix-cache loss (GLM-5.3-Flash)** — With HiSparse enabled, `OffloadingConnector` offloads only the indexer group; KDA/mamba state stays GPU-only, so prefix-cache hits are lost after eviction. Fixes tracked in [#73859](https://github.com/vllm-project/vllm/issues/73859); root report [#72828](https://github.com/vllm-project/vllm/issues/72828). *(Fix PRs in progress: [#73372](https://github.com/vllm-project/vllm/pull/73372).)*
2. **ROCm QuickReduce kills spec-decode acceptance** — `VLLM_ROCM_QUICK_REDUCE_QUANTIZATION=INT6` on BF16 + DSpark (8× MI325X) drops mean acceptance length from ~6.7 → 1.4 and throughput by 71% on greedy GSM8K due to a default BF16→FP16 cast. [#73166](https://github.com/vllm-project/vllm/issues/73166)
3. **DeepSeek-V4.1 + DSpark OOM at startup** — v0.33.0 regression vs v0.32.0 at `--gpu-memory-utilization=0.97`; ~4 GiB speculator CUDA-graph capture allocation in `sparse_attn_indexer` is not counted by memory profiling. [#65907](https://github.com/vllm-project/vllm/issues/65907)
4. **SM120 FP8 illegal memory access under sustained load** — RTX PRO 5000 (SM120) with FP8 model; disappears with `VLLM_DISABLED_KERNELS=FlashInferFP8ScaledMMLinearKernel` or `--enforce-eager`. [#55571](https://github.com/vllm-project/vllm/issues/55571)
5. **FlashInfer autotune hang on SM103 (GB300)** — `trtllm_fp4_block_scale_moe` autotuner has no timeout and can wedge forever; root-cause attribution in the report was withdrawn but the hang remains. [#58031](https://github.com/vllm-project/vllm/issues/58031)
6. **Multi-node DP startup failure** — `split_zmq_path` rejects `tcp://host:0` with urllib3 1.26 (works with 2.8.0), blocking multi-node DP at startup. [#72367](https://github.com/vllm-project/vllm/issues/72367)
7. **Offline generation truncation** — `LLM.generate(..., truncate_prompt_tokens=-1)` errors instead of truncating; bugfix PR holds back one output token. Fix PR: [#72320](https://github.com/vllm-project/vllm/pull/72320)
8. **`indexer_k_quant_and_cache` defects** — stride, alignment, and token-bound bugs in `csrc/cache_kernels.cu` causing silent cross-row KV-cache corruption on strided views. Fix PR: [#74045](https://github.com/vllm-project/vllm/pull/74045)

Also noted as closed/resolved today: Gemma4 MTP spec-decode engine-init crash ([#48848](https://github.com/vllm-project/vllm/issues/48848)), ngram_gpu + xgrammar HTTP 500 under concurrency ([#52620](https://github.com/vllm-project/vllm/issues/52620)), Muse-Glimmer NVFP4 illegal-memory-access ([#70273](https://github.com/vllm-project/vllm/issues/70273)), and LMCache P/D decode divergence ([#52617](https://github.com/vllm-project/vllm/issues/52617)).

## 6. What This Means for Application Developers

- **Watch your speculative decoding on ROCm.** If you're running BF16 models with DSpark on MI325X and have QuickReduce enabled (especially `INT6`), verify acceptance lengths — the default cast can silently erase your spec-decode speedup. [#73166](https://github.com/vllm-project/vllm/issues/73166)
- **HiSparse + hybrid models need a fix before production caching.** If you rely on prefix caching with GLM-5.3-Flash or similar KDA/mamba hybrids along with `OffloadingConnector`, expect cache misses after GPU eviction until [#73859](https://github.com/vllm-project/vllm/issues/73859) lands.
- **Rust frontend is converging on parity.** Tool-search (`/v1/responses`), `tool_reference` schema emission, and cache-reset-without-dev-mode are all in flight. If you're evaluating the Rust API server, track [#44280](https://github.com/vllm-project/vllm/issues/44280) and the two tool-search PRs ([#73782](https://github.com/vllm-project/vllm/pull/73782), [#73781](https://github.com/vllm-project/vllm/pull/73781)).
- **LoRA for RL is still rough.** Frameworks like verl, SkyRL, AReaL, TRL continue to patch vLLM LoRA internals during RL post-training. If you're building RL pipelines, follow [#70525](https://github.com/vllm-project/vllm/issues/70525) for the coordination effort and a single owner per gap.
- **Multi-node DP users: pin urllib3 ≥ 2.x** until [#72367](https://github.com/vllm-project/vllm/issues/72367) is fixed.
- **Offline batch users:** if you use prompt truncation via `LLM.generate`, be aware of the current validation error and track [#72320](https://github.com/vllm-project/vllm/pull/72320) for the one-token holdback fix.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-14

## 1. Today's Highlights
No new releases landed in the last 24 hours, but the issue and PR queues are highly active. The most notable threads are a large CI flaky-test tracker with 399 comments ([#42752](https://github.com/sgl-project/sglang/issues/42752)), a new Physical AI/robotics serving roadmap for SGLang Diffusion ([#53203](https://github.com/sgl-project/sglang/issues/53203)), and a batch of startup-latency optimization PRs targeting sub-20s cold starts on 8xH200 ([#58002](https://github.com/sgl-project/sglang/pull/58002), [#58003](https://github.com/sgl-project/sglang/pull/58003), [#58004](https://github.com/sgl-project/sglang/pull/58004)).

## 2. Releases & Breaking Changes
None. No new releases published in the last 24h.

## 3. New Model & Hardware Support
- **AMD Radeon RDNA3/RDNA4 consumer GPUs** (`gfx1100`/`gfx1101`/`gfx1200`/`gfx1201`) — tracking umbrella and enablement plan for first-class ROCm support beyond datacenter Instinct parts ([#30599](https://github.com/sgl-project/sglang/issues/30599)).
- **T-Head SAIL / Zhenwu 810, 810E, M890P** — roadmap for upstreaming first-class backend support ([#37519](https://github.com/sgl-project/sglang/issues/37519)).
- **Cambricon MLU backend** — roadmap issue opened for a new accelerator backend ([#45615](https://github.com/sgl-project/sglang/issues/45615)).
- **NPU multimodal `mm_feature_transport=npu_ipc`** — new IPC transport for multimodal feature transfer on Ascend ([PR #46208](https://github.com/sgl-project/sglang/pull/46208)).
- **NPU FP8 sparse KV offload (arch35)** for GLM-5.2 on top of the merged sparse KV lifecycle ([PR #55892](https://github.com/sgl-project/sglang/pull/55892)).
- **Zero-patch frontier-model onboarding for out-of-tree platforms** — RFC to let hardware plugins run new models (gpt-oss, llama4, exaone4, gemma4, qwen3.5, deepseek-v3.2/v4) without per-model SGLang patches ([#55973](https://github.com/sgl-project/sglang/issues/55973)).

## 4. Performance & Optimization
- **Startup latency (8xH200, TP8):** a coordinated series of PRs attacks the ~18s/scheduler cold start — NCCL per-process setup reordered before rank rendezvous ([PR #58004](https://github.com/sgl-project/sglang/pull/58004)), CRIU checkpoint stop points for GPU-free restore ([PR #58002](https://github.com/sgl-project/sglang/pull/58002), [PR #58003](https://github.com/sgl-project/sglang/pull/58003)), persisted breakable-prefill/verify CUDA graphs ([PR #57999](https://github.com/sgl-project/sglang/pull/57999)), and single tokenizer load per scheduler ([PR #58000](https://github.com/sgl-project/sglang/pull/58000)).
- **EAGLE3 draft memory:** skip building the draft layer's replaced `qkv_proj`/`mlp` linears instead of allocating and dropping them ([PR #58005](https://github.com/sgl-project/sglang/pull/58005)).
- **AMD MI355X GDN prefill** for Qwen3.8-Flash-Next: retuned Triton GDN kernels for the 16 QK / 48 V head layout ([PR #38806](https://github.com/sgl-project/sglang/pull/38806)).
- **Kimi-K3 MoE on AMD TP8:** row-shard the latent `up_proj` in prefill; ~1.1 ms saved per rank at 14,336 tokens ([PR #47075](https://github.com/sgl-project/sglang/pull/47075)).
- **MoE host-backed routed experts (Amazon Ergo):** auto-size GPU vs. pinned-host expert layers from free HBM ([PR #54788](https://github.com/sgl-project/sglang/pull/54788)).
- **SM120 MTP recipes:** missing `--linear-attn-verify-backend triton` disables lossless GDN ring, costing ~12% KV pool on RTX PRO 6000 / RTX 5090 ([#57333](https://github.com/sgl-project/sglang/issues/57333)).
- **Qwen3-VL long-video OOM:** token-space GPU preprocessing now bounded by time chunks ([PR #57288](https://github.com/sgl-project/sglang/pull/57288)).
- **MoE partial expert offload** RFC for large MoE models where the expert working set exceeds HBM ([#50336](https://github.com/sgl-project/sglang/issues/50336)).

## 5. Stability & Regressions
Ranked by severity:
1. **Scheduler double-free / permanent hang** — `double free or corruption` in the idle-loop invariant check (`session_held_tokens` walk); server hangs permanently afterwards. No fix PR referenced ([#42508](https://github.com/sgl-project/sglang/issues/42508)).
2. **Grammar bitmask kernel memory-safety** — `bitmask_ops.py` has ignored row strides (silent corruption), signed int32 overflow >2 GiB (CUDA IMA), unguarded negative/OOB indices, and a float64 `num_warps=64` launch crash ([#57735](https://github.com/sgl-project/sglang/issues/57735)).
3. **GLM-5.3-Flash mHC compile freezes** — ~15s serving stalls under prefill CP/PP on a fresh cache; no load-time mHC prewarm ([#56409](https://github.com/sgl-project/sglang/issues/56409)).
4. **Hybrid GDN radix-cache logprob drift** — potential drift on repeated branch scoring in hybrid GDN Radix cache ([#41351](https://github.com/sgl-project/sglang/issues/41351)).
5. **Rust server BOS regression** — `/generate` text prompts missing BOS when tokenizer relies on `add_bos_token` (Gemma 4 few-shot GSM8K: 0.940 Python vs. 0.797 Rust). Fix PR open ([#49519](https://github.com/sgl-project/sglang/issues/49519) / [PR #49530](https://github.com/sgl-project/sglang/pull/49530)).
6. **Qwen4-35B-A3B on A100 (SM80)** — QSA sparse attention falls into FlashAttention CuTe and fails with an MLIR `crd2idx` error; closed ([#56968](https://github.com/sgl-project/sglang/issues/56968)).
7. **MLA E5M2 KV packing** — finite scaled values become infinities on the SM80 software conversion path; fix PR saturates conversion ([#57972](https://github.com/sgl-project/sglang/pull/57972)).
8. **CI health:** tracker reports 0 broken, 5 flaky, 933 recently fixed as of 2026-12-14 08:50 UTC ([#17050](https://github.com/sgl-project/sglang/issues/17050)); flaky/CI infra tracker remains very active ([#42752](https://github.com/sgl-project/sglang/issues/42752)); AMD PR Test failure tracker open ([#45847](https://github.com/sgl-project/sglang/issues/45847)).

## 6. What This Means for Application Developers
- **Cold-start-sensitive deployments (autoscaling, serverless, multi-tenant):** the startup PR cluster is worth tracking closely — CRIU-based restore and persisted CUDA graphs could cut multi-second scheduler initialization to near-zero for repeated starts on the same host.
- **Gateway/router builders:** the sgl-router loopback mode over `sglang.api.v1` ([#55024](https://github.com/sgl-project/sglang/issues/55024)) and the PD-disaggregation single-protocol unification ([#34510](https://github.com/sgl-project/sglang/issues/34510)) will simplify integrating SGLang behind external gateways like `llm-d` Coordinators.
- **Reasoning workloads:** the RFC to use reasoning effort as an output-length hint for DP routing and retraction ([#42915](https://github.com/sgl-project/sglang/issues/42915)) targets tail-latency and load-balancing improvements for DeepSeek-V4.1-style effort-controlled models.
- **Constrained decoding / structured output users:** the grammar bitmask bugs ([#57735](https://github.com/sgl-project/sglang/issues/57735)) are the highest-priority correctness risk today — pin to a known-good commit and watch for the fix if you rely on `apply_token_bitmask_inplace` with non-contiguous logits.
- **Rust server early adopters:** if you use `SGLANG_RUST_SERVER=1` with Gemma-family tokenizers, expect degraded `/generate` accuracy until [PR #49530](https://github.com/sgl-project/sglang/pull/49530) lands.
- **Long-video multimodal apps:** the Qwen3-VL time-chunked preprocessing fix ([PR #57288](https://github.com/sgl-project/sglang/pull/57288)) directly addresses concurrent-request OOMs on long videos.
- **Hardware diversity:** NPU, AMD consumer, T-Head, and Cambricon roadmaps signal broadening platform coverage — useful if you're evaluating non-NVIDIA deployment paths in 2027 planning.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-14

## Today's Highlights

No new releases landed in the last 24 hours, but PR activity is heavy on backend correctness and performance: a fused KV-dequant flash-attention PR for CUDA ([#31802](https://github.com/ggml-org/llama.cpp/pull/31802)), a BF16 output path for matmuls ([#33024](https://github.com/ggml-org/llama.cpp/pull/33024)), and shared compute buffers between draft and target contexts for speculative decoding ([#34202](https://github.com/ggml-org/llama.cpp/pull/34202)). On the issue side, several high-comment threads point at genuine multi-backend regressions rather than user error — notably AMD HIP flash attention never reaching matrix cores for MHA models ([#33761](https://github.com/ggml-org/llama.cpp/issues/33761)), an iGPU Vulkan memory accounting bug ([#31538](https://github.com/ggml-org/llama.cpp/issues/31538)), and elevated KLD between builds on Qwen4-35B-A3B ([#34491](https://github.com/ggml-org/llama.cpp/issues/34491)).

## Releases & Breaking Changes

None. No new tags, release artifacts, or documented API/config breaks in the last 24 hours. Development builds remain in the `1.1.1-dev` series (e.g., builds 12977–13209 referenced in today's reports).

## New Model & Hardware Support

- **SYCL Q2_0 MoE expert kernels** (PR, off by default, `GGML_SYCL_Q2_0_FAST=1`) — faster `MUL_MAT_ID` for 2-bit expert weights, targeting Qwen3.8-Flash-Next (qwen4exp) and Qwen3.6-35B-A3B-GSQ-hybrid (qwen35moe). [PR #33717](https://github.com/ggml-org/llama.cpp/pull/33717)
- **MoE cache with tensor parallelism** (PR) — expert cache now follows the model's tensor split across devices. [PR #33479](https://github.com/ggml-org/llama.cpp/pull/33479)
- **Hexagon SIN/COS/MEAN ops** (PR) — expands Hexagon NPU op coverage. [PR #31674](https://github.com/ggml-org/llama.cpp/pull/31674)
- **RPC `SUPPORTS_OP` command** (PR) — single-op capability query instead of serializing a full graph; relevant to distributed/RPC backends. [PR #34414](https://github.com/ggml-org/llama.cpp/pull/34414)
- **Backend op coverage** — the long-running "missing ops from backends" enhancement remains the top-commented issue today (65 comments). [Issue #14909](https://github.com/ggml-org/llama.cpp/issues/14909)

## Performance & Optimization

- **CUDA fused KV dequant in MMA flash attention** — eliminates the separate F16 scratch materialization pass for q8_0/q4_0/f8_e4m3 KV caches. [PR #31802](https://github.com/ggml-org/llama.cpp/pull/31802)
- **Vulkan fused snake dispatch fix** — flattens the element grid so tensors with >65535 channels no longer trip the workgroup-count assert (previously a hard failure, now a correctness/perf generalization). [PR #34678](https://github.com/ggml-org/llama.cpp/pull/34678)
- **Vulkan Qwen4 hyper-connection fusion** — reported **+16% decode on RDNA3** from fusing the qwen4exp hyper-connection mix with the delta-net prologue. [Issue #34187](https://github.com/ggml-org/llama.cpp/issues/34187)
- **Flash attention sparse prompt batches on Vulkan** (Qwen4 QSA) — feature request for sparse FA on prompt processing. [Issue #33836](https://github.com/ggml-org/llama.cpp/issues/33836)
- **Metal few-row MMA thresholds** — Q8_0 MMA at 2 rows is slower than expected on M1; per-GPU-family tuning requested. [Issue #33870](https://github.com/ggml-org/llama.cpp/issues/33870)
- **HIP pure-register SWAR IQ2/IQ3 sign negation** — batch sign application via mask/XOR/add instead of per-byte compare-subtract. [PR #33207](https://github.com/ggml-org/llama.cpp/pull/33207)
- **Draft/target compute buffer sharing** — speculative draft contexts now allocate graphs in the target's compute buffers, reducing peak memory for MTP/DFlash/Eagle3. [PR #34202](https://github.com/ggml-org/llama.cpp/pull/34202)

## Stability & Regressions

Ranked by severity:

1. **Qwen4-35B-A3B ~4x higher KLD between builds/backends** — correctness divergence vs. Qwen3.6; not Vulkan-specific (reported on Strix Halo gfx1151). No fix PR referenced. [Issue #34491](https://github.com/ggml-org/llama.cpp/issues/34491)
2. **`LLAMA_MOE_CACHE_IN_GRAPH=1` breaks Qwen4 results** — cache-in-graph path produces wrong output on CUDA/3060. [Issue #34508](https://github.com/ggml-org/llama.cpp/issues/34508)
3. **Vulkan RADV gfx1100: Qwen4-35B-A3B IQ3_S + `--ple` degenerates into token spam** — works correctly on ROCm, isolating a Vulkan-path defect. [Issue #34525](https://github.com/ggml-org/llama.cpp/issues/34525)
4. **CUDA OOM on 6 GB from q8_0 KV cache regression** — compute buffer grew +64 MiB since #34030 for Qwen4-35B-A3B. [Issue #34308](https://github.com/ggml-org/llama.cpp/issues/34308)
5. **SYCL heap corruption at grouped-MoE XMX GEMM on Arc A770** — "double free or corruption" at build 13151. [Issue #34314](https://github.com/ggml-org/llama.cpp/issues/34314)
6. **HIP: MMA_F16 flash attention requires gqa_ratio ≥ 2** — MHA models (gqa_ratio = 1) never reach matrix cores on AMD; a structural perf gap rather than a crash. [Issue #33761](https://github.com/ggml-org/llama.cpp/issues/33761)
7. **Vulkan iGPU: CPU-resident layers consume device memory** — layers intended for the host still occupy the Vulkan host buffer, an accounting/allocation bug on Windows. [Issue #31538](https://github.com/ggml-org/llama.cpp/issues/31538)
8. **RVV vec_dot wrong results at VLEN 512/1024** — affects 6 quant types on RISC-V; silent numerical corruption. [Issue #34484](https://github.com/ggml-org/llama.cpp/issues/34484)
9. **ROCm/HIP buffer allocation failure loading Qwen4 35B A3B Q6/Q8** on 7900XTX. [Issue #34093](https://github.com/ggml-org/llama.cpp/issues/34093)
10. **Speculative decoding logprobs all 0.0** — with spec decoding enabled, every token reports `p=1.0`, downstream-breaking for scoring/routing. [Issue #27972](https://github.com/ggml-org/llama.cpp/issues/27972)
11. **`--spec-type ngram-mod` acceptance collapse in JSON tool calls** — drops from 79% → 10.9% inside JSON-escaped coding-agent tool calls. [Issue #33299](https://github.com/ggml-org/llama.cpp/issues/33299)
12. **Vulkan DeviceLostError on Radeon 780M starting at b10369**. [Issue #31402](https://github.com/ggml-org/llama.cpp/issues/31402)
13. **Multimodal prompt processing ~3.5x slower on aarch64 since b12211** (F16 mmproj); text-only unaffected. [Issue #32712](https://github.com/ggml-org/llama.cpp/issues/32712)
14. **Realtime UTF-8 split fix** — streaming text deltas no longer cut multi-byte characters (fix PR open). [PR #34676](https://github.com/ggml-org/llama.cpp/pull/34676)

## What This Means for Application Developers

- **Don't assume backend parity.** Multiple open reports show meaningful KLD divergence between builds and between Vulkan/ROCm/CUDA for the same Qwen4 model. If you run evaluations or routing logic with hard numeric thresholds, pin a known-good build and validate across backends before upgrading.
- **Qwen4-35B-A3B is currently the highest-risk model to deploy.** It appears in the majority of today's regression reports (KLD divergence, MoE cache corruption, Vulkan token spam, CUDA OOM, ROCm allocation failure). Treat Qwen3.6 as the safer default for production traffic until these clear.
- **Speculative decoding has two open correctness caveats:** logprobs are unreliable under spec decoding ([#27972](https://github.com/ggml-org/llama.cpp/issues/27972)), and ngram-mod acceptance collapses on JSON tool-call payloads ([#33299](https://github.com/ggml-org/llama.cpp/issues/33299)). If you build agents that parse logprobs or rely on structured tool-call output, disable spec decoding or validate carefully.
- **Memory savings are coming for draft models.** Shared compute buffers between draft and target contexts ([#34202](https://github.com/ggml-org/llama.cpp/pull/34202)) and MoE cache with tensor parallelism ([#33479](https://github.com/ggml-org/llama.cpp/pull/33479)) will materially reduce VRAM pressure for speculative and MoE serving once merged.
- **Vulkan users on iGPUs should watch memory accounting.** Issue [#31538](https://github.com/ggml-org/llama.cpp/issues/31538) means CPU-offloaded layers silently consume device memory, which can push you into OOM earlier than your `-ngl` math predicts.
- **Streaming clients should note the UTF-8 fix** ([#34676](https://github.com/ggml-org/llama.cpp/pull/34676)) — if you render realtime deltas verbatim, you may currently see split multi-byte characters until this lands.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-14

## 1. Today's Highlights

No new releases landed in the last 24 hours; the project is in a heavy bug-fix and review cycle. The most notable activity clusters around **KV cache invalidation under thinking-level switching (#20253)**, which was closed, and a **silent blob-corruption path (#20349)** where a corrupted cached blob loads without verification and produces wrong output — arguably the most consequential open issue today. On the PR side, incremental work continues on the MLX runner (Qwen4/3.8 MXFP8 kernels, cache bounding), llama-server stream error propagation, and several CLI/`/save` and `/set think` correctness fixes.

---

## 2. Releases & Breaking Changes

None in the last 24h.

One configuration surface change is in flight: **PR #20076** introduces an opt-in `OLLAMA_MLX_CACHE_LIMIT` (bytes) env var for the MLX runner, which previously derived prompt/prefix cache bounds solely from host memory pressure. No migration required, but MLX-on-darwin deployments with competing memory consumers should track it.

---

## 3. New Model & Hardware Support

- **Multi-file GGUF import (#5245)** — Long-standing request (169 👍, 116 comments) for loading split GGUF shards the way safetensors are handled. Still open; high community demand.
- **Video input via llama-server (PR #12962, closed)** — Native API `videos` fields, OpenAI-compatible `video_url`, and desktop attachments for local multimodal GGUF models; unsupported backends reject video requests pre-inference. Merged/closed community effort.
- **Nemotron Bolt support (PR #20464, closed)** — Renderer selection from chat template, post-tool-result turn continuation, 8-bit per-layer embeddings on quantized imports, shared projection kept at source precision.
- **Qwen4 / Qwen3.8 MXFP8 kernels (PR #20339)** — Flash-next MXFP8 projection, connection, and shared-expert Metal kernels in the MLX runner.
- **AMD APU memory budgeting (#20435)** — Open question on enforceable combined physical memory budget on shared-memory APUs (Radeon 890M).
- **MLX load check on Apple Silicon (#20177)** — `qwen4:35b-a3b-nvfp4` refused on 32 GB Macs because host-backed PLE tables are counted toward the load budget.

---

## 4. Performance & Optimization

- **Qwen4/3.8 MXFP8 Metal kernels (PR #20339)** — Decode is launch-count bound; fuses small-row MXFP8 projections into single launches, folds hyper-connection silu/stream-mix into projection epilogues. No published throughput numbers yet.
- **MLX cache bounding (PR #20076)** — `OLLAMA_MLX_CACHE_LIMIT` bound on prompt/prefix caches; relevant on darwin where the memory monitor always succeeds and caches grew unbounded.
- **MLX embedding truncation (PR #20031)** — Preserves token IDs when truncating text embeddings, keeps original prefix and EOS reservation, honors `truncate:false`, retains 413 batch-limit retry.
- **cgroup headroom bounding (PR #19848)** — Caps finite cgroup memory headroom by host RAM (counterpart to llama.cpp #32811).
- **Skip deprecated context tokenize on `/v1/completions` (PR #20407)** — Removes an extra full-prompt tokenize per non-raw request on the completions path; `/api/generate` unchanged. Part of #20298.

---

## 5. Stability & Regressions

Ranked by severity:

1. **Silent blob corruption on load (#20349, OPEN)** — `loadModel`/`scheduleRunner` never verify blobs; a corrupted cached blob serves wrong output silently. Distinct from the download-path fix (#17520/#17537). **No fix PR referenced.** Highest-severity open item.
2. **Goroutine and semaphore leak on client disconnect (#17131, OPEN)** — `GenerateHandler`, `ChatHandler`, `PushHandler`, `handleNativeChat` block on an unbuffered channel send; leaked goroutines and runner semaphore slots accumulate under churn. **No fix PR referenced.**
3. **Mid-stream llama-server SSE errors swallowed (PRs #19936, #20107)** — Runtime failures after SSE start return partial text as success. PRs propagate errors and treat premature stream close as failure; test covers `/v1/completions` returning partial text, runner error, and `[DONE]`. Open.
4. **KV cache not reused across thinking levels (#20253, CLOSED)** — Cache invalidated whenever `think` changes on Qwen4 35B; closed, but verify the fix in your version.
5. **`think:"high"`/`"max"` silently run `medium` on qwen3.8 (#18632, OPEN)** — Documented values are `[false, "low", "medium", "xhigh"]`; out-of-range strings are accepted without error and quietly run the default. **No fix PR referenced.**
6. **HF pull substring match (#19976, CLOSED)** — `:Q2_0` pulls `PQ2_0.gguf` when both exist, then fails with tensor size overflow. Closed; check your registry tags.
7. **Model load hangs on Windows (#20469, OPEN)** — Repeated indefinite "Loading..." reports; no root cause identified.
8. **`qwen3.8:27b` illegal instruction on Windows (#20212, OPEN)** — `llama-server` terminates with `exit status 0xc000001d`; needs more info.
9. **Cloudflare R2 download failures on Windows 11 (#20431, OPEN)** — Version 0.40.22.

Also landed: **PR #20473** pairs parallel tool results with preceding calls (fixes #18762), and **PR #20478** stops HTML-escaping JSON in Go templates, matching reference `tojson` behavior for tool-call history.

---

## 6. What This Means for Application Developers

- **Validate your blob cache.** Until #20349 is fixed, a bit-rotted or partially-written blob will load and produce wrong output with no error. If you run long-lived registries, consider checksum verification at the storage layer or periodic re-pulls.
- **Watch concurrency on disconnects.** If your gateway cancels in-flight requests frequently, #17131 means goroutines and semaphore slots leak. Monitor process goroutine counts and restart runners periodically until fixed.
- **Treat thinking-level strings as validated input.** On qwen3.8-family models, out-of-range `think` values are accepted silently (#18632); normalize to the model's advertised levels from `/api/show` rather than passing user strings through.
- **Pin thinking levels per agent to preserve cache.** #20253 showed `think` changes invalidate KV cache on Qwen4; keep the level constant within a conversation for prefix reuse.
- **Stream error handling is improving.** If you parse SSE from `/v1/completions`, PRs #19936/#20107 will surface mid-stream failures as errors instead of truncated-success; make sure your client distinguishes error frames from `[DONE]`.
- **Tag-specificity matters for HF pulls.** Prefer explicit filenames over `:Q2_0`-style suffixes to avoid substring-match pulls (#19976).
- **MLX on macOS: set `OLLAMA_MLX_CACHE_LIMIT`** if you co-locate other fixed-size memory consumers; default cache growth is unbounded on darwin (PR #20076).

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-14

## 1. Today's Highlights

No releases landed in the last 24h, but the issue tracker was very active: **47 issues** were touched, dominated by proxy/LLM-translation correctness bugs and a wave of stale-tag housekeeping. On the PR side, a notable packaging refactor is underway (#58472, #58469) that will ship LiteLLM as universal wheels backed by a shared native runtime, and the Fleet/control-plane management surface continues to expand (#55636, #57739, #57743). Security-relevant regressions surfaced today in cache-permission enforcement (#58423) and Bedrock guardrail exception handling (#57475).

## 2. Releases & Breaking Changes

- **Universal SDK wheels with pinned native runtime** — [PR #58472](https://github.com/BerriAI/litellm/pull/58472): Both SDKs will install the same native runtime as a dependency. **Breaking:** users installing prereleases by name with older `uv` versions must upgrade `uv` or pin the matching `litellm-core` version explicitly. Groundwork for splitting SDK and Rust extension into separate wheels: [#58469](https://github.com/BerriAI/litellm/pull/58469), [#58538](https://github.com/BerriAI/litellm/pull/58538).
- **1.112 backport of DB startup/repository transaction fixes** — [PR #58540](https://github.com/BerriAI/litellm/pull/58540): addresses PgBouncer transaction-mode pooler failures (12 of 256 valid virtual keys returning HTTP 401 in a two-worker run). Worth tracking if you run 1.112 behind PgBouncer.

## 3. New Model & Hardware Support

- **Bedrock `vpcConfig` for batch jobs** — [Issue #58055](https://github.com/BerriAI/litellm/issues/58055): feature request to set `subnetIds` / `securityGroupIds` on Bedrock batch models so `/v1/batches` jobs run inside a VPC.
- **Bourse provider onboarding** — [Issue #41035](https://github.com/BerriAI/litellm/issues/41035): OpenAI-compatible reseller of unused capacity; works today via existing OpenAI-compatible routing, docs PR requested.

## 4. Performance & Optimization

- **vLLM `/health`-based routing** — [Issue #58482](https://github.com/BerriAI/litellm/issues/58482): proposal for opt-in per-deployment engine health checks (`GET /health`) to route chat/embedding requests without generating tokens — relevant for large vLLM fleets where token-generating health probes are expensive.
- **Overhead latency metric scope** — [Issue #57343](https://github.com/BerriAI/litellm/issues/57343, closed): `litellm_overhead_latency_metric` was reportedly including guardrail time despite docs saying otherwise. Operators relying on this metric for SLO dashboards should verify their version's behavior.
- **MCP progress-aware timeouts** — [Issue #57786](https://github.com/BerriAI/litellm/issues/57786): request to reset call timeout on each `notifications/progress` for long-running MCP tools, with an opt-in maximum.

## 5. Stability & Regressions (ranked by severity)

1. **Cache-control permission check fails open** — [Issue #58423](https://github.com/BerriAI/litellm/issues/58423, closed): `_PROXY_CacheControlCheck.async_pre_call_hook` catches unexpected exceptions, logs, and implicitly returns `None`, silently allowing requests through. Security-adjacent; closed, verify the fix in your version.
2. **Fallback configuration leaks across Routers** — [Issue #58434](https://github.com/BerriAI/litellm/issues/58434, closed): setting `default_fallbacks` on one Router is reused by later Routers after a 503 when `litellm.fallbacks` already has an entry. Router isolation bug; fixed.
3. **`max_parallel_requests` slots released too early for streaming Responses / text completions** — [Issue #58454](https://github.com/BerriAI/litellm/issues/58454, closed): with `max_parallel_requests: 1`, a second streaming request reaches the upstream concurrently instead of returning 429. Concurrency-limit correctness; fixed.
4. **Presidio guardrail misses tool-call arguments in history** — [Issue #41265](https://github.com/BerriAI/litellm/issues/41265, closed): sensitive values inside prior tool-call arguments were never scanned on `/v1/chat/completions` or `/v1/messages`. Compliance-relevant; closed.
5. **Bedrock Converse silently drops `reasoning_effort`** — [Issue #34105](https://github.com/BerriAI/litellm/issues/34105, closed): non-Anthropic/Nova2/gpt-oss models (e.g. Qwen3 on Bedrock) lose the parameter. Closed, but long-lived (opened July).
6. **Responses-to-Chat bridge drops `reasoning_text`** — [Issue #40654](https://github.com/BerriAI/litellm/issues/40654, open): streaming and non-streaming results lose plaintext reasoning when routed as `openai/responses/<model>`.
7. **Health checks fail hard on offline hosts** — [Issue #34281](https://github.com/BerriAI/litellm/issues/34281, open, 15 comments): HomeLab-style ad-hoc hosts cause hard failures instead of graceful degradation. Highest-comment issue today; still open.
8. **Alibaba DeepSeek V4.1 Flash `reasoning_content` missing from streams** — [Issue #41049](https://github.com/BerriAI/litellm/issues/41049, open).
9. **Cache key varies with request-body key order** — [Issue #40128](https://github.com/BerriAI/litellm/issues/40128, closed): identical requests miss cache due to insertion-order hashing in `caching.py`.
10. **Sensitive-data masker misses plural field names** — [Issue #40104](https://github.com/BerriAI/litellm/issues/40104, closed): `password`/`secrets`/`certificates` not matched.
11. **Aporia guardrail forwards original content on modify/rephrase verdicts** — [Issue #41097](https://github.com/BerriAI/litellm/issues/41097, open).
12. **Provider error message lost on 200-with-error-body** — [Issue #57770](https://github.com/BerriAI/litellm/issues/57770, closed): callers get empty `OpenAIException -` messages, hampering retry classification.

## 6. What This Means for Application Developers

- **Streaming accounting**: if you log or bill from streamed calls, note [#57795](https://github.com/BerriAI/litellm/issues/57795) — costs may come from partial usage or output-token estimates when the provider's final usage block never arrives (client disconnects, broken upstream streams). Don't treat logged cost as authoritative in those cases.
- **Reasoning fields are fragile across bridges**: multiple open/closed issues ([#40654](https://github.com/BerriAI/litellm/issues/40654), [#41049](https://github.com/BerriAI/litellm/issues/41049)) show `reasoning_content`/`reasoning_text` being dropped or not converted depending on endpoint and provider. If your agent relies on chain-of-thought passthrough, test the specific route (Responses bridge vs. chat completions vs. Bedrock Converse) end-to-end.
- **Guardrails are not uniformly enforced**: tool-call argument scanning (#41265) and Aporia verdict handling (#41097) have had gaps. For PII/compliance-critical apps, do not assume the proxy-injected guardrail covers all message surfaces.
- **Concurrency limits can be optimistic**: if you depend on `max_parallel_requests` to protect an upstream, verify behavior for streaming Responses/text completion calls (#58454) — 429 enforcement was weaker than for chat completions.
- **Plan `uv` upgrades** if you pin prerelease wheels by name: the native-runtime packaging change (#58472) will require a newer `uv` or explicit `litellm-core` pinning in CI.
- **MCP gateway operators**: watch [#57786](https://github.com/BerriAI/litellm/issues/57786) for progress-aware timeouts if you run long-lived MCP tools through the proxy; also [PR #58383](https://github.com/BerriAI/litellm/pull/58383) adds Terraform support for `allowed_tools` and AWS SigV4 credentials on `litellm_mcp_server`.

*Note: of the 47 issues updated today, roughly half carry the `stale` tag and many were closed as part of routine triage — treat the closed status as one data point and validate fixes against your deployed version.*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-14

## 1. Today's Highlights

The most active thread today is a **severe performance regression** in Unsloth Desktop v0.1.933-beta, where Qwen4-35B-A3B drops from ~49 t/s to 18–20 t/s on RX 6800 XT after the bundled llama.cpp update (Issue [#22854](https://github.com/unslothai/unsloth/issues/22854)); a similar 70→20 t/s regression on RTX 3060 is reported in [#22937](https://github.com/unslothai/unsloth/issues/22937). On the fix side, a cluster of PRs from `danielhanchen` addresses **silent wrong-weight bugs in LoRA merges on packed GGUF bases** (PR [#23472](https://github.com/unslothai/unsloth/pull/23472)) and **GRPO/RLOO reference-model handling** ([#23475](https://github.com/unslothai/unsloth/pull/23475)). Studio work continues on AMD ROCm KV-cache policy ([#22924](https://github.com/unslothai/unsloth/pull/22924)) and a Vulkan iGPU spill-floor fix ([#23351](https://github.com/unslothai/unsloth/pull/23351)).

## 2. Releases & Breaking Changes

**No new releases in the last 24h.**

Adjacent to releases, two CLI/Python API behavior changes are proposed in open PRs:
- **`use_async=True` with `fast_inference=True` will be refused** at `from_pretrained()` time rather than silently failing later. Applies to `FastLanguageModel`, `FastModel`, and `FastVisionModel`. [PR #23470](https://github.com/unslothai/unsloth/pull/23470)
- **`merge_and_unload()` / `unload()` will be refused on pipeline-parallel split models**, since non-local stages hold stale CPU copies. [PR #23460](https://github.com/unslothai/unsloth/pull/23460)

## 3. New Model & Hardware Support

- **AMD Strix Halo memory sizing (Linux HIP)**: Studio was capping GPU free memory at host `MemAvailable` and ignoring the BIOS carve-out, causing under-sized loads on 32 GB RAM / 96 GB VRAM configs. [PR #19551](https://github.com/unslothai/unsloth/pull/19551) (CLOSED/merged).
- **Vulkan iGPU (Radeon 780M) layer placement**: prevents reasoning models on spilled Vulkan loads from being forced to the 32K context floor; layers stay on GPU. Fixes Studio half of [#20518](https://github.com/unslothai/unsloth/issues/20518). [PR #23351](https://github.com/unslothai/unsloth/pull/23351)
- **RTX Spark / GB10 (sm_121) admitted to VAE strip decode and folded upsample caps** in diffusion pipeline. [PR #23469](https://github.com/unslothai/unsloth/pull/23469)
- **MLX speculative decoding**: drafter now retains prompt context across prompt-cache hits, improving acceptance on follow-up turns. [PR #23459](https://github.com/unslothai/unsloth/pull/23459)
- **AMD Windows bitsandbytes ROCm DLL selection** now keyed by `torch.version.hip` rather than filename suffix integer. [PR #22931](https://github.com/unslothai/unsloth/pull/22931)
- **ROCm 10.x messaging** corrected — ROCm 10.x still ships the HIP 7 runtime ABI. [PR #22932](https://github.com/unslothai/unsloth/pull/22932)
- Community feature requests still open: **Snapdragon NPU (HTP/AdrenoCL)** working build ([#21488](https://github.com/unslothai/unsloth/issues/21488), CLOSED as resolved-by-author), **older AMD XDNA NPUs (Ryzen AI 100/200)** ([#18501](https://github.com/unslothai/unsloth/issues/18501)), **AMD ONNX (OGA) + NPU/iGPU hybrid execution** ([#20835](https://github.com/unslothai/unsloth/issues/20835)).

## 4. Performance & Optimization

- **Severe Dec-11 regression**: Unsloth Desktop v0.1.933-beta + new llama.cpp → Qwen4-35B-A3B (UD-IQ3_XXS) **49 t/s → 18–20 t/s** on RX 6800 XT. [Issue #22854](https://github.com/unslothai/unsloth/issues/22854)
- **Parallel regression on RTX 3060**: **70 t/s → 20 t/s** after 2025-12-11 update. [Issue #22937](https://github.com/unslothai/unsloth/issues/22937)
- **ROCm KV-cache policy fix (in flight)**: on ROCm, Qwen4 Auto keeps **f16 KV cache** once an f16 plan reaches **64K** instead of stepping down to q8_0 — because llama.cpp has no fast quantized-KV HIP decode kernel (`unslothai/llama.cpp#501` is CUDA-only). [PR #22924](https://github.com/unslothai/unsloth/pull/22924)
- **FLUX.3 Klein on sm89 (L4)**: sharing one int8 activation rotation across `NativeWeightOnlyLinear` layers yields **~3% faster eager steps** where torch.compile is unavailable. [PR #23442](https://github.com/unslothai/unsloth/pull/23442)
- **Studio startup JS bundle back under budget**: from **1258.2 KB → ≤1241.9 KB** transfer by lazy-loading English strings with their surfaces. [PR #23437](https://github.com/unslothai/unsloth/pull/23437)
- **MLX scope churn removed**: MLX generation scopes now persist between replies. [PR #23435](https://github.com/unslothai/unsloth/pull/23435)

## 5. Stability & Regressions

Ranked by severity:

1. **Silent wrong weights on packed GGUF LoRA merge (training correctness)** — MoE expert LoRA merged twice after `merge_adapter()`, and `unload()` drops kept GGUF blocks. Fix PR: [#23472](https://github.com/unslothai/unsloth/pull/23472).
2. **Auto-fit non-finite norm breaks clipping reference** — a non-finite previous global norm poisons the in-backward step. Fix PR: [#23471](https://github.com/unslothai/unsloth/pull/23471).
3. **GRPO/RLOO reference model built from checkpoint instead of in-memory policy** — wrong baseline when SFT then GRPO run in the same process with `beta > 0`. Fix PR: [#23475](https://github.com/unslothai/unsloth/pull/23475).
4. **Inkling-2-Mini-GGUF crashes llama-server on Windows/ROCm** — `0xC0000409` / `0xC0000374` after ~100 tokens on Radeon 8060S. [Issue #20480](https://github.com/unslothai/unsloth/issues/20480)
5. **llama-server 0xC0000374 on ROCm (Radeon 890M, gfx1150)** — crash on v0.1.926-beta. [Issue #20432](https://github.com/unslothai/unsloth/issues/20432)
6. **Long-chat full prefill after model reload** — slot KV only saved on idle auto-unload. [Issue #9037](https://github.com/unslothai/unsloth/issues/9037)
7. **Qwen4-35B-A3B GGUF merged export fails on PLE/ngram embedding tensor mapping** after successful AMD QLoRA. [Issue #22973](https://github.com/unslothai/unsloth/issues/22973)
8. **Windows Smart App Control blocks unsigned `libtorchaudio.pyd`** (`0xc0e90002`). [Issue #22805](https://github.com/unslothai/unsloth/issues/22805)
9. **Qwen4 skill regression in Studio training on CPU** — `KeyError: 'completion'` on chat datasets (CLOSED). [Issue #23287](https://github.com/unslothai/unsloth/issues/23287)
10. **Agent tool-call loop bug** — `call_0` repeats, second tool call stops run (CLOSED). [Issue #23164](https://github.com/unslothai/unsloth/issues/23164)

Environment/user-flow issues (Windows update manager stuck, missing GGUF quants, audio.cpp VRAM overestimate, Docker paste mount, Pi session image ordering) are tracked separately in #23086, #23350, #22815, #23405, #23348.

## 6. What This Means for Application Developers

- **If you're on AMD ROCm, pin your Unsloth Desktop version until the Dec-11 regression is root-caused.** The 49→20 and 70→20 t/s drops are both tied to the bundled llama.cpp runtime bump, not your model config. Watch #22854 and #22937.
- **Audit any LoRA trained on a packed GGUF base before shipping.** The MoE double-merge and `unload()` block-drop bugs in [#23472](https://github.com/unslothai/unsloth/pull/23472) produce silently wrong weights — no exception raised. If you trained Qwen4-MoE LoRAs and merged them, re-merge from the adapter after this lands.
- **RLHF pipelines mixing SFT → GRPO/RLOO in one process**: your reference model may currently be the SFT checkpoint, not the policy snapshot you intended. If you rely on `beta > 0` KL anchoring, verify against [#23475](https://github.com/unslothai/unsloth/pull/23475) before trusting your reward numbers.
- **Multi-GPU pipeline-parallel users**: `merge_and_unload()` on split models will start raising — this is intentional, because the call was silently returning stale non-local stages. Export via checkpoint consolidation instead.
- **vLLM `fast_inference` users on Windows without Triton**: the FLUX.3/sm89 rotation sharing gives a modest eager-mode win, but the bigger takeaway is that AMD ROCm still lacks a fast quantized-KV decode path in llama.cpp — if you're deploying on Strix Halo or 890M, prefer f16 KV at 64K over q8_0 at higher context.
- **Studio remote-access / mobile users**: durable run semantics are being extended to live streams so tab backgrounding no longer kills in-flight turns ([#23319](https://github.com/unslothai/unsloth/pull/23319)). Until merged, avoid relying on long live-streamed generations over Tailscale/Cloudflare from mobile.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*