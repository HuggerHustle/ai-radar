# AI Infrastructure Digest 2026-12-01

> Generated: 2026-12-01 09:51 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Ecosystem
**Date:** 2026-12-01 | **Sources:** vLLM, SGLang, llama.cpp, Ollama, LiteLLM, Unsloth digests

---

## 1. Ecosystem Overview

The AI infrastructure stack is in a **consolidation-and-correctness phase** rather than a feature-explosion phase. The two dominant server-side engines (vLLM, SGLang) are simultaneously hardening quantized kernels and tearing down the monkey-patch surface that RL post-training frameworks (verl, SkyRL, TRL, prime-rl) have used to bend the internals. Across all tiers, **attention is shifting from "can we run the model" to "can we run it deterministically, multi-tenant, and cheaply"** — batch invariance, prefix-cache routing, KV-cache accounting, and tool-call parsing correctness are today's dominant threads. A single **critical security incident** (LiteLLM Anthropic key exfiltration) is the day's most operationally urgent event, while a **scattered correctness regression cluster** (Vulkan weight placement, ROCm QLoRA aborts, multi-tokenizer token leak) suggests the long tail of hardware backends is not yet stable.

---

## 2. Activity Comparison

| Project | Layer | Issues (active today) | PRs (active today) | Releases (24h) | Notable signal |
|---|---|---|---|---|---|
| **vLLM** | Server engine | 2 trackers + 3 open + 1 closed | ~6 landing, ~8 in flight | None | Rust frontend default imminent |
| **SGLang** | Server engine | 11 open (3 closed) | ~10 in flight | None | CI flaky (`#42752`: 320 comments) |
| **llama.cpp** | Local runtime | ~8 (3 closed) | ~8 in flight | None (b12864–b12893 builds) | Vulkan regression dominant |
| **Ollama** | Local runtime | 5 open | ~4 in flight | None | MLX history eviction cluster |
| **LiteLLM** | Gateway | 13 open (12 closed) | ~8 in flight | None | **CRITICAL security #55188** |
| **Unsloth** | Training / fine-tuning | 8 open | ~8 in flight | **v0.1.926-beta** | AMD/ROCm crash cluster |

**Reading:** Release cadence is flat (one tagged release across six projects, from Unsloth), but PR/issue volume is high. SGLang and LiteLLM carry both the highest bug density and the highest closure rate — expected for projects absorbing the most integration surface. The absence of tagged releases in vLLM/SGLang/llama.cpp reflects mid-cycle stabilization rather than inactivity.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| GLM-5.x (Flash/NextN) | ✅ DFly2 drafter, optim. follow-up | ✅ AMD NextN draft | — | — | — |
| Qwen3.5/3.8 hybrid | ✅ LoRA fix (NaN) | ✅ XPU monokernel | — | ✅ KV estimator fix | ✅ MTP head mismatch |
| DeepSeek-V4.x / V3.2 | ✅ MXFP4 indexer, sparse MLA | — | — | — | — |
| Kimi-K3 | ✅ ROCm FP8 | ⚠️ tool-image bug | — | — | — |
| Nemotron 3.5 Bolt | ✅ Shortcut multimodal | — | ✅ Vulkan regression | ✅ MLX (in review) | — |
| Gemma 4 | ✅ tool parser fix | ⚠️ reasoning parser | ✅ QAT (regressed) | ✅ vision budget | ✅ parity |
| PaddleOCR-VL / Inkling2 | ✅ LoRA | ✅ Marlin SM90 | ✅ Qwen3-ASR | ✅ Inkling NVFP4 | ✅ Inkling listing |
| Pythia / GPT-NeoX | — | — | ⚠️ GELU mismatch | — | — |

**Ahead:** **vLLM** leads on breadth of *new* frontier-model support (GLM-5.3, DeepSeek-V4, Kimi-K3, Nemotron) with a coherent ROCm/NVIDIA story. **SGLang** is ahead on *accelerator-diverse* coverage (NPU/XPU/Apple/Cambricon) and on diffusion/physical-AI roadmaps. **llama.cpp** and **Ollama** are the only projects landing **MTP/speculative-decoding diversity** (LiLiCorr, DFlash) at the local tier. **Unsloth** is the only project shipping **image/video model listing** (MiniMax-H3) and **Ascend NPU** LoRA *training* paths.

---

## 4. Performance Frontier

Optimization effort is split across five axes, with different projects over-indexed on each:

| Axis | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **Quantization** | ★★★ Marlin→Humming, MXFP4/FP8 | ★★★ block-FP8, NVFP4, MXFP8 | ★★ Hexagon W8A8, HIP MMQ | ★★ | ★★ 16-bit export |
| **KV cache** | ★★ prefix-cache routing RFC | ★★★ HiCache eviction, FP8 store fusion | ★★ `-kvu` Q8 rows | ★★ estimator fix | ★★ slot-resume cache |
| **Kernels** | ★★★ Quark rotation, ROCm indexer | ★★★ FLA, QSA, FlashInfer | ★★ RVV SSM, sparse FA | ★★ | ★★ CE logit shift |
| **Batching** | ★★ batch invariance | ★★ trace replay | ★★ RDNA2 MMVQ | ★★ admission | ★★ |
| **Distributed / disaggregation** | ★★ fault-tolerance RFC | ★★★ PP + disagg fixes | ★★ disk-backed MoE cache | ★ GPU splitting | ★★ multi-GPU missing |

**Observations:**
- **SGLang is the bandwidth leader on KV-cache and disaggregation** — the FP8 store fusion (`#52662`, 64 launches saved/step) and the disagg+PP correctness fix (`#45524`) are both foundational.
- **vLLM is the kernel-and-quantization leader** — the Marlin→Humming replacement program (`#65560`) is the single most consequential kernel change in the ecosystem today, and it lands across dense + MoE.
- **llama.cpp is doing the deepest *peripheral* work** — Hexagon, RVV, HIP non-WMMA — meaning most of the ecosystem's new-hardware bring-up flows through it.
- **Ollama and Unsloth are latency-and-accounting plays**, not throughput: the recurring theme is "the scheduler allocates memory the model never uses."

---

## 5. Layer Positioning

```
┌─────────────────────────────────────────────────────────────┐
│  GATEWAY / ROUTING        LiteLLM  (MCP gateway, cost map,  │
│                                     provider fan-out)       │
├─────────────────────────────────────────────────────────────┤
│  SERVER ENGINE           vLLM         SGLang                │
│  (multi-tenant, GPU,     RL post-     accel-diverse,        │
│   disaggregation)        training     disaggregation        │
│                          upstreaming  first                 │
├─────────────────────────────────────────────────────────────┤
│  LOCAL RUNTIME           llama.cpp          Ollama         │
│  (single-node,           hardware           UX + MLX        │
│   device-native)         bring-up leader    Apple vertical  │
├─────────────────────────────────────────────────────────────┤
│  TRAINING / FT           Unsloth (LoRA, Studio, memory)     │
│                          + RL frameworks (verl/TRL/…)       │
└─────────────────────────────────────────────────────────────┘
```

**Key differentiators:**
- **vLLM vs. SGLang** — reference-implementation vs. accelerator-portable. vLLM is the "first to support new frontier models" target; SGLang is the "first to support new *silicon*" target.
- **llama.cpp vs. Ollama** — llama.cpp is the kernel/family contributor; Ollama is the distribution and UX layer. Ollama regressions (MLX history, `glm-4.7-flash`) tend to be *scheduler* bugs, whereas llama.cpp regressions are *backend* bugs.
- **LiteLLM** is the only true gateway and the day's highest-risk surface — its correctness bugs (spend-log inflation, token leakage, ssl_verify) have **multi-tenant consequences** that engine-level bugs do not.
- **Unsloth** is the only project in the set whose daily activity is *training*-shaped (LoRA, CE loss, weight snapshots), which also makes it the most exposed to AMD driver stability.

---

## 6. Trend Signals

