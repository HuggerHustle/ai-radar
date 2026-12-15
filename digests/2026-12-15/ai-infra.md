# AI Infrastructure Digest 2026-12-15

> Generated: 2026-12-15 15:21 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Digest
**Date: 2026-12-15**

---

## 1. Ecosystem Overview

The AI infrastructure landscape today is defined by **backend maturation rather than headline feature releases** — every project in scope shipped zero new versioned releases, yet all show substantial PR and issue velocity. The dominant activity is *hardware-specific kernel work and cross-vendor coverage* (NPU/Ascend, ROCm RDNA4/gfx1250, SM103/SM120 Blackwell, ARM i8mm), reflecting that the accelerator market has fragmented enough that no single backend can be canonical. In parallel, **RL post-training on serving engines has become a first-class integration concern** (vLLM weight-reload trackers, SGLang Miles/RL paths, Unsloth DPO/KTO fixes), pushing engines to expose token-in/token-out contracts and direct weight swap APIs. Operational stability — SIGTERM drain, KV oversubscription, cost-attribution correctness — is now the highest-severity open issue class across every layer, ahead of raw throughput. The gateway layer (LiteLLM) is converging on **billing/attribution correctness** as its core discipline, with six-figure error multipliers surfacing in production paths.

---

## 2. Activity Comparison

