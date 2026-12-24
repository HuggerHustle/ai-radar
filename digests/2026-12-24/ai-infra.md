# AI Infrastructure Digest 2026-12-24

> Generated: 2026-12-24 01:20 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Ecosystem
**Digest Date: 2026-12-24**

---

## 1. Ecosystem Overview

The AI infrastructure stack is in a **correctness-hardening phase** rather than a feature-landing one: none of the five projects shipped a stable release in the last 24 hours, yet all five are processing high-severity bug waves — silent token divergence (vLLM), cross-key KV page returns (SGLang), multimodal/MTP startup aborts (llama.cpp), VRAM over-prediction evicting pinned runners (Ollama), and a virtual-key credential confusion vulnerability (LiteLLM). Simultaneously, **distributed serving and disaggregation are maturing into first-class control planes** — vLLM's zero-overhead offloading and P/D role-switch fixes, SGLang's `Transport` interface and adaptive spec-decode roadmap, and LiteLLM's prompt-routing fixes all point at productionizing multi-node inference. Kernel consolidation is the dominant optimization vector (vLLM SM120 fused-MoE, llama.cpp 40-expert top-k, SGLang LTX-2 fusion), while **AMD ROCm and Blackwell-adjacent hardware remain the most fragile surfaces**. Training/fine-tuning (Unsloth) is bifurcating into a Studio/IDE product layer, moving away from the pure runtime concerns of the other four.

---

## 2. Activity Comparison

