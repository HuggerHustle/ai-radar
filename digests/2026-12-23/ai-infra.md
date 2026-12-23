# AI Infrastructure Digest 2026-12-23

> Generated: 2026-12-23 01:14 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Digest Report — 2026-12-23

## 1. Ecosystem Overview

Today's signals confirm a bifurcated AI infrastructure landscape. **Frontier serving engines (vLLM, SGLang)** are deep in architectural refactoring — Rust KV cache managers, live engine reconfiguration, tcgen05 sparse attention, and CUDA Graph coverage for vision encoders — targeting the 250K-token and multimodal serving regimes that agent and video workloads now demand. **Local runtimes (llama.cpp, Ollama)** are converging on hardware breadth (Vulkan FP8 KV, Adreno/Qualcomm, NPU/Ascend) and an emerging **agent-REPL layer** (`ollama run -x`, llama-server prefix sharing, Unsloth Studio subagents). **Gateways (LiteLLM)** are absorbing the costs of that scale: a p1 +46% per-request CPU regression, MCP session memory amplification, and cookie-cutter cost-map drift signal that control-plane infrastructure is now the bottleneck, not the model runtime. Across all six projects, the dominant pattern is **regression density concentrated on AMD ROCm**, **multimodal serving optimizations landing en masse**, and **agentic semantics (tool calls, logprobs, streaming guardrails) becoming a first-class correctness surface**.

---

## 2. Activity Comparison

| Project | Issues Surfaced (24h) | Regressions / Bugs (ranked) | PRs Noteworthy | Release Status |
|---|---|---|---|---|
| **vLLM** | ~10 (incl. RFCs) | 7 (1 SIGILL, 1 CPU-offload loop) | ~20+ across ROCm/multimodal/KV | **No release** (RFCs prominent) |
| **SGLang** | 10 regressions + CI tracker | 10 (1 OOM, 2 scheduler crashes) | Many (QSA, NPU, AMD, host-sync) | **v1.0.1 shipped** (2,256 PRs, 485 contributors) |
| **llama.cpp** | 9 (2 Adreno, 2 Pascal) | 10 (1 CUDA IMA, 1 silent FA bug) | ~15 landed / ~10 in progress | **No release** (b13630–b13636 builds) |
| **Ollama** | 9 | 9 (1 Blackwell crash, 1 MLX corruption) | ~7 in flight (+agent runtime stack) | **No release** (last 24h) |
| **LiteLLM** | 14 (multiple p2) | 13 (1 p1 OPEN, several closed) | ~8 open + backports | **v1.115.0 shipped** (cosign-signed image) |
| **Unsloth** | 10+ | 8 (ROCm cluster dominant) | ~8 Studio PRs (agent surface) | **No release** |

**Reading:** SGLang and LiteLLM shipped; SGLang's release breadth (2,256 PRs) dwarfs all others but concentrates risk. vLLM is in an RFC-heavy design phase — architectural churn without releases. ROCm regression load is disproportionately high across vLLM, SGLang, llama.cpp, and Unsloth.

---

## 3. Model Support Race

| Project | Day-0 / Headline Support | Backlog / In-flight |
|---|---|---|
| **SGLang** | **Qwen4-35B-A3B (LLM+VLM)**, **Mistral-Large-4** — both with cookbooks; NPU bring-up for Ascend 950/910B tracked | Cambricon MLU backend, ABot-World 0.5 Iris, SageAttention V3 on Intel XPU |
| **vLLM** | Muse Glimmer 1.5 (multi-PR), PaddleOCR-VL encoder CUDA Graphs | ERNIE 5.5 / DeepSeek-V4 / DSA / mHC, Qwen4 native tokenizer, ROCm AITER default |
| **Ollama** | Gemma 4 renderer fixes (pattern/enum/description) | Mistral 5 Nano/Flash cloud hosting, Cohere prefill fix |
| **llama.cpp** | SenseNova Loop, NVIDIA Dory1.0-4B (latent-recurrent), WebGPU multi-adapter | Prism PQ2_0/PTQ1_0 (Ternary-Bonsai-2), Vulkan FP8 KV FA |
| **Unsloth** | GGUF image models + LoRA (FLUX.3 Klein / MOSS-Image via sd.cpp) | Intel Arc A770, Strix Halo APU fit planning |
| **LiteLLM** | Bedrock Converse sampling-param drop for Grok 4.6/4.7, Kimi K3/K3.1 | Databricks Unity price corrections, Vertex Gemini transcribe |

**Leader:** SGLang — Day-0 Qwen4 + Mistral-Large-4 with cookbooks and NPU tracking is the strongest release surface today. **vLLM** is second by architectural breadth but concentrated on internals (CUDA Graph, MM normalize) rather than new model logos. **llama.cpp** leads on *architecture diversity* (latent-recurrent, hybrid SWA), not on frontier flagships.

---

## 4. Performance Frontier

