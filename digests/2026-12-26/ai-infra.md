# AI Infrastructure Digest 2026-12-26

> Generated: 2026-12-26 01:03 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Ecosystem
**Date: 2026-12-26**

---

## 1. Ecosystem Overview

Today's activity confirms a maturing but still fragmented inference stack, with the frontier of engineering effort shifting decisively from raw kernel throughput toward **KV-cache tiering, prefix reuse, and agentic workload semantics**. Serving engines (vLLM, SGLang) are competing on memory hierarchy design — offload connectors, unified store admission, and PD-disaggregation transfer — while local runtimes (llama.cpp, Ollama, Unsloth) are racing to onboard new model families (Qwen4 MoE, Kimi-K3) and fix correctness regressions across non-CUDA accelerators. Gateways (LiteLLM) and fine-tuning frameworks (Unsloth) are increasingly defined by **supply-chain hardening, observability correctness, and guardrail integrity** rather than feature velocity. A consistent cross-cutting signal: tool-call parsing, reasoning-segment separation, and speculative-decoding correctness are the industry's sharpest edges, and they cut across every layer.

---

## 2. Activity Comparison

| Project | Issues (active today) | PRs (active today) | Release Status | Notable Today |
|---|---|---|---|---|
| **vLLM** | Heavy (stability + RFCs; 8+ ranked regressions) | Very high (427 contributors in v0.36.0; 1,055 commits) | **v0.36.0 shipped** | Qwen4 MoE multi-vendor; KV-offload RFC cluster |
| **SGLang** | Heavy (69 issues updated) | Moderate (multiple NPU/AMD/diffusion PRs) | None in 24h | XPU/MLU/PPU roadmaps; PD-KV transfer roadmap |
| **llama.cpp** | Moderate–high (12 ranked regressions) | High (device-backend heavy) | **6 builds shipped** (b13709–b13716) | SYCL/OpenCL/Vulkan gains; Vulkan fusion regression |
| **Ollama** | Moderate (10 ranked items) | Moderate | None in 24h | Context-size default shift pending; MLX/agent work |
| **LiteLLM** | High (streaming/guardrail/router bugs) | Moderate | **v1.115.1 + v1.114.3** | Cosign supply-chain hardening |
| **Unsloth** | Moderate (10 ranked items) | High (maintainer batch) | None in 24h | Studio reliability; Mac KV-cache reuse |

**Read:** vLLM and llama.cpp had release-bearing days; SGLang, Ollama, and Unsloth were in-flight; LiteLLM shipped patch releases. Issue volume correlates with production surface area — vLLM and LiteLLM carry the heaviest operational bug load because they sit in high-traffic deployments.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **Qwen4 MoE** | ✅ NVIDIA/ROCm/XPU + NVFP4 | ⚠️ Via NPU/AMD PRs | ⚠️ Adreno prefill opt | ⚠️ MLX runner (panic open) | ⚠️ Image path |
| **Kimi-K3** | — | ✅ AMD monokernel MLA | — | — | — |
| **DeepSeek-V4.1-Flash** | — | ✅ NPU INT8 indexing | ⚠️ Vulkan FA bug | ⚠️ MLX only | — |
| **MiniMax-H3** | — | ✅ Diffusion perf | — | — | ✅ INT8 on 8–12 GB |
| **GLM-5.x / GLM-V** | ✅ ViT tracker | ⚠️ Launch issue on H20 | ⚠️ GLM5.3 stale | ⚠️ Parser hardening | — |
| **T-Head PPU / Cambricon MLU** | — | ✅ Roadmaps | — | — | — |

**Verdict:** **vLLM leads on breadth and hardware coverage** for flagship models (Qwen4 MoE across three vendors with quantized recipes). **SGLang leads on emergent/regional hardware** (Ascend NPU, Cambricon MLU, T-Head PPU) and is the fastest to land DeepSeek-V4.1/Kimi-K3 kernel work. **Unsloth leads on consumer-hardware accessibility** (small-VRAM video). llama.cpp and Ollama are in catch-up mode on Qwen4 correctness rather than leading on architecture support.

---

## 4. Performance Frontier

Effort is **concentrated on the KV/memory hierarchy**, not on raw matmul:

- **KV-cache tiering & reuse** — the dominant theme across three projects:
  - vLLM: unified store admission, zero-overhead offload, NIXL pinning, prefix-cache hot-path micro-opts (Θ(L·Q²) → linear rescan elimination).
  - SGLang: radix-cache long-prefix preservation, host-cache pricing in prefill LPM, PD-disaggregation KV-transfer roadmap.
  - Unsloth: Mac MLX KV-cache reuse across turns for hybrid/gpt-oss/Gemma 3.
- **Distributed serving (PD disaggregation)** — vLLM and SGLang both investing; vLLM carries an open segfault (NIXL `loadRemoteMD`).
- **Quantization & kernel specialization** — llama.cpp dominates here today: Vulkan `mul_mmq_cm1` on Xe1, SYCL XMX, IQ4_NL mat-vec, ternary-weight Hadamard discussion. vLLM ships NVFP4 recipes.
- **Batching / scheduling** — vLLM adaptive prefill budget; SGLang capacity-aware decode placement.
- **Speculative decoding** — flagged as *the riskiest* area: llama.cpp (CUDA MTP crash, IQ batch-invariance) and vLLM (GDN draft-state rollback) both carry open spec-decode correctness bugs.

**Read:** The frontier has moved from "can we quantify faster" to "**can we keep the right KV blocks resident across tiers and turns**." That is the defining infrastructure problem for agentic workloads in 2027.

---

## 5. Layer Positioning

| Layer | Projects | Core Responsibility | Today's Focus |
|---|---|---|---|
| **Serving engine (datacenter)** | **vLLM, SGLang** | High-throughput multi-tenant inference, PD disaggregation, multi-vendor GPUs | KV store admission, hardware coverage, spec-decode correctness |
| **Local runtime (edge/desktop)** | **llama.cpp, Ollama** | Single-node/multi-slot inference, GGUF, consumer GPUs & iGPUs | Non-CUDA backends, context defaults, slot management |
| **Gateway / proxy** | **LiteLLM** | Routing, budgets, guardrails, provider abstraction | Streaming correctness, guardrail bypass, error-code standardization |
| **Training / fine-tuning** | **Unsloth** | LoRA/finetune, GGUF export, Studio UX | Update hygiene, prefix caching, tool-use reliability |

**Key distinction:** vLLM/SGLang optimize *per-token economics at scale*; llama.cpp/Ollama optimize *portability and accessibility*; LiteLLM optimizes *control plane correctness* (a bug here affects many downstream engines at once); Unsloth optimizes the *training-to-serving handoff* (quantized export, FP8 vs int8 base semantics).

---

## 6. Trend Signals

**1. KV cache is now a first-class subsystem, not an optimization.**
Every engine is building tiering (GPU → CPU → SSD), admission policy, and cross-turn reuse. *Watch:* vLLM #76227 (admit policy dominates prefix-hit-rate, not eviction) and SGLang #60553. **Action:** for agentic workloads, model your KV residency explicitly — engines are exposing policy knobs but not yet sane defaults.

**2. Tool-call & reasoning parsing is the ecosystem's most persistent correctness liability.**
Silent failures span vLLM (quoted sentinels, truncation), SGLang (`gpt-oss` dotted names, `k2_horizon` empty content), Ollama (Gemma4), and llama.cpp (MCP stdio deadlock). **Action:** never trust parser output without an eval harness that tests namespaced tool names, truncation, and reasoning-effort settings.

**3. Speculative decoding is not production-safe across the board.**
Open crashes/regressions in llama.cpp (CUDA MTP ≥2, IQ batch-invariance) and vLLM (GDN draft-state). **Action:** pin builds and validate greedy-sampling losslessness before enabling.

