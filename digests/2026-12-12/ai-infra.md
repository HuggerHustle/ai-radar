# AI Infrastructure Digest 2026-12-12

> Generated: 2026-12-12 10:58 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Digest
**Date:** 2026-12-12 · **Projects:** vLLM · SGLang · llama.cpp · Ollama · LiteLLM · Unsloth

---

## 1. Ecosystem Overview

The AI infrastructure stack is consolidating around three converging pressures: **hybrid/Mamba model architectures** (Qwen3.8/4, DeepSeek-V4.1, MiniMax-M3, GLM-5.x), **agentic serving patterns** (session-aware caching, tool-call fidelity, gateway loopback), and **quantized MoE deployment** (FP8/NVFP4/MXFP4 across SM90/SM120 and AMD). Today's digests reveal a maturing but still brittle ecosystem: serving engines (vLLM, SGLang) are racing to harden batch-invariance, PD disaggregation, and speculative decoding, while local runtimes (llama.cpp, Ollama) and fine-tuning frameworks (Unsloth) are absorbing the same model families with visible correctness/throughput regressions. The gateway layer (LiteLLM) is bifurcating into stable OpenAI-compatible proxying and a riskier MCP/agent-tooling frontier. Notably, **no project shipped a stable release in the last 24h** — the entire ecosystem is in a hardening-and-merge cycle rather than a feature-launch cycle.

---

## 2. Activity Comparison

