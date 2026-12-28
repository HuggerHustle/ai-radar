# AI Infrastructure Digest 2026-12-28

> Generated: 2026-12-28 00:54 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Ecosystem
**Digest window: 2026-12-27 / 2026-12-28**

---

## 1. Ecosystem Overview

No project in this cohort shipped a tagged release in the last 24 hours, yet aggregate activity was high and heavily skewed toward correctness, not capability. The dominant technical theme across the stack is the maturation of **KV cache management for agentic, multi-turn, and session-resumable workloads** — vLLM is formalizing it (`KvHintsEnvelope`, offloading connectors), SGLang is shipping it structurally (HiCache + Mooncake CSA, H2D overlap), and llama.cpp/Ollama are fixing the local-server equivalents (prompt-cache invalidation, prefix cache correctness). A second, less flattering theme is **persistent tool-calling and streaming-parser fragility**: every project except LiteLLM has at least one open streaming/tool-call correctness bug today, and several are silent failures. ROCm (gfx942/gfx1200) and Blackwell (SM120/SM121) are the two hardware fronts receiving concentrated tuning effort, while CUDA-graph-specific hangs on atypical configs continue to produce reproducible server-level failures in SGLang.

---

## 2. Activity Comparison

| Project | Layer | Issues Activity (24h) | PR Activity (24h) | Releases in Window | Overall Activity Assessment |
|---|---|---|---|---|---|
| **vLLM** | Serving engine (GPU-scaled) | Very high — multiple new bugs + RFCs (#52113, #76227, #77160, #78218, #37431…) | High — many fix PRs (#78166, #59102, #78274, #78298, #75531, #73045…) | None | **Highest-volume, broadest** — perf + correctness in parallel |
| **SGLang** | Serving engine (GPU-scaled) | High — 3 high-severity bugs filed 12/27 (#62047, #62086, #62105) + #61960 | Moderate–high — refactors + kernels (#49098, #60094, #62259, #61874) | None | **High-severity bug cluster** + solid kernel work |
| **llama.cpp** | Local runtime (portable) | Moderate, mostly backend bugs (#36037, #35562, #31509, #35219, #9949 long-open) | **Very high** — releases b13726–b13735 in 24h; kernels across CUDA/Vulkan/SYCL/Hexagon | **Yes — b13726–b13735** (fast cadence) | **Most active on raw throughput/kernel breadth** |
| **Ollama** | Local runtime (consumer) | Moderate–high — many parser/correctness issues (#20962, #20965, #20957, #20961) | Moderate — several in-flight PRs from maintainer (#20883, #20239, #20951, #20316) | None | **Default-behavior changes in flight**; regression pressure from 0.40.25 |
| **LiteLLM** | Gateway / proxy | **Very high** — dense backlog of p1/p2 router, budget, auth issues (#42172, #49638, #60553, #60105, #60098…) | Moderate — merge/fix day (fallback matching, cache accounting) | None | **Correctness-debt-heavy**; several p1 security items open |
| **Unsloth** | Fine-tuning + packaged serving | **Very high** — 103 issues touched; RDNA3/4 ROCm + Studio serving bugs (#9037, #23735, #18403, #21263…) | Moderate — Studio latency, sd.cpp pin, Windows ARM (#27591, #27596, #27598) | None | **Volume-shifted to Studio/ROCm**, not training core |

**Takeaway:** vLLM and SGLang are the engines of record; llama.cpp is the fastest-moving project by build cadence; Ollama and Unsloth are absorbed by consumer/desktop serving regressions; LiteLLM carries the largest unresolved correctness backlog relative to PR throughput.

---

## 3. Model Support Race

| Project | Notable New Model / Architecture Support Today | Hardware Support Moves |
|---|---|---|
| **vLLM** | Native Qwen4 tokenizer (#72851), GDN-2 linear attention (#77170), OmniASR (Meta) request (#36784), DeepSeek-V4.1 decode tuning | Vulkan request (#21182, 37👍), SM120 batch-invariant fallback (#75531), ROCm gfx942 DeepSeek-V4.1 kernels |
| **SGLang** | Quantized MoE on FlashInfer batch-invariant path (FP8/MXFP8/NVFP4/MXFP4/SiTU, #60094) — strongest deterministic-inference coverage today | SM120/SM121 DSA top-k via FlashInfer (#49098), gfx942 small-batch GEMMs (#62259), Cambricon MLU + Apple Silicon roadmaps open |
| **llama.cpp** | BF16 activations for llama/qwen3.5 family (#33975), `TQ1_G` ternary type proposal (#35906), Hexagon ARANGE/ARGSORT for MoE router | Vulkan IQ2/IQ3 mat-vec (#34121), SYCL IQ4 decode, Hexagon non-power-of-two ARGSORT |
| **Ollama** | Gemma 4 grammar-constrained tool calls (#20239), offline GPT-OSS via `oss-harmony` (SGLang), Codex/ChatGPT `ServingContextLength` integration | RTX 50 (Blackwell) Typhoon OCR bug open (#17687) |
| **LiteLLM** | "Bypassed" as OpenAI-compatible provider (#62002) — no model/hardware support | None (by design — gateway layer) |
| **Unsloth** | Snapdragon NPU path via HTP/AdrenoCL (closed, #21488), Qwen4-class RDNA3 serving, MiniMax-H3 video aspect fix | Windows-on-ARM startup hardening (#27596), AMD mixed-host kernel selection (#23073), RDNA3/4 regression tracking |

**Who's ahead:**
- **Deterministic / bit-exact inference:** SGLang (broadest quantized MoE coverage, #60094).
- **New architecture breadth:** vLLM (Qwen4 tokenizer, GDN-2, OmniASR, Vulkan path).
- **Low-bit / exotic quant types:** llama.cpp (IQ2/IQ3 Vulkan, TQ1_G proposal, Hexagon ops).
- **Consumer hardware coverage:** Unsloth (Snapdragon NPU, Windows ARM) and Ollama (Gemma 4 constrained tools) — but both are shipping into more regression-prone surfaces.

---

## 4. Performance Frontier

| Optimization Axis | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---|---|---|---|---|---|---|
| **KV cache / offloading** | **Lead** — session-aware KV hints (#52113), unified store admission (#76227), zero-overhead offloading (#77160), best-effort hint retention (#69888) | HiCache + Mooncake CSA index (#61874), H2D overlap (#38449) | Prompt-cache fixes (indirect) | `SimKV` persistence gap open (#9037) | Cache-hit routing accounting fix (#61502) | Long-chat KV persistence gap (#9037) |
| **Batching / scheduling** | Live cost model for spec-decode verification (#73223) | Prefill admission quadratic fix request (#62087) | Batched CUDA broadcast GEMM (#35989) | Embedding array batching PR (#20316) | Priority-queue admission bug (#61470) | — |
| **Quantization** | ROCm DSv4.1 monokernel (#78166) | **Lead** — FP8/MXFP8/NVFP4/MXFP4 deterministic path (#60094); block-FP8 activation quantizer generalization (#61599) | IQ2/IQ3 Vulkan mat-vec, SYCL IQ4 bit-logic decode, TQ1_G proposal | — | — | bnb-4bit validation gap (#24790) |
| **Distributed serving** | NIXL KV transfer fix (#59102); P2P lookup bug (#78218) | PD disaggregation + compressed sparse attention (#61874) | — | — | Fallback recovery loops (#60105) | Multi-GPU P8 clock scaling (#22281) |
| **Kernels / fused ops** | ViT full CUDA graph (#38175); DSv4.1 decode top-k single-launch | Fused block-FP8, DSA top-k, gfx942 GEMMs | **Lead** — skinny-matrix GEMM, i915 timeout fix, Hexagon ARGSORT, SYCL GDN prefill fusion | llama.cpp `--fit` VRAM reservation (#20116) | — | AMD mixed-host kernel selection (#23073) |

**Where the effort concentrates:**
1. **KV cache is the single largest cross-project investment** — driven by agentic and multi-turn workloads.
2. **Quantization is fracturing into a hardware-specific race** — SGLang (FP8/FP4 families, deterministic), llama.cpp (IQ family on Vulkan/SYCL/Hexagon), vLLM (ROCm-tuned monokernels).
3. **Kernel work is shifting to decode-time shapes** — skinny matrices, small batches, single-token mat-vecs (llama.cpp #36014, SGLang #62259, vLLM #78166).
4. **CUDA graphs are a source of hangs, not just speedups**, on atypical configs (SGLang #62047, #61988).

---

## 5. Layer Positioning

| Layer | Projects | What they own | Today's signal |
|---|---|---|---|
| **Serving engine (GPU-scaled)** | **vLLM, SGLang** | High-throughput multi-GPU inference; KV caching, PD disaggregation, spec decoding, distributed KV transfer | Competing on agentic KV reuse and deterministic quantized inference; both carry open correctness bugs on CUDA-graph paths |
| **Local runtime (portable)** | **llama.cpp** | GGUF/quantization breadth, cross-backend portability (CUDA/Vulkan/SYCL/Hexagon/Metal), embedded serving | Fastest release cadence; broadening low-bit and non-CUDA hardware support; Vulkan is today's most regression-prone backend |
| **Local runtime (consumer)** | **Ollama** | Model distribution + ergonomic local serving; chat-template and tool-call rendering | Behavioral default change in flight (context sizing, #20883); Windows/CUDA 13 regressions on 0.40.25 |
| **Gateway / proxy** | **LiteLLM** | Multi-provider routing, fallback, auth, budgets, guardrails, MCP | Most concentrated correctness debt; p1 security item (Anthropic OAuth leak, #42172) unresolved; cache-hit routing fix improves signal quality |
| **Fine-tuning + packaged serving** | **Unsloth** | QLoRA/PEFT training, quantized fine-tunes, and Studio/Desktop serving wrapper | Activity has shifted **away** from training core **toward** Studio desktop serving and ROCm regressions |

**Structural note:** The ecosystem is vertically specialized, but the *boundaries are eroding*. Unsloth's Studio now wraps vLLM/SGLang/ExLlama engines; LiteLLM's MCP and cache layers now interact with routing logic; Ollama's serving path is llama.cpp under the hood. The integration seams — engine validation (Unsloth #21263), fallback recovery (LiteLLM #60105), prompt-cache correctness (Ollama #20858) — are where cross-project failures surface.

---

## 6. Trend Signals

**Trend 1 — Agentic KV caching is the defining infrastructure problem of the cycle.**
vLLM's `KvHintsEnvelope` RFCs (#52113, #76227, #69888, #77160), plus SGLang's HiCache/Mooncake work (#61874), plus every project's multi-turn/prefix-cache bugs, converge on the same insight: *session-resumable KV reuse is the dominant TTFT lever for agents*. There is no stable public API yet — but the request-side shape is now visible in vLLM.

**Trend 2 — Tool-calling parsers are systemically fragile.**
Open streaming/tool-call correctness bugs today: vLLM (Granite4 #77088, Muse #78333, PLaMo3 #78078, Muse reasoning #75779), SGLang (Pythonic parser #62260, Harmony #48297), llama.cpp (streaming diff HTTP 500 #36078, `response_format: null` bypass #36057), Ollama (LFM2 escapes #20962, Glimmer namespaced drops #20965, numeric precision #20970, quadratic DSv4.1 #20957), Unsloth (nested `anyOf` mis-selection #27194). **This is an ecosystem-wide gap, not a single-project bug.** Agents that stream tool calls should validate structurally downstream — empty content, malformed arguments, dropped invocations — until parsers are hardened.

**Trend 3 — CUDA graphs are now an availability risk, not just an optimization.**
SGLang's DP-attention hang (#62047), PP+NVFP4 garbling on GB300 (#61988), and llama.cpp's spec-decoding segfaults (#9949, #36037) all trace to graph capture/replay in non-standard configurations. The practical posture for operators today: eager mode or `--disable-decode-cuda-graph` when the config is atypical.

**Trend 4 — ROCm tuning has become a first-class, project-specific effort.**
vLLM (DSv4.1 monokernels, #75980, #78166), SGLang (gfx942 small-batch GEMMs, #62259), llama.cpp (RDNA1 native path proposal #32383), Unsloth (RDNA3 −18–22% regression #23735, RDNA4 QLoRA #18403). AMD hardware now has more dedicated work threads than any non-NVIDIA backend — but also the most **in-flight regressions**, so build pinning on ROCm is prudent.

**Trend 5 — Retry, fallback, and budget semantics are under active repair at the gateway.**
LiteLLM's fixes (per-request fallback matching #62000, cache-hit routing #61502) and open bugs (stream fallback ping-pong #60105, `enforce_model_rate_limits` blocking failover #60098, session budget bypass #56626) show the gateway layer is still earning its routing guarantees. Anyone who relies on multi-target fallback or per-session budgets should pin versions and test explicitly.

**Trend 6 — Consumer/desktop serving is where the fragility is noisiest.**
Ollama (Windows CUDA 13 crash #20755, VRAM accounting bug #20961, MLX prefix-cache vision mismatch #20858), Unsloth (Studio engine validation data-loss-adjacent #21263, long-chat KV persistence #9037), and llama.cpp's Vulkan regressions (Adreno 8-bit storage #35219, Radeon 680M NaN #31509) share a pattern: *these projects fail silently with wrong outputs*, not with clean errors. For fleet/consumer deployments, "it runs" is not evidence of correctness.

### What agent and application developers should watch

| Priority | Signal | Action |
|---|---|---|
| **Now** | LiteLLM Anthropic OAuth leak (#42172) — **p1, open** | Do not mix Claude subscription auth with third-party `api_base` until fixed |
| **Now** | CUDA-graph hangs on atypical configs (SGLang #62047, #61988) | Use `--disable-decode-cuda-graph` as workaround; track fix PRs |
| **Now** | Streaming + guardrails (LiteLLM Presidio #49638, hide-secrets stall #58838) | Validate streaming PII round-trips; avoid hide-secrets on hot paths until fixed |
| **Next** | vLLM KV-hints RFCs (#52113, #76227, #77160) | Design agent state so you can opt into session-aware KV reuse when the API lands |
| **Next** | SGLang deterministic quantized MoE (#60094); vLLM session-aware offloading (#77160) | Benchmark against your eval/RL reproducibility and TTFT-tail requirements |
| **Next** | LiteLLM `additional_auth → auth_profiles` rename (#52885), empty default MCP roles (#60093) | Pre-stage config migrations |
| **Watch** | Ollama context-sizing default (#20883) + stale-VRAM eviction bug (#20961) | If you run multiple `keep_alive: -1` models, plan for eviction-driven reloads |
| **Watch** | Unsloth Studio engine validation gap (#21263) | If you drive `POST /api/inference/load` directly, pre-validate `quant_method` yourself — a failed load can leave no model resident |

**One-line verdict for decision-makers:** the ecosystem is in a *consolidation phase* — no major new capabilities shipped today, but the foundational work (agentic KV, deterministic quantized inference, gateway routing guarantees, local-server correctness) is being laid down in ways that will define service quality for the next two quarters. The projects with the clearest roadmaps (vLLM, SGLang) are investing in the right primitives; the projects with the most exposure (LiteLLM, Ollama, Unsloth Studio) are carrying correctness debt that operators should actively hedge against.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-28

## 1. Today's Highlights

No new releases landed in the last 24 hours, but the project saw heavy activity in KV offloading, agentic workloads, and ROCm/DeepSeek-V4.1 performance work. The dominant theme is the push toward session-aware KV caching and zero-overhead offloading for agentic and multi-turn workloads (Issues [#52113](https://github.com/vllm-project/vllm/issues/52113), [#76227](https://github.com/vllm-project/vllm/issues/76227), [#77160](https://github.com/vllm-project/vllm/issues/77160)). Several new bugfix PRs target correctness issues in Mamba admission, NIXL KV transfers, and tool-calling stream parsers.

## 2. Releases & Breaking Changes

None in the last 24h. Note for planning: Issue [#25700](https://github.com/vllm-project/vllm/issues/25700) ("Limit the use of envvars in vLLM") remains active and signals a future deprecation path for several configuration envvars (attention backend, all2all kernel backend, KV cache layout). Operators relying on envvar-based config should plan to migrate to first-class config flags.

## 3. New Model & Hardware Support

- **[Feature]: Vulkan support** — [#21182](https://github.com/vllm-project/vllm/issues/21182) — 37 👍; long-standing request to broaden commodity-GPU support beyond CUDA/ROCm.
- **[Feature]: Native Qwen4 tokenizer** — [#72851](https://github.com/vllm-project/vllm/issues/72851) — Removes the `--trust-remote-code` requirement for Qwen4.
- **[Feature]: GDN-2 (Gated DeltaNet-2) linear-attention layer** — [#77170](https://github.com/vllm-project/vllm/issues/77170) — Generalizes GDN/KDA (used by Qwen3-Next, Kimi Linear) with per-channel erase/write gates.
- **[New Model]: OmniASR (Meta)** — [#36784](https://github.com/vllm-project/vllm/issues/36784) — Multilingual CTC/LLM/W2V model request; still open.
- **[ROCm][Perf] DeepSeek-V4.1 decode top-k single-launch on gfx942** — [PR #78166](https://github.com/vllm-project/vllm/pull/78166) — Depends on ROCm/aiter#10314; consolidates four decode launches into one precompiled kernel.
- **Multimodal ViT full CUDA graph** — [#38175](https://github.com/vllm-project/vllm/issues/38175) — RFC tracker for Qwen3-VL, GLM-V, Kimi K2.5 vision encoders.

## 4. Performance & Optimization

- **Zero-overhead OffloadingConnector tracker** — [#77160](https://github.com/vllm-project/vllm/issues/77160) — Goal: an idle connector has no measurable TTFT impact when there's no cache hit.
- **Session-Aware KV Cache Hints for agentic workloads** — [#52113](https://github.com/vllm-project/vllm/issues/52113) — Lets agents signal future KV reuse (child agent resumption, shared system prompts, branch completion).
- **Unified store admission for agentic/multi-turn** — [#76227](https://github.com/vllm-project/vllm/issues/76227) — Replayed 240s of Mooncake traces on one H200 with 4× GPU-sized CPU tier; focuses on what the CPU tier *admits* rather than evicts.
- **CPU Offloading Tier: Best-Effort KV Hint Retention** — [#69888](https://github.com/vllm-project/vllm/issues/69888) — The CPU primary tier currently ignores `KvHintsEnvelope`.
- **[PR #75980](https://github.com/vllm-project/vllm/pull/75980) [ROCm][DSv4.1]** — Faster decode steps for 1–3 concurrent requests on 8× MI300X (gfx942, TP8), monokernel + DSpark with 5 draft tokens.
- **[PR #75531](https://github.com/vllm-project/vllm/pull/75531)** — SM120 (Blackwell RTX PRO 6000, RTX 50) batch-invariant BF16 matmul M-bucket fallback; avoids the 128×128×64 tile penalty on decode.
- **[PR #78202](https://github.com/vllm-project/vllm/pull/78202)** — Whole-tile encoder CUDA graph budgets for Llama 4, InternVL, Nemotron VL, Gemma 3; fixes over/under-encoding of tile chunks.
- **[PR #75774](https://github.com/vllm-project/vllm/pull/75774)** — Fast-path integer array validation in `validate_token_ids` (avoids Python `max`/`min` scanning on `array.array`/`TokenBuffer`).
- **[PR #73045](https://github.com/vllm-project/vllm/pull/73045)** — `pydantic_core.from_json` for request body decoding across API routes (follow-up to orjson response work in #58660).
- **[PR #73223](https://github.com/vllm-project/vllm/pull/73223)** — Context-aware 2D live cost model for adaptive speculative-decoding verification.

## 5. Stability & Regressions

Ranked roughly by severity/impact:

1. **[Bug] Late P2P KV lookup answer applied to next round, fetch never served** — [#78218](https://github.com/vllm-project/vllm/issues/78218) — Symmetric P2P KV offload; CPU-only reproducer, not yet confirmed on hardware. Fix PR not identified.
2. **[Bugfix][NIXL] Straddle chunked-prefill boundary re-save** — [PR #59102](https://github.com/vllm-project/vllm/pull/59102) — Decode instance reads stale KV silently in NIXL host-buffer mode (TPU / `kv_buffer_device="cpu"`). Fix PR exists.
3. **[Bug][Mamba] Full-sequence admission cap + spec-decode step accounting** — [PR #78274](https://github.com/vllm-project/vllm/pull/78274) — A hybrid Mamba request can pass admission then preempt itself during prefill chunking. Fix PR exists.
4. **[Bug][DSv4.1] Stale mHC read before `griddepcontrol.wait`** — [PR #77934](https://github.com/vllm-project/vllm/pull/77934) (fixes [#77933](https://github.com/vllm-project/vllm/issues/77933)) — LamportMHC read residual/mixes before wait on side stream. Fix PR exists.
5. **[Bug][HiSparse] Restore main KV tail for same-step indexer loads** — [PR #78298](https://github.com/vllm-project/vllm/pull/78298) (fixes [#78292](https://github.com/vllm-project/vllm/issues/78292)) — Mixed HiSparse + OffloadingConnector multi-connector setup can miss host-retained main KV pages. Fix PR exists.
6. **[Bug] Mamba-2 Triton kernel `cudaErrorIllegalInstruction` on SM121 (DGX Spark)** — [#37431](https://github.com/vllm-project/vllm/issues/37431) — Reproduces in async mode without `CUDA_LAUNCH_BLOCKING=1`.
7. **[Bug] `merge_attn_states` backends disagree on double-empty partitions and NaN/-inf LSE pairs** — [#75621](https://github.com/vllm-project/vllm/issues/75621) — A100 + Triton 3.5.1; CPU fallback vs Triton mismatch.
8. **[Bug] Muse reasoning parser silently ignores `response_format` without tool call** — [#75779](https://github.com/vllm-project/vllm/issues/75779) — vLLM 0.35.0, A100, `--reasoning-parser muse_glimmer`.
9. **[Bug] PLaMo3 skips tool-argument mask when tool call ends reasoning** — [#78078](https://github.com/vllm-project/vllm/issues/78078) — CPU-only, structured-output + tool-calling path.
10. **[Bugfix][Tool Parser] Granite4 streaming trailing `<`** — [PR #77088](https://github.com/vllm-project/vllm/pull/77088); Muse incremental streaming fix — [PR #78333](https://github.com/vllm-project/vllm/pull/78333).
11. **[Bug] Potential scheduling risk in `schedule()`** — [#77706](https://github.com/vllm-project/vllm/issues/77706) — Reported without a reproducer; low-confidence, monitor.

## 6. What This Means for Application Developers

- **Agentic apps should track the KV-hints RFCs closely.** If you're building multi-agent systems with long shared system prompts, tool-call pauses, and branch/resume patterns, the work in [#52113](https://github.com/vllm-project/vllm/issues/52113), [#76227](https://github.com/vllm-project/vllm/issues/76227), and [#69888](https://github.com/vllm-project/vllm/issues/69888) will directly reduce TTFT on cache-warm continuations. There's no API to consume yet, but the shape of the feature (a `KvHintsEnvelope` request field) is already visible in the codebase.
- **Offloading overhead is being driven toward zero.** If you've disabled `OffloadingConnector` because of TTFT tail latency on cache misses, revisit once [#77160](https://github.com/vllm-project/vllm/issues/77160) lands.
- **Tool-calling stream parsers are a recurring weak spot.** Granite4, Muse/Glimmer, and PLaMo3 all had streaming/structured-output bugs this cycle ([#77088](https://github.com/vllm-project/vllm/pull/77088), [#78333](https://github.com/vllm-project/vllm/pull/78333), [#75779](https://github.com/vllm-project/vllm/issues/75779), [#78078](https://github.com/vllm-project/vllm/issues/78078)). If you stream tool calls in production, validate parser behavior against your specific model/parser pairing after each upgrade.
- **ROCm operators on MI300X/MI355X will see continued DeepSeek-V4.1 tuning gains** ([#75980](https://github.com/vllm-project/vllm/pull/75980), [#78166](https://github.com/vllm-project/vllm/pull/78166)) — worth benchmarking if you're on gfx942.
- **Blackwell consumers (SM120)** with batch-invariance enabled get a proper M-bucket fallback in [#75531](https://github.com/vllm-project/vllm/pull/75531) — relevant if determinism is a hard requirement for your eval or RL pipelines.
- **Plan for envvar → config migration.** [#25700](https://github.com/vllm-project/vllm/issues/25700) is not cosmetic; it will eventually affect attention backend and KV cache layout selection.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-28

## 1. Today's Highlights

No new releases landed in the last 24h, but the issue tracker is very active: three high-severity correctness/hang bugs were filed yesterday against scheduler, router, and CUDA-graph paths (#62047 DP-attention hang, #62086/router sequence mis-count, #62105 streamed completions mispairing experts), alongside a fresh KDA prefill deadlock race (#61960). On the feature side, the long-running Apple Silicon serving redesign (#32321) and HiCache/Mooncake CSA index replication work (#61874) continue to progress. CI remains noisy: the CI tracker (#17050) reports 1 broken and 19 flaky tests on `main` as of 2026-12-28 00:05 UTC.

## 2. Releases & Breaking Changes

None. No new tags or releases in the last 24h. Note two in-flight refactors that will change internal layering (not yet user-facing):
- **mem_cache refactor** — unifying `kv_cache_configurator` and `pool_configurator` into one package with enforced one-way imports: [PR #62147](https://github.com/sgl-project/sglang/pull/62147)
- **Scheduler cleanup** — removal of the `UocrRequestReceiver` subclass and method-override shims, folding `async_shm_materializer` into `SchedulerRequestReceiver`: [PR #62261](https://github.com/sgl-project/sglang/pull/62261)

## 3. New Model & Hardware Support

- **SM120/SM121 (RTX PRO 6000 Blackwell)** — DSA top-k now uses FlashInfer's fused SM120 indexer instead of the two-step DeepGEMM logits + separate top-k pass, targeting long-context DSA: [PR #49098](https://github.com/sgl-project/sglang/pull/49098)
- **Quantized MoE on FlashInfer batch-invariant path** — extends `--moe-runner-backend flashinfer_batch_invariant` (under `--enable-deterministic-inference`, SM100/103/107, FlashInfer ≥ 0.7.8) from BF16 to FP8 per-tensor, DeepSeek 128x128 block FP8, MXFP8, NVFP4, MXFP4, plus SiTU: [PR #60094](https://github.com/sgl-project/sglang/pull/60094)
- **gfx942 small-batch dense GEMMs (MI300X/MI325X)** — row-major launches for QKV, O-projection, and router+pooler BF16 GEMMs at 1–32 rows: [PR #62259](https://github.com/sgl-project/sglang/pull/62259)
- **HiCache + Mooncake CSA** — optional compressed sparse attention index storage in HiCache, the Mooncake Direct External Linker, and PD disaggregation (Ling-3.3-flash, part 4): [PR #61874](https://github.com/sgl-project/sglang/pull/61874)
- **Offline GPT-OSS serving** — dependency swap from `openai-harmony==0.0.4` to `oss-harmony==0.0.12` so Python serving can load vocab offline: [PR #48267](https://github.com/sgl-project/sglang/pull/48267)
- Backend roadmaps still open and awaiting implementation: Cambricon MLU ([#45615](https://github.com/sgl-project/sglang/issues/45615)) and Apple Silicon Torch-owned SRT + MLX region ([#32321](https://github.com/sgl-project/sglang/issues/32321), implementation PR [#36164](https://github.com/sgl-project/sglang/pull/36164)).

## 4. Performance & Optimization

- **Diffusion cold start** — RFC targeting ~20s cold start for diffusion models (MiniMax-H3 80→20s, with the same PRs applying to Wan 2.1 and LTX-2.5): [Issue #51383](https://github.com/sgl-project/sglang/issues/51383)
- **HiCache H2D overlap** — issue round-head H2D copies before the load burst hand-over, removing scheduler-stream serialization of host-cache loads: [PR #38449](https://github.com/sgl-project/sglang/pull/38449)
- **Fused block-FP8 activation quantizer on SM90+** — currently gated on an exact capability match of `(10, 3)`; PR generalizes to SM90/SM100+: [PR #61599](https://github.com/sgl-project/sglang/pull/61599)
- **Scheduler prefill admission** — feature request to avoid quadratic work in prefill admission for `ignore_eos` requests by adjusting decode budget increments: [Issue #62087](https://github.com/sgl-project/sglang/issues/62087)
- **HiCache/linker perf tracking** — ongoing roadmap for L1/L2/L3 data movement: [Issue #53712](https://github.com/sgl-project/sglang/issues/53712)

## 5. Stability & Regressions

Ranked by severity; all reported 2026-12-27 unless noted.

1. **DP attention hang under CUDA graphs** — with `--attn-dp-size 2` and `--cuda-graph-max-seq-len-prefill 1000`, a single 990-token request hangs the server; one rank replays the prefill CUDA graph while the other runs eagerly. Reproduced 2/2 fresh servers: [#62047](https://github.com/sgl-project/sglang/issues/62047)
2. **KDA prefill kernel deadlock race** ([#61960](https://github.com/sgl-project/sglang/issues/61960)) — filed 2026-12-26.
3. **NGRAM OOM crash at 11 concurrent decodes** — with `--speculative-algorithm NGRAM` and limited free GPU memory, server exits with `Triton Error [CUDA]: out of memory` in `ngram_worker.py:511`; batches of 10 succeed: [#62188](https://github.com/sgl-project/sglang/issues/62188)
4. **Router mis-counts text batch on `/v1/completions` passthrough** — an N-prompt batch is counted as one sequence: [#62086](https://github.com/sgl-project/sglang/issues/62086)
5. **Streamed `/v1/completions` expert mispairing** — one prompt's ID can be paired with another prompt's routed experts: [#62105](https://github.com/sgl-project/sglang/issues/62105)
6. **GLM-5.4 NVFP4 PP on GB300 garbles past ~4K context** with decode CUDA graphs; correct with `--disable-decode-cuda-graph`: [#61988](https://github.com/sgl-project/sglang/issues/61988)
7. **Forced radix miss on hybrid (Mamba/GDN) models still copies matched-prefix recurrent state** — `SGLANG_RADIX_FORCE_MISS` semantics violation: [#62209](https://github.com/sgl-project/sglang/issues/62209)
8. **AMD bit-exactness regression on gfx1200** — `test_glm_fp32_weights_bit_exact_on_rocm[9]` fails beyond small batches: [#58802](https://github.com/sgl-project/sglang/issues/58802)

Fixes in flight: Pythonic tool-call parser no longer drops malformed calls ([PR #62260](https://github.com/sgl-project/sglang/pull/62260), closes #62256); Harmony tool-header recovery for GPT-OSS `/v1/responses` ([PR #48297](https://github.com/sgl-project/sglang/pull/48297)); ROCm `routed_scaling_factor` double-application fix ([PR #60769](https://github.com/sgl-project/sglang/pull/60769)); ROCm router rebuild against older glibc ([PR #62122](https://github.com/sgl-project/sglang/pull/62122)). CI tracker [#17050](https://github.com/sgl-project/sglang/issues/17050) shows 1 broken / 19 flaky on `main`.

## 6. What This Means for Application Developers

- **Avoid decode CUDA graphs for now on atypical configs.** Both #62047 (DP attention) and #61988 (PP + NVFP4 on GB300) are CUDA-graph-specific and work correctly eager. If you hit hangs or garbled output, `--disable-decode-cuda-graph` is the immediate workaround; keep an eye on the fix PRs.
- **NGRAM speculative decoding needs memory headroom under concurrency.** Provision free GPU memory for the worst-case concurrent decode batch, not the average — the OOM at 11 simultaneous decodes is sharp.
- **Router/completions users should not trust batch accounting or streamed metadata** until #62086 and #62105 are fixed. If you fan out batched prompts or parse streamed completions, validate sequence IDs and expert attribution downstream.
- **Deterministic inference coverage is expanding.** If you run quantized MoE (FP8/MXFP8/NVFP4/MXFP4) and need bit-exact reproducibility on SM100/103/107, PR #60094 is the one to track.
- **Tool-calling robustness is improving but still fragile.** The parser fix (#62260) and Harmony recovery (#48297) target silently-dropped tool calls — a failure mode agents cannot detect from the response alone. Until merged, consider validating assistant turns for empty content plus expected tool invocations in your agent loop.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-28

## 1. Today's Highlights

llama.cpp landed a dense batch of backend kernel work, headlined by **BF16 activations (`--act-type bf16`)** for llama/qwen3.5-family models, a **top-k fast path in the sampler** that pulls candidates straight from logits, and a string of CUDA/Vulkan/SYCL optimizations targeting skinny-matrix GEMMs, IQ-quant mat-vecs, and batched broadcasts. The release cadence is aggressive (b13726–b13735 in 24h), but regression pressure is visible: multiple open bugs around Vega/RDNA3 flash-attention NaNs, Vulkan shader feature misuse on Adreno/Turnip, and a spec-decoding segfault reported since 2024 still open with 18 comments.

## 2. Releases & Breaking Changes

No API-breaking changes. Notable opt-in flags and behavior changes:

- **b13733 — `--act-type bf16`**: opt-in BF16 activations, applied for llama models and qwen3.5/qwen3.5-moe when devices support it. Default remains F16/F32; no migration required. [PR #33975](https://github.com/ggml-org/llama.cpp/pull/33975)
- **b13735 — sampler top-k fast path**: `set_logits` now takes `k` at both call sites; tied logits are preserved on the fast path. Internal signature change, no CLI impact. [PR #32458](https://github.com/ggml-org/llama.cpp/pull/32458)
- **b13734 — CUDA nvcc workaround**: injects `(void) 0;` between `if constexpr` and `#pragma unroll` for nvcc ≤ 12.6 (fixed in 12.8). Transparent to users, matters for reproducible builds. [PR #36042](https://github.com/ggml-org/llama.cpp/pull/36042)
- **JSON-schema/grammar fixes closing out several schema bugs** (`#35942`, `#35969`, `#35988`, `#35944`) around control-char escaping, calendar date validation, `additionalProperties` prefix keys, and `$ref` sibling keywords. Server-facing, no config change. [PR #36023](https://github.com/ggml-org/llama.cpp/pull/36023), [PR #36030](https://github.com/ggml-org/llama.cpp/pull/36030), [PR #35991](https://github.com/ggml-org/llama.cpp/pull/35991)

## 3. New Model & Hardware Support

- **Vulkan IQ mat-vec expansion**: `mmvq` implemented for `iq2_xxs`, `iq2_xs`, `iq2_s`, `iq3_xxs`, `iq3_s`, `iq4_nl`, with single-token IQ2/IQ3 mat-vec kept on the shader path. Enables low-bit IQ IQ2/IQ3 GGUF on Vulkan GPUs. [PR #34121](https://github.com/ggml-org/llama.cpp/pull/34121)
- **sycl IQ4 decode**: `IQ4_NL`/`IQ4_XS` codes now decoded with bit logic instead of a lookup table. [b13727, PR #35201](https://github.com/ggml-org/llama.cpp/pull/35201)
- **Hexagon backend**: `ARANGE` op (F32/F16) added, verified on v75/v85; `ARGSORT` extended to non-power-of-two rows via HVX bitonic sort with ±INF padding — relevant for MoE router top-k. [PR #36015](https://github.com/ggml-org/llama.cpp/pull/36015), [PR #35017](https://github.com/ggml-org/llama.cpp/pull/35017)
- **Hexagon binary ops**: permuted `src0`/`dst` now accepted for ADD/SUB/MUL/DIV (fixes zaya1 prefill grouped-conv bias fallback). [PR #35758](https://github.com/ggml-org/llama.cpp/pull/35758)
- **Proposed**: `TQ1_G` ternary type (1.8125 bpw, per-16 2-bit gains + uint8 log scale) with optional rotated projections for Loyal Puli 1.5 30B. [Issue #35906](https://github.com/ggml-org/llama.cpp/issues/35906)

## 4. Performance & Optimization

- **Sampler**: top-k candidates pulled directly from logits — cuts sorting/selection overhead in the sampling hot path. [b13735, PR #32458](https://github.com/ggml-org/llama.cpp/pull/32458)
- **CUDA skinny-matrix GEMM**: new `mul_mat` kernels for BF16/F16/F32 matrices with few columns. The prior MMVF path reads 4 B/thread/step with one block per weight row, leaving too few bytes in flight for narrow matrices — the exact shape profile of decode-time MoE and GQA projections. [b13732, PR #36014](https://github.com/ggml-org/llama.cpp/pull/36014)
- **CUDA batched broadcast**: strided batched GEMM replaces N per-matrix `cublasGemmEx` calls when batch pointers are not 16-byte aligned, for `MUL_MAT` broadcast across dim 3. [b13731, PR #35989](https://github.com/ggml-org/llama.cpp/pull/35989)
- **SYCL same-device copies** now plain `memcpy` instead of a kernel. [b13728, PR #35865](https://github.com/ggml-org/llama.cpp/pull/35865)
- **SYCL GDN fused prefill** (Qwen3.8/Qwen4 gated delta net): processes 32- or 64-token chunks instead of one token at a time. Closed. [PR #35005](https://github.com/ggml-org/llama.cpp/pull/35005)
- **SYCL conv window fusion** for cached recurrent state (Qwen3.5): folds CONCAT + CPY + SSM_CONV + SILU. Closed. [PR #35866](https://github.com/ggml-org/llama.cpp/pull/35866)
- **HIP RDNA1 (gfx1010) proposal**: quantized kernels currently fall back to emulated dp4a; the issue reports **+47% pp / +10% tg** if native paths are enabled. [Issue #32383](https://github.com/ggml-org/llama.cpp/issues/32383)
- **Vulkan i915 timeout fix**: work on i915 GPUs queued longer than 20s (`CONFIG_DRM_I915_REQUEST_TIMEOUT`) is cancelled by the driver, corrupting results; PR caps work per submission. [PR #32516](https://github.com/ggml-org/llama.cpp/pull/32516)

## 5. Stability & Regressions

Ranked by severity; fix PRs noted where they exist.

- **[OPEN, critical] Speculative decoding segfault** — 405B draft/target split across CPU+GPU, core dump. Open since 2024-10-19, 18 comments, no fix yet. [Issue #9949](https://github.com/ggml-org/llama.cpp/issues/9949)
- **[OPEN] CUDA Xid 13 / illegal memory access** in `launch_fattn<128,1,8,__half2,__half2>` (f16/f16 KV) on sm_89 with `nemotron_h_moe`. Reproduced on b13549 and b13729. [Issue #36037](https://github.com/ggml-org/llama.cpp/issues/36037)
- **[OPEN] CUDA flash-attn output shrink** with long context + large ubatch (half-precision accumulator in `fattn-mma-f16`); Qwen4 35B-A3B barely affected, Muse Glimmer 1.5 30B IQ4_XS affected. [Issue #35562](https://github.com/ggml-org/llama.cpp/issues/35562)
- **[OPEN] Vulkan NaN logits on Radeon 680M** since b10343; disappears with integer dot product disabled. [Issue #31509](https://github.com/ggml-org/llama.cpp/issues/31509)
- **[OPEN] Vulkan 8-bit storage misuse on Adreno 6xx/Turnip** — shaders use `GL_EXT_shader_8bit_storage` without checking `storageBuffer8BitAccess`; wrong results for many quant types. [Issue #35219](https://github.com/ggml-org/llama.cpp/issues/35219)
- **[CLOSED] HIP flash-attn NaN** for head size 256 with GQA 8 on RDNA3 (ROCm 7.2.1). [Issue #34186](https://github.com/ggml-org/llama.cpp/issues/34186)
- **[OPEN] IQ2/IQ3 DC bias**: five IQ quantizers map exact zeros to +1, injecting positive bias on MXFP4-derived models (~11.6% zeros in DeepSeek-V4.1-Flash). [Issue #35179](https://github.com/ggml-org/llama.cpp/issues/35179)
- **[OPEN] IQ3_XXS MoE memory leak / prefill slowdown** after first mmproj use (Muse Glimmer 30B, 2×5070 Ti). Fix PR opened: [#36083](https://github.com/ggml-org/llama.cpp/pull/36083). [Issue #26873](https://github.com/ggml-org/llama.cpp/issues/26873)
- **[OPEN] SYCL MoE direct I/O EFAULT** falls back to mmap. [Issue #35829](https://github.com/ggml-org/llama.cpp/issues/35829) — **[CLOSED]** companion SYCL non-contiguous op bugs (ARGMAX, XENTROPY, unary) with fix PR [#35770](https://github.com/ggml-org/llama.cpp/pull/35770). [Issue #35537](https://github.com/ggml-org/llama.cpp/issues/35537)
- **[OPEN] Server streaming tool-call diff → HTTP 500** ("now finding less tool calls!" 1→0). [Issue #36078](https://github.com/ggml-org/llama.cpp/issues/36078)
- **[OPEN] `response_format: null` bypasses `--json-schema` default**, returning free text with HTTP 200. [Issue #36057](https://github.com/ggml-org/llama.cpp/issues/36057)
- **[OPEN] MTP draft crash** after a zero-token request (kpool input overrun). [Issue #35474](https://github.com/ggml-org/llama.cpp/issues/35474)
- **[OPEN] Stop-string scan misses** when generated text ends mid-UTF-8-character. [Issue #36033](https://github.com/ggml-org/llama.cpp/issues/36033)

## 6. What This Means for Application Developers

- **BF16 activations are opt-in, not default** — no action needed unless you benchmark `--act-type bf16` on Ada/Hopper or Blackwell, where it may reduce activation memory and improve matmul throughput for llama/qwen3.5-family models.
- **Sampler fast path is transparent** but tightens output determinism around tied logits; if you ship golden-output tests with temperature > 0, re-baseline.
- **Kernel tuning is concentrating on decode-time shapes** (skinny matrices, few columns, small batch). If you run single-stream decode on CUDA, expect modest latency gains in the next few builds; batched serving is less affected by these particular commits.
- **Vulkan is getting broader low-bit support** but is the most regression-prone backend in this window: Adreno/Turnip 8-bit storage (#35219) and Radeon 680M NaN (#31509) both fail silently with wrong logits. Validate downstream outputs on Vulkan, don't trust "it runs."
- **Tool-call and structured-output paths have active correctness bugs** — the streaming-diff HTTP 500 (#36078), permissive `date` grammar (#35969, now fixed), and the `response_format: null` default bypass (#36057). If your agent relies on strict JSON schemas, pin a known-good build and exercise these paths in CI.
- **Speculative decoding on heterogeneous CPU/GPU splits remains the oldest open critical bug** (#9949). If you need it today, avoid cross-device draft/target placement.
- **Quantizer zero-bias issue (#35179) affects MXFP4-derived models** — if you self-quantize weights with a large exact-zero fraction, prefer AFQ/MXFP4-native paths until the IQ quantizers are corrected.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-28

## Today's Highlights

No releases landed in the last 24h, but `jmorganca` has three substantive PRs in flight: a new default that sizes context to the largest window that fits in memory ([#20883](https://github.com/ollama/ollama/pull/20883)), grammar-constrained tool calls for Gemma 4 ([#20239](https://github.com/ollama/ollama/pull/20239)), and log redaction for sensitive URLs and home paths ([#20951](https://github.com/ollama/ollama/pull/20951)). Meanwhile, the 0.40.25 transition continues to produce Windows/CUDA crash reports, and a cluster of tool-call parser correctness bugs (LFM2, DeepSeek V4.1, Glimmer) surfaced across `model/parsers`.

## Releases & Breaking Changes

None in the last 24h. Two closed feature issues worth tracking because they change default behavior context:

- **Context sizing default is being overhauled** — [#20883](https://github.com/ollama/ollama/pull/20883) replaces the fixed 4k/32k/256k VRAM-bucketed context with "largest context that fits," unloading other models first. This is a meaningful behavioral change for anyone pinning `num_ctx` implicitly: memory pressure will now cause eviction rather than a smaller context window.
- **`/metrics` endpoint** — the long-running request in [#3144](https://github.com/ollama/ollama/issues/3144) (121 👍, 49 comments) was closed on 2026-12-27. If you've been waiting on Prometheus-native observability, check the closing PR rather than assuming the endpoint shipped as-specified in the issue.

## New Model & Hardware Support

- **Gemma 4 tool calls** now go through a grammar constraining the chat template's native format (bare keys, `<|"|>` strings) on both llama.cpp and MLX. A request-supplied `format` overrides the grammar; text and thinking remain unconstrained. — [#20239](https://github.com/ollama/ollama/pull/20239)
- **Codex App / chatgpt integrations** now read `ServingContextLength` from `/api/show` and prefer it over the architecture context length, matching the existing Claude path. — [#20980](https://github.com/ollama/ollama/pull/20980)
- **Llama 3.2 Vision support request** ([#6972](https://github.com/ollama/ollama/issues/6972)) was closed 2026-12-27 after 32 comments.
- **RTX 50-series (Blackwell)**: Typhoon OCR 1.5 3B produces degenerate repeated `@` output on Blackwell GPUs while working correctly on CPU and for other vision models on the same card — [#17687](https://github.com/ollama/ollama/issues/17687). Open, `needs more info`.

## Performance & Optimization

- **Embedding batching**: `EmbedHandler` currently issues one loopback HTTP call per input string; since `llamaServerRunner` serializes on `s.sem` (`numParallel=1` for embedding models), array inputs pay full loopback latency per element. PR batches plain-text inputs into a single `llama-server` request. — [#20316](https://github.com/ollama/ollama/pull/20316)
- **Redundant health probes removed per request**: `Completion`, `Chat`, `Embedding`, and `Speech` each called `getServerStatusRetry` before inference; all callers already hold the runner, so the probe is dead weight on the hot path. — [#20312](https://github.com/ollama/ollama/pull/20312)
- **Small-GPU offload**: llama.cpp's `--fit` reserves a fixed 1024 MiB free, which is a quarter of a 4 GiB card. Reported case: `qwen2.5-coder:7b-instruct-q3_K_M` at ctx 4096 loaded 22/29 layers at 8.5 tok/s vs. 29/29 at 13.1 tok/s with `num_gpu 99`. — [#20116](https://github.com/ollama/ollama/pull/20116)
- **MLX BPE tokenizer**: profiling showed `encodeBPEMerge` spends most of its time hashing `left + " " + right` candidates into `Vocabulary.Merges` and re-hashing into `Reverse`. — [#20769](https://github.com/ollama/ollama/issues/20769) (closed)
- **DeepSeek V4.1 parser is quadratic**: for each streamed chunk it copies the entire unfinished DSML block and rescans from the beginning — O(n²) in chunk count for long file-writing tool calls. — [#20957](https://github.com/ollama/ollama/issues/20957)

## Stability & Regressions

Ranked by severity:

1. **CUDA shared-object init failure on Windows, regression from 0.40.21** — larger models crash during warmup with `0xc0000409` and `CUDA error: shared object initialization failed` at `cudaFuncSetAttribute(...MaxDynamicSharedMemorySize...)` in the Flash Attention path. No fix PR referenced. — [#20755](https://github.com/ollama/ollama/issues/20755)
2. **Illegal memory access on RTX 3080 Ti Laptop (sm_86)** — `muse-glimmer-1.5:30b` IQ3_S (~19 GB) fails to load on the CUDA 13 backend; also reports `0xc0000409`. — [#20761](https://github.com/ollama/ollama/issues/20761)
3. **VRAM accounting bug causes unwanted eviction** — after a model unloads, the scheduler still judges against the old free-VRAM figure while another model is resident, evicting even `keep_alive: -1` models although both fit. Reproduced 3/3. — [#20961](https://github.com/ollama/ollama/issues/20961)
4. **MLX prefix cache + vision correctness** — vision requests served from a cached prefix yield different (worse) structured output than fresh evaluation. — [#20858](https://github.com/ollama/ollama/issues/20858)
5. **Glimmer prompt cache invalidated at midnight** — the renderer prefixes `Current date:` from `time.Now()`, so every cached prompt misses at local midnight. — [#20982](https://github.com/ollama/ollama/issues/20982)
6. **LFM2 tool-call escape decoding** — `\n` in quoted arguments arrives as literal backslash-`n`; files written from these args collapse to one line. Fix PR open. — [#20962](https://github.com/ollama/ollama/issues/20962) / [#20963](https://github.com/ollama/ollama/pull/20963)
7. **Glimmer drops namespaced tool calls** at implicit assistant message boundaries under concurrency. — [#20965](https://github.com/ollama/ollama/issues/20965)
8. **Numeric precision loss in tool arguments** — `{"id":9007199254740993}` reaches callers as `...992`. Fix PR uses `toolargs.KeepNumbers` when the parser retained original JSON. — [#20970](https://github.com/ollama/ollama/pull/20970)
9. **`ollama launch pi` no longer offers to download missing models** — [#20936](https://github.com/ollama/ollama/issues/20936)
10. **TLS handshake timeouts on networks dropping post-quantum ClientHello key shares** (Go 1.24+ `X25519MLKEM768` etc.); retry-on-classical-curves PR open. — [#20978](https://github.com/ollama/ollama/pull/20978)

## What This Means for Application Developers

- **Stop assuming a fixed context window.** If [#20883](https://github.com/ollama/ollama/pull/20883) merges as written, context scales to fit memory and evicts other loaded models to do it. If you run multiple models with `keep_alive: -1`, plan for that eviction behavior — and note the existing scheduler bug in [#20961](https://github.com/ollama/ollama/issues/20961) currently makes eviction decisions on stale VRAM numbers.
- **Tool-call correctness is the active weak spot.** Numeric precision loss ([#20970](https://github.com/ollama/ollama/pull/20970)), escape-sequence decoding ([#20962](https://github.com/ollama/ollama/issues/20962)), namespaced dispatch drops ([#20965](https://github.com/ollama/ollama/issues/20965)), and quadratic stream parsing ([#20957](https://github.com/ollama/ollama/issues/20957)) all affect agents that call tools with structured arguments. Validate IDs and file contents server-side rather than trusting round-tripped arguments, especially if you're passing integers above 2⁵³.
- **Windows + CUDA 13 users on 0.40.25 should pin or roll back.** Two independent crash reports ([#20755](https://github.com/ollama/ollama/issues/20755), [#20761](https://github.com/ollama/ollama/issues/20761)) point at the Flash Attention kernel path; 0.40.21 is the last known-good reference point.
- **Embedding throughput on arrays is substantially improvable** once [#20316](https://github.com/ollama/ollama/pull/20316) lands — if you batch embeddings client-side today, the per-item loopback penalty is real.
- **Security-adjacent fixes inbound**: log redaction ([#20951](https://github.com/ollama/ollama/pull/20951)), registry auth forwarded same-origin and stripped on cross-origin redirects ([#20974](https://github.com/ollama/ollama/pull/20974)), and HF token realm allowlisting ([#20975](https://github.com/ollama/ollama/pull/20975)). If you proxy or log Ollama traffic, review the redaction change when it merges.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-28

## 1. Today's Highlights

No releases landed in the last 24 hours, but the project had a busy merge/fix day concentrated on **router correctness** (per-request fallback matching, stream fallback recovery, cache-hit accounting) and **provider auth resolution** (OIDC/Google metadata token retries, Foundry/AgentCore credential precedence). Several long-running `p1`/`p2` bugs remain open and active — notably an Anthropic-subscription OAuth token leak into third-party `api_base` deployments, a `/mcp` session memory amplification issue, and a Presidio streaming masking bug that breaks PII restoration. A cluster of security-adjacent guardrail and auth issues suggests ongoing hardening work.

## 2. Releases & Breaking Changes

- **No new releases in the last 24h.**

Notable *in-flight* config/behavior changes to watch (not yet shipped, but landing in PRs):

- **MCP setting rename: `additional_auth` → `auth_profiles`** — [#52885](https://github.com/BerriAI/litellm/pull/52885). Config keys will differ; admins should plan migration.
- **Built-in MCP roles converted to templates** — [#60093](https://github.com/BerriAI/litellm/pull/60093). The roles list now starts **empty**; admins create roles from blank or a template. Anyone relying on the five shipped-in-code roles will need to recreate them.
- **`/eu.assemblyai/*` pass-through now routes to the EU host** — [#60734](https://github.com/BerriAI/litellm/pull/60734). Behavior change for anyone depending on the previous (incorrect) US routing; also has a spend-tracking caveat noted.

## 3. New Model & Hardware Support

- **Addition of "Bypassed" as an OpenAI-compatible provider** — [#62002](https://github.com/BerriAI/litellm/pull/62002): endpoint `https://api.bypassed.sh/v1`, env `BYPASSED_API_KEY`, with 8 production models and pricing entries.
- No new hardware backends (CUDA/ROCm/Metal/CPU), architectures, or quantization formats reported today.

## 4. Performance & Optimization

Nothing landed today framed strictly as throughput/latency/memory gains, but two items are relevant:

- **Cache hits no longer pollute latency-based routing or per-minute usage** — [PR #61502](https://github.com/BerriAI/litellm/pull/61502). A cached response was being counted as the deployment actually serving it, adding ~zero-latency samples and inflating RPM/TPM usage. This is a correctness fix that *improves routing quality* (avoids false load signals on accurate deployments). **No concrete numbers** were included in the PR text.
- **`/mcp` session memory growth (regression, open)** — [Issue #60553](https://github.com/BerriAI/litellm/issues/60553). Every open MCP session deep-copies all MCP server configs until close/idle-out (30 min, up to 100 sessions per caller). Memory scales with `connected_clients × server_configs`. No fix PR linked yet.

## 5. Stability & Regressions

Ranked by severity:

**High (security / correctness / availability):**

- **`p1` Anthropic OAuth token leak** — [Issue #42172](https://github.com/BerriAI/litellm/issues/42172). `anthropic/<model>` pointed at a third-party `api_base` receives the **client's Claude subscription OAuth token** instead of the deployment's configured `api_key`, **regardless of `forward_llm_provider_auth_headers` setting**. Live 11-comment discussion; no fix PR shown. Treat as a credential-isolation defect.
- **`p1` Presidio streaming PII restoration failure** — [Issue #49638](https://github.com/BerriAI/litellm/issues/49638). With `stream=true`, pre-call masking degrades to **unnumbered tokens**, so `output_parse_pii` can never restore originals. Non-streaming works; streaming silently loses fidelity. Guardrail-dependent apps affected.
- **`p1` Hide-secrets guardrail can stall the proxy** — [Issue #58838](https://github.com/BerriAI/litellm/issues/58838). Pre-call Enterprise Hide-secrets scan stalled a request and blocked `/health/liveliness`, triggering **Kubernetes restarts**. Availability impact.
- **`p2` Azure HTTP 500 skips `InternalServerErrorRetries`** — [Issue #54860](https://github.com/BerriAI/litellm/issues/54860). Azure returns `litellm.APIError(500)` while OpenAI returns `InternalServerError`; retry policy selects by exception class, so Azure 500s don't retry as expected.

**Medium (routing / billing / platform):**

- **`p2` OpenRouter 404 cools down deployment globally** — [Issue #61835](https://github.com/BerriAI/litellm/issues/61835). One caller's unsupported-parameter request (e.g. `No endpoints found that support tool use`) cools the deployment down **for every caller**. Blast-radius regression.
- **`p2` Scheduler admits entire priority queue when no deployment is healthy** — [Issue #61470](https://github.com/BerriAI/litellm/issues/61470). Waiting requests released en masse instead of in priority order; thundering-herd risk during outages.
- **`p2` Cooldown re-admits failing deployment at full share, no probe** — [Issue #60981](https://github.com/BerriAI/litellm/issues/60981). Still-failing deployments absorb burst traffic each cycle before recooling.
- **`p2` Bedrock cache-blind billing on disconnect** — [Issue #56850](https://github.com/BerriAI/litellm/issues/56850). Streamed `/v1/messages` via the chat adapter bills a cache-blind estimate on client disconnect — spend accuracy issue.
- **`p2` Vertex AI serves stale access token to expiry** — [Issue #45785](https://github.com/BerriAI/litellm/issues/45785). Intermittent `401 ACCESS_TOKEN_EXPIRED` on a low-frequency cron; token not refreshed pre-expiry.
- **`p2` `max_budget_per_session` not charged on `litellm_metadata` routes** — [Issue #56626](https://github.com/BerriAI/litellm/issues/56626). `/v1/messages`, `/v1/responses`, `/v1/batches` with native `metadata` bypass session budget enforcement.
- **`p2` Editing `max_budget`/`budget_duration` leaves stale `budget_limits` window** — [Issue #38634](https://github.com/BerriAI/litellm/issues/38634). Auth keeps enforcing the **old** limit → spurious 429s after UI or `/key/update` edits.
- **`p2` OpenAI-compatible request-ID slashes → 404 on spend detail** — [Issue #53493](https://github.com/BerriAI/litellm/issues/53493), fix shipped in [PR #53500](https://github.com/BerriAI/litellm/pull/53500) / [#60696](https://github.com/BerriAI/litellm/pull/60696). Logs page now opens provider IDs like `resp/3fef/e14e`.
- **`p2` Prompt compression misidentifies tool_result as user request on `/v1/messages`** — [Issue #61880](https://github.com/BerriAI/litellm/issues/61880). Can drop real context and cut the actual request once an agent makes a tool call.
- **`p2` Per-request fallbacks silently skipped** — [Issue #60103](https://github.com/BerriAI/litellm/issues/60103) (**resolved**, [PR #60104](https://github.com/BerriAI/litellm/pull/60104) / [#62000](https://github.com/BerriAI/litellm/pull/62000)). Provider-prefixed per-request fallback keys (e.g. `openai/gpt-4o` for bare group `gpt-4o`) now match.
- **`p2` Stream fallback ping-pong / lost attempted targets** — [Issue #60105](https://github.com/BerriAI/litellm/issues/60105). Recovery forgets prior attempted hops, looping until `max_fallbacks`.
- **`p2` Anthropic stream ignores `context_window_fallbacks` when `num_retries=0`** — [Issue #60100](https://github.com/BerriAI/litellm/issues/60100) (**closed**).
- **`p2` `enforce_model_rate_limits` hardcodes `num_retries=0`, blocks failover** — [Issue #60098](https://github.com/BerriAI/litellm/issues/60098). Pre-call `RateLimitError(0)` overrides router retries → immediate 429 instead of hitting a healthy sibling.
- **Websearch interception on Bedrock returns empty answer at `max_agentic_loops`** — [Issue #61584](https://github.com/BerriAI/litellm/issues/61584) (**closed**). Was returning `finish_reason: "stop"` with empty content.

**Lower / stale:**

- `user_header_name` end-users never created as customers on shared virtual key ([#41417](https://github.com/BerriAI/litellm/issues/41417); workaround: `user_api_key_cache_ttl: 0`).
- Async input callbacks registered but never dispatched ([#43494](https://github.com/BerriAI/litellm/issues/43494)).
- GigaChat silently ignores `stop` / `response_format={"type":"json_object"}` despite declaring support ([#43606](https://github.com/BerriAI/litellm/issues/43606); stale).
- Per-user cost tracking for Vertex AI SDK ([#32225](https://github.com/BerriAI/litellm/issues/32225), stale).
- `/v1/messages` doesn't surface actually-served model on fallback ([#35246](https://github.com/BerriAI/litellm/issues/35246), stale).
- `ModelNotMappedError` from `litellm/utils.py` ([#59701](https://github.com/BerriAI/litellm/issues/59701), low-signal auto-report).

## 6. What This Means for Application Developers

- **Retry/fallback semantics are subtle and being actively fixed.** Per-request provider-prefixed fallback keys now match bare groups ([#62000](https://github.com/BerriAI/litellm/pull/62000)), but stream fallback recovery ([#60105](https://github.com/BerriAI/litellm/issues/60105)) and `enforce_model_rate_limits` ([#60098](https://github.com/BerriAI/litellm/issues/60098)) still drop fallbacks. If you depend on multi-target fallback, pin a version and test explicitly.
- **If you mix Claude subscription auth with a third-party `api_base`, stop until [#42172](https://github.com/BerriAI/litellm/issues/42172) is resolved.** The forwarding toggle doesn't protect you.
- **Streaming + guardrails is a risky combination today.** Presidio PII restoration ([#49638](https://github.com/BerriAI/litellm/issues/49638)) and the hide-secrets stall ([#58838](https://github.com/BerriAI/litellm/issues/58838)) both bite hardest in streaming/production paths. Test streaming PII round-trips explicitly.
- **Caching + routing.** If you run response caching with latency-based routing, upgrading past [PR #61502](https://github.com/BerriAI/litellm/pull/61502) will make routing signals trustworthy again — cache hits no longer count as real load.
- **Budget & session accounting has gaps.** Session budgets aren't charged on `litellm_metadata` routes ([#56626](https://github.com/BerriAI/litellm/issues/56626)), and editing budgets leaves stale windows ([#38634](https://github.com/BerriAI/litellm/issues/38634)). Verify enforcement after any budget mutation if you multitent or resell.
- **MCP operators:** memory scales with open sessions × server count ([#60553](https://github.com/BerriAI/litellm/issues/60553)) — monitor RSS and idle-timeout aggressively. Expect the `additional_auth` → `auth_profiles` rename ([#52885](https://github.com/BerriAI/litellm/pull/52885)) and empty-roles-by-default ([#60093](https://github.com/BerriAI/litellm/pull/60093)) in the next release; pre-stage config migrations.

---
*Generated for infrastructure engineers. No releases shipped in this window; findings reflect issue/PR activity updated 2026-12-27/28.*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-28

## 1. Today's Highlights

Issue activity is dominated by Unsloth Studio/Desktop serving-path bugs rather than training APIs: the highest-engagement open bug is a KV-cache persistence gap that forces full re-prefill on model reload ([#9037](https://github.com/unslothai/unsloth/issues/9037)), and a wave of RDNA3/RDNA4 ROCm regressions continues to dominate the "open" backlog. On the PR side, no releases landed, but maintainer-led work is visible on Studio latency, quantization-engine validation, and backend pins (sd.cpp, Windows ARM startup hardening). Note the volume shift: 103 issues touched in 24h, overwhelmingly Studio/Desktop and ROCm — not the Python `unsloth` training core.

## 2. Releases & Breaking Changes

**None.** No new releases in the last 24h. Relevant adjacent changes landing via PR (not yet released):

- Studio's `sd.cpp` pin would move to the December 27 build, fixing white Z-Image outputs on Vulkan (Q4_K_M/Q4_0/Q3_K_M) and sharper photo edits — [PR #27591](https://github.com/unslothai/unsloth/pull/27591).
- Studio engine validation: vLLM/SGLang and ExLlamaV3 currently accept checkpoints they cannot load, then fail *after* unloading the active model (see Stability). Fix path only partially landed (issues closed, behavior change implied).

## 3. New Model & Hardware Support

- **Snapdragon NPU (HTP + AdrenoCL)**: A working llama.cpp build on Unsloth Desktop via Qualcomm HTP/AdrenoCL SDKs — issue now **closed**, suggesting a supported path exists — [#21488](https://github.com/unslothai/unsloth/issues/21488).
- **Windows on ARM**: Studio startup made resilient to Smart App Control refusing `cffi`/`cryptography` binaries (e.g. `_cffi_backend.cp313-win_arm64.pyd` on RTX Spark) — [PR #27596](https://github.com/unslothai/unsloth/pull/27596).
- **MiniMax-H3 video**: clip aspect now follows the start image when no explicit size is passed (previously stretched ~2.4×) — [PR #27597](https://github.com/unslothai/unsloth/pull/27597).
- **Qwen-Image-2.1**: GGUF/safetensors device-visibility and Edit/Reference-mode bugs remain **closed but watch-worthy** — [#15735](https://github.com/unslothai/unsloth/issues/15735), [#16375](https://github.com/unslothai/unsloth/issues/16375), [#11637](https://github.com/unslothai/unsloth/issues/11637).
- **AMD mixed-host kernel selection**: cross-entropy now picks block size per-GPU, preventing invalid kernel launches when mixing RDNA (wave32) with CDNA/GCN (wave64, 1024-thread limit) — [PR #23073](https://github.com/unslothai/unsloth/pull/23073).

## 4. Performance & Optimization

- **Qwen4-35B-A3B on RDNA3 (gfx1100)**: −18–22% prompt-processing regression on RX 7900 XT/XTX since `b13121-mix-3cb2ae4`; cliff isolated to a `libllama` × CUDA-pin interaction. No fix PR linked — [#23735](https://github.com/unslothai/unsloth/issues/23735). (Decode on the same class of hardware is separately slow: [#23585](https://github.com/unslothai/unsloth/issues/23585).)
- **Windows multi-GPU GGUF decode**: ~7–9 tok/s instead of ~90–110 because GPUs stay in P8 (210 MHz core / 405 MHz mem) during generation. Reporter flags it may be OS/driver-level, not Unsloth — [#22281](https://github.com/unslothai/unsloth/issues/22281).
- **AMD `--fit-target` tuning**: Qwen4-35B-A3B on RX 7900 GRE measured 54–57 tok/s at default 512 vs ~75 tok/s at 992 — a concrete default-tuning gap — [#24637](https://github.com/unslothai/unsloth/issues/24637).
- **Studio Video page latency**: model pick/load now answers 1.5–4s sooner (~5.5s on first run post-install) — [PR #27598](https://github.com/unslothai/unsloth/pull/27598).
- **Image model downloads**: request to parallelize multi-file downloads (currently serial) — [#21768](https://github.com/unslothai/unsloth/issues/21768).

## 5. Stability & Regressions

Ranked by severity:

1. **Cross-engine checkpoint validation failure (data-loss-adjacent)**: vLLM/SGLang accept an EXL3 checkpoint and ExLlamaV3 accepts bnb-4bit/FP8/compressed-tensors — validation passes, the *currently loaded model is unloaded*, then the load fails. Both closed without a linked fix PR — [#21263](https://github.com/unslothai/unsloth/issues/21263), [#21262](https://github.com/unslothai/unsloth/issues/21262).
2. **Qwen3.8 MTP + `--split-mode tensor` abort**: `llama-server` crashes in `llama_draft_head_is_metal()` (b13683) — closed, but verify against your build — [#26547](https://github.com/unslothai/unsloth/issues/26547).
3. **QLoRA on RDNA4 (gfx1200, RX 9060 XT)**: `HIP error: an illegal memory access` in three fused kernels; plain PyTorch/PEFT has no SDPA kernel for this arch. Open, no fix — [#18403](https://github.com/unslothai/unsloth/issues/18403).
4. **Windows QLoRA system freeze**: full-machine freeze during training on the Desktop app — open — [#27081](https://github.com/unslothai/unsloth/issues/27081).
5. **Studio + vLLM multi-turn tool calling**: intermittent `Error communicating with custom/vllm` under agentic loops — open — [#27193](https://github.com/unslothai/unsloth/issues/27193).
6. **Tool-call router correctness**: JSON Schema branch mis-selection with nested `anyOf` + `additionalProperties` (reproduced via GitHub Copilot in VS Code across Qwen, Muse Glimmer, NemoChonk) — closed — [#27194](https://github.com/unslothai/unsloth/issues/27194).
7. **Long-chat KV persistence**: slot KV saved only on idle auto-unload, so a model reload redoes full prefill — highest-comment open bug; no fix PR — [#9037](https://github.com/unslothai/unsloth/issues/9037).
8. **Vision GGUF reload**: `mmproj` in a sibling vendor folder is not found after unload → `400 invalid_value`; fix PR open — [#25243](https://github.com/unslothai/unsloth/pull/25243).
9. **AMD iGPU misdetection**: Desktop advertises Strata on gfx90c with no matching build, then "no GPU to assign"; installer no longer clobbers CUDA torch when only an iGPU is AMD — [PR #23483](https://github.com/unslothai/unsloth/pull/23483), [PR #20464](https://github.com/unslothai/unsloth/pull/20464).
10. **Image-model bnb-4bit load failure** (`quant_state is required`) on RTX 5070 Blackwell — open — [#24790](https://github.com/unslothai/unsloth/issues/24790).

Consistency check: the closed vLLM/SGLang and ExLlamaV3 issues have no linked fix PR in today's data, so treat those "closed" states as unverified until you can test against a specific build.

## 6. What This Means for Application Developers

- **Pin your builds and record them.** The RDNA3 prompt-processing regression is scoped to a specific `b13121-mix-3cb2ae4` lineage, and the MTP/`--split-mode tensor` abort to `b13683-mix-ca6b126`. If you serve Qwen4-class models on ROCm, benchmark prompt processing before upgrading and keep the prior binary.
- **Treat Studio's engine picker as unvalidated for non-native quant formats.** If you drive `POST /api/inference/load` directly, pre-check the checkpoint's `quantization_config.quant_method` yourself — a failed load can leave you with *no* model resident.
- **Long-context agent loops on Studio still pay full prefill after any model reload.** Until [#9037](https://github.com/unslothai/unsloth/issues/9037) lands, budget for p95 latency spikes whenever the engine auto-loads/unloads.
- **Tool-calling reliability is improving but not yet trustworthy for complex schemas.** The nested-`anyOf` mis-selection ([#27194](https://github.com/unslothai/unsloth/issues/27194)) affected real harnesses; validate schema shapes before relying on Studio routing in production agents.
- **Good news for local/Mac chat-only installs**: the Video page now works on Chat-only installs via GGUF models, with cloud offload as an option — useful if you run Studio on laptops — [PR #25905](https://github.com/unslothai/unsloth/pull/25905).
- **Windows desktop deployments** should pick up the Smart App Control startup fix before shipping to fleets on Windows 11 / ARM — [PR #27596](https://github.com/unslothai/unsloth/pull/27596).

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*