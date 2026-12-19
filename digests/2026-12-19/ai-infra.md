# AI Infrastructure Digest 2026-12-19

> Generated: 2026-12-19 00:19 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Ecosystem
**Date:** 2026-12-19 · **Projects:** vLLM, SGLang, llama.cpp, Ollama, LiteLLM, Unsloth

---

## 1. Ecosystem Overview

Today's activity across the six projects reveals a maturing stack where **correctness and operational reliability now dominate over raw feature velocity**. Serving engines (vLLM, SGLang) are deep in scheduler pluggability, hybrid prefix-cache correctness, and CI/H100 capacity constraints, while local runtimes (llama.cpp, Ollama) are fighting a wave of post-#34202 performance regressions and speculative-decoding divergence on quantized targets. The gateway layer (LiteLLM) is simultaneously hardening multi-line releases (LTS/RC/stable backports) and carrying unresolved **critical** spend-enforcement and cost-attribution bugs that make it the highest-risk layer for production billing. Fine-tuning/training tooling (Unsloth) is pivoting toward an agent-facing "Connect Apps" MCP gateway, even as silent kernel-corruption bugs were only just closed. Notably, **AMD/ROCm and consumer-Blackwell (SM120) users are bearing the brunt of regressions** across three of the six projects, suggesting hardware-fragmentation testing remains the ecosystem's weakest link.

---

## 2. Activity Comparison

