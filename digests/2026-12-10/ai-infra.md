# AI Infrastructure Digest 2026-12-10

> Generated: 2026-12-10 09:24 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Ecosystem
**Date: 2026-12-10 | Scope: vLLM, SGLang, llama.cpp, Ollama, LiteLLM, Unsloth**

---

## 1. Ecosystem Overview

Today's activity confirms that the inference stack has bifurcated into a **high-throughput serving tier** (vLLM, SGLang) racing toward Rust-based frontends and session-aware KV caching, and a **local/edge runtime tier** (llama.cpp, Ollama) focused on backend breadth (Vulkan, HRX, MLX, Kunlun) and speculative-decoding ergonomics. LiteLLM is consolidating around a **control-plane "fleet" model**, shifting the gateway from per-request routing into declarative desired-state reconciliation across dataplanes. Unsloth remains the **fine-tuning outlier**, absorbing most of its risk from AMD/Apple backend churn rather than model-day-zero work. Across all six projects, **Qwen4/Qwen3.8-family architectures dominate model support and performance PRs**, and stability debt is concentrated in a small set of high-severity, reproducible failures rather than broad breakage.

---

## 2. Activity Comparison

| Project | Updated Issues | Updated PRs | Releases (24h) | Notable Health Signal |
|---|---|---|---|---|
| **vLLM** | 160 | ~500 | None | Heavy KV-cache + Rust frontend churn; 1 unresolved NaN logits regression |
| **SGLang** | High (trackers: 428 + 350 comments) | High | None | SGLang 1.0 hardening; CI: 2 broken / 9 flaky / 921 fixed |
| **llama.cpp** | Moderate | High | **b13104 → b13132** (multiple) | Vulkan qwen4exp correctness failures across 3 GPU families |
| **Ollama** | Moderate | Moderate–High (MLX cluster) | None | Silent blob-corruption bug; MLX batched serving in flight |
| **LiteLLM** | Moderate | High | **v1.112.4, v1.113.1, v1.114.0-rc.1, v1.108.29 (LTS)** | **`main` broken at import time**; CI fully blocked |
| **Unsloth** | Moderate | High (stacked training PRs) | None | Two regressions in 2026.12.4/12.5 window; Strix Halo crash |

**Key read:** Only llama.cpp and LiteLLM shipped releases. LiteLLM is the only project with a **critical build breakage** (`main` unimportable). vLLM and SGLang carry the largest absolute review load. Unsloth's activity is dominated by AMD/MPS stabilization rather than new capability.

---

## 3. Model Support Race

**Qwen4 / Qwen3.8 is the shared battleground.** Every project has active work on it:

| Project | Qwen4/Qwen3.8 Work |
|---|---|
| **vLLM** | Qwen4-Exp QSA sparse attention on ROCm; fused attention gate + block FP8 |
| **SGLang** | Qwen4-35B-A3B Day-0 on Ascend 950/910B; Qwen3.8 sparse decode on SM121 (GB10/DGX Spark) |
| **llama.cpp** | qwen4exp fused QKV fix; hc_post recovery; multiple Vulkan correctness bugs |
| **Ollama** | Full MLX kernel cluster (MXFP8 projection, MoE Metal kernels, QSA sparse attn) |
| **Unsloth** | Qwen3.5+ tokenizer preservation under transformers 5.x |

