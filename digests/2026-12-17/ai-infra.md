# AI Infrastructure Digest 2026-12-17

> Generated: 2026-12-17 01:45 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Digest
**Date: 2026-12-17 | Projects: vLLM, SGLang, llama.cpp, Ollama, LiteLLM, Unsloth**

---

## 1. Ecosystem Overview

The AI infrastructure landscape on 2026-12-17 shows a mature ecosystem bifurcating along clear operational boundaries: serving engines (vLLM, SGLang) are converging on **KV cache lifecycle correctness, PD disaggregation, and frontend/engine decoupling**, while local runtimes (llama.cpp, Ollama) are absorbing the same pressures at consumer scale via MoE cache overhauls and quantized KV. Gateways (LiteLLM) are fighting provider-translation fidelity and spend-accounting correctness rather than raw throughput, and the fine-tuning layer (Unsloth) is stabilizing ROCm parity issues while removing QLoRA precision penalties. No project shipped a breaking change today, but four of six have open RFCs (`--quantization-config.lm_head`, PD wire-format versioning, `--moe-cache-fit`, XGrammar draft tokens) that will rewrite integration surfaces in the next release cycle. Notably, **none of today's high-severity stability issues are in tensor kernels** — they cluster in KV offload, connector lifecycle, tool-call parsing, and provider translation, signaling the ecosystem's complexity has migrated above the kernel layer.

---

## 2. Activity Comparison