**4. Multi-vendor hardware is a genuine axis of competition.**
SGLang's XPU/MLU/PPU/NPU roadmaps and vLLM's Qwen4 across NVIDIA/ROCm/XPU show non-NVIDIA is no longer a second-class path. **Action:** if evaluating cost/latency across regions, non-NVIDIA accelerators are viable but mostly *contributor-driven, not production-qualified*.

**5. Guardrails and observability correctness lag feature velocity.**
LiteLLM's streamed `/v1/responses` guardrail bypass and lossy OTEL tool-call rendering mean **streaming + guardrails is currently unsafe**. **Action:** disable stream mode on guardrailed Responses paths; pin to builds with the fix PRs.

**6. Update/supply-chain hygiene is emerging as a differentiator.**
LiteLLM Cosign artifacts; Unsloth rollback-aware updater and stale-dependency refresh. **Action:** for self-hosted deployments, adopt rollback-aware update paths — both projects shipped fixes exactly because stale builds persisted in the wild.

**7. Structured error semantics are being standardized.**
Ollama's `error.code: context_length_exceeded` and LiteLLM's error-code work signal a shift away from free-text error matching. **Action:** migrate clients to `error.code`; free-text matching is a future breakage.

**8. Default context sizing is in flux.**
Ollama's pending "largest that fits" default (#20883) will change VRAM residency and multi-model co-residency. **Action:** pin context explicitly; do not rely on defaults in capacity planning.

---

**Bottom line for decision-makers:** Ship Qwen4 on vLLM v0.36.0 (broadest coverage); treat spec-decode and tool-parsing as gated features requiring your own validation; architect agentic serving around KV residency policy; and do not deploy streaming guardrails on LiteLLM until the fix lands. The ecosystem's center of gravity has definitively shifted from kernels to **cache, correctness, and control plane**.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-26

## 1. Today's Highlights

vLLM shipped **v0.36.0** with a massive 1,055 commits from 427 contributors, headlined by Qwen4 MoE support across NVIDIA, AMD ROCm, and Intel XPU — plus RedHat NVFP4 and DGX Spark recipes. The KV-offload and connector subsystem is the center of gravity right now: a cluster of interlocking RFCs (unified store admission, zero-overhead offloading, TP-agnostic offload, NIXL pinning) are converging on a redesign of how KV cache is admitted, stored, and shared across tiers. Meanwhile, tool-parser correctness remains a persistent pain point, with several bugfix PRs landing against marker-leak and quoted-sentinel edge cases across K2 Horizon, LFM2, Step3, and HYV4 parsers.

## 2. Releases & Breaking Changes

