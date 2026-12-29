# AI Infrastructure Digest 2026-12-29

> Generated: 2026-12-29 03:36 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project AI Infrastructure Report — 2026-12-29

## 1. Ecosystem Overview

The ecosystem is in a **mature-but-restless phase**: no releases landed across any of the six projects in the last 24 hours, yet activity is intense on internal restructuring (vLLM's MRV2 refactor + KV Offload interfaces, SGLang's PD-disaggregation roadmap, Ollama's packaging and context-sizing overhauls). The dominant engineering theme is **agentic serving**: session-aware KV reuse, prefix-cache economics, tool-call reliability, and MCP/ACP integration are now driving roadmaps across every layer. On the correctness side, the day was dominated by **silent-failure class bugs** — MoE experts that never load, blobs served without integrity checks, cost accounting that miscounts — which is worse than crashes for production operators. Hardware support continues to bifurcate: NVIDIA Blackwell (SM100/SM103) is the primary performance target, with AMD MI355X/ROCm, Intel XPU, Ascend NPU, and Apple MLX all receiving serious first-class work.

## 2. Activity Comparison

| Project | Open Issues Cited | PR Volume | Release Status | CI / Stability Signal |
|---|---|---|---|---|
| **vLLM** | 7+ stability items, 4 KV-offload RFCs/trackers, 2 perf trackers | ~15 PRs referenced (incl. 4-part MRV2 chain) | **No release** — interface changes pending | 1 newly-filed hard crash (LoRA+offload); 2 silent-correctness bugs open |
| **SGLang** | 5 open regressions + 7 closed-fixed today | ~15 PRs referenced | **No release** | CI: **1 broken, 19 flaky, 930 recently fixed**; NVIDIA flaky tracker at 593 comments |
| **llama.cpp** | 13 stability items ranked (CUDA FA, MTP, Hexagon, Vulkan) | ~15 PRs referenced | **No tag**, but builds b13755–b13792 rolling | Multiple crash/NaN reports with **no fix PR** |
| **Ollama** | 7 stability items, 2 high-severity | ~13 PRs (incl. 2 packaging) | **No release** — behavioral changes queued | Blob corruption (HIGH) + Vulkan AMD crashes (HIGH) open |
| **LiteLLM** | 11 stability items ranked incl. 1 **P0** | ~6 PRs + 3 open breaking-change markers | **No release** | P0 credential-leak regression post-#62046; cost-accounting cluster |
| **Unsloth** | 12 stability items | ~9 PRs referenced | **v0.1.943-beta shipped** (only release today) | Studio stability dominates; core engine comparatively healthy |

**Reading:** Unsloth is the only project to ship. vLLM and LiteLLM carry the most severe *open* defects (silent correctness / P0 leak respectively). SGLang's CI health is the most transparently degraded — 930 recent fixes indicates aggressive burn-down but ongoing noise.

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **DeepSeek-V4.1** | ✅ XPU (HC-SP), ROCm (fused wq_b_rope on MI355X) | ✅ B300 cookbook, HiCache SWA pruning, MI355X tracker | ⚠️ IQ-quant bias affects MXFP4 variants | — | — |
| **GLM-5.4 / 5.3** | ✅ full architecture (DSA sparse MLA, vision, MTP) | ✅ Ascend NPU megakernels (5.3); NVFP4 PP bug on GB300 (5.4) | — | — | — |
| **Qwen3-Next / 3.5 / 4** | ✅ de-interleave fix; Qwen4 monokernel RFC (SM90) | ✅ GDN prefill split-plane; MI355X tracker | ✅ Qwen4 MTP draft crash open | — | — |
| **MiniCPM-o 5.5** | — | — | ✅ full text+vision | — | — |
| **Mistral 5 Nano / NemoChonk** | — | — | — | ✅ vision support (rebuild needed) | — |
| **Gemma 4** | — | — | — | ✅ grammar-constrained tool calls | — |
| **Nemotron-family** | ✅ (Mamba hybrid cache work) | — | ✅ crash on sm_89 | — | ⚠️ TP gap in Studio |

**Verdict:** **vLLM leads on breadth and depth of frontier-architecture support** — it is absorbing GLM-5.4, DeepSeek-V4.1, Qwen4, and Qwen3.5 in a single 24h window, across four hardware backends (CUDA, ROCm, XPU, plus NIXL/Mooncake xPyD). SGLang is close behind but concentrated on Ascend + B300 paths. llama.cpp and Ollama occupy a different lane: **local/edge model breadth** (MiniCPM-o, Mistral 5 Nano vision) rather than datacenter architectures. Unsloth supports models for fine-tuning, not serving, so its race is orthogonal.

## 4. Performance Frontier

| Optimization Domain | Most Active Project(s) | Representative Work |
|---|---|---|
| **KV cache / offloading** | vLLM (clearly ahead) | OffloadingConnector idle-overhead (#77160), KV Offload interface RFC (#68678), unified store admission (#76227), session-aware KV hints (#52113), Mamba checkpoint alignment (#73501) |
| **Prefix-cache economics** | SGLang, vLLM, Unsloth | SWA recompute on cache hit — **TTFT 2.21s → 0.21s** (#43009); HiCache SWA pruning halves host pool (#54431); Unsloth Claude prompt-cache restoration fixes 10–20× cost amplification (#27908) |
| **Kernel-level fusion** | vLLM, SGLang, llama.cpp | Qwen4 monokernel RFC (SM90, targets ~1,010 launches/decode step); DeepSeek/GLM FP32 router fusion (#61230); fused wq_b_rope (MI355X); MXFP4 aligned loads (#36172), in-place GLU (−21–23% buffer) |
| **Quantization** | llama.cpp, vLLM, Ollama | MXFP4/NVFP4 paths everywhere; llama.cpp Vulkan q5_K +17–28% (41.8→46.9 t/s); vLLM NVFP4 scale-mismatch bug (#54974); Ollama CUDA machine-code shipping → first-start **50s → 3s** |
| **Distributed / PD-disagg** | SGLang, vLLM | SGLang PD+PP micro-batch head-of-line fix (#62585); vLLM NIXL xPyD / Mooncake; DeepSeek-V4.1 HC sequence parallelism on XPU |
| **Batching / invariance** | vLLM, Unsloth | Batch invariance (#27433, most-discussed open item); Unsloth 4-bit multi-prompt kernel → **8 prompts ≈ 1 prompt, up to 3×** |

**Pattern:** The frontier has shifted from raw kernel speedups to **cache-hit economics and launch-overhead elimination**. The largest single measured win of the day (SGLang's 10× TTFT reduction on cache miss) is a cache-management change, not a kernel change. vLLM is investing most heavily in the KV-offload tier; llama.cpp remains the most kernel-diverse across consumer hardware.

## 5. Layer Positioning

| Layer | Project(s) | Characteristics Observed Today |
|---|---|---|
| **Datacenter serving engines** | **vLLM, SGLang** | Both pushing PD-disaggregation, xPyD, multi-backend (CUDA/ROCm/XPU/Ascend), frontier MoE + MLA. Interface churn (KV events, connector internals) signals these are becoming *platforms* that gateways build on. |
| **Local / edge runtime** | **llama.cpp, Ollama** | llama.cpp = maximal backend breadth (CUDA, Vulkan, Metal, OpenCL, Hexagon, SpacemiT); Ollama = packaged UX + agentic surfaces (ACP, MCP, desktop agent mode). Both prioritize consumer hardware (RX 580, RTX 3060, Adreno, DGX Spark). |
| **Gateway / router** | **LiteLLM** | Sits above all engines: provider routing, cost/budget, observability, PII masking, MCP gateway. Today's P0 (`azure_ad_token` leak) and cost-accounting bugs are gateway-specific risk classes — credential boundaries and multi-tenant quotas. |
| **Fine-tuning / training** | **Unsloth** | Orthogonal to serving; its serving-adjacent wins (4-bit kernel, prompt caching) are downstream of training workflows. Notably, it emits its own OpenAI-compatible endpoint and `custom/vllm` integration — blurring into the serving layer. |

**Key structural insight:** vLLM and SGLang are converging on a **shared interface layer** (SGLang PR #39991 explicitly proposes aligning KV cache events with vLLM's schema). If that lands, LiteLLM-style gateways and observability tools become portable across both engines — a significant consolidation for the ecosystem.

## 6. Trend Signals

**1. Agentic workloads are the primary roadmap driver.**
Every project is optimizing for multi-turn, tool-calling, session-reusing traffic. Evidence: vLLM's session-aware KV hints and unified store admission; SGLang's PD-disaggregation roadmap; Ollama's ACP/MCP/agent mode; Unsloth's tool-call grammar and MCP persistence fixes; LiteLLM's MCP gateway (with a cost-scaling problem, #59176).

**2. The KV-cache tier is the new battleground.**
Offloading, host-tier storage, SWA pruning, and cache-hit TTFT are where the largest measured wins land. This is where prefix-reuse economics for agents will be won or lost — and also where interface churn is highest.

**3. Silent-failure bugs are the top production risk.**
Across vLLM (MoE experts not loaded, NVFP4 scale mismatch), Ollama (blob integrity never verified), and llama.cpp (IQ quant zero-bias), the worst issues produce *wrong output without error*. Application developers should add output-quality checks against reference checkpoints — the engines cannot currently be trusted to self-detect these.

**4. Gateways are accumulating correctness debt.**
LiteLLM's P0 credential leak, Presidio streaming breakage, zero-valued limits becoming unlimited, and cost double-billing suggest the gateway layer is complex enough that defaults are unsafe. **Audit authorization and budget semantics explicitly.**

**5. Hardware diversification is real.**
Ascend NPU (mega-kernels), Intel XPU (HC sequence parallelism), AMD MI355X (fused kernels), Apple MLX, Hexagon NPU, and RDNA4 all received substantive work today. The ecosystem is no longer NVIDIA-only — but stability reports skew heavily to the non-NVIDIA paths.

**What agent/application developers should watch:**
- **Pin versions** on vLLM and LiteLLM until the P0/hard-crash items land fixes.
- **Benchmark KV-cache features before enabling** (Mamba hybrid prefix caching costs 11–16% when cache misses).
- **Bake in output validation** — silent MoE and quantization failures are undetectable without reference comparison.
- **Track SGLang #39991** — a standardized KV-event schema would simplify cross-engine tooling and is worth waiting for.
- **Prepare for retry-semantics changes** in LiteLLM (#46730 honors `Retry-After` end-to-end) and context-sizing changes in Ollama (#20883 preemptively unloads models).

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Daily Digest — 2026-12-29

## 1. Today's Highlights

No releases landed in the last 24 hours, but the day was heavy on KV-cache/offloading design work: the OffloadingConnector and KV Offload subsystems drew sustained attention across four separate RFCs and tracking issues (#77160, #76227, #68678, #69888), signaling active restructuring of the CPU-tier and connector interfaces. On the PR side, yiz-liu advanced the MRV2 refactor chain (#76697 → #78041 → #78187 → #78613), separating CUDA graph planning, capture, activation, and worker warmup — a multi-part change that touches speculative decoding on DeepSeek/NVIDIA paths. Separately, a stack of model-specific PRs (Qwen3-Next de-interleaving #78507, GLM-5.4 #77220, DeepSeek-V4.1 on XPU #78609 and ROCm #76101) shows the frontend absorbing another wave of new architectures.

## 2. Releases & Breaking Changes

None today. No new tags or version bumps. Note for tracking: the MRV2 refactor series and the KV Offload interface RFC #68678 both propose internal interface changes (worker startup/warmup separation, connector-manager serialization) that will matter for anyone subclassing or patching connector internals, but neither has landed.

## 3. New Model & Hardware Support

- **GLM-5.4** — [PR #77220](https://github.com/vllm-project/vllm/pull/77220): middle-block architecture (26 prelude / 28 looped-twice / 24 coda layers), DSA sparse MLA, vision encoder, MTP head; native MXFP8 loading, FlashInfer sparse MLA with NVFP4 KV, TP decode path, PCP/DCP, PP prefill, NIXL xPyD and Mooncake.
- **Qwen3-Next / Qwen3.5 attention** — [PR #78507](https://github.com/vllm-project/vllm/pull/78507): load-time de-interleaving of gated `qkv_proj` `[q, gate]` weights, fixing the `attn_output_gate=True` layout issue (#74757).
- **Qwen4-35B-A3B (SM90)** — [PR #78517](https://github.com/vllm-project/vllm/pull/78517): RFC for a persistent CuTe-DSL monokernel (`--monokernel`) for TP=1/2/4/8.
- **DeepSeek-V4.1 on Intel XPU** — [PR #78609](https://github.com/vllm-project/vllm/pull/78609): HC sequence parallelism with AG-GEMM / GEMM-RS.
- **DeepSeek-V4.1 on ROCm** — [PR #76101](https://github.com/vllm-project/vllm/pull/76101): fused `wq_b_rope` route (wq_b + RoPE + e4m3 cast epilogue + KV insert in one launch) on MI355X.
- **ViT full CUDA graph** — [Issue #38175](https://github.com/vllm-project/vllm/issues/38175): RFC tracker for capturing the vision encoder forward pass, motivated by Qwen3-VL/Qwen3.5/GLM-V/Kimi K2.5 production serving.

## 4. Performance & Optimization

- **Batch invariance** — [Issue #27433](https://github.com/vllm-project/vllm/issues/27433) (119 comments, 24 👍) remains the most-discussed open item; formalizing deterministic output regardless of batch composition.
- **Mamba hybrid prefix caching regression** — [Issue #60008](https://github.com/vllm-project/vllm/issues/60008): `mamba_cache_mode="align"` costs **11–16% throughput** on Nemotron-3.5-Lightning-30B-A3B-NVFP4 (4× GB200) with zero cache hits, attributed to per-group eager block-table ops, per-step align kernels outside CUDA graphs, and block-boundary prefill splits.
- **OffloadingConnector idle overhead** — [Issue #77160](https://github.com/vllm-project/vllm/issues/77160): targeting near-zero cost when no cache hit occurs, without regressing store-path throughput or TTFT.
- **Structured output** — [PR #78610](https://github.com/vllm-project/vllm/pull/78610): caches successful XGrammar JSON schema validation.
- **Qwen4 monokernel** — [PR #78517](https://github.com/vllm-project/vllm/pull/78517): stock SM90 executes ~1,010 kernel launches per decode step at low concurrency (c=1,2,4); the proposed monokernel targets that launch overhead.
- **Spec-decode metrics** — [PR #78603](https://github.com/vllm-project/vllm/pull/78603): reports per-position acceptance rate, since adaptive verification makes the existing accepted-over-drafted metric misleading.

## 5. Stability & Regressions

Ranked by severity:

1. **LoRA + prefetch offloading crash** — [Issue #78469](https://github.com/vllm-project/vllm/issues/78469): `--enable-lora` with `--offload-group-size` dies at startup with illegal memory access in `_lora_expand` (vLLM main `15ed2a49b`, torch 2.14.0+cu132, RTX 4080). Newly filed 2026-12-28; no fix PR yet. High severity — hard crash on a supported feature combination.
2. **Silent MoE expert loss** — [Issue #72375](https://github.com/vllm-project/vllm/issues/72375): missing experts load silently because weight tracking only sees module parameters. Silent correctness failure — worse than a crash because it produces wrong outputs.
3. **NVFP4 MoE scale mismatch used anyway** — [Issue #54974](https://github.com/vllm-project/vllm/issues/54974): ModelOpt fused `w13` keeps only the gate global scale; mismatched w1/w3 scales are detected, warned about, and then used.
4. **Multi-GPU capability detection** — [Issue #74359](https://github.com/vllm-project/vllm/issues/74359): on mixed machines (GB300 sm103 + RTX PRO 4000 sm120), device capability is read from NVML device 0 rather than the GPU the model runs on.
5. **OffloadingConnector R-SWA block bug** — [Issue #72341](https://github.com/vllm-project/vllm/issues/72341): stores freed and reused R-SWA blocks; reproduced in unit tests on main `df69cd9332`.
6. **AuxOutput partial-block bug** — [PR #78596](https://github.com/vllm-project/vllm/pull/78596) (CLOSED): `BlockObjectStoreError: auxiliary output object does not exist` under P/D + routed experts.
7. **torch.compile cache reuse across unittests** — [Issue #29440](https://github.com/vllm-project/vllm/issues/29440): flaky CI failures from shared compile cache.

Fix PRs exist for items 6 (closed) and partial coverage for CPU-side INT8 constant-row handling ([PR #75633](https://github.com/vllm-project/vllm/pull/75633), related to #75622; CUDA side is #72889).

## 6. What This Means for Application Developers

- **Agentic workloads are driving the roadmap.** Session-aware KV hints ([#52113](https://github.com/vllm-project/vllm/issues/52113)), unified store admission for multi-turn traces ([#76227](https://github.com/vllm-project/vllm/issues/76227)), and Mamba checkpoint alignment for chat-template rewrites ([#73501](https://github.com/vllm-project/vllm/issues/73501)) are all aimed at your use case. If you're building tool-calling agents, the KV offloading tier is where prefix-reuse wins will come from — and where the churn is.
- **Hot reload is on the horizon.** [#73184](https://github.com/vllm-project/vllm/issues/73184) proposes hot reload / warm restart so config changes don't require a full engine restart (minutes for large models). Worth tracking if you currently schedule maintenance windows for config changes.
- **Don't combine LoRA with weight offloading yet.** [#78469](https://github.com/vllm-project/vllm/issues/78469) is an unrecovered hard crash at startup. This applies to adapter-per-tenant deployments, which is exactly the population most likely to also be memory-constrained.
- **Verify that your MoE experts actually loaded** ([#72375](https://github.com/vllm-project/vllm/issues/72375)) and that your NVFP4 MoE scales are consistent ([#54974](https://github.com/vllm-project/vllm/issues/54974)). Both fail silently. If you serve quantized MoE models, an output-quality check against a reference checkpoint is the only reliable detector right now.
- **Benchmark before enabling hybrid Mamba prefix caching** ([#60008](https://github.com/vllm-project/vllm/issues/60008)): 11–16% throughput cost when there are no cache hits. Only worth it if your workload actually hits the cache.
- **Rust frontend remains experimental.** [#44280](https://github.com/vllm-project/vllm/issues/44280) tracks feature parity; check it before standardizing on `VLLM_USE_RUST_FRONTEND=1`.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-29

## 1. Today's Highlights

No new releases in the last 24 hours, but activity remains intense: the PD-disaggregation roadmap for Q4 2026 (#43699) is being actively shaped, and a steady stream of correctness bugs surfaced (and in several cases were closed) around CUDA graph capture, hybrid attention pools, and KV cache edge cases. On the performance side, notable PRs landed or advanced in FlashInfer decode, DeepSeek-V4 MoE routing, and HiCache SWA layer backup. The dominant operational signal is CI flakiness — the NVIDIA flaky-test tracker (#42752) is now at 593 comments, dwarfing everything else.

## 2. Releases & Breaking Changes

None. No new releases in the last 24h. One interface-alignment RFC is worth tracking: **#39991** proposes aligning SGLang's KV cache event schema with vLLM's so shared consumers (routers, gateways, observability tooling) can rely on a standard format. Not yet merged, but relevant if you parse KV cache events.

## 3. New Model & Hardware Support

- **Ascend NPU / DeepSeek-V4.1 MegaGate + MegaMoE** — PR #61681 adds optional DeepGEMM MegaGate and shared-expert MegaMoE to AscendOps, with CANN remaining the default provider. [PR #61681](https://github.com/sgl-project/sglang/pull/61681)
- **Ascend NPU megakernels for GLM-5.3** — PR #51708 lets the `sgl-npu-mega` plugin bind to SGLang-managed weights and KV pools for target decode, verification, and NextN draft decode. [PR #51708](https://github.com/sgl-project/sglang/pull/51708)
- **Diffusion VAE encoder-only load mode** — PR #62459 supports `encoder_only` VAE loading and partial MiniMax-H3 VAE loading for trainer-side RL rollouts. [PR #62459](https://github.com/sgl-project/sglang/pull/62459)
- **B300 (SM103) DeepSeek-V4.1 cookbook** — PR #62553 documents aggregated tuning flags, router config, and DSpark block verification for B300. [PR #62553](https://github.com/sgl-project/sglang/pull/62553)
- **Inline MP4 video input** — Feature request #59117 (now closed) tracked support for inline MP4 in Messages/Responses APIs; check merged status if you rely on video inputs.

## 4. Performance & Optimization

- **FlashInfer split-KV merge skip** — PR #62619 skips the split-KV merge for single-chunk decode graphs (FlashInfer 0.7.8 uses a 128-token minimum chunk with one-token pages). [PR #62619](https://github.com/sgl-project/sglang/pull/62619)
- **DeepSeek/GLM FP32 router fusion** — PR #61230 fuses the FP32 router gate GEMM with biased sigmoid top-k for small-M decode on SM90+, replacing a 3-step unfused chain. [PR #61230](https://github.com/sgl-project/sglang/pull/61230)
- **HiCache SWA backup pruning** — PR #54431 backs up only early SWA layers of DeepSeek-V4.1 under decoder bounded replay, reclaiming ~half the SWA host pool previously spent on unread rows. [PR #54431](https://github.com/sgl-project/sglang/pull/54431)
- **SWA recompute on cache hit** — PR #43009 adds `--enable-swa-recompute`: rebuilding an evicted sliding-window via replay of the last 5,632 tokens cut TTFT on a 120K-token prompt from **2.21 s → 0.21 s**. [PR #43009](https://github.com/sgl-project/sglang/pull/43009)
- **PD disaggregation + PP micro-batch fix** — PR #62585 stops finished PP prefill micro-batches from waiting on a later forward, removing head-of-line blocking in the prefill scheduler. [PR #62585](https://github.com/sgl-project/sglang/pull/62585)
- **GDN prefill split-plane conv** — PR #55079 splits conv output into strided q/k/v views around FlashInfer prefill, avoiding copies and merging l2-norm launches. [PR #55079](https://github.com/sgl-project/sglang/pull/55079)
- **RunAI streamer shard selection** — PR #62402 enables model-aware shard skipping via cached `index.json` (0 remote reads) or remote header probe. [PR #62402](https://github.com/sgl-project/sglang/pull/62402)
- **AMD MI355X trackers** — Ongoing optimization threads for DeepSeek-V4.1-Flash (#49327) and Qwen3.8-27B (#49324) on gfx950.

## 5. Stability & Regressions

Ranked by severity:

1. **Streamed `/v1/completions` ID/experts mismatch** (#62105, open) — one prompt's ID can be paired with another prompt's routed experts in streamed responses. Correctness issue with potential downstream impact; no fix PR cited. [Issue #62105](https://github.com/sgl-project/sglang/issues/62105)
2. **Scheduler AssertionError on retracted logprobs request under `--enable-mixed-chunk`** (#61889, open) — a single retracted request can take down the whole server. [Issue #61889](https://github.com/sgl-project/sglang/issues/61889)
3. **GLM-5.4 NVFP4 PP on GB300 garbles past ~4K context with decode CUDA graphs** (#61988, open) — eager decode is correct; workaround is `--disable-decode-cuda-graph`. [Issue #61988](https://github.com/sgl-project/sglang/issues/61988)
4. **AMD aiter MLA decode fp8 KV cache degradation** (#51278, open) — with `SGLANG_AITER_MLA_PERSIST=0` on MI355X, outputs degrade request-by-request. [Issue #51278](https://github.com/sgl-project/sglang/issues/51278)
5. **DP-attention candidate graph divergence** (#51275, open) — ranks replaying different graph variants can read peer buffers in collectives. [Issue #51275](https://github.com/sgl-project/sglang/issues/51275)
6. **Closed today (fixes landed)** — several bugs from the same reporter (`jyfct356`) were closed: `--quantization gguf` on safetensors EXAONE `KeyError` (#62521), FA3 decode graph capture shape error on `head_dim=64` (#58647), `--kv-canary` on hybrid linear-attention pools (#54867), EAGLE on OPT/LFM2 MoE (#54854, #56143), FalconH1 Mamba2 breakable prefill graph corruption (#58646), `RMSNorm.forward_cuda` float32 crash (#61294), and `hicache_storage_backend` with plain `RadixCache` (#54725). Good signal that the bug backlog is being actively burned down.

**CI health note:** NVIDIA flaky-test tracker #42752 sits at 593 comments; the CI failure tracker #17050 reports **1 broken, 19 flaky, 930 recently fixed** as of 2026-12-29. AMD tracker #45847 also active. If you gate deploys on CI, expect noise.

## 6. What This Means for Application Developers

- **If you run PD disaggregation with pipeline parallelism**, watch PR #62585 — it addresses real head-of-line latency in the prefill scheduler.
- **If you serve DeepSeek-V4.1 with HiCache**, PRs #54431 and #43009 together meaningfully reduce host memory pressure and cache-miss TTFT. The 2.21 s → 0.21 s SWA recompute number is the one to benchmark against your workload.
- **If you use decode CUDA graphs on Blackwell/GB300 with quantized models**, be aware of #61988; keep `--disable-decode-cuda-graph` in your fallback playbook until resolved.
- **If you build on the OpenAI-compatible `/v1/completions` streaming path**, #62105 is a correctness hazard for multi-tenant or router-fronted deployments — consider response-ID validation in your gateway.
- **If you parse KV cache events**, follow #39991; a vLLM-aligned schema would simplify shared consumers, but expect a transition period.
- **If you operate on Ascend NPU**, MegaGate/MegaMoE (#61681) and GLM-5.3 megakernels (#51708) are the two items to evaluate for DeepSeek-V4.1 and GLM-5.3 serving respectively.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-29

## 1. Today's Highlights

A very heavy day on the long-context and memory-management front: **RoPE K-shift double-scaling** for YaRN models was fixed ([#36012](https://github.com/ggml-org/llama.cpp/pull/36012)), and **`--swa-full` slot restore** was corrected so divergent restored slots no longer silently re-process the full context ([#34469](https://github.com/ggml-org/llama.cpp/pull/34469)). On the hardware side, **OpenCL flash attention** was fixed for Intel GPUs at context ≥ 2048 ([#36129](https://github.com/ggml-org/llama.cpp/pull/36129)), and **MiniCPM-o 5.5** (text + vision) gained full support ([#35686](https://github.com/ggml-org/llama.cpp/pull/35686)). Crash reports tied to CUDA flash attention on sm_89/sm_100 and Hexagon HMX regressions continue to accumulate.

## 2. Releases & Breaking Changes

No breaking API or config changes landed today. Recent builds (b13755–b13792) are predominantly correctness and backend patches. Developers relying on `llama serve` without a model should note the ongoing work in [#35585](https://github.com/ggml-org/llama.cpp/pull/35585) to make `llama serve -hf <preset>` and `llama service` share a code path — behavior around router-only launches is changing incrementally. Release links: [b13792](https://github.com/ggml-org/llama.cpp/releases), [b13791](https://github.com/ggml-org/llama.cpp/releases), [b13789](https://github.com/ggml-org/llama.cpp/releases).

## 3. New Model & Hardware Support

- **MiniCPM-o 5.5** (text + vision): new tensor names, projector type, and HF→GGUF conversion for both text and vision towers ([#35686](https://github.com/ggml-org/llama.cpp/pull/35686)).
- **Hexagon NPU**: permuted `src0`/`dst` now supported in binary ops, plus broader non-contiguous handling for OpenCL mul/sub/div ([#35758](https://github.com/ggml-org/llama.cpp/pull/35758)).
- **Vulkan**: ARGMAX now dispatches as `TOP_K` with `k=1` for few-row/long-row shapes, reducing workgroup under-utilization ([#35992](https://github.com/ggml-org/llama.cpp/pull/35992)). Misaligned `TOP_K` views are being handled in shaders ([#35403](https://github.com/ggml-org/llama.cpp/pull/35403)).
- **Metal fa-vec tunings** updated for M5 Ultra and M6 ([#36169](https://github.com/ggml-org/llama.cpp/pull/36169)); GQA heads folded into the Q loop for long-context F16 decode ([#35490](https://github.com/ggml-org/llama.cpp/pull/35490)).
- **MoE disk-backed host cache** (`--moe-cache-host-mib`) landed with docs, enabling experts to spill to disk while preserving placement ([#33248](https://github.com/ggml-org/llama.cpp/pull/33248)); iGPU fitting fix in progress ([#36149](https://github.com/ggml-org/llama.cpp/pull/36149)).

## 4. Performance & Optimization

- **CUDA MoE MMQ pipelining** ([#34310](https://github.com/ggml-org/llama.cpp/pull/34310)) and **MoE skip-unused-cols** in MMQ ([#35995](https://github.com/ggml-org/llama.cpp/pull/35995)) reduce wasted MMA work.
- **MXFP4 32-bit aligned loads** in MMVQ and MMQ eliminate byte-wise `LDG.E.U8` sequences ([#36172](https://github.com/ggml-org/llama.cpp/pull/36172)).
- **Vulkan q5_K dequant mat-vec** widened to vec4/32-bit loads: 17–28% faster for `n=1` at m≥2560, k≥2048; Qwen3.5-4B Q5_K_M tg64 **41.8 → 46.9 t/s** on RX 580 ([#35586](https://github.com/ggml-org/llama.cpp/pull/35586)).
- **SM100 FA decode tuning** for GQA-4 (32Q/8KV, head_dim 128, F16 KV): prefer MMA past 8192 padded KV rows ([#35713](https://github.com/ggml-org/llama.cpp/pull/35713)).
- **In-place GLU** cuts CUDA compute buffer usage by 21–23% on tested models ([#34944](https://github.com/ggml-org/llama.cpp/pull/34944)).
- **SpacemiT IME flash attention** now supports head sizes up to 256 (was 128), avoiding the generic CPU fallback for Qwen3.5-class models ([#32194](https://github.com/ggml-org/llama.cpp/pull/32194)).
- **Metal MoE cache on Apple**: direct-I/O `pread` into shared Metal slots on unified memory ([#36132](https://github.com/ggml-org/llama.cpp/pull/36132)).

## 5. Stability & Regressions

Severity-ranked, all reported/updated in the last 24h:

1. **CUDA illegal memory access in `launch_fattn<128,1,8,__half2,__half2>`** on sm_89 with `nemotron_h_moe` (Xid 13) — server crash on F16 KV ([#36037](https://github.com/ggml-org/llama.cpp/issues/36037)). No fix PR yet.
2. **Qwen4-35B-A3B draft-MTP depth ≥ 2 → CUDA illegal memory access** on the MTP replay path ([#33673](https://github.com/ggml-org/llama.cpp/issues/33673)). Still open, 23 comments.
3. **Flash attention (CUDA/HIP) garbage output at long context on gfx1201/RDNA4, head_dim 256** (Qwen3.8-27B) — immediate EOS, logits corrupted during prefill ([#30884](https://github.com/ggml-org/llama.cpp/issues/30884)). Open.
4. **Hexagon HMX wrong output for Qwen2.5-Coder-3B Q4_0**, regression since `d5bbcd1f3` ([#36109](https://github.com/ggml-org/llama.cpp/issues/36109)). New today.
5. **Vulkan `ErrorDeviceLost`** on RX 7900 XTX during `decode()` — long-standing, 28 comments ([#30010](https://github.com/ggml-org/llama.cpp/issues/30010)).
6. **Vulkan all-NaN logits on Radeon 680M** with integer dot product; vanishing when disabled ([#31509](https://github.com/ggml-org/llama.cpp/issues/31509)).
7. **Adreno 6xx (Turnip) wrong quant results** — shaders use 8-bit storage without checking `storageBuffer8BitAccess` ([#35219](https://github.com/ggml-org/llama.cpp/issues/35219)).
8. **OpenCL Adreno 750 F16×F32 MUL_MAT non-deterministic errors** at K=260; `GGML_OPENCL_MM_F16_FORCE_L4=1` avoids it ([#35543](https://github.com/ggml-org/llama.cpp/issues/35543)).
9. **CUDA FA output shrinks with long context + large ubatch** (half-precision accumulator in `fattn-mma-f16`), RTX 4090 ([#35562](https://github.com/ggml-org/llama.cpp/issues/35562)).
10. **IQ2/IQ3 quantizers map exact zeros to +1**, injecting DC bias on MXFP4/E2M1 models like DeepSeek-V4.1-Flash (~11.6% exact zeros) ([#35179](https://github.com/ggml-org/llama.cpp/issues/35179)).
11. **Server tool-call streaming diff → HTTP 500** (`"Invalid diff: now finding less tool calls!"`) ([#36078](https://github.com/ggml-org/llama.cpp/issues/36078)).
12. **Tokenizer stack overflow** in `unicode_regex_split_stl` on unbroken ~26k-char runs (o200k/GPT-4o regex) — process-killing (`#27783`).
13. **SSM `plamo2` NaN on CUDA** — Mamba output projection input grows past 1e10, overflowing F16/quant; fix guidance in [#35798](https://github.com/ggml-org/llama.cpp/pull/35798).

An intermittent `test-rpc-multi-server` port-bind failure is being addressed by retry logic ([#36171](https://github.com/ggml-org/llama.cpp/pull/36171)).

## 6. What This Means for Application Developers

- **Long-context/RAG workloads**: The K-shift RoPE fix ([#36012](https://github.com/ggml-org/llama.cpp/pull/36012)) and `--swa-full` slot-restore fix ([#34469](https://github.com/ggml-org/llama.cpp/pull/34469)) are the most important upgrades if you rely on YaRN scaling and multi-turn slot reuse — prior behavior silently re-processed prefixes, inflating TTFT.
- **CUDA FA remains the riskiest area** on sm_89/sm_100 and RDNA4 for long context and MoE/MTP drafts. Pin a known-good build or disable FA if you hit Xid 13 or NaN logits; several issues have no fix PR yet.
- **MoE memory pressure**: The disk-backed host cache plus `--moe-cache-fit` work (esp. iGPU) materially changes viability of large MoE models on RAM-constrained hosts — worth evaluating for agent backends.
- **Quantization reliability**: If you serve MXFP4-derived models, be aware of the IQ2/IQ3 zero-mapping bias ([#35179](https://github.com/ggml-org/llama.cpp/issues/35179)) when comparing quantized vs. original distributions.
- **Server API surface**: Watch the `llama serve`/`llama service` unification ([#35585](https://github.com/ggml-org/llama.cpp/pull/35585)) and the `top_logprobs: 0` semantics fix ([#36167](https://github.com/ggml-org/llama.cpp/pull/36167)) — both affect how agent frameworks consume logprobs and launch presets.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-29

## 1. Today's Highlights

No releases landed in the last 24h, but the PR queue is unusually dense with infrastructure work from the core team: two packaging PRs (#21027, #21028) together shrink the Linux CUDA download by **343 MB** and the ROCm package by **720 MiB** by dropping unused PTX/ROCm solver artifacts, and #20883 changes the **default context length** to "largest that fits in memory." A new agentic surface is materializing fast — ACP, MCP, and a redesigned desktop app with agent mode are all in flight.

## 2. Releases & Breaking Changes

No new releases.

**Behavioral changes to watch (open PRs, not yet shipped):**
- **Default context sizing changes** — PR #20883 replaces the fixed 4k/32k/256k defaults with the largest context that fits in memory, and will **preemptively unload other loaded models** to make room. This is a meaningful semantic change for anyone relying on `keep_alive` or multi-model residency. https://github.com/ollama/ollama/pull/20883
- **`/v1/responses` correctness** — PRs #20514 and #20831 correct `max_output_tokens` accounting across web-search legs and stop reporting truncated output as `completed` (now `status: "incomplete"`). Clients that branch on completion status should be audited. https://github.com/ollama/ollama/pull/20514 · https://github.com/ollama/ollama/pull/20831
- **Anthropic `/v1/messages` system prompt fix** — multiple system text blocks are currently concatenated without a separator (`"Run tests.Report failures."`). PR #20589 (closed) addresses it. https://github.com/ollama/ollama/pull/20589

## 3. New Model & Hardware Support

- **NemoChonk (Mistral 5 Nano) image input** — PR #21015 adds vision support in both GGUF and MLX. Note: published tags were built without the vision encoder and will need rebuilding. https://github.com/ollama/ollama/pull/21015
- **Reranking models** — long-standing high-interest request (#3368, 290 👍, 111 comments) for BGE-reranker / mxbai-rerank support continues to be the top-voted open feature request. https://github.com/ollama/ollama/issues/3368
- **Multi-GPU vendor selection** — Issue #20989 reports that when NVIDIA + AMD GPUs coexist, Ollama pins NVIDIA and falls back to CPU rather than using ROCm or the iGPU. https://github.com/ollama/ollama/issues/20989
- **Vulkan backend regression** — AMD RX 6800 XT (#18557) and RX 6750 XT (#18494) both crash with `0xc0000005` on Vulkan after multi-model loads; CPU fallback works. https://github.com/ollama/ollama/issues/18557 · https://github.com/ollama/ollama/issues/18494

## 4. Performance & Optimization

- **Package size** — CUDA kernels now ship as machine code instead of duplicated/PTX kernels (PR #21027): Linux x64 **−343 MB**, Windows installer **−287 MB**, and first CUDA 13 start on an RTX 4060 Ti drops from **50s → ~3s** (per PR description). ROCm package drops **1,039 MiB → 319 MiB** by removing unused rocSOLVER (PR #21028). https://github.com/ollama/ollama/pull/21027 · https://github.com/ollama/ollama/pull/21028
- **`ollama run -x` renderer** — PR #20987 rewrites the TUI to only redraw changed rows: keystroke latency **6–11 ms → 0.2 ms**, plus correct resize behavior during streaming. https://github.com/ollama/ollama/pull/20987
- **Tool-call parser memory** — PR #21026 fixes O(n²) allocation in Ripple tool-argument streaming: a 64 KiB argument delivered in 16-byte chunks allocated **~145 MB**; switched to incremental builders. https://github.com/ollama/ollama/pull/21026
- **Image pipeline** — PR #20901 avoids the slow `image.YCbCr` → 16-bit PNG path for lossy WebP by decoding into RGBA first. https://github.com/ollama/ollama/pull/20901
- **Regression:** cold model load on DGX Spark with an 81 GB MoE model is **~2x slower** in 0.40.21 vs 0.40.19 (20–29s → 50–51s), attributed to the direct-IO loader. Issue #20219. https://github.com/ollama/ollama/issues/20219

## 5. Stability & Regressions

Ranked by severity:

1. **Silent blob corruption (HIGH)** — Issue #20349: `loadModel`/`scheduleRunner` never verify blob integrity, so a corrupted cached blob serves wrong output with no error. Distinct from the earlier pull-path bug (#17520/#17537). https://github.com/ollama/ollama/issues/20349
2. **Vulkan crashes on AMD (HIGH)** — `0xc0000005` access violations on RX 6800 XT and RX 6750 XT (#18557, #18494), reproducible after multi-model loads. No fix PR referenced yet. https://github.com/ollama/ollama/issues/18557
3. **`ollama run` silently aborts (MEDIUM)** — Issue #21003: when a thinking model loops inside a reasoning block and hits `num_ctx`, output is empty with no error. https://github.com/ollama/ollama/issues/21003
4. **VRAM accounting bug (MEDIUM)** — Issue #20961: freed VRAM isn't observed while another model is resident, so a new model that *would* fit evicts a `keep_alive: -1` model. Reproduced 3/3. Directly interacts with PR #20883. https://github.com/ollama/ollama/issues/20961
5. **gemma4 thinking non-termination (MEDIUM)** — Issue #19967: `gemma4:12b` reasons to the token cap on some GSM8K problems and returns empty `content`. https://github.com/ollama/ollama/issues/19967
6. **Windows autostart quoting (LOW, security)** — Issue #20671: unquoted autostart path (CWE-428) breaks login for user profiles containing spaces. https://github.com/ollama/ollama/issues/20671
7. **Cloud tool-call flooding (LOW/MEDIUM)** — Issue #19672: `mimo-v2.6-pro:cloud` emits hundreds of near-identical tool calls in agentic sessions (suspected upstream checkpoint defect). https://github.com/ollama/ollama/issues/19672

## 6. What This Means for Application Developers

- **Agentic integration is the strategic direction.** ACP support (#20815) lets Zed and similar editors drive Ollama as a coding agent over stdio; MCP support (#20891) enables reusable tool servers across sessions via `/mcp` and `/setup-mcp`. If you're building agent harnesses, watch these two PRs closely — they define the integration contract. https://github.com/ollama/ollama/pull/20815 · https://github.com/ollama/ollama/pull/20891
- **Audit your context assumptions.** PR #20883 changes default context sizing and eviction behavior. Long-context apps will get more context by default, but multi-model apps may see unexpected unloads — and issue #20961 shows the current VRAM accounting is already unreliable.
- **Tool-calling reliability is improving at the model layer.** PR #20239 constrains Gemma 4 tool calls with a grammar, eliminating malformed JSON; combined with the parser memory fix (#21026), high-volume tool-calling workloads should get both cheaper and more deterministic.
- **Don't assume blob integrity.** Until #20349 is resolved, consider checksumming model blobs in CI or production bootstrap, particularly on shared/networked storage.
- **API-key auth and TLS remain unaddressed** — Issue #14003 (4 👍) notes ~175,000 publicly exposed Ollama servers. If you're running Ollama beyond localhost, front it with an authenticating reverse proxy today.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-29

## 1. Today's Highlights

No releases landed in the last 24 hours, but issue and PR activity was heavy across correctness, cost accounting, and observability. The most consequential items are a **P0 regression** in the Chat-to-Responses bridge that leaks `azure_ad_token` into request bodies after PR #62046, and a cluster of **cost/budget bugs** (Grok reasoning-token double billing, pass-through batch costs never recorded, zero-valued per-model limits silently becoming unlimited). On the positive side, a retry/backoff overhaul (#46730) that honors `Retry-After` is in review, and several `fix:` PRs target budget-period resets and shared-budget isolation for multi-tenant correctness.

## 2. Releases & Breaking Changes

No new releases in the last 24h. Two open PRs carry **breaking-change** markers and are worth tracking:

- **PR #59060** [OPEN] — `fix(azure)!`: Azure fine-tuning moves off the hardcoded global-training `api-version`; breaks anyone relying on LiteLLM defaulting the training tier. ([link](https://github.com/BerriAI/litellm/pull/59060))
- **PR #46730** [OPEN] — `fix(retries)!`: direct `litellm.completion`/`acompletion` and `--model` proxies now wait out provider `Retry-After` (up to 60s/retry). Changes retry timing semantics for callers who assumed fast-fail. ([link](https://github.com/BerriAI/litellm/pull/46730))

## 3. New Model & Hardware Support

- **Maple Proxy as an OpenAI-compatible provider** (#58962, OPEN, p3) — request for first-class `maple/<model>` routing to a local attested proxy. ([link](https://github.com/BerriAI/litellm/issues/58962))
- **Cost-map audit (2026-12-28)** (PR #62102) adds Bedrock GPT-6 Cyber web-search pricing and Fal Flux 3 1.5K image rows. ([link](https://github.com/BerriAI/litellm/pull/62102))
- **whisper-1 EOL heads-up** (#62073) — OpenAI shuts down `whisper-1` on **2027-02-26**; `caching_handler.py` still references it. Plan migration to gpt-transcribe. ([link](https://github.com/BerriAI/litellm/issues/62073))

No CUDA/ROCm/Metal/quantization changes reported.

## 4. Performance & Optimization

- **MCP gateway cost scales with server count** (#59176, p1) — every `/mcp` request re-serializes each server config 4× and deep-copies all servers in `CatalogSnapshots`; warm `tools/call` on 30 servers ≈ **2× CPU** vs v1.104.x via `litellm/proxy/mcp_server`. ([link](https://github.com/BerriAI/litellm/issues/59176))
- **Vertex Gemini image OAuth churn** (#53338) — every image request rebuilds Google credentials and fetches a new OAuth token (per-instance `VertexBase` cache). ([link](https://github.com/BerriAI/litellm/issues/53338))
- **Spend-log session filter index** (PR #54396) — exact session id filter now uses the index, cutting the Logs page from full scans to milliseconds. ([link](https://github.com/BerriAI/litellm/pull/54396))
- **Severe regression post-v1.114.1** (#59769, CLOSED) — latency up / throughput down, bottleneck inside LiteLLM, rollback resolved it. Worth verifying whether your pinned version is affected.

## 5. Stability & Regressions

Ranked by severity:

1. **[P0] Azure `azure_ad_token` leaked via Chat-to-Responses bridge** (#62096, regression) — after PR #62046, `_RESERVED_EXTRA_*` unlifted keys forward `azure_ad_token` in `extra_body` to Azure `/openai/responses`; requests break and a credential crosses a trust boundary. `lift:small`. ([link](https://github.com/BerriAI/litellm/issues/62096))
2. **[p1] Presidio streaming unmasking broken** (#49638) — `stream=true` degrades numbered placeholders to unnumbered tokens, so `output_parse_pii` can never restore originals (`/chat/completions`). Non-streaming path works. ([link](https://github.com/BerriAI/litellm/issues/49638))
3. **[p2] Bedrock Converse sends temperature to Grok 4.6/4.7 & Kimi K3** (#49366) — these models reject `temperature` even with `drop_params=True`; LiteLLM still forwards it. ([link](https://github.com/BerriAI/litellm/issues/49366))
4. **[p2] OpenRouter streaming drops reasoning-only chunks** (#48401) — signature-only and encrypted-reasoning deltas are silently discarded, corrupting Claude/thinking-block replay. ([link](https://github.com/BerriAI/litellm/issues/48401))
5. **[p2] Bedrock Converse echoes Kimi/GLM reasoning as visible answer text** (#61447) — degrades over a session when starting on Claude and switching. ([link](https://github.com/BerriAI/litellm/issues/61447))
6. **[p2] SQS logger drops events on failed flush** (#62032, CLOSED) — queue entries removed before sends complete. ([link](https://github.com/BerriAI/litellm/issues/62032))
7. **[p2] Budget/rate-limit accounting**: `CheckBatchCost` retires pass-through managed batches without recording cost (#59059); zero-valued `model_rpm_limit`/`model_tpm_limit` become `sys.maxsize` (#61985, CLOSED); Azure `grok-4.6` bills reasoning tokens as completion tokens (#62012). ([#59059](https://github.com/BerriAI/litellm/issues/59059) · [#61985](https://github.com/BerriAI/litellm/issues/61985) · [#62012](https://github.com/BerriAI/litellm/issues/62012))
8. **[p2] ARM64 image contains amd64 binaries** (#47887) — `v1.83.14-stable` `linux/arm64` fails with exec format error; affects native ARM deployments. ([link](https://github.com/BerriAI/litellm/issues/47887))
9. **[p2] Responses WebSocket sends virtual-key alias on first frame** (#60797, CLOSED) — provider selection fails despite valid alias in connection URL. ([link](https://github.com/BerriAI/litellm/issues/60797))
10. **[p2] Admin UI behind Authelia ForwardAuth** (#62041) — 401 on `/litellm/.well-known/litellm-ui-config` breaks dashboard mode detection. ([link](https://github.com/BerriAI/litellm/issues/62041))
11. **[p3] `isdigit()`/`int()` ValueError on Unicode superscripts** (PR #62037) — several guards missing `.isascii()`; unhandled crash on malformed input. ([link](https://github.com/BerriAI/litellm/issues/62037))

Newly reported today: #62096 (P0), #62012, #62073, #62079 (Azure image-edits sends token in multipart body), #62019 (Anthropic `tool_result` shape breaks prompt-cache prefix). Open fix PRs exist for the Anthropic 429 header propagation (#62209) and Bedrock schema limits (#62007).

## 6. What This Means for Application Developers

- **Pin your version and audit the Responses bridge.** If you run chat completions routed through the Chat-to-Responses handler against Azure with `azure_ad_token`, #62096 is a P0: it can break requests and leak credentials in `extra_body`. Verify your config and watch for the fix.
- **Don't trust streaming PII masking or multi-part PII flows.** Presidio `output_parse_pii` is broken under `stream=true` (#49638), and `tool_calls[].function.arguments` are never unmasked (#31950). Agentic workloads on Presidio should either disable streaming or re-scan tool arguments before use.
- **Budget and quota semantics have sharp edges.** Empty `models` grants all access while empty MCP lists grant none (#21540); `model_rpm_limit=0` means unlimited (#61985); and shared budget tiers propagate edits across tenants (PR #60378 fixes). Review your authorization defaults and budget topology rather than assuming symmetric behavior.
- **Retry behavior is changing for the better.** #46730 will honor `Retry-After` end-to-end; if you tune client-level backoff around LiteLLM, plan for more waiting and better steady-state success under provider throttling.
- **Multi-team JWTs get complete model lists** (PR #57950) — if you build model pickers from `/v1/models`, expect a superset of the previous list for users in multiple teams; scope clients by team rather than filtering on presence.
- **Capacity planning:** MCP-heavy deployments should track #59176 — costs scale with configured server count, not per-request count.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-29

## 1. Today's Highlights

Unsloth shipped **v0.1.943-beta**, a major Studio release that merges Images, Video and Audio into a single creative studio with a redesigned UI, while also delivering speedups on NVIDIA, AMD and Windows. On the kernel side, a new PR from Daniel Han restores a Unsloth matmul kernel for 4-bit layers under bitsandbytes, yielding up to **3× faster multi-prompt inference**. The issue tracker remains dominated by Studio-side stability problems (desktop freezes, context compaction data loss, MCP state resets) rather than core training/inference engine defects.

## 2. Releases & Breaking Changes

- **v0.1.943-beta** — "Unsloth Dynamic v3.5 + Reimagined Images + Audio + Video": unified creative studio, in-place image editing, image→video, and a new Audio page (podcasts, stories, songs, SFX). No documented API/config breaks, but the UI reorganization moves features (notably Recipe) into new locations. [Release notes](https://github.com/unslothai/unsloth/releases)
- **Recipe menu relocation follow-ups**: PRs [#27914](https://github.com/unslothai/unsloth/pull/27914) (Recipe in thumbnail/clip menus) and open issue [#27877](https://github.com/unslothai/unsloth/issues/27877) (Recipe missing from right sidebar) indicate users adjusting to the new layout.
- No Python package or `unsloth-zoo` breaking changes landed today. Requested `transformers` upper-bound bump to 5.18 remains closed: [#17847](https://github.com/unslothai/unsloth/issues/17847).

## 3. New Model & Hardware Support

- **ARM64 CUDA audio path (DGX Spark)**: request to ship compiled `audio.cpp` for CUDA on arm64 Ubuntu; currently forces CPU-only audio generation on DGX Spark: [#25992](https://github.com/unslothai/unsloth/issues/25992) (closed).
- **Tensor parallelism gap**: Nemotron-3.5-transcribe-30B does not honor TP across 2× RTX 5060 Ti 16GB in Studio: [#19515](https://github.com/unslothai/unsloth/issues/19515) (open).
- **Apple MLX**: Studio update failures on macOS MLX backend reported: [#16561](https://github.com/unslothai/unsloth/issues/16561) (open).
- **Blackwell (RTX 5070)**: image model bnb-4bit load failure (`quant_state is required`) resolved: [#24790](https://github.com/unslothai/unsloth/issues/24790).
- **bitsandbytes 4-bit path** now has a first-class Unsloth kernel alternative on NVIDIA: [PR #27907](https://github.com/unslothai/unsloth/pull/27907).

## 4. Performance & Optimization

- **4-bit multi-prompt throughput (PR [#27907](https://github.com/unslothai/unsloth/pull/27907), open)**: With bitsandbytes installed, non-LoRA 4-bit layers were being multiplied by bitsandbytes on every decode. The Unsloth kernel reads packed weights once for all prompts — **8 prompts take roughly the time of one**, i.e. up to **3× end-to-end speedup** on batched prompt answering for NVIDIA users. Highest-impact item of the day for serving.
- **GGUF load latency (PR [#27912](https://github.com/unslothai/unsloth/pull/27912), open)**: Up to 7 sequential Hugging Face metadata lookups removed for on-disk GGUF chat models; ~0.5 s saved on good links, **~10 minutes** saved on stalled connections.
- **Claude prompt caching (PR [#27908](https://github.com/unslothai/unsloth/pull/27908), open)**: Studio discarded Claude's signed thinking blocks across tool steps, breaking cache matches — post-tool-call messages cost **10–20× more**. Fix preserves the signature.
- **ChatGPT usage surfaced (PR [#27911](https://github.com/unslothai/unsloth/pull/27911), open)**: Sidebar quota ring now reflects ChatGPT 5-hour/weekly allowances alongside Unsloth token limits.
- **Deep research retrieval (PRs [#27836](https://github.com/unslothai/unsloth/pull/27836), [#27821](https://github.com/unslothai/unsloth/pull/27821))**: Retrieval was truncating passages and partial file reads; reports now use full context.
- Regressions working against this: token-gen regressions on RTX 3060 ([#22937](https://github.com/unslothai/unsloth/issues/22937), closed) and Tesla P100 ([#27884](https://github.com/unslothai/unsloth/issues/27884), open).

## 5. Stability & Regressions (ranked)

1. **Context compaction can destroy entire conversations** — very-long-turn compaction loses history: [#20305](https://github.com/unslothai/unsloth/issues/20305) (open, web UI). Data-loss class; treat as highest severity.
2. **Severe decode regression on RTX 3060** — 70 t/s → 20 t/s after 11/12 update: [#22937](https://github.com/unslothai/unsloth/issues/22937) (closed). Watch for recurrence in 0.1.943.
3. **50% token-gen drop on Tesla P100** with Muse Glimmer 1.5 4q after latest updates: [#27884](https://github.com/unslothai/unsloth/issues/27884) (open, new today).
4. **Desktop app freezes at splash** (Linux/WebKit) — [#24580](https://github.com/unslothai/unsloth/issues/24580); **UI lag at ~100% WebKitWebProcess CPU on long chats**: [#27739](https://github.com/unslothai/unsloth/issues/27739) (both open).
5. **Agentic tool-calling hangs**: approved tool call never executes when confirmation arrives <1 ms after parse: [#26651](https://github.com/unslothai/unsloth/issues/26651) (closed); intermittent `custom/vllm` communication errors in multi-turn tool calls: [#27193](https://github.com/unslothai/unsloth/issues/27193) (closed); MiniMax-M3.1 raw protocol token leak on parse failure: [#18481](https://github.com/unslothai/unsloth/issues/18481) (closed).
6. **MCP servers reset to OFF on every new chat** (no persistence setting): [#26234](https://github.com/unslothai/unsloth/issues/26234) (closed).
7. **Memory not released between image runs** (Qwen-Image-2.1 int8, queued jobs slow down): [#27904](https://github.com/unslothai/unsloth/issues/27904) (open, new today).
8. **Local-model routing bug** — reopening an old local-model chat hijacks the currently connected model: fixed by [PR #27910](https://github.com/unslothai/unsloth/pull/27910).
9. **Audio API model misrouting** — requesting MossFormer2 voice splitter downloaded and ran a different model: fixed by [PR #27891](https://github.com/unslothai/unsloth/pull/27891).
10. **Privacy**: EXIF geolocation forwarded to connected models on every follow-up — fixed by [PR #27906](https://github.com/unslothai/unsloth/pull/27906); Python file-access approval bypassed for docx/PDF/audio — [PR #27895](https://github.com/unslothai/unsloth/pull/27895).
11. **Windows Smart App Control blocks unsigned `libtorchaudio.pyd`** (0xc0e90002): [#22805](https://github.com/unslothai/unsloth/issues/22805) (closed).
12. **Adapter merge fidelity** — MLX FP32 downcast + LoRA merge changes reasoning outputs vs. on-the-fly adapters: [#19834](https://github.com/unslothai/unsloth/issues/19834) (closed); `SFTConfig.pad_to_multiple_of` silently dropped: [#19567](https://github.com/unslothai/unsloth/issues/19567) (closed).

## 6. What This Means for Application Developers

- **Batched serving gets materially cheaper on NVIDIA.** PR #27907 means 4-bit models with bitsandbytes installed no longer pay an O(prompts) weight-multiply penalty — if you serve multi-prompt agentic workloads (n-way sampling, reranking, parallel tool plans), expect up to 3× decode-side gains once merged. Still validate numerics vs. the bnb reference.
- **Agentic loops have known failure modes in Studio's tool layer.** Sub-millisecond tool-confirm races (#26651), MiniMax parse leakage (#18481), and MCP toggles not persisting (#26234) are all closed, but if you build on the OpenAI-compatible endpoint, add idempotent tool execution and explicit MCP enablement in your client rather than relying on Studio state.
- **Maintain backups of long sessions.** Context compaction loss (#20305) is open and unrecoverable — checkpoint conversation state externally for production chat apps.
- **Cost control for hybrid Claude/Unsloth setups**: PR #27908 eliminates a 10–20× cost amplification on post-tool-call turns via restored prompt caching; upgrade when it lands. Pair with the ChatGPT quota indicator (#27911) and the still-pending universal token limiter request ([#27257](https://github.com/unslothai/unsloth/issues/27257)).
- **Quantization/training gotchas remain**: `pad_to_multiple_of` is dropped in padded SFT batches (#19567) and MLX LoRA merges can shift reasoning outputs (#19834) — prefer on-the-fly adapter loading for eval parity, and verify padding config in training pipelines.
- **Platform caveats**: DGX Spark audio is CPU-only until arm64 CUDA builds ship (#25992); TP for large audio models is unsupported in Studio (#19515); Tesla P100 users should pin versions until the 50% regression (#27884) is triaged.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*