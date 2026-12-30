# AI Infrastructure Digest 2026-12-30

> Generated: 2026-12-30 01:50 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project AI Infrastructure Report — 2026-12-30

## 1. Ecosystem Overview

The ecosystem is in a **correctness-consolidation phase** rather than a feature-release phase: none of the six projects shipped model- or hardware-enabling features without an accompanying bug-fix, and none advertised breaking API changes. The dominant engineering story across the stack is **determinism and reproducibility** — batch-invariant kernels in vLLM and llama.cpp, spec-decode isolation fixes in SGLang and llama.cpp, and divergence reports in llama.cpp — indicating the industry is moving past "make it fast" into "make it correct at scale." A second cross-cutting theme is **KV-cache lifecycle correctness**: vLLM, SGLang, and Ollama all have open KV/VMM bugs, which matters because PD-disaggregation and agentic workloads are pushing KV beyond simple per-request allocation. Meanwhile, the local runtime layer (llama.cpp, Ollama) is dealing with fragmentation across CUDA/HIP/Vulkan/OpenCL/Hexagon, while the serving layer (vLLM, SGLang, LiteLLM) is consolidating around cross-project RFCs and shared schemas. Unsloth stands apart as the only project in this set focused on training rather than inference, and its activity confirms training-side AMD correctness is still unresolved.

## 2. Activity Comparison