| Project | Open/Active Issues (topical) | PRs (24h, notable) | Release Status (24h) | Dominant Activity Type |
|---|---|---|---|---|
| **vLLM** | ~20+ trackers/bugs surfaced (incl. #41530 TP hang, #75377 36–40% regression) | ~15 PRs (scheduler, ROCm perf, correctness fixes) | No release | RFC/tracker-heavy; correctness-adjacent perf |
| **SGLang** | ~8 ranked regressions + CI tracker (#42752) | ~10 PRs (PP, DP-attention, HiCache, spec-decode) | No release | CI scalability + kernel/runtime optimization |
| **llama.cpp** | ~16 ranked bugs (correctness #35067, ROCm #35137) | ~10 PRs (CUDA MMQ, Adreno OpenCL, Vulkan) | **3 builds: b13465/67/68** | Regressions post-#34202; edge/kernel work |
| **Ollama** | ~8 ranked (CUDA crashes #20655/#20628) | ~5 PRs (NemoChonk MLX, FP8/CUDA fixes) | No release | Stability + MLX model onboarding |
| **LiteLLM** | ~15 ranked (2 **critical** spend bugs #26672, #48398) | ~10 PRs (mostly backports) | **6 releases** (v1.116.0-dev.1, 1.115.0-rc.2, 1.114.1, 1.113.7, 1.112.9, 1.108.33 LTS) | Multi-line backports; spend/budget correctness |
| **Unsloth** | ~10 ranked (3 critical kernel bugs, all closed) | ~8 PRs (MCP connector layer) | **v0.1.937-beta** | Feature release (Connect Apps) + kernel fixes |

**Reading:** LiteLLM is the only project with sustained release cadence today (a signal of a large multi-tenant user base needing patches). llama.cpp and Unsloth both shipped. The two serving engines shipped nothing but carry the heaviest architectural RFC load — consistent with mid-cycle infrastructure work.

---

## 3. Model Support Race

| Architecture / Model | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **Mistral 5 / NemoChonk** (Gated DeltaProduct, sparse MQA+DSA) | Model rename (#75716); tokenizer-mode breakage (#75417) | — | — | ✅ **MLX path** (#20649/#20663) | 🔶 Support requested/closed (#24343) |
| **DeepSeek-V4.x / DSpark** | ✅ ROCm perf PRs (#73133, #67368) | ✅ Fused RMSNorm+MXFP8 (#54707) | — | — | — |
| **GLM-5 / GLM-5.3-Flash** | Listed in RFC (#72770) | ✅ Hopper tracker (#45373) | — | — | — |
| **ERNIE 5.5 Flash, DSA/mHC (Dots3, HY-V4)** | 🔶 RFC pending (#72770) | — | — | — | — |
| **Qwen3-VL / Qwen4** | QSA early-exit (#73048) | ✅ Text encoder refactor 25–47% faster (#53493) | Vulkan get_rows (Qwen4) (#34419) | — | — |
| **KLM-1.6-Chat** | — | — | ✅ **First** (#33530) | — | — |
| **NemoChonk TP** | — | — | ✅ `-sm tensor` (#35165) | — | — |
| **INtellect-4 (284B/13B)** | ✅ Recipe (#75484) | — | — | — | — |
| **LongCat 2.0 FP8** | — | ✅ **Ascend 950 NPU** (#58684) | — | — | — |
| **Gemini (version-gated)** | — | — | — | — | — (LiteLLM: refactor #59507) |

**Who's ahead:**
- **vLLM** leads on breadth of *large-scale* frontier architectures (DeepSeek-V4, GLM-5, ERNIE 5.5, INTELLECT-4) but has gaps in the `transformers` backend.
- **SGLang** leads on **hardware-vertical** model bring-up — notably Ascend 950 NPU + AMD MI355X + Hopper GLM-5.3, plus the fastest Qwen3-VL encoder.
- **Ollama** is the fastest to ship *consumer-runnable* frontier models (NemoChonk/Mistral 5 via MLX).
- **llama.cpp** is the only project shipping a genuinely new model (KLM-1.6) plus NemoChonk TP — evidence of the widest edge-device reach.
- **LiteLLM** covers model *routing* rather than *execution* (0G Private Computer, Articul8 Bivia, Bedrock Sonnet 4.6 thinking).
- **Unsloth** trails on frontier support, prioritizing UX/MCP instead.

---

## 4. Performance Frontier

Optimization effort is concentrated in **five distinct fronts**, unevenly distributed:

| Front | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **KV cache** | ⭐ Pluggable scheduler (#74074), hybrid prefix-cache fix (#63851), GPU-cache-aware prefill (#74233) | HiCache host-pool sizing (#56659), prefill_start deferral (#50467) | `--cache-ram` erase bug (#32048) | — | — |
| **Quantization** | Marlin→Humming migration (#65560); MXFP4 folding (#67368) | DSpark fused MXFP8 (#54707) | Q3_K→Q8_0 upcast (#35144); Adreno q4_0/q4_K split-K | FP8 edge fixes (#20670) | NF4 kernel correctness (#23695–97) |
| **Batching / Scheduling** | QueueSort/Filter/Score/Preemption pluggability (#74074); batch-invariance under `torch.compile` (#74685) | DP-attention multimem gather (#56678) | — | MLX memory pre-flight (#19419) | — |
| **Distributed serving** | NIXL pull/push, KV pinning (#48633, #72414) | ⭐ **PP over copy engines** (#56649) | NemoChonk TP (#35165) | — | — |
| **Kernels** | ROCm indexer fusion (8→0 launches, #67368); cooperative_topk SM12x guard | FlashInfer autotune skip (#57032) | ⭐ Adreno OpenCL coopmat + Vulkan MUL_MAT epilogue (#35146, #35040) | — | SwiGLU/GEGLU contiguity fix (#23696) |
| **Spec decode** | Mistral 5 MTP residual fix (#75718) | EAGLE top-k=1 no-broadcast verify (#56677) | MTP divergence (#25618) | DFlash pipelined verify (#20590) | — |

**Takeaways:**
- **vLLM** is furthest ahead on **scheduler architecture** (pluggable interfaces = the industry's first serious attempt at a standardized scheduling ABI) and **KV-cache lifecycle contracts**.
- **SGLang** is furthest ahead on **distributed serving decoupling** (PP over copy engines, multimem gather) and has the most concrete kernel numbers (25–47% Qwen3-VL encoder speedup).
- **llama.cpp** owns the **edge-kernel frontier** (Adreno OpenCL, Vulkan epilogue) and CUDA MMQ upcasting — critical for consumer hardware.
- **LiteLLM** contributes a *pure application-layer* optimization (cache key normalization, #53220) — a reminder that not all cost wins come from kernels.

---

## 5. Layer Positioning

| Layer | Projects | Primary Value | Key Risk Today |
|---|---|---|---|
| **Serving engine (datacenter)** | **vLLM**, **SGLang** | High-throughput, multi-tenant inference; P/D disaggregation; frontier-model Day-0 | Correctness regressions under hybrid/spec-decode; AMD/SM120 perf cliffs |
| **Local/edge runtime** | **llama.cpp**, **Ollama** | Single-node, consumer GPU/CPU/Apple Silicon; broadest hardware reach | Post-#34202 regressions; CUDA crashes on Blackwell consumer; spec-decode divergence |
| **Gateway / routing** | **LiteLLM** | Provider abstraction, budgets, observability, multi-line releases | **Critical spend-enforcement bypass**; disconnect billing leaks; MCP hijack |
| **Training / fine-tuning + agent gateway** | **Unsloth** | LoRA/fine-tune + increasingly an MCP "Connect Apps" hub | Silent kernel corruption (just fixed); AMD dropout fault |

**Structural observations:**
- The **serving engines** are the innovation core, but their RFC volume signals they are mid-architecture-refactor — not yet stable for teams needing drop-in determinism.
- The **local runtimes** have broadest hardware support but the **weakest speculative-decoding correctness guarantees** (llama.cpp #25618 is a 5-month-old divergence bug).
- **LiteLLM is the de-facto control plane** for multi-provider apps, yet its two critical spend bugs remain open months after filing — a governance gap for anyone treating it as a billing source of truth.
- **Unsloth is repositioning** from a training toolkit into an agent-integration surface — directly competing with LiteLLM's gateway role at the local/app tier.

---

## 6. Trend Signals

**T1 — Hardware fragmentation is the dominant regression driver.**
ROCm (vLLM #70172/#69742, llama.cpp #35137, Unsloth #22051/#18316) and consumer Blackwell SM120 (vLLM #75377, Ollama #20655) appear in **5 of 6 projects**. Multi-vendor validation is now the single largest source of user-visible breakage.

**T2 — Speculative decoding is not yet production-safe on quantized/hybrid targets.**
llama.cpp #25618 (divergence, 45 comments), #32776 (2.2–2.4× slower on Gated DeltaNet), vLLM #75718 (wrong residual), and Ollama #20590 all point the same way. **Do not assume greedy equivalence** between spec-decode and vanilla runs.

**T3 — Gateways are becoming the new correctness/liability surface.**
LiteLLM's #26672 (budget bypass), #48398 (1,000,000× overbilling), #57987 (disconnect billing leak), and #37031 (MCP hijacking client tools) collectively mean **application-layer billing and tool-routing logic cannot be trusted to the proxy alone**.

**T4 — KV-cache lifecycle is the emerging systems problem.**
vLLM #74139 explicitly notes "lifecycle bugs, not kernels, drive most regressions." SGLang HiCache host-pool sizing (#56659), llama.cpp `--cache-ram` erase bug (#32048), and vLLM's hybrid-prefix fix (#63851) reinforce this.

**T5 — MCP/agent integration is converging into the runtime layer.**
Unsloth's 26-app Connect Apps release, LiteLLM's MCP `require_approval` bugs, and SGLang's sgl-router loopback (#55024) all signal that **the runtime/gateway boundary is being redrawn around agent tool orchestration**.

**T6 — New hardware verticals are being courted aggressively.**
Ascend 950 NPU (SGLang #58684), AMD MI355X (SGLang #49327), RDNA3/4 (SGLang #46900, llama.cpp Adreno), and Hopper GLM-5.3 (#45373) show the ecosystem is actively diversifying off NVIDIA — but at a correctness cost.

**T7 — RFC/pluggability as a stabilization strategy.**
vLLM's scheduler interface (#74074), MoE oracle unification (#37753), and NixlPushMode reliability inventory (#48633) suggest the ecosystem is **formalizing extension points** to reduce fork-and-patch maintenance — a sign of platform maturation.

---

### What Agent / Application Developers Should Watch

1. **Pin versions aggressively** if you depend on: spec-decode + quantization (llama.cpp), ROCm or SM120 (vLLM/llama.cpp/Unsloth), or LiteLLM budgets (all versions).
2. **Validate `output_text` / `usage.cost` non-emptiness and plausibility** in production — both Ollama (#18419) and LiteLLM (#48398) can return 200-with-wrong-body.
3. **Treat MCP tool routing as a scoped surface** — isolate MCP-enabled model groups from client-tool traffic (LiteLLM #37031).
4. **Track vLLM #74074 and SGLang #55024** — pluggable schedulers and first-class gateway integration are the two changes most likely to alter deployment topology in 2027.
5. **Budget ~2× configured KV-offload host memory** (vLLM #53042) and cap Bedrock `max_tokens` conservatively (LiteLLM #57987) — both are silent cost/OOM traps.
6. **Watch Unsloth's Connect Apps layer** as a potential local-first alternative to centralized gateways — but pin versions until the OAuth/pagination cluster (#24447–#24465) stabilizes.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-19

## 1. Today's Highlights

No new releases landed in the last 24 hours, but activity is heavy on the RFC/tracker front: the Rust frontend parity roadmap (#44280) and ViT full-CUDA-graph tracker (#38175) continue to top discussion with 72 comments each. On the code side, the day's most consequential movement is in scheduler pluggability (#74074), hybrid prefix-cache correctness (#73790, #63851), and a cluster of ROCm/DeepSeek-V4.1 perf PRs. Two fresh bug fixes also arrived for batch-invariance under `torch.compile` (#74685) and Mistral 5 MTP spec-decode (#75718).

## 2. Releases & Breaking Changes

No releases in the last 24h.

Two naming/config items worth tracking for upgraders:
- **Mistral tokenizer mode rejects all `chat_template_kwargs` with HTTP 400** — including an empty `{}` — which breaks OpenAI-compatible clients that unconditionally send `enable_thinking`. See #75417 (issue) and the model rename land-grab in #75716.
- **`--kv-offloading-size N` allocates 1.92× the requested host memory as unreclaimable `Shmem`** (#53042), turning nominally-fitting configs into OOMKills on memory-constrained hosts. Not yet fixed.

## 3. New Model & Hardware Support

- **[RFC] Transformers backend for sparse/compressed attention** — ERNIE 5.5 Flash, DeepSeek-V4 family, DSA/mHC variants (Dots3, GLM-5-Next, HY-V4) currently can't be served via `--model-impl transformers`; this RFC tracks the backend gaps. [#72770](https://github.com/vllm-project/vllm/issues/72770)
- **`mm_device_do_normalize` model-support tracker** — ~40 architectures support moving image rescale/normalize from API-server CPU to GPU; now the default where supported. [#72871](https://github.com/vllm-project/vllm/issues/72871) · Follow-up RFC for GPU resize+patchify: [#71462](https://github.com/vllm-project/vllm/issues/71462)
- **MoE "oracle" unification** — consolidating per-format kernel selection (fp8, nvfp4, mxfp8, mxfp4, unquantized) into a class structure. [#37753](https://github.com/vllm-project/vllm/issues/37753)
- **Marlin → Humming migration tracker (NVIDIA)** — Humming now covers INT4/INT8 GPTQ/AWQ, FP8, MXFP8/4/6, NVFP4 for dense and MoE; Marlin has no Hopper/Blackwell-specific paths. [#65560](https://github.com/vllm-project/vllm/issues/65560)
- **INTELLECT-4 recipe** (`DeepseekV4ForCausalLM`, 284B total / 13B active) for Blackwell and Hopper. [#75484](https://github.com/vllm-project/vllm/pull/75484)

## 4. Performance & Optimization

**In flight (ROCm / DeepSeek-V4.1):**
- Opt-in FP8 target LM head shared with the DSpark drafter — avoids re-reading the BF16 head every verify step. [#73133](https://github.com/vllm-project/vllm/pull/73133)
- Indexer head weights folded into the MXFP4 Q-quant launch; `weights_proj` launches drop from **8 → 0** per decode step on MI355X. [#67368](https://github.com/vllm-project/vllm/pull/67368)
- QSA sparse attention early-exit at last selected index (Qwen4Exp). [#73048](https://github.com/vllm-project/vllm/pull/73048)

**Scheduler / KV:**
- Pluggable QueueSort/Filter/Score/Preemption interfaces (steps 1–2 of RFC #51608). [#74074](https://github.com/vllm-project/vllm/pull/74074)
- Opt-in GPU-cache-aware remaining-prefill ordering to avoid FCFS head-of-line blocking. [#74233](https://github.com/vllm-project/vllm/pull/74233) · Adaptive prefill time budget (draft). [#67811](https://github.com/vllm-project/vllm/pull/67811)
- Fragment-size-based load-path selection for KV offload CPU→GPU. [#66510](https://github.com/vllm-project/vllm/pull/66510)

**Correctness-adjacent perf:**
- `VLLM_BATCH_INVARIANT` preserved under `torch.compile` via an opaque BI linear op (tile config was frozen at trace time, breaking per-M selection). [#74685](https://github.com/vllm-project/vllm/pull/74685)

## 5. Stability & Regressions

Ranked by severity:

1. **TP worker hang → `EngineDeadError` (RPC timeout to `sample_tokens`)** on DeepSeek-V4-Pro, TP=8, MTP spec-decode. 25 comments, still open — no fix PR linked. [#41530](https://github.com/vllm-project/vllm/issues/41530)
2. **~36–40% warm-c32 DSpark throughput regression** on SM120 between `0.34.1rc1.dev41` and `0.36.0rc1.dev288`, despite a 2.90× KV-capacity win from #69444. Regression bisected, fix not yet proposed. [#75377](https://github.com/vllm-project/vllm/issues/75377)
3. **`--kv-offloading-size` allocates 1.92× host memory as unreclaimable Shmem** — measured on 4-node GB200 (DP=4, TP=4); OOMKill risk. [#53042](https://github.com/vllm-project/vllm/issues/53042)
4. **Extensible KV cache: decode ~44% slower on gfx1201** (Radeon AI PRO R9700, Gemma-4 W4A16). [#69742](https://github.com/vllm-project/vllm/issues/69742)
5. **`--kv-cache-dtype-skip-layers` makes fp8 KV decode ~14× slower on MI300X** (custom paged attention disabled by stride-padded blocks). [#70172](https://github.com/vllm-project/vllm/issues/70172)
6. **`top_logprobs` returns the sampled token instead of the k-th most likely token** when sampling picks outside top-k — affects OpenAI-compatible logprob consumers. [#72314](https://github.com/vllm-project/vllm/issues/72314)
7. **MooncakeStoreWorker sleep doesn't drain transfer threads** — send/receive threads survive `unregister_kv_caches()`. [#75286](https://github.com/vllm-project/vllm/issues/75286)
8. **Mistral 5 MTP spec-decode** feeding shortcut MoE the wrong residual (`x + attn(x)` instead of block input) — **fix PR open**. [#75718](https://github.com/vllm-project/vllm/pull/75718)
9. **HPC / TurboQuant ignore padded KV pages** — writes can land at wrong offsets when layers share a page size. **Fix PR open.** [#75522](https://github.com/vllm-project/vllm/pull/75522)
10. **Hybrid prefix caching evicts full-attention blocks before sliding-window blocks**, losing the whole prefix hit. **Fix PR open** (`CLOSED` as of today, likely merged/closed after resolution). [#63851](https://github.com/vllm-project/vllm/pull/63851) · Dependency-tracking follow-up: [#73790](https://github.com/vllm-project/vllm/pull/73790)

**Infra/robustness trackers:**
- NixlPushMode reliability inventory (parity with mature pull mode for llm-d/Dynamo). [#48633](https://github.com/vllm-project/vllm/issues/48633)
- Prefiller KV pinning bound so one backed-up decoder can't stall a shared prefiller (NIXL pull mode). [#72414](https://github.com/vllm-project/vllm/issues/72414)
- KV-offload unified lifecycle contract + conformance suite — lifecycle bugs, not kernels, drive most regressions here. [#74139](https://github.com/vllm-project/vllm/issues/74139)
- RL-framework monkey-patch tracker — public-API replacements for each private patch. [#68777](https://github.com/vllm-project/vllm/issues/68777) · Weight-checker parity roadmap for RL. [#74114](https://github.com/vllm-project/vllm/issues/74114)

**Platform bugs:**
- `ctypes.CDLL(None)` breaks `import vllm.utils.extensible_tensor` on Windows. [#71904](https://github.com/vllm-project/vllm/pull/71904)
- `cooperative_topk` guarded on SM12x (99 KB opt-in shmem insufficient for cluster launches); adds explicit `cudaFuncSetAttribute` checks. [#67214](https://github.com/vllm-project/vllm/pull/67214)
- P/D `kv_transfer_params` accepted with multi-prompt completions/batch chat, returning HTTP 400 — now rejected cleanly. [#65063](https://github.com/vllm-project/vllm/pull/65063)

## 6. What This Means for Application Developers

- **If you're on `--tokenizer-mode mistral` with an OpenAI-compatible client (LangChain, OpenAI SDK, etc.), you are likely broken today** (#75417). Clients that always send `enable_thinking` or `reasoning_effort` in `chat_template_kwargs` get a 400. Workaround: strip `chat_template_kwargs` before the request, or avoid Mistral tokenizer mode until the guard is relaxed.
- **Don't trust `top_logprobs` for calibration/rewrite pipelines on the current main** (#72314). The sampled token is returned where you expect the k-th candidate. If you depend on ranking for reward modeling, reranking, or speculative pipelines, pin a known-good version or post-filter.
- **KV-offload sizing: budget ~2× your configured `--kv-offloading-size` in host memory** (#53042). On Kubernetes, set memory limits with this overhead in mind or plan for OOMKill loops.
- **AMD/ROCm users should validate decode throughput on upgrade**, especially with `--kv-cache-dtype fp8` and `--kv-cache-dtype-skip-layers` (#70172) and extensible KV cache (#69742). Both show large decode regressions on specific SKUs.
- **SM120 (consumer/RPO Blackwell) users: check your DSpark warm-c32 throughput** after the recent KV-capacity improvement (#75377). You may be trading latency for capacity unintentionally.
- **Batch-invariance (`VLLM_BATCH_INVARIANT=1`) + `torch.compile` is being actively stabilized** (#74685). If you rely on deterministic outputs for A/B testing or eval, defer enabling both together until this lands.
- **Windows support remains shaky** for `extensible_tensor` imports (#71904) — likely relevant if you're running local dev on Windows before shipping to Linux.
- **Mistral 5 and hybrid-model prefix caching**: if you're serving Mistral 5 MTP with spec-decode (#75718) or hybrid/sliding-window models under memory pressure (#63851, #73790), expect fix PRs to land shortly; monitor merge status before pinning.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-19

## 1. Today's Highlights
With no new releases in the last 24h, activity centers on CI health and kernel/runtime optimization. The dominant thread is CI scalability: PR job queues on scarce `1-gpu-h100` runners have stretched to ~12 hours, prompting concrete proposals to offload CPU-only test files and canary cases ([#59004](https://github.com/sgl-project/sglang/issues/59004), [#59515](https://github.com/sgl-project/sglang/pull/59515), [#59516](https://github.com/sgl-project/sglang/pull/59516)). In parallel, a large batch of performance PRs landed around pipeline parallelism, DP-attention, HiCache, and speculative decoding, alongside active work on new hardware backends (Ascend 950, RDNA3/4) and diffusion models.

## 2. Releases & Breaking Changes
No new releases in the last 24h. Notable config/behavior changes in flight:
- **`--flashinfer-autotune-mode (tune/replay/off)`** introduced to skip redundant startup autotune when a pre-warmed FlashInfer store exists ([#57032](https://github.com/sgl-project/sglang/pull/57032)).
- **DeepSeek DSML parser hardening**: reject overflowing numbers (e.g. `1e999`) and keep later tool calls when one invoke fails to parse ([#59012](https://github.com/sgl-project/sglang/pull/59012), [#59011](https://github.com/sgl-project/sglang/pull/59011)).
- **`--enable-deterministic-inference`** fails at startup on RDNA (gfx1151) due to LDS limits — see Section 5 ([#48968](https://github.com/sgl-project/sglang/issues/48968)).
- **SRT plugin fail-fast** opt-in (`SGLANG_REQUIRED_PLUGINS`) was closed out ([#43133](https://github.com/sgl-project/sglang/issues/43133)).

## 3. New Model & Hardware Support
- **Ascend 950 (NPU)**: LongCat 2.0 FP8 support with NEXTN, Ascend Ops and disaggregated decode ([#58684](https://github.com/sgl-project/sglang/pull/58684)); NPU RLHF lifecycle test RFC ([#48822](https://github.com/sgl-project/sglang/issues/48822)).
- **AMD ROCm**: RDNA3/RDNA4 (gfx1100/gfx1201) CI and upstreaming plan ([#46900](https://github.com/sgl-project/sglang/issues/46900)); AMD Qwen4 Day-0 bring-up ([#55240](https://github.com/sgl-project/sglang/issues/55240)); MI355X (gfx950) optimization trackers for DeepSeek-V4.1-Flash ([#49327](https://github.com/sgl-project/sglang/issues/49327)) and Qwen3.8-27B MXFP4 ([#49324](https://github.com/sgl-project/sglang/issues/49324)).
- **Hopper (SM90)**: GLM-5.3-Flash perf optimization tracker ([#45373](https://github.com/sgl-project/sglang/issues/45373)).
- **Diffusion**: new model support list including ideogram4/JoyEcho (offline) and omni-dreams (online, pending) ([#27214](https://github.com/sgl-project/sglang/issues/27214)); Qwen3-VL text encoders consolidated onto srt implementation ([#53493](https://github.com/sgl-project/sglang/pull/53493)).
- **Multimodal API**: inline MP4 video input requested for Messages/Responses APIs ([#59117](https://github.com/sgl-project/sglang/issues/59117)).

## 4. Performance & Optimization
Concrete numbers where reported:
- **PP over copy engines**: pipeline-parallel tensor messages moved off NCCL send/recv onto copy engines to decouple stages ([#56649](https://github.com/sgl-project/sglang/pull/56649)).
- **DP-attention logits gather**: opt-in multimem row gather replaces zero-fill + local-copy in the DP gather path ([#56678](https://github.com/sgl-project/sglang/pull/56678)).
- **Qwen3-VL text encoder refactor**: FP8/MXFP8 forward 25–33% faster on one B200, 8–47% faster at TP2 on H200 ([#53493](https://github.com/sgl-project/sglang/pull/53493)).
- **DSpark (DeepSeek-V4.1)**: fused RMSNorm+MXFP8 quantization and zero-copy commit-KV projection ([#54707](https://github.com/sgl-project/sglang/pull/54707)).
- **Speculative verify**: chained top-p verify sampling without TP broadcast (opt-in) for EAGLE top-k=1 ([#56677](https://github.com/sgl-project/sglang/pull/56677)).
- **HiCache**: explicit host pool sizing from measured host headroom to avoid startup failures on tight-memory machines ([#56659](https://github.com/sgl-project/sglang/pull/56659)).
- **Disaggregation**: `prefill_start` deferred decode allocation policy to reduce KV/state over-reservation under prefill queueing ([#50467](https://github.com/sgl-project/sglang/pull/50467)).
- **Multimodal ingestion**: parallel feature-segment writes off the tokenizer loop ([#59345](https://github.com/sgl-project/sglang/pull/59345)); Qwen2.5-VL vision rotary lookup fused with Triton ([#26398](https://github.com/sgl-project/sglang/pull/26398)).
- **Structured output RFC**: XGrammar-based drafting ("GaaD") proposes using the grammar itself to draft tokens ([#57870](https://github.com/sgl-project/sglang/issues/57870)).

## 5. Stability & Regressions
Ranked by severity:
1. **Silent output corruption (MoRI EP backend)** — small `SGLANG_MORI_NUM_MAX_DISPATCH_TOKENS_PER_RANK` yields fluent-but-wrong output and gsm8k=0 at low concurrency. *Now closed/inactive* ([#27194](https://github.com/sgl-project/sglang/issues/27194)).
2. **Tools + JSON-schema combination broken** — Kimi-K3 returns 400; glm47/DeepSeek silently drop tool calls and hallucinate answers, breaking Codex `--output-schema` ([#47167](https://github.com/sgl-project/sglang/issues/47167)). Open; user-impacting for agent stacks.
3. **RDNA deterministic inference fails at startup** — batch-invariant matmul needs 99 KB LDS vs 64 KB available on gfx1151 ([#48968](https://github.com/sgl-project/sglang/issues/48968)).
4. **CI infrastructure at risk** — H100 PR jobs wait ~12h; per-PR H100 work up ~33% in one week ([#59004](https://github.com/sgl-project/sglang/issues/59004)). Mitigation PRs open ([#59515](https://github.com/sgl-project/sglang/pull/59515), [#59516](https://github.com/sgl-project/sglang/pull/59516)).
5. **Flaky CI tracker** — high-volume flake/concurrency tracker remains the busiest issue ([#42752](https://github.com/sgl-project/sglang/issues/42752)); CI maintenance mode process documented ([#21065](https://github.com/sgl-project/sglang/issues/21065)).
6. **HiCacheFile flat-dir ENOSPC at scale** — millions of pages in one directory; closed ([#28653](https://github.com/sgl-project/sglang/issues/28653)).
7. **NGRAM trie edge cases** — capacity==max depth causes invalid free/abort ([#36495](https://github.com/sgl-project/sglang/issues/36495)); `SGLANG_NGRAM_FORCE_GREEDY_VERIFY` did not force greedy verify ([#43931](https://github.com/sgl-project/sglang/issues/43931)). Both closed.
8. **PP + EAGLE/MTP crash** on block-verification/rejection-sampling (relay drops `draft_probs`); closed ([#45162](https://github.com/sgl-project/sglang/issues/45162)).

## 6. What This Means for Application Developers
- **Structured output + tools remain the sharp edge.** If you rely on JSON-schema-constrained tool calling (e.g. Codex `--output-schema`), test against your target model — Kimi-K3 hard-fails, DeepSeek/glm47 may silently drop calls ([#47167](https://github.com/sgl-project/sglang/issues/47167)). A grammar-driven drafting RFC ([#57870](https://github.com/sgl-project/sglang/issues/57870)) may eventually improve both correctness and latency here.
- **Agent/gateway integration is maturing.** The sgl-router loopback mode over `sglang.api.v1` moves toward first-class external gateway support (e.g. llm-d Coordinator) ([#55024](https://github.com/sgl-project/sglang/issues/55024)) — relevant if you front SGLang with a custom router.
- **Multimodal pipelines are getting faster and more uniform**, with parallel feature ingestion, fused vision rotary, and a consolidated Qwen3-VL stack ([#59345](https://github.com/sgl-project/sglang/pull/59345), [#26398](https://github.com/sgl-project/sglang/pull/26398), [#53493](https://github.com/sgl-project/sglang/pull/53493)).
- **Speculative decoding and structured output are converging**; if you use EAGLE top-k=1, the opt-in no-broadcast verify path can shave TP communication cost ([#56677](https://github.com/sgl-project/sglang/pull/56677)).
- **CI queue latency may affect your PR velocity** if you contribute upstream; expect staggered runner allocation until the H100 offload proposals land ([#59004](https://github.com/sgl-project/sglang/issues/59004)).

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-19

## 1. Today's Highlights
A busy day on the infrastructure side: the tree split `test-backend-ops.cpp` into per-op-group files ([#35075](https://github.com/ggml-org/llama.cpp/pull/35075)) and landed a Jinja `dictsort` fix ([#35099](https://github.com/ggml-org/llama.cpp/pull/35099)) in ongoing release builds. Meanwhile, a wave of post-#34202 perf regressions is surfacing across ROCm, Vulkan, and multi-GPU MTP setups, with `LLAMA_SHARE_COMPUTE_BUFFERS=0` serving as a known workaround. A new CUDA load-time Q3_K→Q8_0 upcast for MMQ MMA paths ([#35144](https://github.com/ggml-org/llama.cpp/pull/35144)) and a cluster of Adreno OpenCL coopmat optimizations ([#35146](https://github.com/ggml-org/llama.cpp/pull/35146), [#35166](https://github.com/ggml-org/llama.cpp/pull/35166)) target throughput improvements.

## 2. Releases & Breaking Changes
**New builds (last 24h):**
- **b13468** — Jinja: fix `dictsort` to return a list of tuples ([#35099](https://github.com/ggml-org/llama.cpp/pull/35099))
- **b13467** — tests: split `test-backend-ops` into one file per op group ([#35075](https://github.com/ggml-org/llama.cpp/pull/35075))
- **b13465** — ggml-hip: compress embedded device code by default ([#35094](https://github.com/ggml-org/llama.cpp/pull/35094)) — reduces build size for 23-GPU-target releases (was ~2.1 GB uncompressed in `.hip_fatbin`); worth verifying downstream tooling that inspects raw embedded HIP code.

No documented API breaks; release versioned as 1.2.0-dev in recent builds.

## 3. New Model & Hardware Support
- **KLM-1.6-Chat** — GGUF conversion + inference support added ([#33530](https://github.com/ggml-org/llama.cpp/pull/33530)); runs on Intel/CPU with Q8_0 / Q4_K_M, hybrid graph.
- **NemoChonk tensor parallelism** — `-sm tensor` now enabled, including recurrent layer handling ([#35165](https://github.com/ggml-org/llama.cpp/pull/35165)).
- **Gemma 3 layer inputs** — `t_layer_inp` is now populated at each layer, unblocking DFlash speculative decoding ([#35167](https://github.com/ggml-org/llama.cpp/pull/35167)).
- **Muse Glimmer** — video frame sampling fix to match HF Transformers ([#35170](https://github.com/ggml-org/llama.cpp/pull/35170)).
- **CUDA MMQ** — lossless Q3_K (16-block) → Q8_0 (32-block) conversion on load enables faster tensor-core paths on NVIDIA/CDNA; explicitly skipped on RDNA ([#35144](https://github.com/ggml-org/llama.cpp/pull/35144)).
- **Adreno 850 (OpenCL)** — coopmat GEMM for attention KQ/KQV and MoE, fused flash-attention for DK=DV=128, widened K=256 admission for MTP drafters, and new decode GEMV work ([#35146](https://github.com/ggml-org/llama.cpp/pull/35146), [#35166](https://github.com/ggml-org/llama.cpp/pull/35166), [#30414](https://github.com/ggml-org/llama.cpp/pull/30414), [#34612](https://github.com/ggml-org/llama.cpp/pull/34612)).

## 4. Performance & Optimization
**Landed / in progress:**
- **HIP build size**: device code compressed by default — 2.1 GB → substantially smaller `.hip_fatbin` ([#35094](https://github.com/ggml-org/llama.cpp/pull/35094)).
- **Vulkan MUL_MAT epilogue** replaces hand-fused mul_mat+add/scale paths ([#35040](https://github.com/ggml-org/llama.cpp/pull/35040)); Vulkan `get_rows` gains a 32×16 shape + vec4 for short rows (Qwen4) ([#34419](https://github.com/ggml-org/llama.cpp/pull/34419)).
- **OpenCL decode GEMV** work: q4_0/q4_K split-K, tiled q4_K/q6_K heads, f16 GEMV for f32 weights ([#35166](https://github.com/ggml-org/llama.cpp/pull/35166)).
- **RFC open**: faster ggml-cpu flash-attention decode for quantized KV with GQA/multi-seq ([#34862](https://github.com/ggml-org/llama.cpp/issues/34862)).

**Regressions to track (see next section):** ~42% ROCm token-gen drop, ~2× slowdown on multi-GPU MTP tensor split, and MTP + Metal net losses.

## 5. Stability & Regressions
Ranked by severity:

1. **[OPEN][bug] Vulkan coopmat1 `FLASH_ATTN_EXT` yields wrong results (`-FLT_MAX`) for partial KV tiles since #33800** — correctness bug, most severe. [#35067](https://github.com/ggml-org/llama.cpp/issues/35067)
2. **[OPEN][bug] ~42% token-generation regression on ROCm from #34202 (build b13338)** — large perf cliff on AMD. [#35137](https://github.com/ggml-org/llama.cpp/issues/35137)
3. **[OPEN][bug] ~2× slower generation + ~50% GPU util with MTP + `--split-mode tensor` on 2 GPUs since #34202** — workaround: `LLAMA_SHARE_COMPUTE_BUFFERS=0`. [#34943](https://github.com/ggml-org/llama.cpp/issues/34943)
4. **[OPEN][bug] Speculative decoding (draft-mtp / draft-dspark) diverges from vanilla greedy output on quantized targets** — long-running (since Jul 2026), 45 comments. [#25618](https://github.com/ggml-org/llama.cpp/issues/25618)
5. **[OPEN][bug] draft-mtp roughly halves prompt processing on multi-GPU layer split (single GPU OK)**. [#27428](https://github.com/ggml-org/llama.cpp/issues/27428)
6. **[OPEN][bug] draft-model spec decode 2.2–2.4× slower on Qwen3.5 Gated DeltaNet hybrid, CUDA** — non-hybrid control only loses 10–18%. [#32776](https://github.com/ggml-org/llama.cpp/issues/32776)
7. **[CLOSED][bug] MTP speculative decoding degrades throughput on Metal — net loss at every config**. [#23752](https://github.com/ggml-org/llama.cpp/issues/23752)
8. **[OPEN][bug] SYCL: oneDNN BF16 GEMM not run-to-run deterministic; greedy outputs differ (self-KLD 0.008)**. [#33941](https://github.com/ggml-org/llama.cpp/issues/33941)
9. **[OPEN][bug] Vulkan all-NaN logits on Radeon 680M; gone with integer dot product disabled**. [#31509](https://github.com/ggml-org/llama.cpp/issues/31509)
10. **[OPEN][bug] Compile failures**: CUDA `internal-ops.cu` since b13379 ([#34981](https://github.com/ggml-org/llama.cpp/issues/34981)); Vulkan build ([#35054](https://github.com/ggml-org/llama.cpp/issues/35054)).
11. **[OPEN][bug] Server slot erase doesn't clear `--cache-ram` prompt cache** — stale prompt restored after erase. [#32048](https://github.com/ggml-org/llama.cpp/issues/32048)
12. **[OPEN][bug] OpenVINO GPU: ~35 MB/request memory growth, never plateaus**. [#31129](https://github.com/ggml-org/llama.cpp/issues/31129)
13. **[OPEN][bug] OpenVINO low TG throughput** on B580. [#27682](https://github.com/ggml-org/llama.cpp/issues/27682)
14. **[OPEN][bug] `--moe-cache-fit` keeps all experts on GPU when unrelated `-ot` is set → OOM** ([#35042](https://github.com/ggml-org/llama.cpp/issues/35042)); **Misc. bug: wrong `-hf` help text** ([#33151](https://github.com/ggml-org/llama.cpp/issues/33151)).
15. **[OPEN][bug] Performance regression after #34202 reported independently** ([#35004](https://github.com/ggml-org/llama.cpp/issues/35004)).
16. **Meta/Metal FFI**: `GGML_LOG_CONT` usage being trimmed in Vulkan backend to make `llama_log_set` forwarding viable ([#34915](https://github.com/ggml-org/llama.cpp/pull/34915)).

## 6. What This Means for Application Developers
- **Avoid `--split-mode tensor` with MTP on multi-GPU** until the #34202 fallout settles; set `LLAMA_SHARE_COMPUTE_BUFFERS=0` as a stopgap.
- **AMD (ROCm) users** should pin to a build before b13338 or wait for the ~42% regression fix; benchmark token gen after upgrading.
- **Vulkan on cooperative-matrix hardware**: validate speculative decoding / FA-ext paths — partial-KV-tile results are currently incorrect on coopmat1.
- **Speculative decoding remains fragile on quantized targets and hybrid models** (Gated DeltaNet, MTP, dspark). Don't rely on greedy-equivalence guarantees between speculative and vanilla runs; regression-test per model.
- **Server operators**: slot erase does not clear the RAM prompt cache — treat erase as non-purge and audit for cross-session prompt leakage.
- **Mobile/edge (Adreno 850)** is the most actively optimized backend right now; if you ship on Snapdragon-class GPUs, the new coopmat kernels (attention, MoE, decode GEMV) are worth evaluating in the next builds.
- **Build-size sensitive pipelines (HIP/ROCm packaging)** should re-measure artifact sizes after b13465; the compression is transparent at runtime but changes the shape of `.hip_fatbin`.
- **Tooling/integration authors** consuming logs via `llama_log_set`: the Vulkan-side cleanup ([#34915](https://github.com/ggml-org/llama.cpp/pull/34915)) will improve multi-line log emission fidelity.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-19

## Today's Highlights
No releases shipped in the last 24h, but the PR queue is active: the biggest item is a major new MLX model family landing (Mistral's NemoChonk, PR #20649), alongside a multi-fix patch for FP8/CUDA/GGUF edge cases (#20670) and improved handling of literal control tokens in chat templates (#20661). Stability remains the dominant theme on the issue tracker, with concurrent CUDA failures reported on both DGX Spark (Blackwell-class) and RTX 5060 Laptop hardware.

## Releases & Breaking Changes
None in the last 24h.

## New Model & Hardware Support

- **[PR #20649] mlxrunner: add NemoChonk (Mistral 5) with quantized trunk import** — Adds support for Mistral's NemoChonk family (Nano 95B-A7B, Flash 422B-A24B) via MLX, with hybrid Gated DeltaProduct linear attention, sparse MQA + DSA indexer, and latent shortcut MoE. Imports native Mistral `params.json` / `tekken.json` / consolidated checkpoints. *Note: this PR is currently CLOSED; follow-up review work continues in [#20663](https://github.com/ollama/ollama/pull/20663).*
  https://github.com/ollama/ollama/pull/20649
- **[Issue #20600] Model request: Add Clef 2 to Ollama Cloud** — Community request to add Cloudflare's Clef 2 (Apache 2.0 decision model, released 2026-12-11 on Workers AI / Hugging Face).
  https://github.com/ollama/ollama/issues/20600
- **[Issue #18672] Intel UHD 0x4626 not detected by Vulkan backend on Windows** — Filed against 0.34.4. Windows Vulkan sees the iGPU, but Ollama's bundled `llama-server.exe` reports zero devices. Now CLOSED, but worth noting for users on Intel NUC 12 / i5 class hardware.
  https://github.com/ollama/ollama/issues/18672

## Performance & Optimization

- **[PR #20663] nemochonk: address review follow-ups** — Sparse attention past the indexer's top-k now runs through the indexed attention kernel over each query's selected keys, so no backend materializes an `[L, K]` mask or score tensor on long prefills. Meaningful memory savings on long-context prefill for NemoChonk models.
  https://github.com/ollama/ollama/pull/20663
- **[PR #16244] llm: raise the completion scanner buffer to 8MB** (CLOSED) — Lifts the `bufio.Scanner` cap on individual SSE lines from 512KB to 8MB, preventing mid-stream aborts on long-context responses and large tool-call payloads. *Closed at time of writing — worth tracking whether it lands elsewhere.*
  https://github.com/ollama/ollama/pull/16244
- **[PR #19419] server: give MLX loads the llama-server memory pre-flight** — Fixes #19417, where MLX models (e.g. `qwen3.8:27b` nvfp4) were booked at VRAM-based default contexts (262,144 on M5 Max/128GB) far beyond what the runner could actually allocate. Adds a pre-flight check analogous to llama-server's.
  https://github.com/ollama/ollama/pull/19419
- **[PR #20590] mlxrunner: draft the next block behind a lone verification** (CLOSED) — DFlash speculative decoding pipelines the next proposal immediately behind the verify pass, keeping the accepted-count mask resident on the GPU.
  https://github.com/ollama/ollama/pull/20590

## Stability & Regressions

Ranked by severity:

1. **[Issue #20655] Intermittent CUDA crash in `fattn-mma-f16.cuh` on RTX 5060 Laptop; `OLLAMA_FLASH_ATTENTION=0` does not reliably disable flash attention** — Highest severity: a documented env-var escape hatch fails, so users have no working mitigation on Blackwell consumer hardware. Model: `gemma4:12b` (multimodal). No fix PR yet.
   https://github.com/ollama/ollama/issues/20655

2. **[Issue #20628] Intermittent CUDA failure running `nemotron-3-nano:4b` on DGX Spark** — HTTP 500 with CUDA illegal memory access and Xid 31 after subsequent requests; inference currently paused for the reporter. Causal layer unidentified. No fix PR yet.
   https://github.com/ollama/ollama/issues/20628

3. **[Issue #20666] Windows uninstaller never finishes** — `unins000.exe` loops on repeated `taskkill`/`timeout 5` blocks because `[UninstallRun]` entries lack `RunOnceId`. **Fix PR #20667 is open** (deduplicates entries across upgrades).
   https://github.com/ollama/ollama/issues/20666 · https://github.com/ollama/ollama/pull/20667

4. **[Issue #18419] `/api/codex/v1/responses` silently returns empty completion for `previous_response_id` tool follow-up** — Follow-up with valid `function_call_output` returns HTTP 200 with empty `output_text` and zero token counts. Breaks Codex-style agent loops. Open since Sept; no fix PR.
   https://github.com/ollama/ollama/issues/18419

5. **[Issue #20669] `Qwen3.8:27b-mlx` no longer works on 24GB Macbooks** — Regression on M5 Pro 24GB and M2 Air 24GB after model update. Likely related to the memory pre-flight gap addressed by PR #19419.
   https://github.com/ollama/ollama/issues/20669

6. **[Issue #20612] `OLLAMA_HOST` with uppercase scheme gets wrong default port** — `HTTPS://` falls through to port 11434 instead of 443 due to case-sensitive scheme comparison in `envconfig/config.go`. Config parsing bug; no fix PR.
   https://github.com/ollama/ollama/issues/20612

7. **[Issue #20654] `Error: prediction aborted, token repeat limit reached`** — Reproducible on a reasoning/generation query; model collapses into a long token-repeat loop. Open.
   https://github.com/ollama/ollama/issues/20654

8. **[Issue #17251] Incorrect VRAM usage shown by `ollama ps`** — Reported 23 GB vs. actual `rocm-smi` allocation when using an `mtp-accelerator` model. Cosmetic but affects capacity planning on ROCm.
   https://github.com/ollama/ollama/issues/17251

Also closed today: **PR #20662** (skip browser signin on headless Linux / SSH) and **PR #16374** (docs: fix web-search JS examples).
https://github.com/ollama/ollama/pull/20662 · https://github.com/ollama/ollama/pull/16374

## What This Means for Application Developers

- **Tool-calling parsers are the active risk surface.** PR #20643 keeps literal `<tool_call>` markup inside message text from being misparsed as an actual tool call — directly relevant if you're building agents that inject tool-call markup into prompts or reasoning traces. Meanwhile #18419 shows the Responses API's `previous_response_id` chaining is unreliable for tool follow-ups: return-value handling will silently produce empty completions. If you use that endpoint, validate `output_text` non-emptiness in production.
- **MLX is where model velocity is happening.** NemoChonk brings Mistral 5, Gated DeltaProduct attention, and MoE to the MLX path — but the memory pre-flight fix (#19419) has not yet landed, so on Apple Silicon prefer conservative context settings for very large models.
- **Don't rely on `OLLAMA_FLASH_ATTENTION=0` as a Blackwell mitigation.** Issue #20655 shows the flag isn't honored reliably; pin known-good versions if you're on RTX 50-series.
- **ROCm VRAM reporting is misleading.** If you're capacity-planning on AMD accelerators, cross-check `ollama ps` against `rocm-smi` (#17251).
- **Windows fleet operators:** track #20666/#20667 before scheduling upgrades — the uninstaller loop can leave you mid-upgrade.

---

*Sources: all items link to github.com/ollama/ollama as cited above.*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-19

## 1. Today's Highlights
Release activity is dominated by backports across the LTS, RC, and stable lines: the same Gemini version-gating refactor landed on `lts/1.108.x`, `rc/1.115.0`, and `stable/1.114.x` via PRs [#59827](https://github.com/BerriAI/litellm/pull/59827), [#59826](https://github.com/BerriAI/litellm/pull/59826), and [#59535](https://github.com/BerriAI/litellm/pull/59535) — a sign maintainers are hardening behavior differences rather than shipping new surface area. Separately, spend and budget correctness continues to be the single largest source of high-severity bugs: four of the top issues updated today concern spend bypass, stale counters, or cost misattribution ([#26672](https://github.com/BerriAI/litellm/issues/26672), [#27735](https://github.com/BerriAI/litellm/issues/27735), [#48398](https://github.com/BerriAI/litellm/issues/48398), [#34238](https://github.com/BerriAI/litellm/issues/34238)). New experimental gating for reconciliation and alerting features was proposed on both `main` and `stable/1.114.x` ([#59817](https://github.com/BerriAI/litellm/pull/59817), [#59822](https://github.com/BerriAI/litellm/pull/59822)).

## 2. Releases & Breaking Changes
- **v1.116.0-dev.1** — development release ([release](https://github.com/BerriAI/litellm/releases)). Cosign verification required; see release notes for the `cosign verify` invocation.
- **v1.115.0-rc.2** — release candidate on the 1.115 line.
- **v1.114.1** — stable patch. Backports on this line include experimental feature gating ([#59822](https://github.com/BerriAI/litellm/pull/59822)).
- **v1.113.7**, **v1.112.9** — maintenance patches.
- **v1.108.33 (LTS)** — the `lts` image tag now points here; pull `ghcr.io/berriai/litellm:lts` to stay current.
- **Breaking/behavioral changes in flight (not yet released):**
  - [#59624](https://github.com/BerriAI/litellm/pull/59624) `fix(proxy)`: the proxy now strips top-level `user_api_key_*` fields from request bodies — a batch-create body can no longer set the end user recorded in spend rows.
  - [#56423](https://github.com/BerriAI/litellm/pull/56423) `fix(responses)!`: a non-streamed Responses call that returns a provider 200 `failed` body will now raise a mapped error (e.g. context window), restoring fallback behavior. This changes error semantics for callers that previously saw 200-with-failed-body.
  - [#59080](https://github.com/BerriAI/litellm/pull/59080) / [#59817](https://github.com/BerriAI/litellm/pull/59817) `feat(proxy)!`: spend reconciliation and prompt-cache alerts are hidden behind independent, off-by-default experimental flags.

## 3. New Model & Hardware Support
- **0G Private Computer** ([#52499](https://github.com/BerriAI/litellm/pull/52499)) — adds `0g/<model>` as a named OpenAI-compatible provider covering chat, responses, and messages. TEE-hosted models can now be addressed directly rather than via custom OpenAI endpoints.
- **Articul8 Bivia (dec-1)** ([#57962](https://github.com/BerriAI/litellm/pull/57962)) — first-class registration for `/v1/decisions` and `/v1/systemone`.
- **Gemini version gating refactor** ([#59507](https://github.com/BerriAI/litellm/pull/59507), [#59522](https://github.com/BerriAI/litellm/pull/59522); backports [#59826](https://github.com/BerriAI/litellm/pull/59826), [#59827](https://github.com/BerriAI/litellm/pull/59827)) — version-gated request behavior is now read from `gemini_` flags on the model cost map row first, with name-based inference as a fallback. This is the correct path for adding new Gemini generations without a name-pattern patch.
- **Bedrock Sonnet 4.6 thinking** ([#59535](https://github.com/BerriAI/litellm/pull/59535)) — `clear_thinking` effort is rounded **up** to a level Sonnet 4.6 accepts. Previously an `xhigh` effort produced a 400 when the thinking budget was ≥8192.

## 4. Performance & Optimization
- **Response cache key normalization** ([#53220](https://github.com/BerriAI/litellm/pull/53220)) — two clients sending the same chat payload with differing key order (`role`/`content` swapped) now hit the same cache entry instead of triggering duplicate model calls. This is a direct cost and latency win on high-fanout workloads; message order in the conversation is preserved.
- **OTel v2 per-key Arize AX projects** ([#59204](https://github.com/BerriAI/litellm/pull/59204)) — a virtual key or team can now target its own project within a shared Arize AX space, letting many keys share one space without trace cross-contamination. Multi-tenant observability without a proxy per tenant.
- No throughput, kernel, quantization, or memory-footprint changes landed in this window.

## 5. Stability & Regressions
Ranked by severity:

- **Critical — budget enforcement bypass.** [#26672](https://github.com/BerriAI/litellm/issues/26672) (OPEN, 23 comments): on proxy v1.82.3, `max_budget` is not enforced for keys or users even when spend exceeds budget. Still open months after filing.
- **Critical — 1,000,000× cost overbilling.** [#48398](https://github.com/BerriAI/litellm/issues/48398) (OPEN): provider-reported `usage.cost` is trusted as USD without validation in `cost_calculator.py`, producing six-figure overbilling on OpenAI-compatible providers that report cost in non-USD units.
- **High — router returns `null` after successful fallback.** [#43165](https://github.com/BerriAI/litellm/issues/43165) (CLOSED): non-streaming primary timeout followed by a healthy fallback returned HTTP 200 with a `null` body. Affects any agent relying on fallback correctness; now closed.
- **High — Prisma engine crash loop.** [#26886](https://github.com/BerriAI/litellm/issues/26886) (OPEN, 21 comments, 12 👍): periodic proxy pod instability from the Prisma query engine process dying. Highest community signal in the open set.
- **High — `/v1/messages` to Bedrock keeps generating after client disconnect** ([#57987](https://github.com/BerriAI/litellm/issues/57987)) and **bills a cache-blind estimate on disconnect** ([#56850](https://github.com/BerriAI/litellm/issues/56850)). `${ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS=0}` has no effect — you pay for the full `max_tokens` of abandoned streams.
- **High — stale spend causes false `BudgetExceededError`** ([#27735](https://github.com/BerriAI/litellm/issues/27735), [#36926](https://github.com/BerriAI/litellm/issues/36926), [#34238](https://github.com/BerriAI/litellm/issues/34238)). Multiple paths: Redis clean-miss falls back to per-pod stale spend, TTL expiry mid-batch, and cross-pod counter divergence. Manifests as 429s under sustained load and self-heals in ~2 minutes.
- **Medium — `tpm_limit` never refills without Redis** ([#47340](https://github.com/BerriAI/litellm/issues/47340), CLOSED): in-memory cache treats `tpm_limit` as a fixed budget until `/key/update`, permanently locking out a key.
- **Medium — Gemini image requests write no SpendLogs row** ([#49567](https://github.com/BerriAI/litellm/issues/49567), CLOSED): HTTP 200 with full usage, but silent spend-log skip — untracked cost.
- **Medium — MCP auto-execute hijacks client-side tools** ([#37031](https://github.com/BerriAI/litellm/issues/37031)): `require_approval: "never"` on an MCP tool steals `tool_use` blocks sent by Claude Code and similar agentic clients, breaking all non-MCP tools with "Error executing tool".
- **Medium — Anthropic OAuth token leakage to third-party `api_base`** ([#42172](https://github.com/BerriAI/litellm/issues/42172)): `anthropic/<model>` with a third-party `api_base` forwards the client's Claude subscription OAuth token rather than the deployment's configured `api_key`, regardless of `forward_llm_provider_auth_headers`. Filed as a public security report.
- **Medium — Presidio PII unmasking gaps** ([#31950](https://github.com/BerriAI/litellm/issues/31950)) and **cross-message token collision** ([#31959](https://github.com/BerriAI/litellm/issues/31959)): placeholders are not restored in `tool_calls[].function.arguments`, and per-message numbering corrupts unmasking on multi-message requests.
- **Low — `token_counter` rejects image `detail: "original"`** ([#47327](https://github.com/BerriAI/litellm/issues/47327)): pre-call context-window checks log ERROR and are skipped.
- **Fix PRs landed today:** Bedrock region resolution for plain `model_id` ([#57912](https://github.com/BerriAI/litellm/pull/57912)), audio_speech health-check voice preservation ([#59642](https://github.com/BerriAI/litellm/pull/59642)), unsupported `output_config.effort` dropping under `drop_params` ([#59644](https://github.com/BerriAI/litellm/pull/59644)), prompt-template request settings on sync completion ([#57395](https://github.com/BerriAI/litellm/pull/57395)), transcription segment/word preservation through guardrails ([#57903](https://github.com/BerriAI/litellm/pull/57903)), Cisco AI Defense per-message masking on tool-call turns ([#59633](https://github.com/BerriAI/litellm/pull/59633)), and guardrail UI badge correctness ([#59490](https://github.com/BerriAI/litellm/pull/59490)).

## 6. What This Means for Application Developers
- **Do not rely on `max_budget` as a hard stop.** [#26672](https://github.com/BerriAI/litellm/issues/26672) is unresolved. If you meter end-user spend, enforce a second ceiling in your own application layer and reconcile against `/key/info` rather than trusting the proxy's `BudgetExceededError` as a concurrency-safe gate.
- **Validate provider-reported cost before it reaches your billing.** [#48398](https://github.com/BerriAI/litellm/issues/48398) means OpenAI-compatible providers returning `usage.cost` in cents or tokens will be treated as USD. Configure explicit `input_cost_per_token`/`output_cost_per_token` for any custom endpoint, and be aware that wildcard BYOK routes can have their custom pricing silently overwritten on model-cost-map reload ([#30081](https://github.com/BerriAI/litellm/issues/30081)).
- **Disconnect handling on Bedrock is a cost leak.** If you build agents that cancel streams on timeout or user abort, [#57987](https://github.com/BerriAI/litellm/issues/57987) and [#56850](https://github.com/BerriAI/litellm/issues/56850) mean the upstream continues to `max_tokens` and is billed. Cap `max_tokens` conservatively for Bedrock Claude routes and audit your abort paths.
- **MCP + agentic clients need careful ordering.** If you proxy Claude Code, Roo Code, or similar through LiteLLM with MCP tools set to `require_approval: "never"`, expect client-side tool calls to be intercepted ([#37031](https://github.com/BerriAI/litellm/issues/37031)). Scope MCP tools to dedicated model groups rather than mixing them with client-tool traffic.
- **Gemini and Bedrock compatibility is improving but requires current versions.** The `gemini_` cost-map flag refactor ([#59507](https://github.com/BerriAI/litellm/pull/59507)) and Bedrock region/effort fixes ([#57912](https://github.com/BerriAI/litellm/pull/57912), [#59535](https://github.com/BerriAI/litellm/pull/59535)) are landing across the LTS, RC, and stable branches — if you pin to LTS 1.108.x, pull ≥ 1.108.33.
- **Enable the cache key-order normalization.** [#53220](https://github.com/BerriAI/litellm/pull/53220) is a free win if you have multiple client SDKs emitting structurally identical payloads with different key ordering; expect cache hit-rate improvement with no config change.
- **Plan for experimental feature gating.** [#59817](https://github.com/BerriAI/litellm/pull/59817) moves spend reconciliation and prompt-cache alerts behind off-by-default flags. If you depend on those alerts in staging, verify the flag is set before upgrading to 1.114.x or 1.116.x.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-19

## Today's Highlights
Unsloth shipped **v0.1.937-beta**, a large "Connect Apps" release that adds direct integration with 26 external apps (GitHub, Notion, Linear, Google Workspace, Telegram, and more), `@mention` skills in chat, 11 Christmas/Winter themes, and 100+ cumulative bug fixes across training, UI/UX, reload, and inference. The issue tracker remains dominated by AMD/ROCm edge cases and desktop-app stability, while PR traffic this cycle is heavily weighted toward Studio's MCP connector layer (OAuth, pagination, partial-read handling). Several kernel-level correctness bugs in SwiGLU/GEGLU and NF4 paths were closed, which is worth noting for anyone calling those kernels directly.

---

## Releases & Breaking Changes
- **v0.1.937-beta — Connect Apps + Christmas Themes 🎄**
  - 26 apps connectable directly to Unsloth (GitHub, Notion, Linear, Google Workspace, Telegram, etc.)
  - `@mention` skill invocation in chat; 11 Christmas/Winter themes
  - 100+ bug fixes (training, UI, UX, reload, inference); faster inference
  - *(No migration notes or config-breaking changes called out in the release summary.)*
- **Release workflow fix (PR #24398, CLOSED)** — Discord announcement now fires *after* desktop binaries are attached rather than on `release: published`. No user-facing impact, but explains timing of release notifications: https://github.com/unslothai/unsloth/pull/24398

---

## New Model & Hardware Support
- **Mistral 5 Nano / Flash support request (Issue #24343, CLOSED)** — Requested and closed same day; Mistral 5 Nano (7B active) noted as sitting on the open-weights Pareto frontier. Suggests support may be landing: https://github.com/unslothai/unsloth/issues/24343
- **Jais-3-0.9B (K2 Horizon architecture) (Issue #24131, OPEN)** — Support question raised; no confirmation yet: https://github.com/unslothai/unsloth/issues/24131
- **Strata engine integration proposal (Issue #16626, OPEN, 18 👍)** — Request for optional native MoE-streaming inference engine in Unsloth Studio targeting AMD; explicitly framed as additive to llama.cpp/vLLM: https://github.com/unslothai/unsloth/issues/16626
- **Basalt Tech (Issue #23832, OPEN)** — User reports ~2x speedup offloading to Basalt vs. native Unsloth on a 5090; asks for native technique adoption: https://github.com/unslothai/unsloth/issues/23832
- **Xcode MCP connector request (Issue #24238, OPEN)** — Wants Xcode as a first-class "Connected app" instead of custom connection: https://github.com/unslothai/unsloth/issues/24238

---

## Performance & Optimization
- **"Faster inference"** landing in v0.1.937-beta (no benchmark numbers disclosed in release notes): https://github.com/unslothai/unsloth/releases
- **Studio model picker / chat switching / GGUF variant listing (PR #24402, OPEN)** — Nine independent optimizations (one commit each), behavior-preserving, benchmarked on generated libraries of 300 repos: https://github.com/unslothai/unsloth/pull/24402
- **Qwen3.8 27B llama.cpp performance regression (Issue #21835, OPEN)** — Degraded performance on newer Unsloth versions traced upstream to llama.cpp issue #33883: https://github.com/unslothai/unsloth/issues/21835
- **Inkling 2 Metal decode regression (Issue #24213, OPEN)** — Decode attention falls back to CPU on Metal since llama.cpp b12966; 2x–5x slower generation on Apple Silicon: https://github.com/unslothai/unsloth/issues/24213
- **Vulkan iGPU carve-out fix (PR #24463, CLOSED)** — AMD APUs with BIOS-reserved GPU memory were running most of a model on CPU after the 2026-12-18 update (e.g. 128 GB Ryzen AI MAX+ 395 with 96 GB reserved): https://github.com/unslothai/unsloth/pull/24463

---

## Stability & Regressions

**Critical — kernel correctness / silent memory corruption (all CLOSED, fixed):**
- **SwiGLU/GEGLU Triton kernels omit contiguity checks (Issue #23696)** — Non-contiguous inputs (e.g. `gate_up.chunk(2, dim=-1)`) silently corrupted, overwriting adjacent memory slices in backward: https://github.com/unslothai/unsloth/issues/23696
- **`fast_gemv` / `dequantize_nf4` with `out=` omit `out.is_contiguous()` validation (Issue #23697)** — Silent corruption of non-contiguous outputs and adjacent GPU memory: https://github.com/unslothai/unsloth/issues/23697
- **`int4_packed` cache keyed only on `packed.data_` (Issue #23695)** — Omits `scale`/`zero_point`/`g_idx`, serving **stale weights on update/reload**; plus non-contiguous `out`/`packed` corruption: https://github.com/unslothai/unsloth/issues/23695

**High — platform-specific training/backend:**
- **R9700 (gfx1201) GPU memory access fault mid-training when `lora_dropout > 0` (Issue #22051, CLOSED)** — Works with dropout 0; LoRA example from Studio's API page reproduces: https://github.com/unslothai/unsloth/issues/22051
- **ROCm/gfx1151 `--fit on` over-plans device memory on 64 GB Strix Halo APU (Issue #18316, OPEN)** — Plans ~52 GiB; system RAM climbs 43→57 GB while VRAM still shows ~9 GB free: https://github.com/unslothai/unsloth/issues/18316

**Medium — desktop app / connectors:**
- **Remote Unsloth auto-compaction never triggers (Issue #24295, CLOSED)** — Threshold sized from local GGUF context (1,048,576) instead of served 200,192 window; overflow retry overshoots; manual compaction ignored: https://github.com/unslothai/unsloth/issues/24295
- **Model download not completing on Windows 11 / RTX 2060 Super (Issue #23474, OPEN):** https://github.com/unslothai/unsloth/issues/23474
- **Images/videos cannot be attached in newest desktop update — Explorer dialog won't open (Issue #24233, OPEN):** https://github.com/unslothai/unsloth/issues/24233
- **RAG linked-folder PDF OCR loop blocks backend and breaks model loading (Issue #23705, CLOSED)** — Regression since v0.1.932-beta with scanned PDFs and no Tesseract: https://github.com/unslothai/unsloth/issues/23705
- **Sign-in popups blocked for imported MCP apps in Safari (PR #24447, OPEN)** — Also fixes OAuth scope/resource dropping on Codex imports (PR #24449): https://github.com/unslothai/unsloth/pull/24447
- **Blender MCP menu crash on Linux with animations (PR #24465, OPEN)** — React error #185: https://github.com/unslothai/unsloth/pull/24465
- **Qwen4 vision chats ignore "Thinking Off" (PR #24475, OPEN)** — Now answers directly and reuses cached image prompts: https://github.com/unslothai/unsloth/pull/24475
- **`@name` + TAB inserts skill mention twice (Issue #24230, CLOSED)** — Regression in v0.1.936-beta: https://github.com/unslothai/unsloth/issues/24230
- **Keyless API rejects `POST /v1/audio/speech` (Issue #24253, CLOSED):** https://github.com/unslothai/unsloth/issues/24253
- **Non-consensual 2.6 GB/day network activity reported (Issue #24211, OPEN)** — GitHub downloads with zero models and all tools off; needs triage: https://github.com/unslothai/unsloth/issues/24211
- **JSON-string tool arguments in Llama 3.x / Qwen 2.5 templates (Issue #24286, CLOSED)** — Extends #18848: https://github.com/unslothai/unsloth/issues/24286

---

## What This Means for Application Developers
- **The Connect Apps release is the headline for agent builders.** 26 native connectors plus `@mention` skills turn Unsloth Studio into a more complete MCP-style gateway. If you're building agent workflows, evaluate the new connector layer — but note the active OAuth/pagination bug cluster (PRs #24447–#24465) landing in the same cycle, so pin versions and test sign-in flows.
- **Kernel fixes matter if you call `unsloth.kernels` directly.** The three closed bugs (#23695–#23697) involved *silent* numerical corruption and stale-weight cache hits — not crashes. If you're on a release before the fix, add explicit `.contiguous()` calls and verify weight reloads after quantization updates.
- **AMD/ROCm users should be cautious with non-default configs.** `lora_dropout > 0` on gfx1201 was a hard GPU fault, and APU memory planning (`--fit on`) remains unreliable. If you run multi-tenant AMD inference, pin known-good versions and monitor issue #18316.
- **Watching the upstream llama.cpp thread pays off.** Both the Qwen3.8 27B throughput regression and the 2x–5x Metal decode slowdown originate upstream, not in Unsloth. Budget for periodic llama.cpp version pinning.
- **Remote/hybrid serving needs attention.** The auto-compaction fix (#24295) reveals that Unsloth Studio was mis-sizing context windows when pointed at remote servers — validate your compaction thresholds against the *served* context length, not the local GGUF metadata.
- **Consider formalizing the Strata and Basalt proposals.** Both are open feature requests with concrete performance/architecture arguments (MoE streaming for AMD; ~2x on 5090). If either matches your deployment profile, adding a 👍 or use case to #16626 / #23832 helps prioritize.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*