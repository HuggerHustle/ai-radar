# AI Infrastructure Digest 2026-12-03

> Generated: 2026-12-02 16:43 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — 2026-12-03

---

## 1. Ecosystem Overview

The AI infrastructure stack is in a **consolidation-and-hardening phase** rather than a feature-race phase. Serving engines (vLLM, SGLang) are pivoting toward stability releases and frontend rewrites (vLLM's Rust frontend, SGLang's 1.0 tracker), while local runtimes (llama.cpp, Ollama) fight a wave of parser correctness and multi-GPU backend regressions. A clear **agentic-workload orientation** is emerging across all layers — session-aware KV caching, prefix-cache correctness for multimodal/tool-call replay, and TTFT-aware routing are now first-class concerns rather than afterthoughts. Meanwhile, LiteLLM's router-core Rust migration and Unsloth's engine-registry refactor signal that the *glue layers* (gateways, fine-tuning frameworks) are being re-architected for the same scale and latency pressures as the engines themselves. The unifying theme: **silent correctness failures** (HTTP 200 with garbage output) are the dominant operational risk this cycle.

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Releases (24h) | Release Status | Trajectory |
|---|---|---|---|---|---|
| **vLLM** | ~15 notable (many tracked) | Heavy (Rust frontend, ROCm, kernels) | None | Stable; Rust frontend default pending | Feature-forward, stability debt accumulating |
| **SGLang** | 71 | ~500 | None | 1.0 tracker active | Stability-focused release imminent |
| **llama.cpp** | ~15 notable | Heavy (Vulkan, SVE, Hexagon) | **9 builds (b12916–b12927)** | Rolling builds | Continuous integration; backend matrix expanding |
| **Ollama** | ~12 notable | Moderate (parser + privacy fixes) | None | v0.40.19 tip, 2 commits ahead | Regression-heavy; parser correctness lagging |
| **LiteLLM** | 83 updated | Heavy (router-core migration) | **3** (v1.113.0-rc.1, v1.108.22 LTS, v1.112.0) | Fast cadence + LTS line | Architectural shift to Rust |
| **Unsloth** | ~15 notable | Heavy (Studio/Inference) | None | v0.1.926-beta | Engine registry + CPU LoRA expansion |

**Observations:**
- **SGLang** leads raw PR volume (~500) but is paying for it with the highest issue count (71) — consistent with a pre-1.0 stabilization push.
- **llama.cpp** is the only project shipping continuously (9 builds/day), reflecting its role as the low-level substrate others depend on.
- **LiteLLM** is the only project with a formal **LTS line** — a signal it's being treated as production-critical gateway infrastructure.
- **vLLM and Ollama** are the two with **unresolved high-severity regressions** and no releases, suggesting both are in a "code ahead of fixes" window.

---

## 3. Model Support Race

**Amazon Ergo (1.1T MoE) — the day-0 battleground:**
- **vLLM** — PR #71117, with DSpark draft model for spec decode
- **SGLang** — PR #54692, Day-0 core support with MXFP4/MXFP8/BF16 + DeepGEMM/DeepEP v2
- **llama.cpp** — PR #33485, **merged** (logits validated against HF reference)
- **Winner:** llama.cpp for *completion*; SGLang for *depth* (quantization + EP stack). vLLM is behind on merge.

