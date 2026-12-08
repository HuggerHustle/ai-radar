# AI Infrastructure Digest 2026-12-08

> Generated: 2026-12-08 07:03 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# AI Infrastructure Ecosystem — Cross-Project Comparison Report
**Digest date: 2026-12-08**

---

## 1. Ecosystem Overview

Today's activity shows the AI infrastructure stack in a **consolidation-and-hardening phase**: all six projects are between releases or shipping patch-level updates, with no major version launches. The dominant theme is **correctness debt surfacing across the stack** — silent wrong output (vLLM hybrid Mamba/GDN offload, SGLang fp4 KV recall, llama.cpp MCP argument leakage, Unsloth Qwen4 garbage output) alongside KV-cache lifecycle reworks (vLLM offload pinning, SGLang HiCache metrics, Ollama prefix-cache regressions, llama.cpp MoE pinning). Simultaneously, **new model architectures are arriving faster than validation tooling** (Qwen3.8/4 family, Nemotron 3.5, DeepSeek V4.1, GLM-5.2, Command-R untied heads), forcing each project to triage feature velocity against regression risk. Hardware support continues to broaden — AMD gfx950/gfx1201, Apple MLX, Intel Arc, Ascend NPU, Qualcomm Hexagon — but the maturity gap between NVIDIA and non-NVIDIA paths remains visible in the regression lists.

---

## 2. Activity Comparison