| Project | Layer | Open/Discussed Issues Cited | PRs Cited (24h) | Release Status | Highest-Severity Item | Fix Available? |
|---|---|---|---|---|---|---|
| **vLLM** | Serving engine (GPU, datacenter) | ~15 tracked incl. #27433 (113 comments) | ~20 | No release; PR #75566 = breaking auth change | KV offload silent token divergence (#77329 / #77321) | ✅ Yes (PR open) |
| **SGLang** | Serving engine (multi-backend, PD-focused) | ~14 incl. closed items, CI: 1 broken / 19 flaky | ~14 | No release | HiCache HF3FS cross-key page return (#60935) | ❌ No |
| **llama.cpp** | Local runtime / GGUF ecosystem | ~9 open, 2 closed | ~15 | **b13667–b13678** (12 builds) | Gemma 4 + `--mmproj` + MTP startup abort (#30698) | ❌ No |
| **Ollama** | Local runtime / desktop + CLI | ~10 | ~8 | No release | CUDA FA crash on RTX 5060 Blackwell; env-var opt-out unreliable (#20655) | ❌ No |
| **LiteLLM** | LLM gateway / proxy | ~12 | ~10 | **v1.116.0-rc.1**, **v1.108.35 / .34 (LTS)** | Virtual-key credential confusion (#60975, #61253) | ✅ Yes (shipped) |
| **Unsloth** | Fine-tuning / training + Studio | ~16 (ROCm cluster dominant) | ~10 | **v0.1.941-beta** | ROCm gfx1201 non-finite logits + hang (#24619, #21520) | ❌ No |

**Key read:** llama.cpp is the only project shipping continuous builds; LiteLLM is the only one shipping versioned releases (RC + LTS patches). The **fix-availability asymmetry** matters most — vLLM and LiteLLM have patches in hand today, SGLang/llama.cpp/Ollama do not.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **DeepSeek-V4 / V4.1** | ✅ SM120 1M-ctx field report (#56700); FLASHMLA bugfix (#77009) | ✅ Ascend 950 BF16 rollout; Ascend A3/A5 CP; ROCm monokernel replay | — | — | — |
| **Qwen3.5 / Qwen3.8 hybrid SSM** | ✅ ViT tracker; `mm_device_do_normalize` | — | ✅ Ascend GDN kernel (#34803) | ⚠️ VRAM mis-predicted (#19463) | ⚠️ Compiled models ignore `past_key_values` (#24844) |
| **Qwen4 (tokenizer + 35B-A3B)** | ⚠️ Native tokenizer requested (#72851) | — | — | — | ⚠️ Multiple ROCm failures (#21520, #24597, #24619) |
| **Gemma 4 / Gemma 3** | — | — | ❌ MTP abort (#30698) | ⚠️ CUDA FA crash (#20655) | ⚠️ MLX GGUF token export broken (#24930) |
| **GLM-V / GLM-5.3-Flash** | ✅ ViT tracker | ⚠️ MTP + prefill CP crash (#56122) | — | ⚠️ GLM tool parser mis-fire (#20837) | — |
| **Kimi K2.5** | ✅ ViT tracker | — | — | — | — |
| **Muse Glimmer 1.0/1.5** | — | ⚠️ DFLASH TP2 hang (#60165) | — | ✅ Parser/renderer rewrite (#20855) | — |
| **LTX-2 / LTX-2.5 video** | — | ✅ Kernel fusion (48 blocks, #60908) | — | — | ✅ 4–5× decode on T4 (#25578) |
| **Cross-encoder reranker (Nemotron-1B)** | — | — | ✅ In-process reranker (#24083) | — | — |

**Who's ahead:**
- **Vision-language breadth:** vLLM (Qwen3-VL, Qwen3.5, GLM-V, Kimi K2.5 via ViT CUDA graph tracker) is the clear leader in datacenter VLM serving.
- **DeepSeek frontier:** SGLang has the broadest silicon coverage — CPU FP8 BMM, Ascend 950, Ascend A3/A5, ROCm monokernel — vs. vLLM's SM120/Hopper focus.
- **Local/multi-vendor:** llama.cpp is uniquely adding on-device ops (Ascend GDN, HRX CI, Pascal DP4A) and in-process reranking, expanding its runtime value proposition beyond chat.
- **Edge assistant:** Ollama is consolidating around Muse Glimmer and Gemma-4-class models but is **trailing on hybrid-architecture correctness**.

---

## 4. Performance Frontier

Concentration of optimization effort, ranked by activity volume:

| Focus Area | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **KV cache / offload** | 🔴 Very high — zero-overhead connector (#77160), view caching (#64572) | 🔴 High — HiCache eviction, PD KV transfer roadmap (#60553) | — | 🔴 High — VRAM over-prediction (#19463) | — |
| **Kernel fusion / backend** | 🔴 High — SM120 fused-MoE, ROCm FP8-KV gfx950, Intel XPU sparse-MLA | 🔴 High — LTX-2 adaLN fusion, DeepSeek-OCR CUDA graph | 🔴 High — Hopper MMVQ (1.00–1.33× H200), 40-expert top-k (#35734) | — | 🟡 Medium — Windows load path (#25632) |
| **Distributed serving / PD** | 🔴 High — P/D role-switch, NixlConnector fixes | 🔴 Very high — PD control plane (#53217, #57871), adaptive spec-decode (#23705) | — | — | — |
| **Quantization** | 🟡 NVFP4 CuTeDSL MoE leak fix | 🟡 FP8 W8A8 BMM on CPU | 🟡 Vulkan NVFP4, TQ1_0 remap | 🟡 LTS KV cache type bug | 🟡 GGUF shape normalization |
| **Speculative decoding** | 🟡 Draft input gap (#73796) | 🔴 High — VerifyMetadataRunner overlap, adaptive depth | 🟡 DFlash2/RDNA2 acceptance drop (#35701) | 🟡 `OLLAMA_DRAFT_NUM_PREDICT` global config | — |
| **Batching / scheduling** | 🟡 Batch-invariance (#27433, 113 comments) | 🟡 Priority scheduling through `/v1/responses` | 🟡 Scheduler reservation fix (#35280) | — | — |
| **Multi-GPU / images** | — | — | — | — | 🟢 ~15% faster image queue (#25645) |

**Concrete wins shipped today:**
- llama.cpp: **1.00–1.33× H200** token-gen (Hopper MMVQ, #34982)
- Unsloth: **4–5× LTX video decode** on T4/RTX 20; **5–7 GiB RAM saved** on Windows image load
- vLLM: Intel XPU sparse-MLA targets **47.6% of GPU time** on DeepSeek-V4 prefill

**Notable inversions and hazards:**
- llama.cpp RDNA2 codegen: **−16.7% tok/s with DFlash2** despite 2.3–5.8% faster no-draft decode — spec-decode tuning is workload-sensitive, not free.
- vLLM/LiteLLM both show **per-request CPU regressions** (LiteLLM +46% CPU from v1.105.1 → v1.114.1, #59919) — capacity plans sized on older versions are under-provisioned.

---

## 5. Layer Positioning

```
┌─────────────────────────────────────────────────────────────────┐
│  APPLICATION / AGENT LAYER                                      │
├─────────────────────────────────────────────────────────────────┤
│  LiteLLM         →  LLM gateway: virtual keys, budgets,         │
│                     routing, tool-call normalization, MCP       │
├─────────────────────────────────────────────────────────────────┤
│  SERVING ENGINE LAYER (datacenter GPU / multi-node)            │
│  vLLM            →  High-throughput GPU serving, PagedAttention │
│                     lineage, P/D disagg, broad VLM support      │
│  SGLang          →  Multi-silicon serving (CUDA/ROCm/XPU/       │
│                     Ascend/NPU), PD disaggregation control      │
│                     plane, adaptive spec-decode                 │
├─────────────────────────────────────────────────────────────────┤
│  LOCAL RUNTIME LAYER (consumer / single-node / edge)           │
│  llama.cpp       →  GGUF-native, portable backends (CUDA/       │
│                     Vulkan/SYCL/OpenCL/Ascend), in-process      │
│                     reranking, MoE host-tier offload            │
│  Ollama          →  Packaging + desktop distribution on top     │
│                     of llama.cpp/MLX; assistant UX layer        │
├─────────────────────────────────────────────────────────────────┤
│  TRAINING / FINE-TUNING LAYER                                  │
│  Unsloth         →  QLoRA/LoRA efficiency, GGUF export,         │
│                     now bundling a Studio IDE (Git-in-chat,     │
│                     image/video generation)                     │
└─────────────────────────────────────────────────────────────────┘
```

**Boundary dynamics worth noting:**
- **Ollama is increasingly a distribution/packaging layer**, not a kernel-differentiating runtime — its docs now reference llama.cpp internals (`llm/llama_server.go`, `fattn-mma-f16.cuh`). Its moat is UX + model registry, not perf.
- **llama.cpp is absorbing serving-engine features** (reranker, MoE host tier, warm program cache) — the local runtime / serving boundary is blurring.
- **LiteLLM's MCP auto-execute bug (#37031)** is a *gateway-layer leak into agent semantics*: a server-side tool with `require_approval: "never"` swallows client tools. This is the classic "layer crossover" failure mode.
- **Unsloth's Git-in-chat and Studio side panel** push training tooling into IDE territory — a different competitive axis than the other four.

---

## 6. Trend Signals & Developer Watch List

### Trend 1 — Correctness incidents outrank performance regressions
Five of five projects have **silent-wrong-output** or **silent-eviction** bugs in their top-three severity slots:
- vLLM: CPU prefix hit returns incorrect tokens (#77329)
- SGLang: HF3FS returns another key's page as a hit (#60935)
- llama.cpp: Vulkan Adreno 6xx silently wrong across quant types (#35219)
- Ollama: tool calls silently dropped in `template.collate()` (#20462)
- Unsloth: compiled models silently ignore `past_key_values` (#24844)

**Watch:** Whether projects add **deterministic correctness CI** (parity tests vs. eager/reference paths). llama.cpp's one-token MoE test (#35734) and LiteLLM's integration tests are early evidence.

### Trend 2 — Security surface tightening across the stack
- **vLLM #75566**: extends `--api-key` to root endpoints — breaking auth change incoming.
- **LiteLLM #60975 / #61253**: virtual-key credential confusion — a cross-tenant escalation class.
- **Ollama #20671**: CWE-428 unquoted autostart path.
- **Unsloth #25640**: "temporary" chats leak system prompts/temperature server-side.

**Watch:** If you run multi-tenant routers, **audit `litellm_credential_name` in ingress logs** and pre-emptively gate root-level vLLM paths behind your gateway before upgrading.

### Trend 3 — PD disaggregation is becoming a control plane, not a feature flag
- SGLang: `Transport` interface (RFC #46455), stale-endpoint fix after role-switch (#57871), agentic KV transfer roadmap (#60553)
- vLLM: NixlConnector decode-mismatch closure (#63693), zero-overhead offload (#77160)
- LiteLLM: `priority` forwarded through `/v1/responses` (#41087) so routing policy actually applies

**Watch:** If your topology uses P/D split and role-switching, SGLang's #53217 + #57871 pairing is the release-train pairing to track. Silent stale endpoints after failover are the operational hazard.

### Trend 4 — AMD ROCm remains the highest-risk deployment surface
- vLLM: gfx950 shallow-gap fixes only (FP8-KV attention, monokernel replay)
- SGLang: Phi-3 incoherent on MI300X with aiter (#59561)
- Unsloth: gfx1201 non-finite logits + GPU hang; gfx1200 QLoRA illegal memory access; gfx1100 −18–22% prompt-proc regression

**Watch:** For production Qwen4-35B-A3B deployments, **prefer CUDA or Strix Halo gfx1151** until the Unsloth ROCm cluster resolves. This is not a "wait for one patch" situation — it spans three RDNA generations.

### Trend 5 — Speculative decoding tuning is becoming workload-adaptive policy
- vLLM: #73796 draft window vs. prefill window mismatch
- SGLang: adaptive spec-decode roadmap (#23705, 19 comments)
- llama.cpp: RDNA2 DFlash2 acceptance collapse (#35701)
- Ollama: `OLLAMA_DRAFT_NUM_PREDICT` global env config

**Watch:** Fleet-wide spec-decode as a **policy** (env var), not per-model tuning, is arriving. Benchmark both draft-on and draft-off on your hardware — the RDNA2 inversion is a template for other combinations.

### Trend 6 — GGUF and quantized-model interop is a moving target
- llama.cpp #34134 (`expert_weights_norm` metadata) → Qwen2-MoE/Qwen3-MoE/OLMoE reconversion required
- Unsloth #25644: shape change for 4-D quantized tensors since mid-December

**Watch:** **Pin `transformers` and `gguf` package versions** and run a load-and-infer smoke test on your GGUF pipeline before upgrading either side. Silent load failures or divergence from Transformers reference are the failure modes.

---

### Actionable Summary for Decision-Makers

| If you are... | Do this today |
|---|---|
| Running multi-tenant inference via gateway | Upgrade LiteLLM to include #60975 + #61253; grep ingress logs for `litellm_credential_name` |
| Operating vLLM with KV offload/prefix caching | Pin known-good; avoid mixed retention-mask workloads until #77329 lands |
| Serving on RTX 50-series locally | Avoid until Blackwell FA crash (#20655) resolves; do not trust `OLLAMA_FLASH_ATTENTION=0` as opt-out |
| Fine-tuning on AMD RDNA3/RDNA4 | Pause Qwen4-35B-A3B production; ROCm correctness cluster unresolved since b13171 |
| Building agentic tool-calling | Validate tool-call round-trips end-to-end; three of five projects have documented tool-name/argument corruption or drop bugs |
| Capacity-planning LiteLLM proxy | Add 46% CPU headroom or pin to pre-1.105.1 line until #59919 resolves |
| Shipping GGUF quantized models | Pin llama.cpp + Unsloth commit; test load against mid-December shape change (#25644, #34134) |

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-24

## 1. Today's Highlights

No new releases landed in the last 24 hours, but the issue/PR pipeline is unusually active around **KV cache offloading correctness and overhead** — three separate PRs (#77329, #77336, #77321-fix) target silent token divergences and stalled drains in `OffloadingConnector`. Kernel and backend work is also heavy: SM120 fused-MoE consolidation, ROCm FP8-KV attention for gfx950, and Intel XPU sparse-MLA prefill optimization all saw movement. A security-relevant PR (#75566) proposes extending `--api-key` auth to root-level inference and control endpoints, which currently bypass `AuthenticationMiddleware`.

## 2. Releases & Breaking Changes

**No new releases in the last 24h.**

One proposed breaking change worth tracking: **PR #75566** ([link](https://github.com/vllm-project/vllm/pull/75566)) would require `--api-key` on root-level endpoints (`/invocations`, `/generative_scoring`, `/pooling`, `/classify`, `/score`, `/rerank`, `/scale_elastic_ep`, `/is_scaling_elastic_ep`). If merged, deployments relying on these paths without auth will begin returning 401.

## 3. New Model & Hardware Support

- **SM120 (RTX 5090 / RTX PRO 6000) fused-MoE consolidation** — RFC #71480 ([link](https://github.com/vllm-project/vllm/issues/71480)) proposes collapsing 6 overlapping MoE backend paths into a coherent default, with a benchmark matrix for Q4 2026 kernel consolidation.
- **ViT Full CUDA Graph tracker** — #38175 ([link](https://github.com/vllm-project/vllm/issues/38175)) continues, targeting Qwen3-VL, Qwen3.5, GLM-V, Kimi K2.5 vision encoders.
- **`mm_device_do_normalize` rollout** — #72871 ([link](https://github.com/vllm-project/vllm/issues/72871)) tracks ~40 architectures now defaulting to GPU-side image rescale/normalize (uint8 pixels + fused kernel).
- **Native Qwen4 tokenizer** requested — #72851 ([link](https://github.com/vllm-project/vllm/issues/72851)); currently requires `--trust-remote-code`.
- **DeepSeek-V4.1-Flash on SM120 field report** — #56700 ([link](https://github.com/vllm-project/vllm/issues/56700)) documents a working 1M-context config on 8× RTX PRO 6000.
- **FLASHMLA dense backend bugfix** — PR #77009 ([link](https://github.com/vllm-project/vllm/pull/77009)) skips unsupported head sizes / `kv_lora_rank` (e.g. `head_size=320` on Hopper with fp8 KV cache) instead of crashing at warmup.

## 4. Performance & Optimization

- **Intel XPU sparse MLA prefill** — PR #77217 ([link](https://github.com/vllm-project/vllm/pull/77217)) targets `_bf16_mla_sparse_kernel`, which consumes **47.6% of GPU time (~52.5 ms/call)** on DeepSeek-V4 prefill at `16:4096:1`, TP=8 on Arc Pro B60; fixes register spilling at `num_warps=4`.
- **KV offload zero-overhead goal** — #77160 ([link](https://github.com/vllm-project/vllm/issues/77160)): idle `OffloadingConnector` should have no measurable throughput impact or first-token penalty.
- **ROCm FP8-KV attention (gfx950)** — PR #76533 ([link](https://github.com/vllm-project/vllm/pull/76533)): host-side sequence lengths, longer multi-extend chunks, and decode steps at planned row counts via amd_kernels.
- **ROCm DSv4.1 monokernel replay** — PR #76754 ([link](https://github.com/vllm-project/vllm/pull/76754)) runs replay parts of eager prefill inside CUDA graphs on MI300X.
- **KV lookup-time view caching** — #64572 ([link](https://github.com/vllm-project/vllm/issues/64572)): Triton/eager attention backends re-derive K/V cache views on every call; same class as #59534.
- **SleepMode CPU weight backup reuse** — PR #77337 ([link](https://github.com/vllm-project/vllm/pull/77337)): skip re-copying weights on repeated level-1 sleep/wake cycles.
- **Batch-invariance tracking** — #27433 ([link](https://github.com/vllm-project/vllm/issues/27433), 113 comments) remains the top-discussed item.

## 5. Stability & Regressions

Ranked by severity:

1. **Silent token divergence from CPU prefix hits** — PR #77329 ([link](https://github.com/vllm-project/vllm/pull/77329)) fixes #77321: `OffloadingConnector` uses the storing request's retention mask, so a *different* request can hit the same chunk and get incorrect tokens. **Fix PR exists.**
2. **P/D disaggregation decode mismatch with `repetition_penalty != 1.0`** — #63693 ([link](https://github.com/vllm-project/vllm/issues/63693)) now CLOSED; affected NixlConnector on RTX 5090 (v0.32.0, also v0.27.1).
3. **Qwen4-35B-A3B-FP8 infinite tool-call loop** — #72149 ([link](https://github.com/vllm-project/vllm/issues/72149)): `reasoning_tokens` drops to 0 and the model loops when `reasoning_effort` is low/high; works at `none`. Reproduced TP=1 and TP=2 on L40S.
4. **NVFP4 CuTeDSL MoE GC leak** — PR #77338 ([link](https://github.com/vllm-project/vllm/pull/77338)) fixes #76920: MoE layers on FlashInfer CuTeDSL backend never garbage-collected, leaking GPU memory in RL loops and tests.
5. **Inkling int32 pointer-offset overflow** — PR #74480 ([link](https://github.com/vllm-project/vllm/pull/74480)): `_q_kernel` wraps at 2^31 causing illegal memory access; same expression also in `_rel_proj_low_latency_kernel_*`.
6. **OffloadingConnector idle drain stall** — PR #77336 ([link](https://github.com/vllm-project/vllm/pull/77336)): `cpu.invalidate` requests can leave prefix in CPU cache after the engine idles.
7. **ROCm extensible KV sizing under-count** — PR #76999 ([link](https://github.com/vllm-project/vllm/pull/76999)): `hipMemGetInfo` omits GPU page tables beyond a fixed reserve.
8. **Speculative decode draft input gap** — PR #73796 ([link](https://github.com/vllm-project/vllm/pull/73796)): `_prepare_prefill_inputs_kernel` only filled the accepted prefix while `propose()` runs the whole scheduled window.
9. **Responses API `previous_response_id` drops tool context** — #43244 ([link](https://github.com/vllm-project/vllm/issues/43244)): `function_call`/`function_call_output` lost from stored context.
10. **cgroup CPU quota mis-detection** — PR #76176 ([link](https://github.com/vllm-project/vllm/pull/76176)): co-mounted cgroup v1 `cpu,cpuacct` and mount-root quotas missed in containerized deploys.

## 6. What This Means for Application Developers

- **If you use KV offloading / prefix caching in production: pin carefully and watch #77329.** A CPU prefix hit today can silently change output tokens across requests — a correctness issue, not just a perf one. The fix is proposed; until it lands, avoid mixing retention-mask-varying workloads on shared offload tiers.
- **Agentic and RL workloads: two items directly affect you.** The NVFP4 MoE GC leak (#77338) matters for RL loops that spin engines up and down; the Qwen4 tool-call loop (#72149) matters for multi-turn agents on that model — set `reasoning_effort=none` as a temporary workaround if you hit it.
- **Auth surface is about to tighten if #75566 merges.** Audit any clients hitting root-level paths (`/invocations`, `/rerank`, `/score`, `/classify`, `/pooling`) behind a gateway before upgrading.
- **Lower time-to-first-token for multi-turn sessions is an explicit goal.** The zero-overhead OffloadingConnector work (#77160) and prefetch-hint consumption (#70499) target exactly this — track these if you run chat/agentic traces with high prefix reuse.
- **Hardware-specific gains are coming** on SM120 (RTX 5090/PRO 6000), gfx942 (MI300X), gfx950, and Intel Arc — if you're on any of these, the kernel PRs above are worth watching for the next release train.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-24

## 1. Today's Highlights

No new releases landed in the last 24 hours, but the project is processing a heavy wave of RFCs and roadmap issues around PD disaggregation, speculative decoding, and physical AI serving. Stability attention is concentrated on the Ascend/NPU and ROCm backends, plus a cluster of HiCache correctness bugs around KV eviction and backup. On the PR side, kernel fusion work (LTX-2 diffusion), NPU DeepSeek-V4 support, and CPU-side FP8 BMM for MLA are the most notable in-flight changes.

## 2. Releases & Breaking Changes

None in the last 24 hours.

## 3. New Model & Hardware Support

- **[PR #61036](https://github.com/sgl-project/sglang/pull/61036)** — Intel CPU: adds FP8 W8A8 BMM kernel for DeepSeek MLA (sgl-kernel), extending MLA acceleration beyond GPU-only paths.
- **[PR #60692](https://github.com/sgl-project/sglang/pull/60692)** — Ascend 950: BF16 rollout support for DeepSeek-V4-Flash post-training, keeping KV entries and index keys in BF16 natively.
- **[PR #54400](https://github.com/sgl-project/sglang/pull/54400)** — Ascend A3/A5: interleaved prefill context parallelism for DeepSeek-V4.1 (TP8↔CP8, TP16↔CP16, `--attn-dp-size 1`).
- **[PR #60933](https://github.com/sgl-project/sglang/pull/60933)** — NPU: Ascend Triton backend for Gated DeltaProduct (GDP) linear attention, replacing the FlashInfer SM90/SM100-only route.
- **[PR #52884](https://github.com/sgl-project/sglang/pull/52884)** — SM107 (Blackwell): localized MoE plus `flashinfer_prims_ts` backend for muse-spark, exploiting locality-domain weight placement.
- **[Issue #60660](https://github.com/sgl-project/sglang/issues/60660)** — Tracking issue for RTX PRO 6000 Blackwell (SM120) performance baselines and per-variant defaults (memory/PCIe topology differences).
- **[Issue #43671](https://github.com/sgl-project/sglang/issues/43671)** *(closed, inactive)* — Native SANA-Sprint 0.6B diffusion support request was not completed.

## 4. Performance & Optimization

- **[PR #60908](https://github.com/sgl-project/sglang/pull/60908)** — LTX-2 / LTX-2.3 diffusion: fuses residual + RMSNorm + single/dual adaLN modulation across all 48 blocks, eliminating repeated full-tensor `[B, T, D]` kernel launches (D=4096 video, D=2048 audio).
- **[PR #61019](https://github.com/sgl-project/sglang/pull/61019)** & **[PR #61038](https://github.com/sgl-project/sglang/pull/61038)** — DeepSeek-OCR: CUDA-graph replay of the vision encoder per crop-count bucket, and shipping OCR-2 pixels as uint8 hashed in the tokenizer worker instead of float32 pickled on CPU.
- **[PR #53966](https://github.com/sgl-project/sglang/pull/53966)** — `VerifyMetadataRunner` overlaps target-verify graph metadata prep with the draft graph in DFlash decode rounds.
- **[PR #58055](https://github.com/sgl-project/sglang/pull/58055)** — `CooperativeLoad` model loader: zero-dependency streaming weight loading.
- **[Issue #60553](https://github.com/sgl-project/sglang/issues/60553)** — New roadmap: KV transfer optimization in PD disaggregation for agentic/multi-turn workloads with long cached prefixes.
- **[Issue #23705](https://github.com/sgl-project/sglang/issues/23705)** — Adaptive speculative decoding roadmap (19 comments, 9 👍): dynamically sizing speculation depth to phase acceptance rates.
- **[Issue #43098](https://github.com/sgl-project/sglang/issues/43098)** — Agentic cache scheduling Q4 roadmap: supernode-wide L1/L2 KV sharing, HBM lending.

## 5. Stability & Regressions

Ranked by severity:

1. **[Issue #60935](https://github.com/sgl-project/sglang/issues/60935)** — HiCache HF3FS: a read can return **another key's page as a hit** if the page is evicted and reused mid-read. Silent data corruption risk; no fix PR referenced yet.
2. **[Issue #60965](https://github.com/sgl-project/sglang/issues/60965)** — `--attention-backend flashinfer` + `--dcp-size 2` + NGRAM on MLA loads but **crashes on first target-verify forward** (`q_nope` row mismatch). Invalid combination is not rejected at startup.
3. **[Issue #60581](https://github.com/sgl-project/sglang/issues/60581)** — HiCache: running `ignore_eos` request aborted with OOM while a finished request's KV is still being backed up to host — retraction logic doesn't account for in-flight backups.
4. **[Issue #60841](https://github.com/sgl-project/sglang/issues/60841)** — `_dcp_lse_combine_kernel` propagates **NaN** from zero-weight empty shards (`lse = -inf`) in decode context parallelism.
5. **[Issue #59733](https://github.com/sgl-project/sglang/issues/59733)** — gpt-oss-20b + `--dcp-size 2` on Triton: scheduler asserts on layer-0 SWA window sub-pool write-id bundling (sm86).
6. **[Issue #59561](https://github.com/sgl-project/sglang/issues/59561)** — ROCm: Phi-3-mini-4k returns incoherent text with the aiter attention backend on MI300X (Triton path fine) — repro on v1.0.1.
7. **[Issue #52423](https://github.com/sgl-project/sglang/issues/52423)** — `radix_eviction_policy=priority` ignores `--schedule-low-priority-values-first`, **evicting highest-priority prefixes first**.
8. **[Issue #56122](https://github.com/sgl-project/sglang/issues/56122)** — GLM-5.3-Flash MTP + prefill CP: draft prefill extend crashes in `cp_interleave_input_ids` when the prompt pads to a larger graph bucket.
9. **[Issue #60165](https://github.com/sgl-project/sglang/issues/60165)** — muse_glimmer 1.5 + DFLASH on TP2 (sm_120): draft-verify CUDA graph capture hangs, server never healthy.
10. **[Issue #60423](https://github.com/sgl-project/sglang/issues/60423)** — `dots` and `xing4_0` tool-call parsers strip indentation/trailing newlines from string arguments — corrupted multi-line code args in tool calls.
11. **[Issue #45929](https://github.com/sgl-project/sglang/issues/45929)** *(closed)* — `--enable-lmcache` with disabled radix cache crashed scheduler on first idle (0.5.22).
12. **[Issue #45842](https://github.com/sgl-project/sglang/issues/45842)** *(closed)* — `/v1/systemone` requests not aborted on client disconnect (0.5.22).

Also active: **[Issue #17050](https://github.com/sgl-project/sglang/issues/17050)** CI tracker reports 1 broken, 19 flaky, 957 recently fixed as of 2026-12-24 00:59 UTC.

## 6. What This Means for Application Developers

- **Tool-calling on `dots`/`xing4_0` parsers is unsafe for code generation today** (Issue #60423). If your agent passes code blocks or indented strings as tool arguments, audit for whitespace corruption or pin to a known-good version.
- **HiCache users serving agentic workloads should treat HF3FS reads as suspect** (Issue #60935) — cross-key page returns are a correctness hazard, not just availability.
- **New gateway work is coming for external routers**: [Issue #55024](https://github.com/sgl-project/sglang/issues/55024) proposes a full loopback mode over `sglang.api.v1`, and [PR #41087](https://github.com/sgl-project/sglang/pull/41087) finally forwards `priority` through `/v1/responses` so priority scheduling actually applies to Responses API traffic.
- **PD disaggregation is getting a real control plane**: [PR #53217](https://github.com/sgl-project/sglang/pull/53217) moves Mooncake onto the versioned `Transport` interface from RFC #46455, and [PR #57871](https://github.com/sgl-project/sglang/pull/57871) fixes stale KV endpoints after `--enable-pd-role-switch`. If you run role-switch in production, this pairing is the one to track.
- **Speculative decoding tuning will become workload-adaptive** (Issue #23705) — relevant if your traffic mixes short agentic turns with long-context generation where acceptance rates swing.
- **Unit-test hygiene is being enforced repo-wide** ([PR #61029](https://github.com/sgl-project/sglang/pull/61029), [PR #61032](https://github.com/sgl-project/sglang/pull/61032)) — expect contributor-facing lint rules, not runtime impact.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-24

## 1. Today's Highlights

A quiet day relative to recent landing volume: the release stream is dominated by backend hardening (OpenCL padding/startup, Vulkan shared-memory alignment, WebGPU device teardown) rather than headline features. The most consequential work in flight is on MoE performance — a new fused top-k CUDA path for 40-expert models ([#35734](https://github.com/ggml-org/llama.cpp/pull/35734)) and a disk-backed host cache tier for routed experts ([#33248](https://github.com/ggml-org/llama.cpp/pull/33248)) — with the former directly closing a user-reported gap. On the stability side, the LTS-relevant `llama_batch_ext` path for multimodal embeddings landed ([b13671](https://github.com/ggml-org/llama.cpp/releases)), but a regression in that same subsystem remains open against Gemma 4 + `--mmproj` + MTP.

## 2. Releases & Breaking Changes

**Builds b13667–b13678** shipped in the last 24h. No API-breaking changes flagged in release notes this cycle; the changes are backend-local or additive.

- **b13671** — `server`: multimodal embeddings now flow through `llama_batch_ext` directly, and the previous mtmd batch is released before encoding the next one ([#35273](https://github.com/ggml-org/llama.cpp/pull/35273)). *Integration note:* any downstream code that assumed mtmd embeddings were staged separately from `llama_batch` should re-verify against this build.
- **b13675** — `jinja`: `count` argument support in string `replace`, including negative counts ([#35652](https://github.com/ggml-org/llama.cpp/pull/35652)). This affects chat-template evaluation only; templates relying on the old "ignore count" behavior may now silently truncate replacements.
- **b13678** — `opencl`: `PAD_REFLECT_1D` support, with a deliberate fallback to regular `PAD` when an older external `pad.cl` lacks the reflection kernel ([#35692](https://github.com/ggml-org/llama.cpp/pull/35692)). This is a compatibility-conscious change, not a break.

No config-schema or GGUF format changes today. The `expert_weights_norm` metadata addition in [PR #34134](https://github.com/ggml-org/llama.cpp/pull/34134) is still open and will require reconversion of affected Qwen2-MoE/Qwen3-MoE/OLMoE checkpoints once merged.

## 3. New Model & Hardware Support

- **Ascend NPU:** [PR #34803](https://github.com/ggml-org/llama.cpp/pull/34803) adds AscendC kernel build support plus a CANN implementation of `GGML_OP_GATED_DELTA_NET` for Ascend 910B/310P, enabling GDN-containing models (Qwen3.5 family) to run the op on-device.
- **Cross-encoder reranking:** [PR #24083](https://github.com/ggml-org/llama.cpp/pull/24083) adds `nvidia/llama-nemotron-rerank-1b-v2` — a LLaMA-3.2-1B bidirectional backbone with a score head — including converter and server surfaces. Relevant if you're building RAG pipelines that need a reranker inside the same runtime.
- **HRX backend:** [PR #35735](https://github.com/ggml-org/llama.cpp/pull/35735) enables Windows self-hosted CI on Strix Halo and Radeon R9700, indicating the HRX backend is maturing toward supported status.
- **Pascal (sm_61):** [PR #35698](https://github.com/ggml-org/llama.cpp/pull/35698) adds a native DP4A GQA flash-attention kernel — first of three patches, so expect partial coverage only.
- **MoE dispatch gap closed:** [PR #35734](https://github.com/ggml-org/llama.cpp/pull/35734) enables the existing fused CUDA MoE top-k kernel for **40-expert** models (top-8), with a new one-token test alongside the 22-token case. This addresses [issue #35711](https://github.com/ggml-org/llama.cpp/issues/35711); note it specifically targets non-power-of-2 expert counts.

## 4. Performance & Optimization

Concrete numbers where the PR authors provided them:

- **CUDA Hopper MMVQ:** [PR #34982](https://github.com/ggml-org/llama.cpp/pull/34982) extends the small-k batch-1 kernel to all matrices ≥2048 rows regardless of K. Reported **1.00–1.33× faster token generation on H200** and **1.00–1.26× on H100** across tested models; no regressions reported.
- **Vulkan NVFP4 matmul:** [PR #35733](https://github.com/ggml-org/llama.cpp/pull/35733) — float `mmv` wins for n=1 on native-fp4 hardware, `mmvq` wins for n≥2. RTX 5090 bench data is in the PR body.
- **MoE expert caching:** [PR #33248](https://github.com/ggml-org/llama.cpp/pull/33248) introduces a **host RAM tier** between GGUF files and the device cache (`GGUF → host tier → device cache`). This is the infrastructure for the long-requested disk/host offload for routed experts; watch this one closely if you serve large MoE models on constrained VRAM.
- **Scheduler reservation fix:** [PR #35280](https://github.com/ggml-org/llama.cpp/pull/35280) stops `ggml_backend_sched_alloc_splits` from dropping the worst-case plan set by `sched_reserve` when backend assignment changes — i.e., decode-vs-prefill re-planning with `--n-cpu-moe` and op offload. This is a correctness-of-memory-planning fix with performance consequences (fewer re-allocation stalls).
- **SYCL FA FP16 tiles:** [PR #31968](https://github.com/ggml-org/llama.cpp/pull/31968) tunes 34 of 47 rows for Arc Pro B70; the rest left stock due to regressions.
- **OpenCL warm-cache misses:** [PR #35699](https://github.com/ggml-org/llama.cpp/pull/35699) fixes three remaining causes of warm program-cache misses, building on #35535. Expect lower first-token latency on repeated runs, notably for FlashAttention programs on Gemma-4.
- **Vulkan TQ1_0:** [PR #35728](https://github.com/ggml-org/llama.cpp/pull/35728) remaps the 256-element block across 32 lanes with subgroup reductions — zero idle lanes on `qh`.
- **Findings worth knowing:** [Issue #35701](https://github.com/ggml-org/llama.cpp/issues/35701) reports that on RDNA2 (RX 6800 XT / RADV), `codegen` **speeds up** no-draft decode by 2.3–5.8% but **drops DFlash2 acceptance from 75.4% to 65.2%**, netting **−16.7% tok/s** with speculative decoding enabled. If you run DFlash2 on RDNA2, this is a real configuration-level regression, not a crash.

## 5. Stability & Regressions

Ranked by severity and blast radius:

1. **[OPEN] Gemma 4 + `--mmproj` + MTP aborts on startup** — `GGML_ASSERT(ubatch->embd_state)` fails; regression introduced in #30257. [Issue #30698](https://github.com/ggml-org/llama.cpp/issues/30698), 10 comments, 7 👍. HIP backend, high interest. Given today's b13671 touched the mtmd→`llama_batch_ext` path, this is the single most important item to track for multimodal deployments. No fix PR visible yet.
2. **[OPEN] DFlash2 + `--split-mode tensor` `GGML_ASSERT` crash** in `ggml-backend-meta.cpp` during graph allocation; identical config works under `--split-mode layer`. [Issue #28777](https://github.com/ggml-org/llama.cpp/issues/28777). Workaround exists (layer split).
3. **[OPEN] Vulkan 8-bit storage without feature check** — shaders read `uint8_t` SSBO fields via `GL_EXT_shader_8bit_storage` without verifying `storageBuffer8BitAccess`; wrong results on Turnip Adreno 6xx across many quant types. [Issue #35219](https://github.com/ggml-org/llama.cpp/issues/35219). Silent wrongness is worse than a crash here — treat Adreno 6xx Vulkan as suspect.
4. **[OPEN] SYCL correctness cluster** — non-contiguous input mishandling across several ops ([#35537](https://github.com/ggml-org/llama.cpp/issues/35537)) and `SOFT_MAX` returning wrong values for row widths like 496 and 1000 ([#35541](https://github.com/ggml-org/llama.cpp/issues/35541)). Both on recent master, Arc B-series. Numerical, so validate outputs rather than trusting throughput.
5. **[OPEN] CUDA `GROUP_NORM` partial-group bug** — fixed by [PR #35738](https://github.com/ggml-org/llama.cpp/pull/35738); `group_size` global offsets bleed across samples when groups are unequal.
6. **[OPEN] RISC-V SpacemiT K3 stack smashing** in `llama_context::decode` on the A100/IME2 path, X100/IME1 unaffected. [Issue #35341](https://github.com/ggml-org/llama.cpp/issues/35341).
7. **[OPEN] ZenDNN + Vulkan linker failure** — "failed to set dynamic section sizes: bad value" on Arch. [Issue #35119](https://github.com/ggml-org/llama.cpp/issues/35119). Build-system, no fix PR.
8. **[CLOSED] Vulkan VAE garbling under low VRAM** (stable-diffusion.cpp) — closed as stale; if you still hit it, reopen with a fresh repro. [Issue #24943](https://github.com/ggml-org/llama.cpp/issues/24943).

Also closed today: an OpenAI-compat embeddings gap remains open — the `dimensions` parameter is still unsupported ([#25210](https://github.com/ggml-org/llama.cpp/issues/25210), open since July), which matters for anyone relying on Matryoshka-style embedding truncation via the standard API.

## 6. What This Means for Application Developers

- **MoE serving gets cheaper and faster, in two directions at once.** The 40-expert fused top-k dispatch ([#35734](https://github.com/ggml-org/llama.cpp/pull/35734)) removes a real perf cliff for non-power-of-2 expert counts, while the host-tier expert cache ([#33248](https://github.com/ggml-org/llama.cpp/pull/33248)) attacks the VRAM ceiling. If you operate MoE models, both are worth following to merge.
- **Multimodal + MTP is not a safe combination right now.** [#30698](https://github.com/ggml-org/llama.cpp/issues/30698) is an open startup abort, and today's `llama_batch_ext` change ([b13671](https://github.com/ggml-org/llama.cpp/releases)) touches the same code. Pin your build and test explicitly if you depend on Gemma 4 vision plus a draft model.
- **Don't enable speculative decoding on RDNA2 without measuring.** The codegen/DFlash2 tradeoff in [#35701](https://github.com/ggml-org/llama.cpp/issues/35701) inverts for different configurations, and the acceptance-rate drop is not obvious from throughput alone. Benchmark both paths on your actual hardware.
- **Adreno 6xx on Vulkan is a numerical hazard, not a crash.** [#35219](https://github.com/ggml-org/llama.cpp/issues/35219) produces wrong results silently across quant types. Validate outputs if you ship to mobile Vulkan.
- **Reranking can now live in-process.** [PR #24083](https://github.com/ggml-org/llama.cpp/pull/24083) brings an NVIDIA cross-encoder reranker with converter and server support — useful for RAG stacks currently round-tripping to a separate inference service.
- **`--split-mode layer` is the reliable escape hatch** for the tensor-split assert in [#28777](https://github.com/ggml-org/llama.cpp/issues/28777); build fallback logic into your launcher rather than assuming tensor parallelism works everywhere.
- **Normalization metadata is coming to MoE GGUFs.** [PR #34134](https://github.com/ggml-org/llama.cpp/pull/34134) will require reconverting affected Qwen2-MoE/Qwen3-MoE/OLMoE checkpoints; checkpoints converted without `expert_weights_norm` may diverge from the Transformers reference. Budget reconversion time before you adopt it.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-24

## 1. Today's Highlights
No new releases landed in the last 24 hours, but the issue tracker is active with two notable correctness problems: a CUDA flash-attention crash on Blackwell (RTX 5060) that `OLLAMA_FLASH_ATTENTION=0` fails to reliably mitigate, and a VRAM prediction bug that over-counts KV cache 4–8x for hybrid (recurrent/SSM) models, evicting runners pinned with `keep_alive=-1`. On the PR side, `jmorganca` reshaped the desktop app (new design with opt-in Agent mode) and rewrote Muse Glimmer tool calling, while CI work brought the slowest macOS job from ~15m down to ~4m.

## 2. Releases & Breaking Changes
None. No new version tags in the last 24h.

## 3. New Model & Hardware Support
- **RTX 5060 Laptop (Blackwell) / CUDA** — Intermittent crash in `fattn-mma-f16.cuh` with `gemma4:12b`; the documented disable switch is not reliably honored. [#20655](https://github.com/ollama/ollama/issues/20655)
- **Strands Decider v2 (Gemma 4 bases, E2B→31B)** — Feature request to add support alongside the existing v1 (Qwen3.5 2B + pointer head) on the MLX engine. [#20738](https://github.com/ollama/ollama/issues/20738)
- **Muse Glimmer 1.0/1.5 MLX** — Parser and renderer rewritten and tested against Meta's server code; also preserves prompt cache when a client edits a reply before round-tripping. [#20855](https://github.com/ollama/ollama/pull/20855)
- **Hybrid/recurrent-SSM architectures (Qwen3.5/3.8, Qwen3-Next-style)** — Currently mis-handled in VRAM prediction; see Stability section. [#19463](https://github.com/ollama/ollama/issues/19463)
- **GLM46/47/53 tool-call parsers** — Proposal to guard closed `<tool_call>` parsing when foreign markup is quoted in prose and `functionName` is undeclared. [#20837](https://github.com/ollama/ollama/issues/20837)
- **qwen3.8:27b-mlx** — Provenance question raised about source revision and NVFP4 conversion for the official build (digest `101561134c01`). [#20848](https://github.com/ollama/ollama/issues/20848)

## 4. Performance & Optimization
- **CI wall-clock: macOS job 15m21s → 3m52s; macOS race 13m32s → 5m31s; Windows 7m11s → 3m20s.** Go suite sped up via targeted test-skipping logic. [#20730](https://github.com/ollama/ollama/pull/20730), [#20861](https://github.com/ollama/ollama/pull/20861)
- **Speculative decoding depth now configurable globally** — `OLLAMA_DRAFT_NUM_PREDICT` added to `envconfig`, replacing the hardcoded default of 4 in `api.DefaultOptions()`. [#20844](https://github.com/ollama/ollama/issues/20844), [#20857](https://github.com/ollama/ollama/pull/20857)
- **MLX prefix-cache correctness fix in flight** — Prevents local/peer/disk prefix restores from crossing causal media expansions, avoiding reuse of vision-dependent KV state (this is the memory of the correctness issue below). [#20859](https://github.com/ollama/ollama/pull/20859)
- **MLX tokenizer NFC boundary fix** — Splitting a prompt between a base char and combining accent previously produced divergent token IDs (e.g. `cafe` + `\u0301 noir` → `[924 1859 53839 55562]` instead of `[924 58858 55562]`). [#20862](https://github.com/ollama/ollama/pull/20862)

## 5. Stability & Regressions
Ranked by severity:

1. **CUDA flash-attention crash on RTX 5060 Laptop / Blackwell (High).** Intermittent failure in `fattn-mma-f16.cuh`; `OLLAMA_FLASH_ATTENTION=0` does not reliably disable FA, so users cannot fully opt out. No fix PR referenced. [#20655](https://github.com/ollama/ollama/issues/20655)
2. **KV cache VRAM over-prediction (High).** `PredictServerVRAM` in `llm/llama_server.go` over-counts 4–8x for hybrid architectures and always bills as f16 regardless of `OLLAMA_KV_CACHE_TYPE`; combined with the `predicted > 80%` eviction policy, this evicts runners pinned with `keep_alive=-1`. No fix PR referenced. [#19463](https://github.com/ollama/ollama/issues/19463)
3. **MLX vision prefix cache serves degraded structured output (Medium).** Same-model vision request served from a cached prefix returns worse structured output than fresh evaluation; fix PR authored and claimed to pass `go test ./mlxrunner/...`. [#20858](https://github.com/ollama/ollama/issues/20858), [#20859](https://github.com/ollama/ollama/pull/20859)
4. **Qwen4-Exp thinking-tag parsing (Medium).** Entire reply labeled as reasoning; `--hidethinking` produces nothing because end-of-thinking boundary never emitted. [#20854](https://github.com/ollama/ollama/issues/20854)
5. **Connecting the app also patches Claude Code backend routing (Medium).** If user has `CLAUDE_CODE_USE_BEDROCK=1` in `~/.claude/settings.json`, `ollama launch claude` sets the local model name but does not override the Bedrock route → API Error 400. Now closed. [#16097](https://github.com/ollama/ollama/issues/16097)
6. **Template `collate()` drops `ToolCalls` (Medium).** When consecutive `assistant` messages are merged, only the first message's `ToolCalls` survive; subsequent ones silently dropped. [#20462](https://github.com/ollama/ollama/issues/20462)
7. **Desktop app attachments silently replaced (Low/Medium).** `.docx` never extracted; non-UTF-8 `.txt`/`.csv` (UTF-16, Windows-1252) replaced by `[Binary file]` placeholder before reaching the model. [#20767](https://github.com/ollama/ollama/issues/20767), [#20773](https://github.com/ollama/ollama/issues/20773)
8. **Windows unquoted autostart path (CWE-428) (Low, security-adjacent).** Profile paths containing spaces break autostart at login. [#20671](https://github.com/ollama/ollama/issues/20671)
9. **Context overflow errors improve observability (info).** `/v1/responses` now returns `context_length_exceeded` instead of null error codes, both before and after streaming starts. [#20853](https://github.com/ollama/ollama/pull/20853), [#20836](https://github.com/ollama/ollama/pull/20836)

## 6. What This Means for Application Developers
- **Don't rely on env-var escape hatches for GPU bugs.** The Blackwell FA crash shows `OLLAMA_FLASH_ATTENTION=0` isn't a guaranteed off switch — pin known-good versions or fall back to CPU for latency-tolerant workloads on RTX 50-series.
- **Audit `keep_alive=-1` under hybrid models.** If you're running Qwen3.5/3.8 or similar SSM-hybrid models with pinned runners, expect unintended evictions from the over-counted VRAM prediction until #19463 lands.
- **Tool-calling correctness has two known holes today.** `template.collate()` silently drops `ToolCalls` from merged assistant turns, and GLM parsers can mis-fire on `<tool_call>` markup quoted in prose. If you build agents that replay multi-turn tool transcripts, validate the outbound payload server-side before relying on it.
- **Claude Code / OpenAI-compatible shims are not a clean passthrough.** Confirm `CLAUDE_CODE_USE_BEDROCK` is unset when routing through `ollama launch claude`, and normalize `error.code` handling now that `context_length_exceeded` is propagated properly on `/v1/responses`.
- **Global speculative-decoding tuning is available.** `OLLAMA_DRAFT_NUM_PREDICT` (default 4, 0 = disabled) lets you set draft depth by environment instead of per-model/per-request — useful for fleet-wide policy.
- **Desktop attachments are untrustworthy for doc-format inputs.** Don't build workflows that assume `.docx` or non-UTF-8 text files reach the model intact via the app UI.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-24

## 1. Today's Highlights

The day is dominated by **security and trust work in the proxy's credential and client-facing layers**: two PRs (#60975, #61253) close a class of attack where a virtual key could name an arbitrary stored credential in its request body and have the call run on the proxy's own provider key. The LTS line continues to receive backports for Claude thinking-replay correctness (#61250, #55549), while the `1.108.0` MCP `tools/list` regression remains the most disruptive open correctness issue on the tracker.

On the release side, only an RC (`v1.116.0-rc.1`) and two LTS patches (`v1.108.35`, `v1.108.34`) landed — there is no new stable feature release to call out.

## 2. Releases & Breaking Changes

- **v1.116.0-rc.1** — release candidate only; no stable promotion today. Cosign verification is enforced:
  `ghcr.io/berriai/litellm:v1.116.0-rc.1` → [release page](https://github.com/BerriAI/litellm/releases) (see also the release workflow referenced in the verify command).
- **v1.108.35 / v1.108.34 (LTS)** — patch releases on the `lts/1.108.x` branch. The `lts` image tag always tracks the newest LTS patch; pull `ghcr.io/berriai/litellm:lts` to stay current. Relevant backports landing today:
  - [PR #61250](https://github.com/BerriAI/litellm/pull/61250) — backports #60872/#60994/#61090/#61118 to `stable/1.115.x` for **Claude thinking-block replay** (400s on next tool result when a thinking block is dropped or reordered).
  - [PR #55549](https://github.com/BerriAI/litellm/pull/55549) — LTS copy of #54664: preserve earlier-turn reasoning for non-Anthropic Anthropic-compatible hosts (Kimi, GLM, etc.) on chat completions.

**Migration note:** operators still pinning `1.108.x` should be aware that LTS is now the patched line for Claude thinking replay; the fix is *not* yet in `stable/1.115.x` except via the backport above.

## 3. New Model & Hardware Support

- **Bedrock regional host fallback** — [PR #57341](https://github.com/BerriAI/litellm/pull/57341) makes `bedrock/*` wildcard signing fall back to the regional host when `aws_bedrock_control_plane_endpoint` is malformed or the control-plane listing fails. Fixes `/v1/models` returning empty after #50840.
- **Bedrock interleaved thinking** — [PR #47939](https://github.com/BerriAI/litellm/pull/47939) forwards the `interleaved-thinking-2025-05-14` beta on both Invoke and Converse. Today the proxy silently drops the header, so thinking budgets larger than `max_tokens` fail downstream.
- **Bedrock `service_tier="ultrafast"`** — [Issue #60746](https://github.com/BerriAI/litellm/issues/60746) (closed): the OpenAI-compatible Bedrock Runtime endpoint accepts `ultrafast` on supported models but LiteLLM either drops it (`drop_params=True`) or rejects the request (`drop_params=False`). Fix landed.
- **Soniox realtime** — [PR #57047](https://github.com/BerriAI/litellm/pull/57047): native Soniox WebSocket support behind a virtual key, with model-access and budget checks at connection time and tagged spend recorded for stream duration.

## 4. Performance & Optimization

- **Proxy CPU per request regression** — [Issue #59919](https://github.com/BerriAI/litellm/issues/59919) (OPEN, p1): measured **+46% CPU per request from v1.105.1 to v1.114.1** across 8 images with identical config and a stub upstream. No fix PR linked yet — this is the highest-impact open perf regression.
- **MCP `tools/list` stall** — [Issue #50065](https://github.com/BerriAI/litellm/issues/50065) (CLOSED): `v1.108.0` MCP `tools/list` blocked **18–50 s** on the legacy subscription listener for pre-2026 protocol clients (e.g. Python `mcp` SDK used by Open WebUI). Closed, but watch for follow-on reports.
- **Streamed `/v1/messages` memory retention** — [PR #61247](https://github.com/BerriAI/litellm/pull/61247): since #60925, every finished streamed `/v1/messages` call kept its log record alive until the next full cleanup pass due to a self-referential keepalive wrapper. Fix in flight; currently red on the scheduled integration test.
- **Large dead-code removal** — [PR #61252](https://github.com/BerriAI/litellm/pull/61252): ~440 unreferenced functions/classes/modules removed under `litellm/`. No route or config changes, but worth a skim if you vendor internal helpers.

## 5. Stability & Regressions

Ranked by severity (all links resolve to the tracker):

1. **Credential confusion via request body** — [PR #60975](https://github.com/BerriAI/litellm/pull/60975) (security). A virtual key could name any stored credential in `litellm_credential_name` and run on that provider key, including another team's. Fix refuses the name unless `allow_client_side_credential...` is explicitly enabled. Follow-up [PR #61253](https://github.com/BerriAI/litellm/pull/61253) makes an unknown/unloaded credential name fail with a **400 naming the credential** instead of silently falling back to the proxy's default key and URL. **Action: upgrade, and audit request logs for unexpected `litellm_credential_name` values.**
2. **Container images vs. PyPI wheel drift** — [Issue #59341](https://github.com/BerriAI/litellm/issues/59341): `litellm==1.114.0` wheels ship **without the Admin UI** (`_experimental/out` missing), `/ui` 404s. If you run pip-based proxies, verify the UI bundle after upgrade or use the container image.
3. **Spurious zero-token overwrite** — [Issue #60554](https://github.com/BerriAI/litellm/issues/60554) (p2): upstream relays returning both valid Chat token metrics *and* zeroed Responses-API fields cause `prompt_tokens`/`completion_tokens` to be overwritten to 0 and spend logged as `$0.00`. Silent billing/quota corruption — track this if you relay through third-party gateways.
4. **Router cooldown starvation** — [Issue #60738](https://github.com/BerriAI/litellm/issues/60738) (p2): when the sole healthy deployment returns 503s under load (e.g. vLLM `--max-num-queued-reqs`), the router cools it down too, leaving **no deployments available**. Also related: [Issue #60641](https://github.com/BerriAI/litellm/issues/60641) — an empty ordered fallback masks a provider **401 as a 429**, hiding the real error.
5. **`max_parallel_requests` false 429s** — [Issue #60721](https://github.com/BerriAI/litellm/issues/60721) (p2): with two replicas sharing Redis, a key at exactly its limit gets 429s; single-replica load is clean. Reproducible and clearly a distributed accounting bug.
6. **MCP auto-execute hijacks client tools** — [Issue #37031](https://github.com/BerriAI/litellm/issues/37031): a server-side MCP tool with `require_approval: "never"` swallows client-side `tool_use` from Claude Code, breaking all non-MCP tools with "Error executing tool". Long-standing, still open, high agent-impact.
7. **Streamed tool-call name/id truncation** — [Issue #44392](https://github.com/BerriAI/litellm/issues/44392) (p2): when a provider streams a function name or id in fragments, only the last fragment survives (`get_` + `weather` → `weather`).
8. **DB-unavailable mode drops spend logs** — [Issue #61012](https://github.com/BerriAI/litellm/issues/61012) (p1): with `allow_requests_on_db_unavailable: true` and IAM-token DB auth, spend logs are silently dropped and readiness flaps between connected/disconnected.
9. **Guardrail load-balancing defect** — [PR #50223](https://github.com/BerriAI/litellm/pull/50223): a guardrail listed twice under one name ran **both copies on every request** rather than splitting traffic (two regions = two Bedrock calls). Fix routes one copy per check, sticky per stream.
10. **OTel attribute loss** — [Issue #45284](https://github.com/BerriAI/litellm/issues/45284): with `turn_off_message_logging: true`, `gen_ai.operation.name` is never set on `litellm_request` spans because the attribute is assigned after an early return.
11. **UI/OpenAPI drift on main** — [PR #61241](https://github.com/BerriAI/litellm/pull/61241): regenerates the lazy OpenAPI snapshot and dashboard types after #59990 changed the guardrail list query parameter; `ui-api-types` and `lint passed` were red. Housekeeping, but a reminder that main can be briefly stale.

## 6. What This Means for Application Developers

- **Patch for the credential bug is the priority this week.** If you hand out virtual keys to untrusted tenants (or any multi-team setup), upgrade to a build containing #60975 + #61253 and grep your ingress logs for `litellm_credential_name` in request bodies. The old behavior — silently falling back to the proxy's own provider key and default URL on a typo'd credential — is both a security and a cost surprise.
- **Agent clients (Claude Code, Open WebUI, Cursor-style tools) are the sharpest edge.** Three of the top issues — #37031 (MCP auto-execute), #44392 (fragmented tool names), #38535 (finish-reason-as-failure policy) — bite specifically when the client sends its own tools alongside MCP tools or relies on `stop_reason` for quota detection. If your agent stack routes through LiteLLM, pin to a known-good version and test tool-call round-trips end to end, not just chat completions.
- **Spend accounting is not yet trustworthy through relays.** #60554 and #60742 (Azure Flex billed at Standard rates) both corrupt cost data without returning an error. If you bill customers on LiteLLM's spend logs, reconcile against provider invoices before enabling autorotation/quotas on those paths.
- **Budget for proxy CPU growth.** The +46% CPU/request regression from v1.105.1 → v1.114.1 (#59919) means capacity plans sized on 1.105.1 are now under-provisioned. Until a fix lands, either pin to the older line or add headroom.
- **If you use LTS, you are already getting the Claude thinking fixes** via #61250/#55549 — verify your image tag resolves to `lts` and not a frozen patch, since thinking-block replay bugs surface as 400s on the *next* tool result, which is easy to misattribute to your agent loop.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-24

## 1. Today's Highlights

A large batch of Studio-focused PRs landed today, headlined by **v0.1.941-beta** which brings Git integration directly into the chat (commit/push from chat, file folders, side panel, and activity view). Performance work is substantial: multi-GPU image generation is ~15% faster, LTX video decode is 4–5× faster on T4/RTX 20 cards, and Windows memory handling during image model loads improved by 5–7 GiB. Meanwhile, a cluster of **ROCm gfx1201/gfx1100/gfx1200 correctness and performance issues** around Qwen4-35B-A3B continues to dominate the issue tracker with no merged fixes yet.

## 2. Releases & Breaking Changes

- **v0.1.941-beta** — Git in Chat, New Side Panel, Folders. Users can now work in their own folders, commit, push and browse Git history without leaving the chat. A new side panel keeps files, changes and side chats beside the conversation; Activity collects everything about a chat in one place. [Release link truncated in source]
- **CI baseline change (PR #25624)** — Large CPU test suites moved from PyTorch 2.10 to 2.14.1, with one Core leg on 2.16.0. No jobs added/removed; test coverage now matches what a fresh install gets. https://github.com/unslothai/unsloth/pull/25624
- **GGUF compatibility (PR #25644)** — Since mid-December, llama.cpp writes 4-D shapes for all quantized/split tensors; `from_pretrained(..., gguf_file=...)` and the `gguf` package previously failed on these. PR normalizes stored shapes so newly quantized GGUFs load correctly. https://github.com/unslothai/unsloth/pull/25644

## 3. New Model & Hardware Support

- **Vulkan on RX 5700 XT (Windows 10)** still non-functional — reported since Nov, 6 comments, no fix. https://github.com/unslothai/unsloth/issues/16395
- **ROCm gfx1201 (Radeon AI PRO R9700)** — Qwen4-35B-A3B GGUF hangs GPU consistently; same build works on Strix Halo gfx1151. https://github.com/unslothai/unsloth/issues/21520
- **ROCm gfx1200 (RX 9060 XT, RDNA4)** — QLoRA aborts with `HIP error: an illegal memory access` in three fused kernels; plain PyTorch/PEFT lacks SDPA kernel for this arch. https://github.com/unslothai/unsloth/issues/18403
- **Image model text-encoder selection** requested for Qwen-Image-2.1 (avoid forced ~17 GiB dense TE). https://github.com/unslothai/unsloth/issues/12470
- **Custom image models in Chat** — users want to point Studio chat image generation at custom/ComfyUI model folders (currently limited to Discover picker). https://github.com/unslothai/unsloth/issues/24676

## 4. Performance & Optimization

- **Multi-GPU image queue ~15% faster (PR #25645)** — On 2× Tesla T4: 9 non-cached pictures 132 s vs 159 s (FLUX.3 klein), 41 s vs 48 s (FLUX.2 klein 4B), 94 s vs 110 s (Z-Image-Turbo). https://github.com/unslothai/unsloth/pull/25645
- **LTX video decode 4–5× faster on T4 / RTX 20 (PR #25578)** — 5 s LTX-2.5 clip @ 1280×704 decode drops from ~80 s to 17–19 s; full clip ready ~1 min sooner. LTX-2.3 @ 768×512 is 25–30 s faster. https://github.com/unslothai/unsloth/pull/25578
- **Windows image model load: 5–7 GiB less RAM, first picture 1–2 s sooner (PR #25632)** — Weights are read straight from file to GPU instead of waiting for Windows to page them out. https://github.com/unslothai/unsloth/pull/25632
- **Strix Halo first-load faster (PR #25576)** — Removes pointless compilation of two one-shot text blocks (MOSS-Image) during autotune. https://github.com/unslothai/unsloth/pull/25576
- **Qwen4-35B-A3B decode slow on b13171 fork (Dual NVIDIA, CUDA 13.3)** — reported, open. https://github.com/unslothai/unsloth/issues/23585
- **Qwen4-35B-A3B prompt processing regression −18–22% on RX 7900 XT/XTX (gfx1100)** since `b13121-mix-3cb2ae4`; cliff isolated to libllama × CUDA-pin interaction. https://github.com/unslothai/unsloth/issues/23735

## 5. Stability & Regressions (ranked by severity)

1. **"Non-finite logits" on ROCm gfx1201 with Qwen4-35B-A3B** — server resets slot mid-request, with and without speculative decoding. 14 comments, no fix. https://github.com/unslothai/unsloth/issues/24619
2. **Qwen4-35B-A3B GGUF hard-hangs Radeon AI PRO R9700 (gfx1201)** — works on Strix Halo; GPU stops responding. https://github.com/unslothai/unsloth/issues/21520
3. **Qwen4-35B-A3B Q6/Q8 fails to load on ROCm** via official llama.cpp fork binary. https://github.com/unslothai/unsloth/issues/24597
4. **llama-server crash `GGML_ASSERT(bcj.nodes[i])` during vision (mtmd) decode** after context-checkpoint rollback under 2-GPU tensor split (ROCm gfx1100). **PR-less, but CLOSED** — appears resolved. https://github.com/unslothai/unsloth/issues/24663
5. **Compiled models silently ignore `past_key_values`** in manual decode (Qwen3.5, Gemma 3, Granite) — wrong logits with no error. Correctness class. https://github.com/unslothai/unsloth/issues/24844
6. **Gemma 3 GGUF export on Mac (MLX) writes control tokens as ordinary tokens** — chat template breaks in llama.cpp. https://github.com/unslothai/unsloth/issues/24930
7. **Desktop AppImage SIGFPE in libwebkit2gtk when Wayland loses all outputs** (e.g., after RDP disconnect) — takes embedded llama-server down. https://github.com/unslothai/unsloth/issues/24840
8. **Disabling Vision still triggers mmproj download**, blocking model startup. https://github.com/unslothai/unsloth/issues/25055
9. **Long image generations (>60 s) complete but result hidden until queue state changes** (not #13781). https://github.com/unslothai/unsloth/issues/24588
10. **Vulkan performance regression on Radeon 780M (Strix integrated)** for inkling 2 mini after a recent update. https://github.com/unslothai/unsloth/issues/20518
11. **Tool-call truncation by context window loses model output** (PR #25414) — fix in review: resumes cut-off tool calls instead of failing the run. https://github.com/unslothai/unsloth/pull/25414
12. **Backend freeze when starting a tool during text embedding/search** (PR #25618) — OpenBLAS worker/`fork` interaction; PR fixes. https://github.com/unslothai/unsloth/pull/25618

## 6. What This Means for Application Developers

- **Git-in-chat changes the local dev loop.** If you're building against Unsloth Studio as an IDE-adjacent surface, expect folder-scoped workflows and a Git side panel; plan for file-move semantics when chats migrate into projects (PR #25597 fixes an existing data-loss bug where moved chats lost generated files). https://github.com/unslothai/unsloth/pull/25597
- **GGUF shape change is a real interop event.** If your pipeline shells out to `llama.cpp` quantization or consumes GGUFs produced since mid-December, pin your `transformers`/`gguf` versions and pull PR #25644 to avoid silent load failures. https://github.com/unslothai/unsloth/pull/25644
- **Multi-GPU image/video serving is now meaningfully cheaper** on older NVIDIA hardware (T4, RTX 20). If you self-host image pipelines, the ~15% and 4–5× gains are worth re-benchmarking against.
- **AMD ROCm remains the highest-risk surface** for Qwen4-35B-A3B across RDNA3/RDNA4/gfx1201/gfx1200. Avoid shipping production workloads on those combinations until the non-finite-logits and hang issues resolve; prefer CUDA or Strix Halo gfx1151 for now.
- **Correctness watch:** PR #24844-style compiled-model bugs (ignored KV cache) can produce confident wrong outputs with no error signal — if you run manual decode loops, validate logits parity against eager mode before trusting compiled paths.
- **Temporary chats are not actually ephemeral** (PR #25640) — system prompts, temperature, and permission levels set in a temporary chat leaked into future sessions server-side. Fixed in unreleased PR; if you treat temp chats as sandboxes for untrusted prompts, upgrade once merged. https://github.com/unslothai/unsloth/pull/25640

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*