**Inkling 2 — the problem child across the stack:**
- **llama.cpp** — CUDA `depth_mix` vectorized (+5.9% tg128 on RTX 5070 Ti); Vulkan short-conv fusion in flight
- **Ollama** — Empty responses (#20074), `__` tool-name rejection breaking Home Assistant (#20079) — **not production-ready**
- **Unsloth** — Studio vs Core 4-bit load divergence (#20832); crashes on Windows/ROCm (#20480)

**Other notable ports:**
- **Qwen3.5/3.8-Flash-Next:** Unsloth LoRA GGUF export (#20843); llama.cpp reports GDN long-prefill regression via vLLM (#53787)
- **Gemma 4:** vLLM ROCm AITER fusion (#53918); Ollama tool-call parsing fixes (#20046, #20025); llama.cpp SYCL expert spill regression (#33494)
- **DeepSeek V4/V4.1:** LiteLLM Vertex MaaS pricing (#55747); llama.cpp conversion rejection (#33508, closed); vLLM distributed hang (#53894)
- **Nemotron 3.5:** vLLM CAKE attention backend (#71023), ASR streaming request (#47455); SGLang packed reads on Blackwell (#52625)

**Verdict:** **llama.cpp** is winning the "merged and validated" race for new architectures, but **SGLang** is shipping the richest *feature-complete* Day-0 stacks (quantization + parallelism + EP). vLLM leads on **hardware-specific kernel enablement** (ROCm NVFP4, AITER, SM120 sparse MLA). Ollama is consistently **last to correctness**, which is a systemic parser-architecture issue rather than a per-model one.

---

## 4. Performance Frontier

| Optimization Area | vLLM | SGLang | llama.cpp | Unsloth |
|---|---|---|---|---|
| **KV cache** | TurboQuant (μs-level store wins), session-aware hints (#52113), extensible cache over-reserve bug (#68184) | HiCache stale-KV corruption (#51045), multimodal prefix-cache fixes (#52703, #54385) | — | — |
| **Quantization** | WNA16 batch-invariant 1.1–3.4× (#69020), NVFP4 draft LM-head | MXFP4/FP8 EP, Nemotron packed reads | IQ2_XSS grid gathers, F8_E4M3 INF fix | gguf_packed dequant cache (#20836), int8 row pad |
| **Kernels** | FA2 split-KV, FA2 short-query, ROCm QSA FP8 MFMA | AITER MoE, AMD diffusion GELU | Vulkan epilogue fusion, FA split-K, topk_moe; SVE i8mm → NEON parity | GatedDeltaNet conv fp16 NaN fix (#20824) |
| **Distributed serving** | PP microbatch cap (#70906); PP+DP crash (#70755) | MoE EP load-time reduction (#54647), unified KV arena from Mooncake (#53256) | RPC instability (#30794, #30954); SYCL tensor-split broken | — |
| **Batching** | — | EAGLE post-verify graph cap (#51057) | — | Measured image batching (#20831), denoiser autotune (#20845) |

**Concentration:** Effort is heaviest on **quantization (W4/FP8/NVFP4/MXFP4)** and **attention kernels (FA variants, sparse MLA, sliding-window)** — driven by long-context MoE workloads. **KV cache** work is now bifurcating: engines optimize *throughput* (TurboQuant, unified arena) while gateways/runtimes fight *correctness* (stale dtype, multimodal identity, snapshot alignment). **Distributed serving** remains the least mature area — every project has open multi-node bugs.

---

## 5. Layer Positioning

```
┌─────────────────────────────────────────────────────────────────┐
│  TRAINING / FINE-TUNING          Unsloth (Studio + Core)        │
│                                  LoRA, GGUF export, RL seams    │
├─────────────────────────────────────────────────────────────────┤
│  GATEWAY / ROUTING               LiteLLM (router-core Rust)     │
│                                  Multi-provider, guardrails,   │
│                                  cost, rate-limit, fallback    │
├─────────────────────────────────────────────────────────────────┤
│  SERVING ENGINES                 vLLM          SGLang           │
│                                  (datacenter,  (datacenter,     │
│                                   Rust frontend, stability-1.0) │
├─────────────────────────────────────────────────────────────────┤
│  LOCAL RUNTIME                   llama.cpp     Ollama           │
│                                  (substrate,   (consumer UX,    │
│                                   rolling)      parser lag)     │
└─────────────────────────────────────────────────────────────────┘
```

- **vLLM** = high-throughput datacenter serving with the deepest hardware backend matrix; positioned to absorb RL/post-training traffic (#70525).
- **SGLang** = datacenter serving optimized for **multimodal + agentic prefix caching**; converging on a 1.x compatibility contract.
- **llama.cpp** = the **portable substrate** — every quant format, every accelerator, every model, first. Consumed by Ollama and Unsloth downstream.
- **Ollama** = **consumer/developer UX layer** on top of llama.cpp; its parser bugs are the highest-leverage fixes for agent developers because they affect local dev loops.
- **LiteLLM** = the **control plane** — multi-provider routing, cost, guardrails. Its Rust migration signals gateways are now performance-critical, not just plumbing.
- **Unsloth** = **training→serving bridge**; the engine registry refactor (#20627) blurs the line between "fine-tuning tool" and "serving orchestrator."

---

## 6. Trend Signals

**1. Silent failures are the #1 operational risk.**
SGLang HiCache stale-KV returns garbage with HTTP 200 (#51045). Ollama's qwen3-coder parser drops tool calls silently (#18530). Unsloth's `Train on completions` silently trains wrong tokens (#20834). LiteLLM's process-global Bedrock tool-name cache cross-contaminates tenants (#54172). **Implication:** Application developers must add *content-level validation* (does the response contain content OR a valid tool call?) — HTTP status is no longer a reliable correctness signal.

**2. Agentic workloads are reshaping KV cache design.**
vLLM's session-aware hints (#52113), SGLang's L1/L2 supernode sharing roadmap (#43098) and multimodal prefix-cache fixes (#52703, #54385), Ollama's prefix-recompute problem (#19818), and LiteLLM's `encrypted_content_affinity` for `/v1/messages` (#55139) all point the same direction: **cache reuse across turns is now the primary cost/latency lever** for agent frameworks. Expect new cache-control APIs on the serving surface within a quarter.

**3. The Rust migration is real and spreading.**
vLLM (frontend default, #68784), LiteLLM (router-core: rate limits, token accounting, `/v1/messages`), and Unsloth (engine registry) are all rewriting Python hot paths in Rust. **Implication:** gateway and engine operators should expect latency wins but also *behavioral drift* in edge cases (streaming reservation semantics, #55473/#55474) — pin versions and re-benchmark.

**4. Quantization formats are fragmenting.**
NVFP4 (vLLM), MXFP4/MXFP8 (SGLang), IQ2_XSS (llama.cpp), F8_E4M3 (Hexagon), W4A16 batch-invariant (vLLM) — there is no consolidation. **Implication:** model publishers will ship multiple quant variants; serving stacks must autotune per-card (Unsloth #20845 shows bf16 beating int8 on B200 for FLUX.3 klein).

**5. Multi-GPU is not production-safe anywhere except mature NVIDIA paths.**
SYCL tensor-split is broken (#33494, #33282). RPC + Vulkan crashes (#30954). ROCm multi-node hangs (#53894). Windows ROCm host-RAM inflation (#19899). Apple Silicon MLX regression (#19866). **Implication:** for heterogeneous or non-NVIDIA fleets, pin to known-good images and validate before every upgrade.

**6. Provider translation layers are the new correctness frontier.**
LiteLLM's `/v1/responses` ↔ Anthropic ↔ Bedrock Converse translation is responsible for the majority of high-severity issues this cycle (#54855, #37031, #36540, #54172). As agents route through multiple providers, **the gateway's translation fidelity is now as important as the model itself.**

**7. Gateways are becoming safety-critical.**
LiteLLM #55581 (`llm_as_a_judge` guardrail OOM on a single request) is the kind of bug that takes down a proxy fleet. Combined with the LTS line, this signals gateways need **SRE-grade operational discipline** — version pinning, circuit breakers, resource caps.

### What Agent/Application Developers Should Watch

| Priority | Action |
|---|---|
| 🔴 **Immediate** | Disable LiteLLM `llm_as_a_judge` with `default_on: true` until #55581 is patched. |
| 🔴 **Immediate** | Do not upgrade Ollama on Apple Silicon (#19866) or Windows+ROCm (#19899). |
| 🔴 **Immediate** | Use a fresh HiCache directory when changing `--dtype` in SGLang (#51045). |
| 🟠 **This cycle** | Add content-level validation for tool calls (all projects) — do not trust HTTP 200. |
| 🟠 **This cycle** | Validate multi-provider tool-call replay if routing through Bedrock Converse or Anthropic `/v1/messages`. |
| 🟡 **Next quarter** | Plan for vLLM Rust frontend default and SGLang 1.0 config-strictness migration. |
| 🟡 **Next quarter** | Re-evaluate ExLlamaV3/Strata as serving options once Unsloth's engine registry (#20627) lands. |
| 🟢 **Watch** | `stream_ttft_timeout` (#55735) — enable it; it fixes silent fallback failures. |
| 🟢 **Watch** | SGLang gRPC KV-cache events (#54472) for custom router/indexer builds. |

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-03

## Today's Highlights

No releases landed in the past 24 hours, but activity is heavy across Rust frontend maturation, ROCm/Blackwell kernel work, and a growing cluster of distributed-inference stability reports (DeepSeek-V4-Pro hang, PP+DP engine crash). The most consequential threads are the Rust frontend becoming default (#68784), LoRA-for-RL post-training unification (#70525), and session-aware KV cache hints for agentic workloads (#52113) — all of which directly affect how applications integrate with vLLM.

## Releases & Breaking Changes

None in the last 24h. Note for planning: the Rust frontend is slated to become the default for `vllm serve` (#68784), and the Anthropic Messages API surface is being ported to it (#47753, closed/stale) — validate client compatibility if you depend on `/v1/messages`.

## New Model & Hardware Support

- **[Model] Add Ergo support** — PR [#71117](https://github.com/vllm-project/vllm/pull/71117): Amazon-FMR's Ergo (1.1T total / 55B active MoE, up to 1M context) plus a separately released DSpark draft model. Large-model serving path with spec decode.
- **NVIDIA Nemotron 3.5 ASR Streaming** — Issue [#47455](https://github.com/vllm-project/vllm/issues/47455): request to support `nemotron-3.5-asr-streaming-0.6b` (600M, multilingual streaming ASR, OpenMDW-1.1).
- **ROCm NVFP4 per-token (`nvfp4_per_token`) on MI350** — PR [#70882](https://github.com/vllm-project/vllm/pull/70882): adds Triton-emulation support, used by default for `MiniMaxAI/MiniMaxM3.1-Flash`; covers online quantization and the shipped checkpoint.
- **FlashInfer CAKE attention backend** — PR [#71023](https://github.com/vllm-project/vllm/pull/71023): new `--attention-backend CAKE` (Cake FMHA for paged prefill/decode); motivated by Nemotron 3.5 Super with NVFP4 KV cache.
- **Gemma4 fused QK-norm+RoPE+KV-cache on ROCm (AITER)** — PR [#53918](https://github.com/vllm-project/vllm/pull/53918): enables for Gemma4 (head_dim 512 + V-norm) on CDNA.
- **SM120 dense prefill for FlashInfer sparse MLA** — PR [#68818](https://github.com/vllm-project/vllm/pull/68818): fixes [#68817](https://github.com/vllm-project/vllm/issues/68817).

## Performance & Optimization

- **WNA16 via Humming (batch-invariant)** — PR [#69020](https://github.com/vllm-project/vllm/pull/69020): avoids per-forward dequantization; claims **1.1–3.4× E2E throughput** (Qwen3-8B W4A16, H100, `VLLM_BATCH_INVARIANT=1`).
- **FA2 split-KV decode for sliding-window + spec-decode verify** — PR [#67649](https://github.com/vllm-project/vllm/pull/67649): relaxes the `max_seqlen_q == 1` / no-sliding-window constraints in FA2 varlen.
- **FA2 short-query over long context** — PR [#61784](https://github.com/vllm-project/vllm/pull/61784): head-packed KV-split attention path for SM8x (A100/A10/L4/RTX 30/40).
- **TurboQuant KV cache** — PRs [#70661](https://github.com/vllm-project/vllm/pull/70661), [#70519](https://github.com/vllm-project/vllm/pull/70519): removes temporary BF16 copies in continuation prefill; strided K/V read in store (captured `k8v4` store 58.35 → 48.32 µs).
- **ROCm QSA FP8 MFMA sparse attention** — PR [#69266](https://github.com/vllm-project/vllm/pull/69266): FP8 K/V sparse attention on gfx942/gfx950.
- **AITER MoE backend for Muse Spark FP8** — PR [#67392](https://github.com/vllm-project/vllm/pull/67392).
- **PP microbatch cap refinement** — PR [#70906](https://github.com/vllm-project/vllm/pull/70906): no longer counts KV connector loads as prefill backlog.

## Stability & Regressions

Ranked by severity:

1. **DeepSeek-V4-Pro distributed hang (v0.28.0, 2×16 H100)** — Issue [#53894](https://github.com/vllm-project/vllm/issues/53894): server hangs after init logs; works on v0.25.0. No fix PR referenced.
2. **EngineCore crash under PP=4 + DP=2 (nightly)** — Issue [#70755](https://github.com/vllm-project/vllm/issues/70755): `RuntimeError("unexpected error")` in `step_with_batch_queue`, DeepSeek-V2-Lite on 8×H200.
3. **DFlash acceptance collapse at TP>1** — Issue [#66387](https://github.com/vllm-project/vllm/issues/66387): MiMo-V2.6-Flash MOPD, TP1 fine; v0.33.0 + nightly.
4. **Qwen3.5 GDN long-prefill regression** — Issue [#53787](https://github.com/vllm-project/vllm/issues/53787): ~1.9× prefill throughput drop and ~1.15 GiB extra memory vs dev19754.
5. **GLM-5.3-Flash on ROCm gfx950** — Issue [#53943](https://github.com/vllm-project/vllm/issues/53943): `SparseAttnIndexerKpool.forward_hip()` missing `gate_score`; platform guard masks a fixable gap.
6. **Extensible KV cache over-reserves on 8 GB GPU** — Issue [#68184](https://github.com/vllm-project/vllm/issues/68184): ~2.7 GiB held free blocks 4B model at 4096 context.
7. **boto3 optional-dep abort** — Issue [#54153](https://github.com/vllm-project/vllm/issues/54153): installed-but-unusable boto3 aborts model architecture resolution globally.
8. **torchcodec failure escapes guards** — Issue [#54097](https://github.com/vllm-project/vllm/issues/54097): installed-but-unloadable torchcodec breaks video requests; addressed in PR [#71352](https://github.com/vllm-project/vllm/pull/71352).
9. **KV cache group split drops layers** — PR [#71331](https://github.com/vllm-project/vllm/pull/71331): fix in flight for packed KV cache group splitting.
10. **SM120 KV-cache guard misapplied on ROCm gfx1201** — PR [#71353](https://github.com/vllm-project/vllm/pull/71353): fix in flight (Inkling2).

Correctness fixes landed today: MRoPE positions for draft model in `TargetDependentARSpeculator` (PR [#71355](https://github.com/vllm-project/vllm/pull/71355)); warmup block IDs within per-pool ranges, fixing GLM-5.3-NVFP4 + HiSparse (PR [#67084](https://github.com/vllm-project/vllm/pull/67084)).

## What This Means for Application Developers

- **Agent frameworks:** [#52113](https://github.com/vllm-project/vllm/issues/52113) proposes session-aware KV cache hints so agentic apps can signal pending tool-call returns and shared system prefixes — expect new cache-control surface area if adopted. If you run gateways with tokenize-once rendering, watch [#67653](https://github.com/vllm-project/vllm/issues/67653) (render fingerprint validation on `vllm.Inference`).
- **RL / fine-tuning:** [#70525](https://github.com/vllm-project/vllm/issues/70525) consolidates LoRA-for-RL gaps (verl, SkyRL, AReaL, ROLL, TRL, prime-rl) with one owner per PR — if you patch vLLM LoRA internals today, expect those patches to be replaced by upstream seams. Fault tolerance for RL workloads is also under RFC ([#69590](https://github.com/vllm-project/vllm/issues/69590)).
- **Frontend migration:** Plan for the Rust frontend default ([#68784](https://github.com/vllm-project/vllm/issues/68784)); verify your OpenAI/Anthropic-compatible client paths.
- **Upgrade caution:** If you pin `v0.28.0` with DeepSeek-V4-Pro multi-node or run PP+DP on H200 nightly, defer upgrades until #53894/#70755 are resolved. For Qwen3.5 GDN long-context workloads, benchmark against dev19754 before adopting recent builds.
- **Quantization:** NVFP4 draft-only LM-head validation is being broadened beyond GB10 ([#66101](https://github.com/vllm-project/vllm/issues/66101)) — relevant if you deploy speculative decoding with quantized draft heads.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-03

## 1. Today's Highlights

No releases landed in the last 24 hours, but activity remains high: 71 issues and 500 PRs were touched. The dominant themes are **CI/stability hardening** (CUDA coredump and flaky-test trackers continue to accumulate comments), **multimodal prefix-cache correctness** (several PRs fix KV reuse when sessions append images or carry media identity), and **expert-parallel memory efficiency** (a new PR avoids reading non-resident MoE experts on every rank). The SGLang 1.0 release tracker and an agentic KV-cache scheduling roadmap are both active, signaling an imminent stability-focused release.

## 2. Releases & Breaking Changes

No new releases in the last 24h. However, two items signal upcoming compatibility work:

- **[roadmap] SGLang 1.0 Release Tracker** ([#50045](https://github.com/sgl-project/sglang/issues/50045)) — Explicitly a *stability* release: replaces silent configuration changes with named errors and defines a 1.x compatibility policy. **Upgrading from 0.5.x may require changes**; upgrade notes are tracked in the issue.
- **server-args behavior change** ([PR #54479](https://github.com/sgl-project/sglang/pull/54479)) — Corrects a side effect of [#52964](https://github.com/sgl-project/sglang/pull/52964) where `max_prefill_tokens` was unconditionally raised to the chunk size, making it impossible to keep an explicit smaller prefill budget. Worth watching if you pin `--max-prefill-tokens`.

## 3. New Model & Hardware Support

- **Amazon Ergo (Day-0 core support)** ([PR #54692](https://github.com/sgl-project/sglang/pull/54692)) — Hybrid local/global attention, FP32 residual blending, non-gated ReLU² experts with per-expert output normalization, **MXFP4/MXFP8/BF16** checkpoints, DeepGEMM with DeepEP v2, and DSpark integration.
- **FLUX.2 Klein KV caching** ([PR #47953](https://github.com/sgl-project/sglang/pull/47953)) — Registers `black-forest-labs/FLUX.2-klein-9b-kv` on the existing Klein pipeline with lossless per-request K/V reuse across diffusion steps.
- **Ascend NPU graph mode docs** ([PR #54736](https://github.com/sgl-project/sglang/pull/54736)) — New task-oriented guide for NPU graph mode (previously undocumented).
- **AMD roadmap closed for Q3** ([#35003](https://github.com/sgl-project/sglang/issues/35003)) — MI45x (gfx1250), Ryzen AI Halo (gfx1151/1152) and Helios rack-scale work; Intel Xeon CPU roadmap continues into Q4 ([#44675](https://github.com/sgl-project/sglang/issues/44675)).

## 4. Performance & Optimization

- **MoE EP load-time reduction** ([PR #54647](https://github.com/sgl-project/sglang/pull/54647)) — With `--ep-size N`, each rank currently reads *every* tensor in the safetensors checkpoint and discards non-resident experts. This PR reads only routed experts the rank keeps — a large startup/memory win for large MoE checkpoints.
- **Unified KV arena from Mooncake pool** ([PR #53256](https://github.com/sgl-project/sglang/pull/53256)) — Allocates the unified KV arena from the Mooncake custom memory pool (e.g. `NVLINK`) instead of plain `torch.empty`, fixing registration for multi-node NVLink.
- **EAGLE post-verify graph key bound** ([PR #51057](https://github.com/sgl-project/sglang/pull/51057)) — Allows raising the 64-graph-set cap for `SGLANG_ENABLE_EAGLE_POST_VERIFY_CUDA_GRAPH` (stacked on [#51067](https://github.com/sgl-project/sglang/pull/51067)).
- **Nemotron Decision packed reads on Blackwell** ([PR #52625](https://github.com/sgl-project/sglang/pull/52625)) — Speeds up shared-state packed reads for BF16, online FP8, and NVFP4 on B200/GB300.
- **AMD diffusion Wan2.2 FFN GELU** ([PR #48767](https://github.com/sgl-project/sglang/pull/48767)) — Bit-exact Triton GELU on gfx1250 to eliminate a ~2.3 ms/block cost.
- **Agentic cache scheduling roadmap** ([#43098](https://github.com/sgl-project/sglang/issues/43098)) — Supernode-wide L1/L2 KV sharing across engines within a domain (see [PR #54368](https://github.com/sgl-project/sglang/pull/54368)).

## 5. Stability & Regressions

Ranked by severity:

1. **HiCache reuses stale KV across `--dtype` changes** ([#51045](https://github.com/sgl-project/sglang/issues/51045)) — Restarting with a different `--dtype` over the same HiCache dir serves fp16 KV to bf16 and returns **garbage with HTTP 200** (silent corruption). No fix PR referenced; a TODO already exists next to `config_suffix`.
2. **`hicache_storage_backend` crash with plain `RadixCache`** ([#54725](https://github.com/sgl-project/sglang/issues/54725)) — `AttributeError: 'RadixCache' object has no attribute 'hicache_storage_pass_prefix_keys'` when the storage backend is set but the tree cache isn't HiCache-aware. Reported today.
3. **Kimi-K3 strict tool calls truncated** ([#54694](https://github.com/sgl-project/sglang/issues/54694)) — `JSONSchemaFormat(style="qwen_xml")` builds string args without `excludes`, so a `<|close|>` inside a string triggers the `tools` stop token and truncates the call. Directly affects agentic tool use.
4. **`--enable-return-routed-experts` crash on ERNIE-4.5-VL** ([#53934](https://github.com/sgl-project/sglang/issues/53934)) — Startup crash (`moe_k` vs `num_experts_per_tok`) plus misplaced rows on mixed text/image batches. Related fixes exist for Gemma 4 but not this config.
5. **sgl-kv-indexer RwLock starvation** ([#52575](https://github.com/sgl-project/sglang/issues/52575)) — A prefix query holds the read guard for the whole scan, starving `apply`.
6. **Multimodal prefix-cache hit-rate collapse** — Two open fix PRs: [#52703](https://github.com/sgl-project/sglang/pull/52703) (keep text-prefix sharing when media carry identity) and [#54385](https://github.com/sgl-project/sglang/pull/54385) (reuse KV prefix when a session appends images).
7. **CI trackers (ongoing, not user-facing)** — CUDA coredump tracker [#26340](https://github.com/sgl-project/sglang/issues/26340) (395 comments) and flaky/CI-infra tracker [#42752](https://github.com/sgl-project/sglang/issues/42752) (324 comments); scheduled-CI summary reports 1 broken, 6 flaky, 930 recently fixed ([#17050](https://github.com/sgl-project/sglang/issues/17050)).

Also of note: a new fix PR for `merge_state_triton` returning a correct empty state ([#54745](https://github.com/sgl-project/sglang/pull/54745), part of [#54737](https://github.com/sgl-project/sglang/issues/54737)).

## 6. What This Means for Application Developers

- **Pin your HiCache configuration.** If you change `--dtype` between runs, you must use a fresh HiCache directory — the current behavior silently returns corrupt output with a 200 status. Treat this as the top operational risk this cycle.
- **Agentic tool-calling has an active correctness edge.** The Kimi-K3 `<|close|>` truncation ([#54694](https://github.com/sgl-project/sglang/issues/54694)) and the HarmonyParser/Glm4MoeDetector argument-rewriting bugs mean strict-schema tool calls need validation in your app layer until fixed.
- **Multimodal chat sessions should improve soon.** If you append images across turns, expect poor prefix-cache hit rates today; PRs [#52703](https://github.com/sgl-project/sglang/pull/52703) and [#54385](https://github.com/sgl-project/sglang/pull/54385) target exactly this and will materially cut latency/cost for screenshot-appending workloads.
- **Plan for the 1.0 migration.** Silent config changes become errors, so audit your launch flags and config files now against [#50045](https://github.com/sgl-project/sglang/issues/50045) before upgrading from 0.5.x.
- **MoE startup costs are dropping.** If you serve large expert-parallel MoE models, [#54647](https://github.com/sgl-project/sglang/pull/54647) will reduce per-rank checkpoint reads and memory footprint — relevant for cold-start and autoscaling.
- **New transports for KV-aware routing.** [#54472](https://github.com/sgl-project/sglang/pull/54472) exposes KV cache events over gRPC, simplifying custom routers/indexers that currently need ZMQ + msgpack.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-03

## 1. Today's Highlights

A heavy day on backend correctness and serving semantics: CUDA, SYCL, and Hexagon each landed targeted fixes (grid-stride loop in `k_get_rows`, FA V-type validation, F8_E4M3 INF scaling), while the server gained a checkpoint-replay fix that avoids re-verifying tokens at temp 0. On the performance side, Vulkan continues its rapid optimization cadence (short-row softmax, fused epilogues, split-K for FA), and Arm SVE/i8mm kernels are converging toward bit-exact NEON results. Notably, several new model ports are in flight (Amazon-FMR/Ergo merged, Inkling 2 optimizations across CUDA/Vulkan/SYCL), though a growing cluster of issues around Qwen3.x/DeepSeek V4 and SYCL `--split-mode tensor` suggests the MoE/MLA paths are still stabilizing.

---

## 2. Releases & Breaking Changes

Nine builds landed in the last 24h (b12916–b12927). No API-breaking changes, but two behavioral changes worth noting:

- **b12926 — server: avoid re-verifying tokens on checkpoint replay at temp 0** ([#33373](https://github.com/ggml-org/llama.cpp/pull/33373)) — speculative/draft token handling at temperature 0 now re-accepts replayed drafts instead of re-verifying. Affects anyone relying on checkpoint replay semantics in `server-context.cpp`.
- **b12921 — llama: refactor decision model API** ([#33305](https://github.com/ggml-org/llama.cpp/pull/33305)) — drops `ggml_prec_set`, restructures the decision-model API. Internal but touches precision-setting call sites.
- **b12923 — app: distinct `PDB_NAME` for `llama-app`** ([#33156](https://github.com/ggml-org/llama.cpp/pull/33156)) — fixes Windows shared-build symbol collision between `llama.dll` and `llama-app`.

---

## 3. New Model & Hardware Support

- **Amazon-FMR/Ergo** merged ([#33485](https://github.com/ggml-org/llama.cpp/pull/33485), CLOSED) — logits validated against the HF reference; GGUF at `ggml-org/Ergo-GGUF`.
- **`ggml_rope_angles`** proposed ([#33549](https://github.com/ggml-org/llama.cpp/pull/33549)) — new RoPE variant that reads rotation angles from a tensor rather than deriving them from position. Enables models with learned/arbitrary positional schedules.
- **Hexagon F8_E4M3** matmul epilogue now handles INF scales correctly on HMX-FP16 ([b12925](https://github.com/ggml-org/llama.cpp/releases), [#33497](https://github.com/ggml-org/llama.cpp/pull/33497)); adds `hvx_vec_mul_f32_f32_ieee` for pre-v79.
- **OpenVINO 2026.5** update with NPU/GPU driver bumps and mtmd support ([#33505](https://github.com/ggml-org/llama.cpp/pull/33505)).
- **Jinja**: Unicode whitespace and multi-byte chars now handled in `strip`/`trim` ([b12917](https://github.com/ggml-org/llama.cpp/releases), [#33461](https://github.com/ggml-org/llama.cpp/pull/33461)) — relevant for chat template fidelity on non-ASCII prompts.

---

## 4. Performance & Optimization

**Landed:**
- **CUDA `k_get_rows` grid-stride fix** ([b12927](https://github.com/ggml-org/llama.cpp/releases), [#33140](https://github.com/ggml-org/llama.cpp/pull/33140)) — removes redundant iteration (2 elements/thread; stride was halved).
- **Vulkan short-row softmax / sum_rows** ([b12916](https://github.com/ggml-org/llama.cpp/releases), [#33197](https://github.com/ggml-org/llama.cpp/pull/33197)) — one thread per row for ≤8-column rows, replacing full workgroup reductions.
- **CUDA mmvq `nwarps` tuned for Pascal DP4A** ([b12918](https://github.com/ggml-org/llama.cpp/releases), [#25479](https://github.com/ggml-org/llama.cpp/pull/25479)).
- **Hexagon IQ2_XSS grid gathers optimized** ([b12919](https://github.com/ggml-org/llama.cpp/releases), [#33407](https://github.com/ggml-org/llama.cpp/pull/33407)).
- **CUDA: Inkling 2 `depth_mix` vectorized with float4** ([#33507](https://github.com/ggml-org/llama.cpp/pull/33507)) — RTX 5070 Ti `tg128` **96.7 → 102.4 t/s (+5.9%)** at depth 0, **93.2 → 98.4 t/s (+5.6%)** at depth 4096; prefill unchanged.

**In flight:**
- **Vulkan generated epilogue fusion** ([#33412](https://github.com/ggml-org/llama.cpp/pull/33412)) — GLSL splicing for elementwise/rope/store epilogues after anchor shaders.
- **Vulkan FA split_k + MLA optimizations** ([#33267](https://github.com/ggml-org/llama.cpp/pull/33267)) — new work split for `split_k_reduce`, GQA factor selection for high-head MLA; targets 5090.
- **Vulkan `topk_moe` expert selection** ([#33170](https://github.com/ggml-org/llama.cpp/pull/33170)) — bitonic subgroup sort + shortlist.
- **Arm SVE/i8mm convergence**: q4_K_q8_K `nrc==2` now matches NEON bit-for-bit ([#33543](https://github.com/ggml-org/llama.cpp/pull/33543)); SVE i8mm q8_0 path added ([#33545](https://github.com/ggml-org/llama.cpp/pull/33545)); q4_K/q5_K GEMV ports ongoing ([#27470](https://github.com/ggml-org/llama.cpp/pull/27470), [#31736](https://github.com/ggml-org/llama.cpp/pull/31736)).
- **Vulkan Inkling 2 short-conv chain fusion** ([#33500](https://github.com/ggml-org/llama.cpp/pull/33500)).

---

## 5. Stability & Regressions

Ranked by severity/impact:

1. **[HIGH] RPC: DeepSeek V4 degenerates to repeated token after long prompt, slot stays corrupted** ([#30794](https://github.com/ggml-org/llama.cpp/issues/30794)) — reproducible with 2 RPC workers, mixed Linux/macOS. No fix PR visible.
2. **[HIGH] SYCL: Gemma 4 26B-A4B expert tensors spilled to CPU between b12808 and b12888** ([#33494](https://github.com/ggml-org/llama.cpp/issues/33494)) — **prompt processing 10× slower** on Arc Pro B70; suspected regression from scaled `MUL_MAT_ID` ([#28898](https://github.com/ggml-org/llama.cpp/pull/28898)).
3. **[HIGH] Hexagon: Qwen3.5 garbage output with `HOSTBUF=1`** ([#32994](https://github.com/ggml-org/llama.cpp/issues/32994)) — Q/K RMS_NORM reads wrong data; `GGML_HEXAGON_HOSTBUF=0` is the workaround.
4. **[HIGH] ROCm: large model loading hangs when VRAM > system RAM** ([#33491](https://github.com/ggml-org/llama.cpp/issues/33491)) — 7900 XT + 16 GB RAM, no swap.
5. **[MED] SYCL `--split-mode tensor` + MTP**: Qwen3.8 27B crash on startup ([#33274](https://github.com/ggml-org/llama.cpp/issues/33274)) and 2× Arc Pro B60 hang in warmup ([#33282](https://github.com/ggml-org/llama.cpp/issues/33282)) — the latter reportedly resolved by PR [#32944](https://github.com/ggml-org/llama.cpp/pull/32944) merged on top.
6. **[MED] RPC + Vulkan tensor-split lifetime crash** ([#30954](https://github.com/ggml-org/llama.cpp/issues/30954)) — reporter claims a one-line fix exists; unmerged.
7. **[MED] `convert_hf_to_gguf.py` rejects DeepSeek-V4/V4.1 FP8 since #28898** ([#33508](https://github.com/ggml-org/llama.cpp/issues/33508), CLOSED today).
8. **[MED] CUDA sm_75 (T4) PTX toolchain failure** in `server-cuda13` builds 11176+ ([#31503](https://github.com/ggml-org/llama.cpp/issues/31503)) — build 12004 known-good; still open.
9. **[MED] `llama_batch_ext_add_embd` produces garbage on Qwen3-ASR** ([#33526](https://github.com/ggml-org/llama.cpp/issues/33526), CLOSED) — token path fine, embedding injection broken.
10. **[LOW] Vulkan performance drop since b9484 on RX 6600** ([#24066](https://github.com/ggml-org/llama.cpp/issues/24066)) — long-running, stale.
11. **[LOW] `n_threads` defaults to 4 on 20-core hybrid CPUs without SMT** ([#28625](https://github.com/ggml-org/llama.cpp/issues/28625)) — Arrow Lake / Lunar Lake.
12. **[LOW] WebUI: multi-tool-call turns show earlier calls as "interrupted" after reload** ([#33245](https://github.com/ggml-org/llama.cpp/issues/33245)); clicking an image opens the wrong image ([#33517](https://github.com/ggml-org/llama.cpp/issues/33517)).

Also worth tracking: **draft-MTP acceptance halved on v1.1.0** ([#33126](https://github.com/ggml-org/llama.cpp/issues/33126), CLOSED) — 0.52 → 0.19 on production workload, target output byte-identical, ~25–30% decode throughput loss.

---

## 6. What This Means for Application Developers

- **Speculative decoding semantics changed at temp 0** (b12926). If you run deterministic greedy workloads with draft/MTP models and depend on checkpoint replay behavior, re-benchmark acceptance rates — the v1.1.0 MTP regression ([#33126](https://github.com/ggml-org/llama.cpp/issues/33126)) is exactly the kind of thing this fix targets, but validate your pipeline.
- **Multi-GPU SYCL tensor split is not production-safe yet.** The Gemma 4 26B-A4B 10× prefill slowdown ([#33494](https://github.com/ggml-org/llama.cpp/issues/33494)) plus MTP warmup hangs ([#33282](https://github.com/ggml-org/llama.cpp/issues/33282)) mean Intel Arc multi-GPU deployments should pin to a known-good image (b12808 or the tree with [#32944](https://github.com/ggml-org/llama.cpp/pull/32944) applied).
- **RPC deployments carrying DeepSeek V4 are risky** — the slot-corruption bug ([#30794](https://github.com/ggml-org/llama.cpp/issues/30794)) is unpatched. Prefer single-host serving or non-RPC backends for long-prompt workloads until resolved.
- **Windows shared builds are cleaner** (b12923): `llama-app` no longer collides with `llama.dll` PDB names — relevant if you ship both.
- **Chat template fidelity improved** (b12917): Unicode whitespace handling in Jinja `strip`/`trim` matters if your prompts contain CJK or non-breaking spaces and you rely on templates to normalize them.
- **On Arm servers** (Graviton, Ampere, Fujitsu), SVE i8mm kernels are approaching NEON parity ([#33543](https://github.com/ggml-org/llama.cpp/pull/33543), [#33545](https://github.com/ggml-org/llama.cpp/pull/33545)). If you've been pinning to NEON builds for bit-exact reproducibility, re-test — the gap is closing.
- **Vulkan is the fastest-moving backend right now** — fused epilogues ([#33412](https://github.com/ggml-org/llama.cpp/pull/33412)), FA split-K tuning ([#33267](https://github.com/ggml-org/llama.cpp/pull/33267)), and topk_moe optimization ([#33170](https://github.com/ggml-org/llama.cpp/pull/33170)) could shift the AMD/Intel consumer-GPU calculus in the coming weeks. Watch for the performance-drop issue [#24066](https://github.com/ggml-org/llama.cpp/issues/24066) to close before recommending rolling upgrades.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-03

## Today's Highlights

No releases landed in the last 24h, but issue and PR activity is heavy around **parser correctness for newer architectures** (Gemma 4, Inkling 2, qwen3-coder), where silent tool-call failures are being reported by agent users. A **performance regression on Apple Silicon (0.40.17, M4 Pro / MLX / Qwen)** remains open with no fix PR yet, and the **Windows ROCm host-RAM inflation** issue continues to draw reports. On the positive side, PRs are queued to fix `/set nohistory` persistence, interleaved image ordering in OpenAI/Anthropic endpoints, and mid-stream SSE error propagation from `llama-server`.

---

## Releases & Breaking Changes

None. No new tags in the last 24h. Note that `v0.40.19` is the current tip, with commits 2 ahead (`05414188`) referenced in several open issues — behaviors described below may already be present on `main`.

---

## New Model & Hardware Support

- **Mistral Multimodal Embed 1B ("Clipstral") request** — Issue [#20040](https://github.com/ollama/ollama/issues/20040) (CLOSED) requests library support for a 1.24B dual-encoder mapping multilingual text, images, and video into a shared space. Closed, so likely tracked/declined — worth watching for an eventual `embed` multimodal path.
- **Inkling 2 (`inkling2_loop`)** — New architecture in the wild. GGUF builds load but return empty responses ([#20074](https://github.com/ollama/ollama/issues/20074), CLOSED); parser rejects tool names containing `__`, breaking all Home Assistant integrations ([#20079](https://github.com/ollama/ollama/issues/20079), OPEN). Net: do not deploy Inkling 2 on Ollama yet.
- **Gemma 4 tool-call parsing** — Two PRs in flight: [#20046](https://github.com/ollama/ollama/pull/20046) (return error on unparseable tool calls instead of silent 200) and [#20025](https://github.com/ollama/ollama/pull/20025) (handle parenthesized call syntax like `call:get_budget({})`).
- **Backend matrix under stress**: ROCm on Windows ([#19899](https://github.com/ollama/ollama/issues/19899)) and MLX on Apple Silicon ([#19866](https://github.com/ollama/ollama/issues/19866)) both have open regressions — see Stability below.

---

## Performance & Optimization

- **Prefix cache recompute on Inkling 2** — [#19818](https://github.com/ollama/ollama/issues/19818) (OPEN, 👍2): because `AlignPrefillToSnapshots` is required for routed low-precision experts, saved prefixes can only restore at cold-prefill batch boundaries, causing up to **~2k tokens recomputed per turn**. No fix PR yet.
- **Desktop chat sidebar rendering** — PR [#20090](https://github.com/ollama/ollama/pull/20090) batches history rendering in 50-row chunks. With 10,000 cached synthetic chats in headless WebKit, median click-to-first-usable-row dropped from **1,670ms** (implied) — concrete after-number truncated in the PR body, but the direction is clear.
- **VRAM accounting / GPU split fix** — PR [#19632](https://github.com/ollama/ollama/pull/19632) ports upstream draft/MoE memory attribution so `ollama ps` reports accurate draft/target/projector buffers. Relevant if you run MoE or speculative decoding.
- **cgroup memory headroom bounding** — PR [#19848](https://github.com/ollama/ollama/pull/19848) saturates finite-cgroup CPU memory estimates against host capacity/availability, avoiding over-reporting free memory in containerized deployments.
- **MLX tokenizer normalizers** — PR [#19910](https://github.com/ollama/ollama/pull/19910) applies `Sequence[Prepend, Replace]` normalizers (Llama 2, TinyLlama, CodeLlama, Phi-3). Without this, the **first word of every prompt tokenizes differently**, which corrupts prefix caching and hurts TTFT.

---

## Stability & Regressions (ranked by severity)

1. **macOS M4 Pro MLX performance regression, 0.40.17** — [#19866](https://github.com/ollama/ollama/issues/19866) (OPEN, 10 comments). Qwen 3.8 27b on MLX shows major slowdowns despite `OLLAMA_KEEP_ALIVE=8h`. **No fix PR.** Highest-impact open item for Apple Silicon users; recommend pinning to the prior version if you rely on MLX.
2. **Windows ROCm host RAM ballooning after 100% GPU offload** — [#19899](https://github.com/ollama/ollama/issues/19899) (OPEN). RX 7800 XT / gfx1101, 16GB host RAM, 0.40.18. Mapped model pages inflate host memory even with full offload — OOM risk on 16GB machines. **No fix PR.**
3. **Windows `/api/chat` intermittent 500 "chat prompt error" (wsarecv reset)** — [#19696](https://github.com/ollama/ollama/issues/19696) (OPEN). ~19s after request start on 70k+ char prompts; 12/20 long agent conversations failed in one run, all succeeded on retry. Runner client keep-alive disabled. **No fix PR** — agent frameworks should retry on 500 before first token.
4. **qwen3-coder tool calls silently dropped when reasoning precedes the call** — [#18530](https://github.com/ollama/ollama/issues/18530) (OPEN). The parser only keys on the literal `<tool_call>` tag; qwen3-coder's own system prompt explicitly permits prose before the call. **Silent failure** — the worst kind for agents. No fix PR.
5. **Inkling 2 empty responses and `__` tool-name rejection** — [#20074](https://github.com/ollama/ollama/issues/20074) (CLOSED), [#20079](https://github.com/ollama/ollama/issues/20079) (OPEN).
6. **Ollama Cloud `gemma4:31b` zero cached tokens** — [#20078](https://github.com/ollama/ollama/issues/20078) (OPEN). Long shared prefix, transient suffix removed → cache reported as zero. Cost/latency impact on cloud.
7. **Mid-stream `llama-server` SSE errors swallowed** — PR [#19936](https://github.com/ollama/ollama/pull/19936) propagates errors and incomplete streams instead of ending the response silently. Fixes [#19918](https://github.com/ollama/ollama/issues/19918), [#19934](https://github.com/ollama/ollama/issues/19934).
8. **`/set nohistory` leaks prompts to disk** — [#20097](https://github.com/ollama/ollama/issues/20097) (OPEN), fix PR [#20102](https://github.com/ollama/ollama/pull/20102). Privacy-relevant for CLI users.
9. **Desktop ModelPicker sends local model names / unmatched queries to ollama.com** — [#20096](https://github.com/ollama/ollama/issues/20096) (OPEN). `HEAD` requests fire before `cloudDisabled` filtering. Privacy-relevant for air-gapped/enterprise users.
10. **OpenAI-compat 401 mislabeled as `api_error`** — PR [#20099](https://github.com/ollama/ollama/pull/20099). Clients branching on `error.type` misclassify auth failures as server faults.

---

## What This Means for Application Developers

- **Do not upgrade blindly to 0.40.17+ on Apple Silicon or Windows+ROCm.** Both have open, unfixed regressions (#19866, #19899). Pin versions per-platform if you run mixed fleets.
- **Treat tool-call parsing as untrusted.** Multiple parser bugs (qwen3-coder #18530, Gemma 4 #20046/#20025, Inkling 2 #20079) cause *silent* tool-call loss — the HTTP layer returns 200. Validate that a response contains either content or a tool call before continuing an agent loop, and log raw model output for forensics.
- **Retry on pre-first-token 500s on Windows.** #19696 shows transient `wsarecv` resets on long prompts. A single retry recovered 100% of failures in the reported run — cheap insurance in your HTTP client.
- **Image ordering in `/v1/responses` and `/v1/messages` is currently wrong** when images are interleaved with text. PR [#20098](https://github.com/ollama/ollama/pull/20098) fixes it; until merged, avoid interleaving text-image-text in a single message.
- **Native `/api/chat` requires `tool_name` on tool results** for Gemini compatibility. PR [#20093](https://github.com/ollama/ollama/pull/20093) fills it in from `tool_call_id`; until merged, populate it yourself or expect Gemini rejections.
- **Embedding preload is undocumented but real** — `/api/embed` with empty/omitted `input` preloads the model. Docs PR [#20101](https://github.com/ollama/ollama/pull/20101). Useful for warming embedding models at startup.
- **Containerized deployments**: `OLLAMA_KEEP_ALIVE` semantics in `ollama ps` (per #19866's report) and cgroup memory accounting (#19848) are both areas of active churn — re-verify your memory budgets after upgrading.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-03

## 1. Today's Highlights

LiteLLM shipped a fresh RC (`v1.113.0-rc.1`) alongside a new LTS patch (`v1.108.22`) and the stable `v1.112.0` line, continuing its aggressive cadence with cosign-verifiable images. Meanwhile, the issue tracker shows 83 updated items in 24h, dominated by **provider translation correctness bugs** — particularly around `/v1/responses`, Bedrock Converse tool-name handling, and Gemini thought-signature leakage. On the engineering side, BerriAI's team is actively migrating rate-limiting and token accounting from Python into a Rust-based **router-core**, which is the most significant architectural shift in this batch.

## 2. Releases & Breaking Changes

- **[v1.113.0-rc.1](https://github.com/BerriAI/litellm/releases)** — Release candidate; cosign-verified via `project-releaser` workflow. Test before adopting.
- **[v1.108.22 (LTS)](https://github.com/BerriAI/litellm/releases)** — Latest LTS patch. The `lts` image tag (`ghcr.io/berriai/litellm:lts`) now points here; recommended for production pinning.
- **[v1.112.0](https://github.com/BerriAI/litellm/releases)** — Stable release promoted from main.

⚠️ **Deprecation notice (in-flight PR):** [`ModelRateLimitingCheck` is being deprecated](https://github.com/BerriAI/litellm/pull/55489) as rate limiting moves into router-core. Hand-constructed instances will warn and enforce nothing — migration path is to list `enforce_model_rate_limits` under `router_settings.optional_pre_call_checks`. This will matter for anyone doing custom pre-call hooks.

## 3. New Model & Hardware Support

- **[Gemini 4 Live + Live-Translate](https://github.com/BerriAI/litellm/pull/55746)** — cost-map rows added for `gemini/gemini-4-live` and `gemini/gemini-4-live-translate` (returned by Gemini's list API on 2026-12-02). **Prices are inherited placeholders** until Google publishes official rates.
- **[Vertex DeepSeek V4.1 Flash](https://github.com/BerriAI/litellm/pull/55747)** — `vertex_ai/deepseek-ai/deepseek-v4.1-flash-1017-maas` added to cost map (MaaS route).
- **[Fal VEED Reframe](https://github.com/BerriAI/litellm/pull/55748)** — `fal_ai/veed/reframe` video-to-video row; priced at $0.008333/sec ($0.50/min of input video).
- **[Baseten GLM-5.4](https://github.com/BerriAI/litellm/pull/55690)** — cost-map refresh adds this model plus Perplexity web-search flags.

No new hardware backends (CUDA/ROCm/Metal) or quantization format support in this batch.

## 4. Performance & Optimization

The dominant performance theme is **Rust router-core migration**, which aims to move hot-path logic out of Python:

- **[Reserve/settle itpm/otpm in router-core](https://github.com/BerriAI/litellm/pull/55473)** — Input/output tokens-per-minute reservations now handled natively. **Caveat:** streamed responses hold their entire reservation until the minute rolls over — a follow-up PR is planned to settle on stream end.
- **[Settle streamed reservations at stream end](https://github.com/BerriAI/litellm/pull/55474)** — Addresses the above; abandoned streams still hold reservations until minute boundary (matching prior Python behavior).
- **[Typed `TokensUsed` reporting](https://github.com/BerriAI/litellm/pull/55702)** — Attempt-level token accounting unified into one typed struct.
- **[`stream_ttft_timeout`](https://github.com/BerriAI/litellm/pull/55735)** — New per-deployment/request time-to-first-token bound. Critical for fallback behavior: previously a provider that accepted a stream but sent nothing would hang the client and block fallbacks. Now the silent attempt moves to the next deployment in the pool.
- **[Native `/v1/messages` under encrypted_content_affinity](https://github.com/BerriAI/litellm/pull/55139)** — Anthropic-format requests served natively in router-core, bypassing Python for the common path.

## 5. Stability & Regressions

Ranked by severity:

**🔴 Critical**
- **[#55581 — `llm_as_a_judge` guardrail infinite recursion → OOM](https://github.com/BerriAI/litellm/issues/55581)** — A `default_on: true` pre-call judge guardrail recurses on its own judge call. RSS climbs ~1 GB/s until the container is OOM-killed. **One request is enough to crash the proxy.** No fix PR referenced yet.
- **[#48589 — Redis connection leak in sync Router](https://github.com/BerriAI/litellm/issues/48589)** *(CLOSED)* — Every sync `Router.completion` call with an rpm/tpm-limited deployment opened a new Redis connection that was never closed. Fixed.

**🟠 High**
- **[#37031 — MCP auto-execute hijacks client-side tools](https://github.com/BerriAI/litellm/issues/37031)** — `require_approval: "never"` on an MCP tool causes the proxy's auto-execute loop to intercept and break agent-supplied tools (e.g. Claude Code's Read/Bash/Edit) with "Error executing tool."
- **[#54855 — Anthropic thinking/text block reordering on `/v1/responses` replay](https://github.com/BerriAI/litellm/issues/54855)** — Multiple thinking blocks collapse into one reasoning item, breaking Claude 5.x's conversation-bound thinking block validation.
- **[#54172 — Process-global `bedrock_tool_name_mappings` cross-contaminates requests](https://github.com/BerriAI/litellm/issues/54172)** — Bedrock Converse rewrites tool names using a cache shared across all requests and API keys. Multi-tenant correctness hazard.
- **[#38270 — Gemini thought signatures leak to non-Gemini providers](https://github.com/BerriAI/litellm/issues/38270)** — `/v1/responses` passes foreign function-call IDs through on cross-provider multi-step workflows.

**🟡 Medium**
- **[#55522 — Gemini thought signatures inflate `token_counter`](https://github.com/BerriAI/litellm/issues/55522)** — `call_<id>__thought__<b64>` IDs counted in full, causing `enable_pre_call_checks` to falsely reject valid requests.
- **[#41579 — Thompson sampling crashes on alpha=0 cells](https://github.com/BerriAI/litellm/issues/41579)** *(CLOSED)* — `betavariate(0, beta)` raises `ValueError`; one persisted zero cell bricked the adaptive router with HTTP 500s.
- **[#55461 — Bedrock Converse drops `null` from tool schemas](https://github.com/BerriAI/litellm/issues/55461)** *(CLOSED, 👍5)* — Every JSON `null` stripped from enum/union schemas before dispatch.
- **[#36540 — `/v1/messages` → Responses transform drops `tool_result` blocks with `tool_reference`](https://github.com/BerriAI/litellm/issues/36540)** *(👍5)* — Breaks Claude Code's deferred MCP tool loading.
- **[#55604 — Blank lines in banned keyword files reject all text](https://github.com/BerriAI/litellm/issues/55604)** — Trailing newline adds an empty keyword that matches every string.
- **[#25323 — `least_busy` suppresses traffic to zero on some deployments](https://github.com/BerriAI/litellm/issues/25323)** — Long-standing routing starvation bug, still open.
- **[#39180 — `ValkeySemanticCache` import crash with redis-py ≥5](https://github.com/BerriAI/litellm/issues/39180)** — Stale camelCase import path.

**🟢 Lower**
- **[#41431 — Key-level `opted_out_global_guardrails` ignored for team-owned keys](https://github.com/BerriAI/litellm/issues/41431)**
- **[#49070 — Team `max_parallel_requests` silently dropped by `/team/new` and `/team/update`](https://github.com/BerriAI/litellm/issues/49070)**
- **[#51389 — Shared YAML `model_info` anchor causes cross-model spend contamination](https://github.com/BerriAI/litellm/issues/51389)**
- **[#37711 — `content: null` stripped from assistant messages with tool_calls](https://github.com/BerriAI/litellm/issues/37711)** — Violates OpenAI spec shape for tool-call-only turns.
- **[#53716 — Azure AI models exceed context window via OpenWebUI](https://github.com/BerriAI/litellm/issues/53716)** (18 comments, most active thread)
- **[#51456 — Bedrock Llama native streaming drops usage counters](https://github.com/BerriAI/litellm/issues/51456)**

## 6. What This Means for Application Developers

**If you build agentic clients (Claude Code, Cursor-style, custom tool loops):**
The `/v1/responses` and Bedrock Converse translation layers are the current weak spot. Issues #54855, #37031, #36540, and #54172 all describe **agent-breaking** behavior — tool calls lost, thinking blocks reordered, tool names cross-contaminated between tenants. If your agent routes through Bedrock Converse or Anthropic via `/v1/responses`, pin to a known-good version and test tool-calling replay paths before upgrading.

**If you run multi-tenant proxy:**
Issue #54172 (process-global Bedrock tool-name cache) is a cross-API-key data-leak-adjacent bug — one tenant's tool names can appear in another's responses. Audit your Bedrock Converse usage if you serve more than one customer.

**If you operate at scale:**
The router-core migration brings real wins — `stream_ttft_timeout` (#55735) alone fixes a class of silent hangs where fallbacks never fired. But note the **streaming token reservation semantics** (#55473/#55474): abandoned streams hold itpm/otpm until the minute boundary. Size your TPM limits with headroom, or wait for the settle-on-abort follow-up.

**If you use guardrails:**
#55581 is a **single-request OOM kill** with no fix in flight. If you run `llm_as_a_judge` with `default_on: true`, disable it until patched, or scope it to specific routes where the judge call won't re-enter the guardrail.

**If you maintain cost/spend tracking:**
The cost map is churning fast (Gemini 4 Live placeholder pricing, DeepSeek V4.1 Flash, Fal VEED). Note that #51389 shows **YAML anchors in `model_info` can silently misattribute spend** across models — avoid shared anchors when each model has distinct pricing.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-03

## 1. Today's Highlights

No new releases landed in the last 24h, but PR activity is heavy on the **Inference/Studio** side: a new engine registry bringing **ExLlamaV3 and Strata** support ([#20627](https://github.com/unslothai/unsloth/pull/20627)), CPU-side **LoRA training on packed GGUF weights** ([#20820](https://github.com/unslothai/unsloth/pull/20820)), and a **dequant cache** for packed GGUF Linears ([#20836](https://github.com/unslothai/unsloth/pull/20836)). On the issue tracker, **ROCm/AMD APU stability remains the top pain point**, with multiple llama-server crashes reported on Windows/gfx1150–gfx1151.

## 2. Releases & Breaking Changes

No new releases in the last 24h. No API or config breaking changes announced.

## 3. New Model & Hardware Support

- **[PR #20627] Studio: ExLlamaV3 + Strata engine registry** — Studio's hardcoded vLLM/SGLang handling is refactored into a plug-in engine spec (install/launch/readiness), with ExLlamaV3 and Strata added as first-class self-hosted engines. Tool calls are healed across engines. [Link](https://github.com/unslothai/unsloth/pull/20627)
- **[PR #20820] CPU backend: LoRA training on `gguf_packed = True`** — Previously raised `NotImplementedError`; now routes through the same transformers GGUF quantizer hooks. Expands K-quant LoRA training to CPU-only environments. [Link](https://github.com/unslothai/unsloth/pull/20820)
- **[PR #20843] LoRA GGUF export for Qwen3.8-Flash-Next** — Adds MTP layer count for Qwen3-Next / 3.5 / 3.6 / 3.8 GGUF bases; fixes `save_pretrained_gguf(..., save_method="lora")` assertion failure. [Link](https://github.com/unslothai/unsloth/pull/20843)
- **[PR #20460] Mixed-vendor hosts (NVIDIA + AMD)** — Lists GPUs from both vendors in the System tab with vendor-qualified IDs (currently only torch's vendor is visible). [Link](https://github.com/unslothai/unsloth/pull/20460)
- **[PR #20465] audio.cpp accelerator selection** — Vulkan build selectable on NVIDIA+AMD hosts so TTS/STT can run on the AMD card. [Link](https://github.com/unslothai/unsloth/pull/20465)

## 4. Performance & Optimization

- **[PR #20836] `gguf_packed` dequant cache** — Frozen packed Linears previously re-decoded 16-bit weights on every product (no-grad forward, checkpoint replay, input grad). In a block-compiled Qwen3-4B Q4_K_M step this meant ~4 decodes/Linear, **1032 `dequantize_kernel` launches**. Now serves from cache and never materializes the dense weight. [Link](https://github.com/unslothai/unsloth/pull/20836)
- **[PR #20824] Compiled GatedDeltaNet conv fixes** — fp32 accumulator was rounded to input dtype before SiLU, producing **fp16 NaNs**; also adds zoo launch preconditions and per-device self-check. [Link](https://github.com/unslothai/unsloth/pull/20824)
- **[PR #20831] Measured image batching win** — A batching win proven on ~7 family/card pairs now serves on any card where an offline G2c quality verdict exists (previously gated to the owner's batch race). [Link](https://github.com/unslothai/unsloth/pull/20831)
- **[PR #20845] Denoiser format autotune** — Auto currently picks bf16/int8/fp8 from a capability ladder, not measured speed; e.g., on B200 int8 was slower than bf16 for FLUX.3 klein. PR measures per-card. [Link](https://github.com/unslothai/unsloth/pull/20845)
- **[PR #20838] H3-Image int8 row pad** — Keeps fp8 Linears out of the int8 `H3ImageRowPad` (pad-to-32-rows path meant only for `torch._int_mm`). [Link](https://github.com/unslothai/unsloth/pull/20838)
- **[PR #20526] SFT truncation map skip** — Skips the `max_length` rewrite map for file-backed pre-tokenized splits that already fit; avoids a full `_ds.map` pass. [Link](https://github.com/unslothai/unsloth/pull/20526)
- **[PR #20523] Concurrent S3 speech clip download** — `prepare_s3_dataset_download` was serial HEAD+GET per clip; now concurrent. [Link](https://github.com/unslothai/unsloth/pull/20523)

## 5. Stability & Regressions

**High severity**

- **[#20432] llama-server 0xC0000374 on ROCm (gfx1150, Radeon 890M)** — Crash on Unsloth desktop Windows with v0.1.926-beta. 5 comments, 1 👍. No fix PR linked. [Link](https://github.com/unslothai/unsloth/issues/20432)
- **[#20480] Inkling-2-Mini-GGUF crashes llama-server on Windows/ROCm** — 0xC0000409 and 0xC0000374 after ~100 tokens on Strix Halo (gfx1151), ROCm 7.1. 2 👍. No fix PR linked. [Link](https://github.com/unslothai/unsloth/issues/20480)
- **[#20495] Unsloth kills its own backend processes** — Self-termination during long runs, surfacing as crashed app. Suspected backend/watchdog issue. [Link](https://github.com/unslothai/unsloth/issues/20495)

**Medium severity**

- **[#20559] Multi-block reasoning GGUF leaves `` delimiters in content** — Breaks Deep Research planning. Parser/correctness bug in Studio. [Link](https://github.com/unslothai/unsloth/issues/20559)
- **[PR #20834 (open)] Completion marker verification** — `Train on completions` auto-detect glued previous turn's end tokens onto markers for Inkling 2, silently training the wrong tokens (assistant EOT/EOS never trained). PR adds a probe conversation check before training. [Link](https://github.com/unslothai/unsloth/issues/20834)
- **[#20702] Windows 11 ARM64: GPU not detected** — Smart App Control blocks NumPy `_umath_linalg .pyd` (RTX Spark N1X). [Link](https://github.com/unslothai/unsloth/issues/20702)
- **[#20518] Vulkan regression on AMD iGPU (Radeon 780M)** — Significant perf loss for Inkling-2-Mini after an update; Debian 13, llama.cpp b12858. [Link](https://github.com/unslothai/unsloth/issues/20518)
- **[PR #20832 (open)] Studio vs Core 4-bit load divergence** — Inkling 2 trained as QLoRA in Core but not Studio; Studio forced 16-bit load for all models and exempted Inkling 2 separately. PR makes Studio ask Core and adds CI to catch new per-model switches. [Link](https://github.com/unslothai/unsloth/pull/20832)

**Low severity**

- **[#20563] Keep multiple models loaded fails on AMD unified-memory APUs (Linux)** — Image/video model evicts chat model under "When they fit." Fix PR up: [#20625](https://github.com/unslothai/unsloth/pull/20625) prices the GTT pool. [Link](https://github.com/unslothai/unsloth/issues/20563)
- **[#20565] Impossible PCI-E lane counts in GPU selector** — 8× NVIDIA host shows incorrect lane data. [Link](https://github.com/unslothai/unsloth/issues/20565)
- **[#20788] Project working folder unavailable on relaunch** — macOS 27.2.1. [Link](https://github.com/unslothai/unsloth/issues/20788)
- **[#20676] Studio RAG drops EPUB chapters** (Closed). [Link](https://github.com/unslothai/unsloth/issues/20676)
- **[#20610] Project working directory override** (Closed). [Link](https://github.com/unslothai/unsloth/issues/20610)

**Fixed / closed today**

- **[#20647] Failed to load GGUF** — `llama-server failed to start` on `maternion/Inkling-2-Mini-DFlash2-GGUF:BF16` (Closed). [Link](https://github.com/unslothai/unsloth/issues/20647)
- **[#19486] Thinking toggle for llama.cpp connections** (Closed). [Link](https://github.com/unslothai/unsloth/issues/19486)
- **[#20376] Linux desktop freezes on thinking/tool-call UI elements** (Closed). [Link](https://github.com/unslothai/unsloth/issues/20376)
- **[#9735] Custom project home directory** (Closed). [Link](https://github.com/unslothai/unsloth/issues/9735)

## 6. What This Means for Application Developers

- **Engine choice is about to open up.** The registry refactor ([#20627](https://github.com/unslothai/unsloth/pull/20627)) means ExLlamaV3 and Strata become viable serving engines alongside vLLM/SGLang — useful if you need lower-latency single-GPU inference or different quant formats. Expect a config surface change; treat engine IDs as the new stable interface.
- **CPU LoRA training on GGUF is now viable** for K-quant-packed bases ([#20820](https://github.com/unslothai/unsloth/pull/20820)) — handy for air-gapped or Colab-free flows, though throughput will be far below GPU.
- **Windows + AMD ROCm APUs (gfx1150/gfx1151) are currently unstable** for llama-server. If you ship on Radeon iGPUs (Strix Halo, 890M), pin to a known-good build and track [#20432](https://github.com/unslothai/unsloth/issues/20432) / [#20480](https://github.com/unslothai/unsloth/issues/20480) before upgrading to v0.1.926-beta.
- **RAG/Deep Research pipelines need validation** against [#20559](https://github.com/unslothai/unsloth/issues/20559) if you consume multi-block reasoning GGUF output — leftover delimiters will corrupt downstream planning.
- **If you use `Train on completions`**, wait for [#20834](https://github.com/unslothai/unsloth/pull/20834) or manually verify marker selection; silent wrong-token training is expensive to detect downstream.
- **Security controls arriving**: the network firewall PR ([#18548](https://github.com/unslothai/unsloth/pull/18548)) adds allowed/blocked site lists and modes for web/Python/Terminal tools — plan for this if your deployment has egress policy requirements.
- **Remote Unsloth connections** ([#20450](https://github.com/unslothai/unsloth/pull/20450)) let tools execute on a LAN/HTTPS peer rather than the local machine — relevant for hybrid local/remote agent architectures.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*