| Project | Issues (active/updated) | PRs (active/updated) | Release Status | Dominant Activity |
|---|---|---|---|---|
| **vLLM** | High (batch-invariance #54521, 56 comments; envvar RFC #25700) | High (~15+ cited) | **No release** in 24h; #71380 stop-string default change in review | Batch-invariance kernels, SM120 MoE consolidation, agentic KV hints |
| **SGLang** | High (#57460 silent corruption is new p0; #26340/#42752 long-tail trackers) | High (~15 cited) | **No release**; no breaking changes | JIT kernels (MiniMax-M3, DSpark), PD+spec-dec correctness |
| **llama.cpp** | Very high (65 updated) | Very high (174 updated) | **No release**; no API changes | Vulkan upload path, SYCL BF16, draft-MTP regressions |
| **Ollama** | High (~10 cited) | High (Metal kernel batch + OpenAPI overhaul) | **No release**; OpenAPI spec drift on streaming usage | MLX runner maturity, concurrency correctness |
| **LiteLLM** | High (MCP p1 backlog) | High (Rust gateway, Redis buffer) | **v1.114.0-rc.3** + v1.113.3 / v1.112.5 patches; **cosign signing now mandatory** | Gateway Redis coordination, MCP tooling, spend logging |
| **Unsloth** | High (decode regression cluster) | Very high (danielhanchen infra batch) | **v0.1.933-beta** shipped — but regressed bundled runtime | Qwen4 GGUF training, MoE expert sharding, FSDP2 |

**Read:** llama.cpp and Unsloth are the highest-velocity repos by raw PR/issue count. LiteLLM is the only project with an active release train (RC + patches). vLLM and SGLang are in "no-release, high-merge" mode — typically a sign of pre-release stabilization ahead of a larger cut.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **Qwen3.8-Flash-Next / Qwen4** | ⚠️ FP8 sparse-attn bug (#54521) | ⚠️ NVFP4 tp2/ep2 crash (#44291) | ✅ Qwen4 MoE (perf issues) | ⚠️ nvfp4 refused on 32GB Macs (#20177) | ✅ **Qwen4 GGUF training** (T4-validated) |
| **DeepSeek-V4.1** | — | ✅ SM120 native KV (#55715), MXFP4 draft (#55712) | — | — | — |
| **MiniMax-M3** | — | ✅ NVFP4 MegaMoE, SM90 FP8-KV sparse prefill | — | — | — |
| **GLM-5.x / DSA** | ❌ No Ampere backend (#66960) | — | — | — | — |
| **Inkling 2** | — | — | — | ✅ Inkling 2 Small (#20371) | ✅ NVFP4 Inkling GGUF experts |
| **Mistral Large 4 / Pixtral** | — | ✅ Pixtral fixes prep (#56017) | — | — | — |
| **Kimi-K3.x** | ✅ FlashInfer batch-invariance (#70948) | ✅ NPU w4a8 tests (#54631) | — | — | — |
| **Diffusion (Wan 2.1, LTX-2.5)** | — | ✅ Cold-start RFC (#51383) | — | — | — |

**Who's ahead:**
- **SGLang** leads on *breadth of frontier-architecture support* — it is the only engine shipping DeepSeek-V4.1, MiniMax-M3, and diffusion-serving work in the same cycle, plus explicit SM90/SM120/AMD paths.
- **Unsloth** leads on *training-side model coverage* — Qwen4 GGUF training on commodity hardware (Kaggle T4s) is a genuine capability unlock.
- **Ollama** is the fastest to *consumer availability* (Inkling 2 Small landed as a support PR before the model is broadly served elsewhere).
- **vLLM** is notable for its **DSA/Ampere gap (#66960)** — DeepSeek-V3.2/GLM-5.x DSA models hard-fail engine init on A100, which is a material competitive risk given A100 fleet prevalence.

---

## 4. Performance Frontier

Optimization work clusters into five distinct battlegrounds:

| Frontier | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **Kernels (fused/JIT)** | Marlin MoE batch-invariance (#46639), grouped CuTeDSL Hopper (#73101) | DSpark top-p (#56150), MiniMax-M3 MegaMoE fusion (#56354), grouped decode (#56818) | Vulkan unpinned uploads (~30% prefill, #34454), CPU VNNI (+19% pp512, #34472) | QSA sparse attention, MXFP8 projections, Qwen MoE routed experts (Metal) | TinyGEMM INT4 nibble-swap (#23079) |
| **KV cache / prefix caching** | Octave 3-bit KV AMD (#59773), hybrid prefix cost (#67674) | Hybrid cache checkpoint correctness (#51901) | `--cache-ram` vs mmap interaction (#33970) | `--kv-unified` proposed as default | Prompt-prefix cache invalidation (#22817) |
| **Speculative decoding** | Adaptive verification stack (#73222–#73225) | DSpark top-p accept target | **Draft-MTP regressions are the top risk** (#33673, #27428) | — | — |
| **Distributed / EP serving** | MoE LoRA under EP (#73712), P/D disagg segfault (#49238) | `torch_symm_mem` all-reduce tuning (#56148) | RPC prefetch gap (#34266) | — | MoE expert sharding (#23098), FSDP2 export (#23091) |
| **Quantization** | WNA16 Marlin MoE batch-invariance | AMD Quark MXFP4 (#43360), NVFP4 | SYCL BF16 (x86 dot, #31878) | MXFP8 Metal | NVFP4 QAT fallback (#23096) |

**Concentration insight:** The **kernel layer is the hottest battleground** — every project has active fused-kernel or launch-count-reduction work, driven by decode being launch-bound at 200k+ vocab. **Speculative decoding is the most dangerous frontier**: both llama.cpp (#33673, #27428) and SGLang (#57460) report correctness/perf failures specifically on MTP/EAGLE paths, and vLLM's adaptive verification work is an explicit response to wasted draft verification.

---

## 5. Layer Positioning

```
┌─────────────────────────────────────────────────────────────────┐
│  GATEWAY / ROUTING           LiteLLM (proxy, MCP, spend, Rust)   │
│                              sgl-router (loopback, DNS disc.)    │
├─────────────────────────────────────────────────────────────────┤
│  SERVING ENGINE (server)     vLLM          SGLang                │
│                              PD disagg,   PD disagg,             │
│                              RL/rollout,  diffusion/Physical AI  │
├─────────────────────────────────────────────────────────────────┤
│  LOCAL RUNTIME (edge)        llama.cpp     Ollama                │
│                              Vulkan/SYCL,  MLX/Apple,            │
│                              multi-backend desktop+server        │
├─────────────────────────────────────────────────────────────────┤
│  TRAINING / FINE-TUNING      Unsloth (QLoRA, GGUF train, MoE)    │
└─────────────────────────────────────────────────────────────────┘
```

- **Serving engines (vLLM, SGLang):** Differentiate on *throughput density and disaggregation*. vLLM skews toward RL/rollout and batch-invariance (trainer/rollout logprob parity); SGLang skews toward frontier-architecture breadth and now **diffusion/Physical AI serving** as a distinct vertical.
- **Local runtimes (llama.cpp, Ollama):** llama.cpp is the *backends-and-hardware* play (Vulkan, SYCL, RPC, WMMA); Ollama is the *product-and-Apple-Silicon* play (MLX kernels, desktop app, OpenAPI-compatible surface). They overlap on llama.cpp-as-backend but diverge on audience.
- **Gateway (LiteLLM):** Sits above engines and is increasingly *agent-native* — MCP skill discovery, tool pinning, Anthropic Messages native serving. This is the layer most exposed to protocol/version churn.
- **Training (Unsloth):** Only project in the set operating pre-deployment; its GGUF training path uniquely bridges into the local-runtime layer, which is why Unsloth regressions propagate into Ollama/llama.cpp user experience.

---

## 6. Trend Signals

**Trend 1 — Silent correctness failures are the dominant risk class.**
SGLang #57460 (PD + spec-dec on GDN returns 200 OK with garbled tokens), vLLM #54521 (non-deterministic greedy on Qwen3.8-Flash-Next FP8), Ollama #20402 (concurrent MLX context corruption), and Unsloth #22817 (cache invalidation) all share a pattern: **HTTP success with wrong output**. For agent developers, this means *output-quality canaries are now table stakes* — not just latency/error monitoring.

**Trend 2 — Hybrid/Mamba models are a systemic weak point.**
Prefix caching (#45238 vLLM, #51901 SGLang), TTFT overhead (#67674), V100 prefill regression (llama.cpp #32810), and PD+spec-dec corruption (#57460) all concentrate on GDN/Mamba hybrids. Anyone deploying multi-turn agent economics on hybrid models should validate cache-hit rates and token restoration explicitly.

**Trend 3 — Speculative decoding is not production-safe on multi-GPU or hybrid paths today.**
Three independent projects report MTP/draft regressions in one cycle. If you use spec-dec, pin known-good builds and disable on hybrid + multi-GPU.

**Trend 4 — Quantized MoE + batch-invariance is still an open frontier.**
vLLM explicitly states quantized MoE cannot reliably run `VLLM_BATCH_INVARIANT=1` until #46639/#70948 land — a blocker for anyone needing trainer/rollout parity in RL pipelines.

**Trend 5 — The gateway layer is becoming the agent integration surface.**
LiteLLM's MCP skill discovery (#58298), Ollama's post-stream error events (#20391), and vLLM's Session-Aware KV Hints (#52113) all point to the same shift: **applications will express cache/tool/cache intent declaratively**, and gateways will route on it. The MCP p1 backlog (OAuth, `tools/list` blocking) is the current tax on adopting this.

**Trend 6 — Hardware diversification is real but uneven.**
AMD (Quark MXFP4, Octave KV, MI355X), Intel (SYCL BF16, Arc MoE crash), and consumer Blackwell (SM120 consolidation, RTX PRO 6000 crashes) all see active work — but *no single project has a clean story across all three*. Deployment teams should expect per-backend qualification work.

**Trend 7 — Supply-chain verification is now mandatory.**
LiteLLM's move to cosign-verified GHCR images (`BerriAI/project-releaser` OIDC identity) is the first hard supply-chain gate in this set. Expect Kubernetes admission policies to need updating.

### What Agent/Application Developers Should Watch

1. **Adopt output-quality canaries** — silent corruption is the #1 risk across engines.
2. **Pin runtime + engine versions jointly** — Unsloth's bundled llama.cpp regression shows the training→runtime coupling is real.
3. **Instrument cache-hit metrics before trusting multi-turn economics** — hybrid model caching is unreliable across vLLM/SGLang.
4. **Treat spec-dec + hybrid + multi-GPU as a "do not ship" combination** until #57460, #33673, and #27428 clear.
5. **Prepare for declarative cache/tool hints** — design your agent framework to pass session/KV intent now (vLLM #52113, LiteLLM MCP skills) so you're not retrofitting later.
6. **Verify image signatures** in your deployment pipeline if you use LiteLLM.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-12

## 1. Today's Highlights

No new releases landed in the last 24h, but the tracker is active: a high-severity batch-invariance/non-determinism bug on Qwen3.8-Flash-Next FP8 with sparse attention (#54521) continues to draw the most discussion (56 comments), and batch-invariant kernel work is being actively pushed across Marlin MoE (#46639) and FlashInfer tracking (#70948). On the serving side, `GrpcLlm` gateway loopback (#71356) and Session-Aware KV Cache Hints for agentic workloads (#52113) are the leading frontend/agent-infra threads.

## 2. Releases & Breaking Changes

- **No new releases in the last 24h.**
- **Stop-string bound default change (in review):** PR #71380 proposes raising the default `VLLM_MAX_STOP_STRINGS` from 4 to 8, tightening input-bound hardening introduced in #54721. Worth noting if you rely on the current cap. [PR #71380](https://github.com/vllm-project/vllm/pull/71380)
- **Envvar → config migration:** RFC #25700 ("Limit the use of envvars in vLLM") is still open and being updated; attention backend, all2all kernel backend, and KV cache layout flags are candidates for promotion to first-class configs. Plan for future CLI/config churn if you pin via envvars. [Issue #25700](https://github.com/vllm-project/vllm/issues/25700)

## 3. New Model & Hardware Support

- **SM120 fused-MoE backend consolidation (RFC #71480):** Proposal to collapse 6 overlapping SM120 (RTX 5090 / RTX PRO 6000) MoE backend paths into a single default with a benchmark matrix. Directly affects consumer-Blackwell deployments. [Issue #71480](https://github.com/vllm-project/vllm/issues/71480)
- **GPU-side multimodal preprocessing:** `mm_device_do_normalize` rollout tracker (#72871) covers ~40 architectures now normalizing on GPU; a companion RFC (#71462) proposes `mm_device_do_resize` to move resize + patchify off the API-server CPU. Relevant for high-resolution VLM serving. [Issue #72871](https://github.com/vllm-project/vllm/issues/72871) · [Issue #71462](https://github.com/vllm-project/vllm/issues/71462)
- **SM80 / A100 sparse-MLA (DSA) gap:** DSA models (DeepSeek-V3.2, GLM-5.x `GlmMoeDsaForCausalLM`) have no selectable backend on Ampere since the Triton fallback was removed — engine init hard-fails. If you serve DSA models on A100, track this. [Issue #66960](https://github.com/vllm-project/vllm/issues/66960)
- **AMD Strix Halo upstream CI:** Feature request for Ryzen AI Halo CI coverage (#66915) — relevant to edge/agentic boxes competing with DGX Spark. [Issue #66915](https://github.com/vllm-project/vllm/issues/66915)
- **Rust frontend parity:** PR #73833 adds inline Anthropic `tool_addition`/`tool_removal` block support (matching Python's #57693); PR #71687 aligns Rust `content: ""` vs `null` behavior with Python. [PR #73833](https://github.com/vllm-project/vllm/pull/73833) · [PR #71687](https://github.com/vllm-project/vllm/pull/71687)

## 4. Performance & Optimization

- **GLM-5.3-Flash Hopper decode:** PR #73101 reports **4.2% E2E throughput improvement** using grouped CuTeDSL MoE for specialized Hopper decode (closed, but the technique is worth watching). [PR #73101](https://github.com/vllm-project/vllm/pull/73101)
- **MoE LoRA under EP:** PR #73712 speeds up `moe_lora_align_block_size` (up to ~3x slower than base align on long prefills due to serial token-mask construction) and skips non-local experts under expert parallelism. [PR #73712](https://github.com/vllm-project/vllm/pull/73712)
- **Hybrid-model prefix caching cost:** Issue #67674 measures `--prefix-match-unit` recovering hybrid (GDN + full attention) prefix hits on multi-turn/agent traces, but at **~30 ms TTFT cost on nearly every request** with the Triton/FLA GDN backend on L40. [Issue #67674](https://github.com/vllm-project/vllm/issues/67674)
- **Adaptive speculative verification stack:** PRs #73222–#73225 build a zero-sync compact tree speculation path for DSpark/DFlash with 2D live cost surfaces and token-budget-aware capping — targeted at reducing wasted draft verification. [PR #73225](https://github.com/vllm-project/vllm/pull/73225) · [PR #73223](https://github.com/vllm-project/vllm/pull/73223) · [PR #73222](https://github.com/vllm-project/vllm/pull/73222)
- **KV offload scheduling:** PR #69505 re-admits promoted waiting requests and wires P2P async load through the tiering offloading manager. [PR #69505](https://github.com/vllm-project/vllm/pull/69505)
- **Octave KV (RFC #59773):** Native 3-bit KV cache for AMD GPUs targeting long-prompt Qwen3.8-27B GPTQ W4A16 on 4× RX 7900 XTX. [Issue #59773](https://github.com/vllm-project/vllm/issues/59773)

## 5. Stability & Regressions

Ranked by severity:

1. **Non-deterministic greedy decoding (critical for RL/evals).** #54521: `Qwen3.8-Flash-Next-FP8` at `temperature=0` returns 5 different completions for byte-identical prompts once context exceeds `indexer_budget`, traced to `persistent_topk` in prefill under Qwen Sparse Attention (sm121/GB10). Still open, no fix PR referenced. [Issue #54521](https://github.com/vllm-project/vllm/issues/54521)
2. **Decode instance segfault in P/D disaggregation.** #49238: NIXL `loadRemoteMD` segfaults on the decode instance after a prefill pod restart. Open. [Issue #49238](https://github.com/vllm-project/vllm/issues/49238)
3. **Hybrid prefix caching silently drops to 0%.** #45238: `mamba_cache_mode="align"` retains only the last pre-boundary Mamba checkpoint; if it lands in request-unique tokens, hits vanish with no warning. Open. [Issue #45238](https://github.com/vllm-project/vllm/issues/45238)
4. **Batch-invariance coverage gap.** #70948 tracks FlashInfer batch-invariant kernels (Kimi-K3.1 as first E2E example); PR #46639 adds batch invariance for WNA16 Marlin MoE (AWQ-INT4, GPTQ-INT4/INT8, MXFP4, NVFP4). Until merged, quantized MoE models can't reliably run in `VLLM_BATCH_INVARIANT=1` mode. [Issue #70948](https://github.com/vllm-project/vllm/issues/70948) · [PR #46639](https://github.com/vllm-project/vllm/pull/46639)
5. **DeepSeekV4-Flash inline system message regression.** #46710: incorrect output after PR #46025 changed chat-template handling of inline system messages. Open (stale-tagged). [Issue #46710](https://github.com/vllm-project/vllm/issues/46710)
6. **Tool-call parsing edge cases.** #72495 fixes DeepSeekV3 streaming args truncated when the closing tag shares a multi-token delta; #48645 reports `deepseek_v4` parser routing entire replies to `reasoning_content` when `` is missing; #46790 reports Claude Code WebSearch tool calls failing schema validation (400). [PR #72495](https://github.com/vllm-project/vllm/pull/72495) · [Issue #48645](https://github.com/vllm-project/vllm/issues/48645) · [Issue #46790](https://github.com/vllm-project/vllm/issues/46790)
7. **NCCL weight-update hang risk (RL):** #64374 — if one side of the collective stops mid-transfer, the other blocks forever with no timeout/retry. Open. [Issue #64374](https://github.com/vllm-project/vllm/issues/64374)
8. **Noise-level:** #48745 spurious `EngineDeadError` traceback during graceful shutdown. Open. [Issue #48745](https://github.com/vllm-project/vllm/issues/48745)

## 6. What This Means for Application Developers

- **If you run evals or RL rollouts on Qwen3.8-Flash-Next FP8, do not trust `temperature=0` reproducibility** on long, sparse-attention contexts until #54521 is resolved — pin shorter contexts or switch attention paths.
- **Agentic workloads are getting first-class treatment.** Session-Aware KV Cache Hints (#52113) and GrpcLlm gateway loopback (#71356) point toward vLLM frontends that let the app express cache intent (waiting-on-tool, shared prefixes, branch completion) instead of the engine guessing. Design your agent framework to pass such hints when available.
- **Hybrid/Mamba models still have sharp edges** in prefix caching (#45238) and TTFT overhead (#67674). Validate cache-hit rates with metrics before assuming multi-turn agent economics.
- **Quantized MoE + batch-invariance is not yet a safe combination** if you need trainer/rollout logprob parity — track #46639 and #70948.
- **Rust frontend is converging on Python parity** for Anthropic Messages and tool-use semantics; if you're building Claude-Code-compatible endpoints, #73833 and #71687 remove two HTTP-400 shims you may have been carrying.
- **Expect config churn:** the envvar cleanup RFC (#25700) and SM120 backend consolidation (#71480) will change how deployments are pinned; prefer config-file-driven setups over envvar-heavy orchestration.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-12

## 1. Today's Highlights

No releases landed in the last 24 hours, but issue and PR activity is heavy. The most consequential new report is **[#57460](https://github.com/sgl-project/sglang/issues/57460)**: PD disaggregation combined with EAGLE/MTP speculative decoding silently corrupts output on hybrid GDN (Mamba) models while still returning HTTP 200 with high draft acceptance. On the performance side, a series of JIT-kernel PRs from the `zijiexia` and `jwojciechows` tracks target MiniMax-M3, DSpark, and grouped-decode paths with concrete latency wins.

## 2. Releases & Breaking Changes

None in the last 24 hours. No API or config breaking changes announced.

## 3. New Model & Hardware Support

- **[PR #55715](https://github.com/sgl-project/sglang/pull/55715)** — SM120 support for serving DeepSeek-V4.1 native KV records (MXFP8 SWA, FP4 compressed cache). Extends Blackwell consumer/prosumer coverage for the V4.1 family.
- **[PR #55712](https://github.com/sgl-project/sglang/pull/55712)** — Serves the DSpark draft's MXFP4 experts of NVFP4 DeepSeek-V4.1 on both SM90 and SM120.
- **[PR #43360](https://github.com/sgl-project/sglang/pull/43360)** — AMD Quark MXFP4 dense GEMM backend selection via `--fp4-gemm-backend aiter|triton` (replaces `SGLANG_ROCM_USE_AITER_FP4_ASM_GEMM`); `aiter` limited to gfx95.
- **[PR #56017](https://github.com/sgl-project/sglang/pull/56017)** — Pixtral multi-image attention/processor fixes plus fused vision-encoder ops, in preparation for Mistral Large 4.
- **[Issue #51383](https://github.com/sgl-project/sglang/issues/51383)** — Diffusion cold-start RFC targeting ~20 s startup (MiniMax-H3 80 → 20 s) for Wan 2.1 and LTX-2.5.
- **[PR #54631](https://github.com/sgl-project/sglang/pull/54631)** — NPU Kimi-K3 w4a8 32P mixed-PP perf tests and nightly workflow trigger.

## 4. Performance & Optimization

- **[PR #56150](https://github.com/sgl-project/sglang/pull/56150)** — DSpark top-p accept target: tie-preserving softmax built in one kernel call; ~0.2 ms/decode step saved at 200k vocab.
- **[PR #56354](https://github.com/sgl-project/sglang/pull/56354)** — MiniMax-M3 NVFP4 MegaMoE: route + mask + NVFP4 pre-dispatch fused into a single launch (was three).
- **[PR #56148](https://github.com/sgl-project/sglang/pull/56148)** — `torch_symm_mem` all-reduce: per-device cutoff and size-based kernel choice; on GB300 at 4 ranks above ~32 MiB the default all-reduce wins.
- **[PR #56818](https://github.com/sgl-project/sglang/pull/56818)** — Constant split-loop bounds in Triton grouped decode; recovers up to 82% regression on GB200 FP8 KV when the loop runs once.
- **[PR #55236](https://github.com/sgl-project/sglang/pull/55236)** — SM90 FP8-KV sparse prefill for MiniMax-M3: groups neighboring tokens sharing block unions to cut redundant reads.
- **[PR #49283](https://github.com/sgl-project/sglang/pull/49283)** — AMD MI355X DeepSeek-V4.1 prefill: closes the remaining mHC seams through Mega-mHC.
- **[PR #55671](https://github.com/sgl-project/sglang/pull/55671)** — Vision per-segment SDPA batching for equal short segments (diffusion default-on GeForce sm120).
- **[PR #56176](https://github.com/sgl-project/sglang/pull/56176)** — DeepSeek-OCR: fuses SAM global-block relative-position attention.

## 5. Stability & Regressions

Ranked by severity:

1. **[#57460](https://github.com/sgl-project/sglang/issues/57460)** (HIGH) — PD disaggregation (mooncake, intra-node NVLink) + EAGLE/MTP spec decoding on hybrid GDN models silently garbles every token yet returns 200 with high draft acceptance. Silent correctness failure; no fix PR yet. **Do not use this combination in production.**
2. **[#56751](https://github.com/sgl-project/sglang/issues/56751)** (HIGH) — Qwen3.6-35B-A3B, TP2 + `--attn-dp-size 2` + `--ep-size 2` + NEXTN: `cudaErrorIllegalAddress` in `causal_conv1d_fn` under breakable prefill CUDA graphs. Observed in 4/18 launches. No fix PR linked.
3. **[#44291](https://github.com/sgl-project/sglang/issues/44291)** (HIGH) — Qwen3.8-Flash-Next-NVFP4 with tp=2/ep=2 crashes with illegal memory access on RTX PRO 6000 (sm_120). Reproduced on two builds.
4. **[#51901](https://github.com/sgl-project/sglang/issues/51901)** (MEDIUM) — Hybrid models at `--hybrid-cache-checkpoints-level 2`: identical repeat restores 0 tokens when the previous request's decode crosses a Mamba tracking boundary. Prefix-cache correctness issue.
5. **[#57444](https://github.com/sgl-project/sglang/issues/57444)** (MEDIUM) — Duplicate tensors across shards resolved silently; the winning copy may not match `weight_map`. Silent load-order ambiguity.
6. **[#43979](https://github.com/sgl-project/sglang/issues/43979)** (MEDIUM) — `qwen_vl`: literal `<image>` in message text aborts with 500 "Mismatch: More IMAGE tokens found than corresponding data provided".
7. **[#57332](https://github.com/sgl-project/sglang/issues/57332)** (LOW, benchmarking) — `--max-concurrency` excludes client queueing from TTFT/E2E/goodput; reported latencies are optimistic under open-loop `--request-rate`.
8. **[#57333](https://github.com/sgl-project/sglang/issues/57333)** (LOW, config) — SM120 MTP cookbook recipes omit `--linear-attn-verify-backend triton`, disabling lossless GDN ring (~12% KV pool lost).

Fix PRs in flight:

- **[PR #57045](https://github.com/sgl-project/sglang/pull/57045)** — Skip reserved slot 0 writes in `fused_fp8_qkv_kv_cache` (CUDA graph padding race with uninitialized/NaN activations).
- **[PR #57273](https://github.com/sgl-project/sglang/pull/57273)** — Fail fast on shard-listing mismatch and uninitialized DeepSeek-V4 weights (FUSE/Alluxio DORA listing skew).
- **[PR #48691](https://github.com/sgl-project/sglang/pull/48691)** — `return_routed_experts` returns wrong ids on DP ranks >0 with NIXL; generated tokens unaffected.

Process note: **[#26340](https://github.com/sgl-project/sglang/issues/26340)** (435 comments) and **[#42752](https://github.com/sgl-project/sglang/issues/42752)** (374 comments) remain the canonical CUDA-coredump and flaky-CI trackers. CI status per **[#17050](https://github.com/sgl-project/sglang/issues/17050)**: 2 broken, 9 flaky, 902 recently fixed.

## 6. What This Means for Application Developers

- **Avoid PD disaggregation + speculative decoding on hybrid Mamba models** until #57460 is resolved. The failure mode is silent: 200 OK, plausible-looking but wrong tokens. Add an output-quality canary if you must run this combination.
- **Qwen3.6/3.8-class MoE on DP-attention + EP + spec decoding** is fragile on both SM90 and SM120 (#56751, #44291). Pin known-good images and stagger `--ep-size`/`--attn-dp-size` changes.
- **Prefix caching on hybrid models is not always safe** (#51901). If you rely on repeated prompts with Mamba hybrids, disable checkpoint level 2 or verify token restoration in your eval loop.
- **Benchmark numbers need scrutiny** (#57332): with `--max-concurrency` set, TTFT/ITL/goodput exclude client-side queueing. Use open-loop `--request-rate` for capacity planning.
- **Watch the sgl-router roadmap** ([#55024](https://github.com/sgl-project/sglang/issues/55024), [#53066](https://github.com/sgl-project/sglang/issues/53066), [#56832](https://github.com/sgl-project/sglang/issues/56832)) — gateway loopback over `sglang.api.v1`, headless-service DNS discovery, and moving `/metrics` scraping off the asyncio loop. Relevant if you front SGLang with `llm-d` or Prometheus-heavy observability.
- **Physical AI / diffusion serving** ([#53203](https://github.com/sgl-project/sglang/issues/53203)) is being scoped as a unified stack across `multimodal_gen`, `miles_diffusion`, and `miles` — worth tracking if you're building robotics/VLA applications on SGLang.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-12

## 1. Today's Highlights

No releases landed in the last 24h, but activity remains intense across 65 updated issues and 174 updated PRs. The dominant theme is a cluster of **draft-MTP / speculative-decoding regressions and crashes** on multi-GPU and MTP replay paths (CUDA), alongside several **Vulkan/SYCL memory and upload optimizations** in flight. On the positive side, Vulkan gains a direct-write upload path (~30% prefill speedup on UMA/ReBAR hardware) and CPU gains tiled VNNI microkernel improvements.

## 2. Releases & Breaking Changes

None in the last 24h. No API or config changes to report today.

## 3. New Model & Hardware Support

- **AMD WMMA flash attention for masked MHA (RDNA)** — PR #34383 extends the `ncols2 == 1` WMMA FA variant to masked `gqa_ratio < 2` attention, unblocking MHA models (Llama 2, OLMo 2) on AMD. https://github.com/ggml-org/llama.cpp/pull/34383
- **SYCL CONV_2D_DW BF16 kernel** — PR #34391 adds a BF16 path and tightens `supports_op` (currently asserts on BF16). Relevant for vision/multimodal models on Intel GPUs. https://github.com/ggml-org/llama.cpp/pull/34391
- **SYCL non-contiguous F32 src0 in OUT_PROD** — PR #33544 unblocks `llama-finetune` on Intel GPUs. https://github.com/ggml-org/llama.cpp/pull/33544
- **SYCL ESIMD DMMV for IQ3_S decode** — PR #33154 adds reordered single-column IQ3_S decode traits. https://github.com/ggml-org/llama.cpp/pull/33154
- **Missing backend ops tracker** — Issue #14909 remains the canonical list for ops still unimplemented across backends (64 comments, 9 👍). https://github.com/ggml-org/llama.cpp/issues/14909

## 4. Performance & Optimization

- **Vulkan unpinned async uploads (landed-in-progress)** — PR #34454 writes unpinned system RAM directly into host-visible VRAM buffers (UMA/ReBAR). Reported **~30% prompt-processing speedup** on a 7900XTX with Qwen4-35B and all experts offloaded. https://github.com/ggml-org/llama.cpp/pull/34454
- **CPU tiled VNNI microkernel** — PR #34472 broadcasts weights/scales and hoists activation address computation. Reported **+19% pp512 for IQ2_XXS on MSVC** with identical perplexity. https://github.com/ggml-org/llama.cpp/pull/34472
- **MoE cache dedup for looped architectures** — PR #33130 deduplicates physical expert banks across virtual layers (e.g. `inkling2_loop`), fixing per-pass re-registration of identical expert bytes. https://github.com/ggml-org/llama.cpp/pull/33130
- **SYCL BF16 x86 dot product** — PR #31878 keeps F32 activations for BF16 weights on x86 without AVX512-BF16, targeting repeated-conversion overhead and precision loss (issue #31842). https://github.com/ggml-org/llama.cpp/pull/31878
- **SYCL Lightning Indexer VEC/XMX** — PR #31313 adds vector and XMX variants for `max(q·k,0)×w`, gated by `GGML_SYCL_LIGHTNING_INDEXER=1`. https://github.com/ggml-org/llama.cpp/pull/31313
- **RPC prefetch gap** — Issue #34266 reports that `SUPPORTS_OP` prefetch is skipped for decode graphs, costing **~30 blocking round trips per new prompt length**. https://github.com/ggml-org/llama.cpp/issues/34266
- **SYCL BF16 batched MUL_MAT fallback** — Issue #33940 reports Qwen4-35B-A3B Q4_K_M decodes at **~5 t/s on Arc** vs **~65 t/s** with UD-Q4_K_XL, due to per-slice oneDNN GEMM fallback. https://github.com/ggml-org/llama.cpp/issues/33940

## 5. Stability & Regressions

Ranked by severity:

1. **CUDA illegal memory access — draft-MTP depth ≥ 2 on Qwen4-35B-A3B (qwen4exp)** — Issue #33673, MTP replay path. No fix PR linked. https://github.com/ggml-org/llama.cpp/issues/33673
2. **CUDA illegal memory access on ~20K-token prefill with `-fa on`** (Qwen4-35B-A3B) — Issue #33871; workaround: disable flash attention. https://github.com/ggml-org/llama.cpp/issues/33871
3. **draft-MTP roughly halves prompt processing on multi-GPU layer split** (single GPU unaffected) — Issue #27428, 31 comments, reproduces across builds. https://github.com/ggml-org/llama.cpp/issues/27428
4. **SYCL crash on all MoE models since b13039** (XMX compat layer #32728) on Arc B580 / Windows — Issue #34214. https://github.com/ggml-org/llama.cpp/issues/34214
5. **V100 (sm_70) prefill regression in 1.0 for hybrid GDN models** — Issues #32810 and #32245; Volta FATTN config halves `nbatch_V2` vs 0.4.1, slowdown grows with context length. https://github.com/ggml-org/llama.cpp/issues/32810 · https://github.com/ggml-org/llama.cpp/issues/32245
6. **`--cpu-moe` crash on 32 GB RAM + 64 GB VRAM iGPU Linux** — Issue #34470; **fix PR #34471 opened and closed same day**. https://github.com/ggml-org/llama.cpp/issues/34470 · https://github.com/ggml-org/llama.cpp/pull/34471
7. **Vulkan regression on RX 580** — Issue #34033, command submission failure from increased memory usage since b12881. https://github.com/ggml-org/llama.cpp/issues/34033
8. **`--cache-ram` evicts mmap'd `--n-cpu-moe` experts on RAM-tight machines** — Issue #33970 (closed); requests slow from seconds to minutes. https://github.com/ggml-org/llama.cpp/issues/33970
9. **Multimodal prompt processing ~3.5x slower on aarch64** since b12211 (F16 mmproj) — Issue #32712. https://github.com/ggml-org/llama.cpp/issues/32712
10. **HIP MMA_F16 FA requires `gqa_ratio >= 2`** so MHA models never hit matrix cores — Issue #33761 (research); see PR #34383 above for the fix path. https://github.com/ggml-org/llama.cpp/issues/33761

Also noted: stale CUDA FA crashes (#26609, closed), tensor-split assert on P100 (#29466, closed), and Vulkan/shaderc SPIR-V divergence on Adreno 830 (#28635).

## 6. What This Means for Application Developers

- **Speculative decoding / MTP is the riskiest path right now.** If you run draft-MTP on multi-GPU or use depth ≥ 2 on Qwen4 MoE models, expect prefill halving or CUDA faults. Pin a known-good build or disable `-fa`/MTP until the cluster (#27428, #33673, #33871) clears.
- **Vulkan on UMA/ReBAR is getting materially faster** (~30% prefill on 7900XTX) via #34454 — worth re-benchmarking if you deploy on Strix Halo, Apple-adjacent UMA, or ReBAR GPUs.
- **Intel Arc/SYCL users should hold off upgrading past b13039** if running MoE models (crash #34214); the BF16 CONV_2D_DW fix (#34391) is separate and incoming.
- **Volta (V100) fleets have a real prefill regression** in 1.0 for hybrid attention models — the slowdown scales with context, so long-context workloads are most affected.
- **Server-side caching semantics are shifting**: `--cache-ram` interacting badly with `--n-cpu-moe` mmap experts (#33970) and the removal of prompt running hash (#34449) mean you should re-validate your disk-cache and prefix-sharing assumptions.
- **Router reliability improvements are landing** (PR #34181 fixes a race where requests could be routed to a model mid-unload); if you use multi-model serving, this closes a source of spurious 503s.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-12

## 1. Today's Highlights

No releases shipped in the last 24h, but the issue/PR firehose is dominated by **MLX runner maturity work on Apple Silicon** — a large batch of Metal kernel PRs from `dhiltgen` (QSA sparse attention, MXFP8 projections, Qwen MoE routed experts) is landing alongside two fresh concurrency bugs on the MLX path (#20402 garbled context, #20398 ~43% decode throughput drop). On the server side, `OLLAMA_NUM_PARALLEL > 1` is emerging as a real correctness/perf hazard without a unified KV cache. Documentation work is consolidating the OpenAI/Anthropic-compatible API surface into the OpenAPI spec.

## 2. Releases & Breaking Changes

None. No new releases in the last 24h.

Notable spec/doc activity that may affect client codegen:
- **[#14680](https://github.com/ollama/ollama/issues/14680) [CLOSED]** — OpenAPI spec's `ChatStreamEvent` was missing `usage`/timing fields that the API actually emits in the final streaming chunk (`done: true`). Clients generating types from `docs/openapi.yaml` should re-check their stream parsers against the runtime payload.
- **[#20393](https://github.com/ollama/ollama/pull/20393)**, **[#20391](https://github.com/ollama/ollama/pull/20391)**, **[#20389](https://github.com/ollama/ollama/pull/20389)** — Combined API reference overhaul: 12 new endpoint pages covering `POST /v1/messages`, `/v1/chat/completions`, `/v1/completions`, `/v1/responses`, including SSE semantics and the note that the local server can emit an **error event after streaming has begun**.

## 3. New Model & Hardware Support

- **[#20371](https://github.com/ollama/ollama/pull/20371) — Inkling 2 Small** support. `Inkling2ForConditionalGeneration` (48 layers, 48 Q heads / 8 KV heads, 384 experts) reuses the Mini implementation; `loop_config` now required for the looped architecture and rejected for Small.
- **[#20353](https://github.com/ollama/ollama/issues/20353) [CLOSED] — `qwen2.5vl:7b` regression.** "unknown model architecture: 'qwen25vl'" / `Failed to load mmproj model` in ollama-0.40.21. Closed, but worth tracking if you pin that tag.
- **[#20363](https://github.com/ollama/ollama/issues/20363) [OPEN]** — Feature request to surface Ollama models inside Claude Desktop on macOS (Windows support "coming soon" per the issue text).

Backend/hardware:
- **[#19670](https://github.com/ollama/ollama/pull/19670)** — Stop capping an iGPU's free memory at free system RAM when the iGPU has a firmware carve-out. Fixes the host-RAM cap from #16462/#16719; relevant to Intel/AMD iGPU hosts with dedicated VRAM.
- **[#20399](https://github.com/ollama/ollama/pull/20399)** — Docs for AMD GPU UUID selection via `rocminfo` + `ROCR_VISIBLE_DEVICES`, including identically-named GPU disambiguation and Windows HIP fallback.
- **[#20403](https://github.com/ollama/ollama/pull/20403)** — systemd drop-in docs for hosts restricting VirtualGL to `vglusers`.
- **[#20400](https://github.com/ollama/ollama/pull/20400)** — Honor HTTP 429 on Hugging Face manifest fetches: respect `Retry-After`/rate-limit headers, single retry only if the wait is positive and ≤5s, longer header wins, cancellation interrupts the wait.

## 4. Performance & Optimization

MLX runner kernel work (all in progress, split from #20296):
- **[#20340](https://github.com/ollama/ollama/pull/20340)** — Qwen MoE **routed-expert Metal kernels**: router top-k selection in one launch; prefill orders routes expert-major via counting scatter instead of two argsorts; short forwards multiply per-slot.
- **[#20339](https://github.com/ollama/ollama/pull/20339)** — **MXFP8** next-projection, hyper-connection and shared-expert kernels for Qwen4 / 3.8-flash-next. Decode is launch-count-bound, so single-row input projections share one launch and hyper-connection folds SiLU + stream mix into projection epilogues.
- **[#20342](https://github.com/ollama/ollama/pull/20342)** — **QSA fused sparse-attention kernels**: one launch prepares Q/K/V + indexer projections (norms, rotation, layout), one gates attention output; block selection reads raw per-head indexer scores instead of reduce/mask/sort on graph.

Concurrency (reported today, no fix PR yet):
- **[#20398](https://github.com/ollama/ollama/issues/20398)** — With `OLLAMA_NUM_PARALLEL=4`, total decode throughput drops **~43%** when slots are non-contiguous. Root cause: without a unified KV cache, concurrent sequences only decode efficiently in adjacent slots. Author proposes enabling `--kv-unified` by default when `NUM_PARALLEL > 1`.
- **[#20402](https://github.com/ollama/ollama/issues/20402)** — MLX runner, `OLLAMA_NUM_PARALLEL=4`, `qwen4:35b-a3b-nvfp4`: concurrent requests misread context (garbled); single-request traffic on ~7.5k tokens (system prompt + 12 tool schemas) is correct.
- **[#20385](https://github.com/ollama/ollama/pull/20385)** — Checkpoint test flake fix using `synctest`; removes fixed deadlines from conversation-preservation checks so slow CI doesn't fail valid saves.

## 5. Stability & Regressions

Ranked by severity:

1. **[#20402](https://github.com/ollama/ollama/issues/20402) [OPEN] — Concurrent-request context corruption on MLX** (`qwen4:35b-a3b-nvfp4`, `NUM_PARALLEL=4`). Silent wrong output for agent traffic — worst class of bug. No fix PR yet.
2. **[#20398](https://github.com/ollama/ollama/issues/20398) [OPEN] — ~43% decode throughput loss with 3+ concurrent requests** on bundled llama-server (non-contiguous slot placement). No fix PR; mitigation suggestion is `--kv-unified`.
3. **[#18772](https://github.com/ollama/ollama/issues/18772) / [#18773](https://github.com/ollama/ollama/pull/18773) — GPU index skew from zero-memory pseudo-devices.** `discover/llama_server.go` incremented the device index even for discarded devices (e.g., BLAS/Accelerate), shifting CUDA compute-capability and PCI metadata onto the wrong GPU and defeating architecture filtering. **Fix PR #18773 open** (remove increment only in the zero-memory branch).
4. **[#20177](https://github.com/ollama/ollama/issues/20177) [OPEN] — `qwen4:35b-a3b-nvfp4` refused on 32 GB Macs.** MLX load check counts host-backed PLE tables: "requires 33.4 GiB but only 24.5 GiB available." No fix PR.
5. **[#20378](https://github.com/ollama/ollama/issues/20378) [OPEN] — macOS tray app hang on launch**: main thread blocked in `LSSharedFileListItemResolve → NetFSMountURLSync` mounting an SMB login item. `ollama serve` child stays healthy (`/api/version`, `/api/tags` respond) — headless clients unaffected.
6. **[#20379](https://github.com/ollama/ollama/issues/20379) [OPEN] — macOS app silently falls back to empty default models dir** when `OLLAMA_MODELS` points at a volume that mounts after login; never switches back (`/api/tags` → `{"models":[]}`). No fix PR.
7. **[#16045](https://github.com/ollama/ollama/issues/16045) [CLOSED] — `web_search`/`web_fetch` return HTTP 200 with empty body** when Cloud weekly usage is exhausted, breaking JSON-expecting clients.
8. **[#19989](https://github.com/ollama/ollama/issues/19989) [CLOSED] — Windows junction (`mklink /j`) model storage shows empty `ollama list`** after moving `.ollama`; PR #19987 was blocked on branch permissions.
9. **[#20397](https://github.com/ollama/ollama/pull/20397) [OPEN] — Qwen tool-call parser rejects NUL bytes in arguments** (`XML syntax error: illegal character code U+0000`), failing the whole response. Fix PR open. Fixes #20319.
10. **[#20222](https://github.com/ollama/ollama/pull/20222) [OPEN] — Desktop drops explicit `think: false`** in `buildChatRequest`. Fix forwards the boolean. Related to #16016.
11. **[#20405](https://github.com/ollama/ollama/pull/20405) [OPEN] — Safetensors** scalar (0-D) tensor shapes serialized as JSON `null` instead of `[]`. Fix PR open.
12. **[#13607](https://github.com/ollama/ollama/issues/13607) [CLOSED] — Nemotron v2 MoE crash** (llama.cpp #18309 upstream fix pulled; resolves 500 / internal server errors).
13. **[#18544](https://github.com/ollama/ollama/issues/18544) [OPEN]** — `CLAUDE_CODE_AUTO_MODE_SERVER=1` unsupported; Claude Code auto-mode classifier requests aren't eligible. Feature request.

## 6. What This Means for Application Developers

- **Don't run `OLLAMA_NUM_PARALLEL > 1` on MLX today.** Roll back to serial (or `NUM_PARALLEL=1`) if you serve Qwen4-family models on Apple Silicon: concurrent traffic can return *wrong* answers (#20402), not just slow ones (#20398). The throughput penalty in #20398 is on the llama-server path; watch for a `--kv-unified` default.
- **Streaming parsers**: if you generated types from `docs/openapi.yaml`, the spec was under-declared — usage/timing fields arrive in the final `done: true` chunk of chat streams (#14680). Also handle **post-stream error events** (documented in #20391): the local server can emit an error after SSE has started, so don't treat first-byte success as success.
- **Tool-calling agents on Qwen**: NUL bytes in tool arguments currently poison the whole response (#20397). Sanitize binary/annotated payloads upstream until the PR lands.
- **Multi-GPU hosts**: if you pin devices by index or rely on architecture filtering, #18772 can route CUDA capability/PCI metadata to the wrong GPU; #18773 is the fix. AMD users get clearer UUID-based selection guidance (#20399).
- **Windows/macOS storage**: junction-based model dirs (#19989) and late-mounting volumes (#20379) both produce an empty model list while the server is otherwise healthy — check before chasing a deeper bug.
- **Community integrations** keep expanding: Hushavyr (VS Code security scanning), Dulus (terminal/desktop coding agent, `dulus --model ollama/<model>`), GyaanStack Apply (self-hosted job-application copilot) — see #19858, #20401, #20404.
- **Efficiency tip**: if you're on the MLX path, the incoming QSA and routed-expert kernels target launch-count-bound decode; expect meaningful per-token gains on Qwen4/3.8-flash-next once #20340/#20339/#20342 merge.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-12

## 1. Today's Highlights

LiteLLM shipped a burst of patch releases (v1.113.3, v1.112.5) alongside the v1.114.0 release candidate track, all now requiring cosign verification of the published GHCR images. Meanwhile, the most active work is concentrated in the Rust gateway and proxy layer: coordination Redis wiring, a Redis transaction buffer for spend logging, and an agent versioning/change-request workflow. MCP gateway issues continue to dominate the bug backlog, with several p1-severity problems around tool pinning, OAuth token exchange, and protocol-version negotiation still open.

## 2. Releases & Breaking Changes

- **[v1.114.0-rc.3]** — Latest release candidate; stable channel remains on the v1.113.x line. All released images are now signed and verifiable via `cosign verify` with the `BerriAI/project-releaser` OIDC identity. ([Releases](https://github.com/BerriAI/litellm/releases))
- **[v1.113.3 / v1.112.5]** — Patch releases on the stable branches with the same verification requirement.
- **Streaming usage chunk semantics** — PR [#47109](https://github.com/BerriAI/litellm/pull/47109) (merged, closed) changes the `include_usage` chunk to send `choices: []` instead of a fake empty choice, matching OpenAI. This is a behavioral breaking change for clients that assumed a populated choices array; strict clients like LangChain.js previously double-counted usage and should now be correct.
- **DB schema pinning with pgbouncer** — PR [#58304](https://github.com/BerriAI/litellm/pull/58304) relaxes the explicit `schema=public` pin introduced in #56466 for raw queries when `pgbouncer=true`, keeping Prisma's search-path behavior intact behind transaction poolers. Operators running pgbouncer should review before upgrading.

## 3. New Model & Hardware Support

- No new model or hardware backend support landed in the last 24h.
- In progress: **[#58298](https://github.com/BerriAI/litellm/pull/58298)** exposes MCP *skill discovery* — upstream MCP servers can publish skills explaining how to use their tools, discoverable through the same connection and access controls as tools.
- Fix in review: **[#58302](https://github.com/BerriAI/litellm/pull/58302)** forwards the `language` query parameter for Deepgram audio transcription, closing [#58273](https://github.com/BerriAI/litellm/issues/58273).

## 4. Performance & Optimization

- **MCP `tools/list` latency regression (open)** — Issue [#50065](https://github.com/BerriAI/litellm/issues/50065) reports 18–50s blocking on `tools/list` through `/mcp/` after upgrading v1.106.6 → v1.108.0, specifically for clients sending `notifications/initialized` with a pre-2026 protocol version (including the Python `mcp` SDK used by Open WebUI). This is the highest-impact performance item currently tracked; no fix PR yet.
- **Gateway Redis transaction buffer** — PR [#56804](https://github.com/BerriAI/litellm/pull/56804) teaches the spend log writer to use the Redis transaction buffer, and [#58277](https://github.com/BerriAI/litellm/pull/58277) serves Messages natively with buffering enabled. This targets write amplification on high-throughput proxies.
- **Guardrail latency** — Feature request [#52255](https://github.com/BerriAI/litellm/issues/52255) proposes screening only new messages in `decision_model` guardrails so latency stops scaling with conversation length.

## 5. Stability & Regressions

Ranked by severity:

1. **[p1] MCP OAuth token exchange failure** — [#42477](https://github.com/BerriAI/litellm/issues/42477): `oauth2`/`authorization_code` flows fail with a generic `"no usable access_token"` even when the upstream IdP returns a valid token. Breaks Slack-style MCP server integrations entirely. Open.
2. **[p1] JSON-defined OpenAI-like providers drop tools** — [#48145](https://github.com/BerriAI/litellm/issues/48145): models not in the catalog (e.g. `nano-gpt/z-ai/glm-5.3-flash`) silently lose tool definitions on 1.106. Regression from 1.81; open with root-cause analysis in thread.
3. **[p1] Azure Responses API bypasses router** — [#45033](https://github.com/BerriAI/litellm/issues/45033): `AzureOpenAI` client calls to `/openai/responses` pass through to `api.openai.com` instead of resolving against `model_list`. Two 👍; open.
4. **[p1] Anthropic api_base ignores configured api_key** — [#42172](https://github.com/BerriAI/litellm/issues/42172): third-party `api_base` for `anthropic/<model>` receives the client's Claude subscription OAuth token rather than the deployment key. Security-relevant; open.
5. **[p2] Budget overruns** — Two related open reports: [#43732](https://github.com/BerriAI/litellm/issues/43732) (keys re-admitted after 60s idle until batch writer flushes spend) and [#50125](https://github.com/BerriAI/litellm/issues/50125) (11 calls admitted on a 9-call budget). Both concern the read-before-write spend check.
6. **[p2] MCP tool pin ignores annotations** — [#44093](https://github.com/BerriAI/litellm/issues/44093): `readOnlyHint` can flip to destructive without a drift alert because the pin stores only `description` and `input_schema`.
7. **[p2] Bedrock streaming continues after client disconnect** — [#57987](https://github.com/BerriAI/litellm/issues/57987): `/v1/messages` to Bedrock runs to `max_tokens` after disconnect and bills the full response; `ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS=0` has no effect. Filed today.
8. **[p2] Protobuf CVE in published images** — [#55854](https://github.com/BerriAI/litellm/issues/55854): all released images ship `protobuf 5.29.6` (CVE-2025-4565); `grpcio-status 1.71.2` and a `ci-extra` pin block the upgrade to 6.31.1+.

Fix PRs are landing for related areas (Deepgram language param, pgbouncer schema, streaming usage chunk) but none of the above severity items have an attached fix branch yet.

## 6. What This Means for Application Developers

- **If you use strict OpenAI-compatible clients (LangChain.js et al.):** the `include_usage` chunk is now spec-correct (`choices: []`). Verify your token accounting no longer double-counts after upgrading to the release containing #47109.
- **If you run MCP servers through the gateway:** two open p1 issues (OAuth token exchange, `tools/list` blocking) mean you should pin to a known-good version and test MCP client compatibility — especially older protocol versions from the Python `mcp` SDK.
- **If you rely on budget enforcement:** spend checks are eventually consistent. Do not treat `max_budget` as a hard pre-flight ceiling; burst traffic can overshoot until the batch writer flushes. If you need strict per-tenant token quotas, the monthly-token budget feature ([#44555](https://github.com/BerriAI/litellm/issues/44555)) is still unimplemented.
- **If you deploy on Bedrock streaming:** client disconnects do not currently halt generation. Budget accordingly and watch [#57987](https://github.com/BerriAI/litellm/issues/57987).
- **If you operate on Kubernetes:** verify your image pulls against the new cosign identity — the signing pipeline moved to `BerriAI/project-releaser`. Add the `cosign verify` step to your admission policy.
- **If you use Terraform for org management:** PR [#49699](https://github.com/BerriAI/litellm/pull/49699) will surface out-of-band membership changes as drift; worth adopting once merged if you manage teams declaratively.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-12

## 1. Today's Highlights

Unsloth shipped **v0.1.933-beta**, headlined by **Qwen4 GGUF training** (now runnable on Kaggle's dual T4s, ~1.4x faster on 22 GB GPUs) plus a live Monitor page and a Characters feature. At the same time, the issue tracker is dominated by a **widespread decode-speed regression introduced by the bundled llama.cpp runtime** in 0.1.933 — multiple users on AMD and NVIDIA report 2–3x slower generation, with a fix PR already open (#22966). A large batch of infrastructure PRs from maintainer danielhanchen landed today targeting MoE expert sharding, FSDP2/TP/EP correctness, and GGUF export.

## 2. Releases & Breaking Changes

- **[v0.1.933-beta](https://github.com/unslothai/unsloth/releases)** — Qwen4 GGUF training, live Monitor page, character voices + 10 new characters, up to 72% faster Qwen4 on Mac, faster QLoRA on RTX GPUs.
- **⚠️ Bundled llama.cpp runtime changed** — the new runtime is the suspected cause of multiple decode regressions (see §5). Users on AMD (RX 6800 XT, RX 9070 XT) and RTX 3060 report speed drops after updating. If you are on 0.1.932-beta and throughput-critical, consider deferring the upgrade until #22966 merges.

## 3. New Model & Hardware Support

- **Qwen4 GGUF training** — full fine-tuning/training path for Qwen4 GGUFs, validated on Kaggle 2×T4 and 22 GB GPUs. [Release notes](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training)
- **Qwen4-35B-A3B (MoE)** — active focus area; new expert-parallel and TP sharding work targets this architecture specifically ([#23098](https://github.com/unslothai/unsloth/pull/23098), [#23082](https://github.com/unslothai/unsloth/pull/23082)).
- **NVFP4 / Inkling GGUF experts** — scaled routed-expert path reworked to avoid float32 activation copies ([#23084](https://github.com/unslothai/unsloth/pull/23084)); per-expert NVFP4 QAT fallback added for torchao < 0.18 ([#23096](https://github.com/unslothai/unsloth/pull/23096)).
- **Requested, not yet supported:** `Nanbeige/Nanbeige4.3-3B-GGUF` ([#23053](https://github.com/unslothai/unsloth/issues/23053)); additional cloud providers (Tencent TokenHub, Alibaba) ([#22852](https://github.com/unslothai/unsloth/issues/22852)); ExLlamaV3/tabbyapi engine loading of EXL3 models ([#22716](https://github.com/unslothai/unsloth/issues/22716), closed).

## 4. Performance & Optimization

- **Qwen4 GGUF training:** ~1.4x faster on 22 GB GPUs; up to 72% faster Qwen4 inference on Mac. ([release](https://github.com/unslothai/unsloth/releases))
- **ROCm expert-cache regression fix (open):** [#22966](https://github.com/unslothai/unsloth/pull/22966) restores the GPU expert-lookup copy and shrinks the prompt cache instead — addresses 49→18–20 tok/s drops on RX 6800 XT.
- **MoE expert sharding:** [#23098](https://github.com/unslothai/unsloth/pull/23098) builds only the local padded shard when experts don't divide evenly across TP/EP ranks (e.g., 128 experts, `UNSLOTH_PARALLEL=ep=3`), avoiding a zero-padded full-stack copy.
- **Spilled Qwen4 auto-context:** [#23082](https://github.com/unslothai/unsloth/pull/23082) trades Auto context length for expert cache on VRAM-constrained cards (e.g., 10 GB RTX 3080 with UD-IQ3_XXS).
- **FSDP2 8-bit optimizer export:** [#23091](https://github.com/unslothai/unsloth/pull/23091) gathers each decoded moment before decoding the next, bounding peak host memory during checkpoint save.
- **Muon 8-bit momentum resume:** [#23092](https://github.com/unslothai/unsloth/pull/23092) converts dense fp32 resume checkpoints in bounded tiles.
- **Gradient sync:** [#23087](https://github.com/unslothai/unsloth/pull/23087) replaces per-tensor `copy_` loops with one foreach copy per reduced bucket for EP replica and TP-DP average.
- **GGUF dense base export:** [#23085](https://github.com/unslothai/unsloth/pull/23085) flushes each full shard before copying the next weight to host, reducing peak RAM.
- **Misc:** TP vocab entropy backward tile reuse ([#23070](https://github.com/unslothai/unsloth/pull/23070)), TinyGEMM INT4 nibble-swap repacking fix ([#23079](https://github.com/unslothai/unsloth/pull/23079)), `load_in_8bit` auto-pick now checks the `device_map` target GPU rather than the current device ([#23095](https://github.com/unslothai/unsloth/pull/23095)).

## 5. Stability & Regressions

Ranked by severity:

1. **🔴 Decode speed regression in 0.1.933 (widespread).** Qwen4-35B-A3B IQ3_XXS: 49→18–20 tok/s on RX 6800 XT ([#22854](https://github.com/unslothai/unsloth/issues/22854)); ~50→30 tok/s on RX 9070 XT ([#22880](https://github.com/unslothai/unsloth/issues/22880)); 70→20 tok/s on RTX 3060 ([#22937](https://github.com/unslothai/unsloth/issues/22937)). **Fix PR open:** [#22966](https://github.com/unslothai/unsloth/pull/22966).
2. **🟠 Multi-GPU GGUF decode ~12x slower on Windows** — GPUs stuck in P8 (210/405 MHz) during generation, ~7–9 tok/s vs ~90–110 expected ([#22281](https://github.com/unslothai/unsloth/issues/22281)). No fix PR yet.
3. **🟠 Qwen4-35B-A3B GGUF merged export fails** on PLE/ngram embedding tensor mapping after successful AMD QLoRA training ([#22973](https://github.com/unslothai/unsloth/issues/22973)).
4. **🟠 Auto-context multi-model load refused** under "Keep multiple models loaded: Always" — contradictory error ("needs 0.5 GB, 16.1 GB free") ([#22358](https://github.com/unslothai/unsloth/issues/22358)).
5. **🟡 Strata engine crashes on Windows AMD** with CP932 encoding error after successful model load ([#22399](https://github.com/unslothai/unsloth/issues/22399), closed).
6. **🟡 Studio cannot discover/load `.strata` files** for built-in Strata engine ([#22388](https://github.com/unslothai/unsloth/issues/22388)).
7. **🟡 Windows Smart App Control blocks unsigned `libtorchaudio.pyd`** (`0xc0e90002`) ([#22805](https://github.com/unslothai/unsloth/issues/22805)).
8. **🟡 Prompt-prefix cache invalidated on every message** — conversation recall block moves to newest user message ([#22817](https://github.com/unslothai/unsloth/issues/22817)).
9. **🟡 Audio.cpp VRAM estimates far too high**, blocking even small models from loading ([#22815](https://github.com/unslothai/unsloth/issues/22815)).
10. **🟡 Model with Auto context not listed after download** ([#22251](https://github.com/unslothai/unsloth/issues/22251), closed); scheduled tasks timing out despite working in chat ([#22100](https://github.com/unslothai/unsloth/issues/22100), closed).

## 6. What This Means for Application Developers

- **Pin your runtime before upgrading.** 0.1.933-beta's bundled llama.cpp introduces real throughput regressions across AMD and NVIDIA. If you serve Qwen4-35B-A3B in production, validate against [#22966](https://github.com/unslothai/unsloth/pull/22966) before rolling out.
- **Prompt caching is fragile on the Connections path.** [#22817](https://github.com/unslothai/unsloth/issues/22817) means every new user turn can invalidate the prefix cache — budget accordingly if you rely on long system prompts for cost/latency.
- **Qwen4 MoE is the clear investment target.** Training (GGUF on T4s), expert-parallel sharding, and spill-aware context sizing are all landing in one cycle. If you're building on Qwen4-35B-A3B, track #23082/#23098 closely.
- **Checkpoint/resume gaps remain for Decision Trainer** — no periodic saving or resume support yet ([#22904](https://github.com/unslothai/unsloth/issues/22904)). Don't rely on long unattended training runs without external checkpointing.
- **Cloud provider flexibility is limited.** The Custom connection option can't set image/reasoning support or context limits ([#22852](https://github.com/unslothai/unsloth/issues/22852)) — relevant if you're routing to non-standard OpenAI-compatible endpoints.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*