# AI Infrastructure Digest 2026-12-05

> Generated: 2026-12-05 02:51 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Ecosystem
**Digest Date: 2026-12-05**

---

## 1. Ecosystem Overview

The AI infrastructure stack is converging on a shared event: **Qwen4-35B-A3B launched nearly simultaneously across every layer of the stack** — from serving engines (vLLM, SGLang) to local runtimes (llama.cpp, Ollama) and fine-tuning tooling (Unsloth). This day-zero parity is now table stakes, but the resulting rollout has exposed significant instability on the hybrid/recurrent `qwen4exp` architecture: prompt-cache invalidation, MLX panics, RDNA4 hangs, and spec-decode crashes appear in nearly every project's regression list. Meanwhile, serving engines are hardening their gateway-adjacent surfaces (Rust frontends, prefix-cache-aware routing, gRPC sidecars) and gateways (LiteLLM) are maturing agentic call types (MCP/A2A) into first-class cost routes. The overall signal is that the ecosystem is shifting from "can we serve this model?" to "can we serve it correctly, cheaply, and with agent-grade contracts?"

---

## 2. Activity Comparison

| Project | Issues (updated 24h) | PRs (updated 24h) | Release Status | Breaking Changes |
|---|---|---|---|---|
| **vLLM** | ~high (multiple trackers, 10 ranked regressions) | High (RFC + perf PRs active) | No release; RFC #25700 in flight | Envvar→config migration pending (#25700) |
| **SGLang** | Moderate–high (10 ranked items) | High (major CUDA 13.4/torch 2.15 upgrade) | **v1.0.0 shipped** | **Yes — stricter config validation rejects previously-ignored settings** |
| **llama.cpp** | **Very high (81 updated)** | Moderate–high (rolling builds b12991–b13002) | **v1.1.1 shipped** | **Yes — decision-model batch API reworked (pool spans/attention scopes); legacy `mmproj_model` event removed** |
| **Ollama** | High (Qwen4 regression cluster) | Moderate (fix PRs in flight) | **v0.40.21 shipped** | No formal break, but silent-failure regressions (JSON-schema, `/v1/responses`) |
| **LiteLLM** | High (10 ranked regressions) | High (streaming retry, cost-route refactors) | **v1.113.0-rc.2 / v1.112.2 / LTS v1.108.25** | Yes — usage-chunk shape change (#47109); Vertex slice forwarding (#55285) |
| **Unsloth** | **Very high (40 issues, 239 PRs)** | **Very high** | **v0.1.929-beta (Qwen4)** | No formal break; volatile beta churn |

**Takeaway:** llama.cpp and Unsloth show the highest raw activity, driven by Qwen4 bring-up. SGLang and llama.cpp are the only projects shipping *semantically breaking* changes (config strictness, batch API). LiteLLM has the most mature release-engineering posture (RC → stable → LTS, cosign-signed).

---

## 3. Model Support Race

**Qwen4-35B-A3B is the defining race of the day**, and support landed across the entire stack:

| Model / Arch | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **Qwen4-35B-A3B** | (MoE XPU variant) | (Ascend roadmap) | ✅ v1.1.1 | ✅ v0.40.21 | ✅ v0.1.929-beta |
| **DeepSeek-V4 / V4.1** | ✅ (DFly2 spec decode) | ✅ (HiCache partial offload) | ✅ (regression fixed) | — | — |
| **Mistral-Large-4 (1T MoE)** | — | ✅ | — | — | — |
| **Nemotron / Nemotron Lightning** | ✅ (ASR streaming req) | — | ✅ (OpenVINO) | — | — |
| **Hy4 / Hunyuan (VLM)** | — | ✅ (DFly spec decode) | — | — | — |
| **MiniCPM5 MoE** | — | — | ✅ | — | — |
| **Gemma4 vision/audio** | — | — | — | ✅ (capability fix) | — |

**Who's ahead:**
- **SGLang** leads on *breadth of frontier architectures* — Hy4, Mistral-Large-4, Qwen4 Ascend day-0, plus speculative decoding integration (DSpark/DFly) across multiple models.
- **llama.cpp** leads on *backend coverage* — new ggml-freetpu, SYCL XMX, OpenCL, SVE, Hexagon DSP, plus new quant types (JQ*_K).
- **vLLM** leads on *hardware diversity for serving* — Intel XPU, ROCm gfx1151, SM90 MXFP4, with FlashInfer MoE-EP.
- **Ollama/Unsloth** lead on *consumer-accessible day-zero* — Qwen4 runnable from ~9.3 GB RAM, with Dynamic GGUFs.

**Verdict:** No single winner — SGLang wins on model breadth, llama.cpp on backend breadth, vLLM on hardware breadth. Qwen4 day-zero is universal; the differentiator is now *stability on that model*, where everyone is losing.

---

## 4. Performance Frontier

Optimization effort is concentrated in five distinct theaters:

**KV Cache & Prefix Reuse (the hottest battleground)**
- vLLM: ShmTensorArena copy-on-critical-path (#71938), KV offload region overwrite (#71800), tiered offload promotion bug (#49902).
- SGLang: HiCache partial offload for DSV4.1 (#54431), fast-file L3 prefetch fixes (#51608, #50535).
- Unsloth: **The dominant pain** — prompt-cache invalidation forcing 40K–100K token re-prefills (#21521–#21523).
- LiteLLM: Vertex prompt-cache regression vs. Bedrock (#56268) — a *cost* issue at the gateway layer.

**Batching & Scheduling**
- vLLM: TritonMLA decode output allocation (#72020), FlashInfer batch-invariant kernels tracker (#70948).
- SGLang: overlap scheduling in Hy4 DFly spec decode.
- Ollama: MLX shared draft forwards across concurrent requests (#19769).

**Quantization**
- llama.cpp: new JQ2_K–JQ6_K types, OpenVINO Q2_0, SYCL weight-scale kernels.
- SGLang: SM90 MXFP4 Marlin runner (#54712), SM120 NVFP4 Beam (#52910).
- vLLM: Ergo ReLU² MXFP4 (#72017), ROCm W8A8 blockscale (#63199).
- Unsloth: PrismML ternary quants (PQ2_0/PTQ1_0) requested.

**Distributed Serving**
- vLLM: gRPC sidecar (#65503/#67652), forwarded prompt-token-IDs RFC (#65502).
- SGLang: sgl-router loopback mode (#55024), PD-role-aware EndpointSlice rediscovery (#53570).

**Kernels & JIT Elimination**
- vLLM: "Zero JIT compilation at runtime" tracker (#49349), Triton autotuned fused MoE (#61688).
- llama.cpp: **Hexagon DSP burst** (DSV4_HC_COMB, FA opt, fused GLU/W8A8).
- Ollama: Inkling 2 Mini fused convolutions (#20127).

**Takeaway:** KV cache correctness/performance is now the #1 cross-project concern — it's simultaneously a *latency* problem (re-prefill), a *cost* problem (cache-read economics), and a *correctness* problem (batch invariance).

---

## 5. Layer Positioning

| Layer | Projects | Core Function | Current Focus |
|---|---|---|---|
| **Serving engine (server-side, multi-GPU)** | **vLLM, SGLang** | High-throughput production inference, distributed serving, spec decode | Rust frontend parity, gateway integration, batch invariance, KV offload |
| **Local runtime (single-machine, edge)** | **llama.cpp, Ollama** | On-device inference, broad backend coverage, consumer hardware | Qwen4 stability, new backends (Hexagon, SYCL, FreeTPU), quant diversity |
| **Gateway / router (ingress)** | **LiteLLM** | Multi-provider routing, cost policy, agentic call types | MCP/A2A cost routes, streaming reliability, prompt-cache routing |
| **Training / fine-tuning** | **Unsloth** | LoRA/QLoRA, GGUF training, quantized fine-tuning | Qwen4 support, LoRA-on-GGUF, prompt-cache stability |

**Key positioning observations:**
- **vLLM and SGLang are converging on the gateway boundary** — vLLM's gRPC sidecar and SGLang's sgl-router loopback mean both engines now offer ingress-adjacent functionality, encroaching on LiteLLM's traditional layer.
- **llama.cpp and Ollama are diverging on backend strategy** — llama.cpp pursues maximal backend breadth (FreeTPU, Hexagon, SYCL, OpenCL), while Ollama focuses on curated, user-facing model support with MLX/CUDA/ROCm.
- **LiteLLM is the only pure gateway** and is defensively expanding into agentic call types (MCP/A2A) — a moat-building move as engines absorb basic routing.
- **Unsloth sits alone at the training layer** but is increasingly blurring into inference (LoRA-on-GGUF, bundled inference engines, Studio).

---

## 6. Trend Signals

**Trend 1 — Qwen4 day-zero is universal; stability is the real differentiator.**
Every project shipped Qwen4 support within 24h, but every project also shipped Qwen4 regressions: vLLM (MoE XPU), SGLang (no fix yet), llama.cpp (CUDA illegal access at draft-mtp depth ≥2), Ollama (MLX PLE panic, RDNA4 hangs), Unsloth (40K–100K re-prefill). **Developers should pin to specific builds and validate on their hardware before promoting Qwen4 to production.**

**Trend 2 — Prompt caching is the new correctness frontier.**
Between Unsloth's cache-invalidation bugs (#21521–#21523), LiteLLM's Vertex cache regression (#56268), and vLLM's batch-invariance tracker (#70948), prefix caching has shifted from a perf optimization to a *correctness and cost contract*. **Agents with dynamic system prompts or tool-result rewriting are most exposed.**

**Trend 3 — Speculative decoding is powerful but fragile.**
vLLM (DFly2), SGLang (DFly/DSpark), llama.cpp (draft-mtp), and Ollama (draft_num_predict) all rely on spec decode, yet all report crashes or suboptimal defaults: llama.cpp has three open MTP crashes, Ollama's default `draft_num_predict=4` is *worse* than `2` for chat. **Tune per workload; don't trust defaults.**

**Trend 4 — Gateways are becoming agent-native.**
LiteLLM's MCP/A2A cost routes (#56391/#56393) and vLLM's prefix-cache-aware routing RFC signal that the gateway layer is being re-architected around *agent traffic patterns* (parallel tool calls, multi-turn state, cache-aware routing) rather than simple request forwarding.

**Trend 5 — Silent failures are the most dangerous class of bug.**
Ollama's JSON-schema returning HTTP 200 with empty body (#19918), SGLang's Qwen3-MoE loader silently skipping experts (#55479), and LiteLLM's Mistral `model_length`→`stop` mapping (#55758) all produce *plausible-looking but wrong* output. **For agent developers: treat HTTP 200 as insufficient; validate body shape, finish reasons, and schema conformance explicitly.**

**Trend 6 — Envvar-based configuration is being deprecated.**
vLLM's RFC #25700 and SGLang's v1.0.0 config strictness both signal a move away from envvar-driven behavior. **Deployment templates that inject behavior via envvars (attention backend, KV layout) will need migration.**

**Trend 7 — Quantization is diversifying faster than validation.**
New quant types (JQ*_K, Q2_0, PQ2_0/PTQ1_0) are landing across projects, but backend-specific behavior varies (Metal/CUDA/Vulkan/SYCL/OpenCL). **Edge deployments should expect more options but more per-target validation burden.**

---

### Recommended Actions for Decision-Makers

1. **Pin versions aggressively.** No project's latest release is safe for Qwen4 in production without workload-specific validation.
2. **Audit prompt-cache assumptions.** Static system prompts, no mid-session tool-result rewriting, and explicit cache-hit monitoring are now baseline requirements.
3. **Treat gateways as agent infrastructure.** Instrument LiteLLM for MCP/A2A cost routes and add type guards for callbacks/OTel.
4. **Watch the config migration wave.** vLLM envvar RFC and SGLang v1.0.0 strictness are the leading edge; expect the rest of the stack to follow.
5. **Budget for spec-decode tuning.** Defaults are wrong for at least one workload class in every engine; per-workload benchmarking is mandatory.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-05

## 1. Today's Highlights
No new releases landed in the last 24h, but the project saw significant RFC and roadmap activity. The Rust frontend's feature-parity roadmap (#44280, 66 comments) and ViT full-CUDA-graph tracking (#38175, 56 comments) remain the most active discussions. On the performance front, several PRs target decode-path host overhead and MoE benchmarking, while a critical V1 engine deadlock (#37729) and a DeepSeek-V4 FlashMLA regression (#49922) continue to attract attention.

## 2. Releases & Breaking Changes
No new releases in the last 24h. No breaking changes announced. Ongoing config-hygiene work is worth watching: RFC #25700 ("Limit the use of envvars in vLLM") proposes migrating attention-backend, all2all-kernel, and KV-cache-layout envvars to first-class configs — expect future migration friction for deployments relying on env-var overrides.
- https://github.com/vllm-project/vllm/issues/25700

## 3. New Model & Hardware Support
- **Qwen4 MoE on Intel XPU** — PR #71866 enables Qwen4 MoE on XPU, adapted from the NVIDIA backend with QSA selection and dummy-inference regression tests. https://github.com/vllm-project/vllm/pull/71866
- **DeepSeek-V4.1 with DFly2 speculative decoding** — PR #70137 adds support for the standalone DS-V4.1-Flash-DFly2-B6 checkpoint. https://github.com/vllm-project/vllm/pull/70137
- **NVIDIA Nemotron 3.5 ASR Streaming (0.6B)** — feature request #47455 for the multilingual streaming ASR model. https://github.com/vllm-project/vllm/issues/47455
- **FlashInfer MoE-EP for Ergo ReLU² MXFP4 on Hopper** — PR #72017 adds a ReLU² SM90 MXFP4 expert kernel, blocked on an upstream FlashInfer pin. https://github.com/vllm-project/vllm/pull/72017
- **ROCm gfx1151 W8A8 blockscale skinny GEMM** — PR #63199 targets small-M serving shapes on Strix Halo / local deployments. https://github.com/vllm-project/vllm/pull/63199

## 4. Performance & Optimization
- **TritonMLA decode output allocation** — PR #72020 replaces eager mixed-step decode output allocation with `torch.empty`, removing host overhead on the critical path in piecewise CUDA graphs. https://github.com/vllm-project/vllm/pull/72020
- **ShmTensorArena copy on engine step critical path** — issue #71938 reports large `prompt_embeds` tensors being synchronously copied in `MessageQueue.enqueue`, stalling all running requests when `--enable-shm-tensor-arena` is set. https://github.com/vllm-project/vllm/issues/71938
- **MoE benchmark L2-flush control** — PR #72021 adds `--l2-state {auto,cold,warm}` to `benchmark_moe.py` for reproducible per-call read-only L2 flushing. https://github.com/vllm-project/vllm/pull/72021
- **Triton autotuned fused MoE** — PR #61688 lets GPUs/models without bundled `fused_moe/configs/*.json` tune launch configs at startup instead of falling back to heuristics. https://github.com/vllm-project/vllm/pull/61688
- **ROCm Qwen3.8-2.4T decode specialization** — PR #67421 adds a monokernel path up to 32 rows on MI355X, targeting the per-layer chain bottleneck at low/medium concurrency. https://github.com/vllm-project/vllm/pull/67421
- **FlashInfer batch-invariant kernels tracker** — issue #70948 tracks adopting `batch_invariant=True` kernels (Kimi-K3.1 as first example) to cut the throughput cost of `VLLM_BATCH_INVARIANT=1` for RL rollouts. https://github.com/vllm-project/vllm/issues/70948
- **Zero JIT compilation at runtime** — tracker #49349 continues de-JITification across model families (DeepSeek V4 etc.). https://github.com/vllm-project/vllm/issues/49349

## 5. Stability & Regressions
Ranked by severity:
1. **V1 engine core deadlock under concurrent load** (fp8 + prefix caching + Qwen3.5) — issue #37729, 38 comments, open since March, still active. No fix PR referenced. https://github.com/vllm-project/vllm/issues/37729
2. **DeepSeek-V4 FlashMLA assertion regression on v0.26.0** — `res == CUresult::CUDA_SUCCESS failed` in `phase1.cuh`; works on v0.25.0. Issue #49922. https://github.com/vllm-project/vllm/issues/49922
3. **EngineCore crash on async KV connector race** — `assert req_id in self.requests` in `_update_from_kv_xfer_finished` when a connector reports a finished transfer for an aborted request. Issue #43226. https://github.com/vllm-project/vllm/issues/43226
4. **Qwen3.8-Flash-Next >100k-token prefill hang** — worker GPU stream hangs on GB10 (sm121) at TP4+EP. Issue #54629. https://github.com/vllm-project/vllm/issues/54629
5. **Prefix-caching batch-invariance bug** — first request differs from subsequent identical requests at temperature=0. Issue #40896. https://github.com/vllm-project/vllm/issues/40896
6. **Tiered KV offload promotes every waiting request** — fills primary DRAM pool (issue #49902, closed/stale). https://github.com/vllm-project/vllm/issues/49902
7. **NIXL listener bind failure hangs startup** — fix PR #61472 makes startup fail fast when the side-channel port is taken. https://github.com/vllm-project/vllm/pull/61472
8. **KV offload mixed-width region overwrite** — fix PR #71800 preserves transfer regions when pages differ in width. https://github.com/vllm-project/vllm/pull/71800
9. **Qwen4Exp MTP lm_head missing quant_config** — fix PR #71999 (closed) passes `quant_config` so FP8 drafter heads load correctly. https://github.com/vllm-project/vllm/pull/71999
10. **`--max-model-len auto` fails without config length key** — fix PR #71852. https://github.com/vllm-project/vllm/pull/71852

## 6. What This Means for Application Developers
- **Gateway and router integrations are maturing fast.** The `vllm.Render` gRPC sidecar (#65503, #67652) and forwarded prompt-token-IDs RFC (#65502) mean prefix-cache-aware routing at ingress is becoming a first-class, supported pattern rather than a hack — relevant if you operate an LLM gateway in front of vLLM.
- **Rust frontend is a drop-in but not yet at parity.** If you're evaluating `VLLM_USE_RUST_FRONTEND=1`, check the roadmap (#44280); multimodal `function_call_output` gaps (PR #69671) currently break Codex CLI-style image tool outputs.
- **RL and batch-invariance users get cheaper correctness.** The FlashInfer batch-invariant tracker (#70948) plus docs pointing to zero-mismatch recipes (PR #66550) target the throughput penalty of bit-exact rollout logprobs.
- **Watch the envvar-to-config migration.** If your deployment templates inject behavior via envvars (attention backend, KV layout), RFC #25700 signals those knobs will move to configs.
- **Known landmines:** avoid fp8 + prefix caching + Qwen3.5 on V1 until #37729 is resolved; pin below v0.26.0 for DeepSeek-V4 serving if you hit the FlashMLA assertion (#49922).

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-05

## 1. Today's Highlights

SGLang ships its **v1.0.0** release, opening the 1.x line with stricter configuration-validation semantics (unsupported settings now rejected rather than silently ignored). On the infrastructure side, the day is dominated by a large **CUDA 13.4 / torch 2.15** dependency upgrade PR, a new **Hy4 multi-modal + DFly speculative decoding** feature, and **NVIDIA GB300 non-root CI** enablement. Two medium-severity weight-loading correctness bugs were reported today (Qwen3-MoE fused-expert loading and GGUF validation gaps).

## 2. Releases & Breaking Changes

- **v1.0.0** — First release of the 1.x line, consolidating the 0.5 series. The headline behavioral change: **settings that were previously adjusted or ignored are now rejected at startup**. Operators upgrading from 0.5.x should audit their launch flags and configs for anything the server previously accepted-but-ignored. Migration notes are for a full compatibility contract.
  [sgl-project/sglang v1.0.0](https://github.com/sgl-project/sglang/releases)

## 3. New Model & Hardware Support

- **Hy4 (Hunyuan)** — Vision-language serving with image/video processing, mRoPE, FP8 quantization, multimodal weight loading, and auto-detected reasoning/tool parsers. Adds **DFly speculative decoding** (composite draft+target CUDA graphs, breakable prefill graphs, overlap scheduling). [PR #51672](https://github.com/sgl-project/sglang/pull/51672)
- **Mistral-Large-4** — 1T-param / 52B-active multimodal MoE (Pixtral vision, MLA+DSA sparse attention top-k 2048, cross-layer KV sharing, 1M-context YaRN, bundled DSpark draft head). [PR #47271](https://github.com/sgl-project/sglang/pull/47271)
- **Qwen4-35B-A3B on Ascend 950 (arch35)** — Day-0 bring-up roadmap for FP8 block-quantized and BF16, with/without MTP. [Issue #55298](https://github.com/sgl-project/sglang/issues/55298)
- **NVFP4 Beam on RTX PRO 6000 (SM120)** — Adds SM120-compatible `flashinfer_cutlass` MoE runner, since trtllm-gen MoE kernels are SM100-only. [PR #52910](https://github.com/sgl-project/sglang/pull/52910)
- **Ascend NPU: eager Paged Experts** — Keeps all routed experts in pinned host memory with K slots per layer on-device. [PR #51878](https://github.com/sgl-project/sglang/pull/51878)
- **HIP VMM support for weight-cache** (`vmm_fd`) — ROCm equivalent of the CUDA path, letting engines map cached GPU weights after daemon exit. [PR #54956](https://github.com/sgl-project/sglang/pull/54956)

## 4. Performance & Optimization

- **Torch 2.15 / CUDA 13.4 upgrade** — Every shipped wheel built in CI, full NVIDIA PR suite run against them. [PR #51372](https://github.com/sgl-project/sglang/pull/51372)
- **gpt_oss SM90 MXFP4** — Switches to Marlin MXFP4 MoE runner + block-sharded TP; avoids the cutlass_sm90 W4A16 fallback that hurt small-batch latency. [PR #54712](https://github.com/sgl-project/sglang/pull/54712)
- **HiCache partial offload for DeepSeek-V4.1** — Under decoder bounded replay, only early SWA layers are backed up, reclaiming ~half the host SWA pool currently filled with unread rows. [PR #54431](https://github.com/sgl-project/sglang/pull/54431)
- **GDN prefill** — Split-plane conv and sparse checkpoints around FlashInfer prefill, removing two L2-normalization launches. [PR #55079](https://github.com/sgl-project/sglang/pull/55079)
- **DSpark/dflash: narrower drafts** — Drafts at half/quarter target hidden width with an input adapter, retaining most acceptance length. [PR #54229](https://github.com/sgl-project/sglang/pull/54229)

## 5. Stability & Regressions

Ranked by severity:

1. **[HIGH] Qwen3-MoE loader silently skips fused-expert checkpoints (transformers 5 layout)** — runs with uninitialized experts and produces garbage; no log. No fix PR yet. [Issue #55479](https://github.com/sgl-project/sglang/issues/55479)
2. **[HIGH] DSV4.1 Flash + DSPARK OOM** — CUDA caching allocator exhausts GPU memory under sustained max-batch decode every 15–25 min while KV pool is only 29% used. [Issue #43486](https://github.com/sgl-project/sglang/issues/43486)
3. **[MED] `stop_regex` evaluated on the scheduler thread** — crafted regex can block all decoding for minutes; private security advisory submitted. [Issue #51834](https://github.com/sgl-project/sglang/issues/51834)
4. **[MED] `moeTopK` routing bug** — routes to expert 0 and fabricates weights >1.0 when `sigmoid + correction_bias <= -1.0f`. [Issue #54752](https://github.com/sgl-project/sglang/issues/54752)
5. **[MED] GGUF quantization missing weight-type/byte-length validation** in `GGUFLinearMethod`/`GGUFMoEMethod`/`dequantize_gguf_weight`. [Issue #55360](https://github.com/sgl-project/sglang/issues/55360)
6. **[MED] EAGLE/NEXTN crash** without `--speculative-num-draft-tokens` — `max()` compares `None` with `int`. [Issue #55478](https://github.com/sgl-project/sglang/issues/55478)
7. **[MED] HiCache fast-file bugs** — L3 prefetch under CP never completes ([#51608](https://github.com/sgl-project/sglang/issues/51608)); fastfile reuses space reserved by pending writes ([#50535](https://github.com/sgl-project/sglang/issues/50535)); pending-write accounting in min-free-space check ([PR #51950](https://github.com/sgl-project/sglang/pull/51950)); published pages must stay accounted after failed write ([PR #55103](https://github.com/sgl-project/sglang/pull/55103)).
8. **[LOW] Idle HF100 boost clocks** — server initializes CUDA at import; idle GPUs hold context and waste ~47 W/H100; `CUDA_DISABLE_PERF_BOOST` only works pre-launch. [Issue #55056](https://github.com/sgl-project/sglang/issues/55056)

## 6. What This Means for Application Developers

- **Audit configs before the 1.x upgrade.** v1.0.0 rejects settings that previously worked by accident. If you launch with untested or legacy flags, expect startup failure — treat that as a strictness fix, not a regression.
- **The Qwen3-MoE fused-checkpoint bug (transformers 5) is a silent-corruption hazard.** If any serving path loads Qwen3-MoE from a fused checkpoint, generation may return garbage with no error. Verify model outputs before promoting to production.
- **Speculative decoding configuration is fragile in two ways:** a missing `--speculative-num-draft-tokens` crashes the EAGLE/NEXTN path, and the `moeTopK` bug can distort routing under certain dequant bias conditions. Pin explicit draft-token counts.
- **Gateway/router features are maturing** — the `sgl-router` loopback mode over `sglang.api.v1` ([#55024](https://github.com/sgl-project/sglang/issues/55024)) and PD-role-aware EndpointSlice rediscovery ([#53570](https://github.com/sgl-project/sglang/issues/53570)) target Kubernetes-native serving, matching the `llm-d`/RBG integration direction.
- **MoE serving on mixed hardware is improving** with the SM90 MXFP4 Marlin runner and SM120 NVFP4 Beam support — if you're on Hopper or RTX PRO 6000 Blackwell, these are the paths to prefer for MXFP4/NVFP4 checkpoints.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-05

## 1. Today's Highlights

llama.cpp shipped **v1.1.1**, headlined by Qwen4-35B-A3B, Amazon-FMR/Ergo (1.1T MoE), clef-omni, Apertus v1.5, and MiniCPM5 MoE support, alongside a reworked decision-model batch API (pool spans + attention scopes) and background shell tasks in `llama-server`. The Hexagon backend saw a dense burst of DSP-side work (DSV4_HC_COMB op, FlashAttention optimizations, fused GLU / W8A8 matmul tuning), while long-standing Vulkan and CUDA correctness/perf issues continue to accumulate around spec decoding and MTP. Issue volume is high (81 updated), dominated by Vulkan regressions and `draft-mtp` edge cases.

## 2. Releases & Breaking Changes

- **v1.1.1** ([release](https://github.com/ggml-org/llama.cpp/releases)) — Adds Qwen4-35B-A3B, Amazon-FMR/Ergo (1.1T MoE), clef-omni, Apertus v1.5, MiniCPM5 MoE. **API change:** decision-model batch API reworked into **pool spans and attention scopes** — internal graph/API consumers should review before upgrading. New: background tasks for the built-in shell tool in `llama-server`.
- **b13002 / b13001 / b13000 / b12999 / b12997 / b12995 / b12994 / b12992 / b12991** — Rolling builds. Notable cleanup: `b12991` removes the **legacy `mmproj_model` loading event** in `llama-server` ([PR #33676](https://github.com/ggml-org/llama.cpp/pull/33676)) — multimodal clients relying on that event need to migrate.
- **b12999** ([PR #33701](https://github.com/ggml-org/llama.cpp/pull/33701)) — `tool_choice` now applied in the Qwen3-Coder parser (named tool enforcement).
- **b13000** ([PR #33555](https://github.com/ggml-org/llama.cpp/pull/33555)) — Media marking via Jinja bitmask; consolidates `get_media_marker`.

## 3. New Model & Hardware Support

- **Models:** Qwen4-35B-A3B, Amazon-FMR/Ergo (1.1T MoE), clef-omni, Apertus v1.5 (text), MiniCPM5 MoE (v1.1.1). OpenVINO adds **Nemotron Lightning** and **LFM3** text inference plus **Bonsai 2** ([PR #33652](https://github.com/ggml-org/llama.cpp/pull/33652)). Llama4 gains `rope_pattern` support for all-RoPE layouts (Llama-Guard-4-12B) ([PR #33758](https://github.com/ggml-org/llama.cpp/pull/33758)).
- **Quantization:** New `JQ2_K`–`JQ6_K` types (CPU/Metal/CUDA/Vulkan) under review ([PR #30718](https://github.com/ggml-org/llama.cpp/pull/30718)); OpenVINO adds **Q2_0** ([PR #33652](https://github.com/ggml-org/llama.cpp/pull/33652)).
- **Hardware/backends:** New **ggml-freetpu** backend (F32 MUL_MAT) ([PR #33715](https://github.com/ggml-org/llama.cpp/pull/33715)); SYCL weight-scale support in MUL_MAT/MUL_MAT_ID ([PR #33385](https://github.com/ggml-org/llama.cpp/pull/33385)); SYCL XMX compat layer ([PR #32728](https://github.com/ggml-org/llama.cpp/pull/32728)); SVE F8_E4M3×F32 dot path ([PR #33516](https://github.com/ggml-org/llama.cpp/pull/33516)); OpenCL f16 fill ([PR #33678](https://github.com/ggml-org/llama.cpp/pull/33678)).

## 4. Performance & Optimization

- **Hexagon (biggest landing today):** DSV4_HC_COMB op + DMA-only data path with zero in-loop spills ([b13002](https://github.com/ggml-org/llama.cpp/commit/b13002)); FlashAttention optimizations + MatMul quant-scale follow-up ([b13001](https://github.com/ggml-org/llama.cpp/commit/b13001)); fused GLU and W8A8 rescale optimization ([b12997](https://github.com/ggml-org/llama.cpp/commit/b12997)).
- **Vulkan:** Flash Attention flip shader tuned for RDNA3/4 large ubatch ([b12994](https://github.com/ggml-org/llama.cpp/commit/b12994)).
- **OpenCL (in review):** dp4a MoE GEMM improvements for Adreno 850 + f16/bf16 experts ([PR #30181](https://github.com/ggml-org/llama.cpp/pull/30181)); direct GDN state reads/writes from recurrent cache ([#30360](https://github.com/ggml-org/llama.cpp/pull/30360), [#30359](https://github.com/ggml-org/llama.cpp/pull/30359)); fused residual→rms_norm ([PR #30184](https://github.com/ggml-org/llama.cpp/pull/30184)).
- **CPU:** Sampler penalty speedup on full-vocab candidates ([PR #33509](https://github.com/ggml-org/llama.cpp/pull/33509)).
- **Reported regressions to watch (numbers):** Vulkan Arc B580 gemma4 decode **−5%** since #29622 ([#30018](https://github.com/ggml-org/llama.cpp/issues/30018)); Arc Pro B60 tg128 **20.1→13.0 t/s**, pp512 **1117→821 t/s** ([#31557](https://github.com/ggml-org/llama.cpp/issues/31557)); Metal `draft-dflash2` pp **~3% slower** ([#33399](https://github.com/ggml-org/llama.cpp/issues/33399)).

## 5. Stability & Regressions

Ranked by severity:

1. **CUDA illegal memory access, `draft-mtp` depth ≥2 on Qwen4-35B-A3B** ([#33673](https://github.com/ggml-org/llama.cpp/issues/33673), open) — MTP replay path; new, high-impact for spec-decode users.
2. **`qwen4exp` + `--spec-type draft-mtp` aborts on server start** — `GGML_ASSERT(buffer)` in `llm_graph_input_kpool::set_input` ([#30860](https://github.com/ggml-org/llama.cpp/issues/30860), open, with proposed fix).
3. **`qwen4exp` + `draft-mtp` + `--kv-unified` + `--parallel N>1` fails every request** (`decode: Compute error`) ([#30368](https://github.com/ggml-org/llama.cpp/issues/30368), open).
4. **`/v1/responses` contract violations:** truncated tool calls reported as completed; `function_call_arguments.done` never emitted ([#30773](https://github.com/ggml-org/llama.cpp/issues/30773), open).
5. **Hexagon vision encoder corruption** (HTP v75, image-shape dependent, garbled output) ([#31104](https://github.com/ggml-org/llama.cpp/issues/31104), open).
6. **AMD CDNA2 (gfx90a) build failure** ([#30869](https://github.com/ggml-org/llama.cpp/issues/30869), open).
7. **SYCL `--fit` memory accounting overflow** with Arc B70 ([#27595](https://github.com/ggml-org/llama.cpp/issues/27595), open).
8. **RPC: DeepSeek V4 output degenerates to repeated token with 2 workers** ([#30794](https://github.com/ggml-org/llama.cpp/issues/30794), **closed** — resolved).
9. Vulkan device-lost ([#27076](https://github.com/ggml-org/llama.cpp/issues/27076)) and various stale UV/unified-Vulkan perf reports remain open without fixes.
10. **Tool/JSON schema 400s** with `add_space_prefix: true` ([#33018](https://github.com/ggml-org/llama.cpp/issues/33018), open, 17 👍).

## 6. What This Means for Application Developers

- **Spec decoding is not yet safe for Qwen4-family + MTP at depth ≥2 or multi-slot servers.** If you rely on `--spec-type draft-mtp`, pin to a known-good build and avoid combinations with `--kv-unified`/`--parallel` until the CUDA/kpool asserts are fixed.
- **Plan for the `mmproj_model` legacy event removal** if you consume server loading events for multimodal routing (b12991).
- **The v1.1.1 batch API rework (pool spans / attention scopes)** is the one non-trivial interface change — audit any code that constructs decision-model batches.
- **`/v1/responses` still diverges from OpenAI's streaming contract** for tool calls; if you're building OpenAI-compatible agents, handle missing `function_call_arguments.done` and treat truncated calls as failed rather than trusting `completed`.
- **Tool/structured-output reliability improved for Qwen3-Coder** (named `tool_choice`), but the `add_space_prefix` 400 bug remains for some templates — a real blocker for strict JSON-schema use cases.
- **Quantization is diversifying fast** (`JQ*_K`, Q2_0, weight-scale kernels) — if you run edge/low-bit inference, expect more quant options but also more backend-specific behavior to validate per target (Metal/CUDA/Vulkan/SYCL/OpenCL).
- **CPU host-memory reporting is being made accurate on Linux UMA systems** (DGX Spark, AI Max+ 395) ([PR #33755](https://github.com/ggml-org/llama.cpp/pull/33755)) — affects `--fit`-style auto-sizing decisions; current behavior overestimates free RAM.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-05

## 1. Today's Highlights

Ollama shipped **v0.40.21**, headlined by day-zero support for Alibaba's **Qwen4-35B-A3B** MoE model, but the release has immediately surfaced a cluster of MoE-specific regressions across CUDA, MLX, and Windows/ROCm backends. The bulk of today's activity centers on **Qwen4 serving stability** (PLE lookup panics, MLX attention crashes, VRAM accounting for draft/vision models) and **OpenAI/Anthropic compatibility gaps** in the `/v1/responses` and `/v1/chat/completions` endpoints, with fix PRs already in flight.

## 2. Releases & Breaking Changes

- **v0.40.21** — Adds Qwen4-35B-A3B support and `sm120` to the CUDA Windows-on-ARM preset. ([release](https://github.com/ollama/ollama/releases))
- **Regression risk (no fix yet):** `num_thread` is a per-request option with no upper bound — a client passing an extreme value stalls the runner for *all* concurrent requests until load timeout. Fix PR #20188 caps `num_thread` at CPU count. ([PR #20188](https://github.com/ollama/ollama/pull/20188))
- **YaRN default-on** in qwen3.5 (since v0.40.15) breaks older/limited hardware setups; users are requesting opt-out and older model revision pinning. ([Issue #20134](https://github.com/ollama/ollama/issues/20134))
- **Qwen4 reasoning effort** is being normalized: `medium`/`max` aliases dropped; publisher `"off"` now accepted alongside boolean `false` to disable thinking. ([PR #20178](https://github.com/ollama/ollama/pull/20178), [PR #20185](https://github.com/ollama/ollama/pull/20185))

## 3. New Model & Hardware Support

- **Qwen4-35B-A3B** (MoE, ~36 GB Q4_K_M) — new flagship in v0.40.21. ([Issue #20187](https://github.com/ollama/ollama/issues/20187))
- **EmbeddingGemma 2** — vision reference now uses the correct 280-token-per-image budget instead of llama-server's 70–1120 adaptive sizing. ([PR #20157](https://github.com/ollama/ollama/pull/20157))
- **Gemma4 vision/audio** capability reporting fixed for single-GGUF unified models. ([PR #16879](https://github.com/ollama/ollama/pull/16879))
- **AMD Ryzen NPU** — long-standing feature request (#5186) still open with 147 👍; no implementation yet.
- **MLX/HuggingFace pull** currently rejects non-GGUF repos with `"Repository is not GGUF"` even though MLX is supported from ollama.com — blocks external MLX model distribution. ([Issue #20170](https://github.com/ollama/ollama/issues/20170))

## 4. Performance & Optimization

- **Qwen4 on 16 GB CUDA with experts spilled to RAM:** `draft_num_predict=2` yields **+27% decode on code, +13% on chat** vs. MTP off. The packaged `=4` config ties on code but is **17% slower on chat and up to 32% slower on first-seen prompts**. Strong evidence for tuning draft depth per workload. ([Issue #20187](https://github.com/ollama/ollama/issues/20187))
- **Inkling 2 Mini on Metal:** fused convolutions into attention/expert/KV paths, single-launch router top-k, generation-tuned expert decode, and 4-bit top-k scoring with exact rescoring of leaders. ([PR #20127](https://github.com/ollama/ollama/pull/20127))
- **MLX batching:** shared draft forwards and vocab projections across concurrent requests for DFlash2/MTP/DSpark; batched recurrent state reconstruction for longer drafts. ([PR #19769](https://github.com/ollama/ollama/pull/19769))
- **Embedding long-input handling:** server now pre-tokenizes and reloads the runner with a larger physical batch instead of failing on oversized embeds. ([PR #16882](https://github.com/ollama/ollama/pull/16882))

## 5. Stability & Regressions (ranked)

**Critical**
- **MLX Qwen4 PLE panic** — `"Qwen PLE row ID -1081590231 outside [0,160003584)"` during prompt processing; request returns HTTP 500 after ~90s, runner restarts. ([Issue #20175](https://github.com/ollama/ollama/issues/20175))
- **MLX Qwen4 Metal compiler abort** on M2 past `indexer_budget` (2048): any prefill >2048 tokens fails; long generations fail partway. ([Issue #20173](https://github.com/ollama/ollama/issues/20173))
- **Qwen4 NVFP4 refused on 32 GB Macs** — MLX load check counts host-backed PLE tables toward VRAM, demanding 33.4 GiB when only 24.5 GiB is available. ([Issue #20177](https://github.com/ollama/ollama/issues/20177))

**High**
- **Windows/ROCm JSON-schema regression (0.40.18+):** `"Unexpected empty grammar stack..."` — returns **HTTP 200 with an empty body**, silently breaking structured output. ([Issue #19918](https://github.com/ollama/ollama/issues/19918))
- **`embeddinggemma` load failure on 0.40.19:** wrong tensor count (expected 316, got 314) → HTTP 500 on every `/api/embed`. ([Issue #20129](https://github.com/ollama/ollama/issues/20129))
- **`/v1/responses` drops assistant text when a turn includes tool calls** — both streaming and non-streaming. Fix PRs open. ([Issue #20181](https://github.com/ollama/ollama/issues/20181), [PR #20182](https://github.com/ollama/ollama/pull/20182))
- **`/v1/responses` stream** reuses the open message's `output_index` when reasoning follows text. ([Issue #19958](https://github.com/ollama/ollama/issues/19958), [PR #20184](https://github.com/ollama/ollama/pull/20184))
- **`/v1/chat/completions`** associates parallel tool results by *message position* rather than `tool_call_id`. ([Issue #18762](https://github.com/ollama/ollama/issues/18762))

**Medium**
- **Qwen3.5 parser** emits a duplicate tool call when thinking text spans chunk boundaries. ([Issue #20169](https://github.com/ollama/ollama/issues/20169))
- **macOS 0.30.6 `/api/embed` crash** with `qwen3-embedding:0.6b` on long inputs; regression from 0.24.0. ([Issue #16582](https://github.com/ollama/ollama/issues/16582))
- **Memory fitting ignores auxiliary models:** `inkling-2-mini` OOMs on 16 GB GPUs because DFlash draft (~1.63 GB) and vision projector (612 MiB) aren't counted. ([Issue #20166](https://github.com/ollama/ollama/issues/20166))
- **Runner heap growth** under sustained short text-only `/api/chat` on `qwen3.5:2b` + mmproj (macOS, 0.40.19) — leaks until swap. ([Issue #20153](https://github.com/ollama/ollama/issues/20153))
- **Ollama Cloud** intermittent prompt-cache drops under concurrent sessions. ([Issue #20161](https://github.com/ollama/ollama/issues/20161))
- **Docker + NVIDIA + Vulkan:** image missing components for GPU detection. ([Issue #17549](https://github.com/ollama/ollama/issues/17549))

**Low**
- `ollama ps` under-reports CPU memory when multiple `CPU_Mapped` buffers exist (Vulkan). ([Issue #20154](https://github.com/ollama/ollama/issues/20154))

## 6. What This Means for Application Developers

- **Pin your Ollama version before deploying Qwen4.** v0.40.18–0.40.21 have multiple silent-failure regressions: JSON-schema requests returning HTTP 200 with empty bodies (Windows/ROCm) and `/v1/responses` silently dropping assistant text on tool-calling turns. Both will corrupt agent traces without raising errors on the client.
- **If you run agents via `/v1/responses`, upgrade with caution.** Three distinct correctness bugs (text loss, output-index collision, tool-result mis-association) affect parallel tool calls — exactly the pattern agent frameworks rely on. PRs #20182 and #20184 address two of them; watch for their release.
- **Tune `draft_num_predict` per workload on Qwen4.** The default `4` is measurably worse than `2` for chat and first-seen prompts on memory-constrained GPUs. If you serve mixed code/chat traffic, benchmark both.
- **Avoid MLX Qwen4 on Macs under 48 GB for now.** NVFP4 is rejected by an overly conservative load check, and the PLE path has an unrecovered panic. Standard GGUF on Metal remains the safer route.
- **Don't expose `num_thread` as a client-controlled option.** Until #20188 lands, a single malicious or buggy request can DoS the runner for all co-tenants.
- **For structured output users:** treat HTTP 200 as insufficient evidence of success — validate that the body is non-empty and schema-conformant, especially on Windows/ROCm.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-05

## 1. Today's Highlights
LiteLLM continues its rapid release cadence with v1.113.0-rc.2 in testing, a fresh v1.112.2 patch, and an updated LTS line at v1.108.25, all now published with cosign-verifiable GHCR images. Stability work dominates the issue tracker today: multiple provider-translation bugs (Mistral finish reasons, vLLM streaming metrics, Vertex prompt caching, Bedrock Responses lifecycle) are surfacing with varying fix maturity. Notably, several PRs focus on streaming retry robustness, cost-route refactoring, and MCP/A2A as first-class call types — signaling LiteLLM is maturing its agentic gateway surface.

## 2. Releases & Breaking Changes
- **v1.113.0-rc.2** (pre-release) — [Release](https://github.com/BerriAI/litellm/releases)
- **v1.112.2** (stable patch) — [Release](https://github.com/BerriAI/litellm/releases)
- **v1.108.25** (LTS) — the `lts` image tag now tracks the newest LTS patch; pull `ghcr.io/berriai/litellm:lts` for stability. [Release](https://github.com/BerriAI/litellm/releases)

All releases are signed and verifiable via cosign against `BerriAI/project-releaser` OIDC identity — a nice supply-chain hygiene signal for regulated deployments.

**Breaking change in flight** — [PR #55285](https://github.com/BerriAI/litellm/pull/55285) (`lts/1.108.x`): Vertex AI requests using page/sheet/audio/video slices may behave differently when slice fields are now forwarded properly. Also [PR #47109](https://github.com/BerriAI/litellm/pull/47109): streaming usage chunks will use `choices: []` instead of a fake empty choice, matching OpenAI and fixing double-counting in LangChain.js clients. Test before upgrading if you parse `choices[0]` in usage chunks.

## 3. New Model & Hardware Support
- **Anthropic-managed Claude on Google Cloud** — [PR #55910](https://github.com/BerriAI/litellm/pull/55910) adds a distinct provider (Anthropic's own GCP endpoint, billed at Claude API prices) alongside the existing Vertex AI route. Supports chat, messages, and responses.
- **Cloudflare Workers AI image generation** (Flux, Leonardo) via `/v1/images/generations` — [Issue #55828](https://github.com/BerriAI/litellm/issues/55828) (closed).
- **OpenAI-compatible wildcard endpoints with subpaths** (e.g., Groq `/openai/v1`) now discover models via `/v1/models` — [PR #55863](https://github.com/BerriAI/litellm/pull/55863).
- **A2A and MCP as cost routes** — [PR #56391](https://github.com/BerriAI/litellm/pull/56391), [PR #56393](https://github.com/BerriAI/litellm/pull/56393): agent and MCP calls now priced by dedicated routes rather than the model-name fallback loop. No billed amounts change, but it opens the door for per-call-type cost policy.

## 4. Performance & Optimization
- **Async retry client lifetime during streaming** — [PR #56173](https://github.com/BerriAI/litellm/pull/56173): fixes a scenario where a dropped upstream connection on a streaming call caused the retry client to fail; important for flaky provider stability under SSE.
- **Vertex Gemini image calls request uncompressed replies** — [PR #53368](https://github.com/BerriAI/litellm/pull/53368): avoids worker-blocking decompression on large image responses.
- **Upload/report memory bounds** — [PR #55010](https://github.com/BerriAI/litellm/pull/55010): long user usage reports hit the 85% memory guard at ~2.58M daily rows. Completion under 4 GiB is **not yet verified** — a risk for analytics-heavy deployments.
- **Vertex AI prompt cache regression (active)** — [Issue #56268](https://github.com/BerriAI/litellm/issues/56268): Claude via `vertex_ai/` shows materially worse cache-read utilization than `bedrock/converse/` for equivalent deployments. Cache writes succeed on both. This directly affects cost-per-token on long-context workloads.
- **vLLM per-request metrics dropped on streaming** — [Issue #56372](https://github.com/BerriAI/litellm/issues/56372): `metrics` object preserved on non-streaming but lost on streaming Chat Completions. Monitoring/observability regression for self-hosted vLLM users.
- **OTel metric export hardcoded at 5s** — [Issue #38052](https://github.com/BerriAI/litellm/issues/38052) (closed): `OTEL_METRIC_EXPORT_INTERVAL` env var was being ignored, causing 12×/min re-shipping of cumulative histograms regardless of traffic.

## 5. Stability & Regressions (ranked by severity)
1. **Pod NotReady under streaming disconnect** — [Issue #54819](https://github.com/BerriAI/litellm/issues/54819): with `disable_token_counter: true`, mid-stream SSE disconnects caused synchronous chunk assembly to block the event loop; kubelet readiness probes timed out on 5 of 6 pods. **High severity for long-running stream deployments.** No linked fix PR yet.
2. **Mistral `finish_reason: "model_length"` mapped to `"stop"`** — [Issue #55758](https://github.com/BerriAI/litellm/issues/55758) (closed): truncated answers look complete to callers — silent correctness bug for applications that branch on finish reason.
3. **Message redaction changes response type** — [Issue #55987](https://github.com/BerriAI/litellm/issues/55987) (closed): with `turn_off_message_logging`, `DecisionsResponse` becomes a plain dict `{'text': 'redacted-by-litellm'}` for success callbacks, breaking callbacks that check type.
4. **OpenTelemetry `set_attributes` calls `.get()` on non-dict responses** — [Issue #48719](https://github.com/BerriAI/litellm/issues/48719): crashes on `DecisionsResponse`, MCP `CallToolResult`, and lists.
5. **`/v1/messages` → Vertex Claude ordering** — [Issue #50070](https://github.com/BerriAI/litellm/issues/50070): `messages` sent before `system`/`tools`, causing prompt-cache misses on tool-loop rounds (cost/latency impact).
6. **Lowest-latency routing treats `tpm=0/rpm=0` as unlimited** — [Issue #39744](https://github.com/BerriAI/litellm/issues/39744): falsy-zero bug via `or`-chain; a deployment with explicit zero limits gets traffic.
7. **Router case-sensitivity leaks model info across deployments** — [Issue #39909](https://github.com/BerriAI/litellm/issues/39909): `register_model` merges builtin info case-insensitively, so `max_input_tokens`/`supports_vision` from one deployment can shadow a same-model-different-case sibling in mixed-capability groups.
8. **Truncated `/v1/messages` streams logged as success** — [PR #56095](https://github.com/BerriAI/litellm/pull/56095): fix in flight; prevents session affinity from pinning traffic to flaky deployments.
9. **MCP token proxy returns 502 on expired refresh token** — [Issue #56276](https://github.com/BerriAI/litellm/issues/56276): upstream `unauthorized_client` gets masked as server error, so clients retry instead of re-authorizing.
10. **Mistral pass-through blocks Vibe allowance post-2026-12-01 policy change** — [Issue #56342](https://github.com/BerriAI/litellm/issues/56342): users on other harnesses routed through LiteLLM may now be billed 10×.

Minor items: [Issue #56331](https://github.com/BerriAI/litellm/issues/56331) (utilization sheet filter), [Issue #56372](https://github.com/BerriAI/litellm/issues/56372) (vLLM metrics), [Issue #54819](https://github.com/BerriAI/litellm/issues/54819) already noted.

## 6. What This Means for Application Developers
- **Pin to LTS if you're production-load-bearing.** The `lts` tag now auto-tracks patches for the 1.108.x line — a safer default than chasing 1.11x RCs.
- **Streaming reliability is the current pain center.** If you run long completions with `disable_token_counter: true`, watch [Issue #54819](https://github.com/BerriAI/litellm/issues/54819) closely; probe timeouts have caused real pod evictions.
- **Finish-reason integrity matters for agent loops.** The Mistral `model_length` → `stop` mapping bug ([#55758](https://github.com/BerriAI/litellm/issues/55758)) means an agent that decides "am I done?" from `finish_reason` may silently accept truncated output. Add explicit length/token checks.
- **Prompt cache economics differ by provider path.** If cost is a concern for Claude on Vertex vs. Bedrock ([#56268](https://github.com/BerriAI/litellm/issues/56268)), benchmark cache-hit rates per provider before committing to a routing policy.
- **Agentic call types are becoming first-class.** [PR #56391](https://github.com/BerriAI/litellm/pull/56391)/[#56393](https://github.com/BerriAI/litellm/pull/56393) introduce per-call-type cost routes for A2A and MCP — expect cleaner billing granularity, but instrument your spend dashboards to catch accounting shifts during rollout.
- **Callback/OTel integrations need type guards.** If you register success callbacks or export via OTel, defensively handle non-dict response objects given [#48719](https://github.com/BerriAI/litellm/issues/48719) and [#55987](https://github.com/BerriAI/litellm/issues/55987).
- **Verify your images.** The cosign workflow is consistent across RC, stable, and LTS — enforce signature verification in CI rather than pulling ad hoc.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-05

## 1. Today's Highlights

Unsloth shipped **Qwen4 35B-A3B** support (beta v0.1.929 / v0.1.928), a 35B MoE with 3B active params, vision, and 1M context, runnable via Dynamic GGUFs from ~9.3 GB RAM/VRAM. The release also introduces **LoRA training directly on GGUFs** and two additional inference engines. The community response is intense but rocky: multiple fresh reports allege prompt-cache / KV-checkpoint bugs that force 40K–100K token re-prefills on Qwen4's hybrid/recurrent (`qwen4exp`) architecture, plus AMD RDNA4 hangs on the new model.

---

## 2. Releases & Breaking Changes

- **v0.1.929-beta — "Qwen4 is here!"** — Qwen4 35B-A3B (MoE, 3B active, vision, 1M context), Dynamic GGUFs starting ~9.3 GB; LoRA training on GGUFs; two more inference engines. [Link](https://github.com/unslothai/unsloth/releases)
- **v0.1.928-beta — Qwen4** — same Qwen4 headline, incremental. [Link](https://github.com/unslothai/unsloth/releases)
- **Deprecation watch (non-breaking today):** OpenAI retires `gpt-4o-mini-tts`, `tts-1`, `tts-1-hd` on **2027-01-06**; Studio frontend references them. No migration PR yet. [#20879](https://github.com/unslothai/unsloth/issues/20879)

No API/config breaks landed today. Note CI-relevant churn: Qwen4's load path is being added to Studio's model-switch baseline, and a duplicate `_INT_FORMATS` definition in `gguf_metadata.py` was fixed to unblock lint. [#21513](https://github.com/unslothai/unsloth/pull/21513), [#21511](https://github.com/unslothai/unsloth/pull/21511)

---

## 3. New Model & Hardware Support

- **Qwen4 35B-A3B (`qwen4exp` hybrid/recurrent, vision + 1M ctx)** — first-class GGUF support; Auto load-plan being tuned per card/context (decode-first: full fit → MTP → micro-batch). [#21361](https://github.com/unslothai/unsloth/pull/21361)
- **Qwen4 native reasoning & tools on MLX (Apple Silicon)** — fixes hidden reasoning selector / disabled tooling when `chat_template` is `None` and the Python renderer drives `apply_chat_template`. [#21480](https://github.com/unslothai/unsloth/pull/21480)
- **Windows native "Strata" for Qwen4 GGUFs** — draft PR; end-to-end load still pending. [#21525](https://github.com/unslothai/unsloth/pull/21525)
- **NPU acceleration for Qualcomm HTP backend** — feature request opened. [#21488](https://github.com/unslothai/unsloth/issues/21488)
- **PrismML ternary quants `PQ2_0`/`PTQ1_0` (GGML 142/143)** — requested for Studio's bundled llama.cpp. [#19750](https://github.com/unslothai/unsloth/issues/19750)
- **Kromoss (MOSS-Image derivative) in Studio** — requested; currently rejected as unsupported architecture. [#17552](https://github.com/unslothai/unsloth/issues/17552)
- **Linux:** installer hardening to avoid misdetecting a non-Astral `uv` on PATH (cargo-installed `uv 1.4.2` broke venv creation). [#21474](https://github.com/unslothai/unsloth/issues/21474) → fix PR [#21518](https://github.com/unslothai/unsloth/pull/21518)

---

## 4. Performance & Optimization

Concrete wins landed or in review, mostly around **prompt-cache reuse on hybrid/recurrent Qwen4** — the dominant pain point right now:

- **Windows full-GPU offload keeps context checkpoints** → "time to first token 12× faster" on Qwen4-35B-A3B on Radeon AI PRO R9700; prompts read in 2048-token chunks. **[#21354](https://github.com/unslothai/unsloth/pull/21354)** (open)
- **Multi-GPU MiniMax-H3 video GGUF:** second card now hosts the 12–17 GB Qwen3-VL text encoder instead of streaming it, removing redundant cross-card streaming. [#21491](https://github.com/unslothai/unsloth/pull/21491)
- **Qwen-Image-2.1 on 16 GB cards:** keeps 3.4 GB int8 text encoder resident → **~0.17 s faster per steady text-to-image on L4** (idle-only CUTLASS race fix; re-land of a reverted PR). [#21515](https://github.com/unslothai/unsloth/pull/21515)
- **Wan 2.2 5B on 12.9 GB T4:** bf16 text encoder mapped instead of cast in host RAM — fixes OOM-kill, enables load on Colab T4. [#21516](https://github.com/unslothai/unsloth/pull/21516)
- **Streamed module-list prefetch:** first forward now prefetches (was second-forward onward), helping MiniMax-H3-Image streamed text encoder/DiT. [#21512](https://github.com/unslothai/unsloth/pull/21512)
- **Verified dense-twin sha256 cached across restarts** — avoids re-hashing a 17.5 GB encoder every fresh process. [#21517](https://github.com/unslothai/unsloth/pull/21517)
- **Qwen4 Auto plan decode-first:** regression noted at 128K (105 → 95 tok/s) post-#21311, while 512K/1M improved or started loading. [#21361](https://github.com/unslothai/unsloth/pull/21361)
- **DSpark auto-scheduling:** skip DSpark for Inkling 2 Mini when experts already spill >1/3 to system RAM (DSpark made decoding slower). [#21468](https://github.com/unslothai/unsloth/pull/21468)

---

## 5. Stability & Regressions

Ranked by severity:

1. **[HIGH] Prompt-cache / KV checkpoint bugs forcing 40K–100K token re-prefill** — three related reports from the same author on Qwen4 (`qwen4exp`), Studio Desktop build 2026-12-03:
   - Tool-result compaction rewrites history in place → cache miss → full re-process. [#21522](https://github.com/unslothai/unsloth/issues/21522)
   - Mid-generation context rebuild not persisted → next user message re-evals full prefix; LCP one token below first checkpoint forces re-process from 0. [#21523](https://github.com/unslothai/unsloth/issues/21523)
   - `{{$time}}` in system prompt changes ~token 30 every message → full conversation re-process. [#21521](https://github.com/unslothai/unsloth/issues/21521)
   - Related older: slot KV only saved on idle auto-unload → long-chat full prefill after model reload. [#9037](https://github.com/unslothai/unsloth/issues/9037)
2. **[HIGH] Qwen4 GGUF hangs Radeon AI PRO R9700 (gfx1201, RDNA4)** — GPU stops responding; same build works on Strix Halo (gfx1151). [#21520](https://github.com/unslothai/unsloth/issues/21520)
3. **[HIGH] llama.cpp Vulkan (b12966-mix) crash `0xC0000005` during warmup** loading `qwen4exp` GGUF on Strix Halo (gfx1151). [#21380](https://github.com/unslothai/unsloth/issues/21380)
4. **[MED] Qwen4 not launching** in Studio web UI. [#21397](https://github.com/unslothai/unsloth/issues/21397)
5. **[MED] Reasoning deactivated during MCP tool calls** (specifically Memories access). [#21056](https://github.com/unslothai/unsloth/issues/21056)
6. **[MED] MCP lazy loading fails to register tools with complex JSON schemas** on GGUF models (ROCm). [#21010](https://github.com/unslothai/unsloth/issues/21010)
7. **[MED] Reproducible 400 "Cannot have 2+ assistant messages at the end"** (stale placeholder suspected). [#21524](https://github.com/unslothai/unsloth/issues/21524)
8. **[MED] `unsloth start pi`:** extension-provided models silently fail — ephemeral agent dir's `models.json`/`auth.json` exclude other providers. [#21401](https://github.com/unslothai/unsloth/issues/21401)
9. **[LOW] Training/optimizer correctness:** `InBackwardOptimizer` leaves `_done` populated on exception (bricks subsequent backwards). [#20106](https://github.com/unslothai/unsloth/issues/20106); BF16 stochastic rounding alters next AdamW update after resume. [#19579](https://github.com/unslothai/unsloth/issues/19579); masked-diffusion drops output-head hook after first batch. [#19581](https://github.com/unslothai/unsloth/issues/19581) — all closed.
10. **[LOW] Misc UX:** download doesn't resume [#21391](https://github.com/unslothai/unsloth/issues/21391); project loses linked folder on disk (macOS) [#21387](https://github.com/unslothai/unsloth/issues/21387); Kokoro 82M disappears post-download (macOS) [#21375](https://github.com/unslothai/unsloth/issues/21375); WebKitGTK 2.54 blank window — fix PR [#21526](https://github.com/unslothai/unsloth/pull/21526).

Also fixed: Windows signed prebuilt `llama-server` missing the `q8_0-q4_0` FlashAttention vector kernel. [#16359](https://github.com/unslothai/unsloth/issues/16359)

---

## 6. What This Means for Application Developers

- **If you're building agents on Qwen4:** be aware that prompt caching is currently unreliable on the `qwen4exp` hybrid/recurrent path. Tool-result compaction, mid-generation context rebuilds, and dynamic system-prompt variables (`{{$time}}`) each invalidate the cache and can multiply prefill cost by 10–100×. Until [#21521](https://github.com/unslothai/unsloth/issues/21521)–[#21523](https://github.com/unslothai/unsloth/issues/21523) land, **keep system prompts static and avoid aggressive tool-result rewriting** in long sessions.
- **AMD users:** Qwen4 is not yet safe on RDNA4 (Radeon AI PRO R9700) or Strix Halo under Vulkan. Use the ROCm path on gfx1151 where verified, and track [#21520](https://github.com/unslothai/unsloth/issues/21520) / [#21380](https://github.com/unslothai/unsloth/issues/21380) before deploying.
- **MCP tool integration** is fragile for models with complex JSON schemas over GGUF — test tool registration explicitly; lazy loading may silently drop tools ([#21010](https://github.com/unslothai/unsloth/issues/21010)).
- **Training on GGUFs directly** is now supported in beta — worth evaluating if you've been maintaining separate HF-format copies for LoRA.
- **Context-awareness APIs** are still missing (requested in [#21421](https://github.com/unslothai/unsloth/issues/21421)); agents can't currently introspect remaining context budget, so plan your own token accounting.
- **Practical volatility signal:** 40 issues + 239 PRs updated in 24h surrounding a single model launch suggests Qwen4 support is still settling — pin to a specific beta and validate your workload before upgrading.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*