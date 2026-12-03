# AI Infrastructure Digest 2026-12-04

> Generated: 2026-12-03 20:57 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Ecosystem
**Date: 2026-12-04**

---

## 1. Ecosystem Overview

The AI infrastructure stack is consolidating around two fronts simultaneously: **stability hardening for production releases** (SGLang 1.0, Ollama 0.40.x, vLLM 0.28/0.29 lineage) and **architectural boundary shifts** between serving engines, frontends, and gateways. Across all six projects, no new releases shipped in the last 24 hours, yet issue/PR volume is high — a pattern that suggests teams are in the "trench work" phase: kernel parity, quantization coverage, and correctness fixes rather than headline features. Model bring-up cadence remains aggressive (Qwen4 in llama.cpp same-day, Molmo3 in Ollama, Gemini 4 Live in LiteLLM LTS), but the more consequential signals are in **gateway/frontend semantics** (vLLM's Rust frontend, SGLang's `api.v1` migration, LiteLLM's MCP auto-execution bug) and **hardware fragmentation** (ROCm, XPU, Ascend, SM120, GB10 all active). Regressions in long-decode correctness, embedding servers, and quantization load paths remain the top operational risk.

---

## 2. Activity Comparison

| Project | Issues (active/updated) | PRs (active/updated) | Release Status (24h) | Notable Tracker |
|---|---|---|---|---|
| **vLLM** | High (multiple RFCs + 9 ranked regressions) | High (kernel + frontend PRs) | None | #61024 Q4 roadmap |
| **SGLang** | High (1.0 tracker, coredump/flaky trackers) | High (NVIDIA/AMD/Ascend kernels) | None | #50045 1.0 release |
| **llama.cpp** | Moderate (13 ranked regressions) | High (internal ops, backends) | **b12969 (Qwen4)**, b12950/57, b12963 | #33000 internal ops |
| **Ollama** | High (issue-heavy, regression-skewed) | Moderate (Mojie/Molmo, Inkling-2) | None | #19927 DGX Spark freeze |
| **LiteLLM** | **93 issues updated/24h** | Moderate (budget enforcement cluster) | **v1.108.24 (LTS) + v1.112.1** | #37031 MCP auto-exec |
| **Unsloth** | 31 issues updated | **421 PRs updated** | None | #20432/#20480 ROCm crashes |

**Observations:**
- **LiteLLM is the only project with fresh releases** — and the only one advancing an LTS channel, signaling gateway-layer maturity expectations.
- **Unsloth's 421 PRs updated** is anomalous and likely reflects a rebase/sweep event, not 421 new contributions.
- **llama.cpp is the only project that shipped a new model architecture** in the window (Qwen4, b12969).

---

## 3. Model Support Race

| Model / Family | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---|---|---|---|---|---|---|
| **Qwen4** | — | — | ✅ **b12969 (full)** | — | — | — |
| **Qwen3.8-Flash-Next** | ✅ ROCm tracker | — | — | ✅ MLX prefix-cache bug | — | ✅ KV sizing fix (#21269) |
| **Inkling 2 / 2 Mini** | ✅ Intel XPU | ✅ SM120 FA4 | ✅ (drafter) | ✅ Metal speedup | — | ✅ (spec decode regression) |
| **GLM-5.2 / 5.3-Flash** | ⚠️ long-decode bug | ✅ FP8 W8A16 GEMM | — | — | — | — |
| **DeepSeek V4.1 / V3.2** | ✅ MI355X decode | ✅ DSA ShardQ prefill | ⚠️ conversion bugs | — | — | — |
| **Nemotron 3.5-Lightning** | ⚠️ NVFP4 regr. | — | ✅ OpenVINO | — | — | — |
| **Gemini 4 Live** | — | — | — | — | ✅ **LTS backport** | — |
| **Molmo3** | — | — | — | ✅ **merged** | — | — |
| **Muse Spark** | ✅ gfx942 tracker | ✅ trtllm_mha | — | — | — | — |
| **Fal FLUX 3.1** | — | — | — | — | ✅ cost-map | — |
| **EXL3 checkpoints** | ⚠️ accept-then-fail | ⚠️ accept-then-fail | — | — | — | ⚠️ Studio validation |

**Who's ahead:**
- **llama.cpp** leads on *breadth of native architecture bring-up* (Qwen4 same-day as transformers).
- **vLLM** leads on *hardware-vendor-specific model enablement* (Intel XPU Inkling 2, ROCm Qwen3.6, SM120 MoE).
- **SGLang** leads on *speculative decoding on novel accelerators* (Ascend 950 MTP/DSpark/DFlash).
- **LiteLLM** leads on *hosted-model billing coverage* — critical for gateways, less so for engines.

**Risk flag:** Two independent reports of engines (vLLM/SGLang in Unsloth Studio) **accepting EXL3 checkpoints, unloading the current model, then failing** — a load-path validation gap that is not unique to Unsloth.

---

## 4. Performance Frontier

Optimization effort is **unevenly distributed** across layers, with clear concentration zones:

| Area | Most Active | Representative Work |
|---|---|---|
| **Kernels (MoE/attention)** | vLLM, SGLang | Humming vs Marlin (#65560), ShardQ sparse-MLA (#67510), FP8 grouped GEMM SM120 (#66917) |
| **Quantization** | vLLM, Unsloth, llama.cpp | NVFP4/MXFP4 across NVIDIA+AMD; Q4/Q5/Q6 K-quants on AArch64 non-dotprod (#33374) |
| **KV cache / memory** | llama.cpp, SGLang, vLLM | MoE scratch-as-cache (#33473), disk-backed MoE host cache (#33248), hicache fast_file bug (#50535) |
| **Distributed serving** | vLLM, SGLang | K2(l)+K1(l+1) persistent kernel TP4 (#71677), MXFP4 expert re-placement gfx950 (#52811) |
| **Speculative decoding** | llama.cpp, Ollama, Unsloth | Vulkan K/V-rows FA (#33172), Inkling-2 Metal (#20127), DSpark regression (#21204) |
| **Frontend / gateway latency** | vLLM, SGLang, LiteLLM | Rust frontend render/derender (#65503/#67652), gRPC KV streaming (#54472), MCP cold-start 504s (#54715) |
| **Import/startup latency** | SGLang, LiteLLM | SGLang `from sglang` ~12s (#10492); LiteLLM OTel 5s hardcoded export (#38052) |

**Key insight:** The **highest-leverage optimizations in 2026-12 are not FLOPs-bound** — they are:
1. **Memory economics** (MoE expert residency, KV eviction, prefix-cache reuse)
2. **Frontend/tokenization overhead** (12s imports, 60–90s chat stalls, redundant render at ingress)
3. **Cross-backend parity** (Vulkan, Metal, ROCm all landing their own FA/quant paths)

Teams that benchmark only CUDA will miss where their production bottlenecks actually are.

---

## 5. Layer Positioning

| Project | Layer | Primary Function | Adjacent To |
|---|---|---|---|
| **vLLM** | **Serving engine (datacenter)** | High-throughput inference, PagedAttention, tensor/pipeline parallel | SGLang, TensorRT-LLM |
| **SGLang** | **Serving engine (datacenter)** | RadixAttention, structured generation, spec decode | vLLM, LMDeploy |
| **llama.cpp** | **Local / edge runtime** | GGUF inference, CPU+GPU+NPU, single-binary portability | Ollama (upstream), MLX |
| **Ollama** | **Local runtime (consumer)** | Wraps llama.cpp/MLX, model registry, simple API | llama.cpp, LM Studio |
| **LiteLLM** | **LLM gateway / proxy** | Unified API across providers, budgets, MCP, cost tracking | Portkey, Kong AI, Envoy AI Gateway |
| **Unsloth** | **Fine-tuning framework** | LoRA/QLoRA, memory-efficient training, Studio UI | Axolotl, PEFT, Torchtune |

**Boundary friction is the story of the day:**
- vLLM's **Rust frontend** and SGLang's **`api.v1` backend** both blur the engine/gateway line — gateways like `llm-d` are the direct competitors.
- Ollama sits *above* llama.cpp, but the MLX runner leak (#20130) and `embeddinggemma` load failure (#20129) show the abstraction is leaking.
- LiteLLM is the **only pure gateway** in this set, and its bugs (MCP auto-exec, budget no-ops) are precisely the ones that break *downstream* engines' clients.

---

## 6. Trend Signals

### 6.1 The frontend/gateway boundary is being redrawn
vLLM's Rust frontend parity target (render/derender sidecars, gRPC loopback) and SGLang's `api.v1` + gRPC KV streaming both move **tokenization, prompt rendering, and prefix-cache-aware routing into the engine**. Gateways that render at ingress today will pay redundant cost tomorrow. **Watch:** vLLM #65503/#67652/#71356, SGLang #45816/#55024/#54472.

### 6.2 Cross-frontend semantic drift is a real correctness risk
vLLM Python vs Rust frontends disagree on `tools` + `response_format` + `tool_choice="auto"` (#66858). LiteLLM's MCP auto-execution breaks Claude Code's client-side tools (#37031). **Agent developers must add cross-frontend contract tests**, not assume OpenAI-compatible means identical.

### 6.3 Quantization coverage is now a hardware-differentiator
NVFP4, MXFP4, MXFP6, FP8, INT4/INT8 are all being ported to SM120, gfx950, gfx12, GB10 in parallel. The **Humming-replaces-Marlin** proposal (#65560) is the single most consequential quantization roadmap item in this digest — it will affect every NVIDIA deployment using GPTQ/AWQ/FP8.

### 6.4 Long-decode correctness is under-tested
GLM-5.3-Flash degeneration (#56868), Nemotron-3.5 NVFP4 regression (#59770), SGLang Mamba/GDN memory leak (#54161), Ollama MLX prefix-cache leak (#19891), Unsloth DSpark slowdown (#21204) — **all manifest after hundreds of tokens, all silent**. Reasoning/agent workloads are the primary exposure. Application teams should benchmark *p95 output quality over long sessions*, not just first-token latency.

### 6.5 Windows + ROCm is not production-ready
Two independent `llama-server` crash reports (0xC0000374 / 0xC0000409) on RDNA 3.5 and Strix Halo, plus LiteLLM Cloud SQL `sslmode` breakage on 1.112.0. **If you ship on Windows+AMD, pin and stage.**

### 6.6 Budget/guardrail enforcement is finally real — expect traffic to drop
LiteLLM's PR cluster (#56063, #56069, #56074, #56065) converts previously silent no-op budget scopes (tags, projects, model-access groups, per-customer) into **enforced blocks**. Organizations that scoped budgets without realizing they were inert should reconcile before upgrading.

### 6.7 What agent/app developers should watch this week

| Priority | Action | Source |
|---|---|---|
| 🔴 P0 | Pin LiteLLM below MCP auto-exec bug, or disable server-side auto-exec | #37031 |
| 🔴 P0 | Don't upgrade Ollama on Apple Silicon if using `/api/embed` | #20129, #20130 |
| 🔴 P0 | Stage DGX Spark upgrades; keep 0.34.4 rollback | Ollama #19927 |
| 🟠 P1 | Benchmark long-decode quality on Blackwell W4A16 (GLM-5.3-Flash) | vLLM #56868 |
| 🟠 P1 | Add cross-frontend contract tests for tool/response_format | vLLM #66858 |
| 🟠 P1 | Track vLLM Rust frontend + SGLang `api.v1` for gateway strategy | vLLM #65503, SGLang #45816 |
| 🟡 P2 | Re-benchmark non-CUDA backends before assuming CUDA numbers | llama.cpp #33172, #33374 |
| 🟡 P2 | Audit budget scopes before upgrading LiteLLM | #56063, #56074 |

---

**Bottom line:** The ecosystem is in a **hardening and boundary-redrawing phase**, not a feature-velocity phase. The projects that win the next 12 months will be those that get *cross-layer semantics* right — frontend/engine/gateway contracts, quantization portability, and long-horizon correctness — rather than those that add the most model architectures. Application developers should treat today's digests as a **risk register**, not a roadmap: the highest-severity items are all silent-failure modes in production paths.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-04

## Today's Highlights

No new releases landed in the last 24h, but the issue/PR queue shows heavy activity around the **Rust frontend (`vllm-rs`) becoming a full parity target** for gateways and routers — with render/derender sidecars, gRPC loopback serving, and cross-frontend semantics disagreements (notably `tools` + `response_format` under `tool_choice="auto"`) now tracked as first-class RFCs. On the kernel side, **Humming is being positioned to replace Marlin across all NVIDIA architectures**, while ROCm optimization trackers (MI355X/gfx950, gfx12) continue to land MoE, attention, and quantization kernel work. Stability-wise, a **GLM-5.3-Flash long-decode degeneration bug** and a **Nemotron-3.5-Lightning NVFP4 ~16% decode regression on GB10** remain open with no merged fix.

---

## Releases & Breaking Changes

- **No releases in the last 24h.**
- **Envvar consolidation still en route** — [RFC #25700](https://github.com/vllm-project/vllm/issues/25700) proposes migrating attention backend, all2all kernel backend, KV cache layout flags from envvars to configs. Anyone currently setting these via environment variables should track this for forward-compatibility.
- **`--lm-head-config` RFC** — [#68711](https://github.com/vllm-project/vllm/issues/68711) proposes a single top-level flag replacing `draft_lm_head_quantization` in the speculative config and `lm_head` patterns in `quantization_config.target`. Not landed; interface change to watch.
- **Cross-frontend semantics change risk** — [#66858](https://github.com/vllm-project/vllm/issues/66858): Python and Rust frontends currently **disagree** on how `tools` + `response_format` behave under default `tool_choice="auto"`. If gateways route across both frontends, behavior may diverge today.

---

## New Model & Hardware Support

- **Intel XPU: Inkling 2 (text, DSpark, vision)** — [PR #71263](https://github.com/vllm-project/vllm/pull/71263) adds a Triton-only path for `Inkling2ForConditionalGeneration` / `Inkling2LoopForConditionalGeneration` on XPU, avoiding the CUDA-only `nvidia/` path that fails at config/load/Triton launch.
- **FP8 indexer for Nemotron Shortcut SDSA** — [PR #71065](https://github.com/vllm-project/vllm/pull/71065) adds FP8 (E4M3) keys + queries alongside BF16 and NVFP4, requiring FlashInfer ≥0.7.7.
- **SM120 CUTLASS FP8 grouped GEMM for MoE (opt-in)** — [PR #66917](https://github.com/vllm-project/vllm/pull/66917) enables FP8 MoE with per-token/per-channel scales (e.g. compressed-tensors FP8-dynamic) on RTX 5090 / RTX PRO 6000 / DGX Spark.
- **ROCm: Qwen3.6-35B-A3B BF16 AITER MoE on gfx12/RDNA4** — [PR #52869](https://github.com/vllm-project/vllm/pull/52869), gated behind `VLLM_ROCM_USE_AITER=1` and `VLLM_ROCM_USE_AITER_MOE=1`.
- **Beam DFlash2 split-KV drafter attention on ROCm** — [PR #69714](https://github.com/vllm-project/vllm/pull/69714) adds a model-local `BEAM_DFLASH2_SPLIT_KV` backend replacing `ROCM_ATTN` prefix-prefill for that drafter.
- **Humming vs Marlin** — [#65560](https://github.com/vllm-project/vllm/issues/65560) tracks replacing Marlin (SM80-era, no Hopper/Blackwell-specific paths) with Humming across INT4/INT8 GPTQ/AWQ, FP8, MXFP8, MXFP4, NVFP4, MXFP6.

---

## Performance & Optimization

- **DeepSeek-V4.1 mono decode on MI355X (TP4)** — [PR #71677](https://github.com/vllm-project/vllm/pull/71677) extends the K2(l)+K1(l+1) merged persistent kernel (#65461) from TP8 to TP4, saving launch gap and K1 startup per merged layer boundary.
- **wvSplitK packed BF16 dot on gfx950** — [PR #69142](https://github.com/vllm-project/vllm/pull/69142) fixes tile-table routing so `YTILE 3/4` shapes fall back correctly when `M % tile != 0`.
- **ROCm AITER FA FP8-query prefill attention** — [PR #67145](https://github.com/vllm-project/vllm/pull/67145): with FP8 KV cache, chunked-prefill extend attention currently gathers/dequantizes the prefix to BF16 per chunk; this uses `use_prefill_query_quantization` to avoid that, targeted at long-prefix prefill cost.
- **HiSparse: token-sharded sparse-MLA prefill under TP** — [PR #67510](https://github.com/vllm-project/vllm/pull/67510) introduces ShardQ across all ShardQ-capable sparse-MLA backends.
- **Nemotron Shortcut GDP: remove GPU syncs from ragged MTP verify** — [PR #71316](https://github.com/vllm-project/vllm/pull/71316) unblocks the CPU on ragged verify steps and makes them CUDA-graph capturable.
- **Inkling 2 Mini SM120 prefill fusion** — [PR #70466](https://github.com/vllm-project/vllm/pull/70466) fuses rank-64 up-projection with gate/message blend; RMSNorm then reads a 2,304-value FP32 row per token/stream instead of writing 4,608 FP32 gate values first.
- **ROCm optimization trackers** — [Qwen3.8-Flash-Next on MI355X #59575](https://github.com/vllm-project/vllm/issues/59575) (GatedDeltaNet, QuerySparse Attention, MXFP4 MoE) and [Muse Spark Open PTPC-FP8 on gfx942 #64018](https://github.com/vllm-project/vllm/issues/64018).
- **ViT Full CUDA Graph tracker** — [#38175](https://github.com/vllm-project/vllm/issues/38175) for multimodal models (Qwen3-VL, Qwen3.5, GLM-V, Kimi K2.5), where the ViT forward launches many small kernels.

---

## Stability & Regressions

Ranked by severity:

1. **GLM-5.3-Flash long-decode degeneration** — [#56868](https://github.com/vllm-project/vllm/issues/56868), VLLM 0.28.1rc1 + FlashInfer 0.6.18 + Torch 2.13.0+cu130, 1× B300, W4A16, TP=1. Accumulated reasoning decode degrades output quality. **No linked fix PR.** Highest impact for long-agent/reasoning workloads on Blackwell.
2. **Nemotron-3.5-Lightning NVFP4 decode ~16% slower on GB10/SM121 since v0.29.0** — [#59770](https://github.com/vllm-project/vllm/issues/59770). Not recovered in v0.30.0 or nightly. **No fix PR.** Same hardware class as the SM120 FP8 MoE work above.
3. **Sparse-MLA (DSA) on SM80/A100 hard-fails at engine init** — [#66960](https://github.com/vllm-project/vllm/issues/66960). Since the Triton fallback removal, DeepSeek-V3.2 / GLM-5.x `use_sparse=True` models have no selectable backend on A100. **Related fix PR:** [#61774](https://github.com/vllm-project/vllm/pull/61774) addresses a non-power-of-two split-K reduction (512 NoPE + 64 RoPE) in the ROCm sparse MLA path — check whether an equivalent Ampere path is tracked.
4. **Async scheduling: stateful logits processors see `-1` placeholders** — [#52461](https://github.com/vllm-project/vllm/issues/52461). `logitsprocs_need_output_token_ids` only counts CLI custom processors, so processors reading `output_token_ids` get placeholders. Scheduling-logic bug, affects correctness of guided/constrained decoding under async scheduling.
5. **gemma4_unified w4a16-ct load failure** — [#71394](https://github.com/vllm-project/vllm/issues/71394): `Expected hidden_size 3840, found 256`. 4× L4, TP=4. Loader bug on a multimodal + quantized checkpoint.
6. **ROCm FlexAttention paged-mask BF16 divergence** — [#66460](https://github.com/vllm-project/vllm/issues/66460): paged FlexAttention differs from contiguous by 1 BF16 ULP on gfx950 with Qwen3 head_dim=128. Low numeric impact but non-determinism across backends.
7. **boto3 installed-but-unusable aborts architecture resolution for every model** — [#54153](https://github.com/vllm-project/vllm/issues/54153). aarch64; opt-dep import failure cascades into model arch resolution.
8. **Long-prefill decode starvation on 2× GB10** — [#62574](https://github.com/vllm-project/vllm/issues/62574): 100k-token prefill repeatedly starves concurrent short requests even with P/D interleaving; also documents a 4×98k-prefill OOM boundary with DeepSeek-V4-Flash-0731 (MoE + sparse MLA).
9. **CI flake: schemathesis SSE schema test** — [PR #71593](https://github.com/vllm-project/vllm/pull/71593) pins schemathesis 4.27.5 so streamed line separators stay in one SSE event.

---

## What This Means for Application Developers

- **Gateway/router authors: the Rust frontend is now your integration surface.** Watch [#65503](https://github.com/vllm-project/vllm/issues/65503) (`vllm.Render` for completions/Anthropic Messages/Responses with lowered generation params), [#67652](https://github.com/vllm-project/vllm/issues/67652) (derender + client JSON/SSE envelopes), and [#65502](https://github.com/vllm-project/vllm/issues/65502) (trusted forwarded prompt token IDs for prefix-cache-aware routing). Today, without token forwarding, gateways that render at ingress pay a redundant render+tokenize on the worker. **Do not rely on `tools` + `response_format` + `tool_choice="auto"` behaving identically across Python and Rust frontends** until [#66858](https://github.com/vllm-project/vllm/issues/66858) resolves.
- **gRPC loopback serving is coming** — [#71356](https://github.com/vllm-project/vllm/issues/71356) completes `GrpcLlm` (`--remote-generation-url`), letting `vllm-rs` act as a stateless frontend sidecar in front of an external gateway. Relevant if you're building a multi-tier routing topology.
- **Sampling param completeness over gRPC** — [#67552](https://github.com/vllm-project/vllm/issues/67552) adds `repetition_detection` and `extra_args` to `vllm.Inference.GenerateRequest`; the Rust generate route already accepts full `SamplingParams`, but gRPC callers currently can't express them all.
- **RL practitioners**: LoRA lifecycle and correctness for rollout remain the top pain point. Track [#70525](https://github.com/vllm-project/vllm/issues/70525) (LoRA for RL post-training — load adapters from in-memory, and remaining gaps), [#54477](https://github.com/vllm-project/vllm/issues/54477) (direct weight reload rev 2; rev 1 caused silent errors in MLA absorbed weights and bypassing loaders), and [#69590](https://github.com/vllm-project/vllm/issues/69590) (fault tolerance: detect dead/hung/dirty replicas, safe retry, with optional `/v1/fault_tolerance/status`).
- **If you run reasoning-heavy agents on Blackwell + W4A16**: track [#56868](https://github.com/vllm-project/vllm/issues/56868) before scaling GLM-5.3-Flash long-decode workloads — silent quality degradation is worse than a crash.
- **If you run NVFP4 on GB10/SM121**: benchmark against v0.28.x before upgrading past v0.29.0; the ~16% decode regression in [#59770](https://github.com/vllm-project/vllm/issues/59770) has not recovered.
- **Q4 2026 roadmap** — [#61024](https://github.com/vllm-project/vllm/issues/61024) aggregates per-SIG priorities; useful for planning which features land before your next infra refresh.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-04

## Today's Highlights
No new releases landed in the last 24h, but activity is heavily concentrated on **stability hardening for the SGLang 1.0 release** ([#50045](https://github.com/sgl-project/sglang/issues/50045)) and **CI/infrastructure debt**: the CUDA coredump tracker ([#26340](https://github.com/sgl-project/sglang/issues/26340)) and flaky-test tracker ([#42752](https://github.com/sgl-project/sglang/issues/42752)) dominate comment volume. On the positive side, nightly Docker image publishing has been broken since 2026-11-22 due to dead build runners ([#53341](https://github.com/sgl-project/sglang/issues/53341)), and multiple speculative-decoding and MoE kernel PRs are converging for NVIDIA, AMD, and Ascend silicon.

## Releases & Breaking Changes
No new releases in the last 24h. However, the **SGLang 1.0 Release Tracker** ([#50045](https://github.com/sgl-project/sglang/issues/50045)) signals upcoming API/config changes: silent configuration fallbacks will be converted to explicit errors, and a 1.x compatibility policy is being defined. Upgrading from 0.5.x is expected to require changes — application developers should track the upgrade notes before adopting 1.0.

## New Model & Hardware Support
- **Ascend 310P (Atlas 300I Duo)**: experimental NPU backend proposal ([#54960](https://github.com/sgl-project/sglang/issues/54960)) — outside the current NPU backend scope.
- **Ascend 950 (arch35)**: speculative decoding (MTP/DSpark/DFlash) on hybrid Gated Delta Net models wired with fused GDN verify/commit and Mamba conv ops ([PR #53779](https://github.com/sgl-project/sglang/pull/53779)).
- **Intel XPU**: Paged-experts extension RFC for Lookahead Expert Scheduling and SSD tier offload on iGPUs ([#46520](https://github.com/sgl-project/sglang/issues/46520)).
- **NVIDIA SM120 (RTX PRO 6000/5090/DGX Spark)**: FA4 relative-bias loading reworked with `ldmatrix` for Inkling-2-Mini ([PR #55118](https://github.com/sgl-project/sglang/pull/55118)).
- **AMD gfx1250 (MI45x)**: separate AITER pin tracking issue opened ([#47562](https://github.com/sgl-project/sglang/issues/47562)).
- **Physical AI / Robotics**: SGLang Diffusion roadmap for VLA and world-action model serving ([#53203](https://github.com/sgl-project/sglang/issues/53203)).

## Performance & Optimization
- **GLM-5.2-FP8 block-quant W8A16 GEMM** for small-M decode projections (fused qkv_a, q_b, o_proj) on SM10x, with TP4/TP8 tuned configs ([PR #45862](https://github.com/sgl-project/sglang/pull/45862)).
- **DeepSeek DSA prefill attention** split by rows across head-sharded ranks (ShardQ) to cut redundant top-k KV reads at DCP8 ([PR #53167](https://github.com/sgl-project/sglang/pull/53167)).
- **AMD gfx950 MXFP4 expert re-placement** reduces TP=EP collective wait on slowest rank; 13–1x% per-layer skew reported ([PR #52811](https://github.com/sgl-project/sglang/pull/52811)).
- **Muse Spark**: `trtllm_mha` reported ~12% faster than default FA3 on H200 (TP8/EP8, FP8 KV, DFLASH) ([#51865](https://github.com/sgl-project/sglang/issues/51865)); Marlin M-block cap for small batches under EP ([#51866](https://github.com/sgl-project/sglang/issues/51866)).
- **AMD linear-attention**: fused FlyDSL GDN prefill backend proposed ([PR #44103](https://github.com/sgl-project/sglang/pull/44103)).
- **FlashInfer autotune v2 managed store** extended to DP attention ([PR #54840](https://github.com/sgl-project/sglang/pull/54840)).
- **Import latency**: still a high-priority good-first-issue; `from sglang...` takes ~12s on H100 ([#10492](https://github.com/sgl-project/sglang/issues/10492)).

## Stability & Regressions
Ranked by severity:

1. **Nightly Docker images not published since 2026-11-22** ([#53341](https://github.com/sgl-project/sglang/issues/53341)) — build runners `moirai-a10-runner-0` / `labubu` stopped picking up jobs; no fix PR yet. High operational impact.
2. **Hybrid Mamba/GDN embedding server leaks device memory outside the KV pool** (v0.5.23), only restart reclaims it ([#54161](https://github.com/sgl-project/sglang/issues/54161)) — no repro, no fix yet.
3. **`--attention-backend flashmla` crashes on non-MLA models** with `AttributeError: 'ModelConfig' object has no attribute 'kv_lora_rank'` ([#54851](https://github.com/sgl-project/sglang/issues/54851)) — needs a guard.
4. **EAGLE/EAGLE3 on OPT crashes**: `'OPTModel' object has no attribute 'embed_tokens'` ([#54854](https://github.com/sgl-project/sglang/issues/54854)).
5. **CUDA-coredump tracker** ([#26340](https://github.com/sgl-project/sglang/issues/26340)) still auto-collecting failures; 410 comments — indicates sustained GPU-side crash activity.
6. **AMD RDNA determinism startup failure**: batch-invariant matmul needs 99 KB LDS vs 64 KB available on gfx1151 ([#48968](https://github.com/sgl-project/sglang/issues/48968)).
7. **hicache fast_file reuses space reserved by pending writes** ([#50535](https://github.com/sgl-project/sglang/issues/50535)) — potential correctness hazard, fix PR not referenced.
8. **CI flakiness on main**: `test_tree_attention.py` `AttributeError: FlashAttentionBackend has no attribute device_capability` ([#55026](https://github.com/sgl-project/sglang/issues/55026), already closed with matching test fix [#55119](https://github.com/sgl-project/sglang/pull/55119)); removed `page_interleave_shard_size` patch breaks `test_storage_inventory` ([PR #55117](https://github.com/sgl-project/sglang/pull/55117)).
9. **Multimodal media cache_salt wipe** ([#54592](https://github.com/sgl-project/sglang/issues/54592)) — fixed by [#54426](https://github.com/sgl-project/sglang/pull/54426).
10. **Decode starvation under chunked-prefill + spec decode** ([#32549](https://github.com/sgl-project/sglang/issues/32549)) — closed as inactive; may still affect strict prefill-first setups.

## What This Means for Application Developers
- **Avoid `--attention-backend flashmla` on non-MLA models** until [#54851](https://github.com/sgl-project/sglang/issues/54851) is fixed; the crash occurs at config resolution.
- **EAGLE/EAGLE3 users on OPT checkpoints** should pin to a known-good version or hold off until [#54854](https://github.com/sgl-project/sglang/issues/54854) lands.
- **Mamba/GDN embedding workloads**: monitor RSS/VRAM and schedule periodic restarts until [#54161](https://github.com/sgl-project/sglang/issues/54161) is resolved — the leak is outside the KV pool so cache metrics won't reveal it.
- **Don't rely on nightly Docker images** for staging environments right now; use tagged releases until [#53341](https://github.com/sgl-project/sglang/issues/53341) is cleared.
- **If implementing gateways like `llm-d`**, note the ongoing migration to a shared `api.v1` backend ([#45816](https://github.com/sgl-project/sglang/issues/45816), [#55024](https://github.com/sgl-project/sglang/issues/55024)) and new KV-cache event streaming over gRPC ([PR #54472](https://github.com/sgl-project/sglang/pull/54472)) — these reduce side-channel transports for KV-aware routing.
- **Performance gains to watch**: W8A16 small-M GEMM for GLM-5.2-FP8 decode and DSA ShardQ prefill, both landing soon for NVIDIA SM10x-class hardware.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-04

## 1. Today's Highlights

Qwen4 support landed in `b12969` (#33626), matching the upstream transformers PR — a rare same-day architecture bring-up. In parallel, `ggml` gained a new **internal op** mechanism (#33000), giving backends a way to expose ops that have no `ggml_` API surface, with CUDA follow-up already merged in `b12957` (#33600). On the performance side, Vulkan picked up K/V-rows Flash Attention support (#33172) and Hexagon landed a double-buffered-DMA 5×5 depthwise conv kernel (#32979).

---

## 2. Releases & Breaking Changes

- **b12969** — `model: qwen4` ([#33626](https://github.com/ggml-org/llama.cpp/pull/33626)). New architecture added end-to-end (conversion + runtime). Note: conversion round-trip for Qwen4 is freshly landed; see stability section for related embedding bugs on the broader Qwen family.
- **b12950 / b12957** — `ggml: add internal ops` ([#33000](https://github.com/ggml-org/llama.cpp/pull/33000)) plus `CUDA: add internal ops` ([#33600](https://github.com/ggml-org/llama.cpp/pull/33600)). Internal ops are identified by a string in `userdata` and have no `ggml_` function and are not part of the public API — **no source-level breakage for users**, but custom backend authors should be aware that op dispatch now has a second path.
- **b12963** — CORS fix ([#33602](https://github.com/ggml-org/llama.cpp/pull/33602)): with multiple `--cors-origins`, `Access-Control-Allow-Origin` previously echoed the whole comma-separated list, which browsers reject. The server now replies with the requesting origin. **Behavior change for anyone with multiple CORS origins configured** — this is a fix, not a regression, but verify your browser clients after upgrading.

---

## 3. New Model & Hardware Support

- **Qwen4** — full conversion + inference support ([#33626](https://github.com/ggml-org/llama.cpp/pull/33626)), landed in b12969.
- **Spark2.5 / Spark-X2.6 DSpark drafts** — conversion and inference PR open ([#31372](https://github.com/ggml-org/llama.cpp/pull/31372)).
- **OpenVINO** — updated to OV 2026.5 with mtmd (multimodal) support, recurrent cache replay graphs, and host USM for 4-D KV on integrated GPUs ([#33505](https://github.com/ggml-org/llama.cpp/pull/33505), landed as b12948). Follow-up PR adds Q2_0 (ternary) weight support, Nemotron 3.5 Lightning, LFM3, Falcon-H1 multi-sequence Mamba, and Bonsai 2, plus NPU host gather for large embedding tables ([#33579](https://github.com/ggml-org/llama.cpp/pull/33579)).
- **Vulkan** — K/V-rows support in Flash Attention ([#33172](https://github.com/ggml-org/llama.cpp/pull/33172)), with explicit RDNA4 prefill handling and a separate shader instance for cm2 kv rows to avoid an Nvidia slowdown.
- **AArch64 CPU** — Q4/Q5/Q6 K-quant kernels for non-dotprod targets (e.g. Cortex-A53), Apple excluded ([#33374](https://github.com/ggml-org/llama.cpp/pull/33374)).
- **Hexagon** — 5×5 stride-1 pad-2 dilation-1 depthwise conv via HVX + double-buffered DMA ([#32979](https://github.com/ggml-org/llama.cpp/pull/32979)); kernel relocation into a separate file ([#32982](https://github.com/ggml-org/llama.cpp/pull/32982)). `test-backend-ops -b HTP0 -o CONV_2D_DW` passes 13/13 on HTP0 v81.

---

## 4. Performance & Optimization

- **Metal quantized FA head-size restriction** ([#33534](https://github.com/ggml-org/llama.cpp/pull/33534), b12951): quantized K/V branches address the cache in whole quantization blocks relative to the head start, so the quantized FA kernels are now removed for head sizes not divisible by the block size. This is a correctness-driven narrowing — check whether your model's head dim is affected before enabling quantized KV on Metal.
- **Vulkan pool1d subgroup shader** ([#33221](https://github.com/ggml-org/llama.cpp/pull/33221)): previously one GPU thread looped the pooling window, bottlenecking models with wide pool1d (Mellum 2.1 Instruct cited). Closure pending.
- **CUDA/ROCm RDNA3 MMQ** ([#31751](https://github.com/ggml-org/llama.cpp/pull/31751)): `#pragma unroll 1` on the inner K loop avoids register spills at `J=32` for Q8_0-layout MMQ on gfx1100 (W7800). Accumulation order and tile selection preserved.
- **CUDA D256 FlashAttention on RDNA** ([#31761](https://github.com/ggml-org/llama.cpp/pull/31761)): `nbatch_K` 64→128, launch-bounds occupancy hint 8→6, halving K/V staging passes for two-column tiles.
- **MoE cache from prefill scratch** ([#33473](https://github.com/ggml-org/llama.cpp/pull/33473)): proposes reusing the large prefill compute buffer as decode-time MoE cache. Concrete motivation: `-ub 8192` on Qwen3.8 reserves ~3.8 GB for expert weights that sits idle during decode when experts are host-resident (`-cmoe`/`-ncmoe`).
- **Disk-backed MoE host cache** ([#33248](https://github.com/ggml-org/llama.cpp/pull/33248)): builds the `GGUF → host cache → device cache` hierarchy for routed experts.
- **Graph arenas per topology** ([#31156](https://github.com/ggml-org/llama.cpp/pull/31156)): addresses rebuild/re-split/re-allocate churn in `llama_context` when ubatch shapes change between speculative decoding verify steps and multi-sequence hybrid-memory runs.

## 5. Stability & Regressions

Ranked by severity:

1. **`attention_bias=true` checkpoints fail to load** for qwen3, qwen3moe, olmo2, arcee, smollm3, command-r — `attn_output.bias` is never created ([#33594](https://github.com/ggml-org/llama.cpp/issues/33594), open, 2 comments). Broad architecture coverage; no fix PR visible yet.
2. **Qwen2-MoE tied-embedding load failure** (`output.weight` not found) plus `mlp_only_layers` conversion failure ([#33593](https://github.com/ggml-org/llama.cpp/issues/33593), open).
3. **DeepSeek-V2/V3 conversion correctness** — `topk_method`, `rope_interleave`, and HF-native sigmoid gating ignored; YaRN scale applied twice when mscale keys are absent ([#33501](https://github.com/ggml-org/llama.cpp/issues/33501), open). Silent numerical wrongness rather than a crash.
4. **ROCm load deadlock** — loading large models on machines with more VRAM than system RAM locks up (Ryzen 4600 + 7900 XT, 16 GB RAM, no swap; Ministral 3 14B Q8_0) ([#33491](https://github.com/ggml-org/llama.cpp/issues/33491), open).
5. **ggml-hrx deadlock in cleanup path on Windows**, affecting all binaries ([#33580](https://github.com/ggml-org/llama.cpp/issues/33580), open, reported today).
6. **Metal prefill ~3% slower with `--spec-type draft-dflash2`** since #30139, regressed at b12845, still present at b12867 ([#33399](https://github.com/ggml-org/llama.cpp/issues/33399), open on M5 Max).
7. **Vulkan 64B alignment assertion** with Inkling-2-Mini + DSpark drafter at `-ngld 99` ([#33228](https://github.com/ggml-org/llama.cpp/issues/33228), open).
8. **Vulkan `prompt_save` assertion** — "tensor not allocated" on cached-slot reuse; CPU backend unaffected ([#33325](https://github.com/ggml-org/llama.cpp/issues/33325), closed).
9. **Gemma 4 tool-call grammar rejects JSON-quoted values**, causing the model to loop to `max_tokens` with `finish_reason: "length"` and no tool call ([#32561](https://github.com/ggml-org/llama.cpp/issues/32561), open). High relevance for agent builders.
10. **deepseek4 / qwen4exp abort when embeddings are enabled** — `n_embd_out` is `hc_mult * n_embd` but `t_embd` is `n_embd` wide ([#32036](https://github.com/ggml-org/llama.cpp/issues/32036), open). Relevant to the freshly-landed Qwen4 support.
11. **Intel hybrid CPU decode 30–45% slower** with GCC ≥14 OpenMP builds, root-caused to libgomp setting spin count to 1 ([#31516](https://github.com/ggml-org/llama.cpp/issues/31516), open, stale).
12. **SYCL Xe3 (Panther Lake) decode hang** in `ggml_backend_sycl_synchronize` unless `GGML_SYCL_USE_ASYNC_MEM_OP=0` ([#31547](https://github.com/ggml-org/llama.cpp/issues/31547), open).
13. **CUDA TOP_K alloc-size cache bug in RPC** — the alloc-size key omits src tensors, so an expanded op (e.g. Metal TOP_K, CUDA/Metal FLASH_ATTN_EXT) can reuse a stale entry for a larger tensor ([#33611](https://github.com/ggml-org/llama.cpp/pull/33611), closed with fix).

---

## 6. What This Means for Application Developers

- **Qwen4 is usable now but young.** If you're integrating it, do it behind a flag and watch [#32036](https://github.com/ggml-org/llama.cpp/issues/32036) — embeddings mode aborts on this family. Same caveat applies to any `attention_bias=true` checkpoint ([#33594](https://github.com/ggml-org/llama.cpp/issues/33594)); verify load before wiring into production.
- **Tool-calling reliability has an open edge.** The Gemma 4 grammar issue ([#32561](https://github.com/ggml-org/llama.cpp/issues/32561)) produces a `finish_reason: "length"` with no tool call rather than an error — your agent loop needs a hard cap and a retry path, not just a parse check.
- **Multi-origin CORS deployments need a redeploy.** The b12963 fix is correct browser behavior, but if you were previously relying on the (broken) comma-separated echo, re-test your frontends after upgrading from any build prior to b12963.
- **MoE memory economics are improving.** The scratch-as-MoE-cache proposal ([#33473](https://github.com/ggml-org/llama.cpp/pull/33473)) and the disk-backed host cache ([#33248](https://github.com/ggml-org/llama.cpp/pull/33248)) both target the same practical constraint — the gap between prefill-sized compute buffers and decode-time expert residency. Worth tracking if you serve large MoE models on constrained VRAM.
- **Backend parity is the recurring theme.** Internal ops (#33000), Vulkan K/V rows (#33172), Metal bf16 K/V + kv_rows fixes ([#33608](https://github.com/ggml-org/llama.cpp/pull/33608)), and RDNA-tuned MMQ/FA kernels all push the same direction: if you're on non-CUDA hardware, re-benchmark on your target backend rather than assuming CPU/CUDA numbers transfer.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-04

## Today's Highlights
No new releases shipped in the last 24h, but issue traffic is heavy and skews toward **regressions in the 0.40.x line**: an MLX runner leak on Apple Silicon (#20130) and an `embeddinggemma` tensor-count failure (#20129) both landed today, alongside two high-upvote long-running hardware asks (AMD Ryzen NPU #5186, Intel OpenVINO #2169) that resurfaced in the update queue. On the fix side, a community PR (#20116) targets the small-GPU `--fit` free-VRAM issue, and Mojie/Molmo3 work (#20126, #20131) plus an Inkling-2-Mini Metal speedup (#20127) are moving through review.

## Releases & Breaking Changes
No releases in the last 24h.

Notable ongoing migration friction (not a release, but version-skew behavior):
- Upgrading **0.34.4 → 0.40.18** on NVIDIA DGX Spark (GB10) is reported to cause system-wide instability and full-freeze across multiple models, not just `inkling-2-mini` — [#19927](https://github.com/ollama/ollama/issues/19927)
- **YaRN added to qwen3.5 in v0.40.15** is breaking older/limited self-hosted setups; request to make it optional or allow older revision downloads — [#20134](https://github.com/ollama/ollama/issues/20134)

## New Model & Hardware Support
- **Molmo3**: grounding support being added server-side ([PR #20131](https://github.com/ollama/ollama/pull/20131)) and a Molmo3 entry added to MLX ([PR #20126](https://github.com/ollama/ollama/pull/20126)) — both closed/merged as of today.
- **Intel iGPU (Vulkan)**: PR enabling Vulkan out-of-the-box for Ultra Series 1+ (MTL+) integrated GPUs, gated on driver/Mesa versions, falling back to dGPU when present — [PR #19568](https://github.com/ollama/ollama/pull/19568)
- **AMD Ryzen NPU**: long-standing feature request (147 👍) for Linux/Windows NPU support still open — [#5186](https://github.com/ollama/ollama/issues/5186)
- **Intel OpenVINO**: request to auto-default to OpenVINO on Intel CPUs/GPUs (95 👍) still open — [#2169](https://github.com/ollama/ollama/issues/2169)

## Performance & Optimization
- **Inkling-2-Mini on Metal**: PR folds small convolutions into attention output, runs router top-k in one launch, tunes expert decode per GPU generation, and moves top-k sampling to a 4-bit scoring pass with exact recompute for leading candidates — [PR #20127](https://github.com/ollama/ollama/pull/20127)
- **Small-GPU VRAM fit**: fix scales llama-server's free-memory target on small cards. Repro numbers: `qwen2.5-coder:7b-instruct-q3_K_M` at ctx 4096 loaded 22/29 layers at **8.5 tok/s**; forcing all layers on GPU hit **13.1 tok/s** (~1.5×) on a 4 GB card where the default 1024 MiB reserve is 25% of VRAM — [PR #20116](https://github.com/ollama/ollama/pull/20116), issue [#20114](https://github.com/ollama/ollama/issues/20114)

## Stability & Regressions
Ranked by severity:

1. **MLX runner leak — untracked process holds 99–145 GB until macOS kills it.** Scheduler stops an MLX runner but the subprocess never exits; `ollama ps` / `/api/ps` no longer list it. Repro on 96 GB Apple Silicon, 0.40.19 (Homebrew). **No fix PR yet** — [#20130](https://github.com/ollama/ollama/issues/20130)
2. **`embeddinggemma:latest` fails to load on 0.40.19** — `wrong number of tensors; expected 316, got 314`; every `/api/embed` returns HTTP 500. Regression from 0.40.13. **No fix PR yet** — [#20129](https://github.com/ollama/ollama/issues/20129)
3. **DGX Spark upgrade instability (0.34.4 → 0.40.18)** — multiple models unstable, eventual full system freeze on GB10; also a separate report of `inkling-2-mini` OOM + high CPU forcing hard reboot (now closed) — [#19927](https://github.com/ollama/ollama/issues/19927), [#19879](https://github.com/ollama/ollama/issues/19879)
4. **MLX prefix-cache never evicted** — paged-out KV snapshots on `qwen3.8-flash-next:125b-mlx` grow ~0.6 GiB per distinct prompt; no tools, think off, single request at a time, 0.40.17 — [#19891](https://github.com/ollama/ollama/issues/19891)
5. **Windows `/api/chat` 500s on long prompts** — intermittent `"chat prompt error"` / wsarecv reset ~19 s in on 70k+ char prompts; ~12/20 long agent conversations failed, immediate resend usually succeeds; attributed to disabled runner client keep-alive — [#19696](https://github.com/ollama/ollama/issues/19696)
6. **Windows `/api/embed` 400** — server's own loopback POST `/tokenize` to the bundled `llama-server` refused (connectex); closed as needs-more-info — [#19782](https://github.com/ollama/ollama/issues/19782)
7. **`CUDA_VISIBLE_DEVICES` on dual-GPU (4090 + 5090)** — 5090 discovered then dropped in verification ("didn't fully initialize"), falling back to CPU-only inference on 0.40.18 — [#19921](https://github.com/ollama/ollama/issues/19921)
8. **VRAM reporting mismatch** — `qwen3.8:27b-mtp_q8` reportedly used 127 GB instead of 51 GB after upgrading to 0.40.2 (fixed by reverting); `ollama ps` / `/api/ps` under-report SIZE and show "100% GPU" for models spilling to CPU on Windows/RTX 5070 Ti — [#19833](https://github.com/ollama/ollama/issues/19833), [#19996](https://github.com/ollama/ollama/issues/19996)
9. **Alpine Linux load failure** — `relocating /usr/local/bin/ollama: fcntl64: symbol not found`; closed — [#19800](https://github.com/ollama/ollama/issues/19800)
10. **Tool-call parsing** — inkling2 parser rejects tool names containing `__` (breaks all Home Assistant tools), now closed; GPT-OSS template mishandles enum arrays in tools, still open — [#20079](https://github.com/ollama/ollama/issues/20079), [#12763](https://github.com/ollama/ollama/issues/12763)

Also worth flagging for anyone using launch integrations (closed/behavioral rather than crashes): `ollama launch chatgpt` writes `openai_base_url` into `~/.codex/config.toml` permanently, causing Codex to hang on "Reconnecting…" whenever Ollama isn't running — [#20121](https://github.com/ollama/ollama/issues/20121), [#18788](https://github.com/ollama/ollama/issues/18788)

## What This Means for Application Developers
- **Pin your versions if you're on Apple Silicon or use embeddings.** 0.40.19 has two active, unfixed regressions (MLX process leak, `embeddinggemma` load failure). If you depend on `/api/embed`, stay on 0.40.13 until #20129 resolves.
- **Don't blanket-upgrade DGX Spark hosts.** The 0.34.4 → 0.40.18 jump is associated with hard freezes; stage the upgrade and keep the 0.34.4 image available for rollback.
- **Small-VRAM deployments should track #20114/#20116.** If you run quantized 7B-class models on 4 GB cards, the fixed `--fit` reserve is silently costing you ~35% throughput — a `num_gpu 99` workaround exists today.
- **Validate tool-calling against your parser version.** Inkling2's `__` rejection and the GPT-OSS enum-array bug are the kind of thing that only shows up in agent runtimes with namespaced tools (e.g. Home Assistant); add a smoke test that asserts round-trip of a tool with `__` in the name.
- **Long-prompt agent workloads on Windows need retry logic.** The ~19 s `/api/chat` 500s on 70k+ char prompts recover on resend, so idempotent retry at the client layer is the pragmatic mitigation until keep-alive is re-enabled.
- **Integration launchers mutate global config.** `ollama launch chatgpt` / Codex integration writes persistent `openai_base_url` into `~/.codex/config.toml`; if your CI or dev image runs these, snapshot and restore that file rather than assuming sandboxed config.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-04

## 1. Today's Highlights

The LTS channel advanced to **v1.108.24** alongside a fresh **v1.112.1** mainline release, both shipping with cosign-verifiable images. Issue volume remains high (93 issues updated in 24h), with the most active threads centering on **MCP auto-execution breaking agentic clients** (Claude Code) and **cost-billing correctness** for Anthropic cache tokens. A cluster of proxy-side budget-enforcement PRs landed today, tightening spend controls across organizations, tags, projects, and model access groups.

## 2. Releases & Breaking Changes

- **v1.108.24 (LTS)** — Latest LTS patch. The `lts` image tag now tracks this channel; pull `ghcr.io/berriai/litellm:lts` to stay current. Verify via cosign ([release](https://github.com/BerriAI/litellm/releases)).
- **v1.112.1** — Mainline release with the same cosign verification path ([release](https://github.com/BerriAI/litellm/releases)).
- **Behavior changes in flight (PRs, not yet released):**
  - [PR #56063](https://github.com/BerriAI/litellm/pull/56063) — Soft budget alerts now fire for **tags and model access groups** (previously silently ignored). This is a flagged behavior change.
  - [PR #56074](https://github.com/BerriAI/litellm/pull/56074) — Customer spend now **resets** when a key's `end_user_budget_id` window closes (previously customers stayed blocked permanently).
  - [PR #56065](https://github.com/BerriAI/litellm/pull/56065) — New opt-in `general_settings.require_project_for_virtual_keys` gates unbound keys from serving traffic.
  - [PR #56043](https://github.com/BerriAI/litellm/pull/56043) — **Rust pool SSL fix**: `sslmode=verify-ca` was incorrectly treated as `verify-full`, breaking Cloud SQL on 1.112.0 with 503s.

## 3. New Model & Hardware Support

- **Gemini 4 Live (LTS backport)** — [PR #55858](https://github.com/BerriAI/litellm/pull/55858) adds `gemini-4-live` cost rows to the LTS branch so Live sessions bill at Google's rates instead of $0, plus realtime thinking-level support.
- **Gemini Live realtime reasoning effort** — [PR #55869](https://github.com/BerriAI/litellm/pull/55869) forwards session reasoning effort to Gemini Live's thinking level.
- **Fireworks AI batches** — [PR #55312](https://github.com/BerriAI/litellm/pull/55312) routes Fireworks models through proxy-executed `/v1/files` and `/v1/batches` (Fireworks discontinued its own Batch API).
- **Fal FLUX 3.1 Image / Image Fast** — [PR #56080](https://github.com/BerriAI/litellm/pull/56080) adds cost-map rows priced per output image by resolution.
- **Cloudflare Workers AI image generation** (feature request) — [Issue #55828](https://github.com/BerriAI/litellm/issues/55828) requests Flux/Leonardo support via `/v1/images/generations`.
- **Vertex AI RAG Engine as vector store** (closed feature req) — [Issue #36285](https://github.com/BerriAI/litellm/issues/36285).

## 4. Performance & Optimization

- **Spend-log indexing** — [PR #56088](https://github.com/BerriAI/litellm/pull/56088) adds a btree index on `custom_llm_provider` (+ `startTime`) to accelerate spend-log queries. Trade-off: one extra index maintained per insert.
- **Prompt-cache point placement for bridged tools** — [PR #55228](https://github.com/BerriAI/litellm/pull/55228) fixes cache-point landing on the newest user message instead of tool results for Codex/Responses clients hitting Anthropic/Bedrock/Vertex — every turn previously paid full input cost.
- **MCP tool search cold-start 504s** — [Issue #54715](https://github.com/BerriAI/litellm/issues/54715) reports `/mcp/proxy` `search_tools` timing out at ~31.9s against a 412-tool catalog due to a hardcoded 30s gateway deadline during cold embedding-cache build.
- **OTel metric export hardcoded to 5s** — [Issue #38052](https://github.com/BerriAI/litellm/issues/38052) means cumulative histograms re-ship every series 12×/min regardless of traffic; `OTEL_METRIC_EXPORT_INTERVAL` is ignored.

## 5. Stability & Regressions (ranked)

1. **MCP auto-execute hijacks client-side tools** — [Issue #37031](https://github.com/BerriAI/litellm/issues/37031) (OPEN, 11 comments). A model with `require_approval: "never"` on an MCP tool breaks **all non-MCP tools** sent by agentic clients like Claude Code (`"Error executing tool"`). Highest-engagement issue today; no fix PR linked.
2. **Protobuf CVE in published images** — [Issue #55854](https://github.com/BerriAI/litellm/issues/55854) (OPEN). Images ship `protobuf 5.29.6` (CVE-2025-4565); `grpcio-status` and a `ci-extra` pin block the upgrade to 6.31.1. Affects every release.
3. **Cross-end-user budget leak** — [Issue #29142](https://github.com/BerriAI/litellm/issues/29142) (CLOSED, 👍2). Cached `UserAPIKeyAuth` retained per-request `end_user_max_budget` across requests sharing one virtual key (OpenWebUI pattern). Now closed.
4. **DB guardrails silently inactive after restart** — [Issue #55486](https://github.com/BerriAI/litellm/issues/55486) (OPEN). Guardrails created via Admin UI stop executing post-restart when `store_model_in_db` is unset — no warning logged.
5. **Anthropic cache-read double-billing** — [Issue #40006](https://github.com/BerriAI/litellm/issues/40006) (OPEN); fix in [PR #56073](https://github.com/BerriAI/litellm/pull/56073) avoids recounting normalized cache tokens.
6. **`ssl_verify` silently moved to `extra_body`** — [Issue #38178](https://github.com/BerriAI/litellm/issues/38178) (OPEN, stale). Custom CA certs never applied to TLS for openai-compatible providers.
7. **`_close_dangling_otel_server_span` writes to ended span** — [Issue #55684](https://github.com/BerriAI/litellm/issues/55684) (OPEN) on v1 OTel path after `post_call_failure_hook`.
8. **ComplexityRouter embeds uncapped full user ask** — [Issue #55736](https://github.com/BerriAI/litellm/issues/55736) (OPEN); semantic encoder built without `max_input_chars`.
9. **Mistral `finish_reason: "model_length"` mapped to `"stop"`** — [Issue #55758](https://github.com/BerriAI/litellm/issues/55758) (OPEN). Truncated answers look complete.
10. **Responses API rejects `reasoning.effort`** — [Issue #55919](https://github.com/BerriAI/litellm/issues/55919) (CLOSED). Refused with `UnsupportedParamsError` once a Router registers the model and the id is absent from the bundled cost map.
11. **Vertex DeepSeek flash `max_output_tokens` = full context** — [Issue #55999](https://github.com/BerriAI/litellm/issues/55999) (CLOSED, 👍2). Rows from PR #55747 set 1048576 output cap, causing 400s on capped requests.

## 6. What This Means for Application Developers

- **If you run Claude Code or other agentic clients through the proxy:** pin carefully around the MCP auto-execute bug ([#37031](https://github.com/BerriAI/litellm/issues/37031)). If you use `require_approval: "never"` on any MCP tool, client-supplied tools (Read/Bash/Edit) will fail. Consider disabling server-side auto-execution until fixed.
- **Cost accuracy is improving but verify billing:** the Anthropic cache double-billing fix ([PR #56073](https://github.com/BerriAI/litellm/pull/56073)) and cache-point placement fix ([PR #55228](https://github.com/BerriAI/litellm/pull/55228)) directly reduce over-charging for Claude-via-Bedrock/Vertex and Codex workflows. Reconcile spend before/after upgrading.
- **Budget enforcement is finally complete:** if you scoped budgets to tags, projects, model-access groups, or per-customer tiers, they were previously no-ops. The PRs landing today ([#56063](https://github.com/BerriAI/litellm/pull/56063), [#56069](https://github.com/BerriAI/litellm/pull/56069), [#56074](https://github.com/BerriAI/litellm/pull/56074)) make them bite — expect traffic to be blocked where it previously wasn't.
- **CVE remediation:** if you consume published images, track [#55854](https://github.com/BerriAI/litellm/issues/55854) before deploying in regulated environments.
- **LTS users:** pull `ghcr.io/berriai/litellm:lts` for v1.108.24 and the Gemini 4 Live backport ([PR #55858](https://github.com/BerriAI/litellm/pull/55858)); verify with cosign per the release notes.
- **Cloud SQL / Rust pool on 1.112.0:** if `sslmode=verify-ca` is returning 503s, [PR #56043](https://github.com/BerriAI/litellm/pull/56043) is your fix.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-04

## 1. Today's Highlights

No new releases landed in the last 24 hours, but issue/PR traffic was heavy (31 issues, 421 PRs updated). AMD ROCm on Windows remains the dominant stability theme: two separate `llama-server` crash reports (exit codes `0xC0000374` / `0xC0000409`) on RDNA 3.5 iGPUs and Strix Halo APUs point to a systemic HIP teardown bug, and maintainers have filed follow-up PRs (#20757) to drain the GPU before process exit. A cluster of "engine accepts the wrong checkpoint, unloads the current model, then fails" bugs in Studio (#21262, #21263) also drew fixes today, alongside progress on GGUF LoRA reloading (#21256).

## 2. Releases & Breaking Changes

None in the last 24h. Two PRs touch load-path semantics worth queuing for review:

- **`UNSLOTH_PARALLEL=auto` FP4 sizing fix** — `load_in_4bit = "nvfp4"`/`"mxfp4"` was being sized as a 16-bit load because `@onthefly_lowbit_load` sits outside `@tensor_parallel_env_load`. Affects memory planning, not the API surface. [PR #20765](https://github.com/unslothai/unsloth/pull/20765)
- **ROCm torch pin persistence** — `UNSLOTH_FORCE_ROCM_TORCH=1` and ROCm index pins previously lasted only one run; update/Repair/re-install would silently revert to CUDA torch on mixed NVIDIA+AMD hosts. The patch persists `rocm_torch_requested: true`. [PR #20461](https://github.com/unslothai/unsloth/pull/20461)

## 3. New Model & Hardware Support

- **EXL3 checkpoints in Studio** — Studio now recognizes EXL3 and offers the ExLlamaV3 (TabbyAPI) engine, but validation is violated in both directions: vLLM/SGLang accept EXL3 and fail post-unload ([#21263](https://github.com/unslothai/unsloth/issues/21263)), while ExLlamaV3 accepts bitsandbytes/FP8/compressed-tensors and fails post-unload ([#21262](https://github.com/unslothai/unsloth/issues/21262)). Fix PRs exist: [#21268](https://github.com/unslothai/unsloth/pull/21268) (vLLM/SGLang refusal). 
- **Qwen3.8-Flash-Next KV cache sizing** — Studio under-counts the indexer key cache by ~20% (1.5 GiB at 262,144 tokens), risking oversized context selection. [PR #21269](https://github.com/unslothai/unsloth/pull/21269)
- **GGUF LoRA reload** — `FastLanguageModel.from_pretrained("lora_model")` on an adapter whose base is GGUF-only currently raises `ValueError`. [PR #21256](https://github.com/unslothai/unsloth/pull/21256)
- **Qwen3.8-27B-NVFP4 tokenizer regression** — `tokenizer.json` ships Qwen2's pre-tokenizer regex (`\p{L}+`) instead of Qwen3.5's (`[\p{L}\p{M}]+`), splitting combining marks on any runtime that trusts `tokenizer.json` directly. [Issue #21115](https://github.com/unslothai/unsloth/issues/21115)

## 4. Performance & Optimization

- **Speculative decoding regression on consumer GPUs** — `Auto` selects DSpark, which *slows* Inkling 2 Mini decode on a 12 GB RTX 4070 versus `None` (8k context, Q8 KV cache). Reproduced on both quantizations. Workaround: set speculative decoding to `None`. [Issue #21204](https://github.com/unslothai/unsloth/issues/21204)
- **Studio long-chat latency** — ~60–90 s pre-generation stall on ~180-message / 46 MB threads while full history is re-tokenized on every turn, despite ~100 tok/s generation once dispatched. [Issue #21257](https://github.com/unslothai/unsloth/issues/21257)
- **FP8 per-row quant threading** — `is_compiling` is now answered per-thread so a background compile no longer forces renders off the fast path; fixes a red test on `main`. [PR #21270](https://github.com/unslothai/unsloth/pull/21270)

## 5. Stability & Regressions

Ranked by severity:

1. **Windows ROCm `llama-server` crashes (critical, no fix merged)** — Two independent reports: [Issue #20432](https://github.com/unslothai/unsloth/issues/20432) (`0xC0000374`, Radeon 890M, gfx1150, HIP 7.14) and [Issue #20480](https://github.com/unslothai/unsloth/issues/20480) (`0xC0000409` + `0xC0000374` after ~100 tokens, Strix Halo 8060S, gfx1151, ROCm 7.1). The latter has 3 👍 and is likely the same HIP teardown fault. Mitigating PR: [drain GPU before conv3d prebuild child exits](https://github.com/unslothai/unsloth/pull/20757).
2. **Intel XPU silent training death (high)** — Any bf16 fine-tune exits with code 8 at first forward pass on Intel LTS drivers; `tl.fma` in the RoPE kernel is the suspected culprit. No traceback anywhere. [Issue #21244](https://github.com/unslothai/unsloth/issues/21244)
3. **MCP tool registration failures (medium)** — Lazy loading fails to register tools with complex JSON schemas on GGUF models (Qwen3.8-27B, RX 7900 XTX/ROCm). [Issue #21010](https://github.com/unslothai/unsloth/issues/21010)
4. **Reasoning disabled during MCP Memory calls (medium)** — Reasoning is deactivated specifically when a tool call touches Memories, on RTX 4070 SUPER/CUDA 13. [Issue #21056](https://github.com/unslothai/unsloth/issues/21056)
5. **torchao export crash (medium, fix PR open)** — `save_pretrained_torchao(tokenizer=None)` crashes post-merge (post-conversion for QAT). [Issue #21259](https://github.com/unslothai/unsloth/issues/21259) → [PR #21266](https://github.com/unslothai/unsloth/pull/21266)
6. **bitsandbytes stub `save_pretrained` TypeError (low)** — Affects Apple Silicon + MLX hosts and any process with `UNSLOTH_ZOO_DISABLE_GPU_INIT=1`. [Issue #21260](https://github.com/unslothai/unsloth/issues/21260)

## 6. What This Means for Application Developers

- **Pin your ROCm builds, and don't ship Windows+ROCm to production yet.** The `llama-server` crashes are backend-level and not user-fixable; if you're on RDNA 3.5 or Strix Halo, keep inference on Linux or fall back to CPU until #20757 lands and is validated. 
- **Disable Auto speculative decoding on consumer NVIDIA GPUs** until the DSpark heuristic is corrected (#21204). The setting is a fine-grained win, not a default win, for small models.
- **If you're building agent frameworks that touch MCP, test tool schemas explicitly.** Complex nested JSON schemas currently do not register under lazy loading with GGUF models (#21010), and reasoning traces are silently dropped for Memory-scoped tool calls (#21056) — both degrade observability in agent loops.
- **Studio engine selection is currently unsafe to trust programmatically.** If you drive `POST /api/inference/load` with an explicit `engine`, validate the checkpoint format yourself before issuing the request — the platform will unload your current model and *then* fail (#21262, #21263). The refusal fix (#21268) is open but not merged.
- **For long-context chat UIs, watch #21257.** The token-recount-on-every-message pattern is a known anti-pattern (cache invalidation and prefix hashing are the usual answers); if you're seeing 60–90 s stalls on large threads, that's the source.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*