**1. RL post-training is being de-hacked into the serving core.**
vLLM's `#68777`/`#70525` trackers and the weight-reload silent-error class in `#54477` mean the RL/fine-tuning ↔ serving boundary is finally getting a stable API. **Implication:** teams building on verl/SkyRL/TRL should expect to migrate off monkey patches in 2026 Q1. Unsloth's coincident "Memory as first-class primitive" reinforces the same pattern at the training tier.

**2. The gateway is now the highest-leverage attack surface.**
LiteLLM's `#55188` (credential exfiltration) plus `#42689` (unbounded spend-table inflation) plus `#38178` (`ssl_verify` silently inert) are all **trust-boundary** bugs. **Implication:** gateways should be treated as production-critical, not glue — rotate keys, enforce egress controls, and version-pin aggressively.

**3. Prefix-cache routing is being promoted to a first-class API.**
vLLM `#65502`/`#65503` + KV-hint RFCs `#52113`/`#53421` mean gateways can soon tokenize once and forward trusted token IDs. **Implication:** agent orchestrators should plan for KV-hint-aware routing rather than heuristic session reuse — this is the single biggest cost win available for long-agent workloads.

**4. Correctness is the new performance.**
Batch invariance (`#27433`), GLM-5.2 FP8 HiCache eviction (`#54345`), multi-tokenizer token leak (`#49903`), Gemma 4 parser truncation, and the one-ULP FlexAttention divergence (`#66460`) are all "silent wrong answer" issues. **Implication:** for eval-sensitive and agentic workloads, pinning behavior matters more than chasing the newest kernel.

**5. Hardware diversity is outrunning stability.**
Vulkan weight placement, ROCm QLoRA aborts, Strix Halo memory accounting, SYCL RMS_NORM failure — the non-NVIDIA path is *broadly* supported but *locally* unstable. **Implication:** hardware planning should assume a 2–4 week stabilization lag behind the documented feature set.

**6. Tool-calling is not yet a solved contract.**
Both vLLM (Gemma 4, Inkling 2) and SGLang (Kimi-K3, Gemma 4) and Ollama (Gemma 4 + Codex silent failure) have open parser bugs on the same day. **Implication:** treat tool-call correctness as a *test* problem, not a *config* problem — add "no content, no tool call, HTTP 200" detection.

---

## What Application & Agent Developers Should Watch

| Priority | Watch | Why |
|---|---|---|
| **P0** | LiteLLM `#55188` + rotate provider keys | Active credential-exfiltration report |
| **P0** | vLLM `#68784` (Rust default) | Client-path smoke testing required before flip |
| **P1** | vLLM `#65502` + `#53421` | Prefix-cache routing → largest agent cost win |
| **P1** | SGLang `#54345` | DCP4 eviction is broken on AMD MI35x |
| **P1** | Ollama `#19962` | Long-context Mac truncation at ~8K tokens |
| **P2** | llama.cpp `#28898`/`#33369` | Vulkan regression silently keeps weights host-resident |
| **P2** | Unsloth `#20451` | AMD Windows llama-server crash fix |
| **P2** | vLLM `#65560` (Marlin→Humming) | Quantization numerics will shift — re-verify before repinning |

**Bottom line:** The ecosystem's *feature* surface is broadly complete; the *correctness and security* surface is the current battleground. For infrastructure decision-makers, the highest-ROI action today is not adopting a new engine — it is **auditing the gateway tier, pinning versions, and instrumenting for silent failures** in tool calling and KV-cache accounting.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-01

## 1. Today's Highlights

