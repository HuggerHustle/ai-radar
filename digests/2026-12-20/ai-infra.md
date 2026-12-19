# AI Infrastructure Digest 2026-12-20

> Generated: 2026-12-19 23:49 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Ecosystem
**Digest date: 2026-12-20**

---

## 1. Ecosystem Overview

Today's activity confirms the ecosystem has stratified into four distinct, slowly-interlocking layers: high-throughput serving engines (vLLM, SGLang), local/edge runtimes (llama.cpp, Ollama), a control-plane gateway (LiteLLM), and fine-tuning tooling (Unsloth). The center of gravity for engineering effort has shifted from "getting models to run" to **platform-specific kernel optimization** — NVFP4/MXFP4 quantization paths, AMD ROCm/RDNA4 and Ascend gfx targets, MoE expert-parallel communication, and speculative-decoding fusion — with new frontier models (Muse Glimmer 1.5, NemoChonk/Mistral 5, DeepSeek-V4.1, GLM-5.x, Qwen3.8-Flash-Next) driving day-zero support races. Simultaneously, a wave of **silent correctness regressions** (quantized KV cache, adaptive verification, prefix-cache invalidation, tool-call dropping) is the dominant risk theme, disproportionately affecting quantized, multimodal, and agentic workloads. No project shipped a major release today beyond patch/beta increments, suggesting teams are stabilizing ahead of a faster-moving Q1.

---

## 2. Activity Comparison