| Project | Issues updated | PRs updated | Release status | Notable release signal |
|---|---|---|---|---|
| **vLLM** | 132 | ~500 | None in 24h | Batch-invariance + KV offload correctness dominating |
| **SGLang** | 80 | 500 | None in 24h | Two `iris` branch reverts (activation-monitors) |
| **llama.cpp** | Many (8+ high-severity open) | Many (10+ merged) | b13800–b13810 (incremental) | Depthwise conv, media marker, HIP/CUDA kernels |
| **Ollama** | Many (memory/VRAM cluster) | 6 (updater series #21072–#21077) | None in 24h | Updater overhaul + context default proposal |
| **LiteLLM** | Many (translation + P1 memory) | 5+ (test-coverage sweep) | **v1.116.0** + **v1.108.36 (LTS)** | cosign-signed images; P1 memory leaks still live |
| **Unsloth** | Many (AMD regression cluster) | ~10 (Studio + kernels) | None in 24h | Training correctness fixes (dropout, MoE) |

**Reading the table:** LiteLLM is the only project with shipped releases today, but both carry unpatched P1 memory issues — a caution signal. vLLM and SGLang show the highest activity volume (132 and 80 issues; ~500 PRs each), indicating the serving layer is where the ecosystem's engineering surface area is concentrated. llama.cpp and Ollama are in maintenance/regression-fix mode; Unsloth is in a training-correctness stabilization phase.

## 3. Model Support Race

Across today's digests, **no project announced net-new frontier-model support**; the "race" is now about *hardening support for models already shipped*.

| Layer | Project | Today's model-relevant activity |
|---|---|---|
| Serving engine | **vLLM** | Qwen4 native tokenizer resolved (#72851); speculative-decode backends extended to DSpark/DFlash/DFly (#78881); EPLB MoE pipeline stages (#78706); ROCm Kimi-K3/AttnRes BI (#66718) |
| Serving engine | **SGLang** | Nemotron Shortcut NVFP4 KV + SDSA index keys (#57869); Ascend NPU MoE with DWDP (#40998); Qwen2.5/3-Omni vision capability detection (#63024); GLM-5.4 day-0 CP issue tracked (#62559) |
| Local runtime | **llama.cpp** | MobileNetV5 depthwise conv in `mtmd` (b13810); Spark X2.6 chat template (b13801); Raon-1-nano conversion PR (#32200); NemoChonk `indexer_top_k` (#35176); EXAONE 3.x/4.5 NFC (#36255/#36256) |
| Local runtime | **Ollama** | No new support today; AMD RDNA4 `gemma4:26b` still segfaulting (#16261); hybrid/SSM VRAM prediction broken for Qwen3.5/3.8 (#19463) |
| Gateway | **LiteLLM** | `gpt-4o-transcribe` deprecation watch to 2027-02-26 (#62072); Bedrock task-budgets/AgentCore translation bugs (#62216, #62343) |
| Fine-tuning | **Unsloth** | Sesame CSM TTS restored on Transformers 5 (#28332); Studio safetensors subfolder discovery (#28334) |

**Who's ahead:** vLLM and SGLang remain the primary landing zone for new model architectures — vLLM for tokenizer/spec-decode breadth, SGLang for bespoke KV formats (NVFP4 SDSA) and non-NVIDIA accelerators (Ascend 910C). llama.cpp is uniquely broad on chat-template and quantization support across small/regional models (Spark, EXAONE, Raon, KRAFTON) but has not added frontier-architecture support in this window. Unsloth's only new model work is a TTS architecture (Sesame CSM) — training support for frontier LLMs appears saturated.

## 4. Performance Frontier

Optimization effort geographically concentrated on **four fronts**:

**KV cache & memory — the busiest battleground.**
- vLLM: KV offload zero-overhead goal (#77160), agentic KV admission with Mooncake traces (#76227), correctness races in NIXL/OffloadingConnector (#78797, #75396).
- SGLang: Unified Memory consolidation (#49944), PD-disaggregation KV transfer (#60553), DeepSeek-V4.1 CP8 KV amplification (#52732).
- llama.cpp: `kv_rows` flash attention on RDNA3/RDNA4 (#35400), batch-invariance for correctness (#32081).
- Ollama: unified-KV-cache gap causing ~43% concurrent decode loss at `NUM_PARALLEL=4` (#20398).

**Distributed serving / collectives.**
- SGLang: B300 SXM6 sp_collective tables now exist for TP2/TP4 (#63052) — previously fell back to NCCL.
- vLLM: EPLB network-cost-aware rebalancing (#71632), pipeline-parallel stall fix (#75201), GRPC gateway loopback for Rust frontend (#71356).

**Kernels & quantization.**
- llama.cpp: HIP/CUDA MMQ wmma mmq-few → CDNA MFMA port (#33411); `get_rows` one-thread-per-value (~7% decode gain on MI100, #36253); Vulkan coopmat2 int8 MMQ (#35933); IQ2/IQ3 DC-bias bug (#35179) is a *quantization quality* regression, not just perf.
- Unsloth: xFormers attention-dropout gradient fix (#28321) and `modules_to_save`/MoE frozen-weight fix (#28319) — both *training correctness*, not raw throughput.
- vLLM: INT8 per-token group scale fix (#78883); DeepStack vision memory reduction (#78500).

**Cold start / warmup.**
- SGLang: `SGLANG_JIT_DEEPGEMM_FAST_WARMUP` reported 3–5× faster cold start (#47397); Live Update PRs (#57166, #57880, #59070).
- Ollama: cold-load regression on DGX Spark from 20–29s → 50–51s (#20219).

**Signal:** the frontier has split. Raw throughput gains are now incremental (single-digit percent) while KV/memory management is where order-of-magnitude architectural work is happening — driven by agentic and PD-disaggregated workloads.

## 5. Layer Positioning

| Layer | Project | Positioning & unique responsibility |
|---|---|---|
| **Serving engine (high-throughput, multi-GPU)** | vLLM, SGLang | Datacenter inference for frontier models. vLLM = broadest model/backend coverage + Rust frontend push; SGLang = KV-transfer, PD-disaggregation, and non-NVIDIA accelerator specialization (Ascend, MI355X, B300). |
| **Local / edge runtime** | llama.cpp, Ollama | llama.cpp = the reference GGUF runtime; broadest CPU/GPU/NPU backend surface (CUDA/HIP/Vulkan/OpenCL/Hexagon). Ollama = developer-friendly consumer wrapper on top of a llama.cpp-derived server, plus model management/updater. |
| **LLM gateway / router** | LiteLLM | Unified OpenAI-compatible API across providers; now expanding into Anthropic `/v1/messages`, Bedrock Invoke/Converse, GigaChat, and MCP tool calls. Its role is increasingly *protocol translation and budget enforcement*, not inference. |
| **Training / fine-tuning** | Unsloth | The only training-layer project here. Focus is LoRA/QLoRA correctness on consumer and workstation GPUs (NVIDIA + AMD ROCm), plus the Unsloth Studio/Desktop product surface. |

**Layer interaction today:** the gateway (LiteLLM) is chasing protocol parity with the serving engines; the serving engines are chasing KV-cache parity with each other (SGLang↔vLLM schema RFC #39991 is a literal cross-project alignment); and the local runtimes are chasing *stability* against backend fragmentation. No project is trying to expand across layers today — the ecosystem is cooperatively consolidating.

## 6. Trend Signals

**Trend 1 — Determinism/batch-invariance is becoming a first-class SLA.**
vLLM (#27433 + #60122), llama.cpp (#32081), and divergent-output bugs in SGLang (#59010) and vLLM Kimi-Linear (#70726) all point the same direction. **For agent developers:** if you're building replayable evals, RL training loops, or audit trails, this is the feature class to track — batch-invariant greedy outputs are what makes reproducible agent rollouts possible.

**Trend 2 — Agentic KV is the next workload-shape to design for.**
Session-aware cache hints (vLLM #52113), trace-driven admission (vLLM #76227), prefix-cache fragility across Anthropic tool results (LiteLLM #62019), and speculative-decoding KV contamination (SGLang #62646) all report on the same pattern: agents reuse prefixes, retract branches, and interleave branches. **Watch:** cache-hit stability after retraction, and prompt-prefix format consistency across providers.

**Trend 3 — PD disaggregation + Unified Memory is reshaping cluster sizing.**
SGLang's #49944 (Unified Memory) and #60553 (PD KV transfer), plus vLLM's KV offload work, are converging on the idea that KV state should be a first-class scheduled resource. **For capacity planners:** 2027 cluster design should assume KV pools that are shared, offloaded, and pooled across prefill/decode — not per-replica.

**Trend 4 — The quantization correctness tax is surfacing.**
llama.cpp's IQ2/IQ3 zero-bias bug (#35179) on MXFP4/E2M1 sparse models is a reminder that aggressive quantization is now producing systematic, not random, error. **For application teams:** validate any new GGUF quantizer against a reference FP16 baseline before shipping; don't assume "smaller = same quality minus noise."

**Trend 5 — Multi-backend fragmentation is a maintenance cost.**
llama.cpp carries eight-plus active platform-specific bugs (Hexagon, OpenCL/Adreno, HIP gfx1201, CUDA sm_89, CUDA draft-MTP). Ollama inherits a 43% decode regression from KV-unification gaps. Unsloth's AMD cluster (gfx1200/gfx1201/gfx942/gfx1100) remains unresolved. **For decision-makers:** assume NVIDIA CUDA remains the only fully supported production path across all three layers; AMD and edge NPUs require pinning known-good builds and budget for workarounds.

**Trend 6 — Release risk has shifted from features to unpatched P1s.**
LiteLLM shipped v1.116.0 with an open P1 Rust-bridge memory leak and a data-loss SQS bug live; SGLang reverted an `iris` activation-monitors feature after a premature merge; Ollama's blob-integrity load path still lacks a fix. **For platform teams:** the riskiest upgrade decision today is not adopting new features but *which tagged build to pin.* Canary LiteLLM v1.116.0; avoid SGLang `iris`; validate prompt-cache behavior after any vLLM/SGLang bump; and for Ollama, pin `num_ctx` explicitly before PR #20883 merges and changes the default from fixed to hardware-derived.

**Trend 7 — Cross-project coordination is emerging.**
The vLLM↔SGLang KV-cache schema RFC (#39991) and the shared batch-invariance theme suggest the two leading serving engines are beginning to interop at the contract level. If this continues, application developers may eventually get a common KV-event and cache-hint surface across both engines — reducing per-engine integration work in multi-engine deployments.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-30

## 1. Today's Highlights
No new releases landed in the last 24 hours, but the repo remains highly active with 132 issues and ~500 PRs updated. The dominant themes today are **batch invariance / determinism** (tracking issue #27433 with 120 comments, plus a TRITON_MLA fix PR #60122), **KV offload correctness** (multiple NIXL/OffloadingConnector race and eviction bugs, PRs #78797, #75396, #78882), and the ongoing **Rust frontend feature-parity push** (#44280, #71356, #44757). Model loader and pipeline work for MoE/EPLB (PR #78706) and new spec-decode coverage (PR #78881) also advanced.

## 2. Releases & Breaking Changes
None. No releases, API/config breaks, or migration notes were published in the last 24 hours.

## 3. New Model & Hardware Support
- **Qwen4 native tokenizer** — Issue #72851 (CLOSED): request to run Qwen4 without `--trust-remote-code` appears resolved. https://github.com/vllm-project/vllm/issues/72851
- **Multimodal `mm_device_do_normalize` tracker** — #72871 covers ~40 vision architectures now doing GPU-side rescale/normalize by default. https://github.com/vllm-project/vllm/issues/72871
- **ROCm Kimi-K3 / AttnRes batch-invariant support** — PR #66718 pins the AttnRes STREAM and extends BI tests on ROCm. https://github.com/vllm-project/vllm/pull/66718
- **Spec-decode backends** — PR #78881 extends dynamic varlen decode fallback to DSpark, DFlash, and DFly. https://github.com/vllm-project/vllm/pull/78881
- **EPLB / MoE pipeline stages** — PR #78706 skips routed expert weight loading on dense-only stages. https://github.com/vllm-project/vllm/pull/78706

## 4. Performance & Optimization
- **Batch-invariant prefill** — PR #60122 makes `TRITON_MLA` prefill batch-invariant under chunked prefill by computing rows with the per-row decode kernel. https://github.com/vllm-project/vllm/pull/60122
- **DeepStack memory** — PR #78500 avoids a `[seq_len, num_levels * hidden]` scratch allocation in vision embedding paths. https://github.com/vllm-project/vllm/pull/78500
- **OffloadingConnector zero-overhead goal** — #77160 tracks getting idle connector overhead to unmeasurable levels while preserving TTFT. https://github.com/vllm-project/vllm/issues/77160
- **KV admission for agentic workloads** — #76227 reports prefix hit-rate data from replaying 240s of Mooncake traces on an H200 with a 4× GPU-sized CPU tier. https://github.com/vllm-project/vllm/issues/76227
- **Network-cost-aware EPLB** — #71632 proposes gating MoE expert rebalances on migration cost and topology. https://github.com/vllm-project/vllm/issues/71632
- **INT8 per-token group quantization** — PR #78883 fixes incorrect scale allocation for batched multidimensional inputs. https://github.com/vllm-project/vllm/pull/78883
- **GRPC gateway loopback** — #71356 continues building `GrpcLlm` (`--remote-generation-url`) for stateless Rust frontend sidecars. https://github.com/vllm-project/vllm/issues/71356

## 5. Stability & Regressions
Ranked by severity:

1. **DGX Spark (GB10) EngineCore crash on `sleep` wake_up** — #50011: sleep level 1 works, wake kills the engine; native crash, no FP8 KV involved. No fix PR yet. https://github.com/vllm-project/vllm/issues/50011
2. **Pipeline-parallel stall/death with PCP** — PR #75201 fixes a 300s RPC-timeout engine death when decode requests < PCP ranks (metadata-only sends were dropped). https://github.com/vllm-project/vllm/pull/75201
3. **KV offload correctness races** — PR #78797: NIXL receive through `MultiConnector` can overwrite a GPU block while OffloadingConnector reads it, changing greedy output; PR #75396 fixes `BlockRemoved` firing before full hash eviction. https://github.com/vllm-project/vllm/pull/78797 · https://github.com/vllm-project/vllm/pull/75396
4. **Kimi-Linear APC nondeterminism** — #70726 (CLOSED): different greedy tokens with prefix caching on/off at zero cache hits on v0.32.0. https://github.com/vllm-project/vllm/issues/70726
5. **Extensible KV cache on 8GB GPUs** — #68184: ~2.7 GiB reserved free prevents a 4B model from starting at 4096 context on an RTX 4070 Laptop. https://github.com/vllm-project/vllm/issues/68184
6. **Triton GDN prefill crash** — PR #78248: `gridDim.y` overflow when sequences × value heads ≥ 65536. https://github.com/vllm-project/vllm/pull/78248
7. **CI flakiness** — torch.compile cache reuse across unittests (#29440) and CUDA kernel map double-counting (PR #76991). https://github.com/vllm-project/vllm/issues/29440

## 6. What This Means for Application Developers
- **Determinism is becoming a first-class feature.** If you rely on reproducible greedy outputs across scheduler splits, track #27433 and the TRITON_MLA fix (#60122) — batch-invariant mode is maturing but still has gaps on MLA and Kimi-Linear paths.
- **Agentic KV reuse is the next frontier.** Session-aware cache hints (#52113) and admission policies (#76227) will let long-running agents pin shared system/tool prefixes and release finished branches; watch for opt-in config surfaces.
- **KV offload is not yet fire-and-forget.** Multiple open correctness races in NIXL/OffloadingConnector mean offload-enabled deployments should pin known-good commits and validate greedy-token stability after cache hits.
- **Rust frontend is experimental.** `VLLM_USE_RUST_FRONTEND=1` works as a drop-in, but tracing (#44757) and gateway loopback (#71356) are still landing — don't depend on it for production observability yet.
- **Hot reconfiguration is coming.** If restart latency (minutes for large models) is your pain point, follow #73184 for hot reload / planned warm restart designs.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-30

## 1. Today's Highlights
No new releases landed in the last 24h, but the repository remains highly active with 80 issues and 500 PRs updated. The most consequential discussions are around **Unified Memory** (#49944) consolidating all KV/recurrent state into one GPU arena, **KV transfer optimization for PD disaggregation** (#60553), and a **cross-project RFC** to align KV cache events with vLLM's schema (#39991). A pair of reverts of the `activation-monitors` feature on the `iris` branch (PRs #63056, #63057) indicates the safety-monitor work was merged prematurely and is being unwound.

## 2. Releases & Breaking Changes
No new releases. Two notable reverts to flag for anyone tracking the `iris` branch:
- **Revert of covariance probe architecture in activation-monitors** — sgl-project/sglang PR #63057 (merged into `iris` before `run-ci` ran)
- **Revert of Nemotron-H residual capture / probe changes** — sgl-project/sglang PR #63056

## 3. New Model & Hardware Support
- **Nemotron Shortcut NVFP4 KV cache + NVFP4 SDSA index keys** (PR #57869) — enables serving checkpoint-calibrated NVFP4 KV caches: sgl-project/sglang PR #57869
- **Ascend NPU MoE with DWDP and composite VMM weights** (PR #40998) — enables `--dwdp-size` for MoE prefill on Ascend 910C: sgl-project/sglang PR #40998
- **RTX PRO 6000 Blackwell (SM120) performance tracker** (#60660) — new hardware line getting dedicated tuning attention: sgl-project/sglang Issue #60660
- **Qwen2.5/Qwen3-Omni image-understanding capability detection** (PR #63024) — `/model_info` now correctly reports nested `thinker_config.vision_config`: sgl-project/sglang PR #63024

## 4. Performance & Optimization
- **B300 SXM6 AC AC tuning tables for TP2/TP4** (PR #63052) — previously had *no* tables for world=2/4, forcing fallback to NCCL; TP8 tables also expanded: sgl-project/sglang PR #63052
- **Qwen3.5 GemmaRMSNorm CuTe-DSL dispatch caching + eager EXTEND path** (PR #62320) — targets host Python dispatch overhead across 24 decoder layers in Multi-Item Scoring workloads: sgl-project/sglang PR #62320
- **MI355X (gfx950) DeepSeek-V4.1-Flash optimization tracker** (#49327) — TP4 text+image, DSpark speculative decoding: sgl-project/sglang Issue #49327
- **MI355X Qwen3.8-27B MXFP4/FP8 optimization tracker** (#49324): sgl-project/sglang Issue #49324
- **DeepSeek-V4.1 CP8 + Mooncake KV amplification fix** (#52732) — per-pool sharing and SWA replay to cut physical cache from logical prefix: sgl-project/sglang Issue #52732
- **`SGLANG_JIT_DEEPGEMM_FAST_WARMUP`** (issue #47397, now closed/inactive) — reported 3–5× faster cold start on DeepSeek-V4.1 with no detectable runtime degradation at chunked-prefill 16384: sgl-project/sglang Issue #47397
- **Live Update effort** (PRs #57166, #57880, #59070) — restores single graph generation and reduces capture warmups; development-server-connected restarts: sgl-project/sglang PR #59070

## 5. Stability & Regressions
Ranked by severity:

1. **[HIGH] Scheduler crash with `--enable-mixed-chunk` + logprobs under KV retraction** (#61889) — request that asks for logprobs can take down the whole server via AssertionError after being retracted and re-prefilled: sgl-project/sglang Issue #61889
2. **[HIGH] GLM-5.4 Day-0 context-parallel scatter/gather OOB crash** (#62559) — with `--enable-prefill-cp --attn-cp-size 8 --cp-strategy interleave` under concurrent prefills: sgl-project/sglang Issue #62559
3. **[HIGH] Speculative decoding draft-tree KV contamination** (#62646) — draft tree branches picking up another branch's draft KV cache: sgl-project/sglang Issue #62646
4. **[MED] Monotonic device-memory growth outside KV/mamba pool** (#54161) — hybrid Mamba/GDN embedding server on v0.5.23; only restart reclaims: sgl-project/sglang Issue #54161
5. **[MED] `/v1/messages/count_tokens` undercounts image tokens** (#62328) — reported 19 tokens for a request actually using 786: sgl-project/sglang Issue #62328
6. **[MED] Shared-memory cleanup worker abandons queued removals on demotion failure** (#61904): sgl-project/sglang Issue #61904
7. **[LOW] GLM tool-parameter numeric rewrite bug** (#62786) — `12345678E512` becomes `Infinity` in untyped tool params: sgl-project/sglang Issue #62786
8. **[LOW] FA3 H100 last-token BF16 divergence at q_len 9→10** (#59010, head_dim=64): sgl-project/sglang Issue #59010

Flaky-CI tracker #42752 is now at **595 comments** — CI is the noisiest area of the project: sgl-project/sglang Issue #42752. The mainline CI test tracker (#17050) reports **1 broken, 19 flaky, 919 recently fixed**: sgl-project/sglang Issue #17050. PR #61184 is a fix for a hicache `LayerDoneCounter` slot exhaustion in prefill admission: sgl-project/sglang PR #61184.

## 6. What This Means for Application Developers
- **Treat `iris` branch as unstable today** — if you pulled activation-monitors from `iris`, be aware two PRs have been reverted; wait for `run-ci` green before redeploying.
- **Logprobs + mixed-chunk is a landmine** — if you run `--enable-mixed-chunk` and serve any client requesting logprobs (very common for RL and evaluation harnesses), track #61889; a single retraction can take the server down for all in-flight requests.
- **Multimodal token accounting is unreliable today** — `count_tokens` undercounts image tokens (#62328) for Claude-style `/v1/messages`; budget generously if you pre-flight cost/length checks.
- **Speculative decoding under PP/CP** continues to be the area with the most day-0 breakage; if you're on GLM-5.4 LoopLM with attention-CP, pin a known-good build.
- **Performance upside is real on Blackwell** — B300 TP2/TP4 sp_collective tables and RTX PRO 6000 tuning are landing; if you deploy on those parts, expect measurable collective-op gains next time you rebuild.
- **PD-disaggregation KV transfer roadmap (#60553)** and **Unified Memory (#49944)** are the two long-horizon items most likely to change how you size clusters — worth following if you're planning 2027 capacity.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-30

## 1. Today's Highlights
The project shipped a burst of incremental fixes across the server, chat templating, and backend layers, with the most notable landing being a direct depthwise conv path for MobileNetV5 in `mtmd` (b13810) and a media-marker fix that lets `/apply-template` prompts round-trip into `/completion` (b13809). Ongoing multi-vendor kernel and dependency work continues on HIP/CUDA, Vulkan/coopmat2, Hexagon, and OpenCL, while the issue tracker is dominated by long-context CUDA flash-attention correctness regressions and quantizer DC-bias concerns. No advertised breaking changes today.

## 2. Releases & Breaking Changes
- No breaking API/config changes advertised in the last 24h releases (b13800–b13810).
- Notable *behavioral* fix to be aware of: **disk prompt cache files are now created with mode 0600** and written via a unique temp file — if you were relying on world-readable cache files, re-check permissions ([#35700 / b13808](https://github.com/ggml-org/llama.cpp/pull/35700)).
- Server: `/apply-template` now emits the `/completion` media marker, changing the marker format returned for multimodal prompts — clients that hard-coded the old marker may need an update ([#36133 / b13809](https://github.com/ggml-org/llama.cpp/pull/36133)).

## 3. New Model & Hardware Support
- **MobileNetV5 / mtmd**: depthwise convolution now routed to a direct op instead of IM2COL, reducing temporary-tensor overhead in vision encoders ([#36115 / b13810](https://github.com/ggml-org/llama.cpp/pull/36115)).
- **ggml-hrx (Strix Halo / Radeon R9700)**: Windows self-hosted CI enabled; symbol-visibility fix in the kernel inventory generator ([#35735 / b13807](https://github.com/ggml-org/llama.cpp/pull/35735)).
- **Spark X2.6**: new chat template (`spark2_6` architecture family) with `reasoning_effort` (high/low) and compact tool JSON, plus 4B type label ([#35863 / b13801](https://github.com/ggml-org/llama.cpp/pull/35863)).
- **Raon-1-nano (KRAFTON, 3.1B)**: HF→GGUF conversion + inference support proposed ([PR #32200](https://github.com/ggml-org/llama.cpp/pull/32200)).
- **NemoChonk**: `indexer_top_k` plumbed as `n_kv_max` through attention build path ([PR #35176](https://github.com/ggml-org/llama.cpp/pull/35176)).
- **EXAONE 3.x / 4.5 / K-EXAONE**: NFC normalization added for 4.5/K-EXAONE vocab; transformers-5 conversion fix for 3.x ([PR #36256](https://github.com/ggml-org/llama.cpp/pull/36256), [PR #36255](https://github.com/ggml-org/llama.cpp/pull/36255)).
- **OpenCL**: non-Adreno build path added to CI to prevent silent regressions ([PR #36254](https://github.com/ggml-org/llama.cpp/pull/36254)); f16 MUL_MAT single-column fix for Intel GPUs ([PR #36201](https://github.com/ggml-org/llama.cpp/pull/36201)).

## 4. Performance & Optimization
- **HIP/CUDA MMQ**: wmma mmq-few kernel improved and ported to CDNA MFMA; CUDA small-K MMVQ avoids unnecessary loop overhead ([#33411 / b13806](https://github.com/ggml-org/llama.cpp/pull/33411), [#36163 / b13802](https://github.com/ggml-org/llama.cpp/pull/36163)).
- **HIP/CUDA `get_rows`**: one thread per value for rows ≤32 elements — hits backend sampling. Reported gains on MI100 / LFM2.5: 249.5 → 265.8 tok/s (np=1), 604.9 → 712.0 tok/s (np=16) ([PR #36253](https://github.com/ggml-org/llama.cpp/pull/36253)).
- **Vulkan coopmat2**: new int8 MMQ shader optimized for small N (4 ≤ N ≤ 16), loading quantized values via decode callback to skip shared memory ([PR #35933](https://github.com/ggml-org/llama.cpp/pull/35933)).
- **HIP flash attention**: `kv_rows` FA enabled on RDNA3/RDNA4, avoiding full-cache attention for Qwen4-35B-A3B-style MoE with selected KV rows ([PR #35400](https://github.com/ggml-org/llama.cpp/pull/35400)).
- **dflash draft graphs**: output-row slicing to fix ~599 MiB compute-buffer bloat on Qwen3-4B (`n_ubatch=512`, `n_draft_max=15`) ([PR #33537](https://github.com/ggml-org/llama.cpp/pull/33537)).
- **Batch invariance**: proposed change to make outputs independent of batch size — relevant for greedy speculative decoding correctness ([PR #32081](https://github.com/ggml-org/llama.cpp/pull/32081)).

## 5. Stability & Regressions (ranked by severity)
1. **CUDA illegal memory access, draft-MTP depth ≥ 2** on Qwen4-35B-A3B (MTP replay path) — 25 comments, unresolved; high impact for speculative decoding users ([#33673](https://github.com/ggml-org/llama.cpp/issues/33673)).
2. **CUDA flash attention output shrinks with long context + large ubatch** — suspected half-precision accumulator in `fattn-mma-f16`; RTX 4090 + 30B IQ4_XS affected ([#35562](https://github.com/ggml-org/llama.cpp/issues/35562)).
3. **CUDA Xid 13 / illegal memory access in `launch_fattn<128,1,8,__half2,__half2>`** on sm_89 with `nemotron_h_moe` ([#36037](https://github.com/ggml-org/llama.cpp/issues/36037)).
4. **IQ2/IQ3 quantizers map exact zeros to +1** in five quantizers — systematic positive DC bias on MXFP4/E2M1 models (~11.6% zeros, DeepSeek-V4.1-Flash); affects model quality after quantization ([#35179](https://github.com/ggml-org/llama.cpp/issues/35179)).
5. **IQ1_S `MUL_MAT`/`MUL_MAT_ID` wrong on HIP gfx1201** — other IQ types pass; blocked on test-backend-ops ([#36207](https://github.com/ggml-org/llama.cpp/issues/36207)).
6. **Hexagon HMX regression** for Qwen2.5-Coder-3B Q4_0 since `d5bbcd1f3` ([#36109](https://github.com/ggml-org/llama.cpp/issues/36109)); also Qwen2-VL 7B Q4_K_M broken on Hexagon v81/v73 ([#36211](https://github.com/ggml-org/llama.cpp/issues/36211)).
7. **OpenCL/Adreno 750 f16×f32 freeze** at K=260; non-deterministic; `GGML_OPENCL_MM_F16_FORCE_L4=1` mitigates ([#35543](https://github.com/ggml-org/llama.cpp/issues/35543)).
8. **Server: tools + `response_format` rejected since #31862** — breaks OpenAI Codex CLI auto-review ([#35796](https://github.com/ggml-org/llama.cpp/issues/35796)).
9. **CI flakiness fixes landed**: POOL_2D sentinel NaN, SOLVE_TRI conditioning, HF wget retries, `GGML_NATIVE` disabled ([#36186 / b13804](https://github.com/ggml-org/llama.cpp/pull/36186)).
10. **False-positive AV flag**: Kaspersky PDM:Exploit.Win32.Generic.nblk on `llama-server.exe` b13759 — likely to recur; recommend vendor allowlisting for CI runners ([#36145](https://github.com/ggml-org/llama.cpp/issues/36145)).

## 6. What This Means for Application Developers
- **Prompt cache hygiene**: if you run `llama-server` with disk prompt caching in multi-tenant environments, the 0600 change is a security win but verify your service user's permissions.
- **Multimodal pipelines**: `/apply-template` → `/completion` round-tripping now works with media markers — good news for staged prompt construction, but update any client that scrapes the marker string.
- **Structured output + tools**: the `tools` + `response_format` rejection (#35796) is the highest-impact server regression for agent frameworks like Codex CLI; track it if you rely on combined tool calls and JSON schema outputs.
- **Quantization caution**: if you produce MXFP4/E2M1-style GGUFs with IQ2/IQ3, validate DC behavior — the zero-mapping bias (#35179) can silently degrade output quality on sparse-weight models.
- **Speculative decoding**: MTP/draft-MTP on Qwen-family MoE still has open CUDA correctness and freeze issues (#33673, #32475); batch-invariance work (#32081) may eventually make greedy speculative paths deterministic, worth following if you depend on reproducible sampling.
- **Platform notes**: Hexagon NPU and OpenCL/Adreno paths remain the least stable — pin known-good builds for on-device deployments and prefer HIP/CUDA/Vulkan for production inference at this time.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-30

## Today's Highlights

The project is in the middle of a coordinated desktop-updater overhaul (PRs #21072–#21077), splitting update state, download bounding, and installer verification into discrete, reviewable pieces. Separately, PR #20883 proposes a significant scheduler change: defaulting to the *largest context window that fits in memory* rather than a fixed 4k/32k/256k ladder — directly addressing the long-standing complaint in issue #1005. No new releases shipped in the last 24h, but a large cluster of memory-accounting and VRAM-prediction bugs continue to dominate issue activity.

## Releases & Breaking Changes

No releases in the last 24h.

Two in-flight changes worth flagging for config-sensitive deployments:
- **PR #20883** — `server: use the largest context that fits in memory by default`. If merged, the effective `num_ctx` for a given model/GPU combination will change (example given: `gemma4:e4b` on 8 GB GPU going from 4k → 131k). Applications that relied on the old conservative default to bound memory should pin `num_ctx` explicitly. [ollama/ollama#20883](https://github.com/ollama/ollama/pull/20883)
- **PR #21075** — `app: respect update preferences during downloads and hidden startup`. Disabling auto-update now cancels in-flight downloads; behavior change for users who previously toggled the setting mid-download. [ollama/ollama#21075](https://github.com/ollama/ollama/pull/21075)

## New Model & Hardware Support

No new model or backend support landed today. Relevant ongoing items:
- **AMD RDNA4 (gfx1201)**: `gemma4:26b` (Q4_K_M) partial ROCm offload still segfaults in `ggml_backend_tensor_set` on RX 9070 16 GB — unresolved, needs more info. [ollama/ollama#16261](https://github.com/ollama/ollama/issues/16261)
- **Hybrid/SSM architectures (Qwen3.5/3.8, Qwen3-Next style)**: VRAM prediction over-counts KV cache 4–8x and ignores `OLLAMA_KV_CACHE_TYPE`, causing spurious evictions of runners loaded with `keep_alive=-1`. [ollama/ollama#19463](https://github.com/ollama/ollama/issues/19463)
- **MLX runner on macOS**: memory grows unbounded across many short conversations (23 GB → 70 GB in 13 min on a 64 GB Mac), triggering swap and 2–3x latency degradation. [ollama/ollama#19886](https://github.com/ollama/ollama/issues/19886)

## Performance & Optimization

- **Concurrent decode throughput regression**: with `OLLAMA_NUM_PARALLEL=4` and non-contiguous slots, decode throughput drops ~43% due to the bundled llama-server lacking a unified KV cache. Reporter suggests enabling `--kv-unified` by default when `NUM_PARALLEL > 1`. [ollama/ollama#20398](https://github.com/ollama/ollama/issues/20398)
- **Cold load regression (0.40.21 vs 0.40.19)**: direct-IO loader on DGX Spark, 81 GB MoE model (`qwen3.5:122b-a10b`) went from ~20–29 s to ~50–51 s. Issue closed, but worth tracking if you pin versions. [ollama/ollama#20219](https://github.com/ollama/ollama/issues/20219)
- **`OLLAMA_GPU_OVERHEAD` ignored** by the llama-server backend (`--fit` layer placement), so VRAM is no longer reserved as documented. [ollama/ollama#18679](https://github.com/ollama/ollama/issues/18679)

## Stability & Regressions

Ranked by severity:

1. **Scheduler deadlock (critical)**: pending load blocks forever in the eviction path when the eviction target is resurrected by a concurrent request. Reproduced on 0.31.1; logic unchanged on `main`. Every subsequent load request hangs. No fix PR visible. [ollama/ollama#17408](https://github.com/ollama/ollama/issues/17408)
2. **Corrupted blob served silently**: `loadModel`/`scheduleRunner` never verify blob digests on load — a damaged blob produces wrong output with no error. Distinct from the download-path issue (#17520). A fix PR exists for the *upload* path (**PR #21086**, `server: repair empty blob uploads`) but not yet for the load path. [ollama/ollama#20349](https://github.com/ollama/ollama/issues/20349) · [ollama/ollama#21086](https://github.com/ollama/ollama/pull/21086)
3. **Container memory misdetection**: Ollama reads `MemAvailable` from `/proc/meminfo` instead of respecting cgroup memory limits, leading to OOM-kills in constrained containers. [ollama/ollama#15474](https://github.com/ollama/ollama/issues/15474)
4. **Silent context truncation**: when token count exceeds context length, older messages are dropped with only a `slog.Debug` log — no user-visible signal. [ollama/ollama#14259](https://github.com/ollama/ollama/issues/14259)
5. **Windows autostart CWE-428**: unquoted autostart path breaks login when the user profile contains a space. [ollama/ollama#20671](https://github.com/ollama/ollama/issues/20671)
6. **macOS "Restart to update"** no-op for non-admin accounts (30 comments, most-discussed open issue). [ollama/ollama#11972](https://github.com/ollama/ollama/issues/11972)

## What This Means for Application Developers

- **Pin `num_ctx` explicitly** if PR #20883 merges — the default will become hardware-dependent, which is better for capability but worse for reproducibility across deployment targets.
- **Don't rely on `ollama ps` VRAM numbers** for capacity planning: they diverge from `rocm-smi` (issue #17251) and over-count KV cache for hybrid models (#19463). Budget headroom manually.
- **Concurrent-agent workloads should be wary of `OLLAMA_NUM_PARALLEL > 1`** until the unified-KV-cache issue (#20398) is addressed — expect ~2x throughput loss at 3+ concurrent requests.
- **Tool-calling agents**: truncation of tool calls is a known class of bug (#16648, #13864) — validate that command strings and arguments arrive intact rather than trusting the UI/CLI display.
- **Containerized deployments**: set memory limits with the cgroup misdetection in mind (#15474), or run with explicit `num_ctx` and `keep_alive` tuning to avoid OOM.
- **Watch the updater PR series (#21072–#21077)** if you ship Ollama.app to end users — update semantics (download bounding, atomic macOS bundle swap, Windows installer verification) are changing materially.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-30

## 1. Today's Highlights

Release activity is split between a new mainline cut (v1.116.0) and a patch on the LTS 1.108 line (v1.108.36), both with `cosign`-verifiable Docker images. Issue traffic is dominated by translation-layer bugs — Anthropic `/v1/messages` handling, Bedrock parameter passthrough, and streaming cost accounting — while a pair of P1-severity memory bugs (Rust bridge LRU cache leak, Usage page tag enumeration) drew early triage attention. On the PR side, a broad test-coverage sweep for Messages/Responses API param translation landed across Azure, OpenAI, Vertex, Bedrock, and Anthropic, and a GigaChat credential fix was backported across four release branches.

## 2. Releases & Breaking Changes

- **v1.116.0** — Mainline release. Docker image now ships with a `cosign` verification recipe pinning the `project-releaser` workflow identity. Release notes body is minimal (no enumerated changelog in the payload). [Release](https://github.com/BerriAI/litellm/releases)
- **v1.108.36** — Patch on the LTS/1.108 line, same signature verification story. [Release](https://github.com/BerriAI/litellm/releases)

No documented API or config breaking changes in either release payload. Note: v1.116.0 is where the P1 Rust-bridge memory leak ([#62262](https://github.com/BerriAI/litellm/issues/62262), reported on 1.115.0) and the SQS pre-acknowledge data-loss bug ([#62032](https://github.com/BerriAI/litellm/issues/62032)) are still live — verify before upgrading production pods.

## 3. New Model & Hardware Support

- **OpenAI `gpt-4o-transcribe` deprecation watch** — Upstream shutdown is **2027-02-26**; LiteLLM still routes to it and should migrate to `gpt-transcribe`. Tracking issue: [#62072](https://github.com/BerriAI/litellm/issues/62072).
- **Bedrock task budgets / AgentCore search** — Two open translation bugs mean newer Bedrock capabilities aren't fully wired: `output_config.task_budget` 400s on Invoke/Converse ([#62216](https://github.com/BerriAI/litellm/issues/62216)) and AgentCore search silently drops `search_domain_filter`, `filters`, and `userLocation` ([#62343](https://github.com/BerriAI/litellm/issues/62343)). Both tagged `lift:small`.
- No new CUDA/ROCm/Metal/quantization backend announcements in this window.

## 4. Performance & Optimization

- **Rust spend-counter engine** — A reported regression deletes local in-memory spend counters on Redis errors, effectively disabling budget enforcement during Redis outages (default `fail_closed_budget_enforcement: false`). This is a correctness-of-optimization problem worth watching: [#62379](https://github.com/BerriAI/litellm/issues/62379).
- **aiohttp transport latency** — Stopped upstreams can hang 40–137s before failover due to stale DNS cache; `AIOHTTP_TTL_DNS_CACHE=0` cuts failure to ~1.2s, `DISABLE_AIOHTTP_TRANSPORT=True` to ~0.09s. [#47481](https://github.com/BerriAI/litellm/issues/47481).
- **SpendLog row bloat** — `model_map_information` is ~65% of every `LiteLLM_SpendLogs` row; proposal to make it optional would materially reduce DB write amplification. [#41499](https://github.com/BerriAI/litellm/issues/41499).
- **Test infra** — PR [#62438](https://github.com/BerriAI/litellm/pull/62438) reuses the outer run's schema template in nested runs, saving ~35s of the 60–120s integration suite budget after the #62394 schema-per-run change.

## 5. Stability & Regressions (ranked by severity)

**P1 — Memory / availability**
- **Rust bridge LRU cache pins every historical `model_cost` dict** via `_Held(model_cost)`, causing ~35–45 MB growth per `POST /schedule/model_cost_map_reload`; OOMKills on 2Gi pods. Introduced in v1.115.0. [#62262](https://github.com/BerriAI/litellm/issues/62262) — *closed, verify fix landed in your build.*
- **Usage page can consume 10+ GB RAM** with many distinct request tags; four endpoints load all `LiteLLM_DailyTagSpend` tags unbounded. [#62360](https://github.com/BerriAI/litellm/issues/62360) — *open, no fix PR yet.*

**P1 — Data loss / correctness**
- **Rust callbacks-budgets deletes local counters on Redis errors**, permitting sequential and concurrent max_budget bypass during outages. [#62379](https://github.com/BerriAI/litellm/issues/62379) — *open.*
- **SQS logger acks events before send completes** — a failed flush (throttle/timeout/5xx) permanently drops the log with no retry. [#62032](https://github.com/BerriAI/litellm/issues/62032) — *closed.*

**P2 — Translation / routing**
- **MCP `tools/call` in flight loses response on SIGTERM** — graceful shutdown works for `/v1/chat/completions` and A2A but not SSE-based MCP. [#62295](https://github.com/BerriAI/litellm/issues/62295) — *closed.*
- **Native Gemini `generateContent` route never cooldowns failed deployments** — `model_info` not passed to logging, so 429'd deployments keep taking traffic. [#51404](https://github.com/BerriAI/litellm/issues/51404) — *closed.*
- **`/v1/messages` client `thinking.budget_tokens` not clamped** — strict Anthropic-compatible upstreams 400, then Claude Code silently drops to non-streaming. [#62018](https://github.com/BerriAI/litellm/issues/62018) — *open.*
- **Anthropic `tool_result` shape instability** — string vs one-element list content produces different blocks, breaking prompt-cache prefixes. [#62019](https://github.com/BerriAI/litellm/issues/62019) — *open.*
- **Bedrock Invoke/Converse drop `task-budgets-2026-03-13` beta** → 400 on `output_config.task_budget`. [#62216](https://github.com/BerriAI/litellm/issues/62216) — *closed.*
- **OpenTelemetry v2 span mislabels provider errors** as `ProxyException`; fix PR [#62418](https://github.com/BerriAI/litellm/pull/62418) preserves `RateLimitError` etc.
- **Fallback streaming records negative TTFT** — fallback inherits the failed deployment's first-token time; fix PR [#60444](https://github.com/BerriAI/litellm/pull/60444).

**P1/P2 — Router**
- **Latency-based routing only trains the first Router instance** in-process — subsequent routers pick at random. Fix PR [#61598](https://github.com/BerriAI/litellm/pull/61598).
- **One-deployment-per-group + `fallbacks` gives no circuit breaking** — every request during a primary outage burns 3 failed attempts (5–6s) before fallback. [#40405](https://github.com/BerriAI/litellm/issues/40405) — *closed.*

**Lower severity**
- `str.isdigit()` returns true for Unicode superscripts → unguarded `int()` `ValueError`. Fix under discussion: [#62037](https://github.com/BerriAI/litellm/issues/62037).
- DB-stored `litellm_settings.max_budget` not applied after proxy restart. [#36533](https://github.com/BerriAI/litellm/issues/36533).
- `/mcp-rest/tools/call` returns 500 (should be 400) on non-object `arguments`. [#62339](https://github.com/BerriAI/litellm/issues/62339) — *closed.*

## 6. What This Means for Application Developers

- **Upgrade with a canary if you run the Rust bridge or the Usage dashboard.** v1.116.0 ships alongside an unpatched P1 memory leak in the Rust model-capabilities cache and an unbounded tag enumeration in the Usage page. Both can OOM standard 2Gi pods. The Rust leak was reported against v1.115.0 — confirm the fix is in your target tag before rollout.
- **Treat Redis as a hard dependency for budget enforcement.** With `fail_closed_budget_enforcement: false` (the default), a Redis blip can silently disable max_budget. If you're multi-tenant, flip this to fail-closed or pin to a build with the [#62379](https://github.com/BerriAI/litellm/issues/62379) fix.
- **Streaming cost logs are estimates, not truth.** [#57795](https://github.com/BerriAI/litellm/issues/57795) proposes exposing whether a streamed call's logged cost used the provider's final usage block. Until then, reconcile client disconnects and upstream breaks against provider invoices out-of-band; don't trust the logged number for billing.
- **Anthropic-compatible upstreams: clamp `thinking.budget_tokens` yourself** to `1024 <= budget < max_tokens`. LiteLLM forwards it verbatim ([#62018](https://github.com/BerriAI/litellm/issues/62018)). Same story for `output_config.effort` — `drop_params` is only respected globally, not per-call/deployment ([#59635](https://github.com/BerriAI/litellm/issues/59635)).
- **Prompt-cache prefixes are fragile across Anthropic tool results.** Mixed string/list `content` in `tool` messages produces divergent `tool_result` shapes and cache misses ([#62019](https://github.com/BerriAI/litellm/issues/62019)). Normalize your tool-result payloads upstream.
- **MCP callers: plan for SIGTERM truncation.** In-flight `tools/call` requests don't get the graceful-shutdown window that `/v1/chat/completions` and A2A do. Use idempotency keys and client-side retries ([#62295](https://github.com/BerriAI/litellm/issues/62295)).
- **Multiple `Router` instances in one process is currently unsafe for latency routing.** If your app constructs more than one Router with latency-based strategy, only the first learns deployment latencies ([#61598](https://github.com/BerriAI/litellm/pull/61598)). Watch for the fix if you rely on this pattern.
- **CI/test authors**: the integration runner now rebuilds schema per run (#62394). Reuse the outer template ([#62438](https://github.com/BerriAI/litellm/pull/62438)) or your nested-run tests will intermittently time out.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-30

## 1. Today's Highlights
No releases landed in the last 24h, but maintainer danielhanchen pushed a dense batch of correctness fixes across training kernels (xFormers attention dropout gradients, `modules_to_save`/MoE expert training, Sesame CSM TTS on Transformers 5) and Studio model discovery. Activity remains dominated by AMD/ROCm regression reports: slow decode on multi-GPU Windows, Qwen4-35B-A3B load failures, and Vulkan performance losses. The PR queue is almost entirely Studio/Desktop polish from NilayYadav, indicating a stabilization phase rather than new feature work.

## 2. Releases & Breaking Changes
None. No new versions published in the last 24h.

## 3. New Model & Hardware Support
- **Sesame CSM (TTS)** training restored on Transformers 5 — LoRA no longer aborts at step 1, full fine-tuning now starts, and gradient accumulation applies uniform weighting across audio segments ([PR #28332](https://github.com/unslothai/unsloth/pull/28332)).
- **Studio model discovery**: safetensors models in subfolders now listed individually; chat models no longer hidden behind an adjacent image/video GGUF ([PR #28334](https://github.com/unslothai/unsloth/pull/28334)).
- **AMD Vulkan training** requested for fine-tuning workloads; no implementation yet ([Issue #11184](https://github.com/unslothai/unsloth/issues/11184)).
- **Strata engine** (MoE streaming, AMD) proposed as optional Studio inference backend, not a llama.cpp replacement ([Issue #16626](https://github.com/unslothai/unsloth/issues/16626)).

## 4. Performance & Optimization
- **Qwen4-35B-A3B on Windows/AMD**: default `--fit-target 512` yields 54–57 tok/s vs ~75 tok/s at 992 — tuning guidance needed ([Issue #24637](https://github.com/unslothai/unsloth/issues/24637)).
- **Multi-GPU GGUF decode on Windows**: ~12× slower (~7–9 tok/s vs ~90–110), GPUs stuck in P8 (210 MHz core / 405 MHz mem) during generation ([Issue #22281](https://github.com/unslothai/unsloth/issues/22281)).
- **llama.cpp fork b13171**: qwen4-35b slow decode reported ([Issue #23585](https://github.com/unslothai/unsloth/issues/23585)).
- **ROCm gfx1100 (RX 7900 XTX)**: shared-expert stream plan + GDN-conv alloc-deps cost 27%/12% on long prefill; two targeted fixes proposed ([Issue #23729](https://github.com/unslothai/unsloth/issues/23729)).
- **CI**: version-compat job now asks HF Hub once per model rather than per test, to avoid 18-min timeouts ([PR #28309](https://github.com/unslothai/unsloth/pull/28309)).

## 5. Stability & Regressions (by severity)
1. **Training correctness — attention dropout on xFormers**: forward/backward masks differ, producing wrong gradients; also one mask shared across heads and packed chats. Fix PR landed ([PR #28321](https://github.com/unslothai/unsloth/pull/28321)).
2. **Training correctness — `modules_to_save` / MoE experts with FastModel**: module-held weights silently frozen after setup and saved untrained. Fix PR landed ([PR #28319](https://github.com/unslothai/unsloth/pull/28319)).
3. **ROCm QLoRA crash on gfx1200 (RX 9060 XT, RDNA4)**: `HIP error: an illegal memory access` in three fused kernels; no SDPA kernel for this arch ([Issue #18403](https://github.com/unslothai/unsloth/issues/18403)).
4. **ROCm 7.14 / MI300X (gfx942)**: stride assertion in `_scaled_dot_product_flash_attention_backward`, MATH fallback required ([Issue #17548](https://github.com/unslothai/unsloth/issues/17548)).
5. **Windows freeze during QLoRA training** ([Issue #27081](https://github.com/unslothai/unsloth/issues/27081)).
6. **AMD GPU not detected in Desktop (gfx1201)** ([Issue #22093](https://github.com/unslothai/unsloth/issues/22093)).
7. **Studio admission slot leak**: chat slot held up to 20 min after client disconnect, blocking new chats while model idle. Fix PR landed ([PR #28228](https://github.com/unslothai/unsloth/pull/28228)).
8. **Desktop startup freeze** on Ubuntu/WebKit splash ([Issue #24580](https://github.com/unslothai/unsloth/issues/24580), closed); **WebKitWebProcess ~100% CPU** on long conversations ([Issue #27739](https://github.com/unslothai/unsloth/issues/27739)).
9. **Windows/ROCm**: Inkling-2-Mini-GGUF crashes `llama-server` (0xC0000409/0xC0000374) after ~100 tokens ([Issue #20480](https://github.com/unslothai/unsloth/issues/20480), closed).
10. **Disk card misreport** on immutable Linux (Bazzite): stats read-only OSTree root, shows 100% full ([Issue #27316](https://github.com/unslothai/unsloth/issues/27316), closed).
11. **Scanners flagging `transformers==5.13.1`** as blocked script — closed, likely a false positive ([Issue #18699](https://github.com/unslothai/unsloth/issues/18699)).

## 6. What This Means for Application Developers
- **Pin your training stack carefully**: the xFormers attention-dropout and `modules_to_save`/MoE bugs both trained silently with wrong or frozen weights. If you fine-tuned with dropout > 0 or `modules_to_save` on MoE experts on recent versions, validate your checkpoints against the merged fixes.
- **AMD remains the highest-risk backend**: RDNA4 (gfx1200/gfx1201), MI300X (gfx942), and gfx1100 all have open correctness or perf issues. Budget for MATH fallbacks and avoid default `--fit-target` values on Windows/ROCm without benchmarking.
- **Windows multi-GPU GGUF serving is not production-ready** at current clocks — plan for single-GPU or Linux if you need sustained decode throughput.
- **Studio is stabilizing, not expanding**: the PR batch is bug-fix-only; if you depend on Studio's chat/session semantics (slot admission, project file context, Side chat history), note that several long-standing correctness issues (stale context from removed files, slot leaks) were fixed today — worth upgrading once released.
- **GRPO numeric reward semantics changed**: `numeric_match` now evaluates `3^{16}` by value, not exponent ([PR #28291](https://github.com/unslothai/unsloth/pull/28291)). If you built RL rewards around the old behavior, re-baseline.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*