**Other notable support shipments:**
- **SGLang** is the broadest on hardware: Ascend (Day-0), ROCm (VDN-H3), SM121, plus Kimi-K3.1 rollout and FLUX.2-klein NVFP4.
- **llama.cpp** is the broadest on **backend diversity**: HRX (Kunlun-adjacent `.loomb` bytecode), Kunlun XPU, Metal BF16 im2col, GCN large-tile matmul.
- **vLLM** leads on **quantization-scheme coverage**: NVFP4 K/V under SDSA decode parallelism, MXFP4 MoE CPU fallback, FP8 group-128.
- **Ollama** is unique in adding **speculative-decoding flexibility** (`DRAFT` model references, #20352).

**Who's ahead:** *SGLang* for hardware-portfolio breadth and day-zero Ascend support; *vLLM* for quantization depth; *llama.cpp* for backend plurality. **Ollama lags** on new-architecture day-zero relative to its peers, betting instead on MLX performance for Apple silicon.

---

## 4. Performance Frontier

Optimization effort is concentrated in **five distinct clusters**, with clear project ownership:

**KV Cache (most contested area — vLLM-led)**
- vLLM: request-level promotion (#66782), session-aware hints (#52113), large-page allocator (#64401), flat-index gather/scatter (#73307).
- SGLang: HiCache linker roadmap split by transfer direction (#53712); FP8 KV scales bug (#48749).
- llama.cpp: draft context shares target compute buffers (#34202) — direct VRAM reclaim for MTP/Eagle3.

**Kernels (llama.cpp + SGLang)**
- llama.cpp: Vulkan topk_moE register-resident expert selection, GCN large-tile quant matmul, CUDA rel-bias fusion, broadcast unary-mul fusion.
- SGLang: CuTe DSL GDN decode vectorization, DeepSeek-V4.1 DSpark fusion (RMSNorm + MXFP8 + zero-copy commit-KV).

**Batching / Scheduling**
- SGLang: DSpark admission bounds (#54624), MoE expert batching RFC (#55997).
- Ollama: batched MLX serving (#20296) — packs multiple requests per verification forward.
- vLLM: elastic EP scale-up (#72490).

**Quantization**
- vLLM: NVFP4, MXFP4, block FP8 — the deepest quant matrix.
- llama.cpp: LIGHTNING_INDEXER f32 variant for non-fp16 devices; Mali MMVQ routing.

**Distributed Serving**
- vLLM: elastic EP (load non-expert weights from disk).
- llama.cpp: layer-wise prefill for host MoE experts (#33946); RPC decode-graph prefetch (#34266).
- SGLang: Rust server gRPC health + KV-event streaming + proto-versioning.

**Notable quantified win:** SGLang's Triton MoE regression is now *closed* with hard numbers — 5–8× slower than `flashinfer_cutlass` on Nemotron 3 Nano FP8 at TP8 (3.1→19.8 ms at batch 16).

---

## 5. Layer Positioning

| Layer | Project | Core Role | Differentiation |
|---|---|---|---|
| **Serving engine (datacenter)** | vLLM, SGLang | High-throughput multi-tenant inference; Rust frontends approaching default | vLLM = quant + KV breadth; SGLang = hardware portability + control-plane gRPC |
| **Local runtime** | llama.cpp, Ollama | Single-node/edge inference; broad backend coverage | llama.cpp = maximal backend plurality; Ollama = ergonomics + MLX/Apple focus |
| **LLM gateway** | LiteLLM | Cross-provider routing, budgets, keys, observability | Moving from request-router → **declarative fleet control plane** |
| **Training / fine-tuning** | Unsloth | LoRA/GRPO/DPO/ORPO + GGUF export | Only project in the set with a training loop; export pipeline being reworked |

**Overlap note:** SGLang's Rust server stack (gRPC health, KV-event streaming, proto-versioning) is beginning to overlap with LiteLLM's observability surface. The sgl-router loopback RFC (#55024) suggests SGLang intends to serve as its own gateway for `llm-d`-style deployments — a **potential collision with LiteLLM's positioning**.

---

## 6. Trend Signals

**1. Rust frontends are the new serving-engine battleground.**
vLLM's Rust frontend is approaching default (#68784); SGLang is shipping gRPC health/KV-event/proto-versioning in Rust. **Watch:** feature-flag parity testing before flipping defaults — chat templates, tool calls, prompt-token reuse.

**2. KV cache is becoming session-aware, not just block-managed.**
Both vLLM (session hints, request-level promotion) and SGLang (HiCache linker roadmap) are reshaping KV around agentic session semantics. **Developers should pin versions and test KV-hint behavior explicitly** — the offload API surface is in flux.

**3. Speculative decoding is the dominant local-runtime lever.**
llama.cpp (draft-context buffer sharing, #34202), Ollama (`DRAFT` model refs, #20352), and Unsloth (spec-decode crash, #22180) all touch it. **Watch:** MTP/DFlash/Eagle3 VRAM economics improving — but also the Strix Halo Vulkan crash showing spec-decode instability on AMD handhelds.

**4. Gateway is becoming a control plane.**
LiteLLM's fleet feature (declarative team/model/key reconciliation) is a category shift. **Breaking caveat:** fleet reconciliation clobbers dataplane budget edits (#55606). **Do not track LiteLLM `main`** — it is unimportable today.

**5. AMD/Apple backends are the highest-risk surfaces.**
llama.cpp Vulkan qwen4exp failures span Polaris/RDNA3/RDNA4; Unsloth's Strix Halo crash and gfx1201 detection gaps; SGLang's FP8 KV scales silently dropped across 9 model families. **Rule of thumb:** validate on target silicon, don't trust cross-fleet CI.

**6. Silent correctness failures are more dangerous than crashes.**
- LiteLLM Vertex embeddings drop N−1 vectors while billing all (#38823).
- SGLang FP8 KV scales silently ignored (#48749).
- Ollama serves corrupted blobs without verification (#20349).
- llama.cpp Vulkan IQ4_XS silently halves MUL_MAT_ID output (#34142).

**Agent/application developer action items:**
- **Pin all six projects** — every one has an active high-severity issue; none is safe to track at `main`.
- **Assert output length/shape client-side** on Vertex embeddings and FP8 KV-cache paths.
- **Gate `echo=true` + `logprobs=N`** at your gateway — single-request OOM kills SGLang servers (#56249).
- **Handle raw streamed error bytes** from Gemini/Anthropic routes — typed exceptions are not reliable (LiteLLM #43014/#57133).
- **Stage Desktop/Studio upgrades** — Unsloth's 2026.12.4→12.5 window carries two regressions.

---

*Sources: per-project digests dated 2026-12-10, covering issues/PRs updated 2026-12-09/10.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-10

## 1. Today's Highlights

No new releases landed in the last 24 hours, but activity remains high across 160 updated issues and 500 updated PRs. The dominant themes are the **Rust frontend path to default** (tracker #68784, parity roadmap #44280) and a wave of **KV cache/offload refinements** (request-level promotion #66782, session-aware hints #52113, large-page allocator #64401). Security-hardening PRs (dependencies, M-RoPE validation, MiniCPM/OpenCV input bounding) also landed in the review queue today.

## 2. Releases & Breaking Changes

None today. Two deprecation/frontend changes are in flight and worth tracking:

- **[Deprecation] `LLM(chat_template=...)` → `ChatTemplateConfig`** — offline callers will configure template defaults once instead of per-call. ([PR #73329](https://github.com/vllm-project/vllm/pull/73329))
- **[Frontend] Reject invalid Chat Completions requests before rendering** — requests lacking required fields will move from HTTP 200 to 400 per OpenAI API parity (RFC #73163). ([PR #73305](https://github.com/vllm-project/vllm/pull/73305))
- **Rust frontend becoming default** for supported configs under `vllm serve` — tracking list is being closed out. ([Issue #68784](https://github.com/vllm-project/vllm/issues/68784))

## 3. New Model & Hardware Support

- **NVFP4 K/V under SDSA decode context parallelism** — sparse decode attention previously refused NVFP4 K/V; now serves it. ([PR #72949](https://github.com/vllm-project/vllm/pull/72949))
- **CPU BF16 fallback for MXFP4 MoE without AMX** — GPT-OSS checkpoints currently fail to load on non-AMX CPUs; this PR restores functionality. ([PR #61346](https://github.com/vllm-project/vllm/pull/61346))
- **`mm_device_do_normalize` tracking** — GPU-side image rescale/normalize now covers ~40 architectures. ([Issue #72871](https://github.com/vllm-project/vllm/issues/72871))
- **Truncated video/OpenCV decode isolation** — child-process decode so malformed containers can't crash the API server. ([PR #60612](https://github.com/vllm-project/vllm/pull/60612))

## 4. Performance & Optimization

- **Qwen4-Exp QSA sparse attention on ROCm** — stop at the last selected index instead of looping over full `TOPK`-wide tiles (~2051 tokens on Qwen4-35B-A3B). ([PR #73048](https://github.com/vllm-project/vllm/pull/73048))
- **Qwen fused attention gate + block FP8 quant** — extends output-gate fusion to group-128 FP8, writes FP8 data + column-major scales directly. ([PR #72853](https://github.com/vllm-project/vllm/pull/72853))
- **Flat-index KV gather/scatter for hidden-state cache** (KV connector). ([PR #73307](https://github.com/vllm-project/vllm/pull/73307))
- **Elastic EP scale-up** — optionally load non-expert weights from disk instead of copying from a peer rank. ([PR #72490](https://github.com/vllm-project/vllm/pull/72490))
- **GLM-5.3 / `glm_moe_dsa`** — additional CUDA optimizations on top of GLM-5.2 work. ([Issue #57406](https://github.com/vllm-project/vllm/issues/57406))
- **ROCm trackers**: gfx950/MI355X Qwen3.8-Flash-Next ([#59575](https://github.com/vllm-project/vllm/issues/59575)) and gfx942 Muse Spark PTPC-FP8 ([#64018](https://github.com/vllm-project/vllm/issues/64018)).

## 5. Stability & Regressions

Ranked by severity:

1. **NaN logits + structured-output HTTP 500** — Qwen3.6-35B-A3B with DCP=2 + MTP speculative decoding; grammar rejects all tokens. Active, no fix PR yet. ([#72719](https://github.com/vllm-project/vllm/issues/72719))
2. **Extensible KV cache starves small GPUs** — ~2.7 GiB reserved on 8 GB card blocks 4B model @ 4096 ctx. ([#68184](https://github.com/vllm-project/vllm/issues/68184))
3. **Compile cache collision under torch.compile** — two engines on same node share per-rank cache dir → `CUDA driver error: invalid argument` on startup. Fix PR open. ([#73331](https://github.com/vllm-project/vllm/pull/73331))
4. **Gemma4 tool-call parser emits `<pad>` tokens** under concurrent requests; fix PR open. ([#39392](https://github.com/vllm-project/vllm/issues/39392) / [#71381](https://github.com/vllm-project/vllm/pull/71381))
5. **MCP tools without description crash `vllm serve --tool-server`** — fix PR open. ([#71381](https://github.com/vllm-project/vllm/pull/71381))
6. **Default `VLLM_MAX_STOP_STRINGS` raised 8→** — sample code hitting the previous lower bound was rejected post-hardening. ([#71380](https://github.com/vllm-project/vllm/pull/71380))
7. **DFlash spec decode slower than baseline at concurrency > 8** on Qwen3.5-35B-A3B. ([#42505](https://github.com/vllm-project/vllm/issues/42505))
8. **Security: dependency refresh** — pinned `h2`/`serde_json` and test-lockfile versions still affected in XPU/ROCm serving images. ([#72912](https://github.com/vllm-project/vllm/pull/72912))

## 6. What This Means for Application Developers

- **If you serve agentic traffic**: the KV cache stack is being reshaped around session-aware hints (#52113) and request-level promotion (#66782). These are still RFCs, but expect the KV offload API surface to evolve — pin your vLLM version and test KV-hint behavior explicitly rather than relying on defaults.
- **If you run `vllm serve`**: the Rust frontend is approaching default-readiness. Validate your frontend-specific feature flags (chat templates, tool calls, `/v1/messages` routes, prompt-token reuse) against the Rust path now, since #68784 is the signal that the rollout is imminent.
- **If you run speculation + structured output**: avoid Qwen3.6-35B-A3B + DCP=2 + MTP in production until #72719 is resolved. Batch-invariance for RL (FlashInfer kernels, #70948) is progressing but still costs throughput.
- **If you deploy on small GPUs**: verify KV cache behavior before upgrading past the extensible-KV-cache default (#68184); the reservation strategy is not backward-compatible in memory terms.
- **If you build tool-calling agents**: MCP servers that omit tool descriptions (legal per MCP) will crash `vllm serve --tool-server` today — the fix PR (#71381) is open but unmerged.

*Sources: [vllm-project/vllm](https://github.com/vllm-project/vllm) — issues and PRs updated 2026-12-09/10.*

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-10

## Today's Highlights

No releases landed in the last 24 hours, but issue and PR activity remains high across three fronts: **SGLang 1.0 hardening** ([#50045](https://github.com/sgl-project/sglang/issues/50045)) continues to dominate stability discussions, **CI reliability** is under active scrutiny with 428 comments on the CUDA coredump tracker ([#26340](https://github.com/sgl-project/sglang/issues/26340)) and 350 on the flaky-test tracker ([#42752](https://github.com/sgl-project/sglang/issues/42752)), and the **Rust server stack** is maturing rapidly with new gRPC health, KV-event streaming, and proto-versioning PRs. On the model side, Day-0 work for Qwen4-35B-A3B on Ascend and native FLUX.2-klein NVFP4 loading are the most notable in-flight items.

## Releases & Breaking Changes

None in the last 24h. However, engineers tracking upgrades should note the **SGLang 1.0 Release Tracker** ([#50045](https://github.com/sgl-project/sglang/issues/50045)): the 1.0 line is explicitly a *stability* release that replaces silent configuration fallbacks with hard errors naming the offending setting, and introduces a 1.x compatibility policy. Upgrading from 0.5.x **may require config changes** — review the linked upgrade notes before planning a migration.

## New Model & Hardware Support

- **Qwen4-35B-A3B on Ascend** — Day-0 support and optimization roadmap for Ascend 950 (`arch35`) and 910B (`arch22`), covering FP8/BF16 and MTP/non-MTP variants ([#55298](https://github.com/sgl-project/sglang/issues/55298)).
- **FLUX.2-klein NVFP4** — PR adds native loading for Black Forest Labs' Klein NVFP4 checkpoints on Blackwell; previously only `FLUX.2-dev-NVFP4` routed to the native pipeline and Klein repos fell back to diffusers ([#56006](https://github.com/sgl-project/sglang/pull/56006)).
- **VDN-H3 on ROCm** — Enables `hybrid_window_attn_h3` on AMD GPUs in eager mode; `RocmPlatform` previously rejected the backend outright, so OpenVDN's VDN-H3 could not serve on ROCm at all ([#55356](https://github.com/sgl-project/sglang/pull/55356)).
- **Kimi-K3.1 rollout support** — Indexer replay, BF16 KV, and streamed weight updates for Miles training, covering 24 of 93 layers ([#55171](https://github.com/sgl-project/sglang/pull/55171)).
- **Qwen3.8 sparse decode on SM121** — Extends QSA packed decode to TP4/TP8 layouts on GB10/DGX Spark; multi-node TP4 previously died in warmup with `unsupported SM…` ([#56782](https://github.com/sgl-project/sglang/pull/56782)).

## Performance & Optimization

- **Triton MoE regression quantified** — `--moe-runner-backend triton` on Nemotron 3 Nano FP8 at TP8 on 8×H100 decodes **5–8× slower** than `flashinfer_cutlass` (3.1 → 19.8 ms at batch 16; 5.7 → 41.3 ms at batch 128), with GSM8K unchanged. Hopper defaults to `flashinfer_cutlass`, so only explicit overrides are affected. Issue now closed ([#51626](https://github.com/sgl-project/sglang/issues/51626)).
- **GDN decode kernel vectorization** — CuTe DSL GDN decode kernel vectorized with BF16/FP16 state pool support, building on merged input-validation work ([#52095](https://github.com/sgl-project/sglang/pull/52095)).
- **DeepSeek-V4.1 DSpark fusion** — Fuses RMSNorm + MXFP8 quantization and adds zero-copy commit-KV projection, removing three overheads on the low-latency decode critical path ([#54707](https://github.com/sgl-project/sglang/pull/54707)).
- **SANA-Video cross-attention compaction** — Compacts 300 default text tokens to 64 when masks have no valid tokens beyond position 64, reducing wasted cross-attention compute ([#49469](https://github.com/sgl-project/sglang/pull/49469)).
- **Scheduler admission tuning** — Bounds DSpark admission waits to 32 eligible rounds so fitting prefills aren't starved behind a draining decode batch ([#54624](https://github.com/sgl-project/sglang/pull/54624)).
- **MoE expert batching RFC** — Proposes expert-aware decode batching for paged-experts to reduce cache contention under concurrency; hardware-agnostic across CUDA/Ascend/XPU ([#55997](https://github.com/sgl-project/sglang/issues/55997)).
- **HiCache linker roadmap** — Performance roadmap split by transfer direction (L3→L2, L2→L1, L3→L1 load-back; L1→L2/L3 backup) ([#53712](https://github.com/sgl-project/sglang/issues/53712)).

## Stability & Regressions

Ranked by severity:

1. **CUDA illegal memory access kills server under load** — Qwen3.6-35B-A3B with TP2 + `--attn-dp-size 2` + `--ep-size 2` + NEXTN crashes in `causal_conv1d_fn` (GDN prefill, breakable prefill CUDA graph); reproduced in **4 of 18 launches**. No fix PR referenced yet ([#56751](https://github.com/sgl-project/sglang/issues/56751)).
2. **Scheduler `double free or corruption` → permanent hang** — Abort inside the idle-loop invariant check (`session_held_tokens` walk); server never recovers afterward ([#42508](https://github.com/sgl-project/sglang/issues/42508)).
3. **Single-request OOM kills whole server** — One `/v1/completions` call with `echo=true, logprobs=N` on a ~2.9K-token prompt OOMs in the input-logprob chunk ([#56249](https://github.com/sgl-project/sglang/issues/56249)).
4. **FP8 KV-cache scales silently ignored** — Checkpoint scales not applied because attention is built without `quant_config`; affects GLM-4.5, Llama 4, Qwen3-MoE, GPT-OSS, HunYuan, HY3, K-EXAONE, LFM2 ([#48749](https://github.com/sgl-project/sglang/issues/48749)).
5. **Hybrid cache checkpoint bug** — At `--hybrid-cache-checkpoints-level 2`, an identical repeat restores 0 tokens when the prior request's decode crossed a Mamba tracking boundary ([#51901](https://github.com/sgl-project/sglang/issues/51901)).
6. **FA4 launch failure on GB10 (sm_121)** — Inkling2 extend fails with `CUDA_LAUNCH_INVALID_CONFIG` after a long cached prefix ([#54910](https://github.com/sgl-project/sglang/issues/54910)).
7. **W4A16 quality regression (closed/inactive)** — Qwen3.8-27B compressed-tensors W4A16 served degraded quality on 0.5.19–0.5.21 (wikitext PPL 9.98 vs 6.05 on vLLM, same checkpoint) ([#42917](https://github.com/sgl-project/sglang/issues/42917)).

CI status per the auto-updated tracker ([#17050](https://github.com/sgl-project/sglang/issues/17050)): **2 broken, 9 flaky, 921 recently fixed** as of 2026-12-10 09:20 UTC.

## What This Means for Application Developers

- **Pin your MoE backend explicitly on Hopper.** The Triton MoE path is 5–8× slower than `flashinfer_cutlass` for FP8 models at TP8; if you set `--moe-runner-backend triton` for reproducibility, benchmark before rolling out.
- **Audit FP8 KV-cache assumptions.** If you rely on checkpoint-provided FP8 KV scales ([#48749](https://github.com/sgl-project/sglang/issues/48749)), verify quality on your specific model family — the scales are currently dropped for a broad set of architectures.
- **Harden against single-request OOMs.** The `echo=true` + `logprobs=N` crash ([#56249](https://github.com/sgl-project/sglang/issues/56249)) means a single malformed client request can take down a whole server. Gate or clamp these parameters at your gateway until fixed.
- **Plan for 1.0 config errors.** Silent fallbacks are becoming hard failures in the 1.0 line ([#50045](https://github.com/sgl-project/sglang/issues/50045)) — run staging with your production configs now to surface deprecated settings.
- **Gateway integration is improving.** If you run `llm-d` or a similar external gateway, the sgl-router loopback RFC ([#55024](https://github.com/sgl-project/sglang/issues/55024)) and gRPC health/KV-event/proto-versioning PRs ([#45249](https://github.com/sgl-project/sglang/pull/45249), [#54472](https://github.com/sgl-project/sglang/pull/54472), [#56837](https://github.com/sgl-project/sglang/pull/56837)) point toward a cleaner, per-DP-rank observable serving surface in the Rust stack — worth tracking if your control plane depends on accurate liveness and cache-event signals.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-10

## 1. Today's Highlights

The Vulkan backend saw the bulk of today's activity, with a cluster of fusion optimizations landing (topk_moE register-resident expert selection, qwen4exp SIGMOID→SCALE→hc_post chain, GCN large-tile quant matmul) that together target decode throughput on both RDNA and GCN hardware. CUDA gained fused relative-position bias for Inkling 2 and a broadcast unary-mul fusion, while the HRX (ggml-hrx) backend advanced from kernel transpilation to its first elementwise op set. On the stability side, Vulkan remains noisy — the qwen4exp model continues to generate multiple correctness and device-loss reports across Polaris, RDNA3, and RDNA4.

---

## 2. Releases & Breaking Changes

Builds b13104 → b13132 shipped in the last 24h. No API or config breakage is announced, but two behavioral notes are worth flagging:

- **b13105** ([PR #34106](https://github.com/ggml-org/llama.cpp/pull/34106)): on Apple platforms, freed state blobs are now returned to the system rather than retained by libmalloc. Long agent loads with prompt cache + checkpoints previously added ~3 GB to the process footprint, exceeding `--cache-ram`; this build corrects that accounting.
- **b13115** ([PR #34076](https://github.com/ggml-org/llama.cpp/pull/34076)): CUDA/HIP now support GDN prolog fusion on non-warp32 machines — relevant if you were previously disabling that fusion manually.

---

## 3. New Model & Hardware Support

- **CUDA: Inkling 2 relative-position bias fusion** — [b13129 / PR #33726](https://github.com/ggml-org/llama.cpp/pull/33726). Fuses the rel-bias into the attention path, with grid.y capped at SM count and rel-bias built before KV stores.
- **HRX backend (experimental, Kunlun-adjacent)** — [b13132 / PR #33754](https://github.com/ggml-org/llama.cpp/pull/33754) transpiles kernels to `.loomb` bytecode at build time. [PR #34243](https://github.com/ggml-org/llama.cpp/pull/34243) follows up with the first elementwise op set (ADD/SUB/MUL/DIV/SCALE/UNARY/SWIGLU/CONCAT/PAD) needed for models larger than TinyStories-15M. Both target gfx1151/gfx1201.
- **Kunlun XPU backend (initial)** — [PR #34281](https://github.com/ggml-org/llama.cpp/pull/34281), experimental `GGML_KUNLUN` offload for FP matmul + device-resident FP KV cache.
- **Metal: BF16 `dst_type` for im2col** — [PR #34283](https://github.com/ggml-org/llama.cpp/pull/34283), gated on `GGML_METAL_HAS_BF16`.
- **Vulkan: LIGHTNING_INDEXER on non-fp16 devices** — [PR #33937](https://github.com/ggml-org/llama.cpp/pull/33937) adds an f32 tile variant so Polaris/GCN4 with RADV no longer rejects the op.
- **Vulkan: large tile for i-quant / K-quant matmul on GCN** — [b13121 / PR #33784](https://github.com/ggml-org/llama.cpp/pull/33784). 128×128 tile halves shared-memory traffic per MAC versus the 64×64 medium tile.
- **qwen4exp fused QKV fix** — [b13111 / PR #33853](https://github.com/ggml-org/llama.cpp/pull/33853). Fixes strided-view handling for full-attention layers, plus a fused-vs-separate regression test.

---

## 4. Performance & Optimization

- **Vulkan topk_moE expert selection** — [b13120 / PR #33170](https://github.com/ggml-org/llama.cpp/pull/33170). Keeps `probs[]`/`selection_probs[]` in registers; previously the argmax scan was bounded by `n_experts` (a push constant for non-power-of-two counts) so the loop never unrolled.
- **Vulkan qwen4exp hc_post recovery** — [b13122 / PR #33710](https://github.com/ggml-org/llama.cpp/pull/33710). Restores the SIGMOID→SCALE→hc_post fusion pattern after [#31028](https://github.com/ggml-org/llama.cpp/pull/31028) restructured the weights.
- **CUDA broadcast unary-mul fusion** — [PR #34286](https://github.com/ggml-org/llama.cpp/pull/34286) extends `UNARY + MUL` fusion to SILU/SIGMOID/SOFTPLUS across F32/F16/BF16.
- **Draft context shares target compute buffers** — [PR #34202](https://github.com/ggml-org/llama.cpp/pull/34202). MTP/DFlash/Eagle3/draft-model graphs now allocate in the target's buffers; the two contexts never compute simultaneously, so one buffer sized to the larger graph suffices. Directly reduces draft-context VRAM.
- **MoE cache direct I/O on macOS** — [PR #34226](https://github.com/ggml-org/llama.cpp/pull/34226). Widens the `F_NOCACHE` reader from iOS-only to macOS; previously Macs read uploaded experts via mmap, which degrades badly once experts exceed RAM.
- **Layer-wise prefill for host MoE experts** — [PR #33946](https://github.com/ggml-org/llama.cpp/pull/33946). For `-ncmoe`/`-cmoe` setups where prefill is H2D-bandwidth-bound, computes several ubatches one layer-group at a time instead of uploading all experts per ubatch.
- **Vulkan mul_mat_vec on Mali** — [b13107 / PR #33704](https://github.com/ggml-org/llama.cpp/pull/33704). On G720 the MMVQ path is slower than dequant mul_mat_vec; this routes Mali to the latter and dequantizes once per row.

---

## 5. Stability & Regressions

Ranked by severity:

1. **CUDA illegal memory access, qwen4exp + draft-mtp depth ≥ 2** — [#33673](https://github.com/ggml-org/llama.cpp/issues/33673), MTP replay path. No fix PR referenced.
2. **CUDA illegal memory access on ~20K-token prefill, Qwen4-35B-A3B, `-fa on`** — [#33871](https://github.com/ggml-org/llama.cpp/issues/33871). `-fa off` is a workaround. Windows/CUDA 13.5 prebuilt.
3. **CUDA graphs hang GPU channel on RTX 5090 Laptop / sm_120** — [#27330](https://github.com/ggml-org/llama.cpp/issues/27330). `GGML_CUDA_DISABLE_GRAPHS=1` is a complete workaround; issue predates today but has ongoing activity.
4. **Vulkan `ErrorDeviceLost`** — [#30010](https://github.com/ggml-org/llama.cpp/issues/30010), RX 7900 XTX; 26 comments and still unconfirmed.
5. **Vulkan qwen4exp outputs `/` spam on multi-GPU Polaris10 (7× RX 580, split-mode=layer)** — [#33862](https://github.com/ggml-org/llama.cpp/issues/33862). Reproduced on b13011 and b13015.
6. **Vulkan qwen4exp outputs only `/` on any image request, RADV gfx1201** — [#34251](https://github.com/ggml-org/llama.cpp/issues/34251), closed same day.
7. **Vulkan integer dot product halves IQ4_XS MUL_MAT_ID output on gfx906 (Vega 20)** — [#34142](https://github.com/ggml-org/llama.cpp/issues/34142). Silent numerical corruption; Q5_K unaffected.
8. **HIP flash attention NaN/wrong values, head size 256, GQA 8, RDNA3** — [#34186](https://github.com/ggml-org/llama.cpp/issues/34186), ROCm 7.2.1.
9. **Metal granite-4.0-1b garbage output at 24+ token prompts** — [#33854](https://github.com/ggml-org/llama.cpp/issues/33854), M1; block 3 on GPU is the trigger, CPU path is correct.
10. **RPC `SUPPORTS_OP` prefetch skipped for decode graphs** — [#34266](https://github.com/ggml-org/llama.cpp/issues/34266). Every new prompt length costs ~30 blocking round trips. Reported against b13056, same path in b13132.
11. **Vulkan RX 580 command submission failure** — [#34033](https://github.com/ggml-org/llama.cpp/issues/34033), attributed to increased memory usage in recent builds.
12. **Vulkan Strix Halo: idle weights evicted from device-local memory within ~1.5s** — [#32124](https://github.com/ggml-org/llama.cpp/issues/32124). Ping keep-alive ineffective.

Closed as fixed/confirmed today: **#23268** (speculative decoding intermittent timeout), **#33687** (CUDA 13.1 mmq "invalid argument" on sm_86/89 — b12919 works), **#32910** (Inkling-2-Mini CUDA0 buffer over-allocation), **#33603** (HIP ~19% prompt-processing regression on gfx1151 since [#31617](https://github.com/ggml-org/llama.cpp/pull/31617)).

---

## 6. What This Means for Application Developers

- **Draft-context VRAM reclaim is the headline for agent builders.** [PR #34202](https://github.com/ggml-org/llama.cpp/pull/34202) shares compute buffers between draft and target contexts — if you run MTP/DFlash/Eagle3 speculative decoding alongside long-context agents, this frees memory you may currently be spending on duplicated graph allocations.
- **The Apple memory accounting fix in b13105 matters for long-running agents.** The ~3 GB leak past `--cache-ram` on prompt-cache-heavy workloads was a real operational hazard; upgrade if you run llama-server on macOS with checkpointing enabled.
- **Host-MoE prefill is being addressed directly** ([#33946](https://github.com/ggml-org/llama.cpp/pull/33946)) for `-ncmoe`/`-cmoe` deployments. If your agent routes large prompts to a host-resident-expert model, layer-wise prefill should reduce the H2D bandwidth wall without forcing smaller ubatches.
- **Vulkan + qwen4exp remains the highest-risk combination** in this snapshot: multiple distinct correctness failures (#33862, #34251, #34142) span Polaris, RDNA3, and RDNA4. If you serve qwen4exp on Vulkan, pin a known-good build and validate outputs on your target silicon rather than trusting CI across the fleet.
- **RPC decode-graph prefetch (#34266)** is worth watching if you use distributed RPC inference with variable prompt lengths — ~30 blocking round trips per new length is a latency tax on agent workloads with mixed context sizes.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-10

## 1. Today's Highlights

No releases in the last 24h, but activity is heavy on two fronts: MLX runner optimization for Qwen4/3.8 (a large batched-serving effort split across PRs #20296, #20339–#20343) and correctness/stability fixes around tool-call parsing, blob verification, and scheduler memory accounting. Two parser bugs (Qwen NUL handling, Ministral tab indentation) and one silent-corruption bug (unverified blobs on load) are the most notable reliability items, with fix PRs open for the first two.

## 2. Releases & Breaking Changes

None in the last 24h. Note one behavioral change in flight: PR #15208 (now closed) injected `stream_options.include_usage` into proxied OpenAI-compatible streaming requests — worth tracking if you depend on raw passthrough of cloud streaming options.

- https://github.com/ollama/ollama/pull/15208

## 3. New Model & Hardware Support

- **`DRAFT` model references** — PR #20352 lets `DRAFT` accept model references (e.g. `hf.co/...`) instead of only local GGUF paths, addressing #20348. This unblocks community drafter + community GGUF target combinations for speculative decoding. Documentation for `DRAFT` is still a gap (#20348).
  - https://github.com/ollama/ollama/pull/20352 | https://github.com/ollama/ollama/issues/20348
- **OpenVINO on Intel** — long-standing feature request (#2169, 96 👍) still open; asks for automatic OpenVINO default on Intel CPUs/GPUs.
  - https://github.com/ollama/ollama/issues/2169
- **MLX Qwen4 / Qwen3.8 flash-next kernels** — a cluster of PRs adds MXFP8 projection kernels (#20339), MoE routed-expert Metal kernels (#20340), QSA fused sparse attention (#20342), and off-thread PLE row staging (#20343).
  - https://github.com/ollama/ollama/pull/20339 | https://github.com/ollama/ollama/pull/20340 | https://github.com/ollama/ollama/pull/20342 | https://github.com/ollama/ollama/pull/20343

## 4. Performance & Optimization

- **Batched MLX serving for Qwen4/3.8** — PR #20296 packs multiple requests per verification forward instead of padding to the widest round, with rolled-back requests replaying recurrent state from a single conv window.
  - https://github.com/ollama/ollama/pull/20296
- **`--fit` free-VRAM target** — #20114 reports a fixed 1024 MiB reservation (25% of a 4 GB card) pushing layers to CPU even when the model fits; forcing full GPU placement is ~1.6× faster. No fix PR yet.
  - https://github.com/ollama/ollama/issues/20114
- **Scheduler lock scope** — PR #20315 releases `loadedMu` during model metadata load and runner creation, avoiding global stalls on `llm.LoadModel`, VRAM prediction, and `mlxrunner.NewClient`.
  - https://github.com/ollama/ollama/pull/20315
- **Stream failure surfacing** — PR #20107 returns llama-server SSE errors to callers and treats early stream close as failure.
  - https://github.com/ollama/ollama/pull/20107

## 5. Stability & Regressions (by severity)

1. **Silent blob corruption on load** (#20349) — `loadModel`/`scheduleRunner` never verify blob digests, so a corrupted-in-place or copied blob serves wrong output silently. Fix PR #20350 open.
   - https://github.com/ollama/ollama/issues/20349 | https://github.com/ollama/ollama/pull/20350
2. **Windows ROCm GPU hang / TDR / BSOD** (#20292) — speculative decoding (draft/MTP) with `num_ctx >= 128k` on gfx1151; runner exits `0xc0000409`. Ongoing, no fix PR.
   - https://github.com/ollama/ollama/issues/20292
3. **Qwen tool-call parsing failures** — NUL (U+0000) in arguments rejects the entire response (#20319); Ministral tab-indented edits produce HTTP 500 (#20266). Fix PR #20320 open for the NUL case.
   - https://github.com/ollama/ollama/issues/20319 | https://github.com/ollama/ollama/pull/20320 | https://github.com/ollama/ollama/issues/20266
4. **Scheduler over-prediction on Strix Halo** (#20334) — second model evicts a resident model that fits, despite `system_limited=false` and correct available-memory accounting.
   - https://github.com/ollama/ollama/issues/20334
5. **MLX Qwen4 crashes past `indexer_budget`** (#20173, closed) — prompts >~2048 tokens crash the MLX runner; the related inkling-2-mini M2 Pro kernel load panic (#19900) is also closed.
   - https://github.com/ollama/ollama/issues/20173 | https://github.com/ollama/ollama/issues/19900
6. **`ollama launch` gateway/sticky config issues** — Codex config left pointing at a stopped local gateway (#20121); successive Hermes launches hang restarting a foreground gateway (#20288).
   - https://github.com/ollama/ollama/issues/20121 | https://github.com/ollama/ollama/issues/20288

## 6. What This Means for Application Developers

- **Tool-calling agents on Qwen/Ministral:** if you emit code edits with tab indentation or binary/NUL bytes in arguments, expect hard failures (HTTP 500) until #20320 and related parser hardening land. Validate model output before executing edits.
- **Speculative decoding gets more flexible:** once #20352 merges, you can attach community drafters via model references rather than shipping local GGUFs — worth planning for latency-sensitive setups.
- **Streaming reliability:** errors that previously manifested as silent truncation will surface as explicit failures after #20107/#20109, so handle `io.ErrUnexpectedEOF`-style errors in client code.
- **Small-GPU users:** the `--fit` reservation behavior (#20114) means 4 GB cards may silently run partially on CPU; if you control deployment, pin full-GPU placement where VRAM allows.
- **Integrity:** until #20350 lands, treat locally modified/copied blobs as untrusted — re-pull rather than trusting cached weights.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-10

## 1. Today's Highlights

LiteLLM shipped a burst of patch releases (v1.112.4, v1.113.1, v1.114.0-rc.1, and LTS v1.108.29) with cosign-verifiable images, but `main` is currently **broken at import time** — a bad module path from PR #50075 prevents the proxy from starting, and CI is blocked across open PRs until #57750 lands (a revert, #57754, is also open). Meanwhile a new **control-plane "fleet" feature** (desired-state reconciliation of teams/models/keys across dataplanes) is advancing rapidly, with several stacked PRs landing today.

## 2. Releases & Breaking Changes

- **v1.112.4, v1.113.1, v1.114.0-rc.1, v1.108.29 (LTS)** — all published in the last 24h. Images are cosign-verifiable against the `project-releaser` workflow identity. The `lts` tag now tracks the newest LTS patch ([#releases](https://github.com/BerriAI/litellm/releases)).
- **Fleet control plane is breaking** — PR [#55606](https://github.com/BerriAI/litellm/pull/55606) notes that fleet-applied team budgets will overwrite dataplane edits on reconciliation (restoring `max_budget`/`budget_duration`). Stacked key-limits PR [#55616](https://github.com/BerriAI/litellm/pull/55616) depends on it.
- **`main` does not import** — [#57750](https://github.com/BerriAI/litellm/pull/57750) fixes a bad import path introduced by #50075; [revert #57754](https://github.com/BerriAI/litellm/pull/57754) is open as an alternative. Do not build from `main` until one merges.

## 3. New Model & Hardware Support

- **GitHub Copilot Gemini models**: `max_input_tokens` corrected from 200K → 1,048,576 (1M) for `gemini-4-*`/`gemini-3.x-flash` entries in the cost map ([#56278](https://github.com/BerriAI/litellm/pull/56278)).
- **Bedrock Responses API bridge**: OpenAI-param passthrough for tools (`tool_choice: auto/required`, `parallel_tool_calls`, `json_object`) now emits the shape Bedrock expects instead of 400ing ([#57724](https://github.com/BerriAI/litellm/pull/57724)).
- **Vertex Anthropic prompt caching**: PR [#31898](https://github.com/BerriAI/litellm/pull/31898) pins cached prompts with a session-affinity header on Vertex.
- **Redis rotated-password refresh**: opt-in `password_refresh` re-reads a rotated secret without a proxy restart ([#57714](https://github.com/BerriAI/litellm/pull/57714)).

## 4. Performance & Optimization

- **`least_busy` routing starvation fixed** (closed): traffic to some deployments decayed to zero under load balancing ([#25323](https://github.com/BerriAI/litellm/issues/25323)).
- **Streaming cancellation regression fixed** (closed): since 1.107.0, client disconnects before the first chunk no longer canceled upstream work; caused by `_aread_first_chunk` reading before returning the stream ([#51393](https://github.com/BerriAI/litellm/issues/51393)).
- **Parallel-request slot leak fixed** (closed): client-disconnect cleanup skipped the legacy limiter under `LEGACY_MULTI_INSTANCE` ([#50885](https://github.com/BerriAI/litellm/issues/50885)).
- **Redis `max_parallel_requests` still unreliable with the Anthropic adapter** — counter monotonically increases when clients abort `/v1/messages` mid-stream, eventually rejecting all traffic ([#27955](https://github.com/BerriAI/litellm/issues/27955)). No fix PR yet; high impact for Anthropic-heavy proxies.

## 5. Stability & Regressions

Ranked by severity:

1. **`main` unimportable / CI red** — proxy cannot start on `main` since #50075 merged; every open PR blocked. Fix in [#57750](https://github.com/BerriAI/litellm/pull/57750), revert in [#57754](https://github.com/BerriAI/litellm/pull/57754). *(Critical)*
2. **Vertex embeddings silently drop N−1 vectors** — list input on `vertex_ai/` returns one embedding but bills all inputs; HTTP 200, so callers lose data silently ([#38823](https://github.com/BerriAI/litellm/issues/38823)). *(High — correctness + billing)*
3. **Gemini streamed errors bypass exception mapping** — raw `b'{"error":...}'` bytes returned; a 429 wrapped in a 503 is reported as 503, and `ContextWindowExceededError` is never raised ([#43014](https://github.com/BerriAI/litellm/issues/43014), [#57133](https://github.com/BerriAI/litellm/issues/57133)). *(High)*
4. **Anthropic adapter parallel-request leak** — see §4 ([#27955](https://github.com/BerriAI/litellm/issues/27955)). *(High for Anthropic)*
5. **Budget-window test fails outside UTC** — naive datetimes resolved against host timezone ([#56174](https://github.com/BerriAI/litellm/issues/56174), closed).
6. **MCP `/mcp` endpoint misparses `SERVER_ROOT_PATH`** as a scoped server name, returning 0 tools under Helm ([#32142](https://github.com/BerriAI/litellm/issues/32142)).
7. **Claude Code + Copilot**: `safeguards` field forwarded and rejected with 400 by Copilot's `/v1/messages` ([#57184](https://github.com/BerriAI/litellm/issues/57184)); auth failure reported as backend for Claude Code tutorial config ([#25427](https://github.com/BerriAI/litellm/issues/25427)).
8. **Security/hygiene**: Docker builds OpenSSL 3.5.9 from source; 3.5.10 (security patch, 2026-12-01) not picked up ([#57415](https://github.com/BerriAI/litellm/issues/57415), closed). README provider links 404 ([#56862](https://github.com/BerriAI/litellm/issues/56862), closed).
9. **`num_retries` masks real errors** — missing `tenacity` dep surfaces as "tenacity import failed" instead of the provider error ([#57689](https://github.com/BerriAI/litellm/issues/57689)).

## 6. What This Means for Application Developers

- **Do not track `main` today.** Pin to a tagged patch (v1.113.1 or LTS v1.108.29); the proxy does not import on `main` until #57750 or #57754 merges.
- **Audit Vertex embedding calls.** If you pass list inputs to `vertex_ai/` embeddings, you may be silently losing all but the first vector while paying for all of them — add a length assertion client-side until #38823 is fixed.
- **Harden streamed-error handling.** With Gemini (and other streamed routes), expect raw bytes in error bodies and mis-classified status codes; don't rely on typed exceptions (`ContextWindowExceededError`) from streamed `/v1/chat/completions`.
- **Anthropic `/v1/messages` users: watch Redis counters.** Mid-stream client cancellations leak `max_parallel_requests` slots even when configured correctly — monitor the counter and restart workers if it climbs without concurrent load.
- **MCP under a path prefix**: if you deploy behind `SERVER_ROOT_PATH`, expect zero-tool discovery until #32142 is resolved.
- **Fleet/control-plane features are landing, but read the breaking notes** — fleet reconciliation will clobber dataplane edits to budgets/durations; adopt deliberately.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-10

## 1. Today's Highlights
No new releases shipped in the last 24h, but engineering activity is heavy across the AMD/ROCm and Apple/MPS surfaces: Studio is fixing concurrent MPS bfloat16 probing that could crash the backend ([#22551](https://github.com/unslothai/unsloth/pull/22551)), while a fresh regression in `2026.12.4` injects `--spec-draft-type-k q8_0` and crashes mid-generation on Strix Halo Vulkan ([#22180](https://github.com/unslothai/unsloth/issues/22180)). On the training side, a large stacked GRPO/DPO/ORPO feature set remains in flight ([#12601](https://github.com/unslothai/unsloth/pull/12601), [#22370](https://github.com/unslothai/unsloth/pull/22370)), and GGUF LoRA merges are being reworked to avoid three 16-bit disk copies ([#22540](https://github.com/unslothai/unsloth/pull/22540)).

## 2. Releases & Breaking Changes
No new releases or documented API/config breaks in the last 24h. Notable in-flight behavior changes to watch:
- **`unsloth export` CLI contract change (in review):** `--quantization` validation now occurs *before* model load and the flag will accept multiple quants per run ([#22424](https://github.com/unslothai/unsloth/pull/22424), fixing [#22421](https://github.com/unslothai/unsloth/issues/22421)).
- **Packed-GGUF merge path rework:** `save_pretrained_gguf` on a LoRA trained from a packed GGUF base will move to a GGUF→GGUF merge, eliminating the intermediate 16-bit `.unsloth` and dense copies ([#22540](https://github.com/unslothai/unsloth/pull/22540)).
- **`load_correct_tokenizer(local_files_only=True)` fix:** resolves a lingering Hub call on the non-GGUF path ([#21969](https://github.com/unslothai/unsloth/issues/21969), closed).

## 3. New Model & Hardware Support
- **Snapdragon NPU (community):** a working llama.cpp build against the Qualcomm HTP/AdrenoCL SDKs is proposed for Unsloth Desktop; author is seeking integration guidance ([#21488](https://github.com/unslothai/unsloth/issues/21488)).
- **Intel XPU test coverage:** context-parallel compose tests now run on XPU ranks ([#22375](https://github.com/unslothai/unsloth/pull/22375), closed).
- **AMD gfx1201 visibility gap:** Desktop fails to detect Radeon AI PRO R9700 (gfx1201) in at least one report ([#22093](https://github.com/unslothai/unsloth/issues/22093)); a related Train-page VRAM accounting PR keeps iGPUs (gfx1036) out of totals and default GPU picks ([#14039](https://github.com/unslothai/unsloth/pull/14039)).
- **Qwen3.5+ tokenizer under transformers 5.x:** preserves the original `tokenizer.json` pre-tokenizer when `AutoTokenizer` mis-loads these repos as `Qwen2Tokenizer` ([#21997](https://github.com/unslothai/unsloth/pull/21997)).
- **Third-party GGUF repos with standalone ngram/Engram tables** (e.g. `ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF`) are flagged "Partial" with no Engram Table selector; closed for now ([#22460](https://github.com/unslothai/unsloth/issues/22460)).

## 4. Performance & Optimization
- **Layer-major DDP gradient accumulation now correct on Intel XPU** with `gradient_accumulation_steps > 1`; previously failed on step 1 with `RuntimeError: No backend type associated with device type cpu` ([#20493](https://github.com/unslothai/unsloth/pull/20493), closed).
- **`offload_layers` layer-major windows** can now run after the first training step; core previously skipped windows while trainers defined `on_substep_end` ([#22549](https://github.com/unslothai/unsloth/pull/22549), closed).
- **Int8 LoRA base auto-disable** when block swap packs per-block: the companion unsloth-zoo change lets `offload_layers` install on Windows where a single host buffer for all offloaded layers would not fit, packing one block at a time instead ([#22552](https://github.com/unslothai/unsloth/pull/22552)).
- **Multi-GPU GGUF decode on Windows is ~12x slower** in a user report: GPUs stay in P8 (210 MHz core / 405 MHz memory), delivering ~7–9 tok/s instead of ~90–110 ([#22281](https://github.com/unslothai/unsloth/issues/22281), open).
- **Studio idle VRAM:** a report notes non-trivial idle VRAM use from the WebView UI and Python backend on single-GPU desktops ([#21946](https://github.com/unslothai/unsloth/issues/21946)).

## 5. Stability & Regressions (ranked)
1. **Mid-generation 0xC0000005 crash on Strix Halo (gfx1151) Vulkan** — Studio 2026.12.4 injects `--spec-draft-type-k q8_0`; open with no linked fix ([#22180](https://github.com/unslothai/unsloth/issues/22180)).
2. **Qwen3-235B-A22B (UD-Q4_K_XL, 262K ctx) fails to load on v0.1.930-beta** on Windows — backend killed as "unresponsive"; regression from prior version; closed but high impact ([#22198](https://github.com/unslothai/unsloth/issues/22198)).
3. **Windows/CUDA: llama.cpp b13029-mix reports "GPU detected but cannot be used"** on RTX 3090; b12966-mix works — fallback to CPU or load refusal, no fix PR yet ([#21945](https://github.com/unslothai/unsloth/issues/21945)).
4. **Concurrent MPS bfloat16 probe could crash the macOS backend** — every `resolve_diffusion_device_target()` call ran a small Metal op during `/v1/models` polls; fix PR executes the probe once per process ([#22551](https://github.com/unslothai/unsloth/pull/22551)).
5. **`Keep multiple models loaded: Always` regression in 2026.12.5** — a model with Auto context is refused with a self-contradicting message ("needs 0.5 GB, 16.1 GB free") and the UI unloads instead ([#22358](https://github.com/unslothai/unsloth/issues/22358)).
6. **AMD unified-memory APUs (Linux): "Keep multiple models loaded" never retains a second model** beside chat; reproduced in the ROCm Studio container under rootless podman ([#20563](https://github.com/unslothai/unsloth/issues/20563)).
7. **Windows install failures and security-software interference:** `install.ps1` Authenticode HashMismatch and Kaspersky Adaptive Anomaly Control block on v0.1.925-beta ([#19908](https://github.com/unslothai/unsloth/issues/19908)); `uv` venv creation fails with `Permission denied (os error 13)` under `$HOME/.local/share/uv/python/.temp` ([#22156](https://github.com/unslothai/unsloth/issues/22156)).
8. **Export/checkpoint visibility bugs (fixes in review):** one-level merged/LoRA export folders invisible in Chat/Library/CLI/MCP ([#22426](https://github.com/unslothai/unsloth/issues/22426), fix PR [#22454](https://github.com/unslothai/unsloth/pull/22454)); checkpoints from Stop-and-Save show no loss in Export or `unsloth list-checkpoints` ([#22435](https://github.com/unslothai/unsloth/issues/22435)); `unsloth list-checkpoints` misses models trained with shipped example configs ([#22397](https://github.com/unslothai/unsloth/issues/22397)).
9. **Data pipeline correctness:** `RawTextDataLoader` joins JSONL/CSV records into one stream, so windows span documents and only one EOS is added ([#22420](https://github.com/unslothai/unsloth/issues/22420)); a single empty document makes a one-column text dataset "unknown format" ([#22400](https://github.com/unslothai/unsloth/issues/22400)).
10. **CLI/UI polish:** `/image` fails on dragged paths with spaces or apostrophes ([#22380](https://github.com/unslothai/unsloth/issues/22380)); "Regenerate title" copies a fragment of the last user message ([#22391](https://github.com/unslothai/unsloth/issues/22391)); scheduled tasks time out while the same prompt works in interactive chat ([#22100](https://github.com/unslothai/unsloth/issues/22100)).

Also closed this cycle: Qwen4 not launching in Studio ([#21397](https://github.com/unslothai/unsloth/issues/21397)) and remote-model tool calling ([#7282](https://github.com/unslothai/unsloth/issues/7282)).

## 6. What This Means for Application Developers
- **Pin or stage your Desktop/Studio upgrades.** The 2026.12.4→2026.12.5 window carries two distinct regressions (Strix Halo Vulkan crash, multi-model Auto-context refusal), and v0.1.930-beta broke a 235B-class load that previously worked. If you run GGUFs on AMD handhelds/APUs or large MoE models, hold on the last known-good build and track [#22180](https://github.com/unslothai/unsloth/issues/22180) and [#22358](https://github.com/unslothai/unsloth/issues/22358) before upgrading.
- **Export workflows will get faster and more explicit.** The multi-quant, pre-load validation in [#22424](https://github.com/unslothai/unsloth/pull/22424) and the no-16-bit-copy packed-GGUF merge in [#22540](https://github.com/unslothai/unsloth/pull/22540) reduce long, wasteful checkpoint operations — good news for CI-driven fine-tune→GGUF pipelines once merged.
- **Better serving economics on AMD/CUDA for offloaded training.** The int8 LoRA auto-disable ([#22552](https://github.com/unslothai/unsloth/pull/22552)) and layer-major `offload_layers` windows ([#22549](https://github.com/unslothai/unsloth/pull/22549)) mean more memory-constrained single-GPU setups that previously refused to load will actually train, with better per-step reuse.
- **Registry/MCP discoverability is being fixed.** If your agent stack loads models via MCP `load_model` or the CLI picker, the one-level export scan fix ([#22454](https://github.com/unslothai/unsloth/pull/22454)) restores visibility for merged/LoRA exports — audit your export folder layout ahead of that merge.
- **Watch the GRPO/DPO/ORPO stack land.** PRs [#12601](https://github.com/unslothai/unsloth/pull/12601) and [#22370](https://github.com/unslothai/unsloth/pull/22370) add rule-reward libraries, reward editors, and ZIP import/export to the Train page. If you plan preference-tuning jobs aligned with agent reward functions, this is the stack to prototype against — but note the PRs declare `regresses` in their own labels and must merge in the documented order.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*