| Project | Issues highlighted (open/active) | PRs highlighted (open/merged) | Release status (24h) | Notable signal |
|---|---|---|---|---|
| **vLLM** | ~15+ active; 3 severe with **no fix PR** (#75787, #72991, #65938) | ~12 PRs (several merged, fixes open) | **None** (2 RFCs in feedback) | Heaviest correctness-regression load; 2 RFCs (Rust KV cache, frontend trust boundary) |
| **SGLang** | ~8 active; 3 high-severity (1 startup OOM, 1 ROCm accuracy, 1 crash) | ~15 PRs (RFCs + perf + hotfix #59773 merged CLOSED) | **None** | MoE/EP RFCs (#59592, #59591) + CI flaky-test churn (500 comments) |
| **llama.cpp** | ~12 active; **2 severe perf regressions** from #34202 | ~12 PRs/builds | **b13517–b13526** (10 builds) | Fastest ship cadence; Vulkan MoE kernels + CUDA MMQ re-quant |
| **Ollama** | ~10 active; 2 severe (ROCm segfault, MLX memory leak) | ~8 PRs | **v0.40.25** | MLX runner maturing; VRAM/prefix-cache regressions |
| **LiteLLM** | ~15 active; **2 P1** (tool dropping, guardrail bypass) | ~6 PRs (#59998–#60005 MCP refactor) | **v1.114.2** | Supply-chain (cosign) + MCP auth harden; upgrade regression #59922 |
| **Unsloth** | ~12 active; heavy **cache-invalidation** cluster | ~8 PRs | **v0.1.939-beta** | Runtime-bundle churn → 2–3.5× throughput regressions |

**Takeaway:** llama.cpp has the highest release velocity; vLLM and LiteLLM carry the highest *severity* open-bug load; SGLang is the most design-intensive (RFC-heavy); Ollama and Unsloth are release-active but regression-heavy.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth | Leader |
|---|---|---|---|---|---|---|
| **Mistral 5 NemoChonk (95B-A7B)** | ROCm request only (#75802); NVIDIA path present | — | Recurrent rollback (b13518) | **MLX quantized import** (#20649) | **Day-zero (Nano)** v0.1.939 | **Unsloth / Ollama** (local); vLLM partial |
| **Muse Glimmer 1.5 (30B vision, 1M ctx)** | — | — | — | — | **Day-zero** v0.1.939 | **Unsloth** |
| **DeepSeek-V4.1 / DSpark** | MI300X first-token (#75800), Ampere indexer (#75124) | Ascend DSpark MC2 (#59776), preprocess cache (#58559) | — | — | — | **vLLM + SGLang** (parallel) |
| **Qwen3.8-Flash-Next** | MI355X tracker (#59575) | — | — | — | — | **vLLM** (AMD path) |
| **Qwen4-35B-A3B** | — | — | Tensor-split regression (#34598) | — | AMD/GPU hangs | llama.cpp/Unsloth (troubled) |
| **GLM-5.x / DeepSeek-V3.2 sparse attn** | TRITON_MLA_SPARSE (#68633) | — | — | — | — | **vLLM** |
| **OpenVLA / multimodal normalization** | ~40 archs (#72871, #75899) | Diffusion (Wan/FLUX.2/MAGI-2) | — | — | Vision (Glimmer) | **vLLM** (breadth) |
| **MiniMax-H3 (Ascend)** | — | Ascend 950 arch35 (#56699) | — | — | — | **SGLang** |

**Verdict:** The race has split by platform. **Unsloth leads day-zero frontier model support** (Muse Glimmer, NemoChonk) because it targets local fine-tuning/serving; **vLLM leads server-side breadth and hardware-specific paths** (AMD MI355X, sparse attention, multimodal normalization); **SGLang leads Ascend/NPU and diffusion pipelines**; **Ollama leads Apple Silicon (MLX) integration**. No single project "wins" — support is increasingly **platform- and modality-specific**, which raises integration cost for multi-backend operators.

---

## 4. Performance Frontier

Optimization effort is concentrated in five zones, with a clear split between server engines and local runtimes:

| Zone | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **KV cache** | Rust-manager RFC; offloading connector (buggy); FP8 KV (e5m2 unsafe) | Hybrid-SWA double-budget OOM; Mooncake relayout | — | MLX prefix-cache leak; prefill-cache reuse | Prefix-cache invalidation cluster |
| **Quantization** | MXFP4 W4A16 fused MoE; FP8 GEMM tuning (RDNA4 1.61×); NVFP4 correctness | FP8 blockscale (aiter accuracy closure) | Q2_K→Q8_0 MMQ re-quant; E8G2 2-bit; MXFP8 CPU | — | INT8 attention for DiTs; FP4 sizing PR |
| **Kernels** | FlashInfer top-k; TRITON_MLA_SPARSE; SM80 DiffKV (3.0×) | FlexAttention fusion (MAGI-2); DFlash verify graph | Vulkan fused MoE; CUDA FA head-grouping; GELU fix | MLX speculative drafting | Triton fallback paths |
| **Distributed / EP** | — | **SymmEP NVLink A2A; declarative MoE planner; EPLB HCCL** | RPC parallel hashing (20–60% load) | — | — |
| **Batching** | — | Expert-aware decode batching (#55997) | Vulkan command-buffer reuse | — | — |

**Key numbers:** vLLM RDNA4 FP8 GEMM **1.61×**; SM80 long-context prefill **3.0×** (DiffKV); llama.cpp GELU fix **+10–13% FFN on CPU**; SGLang diffusion caches (FLUX.2 Klein, MAGI-2) target step-count reduction. **SGLang is the clear leader in distributed/MoE communication innovation**; **vLLM leads in quantization + hardware-specific kernel tuning**; **llama.cpp leads in CPU/Vulkan/edge efficiency**. Notably, most *negative* performance signals today are in caching (Unsloth/Ollama) and shared-buffer changes (llama.cpp #34202) — **cache and buffer management is the current weak point across the ecosystem.**

---

## 5. Layer Positioning

| Layer | Projects | Core value | Today's posture |
|---|---|---|---|
| **High-throughput serving engine (datacenter)** | **vLLM, SGLang** | Scale-out inference, quantized frontier models, distributed/MoE | Competing on hardware-specific kernels and EP communication; richest model breadth but heaviest correctness surface |
| **Local / edge runtime** | **llama.cpp, Ollama** | Single-node, consumer/Apple/AMD CPU-Vulkan-Metal, developer ergonomics | llama.cpp = raw performance + hardware coverage; Ollama = packaged UX + MLX + model registry; both regression-prone at frontier |
| **Control-plane gateway** | **LiteLLM** | Multi-provider routing, cost, keys, guardrails, MCP/A2A agent auth | Moving from "proxy" to "agent gateway" with auditable MCP permissions and supply-chain hardening (cosign) |
| **Training / fine-tuning** | **Unsloth** | Efficient fine-tuning (LoRA/DPO) + local run + day-zero model import | Broadest day-zero *model* coverage, but tightly coupled to upstream runtime bundles → inherits llama.cpp regressions |

**Strategic read:** the stack is converging toward **gateway (LiteLLM) → serving engine (vLLM/SGLang) → local runtime (llama.cpp/Ollama)** as three separable deployment tiers, with Unsloth straddling training→local-serving. Buyers should treat version pinning as a **cross-layer discipline**, not a per-project choice: a LiteLLM upgrade, an Unsloth point release, and a llama.cpp bundle bump can each independently degrade throughput or correctness in production.

---

## 6. Trend Signals

1. **Quantization is now platform-specialized, and its correctness bugs are silent.** NVFP4/FP8-e5m2/MXFP4 paths produce wrong outputs (vLLM #75787, #71013, #72991) or accuracy loss without errors. *Developers: prefer `fp8_e4m3` as safe default; validate quantized models against bf16 baselines after every engine bump; disable `enable_adaptive_verification` + MTP + DFlash.*

2. **Prefix/KV caching is the single biggest hidden cost multiplier.** Unsloth's cache-invalidation cluster (99.9%→4.3% prefix match; `{{$time}}` full reprocess), Ollama's MLX leak (0.6 GiB/prompt), and vLLM's stalled OffloadingConnector all point the same way. *Developers: keep system prompts static and timestamp-free; monitor cached-token ratios; restart long-lived local runtimes periodically.*

3. **MoE expert-parallelism is the new frontier bottleneck.** SGLang's SymmEP + declarative planner + EPLB, alongside vLLM's MXFP4 fused MoE, show the industry attacking EP communication and placement. *Watch for production-feedback RFCs — this is where intra-node MoE scaling limits will be resolved.*

4. **Agent reliability is the binding constraint on adoption.** Tool-call dropping (LiteLLM #48145 P1), malformed tool-call output (Ollama parser PRs), grammar edge cases (llama.cpp #35022, #34132), and guardrail bypass (LiteLLM #49909) are *the* production failure modes for agent apps. *Developers: harden client-side tool-call validation; explicitly test schema+function-calling combos; audit guardrail coverage for Responses-API traffic.*

5. **Hardware diversification is real and vendor-specific.** AMD (ROCm/RDNA4/gfx1201/gfx942/MI355X), Ascend NPU, Apple MLX/Metal, Intel Arc, and Vulkan each carry distinct support gaps and regressions. *Decision-makers: treat target-hardware validation as a release gate; "supported" means "validated on your exact accelerator + driver + backend" — today's digests prove this repeatedly (Phi-3 on MI300X, Qwen4 on R9700, Inkling2 on Metal, Windows-CUDA detection).*

6. **Supply-chain and gateway security are maturing.** LiteLLM's cosign-verifiable builds and Z3-verified MCP access rules, plus pending `OLLAMA_READ_ONLY`, signal the gateway layer is being hardened for regulated/agentic deployments. *Watch MCP authorization models as agent tool-grant audits become a compliance requirement.*

7. **Speculative decoding is high-value but fragile on quantized targets.** llama.cpp #25618 (greedy divergence), vLLM adaptive-verification corruption (#72991), and MTP tensor-parallel slowdown (#34943) all show spec-decode performance gains don't yet survive quantization + distributed setups reliably. *Developers: gate spec-decode per workload; use bf16 targets or disable draft-MTP for deterministic apps.*

**Bottom line for infrastructure decision-makers:** pin every layer independently, validate on your exact hardware, prioritize correctness testing on quantized/agentic paths over raw throughput benchmarks, and track the SGLang MoE/EP RFCs and LiteLLM MCP-auth work as the two design streams most likely to reshape production architecture in the coming quarter.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-20

## 1. Today's Highlights
No releases landed in the past 24 hours, but issue/PR activity is heavy across three fronts: AMD ROCm/RDNA4 optimization (Qwen3.8-Flash-Next on MI355X, DSv4.1 first-token latency on MI300X, FP8 GEMM tuning on RDNA4), multimodal device-side normalization rollout (`mm_device_do_normalize` tracker driving ~40 architectures), and a cluster of correctness/regression reports around NVFP4 quantization, FP8 KV cache, and speculative decode. The highest-comment item remains the ROCm Qwen3.8-Flash-Next MI355X performance tracker (41 comments), while a newly filed FP8 LoRA kernel bug (#75787) and an SM120 GEMM test failure (#75486) both have fix PRs already open.

## 2. Releases & Breaking Changes
None in the last 24h. Note for forward planning: [RFC #72875](https://github.com/vllm-project/vllm/issues/72875) proposes replacing the Python KV cache manager with Rust, and [RFC #74656](https://github.com/vllm-project/vllm/issues/74656) proposes separating client requests from trusted service operations in the frontend — both are in feedback periods, no API breakage yet.

## 3. New Model & Hardware Support
- **OpenVLA multimodal normalization** — PR [#75899](https://github.com/vllm-project/vllm/pull/75899) moves DINOv2/SigLIP image normalization from CPU to device, enabling the smaller raw-RGB `mm_device_do_normalize` path.
- **Mistral 5 NemoChonk Nano on ROCm** — feature request [#75802](https://github.com/vllm-project/vllm/issues/75802) asks for gfx942 (MI300X/MI325X) support for the 95B-A7B MXFP4 model; NVIDIA path already present from #75326.
- **`mm_device_do_normalize` rollout** — tracker [#72871](https://github.com/vllm-project/vllm/issues/72871) covers ~40 vision architectures; per-model PRs are landing incrementally.
- **Phi4Flash V1 port** — still open, good-first-issue [#23957](https://github.com/vllm-project/vllm/issues/23957); V0 support is being dropped soon.
- **TRITON_MLA_SPARSE backend** — PR [#68633](https://github.com/vllm-project/vllm/pull/68633) adds SM80+ DeepSeek Sparse Attention support for GLM-5.x / DeepSeek-V3.2 class models.

## 4. Performance & Optimization
- **AMD MI355X / gfx950** — tracker [#59575](https://github.com/vllm-project/vllm/issues/59575) (41 comments) coordinates Qwen3.8-Flash-Next MXFP4 MoE, GatedDeltaNet and sparse-attention kernel work for `amd/Qwen3.8-Flash-Next-Quark-MXFP4`.
- **RDNA4 FP8 GEMM** — PR [#75896](https://github.com/vllm-project/vllm/pull/75896) sets `num_stages=1` for the default block-128 W8A8 kernel on gfx1200/gfx1201 for N,K ≤ 8192, up to **1.61×**.
- **DSv4.1 on MI300X** — PR [#75800](https://github.com/vllm-project/vllm/pull/75800) targets faster first-token latency on gfx942 (marked draft pending validation).
- **SM80 long-context prefill** — issue [#61095](https://github.com/vllm-project/vllm/issues/61095) reports **3.0×** on 200K-context chunks with DiffKV tiling (BLOCK_M=128, KV tile 64).
- **DeepSeek-V4.1 Ampere MXFP4 indexer** — issue [#75124](https://github.com/vllm-project/vllm/issues/75124) proposes skipping keys masked by consumer indexers during ragged prefill.
- **MXFP4 W4A16 MoE** — PR [#75880](https://github.com/vllm-project/vllm/pull/75880) fuses on-the-fly MXFP4 GEMM/GEMV, eliminating BF16 expert weight materialization in HBM.
- **FlashInfer top-k sampling** — PR [#75385](https://github.com/vllm-project/vllm/pull/75385) passes `top_k_max` to enable the faster top-k-first path (requires flashinfer ≥0.7.7).

## 5. Stability & Regressions
Ranked by severity:

1. **FP8 LoRA kernel pointer bug** — [#75787](https://github.com/vllm-project/vllm/issues/75787). Multi-slice FP8 LoRA kernels hardcode `float8e4nv` casts, corrupting `float8_e5m2` and breaking non-quantized shrink on H100/SM90. **No fix PR yet.**
2. **Adaptive verification corrupts output** — [#72991](https://github.com/vllm-project/vllm/issues/72991). `enable_adaptive_verification` with MTP + DFlash on GLM-5.3 NVFP4 (GB200, v0.34.0) causes duplicated/dropped/stray tokens and ~2 pt accuracy loss. **No fix PR yet.**
3. **OffloadingConnector permanent stall** — [#65938](https://github.com/vllm-project/vllm/issues/65938). Async KV loads complete but never release GPU pool; engine halts (`running`=0, GPU KV ~90%). Affects 0.31–0.33 with spec decode. **No fix PR yet.**
4. **SM120 low-latency GEMM test failure** — [#75486](https://github.com/vllm-project/vllm/issues/75486). 8/16 cases fail on RTX PRO 6000 Blackwell due to a row-count-dependent `torch.mm` reference. **Fix PR [#75723](https://github.com/vllm-project/vllm/pull/75723) open.**
5. **FP8 e5m2 KV cache + FlashInfer XQA** — PR [#71013](https://github.com/vllm-project/vllm/pull/71013) fixes wrong outputs/illegal memory access on SM90/SM12x by falling back to native decode.
6. **Inkling2 SM120 throughput regression** — [#75377](https://github.com/vllm-project/vllm/issues/75377). c32 DSpark throughput down **~36–40%** between 0.34.1rc1 and 0.36.0rc1 despite a +128% KV capacity win. **No fix PR yet.**
7. **Top-logprobs ordering bug** — [#72314](https://github.com/vllm-project/vllm/issues/72314). `top_logprobs` lists the sampled token instead of the true k-th most likely when sampling falls outside top-k. **No fix PR yet.**
8. **Intel Arc Pro B70 checkpoint-load hang** — [#61300](https://github.com/vllm-project/vllm/issues/61300). Xe BCS faults before readiness on v0.31.0 XPU image. **No fix PR yet.**
9. **RDNA4 HIP graph corruption** — PR [#74903](https://github.com/vllm-project/vllm/pull/74903) disables CustomAllreduce graph-buffer IPC registration on gfx1200/gfx1201 to prevent silent corruption.

Other closed/resolved today: [#50587](https://github.com/vllm-project/vllm/issues/50587) (Kimi K3 perf tracker progress), [#49122](https://github.com/vllm-project/vllm/issues/49122) (AriaForConditionalGeneration TP>1), [#68003](https://github.com/vllm-project/vllm/issues/68003) (Mistral emoji tokenization).

## 6. What This Means for Application Developers
- **Frontier quantized models are getting platform-specific paths.** If you serve NVFP4/MXFP4 models (GLM-5.3, Qwen3.8-Flash-Next, DeepSeek-V4.1) on Blackwell or MI355X, expect kernel-level fixes and tune-up PRs landing weekly — pin your vLLM version and retest after each bump.
- **Avoid `enable_adaptive_verification` + MTP + DFlash in production** until [#72991](https://github.com/vllm-project/vllm/issues/72991) is fixed; the accuracy loss is silent.
- **OffloadingConnector users** should not rely on it under high concurrency with small GPU KV pools until [#65938](https://github.com/vllm-project/vllm/issues/65938) is resolved — a permanently stalled engine is hard to detect from outside.
- **FP8 KV cache (`fp8_e5m2`) on SM90/SM12x** should be avoided unless you pick up [#71013](https://github.com/vllm-project/vllm/pull/71013); `fp8_e4m3` remains the safe default.
- **AMD users on RDNA4** should watch [#74903](https://github.com/vllm-project/vllm/pull/74903) — graph capture with CustomAllreduce is currently unsafe.
- **Multimodal pipelines** will get cheaper CPU-side memory traffic as `mm_device_do_normalize` spreads; per-model PRs like [#75899](https://github.com/vllm-project/vllm/pull/75899) (OpenVLA) are the pattern to track.
- **Streaming clients using `top_logprobs`** may see a mis-ordered list for positions where the sampler picks outside the top-k — file reports against [#72314](https://github.com/vllm-project/vllm/issues/72314) if you depend on rank fidelity.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-20

## 1. Today's Highlights
No new releases landed in the last 24h; activity is dominated by CI hygiene, RFCs for MoE/EP communication, and multi-backend (Ascend/ROCm) performance work. A clear theme this cycle is **MoE expert-parallelism and communication-path innovation**, with two new RFCs (SymmEP NVLink symmetric-memory all-to-all, and a declarative MoE execution/capacity planner) opened on 2026-12-19. Meanwhile, CI stability remains an active concern: the flaky-test tracker [#42752](https://github.com/sgl-project/sglang/issues/42752) has accumulated **500 comments**, and the main CI tracker reports 5 flaky / 0 broken tests as of today.

## 2. Releases & Breaking Changes
None. No releases published in the last 24h. Note that `--strip-thinking-cache` KV double-free (#41617) and the tools+JSON-schema format combination issue (#47167) were both closed as inactive — verify whether your version already contains the upstream fixes before upgrading.

## 3. New Model & Hardware Support
- **[Feat] diffusion: Load original Wan-layout weights into the Qwen-Image VAE** — [#59347](https://github.com/sgl-project/sglang/pull/59347) — Accepts single-file Qwen-Image VAE checkpoints (ComfyUI / Comfy-Tatami layouts) by remapping `encoder.downsamples.*` / `decoder.upsamples.*` keys.
- **New diffusion model support** — [#27214](https://github.com/sgl-project/sglang/issues/27214) — `omni-dreams` (NVIDIA) still open; `ideogram4` and JoyEcho already checked off.
- **[AMD] RDNA3/RDNA4 (gfx1100/gfx1201) upstreaming plan** — [#46900](https://github.com/sgl-project/sglang/issues/46900) — ongoing CI/upstream effort for consumer Radeon.
- **[Ascend] MiniMax-H3 on 950 (arch35)** — [#56699](https://github.com/sgl-project/sglang/pull/56699) — Adds arch35 runtime + MXFP8 optimizations for DiT/VideoVAE/AudioVAE, with TileLang ops migrated to `sgl-kernel-npu`.

## 4. Performance & Optimization
- **MoE EP all-to-all RFCs (largest structural impact)**:
  - **SymmEP** — [#59592](https://github.com/sgl-project/sglang/issues/59592) — Zero-dependency native NVLink P2P/NVLS symmetric-memory MoE expert-parallel all-to-all targeting intra-node Hopper/Blackwell clusters.
  - **Declarative MoE Execution Planner** — [#59591](https://github.com/sgl-project/sglang/issues/59591) — A weight-layout & capacity budget planner in `sglang.srt.layers.moe.planner`.
  - **Expert-Aware Decode Batching for Paged-Experts** — [#55997](https://github.com/sgl-project/sglang/issues/55997) — Hardware-agnostic scheduler optimization (CUDA / Ascend NPU / XPU) addressing expert-cache contention under concurrency.
- **Speculative decoding**:
  - **DFlash greedy verify graph** — [#57673](https://github.com/sgl-project/sglang/pull/57673) + [#59772](https://github.com/sgl-project/sglang/pull/59772) — Folds target argmax + acceptance into the target verify graph; follow-up optionally commits ReplaySSM-KDA state (another launch saved on eligible steps).
  - **Ascend DSpark MC2 padding bound** — [#59776](https://github.com/sgl-project/sglang/pull/59776) — Trims per-request padding rows in DeepSeek V4.1 draft batching.
- **Diffusion**:
  - **FLUX.2 Klein KV cache across steps** — [#47953](https://github.com/sgl-project/sglang/pull/47953) — Precomputes reference K/V once; noted on 1×B200 with two-reference setup.
  - **MAGI-2 Refiner on Hopper** — [#56061](https://github.com/sgl-project/sglang/pull/56061) — Fuses BF16 SwiGLU7, residual RMSNorm, partial rotary; FlexAttention skips padding-only tiles.
- **Scheduler GC**: **Freeze GC heap every N batches** — [#51988](https://github.com/sgl-project/sglang/pull/51988) — Default-off option addressing gen-2 collection stalls on busy PD prefill schedulers (`--gc-freeze-on-idle-secs` only fires when idle).
- **Disaggregation / KV transfer**: **Mooncake fan-out relayout for sharded MLA prefill** — [#59702](https://github.com/sgl-project/sglang/pull/59702) — Supports DCP2→DCP4 mismatch; follow-up to merged NIXL NumPy copy-range optimization (#59704).
- **EPLB on Ascend**: **Async expert migration via HCCL** — [#50784](https://github.com/sgl-project/sglang/pull/50784) — Opt-in, keeps inference on current placement while staging next layer.
- **DeepSeek-V4.1 multimodal preprocess cache** — [#58559](https://github.com/sgl-project/sglang/pull/58559) — Repeated screenshots from computer-use agents served from a 4.7 MiB/request uint8 cache.

## 5. Stability & Regressions (ranked by severity)
1. **Hybrid-SWA KV pool double-budget OOM** — [#59670](https://github.com/sgl-project/sglang/issues/59670) — `gpt-oss-20b --tp-size 4 --dcp-size 2` OOMs at startup because the KV pool is sized without `--dcp-size` (pools take 2× budget). Traced to `7ee124b5`. No fix PR listed.
2. **ROCm/aiter correctness regression** — [#59561](https://github.com/sgl-project/sglang/issues/59561) — Phi-3-mini-4k returns incoherent text on MI300X with the `aiter` attention backend; `triton` is fine. Reproduced on v1.0.1.
3. **Default attention backend crash on small head_dim** — [#59541](https://github.com/sgl-project/sglang/issues/59541) — `BAAI/bge-small-en-v1.5` (`head_dim=32`) auto-selects `flashinfer`, crashing on first `encode()` with `FlashInfer Internal Error` + `SIGQUIT`. Workaround: set `--attention-backend triton`.
4. **Multi-node DP attention port check** — [#59263](https://github.com/sgl-project/sglang/issues/59263) — Startup fails when internal metrics port `P+4` is occupied even though metrics are disabled.
5. **Ascend MoE oversized prefill rejection** — [#59774](https://github.com/sgl-project/sglang/pull/59774) — Fix PR open: chunks oversized DeepSeek V4.1 fused prefill across EP ranks.
6. **CI flakiness (ongoing)** — [#42752](https://github.com/sgl-project/sglang/issues/42752) (500 comments) + [#17050](https://github.com/sgl-project/sglang/issues/17050) — Today: 0 broken, 5 flaky, 992 recently fixed. Newly landed test `test_step_span_seq_lens.py` (#59761) lacked a `__main__` entry and **broke all CI suites on main**; hotfix [#59773](https://github.com/sgl-project/sglang/pull/59773) merged as CLOSED.
7. **Closed (inactive) correctness bugs worth auditing**: `--strip-thinking-cache` + retraction KV double-free [#41617](https://github.com/sgl-project/sglang/issues/41617); MoRI small `SGLANG_MORI_NUM_MAX_DISPATCH_TOKENS_PER_RANK` silent corruption (gsm8k=0) [#27194](https://github.com/sgl-project/sglang/issues/27194); Tools+JSON-schema 400s / silent dropped tool calls [#47167](https://github.com/sgl-project/sglang/issues/47167).

## 6. What This Means for Application Developers
- **Structured output + tools**: silent tool-call drops and Kimi-K3 400s when combining tools with JSON schema (#47167) were closed as inactive — if you rely on `--output-schema` with function calling (e.g., Codex-style agents), pin a known-good build and validate tool-call fidelity in your test suite.
- **Small embedding models (bge, head_dim=32)**: default backend auto-selection is fragile on this shape (#59541). Explicitly set `--attention-backend triton` until the selector is patched — expect this to bite RAG pipelines on cold deploys.
- **ROCm MI300X users**: prefer `triton` over `aiter` for Phi-3-class workloads until #59561 is resolved; aiter's FP8 blockscale GEMM also had a recent accuracy closure (#43526).
- **gpt-oss-20b + DCP**: if you use `--dcp-size` with hybrid-SWA models, watch for startup OOM (#59670) — reduce pool sizing or wait for the fix.
- **Long-session agents (computer-use / RAG)**: DeepSeek-V4.1 multimodal preprocess cache (#58559) and the FLUX.2/MAGI-2 diffusion optimizations directly reduce repeated decode/attention cost for repeated images and multi-reference video generation.
- **MoE deployments on NVLink/PCIe**: the SymmEP and declarative planner RFCs (#59592, #59591) are worth tracking early — they target the exact communication/placement bottlenecks that limit intra-node EP scaling today, and feedback from production MoE operators would land while the design is still fluid.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-20

## 1. Today's Highlights

A heavy backend-optimization day: Vulkan landed fused MoE expert kernels, command-buffer reuse, and bfloat16 activation support, while CUDA pushed further on MMQ re-quantization (Q2_K → Q8_0) and flash-attention head grouping for Turing+. The most consequential regression chatter centers on PR #34202, now linked to a ~42% ROCm token-generation slowdown and a tensor-parallel MTP degradation (issues #35137, #34943), so anyone on recent master should pin or set `LLAMA_SHARE_COMPUTE_BUFFERS=0`.

## 2. Releases & Breaking Changes

No breaking API/config changes today. Builds b13517–b13526 landed. Notable minor change:

- **server: drop `u8path()`** ([b13517](https://github.com/ggml-org/llama.cpp)) — Windows path handling now relies on the UTF-8 app manifest; no user-facing impact expected.

## 3. New Model & Hardware Support

- **Vulkan bfloat16 support** — `MUL_MAT`/`MUL_MAT_ID` with bf16 activations/dst, bf16 `SET_ROWS`, scaled matmul ([b13523](https://github.com/ggml-org/llama.cpp)).
- **Vulkan fused MoE expert kernels** — gate+up and down+expert-sum for MoE decode across q4_K/q5_K/q6_K block layouts ([b13522](https://github.com/ggml-org/llama.cpp), [PR #33745](https://github.com/ggml-org/llama.cpp/pull/33745)).
- **NemoChonk recurrent rollback** enabled for recurrent models ([b13518](https://github.com/ggml-org/llama.cpp)).
- **E8G2 2.0625 bpw 8D vector quantization** proposed — CPU (NEON SDOT/AVX2) + gguf-py ([PR #35267](https://github.com/ggml-org/llama.cpp/pull/35267)).
- **MXFP8 CPU support** in progress, with Blackwell CUDA kernels to follow ([PR #26157](https://github.com/ggml-org/llama.cpp/pull/26157)).
- **OpenCL backend** active: Adreno flash attention, decode GEMV tuning, speculative-decoding verify path ([PR #35166](https://github.com/ggml-org/llama.cpp/pull/35166), [#35161](https://github.com/ggml-org/llama.cpp/pull/35161), [#34784](https://github.com/ggml-org/llama.cpp/pull/34784)).

## 4. Performance & Optimization

- **CUDA Q2_K → Q8_0 MMQ re-quant on load** ([b13524](https://github.com/ggml-org/llama.cpp), [PR #35243](https://github.com/ggml-org/llama.cpp/pull/35243) for IQ2_XS) — more efficient dot products; KLD vs FP16 rises from 0.576342 to ~0.58 (measurable but small quality cost).
- **CUDA FA mma kernel** groups Q heads for indexed bias on Turing and newer ([b13526](https://github.com/ggml-org/llama.cpp)).
- **Vulkan command-buffer reuse** — second `graph_compute` of a repeated graph is captured and replayed ([b13521](https://github.com/ggml-org/llama.cpp), [PR #34011](https://github.com/ggml-org/llama.cpp/pull/34011)).
- **Vulkan FA tuning for Intel B70** on Linux ANV ([PR #35083](https://github.com/ggml-org/llama.cpp/pull/35083)); drop of large coopmat2 tile with f32 accumulators to avoid RTX 5090 device loss ([PR #35147](https://github.com/ggml-org/llama.cpp/pull/35147)).
- **CPU GATED_DELTA_NET** fused 4-row / 8-token L1D-tiled SIMD path ([PR #35262](https://github.com/ggml-org/llama.cpp/pull/35262)).
- **RPC parallel cached-tensor hashing** — 20–60% lower RPC model-load time via `GGML_RPC_LOAD_THREADS` ([PR #26291](https://github.com/ggml-org/llama.cpp/pull/26291), closed).
- **GELU fix** avoids `erfcf` in the cancelling tail, which otherwise cost 10–13% FFN slowdown on CPU ([b13525](https://github.com/ggml-org/llama.cpp)).

## 5. Stability & Regressions

Ranked by severity:

1. **ROCm ~42% token-generation regression** from PR #34202, first bad at b13338 ([#35137](https://github.com/ggml-org/llama.cpp/issues/35137)) — no fix PR referenced yet.
2. **MTP + `--split-mode tensor` ~2x slowdown, ~50% GPU util** since #34202; workaround `LLAMA_SHARE_COMPUTE_BUFFERS=0` restores most performance ([#34943](https://github.com/ggml-org/llama.cpp/issues/34943), closed but root cause shared).
3. **Qwen4-35B-A3B tensor-split drops to ~10 t/s** after #34164 (depthwise conv forced to CPU) ([#34598](https://github.com/ggml-org/llama.cpp/issues/34598)).
4. **CUDA illegal memory access** with draft-mtp depth ≥ 2 on Qwen4-35B-A3B ([#33673](https://github.com/ggml-org/llama.cpp/issues/33673)) — 18 comments, unresolved.
5. **Flash-attention correctness**: Vulkan coopmat1 f16 ULP change on masked negative V ([#34760](https://github.com/ggml-org/llama.cpp/issues/34760)); Mistral 5 Nano FA multi-tilt bug on ROCm past ubatch 64 ([#35129](https://github.com/ggml-org/llama.cpp/issues/35129)).
6. **Speculative decoding divergence** on quantized targets with draft-mtp/dspark under greedy sampling ([#25618](https://github.com/ggml-org/llama.cpp/issues/25618)).
7. **SYCL oneDNN BF16 GEMM non-determinism** — self-KLD 0.008 between identical runs ([#33941](https://github.com/ggml-org/llama.cpp/issues/33941)).
8. **CUDA compile failures** since b13379 ([#34981](https://github.com/ggml-org/llama.cpp/issues/34981)) and AMX/`__builtin_ia32_sttilecfg` ([#35091](https://github.com/ggml-org/llama.cpp/issues/35091)); **Windows CUDA 12.4 b13435 fails GPU detection** ([#35056](https://github.com/ggml-org/llama.cpp/issues/35056)).
9. **Metal shared buffers on eGPU** (~20x slowdown on RX 6800) ([#35199](https://github.com/ggml-org/llama.cpp/issues/35199)).
10. **Tool-call grammar bugs**: Gemma 4 drops out-of-order args ([#35022](https://github.com/ggml-org/llama.cpp/issues/35022)); autoparser ignores `parallel_tool_calls=false` ([#34132](https://github.com/ggml-org/llama.cpp/issues/34132)).

## 6. What This Means for Application Developers

- **Avoid bleeding-edge master on ROCm or tensor-parallel MTP workloads** until #34202's fallout is resolved. If you must, set `LLAMA_SHARE_COMPUTE_BUFFERS=0` to reclaim most throughput.
- **Vulkan MoE decode is now viable for production** with fused expert kernels and command-buffer reuse — worth re-benchmarking Qwen4-class MoE models on RDNA/Intel/Adreno.
- **CUDA Q2_K/IQ2_XS MMQ re-quant** improves speed on memory-bound quantized deployments at a slight KLD cost; re-validate quality if you serve 2-bit targets.
- **Speculative decoding on quantized targets remains unreliable** for greedy workloads (#25618) — either use bf16 targets or disable draft-mtp/dspark for deterministic apps.
- **Tool-calling grammars still have edge cases** with parallel calls and argument ordering; harden your client-side validation rather than trusting the parser.
- **Windows Windows-CUDA prebuilt users**: b13435 fails device enumeration — pin b13041 or build from source until resolved.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-20

## 1. Today's Highlights
Release v0.40.25 landed with MLX runner work, including speculative-style drafting behind lone verification and a new quantized NemoChonk (Mistral 5) import path — signaling continued investment in the Apple Silicon inference stack. Meanwhile, stability remains a mixed bag: multiple open regressions (cold-load slowdowns on DGX Spark, Radeon 890M segfaults, and MLX prefix-cache memory growth) are drawing attention, while several safety and correctness PRs (read-only mode, GGUF v1 parsing, Llama 3 metadata rewriting) opened today.

## 2. Releases & Breaking Changes
- **v0.40.25** — [Release](https://github.com/ollama/ollama/releases)
  - `mlxrunner`: drafts the next block behind a lone verification ([#20590](https://github.com/ollama/ollama/pull/20590))
  - `mlxrunner`: adds NemoChonk (Mistral 5) with quantized trunk import ([#20649](https://github.com/ollama/ollama/pull/20649))
  - `cmd`: skips opening a browser (truncated changelog)
- No explicit API/config breaking changes announced. Notably, `OLLAMA_READ_ONLY` ([#20692](https://github.com/ollama/ollama/pull/20692)) and `OLLAMA_NO_THINK` ([#17739](https://github.com/ollama/ollama/pull/17739)) are open opt-in env flags, not yet merged — treat as prospective, not stable.

## 3. New Model & Hardware Support
- **NemoChonk (Mistral 5) via MLX** with quantized trunk import — [PR #20649](https://github.com/ollama/ollama/pull/20649)
- **GGUF v1 parsing fix** — 32-bit string/array lengths and tensor dimensions now read correctly, unblocking legacy v1 files — [PR #20689](https://github.com/ollama/ollama/pull/20689)
- **Llama 3 metadata rewrite correctness** on `create` (EOS/EOT + `tokenizer.ggml.pre`) — [PR #20690](https://github.com/ollama/ollama/pull/20690)
- **AMD APU memory budgeting** question remains open (Radeon 890M shared memory) — [Issue #20435](https://github.com/ollama/ollama/issues/20435)
- **Radeon 890M (gfx1150, ROCm)** — `gemma4:31b` segfaults during generation, text-only prompts — [Issue #20691](https://github.com/ollama/ollama/issues/20691)

## 4. Performance & Optimization
- **MLX speculative drafting** behind lone verification — [PR #20590](https://github.com/ollama/ollama/pull/20590)
- **Prefix reuse across llama-server reloads (Linux, experimental)** — `OLLAMA_PREFILL_CACHE=1` avoids reprocessing agent system prompts/tool defs after model switch or keep-alive expiry — [PR #17953](https://github.com/ollama/ollama/pull/17953)
- **CPU-only runners no longer evicted under discrete GPU VRAM pressure** — [PR #20313](https://github.com/ollama/ollama/pull/20313)
- **Cold-load regression**: `qwen3.5:122b-a10b` (81.4 GB GGUF) on DGX Spark went from ~20–29 s (0.40.19) to ~50–51 s (0.40.21) — [Issue #20219](https://github.com/ollama/ollama/issues/20219)
- **MLX prefix-cache leak**: ~0.6 GiB growth per distinct prompt on `qwen3.8-flash-next:125b-mlx`, snapshots paged out but never evicted — [Issue #19891](https://github.com/ollama/ollama/issues/19891)
- **CI cache warming** on pushes to main to reduce test latency — [PR #20591](https://github.com/ollama/ollama/pull/20591)

## 5. Stability & Regressions
Ranked by severity:

1. **`gemma4:31b` segfault (SIG 139) on Radeon 890M / ROCm** — intermittent but reproducible on plain-text prompts; no fix PR yet — [Issue #20691](https://github.com/ollama/ollama/issues/20691)
2. **MLX prefix-cache memory growth (~0.6 GiB/prompt)** on macOS with `qwen3.8-flash-next` — no fix PR yet — [Issue #19891](https://github.com/ollama/ollama/issues/19891)
3. **Cold-load ~2x slower (0.40.19 → 0.40.21)** on DGX Spark, direct-IO loader — [Issue #20219](https://github.com/ollama/ollama/issues/20219)
4. **`qwen3.8:27b-mlx` broken on 24 GB Macs** (M5 Pro, M2 Air) after model update — [Issue #20669](https://github.com/ollama/ollama/issues/20669)
5. **`llama-server` startup timeout regression** (VM + virtio-gpu), 0.32.10 breaks vs 0.32.9 — [Issue #18123](https://github.com/ollama/ollama/issues/18123) *(closed)*
6. **Windows autostart unquoted path (CWE-428)** — "How do you want to open this file?" at login when profile path has spaces; fix PR adds `RunOnceId` to uninstaller — [Issue #20671](https://github.com/ollama/ollama/issues/20671) · [PR #20696](https://github.com/ollama/ollama/pull/20696)
7. **Compaction retains summary without matching call** (Codex Desktop + DeepSeek via Ollama) — [Issue #19623](https://github.com/ollama/ollama/issues/19623)
8. **Windows desktop stuck loading when `OLLAMA_HOST` set** — [Issue #13377](https://github.com/ollama/ollama/issues/13377) *(closed)*
9. **`/api/tags` runner mismatch for manifest-list models** — [PR #20688](https://github.com/ollama/ollama/pull/20688)
10. **System images dropped during prompt truncation** — [PR #20059](https://github.com/ollama/ollama/pull/20059)
11. **Stray `<channel|>` close tags leak in Gemma4Parser** — [PR #19574](https://github.com/ollama/ollama/pull/19574)
12. **qwen3-coder tool calls missing `<tool_call>` opener** — [PR #19764](https://github.com/ollama/ollama/pull/19764)

## 6. What This Means for Application Developers
- **Pin your versions.** Cold-load and Mac MLX regressions are version-specific (0.40.19 vs 0.40.21; recent `qwen3.8:27b-mlx` updates). If you serve latency-sensitive agent workloads, avoid auto-upgrading until the cold-load issue ([#20219](https://github.com/ollama/ollama/issues/20219)) is resolved.
- **MLX users on macOS:** watch memory under long-lived `OLLAMA_KEEP_ALIVE=-1` sessions with distinct prompts — the prefix-cache leak ([#19891](https://github.com/ollama/ollama/issues/19891)) will OOM a 256 GB box over time. Consider periodic process restarts or shorter keep-alive until fixed.
- **Agent builders:** prefix reuse across reloads ([#17953](https://github.com/ollama/ollama/pull/17953)) is the highest-leverage perf feature in flight — long system prompts + tool schemas get expensive on every model switch. Test with `OLLAMA_PREFILL_CACHE=1` if you're on Linux.
- **Security posture:** if you expose Ollama on a network, track `OLLAMA_READ_ONLY` ([#20692](https://github.com/ollama/ollama/pull/20692)) — today the only mitigation is an external proxy. The Windows autostart CWE-428 ([#20671](https://github.com/ollama/ollama/issues/20671)) is a local privilege/UX issue worth patching for desktop deployments.
- **Tool-call reliability:** two parser PRs ([#19764](https://github.com/ollama/ollama/pull/19764), [#19574](https://github.com/ollama/ollama/pull/19574)) address real-world tool-call leakage in qwen3-coder and Gemma4 — if you're parsing tool calls strictly, expect intermittent malformed output until these merge.
- **Vision + truncation:** if you use vision models with tight context windows, system images are currently dropped during truncation ([#20059](https://github.com/ollama/ollama/pull/20059)) — audit prompts that rely on persistent system images.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-20

## 1. Today's Highlights

LiteLLM shipped **v1.114.2** with a cosign-verifiable build via the new `project-releaser` workflow. Issue activity is dominated by a sharp P1 translation bug: JSON-defined OpenAI-compatible providers silently drop tool definitions when the model isn't in LiteLLM's catalog (#48145), hitting anyone running non-catalog models. On the MCP side, an aggressive refactor series (#59998–#60005, #60027) is consolidating server/tool permission resolution into a single pure "access rule," adding Z3-based verification and concurrency stress tests — a meaningful step toward correct, auditable agent gateway authorization.

## 2. Releases & Breaking Changes

- **v1.114.2** — Patch release; supply-chain verification now standardized via `cosign verify` against `project-releaser`. Worth noting: migrating from a manually-published image to a workflow-driven release may matter for teams pinning by digest. [#v1.114.2]
- **Regression watch upon upgrade to 1.114.x** — Issue #59922 reports `AttributeError: 'NoneType' object has no attribute '__aiter__'` plus Vertex AI 429s immediately after updating to **1.114.1**. If you're on 1.114.0, hold or validate before bumping. [#59922]

## 3. New Model & Hardware Support

- No new model/backend landing today. Related in-flight:
  - **Maple Proxy** provider proposal (`maple/<model>`, e.g. `maple/gpt-oss-120b`) for attested, encrypted local inference. [#58962]
  - **WikiVectors** search provider (`WIKIVECTORS_KEY`) pending merge. [#59157]

## 4. Performance & Optimization

- **Health-probe context eviction** (#49930): with single-concurrency long-context sessions (~262K tokens), health probes are evicting KV context and causing latency spikes as context fills. No PR yet; relevant for anyone running local long-context models behind the proxy. [#49930]
- **Prisma reconnection failures** (#26886, 22 comments, 12 👍): periodic proxy pod instability when the Prisma query engine crashes — the highest-traffic open bug right now. [#26886]

## 5. Stability & Regressions

Ranked by severity:

1. **P1 — Tools dropped for JSON-defined OpenAI-like providers** (#48145): Since 1.106, tools aren't forwarded to models not in the catalog under a custom `openai`-style provider entry (regressed from 1.81). Breaks agent tool-calling silently. No linked fix PR. [#48145]
2. **P1 — Model Armor guardrail bypass** (#49909): Pre-call hook reads `messages` and returns early; Responses API uses `input`, so those requests skip the scan entirely in v1.106.6. Security-relevant. [#49909]
3. **1.114.1 upgrade errors** (#59922): `__aiter__` AttributeError on None + Vertex AI 429 propagation. Avoid 1.114.1 pending triage. [#59922]
4. **Prisma crash loop** (#26886): see §4. [#26886]
5. **Cost-based routing breaks sync Router** (#45718): Single healthy deployment still raises `RouterRateLimitError`, permanently disabling `mcp_semantic_tool_filter`. [#45718]
6. **Spend accounting corruption** (#52517, #58561, #50837): Post-call rejection zeroes known cost/usage (#52517); `/model/new` silently drops `model_info` pricing, billing from cost map or $0 (#58561); end-user reset applies proxy-wide budget instead of key-specific (#50837). Material for anyone relying on LiteLLM for chargeback. 
7. **Translation drops** (#44979, #51230, #44392, #40654): `tool_result.is_error` lost Anthropic→OpenAI; `function.strict` dropped OpenAI→Anthropic; streamed tool-call name/id reconstructed from last fragment only; Responses→Chat bridge drops reasoning text.
8. **A2A gateway wire-format errors** (#49867, #49868, #49869): 0.3 wire names without `A2A-Version` header, agent card fetched from wrong URI, JSON-RPC errors returned as HTTP 400 with null id — breaks strict A2A 1.0 SDK clients.
9. **`/key/delete` team permission** (#58128, CLOSED): Advertised member permission now honored after #59280; note #60030 updates the stale integration test.
10. **MCP server config edits orphan grants** (#33431): Editing identity fields regenerates server_id, invalidating existing grants.

## 6. What This Means for Application Developers

- **Pin deliberately.** v1.114.1 is showing real upgrade regressions; test v1.114.2 on staging before rolling across fleets, especially if you use Vertex AI.
- **Audit tool definitions for non-catalog models.** If you define custom OpenAI-compatible providers via JSON, verify tools actually reach the model — #48145 fails silently. This is the top risk for agent workloads today.
- **Guardrail coverage gaps exist.** Responses API traffic bypasses Model Armor (#49909); check your guardrail path if you've migrated from Chat Completions.
- **Don't trust cost headers blindly.** Several open accounting bugs zero or misattribute spend; reconcile against provider bills if you bill internally.
- **MCP authorization is getting more rigorous.** The access-rule refactor + Z3 tests (#59998–#60005) will improve correctness of per-key/team/agent tool grants — a good moment to review your MCP permission model, especially if you've hit #33431 orphaned-grant issues.
- **A2A is not yet 1.0-clean** — if you're bridging A2A agents, pin to a compatible client or wait for the #49867–#49869 fixes.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-20

## 1. Today's Highlights

Unsloth shipped **v0.1.939-beta**, adding day-zero support for Meta's new **Muse Glimmer 1.5** (30B vision model, 1M+ token context) and Mistral 5's **NemoChonk Nano** (95B MoE, 6.7B active). The issue tracker is dominated by a wave of **prefill/caching regressions** around prefix reuse (lorebook entries, `{{$time}}`, tool-call reconstruction) that quietly destroy cached-prefix performance in Studio chats. Separately, several AMD (gfx1201/RDNA4) and Apple Metal decode-path problems continue to block or degrade Qwen4-35B-A3B and Inkling 2.

---

## 2. Releases & Breaking Changes

- **v0.1.939-beta — Meta Muse Glimmer 1.5 + NemoChonk Nano support**
  Adds a 30B vision model for coding/agents with a 1M+ token context window, plus Mistral 5's 95B MoE (6.7B active). Run locally in Unsloth.
  https://github.com/unslothai/unsloth/releases

**No formal API/config breaking changes announced today**, but note the ongoing runtime bundle churn: multiple reports tie speed regressions to bundled `llama.cpp` bumps (b13042, b12966, b13171) shipped in point releases `v0.1.930`–`v0.1.937`. If you pin Unsloth Desktop, pin the backend runtime version too.

---

## 3. New Model & Hardware Support

- **Meta Muse Glimmer 1.5 (30B vision, 1M+ ctx)** — new model support.
  https://unsloth.ai/docs/models/muse-glimmer
- **Mistral 5 NemoChonk Nano (95B MoE / 6.7B active)** — new model support.
- **Mistral 5 Nano preview** — feature request closed, now tracked/referenced.
  https://github.com/unslothai/unsloth/issues/24343
- **MLX runtime for `qwen4_moe`** — feature request **CLOSED** (Qwen4-35B-A3B-MLX-4bit loading failure).
  https://github.com/unslothai/unsloth/issues/21543
- **AMD gfx1201 (RDNA4, Radeon AI PRO R9700)** — still problematic; GPU not detected and Qwen4-35B-A3B GGUF hangs. Multiple open issues.
  https://github.com/unslothai/unsloth/issues/22093
  https://github.com/unslothai/unsloth/issues/21520

---

## 4. Performance & Optimization

Concrete numbers reported today, mostly **negative regressions**:

- **Qwen4-35B-A3B on RX 6800 XT (IQ3_XXS): 49 t/s → 18–20 t/s** after llama.cpp update bundled in v0.1.933-beta. **OPEN, 17 comments (top issue).**
  https://github.com/unslothai/unsloth/issues/22854
- **Qwen4-35B-A3B on RTX 3060: 70 t/s → 20 t/s** after 2025-12-11 update. **CLOSED.**
  https://github.com/unslothai/unsloth/issues/22937
- **Windows + AMD Qwen4-35B-A3B: 13–34 tok/s vs ~79 tok/s when experts are locked in RAM** — Desktop never locks experts. **OPEN.**
  https://github.com/unslothai/unsloth/issues/24172
- **Inkling 2 on Metal: decode attention falls back to CPU since llama.cpp b12966 → 2×–5× slower generation.** **OPEN.**
  https://github.com/unslothai/unsloth/issues/24213
- **AMD ROCm empty GPU probe → context auto-sized to host RAM (1M → 8K on 2× R9700)** since #22012 / v0.1.931-beta. **CLOSED.**
  https://github.com/unslothai/unsloth/issues/23525

**Performance-relevant PRs in flight:**
- **INT8 attention kernel for diffusion DiTs** (NVIDIA sm75–sm120, AMD gfx1151) with Triton fallback on NVIDIA when CUDA/NVRTC unavailable. **CLOSED.**
  https://github.com/unslothai/unsloth/pull/17718
  https://github.com/unslothai/unsloth/pull/17726
- **`UNSLOTH_PARALLEL=auto`: FP4 sizing** for `nvfp4`/`mxfp4` loads (currently miscounted as 16-bit). **OPEN.**
  https://github.com/unslothai/unsloth/pull/20765

---

## 5. Stability & Regressions (ranked by severity)

**High severity — caching / prefix reuse destroyed (silent, hard to notice in benchmarks):**
- **Studio Character Chat: keyword-triggered lorebook entry breaks prefix reuse.** Matching prefix fell from 99.9% to 4.3% after a 325-char system-prompt insertion; server started with zero cached tokens. **CLOSED.**
  https://github.com/unslothai/unsloth/issues/24132
- **`{{$time}}` in system prompt forces full re-process on every message** (timestamp resolves near token 30, invalidating all cached prefixes/checkpoints). **CLOSED.**
  https://github.com/unslothai/unsloth/issues/21521
- **Studio: first turn after multi-tool-call assistant message re-processes ~80% of prompt** — reconstructed history diverges at assistant-message boundary. **CLOSED.**
  https://github.com/unslothai/unsloth/issues/22104

**High severity — crashes / hangs / corruption:**
- **Qwen4-35B-A3B outputs garbage `/////` with `--moe-cache-mib auto`**, plus Auto context miscalculation up to 905k on 16 GB GPU (v0.1.930-beta, llama.cpp b13042). **OPEN.**
  https://github.com/unslothai/unsloth/issues/22062
- **Qwen4-35B-A3B GGUF hangs Radeon AI PRO R9700 (gfx1201)**, works on Strix Halo (gfx1151). **OPEN.**
  https://github.com/unslothai/unsloth/issues/21520
- **Studio installer `UnicodeDecodeError`** when `nvidia-smi` truncates non-ASCII process paths (byte vs char length). **CLOSED.**
  https://github.com/unslothai/unsloth/issues/24514
- **RAG linked-folder PDF OCR loop blocks backend and breaks model loading** since v0.1.932-beta when scanned PDFs lack Tesseract. **OPEN.**
  https://github.com/unslothai/unsloth/issues/23705

**Medium severity — functional breakage:**
- **DeepSeek connection refuses images for `deepseek-flash`** ("cannot accept images"), no request sent. **CLOSED.**
  https://github.com/unslothai/unsloth/issues/24358
- **Images/videos cannot be attached since latest Desktop update** (Windows Explorer fails to open). **OPEN.**
  https://github.com/unslothai/unsloth/issues/24233
- **Infinite loop / "Maximum update depth exceeded" selecting Blender MCP.** **CLOSED.**
  https://github.com/unslothai/unsloth/issues/24445

**Fix PRs in flight (relevant to regressions):**
- **DPO/ORPO/KTO dropping `tool_calls`** — chosen/rejected collapse to identical text (loss stuck at 0.6931, margins 0) when the only difference is the call. Fix PR: https://github.com/unslothai/unsloth/pull/24585
- **`slerp` variation-noise NaN on degenerate columns** (0/0 in spherical weights). Fix PR: https://github.com/unslothai/unsloth/pull/24591
- **`mm_packing` boundary label masking** guard against zero-length documents. Fix PR: https://github.com/unslothai/unsloth/pull/24589
- **Durable-run admission race** silently falling back to legacy stream (400 on `userMessageId`). Fix PRs: https://github.com/unslothai/unsloth/pull/24608 and https://github.com/unslothai/unsloth/pull/24606
- **`reasoning_effort` template fitting** for dict/variable validation guards (Muse Glimmer case). Fix PR: https://github.com/unslothai/unsloth/pull/24605

---

## 6. What This Means for Application Developers

- **Pin your runtime, not just the app.** Multiple throughput regressions (up to 3.5× slower) trace directly to bundled `llama.cpp` bumps in point releases. Treat Desktop + backend runtime as a coupled version pair and test after every upgrade.
- **Prefix caching is fragile in Studio.** Dynamic system prompts (`{{$time}}`), keyword-triggered lorebooks, and multi-tool-call turns all break cached prefixes, causing near-full prompt re-processing. For long-context agent apps, keep system prompts static and avoid per-timestamp interpolation; expect cost/latency spikes when history reconstruction diverges.
- **AMD (especially RDNA4/gfx1201) and Apple Metal remain risky paths.** Qwen4 MoE hangs on R9700, expert locking isn't applied on Windows+AMD, and Metal decode falls back to CPU for Inkling 2. Validate target hardware explicitly before committing.
- **Long-context (Muse Glimmer 1M+, Qwen4 MoE) is where the caching bugs bite hardest** — the same behaviors that are cosmetic on short chats become severe throughput regressions at 130k+ tokens.
- **If you fine-tune with Studio's DPO/ORPO/KTO on tool-using data, wait for PR #24585** — silent label collapse produces meaningless training with no warning.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*