| Project | Layer | Issues Activity (today) | PR Activity (today) | Releases (24h) | Breaking Changes |
|---|---|---|---|---|---|
| **vLLM** | Serving engine (datacenter GPU) | RFC trackers dominate: batch-invariance (111 comments), ViT CUDA graph (63), GrpcLlm (46); new RFC for live engine reconfig (#73184) | Multiple kernel PRs (SM90/SM120 prefill graphs, NCCL leak fix #74629); no new release | None (v0.33.0 current) | None |
| **SGLang** | Serving engine (multi-hardware) | 91 issue updates; flaky-test tracker #42752 (485 comments); Q4 MultiHardware #49968 | 500 PR updates (HiCache, DSpark fusion, EAGLE graph pool, NPU EPLB) | None | Behavioral: tool-call semantics change in review (#54078) |
| **llama.cpp** | Local/edge runtime | Regression cluster: SYCL B580 MoE crash, Qwen4exp recall bisect, Vulkan stack overflow | Heavy backend tuning (CUDA BF16, Vulkan GCN/Intel Xe2, ARM i8mm, RPC SUPPORTS_OP) | Multiple landed builds (b13298–b13335) | None; new build cadence daily |
| **Ollama** | Local runtime + app layer | High-engagement memory items: MoE offload (#11772), KV over-prediction (#19463), MLX PLE (#20177) | v0.40.23-rc0 staging; parallel-slot KV, runner reuse, tool-escape-hatch PRs | **v0.40.23-rc0** | Claude Desktop profile migration deadline Dec 17 |
| **LiteLLM** | Gateway / proxy | Cost-tracking bug cluster (P1 overbilling #48398, batch double-billing, Bedrock detached streams) | Router concurrency fixes (#53086, #56886), fallback/MCP restoration (#58774, #58466) | **v1.113.5 + v1.112.7** (cosign-verified) | Behavior-restoring: `__no_fallback__` and MCP approval previously dropped |
| **Unsloth** | Training / fine-tuning + Studio | Broad llama.cpp runtime regression cluster (RX 6800 XT, RTX 3060, dual NVIDIA); security items (#23612, #23550) | Distributed-training fixes landed (pipeline parallel #23688, DPO/KTO resume #23687, QAT save #23682) | **v0.1.935-beta** (DeepSeek-V4.1-Flash) | Recall-block anchoring invalidates prompt-prefix cache (#22817) |

**Takeaway:** Release cadence splits cleanly between **fast-moving local runtimes** (llama.cpp daily builds, Ollama RC, Unsloth beta) and **slow-moving serving engines** (vLLM/SGLang on long RFC-driven cycles). Gateway (LiteLLM) sits in between with patch releases for supply-chain hygiene. PR volume is highest in SGLang (~500), while vLLM's activity concentrates in heavyweight RFC discussions rather than code merges.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **Qwen4-35B-A3B** | ⚠️ NVFP4 crash on sm_120 (#72074) | ✅ SM120 MTP recipe gap noted | ✅ DFlash2 export fix + runtime (#34791/#33695) | ⚠️ MLX PLE load accounting issues | ✅ MLX qwen4_moe support closed |
| **DeepSeek V4.1** | — (not in today's digest) | ✅ Optimization tracker #42170 | ✅ `hc_pre` weight fusion (b13302) | — | ✅ **First-class inference in v0.1.935-beta** |
| **GLM-5.3-Flash** | ✅ KDA ReplaySSM decode/verify (#70131) | ⚠️ JIT stalls ~15s (#56409) | — | — | — |
| **Kimi K3.1** | ✅ FlashInfer batch-invariant e2e example | ⚠️ Decode crash fixed under PD+DCP+DSPARK | — | — | — |
| **MiniMax-M3.1 / Mistral-Large-4-1T** | ✅ ROCm gfx1250 Quark MXFP4 (#68509) | ✅ AMD TP8 Quark (#54126) | — | — | — |
| **Qwen3.8-Flash-Next** | — | ⚠️ QSA corrupted output fixed | ✅ Qwen3.5/MoE crop fix (#34046) | ✅ MLX PLE staging rework | — |
| **Granite Docling V2** | — | — | ✅ GGUF + mtmd (#33607) | — | — |
| **RWKV-WKV7** | — | — | ✅ WebGPU (#33281) | — | — |
| **Terminus 1 (spark2_5)** | — | — | — | ❌ Requested, unsupported | — |
| **Qwen3.5-MTP spec decode** | ⚠️ Hidden-size mismatch (#74403) | — | — | — | — |

**Who is ahead:**
- **llama.cpp** leads on **breadth of model coverage** — Granite Docling, RWKV-WKV7, Qwen4-35B-A3B DFlash2, Qwen3.5 variants all landed same-day.
- **vLLM** leads on **frontier-architecture support in datacenter serving** — GLM-5.3 KDA kernels, ROCm gfx1250 Quark MXFP4, Kimi K3.1 batch-invariant path.
- **SGLang** leads on **hardware-heterogeneous coverage** — Cambricon MLU spec decoding, NPU DCP for MLA/DSA, NPU async EPLB.
- **Unsloth** leads on **MoE inference for constrained-VRAM training boxes** — DeepSeek-V4.1-Flash with automatic MoE + engram offloading.
- **Ollama** is **behind on MLX Qwen4** — PLE table issues and load accounting are blocking stable Apple Silicon production use.

---

## 4. Performance Frontier

| Optimization Domain | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **KV cache & prefix reuse** | Prefix-cache scheduling fast paths (#63934, #70587); SWA scheduler fixes | HiCache load-back pipelining (#52221); AOT prefix caching RFC (#53151) | — | Unified KV for parallel slots (#20409); prefix eviction bugs (MLX) | — |
| **Batching / scheduling** | Prefill CUDA graph widening to 2048 (SM90/SM120) (#74473); batch-invariance tracker | EAGLE post-verify graph pool presizing (#51067) | RPC SUPPORTS_OP reduces serialization | needsReload() reuse (#20438) | — |
| **Quantization** | ROCm W4A16/W4A4 MXFP4 paths | FP8 convrot for B300 (#56869); ModelOpt FP8 batch-invariance (#57395) | Vulkan IQ1/IQ2 integer-dot path; auto type allocation KL algorithm | `OLLAMA_KV_CACHE_TYPE` ignored in predictions | Multi-LoRA FP8 base weights (#23668) |
| **Kernel fusion** | MRV2 fused log-softmax + rank (#73374) | DSpark RMSNorm+MXFP8 fusion (#54707); Ascend KDA prefill | CUDA BF16 RoPE+cast fusion (#33356); Vulkan epilogue fusion (#33412) | — | — |
| **Distributed serving** | GrpcLlm gateway loopback; X-data-parallel-rank forwarding | NPU DCP for MLA/DSA (#57933); async EPLB (#50784) | — | — | Pipeline parallel SFT guard (#23688) |
| **Backend-specific hotspots** | ROCm GatedDeltaNet autotune (gfx942); AITER MoE Qwen3.6 | SM120 MTP recipe gap (~12% KV pool); Diffusion Ulysses pipelining | Vulkan Intel Xe2 FA (1.7–2× prompt); ARM i8mm SGEMM | Vulkan RDNA1 ~13× slower than upstream | ROCm bf16 gating (#19342) |

**Concentration:** The performance frontier is **split between datacenter batching/kernels (vLLM, SGLang)** and **local-runtime backend parity (llama.cpp, Ollama, Unsloth)**. Notably, **KV cache and prefix reuse dominate serving-engine effort** (both vLLM and SGLang have multiple parallel workstreams), whereas **quantization and fused kernels dominate local runtimes**. Cross-cutting theme: **determinism** — vLLM (batch-invariant FlashInfer), SGLang (ModelOpt FP8 batch-invariance PR), llama.cpp (SYCL oneDNN non-determinism issue). This signals RL rollouts as the forcing function.

---

## 5. Layer Positioning

| Layer | Projects | Primary Responsibility | Distinctive Concerns |
|---|---|---|---|
| **Datacenter serving engine** | vLLM, SGLang | High-throughput multi-tenant inference on accelerator clusters | Batch invariance for RL; scheduler correctness; distributed (TP/DP/EP) topology; gateway contract (`GrpcLlm`) |
| **Local / edge runtime** | llama.cpp, Ollama | On-device inference across heterogeneous consumer hardware | Backend parity (SYCL/Vulkan/ROCm/Metal); model-load and memory accounting; user-facing ergonomics |
| **Gateway / proxy** | LiteLLM | Multi-provider routing, cost attribution, policy enforcement | Billing correctness; concurrency admission; fallback/MCP semantics; supply-chain (cosign) |
| **Training / fine-tuning + Studio** | Unsloth | LoRA/DPO/KTO ingestion and local runtime delivery | Distributed-training correctness; QAT/quantized save paths; Studio security surface (MCP traversal, relay bypass) |

**Boundary observations:**
- **vLLM and SGLang are converging with gateways** — vLLM's `GrpcLlm` / `--remote-generation-url` work means the engine itself is becoming a gateway endpoint, blurring the line with LiteLLM. Expect tension over who owns tokenization, routing, and cost attribution.
- **Ollama and Unsloth overlap on local serving** — Ollama is the runtime; Unsloth is the training-and-deployment layer that *bundles* a llama.cpp-based runtime. Unsloth's runtime regressions are effectively llama.cpp regressions surfaced through a different product.
- **llama.cpp is the substrate** for both Ollama and Unsloth Desktop; its stability issues propagate directly into both products' issue trackers (the RX 6800 XT regression appears in Unsloth's tracker, not llama.cpp's — evidence of the abstraction gap).
- **LiteLLM is standalone at the routing layer** — no serving engine today offers per-user spend attribution at LiteLLM's granularity.

---

## 6. Trend Signals

**1. RL post-training is pulling serving engines and gateways closer together.**
vLLM's direct weight-reload (#54477), LoRA for RL (#70525), batch-invariant FlashInfer (#70948), and SGLang's Miles/RL tracker (#53203) all point to serving engines becoming RL training infrastructure. **Watch:** whether vLLM's `GrpcLlm` becomes a de facto contract for external routers, which would let frameworks like verl, SkyRL, AReaL, TRL, and prime-rl standardize on a single serving interface rather than patching vLLM internals.

**2. Determinism is now a first-class serving concern.**
Three projects have active determinism work (vLLM batch-invariant, SGLang ModelOpt FP8/NVFP4 batch-invariance, llama.cpp SYCL bit-identical-inputs issue). **Why it matters:** bit-exact rollouts are required for RL reward stability. **Watch:** whether `VLLM_BATCH_INVARIANT=1`'s throughput tax is resolved by FlashInfer kernels before RL teams give up on it.

**3. Hardening of *billing* is the gateway's core engineering problem.**
LiteLLM's P1 overbilling (#48398), batch double-billing (#56841), and Bedrock detached-stream overbilling (#57987) are not edge cases — they are the leading issue class. **Implication:** cost attribution is now the gateway's correctness surface, and any multi-provider app should treat provider-reported cost as untrusted input.

**4. Consumer backends are fragmenting faster than the runtime can absorb.**
SYCL/Arc (B580 MoE crash, oneDNN non-determinism), Vulkan RDNA3/3.5 (FA ULP drift, scalar register spill), ROCm RDNA4 (cold prefill ~18× slower) — each vendor/GPU-generation combination has distinct breakage. **Watch:** whether llama.cpp's backend-agnostic kernel strategy (Vulkan generated epilogue fusion, CUDA BF16 activation series) can keep pace, or whether runtimes will need per-hardware build variants like Unsloth already ships.

**5. Operational drain and shutdown semantics remain unfixed industry-wide.**
vLLM's SIGTERM-accepts-then-500s (#70844) and SGLang's client-disconnect engine crash (#39216, closed) are symptoms of a shared gap: **no engine has clean rolling-upgrade semantics under Kubernetes + service mesh**. For anyone running inference behind Envoy/Istio, this is the highest-ROI upstream contribution area.

### What agentic/application developers should watch

- **Tool-calling semantics are tightening across the stack** — SGLang PR #54078 (strict rejection of incomplete tool calls) and Ollama #20531/#20533 (`response_format` + `tools` conflict) both break lenient parsers. **Audit your agent loops now**, before upstream merges, and pin parser behavior explicitly.
- **Structured output + tools is currently a broken combination on Ollama** — the grammar constrains the whole response, suppressing tool-call markup. Avoid `format`/`tools` together until #20533 lands.
- **Local Qwen4 on Apple Silicon is not yet production-stable** — MLX PLE load accounting and prefix-cache eviction issues (#20177, #20517) are still in flux. Standardize on `qwen4:35b-a3b-*` only after these close.
- **Streaming agent loops on Bedrock via LiteLLM are still billed full `max_tokens` on disconnect** (#57987). Gate timeouts on `max_tokens` or budget accordingly.
- **Context-length pinning matters on Ollama** (per-request `num_ctx` change triggers full reload, #20438) and on Unsloth Studio (`/v1/models` omits `context_length` on cold start, #23596). Explicit client-side defaults are safer than relying on server negotiation.
- **Security: audit Unsloth Studio's MCP and relay boundaries** if exposed to external providers — issues #23550 (path traversal) and #23612 (scheduled-task allowlist bypass via relay) are directly relevant to tool-executing agents.
- **Batch-invariant RL rollouts have a throughput cost today** — budget accordingly until FlashInfer's batch-invariant kernels are the default, or use them selectively on the verification path only.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-15

## 1. Today's Highlights

No releases landed in the last 24h, but activity is dominated by long-running RFC trackers: batch-invariance (111 comments), ViT full CUDA graph capture (63), and the `GrpcLlm` gateway loopback work (46). On the PR side, the day's notable movements are a widening of SM90/SM120 prefill CUDA graphs to 2048 tokens ([#74473](https://github.com/vllm-project/vllm/pull/74473)), an NCCL buffer-leak fix following InstantTensor weight loading ([#74629](https://github.com/vllm-project/vllm/pull/74629)), and a freshly opened RFC for live engine reconfiguration ([#73184](https://github.com/vllm-project/vllm/issues/73184)).

## 2. Releases & Breaking Changes

None today. No new versions or config/API changes landed in the last 24h.

## 3. New Model & Hardware Support

- **GLM-5.3-Flash — KDA ReplaySSM decode/verify kernel** ([PR #70131](https://github.com/vllm-project/vllm/pull/70131)): reduces FP32 recurrent-state storage during speculative verification (from 6–9 copies per step with 5–8 draft tokens), handles prompt splits that leave a token in a middle chunk.
- **ROCm gfx1250 — Mistral-Large-4-1T-A52B Quark MXFP4** ([PR #68509](https://github.com/vllm-project/vllm/pull/68509)): adds `AITER_TRITON_MXFP4_MXFP4` (W4A4 no longer falls back to emulation on gfx1250) and routes non-FP8 KV to the Triton sparse MLA kernel; BF16 KV cache.
- **ROCm RDNA — hybrid W4A16 MoE prefill GEMM1 WMMA kernel for gfx115x** ([PR #69480](https://github.com/vllm-project/vllm/pull/69480)): ported HIP WMMA kernel reported up to **1.5× faster than the Triton `fused_moe_kernel_gptq_awq`** on the gate/up GEMM (top_k=8).
- **`mm_device_do_normalize` architecture tracker** ([#72871](https://github.com/vllm-project/vllm/issues/72871)): ~40 supported architectures are being validated for the GPU-side image rescale/normalize path, now on by default where supported.

## 4. Performance & Optimization

- **Prefill CUDA graphs widened to 2048 tokens on SM90/SM120** ([PR #74473](https://github.com/vllm-project/vllm/pull/74473)): previously the widest mixed prefill graph was 512 tokens, forcing ~800–1,000 token mixed steps to run eagerly; eager MoE steps are the reported pain point.
- **MRV2 fused log-softmax + rank with split-vocab reduction** ([PR #73374](https://github.com/vllm-project/vllm/pull/73374)): cuts `compute_topk_scores` from three full-vocabulary global-memory passes to one in the worst case.
- **Prefix-cache scheduling fast paths**: skip no-op KV allocate/cache passes for running requests ([PR #63934](https://github.com/vllm-project/vllm/pull/63934)); O(1) epoch-validated memoization of waiting-request prefix hits ([PR #70587](https://github.com/vllm-project/vllm/pull/70587)).
- **FlashInfer batch-invariant kernels tracker** ([#70948](https://github.com/vllm-project/vllm/issues/70948)): `VLLM_BATCH_INVARIANT=1` remains throughput-costly; FlashInfer's `batch_invariant=True` kernels (with Kimi-K3.1 as first e2e example) are the proposed remedy for RL rollout↔trainer logprob bit-exactness.
- **Triton unified-attention launch parameters** ([#59466](https://github.com/vllm-project/vllm/issues/59466)) and offline tuning/JSON config loading ([PR #74390](https://github.com/vllm-project/vllm/pull/74390)): users on Gemma 4 / RTX PRO 6000 (SM120) and Intel GPUs are currently patching kernels for prefill tuning.
- **ROCm GatedDeltaNet prefill autotuning on gfx942** ([PR #62909](https://github.com/vllm-project/vllm/pull/62909)): NVIDIA-tuned configs with `num_stages=3` exceed the 64 KiB LDS limit and never launch; tuning for CDNA3 in flight.
- **AITER MoE dispatch for Qwen3.6 on gfx12** ([PR #52869](https://github.com/vllm-project/vllm/pull/52869), closed): removes the RDNA4 auto-reject when users opt in via `VLLM_ROCM_USE_AITER[_MOE]=1`.

## 5. Stability & Regressions

Ranked by severity:

1. **NVFP4 illegal memory access (Qwen4-35B-A3B) on sm_120** ([#72074](https://github.com/vllm-project/vllm/issues/72074)): decode warmup crash in `qsa_select_paged_decode`, 2× RTX 5060 Ti 16GB, TP2, nightly wheel. No fix PR referenced.
2. **API server keeps accepting requests after SIGTERM, returns 500s until engine teardown** ([#70844](https://github.com/vllm-project/vllm/issues/70844)): vLLM v0.33.0 under Kubernetes + Envoy; affects safe rollout/drain semantics.
3. **FlashInfer autotune wedges forever on SM103 (GB300)** ([#58031](https://github.com/vllm-project/vllm/issues/58031)): root cause partially withdrawn after symbol inspection; the missing autotuner timeout appears to remain the operative issue.
4. **Draft model + standalone Qwen3.5 checkpoint rewritten to `Qwen3_5MTP`, hidden-size mismatch** ([#74403](https://github.com/vllm-project/vllm/issues/74403)): freshly reported yesterday, not yet triaged.
5. **`--kv-offloading-size` allocates 1.92× requested host memory as unreclaimable shmem** ([#53042](https://github.com/vllm-project/vllm/issues/53042)): turns fitting configurations into OOMKills on 4-node GB200 DP=4/TP=4 deployments.
6. **`--enable-shm-tensor-arena` copies large tensors on the engine-step critical path** ([#71938](https://github.com/vllm-project/vllm/issues/71938)): stalls every running request; relevant to `prompt_embeds`.
7. **`EagleMistralLarge3Model` AttributeError on `use_mha`** ([#43298](https://github.com/vllm-project/vllm/issues/43298)): still open since May, 8x H200 TP=8 — likely worth closing or fixing before further V0 cleanup.
8. **NCCL buffers retained post-InstantTensor load, shrinking KV cache** ([PR #74629](https://github.com/vllm-project/vllm/pull/74629), fixes [#72921](https://github.com/vllm-project/vllm/issues/72921)): fix PR open.
9. **ROCm RDNA4 cold long-context prefill ~18× slower than warm** ([#72840](https://github.com/vllm-project/vllm/issues/72840), closed): gfx1201, Qwen3.8-27B GDN hybrid, ~400 tok/s effective — record it as a hardware-pathing caveat even though closed.
10. **SWA scheduler bugs**: prefill livelock on sliding-window KV groups with async loads ([PR #70256](https://github.com/vllm-project/vllm/pull/70256), supersedes #66725) and dropped encoder-cache refs on zero-token running steps ([PR #72409](https://github.com/vllm-project/vllm/pull/72409)).

## 6. What This Means for Application Developers

- **Gateway and router integration is the theme of the quarter.** `GrpcLlm` / `--remote-generation-url` ([#71356](https://github.com/vllm-project/vllm/issues/71356), [PR #74667](https://github.com/vllm-project/vllm/pull/74667)) is converging on a token-in/token-out contract so external routers can render/tokenize once and forward trusted token IDs ([#65502](https://github.com/vllm-project/vllm/issues/65502)). If you operate a gateway in front of vLLM, track this work rather than building prompt re-tokenization yourself; `X-data-parallel-rank` forwarding is being wired in right now.
- **RL post-training on vLLM is becoming a first-class path.** Direct weight reload ([#54477](https://github.com/vllm-project/vllm/issues/54477)), LoRA for RL ([#70525](https://github.com/vllm-project/vllm/issues/70525)), and weight-checker architecture ([#74114](https://github.com/vllm-project/vllm/issues/74114)) all updated today. Framework authors (verl, SkyRL, AReaL, ROLL, TRL, prime-rl) should be re-evaluating their vLLM internal patches against these trackers.
- **If you run high-concurrency mixed prefill+decode on H100/H200/Blackwell, watch [PR #74473](https://github.com/vllm-project/vllm/pull/74473)** — the 512-token prefill graph ceiling is likely costing you on throughput at 800–1,000 token mixed steps.
- **Operational caveats for production today:** `--kv-offloading-size` over-allocates host memory (#53042); SIGTERM drain semantics are broken on v0.33.0 (#70844); and `--enable-shm-tensor-arena` should be treated as experimental until #71938 lands. Before upgrading any deployment that depends on prefix caching with sliding-window/hybrid models, check the scheduler bugfixes in #70256 and #70781.
- **Batch-invariant mode is still a throughput tax for RL.** If bit-exact rollouts matter to you, the FlashInfer kernel route in #70948 is the one to follow; until then budget throughput accordingly.
- **New serving niceties to watch:** `--dump-config` for reproducible `vllm serve` configs ([#70265](https://github.com/vllm-project/vllm/issues/70265)) and live engine reconfiguration / hot reload ([#73184](https://github.com/vllm-project/vllm/issues/73184)) — the latter would eliminate multi-minute restarts after weight or config changes.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-15

## 1. Today's Highlights

No new releases landed in the last 24 hours; activity was dominated by 91 issue updates and 500 PR updates. CI health remains a top concern, with the flaky-test tracker (#42752, 485 comments) continuing to draw the most engagement, while the Q4 MultiHardware roadmap (#49968) and DeepSeek V4.1 optimization tracker (#42170) show steady progress on backend coverage and large-model performance. On the PR side, work is concentrated on determinism for quantized GEMMs, HiCache load-back scheduling, and NPU-specific optimizations.

## 2. Releases & Breaking Changes

No new releases in the last 24h.

One behavioral change worth flagging for tool-calling clients (in review, not yet merged): PR [#54078](https://github.com/sgl-project/sglang/pull/54078) proposes rejecting incomplete tool calls on natural stop and forbidding the Anthropic silent empty-dict fallback. If merged, applications relying on lenient parsing of truncated tool calls may see different `finish_reason` / tool-call semantics.

## 3. New Model & Hardware Support

- **NVIDIA B300 (SM103) / Blackwell FP8 diffusion quantization** — PR [#56869](https://github.com/sgl-project/sglang/pull/56869) adds `--quantization convrot_fp8`, a W8A8 FP8 variant of ConvRot for B300-class GPUs that lack tcgen05 INT8 but do have FP8.
- **Cambricon MLU speculative decoding** — PR [#56749](https://github.com/sgl-project/sglang/pull/56749) extends MLU support to EAGLE, EAGLE3, STANDALONE, and native MTP for MHA and MLA models.
- **AMD MiniMax-M3.1 Quark** — PR [#54126](https://github.com/sgl-project/sglang/pull/54126) enables plain TP8 for the MXFP4 Quark export, fixing a startup crash when TP exceeds the 4 KV heads.
- **NPU DCP for MLA/DSA** — PR [#57933](https://github.com/sgl-project/sglang/pull/57933) replicates Q across the DCP group for dense MLA and DSA decode/verification on Ascend.
- **NPU async EPLB** — PR [#50784](https://github.com/sgl-project/sglang/pull/50784) stages expert migrations asynchronously with HCCL P2P to avoid stalling forward passes.
- **Physical AI / robotics roadmap** — Issue [#53203](https://github.com/sgl-project/sglang/issues/53203) proposes a unified serving + post-training stack for VLA policies and world-action models across `multimodal_gen`, `miles_diffusion`, and `miles`.

## 4. Performance & Optimization

- **HiCache load-back pipelining** — PR [#52221](https://github.com/sgl-project/sglang/pull/52221) enqueues load-back layers on demand so forwards no longer wait on the transfer queue; separate tracker [#53712](https://github.com/sgl-project/sglang/issues/53712) posts a 2026-12-15 update on L1/L2/L3 data movement priorities.
- **DSpark RMSNorm+MXFP8 fusion** — PR [#54707](https://github.com/sgl-project/sglang/pull/54707) fuses normalization and quantization and adds a zero-copy commit-KV projection, removing a BF16 HBM round-trip per stage.
- **EAGLE post-verify graph pool presizing** — PR [#51067](https://github.com/sgl-project/sglang/pull/51067) pre-sizes the post-verify CUDA graph pool for the largest batch to avoid lazy-capture stalls.
- **Ascend KDA prefill** — PR [#58465](https://github.com/sgl-project/sglang/pull/58465) removes per-layer D2H syncs in single-sequence KDA prefill.
- **Diffusion Ulysses pipelining** — PR [#53705](https://github.com/sgl-project/sglang/pull/53705) pipelines the Ulysses exchange over head groups in Magi2 preview.
- **Serving-time JIT stalls (open perf bugs)** — Issue [#56409](https://github.com/sgl-project/sglang/issues/56409) reports ~15s `mhc_pre` compiles under prefill CP/PP for GLM-5.3-Flash; issue [#51628](https://github.com/sgl-project/sglang/issues/51628) (closed) tracked a similar 1.45s Mamba2 `_chunk_scan_fwd_kernel` compile on NemotronH.
- **SM120 MTP recipe gap** — Issue [#57333](https://github.com/sgl-project/sglang/issues/57333) notes Qwen4-35B-A3B cookbook MTP recipes omit `--linear-attn-verify-backend triton`, forfeiting roughly 12% KV pool versus the H200 recipes.
- **AOT prefix caching proposal** — Issue [#53151](https://github.com/sgl-project/sglang/issues/53151) proposes KV-Cartridges in RadixAttention for ahead-of-time pinned prefix caching.
- **GaaD structured decoding** — RFC [#57870](https://github.com/sgl-project/sglang/issues/57870) proposes using XGrammar to draft tokens for structured outputs.

## 5. Stability & Regressions

Ranked by severity:

1. **Engine-wide crash on client disconnect** — Issue [#39216](https://github.com/sgl-project/sglang/issues/39216) (closed): uncaught `asyncio.CancelledError` bypassed `except Exception` and killed the engine on 4×RTX 6000D with DeepSeek-V4.1.
2. **Kimi K3 decode crash under PD + DCP + DSPARK** — Issue [#34920](https://github.com/sgl-project/sglang/issues/34920) (closed): `cumsum(extend_prefix_lens=None)` in `layers/dcp/planner.py`, deterministic on first target-verify batch.
3. **HiCache `buffer_only` + Mooncake L3 scheduler OOM** — Issue [#45989](https://github.com/sgl-project/sglang/issues/45989) (open): scheduler admits chunked prefill it cannot finish, then crashes with zero evictable radix nodes on 8×H200 with GLM-5.3 W4AFP8.
4. **Device memory leak on hybrid Mamba/GDN embedding server** — Issue [#54161](https://github.com/sgl-project/sglang/issues/54161) (open, v0.5.23): memory outside the KV/Mamba pool grows monotonically; only restart reclaims.
5. **Mamba unified-cache eviction bug** — Issue [#33713](https://github.com/sgl-project/sglang/issues/33713) (open): MAMBA component nodes are pruned rather than downgraded on device eviction, breaking host-tier load-back.
6. **Hybrid-cache checkpoint boundary** — Issue [#51901](https://github.com/sgl-project/sglang/issues/51901) (open, `--hybrid-cache-checkpoints-level 2`) and [#57725](https://github.com/sgl-project/sglang/issues/57725) (open): identical repeats can restore 0 tokens across Mamba tracking boundaries; grid-aligned GDN/Mamba checkpoints cap external-storage reuse at 87.5% vs 99.8%.
7. **Silent semantic corruption** — Issue [#37111](https://github.com/sgl-project/sglang/issues/37111) (closed): Qwen3.8-Flash-Next QSA + NEXTN decode graph produced corrupted output on GB10 TP2.
8. **Repetition loops with GLM-5.3 + DFLASH speculative decoding** — Issue [#40843](https://github.com/sgl-project/sglang/issues/40843) (closed).
9. **Determinism gaps** — Issue [#57022](https://github.com/sgl-project/sglang/issues/57022) (open): Qwen4 QSA decode on SM120 still batch-size dependent under `--enable-deterministic-inference` due to FlashInfer trtllm KV split. PR [#57395](https://github.com/sgl-project/sglang/pull/57395) addresses batch-invariance for ModelOpt FP8 (SM100/SM107) and NVFP4 (SM107) dense GEMMs.
10. **`--tool-call-parser auto` failure** — Issue [#48172](https://github.com/sgl-project/sglang/issues/48172) (open): no parser found on Qwen2.5-0.5B, Qwen3 2507, Ling-mini-2.0; tool calls returned as text.
11. **Health endpoint / event-loop blocking** — PR [#55180](https://github.com/sgl-project/sglang/pull/55180) addresses timed-out `/health_generate` probes lingering on the scheduler (fixes #35884); issue [#30770](https://github.com/sgl-project/sglang/issues/30770) (closed) covered synchronous preprocessing delaying health checks.
12. **Stream RID reuse race** — PR [#58464](https://github.com/sgl-project/sglang/pull/58464) fixes stale stream cleanup aborting a reused RID two seconds after `[DONE]` (fixes #58463).
13. **Sampling edge case** — PR [#57113](https://github.com/sgl-project/sglang/pull/57113) keeps argmax in `top_p_renorm_probs_triton` when the row sum falls below `1 - top_p` due to FP rounding (fixes #57112).
14. **CI infrastructure** — Trackers [#42752](https://github.com/sgl-project/sglang/issues/42752) (NVIDIA flaky tests) and [#17050](https://github.com/sgl-project/sglang/issues/17050) remain active; as of 2026-12-15 15:00 UTC, #17050 reports 0 broken, 5 flaky, 925 recently fixed. Issue [#21065](https://github.com/sgl-project/sglang/issues/21065) describes the CI maintenance-mode protocol. AMD PR Test tracker [#45847](https://github.com/sgl-project/sglang/issues/45847) is also live.
15. **Rust API stack follow-ups** — Tracker [#51333](https://github.com/sgl-project/sglang/issues/51333) covers post-merge weight-update safety, parity fixes, and shared API design for the 15-PR stack #49734–#49748.
16. **API key handling** — PR [#50142](https://github.com/sgl-project/sglang/pull/50142) adds `SGLANG_API_KEY` env-var fallback so the key does not leak via `/proc/<pid>/cmdline`.

## 6. What This Means for Application Developers

- **Tool-calling clients should prepare for stricter semantics.** PR [#54078](https://github.com/sgl-project/sglang/pull/54078) will change how incomplete tool calls are surfaced on natural stop. If you rely on lenient parsing of truncated tool calls, plan a compatibility review before the next release.
- **If you run GLM-5.3, Qwen4, or MiniMax-M3.1 in production**, several open issues touch decoding correctness and memory stability: DFLASH repetition loops (#40843), QSA determinism on SM120 (#57022), and the hybrid Mamba/GDN memory leak (#54161). Watch #57022 and PR [#57395](https://github.com/sgl-project/sglang/pull/57395) if you require `--enable-deterministic-inference` on FP8/NVFP4 models.
- **HiCache users with external storage (Mooncake, linker)** should read #45989, #57725, and #53712 — checkpoint-boundary behavior currently limits achievable prefix reuse across GDN/Mamba hybrid models.
- **`--tool-call-parser auto` is not reliable across model families** (#48172); pin an explicit parser in your launch config for Qwen2.5-0.5B, Qwen3 2507, and Ling-mini-2.0.
- **Secure your API key deployment.** Once PR [#50142](https://github.com/sgl-project/sglang/pull/50142) lands, prefer the `SGLANG_API_KEY` env var over `--api-key` to avoid leaks via process command lines.
- **CI flakiness is elevated** (#42752, #17050); if you gate releases on upstream CI status, expect intermittent red on main and check the tracker before filing regressions.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-15

## 1. Today's Highlights

A heavy backend-tuning day: CUDA landed fused BF16 RoPE + F32 cast and a `hc_pre` weight-fusion kernel for DSV4, while Vulkan added an n-first quantized matmul path targeting AMD GCN prompt processing. Meanwhile, a cluster of SYCL/Arc and Vulkan regression reports (determinism, MoE crashes, flash-attention ULP drift) dominate the issue tracker and deserve attention from anyone running Intel or RDNA3 hardware.

## 2. Releases & Breaking Changes

No API or config breaking changes today. Notable landed builds:

- **b13335** — Metal: fix FA `kv_rows` gather for head sizes not multiples of 16 ([PR #34789](https://github.com/ggml-org/llama.cpp/pull/34789))
- **b13334** — spec: drop draft sampler for Markov-context DSpark drafts, drop draw chain for greedy drafts ([PR #34340](https://github.com/ggml-org/llama.cpp/pull/34340))
- **b13333** — SYCL: fix `sigmoid`/`hardsigmoid`/`silu`/`hardswish` in `test-backend-ops` ([PR #34459](https://github.com/ggml-org/llama.cpp/pull/34459))
- **b13332** — CUDA: fuse BF16 RoPE with F32 cast; BF16 input for `rms_norm_mul_rope` ([PR #33356](https://github.com/ggml-org/llama.cpp/pull/33356))
- **b13331** — RPC: single-op `SUPPORTS_OP` command, avoids serializing the full op dependency graph ([PR #34414](https://github.com/ggml-org/llama.cpp/pull/34414))
- **b13327** — OpenCL: don't infer `is_causal` in `ggml_cl_flash_attn_prefill_bin` ([PR #34756](https://github.com/ggml-org/llama.cpp/pull/34756))
- **b13304** — Vulkan: n-first quantized matmul for faster AMD GCN prompt processing ([PR #34197](https://github.com/ggml-org/llama.cpp/pull/34197))
- **b13302** — CUDA: compute `hc_pre` weights inside the kernel ([PR #34207](https://github.com/ggml-org/llama.cpp/pull/34207))
- **b13299** — ggml-hrx: elementwise ops, `CONCAT`, `PAD` ([PR #34243](https://github.com/ggml-org/llama.cpp/pull/34243))
- **b13298** — Qwen3.5/Qwen3.5-MoE: move `inp_out_ids` crop before `wo` in last layer ([PR #34046](https://github.com/ggml-org/llama.cpp/pull/34046))

## 3. New Model & Hardware Support

- **Qwen4-35B-A3B DFlash2** — draft vocabulary export fix ([PR #34791](https://github.com/ggml-org/llama.cpp/pull/34791)) and a full DFlash2 runtime + conversion path stacked on it ([PR #33695](https://github.com/ggml-org/llama.cpp/pull/33695)).
- **Granite Docling V2 (2B / 500M)** — GGUF conversion + `mtmd` multimodal support, including vision connector and document tiling ([PR #33607](https://github.com/ggml-org/llama.cpp/pull/33607)).
- **RWKV-WKV7 on WebGPU** — F32 tensors, head sizes 64/128, keeps the WKV7 scan on GPU instead of CPU fallback ([PR #33281](https://github.com/ggml-org/llama.cpp/pull/33281)).
- **ggml-hrx backend** — new elementwise + `CONCAT`/`PAD` kernels ([PR #34243](https://github.com/ggml-org/llama.cpp/pull/34243)).
- **OpenCL/Adreno 850** — dp4a MoE GEMM optimization work for q4_0/q4_1/q4_K, including f16/bf16 experts ([PR #30181](https://github.com/ggml-org/llama.cpp/pull/30181)).

## 4. Performance & Optimization

- **Vulkan AMD GCN prompt processing** — new n-first quantized matmul mode, tuned quants and larger ubatch support ([PR #34197](https://github.com/ggml-org/llama.cpp/pull/34197)).
- **Vulkan Intel Xe2 flash attention** — uses `xe_fa_prefill` for q8_0/q4_0 KV caches; **1.7–2× faster prompt processing** on Arc Pro B70 ([PR #34246](https://github.com/ggml-org/llama.cpp/pull/34246)).
- **Vulkan IQ1/IQ2 quants** — routed through the integer-dot matmul path instead of LUT decode + fp16 math, targeting DG2 cards ([PR #34096](https://github.com/ggml-org/llama.cpp/pull/34096)).
- **Vulkan generated epilogue fusion** — GLSL splicing for elementwise/rope/store epilogues after anchor shaders ([PR #33412](https://github.com/ggml-org/llama.cpp/pull/33412)).
- **CUDA BF16 activation series** — residual fused into MMVQ/MMVF ([PR #33381](https://github.com/ggml-org/llama.cpp/pull/33381)); opt-in `--act-type bf16` across backends ([PR #33975](https://github.com/ggml-org/llama.cpp/pull/33975)); BF16 RoPE fused with cast ([PR #33356](https://github.com/ggml-org/llama.cpp/pull/33356)).
- **CUDA MUL_MAT_ID tiling** — tiles kept contiguous per expert to improve MMQ/MMF weight cache reuse ([PR #34805](https://github.com/ggml-org/llama.cpp/pull/34805)).
- **CPU (ARM i8mm)** — llamafile SGEMM re-enabled for F32 while keeping quantized types on i8mm vec_dot ([PR #34811](https://github.com/ggml-org/llama.cpp/pull/34811)).
- **Auto type allocation** — degrade-one delta-KL algorithm for `--target-bpw/--target-size` ([PR #33794](https://github.com/ggml-org/llama.cpp/pull/33794)).

## 5. Stability & Regressions

Ranked by severity:

1. **CUDA illegal memory access** with `--spec-type draft-mtp` depth ≥ 2 on Qwen4-35B-A3B (qwen4exp) MTP replay path — open, 16 comments ([#33673](https://github.com/ggml-org/llama.cpp/issues/33673)). *No fix PR yet.*
2. **SYCL MoE crash on Arc B580** — `ggml_sycl_op_mul_mat` crashes on all MoE models since b13039 (XMX Compat layer #32728) ([#34214](https://github.com/ggml-org/llama.cpp/issues/34214)).
3. **Qwen4exp long-context recall regression** — wrong exact recall on 406K-token prompts since b13159; b13146 is fine ([#34698](https://github.com/ggml-org/llama.cpp/issues/34698)). *Bisect window is narrow; likely actionable.*
4. **Vulkan `-sm tensor` stack overflow** — `ggml_backend_meta_get_split_state` unbounded recursion kills `llama-server` mid-generation on 2× CUDA with Qwen4-35B-A3B ([#34355](https://github.com/ggml-org/llama.cpp/issues/34355)).
5. **Vulkan coopmat1 FA ULP drift** — output changes by 1 fp16 ULP when a masked KV cell's V is negative (0 × negative V = −0) on RDNA3/3.5 ([#34760](https://github.com/ggml-org/llama.cpp/issues/34760)).
6. **SYCL oneDNN BF16 GEMM non-determinism** — bit-identical inputs give different outputs; greedy Qwen4-35B-A3B differs between runs, self-KLD 0.008 ([#33941](https://github.com/ggml-org/llama.cpp/issues/33941)). Related: `/v1/completions` logprobs nondeterministic on SYCL iGPU + MoE ([#31206](https://github.com/ggml-org/llama.cpp/issues/31206)).
7. **SYCL BF16 batched MUL_MAT fallback** — one oneDNN GEMM per slice drops Qwen4-35B-A3B Q4_K_M to ~5 t/s on Arc ([#33940](https://github.com/ggml-org/llama.cpp/issues/33940)).
8. **CUDA pinned-host leak** — batch copy leaks pinned host memory on Linux 6.11 when CPU span ≥ 2 GiB ([#34377](https://github.com/ggml-org/llama.cpp/issues/34377)).
9. **Vulkan scalar FA register spill** — head size 256 on AMD Vega iGPU, ~30× slower above 1K KV ([#34519](https://github.com/ggml-org/llama.cpp/issues/34519)).
10. **SYCL PVC multi-tile memory reporting** — each tile reports whole-card memory, oversized loads abort instead of being fit or refused ([#34434](https://github.com/ggml-org/llama.cpp/issues/34434)).
11. **ARM GB10/DGX Spark build** — cmake ARM feature probes fail silently with gcc-13, losing dotprod/i8mm kernels; `GGML_CPU_ARM_ARCH` ignored with `GGML_NATIVE=ON` ([#34700](https://github.com/ggml-org/llama.cpp/issues/34700)).
12. **CUDA busy-poll CPU burn** — 100% of a core due to non-blocking CUDA polling ([#33793](https://github.com/ggml-org/llama.cpp/issues/33793)).
13. **CPU-MoE OOM** — `--cpu-moe` crashes on 32 GB RAM / 64 GB VRAM iGPU config ([#34470](https://github.com/ggml-org/llama.cpp/issues/34470)).
14. **GGUF serialization UB** — `gguf_tensor_info.t.buffer` uninitialized on read; fix PR open ([#34812](https://github.com/ggml-org/llama.cpp/pull/34812), fixes [#34797](https://github.com/ggml-org/llama.cpp/issues/34797)).

## 6. What This Means for Application Developers

- **Intel Arc / SYCL operators should pin builds.** The B580 MoE crash (#34214) and oneDNN BF16 non-determinism (#33941) both affect production serving. If you run SYCL + MoE, hold at a known-good build until these close, or run Vulkan as a control for determinism checks.
- **MTP speculative decoding on CUDA has an open crash.** `--spec-type draft-mtp` at depth ≥ 2 on qwen4exp can hit illegal memory access (#33673). Until fixed, keep draft depth at 1 or disable MTP for that model family.
- **Qwen4 GGUF users on pre-b13077 builds are leaving ~56% decode gains on the table** — the embedded MTP drafter is silently discarded with only a generic warning ([#34117](https://github.com/ggml-org/llama.cpp/issues/34117)). Check your build number if you ship Qwen4.
- **Long-context recall regressions are bisectable.** The b13146 → b13159 window for qwen4exp (#34698) is narrow enough to be resolved quickly; if you serve 100K+ token contexts on CUDA, avoid builds in that range.
- **BF16 activation support is landing across CUDA and Vulkan** (`--act-type bf16`). Expect throughput and memory wins on BF16-native hardware once the series completes; F32 paths are unchanged, so it's safe to opt in incrementally.
- **RPC `SUPPORTS_OP`** reduces per-op serialization overhead — relevant if you're sharding inference across machines via the RPC backend.
- **ARM server operators** (GB10/DGX Spark) should set `GGML_CPU_ARM_ARCH` explicitly and verify dotprod/i8mm kernels are compiled; the cmake probe failure (#34700) silently degrades CPU inference quality of service.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-15

## 1. Today's Highlights

Activity today is dominated by the Qwen 3.8/4 generation rollout: MLX runner issues around PLE (pre-layer embedding) tables, DFlash2 speculative decoding, and flash-next prefix-cache behavior are surfacing fast on Apple Silicon. On the serving side, two long-standing memory-efficiency requests (MoE weight offload to CPU, and KV-cache over-prediction for hybrid/SSM models) remain the highest-engagement open items with no landed fix. A release candidate (`v0.40.23-rc0`) is out, primarily docs and MLX PLE staging work.

## 2. Releases & Breaking Changes

- **v0.40.23-rc0** — docs additions (5 new error entries) and an MLX runner change to stage Qwen4/3.8-Flash "next PLE" rows from host files off the MLX thread. No API surface changes. [#20368](https://github.com/ollama/ollama/pull/20368), [#20343](https://github.com/ollama/ollama/pull/20343)
- **Claude Desktop profile migration (action needed by 2026-12-17)** — `ollama launch` still writes the deprecated `chatTabEnabled` key, which Claude Desktop 18.x stops accepting on Dec 17. Fix PR open: [#20273](https://github.com/ollama/ollama/pull/20273)
- **Docs gap**: `logprobs` / `top_logprobs` accepted but undocumented on `/api/generate` and `/api/chat`; docs PR open [#19710](https://github.com/ollama/ollama/pull/19710)

## 3. New Model & Hardware Support

- **Qwen4 / Qwen3.8-Flash-next on MLX** — PLE table staging reworked to avoid blocking the MLX thread ([#20343](https://github.com/ollama/ollama/pull/20343)); load-check accounting for host-backed PLE tables still causes false rejections on 32 GB Macs ([#20177](https://github.com/ollama/ollama/issues/20177)).
- **DFlash2 speculative decoding on MLX** (`qwen4:35b-a3b-dflash2-nvfp4`) — prefix-cache eviction bug reported ([#20517](https://github.com/ollama/ollama/issues/20517)).
- **Model request**: Terminus 1 (1.7B, custom `spark2_5` hybrid sliding/full attention arch) requested — not yet supported ([#20528](https://github.com/ollama/ollama/issues/20528)).
- **AMD gfx1151 (Ryzen AI MAX+ 395 / Radeon 8060S)** — users reporting silent CPU fallback despite ROCm 7.1 installed ([#20481](https://github.com/ollama/ollama/issues/20481)).
- **Vulkan on RDNA1** — RX 5700 XT prompt processing ~13x slower than upstream llama.cpp Vulkan; closed but unresolved ([#19747](https://github.com/ollama/ollama/issues/19747)).

## 4. Performance & Optimization

- **Unified KV cache for parallel slots** — PR open to enable llama-server's unified KV cache, targeting sharp decode-throughput drops with `OLLAMA_NUM_PARALLEL > 1` when sequences occupy gapped slots ([#20409](https://github.com/ollama/ollama/pull/20409)).
- **Runner reuse on smaller `num_ctx`** — `needsReload()` uses `reflect.DeepEqual`, forcing a full reload when an incoming request's context is subsumed by the loaded runner. Fix PR proposes reuse, avoiding multi-second reload penalties ([#20438](https://github.com/ollama/ollama/pull/20438)).
- **MoE offload to CPU** — llama.cpp upstream (`ggml-org/llama.cpp#15077`) now supports MoE layers in host RAM; Ollama feature request proposes `OLLAMA_MOE_OFFLOAD=FULL|PARTIAL|NONE` to cut VRAM for 16B/35B MoE models on 8–12 GB GPUs ([#11772](https://github.com/ollama/ollama/issues/11772), [#17557](https://github.com/ollama/ollama/issues/17557)).
- **In-process heap trimming** — proposed rate-limited `POST /api/rejuvenate` to reclaim retained Go heap / glibc arenas without full model reload ([#20502](https://github.com/ollama/ollama/pull/20502)).
- **MLX flash-next paged-out but un-evicted prefix snapshots** — ~0.6 GiB growth per distinct prompt at `num_ctx 65536`, no tools ([#19891](https://github.com/ollama/ollama/issues/19891)).

## 5. Stability & Regressions

**High severity**
- **VRAM over-count for hybrid/SSM models** (`PredictServerVRAM`, 4–8x KV over-prediction, ignores `OLLAMA_KV_CACHE_TYPE`), evicting runners held with `keep_alive=-1` — no fix PR ([#19463](https://github.com/ollama/ollama/issues/19463)).
- **`response_format` + `tools` conflict** — structured output grammar constrains the whole response, suppressing tool-call markup and forcing a final answer instead of a tool call. Fix PR open adding a `ToolCall` escape hatch after thinking ([#20531](https://github.com/ollama/ollama/issues/20531), [#20533](https://github.com/ollama/ollama/pull/20533)).

**Medium severity**
- **Responses API `custom` tools mis-typed** — returns `function_call` with JSON-encoded args instead of `custom_tool_call` with plain-text input; breaks strict clients. Fix PR open ([#20522](https://github.com/ollama/ollama/issues/20522), [#20524](https://github.com/ollama/ollama/pull/20524)).
- **Model load hang** — user reports model stuck "Loading" indefinitely on 0.40.22 ([#20469](https://github.com/ollama/ollama/issues/20469)).
- **`apply-template` broken pipe after long streamed reply** — intermittent 500 on next request; retry PR open ([#20480](https://github.com/ollama/ollama/pull/20480), [#19293](https://github.com/ollama/ollama/issues/19293)).
- **Duplicate GGUF tensor names** — currently pass metadata parse and fail late at `Open()`; PR rejects at parse time ([#19571](https://github.com/ollama/ollama/pull/19571)).

**Lower severity**
- `qwen3.8` `think:"high"`/`"max"` silently run `medium`; `xhigh` reachable only via undocumented string ([#18632](https://github.com/ollama/ollama/issues/18632)).
- OpenAI streaming `include_usage` reports zero/inflated throughput for sub-millisecond evaluations ([#20509](https://github.com/ollama/ollama/issues/20509)).
- Objective-C/C++ upload rejection in app; fix PR open ([#20535](https://github.com/ollama/ollama/issues/20535), [#20536](https://github.com/ollama/ollama/pull/20536)).
- OpenCode V1 vs V2 session DB launch failure; fix PR open ([#20538](https://github.com/ollama/ollama/issues/20538), [#20537](https://github.com/ollama/ollama/pull/20537)).

## 6. What This Means for Application Developers

- **If you combine structured outputs with tools, you are currently in a broken path.** Until [#20533](https://github.com/ollama/ollama/pull/20533) lands, avoid passing `format`/`response_format` alongside `tools` — the grammar will swallow tool-call syntax and force a JSON final answer. This directly affects agent loops that want typed tool arguments.
- **Multi-slot parallelism is a footgun right now.** With `OLLAMA_NUM_PARALLEL > 1`, expect throughput collapse under non-adjacent slot usage until the unified KV cache PR ([#20409](https://github.com/ollama/ollama/pull/20409)) merges.
- **Context-length tuning is expensive.** Setting per-request `num_ctx` below the loaded runner's value triggers a full reload today; if you vary context per request, either pin a per-model default or wait for [#20438](https://github.com/ollama/ollama/pull/20438).
- **Long-lived servers with `keep_alive=-1` are at risk of unexpected eviction** on hybrid models due to KV over-prediction ([#19463](https://github.com/ollama/ollama/issues/19463)). Monitor runner churn or reduce `keep_alive` until fixed.
- **8–12 GB GPU users: hold off on larger MoE.** The capability to offload experts to host RAM exists upstream but is not yet exposed by Ollama; local MoE on small GPUs remains impractical until [#11772](https://github.com/ollama/ollama/issues/11772) is addressed.
- **Apple Silicon Qwen4 users** should track the MLX PLE issues ([#20177](https://github.com/ollama/ollama/issues/20177), [#20177](https://github.com/ollama/ollama/issues/20177), [#20517](https://github.com/ollama/ollama/issues/20517)) before standardizing on `qwen4:35b-a3b-*` in production; load accounting and prefix-cache behavior are still in flux.
- **Claude Desktop integration consumers** must ensure the CLI is updated before Dec 17 or the managed profile will break.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-15

## 1. Today's Highlights

Two patch releases shipped (v1.113.5, v1.112.7) with cosign-verified container images, indicating continued supply-chain hardening rather than feature work. The issue tracker remains dominated by **cost/spend-tracking correctness bugs** — several P1-class overbilling and underbilling paths (provider-reported cost trust, detached streaming, batch double-billing) are under active fix. A cluster of router/session-admission fixes is landing today, tightening concurrency, fallback, and access-group semantics.

## 2. Releases & Breaking Changes

- **v1.113.5** — [release](https://github.com/BerriAI/litellm/releases) (cosign-verifiable via `ghcr.io/berriai/litellm:v1.113.5`)
- **v1.112.7** — [release](https://github.com/BerriAI/litellm/releases)

No explicit breaking-change notes in the release bodies. However, note two **behavior-restoring fixes** that operators on 1.1xx should track:
- `__no_fallback__` opt-out was silently ignored in `context_window_fallbacks` / `content_policy_fallbacks` — being restored in [#58774](https://github.com/BerriAI/litellm/pull/58774).
- MCP top-level `require_approval` was being dropped — fix in [#58466](https://github.com/BerriAI/litellm/pull/58466).

## 3. New Model & Hardware Support

- **Ollama native image inputs** — PR [#53083](https://github.com/BerriAI/litellm/pull/53083) enables Ollama decision requests to accept native image formats.
- **Gemini/Vertex Realtime audio** — PR [#40617](https://github.com/BerriAI/litellm/pull/40617) honors per-chunk declared PCM input sample rates (previously hardcoded to 24 kHz), defaulting undeclared input to 16 kHz.
- **Volcengine chat** — PR [#58789](https://github.com/BerriAI/litellm/pull/58789) now reads `ARK_API_KEY`, matching other Volcengine routes.
- **OpenRouter / Voyage auth** — PR [#58786](https://github.com/BerriAI/litellm/pull/58786) accepts `OR_API_KEY`, `VOYAGE_AI_API_KEY`, `VOYAGE_AI_TOKEN`.
- No new GPU backend, quantization format, or accelerator support landed today.

## 4. Performance & Optimization

- **Router max_parallel_requests slot expiry** — PR [#53086](https://github.com/BerriAI/litellm/pull/53086) fixes a 600-second slot-counter expiry that allowed a second full concurrency cap alongside the first in-flight batch. Directly relevant to sustained-throughput deployments.
- **Internal user concurrency unification** — PR [#56886](https://github.com/BerriAI/litellm/pull/56886) enforces a single concurrency limit across a user's virtual keys and JWTs (previously each key counted separately). Expect this to *reduce* effective per-user throughput by design.
- **Componentized startup pool settings** — issue [#33021](https://github.com/BerriAI/litellm/issues/33021) still open: YAML pool timeout and UI-backend pool limits are ignored on some entrypoints.

No kernel, batching, or quantization throughput work in this window.

## 5. Stability & Regressions (by severity)

**Critical — billing correctness:**
- **1,000,000× cost overbilling** when provider-reported `usage.cost` is trusted as USD without validation — [issue #48398](https://github.com/BerriAI/litellm/issues/48398) (P1, open).
- **Unmanaged batch double-billing** on every retrieve after the cost poller bills — fix PR [#56841](https://github.com/BerriAI/litellm/pull/56841).
- **Bedrock detached streaming keeps generating** after client disconnect, billing to `max_tokens`; `ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS=0` ineffective — [issue #57987](https://github.com/BerriAI/litellm/issues/57987).
- **Bedrock non-streaming disconnect** underreports spend — [issue #13245](https://github.com/BerriAI/litellm/issues/13245).
- **Response cost header** reports standard price instead of priority-tier price — fix PR [#58079](https://github.com/BerriAI/litellm/pull/58079).

**High — admission / budget bypass:**
- **`max_budget_per_session` bypass** under concurrent requests — [issue #34732](https://github.com/BerriAI/litellm/issues/34732).
- **Multi-window budget reset** leaves stale cached spend if cache update fails post-commit — [issue #36941](https://github.com/BerriAI/litellm/issues/36941).
- **Tag spend counters** not reseeded from durable DB — [issue #35538](https://github.com/BerriAI/litellm/issues/35538).

**Medium — functional regressions:**
- **JSON-defined OpenAI-like providers lose tools** when model not in catalog (regression from 1.81 → 1.106) — [issue #48145](https://github.com/BerriAI/litellm/issues/48145).
- **Presidio PII unmasking broken** for `tool_calls[].function.arguments` [#31950](https://github.com/BerriAI/litellm/issues/31950) and across multi-message numbering [#31959](https://github.com/BerriAI/litellm/issues/31959).
- **Ollama `/v1/responses`** crashes with `TypeError: unhashable type: 'dict'` on reasoning `summary` — [#37452](https://github.com/BerriAI/litellm/issues/37452), breaks Codex CLI.

**Fixed today (closed):** [#28706](https://github.com/BerriAI/litellm/issues/28706) whitespace system messages to Anthropic, [#30079](https://github.com/BerriAI/litellm/issues/30079) `/metrics` 307 redirect, [#39796](https://github.com/BerriAI/litellm/issues/39796) streaming re-chunker dropping tool_call IDs.

## 6. What This Means for Application Developers

- **Audit your spend data if you route through OpenAI-compatible providers that return `usage.cost`** — [#48398](https://github.com/BerriAI/litellm/issues/48398) can inflate bills by six orders of magnitude until validated. Until patched, consider overriding pricing in config rather than trusting provider-reported cost.
- **Streaming clients that disconnect mid-response on Bedrock are still billed full `max_tokens`** — relevant for agent loops with timeouts. Budget accordingly or gate on `max_tokens`.
- **Concurrency semantics are shifting.** If you relied on per-key parallelism limits, [#56886](https://github.com/BerriAI/litellm/pull/56886) collapses them into a per-user limit. Re-tune before upgrading.
- **Tool-calling through non-catalog providers is unreliable** on 1.106+ ([#48145](https://github.com/BerriAI/litellm/issues/48145)). Workaround: register the model as `openai` with an explicit endpoint.
- **MCP tool approval and fallback opt-outs were silently dropped** — if you're on 1.1xx and your agent auto-executed tools it shouldn't have, or fell back when it shouldn't have, upgrade past [#58466](https://github.com/BerriAI/litellm/pull/58466) / [#58774](https://github.com/BerriAI/litellm/pull/58774).
- **Codex CLI against Ollama-backed proxies is broken** on `/v1/responses` ([#37452](https://github.com/BerriAI/litellm/issues/37452)) — no fix PR yet; pin to a working version or use `/v1/chat/completions`.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-15

## 1. Today's Highlights

Unsloth shipped **v0.1.935-beta**, adding fast inference for **DeepSeek-V4.1-Flash-1214** with automatic MoE + engram offloading, plus a redesigned composer menu, Assistants, and multi-model support. The issue tracker is dominated by a **broad llama.cpp runtime regression** affecting decode throughput across multiple GPUs (RX 6800 XT, RTX 3060, dual NVIDIA), with several reports of 2–3x speed drops after recent updates. Maintainer `danielhanchen` landed a cluster of PRs touching pipeline parallelism, 8-bit embedding state, DPO/KTO resume logic, and multi-LoRA FP8 handling.

## 2. Releases & Breaking Changes

- **v0.1.935-beta** — DeepSeek-V4.1-Flash-1214 support (fast inference with automatic MoE + engram offloading); redesigned composer `+` menu with search, custom ordering, and in-chat image generation; new **Assistants** and multi-model features. ([release notes](https://unsloth.ai/docs/models/deepseek-v4.1-flash))
- **Runtime behavior change (#22817, CLOSED):** The conversation recall block now anchors to the newest user message, which invalidates the prompt-prefix cache on Connections for every new message. Expect latency regressions in long multi-turn sessions unless caching is reworked. ([#22817](https://github.com/unslothai/unsloth/issues/22817))
- **Config/API note (#23596, OPEN):** Studio's `/v1/models` omits `context_length` for unloaded models, causing OpenAI-compatible clients to mis-size context windows on cold starts. ([#23596](https://github.com/unslothai/unsloth/issues/23596))

## 3. New Model & Hardware Support

- **DeepSeek-V4.1-Flash-1214** — new first-class inference support in Unsloth, with MoE + engram offloading. ([v0.1.935-beta](https://unsloth.ai/docs/models/deepseek-v4.1-flash))
- **MLX `qwen4_moe` architecture (#21543, CLOSED):** Requested support for `unsloth/Qwen4-35B-A3B-MLX-4bit`; bundled MLX runtime previously failed to load `qwen4_moe`. ([#21543](https://github.com/unslothai/unsloth/issues/21543))
- **oMLX and Splash engines on macOS (#21528, OPEN, 👍8):** Feature request to add native support for open-source MLX-based inference servers on Apple Silicon. High community interest. ([#21528](https://github.com/unslothai/unsloth/issues/21528))
- **ROCm on Linux without system tooling (#23486, OPEN):** PR to let Studio/Desktop discover AMD GPUs via bundled HIP runtime when `rocminfo`/`amd-smi` are absent. ([#23486](https://github.com/unslothai/unsloth/pull/23486))

## 4. Performance & Optimization

- **Regression: Qwen4-35B-A3B decode speed** dropped from **49 t/s → 18–20 t/s** on RX 6800 XT (IQ3_XXS) after the bundled llama.cpp update in v0.1.933-beta. ([#22854](https://github.com/unslothai/unsloth/issues/22854))
- **Regression: RTX 3060** reported **70 t/s → 20 t/s** after the 11/12 update. ([#22937](https://github.com/unslothai/unsloth/issues/22937))
- **Regression: dual NVIDIA / CUDA 13.3** slow decode in llama.cpp fork b13171. Fix PR open. ([#23585](https://github.com/unslothai/unsloth/issues/23585), [fix PR #23684](https://github.com/unslothai/unsloth/pull/23684))
- **ROCm bf16 gating (#19342, OPEN):** Judge bf16 support based on the *GPU in use*, not a vote over all visible devices — prevents an iGPU from disabling bf16 for a discrete RDNA4 card. ([#19342](https://github.com/unslothai/unsloth/pull/19342))
- **Multi-LoRA FP8 base weights (#23668, CLOSED):** `MultiLoraLinear` now applies FP8 `weight_scale_inv`/`weight_scale`, fixing incorrect base-weight reads. ([#23668](https://github.com/unslothai/unsloth/pull/23668))
- **FLUX.3 Klein concurrent pairing (#23683, OPEN):** Pairs single-image requests across two GPUs, one image per card at batch 1, to boost throughput on distilled two-card loads. ([#23683](https://github.com/unslothai/unsloth/pull/23683))

## 5. Stability & Regressions (ranked by severity)

1. **Severe speed regressions (High)** across RX 6800 XT, RTX 3060, dual NVIDIA after recent llama.cpp updates — multiple open issues; fix PR exists for [#23585](https://github.com/unslothai/unsloth/issues/23585). ([#22854](https://github.com/unslothai/unsloth/issues/22854), [#22937](https://github.com/unslothai/unsloth/issues/22937))
2. **Illegal instruction crash (#23685, OPEN)** — `qwen4exp LIGHTNING_INDEXER` aborts on sm_86 (Windows, CUDA 12/13, b13146). New today. ([#23685](https://github.com/unslothai/unsloth/issues/23685))
3. **Garbled output from token 1 (#23140, OPEN)** — Qwen4-35B-A3B produces corrupted text from the first token on Vulkan and ROCm/HIP, both UD-IQ4_XS and UD-Q3_K_XL. ([#23140](https://github.com/unslothai/unsloth/issues/23140))
4. **Mid-generation 0xC0000005 crash (#22180, CLOSED)** — Studio 2026.12.4 injected `--spec-draft-type-k q8_0` on Strix Halo (gfx1151) Vulkan. ([#22180](https://github.com/unslothai/unsloth/issues/22180))
5. **GPU detected but unusable (#21945, CLOSED)** — Windows/CUDA: llama.cpp b13029-mix falls back to CPU; b12966-mix works. ([#21945](https://github.com/unslothai/unsloth/issues/21945))
6. **ROCm context auto-sizing bug (#23525, CLOSED)** — Failed GPU memory probe made Auto size context to host RAM (1M → 8K on 2x R9700). ([#23525](https://github.com/unslothai/unsloth/issues/23525))
7. **NVFP4 weight-scale load error (#20277, OPEN)** — Missing `blk.0.attn_qkv.scale` after v0.1.925-beta upgrade; suggests re-conversion. ([#20277](https://github.com/unslothai/unsloth/issues/20277))
8. **Stale `_cancel_event` (#22228, CLOSED)** — Engram load fails with 409 "Model load cancelled" after unload. ([#22228](https://github.com/unslothai/unsloth/issues/22228))
9. **Tokenizer correctness (#23616, OPEN)** — `check_tokenizer` miscounts multi-role special tokens, silently corrupting unrepairable tokenizers. ([#23616](https://github.com/unslothai/unsloth/issues/23616))
10. **Studio relay bypass (#23612, OPEN)** — Remote Unsloth Studio bypasses scheduled-task skill allowlists (`_scheduled_skill_names`) and unattended execution. Security-relevant. ([#23612](https://github.com/unslothai/unsloth/issues/23612))
11. **MCP path traversal (#23550, OPEN)** — Unvalidated `gallery_id` allows `..` traversal within allowlisted route prefixes; PR open to validate and reject dot segments. ([#23550](https://github.com/unslothai/unsloth/pull/23550))
12. **RAG ingestion rollback (#23625, OPEN)** — Failed `add_chunks` left open DB transaction unrolled-back. ([#23625](https://github.com/unslothai/unsloth/pull/23625))
13. **Training/inference template mismatch (#23522, CLOSED)** — Mistral v0.3 ChatML notebook trains with `<s>` but inference via `apply_chat_template` does not. ([#23522](https://github.com/unslothai/unsloth/issues/23522))
14. **Linux WebKit crash (#23656, OPEN)** — Built-in browser hangs as `WebKitNetworkProcess` crashes in bundled `libsoup`. ([#23656](https://github.com/unslothai/unsloth/issues/23656))
15. **Python cwd warning (#23646, OPEN)** — Web UI prints "Failed to set cwd to temp dir" on Win 11. ([#23646](https://github.com/unslothai/unsloth/issues/23646))

Distributed-training fixes landed today: pipeline parallel now refuses non-NLL loss types for every `SFTConfig` subclass ([#23688](https://github.com/unslothai/unsloth/pull/23688)) and accepts Unsloth's non-reentrant checkpoint wrapper ([#23679](https://github.com/unslothai/unsloth/pull/23679)); DPO/KTO resume restores the trainable policy adapter and RL reference score-cache keys are corrected ([#23687](https://github.com/unslothai/unsloth/pull/23687)); 8-bit embedding state keeps the second-moment floor in bf16 stochastic rounding and FSDP2 shards ([#23686](https://github.com/unslothai/unsloth/pull/23686)); QAT full-finetune save unties quantized tied embeddings ([#23682](https://github.com/unslothai/unsloth/pull/23682)).

## 6. What This Means for Application Developers

- **Pin your inference runtime.** The llama.cpp updates bundled into recent Unsloth Desktop builds are causing widespread, reproducible decode-speed regressions. If you're on RX 6800 XT, RTX 3060, or dual-NVIDIA setups, hold off on updating or pin to a known-good build (e.g., b12966-mix on Windows/CUDA) until [#23585](https://github.com/unslothai/unsloth/issues/23585) and [#22854](https://github.com/unslothai/unsloth/issues/22854) are resolved.
- **Watch `/v1/models` context_length on cold start.** OpenAI-compatible clients may under-size context windows for unloaded models ([#23596](https://github.com/unslothai/unsloth/issues/23596)); explicitly set context length client-side until fixed.
- **Prompt-prefix caching changed.** The recall-block anchoring change ([#22817](https://github.com/unslothai/unsloth/issues/22817)) invalidates KV cache per turn on Connections — expect higher latency in long agent conversations; consider restructuring recall blocks if caching matters.
- **Security: audit scheduled-task and MCP integrations.** The remote-relay allowlist bypass ([#23612](https://github.com/unslothai/unsloth/issues/23612)) and MCP `gallery_id` traversal ([#23550](https://github.com/unslothai/unsloth/pull/23550)) are directly relevant if you expose Unsloth Studio to external providers or MCP tools. Apply the open PRs promptly.
- **DeepSeek-V4.1-Flash is now a first-class inference target**, with MoE + engram offloading handled automatically — worth evaluating for large-context agent workloads where VRAM is the constraint.
- **ROCm users:** bf16 gating and context auto-sizing are being reworked ([#19342](https://github.com/unslothai/unsloth/pull/19342), [#23525](https://github.com/unslothai/unsloth/issues/23525)); if you run mixed iGPU + dGPU, set bf16 explicitly rather than relying on auto-detection.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*