- **v0.36.0** released. Highlights: Qwen4 MoE (NVIDIA/ROCm/XPU), RedHat NVFP4 + DGX Spark recipes, Amazon-FMR Ergo on NVIDIA and AMD MIADC. [Release](https://github.com/vllm-project/vllm/releases)
- No explicit breaking changes or migration notes were included in the truncated release body. Treat as a feature release; verify config compatibility if you pin `OffloadingConnector` or NIXL connectors, since related RFCs are actively in flight.
- In-flight design changes worth tracking for future breakage: **live engine reconfiguration** (hot reload / warm restart) [RFC #73184](https://github.com/vllm-project/vllm/issues/73184), **batched serializable connector-manager interface** [RFC #68678](https://github.com/vllm-project/vllm/issues/68678), and **key-based linear kernel dispatch** (`init_linear_kernel(weight_key, activation_key, layer)`) [RFC #76456](https://github.com/vllm-project/vllm/issues/76456).

## 3. New Model & Hardware Support

- **Qwen4 MoE** across NVIDIA, AMD ROCm, and Intel XPU, with RedHat NVFP4 and DGX Spark recipes (#71659, #71866, #60650, #74366).
- **Amazon-FMR Ergo** on NVIDIA and AMD MIADC.
- **ViT Full CUDA Graph** tracker open for multimodal models (Qwen3-VL, Qwen3.5, GLM-V, Kimi K2.5) to eliminate per-ViT-forward kernel launch overhead. [Issue #38175](https://github.com/vllm-project/vllm/issues/38175)
- **DSpark / DFlash speculative decoding** config resolution fix for `sample_from_anchor`. [PR #77948](https://github.com/vllm-project/vllm/pull/77948)

## 4. Performance & Optimization

- **Zero-overhead OffloadingConnector** tracking issue: goal is no measurable overhead when idle and no added TTFT on stores. [Issue #77160](https://github.com/vllm-project/vllm/issues/77160)
- **Unified KV store admission** for agentic/multi-turn workloads — trace replay on H200 with a 4x CPU tier showed prefix-hit-rate is dominated by admit policy, not eviction. [Issue #76227](https://github.com/vllm-project/vllm/issues/76227)
- **Prefix-cache hot path micro-opts** (all by zozo123): inline evict/insert in `BlockPool` [PR #73944](https://github.com/vllm-project/vllm/pull/73944); amortized shared-prefix lookups across sibling requests [PR #73878](https://github.com/vllm-project/vllm/pull/73878); block-hash snapshotting in `get_request_block_hasher` [PR #73863](https://github.com/vllm-project/vllm/pull/73863).
- **Multimodal placeholder rescanning** eliminated — was Θ(L·Q²) for Q markers in a prompt of length L. [PR #73883](https://github.com/vllm-project/vllm/pull/73883)
- **Structured-output reasoning-end rescans** skipped when delta can't close a block; bounds were O(D·(L+D)) per scheduler step. [PR #73886](https://github.com/vllm-project/vllm/pull/73886)
- **Adaptive prefill time budget** (opt-in, draft) for prompt-time admission. [PR #67811](https://github.com/vllm-project/vllm/pull/67811)
- **NIXL prefetch hints** acted on before request scheduling. [PR #70499](https://github.com/vllm-project/vllm/pull/70499)

## 5. Stability & Regressions

Ranked by severity:

1. **Segfault on decode in P/D disaggregation** — NIXL `loadRemoteMD` after prefill pod restart; no fix PR listed. [Issue #49238](https://github.com/vllm-project/vllm/issues/49238)
2. **CUDA illegal memory access (Xid 13/43)** on all TP ranks with Qwen4-35B-A3B-FP8 + NVFP4 KV + MTP + SimpleCPUOffloadConnector; no fix PR listed. [Issue #74789](https://github.com/vllm-project/vllm/issues/74789)
3. **Qwen4-35B-A3B BF16 wrong visual understanding** on solid-color images while Transformers is correct — multimodal correctness regression, high user impact. [Issue #77749](https://github.com/vllm-project/vllm/issues/77749)
4. **Lazy SimpleCPUOffload copies blocks forever on idle engine** (regression since #74537). [Issue #76426](https://github.com/vllm-project/vllm/issues/76426)
5. **Spec decode GDN draft state not rolled back** after partial acceptance with `method="draft_model"`. [Issue #77096](https://github.com/vllm-project/vllm/issues/77096)
6. **Startup hang** with `--enable-eplb` + MTP spec decode + pipeline parallel (Qwen3-Next-80B-FP8), 600s timeout — now **CLOSED**. [Issue #71119](https://github.com/vllm-project/vllm/issues/71119)
7. **Exllama/GPTQ OOB + uninitialized shared memory** when `in_features % 32 != 0` — now **CLOSED**. [Issue #70701](https://github.com/vllm-project/vllm/issues/70701)
8. **ROCm `get_device_attribute` static cache bug** returning stale values — **CLOSED**, but audit any ROCm deploy pinned before the fix. [Issue #71521](https://github.com/vllm-project/vllm/issues/71521)

Tool-parser correctness (steady trickle, low blast radius but observable in prod): Qwen3.5 `thinking_token_budget` leaks `reasoning_end_str` into `content` [#39697](https://github.com/vllm-project/vllm/issues/39697); Qwen3 parser turns quoted tool-call markup into real calls [#58147](https://github.com/vllm-project/vllm/issues/58147); literal `` stripped from tool-call args when reasoning parser is on [#76676](https://github.com/vllm-project/vllm/issues/76676); non-streaming parsers disagree when `max_tokens` truncates a call [#67513](https://github.com/vllm-project/vllm/issues/67513). Fix PRs today: [K2 Horizon #77949](https://github.com/vllm-project/vllm/pull/77949), [LFM2 #77923](https://github.com/vllm-project/vllm/pull/77923), [Step3 #77935](https://github.com/vllm-project/vllm/pull/77935), [HYV4 #77937](https://github.com/vllm-project/vllm/pull/77937).

## 6. What This Means for Application Developers

- **Qwen4 MoE is now first-class** across NVIDIA, ROCm, and XPU, including NVFP4. If you've been holding off on Qwen4 in production, v0.36.0 is the release to validate against.
- **Agentic workloads get first-class KV treatment.** The session-aware KV hints RFC [#52113](https://github.com/vllm-project/vllm/issues/52113) and unified store admission [#76227](https://github.com/vllm-project/vllm/issues/76227) are explicitly designed for the pattern where a child agent waits on a tool and resumes — tell the engine what's coming and it can pin/evict better. Worth tracking if you run multi-agent or long-prefix workloads.
- **Tool-call parsing remains the sharpest edge.** If you serve Qwen3/Qwen3.5, GLM, K2, LFM2, Step3, or HYV4 with `--tool-call-parser` + `--reasoning-parser`, test the quoted-sentinel and truncation cases in your own eval harness before upgrading — several fixes landed today but the failure surface is broad and you may hit one not yet covered.
- **RL frameworks**: if you monkey-patch vLLM, check [#68777](https://github.com/vllm-project/vllm/issues/68777) — the project is cataloging private-API workarounds with the explicit goal of promoting them to public APIs. Now is the time to file your patch so it lands upstream before it breaks.
- **Multimodal Qwen4 caveat**: verify vision outputs against the Transformers reference before shipping — [#77749](https://github.com/vllm-project/vllm/issues/77749) reports incorrect visual understanding on trivial inputs.
- **Don't rely on `get_device_attribute` on older ROCm builds**; upgrade past the fix in [#71521](https://github.com/vllm-project/vllm/issues/71521) if you query device attributes at runtime.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-26

## 1. Today's Highlights

No new releases landed in the last 24 hours, but issue activity was heavy (69 items updated). The most consequential thread is the arrival of two multi-vendor backend proposals — Intel XPU "paged-experts" and Cambricon MLU — signaling continued hardware-ecosystem expansion. On the stability side, several scheduler/cache correctness bugs remained open, including a scheduler `AssertionError` in `echo+logprobs` completions (#57059) and a hybrid-cache regression that re-prefills the entire prompt on the second conversational turn (#52720, now closed). Kernel-level correctness issues in `sgl_kernel` (shuffle/stride and GGML a8 variants) were closed.

## 2. Releases & Breaking Changes

None. No new releases in the last 24h.

## 3. New Model & Hardware Support

- **[RFC][XPU] paged-experts: Intel XPU support with Lookahead Expert Scheduling (LES) and SSD tier** — [#46520](https://github.com/sgl-project/sglang/issues/46520). Opt-in follow-ups to the Paged Experts design (#42557), targeting single-GPU MoE offload and iGPU.
- **[Roadmap][Feature] Support T-Head PPU (Zhenwu 810/810E/M890P)** — [#37519](https://github.com/sgl-project/sglang/issues/37519). Highest-priority roadmap for upstreaming T-Head SAIL.
- **[Roadmap][Feature] Cambricon MLU Backend Support** — [#45615](https://github.com/sgl-project/sglang/issues/45615).
- **[Roadmap] Apple Device Support (2026 Q2)** — [#19137](https://github.com/sgl-project/sglang/issues/19137) (closed/inactive). Roadmap for Apple Silicon remains open to contributors.
- **[RFC][Ascend] Establish SGLang NPU development skills** — [#56267](https://github.com/sgl-project/sglang/issues/56267), with PR [#56272](https://github.com/sgl-project/sglang/pull/56272) rebased on main.
- **PR [NPU] dsv4: native G64 KV + H128 INT8 indexing on 910B** — [#58429](https://github.com/sgl-project/sglang/pull/58429). Opt-in; replaces prior 7+2 layout for DeepSeek-V4.1 Flash.
- **PR [NPU] moe: optional DeepGEMM MegaGate + shared-expert MegaMoE on Ascend 950** — [#61681](https://github.com/sgl-project/sglang/pull/61681).
- **PR [AMD] Kimi-K3: consume monokernel Stage 1 MLA projections** — [#57470](https://github.com/sgl-project/sglang/pull/57470).
- **PR dflash: MRoPE support in DFlashDraftModel/DFlashWorkerV2** — [#61672](https://github.com/sgl-project/sglang/pull/61672), enabling multimodal targets (Qwen3-VL/Qwen3.5).

## 4. Performance & Optimization

- **[Tracking] RTX PRO 6000 Blackwell (SM120) performance** — [#60660](https://github.com/sgl-project/sglang/issues/60660). Actively tracking kernel defaults across Blackwell GPU variants (memory capacity, PCIe topology).
- **[Roadmap] KV Transfer Optimization in PD Disaggregation** — [#60553](https://github.com/sgl-project/sglang/issues/60553). Targets long-context/agentic workloads where cache prep/transfer dominates.
- **Diffusion perf PRs (Kandinsky6 SR, Wan2.2-Animate-2, Qwen-Image, MiniMax-H3)** — #61684, #61682, #61617, #61574. Reported wins include:
  - MiniMax-H3 (4× H200, TP=2×Ulysses=2): **−1.38% e2e (−1.012 s)**, −1.43% denoising stage, 4/4 wins ([#61574](https://github.com/sgl-project/sglang/pull/61574)).
  - Qwen-Image 20B on H200 SM90: Hopper tail-masked FA3 BCG + batched adaLN ([#61617](https://github.com/sgl-project/sglang/pull/61617)).
  - Kandinsky6 SR on B200 SM100: NDHWC KVAE fusions, DiT cross-block kernels, CUDA stitching ([#61684](https://github.com/sgl-project/sglang/pull/61684)).
- **Radix cache: preserve long device prefixes during partial eviction** — [#48096](https://github.com/sgl-project/sglang/pull/48096).
- **Scheduler: price host cache reloads in prefill LPM** — [#48539](https://github.com/sgl-project/sglang/pull/48539).
- **PD: capacity-aware decode session placement / overlap prefill rank publication & transfer retirement** — [#48541](https://github.com/sgl-project/sglang/pull/48541), [#48542](https://github.com/sgl-project/sglang/pull/48542).
- **Spec decode: raise EAGLE post-verify graph key bound via env var** — [#51057](https://github.com/sgl-project/sglang/pull/51057) (stacked on #51067).

## 5. Stability & Regressions

Ranked roughly by severity:

1. **Scheduler `AssertionError`** in `add_input_logprob_return_values` (`len(input_token_logprobs_val) != relevant_tokens_len`) when an `echo+logprobs` completion runs in a busy chunked-prefill batch (Qwen3.5-4B) — [#57059](https://github.com/sgl-project/sglang/issues/57059). **Open, no fix PR referenced.** Can kill the scheduler.
2. **Hybrid cache: second conversational turn re-prefills the entire prompt** on Qwen3.5/Qwen3.8 with `--hybrid-cache-checkpoints-level 2` (cached-token: 0 until turn 3) — [#52720](https://github.com/sgl-project/sglang/issues/52720) (**closed**). Major TTFT regression for chat workloads; verify your build includes the fix.
3. **Hybrid checkpoint boundary bug**: identical repeat restores 0 tokens when previous decode crossed a Mamba tracking boundary at level 2 — [#51901](https://github.com/sgl-project/sglang/issues/51901) (**closed**).
4. **`sgl_kernel` correctness** — `shuffle_rows`/`apply_shuffle_mul_sum` ignoring stride and writing out-of-slice; `ggml_mul_mat_a8` suggesting wrong values on non-contiguous activations — [#53584](https://github.com/sgl-project/sglang/issues/53584), [#53582](https://github.com/sgl-project/sglang/issues/53582) (both **closed**).
5. **Triton MoE tail-column drop** in `zero_experts_compute_triton`/`compute_identity_kernel` when `hidden_dim % 256 != 0` (LongcatFlashMoE) — [#56394](https://github.com/sgl-project/sglang/issues/56394). Open.
6. **Dual-stream MoE race**: blocks read the MoE input on one stream while the in-place Triton runner overwrites it on another — [#51990](https://github.com/sgl-project/sglang/issues/51990). Open.
7. **GLM-5.4-FP8 fails to launch** on 4 servers × 8× H20 96GB — [#61355](https://github.com/sgl-project/sglang/issues/61355). Open.
8. **Tool-call parser bugs** (silent output corruption): `gpt-oss` drops the prefix of dotted tool names (`weather.get` → `get`) — [#61614](https://github.com/sgl-project/sglang/issues/61614); `lfm2` loses a tool call when an argument contains `<|tool_call_end|>` — [#61629](https://github.com/sgl-project/sglang/issues/61629); `MiMoDetector` coercion issues — [#46566](https://github.com/sgl-project/sglang/issues/46566) (**closed**). Fix PR for `zyphra_xml` nested-terminator handling: [#61677](https://github.com/sgl-project/sglang/pull/61677).
9. **`k2_horizon` reasoning parser returns empty `content`** at low/medium effort (answer stranded in `reasoning_content` after `</ifm|think>`) — [#61680](https://github.com/sgl-project/sglang/issues/61680). Open.
10. **Store CI health**: [#17050](https://github.com/sgl-project/sglang/issues/17050) reports **1 broken, 19 flaky, 952 recently fixed** as of 2026-12-26 00:31 UTC.

## 6. What This Means for Application Developers

- **No upgrade required today** — nothing shipped in the last 24h, but if you are on an older build, the hybrid-cache fixes (#51901, #52720) materially improve multi-turn chat TTFT and cache-hit behavior. Upgrade once those land in your pinned version.
- **Tool-calling remains a sharp edge.** Three distinct parsers (`gpt-oss`, `lfm2`, `zyphra_xml`) have silent failure modes where tool calls are dropped or renamed rather than raising errors. If you rely on dotted/namespaced tool names (e.g., `service.action`), validate outputs and watch #61614; a related fix is in flight at #61677.
- **Reasoning-effort settings can break content extraction.** With `k2_horizon`, low/medium effort may return empty `content` with the answer buried in reasoning text (#61680) — budget for fallback parsing.
- **Long-context/agentic serving is the active optimization frontier.** The PD-disaggregation KV-transfer roadmap (#60553), radix-cache eviction work (#48096), and LPM host-cache pricing (#48539) all target the prefix-heavy request patterns typical of agents. Expect gradual throughput/latency wins rather than one-time leaps.
- **Hardware breadth is expanding fast** (XPU, MLU, T-Head PPU, Ascend NPU, Apple Silicon roadmap). If you are evaluating non-NVIDIA deployment, track the per-vendor roadmaps above — most are contributor-driven and not yet production-qualified.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-26

## 1. Today's Highlights

A heavy device-backend day: six releases landed, all targeting non-CUDA accelerators (SYCL, OpenCL, Vulkan), with a strong theme of squeezing more out of Intel and Adreno GPUs. The most notable user-facing regression is a Vulkan fusion slowdown on Intel Raptor Lake iGPUs that makes Qwen4-35B-A3B decode ~2.5× slower since b13151. Meanwhile, new correctness reports (Vulkan 8-bit storage on Turnip, CUDA MTP replay with Qwen4-35B-A3B) highlight continued teething issues with the newest model families.

## 2. Releases & Breaking Changes

No API or config breaking changes today. Six builds published in the last 24h:

- **b13716** — SYCL: pack short rows into one work-group for contiguous CONCAT along dim 0 ([#35253](https://github.com/ggml-org/llama.cpp/pull/35253))
- **b13714** — OpenCL: optimize Qwen4 prefill and narrow-batch matmuls on Adreno GPUs ([#35464](https://github.com/ggml-org/llama.cpp/pull/35464))
- **b13713** — Vulkan: cast `bfloat16_t` to `float` in `flash_attn_cm1.comp`, fixes [#35680](https://github.com/ggml-org/llama.cpp/issues/35680) ([#35710](https://github.com/ggml-org/llama.cpp/pull/35710))
- **b13712** — OpenCL: use subgroups for 128-wide max pooling ([#35794](https://github.com/ggml-org/llama.cpp/pull/35794))
- **b13710** — OpenCL: add CONV_3D GMEM bin kernel ([#32269](https://github.com/ggml-org/llama.cpp/pull/32269))
- **b13709** — SYCL: fix local memory size in SOFT_MAX ([#35708](https://github.com/ggml-org/llama.cpp/pull/35708))

## 3. New Model & Hardware Support

- **OpenCL: CONV_3D GMEM bin kernel** added ([#32269](https://github.com/ggml-org/llama.cpp/pull/32269)) — expands 3D-conv coverage on Adreno, relevant for vision/multimodal paths.
- **OpenCL: F32 POOL_1D support** (avg + max, contiguous) merged ([#35878](https://github.com/ggml-org/llama.cpp/pull/35878)), keeping pooling ops off the CPU fallback path as part of [#14909](https://github.com/ggml-org/llama.cpp/issues/14909).
- **Vulkan: `mul_mmq_cm1` enabled on non-Alchemist Xe1 GPUs** ([#35914](https://github.com/ggml-org/llama.cpp/pull/35914)), plus a follow-up moving the Xe2 int8 coopmat check earlier for `MUL_MAT_ID` ([#35916](https://github.com/ggml-org/llama.cpp/pull/35916)).
- **SYCL: `kv_rows` support for `GGML_OP_FLASH_ATTN_EXT`** ([#33487](https://github.com/ggml-org/llama.cpp/pull/33487)) — previously SYCL disabled fused FA over K/V rows and scanned the full KV span; this unblocks unified-KV and sliding-window paths on Intel.
- **SYCL XMX enablement, part 4/4** — on-line dequant dense enablement ([#32750](https://github.com/ggml-org/llama.cpp/pull/32750)), completing the XMX series.
- **Ternary weights request** ([#32160](https://github.com/ggml-org/llama.cpp/issues/32160)) — ongoing discussion on 1024-wide Hadamard rotation for ternary Ornith-1.5-35B-A3B variants; no upstream PR yet.
- **GLM5.3 (flash) support request** closed as stale ([#27922](https://github.com/ggml-org/llama.cpp/issues/27922)) — worth watching if you depend on that family.

## 4. Performance & Optimization

Concrete numbers where the trackers provide them:

- **Qwen4 prefill / narrow-batch matmul on Adreno** — b13714 ([#35464](https://github.com/ggml-org/llama.cpp/pull/35464)); no benchmark posted yet, but this is the headlining inference win of the day.
- **Vulkan `mul_mmq_cm1` on Xe1** — "significant speedups" with register spilling reduced to zero on most tested models ([#35914](https://github.com/ggml-org/llama.cpp/pull/35914)).
- **CPU ARM q5_0 vec_dot i8mm 2-row path** — ~1.6–1.7× faster Q5_0 prompt processing on Snapdragon X Plus, perplexity unchanged ([#33907](https://github.com/ggml-org/llama.cpp/pull/33907)).
- **CPU `MUL_MAT_ID` for small batches** — 16×16 expert chunks taken from a per-expert atomic counter instead of fixed slices; aimed at hybrid-CPU MoE token generation ([#34600](https://github.com/ggml-org/llama.cpp/pull/34600)).
- **CPU MoE `repack` src1 split** — the src1→dot-type conversion for `[n_embd, 1, n_tokens]` currently serializes on thread 0; PR splits rows across threads ([#32946](https://github.com/ggml-org/llama.cpp/pull/32946)).
- **Vulkan IQ4_NL dedicated mat-vec shader** v2 rebased; v1 regressed on RDNA 2/3, v2 fixes TPB=4 ([#34352](https://github.com/ggml-org/llama.cpp/pull/34352)).
- **SYCL CONCAT dim-0** — packs short rows into one work-group, reducing 8192 groups to 128 for an 8192-row input ([#35253](https://github.com/ggml-org/llama.cpp/pull/35253)).
- **DFlash2 selector top-k on lm-head device** ([#35918](https://github.com/ggml-org/llama.cpp/pull/35918)) — avoids scheduling a full `[n_vocab, n_top_k]` copy across layer splits; meaningful for speculative decoding latency.
- **Prompt-cache save-on-slot-switch** ([#35898](https://github.com/ggml-org/llama.cpp/pull/35898)) — prevents two long-system-prompt conversations from thrashing the cache at every switch.
- **False sharing** flagged in the CPU threadpool and split-KV FA decode path (6 locations, cache-line padding proposed) ([#35870](https://github.com/ggml-org/llama.cpp/issues/35870)).

## 5. Stability & Regressions

Ranked by severity:

1. **Vulkan fusion regression on Intel Raptor Lake iGPU** — Qwen4-35B-A3B decode ~2.5× slower since b13151; `GGML_VK_DISABLE_FUSION=1` restores performance ([#35715](https://github.com/ggml-org/llama.cpp/issues/35715)). **No fix PR yet.** Workaround available.
2. **CUDA illegal memory access with draft-MTP depth ≥ 2** on Qwen4-35B-A3B (qwen4exp), MTP replay path ([#33673](https://github.com/ggml-org/llama.cpp/issues/33673)). Hard crash; blocks speculative decoding at depth ≥ 2.
3. **Vulkan on Turnip Adreno 6xx: 8-bit storage used without checking `storageBuffer8BitAccess`** — wrong results for many quant types; Turnip only exposes the feature on a7xx ([#35219](https://github.com/ggml-org/llama.cpp/issues/35219)). Silent correctness issue.
4. **Context checkpoints always invalidated on hybrid/recurrent models** ([#24055](https://github.com/ggml-org/llama.cpp/issues/24055), 26 comments) — long-running issue, kills checkpoint reuse for Mamba-style hybrids.
5. **CUDA `mul_mat` not batch-invariant for IQ quants at n=5, n=8 on SM120** ([#28111](https://github.com/ggml-org/llama.cpp/issues/28111)) — matters for spec-decode losslessness under greedy sampling.
6. **DeepSeek-V4.1-Flash (deepseek41) gibberish on Vulkan with FA enabled** — correct with `-fa off` ([#31480](https://github.com/ggml-org/llama.cpp/issues/31480)).
7. **RPC + Vulkan tensor splitting lifetime bug** with a reproducible one-line fix proposed ([#30954](https://github.com/ggml-org/llama.cpp/issues/30954)).
8. **`ggml_fp32_to_ue4m3()` incorrect conversion results** ([#31010](https://github.com/ggml-org/llama.cpp/issues/31010)) — quantization-corruption risk; stale but still open.
9. **`-np 2` slot starvation** — one slot's decode collapses (<1 t/s) while the other prefills 24k tokens ([#34922](https://github.com/ggml-org/llama.cpp/issues/34922)). Multitenancy concern.
10. **stdio MCP server deadlock** on tool-call payloads >1–5 KB ([#28723](https://github.com/ggml-org/llama.cpp/issues/28723)) — agent-relevant; config-spawned servers only.
11. **Responses API aborts entire request on unknown input item types** (e.g. Codex CLI's `additional_tools`) instead of skipping ([#30859](https://github.com/ggml-org/llama.cpp/issues/30859)).
12. **OpenVINO GPU memory leak** ~35 MB/request, never levels off ([#31129](https://github.com/ggml-org/llama.cpp/issues/31129)); **Windows SYCL offload pages stay in the working set** ([#32373](https://github.com/ggml-org/llama.cpp/issues/32373)).

## 6. What This Means for Application Developers

- **Speculative decoding is the riskiest area today.** Two open regressions hit it directly: CUDA MTP replay at depth ≥ 2 crashes ([#33673](https://github.com/ggml-org/llama.cpp/issues/33673)), and CUDA IQ `mul_mat` is not batch-invariant at n=5/8 ([#28111](https://github.com/ggml-org/llama.cpp/issues/28111)), which can break greedy-sampling losslessness guarantees. Pin your build and test spec-decode on SM120 explicitly.
- **Vulkan users on Intel iGPUs should pin or set `GGML_VK_DISABLE_FUSION=1`** until [#35715](https://github.com/ggml-org/llama.cpp/issues/35715) is resolved — a 2.5× decode regression is large enough to break latency SLOs.
- **Turnip/Adreno 6xx Vulkan is not safe for production quantized inference** until the `storageBuffer8BitAccess` check lands ([#35219](https://github.com/ggml-org/llama.cpp/issues/35219)); Adreno 7xx is fine.
- **Multitenant `llama-server` deployments** should be aware of slot starvation under mixed prefill/decode ([#34922](https://github.com/ggml-org/llama.cpp/issues/34922)) and the checkpoint-invalidation behavior on hybrid/recurrent models ([#24055](https://github.com/ggml-org/llama.cpp/issues/24055)). The session-keyed slot save/restore PR ([#29738](https://github.com/ggml-org/llama.cpp/pull/29738)) is a promising mitigation worth tracking.
- **Agent builders using MCP**: stdio MCP tool calls above ~1–5 KB payloads can deadlock ([#28723](https://github.com/ggml-org/llama.cpp/issues/28723)). Prefer HTTP/SSE MCP transports, or keep tool args small, until resolved.
- **Responses API consumers (Codex CLI, etc.)**: unknown input item types currently abort the whole request rather than being skipped ([#30859](https://github.com/ggml-org/llama.cpp/issues/30859)) — sanitize input upstream if you accept arbitrary client payloads.
- **ARM CPU (Snapdragon X Plus/Elite) users** get a free ~1.6–1.7× Q5_0 prompt-processing win once [#33907](https://github.com/ggml-org/llama.cpp/pull/33907) merges; if you're quant-sensitive, Q5_0 is increasingly the sweet spot on ARM.
- **Intel GPU users on Xe1/Xe2** should expect continued, meaningful Vulkan and SYCL gains over the coming weeks ([#35914](https://github.com/ggml-org/llama.cpp/pull/35914), [#35916](https://github.com/ggml-org/llama.cpp/pull/35916), [#33487](https://github.com/ggml-org/llama.cpp/pull/33487), [#32750](https://github.com/ggml-org/llama.cpp/pull/32750)) — a good moment to re-benchmark if you'd previously written off Intel accelerators.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-26

## 1. Today's Highlights
No new releases landed in the last 24h, but the project is in the middle of a substantial inference-defaults shift: PR #20883 proposes loading llama.cpp models with the **largest context window that fits in GPU memory** (with automatic eviction of other loaded models and an "Auto" slider in the app), replacing the current fixed 4k/32k/256k heuristic. Memory accounting for `ollama ps` is also being corrected in #20886 after a long tail of under-reporting bugs, and jmorganca's agent/CLI redesign (#20729, #20919, #20815) is actively shaping `ollama run -x` into a first-class local coding agent.

## 2. Releases & Breaking Changes
- No new releases in the last 24h.
- **Behavioral change incoming (not yet merged):** PR #20883 (https://github.com/ollama/ollama/pull/20883) changes the default context length for llama.cpp models. Previously VRAM-tiered (4k/32k/256k); now "largest that fits," which may evict other loaded models. Applications relying on fixed context sizing or multi-model residency should audit scheduler assumptions.
- **API error semantics tightening:** PRs #20560, #20596, #20836 (https://github.com/ollama/ollama/pull/20836) standardize `context_length_exceeded` on `/v1/responses` and preserve `exceed_context_size_error` from llama-server. Clients currently pattern-matching on free-text error messages should switch to `error.code`.
- **Cloud model name preservation:** PR #20772 (https://github.com/ollama/ollama/pull/20772) keeps the `:cloud` suffix on forwarded requests — clients that strip it when reusing returned model names were hitting 404s.

## 3. New Model & Hardware Support
- **MLX runner** now exercises `qwen4:35b-a3b` (see stability section for a PLE panic) — MLX is the only path for DeepSeek v4.1 Flash today (issue #20911: https://github.com/ollama/ollama/issues/20911).
- **Feature requests for quantized builds:** Q4XS (~26 GB) GGUF for Qwen4 (#20910) and Q4 GGUF for DeepSeek v4.1 Flash (#20911) — both aimed at non-Apple hardware.
- **Packaging:** long-standing Flatpak/Snap request (#2288, 30 👍) still open; no movement.
- **GPU renumbering fix (PR #20918):** llama-server exposes a filtered GPU as `CUDA0` regardless of physical index; Ollama previously looked up `CUDA1` and saw zero usage. Relevant for multi-GPU schedulers.

## 4. Performance & Optimization
- **Context sizing:** PR #20883 shifts default context to "as large as fits" — direct throughput/quality tradeoff for long-context workloads, with automatic model eviction when the full context won't co-reside.
- **CI test speedups (PR #20730, merged/closed):** macOS job 14m38s → 4m43s; Linux 4m55s → 2m36s. No test coverage dropped.
- **Update downloader memory fix (PR #20917):** `DownloadNewRelease` previously buffered the entire installer via `io.ReadAll` (4.5 GB peak on Windows tray app, issue #20916). Now streams to disk.
- **BPE tokenizer hashing (issue #20769):** MLX runner's `encodeBPEMerge` spends most time hashing `left + " " + right` candidates — open optimization opportunity for tokenization-heavy workloads.
- **Memory accounting (PR #20886):** `ollama ps` and the scheduler previously counted only part of llama.cpp memory; fix reads complete log lines and preserves the main model's CPU/GPU split.

## 5. Stability & Regressions
Ranked by severity:

1. **HF pull failure after blob completes (issue #20912, OPEN, updated today):** `hf.co` pulls with mmproj abort with `http: no Location header in response` after the main GGUF reaches 100%. Blob is cached but pull fails. No fix PR visible yet. https://github.com/ollama/ollama/issues/20912
2. **MLX runner panic in Qwen PLE lookup (issue #20175, OPEN):** `qwen4:35b-a3b` on 0.40.21 — intermittent panic `Qwen PLE row ID -1081590231 outside [0,160003584)`, HTTP 500 after 1m30s, runner restarts. No fix PR cited. https://github.com/ollama/ollama/issues/20175
3. **401 on Windows 10 model download (issue #20905, OPEN):** qwen3-vl:4b/2b fail with `pull model manifest: 401` on 0.40.25 / GTX 1070. https://github.com/ollama/ollama/issues/20905
4. **Windows autostart CWE-428 (issue #20671, OPEN):** unquoted autostart path breaks login when the user profile path contains a space. Security-relevant, no fix PR cited. https://github.com/ollama/ollama/issues/20671
5. **`ollama ps` VRAM under-reporting (issues #17251, #19996, #19204):** multiple open reports across ROCm, Windows RTX 5070 Ti, and split llama-server log reads. Fix in flight: PR #20886 (memory undercounting) and #20918 (GPU renumbering). https://github.com/ollama/ollama/pull/20886
6. **Goroutine/semaphore leak on client disconnect (issue #17131, OPEN):** `GenerateHandler`/`ChatHandler`/`PushHandler`/`handleNativeChat` block on unbuffered channel sends, leaking goroutines and runner slots. https://github.com/ollama/ollama/issues/17131
7. **Registry token data race (PR #20921):** concurrent `uploadPart` goroutines refreshing `registryOptions.Token` on 401 — race fix submitted today. https://github.com/ollama/ollama/pull/20921
8. **Empty 1-token responses from `hf.co/unsloth/Inkling-2-Mini-GGUF` (issue #20908):** imported `stop` param includes opening turn tokens; `done_reason: "stop"` after 1 eval. https://github.com/ollama/ollama/issues/20908
9. **Gemma4 tool-call parsing (issue #20898):** model emits `call:python3 script.py` instead of declared `terminal` tool; clients can't recover the text to repair. Related GLM parser hardening in #20837. https://github.com/ollama/ollama/issues/20898
10. **`OLLAMA_ORIGINS` panic on spaces (PR #20920):** `"http://a, http://b"` panics at startup; trim-on-split fix submitted. https://github.com/ollama/ollama/pull/20920

## 6. What This Means for Application Developers
- **Plan for larger default contexts.** Once #20883 lands, models will occupy more VRAM and evict co-resident models more aggressively. If your app loads multiple models or relies on a specific context length, pin it explicitly rather than trusting defaults.
- **Switch to structured error codes.** `/v1/responses` and `/v1/messages` clients should key off `error.code: "context_length_exceeded"` (PRs #20560/#20596/#20836) rather than matching runner message text, which is being centralized.
- **Don't strip `:cloud` from returned model names.** PR #20772 makes the suffix meaningful for routing; reusing a returned name without it can 404 against the local registry.
- **`ollama ps` is not yet trustworthy for capacity planning.** Until #20886 and #20918 land, size/size_vram can be materially wrong (issues #17251, #19996, #19204) — use `rocm-smi`/`nvidia-smi` as the source of truth for scheduling decisions.
- **Agent surface is expanding.** ACP-over-stdio in `ollama run -x` (#20815) means editors like Zed can drive Ollama as a coding agent; `@`-search and project-skill prompts (#20919, #20913) are the new CLI primitives. Worth prototyping if you're building editor integrations.
- **HF-based model distribution is fragile right now.** The mmproj pull failure (#20912) and 401 download issue (#20905) mean `hf.co` imports need retry logic and a fallback to Ollama's own registry; prefer pre-pulled/cached blobs for CI.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-26

## 1. Today's Highlights

Two patch releases (v1.115.1 and v1.114.3) shipped with no migration notes but with `cosign`-verifiable artifacts, signaling continued supply-chain hardening. The issue tracker stayed busy with streaming/Responses bridge correctness bugs — most notably a class of "text and reasoning segments get merged" problems in the Chat→Responses bridge, which now has a fix PR open ([#61709](https://github.com/BerriAI/litellm/pull/61709)). Router and budget-accounting issues around `stop_reason`-as-failure and over-eager budget reservations remain the top open concerns for proxy operators.

## 2. Releases & Breaking Changes

- **[v1.115.1](https://github.com/BerriAI/litellm/releases)** — patch release; Cosign verification via `ghcr.io/berriai/litellm:v1.115.1`. No documented breaking changes or migration notes in the release body.
- **[v1.114.3](https://github.com/BerriAI/litellm/releases)** — patch release on the 1.114 line; verify with the same Cosign identity (`.github/workflows/release.yml@refs/heads/main`).

No API or config breaking changes were called out today.

## 3. New Model & Hardware Support

- **Wafer provider (open models: Kimi, GLM, DeepSeek, Qwen)** — new OpenAI-compatible provider route, PR [#60314](https://github.com/BerriAI/litellm/pull/60314).
- **iFlytek Spark** — new chat provider PR [#31690](https://github.com/BerriAI/litellm/pull/31690).
- **Vertex AI partner models via publisher Responses API** (Meta Muse, OpenAI GPT 6.x) — feature request [#51074](https://github.com/BerriAI/litellm/issues/51074) (not yet landed).
- **ElevenLabs `diarized_json` transcription + multi-channel speakers** — PR [#31324](https://github.com/BerriAI/litellm/pull/31324).
- **OpenRouter image generation** migrated to the dedicated `/v1/images` endpoint — PR [#32313](https://github.com/BerriAI/litellm/pull/32313).

## 4. Performance & Optimization

No benchmarked throughput/latency numbers landed today. Notable in-progress routing/cost correctness work that affects effective capacity:

- **Pre-429 capacity-aware routing with configurable reserves** — feature request [#61602](https://github.com/BerriAI/litellm/issues/61602) to avoid burning a nearly depleted subscription via sticky sessions.
- **Cost accounting fixes (correctness, not speed):** Anthropic cache-token double-counting in custom pricing ([#31282](https://github.com/BerriAI/litellm/pull/31282)), tool_call function name missing from `token_counter` ([#31280](https://github.com/BerriAI/litellm/pull/31280)), Vertex passthrough custom pricing ([#31304](https://github.com/BerriAI/litellm/pull/31304)), `stream_chunk_builder` metadata seeded from unsorted chunks ([#31277](https://github.com/BerriAI/litellm/pull/31277)).

## 5. Stability & Regressions

Ranked by user impact and PR availability:

**High**
- **Content-filter guardrail bypass on streamed `/v1/responses`** — `litellm_content_filter` in `post_call` mode does not scan streamed output; blocked words and PII reach the client while the guardrail is logged as `success`. [Issue #61673](https://github.com/BerriAI/litellm/issues/61673) (CLOSED, p1).
- **Budget reservation over-reservation on `/v1/systemone` and `/v1/decisions`** — small key budgets get false `422 budget_exceeded` while real spend is near zero. [Issue #61208](https://github.com/BerriAI/litellm/issues/61208).
- **Router retry/fallback on lost-connection after provider read** — connection closed post-read triggers two retries then fallback. [Issue #55036](https://github.com/BerriAI/litellm/issues/55036).
- **`Message` vs `TextCompletionResponse(stream=True)`** silently discards supplied choices. [Issue #61595](https://github.com/BerriAI/litellm/issues/61595) (CLOSED).

**Medium**
- **Responses→Chat fallback sent to chat-only deployments** masks `AuthenticationError` as the real failure. [Issue #41385](https://github.com/BerriAI/litellm/issues/41385).
- **MCP `CallToolResult` not handled in OTEL `set_attributes`** — `AttributeError: 'CallToolResult' object has no attribute 'get'`. Fix PR: [#30671](https://github.com/BerriAI/litellm/pull/30671).
- **`sambanova` drops all images when one is rejected** — whole message flattened to a string. [Issue #61689](https://github.com/BerriAI/litellm/issues/61689).
- **Streamed Responses bridge merges text+reasoning into one item** — fix PR: [#61709](https://github.com/BerriAI/litellm/pull/61709); related issue [#61565](https://github.com/BerriAI/litellm/issues/61565).
- **`/key/delete` reports nonexistent keys as deleted**. [Issue #61599](https://github.com/BerriAI/litellm/issues/61599).

**Low**
- **Bedrock `websearch_interception` returns empty answer at `max_agentic_loops`** ([#61584](https://github.com/BerriAI/litellm/issues/61584)); **`block_code_execution` corrupts `\n` in JSON** ([#61524](https://github.com/BerriAI/litellm/issues/61524)); **`custom_openai` drops `prompt_tokens_details.cached_tokens`** ([#33967](https://github.com/BerriAI/litellm/issues/33967)). Note ongoing OTEL fix for tool-call output parts ([#45796](https://github.com/BerriAI/litellm/issues/45796), CLOSED).

## 6. What This Means for Application Developers

- **Guardrails are not safe on `/v1/responses` streaming yet.** If you rely on `litellm_content_filter` or any `post_call` guardrail for PII/blocklist enforcement, do not enable `stream: true` on the Responses API path until the fix lands — success telemetry is currently misleading.
- **Watch small-key budgets on `/v1/systemone`/`/v1/decisions`.** Pre-call reservation is much larger than real cost; concurrent traffic on a tight key budget will spuriously 422. Mitigate by raising remote/reservation limits or splitting keys per route.
- **Streaming consumers should expect disjoint reasoning vs. text items** once [#61709](https://github.com/BerriAI/litellm/pull/61709) merges. If you currently concatenate deltas by output index on the Responses bridge, plan to handle multiple items per turn.
- **Tool-call observability is still lossy** — OTEL `gen_ai.output.messages` may render empty `parts`, and MCP `CallToolResult` traces currently crash the attributes step. Pin to a build with [#30671](https://github.com/BerriAI/litellm/pull/30671) if you instrument agent loops.
- **New provider coverage widens:** Wafer (Kimi/GLM/DeepSeek/Qwen) and iFlytek Spark give you additional OpenAI-compatible upstreams without a custom `api_base` — useful when optimizing cost/latency across regions or quota pools.
- **Router policy knobs are evolving:** the `treat_finish_reason_as_failure` proposal ([#38535](https://github.com/BerriAI/litellm/issues/38535)) and pre-429 capacity routing ([#61602](https://github.com/BerriAI/litellm/issues/61602)) are worth tracking if you operate subscription-backed deployments where HTTP 200 + terminal `stop_reason` means "out of credits."

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-26

## 1. Today's Highlights

A large batch of Studio reliability and performance PRs landed from maintainer danielhanchen, spanning Linux Radeon memory handling, Mac KV-cache reuse for hybrid models, and GPU-offload fixes on Windows. On the issue tracker, the most severe open items are a generation-hang in Studio's tool-confirm path (#26651) and a stuck "waiting for a serving slot" state after mid-flight model reloads (#26652). Two regressions in the Python package (`past_key_values` prefix caching and xformers decode graphs) were reported against recent Transformers versions.

## 2. Releases & Breaking Changes

No new releases in the last 24h. However, two update-path fixes are worth noting for anyone tracking version drift:

- **Studio update rollback handling** — Studio previously only compared version numbers, so a PC that had installed a faulty engine build (llama.cpp / whisper.cpp / audio.cpp) would keep it even after the release was demoted to pre-release. It now returns to the last good release. [PR #26711](https://github.com/unslothai/unsloth/pull/26711)
- **Stale pinned dependencies on update** — Updating Studio only installed newly pinned packages, leaving pre-October installs on outdated (and vulnerable) versions, e.g. Pillow 12 vs. 13 on Linux. [PR #26726](https://github.com/unslothai/unsloth/pull/26726)
- **Windows PyYAML upgrade blocker** — `unsloth.exe` up to 2026.8.22 loads PyYAML on every command, preventing replacement during `unsloth studio update` on Windows; fix in place for the 6.0.5 pin. [PR #26727](https://github.com/unslothai/unsloth/pull/26727)

## 3. New Model & Hardware Support

- **MiniMax-H3 INT8 video on 8–12 GB NVIDIA cards (Linux, 32 GB RAM)** — Studio previously refused this configuration (needed ~40 GB system RAM) and redirected to GGUF; now loads and renders. Covers RTX 3060/3070/3080/4060/4070/5070. [PR #26716](https://github.com/unslothai/unsloth/pull/26716)
- **Qwen-Image-2.1 multi-image on Linux Radeon** — Fixed spurious OOM refusals caused by an overly conservative memory check immediately after PyTorch freed cached memory. [PR #26739](https://github.com/unslothai/unsloth/pull/26739)
- **Requested (open issues, not yet landed):** Ling 3.3 flash (560B-A25B hybrid-linear MoE) [#26514](https://github.com/unslothai/unsloth/issues/26514) and Hy4.1-flash (220B-A12B) [#25808](https://github.com/unslothai/unsloth/issues/25808); audio.cpp CUDA for ARM64 Ubuntu / DGX Spark [#25992](https://github.com/unslothai/unsloth/issues/25992).
- **FP8 → int8 LoRA notice clarified** — On GeForce cards, LoRA over an FP8 checkpoint trains on an int8 base (faster) while keeping a 16-bit copy of the layers in host RAM; the printed notice now states this and its RAM cost. [PR #26740](https://github.com/unslothai/unsloth/pull/26740)

## 4. Performance & Optimization

Concrete, measured improvements landed or proposed today:

- **Mac KV-cache reuse (MLX)** — gpt-oss, Gemma 3 (text-only) and hybrid models (LFM2, Granite 4 H, Nemotron-H, Qwen3-Next) stop re-reading the full conversation each turn on long chats, tool rounds, regenerates and edits. Plain-KV models (Llama, Qwen3) unchanged. [PR #25733](https://github.com/unslothai/unsloth/pull/25733)
- **LTX-2.5 GGUF video, ~6% faster on Radeon RX 9060 XT 16 GB / RX 9070 / 9070 XT (Linux)** — INT8 attention now used in full-size steps, matching Ryzen AI Max behavior. [PR #26728](https://github.com/unslothai/unsloth/pull/26728)
- **Strix Halo prompt throughput +4–9%** — Enables two off-by-default llama.cpp kernels: `GGML_VK_SITU=1` for Inkling 2 via Vulkan (Linux/Windows), and a ROCm prompt kernel for Gemma-4-26B on Linux. [PR #26579](https://github.com/unslothai/unsloth/pull/26579)
- **`evaluate()` / `predict()` image-batch overlap** — Reuses the background prefetch thread already used in training (from #25949), reducing GPU idle during eval. [PR #26734](https://github.com/unslothai/unsloth/pull/26734)
- **GGUF export host transfer** — Moving the loaded model off-GPU before quantized export now uses unsloth-zoo's page-locked buffer instead of plain `.to("cpu")`; meaningful for 7B-class models on RTX 4080-class hardware. [PR #26735](https://github.com/unslothai/unsloth/pull/26735)
- **Large HTTP downloads recover parallelism** — After a transient CPU/RAM/network dip, downloads no longer stay pinned to a single connection for the remainder of the file. [PR #26376](https://github.com/unslothai/unsloth/pull/26376)

## 5. Stability & Regressions

Ranked by severity:

1. **Studio tool-call generation hang** — With "Approve for me" and fast local models (ROCm RX 9070, llama.cpp b13656), an approved tool call never executes when confirmation arrives <1 ms after parsing; generation hangs. [Issue #26651](https://github.com/unslothai/unsloth/issues/26651)
2. **Stuck "waiting for a serving slot"** — Reloading a model (e.g. changing context length) while a request is in flight leaves Studio permanently blocked; eject/reload does not clear it, only a restart. [Issue #26652](https://github.com/unslothai/unsloth/issues/26652)
3. **`past_key_values` prefix-cache regression** — `generate(..., past_key_values=prefix_cache)` raises `ValueError` on Llama / Qwen3 / Mistral with Transformers 5.24+; regression of an earlier fix. Closed. [Issue #24843](https://github.com/unslothai/unsloth/issues/24843)
4. **xformers `NotImplementedError` in decode CUDA graphs** — `generate()` fails when head size is not a multiple of 8; `tests/test_decode_cuda_graphs.py` fails on GPU. [Issue #26488](https://github.com/unslothai/unsloth/issues/26488)
5. **Quantizations failing to load** — Reported on Studio Desktop 0.1.942-beta. [Issue #26697](https://github.com/unslothai/unsloth/issues/26697)
6. **llama-server abort with Qwen3.8 MTP + tensor split** — `llama_draft_head_is_metal()` abort on build b13683-mix-ca6b126. [Issue #26547](https://github.com/unslothai/unsloth/issues/26547)
7. **Model Hub → On Device crash on null tags** — Intermittent crash with cached models. [Issue #26095](https://github.com/unslothai/unsloth/issues/26095)
8. **MCP servers reset to OFF every new chat** — Regression with no persistent setting; silent loss of tool access. [Issue #26234](https://github.com/unslothai/unsloth/issues/26234)
9. **Oversized-file RAG retry loop** — Infinite retry on large project files causes multi-GB logs, 150s API delays and search timeouts. [Issue #26520](https://github.com/unslothai/unsloth/issues/26520)
10. **Side Chat deserialization error** — Reopening pre-update side chats throws `e.createdAt?.getTime is not a function` in 0.1.942-beta. Closed. [Issue #25927](https://github.com/unslothai/unsloth/issues/25927)

Additional fixes landed: model-code scanning no longer blocks the Studio server and refuses scans exceeding a one-minute budget [PR #26464](https://github.com/unslothai/unsloth/pull/26464); CPU-only helpers no longer see the NVIDIA GPU on Windows (empty `CUDA_VISIBLE_DEVICES` mishandled by the driver) [PR #26719](https://github.com/unslothai/unsloth/pull/26719); `save_pretrained` on `load_in_fp8` models under Transformers 5 now writes a portable 16-bit checkpoint [PR #26709](https://github.com/unslothai/unsloth/pull/26709); fp16 full finetuning of embedding models works on pre-bfloat16 cards (T4/V100/RTX 20) [PR #26714](https://github.com/unslothai/unsloth/pull/26714).

## 6. What This Means for Application Developers

- **Prefix caching and CUDA-graph decode paths are fragile across Transformers versions.** If you depend on `past_key_values` reuse or xformers decode graphs, pin your Transformers version and add a smoke test; #24843 and #26488 both surface only at runtime with specific architectures.
- **Agentic tool use has two live reliability gaps.** The <1 ms confirm race (#26651) and the serving-slot deadlock after model reload (#26652) both manifest as silent hangs rather than errors — wrap long agent loops with timeouts and surface MCP connectivity state to users, since #26234 silently drops tools on new chats.
- **Context/state management is improving on Apple Silicon.** If you serve long multi-turn or multi-tool sessions via MLX, the KV-cache reuse in #25733 materially reduces per-turn prefill cost for hybrid and gpt-oss/Gemma 3 models.
- **Update hygiene matters for self-hosted Studio.** The rollback-aware updater (#26711) and dependency refresh (#26726) are worth adopting if you operate Studio on shared or LAN-exposed instances; the admin-visibility request (#26691) and LAN access bug (#26536) are open.
- **Small-VRAM video and RAG workloads are broadening.** MiniMax-H3 INT8 on 8–12 GB cards (#26716) and the Radeon Qwen-Image-2.1 fix (#26739) reduce the hardware floor, but the oversized-file RAG retry loop (#26520) is a real operational hazard for project indexing — cap file sizes before linking folders.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*