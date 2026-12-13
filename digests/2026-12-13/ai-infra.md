# AI Infrastructure Digest 2026-12-13

> Generated: 2026-12-13 09:04 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project AI Infrastructure Comparison Report
**Digest Date: 2026-12-13**

---

## 1. Ecosystem Overview

The AI infrastructure stack is in a high-activity, no-release-shipped consolidation phase: all six projects show dense issue/PR traffic but zero production releases in the last 24h, suggesting teams are stabilizing bugfix branches (LiteLLM's patch cadence is the exception) rather than cutting features. Activity is dominated by correctness bugs at the seams between advanced serving techniques — speculative decoding, PD disaggregation, hybrid/Mamba attention, and MoE expert routing — rather than by new model launches. Hardware diversity continues to widen (Blackwell SM100/121, gfx950, SM103, RDNA gfx1200, Ascend NPU, Snapdragon NPU), but each new backend introduces its own nondeterminism and correctness regressions, most visibly around Qwen4-35B-A3B. Gateway/API-surface work (vLLM GrpcLlm, SGLang router loopback, LiteLLM MCP) signals the ecosystem is converging on OpenAI-compatible endpoints as the stable integration contract. The throughline for application developers: **verify outputs, pin versions, and never assume backend interchangeability**.

---

## 2. Activity Comparison

| Project | Layer | Issues Highlighted | PRs Highlighted | Releases in Last 24h | Stability Posture |
|---------|-------|--------------------|-----------------|----------------------|-------------------|
| **vLLM** | Serving engine | ~12 (incl. #71356, #72770, #69047, #49210) | ~8 (incl. #73986, #73991, #73281) | None | Multiple silent-corruption + IMA bugs open |
| **SGLang** | Serving engine | ~10 (incl. #57460 CRITICAL, #57599 HIGH, #33483) | ~8 (incl. #55115, #57664, #57640) | None | 1 critical silent-corruption bug, no fix |
| **llama.cpp** | Local runtime | ~14 (incl. #34491, #34355, #34214) | ~9 (incl. #33479, #33664, #34572) | None | Backend-specific nondeterminism (SYCL, HIP, Vulkan) |
| **Ollama** | Local runtime | ~15 (mostly parser/tool-call) | ~11 (all parser fixes) | None | Coordinated "InferHunt" sweep; leaks unpatched |
| **LiteLLM** | Gateway | ~12 (incl. #58292 P1, #58247 P1, #57805 P1 CVE) | ~6 (incl. #56280, #56357, #56269) | **v1.113.4, v1.112.6, v1.108.31 LTS, v1.115.0-dev.2** | MCP correctness bugs, 1 spend regression |
| **Unsloth** | Training/Fine-tuning | ~12 (incl. #23140, #23177, #22854) | ~13 (incl. #23257, #23258, #23265) | **v0.1.934-beta** | Broad post-update speed regressions |

**Observations:**
- LiteLLM and Unsloth are the only projects shipping artifacts; both correlate with new instability (Unsloth especially — regressions across AMD/NVIDIA consumer GPUs).
- vLLM and SGLang carry the most severe serving-layer risk (silent output corruption, IMA); both have explicit "no fix PR yet" items.
- llama.cpp has the widest hardware spread and consequently the widest spread of per-backend regressions.
- Ollama's activity is unusually concentrated on one subsystem (parser correctness), suggesting a deliberate sweep rather than organic field reports.

---

## 3. Model Support Race

**Frontier-model coverage by project (top of tree, last 24h):**

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|----------------------|------|--------|-----------|--------|---------|---------|
| Qwen4 / Qwen4-35B-A3B | — | Qwen3.5 SM100 | QSA SYCL/Vulkan (#34569, #34421) | **Metal fused kernels (#20342)** | — | **GGUF training + Studio kernels** |
| Qwen3 / Qwen3.5 | Hybrid GDN (#67674) | SM100 cache fix (#57450) | — | Qwen3-VL parser fix (#20461) | — | — |
| DeepSeek-V4 / V4.1 | **Transformers backend RFC (#72770), ROCm DSv4.1 (#71505)** | **mHC stats overlap Hopper (#57566), FP8 Q (#56948)** | — | V4.1 int-precision fix (#20452) | — | — |
| GLM-5.3-Flash (DSA/KDA hybrid) | **NIXL P/D to HiSparse (#69008)** | **HiSparse PD + NIXL DSA (#43533)** | — | — | — | — |
| ERNIE 5.5 Flash | RFC only (#72770) | — | — | — | — | — |
| Kimi K3.1 (DSA) | **Projection sharding (#73281)** | — | — | — | — | — |
| Nemotron Labs / Bolt | — | — | Dory unsupported (#31780) | **Bolt renderer (#20464)** | — | — |
| Cohere Command 4 | — | Parser regression (#57611) | — | Parser fix (#20459) | — | — |
| GLM / OLMo3 / FunctionGemma / Glimmer | — | — | — | **Parser sweep (9 PRs)** | — | — |

**Who's ahead:**
- **Serving-engine leaders on frontier models:** vLLM and SGLang are trading blows on DeepSeek-V4 and GLM-5.3-Flash (hybrid DSA/KDA) support. SGLang shows more concurrent kernel-level work (Hopper mHC, FP8 Q fusion), while vLLM shows more backend breadth (ROCm gfx950, Transformers fallback).
- **Local-runtime leader:** Ollama is furthest along on Qwen4 Metal kernels, but llama.cpp has broader quant/format coverage (PTQ1_0 ternary, SYCL QSA).
- **Gateway:** LiteLLM is not racing on models — it's racing on provider coverage (Copilot reasoning_effort, Bedrock thinking replay, DashScope Wan).
- **Fine-tuning:** Unsloth leads decisively on Qwen4 GGUF training (Kaggle T4 support is a meaningful distribution win).

**Gap worth flagging:** ERNIE 5.5 Flash, DeepSeek-V4 DSA/mHC, and Nemotron Dory all lack production-grade serving paths in at least one engine as of today.

---

## 4. Performance Frontier

Optimization effort concentrates in **five zones**, with notable asymmetry across projects:

**KV cache & prefix caching** — The dominant battleground.
- vLLM: KV offload store-copy off host critical path (#71301), prefix cache for multimodal endings (#73992), HiSparse hybrid cache loss (#72828).
- SGLang: HiCache KV sharding by rotation phase (#55935), B200 HiCache TMA die-spread (**36 → 52 GB/s target**, #57664).
- llama.cpp: quantized/asymmetric KV in tiled FA (#33664).
- Unsloth: **Studio prompt-cache invalidation by tool-result compaction (#21522)** — a hidden 40K–100K token tax on agents.

**Quantization / low-precision kernels**
- SGLang: NVFP4 prefill via Humming (**1.45× H100 / 1.41× H200**, #55115) — the single largest headline number today.
- vLLM: Marlin W4A8-FP8 silent corruption on GB10 (#49546) — quantization still a correctness risk.
- llama.cpp: PTQ1_0 ternary format, SYCL XMX/oneDNN nondeterminism.
- Unsloth: INT8 attention on RDNA (gfx1100/gfx1200) for Qwen-Image-2.1 (#23257).

**Distributed serving / PD disaggregation**
- Both vLLM and SGLang actively extending P/D to hybrid/Mamba/MLA models — and both hit correctness bugs at the same seam (vLLM #72828, SGLang #57460 CRITICAL).
- llama.cpp: MoE expert cache becoming TP-aware (#33479, #33130).
- Unsloth: TP/EP statistics deduplication for GRPO/RLOO (#23258, #23259).

**Kernel fusion & launch reduction**
- SGLang: NPU DSA DCP attention fusion — **~1,404 → ~18 launches/decode step** (#57036).
- llama.cpp: CUDA kernel instantiation pruning (#34513), fused CPU softmax (#26468).
- Unsloth: fused Metal QSA for Qwen4 (#20342), H3-Image fp16 conv sharing on sm75 (#23244).

**Batching / scheduling**
- vLLM async-scheduling drain (#73991).
- SGLang **CUDA-graph ceiling absorbing state (#33483)**: batches above the largest captured graph run at ~**15× cost** (31 ms vs 2 ms) — a silent default-mismatch issue (4096 vs 32).

**Where effort is *not* concentrated:** tokenizer-level throughput, sampler optimization, and cold-start (SGLang's MiniMax-H3 80s→20s RFC #51383 is the lone active cold-start thread).

---

## 5. Layer Positioning

The six projects occupy **four distinct layers**, with increasing distance from raw silicon:

```
┌─────────────────────────────────────────────────────────────┐
│ Layer 4: GATEWAY / ROUTING                                  │
│   • LiteLLM — OpenAI-compatible proxy, MCP gateway,         │
│     spend tracking, budget windows, provider normalization  │
├─────────────────────────────────────────────────────────────┤
│ Layer 3: SERVING ENGINE (datacenter / multi-GPU)            │
│   • vLLM       — max throughput, P/D, prefix cache, ROCm/TRT│
│   • SGLang     — max throughput, PD disaggregation,          │
│                   HiCache, router loopback over sglang.api  │
├─────────────────────────────────────────────────────────────┤
│ Layer 2: LOCAL RUNTIME (single-machine / edge)              │
│   • llama.cpp  — GGUF-native, widest backends, quant formats │
│   • Ollama     — UX-focused wrapper, parser/tool-call focus  │
├─────────────────────────────────────────────────────────────┤
│ Layer 1: TRAINING / FINE-TUNING                             │
│   • Unsloth    — SFT/GRPO/RLOO, GGUF training, Studio        │
└─────────────────────────────────────────────────────────────┘
```

**Key differentiators:**
- **vLLM vs SGLang** are direct competitors, distinguished by: vLLM's broader hardware matrix (CUDA, ROCm, gfx950, Transformers fallback) vs SGLang's deeper single-vendor optimization (B200, SM100, NPU DSA, Ascend).
- **llama.cpp vs Ollama**: llama.cpp is the substrate; Ollama is a productized interface. Ollama's stability issues are ~70% parser/tool-call, llama.cpp's are ~70% backend kernels — a clean division of failure modes.
- **LiteLLM is the only true cross-engine gateway**, and its MCP bugs matter most to agent frameworks, not raw inference.
- **Unsloth is orthogonal** to the inference stack — its Qwen4 GGUF training work creates artifacts that feed llama.cpp/Ollama, not vLLM/SGLang.

**Emerging convergence signal:** Both vLLM (#71356 GrpcLlm) and SGLang (#55024 router loopback) are pushing toward **stateless sidecar frontends in front of external gateways** — a structural bet that the OpenAI-compatible API surface is the durable contract, and that engines should be composable behind it.

---

## 6. Trend Signals

**Signal 1 — Speculative decoding is the highest-risk subsystem.**
Four of six projects report spec-decode-adjacent correctness bugs in the same window:
- SGLang: EAGLE/MTP + Mamba + PD → **silent garbled output, HTTP 200** (#57460).
- SGLang: EAGLE/MTP KV starvation on large-vocab untied embeddings (~4.74 GiB draft tax, #44145).
- vLLM: MTP + xgrammar livelock (#49210), MTP + CUDA MPS IMA (#69047).
- llama.cpp: MTP + tensor-split Vulkan assert (#29418); gfx1201 WMMA FA threshold mis-tuned for spec decoding (#28867).
- Ollama: DFlash2 no gain at temp 0.2 (#20425).

**What to watch:** Do not enable spec decoding + structured outputs + disaggregation simultaneously without a golden-output regression harness. Reward-hacking-style silent corruption (HTTP 200 + high draft acceptance) is the hardest class to detect in production.

**Signal 2 — Hybrid/Mamba models break the KV-cache abstraction.**
Both major engines report that offloading/HiSparse connectors only handle the attention KV group, leaving Mamba/KDA recurrent state GPU-only (#72828 vLLM, #43533 SGLang). PD disaggregation was not designed for stateful recurrent components.

**What to watch:** If you serve GLM-5.3-Flash, Qwen3.5 hybrid, or any Mamba-hybrid, validate P/D paths end-to-end before assuming cache-hit parity with pure-attention models.

**Signal 3 — Tool-calling / agent loops are the weak seam across the whole stack.**
- Ollama: 9 parser bugs today (UTF-8 corruption, integer precision loss, dropped namespaced calls, `think=false` violations).
- LiteLLM: MCP auto-execution stops after first round (#58366), `require_approval` silently dropped (#57755), OAuth session mismatch (#58082).
- Unsloth Studio: repeated `call_0` halts agent on second tool call (#23164), injected `AGENTS.md` rules ignored (#23175).

**What to watch:** Agent reliability is currently bottlenecked at the *parser and gateway* layers, not the model layer. Build idempotent tool loops and output validators rather than trusting HTTP 200.

**Signal 4 — Version pinning is now mandatory, not optional.**
- Unsloth v0.1.934-beta: speed regressions (RX 6800 XT 49→18 t/s, RTX 3060 70→20 t/s) and context-window reduction.
- llama.cpp b13039: Intel Arc MoE crashes from XMX compat layer.
- vLLM v0.33.0: Qwen3.5 MTP + MPS IMA.
- LiteLLM: spend/usage frozen on Dec 8th after a Dec 9 image update.

**What to watch:** Treat engine upgrades like kernel upgrades — canary, golden-set, roll back. The ecosystem has no cross-project compatibility contract.

**Signal 5 — Backend nondeterminism is the new portability problem.**
- llama.cpp: SYCL oneDNN BF16 GEMM self-KLD 0.008 on Qwen4-35B-A3B (#33941); Qwen4 ~4× higher cross-backend KLD than Qwen3.6 (#34491).
- vLLM: cuBLAS Blackwell/Rubin `beta != 0` GEMM wrong under concurrency (mitigated by pin #73986).

**What to watch:** Don't plan hardware portability around Qwen4-class MoE models unless the target backend is explicitly KLD-validated. This affects capacity planning for 2027.

**Signal 6 — Gateway convergence on OpenAI-compatible API.**
vLLM GrpcLlm, SGLang router loopback over `sglang.api.v1`, LiteLLM MCP/Responses surface, Ollama `/api/status` proposal (#20374) — all point to the OpenAI schema winning as the integration contract.

**What to watch:** Build application abstractions against the OpenAI schema, not engine-specific APIs. Expect more sidecar/gateway composability through 2027.

**Signal 7 — Observability is the next infrastructure gap.**
- LiteLLM: Langfuse `$0.00` cost bug (#58083), `/v1/rerank` output unset (#36537), `/api/status` proposal.
- Ollama: `/api/status` proposal to expose resolved `OLLAMA_NUM_PARALLEL`, `OLLAMA_CONTEXT_LENGTH`.
- SGLang: `--mm-attention-backend auto` per-shape kernel timing (#57371).

**What to watch:** Cost and config truth are not reliably observable at any layer today. Budget for cross-checking SpendLogs against provider invoices and for scraping startup logs until status APIs land.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-13

## 1. Today's Highlights

No new releases landed in the last 24h, but the tree is active across KV offloading, prefix caching, and Rust frontend work. The most consequential thread remains #71356 (GrpcLlm gateway loopback serving, 44 comments), which would let `vllm-rs` serve as a stateless sidecar in front of an external gateway. On the stability side, several long-stale correctness bugs (KV offload event handling, scheduler assertions, structured-output livelocks) were either closed or saw renewed triage activity today.

## 2. Releases & Breaking Changes

None. No releases, API changes, or migration notes in this window.

## 3. New Model & Hardware Support

- **[RFC] Transformers backend for sparse/compressed attention models (ERNIE 5.5, DeepSeek-V4 family)** — #72770 tracks backend gaps blocking `--model-impl transformers` for ERNIE 5.5 Flash, DeepSeek-V4, DSA/mHC families (Dots3 Note, GLM-5-Next, HY-V4). https://github.com/vllm-project/vllm/issues/72770
- **NIXL P/D into HiSparse decoder for GLM-5.3-Flash** — #69008 enables P/D from plain prefiller into HiSparse decoder for MLA+KDA hybrids; currently fails at startup on `main` due to mixed-device KV registration guard. https://github.com/vllm-project/vllm/pull/69008
- **`mm_device_do_normalize` tracker** — #72871 covers GPU-side image rescale/normalize (fused kernel, uint8 pixel path); ~40 architectures affected, default-on. https://github.com/vllm-project/vllm/issues/72871
- **ROCm**: #71505 lands Mono decode seam mailbox / fused LM-head tail for DSv4.1 on gfx950 (MI355X). https://github.com/vllm-project/vllm/pull/71505

## 4. Performance & Optimization

- **Prefix cache hits extended to multimodal item endings** — #73992 addresses #72665; fixes loss of full-block cache hits when a repeated MM request has a short trailing question after `mm_end` (regression introduced by default `block_size` 16→64 in #63231). https://github.com/vllm-project/vllm/pull/73992
- **Drain finishing KV-producer steps before next batch** — #73991 addresses #73583 under async scheduling; prevents step N+1 launch before step N output is applied. https://github.com/vllm-project/vllm/pull/73991
- **Rust frontend: coalesce identical multimodal preprocessing** — #73990 addresses #72122; dedups concurrent identical media items in `prepare_media`. https://github.com/vllm-project/vllm/pull/73990
- **KV offload store copies off host critical path** — #71301 replaces per-job `event.synchronize()` with `make_compute_wait`; avoids blocking host on store completion during block reuse (closed/merged-adjacent). https://github.com/vllm-project/vllm/pull/71301
- **Kimi K3.1 DSA projection sharding** — #73281 shards shared Q/KV-A and index-input projections across prefill tokens instead of gathering full hidden state per TP rank. https://github.com/vllm-project/vllm/pull/73281
- **`--prefix-match-unit` on GDN/Triton cost** — #67674 measures ~30ms TTFT penalty on nearly every request for hybrid Qwen3.5-4B on L40; worth attention if using hybrid prefix caching. https://github.com/vllm-project/vllm/issues/67674

## 5. Stability & Regressions

Ranked by severity:

- **Illegal memory access — Qwen3.5 MTP under CUDA MPS (v0.33.0)** — #69047: two engines sharing one H200, MTP k=3. No fix PR referenced. https://github.com/vllm-project/vllm/issues/69047
- **Engine core livelock: MTP spec decode + xgrammar structured outputs** — #49210: 100% CPU, no crash, regression from v0.24.0 on RTX PRO 6000 Blackwell. https://github.com/vllm-project/vllm/issues/49210
- **Marlin W4A8-FP8 silent corruption on GB10/sm_121a** — #49546: `VLLM_MARLIN_INPUT_DTYPE=fp8` emits repeated tokens at temp 0; kernel ~2.5% faster. https://github.com/vllm-project/vllm/issues/49546
- **KV offload: stale partial prefix-cache hash resurrected** — #49125: pure-Python bug in `BlockPool.cache_partial_block()` / `FullAttentionManager._cache_partial_tail_block()`. https://github.com/vllm-project/vllm/issues/49125
- **EngineCore crash: `assert req_id in self.requests` in `_update_from_kv_xfer_finished`** — #43226: async KV connector reports finish for aborted/freed request. https://github.com/vllm-project/vllm/issues/43226
- **HiSparse hybrid models lose prefix-cache hits (GLM-5.3-Flash)** — #72828: offloading connector only offloads indexer group; KDA/mamba state stays GPU-only. https://github.com/vllm-project/vllm/issues/72828
- **EngineCore death exits serving process 0** — #48966: defeats `Restart=on-failure` supervisors. https://github.com/vllm-project/vllm/issues/48966
- **Spurious `EngineDeadError` on graceful shutdown** — #48745. https://github.com/vllm-project/vllm/issues/48745
- **KV offload shmem over-allocation (1.92×)** — #53042: `--kv-offloading-size N` allocates ~2× unreclaimable host shmem; can turn fitting configs into OOMKills. https://github.com/vllm-project/vllm/issues/53042
- **cuBLAS Blackwell/Rubin GEMM correctness bug mitigated** — #73986 pins `nvidia-cublas` to 13.8.2.12 in CUDA 13 images (bug 6854729: `beta != 0` GEMMs wrong under concurrent load). https://github.com/vllm-project/vllm/pull/73986
- **CutlassExpertsFp8 double router-weight application** — #71830 fixes Llama 4 MoE with `apply_router_weight_on_input=True`. https://github.com/vllm-project/vllm/pull/71830

## 6. What This Means for Application Developers

- **If you run multi-engine deployments under MPS with MTP speculative decoding, avoid v0.33.0 configurations matching #69047** until a fix lands; pin to a known-good prior release or disable MTP.
- **Structured outputs + MTP spec decode is not safe on v0.24.0+ (#49210)**; disable one or the other, or test thoroughly before rollout.
- **`--prefix-match-unit` is not free**: hybrid (GDN) models on Triton/FLA backends pay ~30ms TTFT per request (#67674). Measure before enabling on latency-sensitive paths.
- **KV offload sizing needs headroom**: `--kv-offloading-size N` consumes ~1.92×N of unreclaimable shmem (#53042). Budget accordingly, especially on DGX Spark/GB10-class unified memory systems.
- **Gateways and sidecar architectures**: #71356's GrpcLlm work is trending toward `vllm-rs` as a stateless frontend in front of an external LLM gateway — worth tracking if you're building router/ingress layers.
- **Supervisor reliability**: if you rely on `Restart=on-failure`, be aware that EngineCore crashes can exit status 0 (#48966); use explicit health checks rather than process exit codes alone.
- **CUDA 13 / Blackwell users**: apply the cuBLAS pin from #73986 or upgrade to 13.8.2.12+ to avoid silent GEMM correctness issues under concurrency.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-13

## 1. Today's Highlights

SGLang's activity is dominated by high-severity correctness bugs at the intersection of speculative decoding, PD disaggregation, and hybrid/Mamba models — including a silent-output-corruption report (#57460) and a cluster of indexing/overflow bugs in `speculative/cache_locs` (#57599). On the roadmap side, PD disaggregation Q4 planning (#43699) continues alongside a new Physical AI/robotics serving roadmap (#53203). Performance work is broad, with FP8/NVFP4 kernel fusion, HiCache TMA tuning on B200, and NPU DSA attention fusion all moving.

## 2. Releases & Breaking Changes

* **No new releases in the last 24h.**
* **CLI deprecation (in progress):** `--enable-shared-experts-attn-tp` is being deprecated in favor of `--shared-experts-tp-size <attention TP size>`. The old flag still works but now emits a warning. ([PR #57640](https://github.com/sgl-project/sglang/pull/57640))
* **Gateway/loopback API work:** `sgl-router` loopback mode over `sglang.api.v1` continues (#55024), signaling continued investment in the OpenAI-compatible API surface as the stable gateway contract. ([Issue #55024](https://github.com/sgl-project/sglang/issues/55024))

## 3. New Model & Hardware Support

* **Qwen3.5 on SM100:** Cache-strategy resolution fixed so `trtllm_mha` (which doesn't support `page_size=1`) falls back to page size 64 appropriately. ([PR #57450](https://github.com/sgl-project/sglang/pull/57450))
* **DeepSeek-V4.1 on Hopper:** mHC stats overlap + fused decode post for verification. ([PR #57566](https://github.com/sgl-project/sglang/pull/57566))
* **Hybrid DSA/KDA models (GLM-5.3-Flash):** HiSparse in PD serving with NIXL DSA KV transfer and on-GPU KDA recurrent state. ([PR #43533](https://github.com/sgl-project/sglang/pull/43533))
* **Ascend NPU (arch22) MegaMoE:** Avoids full-stack NZ allocations per expert. ([PR #57021](https://github.com/sgl-project/sglang/pull/57021))
* **OOT platform onboarding RFC:** Proposal for zero-patch frontier-model onboarding so out-of-tree hardware plugins can run new models without per-model patches. ([Issue #55973](https://github.com/sgl-project/sglang/issues/55973))
* **Gap flagged:** H20 lacks a BF16 fused-MoE Triton config at E=128,N=768 — only FP8 configs ship for that shape. ([Issue #55722](https://github.com/sgl-project/sglang/issues/55722))

## 4. Performance & Optimization

* **NVFP4 prefill (Hopper):** Humming W4A16 GEMMs give up to **1.45× on H100 / 1.41× on H200** vs Marlin on Qwen3-30B-A3B-NVFP4. ([PR #55115](https://github.com/sgl-project/sglang/pull/55115))
* **NPU DSA DCP attention fusion:** Fuses the all-to-all LSE combine, collapsing ~**1,404 kernel launches/decode step to ~18 per layer** on the 7-layer path. ([PR #57036](https://github.com/sgl-project/sglang/pull/57036))
* **B200 HiCache TMA:** Spread transfer CTAs across both dies to recover host-read bandwidth (~**36 GB/s → ~52 GB/s target** for 1 KiB rows). ([PR #57664](https://github.com/sgl-project/sglang/pull/57664))
* **HiCache KV sharding:** Free tree-held KV pages by rotation phase (highest-priority). ([PR #55935](https://github.com/sgl-project/sglang/pull/55935))
* **torch_symm_mem all-reduce:** Per-device cutoff + size-based kernel choice on GB300/SM103. ([PR #56148](https://github.com/sgl-project/sglang/pull/56148))
* **DeepSeek-V4 FP8 Q:** Write FP8 Q directly from norm+RoPE, eliminating a BF16 temp + copy. ([PR #56948](https://github.com/sgl-project/sglang/pull/56948))
* **Vision attention:** `--mm-attention-backend auto` times candidate kernels per shape bucket at startup. ([PR #57371](https://github.com/sgl-project/sglang/pull/57371))
* **Diffusion:** Share MOSS-Image FFN across CFG branches. ([PR #57665](https://github.com/sgl-project/sglang/pull/57665))
* **Diffusion cold start:** RFC to cut MiniMax-H3 cold start **80s → ~20s**, with parallel work on Wan 2.1 / LTX-2.5. ([Issue #51383](https://github.com/sgl-project/sglang/issues/51383))

## 5. Stability & Regressions

Ranked by severity:

1. **CRITICAL — Silent output corruption:** PD disaggregation (Mooncake, intra-node NVLink) + EAGLE/MTP spec decoding on hybrid GDN (Mamba) models returns **garbled tokens with HTTP 200 and high draft acceptance**. No fix PR yet. ([Issue #57460](https://github.com/sgl-project/sglang/issues/57460))
2. **HIGH — Speculative cache indexing bugs (CUDA IMA):** `speculative/cache_locs.py` on `main` has int32 offset overflow on `>2^31`-element tables (illegal memory access), topk>128 truncation, a strided-view bug, empty-batch crash, and a Triton 3.3.0 compile error. ([Issue #57599](https://github.com/sgl-project/sglang/issues/57599))
3. **HIGH — EAGLE/MTP KV starvation:** On untied-embedding models (Qwen vocab 248,320), the draft allocates ~4.74 GiB for its own embeddings, causing ~90% KV cache starvation. A fix is included in the report. ([Issue #44145](https://github.com/sgl-project/sglang/issues/44145))
4. **HIGH — CUDA graph ceiling absorbing state:** Decode batches above the largest captured graph run eagerly at ~**15× cost** (31 ms vs 2 ms with LoRA), and the server stays slow. `max_running_requests` (4096) and `cuda_graph_max_bs` (32) defaults are derived independently. ([Issue #33483](https://github.com/sgl-project/sglang/issues/33483))
5. **MEDIUM — Startup crash:** Negative `speculative_num_draft_tokens` reaches tensor allocation and crashes Engine startup (missing validation). ([Issue #57618](https://github.com/sgl-project/sglang/issues/57618))
6. **MEDIUM — Streaming parser corruption:** `ResponseParser` prematurely commits shorter overlapping delimiters across streaming chunks, corrupting the `body` field. ([Issue #57614](https://github.com/sgl-project/sglang/issues/57614))
7. **MEDIUM — Function-call regression:** Cohere Command 4 non-streaming parser silently drops subsequent action blocks. ([Issue #57611](https://github.com/sgl-project/sglang/issues/57611))
8. **MEDIUM — macOS multimodal:** All image/video requests fail due to page-rounded shared-memory sizing (**16 KiB pages**); text-only unaffected. ([Issue #57588](https://github.com/sgl-project/sglang/issues/57588))
9. **MEDIUM — Gemma 4 masked attention:** FA4 image masks ignore `sliding_layers_only` on full-attention layers. ([Issue #51861](https://github.com/sgl-project/sglang/issues/51861))
10. **CI hygiene:** Flaky-test tracker #42752 (395 comments) and CI tracker #17050 report **0 broken, 9 flaky, 941 recently fixed** as of 2026-12-13.

## 6. What This Means for Application Developers

* **Verify outputs, don't trust 200s.** The PD + EAGLE + Mamba corruption (#57460) returns valid HTTP with high draft acceptance. If you run hybrid/Mamba models with disaggregation and spec decoding, add output sanity checks or pin a known-good configuration until a fix lands.
* **Tune CUDA graph batch sizes deliberately.** The 4096 vs 32 default mismatch (#33483) silently degrades any deployment where decode batches exceed the captured graph — a common outcome under bursty agent traffic. Set `cuda_graph_max_bs` to match your expected peak concurrency.
* **Watch the draft-model memory tax with spec decoding.** On large-vocab, untied-embedding models, EAGLE/MTP can consume ~4.7 GiB outside the KV budget, triggering starvation. Budget for it or apply the reported fix.
* **Gateway convergence is good news.** Router loopback over `sglang.api.v1` (#55024) and Rust API weight-update safety work (#51333) suggest the OpenAI-compatible endpoint is becoming a stable integration contract — a reasonable target for app-layer abstractions.
* **Performance frontier is FP8/FP4 and cache bandwidth.** NVFP4 + Humming (1.45× prefill), FP8 Q fusion, and HiCache TMA spread on B200 are the compounding wins to track when planning hardware and quantization choices for 2027 capacity.
* **CI is active but noisy** — if you pin to `main`, expect occasional flaky-test interference; prefer tagged releases for production.

---
*Sources: github.com/sgl-project/sglang — issues and PRs updated 2026-12-13. Comment counts for PRs were unavailable in the provided data; items are listed by recency and relevance.*

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-13

## 1. Today's Highlights

No new releases landed in the last 24 hours, but issue and PR activity remains intense across backend-specific correctness and performance work. The most consequential themes today: **Qwen4 / Qwen4-35B-A3B (qwen4exp) numerical instability** (4× higher KLD than Qwen3.6 across backends, per [#34491](https://github.com/ggml-org/llama.cpp/issues/34491)), and a continued wave of **SYCL/HIP/Vulkan flash-attention and MoE-cache fixes**. Multi-GPU tensor-parallel paths also show cracks: a stack overflow in `ggml_backend_meta_get_split_state` under `--split-mode tensor` ([#34355](https://github.com/ggml-org/llama.cpp/issues/34355)) and a new meta-backend MoE-cache TP PR ([#33479](https://github.com/ggml-org/llama.cpp/pull/33479)) are converging on the same subsystem.

---

## 2. Releases & Breaking Changes

No new releases published in the last 24h. Config/CLI-adjacent notes worth tracking:

- **`--cpu-moe` crash on iGPU + 32 GB RAM / 64 GB VRAM Linux systems** — [#34470](https://github.com/ggml-org/llama.cpp/issues/34470). If you rely on CPU-offloaded MoE experts together with Vulkan iGPU, pin to a known-good build until resolved.
- **Router `/v1/models` context_length semantics** — PR [#34276](https://github.com/ggml-org/llama.cpp/pull/34276) changes router mode to report *allocated* `n_ctx` rather than `n_ctx_train`. Clients currently using `/v1/models` to size prompts against the trained maximum should be aware of this behavioral change.
- **GGUF loader DoS hardening** — PR [#34572](https://github.com/ggml-org/llama.cpp/pull/34572) fixes a CWE-617 (reachable assertion) via negative values in unsigned arrays; relevant if you parse untrusted GGUF files.

---

## 3. New Model & Hardware Support

- **PTQ1_0 ternary quantization (group 128)** — PR [#29672](https://github.com/ggml-org/llama.cpp/pull/29672) adds a 1.75-bit/weight format that losslessly preserves ternary weights, distinct from TQ1_0. Relevant for ternary/1.58-bit style models.
- **Jinja input marking wiring** — [#28249](https://github.com/ggml-org/llama.cpp/issues/28249) closed; `mtmd_tokenize_from_parts` enables per-segment tokenization control, improves control-token injection safety for multimodal chat templates.
- **Nemotron Labs Dory** — [#31780](https://github.com/ggml-org/llama.cpp/issues/31780) still unsupported; no PR yet.
- **OpenCL device probe improvements** — PR [#34483](https://github.com/ggml-org/llama.cpp/pull/34483) adds `CL_DEVICE_MEM_BASE_ADDR_ALIGN` and `MAX_MEM_ALLOC_SIZE` tracking; fixes null-deref during early buffer-type queries.
- **SYCL `ggml_internal_top_k_rows`** — PR [#34569](https://github.com/ggml-org/llama.cpp/pull/34569) adds native SYCL implementation for Qwen4 QSA `kv_rows`, removing CPU fallback + graph splits (counterpart to Vulkan [#34421](https://github.com/ggml-org/llama.cpp/pull/34421)).
- **Adreno 840 recordable command queue** — PR [#34568](https://github.com/ggml-org/llama.cpp/pull/34568) enables the QCOM recordable queue extension for token generation, targeting submit-bound decode on mobile GPUs.

---

## 4. Performance & Optimization

- **Vulkan Flash Attention performance regression** — [#25207](https://github.com/ggml-org/llama.cpp/issues/25207) (closed) documents a "massive" perf drop on Strix Halo; worth reviewing the resolution thread if you run RADV on RDNA3.5.
- **gfx1201 WMMA FA dispatch threshold** — [#28867](https://github.com/ggml-org/llama.cpp/issues/28867): ~20% speculative-decoding regression since #28102; threshold is mis-tuned for head-size-256.
- **HIP MMA_F16 requires `gqa_ratio >= 2`** — [#33761](https://github.com/ggml-org/llama.cpp/issues/33761): MHA models never reach matrix cores on AMD. This is a structural HIP limitation, not a per-model bug.
- **CPU decode 30–45% slower with GCC ≥ 14 OpenMP builds** — [#31516](https://github.com/ggml-org/llama.cpp/issues/31516): libgomp sets spin count to 1 on Intel hybrid CPUs. Users on GCC 14+ should test alternate OMP configurations.
- **Fused soft_max passes** — PR [#26468](https://github.com/ggml-org/llama.cpp/pull/26468): lossless CPU softmax speedup via reduced memory traffic; affects non-FA attention, MoE routing, and sampler logits.
- **CPU tiled flash attention + quantized/asymmetric KV** — PR [#33664](https://github.com/ggml-org/llama.cpp/pull/33664): decouples K/V types, allowing quantized or mixed-type KV caches to use the tiled prefill path instead of scalar `one_chunk`.
- **CUDA kernel instantiation reduction** — PR [#34513](https://github.com/ggml-org/llama.cpp/pull/34513): prunes MMQ tile widths not reachable by any compiled target; trims header dependencies.
- **SYCL Lightning Indexer VEC + XMX** — PR [#31313](https://github.com/ggml-org/llama.cpp/pull/31313): gated behind `GGML_SYCL_LIGHTNING_INDEXER=1`.
- **MoE expert cache deduplication** — PR [#33130](https://github.com/ggml-org/llama.cpp/pull/33130): looped MoE architectures like `inkling2_loop` no longer double-register shared physical expert banks.
- **MoE cache + tensor parallelism** — PR [#33479](https://github.com/ggml-org/llama.cpp/pull/33479) enables expert cache in tensor-split mode via GGML Meta.

---

## 5. Stability & Regressions

Ranked by severity:

1. **Qwen4-35B-A3B numerical divergence** — [#34491](https://github.com/ggml-org/llama.cpp/issues/34491): ~4× higher KLD between any two backends/builds than Qwen3.6, not Vulkan-specific. If you serve `qwen4exp`, regression-test against your reference build.
2. **`ggml_backend_meta_get_split_state` stack overflow (0xc00000fd)** under `--split-mode tensor` — [#34355](https://github.com/ggml-org/llama.cpp/issues/34355). Silent death mid-generation on multi-CUDA Qwen4-35B-A3B. No fix PR yet.
3. **SYCL oneDNN BF16 GEMM non-determinism** — [#33941](https://github.com/ggml-org/llama.cpp/issues/33941): identical inputs, different outputs; self-KLD 0.008 on Qwen4-35B-A3B. Vulkan is deterministic as a control.
4. **SYCL Arc B580 crash on all MoE models** since b13039 — [#34214](https://github.com/ggml-org/llama.cpp/issues/34214). Regression introduced by XMX compat layer #32728.
5. **HIP FA NaN/wrong values, head size 256 + GQA 8 on RDNA3** — [#34186](https://github.com/ggml-org/llama.cpp/issues/34186) (ROCm 7.2.1, clang 22).
6. **Vulkan `GGML_ASSERT(neq0 == HSK)` during MTP speculative draft decoding with tensor split** — [#29418](https://github.com/ggml-org/llama.cpp/issues/29418).
7. **CUDA IMA in `cudaStreamSynchronize` (flash-attn path)** — [#26609](https://github.com/ggml-org/llama.cpp/issues/26609) closed as stale; deterministic, reproduced on b10107/b10243, vanishes with `-fa off`.
8. **`llama-imatrix` inconsistent size on CUDA0 (360448 vs 90112)** — [#34321](https://github.com/ggml-org/llama.cpp/issues/34321).
9. **Clef decision head buffer grows with `n_ubatch²`** since #32754 — [#33814](https://github.com/ggml-org/llama.cpp/issues/33814).
10. **`json-schema-to-grammar` copies raw control chars from `\u0000` into GBNF** — [#31199](https://github.com/ggml-org/llama.cpp/issues/31199) (closed but code path unchanged): unparseable grammar from valid JSON Schema.
11. **LFM3-1.7B re-calls tools instead of replying with thinking off** — [#34360](https://github.com/ggml-org/llama.cpp/issues/34360). Fix in PR [#34566](https://github.com/ggml-org/llama.cpp/pull/34566) (closed).
12. **WebUI Browser tools not opt-in despite omitted `--tools`** — [#32404](https://github.com/ggml-org/llama.cpp/issues/32404) (closed).
13. **Server `/completion` checkpoints missing at end of system prompt** — [#30783](https://github.com/ggml-org/llama.cpp/issues/30783) (closed). Related fix in PR [#34490](https://github.com/ggml-org/llama.cpp/pull/34490); `id_slot` out-of-range wrap-around fix in PR [#34531](https://github.com/ggml-org/llama.cpp/pull/34531) (fixes #34510).
14. **Build fix** — PR [#34560](https://github.com/ggml-org/llama.cpp/pull/34560) resolves `-Wstringop-overflow` false positive in `chat_mark_continuation` failing self-hosted GCC 13 CPU CI since #32033.

---

## 6. What This Means for Application Developers

- **Pin your backend per model class.** Qwen4-35B-A3B is currently not run-to-run deterministic on SYCL, and diverges across backends by a wider margin than prior generations. If you serve it in production, freeze the build hash and validate outputs against a golden set — do not assume backend interchangeability.
- **Avoid `--split-mode tensor` + meta backend for Qwen4 MoE** until [#34355](https://github.com/ggml-org/llama.cpp/issues/34355) is fixed; the stack overflow is silent and mid-generation.
- **Audit grammar-constrained decoding** if your JSON Schemas can contain `\u0000` or other control characters — [#31199](https://github.com/ggml-org/llama.cpp/issues/31199) can produce GBNF that fails to parse, surfacing as a runtime grammar error.
- **Re-check `/v1/models` context_length behavior** if you build clients against the router (PR [#34276](https://github.com/ggml-org/llama.cpp/pull/34276)). The value now reflects allocated rather than trained context — better for prompt budgeting, but a silent semantic change.
- **Server slot actions** now correctly reject out-of-range `id_slot` (PR [#34531](https://github.com/ggml-org/llama.cpp/pull/34531)); if you were relying on wrap-around behavior, you'll now get explicit errors.
- **Intel Arc users**: XMX compat layer (#32728) currently breaks MoE on SYCL ([#34214](https://github.com/ggml-org/llama.cpp/issues/34214)); pin pre-b13039 or wait for a revert. Also watch [#34272](https://github.com/ggml-org/llama.cpp/issues/34272) for FA MKL fallback aborts on long prompts when `GGML_SYCL_FA_ONEDNN_MAX_KV > 0`.
- **AMD RDNA3**: FA on head size 256 + GQA 8 currently returns NaN ([#34186](https://github.com/ggml-org/llama.cpp/issues/34186)); disable FA for those configurations or pin to a known-good ROCm/clang combination.
- **CPU deployments on GCC ≥ 14**: [#31516](https://github.com/ggml-org/llama.cpp/issues/31516) may silently cost you 30–45% decode throughput on Intel hybrid CPUs. Benchmark your compiler/OMP combination.
- **MoE cache is becoming TP-aware** (PRs [#33479](https://github.com/ggml-org/llama.cpp/pull/33479), [#33130](https://github.com/ggml-org/llama.cpp/pull/33130)) — if you're running multi-device MoE, follow these to avoid duplicate expert registration and to enable cache under tensor split.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-13

## 1. Today's Highlights

Today's activity is dominated by a coordinated "InferHunt" bug sweep (seven parser-correctness issues, each with a matching fix PR) across Ollama's model-specific tool-call parsers — DeepSeek, FunctionGemma, Glimmer, OLMo3, Cohere, and Qwen3-VL. In parallel, a long-standing goroutine/semaphore leak on client disconnect (#17131) and a Windows auto-update failure (#19840) remain open, both affecting production reliability. No new releases shipped in the last 24h; the most notable forward-looking work is Nemotron Bolt support (#20464) and fused Metal kernels for Qwen4 / sparse attention (#20342).

## 2. Releases & Breaking Changes

None in the last 24h. No API or config surface changes landed.

## 3. New Model & Hardware Support

- **Nemotron Bolt** — renderer selection from chat template, continuation after mixed text/tool results, 8-bit per-layer embeddings on quantized imports ([PR #20464](https://github.com/ollama/ollama/pull/20464)).
- **Qwen4 + Qwen3.8 sparse attention on Metal** — fused QSA kernels for query/key/value/indexer projection prep and attention gating ([PR #20342](https://github.com/ollama/ollama/pull/20342)).
- **Qwen MoE routed-expert Metal kernels** — expert-major prefill ordering via counting scatter, replaces dual argsorts ([PR #20340](https://github.com/ollama/ollama/pull/20340), now closed).
- **Linux desktop app + tray icon** — GTK/WebKitGTK port of the React UI; marked as a proposal, not merge-ready ([PR #20442](https://github.com/ollama/ollama/pull/20442)).
- **AMD APU memory budget question** — whether Ollama supports an enforceable combined physical-memory cap on shared-memory iGPUs like the Radeon 890M ([Issue #20435](https://github.com/ollama/ollama/issues/20435)); related iGPU carve-out fix in [PR #19670](https://github.com/ollama/ollama/pull/19670).

## 4. Performance & Optimization

- **Qwen4 DFlash2 speculative decoding regression at low temperature** — at temp 0.2 on M3 Max, DFlash2 decodes no faster or slightly slower than plain qwen4:35b-a3b, though it wins clearly at temp 0 and default sampling. The confidence-cut heuristic barely trims drafts in the non-zero-temperature regime ([Issue #20425](https://github.com/ollama/ollama/issues/20425)).
- **GPU backend probing on Windows** — daemon spends measurable first-request time re-discovering the same backend each start; suggestion is to try the last successful backend first ([Issue #20412](https://github.com/ollama/ollama/issues/20412)).
- **Observability** — `/api/status` proposal to surface resolved `OLLAMA_NUM_PARALLEL`, `OLLAMA_CONTEXT_LENGTH`, etc., removing the need to scrape startup logs ([PR #20374](https://github.com/ollama/ollama/pull/20374)).

## 5. Stability & Regressions

Ranked by severity:

1. **Goroutine + runner semaphore leak on client disconnect** — `GenerateHandler`, `ChatHandler`, `PushHandler`, and native chat paths use an unbuffered channel with a bare blocking send; on disconnect, goroutines and semaphore slots leak, eventually starving the runner pool. **No fix PR yet** ([Issue #17131](https://github.com/ollama/ollama/issues/17131)).
2. **Windows auto-update failure (0xc0000142)** — `taskkill.exe`/`cmd.exe` fail to launch during silent update; installer stays attached to a dead console and the app is never relaunched. **No fix PR** ([Issue #19840](https://github.com/ollama/ollama/issues/19840)).
3. **`gpt-oss:20b` HTTP 500 "error parsing tool call"** — Ollama rejects a tool call its own model generated ([Issue #17638](https://github.com/ollama/ollama/issues/17638)). No fix PR linked yet.
4. **InferHunt parser bugs (all have fix PRs, all filed/updated today):**
   - DeepSeek V4.1 loses precision on large integer tool args (float64 round-trip) → [Issue #20452](https://github.com/ollama/ollama/issues/20452), [PR #20460](https://github.com/ollama/ollama/pull/20460).
   - Qwen3-VL returns answers in `thinking` field when `think=false` → [Issue #20445](https://github.com/ollama/ollama/issues/20445), [PR #20461](https://github.com/ollama/ollama/pull/20461).
   - OLMo3 panics on quoted dict keys containing colons → [Issue #20449](https://github.com/ollama/ollama/issues/20449), [PR #20453](https://github.com/ollama/ollama/pull/20453).
   - OLMo3 silently corrupts multibyte UTF-8 in tool args (e.g. `café` → `caf\xc3`) → [Issue #20444](https://github.com/ollama/ollama/issues/20444), [PR #20446](https://github.com/ollama/ollama/pull/20446).
   - FunctionGemma panics on multiline string args with `}` before newline → [Issue #20447](https://github.com/ollama/ollama/issues/20447), [PR #20450](https://github.com/ollama/ollama/pull/20450).
   - FunctionGemma corrupts next tool name when prose + multiple calls share a chunk → [Issue #20454](https://github.com/ollama/ollama/issues/20454), [PR #20458](https://github.com/ollama/ollama/pull/20458).
   - Glimmer drops namespaced tool calls at implicit assistant boundaries → [Issue #20451](https://github.com/ollama/ollama/issues/20451), [PR #20457](https://github.com/ollama/ollama/pull/20457).
   - Cohere misclassifies answers as thinking after empty assistant prefill → [Issue #20456](https://github.com/ollama/ollama/issues/20456), [PR #20459](https://github.com/ollama/ollama/pull/20459).
   - DeepSeek3 misclassifies final answers as thinking after tool results → [Issue #20448](https://github.com/ollama/ollama/issues/20448).
5. **Template `collate()` drops `ToolCalls`** from subsequent consecutive assistant messages → [Issue #20462](https://github.com/ollama/ollama/issues/20462), [PR #20463](https://github.com/ollama/ollama/pull/20463).
6. **Qwen4-35B-A3B thinking split** at first `` when the model mentions the marker mid-reasoning → [Issue #20440](https://github.com/ollama/ollama/issues/20440).
7. **Windows model download fails against Cloudflare R2** on Win11 / Ollama 0.40.22 → [Issue #20431](https://github.com/ollama/ollama/issues/20431).
8. **Nemotron 3 Nano HTTP 500** when a tool call is opened, reasoned inside, and closed before a complete call → [PR #20455](https://github.com/ollama/ollama/pull/20455).
9. **OpenAI compaction replay loses retained reasoning** through `/v1/responses` → [PR #18891](https://github.com/ollama/ollama/pull/18891).

## 6. What This Means for Application Developers

- **Tool-calling is the weak spot right now.** If you're building agents on DeepSeek V4.1, OLMo3, FunctionGemma, Glimmer, Cohere, or Qwen3-VL, expect silent data corruption (UTF-8, integer precision, dropped calls) rather than hard errors. Fix PRs exist for most — track them before upgrading, and consider pinning model versions in production.
- **`think=false` is not reliably honored across all parsers.** Qwen3-VL (and by extension similar VLMs) may return content in the `thinking` field. Validate your `think` handling end-to-end, not just at request construction.
- **Concurrency under load is a real risk.** Issue #17131 means a misbehaving or impatient client that disconnects mid-stream can leak runner slots and degrade the whole daemon. Add client-side timeouts and connection hygiene, and monitor for runner-pool exhaustion.
- **Windows deployments need attention.** Auto-update is broken (#19840) and R2 downloads fail on some Win11 setups (#20431); plan for manual update paths and mirror model downloads if you run Ollama on Windows fleets.
- **Multi-message assistant turns with tool calls will lose data** until #20463 lands — if your agent framework concatenates assistant messages before sending, verify tool-call preservation in your template path.
- **Speculative decoding gains are temperature-sensitive.** Don't assume DFlash2 helps at your production sampling settings; benchmark at your actual temperature before enabling.
- **Observability is coming.** PR #20374's `/api/status` will make it far easier to confirm effective runtime config without log scraping — worth tracking if you operate Ollama at scale.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-13

## 1. Today's Highlights
LiteLLM shipped a steady stream of patch releases (v1.113.4, v1.112.6) plus a new dev cut (v1.115.0-dev.2), with the LTS line holding at v1.108.31. The most consequential thread today is a cluster of **MCP gateway correctness bugs** — auto-execution silently stopping after the first tool round, OAuth session owner mismatches, and dropped `require_approval` flags — that directly affect agent loops. Security and stability work also dominates: a P1 orjson CVE dependency report, an SDK-only install crash, and a spend-tracking regression where usage froze on Dec 8th.

## 2. Releases & Breaking Changes
- **v1.113.4** — patch release, cosign-verifiable image. [Release](https://github.com/BerriAI/litellm/releases)
- **v1.112.6** — patch release on the same verification pipeline. [Release](https://github.com/BerriAI/litellm/releases)
- **v1.108.31 (LTS)** — `lts` image tag now tracks the newest LTS patch; pull `ghcr.io/berriai/litellm:lts`. [Release](https://github.com/BerriAI/litellm/releases)
- **v1.115.0-dev.2** — dev build for the next minor; not for production.
- **Breaking-ish change in flight:** PR [#56357](https://github.com/BerriAI/litellm/pull/56357) backports a tag-merging fix to the 1.108 LTS line — header tags (`x-litellm-tags`) now merge with body tags on every route that accepts body tags, which alters spend-log/tag-routing behavior for requests that previously dropped header tags.

## 3. New Model & Hardware Support
No new model or backend additions landed in this window. Related provider fixes in review:
- **GitHub Copilot:** map `reasoning_effort` for all reasoning models ([#56284](https://github.com/BerriAI/litellm/pull/56284)).
- **Bedrock Converse:** retry once without thinking when a replayed thinking signature is rejected ([#56289](https://github.com/BerriAI/litellm/pull/56289)).
- **DashScope Wan 2.7 / Wan 3.0** async video task status fix landed ([#56426](https://github.com/BerriAI/litellm/issues/56426), closed).

## 4. Performance & Optimization
- **Control-plane DB indexes** proposed for hot paths: partial + GIN indexes for token/key lookups ([#56280](https://github.com/BerriAI/litellm/pull/56280)) and concurrent indexes for `LiteLLM_AuditLog` / `LiteLLM_ErrorLogs` pagination ([#56287](https://github.com/BerriAI/litellm/pull/56287)). Note the caveat on btree entry limits for long `key_alias` values.
- **Router metadata caching:** issue [#44920](https://github.com/BerriAI/litellm/issues/44920) reports `Router.get_model_group_info` rebuilds deployment metadata on every auth/rate-limit call, with CPU cost scaling with deployment count — closed, but worth verifying against your version.
- **Scheduled team budget windows** PR [#56337](https://github.com/BerriAI/litellm/pull/56337) adds working-hours-scoped budget resets (e.g., $10 Mon–Fri 08:00–13:00), useful for shared local-model capacity.

## 5. Stability & Regressions (ranked by severity)
1. **P1 — Spend/usage frozen:** Usage page stuck on Dec 8th stats after a Dec 9 image update; call costs logged but not cascaded ([#58292](https://github.com/BerriAI/litellm/issues/58292)). No fix PR identified yet.
2. **P1 — SDK-only install crash:** `litellm.Router()` raises `ModuleNotFoundError: redis` when installed without proxy extras ([#58247](https://github.com/BerriAI/litellm/issues/58247), closed).
3. **P1 — orjson CVE dependency:** `proxy` extra pins `orjson` to a range with five CVEs (3.10.6–3.13.0) per Trail of Bits/OpenAI disclosure ([#57805](https://github.com/BerriAI/litellm/issues/57805), closed).
4. **MCP auto-execution stops after first round:** second tool call in the same request returned unexecuted with `finish_reason: "tool_calls"` ([#58366](https://github.com/BerriAI/litellm/issues/58366), open).
5. **MCP `require_approval` dropped** during tool parsing, so documented auto-execution never fires ([#57755](https://github.com/BerriAI/litellm/issues/57755), closed not-planned).
6. **MCP OAuth 403 session owner mismatch** after `dcr_bridge` token refresh ([#58082](https://github.com/BerriAI/litellm/issues/58082), open) — root cause identified in `_owner_fingerprint_for()`; related fix PRs [#56277](https://github.com/BerriAI/litellm/pull/56277) and [#56385](https://github.com/BerriAI/litellm/pull/56385) return `invalid_grant` instead of a 502 loop.
7. **JSON-RPC `id` stripped** by `pass_through_endpoints`, breaking JSON-RPC 2.0 ([#49479](https://github.com/BerriAI/litellm/issues/49479), open).
8. **Proxy auth/rate-limit cache bypass** ([#44920](https://github.com/BerriAI/litellm/issues/44920), closed).
9. **Provider param drops:** Deepgram `language=multi` ([#58273](https://github.com/BerriAI/litellm/issues/58273)), Mistral embeddings `dimensions`/`output_dimension` ([#58229](https://github.com/BerriAI/litellm/issues/58229)) — both closed.
10. **Observability gaps:** `langfuse_otel` emits `$0.00` cost ([#58083](https://github.com/BerriAI/litellm/issues/58083), closed) and never sets output for `/v1/rerank` ([#36537](https://github.com/BerriAI/litellm/issues/36537), open).
11. **Cost preservation fix in review:** provider-reported costs on streams, embeddings, and transcriptions ([#56269](https://github.com/BerriAI/litellm/pull/56269)).
12. **Cache correctness:** `/v1/messages` could replay a chat-completion body ([#56265](https://github.com/BerriAI/litellm/pull/56265)); DB response cache could not be turned off once enabled ([#56290](https://github.com/BerriAI/litellm/pull/56290)).

## 6. What This Means for Application Developers
- **If you run agents through LiteLLM's MCP gateway, pin deliberately.** The first-round-then-stop auto-execution bug ([#58366](https://github.com/BerriAI/litellm/issues/58366)) will silently truncate multi-step tool loops — validate with a two-tool-call test before upgrading. The `require_approval` drop ([#57755](https://github.com/BerriAI/litellm/issues/57755)) means approval gates you configured may not be enforced.
- **OAuth-fronted MCP servers:** expect hourly sign-in churn after token refresh until [#58082](https://github.com/BerriAI/litellm/issues/58082) lands; the `invalid_grant` PRs improve the failure mode but not the root cause.
- **Audit your `orjson` pin** if you install the `proxy` extra — five CVEs affect the resolved version range ([#57805](https://github.com/BerriAI/litellm/issues/57805)).
- **SDK-only users:** avoid `litellm.Router()` on builds between the redis import regression and its fix ([#58247](https://github.com/BerriAI/litellm/issues/58247)).
- **Cost observability:** if you rely on Langfuse for billing-grade numbers, note the `gen_ai.usage.cost` gap — cross-check against SpendLogs until [#58083](https://github.com/BerriAI/litellm/issues/58083) is fully resolved.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-13

## 1. Today's Highlights

Unsloth shipped **v0.1.934-beta**, a Qwen4-focused patch that fixes known issues and, notably, brings GGUF training to Kaggle's dual-T4 setups (~1.4x faster on 22 GB GPUs). The release, however, coincides with a wave of **post-update speed regression reports** across AMD RX 6800 XT, RTX 3060, and other consumer GPUs, alongside continued Qwen4-35B-A3B correctness complaints. Meanwhile, `danielhanchen` landed a large batch of tensor-parallel / expert-parallel fixes for GRPO/RLOO training and resume paths, plus Studio kernel scheduling fixes for Metal, ROCm/RDNA, and sm75.

## 2. Releases & Breaking Changes

- **[v0.1.934-beta](https://github.com/unslothai/unsloth/releases)** — "Qwen4 Fixes + Monitor." Patch release addressing Qwen4 issues; GGUF training now runs on Kaggle 2×T4 and is ~1.4x faster on 22 GB GPUs.
- ⚠️ **Behavioral regression risk:** Issue [#23177](https://github.com/unslothai/unsloth/issues/23177) reports a **reduced context window** with Inkling-2-Mini after upgrading to v0.1.934-beta using identical model/quant settings — worth verifying before upgrading production deployments.
- **Update-mechanism friction:** [#23086](https://github.com/unslothai/unsloth/issues/23086) (updater hangs on Windows) and [#23195](https://github.com/unslothai/unsloth/issues/23195) (app shows "fully updated" when it isn't) indicate the desktop auto-update path remains fragile. [#22880](https://github.com/unslothai/unsloth/issues/22880) reports a broadly broken install post-update.

## 3. New Model & Hardware Support

- **Snapdragon NPU (CLOSED):** Community build of llama.cpp compiled against Qualcomm HTP/AdrenoCL SDKs claims working Snapdragon NPU support in Unsloth Desktop — [#21488](https://github.com/unslothai/unsloth/issues/21488). This is a user-contributed effort, not an official backend; track it if you're targeting edge inference.
- **Qwen4 GGUF training** now validated on Kaggle 2×T4 (SM75) with improved speed on 22 GB cards — see release notes above.
- **Studio INT8 attention extended to RDNA:** PR [#23257](https://github.com/unslothai/unsloth/pull/23257) enables INT8 attention for Qwen-Image-2.1 on RX 7900 XTX (gfx1100) and RX 9060 XT (gfx1200), which previously fell back to AOTriton flash attention.
- **Model hub filtering by inference engine** is a requested feature ([#23159](https://github.com/unslothai/unsloth/issues/23159)) — currently you can filter by format (GGUF/Safetensors/MLX/NPU) but not by which engine (e.g., Strata) can actually load a file.

## 4. Performance & Optimization

- **Qwen4 GGUF training:** ~1.4x faster on 22 GB GPUs; now runnable on Kaggle's 2×T4 — [release notes](https://github.com/unslothai/unsloth/releases).
- **Studio prompt caching (LTX-2.5, PR [#23268](https://github.com/unslothai/unsloth/pull/23268)):** On a 24 GB card in Low VRAM mode, repeated seed sweeps were sending 2 of 4 prompts back to the Gemma encoder each repeat due to cache eviction. Fix keeps compact Gemma rows in the host prompt cache.
- **H3-Image fp16 on sm75 (PR [#23244](https://github.com/unslothai/unsloth/pull/23244)):** Shares a single padded ConvRot input across Q/K/V and moves activation quantization into Triton for T4 / RTX 20-series cards.
- **INT8 attention on RDNA (PR [#23257](https://github.com/unslothai/unsloth/pull/23257)):** Addresses ~368 ms/step of attention cost on RX 7900 XTX where AOTriton was the dominant per-step expense.
- **Int8 LoRA base caching (PR [#23266](https://github.com/unslothai/unsloth/pull/23266)):** `UNSLOTH_INT8_LORA_CACHE_T=1` now honored for packed GGUF bases, avoiding a frozen-weight transpose on every input-gradient call (+1 byte/weight).
- **Tensor-parallel GRPO/RLOO statistics (PRs [#23258](https://github.com/unslothai/unsloth/pull/23258), [#23259](https://github.com/unslothai/unsloth/pull/23259)):** Each shared TP rollout is now counted once in batch/grad statistics instead of once per TP rank — fixes skewed group statistics and eval-batch validation under TP.

## 5. Stability & Regressions

Ranked roughly by severity/impact:

1. **Qwen4-35B-A3B garbled output from token 1** — [#23140](https://github.com/unslothai/unsloth/issues/23140). Reproduces identically on Vulkan *and* upstream ROCm/HIP, on both UD-IQ4_XS and UD-Q3_K_XL. No fix PR referenced yet; highest-priority correctness issue.
2. **Severe speed regressions after updating:**
   - RX 6800 XT: 49 t/s → 18–20 t/s for Qwen4-35B-A3B (IQ3_XXS) after bundled llama.cpp update — [#22854](https://github.com/unslothai/unsloth/issues/22854).
   - RTX 3060: 70 t/s → 20 t/s — [#22937](https://github.com/unslothai/unsloth/issues/22937).
   - Reduced context window with Inkling-2-Mini on v0.1.934-beta — [#23177](https://github.com/unslothai/unsloth/issues/23177).
3. **Studio tool-result compaction invalidates prompt cache** — [#21522](https://github.com/unslothai/unsloth/issues/21522). Compaction rewrites history in place, causing 40K–100K token re-processing on hybrid/recurrent models. No fix PR yet; significant for long agent sessions.
4. **Managed Strata + custom Qwen4 GGUFs fail** — [#23137](https://github.com/unslothai/unsloth/issues/23137). Missing shard, model recognition, custom config, and inference errors with ISTA-DASLab GSQ-RCO quants.
5. **Agent runtime bugs in Studio:** repeated `call_0` halts agent on second tool call — [#23164](https://github.com/unslothai/unsloth/issues/23164); agent neglects injected `AGENTS.md` rules — [#23175](https://github.com/unslothai/unsloth/issues/23175); OpenRouter 502 mid-stream turns not auto-retried — [#22134](https://github.com/unslothai/unsloth/issues/22134).
6. **ROCm import failure on AMD** — [#5180](https://github.com/unslothai/unsloth/issues/5180) (closed, but recurring across PyTorch ROCm builds): "detected signs of an AMD ROCm GPU, but your current PyTorch build has no usable HIP accelerator."
7. **Misc:** WebP attachments missing from PDF exports ([#23162](https://github.com/unslothai/unsloth/issues/23162)); web search splices irrelevant images under prose headings ([#23118](https://github.com/unslothai/unsloth/issues/23118), fix PR [#23267](https://github.com/unslothai/unsloth/pull/23267)); Discord login blank page in desktop browser panel ([#23208](https://github.com/unslothai/unsloth/issues/23208)).

**Training-side fixes landed today** (mostly `danielhanchen`, likely to appear in the next beta):
- GRPO/RLOO resume after a completed epoch replaying wrong prompt order, single-GPU and DDP — [#23265](https://github.com/unslothai/unsloth/pull/23265), TP variant [#23242](https://github.com/unslothai/unsloth/pull/23242).
- TP/EP resume of `adamw_4bit_unsloth` checkpoints into torch AdamW crashing with `KeyError: 'exp_avg'` — [#23261](https://github.com/unslothai/unsloth/pull/23261), [#23262](https://github.com/unslothai/unsloth/pull/23262).
- CPU resume never installing the layout-portable optimizer loader — [#23263](https://github.com/unslothai/unsloth/pull/23263).
- CPU SFT MoE router aux loss counting packed filler tokens — [#23255](https://github.com/unslothai/unsloth/pull/23255).
- CPU fp32 explicit load not honored in generated RL trainers — [#23260](https://github.com/unslothai/unsloth/pull/23260).
- Metal/ROCm raw kernel launches leaking into `torch.jit.trace`, fake tensors, and torch modes — [#23250](https://github.com/unslothai/unsloth/pull/23250).
- Native Metal tokenizer metal-token parsing fix — [#23246](https://github.com/unslothai/unsloth/pull/23246).

## 6. What This Means for Application Developers

- **Pin your version before upgrading.** The v0.1.933→v0.1.934 window is producing broad speed and context-window regressions across AMD and NVIDIA consumer hardware. If you're on a working build, test v0.1.934-beta in staging against your actual model/quant combination before rolling out — especially if you rely on Qwen4-35B-A3B or Inkling-2-Mini.
- **Qwen4-35B-A3B is not production-safe yet.** Garbled-from-token-1 output on ROCm and Vulkan, plus the RX 6800 XT performance cliff, make this combination unsuitable for anything user-facing. Prefer GGUF-family quants that are explicitly validated in the release notes.
- **Long agent sessions have a hidden cost multiplier.** Studio's in-place tool-result compaction ([#21522](https://github.com/unslothai/unsloth/issues/21522)) destroys prompt-cache prefixes on hybrid/recurrent models, forcing 40K–100K token reprocessing. If you build agents on Studio, budget for it or keep histories under the compaction threshold.
- **If you fine-tune with GRPO/RLOO, wait for the next beta.** The TP/EP/CPU resume and statistics fixes are training-correctness issues that will silently affect reward/group statistics (e.g., double-counted rollouts under TP). Track PRs [#23258](https://github.com/unslothai/unsloth/pull/23258), [#23242](https://github.com/unslothai/unsloth/pull/23242), and [#23263](https://github.com/unslothai/unsloth/pull/23263).
- **AMD RDNA users get meaningful image-gen perf** once [#23257](https://github.com/unslothai/unsloth/pull/23257) merges — INT8 attention for Qwen-Image-2.1 on 7900 XTX / 9060 XT cuts a ~368 ms/step attention cost.
- **Watch the Snapdragon NPU thread** ([#21488](https://github.com/unslothai/unsloth/issues/21488)) if edge deployment is on your roadmap — the HTP/AdrenoCL route is community-supported and not yet an official backend, but it's the most concrete signal of NPU viability in this ecosystem.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*