**KV Cache — the hottest layer.** vLLM's Rust `BlockPool` replacement (#72875), canonical layout/KV identity/Mooncake TP slicing RFCs (#61886/#65714/#76118), SGLang's SWA eviction ordering (#42840), Ollama's unified-KV slot fragmentation (-43% throughput at 3+ concurrent, #20398), and llama.cpp's FP8 KV FA. *Convergence signal: cross-engine, cross-TP KV reuse is the next competitive axis.*

**Kernels — SME specialization is the story.** SGLang's tcgen05 fused scoring + top-512 (#55099/#55098) for SM100 sparse attention; llama.cpp's grouped MMVQ (`src1` sharing, #34307) and in-place GLU (-21–23% compute buffer, #34944 pending); vLLM's MLP `gate_up` release-before-`down_proj` (#72312) and adaptive verification CUDA graphs (#76856).

**Quantization.** ROCm MXFP4 pre-quantization before DP all-gather (vLLM #71277), Quark W4A16 MoE retunes on gfx942 (SGLang #54728), Vulkan native FP8 matrix acceleration (llama.cpp b13636), NVFP4 KV + spec-decode incompatibility (SGLang #36010, closed).

**Distributed serving.** vLLM's Ergo sharded prefill on gfx950 (#75375), SGLang's DeepGEMM-Ascend routing (#60552), llama.cpp's tensor-parallel crash (#28777).

**Batching & Autotune.** SGLang's FlashInfer autotune `replay` mode (#57032), llama.cpp's density gate for `MUL_MAT_VEC_ID` (#27332), LiteLLM's in-memory cache size accounting fix (#60708) — the gateway layer's "perf" is CPU per request (p1 regression #59919).

**Read:** Kernel work has moved from generic GEMM tuning to **sparse attention (QSA), MoE mat-vec**, and **FP8/MXFP4 KV**. Memory bandwidth, not FLOPs, is the constraint being engineered around.

---

## 5. Layer Positioning

| Layer | Projects | Optimization Axis | Failure Mode Profile |
|---|---|---|---|
| **Serving engine (server)** | vLLM, SGLang | Throughput, TTFT, KV reuse, spec decode | Scheduler crashes, CUDA IMA, OOM on edge-case API params |
| **Local runtime (client/edge)** | llama.cpp, Ollama | Hardware breadth, mobile/edge viability, agent REPL | Driver-specific shader/pipeline failures, concurrency corruption |
| **Gateway (control plane)** | LiteLLM | Per-request CPU, spend accounting, MCP session mgmt, auth | CPU regression, streaming guardrail leakage, cost underreporting |
| **Training / fine-tuning** | Unsloth | Adapter memory estimation, Python API correctness, Studio agent UX | ROCm non-finite logits, prefix-cache API regression |

**Interdependence:** LiteLLM fronts vLLM/SGLang upstreams — its +46% CPU regression compounds the throughput gains those engines are racing to deliver. Ollama and llama.cpp share underlying GGML/tokenizer surfaces (see LiteLLM issue #20191 NFC mismatch echoes in Ollama #20191). Unsloth's Python-package correctness fixes (`fast_dequantize`, `AdamW4bit`) matter to anyone fine-tuning before serving in one of the engines.

---

## 6. Trend Signals

**1. ROCm is the ecosystem's systemic risk surface.** Across vLLM (#72363 SIGILL, #71521 device-attribute cache, #76983 counter wrap), SGLang (#60277 HiCache abort), llama.cpp (RDNA1 -45% pp), Unsloth (gfx1201 non-finite logits, gfx1100 -18–22%), and Ollama iGPU mmap — AMD path is empirically less stable today. **Action:** pin AMD builds; gate AMD rollouts behind a smoke eval suite.

**2. Agent semantics are now correctness-critical.** LiteLLM loses `tool_result.is_error` (#44979) and crashes on Mistral tool results >500 chars (#46209); Ollama drops assistant text with tool calls on `/v1/responses` (#20181); vLLM's top_logprobs bug (#72314); SGLang's xgrammar EOS mis-match (#60578). **Action:** agents must validate tool schemas and error flags **client-side** — do not trust translation layers.

**3. Multimodal serving is entering its optimization second act.** vLLM's ViT CUDA Graph tracker (#38175, 74 comments) + `mm_device_do_normalize` rollout across ~40 architectures (#72871); llama.cpp Vulkan FP8 KV FA; Unsloth GGUF image LoRA. Expect measurable TTFT reductions in the next release window — plan GPU capacity reservation with new benchmarks, not old ones.

**4. Local agent scaffolding is consolidating.** Ollama (`-x` REPL, JSON chat save/load), llama.cpp (SWA prefix sharing under concurrency, #35602), Unsloth Studio (context warnings, credential persistence, subagent truncation fixes). The line between "local runtime" and "agent platform" is blurring.

**5. Control-plane observability is being retrofitted.** OTel histogram buckets (#44558), spend-log date-range fix (#40216), response-cache prompt-token double-count (#51909), OpenAI batch cost drop (#59059). If you dashboards on spend or latency, **re-baseline after upgrades**.

**6. Release discipline is divergent.** SGLang ships broad (2,256 PRs, 485 contributors) — validate config compatibility. vLLM holds (RFCs, no release) — safe to plan, unsafe to assume. LiteLLM ships cosign-verified images — supply-chain hygiene is now table stakes.

**Watchlist for the next 7–14 days:**
- vLLM's Rust KV manager RFC progression (any "accepted" signal = multi-quarter architectural plan).
- SGLang's `--flashinfer-autotune-mode` merge (cold-start latency, cache-image strategy).
- LiteLLM's CPU regression root cause (perf profile of a v1.105 → v1.115 diff).
- ROCm industry-wide: pressure on AMD to close the gap — or divergence as NVIDIA SM100/Blackwell kernels pull ahead.
- `top_logprobs` / logprob consumer semantics (vLLM #72314) — flag to any reranking or confidence-calibration pipeline.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-23

## 1. Today's Highlights

No new releases landed in the last 24 hours; activity is dominated by RFCs and performance/kernel PRs across ROCm, multimodal, and KV-cache subsystems. The most consequential discussion threads are the **Rust KV Cache Manager proposal (#72875)**, **live engine reconfiguration (#73184)**, and continued investment in **multimodal ViT CUDA Graphs (#38175)** and **Mooncake/KV connector correctness (#60523, #76118)**. A handful of correctness bugs surfaced — most notably a **CPU SIGILL on non-AVX-512 hardware (#72363)** and a **lazy CPU-offload copy loop regression (#76426)**.

## 2. Releases & Breaking Changes

- **No new releases in the last 24h.**
- Note the closed RFC **"Changes in vLLM Model Development" (#42770)** — worth reading if you maintain custom model integrations: https://github.com/vllm-project/vllm/issues/42770
- **Envvar consolidation RFC (#25700)** continues to move configs out of envvars (attention backend, all2all backend, KV cache layout). Plan for config-file migration in a future release: https://github.com/vllm-project/vllm/issues/25700
- **Rust KV Cache Manager RFC (#72875)** proposes replacing the Python `BlockPool`/`KVCacheCoordinator` — long-term architectural shift, not yet landed: https://github.com/vllm-project/vllm/issues/72875

## 3. New Model & Hardware Support

- **Muse Glimmer 1.5** — multiple PRs in flight: temporal video chunking (#76198), `mm_device_do_normalize` opt-in (#76657), decoder/NVFP4 MI355X tuning (#76086, closed), EPD embedding fields fix (#76016), video metadata fix (#76130).
  - https://github.com/vllm-project/vllm/pull/76198
  - https://github.com/vllm-project/vllm/pull/76657
- **PaddleOCR-VL** — encoder CUDA Graphs enablement (opt-in) to cut TTFT for interactive OCR (#74223): https://github.com/vllm-project/vllm/pull/74223
- **ERNIE 5.5 / DeepSeek-V4 / DSA / mHC families** — transformers-backend RFC for sparse/compressed attention (#72770): https://github.com/vllm-project/vllm/issues/72770
- **Qwen4** — native tokenizer requested to remove `--trust-remote-code` requirement (#72851): https://github.com/vllm-project/vllm/issues/72851
- **ROCm/AITER** — PR to enable AITER by default on CDNA3+ (#62092): https://github.com/vllm-project/vllm/pull/62092
- **`mm_device_do_normalize` tracker (#72871)** — ~40 architectures moving image rescale/normalize from CPU to GPU fused kernels: https://github.com/vllm-project/vllm/issues/72871

## 4. Performance & Optimization

- **ViT Full CUDA Graph tracker (#38175)** — 74 comments; targeting Qwen3-VL, GLM-V, Kimi K2.5, etc. Expected to remove per-image launch overhead in production multimodal serving: https://github.com/vllm-project/vllm/issues/38175
- **MLP gate_up release before down_proj (#72312)** — frees the `gate_up` tensor earlier in eager/compiled paths to reduce peak memory across Qwen/DeepSeek/Mistral/Kimi/GLM/MiniMax/etc. https://github.com/vllm-project/vllm/pull/72312
- **ROCm MXFP4 pre-quantization before DP all-gather (#71277)** — quantizes before the naive DP all-gather to halve payload bytes for AITER fused MoE: https://github.com/vllm-project/vllm/pull/71277
- **ROCm Ergo sharded prefill (#75375, #76533)** — one sharding plan and host-side sequence lengths for FP8-KV prefill entry on gfx950: https://github.com/vllm-project/vllm/pull/75375
- **Adaptive verification CUDA graphs (#76856)** — densifies small verif lengths (3, 5, 6) to avoid padded graphs in speculative decoding: https://github.com/vllm-project/vllm/pull/76856
- **Context Aware Sparse LM Head (#67220)** — spec-decode proposal to reduce vocab read bandwidth for MTP drafters (e.g., 248,320×2,560 lm_head on Qwen3.8-Flash-Next): https://github.com/vllm-project/vllm/issues/67220

## 5. Stability & Regressions

Ranked by severity:

1. **SIGILL on CPU without AVX-512 (#72363)** — `EngineCore` crashes with `Fatal Python error: Illegal instruction` during warmup on v0.34.0 MRv2. Blocks CPU-only deployments on older x86. No linked fix PR yet: https://github.com/vllm-project/vllm/issues/72363
2. **Lazy SimpleCPUOffload copies forever on idle engine (#76426)** — regression introduced by #74537; ongoing copy loop when engine is idle. High-severity for CPU-offload users: https://github.com/vllm-project/vllm/issues/76426
3. **`top_logprobs` returns sampled token instead of k-th most likely (#72314)** — correctness bug affecting chat/Responses API logprob semantics when sampled token falls outside top-k: https://github.com/vllm-project/vllm/issues/72314
4. **ROCm custom collective counter wrap (#76983)** — uint32 `Signal._flag` wraps at 2³¹, stale peer values cause unsafe waits. Fix PR open: https://github.com/vllm-project/vllm/pull/76983
5. **ROCm `get_device_attribute` static cache bug (#71521)** — caches only first call in a `static int`, returning stale values for subsequent `(attribute, device)` queries: https://github.com/vllm-project/vllm/issues/71521
6. **Tool-call parser `null` vs `"null"` swap (#76825)** — affects granite/llama3_json Python parser engine; fix PR open: https://github.com/vllm-project/vllm/pull/76825
7. **NVML fallback (#72321)** — `cuda_platform_plugin` now falls back to CUDA driver API when NVML is unavailable (compute-only containers, WSL2): https://github.com/vllm-project/vllm/pull/72321

## 6. What This Means for Application Developers

- **Multimodal serving is about to get meaningfully faster.** The ViT CUDA Graph work (#38175) and `mm_device_do_normalize` rollout (#72871) directly reduce TTFT for image/video-heavy workloads — plan capacity accordingly and watch for opt-in flags (`cudagraph` encoder config) that will need to be enabled per model.
- **Tool-calling parsers have a known null-handling bug (#76825).** If you use granite or llama3_json JSON tool formats, validate arguments client-side until the fix lands — `{"unit": null}` may arrive as `{"unit": "null"}`.
- **Logprob consumers, beware (#72314).** If your agent workflow reranks or filters on `top_logprobs`, note that the sampled token is currently reported in rank 1 even when it isn't the true argmax — this can silently distort confidence calibration.
- **CPU-offload deployments**: do not upgrade to the current main if you rely on lazy `SimpleCPUOffload`; #76426 causes continuous block copies on idle engines, which can saturate PCIe/host memory bandwidth.
- **CPU-only inference on pre-AVX-512 hosts**: hold on v0.34.0 after #72363, or pin to an earlier build; the crash occurs during warmup, so it will not be caught by static validation.
- **ROCm operators**: AITER is becoming default on CDNA3+ (#62092). Verify correctness on your workload before rolling out; the collective counter-wrap fix (#76983) should be picked up promptly in kernels that do long-running multi-step collectives.
- **KV-cache portability**: several RFCs converging (canonical layout #61886, KV identity #65714, Holemiss repair #65172, Mooncake spec-driven TP slicing #76118) — expect a maturing story for cross-TP and cross-engine KV reuse, which is directly relevant if you run prefill/decode disaggregation.
- **Config hygiene**: the envvar-to-config migration (#25700) plus live engine reconfiguration (#73184) point toward hot-reloadable, declaratively-configured engines — worth designing your deployment tooling around now rather than baking envvar-based flags into CI.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-23

## 1. Today's Highlights

SGLang shipped **v1.0.1**, a milestone release aggregating 2,256 PRs from 485 contributors, headlined by Day-0 support for **Qwen4-35B-A3B** and **Mistral-Large-4** (LLM/VLM). A large wave of performance work landed or is in review across QSA sparse attention (tcgen05 kernels), NPU/Ascend DeepGEMM integration, and speculative decoding tuning. Meanwhile, CI flakiness (#42752) and a CUDA coredump tracker (#26340) remain the loudest operational signals, with 1 broken / 19 flaky tests reported on `main` as of today.

---

## 2. Releases & Breaking Changes

- **v1.0.1 released** — Major consolidation release. 2,256 PRs from 485 contributors. No explicit breaking changes called out in the release notes, but the breadth of the merge window (spanning months of roadmap work) means downstream users should validate config compatibility, particularly around cache/attention backend flags.
  - https://github.com/sgl-project/sglang/releases

- **New startup flag in review: `--flashinfer-autotune-mode` (`tune` / `replay` / `off`)** — Lets operators skip the startup dummy autotune pass when a pre-warmed FlashInfer autotune store is mounted, saving seconds to ~1 minute of boot time. Worth tracking for anyone baking `SGLANG_CACHE_DIR` into images.
  - https://github.com/sgl-project/sglang/pull/57032

---

## 3. New Model & Hardware Support

- **Qwen4-35B-A3B** (LLM/VLM) — Day-0 support with cookbook. NPU bring-up for Ascend 950 (`arch35`) and 910B (`arch22`) is tracked separately, covering FP8/BF16 and MTP/non-MTP paths.
  - https://github.com/sgl-project/sglang/issues/55298

- **Mistral-Large-4** (LLM/VLM) — Added to the model matrix with cookbook.

- **Cambricon MLU backend** — Roadmap issue opened for a new hardware backend.
  - https://github.com/sgl-project/sglang/issues/45615

- **Diffusion: ABot-World 0.5 Iris** — Feature request for a realtime action-controlled world model.
  - https://github.com/sgl-project/sglang/issues/56098

- **Diffusion: SageAttention V3 on Intel XPU** — MXFP4/MXFP8 kernels for Xe3P, targeting 2–2.6× speedup on video DiT self-attention.
  - https://github.com/sgl-project/sglang/pull/48059

---

## 4. Performance & Optimization

**QSA / Sparse Attention (NVIDIA, SM100)**
- Fused tcgen05 scoring + exact top-512 for prefill block selection, eliminating a full fp32 score-matrix write/read per layer.
  - https://github.com/sgl-project/sglang/pull/55099
- tcgen05 decode index scoring for the FP8 indexer cache, splitting batch scoring across requests with contexts up to 250k tokens.
  - https://github.com/sgl-project/sglang/pull/55098
- QSA/MTP: skip unused draft-extend rows and remove PLE/FP4-dim syncs during speculative decoding.
  - https://github.com/sgl-project/sglang/pull/55533

**NPU / Ascend**
- DeepSeek-V4.1 projections routed to DeepGEMM-Ascend (`deep_gemm` 0.1.6), bypassing the CANN matmul path for LM head, WQ-B, Engram WKV, and DSpark main_proj.
  - https://github.com/sgl-project/sglang/pull/60552
- Fused DSpark KV commit on Ascend 950 for speculative drafts (stacked MXFP8 projection + fused norm/RoPE/sink/FP8 cache write).
  - https://github.com/sgl-project/sglang/pull/60514
- DSpark ring commit-inject layout fused into a single Triton launch, removing a per-verify-step PyTorch op chain.
  - https://github.com/sgl-project/sglang/pull/60196

**AMD (gfx942)**
- Quark W4A16 MoE GEMM tiles retuned for MiniMax-M3.1-Flash on MI300X/MI325X, replacing the generic `triton_kernels` tile heuristic.
  - https://github.com/sgl-project/sglang/pull/54728

**GEMM / Kernel**
- Opt-in table of pinned bit-identical cuBLASLt algorithms for BF16 linears at decode batch sizes, addressing cuBLAS heuristic under-utilization.
  - https://github.com/sgl-project/sglang/pull/48294

**Memory / Cache**
- Unified radix cache: reclaim a branch's last SWA window last during eviction, improving idle-conversation return latency.
  - https://github.com/sgl-project/sglang/pull/42840

**Host Sync**
- Interleave CP MoE row count now avoids a pageable H2D copy that blocked the host on all queued kernels.
  - https://github.com/sgl-project/sglang/pull/60678

---

## 5. Stability & Regressions

Ranked by severity:

1. **OOM kills whole server on `/v1/completions` with `echo=true, logprobs=N`** — A single ~2.9K-token prompt OOMs in the input-logprob chunk and takes down the server. High severity for API-facing deployments.
   - https://github.com/sgl-project/sglang/issues/56249

2. **Scheduler `AssertionError` in `add_input_logprob_return_values`** — Length bookkeeping mismatch when an echo+logprobs completion runs in a busy chunked-prefill batch (Qwen3.5-4B). Scheduler dies.
   - https://github.com/sgl-project/sglang/issues/57059

3. **StagingAllocator deadlock / decode_thread crash** — Unsynchronized `STAGING_REQ` handler vs. room teardown causes `AttributeError` and ring deadlock on `main`.
   - https://github.com/sgl-project/sglang/issues/60084

4. **ROCm regression: Qwen3.8-Flash-Next-FP8 + HiCache** — Scheduler aborts on device-side assert in extend metadata once the KV pool saturates (nightly 20261217).
   - https://github.com/sgl-project/sglang/issues/60277

5. **xgrammar EOS mis-match** — Regex/EBNF output can terminate early because xgrammar matches the EOS token as literal `<|im_end|>` text.
   - https://github.com/sgl-project/sglang/issues/60578

6. **`row_parallel_weight_loader` silently drops rows** beyond `tp_size × shard size` — Silent correctness issue for custom weight loading.
   - https://github.com/sgl-project/sglang/issues/57699

7. **`pause_generation(mode="retract")` does not fully release RadixCache KV** — Prefix range stays locked; memory leak under repeated pause/resume.
   - https://github.com/sgl-project/sglang/issues/33783

8. **NVFP4 KV cache + speculative decoding incompatible** — `extend_prefix_lens_cpu` is `None` in the dequant workspace path; any target-verify step crashes. (Marked inactive/closed.)
   - https://github.com/sgl-project/sglang/issues/36010

9. **`--enable-lmcache` with disabled radix cache crashes scheduler at first idle** — Affects embedding-mode models and explicit `--disable-radix-cache`.
   - https://github.com/sgl-project/sglang/issues/45929

10. **sgl-model-gateway: missing `TCP_NODELAY` on accepted client sockets** — Adds ~40 ms to TTFT on some streaming requests (Nagle + delayed ACK). Low-severity but easy win.
    - https://github.com/sgl-project/sglang/issues/46067

**CI health:** 1 broken, 19 flaky, 969 recently fixed on `main` as of 2026-12-23 00:48 UTC.
- https://github.com/sgl-project/sglang/issues/17050
- https://github.com/sgl-project/sglang/issues/42752

---

## 6. What This Means for Application Developers

- **v1.0.1 is the version to pin to.** With 2,256 PRs merged, treat this as the new baseline and re-run your eval suite — especially if you depend on attention backend flags, cache modes, or speculative decoding.
- **Long-context agentic workloads get materially faster.** The QSA tcgen05 work targets exactly the 250k-token batch regime that agent frameworks hit; if you're running sparse-attention models, watch PRs #55098/#55099.
- **Avoid `echo=true` + `logprobs=N` on long prompts for now** (#56249) — a single request can take down your server. If you rely on logprob-based reward or scoring pipelines, add a guard or run on an isolated instance.
- **If you use `pause_generation(mode="retract")` for KV pressure management**, budget for the incomplete release (#33783) — long-running multi-tenant servers may see memory creep.
- **NPU/Ascend deployments should track the DeepGEMM-Ascend migration** (#60552) — it removes the CANN matmul bottleneck for DeepSeek-V4.1 projections and is likely to become the default path.
- **Boot-time tuning is now configurable** (#57032). If you bake `SGLANG_CACHE_DIR` into your image, `--flashinfer-autotune-mode replay` is worth adopting to cut cold-start latency.
- **Gateway users: check your TTFT tail** (#46067). The missing `TCP_NODELAY` on client sockets is a one-line fix with a measurable streaming latency impact.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-23

## 1. Today's Highlights

Backend diversity dominates today's activity: Vulkan lands FP8 KV Flash Attention with native FP8 matrix acceleration ([b13636](https://github.com/ggml-org/llama.cpp/releases)), while CUDA gains grouped MMVQ mat-vecs sharing `src1` ([b13633](https://github.com/ggml-org/llama.cpp/releases)). On the GPU-compute side, a dense cluster of Adreno/Qualcomm optimization PRs from `wanghqc` targets mobile inference viability (timeout avoidance, one-warp tiles, fp32 dot shaders), signaling that the OpenCL/Vulkan mobile path is being actively hardened. Meanwhile, several correctness regressions in Vulkan FA and CUDA fused kernels remain open, including Pascal `sm_61` launch-resource failures and a coopmat1 FLIP-path bug.

## 2. Releases & Breaking Changes

No breaking API or config changes today. Two behavioral notes worth flagging:

- **`llama-server` settings relocated** — Llama Chat settings now persist to `~/.config/llama/ui.json` instead of `/storage/settings` ([b13630](https://github.com/ggml-org/llama.cpp/releases)). Guarded behind CSRF and loopback/API-key auth; operators with containerized deployments using read-only `/storage` mounts should verify persistence still works.
- **Vulkan `dequant_cache` enabled unconditionally** — previously gated to `coopmat2`; AMD RDNA1 users report -5% to -9% Qwen4 prefill regression ([#34753](https://github.com/ggml-org/llama.cpp/issues/34753)).

## 3. New Model & Hardware Support

- **Vulkan FP8 KV Flash Attention** — including native FP8 matrix acceleration on supporting hardware, with flip-shader FP8 support and relaxed precision mode on AMD ([b13636](https://github.com/ggml-org/llama.cpp/releases)).
- **Intel Arc B70 Vulkan FA optimizations** — shader unification, spill fixes, shmem checks ([b13623](https://github.com/ggml-org/llama.cpp/releases)).
- **OpenCL Adreno kernel library lookup** — now checks next to the backend binary first ([b13614](https://github.com/ggml-org/llama.cpp/releases)).
- **SenseNova Loop model support** — official contribution from the SenseNova team ([#32588](https://github.com/ggml-org/llama.cpp/pull/32588)).
- **NVIDIA Dory1.0-4B (latent-recurrent)** — draft support for hybrid SWA/full-attention normalized-GPT architecture ([#30306](https://github.com/ggml-org/llama.cpp/pull/30306)).
- **WebGPU multi-adapter** — all compatible adapters now exposed as separate ggml devices ([#34298](https://github.com/ggml-org/llama.cpp/pull/34298), closed).
- **Prism PQ2_0/PTQ1_0 (types 142/143)** — requested for Ternary-Bonsai-2, not yet landed ([#29058](https://github.com/ggml-org/llama.cpp/issues/29058)).

## 4. Performance & Optimization

**Landed / releases:**

- **CUDA: grouped MMVQ mat-vecs sharing `src1`** ([#34307](https://github.com/ggml-org/llama.cpp/pull/34307)) — reduces redundant loads in MoE-style batched mat-vecs.
- **Vulkan: small-K `mul_mat` path** ([#35102](https://github.com/ggml-org/llama.cpp/releases)) and **density gate for `MUL_MAT_VEC_ID` on non-coopmat2 devices** replacing fixed 8-token cutoff ([#27332](https://github.com/ggml-org/llama.cpp/pull/27332)).
- **HIP: batched small-row staged upload chunks** ([#35322](https://github.com/ggml-org/llama.cpp/pull/35322)).
- **CUDA: non-contiguous `src0` in IM2COL** ([#35469](https://github.com/ggml-org/llama.cpp/pull/35469)).
- **OpenCL: IQ MoE on Adreno 850** — coopmat prefill GEMM, faster `iq1_m`/`iq2` `MUL_MAT_ID` GEMVs ([#35589](https://github.com/ggml-org/llama.cpp/pull/35589)).
- **Vulkan on Qualcomm** — fp32 integer-dot matmul shaders give **16.7 → 173.6 GFLOPS** on q8_0 m=1024 n=64 k=1024 (Adreno 840), avoiding GPU watchdog prefill stalls ([#35603](https://github.com/ggml-org/llama.cpp/pull/35603)).

**In progress:**

- **GLU computed in-place** cuts CUDA compute buffer by **21–23%** on affected models ([#34944](https://github.com/ggml-org/llama.cpp/pull/34944)).
- **CPU faster FA decode** for quantized KV, multi-sequence, GQA ([#34862](https://github.com/ggml-org/llama.cpp/issues/34862), RFC).
- **Server: live-slot prefix sharing under bounded SWA** — eliminates redundant prefix reprocessing in concurrent slots ([#35602](https://github.com/ggml-org/llama.cpp/pull/35602)).

**Regressions to watch:**

- **SYCL XMX-ESIMD: -28–35% MoE prompt processing on Arc Pro B70** vs. build 11783 ([#31068](https://github.com/ggml-org/llama.cpp/issues/31068)).
- **Vulkan RDNA1: -45% pp regression** on GDN-hybrid since v0.6.0 ([#30039](https://github.com/ggml-org/llama.cpp/issues/30039)).
- **Vulkan `dequant_cache` on RDNA1: -5–9% Qwen4 prefill** ([#34753](https://github.com/ggml-org/llama.cpp/issues/34753)).

## 5. Stability & Regressions

Ranked by severity:

1. **CUDA illegal memory access on ~20K-token prefill** with Qwen4-35B-A3B + `-fa on` (RTX 4080 SUPER) — works with `-fa off`; no fix PR yet ([#33871](https://github.com/ggml-org/llama.cpp/issues/33871)).
2. **Vulkan coopmat1 FA FLIP path returns `-FLT_MAX`** for partial KV tiles since #33800 — silent wrong results, closed but worth verifying against your build ([#35067](https://github.com/ggml-org/llama.cpp/issues/35067)).
3. **CUDA fused RMSNorm→q8_1 kernel exceeds launch resources on Pascal `sm_61`** — "too many resources requested for launch", regression between builds 12991 and 13496; two duplicate reports, both closed ([#35175](https://github.com/ggml-org/llama.cpp/issues/35175), [#34949](https://github.com/ggml-org/llama.cpp/issues/34949)).
4. **Tensor-parallel `GGML_ASSERT` crash** in `ggml-backend-meta.cpp` when loading a DFlash2 draft model with `--split-mode tensor`; `--split-mode layer` works ([#28777](https://github.com/ggml-org/llama.cpp/issues/28777)).
5. **Qwen4-35B-A3B greedy output non-deterministic across prompt batch splits** — `/v1/chat/completions` diverges from `/completion` ([#33751](https://github.com/ggml-org/llama.cpp/issues/33751)).
6. **Ling 3.x VL RoPE half-split vs. adjacent-pair mismatch** causes repetition loops at long context ([#33079](https://github.com/ggml-org/llama.cpp/issues/33079)) — likely affects any app serving Ling models beyond short contexts.
7. **Vulkan multi-ubatch corruption on i915** when >20s of GPU work queued ([#32370](https://github.com/ggml-org/llama.cpp/issues/32370)).
8. **SYCL `GGML_SYCL_FA_ONEDNN_MAX_KV > 0` aborts on 14K prompt** on Arc Pro B70; two defects including determinism ([#34272](https://github.com/ggml-org/llama.cpp/issues/34272)).
9. **Adreno 740: all quantized Vulkan shader families fail pipeline creation** (ErrorUnknown/SIGSEGV); F16 path works ([#34833](https://github.com/ggml-org/llama.cpp/issues/34833)).
10. **Adreno 830 OpenCL `q6_K` tiled GEMM** invalid work-group size crash — fix PR open ([#31485](https://github.com/ggml-org/llama.cpp/pull/31485)).

## 6. What This Means for Application Developers

- **If you serve MoE models on CUDA**: the grouped MMVQ change and in-place GLU PR (#34944, pending) directly reduce compute buffer pressure — worth benchmarking on your workload once merged.
- **If you use Flash Attention with quantized KV**: the Vulkan FP8 KV path is now available, but verify the coopmat1 FLIP regression (#35067) is not in your build before enabling FP8 FA on partial-tile boundaries.
- **If you run long-context prefill on Pascal GPUs**: pin to a build before 13496 until the fused RMSNorm launch-resource regression is resolved, or disable the fused kernel path.
- **If you deploy `llama-server` in containers**: audit your settings persistence after the `ui.json` move ([b13630](https://github.com/ggml-org/llama.cpp/releases)); read-only `/storage` mounts will silently lose chat settings.
- **If you build agents needing concurrent slots with SWA models**: PR [#35602](https://github.com/ggml-org/llama.cpp/pull/35602) enables exact prefix sharing under bounded SWA — a significant latency win for multi-session agent workloads once merged.
- **If you target mobile/edge (Adreno)**: the flurry of Qualcomm PRs (#35589, #35596, #35601, #35603) collectively address GPU watchdog resets and shared-memory limits that previously made pp≥128 prompts unusable; expect meaningful prefill gains in upcoming builds.
- **Determinism-sensitive workloads** (eval harnesses, regression testing): be aware of #33751 — batch-split-dependent greedy output means your `/completion` and `/chat/completions` results can diverge for Qwen4-family models.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-23

## 1. Today's Highlights

No new releases landed in the last 24 hours; activity is concentrated on the **experimental native agent runtime** (`ollama run -x`) being dogfooded into the desktop app, with a stacked PR series fixing model selection, chat history, compaction, and file tools. On the stability side, several **multi-concurrency correctness and throughput issues** remain open (non-contiguous KV slots, MLX parallel context garbling, CUDA flash-attention fallback on Blackwell). Tool-calling and renderer fidelity continues to attract fixes, notably `pattern` support in Gemma 4 renderers and Cohere prefill parsing.

## 2. Releases & Breaking Changes

None in the last 24 hours.

Related note: `cmd: save and load chats as JSON in ollama run -x` ([#20819](https://github.com/ollama/ollama/pull/20819)) repurposes `/save` and `/load` from model persistence to chat JSON persistence within the `-x` agent REPL — a behavioral change worth flagging for anyone scripting the CLI.

## 3. New Model & Hardware Support

- **Blackwell (RTX 5060 Laptop) CUDA path under scrutiny** — intermittent crash in `fattn-mma-f16.cuh`; `OLLAMA_FLASH_ATTENTION=0` does not reliably disable flash attention in the current build ([#20655](https://github.com/ollama/ollama/issues/20655)).
- **Gemma 4 renderer fixes** — `pattern`, `enum`, and `description` keywords were being dropped from tool schemas, including inside `array<object>` items ([#20580](https://github.com/ollama/ollama/issues/20580)); fix PR restores `pattern` rendering ([#20822](https://github.com/ollama/ollama/pull/20822)).
- **Mistral 5 Nano / Flash cloud hosting requested** — models are available locally but not in Ollama Cloud ([#20793](https://github.com/ollama/ollama/issues/20793)); separately, the `mistral-5-nano` library page advertises vision input while all 7 tags are text-only ([#20782](https://github.com/ollama/ollama/issues/20782)).
- **Cohere parser fix** — empty prefill was being misclassified as thinking; fix PR treats empty prefill as content and correctly handles tool calls ([#20820](https://github.com/ollama/ollama/pull/20820)).
- **`use_mmap: true` ignored on Linux ROCm/CUDA iGPU** — backend always forces `--load-mode dio` ([#20751](https://github.com/ollama/ollama/issues/20751)).

## 4. Performance & Optimization

- **KV cache slot fragmentation** — decode throughput drops ~43% with 3+ concurrent requests when sequences land in non-contiguous slots; report suggests enabling `--kv-unified` by default when `OLLAMA_NUM_PARALLEL > 1` ([#20398](https://github.com/ollama/ollama/issues/20398)).
- **CI test wall-time reduction** — Go test jobs cut roughly in half (macOS 15m21s → 4m21s; Windows 7m11s → 3m19s); relevant if you depend on upstream gate reliability ([#20730](https://github.com/ollama/ollama/pull/20730)).
- **Prompt cache thrash on MLX** — with `qwen4:35b-a3b-dflash2-nvfp4`, any small rewind past the draft sliding window (~2048 tokens) drops the entire prefix cache and forces full prompt re-read ([#20517](https://github.com/ollama/ollama/issues/20517)).
- **Evaluation metrics for `/metrics`** — long-open PR adds `ollama_eval_duration_total` and related counters to the Prometheus endpoint ([#11159](https://github.com/ollama/ollama/pull/11159)).

## 5. Stability & Regressions

Ranked by severity:

1. **CUDA crash on Blackwell** — intermittent `fattn-mma-f16.cuh` abort on RTX 5060 Laptop; the documented escape hatch (`OLLAMA_FLASH_ATTENTION=0`) is unreliable. No fix PR referenced ([#20655](https://github.com/ollama/ollama/issues/20655)).
2. **MLX parallel context corruption** — `OLLAMA_NUM_PARALLEL=4` with `qwen4:35b-a3b-nvfp4` returns garbled responses under concurrency; single-request path is correct ([#20402](https://github.com/ollama/ollama/issues/20402)).
3. **`/v1/responses` drops assistant text** when a turn includes tool calls, in both streaming and non-streaming paths ([#20181](https://github.com/ollama/ollama/issues/20181)). Related PR adds `error.code: context_length_exceeded` for prompt overflows ([#20515](https://github.com/ollama/ollama/pull/20515)).
4. **Gemma 4 tool-call parse failures** — doubled `<|"|>` delimiter before closing brackets drops the call; observed in 24 of 29 failures in reporter's suite ([#20578](https://github.com/ollama/ollama/issues/20578)).
5. **Prompt cache memory blowout** — llama.cpp runner config inaccessible; prompt cache can exceed available system memory in Docker/Linux CPU deployments ([#20818](https://github.com/ollama/ollama/issues/20818)).
6. **Embedding API input validation** — negative `dimensions` silently returns the full vector with HTTP 200 rather than rejecting ([#20796](https://github.com/ollama/ollama/issues/20796)).
7. **Qwen3-Embedding NFC mismatch** — non-NFC-normalized inputs (Bengali, Hindi, Punjabi, accented Latin) produce different embeddings than the reference tokenizer ([#20191](https://github.com/ollama/ollama/issues/20191)).
8. **Non-causal model batch misconfiguration** — `d1-2B` launches with `-b 512 -ub 512`, causing multi-image requests above 512 tokens to fail with a misleading context-length error ([#19740](https://github.com/ollama/ollama/issues/19740)).
9. **Windows console flash** — Apps tab spawns `powershell.exe` without `CREATE_NO_WINDOW`; fix PR adds `hideConsoleWindow` ([#20787](https://github.com/ollama/ollama/issues/20787), fix: [#20824](https://github.com/ollama/ollama/pull/20824)).

## 6. What This Means for Application Developers

- **Don't rely on text-before-tool-calls on `/v1/responses`.** Until [#20181](https://github.com/ollama/ollama/issues/20181) is fixed, agent frameworks that interleave narrative text with tool invocations on the OpenAI-compatible endpoint will silently lose the text. Prefer `/api/chat` or buffer carefully.
- **`OLLAMA_NUM_PARALLEL > 1` is risky on two fronts right now**: throughput collapses without contiguous slot assignment ([#20398](https://github.com/ollama/ollama/issues/20398)), and MLX runners can garble context entirely ([#20402](https://github.com/ollama/ollama/issues/20402)). If you serve multiple concurrent users, benchmark your specific model/backend before enabling.
- **Tool schemas are not fully faithful on Gemma 4.** `pattern`, and in array-item contexts `enum`/`description`, are dropped at the renderer. Validate tool arguments server-side rather than trusting schema enforcement ([#20580](https://github.com/ollama/ollama/issues/20580)).
- **The `-x` agent runtime is maturing fast.** File tools, model selection, chat history compaction, and `/clear` handling were all fixed today ([#20813](https://github.com/ollama/ollama/pull/20813)), and the new desktop design puts files/commands behind an Advanced toggle ([#20729](https://github.com/ollama/ollama/pull/20729)). Expect churn in the CLI's `/save` and `/load` semantics ([#20819](https://github.com/ollama/ollama/pull/20819)).
- **Embedding pipelines should normalize to NFC upstream.** The tokenizer discrepancy in [#20191](https://github.com/ollama/ollama/issues/20191) means retrieval quality for non-Latin scripts will diverge from reference implementations until fixed.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-23

## 1. Today's Highlights

LiteLLM shipped **v1.115.0** with cosign-verified Docker images, and the project is actively backporting packaging and streaming-guardrail fixes into `rc/1.116.0`. The most consequential signal today is **GitHub issue #59919**, a measured **+46% per-request proxy CPU regression** between v1.105.1 and v1.114.1 that remains open at priority p1. Meanwhile, the team is investing heavily in observability correctness (spend rollups, OTel histograms, streaming fallback latency) and MCP gateway memory hygiene.

---

## 2. Releases & Breaking Changes

- **[v1.115.0](https://github.com/BerriAI/litellm/releases/tag/v1.115.0)** — Released. Notably now ships a **cosign-verifiable Docker image**, requiring the `--certificate-identity` and `--certificate-oidc-issuer` flags shown in the release notes. Supply-chain verification is now part of the default pull workflow; CI/CD pipelines pinning to a digest should add a verification step.
- **PR [#60772](https://github.com/BerriAI/litellm/pull/60772)** (CLOSED) — Backports packaging fixes (#60755, #59884) to `rc/1.116.0`. **Context: pip installs of the proxy have had no Admin UI since v1.114.0**, and `v1.116.0-rc.1` would have shipped the same way. If you deploy the proxy via pip, hold at the last good build until 1.116.0 final lands, or pin the Docker image instead.
- **PR [#60784](https://github.com/BerriAI/litellm/pull/60784)** (CLOSED) — Backports #59840 to `rc/1.116.0`: guardrail policies that edit text in-place on a streamed Responses call previously leaked the **unedited** text in every streamed event (only the final message was corrected). Relevant if you run PII redaction on streams — the fix makes the entire stream carry edited text.

---

## 3. New Model & Hardware Support

- **[Issue #60296](https://github.com/BerriAI/litellm/issues/60296)** (OPEN, p2) — `/v1/messages/count_tokens` returns **404 for Bedrock Claude Fable 5.1/5.2, Opus 5.6, and Sonnet 5.6** because their cost-map rows lack `token_count_model`. No fix PR yet; if you rely on exact token counting against these Bedrock models, expect failures.
- **[PR #60776](https://github.com/BerriAI/litellm/pull/60776)** (OPEN) — Cost-map update: **Databricks Unity Gateway** rows for Claude Opus 5.6, Sonnet 5.6, and Gemini Helium move from inherited Anthropic/Vertex prices to **published Databricks rates** (Gemini Helium keeps the promotional rate). Spend accounting for these routes changes meaning.
- **[PR #49367](https://github.com/BerriAI/litellm/pull/49367)** (OPEN) — Bedrock Converse now marks **Grok 4.6/4.7 and Kimi K3/K3.1** as not supporting sampling params so `temperature`/`top_p` are dropped even without `drop_params`. Bedrock rejects these outright; this is a correctness fix for those model IDs.
- **[Issue #56702](https://github.com/BerriAI/litellm/issues/56702)** (OPEN) — DeepInfra rejects `seed` and `logprobs` at the LiteLLM layer despite DeepInfra documenting both. Affects reproducible sampling and logprob-based scoring workflows on DeepInfra.
- **[Issue #59403](https://github.com/BerriAI/litellm/issues/59403)** (CLOSED) — Vertex `gemini-transcribe-1` custom vocabulary (`customVocabulary`) had no passthrough via `/v1/audio/transcriptions`. Closed — verify the fix is in your pinned version if you use domain-specific transcription.

---

## 4. Performance & Optimization

- **[Issue #59919](https://github.com/BerriAI/litellm/issues/59919)** (OPEN, **p1**) — The headline performance item: **proxy CPU per request grew +46% from v1.105.1 → v1.114.1**, measured across 8 images with identical config and load, upstreams stubbed locally. Single-worker proxy in front of vLLM upstreams. No fix PR linked yet. **Recommendation: benchmark v1.115.x against your v1.105 baseline before upgrading**; the regression compounds with request rate and single-worker sizing.
- **[PR #60708](https://github.com/BerriAI/litellm/pull/60708)** (OPEN) — In-memory response cache's 1 MB per-item limit **only measured the outer wrapper**, so oversized responses were stored anyway. Now counts container contents. Reduces memory footprint under large-response workloads.
- **[Issue #60553](https://github.com/BerriAI/litellm/issues/60553)** (OPEN, p2) — **Every open `/mcp` session holds deep copies of all MCP server configs in memory** until close or 30-min idle timeout, up to 100 sessions per caller. Memory scales with `connected MCP clients × server count`. No fix PR yet; cap concurrent MCP sessions or scale proxy replicas until addressed.
- **[Issue #43187](https://github.com/BerriAI/litellm/issues/43187)** (CLOSED) — `DualCache` wrote Redis entries with `default_in_memory_ttl`, so a configured `default_redis_ttl` never took effect (assigned in three places, read in none). Closed; if you sized Redis by expected TTL, re-check your eviction behavior after upgrading.
- **[Issue #44558](https://github.com/BerriAI/litellm/issues/44558)** (CLOSED) — OTel GenAI histograms (`gen_ai.client.operation.duration`, `time_to_first_token`, `token.usage`, etc.) were created **with no bucket boundaries**, so seconds-valued durations collapsed into a single bucket. Closed. If you dashboards on these, bucket layout may now change — plan Grafana threshold updates.

---

## 5. Stability & Regressions

Ranked by severity:

1. **[Issue #59919](https://github.com/BerriAI/litellm/issues/59919)** — **p1, OPEN, no fix PR.** Sustained per-request CPU regression across releases (see §4). Highest impact item in this digest for operators paying for vCPU capacity.
2. **[PR #60772](https://github.com/BerriAI/litellm/pull/60772)** — **Admin UI missing from pip installs since v1.114.0** (packaging bug). Fix backported to `rc/1.116.0`. If you installed the proxy via pip and lost your UI, this is why.
3. **[Issue #60553](https://github.com/BerriAI/litellm/issues/60553)** — **p2, OPEN.** MCP session memory amplification; unbounded growth toward the 100-session-per-caller ceiling. Workaround: liveness tune or session cap.
4. **[Issue #59504](https://github.com/BerriAI/litellm/issues/59504)** — **p2, OPEN.** MCP gateway DCR `refresh_token` grant returns **200 when the upstream OAuth2 credential is missing or revoked**, causing an **infinite 401 refresh loop** for clients. Actively harmful for delegated-auth MCP deployments.
5. **[Issue #59059](https://github.com/BerriAI/litellm/issues/59059)** — **p2, OPEN.** `CheckBatchCost` retires pass-through managed batches **without recording cost** when `passthrough_managed_object_ids: true` — silent spend underreporting on OpenAI batch passthrough.
6. **[Issue #44979](https://github.com/BerriAI/litellm/issues/44979)** — **p2, OPEN.** Anthropic → OpenAI translation **drops `tool_result.is_error`**, so agents can't distinguish errored tool calls from successful ones. Long-lived issue (created October); 8 comments; still open.
7. **[Issue #46209](https://github.com/BerriAI/litellm/issues/46209)** — **p2, OPEN.** `TypeError: can only concatenate str (not "list") to str` on **mistral-medium-3-5 after a tool result** (both streaming and non-streaming), triggered by tool results >~500 chars. Reproducible agent-breaker for Azure-hosted Mistral.
8. **[Issue #41417](https://github.com/BerriAI/litellm/issues/41417)** — **OPEN.** End users identified via `user_header_name` are **never created as customers** on a shared virtual key; resolved only via the `user_api_key_cache_ttl: 0` workaround. Per-user budgets silently non-functional on shared-key deployments (Open WebUI pattern).
9. **[Issue #34705](https://github.com/BerriAI/litellm/issues/34705)** — **Security, OPEN.** `print_verbose` prints **raw API keys and control chars to stdout** when `set_verbose=True`; the stdout path is unredacted. Do not run verbose mode in environments where stdout is centrally aggregated.
10. **[Issue #60573](https://github.com/BerriAI/litellm/issues/60573)** (CLOSED) — Vertex pass-through `/decisions` logged 0 tokens / $0 spend despite Google 200s. Closed.
11. **[Issue #51909](https://github.com/BerriAI/litellm/issues/51909)** (CLOSED) — Response-cache hits **double-counted provider prompt-cache tokens** in Prometheus. Closed — check for metric discontinuities on upgrade.
12. **[Issue #40216](https://github.com/BerriAI/litellm/issues/40216)** (CLOSED) — `/spend/logs` reported `spend: 0` for the last day of every date range. Closed.
13. **[Issue #40260](https://github.com/BerriAI/litellm/issues/40260)** (CLOSED) — Clean stream EOF without a finish reason was reported as a successful completion with estimated usage; now distinguishable from a provider-confirmed stop.

Several translation correctness fixes landed or closed: **[#51230](https://github.com/BerriAI/litellm/issues/51230)** (`function.strict` preserved to Anthropic), **[#43488](https://github.com/BerriAI/litellm/issues/43488)** (pass-through body parsing), **[#52533](https://github.com/BerriAI/litellm/issues/52533)** (FLUX 2 returns 400s instead of bare `ValueError`s), **[#56241](https://github.com/BerriAI/litellm/issues/56241)** (AssemblyAI binary upload 500), **[#50835](https://github.com/BerriAI/litellm/issues/50835)** (MCP client factory no longer requires SSL config when transport is explicit).

---

## 6. What This Means for Application Developers

- **Pin, then verify.** v1.115.0's image is now cosign-signed; add `cosign verify` to your deployment pipeline. Separately, pip installs between v1.114.0 and the 1.116 backport have **no Admin UI** — do not pull `main`-tracking wheels for the proxy without checking.
- **Budget for the CPU regression.** If you sized a single-worker proxy on v1.105.x, budget ~46% more vCPU per request at v1.114+, or run multiple workers. This is unpatched as of today.
- **Agent reliability watchlist.** `tool_result.is_error` loss (Anthropic→OpenAI) and the Mistral tool-result `TypeError` will both corrupt agent control flow — if you rely on error-aware tool loops via LiteLLM translation, test explicitly before upgrading, and consider provider-native calls for these paths meanwhile.
- **Streaming guardrail edit is now safe on the Responses API** (backported #59840) — if you run PII redaction or content rewriting, the full stream carries edited text rather than only the final message.
- **MCP memory and auth traps.** Cap concurrent `/mcp` sessions; each holds deep copies of all server configs. If you use gateway-managed per-user OAuth2 with DCR, expect an infinite refresh loop when a user's upstream credential is revoked — fix not yet merged.
- **Shared-key multi-user deployments.** Per-user customer creation still fails unless you set `user_api_key_cache_ttl: 0` — verify budget enforcement rather than trusting it.
- **Spend/observability hygiene.** Databricks Unity Gateway prices change (PR #60776); OpenAI batch passthrough cost is silently dropped (#59059); OTel histogram bucket layout changed (#44558); response-cache hits no longer double-count prompt-cache tokens. If you alarm on any of these, re-baseline after upgrade.
- **Never run `set_verbose=True` in prod** until #34705 is fixed — keys reach stdout unredacted.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-23

## 1. Today's Highlights

No new releases landed in the last 24h, but the issue tracker is dominated by a cluster of **ROCm/RDNA3 problems around Qwen4-35B-A3B**: non-finite logits on gfx1201, a −18–22% prompt-processing regression on gfx1100, and slow decode on the b13171 fork. Meanwhile, Studio PR activity is heavy on agent/Claude-Desktop plumbing (context warnings, credential persistence, subagent output truncation) and several Python-package correctness fixes (`fast_dequantize`, `AdamW4bit`, MoE shims) were closed within hours of filing.

## 2. Releases & Breaking Changes

None. No releases in the last 24h; no API/config migrations announced.

## 3. New Model & Hardware Support

- **Intel Arc A770 (Vulkan)** — reproducible inference failure with Qwen3-14B GGUF (non-finite logits) reported in Studio. Not yet a supported/stable path. [#24771](https://github.com/unslothai/unsloth/issues/24771)
- **AMD Strix Halo / gfx1151 (APU)** — ongoing `--fit on` memory-planning problem: plans ~52 GiB on a 64 GB APU while VRAM shows ~9 GB free. [#18316](https://github.com/unslothai/unsloth/issues/18316)
- **Radeon 780M iGPU (Vulkan)** — reported performance regression for Inkling-2-Mini after an update. [#20518](https://github.com/unslothai/unsloth/issues/20518)
- **GGUF image models + LoRA** — Studio now applies selected LoRAs for FLUX.3 Klein / MOSS-Image GGUF via sd.cpp; unsupported GGUF engines now refuse the LoRA instead of silently ignoring it. [PR #25105](https://github.com/unslothai/unsloth/pull/25105)

## 4. Performance & Optimization

- **Qwen4-35B-A3B prompt processing −18–22% on RX 7900 XT/XTX (gfx1100)** since `b13121-mix-3cb2ae4`; author isolates the cliff to a libllama × CUDA-pin interaction. No fix PR yet. [#23735](https://github.com/unslothai/unsloth/issues/23735)
- **Qwen4-35B-A3B decode slowness** on the b13171 fork (Windows, dual NVIDIA, CUDA 13.3). [#23585](https://github.com/unslothai/unsloth/issues/23585)
- **Windows + RX 7900 GRE**: default `--fit-target 512` yields 54–57 tok/s vs ~75 tok/s at 992 — suggests the default fit target is mis-tuned for this config. [#24637](https://github.com/unslothai/unsloth/issues/24637)
- **Studio image generation**: back-to-back images now reach the fast compiled mode, ~25% faster per image (previously the background compile never got a window). [PR #25107](https://github.com/unslothai/unsloth/pull/25107)
- **Long-chat latency**: Studio token-counts the whole history before each message, causing 60–90s stalls at ~180 messages / ~46 MB. Closed. [#21257](https://github.com/unslothai/unsloth/issues/21257)
- **Metal memory estimator overestimates by ~11.52 GB** when attaching a 22 MB LoRA to Qwen4-35B-A3B. [#24685](https://github.com/unslothai/unsloth/issues/24685)

## 5. Stability & Regressions

Ranked by severity:

1. **ROCm gfx1201 — non-finite logits, slot reset** with Qwen4-35B-A3B, with and without spec decoding (R9700 32 GB). Cross-referenced to #24126 and llama.cpp#725. No fix PR. [#24619](https://github.com/unslothai/unsloth/issues/24619)
2. **llama-server crash (GGML_ASSERT) during vision/mtmd decode** after context-checkpoint rollback under 2-GPU tensor split on ROCm gfx1100. [#24663](https://github.com/unslothai/unsloth/issues/24663)
3. **Inkling-2-Mini GGUF crashes llama-server on Windows/ROCm** (`0xC0000409` / `0xC0000374`) after ~100 tokens. Closed. [#20480](https://github.com/unslothai/unsloth/issues/20480)
4. **Qwen4-35B-A3B fails to load (Q6/Q8) on ROCm** via the Unsloth llama.cpp fork binary. [#24597](https://github.com/unslothai/unsloth/issues/24597)
5. **`generate(..., past_key_values=prefix_cache)` raises ValueError** on Llama / Qwen3 / Mistral with transformers 5.24+ — a regression of #497, affecting prefix-cache reuse in the Python API. [#24843](https://github.com/unslothai/unsloth/issues/24843)
6. **Python package correctness bugs (all closed same-day)** — cached NF4 plans in `fast_dequantize`/`fast_gemv` missed offset/state2/code/absmax pointer changes [#24822](https://github.com/unslothai/unsloth/issues/24822); `AdamW4bit._load_dense()` kept non-contiguous strides corrupting `step()` [#24825](https://github.com/unslothai/unsloth/issues/24825); `remote_moe_shims._grouped_experts()` only checked `experts[0]`, serving stale weights [#24824](https://github.com/unslothai/unsloth/issues/24824).
7. **Desktop**: freeze on splash (Ubuntu/X11, WebKit) [#24580](https://github.com/unslothai/unsloth/issues/24580); Windows disabling Vision still triggers mmproj download and blocks startup [#25055](https://github.com/unslothai/unsloth/issues/25055); "Nemochonk nano" regex OOM-style error [#25071](https://github.com/unslothai/unsloth/issues/25071).
8. **AMD GPU detection broken by latest llama.cpp build** (closed). [#7485](https://github.com/unslothai/unsloth/issues/7485)

## 6. What This Means for Application Developers

- **Don't upgrade blind on AMD.** If you serve Qwen4-35B-A3B on ROCm (gfx1100/gfx1201) or run 2-GPU tensor splits with vision, pin your llama.cpp build — the regression window (`b13121-mix-3cb2ae4` onward) and the non-finite-logits reports are unresolved. NVIDIA/CUDA paths look comparatively clean today.
- **Prefix caching via the Python API is fragile on transformers 5.24+.** If you use `past_key_values` for KV reuse, expect a `ValueError` and track #24843; test before upgrading transformers.
- **Studio's agent surface is maturing fast.** New PRs fix real integration gaps for Claude Desktop/Codex: 16K-context models now warn before first message (Claude's own tools consume ~19K tokens) [#25147](https://github.com/unslothai/unsloth/pull/25147); credentials survive Studio restarts [#25146](https://github.com/unslothai/unsloth/pull/25146); subagent answers are no longer truncated at 4,000 chars mid-word [#25148](https://github.com/unslothai/unsloth/pull/25148); and API keys can no longer modify Agent Skills [#25143](https://github.com/unslothai/unsloth/pull/25143).
- **Long agent runs are less likely to be force-terminated** — the 50-round tool-call cap is being raised so small-context models can complete multi-reply file edits. [PR #25123](https://github.com/unslothai/unsloth/pull/25123)
- **Model metadata for app auto-registration is improving** — `GET /v1/models` will report vision/tool/reasoning capabilities, so client apps no longer need full-access `/v1/status` to route requests correctly. [PR #25133](https://github.com/unslothai/unsloth/pull/25133)

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*