| Project | Layer | Issues (updated/24h) | PRs (updated/24h) | Release Status | Release Cadence |
|---|---|---|---|---|---|
| **vLLM** | Serving engine | 181 | 500 | None in 24h | Continuous; no tag today |
| **SGLang** | Serving engine | High (2 mega-trackers: #26340 @423 comments, #42752 @340) | Moderate (Rust API stack, NPU/AMD kernels) | None in 24h; **1.0 stability release in planning** (#50045) | Continuous; major hardening pending |
| **llama.cpp** | Local runtime | Moderate | Moderate-high | **3 build tags: b13068, b13065, b13059** | Daily/near-daily builds |
| **Ollama** | Local runtime | Moderate | High (MLX-focused) | None in 24h | Weekly-ish; MLX track very active |
| **LiteLLM** | Gateway | High (security cluster) | High (provider-compat wave) | **v1.112.3 (latest) + v1.108.27 (LTS)** | Frequent; LTS line maintained |
| **Unsloth** | Fine-tuning | High (Qwen4 regression cluster) | High (training + Studio fixes) | **v0.1.930-beta** | Beta cadence, ~weekly |

**Read:** vLLM and SGLang carry the highest raw PR/issue volume (serving-engine complexity). LiteLLM and Unsloth shipped actual releases today; llama.cpp shipped builds; the two big serving engines are in pre-release stabilization. LiteLLM is the only project with a formal **LTS** line — a maturity signal for enterprise gateway adoption.

---

## 3. Model Support Race

| Model / Arch | vLLM | SGLang | llama.cpp | Ollama | Unsloth | LiteLLM |
|---|---|---|---|---|---|---|
| **Qwen3.8 / Qwen4 family** | ✅ Qwen3.8-Flash-Next (buggy nondeterminism) | ✅ Qwen3.8-Flash-Next perf tracker (#55419) | ⚠️ Qwen3.8-27B Vulkan crash (#27560) | ✅ qwen3.8-flash-next MLX; Qwen4 KV bug | ✅ **Qwen4 GGUF training (flagship)** | — (proxy pass-through) |
| **Nemotron 3.x** | ✅ Nemotron 3.5 Lightning (#65027) | ✅ Nemotron 3 Nano FP8 (MoE perf issue) | — | — | — | — |
| **DeepSeek V4.x** | ✅ V3 MoE (port bug #28498) | ✅ V4 HiCache metrics bug | — | ✅ **V4.1 Flash MLX (PR #19667)** | — | — |
| **GLM-5.2** | — | ✅ Ascend arch35 FP8 sparse KV | — | — | — | — |
| **Command-R / Cohere2** | — | — | ✅ **untied lm_head (b13065)** | — | — | — |
| **Granite Docling V2** | — | — | ✅ **mtmd multimodal (#33607)** | — | — | — |
| **SenseNova Loop** | — | — | ✅ **new arch (#32588)** | — | — | — |
| **Mamba/GDN hybrids** | ⚠️ Offload silent-wrong-output | ⚠️ logprob drift (#41351) | — | — | — | — |
| **Provider breadth** | — | — | — | — | — | ✅ **NEAR AI, Bee, ElevenLabs, Soniox WS** |

**Who's ahead:**
- **vLLM** leads on *breadth of first-class model registration* (Nemotron 3.5, Kanana-2, structured decision endpoints), but its headline model (Qwen3.8-Flash-Next) has an open correctness blocker.
- **llama.cpp** leads on *novel architecture ingestion* (SenseNova Loop, Granite Docling V2, Command-R untied heads) — the de facto first port for new GGUF archs.
- **Ollama** leads on *MLX-native frontier models* (DeepSeek V4.1 Flash, batched decode, shared tensor mapping with Qwen3.8-Flash-Next).
- **Unsloth** uniquely owns *end-to-end Qwen4 fine-tune → GGUF deploy*.
- **SGLang** is the only project shipping *Ascend NPU* frontier-model support (GLM-5.2 FP8 sparse KV).
- **LiteLLM** competes on *provider/model surface*, not architectures — its race is API-compat breadth.

---

## 4. Performance Frontier

Optimization effort is concentrated in **five distinct battlefields**, each with a clear leader:

| Battlefield | Hot work today | Leader |
|---|---|---|
| **KV cache lifecycle** | vLLM offload pinning + read-only lookup (#66782); llama.cpp MoE in-graph lookup (#33963) + pinned-expert fix (b13068); SGLang FP8-K/FP4-V recipe (#54780) | **vLLM** (most structural rework) |
| **Batching & scheduling** | SGLang **expert-aware decode batching RFC** (#55997) — the day's most novel scheduling idea; vLLM PEEK cluster-aware admission (#72311) mirrored from SGLang | **SGLang** (paged-experts) |
| **Quantization kernels** | llama.cpp **SYCL XMX +19% decode / +32% prefill**; RDNA4 MXFP4 WMMA (vLLM #66130); Unsloth QAT NVFP4 one-pass fake quant (#22176) | **llama.cpp** (cross-vendor breadth) + **Unsloth** (training-side) |
| **Distributed / PD** | SGLang PD disaggregation (Q4 roadmap #43699); vLLM MoE port conflicts on DeepSeek-V3 | **SGLang** (PD is a core track) |
| **Kernel-level** | vLLM split-KV width-9 Triton, FP8 decode on H20; SGLang AMD MTP verify −2.2 ms/step; llama.cpp Vulkan FA split-K rewrite | **Shared** — no single winner; fragmentation by vendor IS the story |

**Notable single wins:** SGLang's AMD MTP verify saves ~2.2 ms/decode on MI355X; llama.cpp SYCL XMX delivers double-digit prefill gains; Unsloth's packed W4A8/W6A8 path skips redundant decode layers. **The meta-trend:** optimization is now *vendor-differentiated* — the same model runs at materially different speeds per backend, and the "one true kernel" era is over.

---

## 5. Layer Positioning

| Layer | Project | Core Competency | Strategic Moat |
|---|---|---|---|
| **Serving engine (server)** | **vLLM** | Highest model breadth + KV-offload sophistication; Rust frontend maturing | PyTorch-native, broadest model zoo, cluster-aware scheduling |
| **Serving engine (server)** | **SGLang** | PD disaggregation, paged-experts, structured grammar, NPU support | RadixAttention, 1.0 stability rigor, cross-vendor kernel diversity |
| **Local runtime** | **llama.cpp** | Novel arch ingestion + cross-backend portability (CUDA/Metal/Vulkan/SYCL/Hexagon) | AGPL-free GGUF ecosystem; the reference implementation |
| **Local runtime (consumer)** | **Ollama** | Zero-friction UX + MLX-native frontier models; GGUF import | Developer mindshare; Apple Silicon performance |
| **LLM gateway** | **LiteLLM** | 100+ provider abstraction, budgets, virtual keys, MCP toolset | OpenAI-compat surface + enterprise governance (LTS) |
| **Fine-tuning** | **Unsloth** | Memory-efficient LoRA/QLoRA + GGUF export; Studio UX | 2× speed / 70% memory claims; train-to-deploy pipeline |

**Key distinction:** vLLM and SGLang are *peers competing for datacenter serving*, differentiated by scheduling sophistication (SGLang) vs. model breadth (vLLM). llama.cpp and Ollama are *peers competing for local runtime*, differentiated by portability (llama.cpp) vs. UX/Apple (Ollama). LiteLLM sits *above* all serving engines as a control-plane router. Unsloth sits *before* the deployment pipeline — but its Qwen4→GGUF path now makes it a direct llama.cpp ecosystem input.

---

## 6. Trend Signals

**1. Correctness is the new battleground — silent failures are the top risk class.**
Every project has at least one open silent-corruption bug: vLLM Mamba/GDN offload (wrong output, no logging), SGLang fp4 KV recall loss (10/32 vs 32/32), SGLang missing-checkpoint-tensor load, llama.cpp MCP `conversation_id` leakage, LiteLLM budget bypass (#26672, open since v1.82.x), Unsloth Qwen4 `--moe-cache-mib auto` garbage. **Implication:** applications must add *response validation layers* — don't trust the engine's silence.

**2. The KV cache is the hottest subsystem in the entire stack.**
Four of six projects are actively reworking KV cache handling (vLLM offload pinning, SGLang FP8-K/FP4-V + HiCache metrics, llama.cpp MoE pinning, Ollama prefix-cache regression). This reflects the migration to *long-context agentic workloads* where KV cache is the dominant memory and latency cost.

**3. AMD and Apple are now first-class citizens — but with sharp edges.**
vLLM (gfx950/MI355X, RDNA4 MXFP4), SGLang (gfx1250 MLA), llama.cpp (Vulkan/Adreno), Ollama (MLX), Unsloth (ROCm kernels) all shipped non-NVIDIA work today. But every AMD path carries an open regression (RDNA4 hangs, gfx1201 crashes, RDNA4 Qwen4 hangs). **NVIDIA remains the only "boring" safe target.**

**4. Quantization is going to training, not just inference.**
Unsloth's QAT NVFP4 fake-quant kernels (training-time) and packed W4A8/W6A8 load paths signal that **quantization-aware training is becoming mainstream**, compressing the gap between fine-tuning and deployment precision.

**5. Stability releases are being formalized.**
SGLang 1.0 will turn silent config changes into hard errors (#50045); LiteLLM maintains an LTS line; llama.cpp ships narrow, well-scoped build tags. **The ecosystem is growing up** — enterprises now get versioning contracts.

**6. Provider abstraction is racing ahead of model serving in enterprise demand.**
LiteLLM added NEAR AI, Bee, ElevenLabs, Soniox realtime WS, and per-deployment Copilot accounts in one day. The gateway layer's job is increasingly *provider arbitrage and governance*, not inference.

### What Agent/Application Developers Should Watch

| Priority | Action |
|---|---|
| 🔴 **Immediate** | **Do not use** vLLM hybrid Mamba/GDN + offloading until #72696 lands (silent wrong output). **Avoid** fp4_mx_block16 KV for long-context recall on SGLang. **Pin** Unsloth to llama.cpp `b13019-mix` until #22062 fixes. |
| 🔴 **Security** | LiteLLM #40217 leaks key hashes/allowlists in error bodies — **do not expose the proxy directly**; wrap with an auth boundary. #26672 means budget enforcement can silently fail on 1.82.x. |
| 🟠 **Agent builders** | llama.cpp MCP `conversation_id` leakage (#33818) breaks strict-schema MCP servers — filter kwargs server-side. Unsloth tool-result mis-ordering (#22094) — match by `tool_call_id` yourself until fix lands. LiteLLM streamed tool_call ID loss (#39796). |
| 🟠 **Reproducibility** | Qwen3.8-Flash-Next non-determinism at `temperature=0` (vLLM #54521) — pin context below `indexer_budget` or wait for QSA fix if you cache/eval trajectories. |
| 🟡 **Planning** | Audit launch configs now for **SGLang 1.0** (silent→hard errors). Re-baseline LoRA LRs after Unsloth #22123 (5× rate change). Re-test `/v1/responses` and `/v1/messages` round-tripping after Ollama's tool-call fixes. |
| 🟢 **Opportunity** | Qwen4 → GGUF fine-tune-to-deploy is now a real path (Unsloth). SGLang expert-aware decode batching (#55997) will benefit large-MoE agent serving once landed. llama.cpp `--hugepages` and `LLAMA_SERVER_CACHE_HUGEPAGE=1` are free TLB wins today. |

**Bottom line:** The infrastructure layer is stable enough to build on, but *validation, pinning, and provenance checking* are now mandatory engineering disciplines — not optional hardening. The projects that win 2027 will be those that turn today's silent-failure classes into loud, structured errors.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-08

## 1. Today's Highlights

No new releases landed in the last 24 hours, but activity remains high across 181 updated issues and 500 updated PRs. The most consequential threads are the **KV-offload lifecycle rework** (read-only lookup, promotion-time pinning) and the **stabilization of `OffloadingConnector` for Mamba/GDN hybrid models**, which currently produces silently wrong output. On the hardware side, AMD's gfx950/MI355X and RDNA4 optimization trackers continue to advance, and Qwen3.8-Flash-Next sees both a correctness bug (non-deterministic greedy decoding) and a new optimization plan.

---

## 2. Releases & Breaking Changes

**No new releases in the last 24 hours.**

Two config/behavior changes worth tracking:
- **`--scheduling-policy peek`** added in [PR #72311](https://github.com/vllm-project/vllm/pull/72311) — PEEK cluster-aware admission policy, mirroring SGLang's implementation. Stacked on `peek-lpm` (#72116). Not yet merged.
- **`--linear-backend triton`** now selectable for per-token FP8 scaling on ROCm ([PR #61091](https://github.com/vllm-project/vllm/pull/61091)).

---

## 3. New Model & Hardware Support

- **Nemotron 3.5 Lightning** — registration of `NemotronHForCausalLM` with next-token read strategy for `/v1/systemone` and `/v1/decisions` ([PR #65027](https://github.com/vllm-project/vllm/pull/65027)).
- **Kanana-2-v-decide-3b** — Qwen3-VL embedding model with gated vision attention added to structured decisions ([PR #68878](https://github.com/vllm-project/vllm/pull/68878)).
- **Inkling 2 mini on RDNA** — enabled via gfx1201 work; reports 92.33% GSM8K (0-shot, 300 samples) ([PR #70848](https://github.com/vllm-project/vllm/pull/70848)).
- **RDNA4 MXFP4 linear backend** — `Rdna4Mxfp4LinearKernel` using native FP8 WMMA for gfx1200/gfx1201 ([PR #66130](https://github.com/vllm-project/vllm/pull/66130)).
- **SM120 (RTX 6000 Pro Blackwell)** — NVFP4/MXFP4 backend selection issues closed; native NVFP4 MoE kernel support tracked at [#31085](https://github.com/vllm-project/vllm/issues/31085) and [#30135](https://github.com/vllm-project/vllm/issues/30135).

---

## 4. Performance & Optimization

- **KV offload submit-before-forward** — `OffloadingConnector` now submits async loads before the forward pass instead of in `post_forward`, reducing latency on the critical path ([PR #72410](https://github.com/vllm-project/vllm/pull/72410)).
- **Split-KV for width-9 Triton verification** — captures a win for long-context speculation where 2D attention leaves too little parallelism ([PR #68677](https://github.com/vllm-project/vllm/pull/68677)).
- **FP8 decode kernel on H20** — enabled via tuned launch table for SM90, previously restricted to SM100 ([PR #70019](https://github.com/vllm-project/vllm/pull/70019)).
- **ROCm perf trackers** — active plans for `Qwen3.8-2.4T-A95B` ([#57149](https://github.com/vllm-project/vllm/issues/57149)), `Qwen3.8-Flash-Next` ([#59575](https://github.com/vllm-project/vllm/issues/59575)), and `Muse-Spark-Open-816B` on gfx942 ([#64018](https://github.com/vllm-project/vllm/issues/64018)).
- **CI/Docker layering** — six-part series targeting ~2 GB of CI image savings via `COPY --link` and PyTorch/FlashInfer layer separation ([PR #69985](https://github.com/vllm-project/vllm/pull/69985), [#69986](https://github.com/vllm-project/vllm/pull/69986), [#69987](https://github.com/vllm-project/vllm/pull/69987)).

---

## 5. Stability & Regressions

Ranked by severity:

1. **🔴 Silent wrong output on hybrid Mamba/GDN models** — `OffloadingConnector` with `sync_load_budget_bytes > 0` returns incorrect results on every CPU-tier hit for Qwen3.5-class models, with no logging. Fix PR: [#72696](https://github.com/vllm-project/vllm/pull/72696). Root cause tracked at [#70632](https://github.com/vllm-project/vllm/issues/70632).
2. **🔴 Non-deterministic greedy decoding on Qwen3.8-Flash-Next** — 5 byte-identical requests at `temperature=0` return 5 different completions when context exceeds `indexer_budget` (QSA switches to top-k). SM121/GB10. [#54521](https://github.com/vllm-project/vllm/issues/54521).
3. **🟠 CUDA illegal memory access in Qwen3.5 GDN kernel** — reported on H200, nightly build. [#34948](https://github.com/vllm-project/vllm/issues/34948).
4. **🟠 MoE port conflicts** — 2P 4D DeepSeek-V3 ZMQ socket conflict, reproducible on clean nodes. [#28498](https://github.com/vllm-project/vllm/issues/28498).
5. **🟡 EAGLE-3 silent draft-vocabulary failure** — no warning when the draft head's pruned vocabulary cannot cover the served language. [#71515](https://github.com/vllm-project/vllm/issues/71515).
6. **🟡 Local GGUF arch detection** — `qwen35` unsupported even with `--hf-config-path`. [#36456](https://github.com/vllm-project/vllm/issues/36456).
7. **🟡 `ty` pre-commit failure on main** — `MultiModalConfig kwargs` type error, breaks every PR merging main. Fix: [#72684](https://github.com/vllm-project/vllm/pull/72684).

---

## 6. What This Means for Application Developers

- **Avoid hybrid Mamba/GDN models with offloading enabled** until #72696 lands. Silent wrong output is worse than a crash — validate responses if you're on Qwen3.5 + `OffloadingConnector` today.
- **Non-determinism at `temperature=0` is a real risk** for sparse-attention models (Qwen3.8-Flash-Next). If you rely on reproducible outputs for evals, caching, or agent trajectory replay, pin to a context length below `indexer_budget` or wait for the QSA fix.
- **AMD MI355X and RDNA4 are becoming viable** for production Qwen-class serving — but the optimization trackers are still in-flight, so expect large gains landing gradually across stacked PRs.
- **KV offload is getting faster and more correct**: the read-only lookup + promotion-time pinning series ([#66782](https://github.com/vllm-project/vllm/issues/66782), [PR #71362](https://github.com/vllm-project/vllm/pull/71362)) addresses stale-budget over-commit and self-eviction bugs. Worth watching if you run long-context workloads with CPU/disk tiering.
- **The Rust frontend is maturing** — gRPC control RPCs for prefix-cache reset and profiling ([PR #71259](https://github.com/vllm-project/vllm/pull/71259)) plus `GrpcLlm` remote generation ([#71356](https://github.com/vllm-project/vllm/issues/71356)) mean sidecar/router deployments no longer need a second HTTP path.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-08

## 1. Today's Highlights

CUDA coredump volume remains the loudest signal on the tracker (#26340, 423 comments), with a parallel flaky-test/CI-infra tracker (#42752, 340 comments) suggesting reliability debt is concentrated in NVIDIA PR CI. On the roadmap front, SGLang 1.0 is framed as a **stability release** that will replace silent config changes with hard errors (#50045), and PD disaggregation work continues under the Q4 roadmap (#43699). New today: an RFC on **expert-aware decode batching for paged-experts** (#55997) and a bug report on **fp4_mx_block16 KV cache losing exact recall at 32k context** (#56197).

## 2. Releases & Breaking Changes

No new releases in the last 24h. Two forward-looking items worth flagging:

- **SGLang 1.0 Release Tracker** (#50045) — explicitly a hardening release: silent configuration changes become errors that name the offending setting, and a 1.x compatibility policy is being defined. Upgrade notes from 0.5.x are flagged as potentially requiring changes. https://github.com/sgl-project/sglang/issues/50045
- **Rust API stack post-merge tracking** (#51333) — weight-update safety, parity fixes, and shared API design follow-ups for the 15-PR Rust API stack (#49734–#49748); relevant if you depend on the Rust serving path. https://github.com/sgl-project/sglang/issues/51333

## 3. New Model & Hardware Support

- **NPU / Ascend arch35**: FP8 sparse KV offload for GLM-5.2, using packed 656-byte KV rows for resident storage, host offload, and prefill/decode transfers (PR #55892, stacked on #53458). https://github.com/sgl-project/sglang/pull/55892
- **Qwen3-VL vision quantization**: configs can now opt in to quantizing the vision encoder via a new `QuantizationConfig` capability method (previously ModelSlim-only) (PR #56074). https://github.com/sgl-project/sglang/pull/56074
- **AMD gfx1250 MLA decode**: opt-in AITER ASM decode kernel (fp8 Q, fp8 KV, page size 64) as an alternative to the default Triton `mla_decode_fwd` (PR #47193). https://github.com/sgl-project/sglang/pull/47193
- **Apple Silicon / MLX**: feature request to add native MLX support for `/update_weights_from_disk` for RL rollout workers (issue #55253). https://github.com/sgl-project/sglang/issues/55253
- **KV cache recipe proposal**: FP8 keys with FP4 values as a KV cache format (issue #54780). https://github.com/sgl-project/sglang/issues/54780

## 4. Performance & Optimization

- **Triton MoE vs flashinfer_cutlass**: on Nemotron 3 Nano FP8 at TP8 on 8×H100, the Triton MoE backend is **5–8× slower** (step time 3.1 → 19.8 ms at batch 16; 5.7 → 41.3 ms at batch 128) with GSM8K unchanged. Defaults to flashinfer_cutlass on Hopper, so only affects `--moe-runner-backend triton` users (issue #51626). https://github.com/sgl-project/sglang/issues/51626
- **DP-attention tensor copies**: `ForwardBatch._pad_tensor_to_size` allocates and copies even when no padding rows are needed; PR #54110 skips the copy in the no-padding case. https://github.com/sgl-project/sglang/pull/54110
- **AMD MTP verify**: PR #48090 skips the vocabulary-wide sort in MTP rejection-sampling verify, saving ~2.2 ms/decode step on MI355X for Qwen3.8-Flash-Next at concurrency 16. https://github.com/sgl-project/sglang/pull/48090
- **Qwen3.8-Flash-Next on Hopper**: new tracking issue #55419 for `qwen4_exp` perf regressions on SM90, following the now-closed functional roadmap #38731. https://github.com/sgl-project/sglang/issues/55419
- **Paged-experts scheduling**: RFC #55997 proposes expert-aware decode batching to reduce cache contention under a fixed expert cache budget (K/E), hardware-agnostic across CUDA/NPU/XPU. https://github.com/sgl-project/sglang/issues/55997
- **Paged-experts correctness/perf**: PR #55514 skips zero-order precopy on hyper-connection layers where the single-residual-stream routing prediction assumption breaks. https://github.com/sgl-project/sglang/pull/55514

## 5. Stability & Regressions

Ranked by severity:

1. **CUDA coredumps (ongoing, high volume)** — #26340 auto-collects coredump events from `pr-test.yml`; 423 comments indicate a persistent, unresolved class of GPU crashes. https://github.com/sgl-project/sglang/issues/26340
2. **fp4_mx_block16 KV cache recall loss** — Qwen3-4B at 32k context: 10/32 lookups correct vs 32/32 for BF16 and 29/32 for fp8_e4m3. Serious correctness issue for long-context FP4 KV users (issue #56197, new today). https://github.com/sgl-project/sglang/issues/56197
3. **Model loads despite missing checkpoint tensors** — silently succeeds when tensors are absent from the checkpoint; classic silent-corruption failure mode (issue #55882). https://github.com/sgl-project/sglang/issues/55882
4. **HiCache metrics overcount on DeepSeek-V4** — `load_back_bytes_total` / `hicache_backup_bytes_total` report ~223 KB per KV token, overcounting **86–145×** because `size_per_token` is per-page, per-layer (issue #56067). https://github.com/sgl-project/sglang/issues/56067
5. **EAGLE init calls missing LFM2 MoE method** — speculative decoding initialization fails on LFM2 MoE models (issue #56143). https://github.com/sgl-project/sglang/issues/56143
6. **NGRAM JIT compile failure** — `size_t` not declared in `result.h` (issue #56136). https://github.com/sgl-project/sglang/issues/56136
7. **Spec-decoding session state bug** — PR #56245 fixes streaming turn resumption under spec decoding, where the verify writes recurrent state at accepted depth (excluding the bonus token), and draft acceptance past `max_new_tokens`/EOS can leave inconsistent state. https://github.com/sgl-project/sglang/pull/56245
8. **Hybrid GDN radix-cache logprob drift** — repeated branch scoring can produce selected-logprob drift (issue #41351, still open). https://github.com/sgl-project/sglang/issues/41351
9. **CI health**: #17050 reports 2 broken, 9 flaky, 936 recently fixed as of 2026-12-08 06:25 UTC; #42752 tracks NVIDIA `PR Test Base`/`PR Test Extra` flakiness. https://github.com/sgl-project/sglang/issues/17050 · https://github.com/sgl-project/sglang/issues/42752

Closed today: #38695 (unify MoE router GEMM behind one gate layer), #38587 (Kimi-K3 strict tool-call grammar `additionalProperties` dilution), #42173 (capability-based device gating RFC).

## 6. What This Means for Application Developers

- **Avoid fp4_mx_block16 KV cache for long-context recall-critical workloads.** The 32k-context regression (10/32 correct) is severe enough that fp8_e4m3 (29/32) or BF16 remain the safe choices until #56197 is resolved.
- **If you run MoE models on Hopper, stay on `flashinfer_cutlass`.** The 5–8× Triton MoE slowdown is opt-in only, but worth pinning explicitly if you've overridden the backend for portability.
- **Don't trust HiCache byte metrics on DeepSeek-V4** for capacity planning or autoscaling — they overcount by two orders of magnitude (#56067). Use GPU-side KV occupancy instead.
- **Plan for SGLang 1.0 config strictness.** Silent-accept configs become named errors; audit launch scripts and config files now to avoid upgrade surprises (#50045).
- **RL/weight-update workflows are getting attention**: the Rust API stack follow-ups (#51333), MLX `/update_weights_from_disk` request (#55253), and the live code update roadmap (#55337) all target faster iteration loops — relevant if you're fine-tuning or doing online policy updates.
- **Checkpoint validation is not guaranteed**: if your pipeline swaps checkpoints, verify tensor completeness independently until #55882 lands, since missing tensors currently load silently.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-08

## 1. Today's Highlights

A dense day of backend optimization work: Vulkan landed flash-attention split-K/MLA improvements and a new IQ4_NL scalar MMQ path, while Metal added a direct F16/BF16 `mul_mm` tensor path. MoE caching is evolving quickly — the new "don't fetch experts with direct I/O if already pinned" fix (b13068) pairs with an open PR (#33963) that moves cache lookup/fill inside the graph. On the correctness side, several long-lived regressions remain open (Inkling-2/SYCL CPU fallback, Vulkan Qwen3.8-27B crashes), and MCP tool-call argument leakage (#33818, #33746) is a fresh server-side concern for agent builders.

## 2. Releases & Breaking Changes

No API-breaking changes or migration notes today. Notable build tags:
- **b13068** — MoE cache: skip direct I/O fetch when experts are already pinned; pinning logic moved into `llama-moe-cache`. [link](https://github.com/ggml-org/llama.cpp/releases)
- **b13065** — `command-r`/`cohere2` GGUF conversion now supports untied `lm_head`. Existing GGUFs are unaffected, but reconversion is recommended for correct output. [PR #33896](https://github.com/ggml-org/llama.cpp/pull/33896)
- **b13059** — fixes int32 overflow in detokenized-length accumulation. [PR #33802](https://github.com/ggml-org/llama.cpp/pull/33802)

## 3. New Model & Hardware Support

- **GroV MoE** — fixed adjugate experts input and routing weights (b13067, [PR #33071](https://github.com/ggml-org/llama.cpp/pull/33071)).
- **Command-R / Cohere2** — untied `lm_head` support in conversion (b13065).
- **SenseNova Loop** — new model architecture support, official contribution from the model team ([PR #32588](https://github.com/ggml-org/llama.cpp/pull/32588)).
- **Granite Docling V2 (2B/500M)** — GGUF conversion + mtmd multimodal inference, including vision connector, deepstack, and document tiling ([PR #33607](https://github.com/ggml-org/llama.cpp/pull/33607)).
- **Vulkan** — IQ4_NL scalar MMQ (integer dot) matmul added, including `MMQ_SUDOT` handling ([PR #31764](https://github.com/ggml-org/llama.cpp/pull/31764)); coopmat re-enabled on Intel Arc Alchemist dGPUs after fixing register spills ([PR #32706](https://github.com/ggml-org/llama.cpp/pull/32706)).
- **Hexagon** — 16-aligned 2D F16/F32/BF16 weights now eligible for tiled HMX FP16 execution ([PR #34064](https://github.com/ggml-org/llama.cpp/pull/34064)).
- **SYCL** — XMX type-support series (part 2/4) in flight ([PR #32730](https://github.com/ggml-org/llama.cpp/pull/32730)); indexed bias in `FLASH_ATTN_EXT` ([PR #34061](https://github.com/ggml-org/llama.cpp/pull/34061)).

## 4. Performance & Optimization

With reported numbers where the PR provides them:

| Area | Change | Impact |
|---|---|---|
| Vulkan | FA split_k reduce shader rewrite ([#33267](https://github.com/ggml-org/llama.cpp/pull/33267)) | Decode FA, 4 KV × 8 Q heads, D=128, 4096 KV: **8.48 → faster** (partial figures in PR) |
| Metal | Direct `mul_mm` tensor path for F16/BF16 src0 ([#33917](https://github.com/ggml-org/llama.cpp/releases)) | Eliminates redundant threadgroup staging copy |
| SYCL XMX | Complete type support, part 2/4 ([#32730](https://github.com/ggml-org/llama.cpp/pull/32730)) | Unsloth Dynamic 4-bit 35B-A3B: prefill **+4.4%**, decode **+19%**; Flash-Next: prefill **+32%**, decode **+10%** |
| CUDA | Fused Inkling-2 relative-position bias kernel ([#33726](https://github.com/ggml-org/llama.cpp/pull/33726)) | Faster decode + prefill for Inkling-2-Mini |
| Vulkan | Fused Top-K MoE argmax scan with compile-time bound ([#33170](https://github.com/ggml-org/llama.cpp/pull/33170)) | Register-resident probs arrays, no per-iteration validity check |
| MoE cache | In-graph cache lookup for small ubatches ([#33963](https://github.com/ggml-org/llama.cpp/pull/33963)) | Removes per-layer sync round trips for ubatches ≤8 tokens |
| CPU (Linux) | Opt-in transparent huge pages for CPU buffers ([#34060](https://github.com/ggml-org/llama.cpp/pull/34060)) | Reported lower total run time; `--hugepages` / `LLAMA_ARG_HUGEPAGES` |
| Server | Huge pages for saved cache state ([#32758](https://github.com/ggml-org/llama.cpp/pull/32758)) | Opt-in via `LLAMA_SERVER_CACHE_HUGEPAGE=1` |

Also in flight: SVE gather path for F8_E4M3×F32 dot ([#33516](https://github.com/ggml-org/llama.cpp/pull/33516)), SYCL strided src1 quantization layout fix ([#34070](https://github.com/ggml-org/llama.cpp/pull/34070)), BF16 for DSV4 hc_pre/hc_post and CUDA REPEAT ([#34062](https://github.com/ggml-org/llama.cpp/pull/34062)).

## 5. Stability & Regressions

Ranked by severity:

1. **Server: MCP tool-call argument leakage (high, agent-facing)** — internal fields like `conversation_id` leak into MCP tool-call arguments, breaking strict-schema servers; also surfaces as `list_commands: unknown argument 'conversation_id'`. Open: [#33818](https://github.com/ggml-org/llama.cpp/issues/33818), [#33746](https://github.com/ggml-org/llama.cpp/issues/33746). No fix PR linked yet.
2. **Server: RAM prompt cache cross-contamination (high)** — under concurrent load, `--cache-ram`/`--cache-idle-slots` can restore an unrelated finished conversation into a fresh slot ([#27148](https://github.com/ggml-org/llama.cpp/issues/27148)). Open, stale.
3. **Vulkan: Qwen3.8-27B server crash (0xC0000005)** on Windows with default ctx-checkpoints ([#27560](https://github.com/ggml-org/llama.cpp/issues/27560)). Open.
4. **SYCL: Gemma 4 26B-A4B expert tensors placed on CPU** between b12808–b12888, 10× slower prompt processing on Arc Pro B70 ([#33494](https://github.com/ggml-org/llama.cpp/issues/33494)). Bisected, open.
5. **Vulkan: Inkling-2-Mini weight retention regression** — ~6.2 GiB stays in CPU buffer despite `-ngl 99`, 5× slower prompt processing; suspected caused by #28898 ([#33369](https://github.com/ggml-org/llama.cpp/issues/33369), closed).
6. **CUDA: IQ3_S garbage output on RTX 5060 Ti (Blackwell)** ([#28581](https://github.com/ggml-org/llama.cpp/issues/28581)). Open.
7. **SYCL: LIGHTNING_INDEXER NaN/inf** for q4_0/q4_1/q5_1 K with one oneAPI image ([#33634](https://github.com/ggml-org/llama.cpp/issues/33634)). Open.
8. **Adreno/Turnip Vulkan decode 1.8 t/s vs 25 t/s with local patches** ([#33929](https://github.com/ggml-org/llama.cpp/issues/33929)) — asking which patches to upstream. Open.
9. **MTMD: Qwen 2.5 VL 3B infinite `?` output** for certain image dimensions ([#17534](https://github.com/ggml-org/llama.cpp/issues/17534)). Open since Nov 2025.
10. **`--reasoning-budget` re-arms per thinking block**, allowing unbounded thinking on Inkling 2 ([#32836](https://github.com/ggml-org/llama.cpp/issues/32836)). Open.

Fixes landed today: CUB cumsum row-stride rejection ([#33576](https://github.com/ggml-org/llama.cpp/releases)), SYCL `get_rows` int overflow ([#33657](https://github.com/ggml-org/llama.cpp/releases)), detokenization int32 overflow (b13059).

## 6. What This Means for Application Developers

- **Agent/MCP users:** audit your tool-call path now. The `conversation_id` leakage (#33818) will break any MCP server with strict input schemas — consider pinning to a known-good build or filtering kwargs server-side until fixed.
- **Concurrent server deployments:** if you rely on `--cache-ram` with multiple slots, be aware of the cross-conversation restore bug (#27148); consider disabling idle-slot caching or isolating slots until it's resolved.
- **MoE / large-model serving:** the moe-cache in-graph work (#33963) plus the pinning fix (b13068) target small-ubatch decode latency — a meaningful win for token-at-a-time agent workloads, but expect cache behavior to shift over the next few builds.
- **Quantization on consumer hardware:** if you're on Blackwell (RTX 50-series), avoid IQ3_S for now (#28581); prefer Q4_K/Q5_K variants pending a fix.
- **Performance tuning available today:** Linux CPU users can try `--hugepages` (or `LLAMA_ARG_HUGEPAGES`) for TLB-pressure relief; server operators can opt into `LLAMA_SERVER_CACHE_HUGEPAGE=1` for cache-state buffers.
- **Multimodal/document pipelines:** Granite Docling V2 support (#33607) is worth tracking if you're building document-understanding apps on mtmd — it brings tiling and deepstack features into the mainline.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-08

## 1. Today's Highlights

No new releases shipped in the last 24 hours, but PR activity is heavy on the MLX backend: DeepSeek V4.1 Flash support landed as an open PR (#19667), tool-call constraint decoding via xgrammar is being extended to local MLX models (#20256), and a critical fix for the MLX Metal resource-limit crash (#20216) was closed out by #20261. On the bug side, this week's KV-cache reuse regression when toggling thinking levels (#20253) and a family of `/v1/responses` correctness bugs around tool-call turns are the items most likely to bite production API consumers.

## 2. Releases & Breaking Changes

No new releases in the last 24h. Two open API-surface issues to track:

- **`/v1/systemone` may ignore `OLLAMA_NUM_PARALLEL`** — decision models load with `runner.parallel=1` despite `OLLAMA_NUM_PARALLEL=4`, serializing concurrent requests. [Issue #20254](https://github.com/ollama/ollama/issues/20254)
- **Anthropic `/v1/messages` multi-thinking-block handling** — a fix is in review (#20257) for a regression since #19110 where only the last thinking block survives round-tripping. [PR #20257](https://github.com/ollama/ollama/pull/20257)

## 3. New Model & Hardware Support

- **DeepSeek V4.1 Flash (MLX)** — mixed MXFP4/MXFP8 checkpoints, compressed sparse attention, vision, batched decode, host-backed engrams and tensor mapping shared with Qwen 3.8 Flash Next. Open, not yet merged. [PR #19667](https://github.com/ollama/ollama/pull/19667)
- **MLX safetensors pulls from HF Hub** — `ollama pull hf.co/<user>/<repo>` for MLX repos currently fails with "Repository is not GGUF"; fallback PR open. [PR #20263](https://github.com/ollama/ollama/pull/20263)
- **Multi-file GGUF imports** — long-standing request (#5245, 169 👍) remains open; safetensors-style multi-shard loading is still unsupported. [Issue #5245](https://github.com/ollama/ollama/issues/5245)
- **LittleBit (Samsung, ~0.1-bit compression)** — feature request to support the 13B-under-0.9GB-RAM format. [Issue #20250](https://github.com/ollama/ollama/issues/20250)

## 4. Performance & Optimization

- **KV cache reuse across thinking-level changes** — regression: changing the `think` parameter invalidates the KV cache for `qwen4:35b`. [Issue #20253](https://github.com/ollama/ollama/issues/20253)
- **MLX prefix-cache regression since 0.40.19** — `qwen3.8:27b-mlx` never stores prefix cache (`cached=0` on every request), ~5× slower repeat prompts. [Issue #20068](https://github.com/ollama/ollama/issues/20068)
- **MLX prefix-cache leak (unbounded)** — `qwen3.8-flash-next:125b-mlx` pages out snapshots but never evicts; ~0.6 GiB per distinct prompt. [Issue #19891](https://github.com/ollama/ollama/issues/19891)
- **MLX batch drafting/recurrent replay** — shared draft forwards and vocabulary projections across concurrent requests for DFlash2/MTP/DSpark, with batched recurrent state reconstruction. [PR #19769](https://github.com/ollama/ollama/pull/19769)
- **Download stall retry** — stalled parts currently discard up to ~1GB of downloaded bytes before retry; fix keeps progress. [Issue #20244](https://github.com/ollama/ollama/issues/20244) · [PR #20245](https://github.com/ollama/ollama/pull/20245)
- **`go test ./...` ~72s → ~15s** — tests stop waiting out real timeouts, skip fsync, reuse fixtures. [PR #20259](https://github.com/ollama/ollama/pull/20259)

## 5. Stability & Regressions (ranked)

1. **MLX Metal resource-limit panic** (`metal::malloc Resource limit (499000) exceeded`, HTTP 500) on long agentic sessions with `qwen4:35b-a3b-nvfp4`. **Fix merged today:** retained prefix-cache arrays now trimmed relative to the Metal buffer limit. [Issue #20216](https://github.com/ollama/ollama/issues/20216) · [PR #20261](https://github.com/ollama/ollama/pull/20261)
2. **`/v1/responses` drops assistant text on tool-call turns** — both streaming and non-streaming. Fix closed today. [Issue #20181](https://github.com/ollama/ollama/issues/20181) · [PR #20182](https://github.com/ollama/ollama/pull/20182)
3. **`/v1/responses` stream `output_index` collision** — reasoning items reuse the still-open text message's index; message later closed at a different index. Fix closed today. [Issue #19958](https://github.com/ollama/ollama/issues/19958) · [PR #20184](https://github.com/ollama/ollama/pull/20184)
4. **`qwen3.6:35b-a3b-nvfp4` reasoning loop** — gets stuck in thinking loop on a puzzle prompt that qwen3.5 solves; likely correlated with `num_predict` defaults. [Issue #15880](https://github.com/ollama/ollama/issues/15880) · related default bump [PR #20260](https://github.com/ollama/ollama/pull/20260)
5. **CUDA init crash on Heretic GGUF load** — `Qwen4-35B-A3B-Heretic Q4_K_M` crashes on GPU; CPU fallback also produces mojibake for traditional Chinese input. [Issue #20241](https://github.com/ollama/ollama/issues/20241)
6. **CLI dragged image paths mishandled** — shell-escaped paths (iCloud tildes, bash apostrophes) sent as literal text rather than attached. Two PRs open today. [Issue #10333](https://github.com/ollama/ollama/issues/10333) · [PR #20262](https://github.com/ollama/ollama/pull/20262)
7. **Special tokens in user input tokenized verbatim** — `gemma4:26b` treats user-supplied `<|channel>` literally, opening a prompt-injection/behavior-hijack surface. [Issue #15931](https://github.com/ollama/ollama/issues/15931)

## 6. What This Means for Application Developers

- **If you use `/v1/responses` or `/v1/messages` for agent code**: two OpenAI-compat correctness bugs are being resolved this week — text in turns that also call tools was being silently dropped, and streaming reasoning reused `output_index`. Re-test round-tripping of multi-block assistant turns after pulling.
- **If you build with thinking levels**: avoid varying the `think` parameter within a session on `qwen4` — the KV cache currently invalidates on any change (#20253), and no fix is open yet.
- **If you're on MLX (Mac Studio / M5)**: this week brings relief for long agentic sessions (Metal panic fix) but still-open prefix-cache regressions affect repeat-prompt latency on `qwen3.8:27b-mlx` and memory growth on `qwen3.8-flash-next:125b-mlx`. Budget memory headroom for sustained parallel or multi-prompt workloads.
- **Model provenance**: `hf.co/...` pulls only work for GGUF-in-llama.cpp-compatible repos today — MLX safetensors pulls fail until #20263 lands. Multi-file GGUF remains unsupported (#5245).
- **Concurrency**: for decision models via `/v1/systemone`, don't rely on `OLLAMA_NUM_PARALLEL` — confirmed observed `runner.parallel=1` (#20254).
- **Tool calling** is being hardened with xgrammar constraints on MLX (#20256), which will materially improve reliability of smaller local models on structured tool invocation — worth re-evaluating models previously dismissed for malformed JSON output.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-08

## 1. Today's Highlights

Two releases shipped in the last 24h: **v1.112.3** (latest) and **v1.108.27**, a new **LTS** patch now pointed to by the `lts` image tag. Activity is dominated by proxy/security hardening: an auth-rejection information disclosure (#40217), a cross-request OTel span leak via cached `UserAPIKeyAuth` (#40124), and a budget-bypass regression still open from v1.82.x (#26672) top the issue queue. On the PR side, a wave of provider-compat fixes landed (Hyperbolic api_base, Voyage/Infinity embedding params, Fireworks rerank prefix).

## 2. Releases & Breaking Changes

- **[v1.112.3](https://github.com/BerriAI/litellm/releases)** — latest stable; cosign-verifiable image at `ghcr.io/berriai/litellm:v1.112.3`.
- **[v1.108.27 (LTS)](https://github.com/BerriAI/litellm/releases)** — new LTS patch. The `lts` tag now resolves here; pull `ghcr.io/berriai/litellm:lts` to stay on the newest LTS patch. Both releases ship signed images via the `project-releaser` workflow (`cosign verify` with OIDC identity `https://github.com/BerriAI/project-releaser/.github/workflows/release.yml@refs/heads/main`).
- No config-schema or API-breaking changes announced in this window.

## 3. New Model & Hardware Support

- **[PR #37583](https://github.com/BerriAI/litellm/pull/37583)** — Add **NEAR AI Cloud** as an OpenAI-compatible provider.
- **[PR #38042](https://github.com/BerriAI/litellm/pull/38042)** — Add **Bee by HEOSSI** (`openai_like`) provider plus six model cost entries.
- **[PR #57021](https://github.com/BerriAI/litellm/pull/57021)** — Add **Free ElevenLabs** text-to-speech provider (local/BYOK voices).
- **[PR #57047](https://github.com/BerriAI/litellm/pull/57047)** — Native **Soniox realtime WebSocket** support in the proxy (virtual-key auth, model/budget checks at connect, tagged spend for stream duration).
- **[PR #38506](https://github.com/BerriAI/litellm/pull/38506)** — GitHub Copilot: per-deployment accounts so mixed Copilot accounts can share one Router pool.

## 4. Performance & Optimization

- **[Issue #52255](https://github.com/BerriAI/litellm/issues/52255)** (feature) — `decision_model` guardrail option to screen only new messages since the last assistant turn, so guardrail latency no longer scales with conversation length.
- **[Issue #33032](https://github.com/BerriAI/litellm/issues/33032)** (open bug) — `lowest_tpm_rpm` / `lowest_tpm_rpm_v2` routing excludes a deployment one request *before* its `rpm` limit, under-utilizing capacity and triggering needless fallbacks. Worth watching if you rely on usage-based routing.
- **[Issue #26193](https://github.com/BerriAI/litellm/issues/26193)** (closed) — `tiktoken.encode()` on the event loop blocking liveness probes / pod kills; closed this window.

## 5. Stability & Regressions

Ranked by severity:

1. **[#40217](https://github.com/BerriAI/litellm/issues/40217)** (open) — **Info disclosure**: 401 responses echo the stored key hash, and 403 responses leak the key's full model allowlist to unauthenticated/under-authorized callers. No fix PR referenced.
2. **[#26672](https://github.com/BerriAI/litellm/issues/26672)** (open, 22 comments) — **Budget enforcement bypassed** on v1.82.3 for key/user `max_budget` despite spend exceeding the limit. High-traffic issue, still unresolved.
3. **[#40124](https://github.com/BerriAI/litellm/issues/40124)** (open) — Under concurrent reuse of one API key, the cached `UserAPIKeyAuth` leaks `parent_otel_span` across requests/models; with `forward_traceparent_to_llm_provider: true`, unrelated requests share a Trace ID (can break downstream idempotency/dedup).
4. **[#46657](https://github.com/BerriAI/litellm/issues/46657)** (closed) — Cancelling an in-flight stdio MCP `tools/call` pinned the proxy event loop at 100% CPU and leaked the server process (v1.104.0–1.105.1). Closed this window.
5. **[#52235](https://github.com/BerriAI/litellm/issues/52235)** (open) — MCP Toolset endpoint hangs on `tools/list` after successful session init (1.109.1).
6. **[#39796](https://github.com/BerriAI/litellm/issues/39796)** (open) — Streaming re-chunker drops `tool_calls[].id` and `function.name` when upstream sends a full tool_call in one delta — breaks streamed tool-use parsing.
7. **[#42757](https://github.com/BerriAI/litellm/issues/42757)** (open) — Router: failure inside `fetch_stream()` (Gemini/Vertex deferred stream) skips failure callbacks and cooldown, so bad deployments stay in rotation.
8. **Provider-compat fixes in flight**: [#57061](https://github.com/BerriAI/litellm/pull/57061) Hyperbolic api_base moved to `api.hyperbolic.ai/inference/v1` (old host 404s); [#57065](https://github.com/BerriAI/litellm/pull/57065) Voyage embeddings drop `encoding_format: "float"` (was 400); [#57060](https://github.com/BerriAI/litellm/pull/57060) Infinity `dimensions` no longer renamed to `output_dimension`; [#56720](https://github.com/BerriAI/litellm/issues/56720) Fireworks rerank path prefix; [#39515](https://github.com/BerriAI/litellm/pull/39515) empty `budget_duration` no longer silently resets spend daily.

## 6. What This Means for Application Developers

- **Pin and verify**: use `ghcr.io/berriai/litellm:lts` (now **1.108.27**) for production and `cosign verify` the digest; 1.112.3 if you need the latest features.
- **Audit budget enforcement now**: if you're on 1.82.x or nearby, [#26672](https://github.com/BerriAI/litellm/issues/26672) means `max_budget` may not stop spend. Add an external kill-switch or upgrade.
- **Don't rely on auth error bodies**: [#40217](https://github.com/BerriAI/litellm/issues/40217) leaks key hashes and model allowlists — treat gateway error responses as untrusted and avoid exposing the proxy directly.
- **Trace propagation is unsafe under key reuse**: if you run distributed tracing with `forward_traceparent_to_llm_provider: true` and share API keys across workloads, expect cross-request trace contamination ([#40124](https://github.com/BerriAI/litellm/issues/40124)). Use per-workload virtual keys.
- **Streamed tool calls**: if you parse `tool_calls` deltas yourself, watch [#39796](https://github.com/BerriAI/litellm/issues/39796) — IDs and function names can vanish when upstream batches a full tool_call into one delta.
- **Provider integrations landing**: Soniox realtime WS ([#57047](https://github.com/BerriAI/litellm/pull/57047)), per-deployment Copilot accounts ([#38506](https://github.com/BerriAI/litellm/pull/38506)), and new OpenAI-compatible providers (NEAR AI, Bee) are all in the PR queue — if you're wiring new backends, check these before building custom shims.
- **MCP users**: the stdio cancellation CPU-pin/process-leak ([#46657](https://github.com/BerriAI/litellm/issues/46657)) is closed, but the `tools/list` hang ([#52235](https://github.com/BerriAI/litellm/issues/52235)) remains — budget for restart/reconnect logic around MCP toolsets.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-08

## 1. Today's Highlights

Unsloth shipped **v0.1.930-beta**, headlined by **Qwen4 GGUF training**: LoRAs trained on Qwen4 now export and load directly into Qwen4 GGUF under llama.cpp, with an INT8 base for faster LoRA training and INT8 full fine-tuning also landing. However, the release is shadowed by a **cluster of Qwen4-35B-A3B regressions on the new llama.cpp build (b13042-mix)**, including garbage output under `--moe-cache-mib auto` and a serious context-length miscalculation (up to 905k tokens on a 16GB GPU). A parallel wave of PRs from the Unsloth team targets training-rate tuning (Muon/AdamW convergence), QAT NVFP4 MoE kernels, and Studio chat-history fidelity (Compare pairs, unclosed `<` parsing, tool-call ordering).

## 2. Releases & Breaking Changes

- **v0.1.930-beta** — Qwen4 optimizations + general GGUF training support.
  - New **GGUF INT8 base** for faster LoRA training.
  - **INT8 full fine-tuning** support.
  - New **Import & export page**; faster Qwen4 on Mac.
  - ⚠️ Bundles **llama.cpp b13042-mix-4eb7550**, which regresses vs. the prior b13019-mix-d3b4684 build — see Stability section.
  - Changelog: https://github.com/unslothai/unsloth/releases
- **No API/config deprecations** in this release, but Studio's "Import" path changed behavior: PR [#22079](https://github.com/unslothai/unsloth/pull/22079) restores Compare-chat pairing, fork lineage, and per-chat sampling/reasoning settings on import — older exports were silently lossy (archived projects resurrected as active, Compare split into two chats).

## 3. New Model & Hardware Support

- **Qwen4 GGUF training** — LoRAs on Qwen4 now round-trip to GGUF for llama.cpp inference. This is the flagship capability of v0.1.930-beta.
- **Qwen4 Mac acceleration** — faster Qwen4 inference on Apple Silicon.
- **Qwen4 MoE MLX gap remains** — [#21543](https://github.com/unslothai/unsloth/issues/21543) requests MLX runtime support for `qwen4_moe` (`unsloth/Qwen4-35B-A3B-MLX-4bit`); currently fails to load on macOS.
- **Strata engine is Linux-only** — [#21388](https://github.com/unslothai/unsloth/issues/21388) notes the managed Strata backend (introduced #20627, shipped v0.1.928-beta) inherits `systems = ("Linux",)` and will not install on Windows x64 / AMD ROCm.
- **ROCm kernel expansion (PR)** — [#22162](https://github.com/unslothai/unsloth/pull/22162) enables the MiniMax-H3 fused Q/K RMSNorm + partial RoPE Triton kernel on ROCm bf16 (previously refused outright by `_triton_ok`).
- **AMD RDNA4 caveat** — `Qwen4-35B-A3B-GGUF` hangs Radeon AI PRO R9700 (gfx1201) while working on Strix Halo (gfx1151): [#21520](https://github.com/unslothai/unsloth/issues/21520).

## 4. Performance & Optimization

**Landing / landed:**
- **Muon + AdamW LR retune (PR [#22123](https://github.com/unslothai/unsloth/pull/22123))** — Studio LoRA/QLoRA recipes now train at **5× prior AdamW 8-bit learning rates** (gemma-4-E2B-it: 2e-4 → 1e-3); Muon now trains at the same rates as AdamW instead of the old default. This started as "make Muon the default" and turned into a convergence fix.
- **QAT NVFP4 fused one-pass fake quantization for MoE expert stacks (PR [#22176](https://github.com/unslothai/unsloth/pull/22176))** — eliminates a full-stack `torch.amax(|w|)` temporaries pass per forward and per gradient-checkpointing recompute.
- **Packed W4A8/W6A8 load path (PR [#22169](https://github.com/unslothai/unsloth/pull/22169))** — skips decoding layers that stay packed into a full int8 grid; weights byte-identical.
- **Native W8A8 / INT8 GEMM probe caching (PR [#22166](https://github.com/unslothai/unsloth/pull/22166))** — persists load-time probe verdicts per card instead of re-running rotation/quant tiles, RMSNorm prologue, residual/GELU folds on every process start.
- **LTX-2.5 first-frame video batching (PR [#22167](https://github.com/unslothai/unsloth/pull/22167))** — queued image-to-video clips share one denoise; opt-in via `UNSLOTH_VIDEO_BATCH_*`.
- **Qwen-Image-2.1 TP-2 auto placement (PR [#22161](https://github.com/unslothai/unsloth/pull/22161))** — Automatic placement picks two-card tensor parallelism when the plan would otherwise stream the denoiser from host memory every step.

**Regressed in this release:**
- **Auto context miscalculation on Qwen4-35B-A3B** — [#22062](https://github.com/unslothai/unsloth/issues/22062) reports context scaling up to **905k tokens on a 16GB VRAM / 32GB RAM laptop**, plus garbled `/////` output with `--moe-cache-mib auto`.

**Reported but unaddressed:**
- **Vulkan perf collapse on AMD iGPU** — [#20518](https://github.com/unslothai/unsloth/issues/20518) reports a large regression for inkling-2-mini on Radeon 780M after an update.

## 5. Stability & Regressions

Ranked by severity:

| Severity | Issue | Impact | Fix status |
|---|---|---|---|
| 🔴 Critical | [#22062](https://github.com/unslothai/unsloth/issues/22062) — Qwen4-35B-A3B outputs garbage with `--moe-cache-mib auto`; Auto ctx miscalculates to ~905k on 16GB GPU | Silent wrong output + OOM risk; regression from b13019→b13042 | No PR yet; pin b13019-mix as workaround |
| 🔴 Critical | [#21790](https://github.com/unslothai/unsloth/issues/21790) — "Urgent bug following a llama.cpp update" (14 comments, 5👍) | Breaking on current bundle | Under triage |
| 🟠 High | [#21945](https://github.com/unslothai/unsloth/issues/21945) — Windows/CUDA: b13029-mix reports "GPU detected but cannot be used"; b12966-mix works | RTX 3090 falls back to CPU | No PR yet |
| 🟠 High | [#21520](https://github.com/unslothai/unsloth/issues/21520) — Qwen4-35B-A3B GGUF hangs Radeon AI PRO R9700 (gfx1201) | Hard GPU hang | No PR yet |
| 🟠 High | [#21397](https://github.com/unslothai/unsloth/issues/21397) — Qwen 4 fails to launch in Studio web UI | Model unusable | Triage |
| 🟡 Medium | [#21543](https://github.com/unslothai/unsloth/issues/21543) — MLX cannot load `qwen4_moe` arch | macOS MLX blocked on Qwen4 MoE | Feature request |
| 🟡 Medium | [#21398](https://github.com/unslothai/unsloth/issues/21398) — Windows chat-only install fails creating `C:\tc` when Long Paths disabled | Installer hard-fails | No PR yet |
| 🟡 Medium | [#22082](https://github.com/unslothai/unsloth/pull/22082) — Studio truncates replies containing unclosed `<` (e.g. `a<b`, `<your name`) | Content silently dropped from UI and CLI ([#22081](https://github.com/unslothai/unsloth/pull/22081)) | **Fix PRs open** |
| 🟡 Medium | [#22094](https://github.com/unslothai/unsloth/pull/22094) — Parallel tool results mis-matched to calls when reordered | Wrong tool answers surfaced to user | **Fix PR open** |
| 🟡 Medium | [#22080](https://github.com/unslothai/unsloth/pull/22080) — Memory "forgot X" reports success while fact persists | False confirmation; memory leak into new chats | **Fix PR open** |
| 🟡 Medium | [#22098](https://github.com/unslothai/unsloth/pull/22098) — Deep Research report truncated after "Sources" heading | Report content loss | **Fix PR open** |
| 🟢 Low | [#21986](https://github.com/unslothai/unsloth/issues/21986) — `is_path_within` fails on bare UNC share roots (`\\server\share`) | Windows path sandboxing wrong | No PR yet |
| 🟢 Low | [#22168](https://github.com/unslothai/unsloth/pull/22168) — FP8 LoRA / GGUF int8 base not gated on ROCm verdict at start | Training fails late with traceback | **Fix PR open** |
| 🟢 Low | [#21010](https://github.com/unslothai/unsloth/issues/21010) — MCP lazy loading fails on complex JSON schemas for GGUF | Tool registration failure | Closed; verify on 0.1.930 |

**Notable closed / fixed in last 24h:**
- [#21372](https://github.com/unslothai/unsloth/issues/21372) Gemini 3 penalty `INVALID_ARGUMENT` — closed.
- [#21763](https://github.com/unslothai/unsloth/issues/21763) ROCm `bnb_shim` double-`libamdhip64.so` abort — closed.
- [#21173](https://github.com/unslothai/unsloth/issues/21173) one-click Copy Diagnostics in Settings→About — closed.

## 6. What This Means for Application Developers

1. **Qwen4 GGUF training unlocks a real deployment path.** If you're fine-tuning Qwen4 for local/edge inference, you can now train in Unsloth (BF16 or the new INT8 base) and deploy the GGUF directly to llama.cpp without a separate merge/quantize pipeline. Budget for a validation step: the v0.1.930 llama.cpp bundle has live Qwen4-35B-A3B correctness regressions.

2. **Pin your llama.cpp build.** [#22062](https://github.com/unslothai/unsloth/issues/22062) and [#21790](https://github.com/unslothai/unsloth/issues/21790) both point at the b13019→b13042 transition. If you're on Studio, hold at `unslothai/llama.cpp@b13019-mix-d3b4684` until #22062 has a fix; [#21945](https://github.com/unslothai/unsloth/issues/21945) shows b12966-mix as a further fallback on Windows/CUDA.

3. **If you're building agents with tool calls, the ordering fix matters.** PR [#22094](https://github.com/unslothai/unsloth/pull/22094) fixes parallel tool results being matched to the wrong call when a client reorders them — until it lands, serialize parallel calls or match by `tool_call_id` yourself. Related: [#21660](https://github.com/unslothai/unsloth/issues/21660) reports tool-calling nudges causing models to spuriously "continue", and [#21056](https://github.com/unslothai/unsloth/issues/21056) disables reasoning during MCP memory calls.

4. **Training-rate defaults change behavior.** [#22123](https://github.com/unslothai/unsloth/pull/22123) raises Studio LoRA/QLoRA LRs **5×** and aligns Muon with AdamW. If you have any reproducibility tests or regression evals keyed to prior LR defaults, re-baseline before upgrading.

5. **AMD ROCm users: plan around gaps.** Strata engine is Linux-only ([#21388](https://github.com/unslothai/unsloth/issues/21388)), FP8 LoRA + GGUF INT8 base are now refused at start on ROCm ([#22168](https://github.com/unslothai/unsloth/pull/22168)), and RDNA4 (gfx1201) hangs on Qwen4-35B-A3B GGUF ([#21520](https://github.com/unslothai/unsloth/issues/21520)). Strix Halo (gfx1151) is the safer AMD target today.

6. **Studio import is now lossless for chat history.** PR [#22079](https://github.com/unslothai/unsloth/pull/22079) preserves Compare pairs, fork links, and per-chat reasoning/sampling settings on Unsloth import — relevant if you migrate between Studio instances and were previously losing configuration silently.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*