| Project | Issues (active/prominent) | PRs (in-flight / merged) | Release status (24h) | Dominant activity theme |
|---|---|---|---|---|
| **vLLM** | High — ViT CUDA Graph RFC, Rust frontend parity, KV offload lifecycle RFC, NixlPushMode, Mooncake HoL, Sparse-MLA/A100 gap | Multiple: KV lifecycle, Mistral loader, logprob bytes, Mooncake async dispatch | **None** (note: `lm_head` config flag spelling shifting) | KV/transfer lifecycle reliability + Rust frontend parity |
| **SGLang** | High — PD KV reuse regression (#58834), linker prefetch eviction (#56396), tool-call drops (#58652), CI flaky tracker at 486 comments | Heavy: gfx950 FP8 MoE, MLU spec-decode (4 PRs), GDN prefill CUDA graph, DFlash accept fold | **None** | PD disaggregation + Cambricon MLU parity |
| **llama.cpp** | Very high — CUDA MTP IMA (#33673), SYCL BF16 non-determinism, Vulkan deep-context collapse, MoE cache hit-rate collapse | Very heavy: `--moe-cache-fit`, `MADV_POPULATE_READ`, Vulkan epilogue fusion, KV pause/recompute, cross-slot reuse | **v1.2.0 + b13385–b13398 point releases** | MoE cache + Vulkan/OpenCL kernel work |
| **Ollama** | High — GPF/NULL-deref on Qwen4-A3B `--fit` (#20601), MLX speculation panic, MLX KV quant ignored, gemma4 schema/keyword drop | Several in-flight: llama.cpp bump b13269→b13396, `--fit` memory scaling, Anthropic token accounting, OpenAPI docs | **None** (llama.cpp bump queued) | MLX runner correctness + `--fit` reliability |
| **LiteLLM** | Very high — Prisma reconnect failure (#26886, 19c/12👍), spend/budget gaps (4 threads), provider translation fidelity (5 threads) | Many fix PRs: batch billing, global reset, Gemini first-event retry, guardrail event-loop offload, 3D-gen API | **3 releases: v1.115.0-rc.1, v1.114.0, LTS v1.108.32** | Spend/budget correctness + stream reliability |
| **Unsloth** | Moderate — Studio backend hangs, RDNA3 prefill regression (−18–22%), WebKit crash loop | Moderate: NVFP4 QLoRA parity, dense GGUF export, Mistral Nemo loader, GRPO PrefixGrouper default | **None** | AMD RDNA3 regressions + QLoRA path fixes |

**Reading the table:** LiteLLM is the only project that shipped releases today (three lines, including LTS) and the only one whose issue volume rivals its PR volume. llama.cpp carries the most merges and the most serious open regressions simultaneously — a classic high-velocity/some-tech-debt signature.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---|---|---|---|---|---|---|
| **DeepSeek-V4.x / DSA / Sparse-MLA** | ⚠️ Gaps on A100/SM80 (#66960); ROCm gfx942 PR in flight | ✅ DSA on MLU (#58748); gfx950 FP4 scorer | — | — | — | — |
| **GLM-5.3 / Qwen3.8** | — | ✅ MI355X trackers (#49324/#49327) | — | — | — | — |
| **Qwen4-35B-A3B / MoE** | — | ✅ MoE finalize fast path (#55496) | ✅ DFlash2 fix, MoE cache v1.2.0 | ⚠️ Crash reports on `--fit` | — | ✅ PrefixGrouper default for 16-bit |
| **Kimi K3.1** | — | ✅ NPU DCP on Ascend (#51689) | — | — | — | — |
| **Nemotron 3.5 ASR / Decision 8B** | ✅ Feature request (#47455) | — | ✅ BF16 in v1.2.0 | — | — | — |
| **Cohere Transcribe 2.0 / clef-2** | — | — | ✅ v1.2.0 | ✅ clef-2 cloud request | — | — |
| **Gemma4** | — | ⚠️ input_embeds crash (closed) | — | ⚠️ tool-schema drops (#20580) | — | — |
| **Mistral Nemo Instruct 2407** | ✅ Loader fix (#75096) | — | — | — | — | ✅ Metadata fix (#24064) |
| **3D generation (Seed3D, Hyper3D, Hitem3D)** | — | — | — | — | ✅ `/v1/3d/generations` (#57089) | — |

**Who's ahead:**
- **SGLang leads on hardware breadth** — its Cambricon MLU parity push (spec-decode, DSA, native sampling across #56749/#57984/#58748) and Ascend NPU work (#51689) are unmatched in this cohort.
- **llama.cpp leads on raw model volume** — v1.2.0 alone added four model families and renamed Kolibri→Bienenelfe, with Metal/Vulkan/RPC backends extended in parallel.
- **vLLM is behind on DeepSeek/GLM DSA** for the large installed base of A100s, and its Nemotron 3.5 ASR support is still only a feature request.
- **LiteLLM is the only project extending the *modality* frontier** with 3D generation — a gateway-layer differentiator, not a serving-engine race.

---

## 4. Performance Frontier

Optimization effort today concentrates in five zones, with striking asymmetry across projects:

| Zone | Most active project | Representative work |
|---|---|---|
| **KV cache lifecycle & offload** | **vLLM** | KV offload RFC #74139 (unified contract + conformance suite); Mooncake HoL fix #70461; session-aware cache RFCs #52113/#53421 |
| **PD disaggregation** | **SGLang** | Deferred decode KV allocation RFC; versioned wire format #53698; per-backend transport #46455 |
| **MoE cache & expert offload** | **llama.cpp** | v1.2.0 in-graph expert lookup + pipelined DIO + prefill scratch reuse; `--moe-cache-fit` #34318; but hitting a hit-rate collapse regression (#31421) |
| **Quantization (K/V, weights)** | **vLLM + llama.cpp** | GPU-side normalize rollout (~40 archs, #72871); CUDA fused KV dequant in FA MMA (#31802); IQ1/IQ2 integer-dot matmul; MLX *not* honoring KV quant (Ollama #19857) |
| **Kernel-level / graph capture** | **SGLang + llama.cpp** | GDN prefill CUDA graph (#51815), DFlash greedy accept fold (#57673), Vulkan runtime epilogue fusion, gfx950 FP8 MoE gate-up GEMM (#58902) |
| **Distributed / multi-node** | **vLLM** | NixlPushMode, Mooncake, 100k-token decode starvation (#62574), stateless sidecar via `GrpcLlm` (#71356) |

**Three observations:**
1. **vLLM's optimization effort has moved off kernels.** The RFC #74139 explicitly notes most recent regressions originate in connector lifecycle handling, not tensor kernels — a notable shift for a project historically kernel-centric.
2. **SGLang is running two optimization tracks at once** — cutting-edge NVIDIA (gfx950, GDN) and emerging accelerator parity (MLU, NPU) — and both are shipping.
3. **llama.cpp is simultaneously merging MoE optimizations and regressing on them** — the v1.2.0 MoE cache overhaul lands alongside hit-rate collapse (#31421) and RDNA3 long-prefill regressions of ~18–22% (#23735), suggesting the new code path isn't yet stable on all hardware.

---

## 5. Layer Positioning

The six projects occupy four distinct layers, with overlap only at the edges:

```
┌──────────────────────────────────────────────────────────────┐
│  TRAINING / FINE-TUNING                                      │
│  └─ Unsloth   (LoRA/QLoRA, GRPO, GGUF export, Studio UX)     │
├──────────────────────────────────────────────────────────────┤
│  GATEWAY / ROUTING                                           │
│  └─ LiteLLM   (provider abstraction, spend, guardrails, RBAC)│
├──────────────────────────────────────────────────────────────┤
│  SERVING ENGINES                                             │
│  ├─ vLLM      (datacenter, multi-node, PD, KV connectors)   │
│  └─ SGLang    (datacenter + emerging accelerators, PD)       │
├──────────────────────────────────────────────────────────────┤
│  LOCAL RUNTIMES / EDGE                                       │
│  ├─ llama.cpp (ggml backends: CUDA/Vulkan/Metal/SYCL/RPC)    │
│  └─ Ollama    (consumer UX + gateway-shaped API + MLX runner)│
└──────────────────────────────────────────────────────────────┘
```

| Project | Primary layer | Differentiating concern | Nearest neighbor / overlap |
|---|---|---|---|
| **vLLM** | Datacenter serving engine | Multi-node KV transfer, PagedAttention, Rust frontend | Overlaps SGLang on PD; overlaps llama.cpp on quantized KV |
| **SGLang** | Serving engine (accelerator-agnostic) | PD disaggregation, radix cache, non-NVIDIA backends | Competes with vLLM on the same tier |
| **llama.cpp** | Local runtime / library | ggml backend breadth, MoE offload, quantization format ownership | Feeds Ollama as upstream; competes with vLLM/Ollama at the edge |
| **Ollama** | Consumer runtime + gateway-shaped API | MLX runner, OpenAI/Anthropic compat, `--fit` | Consumes llama.cpp; partially overlaps LiteLLM's surface |
| **LiteLLM** | Gateway / proxy | Provider translation, budgeting, guardrails | Sits *above* vLLM, SGLang, Ollama as a unified API |
| **Unsloth** | Training / fine-tuning | QLoRA speed, GGUF export, Studio agent UX | Produces artifacts consumed by llama.cpp, vLLM, Ollama |

**Strategic read:** Ollama is quietly *converging* on LiteLLM's layer (OpenAI/Anthropic-compatible endpoints, tool-call handling, OpenAPI docs in flight), and llama.cpp's agent-core refactor (#34837) suggests it's positioning as an *agent runtime*, not just an inference binary. Both are vertical-extension plays against the gateway/runtime boundary.

---

## 6. Trend Signals

**Trend 1 — Reliability has moved above the kernel.**
The top issues across vLLM (KV offload lifecycle), SGLang (tool-call parsing, PD KV reuse), Ollama (tool-call drops, schema rendering), and LiteLLM (provider translation, spend accounting) are **semantic and lifecycle bugs**, not math/kernel bugs. For infrastructure decision-makers: your incident budget should shift from GPU/kernel teams toward integration and state-machine testing.

**Trend 2 — KV cache is the new battleground — in three different senses.**
vLLM treats it as a *distributed resource lifecycle* problem; llama.cpp treats it as a *hit-rate/offload scheduling* problem; Ollama treats it as a *quantization parity* problem (MLX ignores `OLLAMA_KV_CACHE_TYPE`). The unifier: **session-aware, cache-reuse-aware APIs** (vLLM #52113/#53421, llama.cpp cross-slot reuse #32358) are becoming first-class. Application developers orchestrating agents should expect explicit cache-hint APIs within one to two release cycles.

**Trend 3 — PD disaggregation is being standardized on the wire.**
SGLang's versioned wire format (#53698) and per-backend transport abstraction (#46455) will make mixed-version PD deployments a version-negotiation problem, not a compatibility gamble. Operators running prefill/decode on separate ranks should plan upgrade windows now.

**Trend 4 — Speculative decoding is spreading off NVIDIA, but remains the sharpest edge.**
SGLang is bringing EAGLE/EAGLE3/STANDALONE/native MTP to Cambricon MLU (#56749); llama.cpp still has an open CUDA MTP IMA (#33673) and multi-GPU MTP prefill regression. **Signal:** spec-decode support is now a competitive checkbox across vendors, but production quality varies sharply by backend — validate per model/hardware combination.

**Trend 5 — Gateway translation fidelity is a silent correctness risk.**
LiteLLM's cluster of provider-translation bugs (`strict`, `const`, `parallel_tool_calls`, namespace tools, developer role silently dropped) and Ollama's gemma4 schema-keyword drops share a root cause: **fields that disappear between OpenAI-shaped clients and non-OpenAI backends without error**. For anyone shipping schema-constrained agents, this is the highest-leverage thing to test client-side.

**Trend 6 — Memory-constrained and consumer deployments are getting first-class treatment.**
llama.cpp's `MADV_POPULATE_READ` (3× load speedup on a 24 GB box), KV-full pause/recompute (~2× throughput, #33562), and Ollama's `--fit` scaling (#20116) all target the same pain: *small GPU / cold-start / long-running agent server*. This is the cohort's clearest product investment.

### What agent/application developers should watch

| Signal | Action |
|---|---|
| Agent cache-hint APIs maturing (vLLM #52113/#53421, llama.cpp #32358) | Architect agents to declare shared system/tool prefixes explicitly — defer hardcoding until these land |
| PD wire-format versioning (SGLang #53698) + vLLM stateless sidecar `GrpcLlm` | Plan for frontend/engine independently scalable deployment topology |
| Tool-call parsing bugs (SGLang #58652, Ollama #20578/#20580) | Never trust 200 OK as "tool was called" — parse, validate, and fail closed |
| LiteLLM provider-translation drops (#51230, #41913, #29854) | Keep schema-enforced tools on OpenAI-compatible endpoints until fixes land; do not assume `strict: true` survives |
| Ollama `reasoning_effort` and streaming-truncation issues (#20598, #20566) | Use `low`/`medium`/`high` only; treat missing finish reasons as errors and re-request |
| llama.cpp v1.2.0 MoE cache + `--moe-cache-fit` | Stop hand-tuning expert offload; benchmark before/after upgrade — but pin container tags given concurrent MTP/RDNA3 regressions |
| SGLang spec-decode on MLU / vLLM DSA gap on A100 | If evaluating non-NVIDIA accelerators or serving DeepSeek/GLM on Ampere, today's digests essentially define your roadmap |
| Unsloth NVFP4 QLoRA parity (#24042) + dense GGUF export (#24070) | Blackwell fine-tuning paths are cleaner; GGUF+LoRA export pipelines previously silently failing now work |

**Bottom line for decision-makers:** the ecosystem's center of gravity in December 2026 is **integration correctness and lifecycle management**, not raw kernel throughput. The projects that win the next 6–12 months will be the ones that eliminate silent data loss (gateway translation, tool-call parsing) and cache/state predictability (KV lifecycle, MoE hit-rate, PD reuse), not the ones with the fastest GEMM. Budget your teams accordingly.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-17

## 1. Today's Highlights

No new releases in the last 24h, but activity is heavy across KV offload lifecycle work, Rust frontend parity, and multimodal GPU-side preprocessing. Two long-running RFCs hit milestone comment counts — ViT full CUDA Graph support (#38175) and Rust frontend feature parity (#44280) — signaling that both tracks are converging on production readiness. Meanwhile, several reliability threads (NixlPushMode, KV offload lifecycle, Mooncake HoL blocking) point to the KV/transfer layer, not kernels, as the current source of operational pain.

## 2. Releases & Breaking Changes

None today. Note one forward-looking config change under discussion: lm_head quantization is shifting from a proposed `--lm-head-config` flag to `--quantization-config.lm_head` / `draft_lm_head` ([#68711](https://github.com/vllm-project/vllm/issues/68711), updated Dec 16). Integrators tracking that flag should align to the new spelling now.

## 3. New Model & Hardware Support

- **NVIDIA Nemotron 3.5 ASR Streaming** (`nemotron-3.5-asr-streaming-0.6b`, 600M params, multilingual, OpenMDW-1.1) — feature request open ([#47455](https://github.com/vllm-project/vllm/issues/47455)).
- **`mm_device_do_normalize` rollout tracker** — GPU-side image normalize is now default across ~40 architectures ([#72871](https://github.com/vllm-project/vllm/issues/72871)). A follow-on RFC proposes moving resize + patchify to GPU too ([#71462](https://github.com/vllm-project/vllm/issues/71462)).
- **Sparse-MLA (DSA) on SM80/A100** — still no selectable backend after the Triton fallback removal; DSA models hard-fail at engine init on Ampere ([#66960](https://github.com/vllm-project/vllm/issues/66960)). Relevant if you serve DeepSeek-V3.2 / GLM-5.x class models on A100.
- **DeepSeek-V4.1-Flash on ROCm** — gfx950/MI355X optimization tracker active ([#66587](https://github.com/vllm-project/vllm/issues/66587)); gfx942 wide-tile routed MoE PR in flight for large prefills ([#71704](https://github.com/vllm-project/vllm/pull/71704), opt-in via `VLLM_DSV41_GFX942_PREFILL_WS`).

## 4. Performance & Optimization

- **Qwen3-VL multimodal transport**: image processors currently duplicate all images into 2 identical frames for Conv3d patch-embedding compatibility. PR #73118 sends a single frame instead — halves per-image transport from 12.53 MB to 6.27 MB at 1920×1080 ([#73118](https://github.com/vllm-project/vllm/pull/73118)).
- **Suffix speculative decoding**: early-exit suffix scan with grid bounded to batch, targeting the `_suffix_local_scan_kernel` overhead ([#72115](https://github.com/vllm-project/vllm/pull/72115)).
- **Triton top-k sampling**: `_topk_topp_kernel` currently falls back to full-vocab search for 6–10% of rows at k=... due to a Gaussian pivot fit over only the first 8192 logits ([#61998](https://github.com/vllm-project/vllm/issues/61998)).
- **CUDA graph capture sizing**: discussion on when larger capture sizes pay off — Qwen-3.8-Flash-Next on B300 defaults to 1024 tokens, leaving prefill/mixed steps eager and exposed to GDN host overhead ([#62556](https://github.com/vllm-project/vllm/issues/62556)).
- **Long-prefill decode starvation**: a 100k-token ingest on 2× GB10 still starves concurrent short requests despite prefill/decode interleaving; a 4×98k prefill hits an OOM boundary ([#62574](https://github.com/vllm-project/vllm/issues/62574)).
- **NVlink-less triton_scaled_mm tuning PR closed** (up to 1.6× H800, 2.0× L20 claimed) — closed without merge, so NVIDIA tile-config tuning remains an open opportunity ([#45126](https://github.com/vllm-project/vllm/pull/45126)).

## 5. Stability & Regressions

Ranked by severity:

1. **TP=2 deadlock on dual AMD R9700 (gfx1201/RDNA4)** — GPUs spin at 100%, inference fully blocked. Reported since Apr, still open, reproduced on ROCm 7.2.1 ([#40980](https://github.com/vllm-project/vllm/issues/40980)). High impact; no fix PR visible.
2. **Sparse-MLA/DSA hard-fail at engine init on SM80** — no fallback backend available ([#66960](https://github.com/vllm-project/vllm/issues/66960)).
3. **Mooncake KV connector head-of-line blocking** — fixed by dispatching pull requests to per-request async tasks instead of a fixed 20-coroutine pool ([#70461](https://github.com/vllm-project/vllm/pull/70461)). Also: control-client poller wakeup fix ([#74832](https://github.com/vllm-project/vllm/pull/74832)) and 0-layer PP stage layer-range fix ([#72111](https://github.com/vllm-project/vllm/pull/72111), closed).
4. **KV offload lifecycle regressions** — RFC #74139 proposes a unified lifecycle contract + conformance suite, noting most recent regressions originate in connector lifecycle handling, not tensor kernels ([#74139](https://github.com/vllm-project/vllm/issues/74139)).
5. **DeepSeek-V4 Flash on RTX PRO 6000 (Blackwell)** — load failure still open ([#40821](https://github.com/vllm-project/vllm/issues/40821)); garbled-output report closed ([#43416](https://github.com/vllm-project/vllm/issues/43416)).
6. **Python frontend logprob bytes bug** — repaired token strings encoded incorrectly when tokens split a character; Rust and gpt-oss paths already fixed, this PR brings parity ([#75102](https://github.com/vllm-project/vllm/pull/75102)).
7. **Mistral weight loader** — `runai_streamer` can select both native Mistral and HF shards, feeding incompatible layouts; fix prefers consolidated weights ([#75096](https://github.com/vllm-project/vllm/pull/75096)).

## 6. What This Means for Application Developers

- **Agents and multi-turn apps**: the KV hint/session-aware cache RFCs ([#52113](https://github.com/vllm-project/vllm/issues/52113), [#53421](https://github.com/vllm-project/vllm/issues/53421)) are maturing toward a first-class API for declaring future cache reuse and release. If you orchestrate agents, this is the surface to watch — it can eliminate repeated prefill of shared system/tool prefixes.
- **Gateway deployments**: `GrpcLlm` (`--remote-generation-url`) is being completed for stateless sidecar / loopback serving ([#71356](https://github.com/vllm-project/vllm/issues/71356)). Combined with Rust frontend parity ([#44280](https://github.com/vllm-project/vllm/issues/44280)), the frontend tier is becoming independently scalable from the engine.
- **Hot reconfiguration**: RFC #73184 proposes hot reload / planned warm restart, targeting the multi-minute restart cost for large models (weight load, KV profiling, compile, graph capture) ([#73184](https://github.com/vllm-project/vllm/issues/73184)). Meaningful for anyone currently scheduling maintenance windows.
- **Config reproducibility**: `--dump-config` to a loadable YAML is proposed, capturing both explicit and auto-filled values ([#70265](https://github.com/vllm-project/vllm/issues/70265)) — useful for pinning known-good serving configs.
- **Practical cautions**: if you run DeepSeek V4.x or GLM-5.x DSA models on A100, plan around the backend gap. If you run multi-node KV transfer, expect lifecycle-related instability and pin connector versions deliberately until the conformance suite lands.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-17

## 1. Today's Highlights

SGLang's ecosystem expansion continues on multiple fronts: Cambricon MLU is closing the gap toward full backend parity with emerging support for speculative decoding, native sampling, and DeepSeek sparse attention, while several performance PRs target gfx950 (MI355X) decode paths for GLM-5.3 and DSA. On the serving side, PD disaggregation remains the most active architectural theme, with new RFCs on deferred decode KV allocation and per-backend transports, alongside a cluster of correctness fixes for KV cache reuse and linker prefetch behavior. CI health remains a recurring concern, with the flaky-test tracker (#42752) now at 486 comments.

## 2. Releases & Breaking Changes

No new releases in the last 24 hours.

Two open RFCs may have future configuration impact:
- **[PD][RFC] Versioned wire format for the PD control plane** (#53698) — `v0` dual-parse currently active for Mooncake/NIXL/Mori; `v0` removal pending. Operators with mixed-version PD deployments should track this. https://github.com/sgl-project/sglang/issues/53698
- **[PD][RFC] Per-backend transport interface** (#46455) — refactor of Mooncake/NIXL/Mori behind a common `Transport` abstraction. https://github.com/sgl-project/sglang/issues/46455

## 3. New Model & Hardware Support

- **[NPU] Kimi K3.1 decode context parallelism (DCP) on Ascend** — PR #51689 shards Index-K by token across DCP ranks, building on prior MLA/DSA NPU layout work. https://github.com/sgl-project/sglang/pull/51689
- **[MLU] Cambricon speculative decoding** — PR #56749 adds EAGLE, EAGLE3, STANDALONE, and native MTP support for MHA/MLA models on MLU. https://github.com/sgl-project/sglang/pull/56749
- **[MLU] DeepSeek sparse attention** — PR #58748 brings DSA to Cambricon MLU via the memory-pool path. https://github.com/sgl-project/sglang/pull/58748
- **[MLU] Native sampling + speculative verification kernels** — PR #57984, prerequisite for #56749. https://github.com/sgl-project/sglang/pull/57984
- **[AMD] gfx950 FP4 decode scorer and top-k selector for DSA** — PR #57955. https://github.com/sgl-project/sglang/pull/57955
- **[Cambricon MLU] Backend roadmap** — tracking issue #45615 for full MLU backend support. https://github.com/sgl-project/sglang/issues/45615
- **[AMD] GLM-5.3-Flash / Qwen3.8-27B MI355X optimization trackers** — now covering MXFP4 weights with FP8 KV cache (#49324, #49327). https://github.com/sgl-project/sglang/issues/49324

## 4. Performance & Optimization

- **[AMD] gfx950 GLM-5.3 FP8 MoE gate-up GEMM and EAGLE verify argmax** — PR #58902 targets the AITER CK gate-up GEMM (12–18 µs/layer per 64-expert batch multiple) and a rejection-heavy EAGLE verify chain. https://github.com/sgl-project/sglang/pull/58902
- **[NVIDIA] GDN prefill CUDA graph via Triton** — PR #51815 makes `gdn_prefill_graph.py` prefer Triton so SM90 GDN extend can stay inside a breakable prefill graph instead of falling back to FlashInfer per layer. https://github.com/sgl-project/sglang/pull/51815
- **[NVIDIA] GDN verify fusion for speculative steps** — PR #55489 consolidates Triton causal-conv, ReplaySSM commit, PLE verify conv, and QKV copies into fewer kernels for Qwen4-35B-A3B / ReplaySSM NEXTN. https://github.com/sgl-project/sglang/pull/55489
- **[NVIDIA] Qwen4 MoE finalize + tiny-GEMM router fast path** — PR #55496 unlocks FlashInfer TRT-LLM deferred finalize and `moe_finalize_gate_add` for Qwen4. https://github.com/sgl-project/sglang/pull/55496
- **[NVIDIA] DFlash greedy accept in target verify graph** — PR #57673 folds accept + KDA/ReplaySSM state commit into the verify graph (supersedes #54666). https://github.com/sgl-project/sglang/pull/57673
- **CP interleave row copy reuse for ragged gathers** — PR #49232 replaces a permutation+indexed copy (6 kernels in the measured case) with a direct all-gather layout. https://github.com/sgl-project/sglang/pull/49232
- **Multi-Item Scoring breakable prefill CUDA graph** — PR #50616 re-enables `Backend.BREAKABLE` for `/v1/score` small-batch/high-concurrency workloads. https://github.com/sgl-project/sglang/pull/50616

## 5. Stability & Regressions

Ranked by severity:

1. **PD decode KV reuse regression after sliding-window hole** (#58834) — when a shared prefix ends inside a cached sliding window, PD decode stops reusing full-attention KV and prefill must resend shared KV. Correctness-adjacent, throughput impact under PD. https://github.com/sgl-project/sglang/issues/58834
2. **Linker prefetch evicts read-back KV before scheduling** (#56396) — with `load_mode="prefetch"`, L3 read-back pages are evicted before the queued request is scheduled; the loss exceeds the device pool ratio. https://github.com/sgl-project/sglang/issues/56396
3. **Tool-call parsing silently drops calls** (#58652) — `Qwen25Detector` and `TrinityDetector` return `("", [])` in non-streaming when `\n` precedes `</tool_call>`; streaming additionally strips `</tool_call>` from plain assistant text. High-impact for agent applications. https://github.com/sgl-project/sglang/issues/58652
4. **AMD RDNA hisparse KV kernel assumes wave64** (#58514) — on RDNA (wave32), two tokens are handed the same device-buffer slot. Correctness bug on gfx11-class hardware. https://github.com/sgl-project/sglang/issues/58514
5. **AMD deterministic inference fails at startup on RDNA** (#48968) — batch-invariant matmul Triton config requests 99 KB LDS vs. 64 KB available on Strix Halo. https://github.com/sgl-project/sglang/issues/48968
6. **Missing retraction/eviction counters in `/metrics` until first event** (#58599) — observability gap for autoscalers and dashboards that scrape counters to detect KV pressure. https://github.com/sgl-project/sglang/issues/58599
7. **Gemma4 `input_embeds` crash** (#44895, closed/inactive) — target prefill raised `input_ids/inputs_embeds` exclusivity error. https://github.com/sgl-project/sglang/issues/44895

CI: flaky-test tracker #42752 and coredump tracker #26340 remain open and highly active; scheduled CI shows 5 flaky, 0 broken as of the latest auto-update (#17050).

## 6. What This Means for Application Developers

- **Agent/structured-output users should pin carefully and watch #58652.** Tool-call detectors silently dropping calls in non-streaming mode is a production risk for function-calling agents; verify your Qwen2.5/Trinity tool-call paths against the latest `main`.
- **PD disaggregation operators**: two RFCs (#53698, #46455) are reshaping the control-plane and transport layer; expect version negotiation (`hv1`/`tv1`) to become mandatory in a future release. Plan upgrades for decode/prefill rank skew.
- **KV cache observability**: if you rely on `/metrics` for retraction/eviction-based autoscaling, note #58599 — counters do not appear until the first event, so cold-start scrapes can miss pressure signals.
- **Speculative decoding on non-NVIDIA hardware is arriving**: MLU speculative support (#56749, #57984) and the adaptive speculation roadmap (#23705) indicate the feature is being generalized beyond CUDA. If you're evaluating MI355X, the GLM-5.3 and Qwen3.8 trackers (#49324, #49327) list the exact PR stack required.
- **Structured outputs**: RFC #57870 (XGrammar draft tokens / GaaD) proposes grammar-driven draft tokens — worth tracking if your workloads are heavily JSON-schema-constrained and speculation acceptance is low.

---
*Generated from GitHub activity on sgl-project/sglang for 2026-12-17. Comment counts for PRs were unavailable in the source data; items are ordered by issue engagement and PR scope.*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-17

## 1. Today's Highlights

The v1.2.0 release landed with a substantial MoE cache overhaul (in-graph expert lookup, pipelined direct I/O, prefill scratch reuse during decode) plus new model support for clef-2, Cohere Transcribe 2.0, Nemotron 3.5 Decision 8B, and Spark 2.5 drafts. Backend work was heavily Vulkan-focused: runtime epilogue fusion via Shaderc codegen, the Intel `xe_fa` prefill kernel extended to quantized K/V, and IQ1/IQ2 quants routed through integer-dot matmul. On the stability side, a string of backend-specific regressions remain open, most notably a CUDA illegal-memory-access in the MTP draft path and a Vulkan prefill regression on V100-class and Intel Arc hardware.

## 2. Releases & Breaking Changes

- **v1.2.0** ([release](https://github.com/ggml-org/llama.cpp/releases)) — Adds clef-2, Cohere Transcribe 2.0, NVIDIA Nemotron 3.5 Decision 8B BF16, DSpark drafts for Spark 2.5. Renames **Kolibri → Bienenelfe** (check your model/script references). Extends the MoE cache with in-graph expert lookup, pipelined direct I/O, and prefill scratch reuse during decode.
- **b13398–b13385** — Point releases: CUDA one-column `MUL_MAT_ID` mat-vec store fix, OpenCL `group_norm_mul_add` and Adreno A7x flash-attention fixes, Vulkan epilogue fusion, quantized K/V prefill on `xe_fa`, IQ1/IQ2 integer-dot matmul, and a server fix skipping the enc-dec GGUF probe when the model path is empty (`-hf` mode).
- **`--moe-cache-fit`** ([PR #34318](https://github.com/ggml-org/llama.cpp/pull/34318), open) — New flag auto-selects MoE cache arguments (CPU experts, `--moe-cache-mib`, batch/ubatch, thread counts) instead of hand-tuning.
- No API-breaking changes to the server or C API in this window.

## 3. New Model & Hardware Support

- **Models**: clef-2, Cohere Transcribe 2.0, NVIDIA Nemotron 3.5 Decision 8B (BF16), Spark 2.5 drafts (DSpark), Qwen4-35B-A3B DFlash2 conversion fix ([PR #33695](https://github.com/ggml-org/llama.cpp/pull/33695)).
- **PPU backend** ([PR #34899](https://github.com/ggml-org/llama.cpp/pull/34899), open) — New ggml backend reusing CUDA code paths for PPU devices.
- **Vulkan**: runtime-generated epilogue fusion ([b13393](https://github.com/ggml-org/llama.cpp/commit/b13393)); IQ1/IQ2 integer-dot matmul path ([b13391](https://github.com/ggml-org/llama.cpp/commit/b13391)); `xe_fa` prefill kernel for quantized K/V ([b13392](https://github.com/ggml-org/llama.cpp/commit/b13392)).
- **ARM Mali**: cooperative-matrix and MMQ tuning for Mali-G715, enabling INT8 dot-product ([PR #34771](https://github.com/ggml-org/llama.cpp/pull/34771), open).
- **OpenCL/Adreno**: X2E-only defaults extended to Adreno A8X ([PR #34528](https://github.com/ggml-org/llama.cpp/pull/34528)); fused `group_norm_mul_add` and Adreno A7x flash attention fixes ([b13396](https://github.com/ggml-org/llama.cpp/commit/b13396), [b13397](https://github.com/ggml-org/llama.cpp/commit/b13397)).
- **RPC**: concurrent split-weight upload to RPC endpoints — meaningful startup speedup for multi-node Spark configs ([PR #34444](https://github.com/ggml-org/llama.cpp/pull/34444), open).

## 4. Performance & Optimization

- **MoE cache v1.2.0** — In-graph expert lookup + pipelined direct I/O + prefill scratch reuse during decode. Combined effect is reduced decode-time memory traffic and fewer host round-trips for expert weights.
- **Model load on memory-constrained hosts** — `MADV_POPULATE_READ` on Linux cuts Qwen4-35B-A3B Q8 load from ~10 min to ~3 min on a 24 GB RAM box (3x) when weights spill past RAM ([PR #34869](https://github.com/ggml-org/llama.cpp/pull/34869), open).
- **Draft context buffer sharing** — MTP/DFlash/Eagle3/draft-model graphs now allocate in the target context's compute buffers, saving a full buffer allocation ([PR #34202](https://github.com/ggml-org/llama.cpp/pull/34202), merged).
- **CUDA fused KV dequant in flash-attention MMA kernels** — q8_0/q4_0/f8_e4m3 dequant folded directly into `fattn-mma-f16`, eliminating the separate f16 scratch materialization ([PR #31802](https://github.com/ggml-org/llama.cpp/pull/31802), open).
- **`no_realloc` for decision models** — 8–64 MiB GPU savings depending on ubatch size on Clef-Flash 9B Q4_K_M/Metal ([PR #34579](https://github.com/ggml-org/llama.cpp/pull/34579), merged).
- **KV cache pressure** — Pausing/recomputing requests when the unified KV cache is full instead of erroring out, ~2x throughput in testing ([PR #33562](https://github.com/ggml-org/llama.cpp/pull/33562), open).
- **Cross-slot prompt reuse** — Slots can now reuse another slot's prompt cache when prefixes match ([PR #32358](https://github.com/ggml-org/llama.cpp/pull/32358), open).

## 5. Stability & Regressions

Ranked by severity:

1. **CUDA illegal memory access with draft-MTP depth ≥ 2 on Qwen4-35B-A3B** — [Issue #33673](https://github.com/ggml-org/llama.cpp/issues/33673) (open, 17 comments). Reproducible on CUDA 12.8 server image. No fix PR yet; avoid MTP depth >1 on this model/arch combination.
2. **SYCL non-determinism on BF16 GEMM (oneDNN)** — [Issue #33941](https://github.com/ggml-org/llama.cpp/issues/33941) (open). Bit-identical inputs produce different greedy outputs (self-KLD 0.008) on Arc Pro B60/B70; Vulkan is the deterministic control. No fix PR.
3. **Vulkan deep-context decode collapse (~8x at 64k) on Intel Arc Pro B70** — [Issue #28721](https://github.com/ggml-org/llama.cpp/issues/28721) (open). Backend-intrinsic; SYCL degrades only ~2.4x over the same range. No fix PR.
4. **Vulkan/ANV flash-attention scalar fallback → O(N²) prefill + device loss** — [Issue #27638](https://github.com/ggml-org/llama.cpp/issues/27638) (closed, 23 comments). Check whether the fix shipped in the Vulkan b1339x series.
5. **V100 (sm_70) prefill regression in v1.0.0 vs v0.8.0** — [Issue #32245](https://github.com/ggml-org/llama.cpp/issues/32245) (open). Affects long-context prefill on Volta.
6. **Metal FA vec decode head size 256 ~2.3x slower on M4 at long context** — [Issue #33546](https://github.com/ggml-org/llama.cpp/issues/33546) (open), since PR #29075.
7. **MoE cache hit rate collapse to 0.6% at 1-token slots since #30637** — [Issue #31421](https://github.com/ggml-org/llama.cpp/issues/31421) (open). Directly relevant to the v1.2.0 MoE cache work.
8. **SYCL mid-prefill abort at 260,096 tokens** — [Issue #34326](https://github.com/ggml-org/llama.cpp/issues/34326) (open). Integer id-query range overflow in `lightning-indexer`; reproducible across many builds.
9. **Multimodal (mtmd) prompt processing ~3.5x slower on aarch64 CPU since b12211** — [Issue #32712](https://github.com/ggml-org/llama.cpp/issues/32712) (open), F16 mmproj; text-only unaffected. Fix in flight: [PR #34956](https://github.com/ggml-org/llama.cpp/pull/34956).
10. **Qwen4 template always injects `enable_thinking=true`** — [Issue #33743](https://github.com/ggml-org/llama.cpp/issues/33743) (open). `reasoning_effort="off"` returns HTTP 500.
11. **HIP: MMA_F16 flash attention requires gqa_ratio ≥ 2** — [Issue #33761](https://github.com/ggml-org/llama.cpp/issues/33761) (open). MHA models never reach matrix cores on AMD.
12. **CUDA 13 images break on sm_75 (T4)** — [Issue #31503](https://github.com/ggml-org/llama.cpp/issues/31503) (closed). Pin to older `server-cuda13` builds if on T4.

Also worth watching: the `ggml-cpu` regression from [PR #34579](https://github.com/ggml-org/llama.cpp/pull/34579) causing a ~35% Qwen3.6 MoE slowdown on Vulkan/RTX 5090 (CPU backend waking all threads per token), with a fix proposed in [PR #34957](https://github.com/ggml-org/llama.cpp/pull/34957).

## 6. What This Means for Application Developers

- **MoE serving is the story of this release.** v1.2.0's MoE cache changes plus the upcoming `--moe-cache-fit` flag mean you should stop hand-tuning expert offload parameters; let the runtime pick. Benchmark your MoE workloads before and after upgrading.
- **Memory-constrained deployments get materially better.** `MADV_POPULATE_READ` and the KV-cache pause/recompute work ([#34869](https://github.com/ggml-org/llama.cpp/pull/34869), [#33562](https://github.com/ggml-org/llama.cpp/pull/33562)) reduce the "OOM on cold start" and "hard 500 when KV fills" failure modes that plague long-running agent servers.
- **Multi-slot agents benefit from shared-prefix caching.** If your agent framework sends a common system prompt to many concurrent sessions, [#32358](https://github.com/ggml-org/llama.cpp/pull/32358) will materially cut prefill cost once merged.
- **Draft/speculative decoding is still the sharpest edge.** The CUDA MTP crash ([#33673](https://github.com/ggml-org/llama.cpp/issues/33673)) and the multi-GPU MTP prefill regression ([#27428](https://github.com/ggml-org/llama.cpp/issues/27428)) mean speculative paths remain less battle-tested than plain decode — validate per model/backend before shipping.
- **Backend choice still dominates determinism and long-context behavior.** If you need reproducible outputs (evals, regression tests), avoid SYCL BF16 GEMM today; if you need long-context decode on Intel Arc, Vulkan is currently the wrong backend despite recent kernel work.
- **Pin your container tags.** With b1338x–b1339x landing daily and known sm_75 CUDA 13 breakage, rolling tags are risky for production T4 fleets.
- **Watch the agent refactor** ([PR #34837](https://github.com/ggml-org/llama.cpp/pull/34837), open): a shared server/client-side agent core suggests llama-server is positioning itself as an agent runtime, not just an inference endpoint. Worth tracking if you're building on the built-in tool-use/WebUI surface.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-17

## 1. Today's Highlights

No new releases landed in the last 24h, but issue and PR traffic is heavy around three themes: **MLX runner memory/cache correctness on Apple Silicon** (KV-cache quantization ignored, speculation panics, history eviction), **llama.cpp `--fit` reliability on constrained GPUs** (GPF/NULL-deref under Qwen4-A3B MoE), and **tool-call/schema fidelity in the OpenAI- and Anthropic-compatible gateways**. A llama.cpp version bump (b13269 → b13396) is queued, and several docs PRs are staging the full OpenAI/Anthropic API reference into OpenAPI.

## 2. Releases & Breaking Changes

No releases in the last 24h.

In-flight (not yet merged):
- **llama.cpp bump to b13396** — [PR #20602](https://github.com/ollama/ollama/pull/20602), from b13269. Watch for behavioral changes in `--fit` behavior on small-VRAM cards given today's crash reports on the current b13085 build.
- **OpenAI `reasoning_effort` mapping** — `"xhigh"` is still rewritten to `"max"` and returns HTTP 500 on Qwen4 GGUFs when Go metadata reads fail ([Issue #20598](https://github.com/ollama/ollama/issues/20598)). Clients relying on `xhigh` should pin to a known-good version until resolved.
- **Anthropic/OpenAI docs consolidation** — 12 new endpoint pages plus native API clarifications are staged as preview-only in [PR #20393](https://github.com/ollama/ollama/pull/20393); individual merges tracked in [#20387–#20394](https://github.com/ollama/ollama/pulls?q=is%3Apr+author%3Amilennalim).

## 3. New Model & Hardware Support

- **MLX runner: KV-cache quantization not honored.** `OLLAMA_KV_CACHE_TYPE` is read only by the llama.cpp runner; `mlxrunner/` always keeps KV at 16-bit through v0.40.17. On 24 GB Apple Silicon this is the difference between `qwen3.8:27b-mlx` fitting at 16K and OOMing — [Issue #19857](https://github.com/ollama/ollama/issues/19857).
- **Small-GPU `--fit` scaling** — [PR #20116](https://github.com/ollama/ollama/pull/20116) proposes scaling llama-server's free-memory target with card size. On a 4 GiB card, `qwen2.5-coder:7b-instruct-q3_K_M` currently loads 22/29 layers at 8.5 tok/s; forcing full offload reaches 13.1 tok/s.
- **Cloud model request: Clef 2** (Cloudflare Workers AI, Apache 2.0) — [Issue #20600](https://github.com/ollama/ollama/issues/20600).
- **gemma4 tool-schema rendering gaps** — `pattern` is dropped at every schema level, and `enum`/`description` are dropped inside `array<object>` items, so the model never sees those constraints — [Issue #20580](https://github.com/ollama/ollama/issues/20580).

## 4. Performance & Optimization

- **MLX cache reuse regression** — after a single ~137K-token request, both `think`-on and `think`-off histories are evicted from RAM without being persisted, forcing a full prompt re-read on the next mode toggle — [Issue #20576](https://github.com/ollama/ollama/issues/20576).
- **macOS memory-pressure accounting** — [PR #19897](https://github.com/ollama/ollama/pull/19897) (closed) adds swap-out deltas to discover's pressure signal, since compression growth alone stops reflecting sustained pressure once pages are swapped out.
- **Anthropic gateway token accounting** — [PR #20603](https://github.com/ollama/ollama/pull/20603) counts replayed web-search queries and results (`server_tool_use`) in input-token estimates, fixing undercounting in streaming `message_start` usage.
- **Terminal renderer ANSI drift** — [PR #16726](https://github.com/ollama/ollama/pull/16726) truncates rendered lines to terminal width to stop `\033[A` cursor moves from misaligning on wrapped lines.

## 5. Stability & Regressions

Ranked by severity:

1. **llama-server GPF + CUDA NULL deref on Qwen4-35B-A3B** — `std::regex` crash during `--fit` (intermittent) and a NULL deref in libcuda with ≥2 repeating layers on GPU; Ollama 0.40.22 / llama.cpp b13085, 16 GB GPU — [Issue #20601](https://github.com/ollama/ollama/issues/20601). The queued b13396 bump ([#20602](https://github.com/ollama/ollama/pull/20602)) is the likely fix vehicle; no dedicated patch PR yet.
2. **MLX speculation panic** — `speculation: cache restore to N failed` when prefilling large prompts with `qwen4:35b-a3b-nvfp4` (qwen4_moe, 262144 ctx, Q8_0 KV) on M4 Max 128 GB — [Issue #20594](https://github.com/ollama/ollama/issues/20594). No fix PR.
3. **Cloud JSON schema ignored** — `qwen3-coder:480b-cloud` returns valid JSON that does not conform to the supplied reply schema, while local `qwen3-coder:30b` behaves correctly — [Issue #12362](https://github.com/ollama/ollama/issues/12362). 19 comments, long-running.
4. **Tool-call parsing drops** — `gemma4:26b` tool calls discarded when the model emits a doubled `<|"|>` delimiter before closing brackets (24 of 29 observed parse failures in one test) — [Issue #20578](https://github.com/ollama/ollama/issues/20578). Related Qwen parser hardening is in flight: [PR #14915](https://github.com/ollama/ollama/pull/14915) (closed) and [PR #20597](https://github.com/ollama/ollama/pull/20597) (closed) return unparsed tool calls as content instead of aborting.
5. **`/api/generate` HTTP 500 `{"error":"EOF"}`** with `qwen3.5:9b` on `<tool_call>` XML output — [Issue #14986](https://github.com/ollama/ollama/issues/14986) (closed).
6. **8 GB VRAM OOM** starting `inkling-2-mini:26b-a5b-iq4_NL` during KV-cache allocation — [Issue #20582](https://github.com/ollama/ollama/issues/20582). No fix PR.
7. **Model load hangs** — persistent "Loading ..." with no progress — [Issue #20469](https://github.com/ollama/ollama/issues/20469). No fix PR.
8. **`ollama launch opencode`** selects an older CLI against a migrated session DB, exiting with `Database is not empty and has no session table` — [Issue #20538](https://github.com/ollama/ollama/issues/20538) (closed).

Correctness fixes merged today:
- **Numeric constraint precision in Responses tool schemas** — integer default `9007199254740993` was silently rounded to `...992` via `float64` in `map[string]any` — [PR #20564](https://github.com/ollama/ollama/pull/20564) (closed).
- **Tool name resolution** when a result omits `name` and a later turn reuses the `tool_call_id` — [PR #20587](https://github.com/ollama/ollama/pull/20587) (closed).

Gateway reliability (open):
- **`context_length_exceeded` error code** for `/v1/responses` instead of `error.code: null` — [PR #20515](https://github.com/ollama/ollama/pull/20515); shared message constants in [PR #20596](https://github.com/ollama/ollama/pull/20596).
- **Aborted cloud responses** — upstream passthrough breaks could return an empty 200 or truncated-but-complete-looking answers; fix returns JSON 502 pre-body and aborts mid-stream via `net/http` — [PR #20566](https://github.com/ollama/ollama/pull/20566).

## 6. What This Means for Application Developers

- **Validate structured output server-side.** The cloud schema-conformance bug ([#12362](https://github.com/ollama/ollama/issues/12362)) means `format`/JSON-schema guarantees do not hold uniformly across local and cloud models. If your agent depends on schema-valid tool arguments, parse-and-repair client-side and fail closed rather than trusting a 200.
- **Tool-calling on gemma4 and Qwen fine-tunes is still fragile.** Gemma4 drops schema keywords before prompt rendering ([#20580](https://github.com/ollama/ollama/issues/20580)) and discards calls with delimiter noise ([#20578](https://github.com/ollama/ollama/issues/20578)). Encode constraints in prose as well as JSON schema, and budget for malformed-call retries.
- **Do not assume `reasoning_effort` values round-trip.** `xhigh` → `max` rewriting plus metadata-read failures produce 500s on Qwen4 GGUFs ([#20598](https://github.com/ollama/ollama/issues/20598)). Use `low`/`medium`/`high` and handle 500s with fallback.
- **Handle streaming truncation explicitly.** Until [#20566](https://github.com/ollama/ollama/pull/20566) lands, a broken upstream passthrough can terminate a stream as if complete. Treat missing finish reasons as errors and re-request.
- **Apple Silicon capacity planning:** if you run MLX models at long context, assume full-precision KV cache ([#19857](https://github.com/ollama/ollama/issues/19857)) and that prompt history may not survive an intervening long request ([#20576](https://github.com/ollama/ollama/issues/20576)). Size VRAM for 16-bit KV and expect re-prefill costs on mode switches.
- **Small-GPU deployments:** today's `--fit` crashes ([#20601](https://github.com/ollama/ollama/issues/20601)) plus the fixed 1024 MiB free-memory target ([#20116](https://github.com/ollama/ollama/pull/20116)) mean partial-offload configurations on ≤8 GB cards are unreliable. Pin `num_gpu` explicitly rather than relying on auto-fit.
- **Upgrade hygiene:** with a llama.cpp bump queued the same day as a crash report against the current pin, stage the next release on a representative GPU/MLX matrix before rolling it to production inference.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-17

## 1. Today's Highlights

LiteLLM shipped three releases in the last 24h (`v1.115.0-rc.1`, `v1.114.0`, and LTS `v1.108.32`), with no breaking API changes called out. The most active work today is in reliability: multiple fix PRs landed for spend/budget accounting gaps (batches, global reset, Bedrock embeddings metadata) and for stream handling on Gemini/Vertex and Bedrock (dropped-first-event retries, detached streams). Issue traffic remains dominated by provider-translation fidelity problems (Anthropic/Gemini/Bedrock ↔ OpenAI formats) and a recurring Prisma proxy instability report.

## 2. Releases & Breaking Changes

- **[v1.115.0-rc.1](https://github.com/BerriAI/litellm/releases)** — release candidate; includes cosign verification instructions. No config or API changes documented in the release notes.
- **[v1.114.0](https://github.com/BerriAI/litellm/releases)** — stable release; same verification path.
- **[v1.108.32 (LTS)](https://github.com/BerriAI/litellm/releases)** — patch on the LTS line. The `lts` image tag (`ghcr.io/berriai/litellm:lts`) now points at the newest LTS patch, so pinning to `lts` picks this up automatically.
- No breaking changes, deprecations, or migration notes were included in the release data. Verify manifests with the provided `cosign verify` commands before rollout.

## 3. New Model & Hardware Support

- **3D generation API**: PR [#57089](https://github.com/BerriAI/litellm/pull/57089) adds `/v1/3d/generations` (SDK + proxy) with ByteDance Seed3D 2.0 (`doubao-seed3d-2-0-260328`) on Volcano Ark, plus Hyper3D Gen2 (`hyper3d-gen2-260112`) and Hitem3D 2.0 (`hitem3d-2-0-251...`). Async image-to-3D-model workflow.
- **OpenRouter Pareto router plugin**: PR [#35450](https://github.com/BerriAI/litellm/pull/35450) adds an `openrouter-pareto` entry to `router_plugins.json` pointing at a published PyPI best-value provider router.
- **OpenAI `responses/` naming**: PR [#59237](https://github.com/BerriAI/litellm/pull/59237) makes `openai/responses/<model>` resolve to the same context window and per-token prices as `openai/<model>` in model info and cost lookups — previously these deployments reported no limits or prices.
- **Bedrock "Daybreak Blue" GPT models**: PR [#59135](https://github.com/BerriAI/litellm/pull/59135) (closed) sends reasoning effort as `reasoning.effort` (Converse) instead of `thinking`, fixing 400s from Bedrock on reasoning-effort requests, including Claude Code turns.

## 4. Performance & Optimization

- **Guardrail offloading**: PR [#59164](https://github.com/BerriAI/litellm/pull/59164) moves Hide Secrets scans off the event loop. Previously a large request could stall the worker long enough for the Kubernetes liveness probe to time out and trigger a pod restart; the scan now runs without blocking health checks or concurrent requests.
- **Memory leak follow-up**: Issue [#58546](https://github.com/BerriAI/litellm/issues/58546) reports v1.113.1 proxy workers still leaking ~28–72 KiB/request anonymous RSS after the `custom_logger_v2` and `OptionalChecks` fixes (#58092 / #58206) were neutralized. This is a tracked, unresolved perf/memory concern rather than a fixed item.
- **Router cooldown granularity**: PR [#58824](https://github.com/BerriAI/litellm/pull/58824) cools a wildcard/provier-wide deployment for only the failed model instead of all models on that account — reduces unnecessary capacity loss when one model is refused.
- No throughput/latency benchmarks were published in this window.

## 5. Stability & Regressions

Ranked by severity:

1. **Prisma reconnection failure** — Issue [#26886](https://github.com/BerriAI/litellm/issues/26886) (OPEN, 19 comments, 12 👍): periodic proxy instability where the Prisma query engine process crashes. Longest-running active bug thread; no fix PR linked in the data.
2. **Spend/budget accounting gaps** (multiple, all with fix PRs):
   - Batches billed to key/team but not the end user: PR [#59323](https://github.com/BerriAI/litellm/pull/59323) charges finished batches to the owning customer, restoring budget enforcement.
   - Global spend reset did not clear live counters, leaving exhausted keys/budgets stuck: PR [#59301](https://github.com/BerriAI/litellm/pull/59301) clears live counters so keys are served again immediately after reset.
   - Usage dashboard stuck on Dec 8 (Issue [#58292](https://github.com/BerriAI/litellm/issues/58292), p1) — call costs log but do not cascade to the Usage page on `main-latest`; no fix PR listed.
   - Bedrock cost under-tracking on client disconnect mid-request: Issue [#13245](https://github.com/BerriAI/litellm/issues/13245) (non-streaming path).
   - Nebius cost off by ~10×: Issue [#41782](https://github.com/BerriAI/litellm/issues/41782).
3. **Streaming reliability**:
   - Gemini/Vertex `streamGenerateContent` dropped before first event was never retried (Issue [#45457](https://github.com/BerriAI/litellm/issues/45457)) — fix in PR [#59304](https://github.com/BerriAI/litellm/pull/59304), which pre-reads the first event so router retries apply.
   - Bedrock `/v1/messages` keeps generating to `max_tokens` after client disconnect; `ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS=0` has no effect: Issue [#57987](https://github.com/BerriAI/litellm/issues/57987) (p2).
   - Gemini intermittent 503 / APIConnectionError: Issue [#50434](https://github.com/BerriAI/litellm/issues/50434).
   - `litellm.Timeout` / `APITimeoutError` reported frequently since ~1.110: Issue [#58751](https://github.com/BerriAI/litellm/issues/58751).
4. **Auth/security**:
   - Anthropic third-party `api_base` receives the client's Claude subscription OAuth token instead of the deployment's configured `api_key` (p1): Issue [#42172](https://github.com/BerriAI/litellm/issues/42172).
   - Every failed auth with an unknown key writes its own spend rows, letting an unauthenticated client inflate `LiteLLM_SpendLogs`/daily tables: Issue [#42689](https://github.com/BerriAI/litellm/issues/42689) (CLOSED).
   - `pass_through_endpoints` stripped `id` from JSON-RPC 2.0 bodies due to an internal param-name collision: Issue [#49479](https://github.com/BerriAI/litellm/issues/49479) (CLOSED).
5. **Provider translation fidelity** (silent data loss):
   - `function.strict: true` dropped when OpenAI-format tools go to Anthropic: Issue [#51230](https://github.com/BerriAI/litellm/issues/51230).
   - Responses API `type=namespace` tools stripped when converting to Gemini (description/params lost): Issue [#29854](https://github.com/BerriAI/litellm/issues/29854).
   - Six fields dropped in translation (`const`, `strict`, `parallel_tool_calls`, `allowed_callers`, developer role): Issue [#41913](https://github.com/BerriAI/litellm/issues/41913).
   - `azure_ai` context-window limit exceeded through OpenWebUI: Issue [#53716](https://github.com/BerriAI/litellm/issues/53716).
   - OTel v2 emits `gen_ai.input/output.messages` in OpenAI shape instead of GenAI semconv parts: Issue [#58874](https://github.com/BerriAI/litellm/issues/58874) (CLOSED).
6. **Other fixes in flight**: registry/access-group hygiene (deleted agents and MCP servers now removed from access groups, PR [#59309](https://github.com/BerriAI/litellm/pull/59309)); Presidio PII token numbering stable across messages in one request (PR [#31978](https://github.com/BerriAI/litellm/pull/31978), fixes [#31959](https://github.com/BerriAI/litellm/issues/31959)); provider response headers now returned on bridged `/v1/messages`, `generateContent`, and Interactions (PR [#59279](https://github.com/BerriAI/litellm/pull/59279)); `logprobs` preserved on audio transcription responses (PR [#36009](https://github.com/BerriAI/litellm/pull/36009)); agent_hub `/public/agent_hub` returning only the first public agent (PR [#34972](https://github.com/BerriAI/litellm/pull/34972)).

## 6. What This Means for Application Developers

- **Budget enforcement is getting more correct, but check your version**: three separate spend-accounting fixes (batch billing, global reset, Bedrock embedding metadata) landed today. If you rely on per-customer budgets for batch jobs or post-reset key reuse, upgrade to a build containing PRs [#59323](https://github.com/BerriAI/litellm/pull/59323), [#59301](https://github.com/BerriAI/litellm/pull/59301), and [#59318](https://github.com/BerriAI/litellm/pull/59318).
- **Use `lts` if you want stability**: with `v1.115.0-rc.1` now available, production deployments should pin `ghcr.io/berriai/litellm:lts` (currently `v1.108.32`) rather than chasing `main-latest`, especially given the unresolved Prisma crash and dashboard-staleness reports.
- **Don't assume provider parity for structured outputs**: tool-calling fields (`strict`, `const`, `parallel_tool_calls`, namespace tools) are silently dropped on non-OpenAI targets. If your agent depends on schema-enforced tools, validate the wire format or keep those calls on `openai/`-compatible endpoints until the translation issues close.
- **Streaming retries vary by provider**: apply router `num_retries` only works reliably after PR [#59304](https://github.com/BerriAI/litellm/pull/59304) for Gemini/Vertex; on Bedrock, a disconnected client may still bill a full `max_tokens` generation (Issue [#57987](https://github.com/BerriAI/litellm/issues/57987)) — budget for it or cap `max_tokens`.
- **Guardrail-heavy workloads benefit immediately** from the Hide Secrets event-loop offload; if you run large inputs through Presidio or similar, this removes a pod-restart failure mode.
- **New capability surface**: `/v1/3d/generations` opens image-to-3D via ByteDance/Hyper3D/Hitem3D on Volcano Ark; `openai/responses/<model>` deployments now report correct context windows and prices in model info, so cost dashboards and router pre-checks should align.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-17

## 1. Today's Highlights

No releases landed in the last 24h, but activity is heavy on two fronts: **performance regressions on AMD RDNA3 (gfx1100) ROCm builds** and **quantization/training-path fixes** from the core team. A cluster of long-prefill and decode-speed regressions tied to recent llama.cpp fork builds (`b13121-mix-3cb2ae4`, `b13171`) is drawing sustained attention and merits active tracking if you serve Qwen4-35B-A3B on AMD hardware. Meanwhile, several merged/unmerged PRs improve NVFP4 QLoRA training speed and GGUF loading correctness for older Mistral models.

---

## 2. Releases & Breaking Changes

None. No new releases in the last 24h and no documented API/config breaking changes.

---

## 3. New Model & Hardware Support

- **NVFP4 QLoRA path aligned with NF4** — `load_in_4bit = "nvfp4"` now takes the automatic 4-bit → int8 LoRA base switch, previously refused with "the base is not a 16-bit model." Trains near bf16 speed on RTX 5090. ([PR #24042](https://github.com/unslothai/unsloth/pull/24042), closed)
- **GGUF dense load / export fix** — GGUF loaded dense (`gguf_packed = False`) + LoRA can now be exported via `save_pretrained_gguf`; architectures are written into the base config so llama.cpp's converter no longer errors with "Model qwen3 is not supported." ([PR #24070](https://github.com/unslothai/unsloth/pull/24070), closed)
- **Mistral Nemo Instruct 2407 GGUF loading fixed** — corrected attention-head metadata (160 → 128 values per head) applied at load time across all 40 layers; default temperature set to 0.3. ([PR #24064](https://github.com/unslothai/unsloth/pull/24064), closed)
- **Strix Halo / AMD NPU** — user reports inability to load a model onto the NPU alongside a GPU-resident chat model. ([Issue #23749](https://github.com/unslothai/unsloth/issues/23749))

---

## 4. Performance & Optimization

- **GRPO PrefixGrouper now default for 16-bit Qwen3-MoE on NVIDIA CUDA** — previously limited to 4-bit loads because 16-bit peaked above the packed path due to MoE gradient-checkpoint keep-base overhead in unsloth_zoo. ([PR #24043](https://github.com/unslothai/unsloth/pull/24043), closed)
- **ROCm (gfx1100) long-prefill regressions isolated** — two reports identify CUDA-only machinery applied on HIP:
  - `ggml_cuda_shexp_stream_plan` costs ~27% on long-prefill despite source comments stating it is CUDA-only. ([Issue #23729](https://github.com/unslothai/unsloth/issues/23729))
  - Qwen4-35B-A3B prompt processing regression of **−18–22%** on RX 7900 XT/XTX since `b13121-mix-3cb2ae4`, isolated to a libllama × CUDA-pin interaction. ([Issue #23735](https://github.com/unslothai/unsloth/issues/23735))
- **Gfx1100 GDN-conv alloc-deps** adds ~12% long-prefill cost. ([Issue #23729](https://github.com/unslothai/unsloth/issues/23729))
- **Slow decode for Qwen4-35B** in `b13171` of the llama.cpp fork on dual-NVIDIA/CUDA 13.3. ([Issue #23585](https://github.com/unslothai/unsloth/issues/23585))
- **Keepalive regression in b13171** kills performance on multi-GPU setups. ([Issue #23928](https://github.com/unslothai/unsloth/issues/23928))

---

## 5. Stability & Regressions

Ranked by severity:

1. **Studio backend unresponsive during terminal tool calls** (3 occurrences; watchdog restarts backend). Linux, Studio 0.1.929-beta. Repro: read-only terminal tool calls. No fix PR referenced. ([Issue #21801](https://github.com/unslothai/unsloth/issues/21801))
2. **RDNA3 long-prefill regression −18–22%** on Qwen4-35B-A3B since `b13121-mix-3cb2ae4` — no fix PR yet. ([Issue #23735](https://github.com/unslothai/unsloth/issues/23735))
3. **Linux desktop WebKitNetworkProcess crash loop** in bundled libsoup on v0.1.934-beta AppImage (3 crashes in 3 min). No fix PR. ([Issue #23656](https://github.com/unslothai/unsloth/issues/23656))
4. **Studio CPU saturation (~85%) after stopping generation** — renderer stuck in retry loop on failed tool call; watchdog restarts HF download worker every ~10s. Windows 11, RTX 4070 Laptop. ([Issue #23861](https://github.com/unslothai/unsloth/issues/23861))
5. **`/v1/models` omits `context_length` for unloaded models** — OpenAI clients size the context window wrong on cold start. ([Issue #23596](https://github.com/unslothai/unsloth/issues/23596), closed)
6. **`unsloth train --config` dataset flag precedence bug** — CLI `--dataset`/`--local-dataset` ignored when config names the other source kind, contradicting the documented "CLI flags override config." ([Issue #23857](https://github.com/unslothai/unsloth/issues/23857), closed)
7. **Linux KDE Wayland + NVIDIA**: overlapping panels/popovers render semi-transparent. ([Issue #23920](https://github.com/unslothai/unsloth/issues/23920))
8. **Blender MCP integration non-functional** despite successful MCP setup. ([Issue #23779](https://github.com/unslothai/unsloth/issues/23779), closed)
9. **Scheduled tasks ignore unchecked MCP tools** from the main UI. ([Issue #23703](https://github.com/unslothai/unsloth/issues/23703))
10. **Custom OpenAI-compatible providers never surface prefill progress** even when the backend serves it. ([Issue #23873](https://github.com/unslothai/unsloth/issues/23873))

---

## 6. What This Means for Application Developers

- **AMD (RDNA3) inference users**: hold off on upgrading to fork builds `b13121-mix-3cb2ae4` and `b13171` for Qwen4-MoE workloads — measurable prefill and decode regressions are being actively isolated. Pin an earlier build until fixes land.
- **QLoRA on Blackwell (RTX 50-series)**: the NVFP4 int8 base-switch parity with NF4 removes the prior ~2% throughput penalty; safe to standardize on NVFP4 for new fine-tunes.
- **GGUF-based pipelines**: dense GGUF + LoRA exports now work through `save_pretrained_gguf` — previously a silent failure point for Qwen3 and other architectures.
- **OpenAI-compatible clients against Studio**: be aware that cold-start `/v1/models` responses may under-report context length; size windows conservatively or query the loaded model directly.
- **Agent/Studio users**: two unresolved stability classes (terminal-tool backend hangs on Linux, post-generation CPU spin on Windows) warrant pinning to a known-good Studio version if you rely on agent-style multi-turn sessions. Conversely, several ergonomic PRs merged today (settings sync across tabs, Model Hub default-config editing, Deep Research plan recovery on reload, `unsloth chat` reusing Studio's loaded model) meaningfully improve day-to-day workflows.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*