Activity today is dominated by the RL post-training and agentic-serving intersection: two coordinated trackers ([#68777](https://github.com/vllm-project/vllm/issues/68777), [#70525](https://github.com/vllm-project/vllm/issues/70525)) catalog the monkey patches that verl, SkyRL, AReaL, ROLL, TRL, and prime-rl apply to vLLM's LoRA internals, with the explicit goal of upstreaming public APIs. Quantization kernel churn continues on the NVIDIA side, where [PR #65560](https://github.com/vllm-project/vllm/issues/65560) tracks replacing Marlin with Humming across Hopper/Blackwell, and on ROCm where multiple MXFP4/FP8 patches for DeepSeek/GLM/Kimi landed. No new releases were cut in the last 24h.

## 2. Releases & Breaking Changes

No releases in the last 24h.

Notable migration work in flight (not yet landed):
- **Rust frontend to become default for `vllm serve`** — tracking issue [#68784](https://github.com/vllm-project/vllm/issues/68784) lists remaining gaps before the flip. Relevant if you depend on Python-frontend-specific behavior on `/v1/completions`, `/v1/chat/completions`, or multimodal render paths.
- **mypy → ty migration** — [PR #30960](https://github.com/vllm-project/vllm/pull/30960) migrates pre-commit from mypy to Astral's `ty`; [PR #70922](https://github.com/vllm-project/vllm/pull/70922) is the last step of replacing `tools/pre_commit/mypy.py` with `mirrors-mypy` (in turn last of [#49569](https://github.com/vllm-project/vllm/issues/49569)). No runtime impact; contributor detection behavior changes.
- **First-class forwarded prompt token IDs** — RFC [#65502](https://github.com/vllm-project/vllm/issues/65502) proposes trusted token-ID passthrough on chat/Messages/Responses routes so fronting routers can render+tokenize at ingress and avoid double tokenization on the worker.

## 3. New Model & Hardware Support

- **GLM-5.3-Flash DFly2 drafter** — [PR #70843](https://github.com/vllm-project/vllm/pull/70843) adds V1 spec-decode support for `DFlyGlm53DraftModel` on both CUDA and ROCm.
- **PaddleOCR-VL LoRA** — [PR #70955](https://github.com/vllm-project/vllm/pull/70955) adds `SupportsLoRA` plus tower/connector adapter wiring for language, SigLIP vision, and `mlp_AR` projector modules.
- **Nemotron Shortcut (`nemotron4`) multimodal** — [PR #71007](https://github.com/vllm-project/vllm/pull/71007) adds image and video processing to the Rust frontend.
- **RDNA 3.5 (gfx115x) W4A16 MoE** — [PR #65754](https://github.com/vllm-project/vllm/pull/65754) introduces `RDNAHybridW4A16Experts`: fused HIP skinny GEMM for decode, Triton for prefill.
- **ROCm recipes** — Qwen3-235B-A22B-Instruct-2507 AMD MXFP4 variant for MI350X/MI355X TP1 ([PR #68681](https://github.com/vllm-project/vllm/pull/68681)); GPT-OSS-120B `amd_fp8` variant excluded from Intel Arc Pro B60/B70 ([PR #70982](https://github.com/vllm-project/vllm/pull/70982)).
- **Rocky migration tracker** — [#67937](https://github.com/vllm-project/vllm/issues/67937) tracks burning down native model files derived from `llama.py` and Qwen2-attention Qwen3 classes now that Transformers v5 serves top-level Llama/Qwen2 checkpoints.

## 4. Performance & Optimization

- **Batch invariance** — [#27433](https://github.com/vllm-project/vllm/issues/27433) remains open with 109 comments and 24 👍. Core support landed per the Thinking Machines nondeterminism writeup; remaining work is feature completion plus perf optimization.
- **Marlin → Humming** — [#65560](https://github.com/vllm-project/vllm/issues/65560) proposes replacing the SM80-era Marlin kernel with Humming, which now covers INT4/INT8 GPTQ/AWQ, FP8, MXFP8, MXFP4, NVFP4, MXFP6, plus INT8/FP8 activations for dense and MoE layers, with Hopper/Blackwell-specific paths Marlin lacks.
- **ROCm MXFP4 indexer K cache extended to DeepSeek-V3.2 / GLM-5.x** — [PR #61985](https://github.com/vllm-project/vllm/pull/61985) enables `--attention-config '{"indexer_kv_dtype":"mxfp4"}'` on gfx950/AITER for these families (MTP drafts included), building on #58671's DeepSeek-V4.1 work.
- **GLM-5.3 optimization follow-up** — [#57406](https://github.com/vllm-project/vllm/issues/57406) tracks further CUDA work; same `glm_moe_dsa` base as 5.2 so prior optimizations carry over.
- **Quark MXFP4 MoE activation rotation** — [PR #65918](https://github.com/vllm-project/vllm/pull/65918) recognizes Quark online Hadamard rotations on routed MXFP4 experts and rotates activations before both GEMMs.
- **ROCm/Kimi-K3 online FP8 linears** — [PR #67499](https://github.com/vllm-project/vllm/pull/67499) runs the specialized decode kernels with online FP8 by feeding them bf16 copies of those linears.
- **Long-prefill decode starvation on 2× GB10** — [#62574](https://github.com/vllm-project/vllm/issues/62574) reports that interleaving does not fully resolve starvation with DeepSeek-V4-Flash (MoE + sparse MLA) on a TP=2 RoCE setup; documents a 4×98k-prefill OOM boundary.
- **BYOG reproducible evals** — RFC [#61698](https://github.com/vllm-project/vllm/issues/61698) proposes bring-your-own-GPU reproducible eval/benchmark artifacts attached to perf-sensitive PRs, targeting the recurring "can you show 8k1k on H100?" review bottleneck.

## 5. Stability & Regressions

Ranked by severity:

1. **NaN output with Qwen3.5-9B hybrid-GDN + dynamic LoRA on H20** ([#52568](https://github.com/vllm-project/vllm/issues/52568), CLOSED) — long sequences produced `!` tokens traced to a punica Triton kernel bug. Marked closed today; verify against your pinned version.
2. **W4A8 garbled output on ARM CPU for gpt-oss-20b-bf16** ([#59457](https://github.com/vllm-project/vllm/issues/59457), OPEN) — aarch64 CPU path produces corrupt generations; no fix PR referenced yet.
3. **Structured-output degradation on Qwen3-8B** ([#39677](https://github.com/vllm-project/vllm/issues/39677), CLOSED) — premature structured-generation constraint implementation caused capability regression; closed, but worth checking which release contains the fix.
4. **ROCm FlexAttention paged-mask divergence** ([#66460](https://github.com/vllm-project/vllm/issues/66460), OPEN) — paged FlexAttention differs from contiguous by one BF16 ULP on gfx950, localized to request-indexed page lookup in `FlexAttentionMetadata`.
5. **Gemma 4 tool parser unpaired `<|"|>`** ([PR #70354](https://github.com/vllm-project/vllm/pull/70354)) — argument values absorb delimiters and swallow intervening text; fix PR open.
6. **Inkling 2 Mini tool calls emitted as XML or never emitted** ([#70298](https://github.com/vllm-project/vllm/issues/70298), OPEN) — occurs even with the official parsers on RTX 5090 with builds for arch 10.0/10.3.
7. **Rust frontend LoRA tokenization 404** ([PR #67616](https://github.com/vllm-project/vllm/pull/67616), CLOSED) — `/tokenize` and `/detokenize` returned 404 for loaded adapter IDs; fixed. Relevant for clients that pre-count tokens before generating.
8. **Multimodal encoder profiling undercount** ([PR #67353](https://github.com/vllm-project/vllm/pull/67353)) — startup profiling filled the encoder budget with processed dummies smaller than declared items (e.g. `limit_mm_per_prompt` image size hints), inflating per-item budget accounting. Fix PR open.

Also of note: RL fault-tolerance RFC [#69590](https://github.com/vllm-project/vllm/issues/69590) proposes a detect → safe-retry → quarantine → drain lifecycle with `/health_generate` and an optional `/fault_tolerance/status` endpoint.

## 6. What This Means for Application Developers

- **Prefix-cache routing is getting a first-class API.** RFC [#65502](https://github.com/vllm-project/vllm/issues/65502) plus the render surface in [#65503](https://github.com/vllm-project/vllm/pull/65503)/[#67700](https://github.com/vllm-project/vllm/pull/67700) mean gateways will be able to tokenize once at ingress and forward trusted token IDs, eliminating double tokenization and making prefix-cache-aware routing materially cheaper. Combined with the KV-hint RFCs ([#52113](https://github.com/vllm-project/vllm/issues/52113), [#53421](https://github.com/vllm-project/vllm/issues/53421)), agentic orchestrators get a supported path to express session reuse and release intent instead of relying on heuristics.
- **RL framework integration is being de-hacked.** If you run post-training on top of vLLM via verl/SkyRL/AReaL/ROLL/TRL/prime-rl, expect your monkey patches to be replaced by public APIs ([#68777](https://github.com/vllm-project/vllm/issues/68777), [#70525](https://github.com/vllm-project/vllm/issues/70525), [#54477](https://github.com/vllm-project/vllm/issues/54477)); direct weight reload carries a documented silent-error class (stale MLA absorbed weights) that rev 2 of [#54477](https://github.com/vllm-project/vllm/issues/54477) addresses.
- **Quantization footprint is shifting.** On NVIDIA, plan for Humming to subsume Marlin ([#65560](https://github.com/vllm-project/vllm/issues/65560)); on ROCm, MXFP4 indexer cache and online FP8 decode paths are broadening across DeepSeek/GLM/Kimi. Verify numerics before repinning — see the one-ULP FlexAttention divergence ([#66460](https://github.com/vllm-project/vllm/issues/66460)).
- **Rust frontend default is on the near horizon** ([#68784](https://github.com/vllm-project/vllm/issues/68784)). Start smoke-testing your client paths (tokenize/detokenize, beam search, multimodal render, gRPC output modes per [PR #70853](https://github.com/vllm-project/vllm/pull/70853)) against it now.
- **Do not assume batch-invariant decoding is done.** [#27433](https://github.com/vllm-project/vllm/issues/27433) is still open; if output determinism across batch sizes is a correctness requirement for your evals, pin behavior and track its sub-issues rather than relying on defaults.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-01

## 1. Today's Highlights

A high-volume day with no new releases, dominated by bug triage and kernel/runtime optimization PRs. The dominant thread remains CI gemini health: the flaky-test tracker [#42752](https://github.com/sgl-project/sglang/issues/42752) ballooned to 320 comments, while [#17050](https://github.com/sgl-project/sglang/issues/17050) reported 18 flaky tests and 916 recent fixes as of today. On the serving side, notable activity landed around KV-cache fusion, HiCache eviction policy, disaggregation correctness under pipeline parallelism, and expanded NPU/XPU/Apple backend work.

## 2. Releases & Breaking Changes

No new releases in the last 24 hours. No API or config breaking changes announced. Watch item: flaky tracker [#42752](https://github.com/sgl-project/sglang/issues/42752) and CI tracker [#17050](https://github.com/sgl-project/sglang/issues/17050) are the authoritative signals for pipeline instability in PR validation.

## 3. New Model & Hardware Support

- **Intel XPU monokernel** — `--enable-xpu-monokernel` adds persistent decode kernels for Qwen3.5/3.6 MoE (35B-A3B, block-FP8) at TP2 on dual Xe2 GPUs: [#49165](https://github.com/sgl-project/sglang/pull/49165). Related paged-experts RFC adds LES + SSD tier for iGPU/single-GPU MoE offload: [#46520](https://github.com/sgl-project/sglang/issues/46520).
- **Intel XPU HiCache unified memory** — `--enable-unified-memory` + `--enable-hierarchical-cache` now supported on XPU: [#48600](https://github.com/sgl-project/sglang/pull/48600).
- **Apple Silicon (MPS)** — native MLX + Metal attention compile path for Torch-owned decode graphs (`SGLANG_USE_MLX=1`): [#42938](https://github.com/sgl-project/sglang/pull/42938).
- **NPU (Ascend)** — optional Inductor decode graph capture on `torch_npu._inductor`, targeting DeepSeek-V4.1 Flash: [#54371](https://github.com/sgl-project/sglang/pull/54371). NPU DCP fuses DSA collectives and optimizes verify prep: [#49503](https://github.com/sgl-project/sglang/pull/49503).
- **AMD roadmap (Q4 2026)** — Helios rack scale, MI45x (gfx1250), Ryzen AI Halo (gfx1151/1152), Monokernel: [#46462](https://github.com/sgl-project/sglang/issues/46462).
- **Cambricon MLU backend** roadmap opened: [#45615](https://github.com/sgl-project/sglang/issues/45615).
- **Diffusion / Physical AI** — new roadmap for dVLA, WAM, and interactive world models across `multimodal_gen`, `miles_diffusion`, `miles`: [#53203](https://github.com/sgl-project/sglang/issues/53203). dLLM serving roadmap continues: [#39499](https://github.com/sgl-project/sglang/issues/39499).
- **cuDNN attention backend** remains an open "good first issue": [#2272](https://github.com/sgl-project/sglang/issues/2272).

## 4. Performance & Optimization

- **FP8 KV-cache store fusion** — Triton fusion removes 64 launches per decode step in a 32-layer Llama: [#52662](https://github.com/sgl-project/sglang/pull/52662).
- **FLA chunk_o / recompute_w_u** — skip padded chunks under breakable prefill CUDA graphs: [#52589](https://github.com/sgl-project/sglang/pull/52589).
- **Inkling2-MarLIN SM90** — full-K Marlin tiles for large expert batches, building on #54307's 16-row tiles (full-K NVFP4 ≥64 tokens; split-K MXFP8 ≥96): [#54394](https://github.com/sgl-project/sglang/pull/54394).
- **QSA path** — direct paged FP8 prefill, batch metadata caching, MQA scale fusion, prefill prewarm: [#53258](https://github.com/sgl-project/sglang/pull/53258).
- **AMD GLM-5.3-Flash NextN draft** — lighter ROCm draft step at MTP5: [#52765](https://github.com/sgl-project/sglang/pull/52765).
- **HiCache write_back** — optional minimum-tokens-per-write_back to reduce small-batch host evictions: [#48047](https://github.com/sgl-project/sglang/pull/48047).
- **External linker prefetch** — async lookup so external storage lookups no longer block the scheduler: [#48820](https://github.com/sgl-project/sglang/pull/48820).
- **Trace replay for normal decode** — deterministic output under real logprob eval, useful for quant/config diffing: [#52435](https://github.com/sgl-project/sglang/pull/52435).

## 5. Stability & Regressions

Ranked by severity:

1. **FP8 KV cache via HiCache eviction on GLM-5.2 DCP4** — every request rejected in CI (`RuntimeError: 200/200 requests failed: maximum context length`); fix PR: [#54345](https://github.com/sgl-project/sglang/pull/54345).
2. **ModelOpt NVFP4 MoE warmup crash on Blackwell** — `AttributeError: 'g1_scale_c'` under `--moe-runner-backend auto`: [#48108](https://github.com/sgl-project/sglang/issues/48108).
3. **FlashInfer MLA prefill crash on zero-width q_rope** — GLM-5.3-Flash on SM89: [#54350](https://github.com/sgl-project/sglang/issues/54350).
4. **Cross-client token leak in multi-tokenizer mode** — duplicate `rid` state merging: [#49903](https://github.com/sgl-project/sglang/issues/49903).
5. **Baichuan2-13B ALiBi silently dropped on CUDA** — default attention selection: [#54290](https://github.com/sgl-project/sglang/issues/54290).
6. **`flex_attention` ignores `sliding_window_size`** — outputs collapse past the window (Gemma-3): [#54291](https://github.com/sgl-project/sglang/issues/54291).
7. **Gemma4 reasoning parser** — reply that never opens `<|channel>` is returned as `reasoning_content`, tool call not parsed: [#54358](https://github.com/sgl-project/sglang/issues/54358).
8. **Kimi-K3 tool-result image mis-binding** — out-of-order results bind images to wrong calls: [#54114](https://github.com/sgl-project/sglang/issues/54114).
9. **Empty decode CUDA graph batch-size list** — uninformative `max()` error during arg resolution: [#54287](https://github.com/sgl-project/sglang/issues/54287).
10. **Vendored flash_attn behind upstream** — 32-bit LSE/oaccum offsets (infllm_v2) and missing `_clamp_local_window` in flash_attn/cute: [#54052](https://github.com/sgl-project/sglang/issues/54052).
11. **Disaggregation + pipeline parallelism** — non-final chunk KV sent before prefill forward completes; fix PR: [#45524](https://github.com/sgl-project/sglang/pull/45524).
12. **FLA chunk index bug** — empty sequences get neighvector seq ids; fix PR: [#51413](https://github.com/sgl-project/sglang/pull/51413).
13. **AMD MLA Triton decode (gfx1151)** — NaN/wrong rows on ragged long batches: [#48967](https://github.com/sgl-project/sglang/issues/48967) (closed).
14. **Gumbel watermarking stops after 4096 distinct contexts**: [#54272](https://github.com/sgl-project/sglang/issues/54272).
15. **Gemma4 grayscale JPEG (nvJPEG 1-channel) / CMYK (4-channel) scheduler crash**: [#53327](https://github.com/sgl-project/sglang/issues/53327) (closed).

## 6. What This Means for Application Developers

- **Do not pin to `main` today.** Multiple active correctness bugs (token leak in multi-tokenizer mode #49903, ALiBi drop #54290, sliding-window regression #54291) affect long-context Gemma-3 and Baichuan2 workloads. Prefer the latest tagged release and validate against the closed-issue list.
- **Multi-tenant deployments need scrutiny.** The cross-client token leak (#49903) and multi-tokenizer state merging warrant an audit of router/scheduler session boundaries before exposing shared endpoints.
- **Tool-calling and reasoning-model parsers have active defects.** Kimi-K3 image binding (#54114) and Gemma4 reasoning-parser truncation (#54358) can silently mangle structured output; add assertion tests on parsed tool calls and reasoning content.
- **gRPC streaming clients** should track RFC [#54037](https://github.com/sgl-project/sglang/issues/54037) — resumable decode after disconnect — and PR [#50617](https://github.com/sgl-project/sglang/pull/50617) (waitable retirement receipts) for clean hand-off semantics.
- **HiCache users on AMD MI35x** should hold off on the DCP4 evicted path until [#54345](https://github.com/sgl-project/sglang/pull/54345) lands.
- **Performance-wise**, FP8 KV writes (#52662), QSA prefill (#53258), and async linker prefetch (#48820) are the most likely to yield real wins for high-concurrency Qwen3.8/QSA and hierarchical-cache deployments; benchmark after they merge.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-01

## 1. Today's Highlights

A heavy landing day centered on the **GDN (Gated Delta Net) replay path**: WebGPU split the replay into a separate pipeline ([b12893](https://github.com/ggml-org/llama.cpp/releases/tag/b12893)), and SYCL added full replay support with fused state/pending-input copies ([b12887](https://github.com/ggml-org/llama.cpp/releases/tag/b12887)) — directly relevant to hybrid linear-attention models like `qwen4exp`. On the perf side, Vulkan improved CONV_2D/3D ([b12868](https://github.com/ggml-org/llama.cpp/releases/tag/b12868)) and Hexagon landed online FWHT-32 rotation plus fused RMS-norm-into-MatMul for W8A8 ([b12870](https://github.com/ggml-org/llama.cpp/releases/tag/b12870)). A **Vulkan regression from #28898** is now the dominant open issue, with three separate reports of weight placement and prefill slowdowns.

## 2. Releases & Breaking Changes

No tagged API breaks, but two items worth noting for integrators:

- **`ggml_mul_mat_ext` / `ggml_mul_mat_id_ext` argument rename** ([PR #33431](https://github.com/ggml-org/llama.cpp/pull/33431)): `scale_weight` / `scale_activations` → operand-derived names. Public ggml API change; downstream kernel authors should rebase.
- **FA bias API cleanup** ([b12859](https://github.com/ggml-org/llama.cpp/releases/tag/b12859)): the indexed-bias validator is now static in `ggml.c`; the `ggml-impl.h` declaration is dropped. Backend-side redundant checks removed.
- **GGUF endianness** ([#3957](https://github.com/ggml-org/llama.cpp/issues/3957), open since 2023, still active): endianness is not self-described in the file format. This remains a portability hazard for anyone generating GGUF on big-endian hosts.

## 3. New Model & Hardware Support

- **Hexagon (Qualcomm NPU)**: F8_E4M3 support, quant scale tensor support, and fused RMS-norm into MatMul for HMX W8A8 paths ([b12870](https://github.com/ggml-org/llama.cpp/releases/tag/b12870)).
- **SYCL / XMX enablement series**: Part 1 (compat layer, [PR #32728](https://github.com/ggml-org/llama.cpp/pull/32728)) and Part 2 (complete type support, [PR #32730](https://github.com/ggml-org/llama.cpp/pull/32730)) are in review. Reported gains on Unsloth Dynamic 4-bit 35B: prefill +4.4% / decode +19%; Flash-Next: prefill +32% / decode +10%.
- **mtmd audio**: WeMM-Video audio encoder support (`arch = wemm_audio`) added in [PR #32829](https://github.com/ggml-org/llama.cpp/pull/32829). Official GGUFs already ship the tower weights.
- **Jinja templates**: string iteration in `for` loops ([PR #33433](https://github.com/ggml-org/llama.cpp/pull/33433)) and functions-as-truthy semantics fixing the gpt-oss `param_spec['items']` fallback ([PR #33419](https://github.com/ggml-org/llama.cpp/pull/33419)).
- **UGM tokenizer**: byte-fallback path added, mirroring SPM `resegment()` ([PR #28864](https://github.com/ggml-org/llama.cpp/pull/28864)).

## 4. Performance & Optimization

**Landed:**
- Vulkan CONV_2D/3D improvements with new diffusion-model-derived conv2d/conv3d perf cases ([b12868](https://github.com/ggml-org/llama.cpp/releases/tag/b12868)).
- `qwen4exp` PLE conv graph simplified — redundant `ggml_cont` removed after `ggml_silu` ([b12892](https://github.com/ggml-org/llama.cpp/releases/tag/b12892)).
- Vulkan ROLL: large shifts (e.g. `+32768`, `-32769`) previously truncated to 16 bits and silently wrong; now passed as one 32-bit shift per axis ([PR #32876](https://github.com/ggml-org/llama.cpp/pull/32876)).

**In review (with numbers):**
- **HIP/RDNA2 MoE**: token-chunked MMVQ for `MUL_MAT_ID` with 64+ experts, lifting past the legacy 4–8 batch cutoff on sparse 64+ expert models at small ubatch ([PR #33434](https://github.com/ggml-org/llama.cpp/pull/33434)).
- **CUDA sparse attention**: fuse top-k masking into sparse FA, eliminating a full `[n_kv, n_queries]` F16 mask write-and-rescan in QSA/DSA paths ([PR #32731](https://github.com/ggml-org/llama.cpp/pull/32731)).
- **CUDA KV**: `-kvu` with non-f16 K/V previously converted all KV data to f16 including unused rows; now only used Q8_0 rows. Reported 24.21 → lower with slots 1–3 populated ([PR #33427](https://github.com/ggml-org/llama.cpp/pull/33427)).
- **RVV Mamba-2 SSM_SCAN**: reuse `B`/`C` across rows of a head, removing per-row `vsetvl` dominance on VLEN=1024 A100 cores ([PR #33435](https://github.com/ggml-org/llama.cpp/pull/33435)).
- **HIP MMQ on non-WMMA archs** ([PR #32266](https://github.com/ggml-org/llama.cpp/pull/32266)).

**In progress:** disk-backed host cache for MoE routed experts, forming `GGUF → host cache → device cache` ([PR #33248](https://github.com/ggml-org/llama.cpp/pull/33248)).

## 5. Stability & Regressions

Ranked by severity:

1. **Vulkan regression since #28898 (a38695013, b12818)** — highest impact, three independent reports:
   - Inkling-2-Mini (`inkling2_loop`) keeps ~6.2 GiB of weights in the CPU buffer despite `-ngl 99`; prompt processing 5x slower ([#33369](https://github.com/ggml-org/llama.cpp/issues/33369), open, 6 comments, reproduced on current master).
   - Gemma 4 QAT on Vulkan: prefill −60%, decode −37% on dense MedGemma ([#33246](https://github.com/ggml-org/llama.cpp/issues/33246), closed).
   - Nemotron 3.5 Bolt 74B A9B prefill regression on 7900 XTX ([#33249](https://github.com/ggml-org/llama.cpp/issues/33249), closed).
   *No fix PR identified yet for the Inkling-2-Mini CPU-buffer case.*
2. **SYCL RMS_NORM launch failure** — `UR_RESULT_ERROR_UNSUPPORTED_FEATURE` on Arc Pro B60, blocks inference entirely ([#30301](https://github.com/ggml-org/llama.cpp/issues/30301), open).
3. **ggml-rpc memory-safety cluster** — heap OOB write via `op_params`/`ne` mismatch across 6 ops, described as a pre-auth validation bypass ([#30734](https://github.com/ggml-org/llama.cpp/issues/30734)); separate oversized-`ne` abort in `deserialize_tensor` ([#30458](https://github.com/ggml-org/llama.cpp/issues/30458)). Relevant if you expose `ggml-rpc-server` beyond a trusted network.
4. **SYCL full-Intel + MTP ~2x slower** around 1.0.0-dev ([#33084](https://github.com/ggml-org/llama.cpp/issues/33084), open).
5. **Speculative decoding intermittent timeout** on Vulkan/AMD 395 ([#23268](https://github.com/ggml-org/llama.cpp/issues/23268), closed).
6. **Vulkan/ANV FA scalar fallback** → O(N²) PP degradation and device loss on Intel Arc B580 ([#27638](https://github.com/ggml-org/llama.cpp/issues/27638), closed).
7. **Qwen3-ASR transcription context placement** fixed: prompt now routed to the system turn, keeping the user turn audio-only ([b12864](https://github.com/ggml-org/llama.cpp/releases/tag/b12864)).
8. **GPT-NeoX/Pythia GELU mismatch** — graph uses tanh GELU but checkpoints declare `"hidden_act": "gelu"` (exact erf) ([#31456](https://github.com/ggml-org/llama.cpp/issues/31456), open). Affects output fidelity, not crashes.

## 6. What This Means for Application Developers

- **Hybrid linear-attention models are getting real backend coverage.** GDN replay now has dedicated WebGPU and SYCL paths. If you serve `qwen4exp`-class models, expect better hybrid-model behavior across non-CUDA backends — but watch the reported server slot livelock on "erasing old context checkpoint" ([#28280](https://github.com/ggml-org/llama.cpp/issues/28280), closed/stale) as a known hybrid+prompt-cache interaction pattern.
- **If you pinned to a Vulkan build around b12818, do not upgrade blindly.** The #28898 regression affects weight placement, prefill, and decode on multiple model families. Test `-ngl` effectiveness explicitly — the Inkling case shows weights silently staying host-resident.
- **Agent/tooling surface is expanding on the server.** Background tasks for the built-in shell tool ([PR #33391](https://github.com/ggml-org/llama.cpp/pull/33391)) let long-running commands (dev servers, builds, encodes) detach while the model keeps working. Combined with grammar-compatible backend sampling ([PR #31672](https://github.com/ggml-org/llama.cpp/pull/31672)), structured-output and tool-use requests should stop paying the full-logits host round-trip.
- **Structured output robustness is improving.** Grammar builder crash on `minItems > maxItems` underflow is fixed ([PR #29497](https://github.com/ggml-org/llama.cpp/pull/29497)), and Jinja edge cases affecting tool schemas are being closed out. If you generate JSON schemas programmatically, these were real crash vectors.
- **If you operate `ggml-rpc-server`**, treat the OOB-write reports as actionable: validate tensor dimensions on the server side or keep the RPC listener on a trusted segment until patched.
- **MoE serving on consumer AMD**: the RDNA2 token-chunked MMVQ work targets exactly the small-ubatch, 64+ expert regime that hurts prefill on multi-GPU 8GB setups — worth tracking if you run sparse MoE on `gfx103x`.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-01

## 1. Today's Highlights

No releases shipped in the last 24 hours, but the PR queue is active around MLX runner memory management (cache retention, snapshot limits, admission control) and Gemma 4 tool-call robustness. A cluster of issues and PRs points to the MLX runner's history-eviction policy as the current weak spot on large-memory Macs, while two open regression reports (OOM on 0.4.17, `glm-4.7-flash` load failure on 4.19) remain unresolved on the bug tracker.

## 2. Releases & Breaking Changes

No new releases in the last 24h. Two breaking-change-adjacent regressions are open:

- **`glm-4.7-flash:latest` fails to load on 0.4.19** — `llama-server process has terminated: exit status 1: error loading model: unknown model architecture`. Reported as a regression from the 4.19 update for a model that previously ran. No fix PR yet. ([#20047](https://github.com/ollama/ollama/issues/20047))
- **OOM regression reported on 0.4.17** — Models that loaded on 0.40.15 now OOM. Issue closed as `needs more info` with no root cause identified. ([#19851](https://github.com/ollama/ollama/issues/19851))

## 3. New Model & Hardware Support

- **Nemotron 3.5 Bolt 74B-A9B (MLX)** — PR adds per-layer expert configurations and LiLiCorr speculative decoding via the existing DFlash runner, plus prequantized affine 3-bit import with per-module quantization metadata and mixed-precision expert stacking. ([#19229](https://github.com/ollama/ollama/pull/19229))
- **Gemma 4 vision budgets (MLX)** — PR honors a checkpoint's declared `vision_soft_tokens_per_image` when it exceeds the Gemma 4 default of 280, preventing downscaling of small images below the tuned resolution. ([#20054](https://github.com/ollama/ollama/pull/20054), closed)
- **Mistral Multimodal Embed 1B ("Clipstral")** — Community request to add the Apache-2.0 dual encoder (text/image/video embeddings) to the model library. Closed without action. ([#20040](https://github.com/ollama/ollama/issues/20040))

## 4. Performance & Optimization

- **KV cache estimation for hybrid Qwen models** — The preflight estimator currently charges every Qwen hybrid block for a full-context f16 KV cache; recurrent blocks keep state separately, causing the scheduler to evict resident models for memory `llama-server` never allocates. PR corrects accounting for `qwen35`, `qwen35moe`, and `qwen3next`. ([#20061](https://github.com/ollama/ollama/pull/20061))
- **VRAM accounting and GPU splitting** — Ports upstream fixes for draft/MoE memory attribution in `ollama ps`, targeting more accurate multi-GPU splits. ([#19632](https://github.com/ollama/ollama/pull/19632))
- **MLX batched Inkling verification on Metal** — Reuses expert route metadata across output tiles in NVFP4/MXFP8 gathers, shares the route plan across gate/up and down projections, and uses matrix tiles when ≥5 routes share an expert. ([#20016](https://github.com/ollama/ollama/pull/20016))
- **LFM2 tool-list rendering** — Reports that `/api/chat` with many tool declarations and the LFM2 renderer (e.g. `lfm2.5-thinking:1.2b`) appends each tool's JSON to the system prompt with `+=`, copying the entire accumulated string per tool — quadratic CPU cost as the tool list grows. ([#20065](https://github.com/ollama/ollama/issues/20065))

## 5. Stability & Regressions

Ranked by severity:

1. **MLX runner over-evicts history on 64 GB Mac (0.40.18)** — Long chats retain only the first 8191 tokens despite ~17 GiB free. Related PRs are in flight: exclude persistent cache growth from `snapshotWorkspace` and check `pendingHistoryBytes` against `ramTarget` ([#19964](https://github.com/ollama/ollama/pull/19964)), persist inactive conversation caches ([#19745](https://github.com/ollama/ollama/pull/19745)), and stabilize cache/decoder unit tests ([#20053](https://github.com/ollama/ollama/pull/20053)). Fix PRs exist; not yet landed. ([#19962](https://github.com/ollama/ollama/issues/19962))
2. **`glm-4.7-flash` load failure on 4.19** — Hard failure, no workaround reported. No fix PR yet. ([#20047](https://github.com/ollama/ollama/issues/20047))
3. **`ollama launch` context-window lookup fails for `:latest:local` tags** — Model-reference comparison does not recognize an explicitly tagged local model as equivalent to its canonical name, so allocated context window can't be retrieved. ([#20021](https://github.com/ollama/ollama/issues/20021))
4. **Silent tool-call failures with Gemma 4 + Codex** — Malformed tool-call arguments cause turns to end with no answer, no tool call, and no error while the API returns 200. Two PRs address this: return an error on unparseable Gemma 4 tool calls ([#20046](https://github.com/ollama/ollama/pull/20046)) and repair tool calls missing a `}` in an array ([#20049](https://github.com/ollama/ollama/pull/20049)).
5. **MLX runner unbounded cache memory** — `snapshotLimitBytes` and per-slot `limitBytes` are set to `math.MaxInt64` on v0.40.17; request for a configurable hard cap via env var or server setting. ([#20041](https://github.com/ollama/ollama/issues/20041))
6. **macOS Claude Code integration state bug** — "Connect" button persists after restart and Settings lacks a Claude model selector. ([#19836](https://github.com/ollama/ollama/issues/19836))

## 6. What This Means for Application Developers

- **Long-context Mac workloads are currently unreliable on MLX.** If you serve long chats on Apple Silicon, expect history truncation around 8K tokens on 0.40.18 until the retention PRs land. Pin your version and monitor [#19962](https://github.com/ollama/ollama/issues/19962) before upgrading.
- **Treat tool-call parsing as fallible.** The Gemma 4 + Codex reports show turns can terminate silently with HTTP 200 and no output. If you build agents on local models, add your own "no content, no tool call" detection rather than relying on the API status.
- **Tool-heavy prompts may scale poorly on LFM2.** If you pass large tool lists to `lfm2.5-thinking`, be aware of the quadratic prompt-assembly cost described in [#20065](https://github.com/ollama/ollama/issues/20065) until fixed.
- **Version pinning matters right now.** Both open regressions (`glm-4.7-flash` on 4.19, OOM on 0.4.17) lack confirmed fixes; if you depend on those models, validate on your current version before auto-updating.
- **OpenAI compatibility docs lag the implementation.** `logprobs`/`top_logprobs` are marked unsupported for chat completions but are actually handled by `ChatCompletionRequest`; a docs PR is open. ([#20042](https://github.com/ollama/ollama/issues/20042))

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-01

## 1. Today's Highlights

A significant security disclosure landed today: a user reports Anthropic API keys being **exfiltrated from the environment of a LiteLLM Proxy 1.94.0 Docker deployment** ([#55188](https://github.com/BerriAI/litellm/issues/55188)) — still under investigation, but operators on older 1.9x images should treat this as urgent. On the fix side, two Bedrock Converse bugs were addressed (one on `main`, one backported to `lts/1.108.x`), and the MCP gateway gained stateless JWT audience/scope validation plus token-forwarding plumbing. Infrastructure work continues on migrating the model catalog / cost map writes to Rust, with a streamed-response ITPM/OTPM reservation settling fix also in flight.

## 2. Releases & Breaking Changes

**No new releases in the last 24h.**

Notable version-related activity:
- **Proxy startup regression on 1.111.0 with DB configured**: `prisma.builder` import fails against prisma 0.15 (`No module named 'prisma.builder'`). A backport request for #54416 to the 1.111.x line is open: [#54951](https://github.com/BerriAI/litellm/issues/54951). Operators on pip-installed 1.111.0 with a DB should pin 1.110.3 or await the backport.
- **Backport landed on `lts/1.108.x`**: Bedrock Converse `extra_body` fix ([#55428](https://github.com/BerriAI/litellm/pull/55428)) and cancelled/timed-out request pricing fix ([#55430](https://github.com/BerriAI/litellm/pull/55430)).

## 3. New Model & Hardware Support

- **`github_copilot/gemini-4-neon` added to the cost map** ([#52704](https://github.com/BerriAI/litellm/pull/52704)) — priced per GitHub's published Copilot model data.
- **Windows ARM64 wheels requested** ([#37455](https://github.com/BerriAI/litellm/issues/37455)) — still open; no native `win_arm64` wheel is published yet, which forces emulation for arm64 Windows users.

No CUDA/ROCm/Metal/quantization work surfaced today.

## 4. Performance & Optimization

- **Streamed-response ITPM/OTPM reservation settling** ([#55474](https://github.com/BerriAI/litellm/pull/55474)): a streamed response's input/output token-per-minute reservation is now settled once its usage is logged rather than persisting until the minute rolls over. Caveat noted in the PR: a stream closed before completion and never logged still holds its reservation until minute end, matching prior Python behavior.
- **Model catalog / cost map migration to Rust** is progressing across a stack of PRs — `register_model` writes ([#55101](https://github.com/BerriAI/litellm/pull/55101)), row merging ([#55106](https://github.com/BerriAI/litellm/pull/55106)), deployment cost map payload construction ([#55102](https://github.com/BerriAI/litellm/pull/55102)), native deployment pricing ([#55083](https://github.com/BerriAI/litellm/pull/55083)), and single-sequence registration ([#55455](https://github.com/BerriAI/litellm/pull/55455)). Several are drafts without live proofs; one flags a **behavioral change** where a model absent from the cost map is now priced at nothing natively (Python prices such rows at `(0.0, 0.0)`).
- **Native `/v1/messages` under `encrypted_content_affinity`** ([#55139](https://github.com/BerriAI/litellm/pull/55139)) — in progress; turns whose blocks carry the encryption marker still fall through to Python.

## 5. Stability & Regressions

Ranked by severity:

1. **CRITICAL — Presumed credential compromise via proxy env leakage** ([#55188](https://github.com/BerriAI/litellm/issues/55188)): an Anthropic key set *only* as `ANTHROPIC_API_KEY` in the LiteLLM Proxy 1.94.0 container was stolen. Reporter states investigation is ongoing. If you run 1.9x images in Docker, rotate keys and audit egress. **No fix PR referenced yet.**
2. **HIGH — Unauthenticated clients can inflate spend tables unboundedly** ([#42689](https://github.com/BerriAI/litellm/issues/42689), now CLOSED): each failed auth with a distinct unknown key wrote its own rows to `LiteLLM_SpendLogs`, `LiteLLM_DailyUserSpend`, and `LiteLLM_DailyTeamSpend`, letting an attacker control table growth. Closed today; verify you're on a build containing the fix if you expose the proxy publicly.
3. **HIGH — Proxy fails to start on 1.111.0 + DB** ([#54951](https://github.com/BerriAI/litellm/issues/54951)): prisma 0.15 incompatibility (`prisma.builder` module missing). **Backport PR requested (#54416) — not yet landed.**
4. **MEDIUM — Liveness probe failures from sync `tiktoken.encode()` on the event loop** ([#26193](https://github.com/BerriAI/litellm/issues/26193)): blocked event loop causes `/health/liveliness` timeouts and pod kills. Long-stale (opened April), still open.
5. **MEDIUM — Streaming disconnect under-logs spend** ([#46499](https://github.com/BerriAI/litellm/issues/46499), CLOSED): client disconnect mid-stream logged only consumed chunks, while providers (e.g. Bedrock) billed full server-side generation. Fixed/closed today.
6. **MEDIUM — `ssl_verify` silently moved to `extra_body` for OpenAI-compatible providers** ([#38178](https://github.com/BerriAI/litellm/issues/38178)): custom CA certs never applied to TLS; open.
7. **MEDIUM — Redis rate counters can become permanent after interrupted INCR/EXPIRE** ([#38987](https://github.com/BerriAI/litellm/issues/38987)): failover/Sentinel interruption between the two ops leaves counters stuck; open.
8. **LOW–MEDIUM — Context-window errors on `azure_ai` via OpenWebUI despite default params** ([#53716](https://github.com/BerriAI/litellm/issues/53716), 15 comments — most active issue): `ContextWindowExceededError`; under active discussion.
9. **LOW — Provider-specific `usage` fields leak into responses, making response shape deployment-dependent** ([#38967](https://github.com/BerriAI/litellm/issues/38967)): matters for fallback-heavy routers where clients parse strictly.
10. **LOW — Infinite loop in `RecursiveCharacterTextSplitter._force_split()`** when `chunk_overlap >= chunk_size` ([#38980](https://github.com/BerriAI/litellm/issues/38980)) — relevant to custom RAG pipelines using LiteLLM's splitter.
11. **LOW — `/v1/completions` with `response_format` returns 500** ([#47951](https://github.com/BerriAI/litellm/issues/47951), CLOSED).
12. **LOW — JSON integers >64-bit rewritten as exponent floats before forwarding** ([#47947](https://github.com/BerriAI/litellm/issues/47947)) — silently corrupts tool schemas with large `maximum` bounds; open.
13. **LOW — `POST /invitation/new` 400s on fresh API-only deployments** ([#41176](https://github.com/BerriAI/litellm/issues/41176)); **Org admin can't add internal user** ([#30843](https://github.com/BerriAI/litellm/issues/30843)) — Enterprise UI issues.

Also closed today: Bedrock `tool_choice="any"` rejection ([#37980](https://github.com/BerriAI/litellm/issues/37980)), non-root image `/app/enterprise` missing ([#38183](https://github.com/BerriAI/litellm/issues/38183)), Presidio guardrail not scanning tool-call args in history ([#41265](https://github.com/BerriAI/litellm/issues/41265)), xAI model failures ([#38179](https://github.com/BerriAI/litellm/issues/38179)), Vertex AI Claude deprecation-date misparse ([#54436](https://github.com/BerriAI/litellm/issues/54436)), Mistral 4 cache token pricing missing ([#55103](https://github.com/BerriAI/litellm/issues/55103)).

Still open: Gemini 4 Argon prompt-caching mismatch ([#46470](https://github.com/BerriAI/litellm/issues/46470)), Vertex Gemini cached-token intermittent miscount ([#39125](https://github.com/BerriAI/litellm/issues/39125)), non-ASCII header `UnicodeEncodeError` ([#34633](https://github.com/BerriAI/litellm/issues/34633)), structured per-attempt routing evidence request ([#38142](https://github.com/BerriAI/litellm/issues/38142)).

## 6. What This Means for Application Developers

- **Rotate provider keys if you run 1.9x proxies in Docker.** Even before the incident is confirmed, the reported vector (env-only key exposure) means key material in `ANTHROPIC_API_KEY` etc. should be rotated and moved to a secrets manager with short-lived credentials where possible. ([#55188](https://github.com/BerriAI/litellm/issues/55188))
- **Do not upgrade blindly to 1.111.0 if you use a database.** Pin 1.110.3 until the prisma 0.15 backport lands. ([#54951](https://github.com/BerriAI/litellm/issues/54951))
- **Streaming disconnect accounting is now accurate on fixed builds.** If you budget on LiteLLM's spend logs, canceled streams previously under-counted; conversely, if you were reconciling against a conservative internal estimate, expect logged spend to rise after this fix. ([#46499](https://github.com/BerriAI/litellm/issues/46499))
- **If you use `ssl_verify` with OpenAI-compatible endpoints, verify your TLS actually validates today** — it is currently routed into `extra_body` and the custom CA is not applied. ([#38178](https://github.com/BerriAI/litellm/issues/38178))
- **MCP/agent builders**: single-token JWT forwarding for delegated OAuth MCP servers now has runtime admission, audience/scope validation (including stateless JWT for `true_passthrough`), shared `/mcp` audience filtering, and Dashboard/OpenAPI exposure in flight. ([#55153](https://github.com/BerriAI/litellm/pull/55153), [#55275](https://github.com/BerriAI/litellm/pull/55275), [#55157](https://github.com/BerriAI/litellm/pull/55157), [#55156](https://github.com/BerriAI/litellm/pull/55156))
- **Guardrail operators**: `only_scan_new_messages` on `decision_model` now actually takes effect, avoiding full-history rescans per turn and invalidating session hashes on policy edits. ([#55475](https://github.com/BerriAI/litellm/pull/55475))
- **If you parse router responses strictly**: provider-specific `usage` fields can leak into bodies, and the shape can differ based on which deployment served the request — write lenient parsers while [#38967](https://github.com/BerriAI/litellm/issues/38967) is open. Also watch the JSON big-integer rewrite ([#47947](https://github.com/BerriAI/litellm/issues/47947)) if you send tool schemas with large numeric bounds.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-01

## 1. Today's Highlights

Unsloth shipped **v0.1.926-beta**, introducing persistent **Memory and Personalization** in Unsloth Studio (toggleable from chat, with separate personal/project scopes) plus improved chat preference and model-setting persistence across conversations. The issue tracker was dominated by a cluster of **AMD/ROCm stability regressions** (llama-server crashes, QLoRA aborts, Strix Halo memory accounting) and a wave of Studio polish PRs around slot-resume caching, export safety, and slot-save cap logic. Multi-GPU fine-tuning in Studio remains an open roadmap gap, and community interest in alternative backends (Ascend NPU, Strata engine) continues to build.

## 2. Releases & Breaking Changes

- **v0.1.926-beta — Memory + Personalization** — 200+ updates; introduces Memory toggles in chat, personal vs. project scoping, and better preservation of chat preferences, compaction, and model settings. This is a behavioral change for Studio sessions: conversations now carry persistent state by default unless toggled off. https://github.com/unslothai/unsloth
  - Note: a new feature request (#20487) flags **hardcoded memory limits** discovered in `chat_memory.py` (2,000-entry scope cap) — worth reviewing if you depend on memory persistence at scale. https://github.com/unslothai/unsloth/issues/20487

## 3. New Model & Hardware Support

- **MiniMax-H3-Image GGUF listing** — PR #20334 proposes treating `hyvid`-architecture GGUFs as image models so they surface correctly in Studio. https://github.com/unslothai/unsloth/pull/20334
- **Ascend NPU backend (RFC)** — Issue #10772 requests native Ascend support; PR #20357 lands an **opt-in Ascend graph decoding path for Qwen3-1.7B** (frozen W8A16 base + FP32 Q/K/V/O LoRA). https://github.com/unslothai/unsloth/issues/10772 | https://github.com/unslothai/unsloth/pull/20357
- **Older AMD XDNA NPUs (Ryzen AI 100/200)** — support request #18501. https://github.com/unslothai/unsloth/issues/18501
- **Strata engine integration proposal** for MoE streaming on AMD (optional, non-replacing llama.cpp/vLLM/SGLang) — Issue #16626, 15 👍. https://github.com/unslothai/unsloth/issues/16626
- **Image/Video RAG for Embeddinggemma 2** on Desktop — feature request #20478. https://github.com/unslothai/unsloth/issues/20478

## 4. Performance & Optimization

- **Slot-resume KV caching fix in progress** — two competing PRs (#20486, #20484) address Issue #9037, where long chats re-prefill entirely on model reload because the 10 GiB slot-save cap was priced against the *whole* context window rather than cached tokens. This directly affects latency on large-window sessions. https://github.com/unslothai/unsloth/issues/9037 | https://github.com/unslothai/unsloth/pull/20484
- **Cross-entropy logit-shift invariance** (PR #20398) — centers logits before scaling in loss/backward; on H20 with three equal FP32 logits at 2²⁴, loss corrects from 0.693 to log(3)≈1.0986. Improves numerical correctness at large vocabularies. https://github.com/unslothai/unsloth/pull/20398
- **Early-stopping best-weight restore** (PR #20425) — large snapshots now staged to disk so the best eval step is actually restored on final save. https://github.com/unslothai/unsloth/pull/20425
- **Compressed export safety** (PR #20423) — temp 16-bit weights no longer overwrite existing destination weights. https://github.com/unslothai/unsloth/pull/20423
- **macOS reclaimable-space accounting** (PRs #20476, #20482) — Studio preflight now counts purgeable APFS space, preventing false download rejections. https://github.com/unslothai/unsloth/pull/20482

## 5. Stability & Regressions

Ranked by severity:

1. **llama-server crashes on AMD ROCm (Windows)** — v0.1.926-beta crashes with `0xC0000374`/`0xC0000409` after ~100 tokens on Radeon 890M (gfx1150) and Strix Halo 8060S (gfx1151). Fix PR #20451 skips futile flash-attn retries on heap corruption. https://github.com/unslothai/unsloth/issues/20432 | https://github.com/unslothai/unsloth/issues/20480 | https://github.com/unslothai/unsloth/pull/20451
2. **QLoRA illegal memory access on gfx1200 (RX 9060 XT, RDNA4)** — three fused kernels abort; plain PyTorch/PEFT has no SDPA kernel for this arch. https://github.com/unslothai/unsloth/issues/18403
3. **RX 7900 XTX (gfx1100) GPU reset during QLoRA in Studio** — AMDGPU VM fault + reset, reproducible after update. https://github.com/unslothai/unsloth/issues/11498
4. **MI300X / ROCm 7.14 stride assertion** in flash-attention backward — MATH fallback required. https://github.com/unslothai/unsloth/issues/17548
5. **Context compaction can lose entire conversation** on very long turns (web UI). https://github.com/unslothai/unsloth/issues/20305
6. **Strix Halo memory accounting** — `--fit on` over-allocates (~52 GiB planned, RAM pressure) and Windows UMA reservation causes VRAM underestimation. https://github.com/unslothai/unsloth/issues/18316 | https://github.com/unslothai/unsloth/issues/19768
7. **MTP draft-head mismatch with UD 3.1 GGUFs** — Qwen3.8-Flash-Next acceptance drops from ~74% to 56–66% at production temperature (issue closed, but no 3.1-matched heads confirmed yet). https://github.com/unslothai/unsloth/issues/17402
8. **Studio API correctness** — base64 images without `data:` prefix silently dropped on transformers/MLX (PR #20445); images in system messages now return 400 (PR #20444); back-to-back user turns with image+question crashed Gemma-3 (PR #20443). https://github.com/unslothai/unsloth/pull/20445

## 6. What This Means for Application Developers

- **Memory is now a first-class Studio primitive.** If you're building agents on top of Unsloth Studio, the new personal/project memory scopes are useful — but audit the hardcoded 2,000-entry cap in `chat_memory.py` before relying on it for production persistence.
- **AMD users should pin to a known-good build** or apply PR #20451 if on Windows + ROCm. The llama-server crash cluster affects the current beta.
- **Latency on long conversations is being actively fixed** via slot-resume caching (#20484/#20486) — track these if your app does multi-turn chat with large context windows.
- **Multi-GPU LoRA in Studio is still unsupported** (#5764); use the Python API with `device_map` for multi-card training today.
- **Model routing for agent roles** (planner/worker/verifier) is requested (#10777) but not landed — you'll need external orchestration for heterogeneous model assignment.
- **Backend portability is expanding** (Ascend, older XDNA NPUs, Strata), signaling Unsloth's push beyond CUDA-first — relevant if you're planning hardware diversity in your inference fleet.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*