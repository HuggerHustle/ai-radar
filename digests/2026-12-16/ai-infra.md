# AI Infrastructure Digest 2026-12-16

> Generated: 2026-12-16 09:28 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Digest
**Date: 2026-12-16 | Projects: vLLM · SGLang · llama.cpp · Ollama · LiteLLM · Unsloth**

---

## 1. Ecosystem Overview

Today's activity confirms a market that has split cleanly into **three maturity tiers**: production serving engines (vLLM, SGLang) competing on KV-cache tiering and disaggregation; local/edge runtimes (llama.cpp, Ollama, Unsloth) fighting backend correctness and post-update regressions; and the gateway layer (LiteLLM) hardening MCP tooling at the cost of visible stability debt. **No project shipped a formal release** except Unsloth (v0.1.935-beta) and llama.cpp (rolling builds b13345–b13361) — a signal that the ecosystem is in a consolidation/stabilization phase rather than a feature-landing sprint. The dominant engineering theme is **memory hierarchy**: KV offloading (vLLM tiering/HiSparse, SGLang HiCache/Mooncake, llama.cpp prompt-cache pooled transfers), MXFP4/NVFP4 KV quantization (SGLang gfx950, vLLM SM90), and VRAM accounting corrections (Ollama, Unsloth, llama.cpp SYCL). Meanwhile, **agent-facing correctness** — tool-call parsing, stream flushing, MCP latency — emerged as the most user-impacting bug class across Ollama, LiteLLM, and SGLang.

---

## 2. Activity Comparison

| Project | Layer | Issues Activity | PR Activity | Release Status | Dominant Signal |
|---|---|---|---|---|---|
| **vLLM** | Serving engine (server/GPU) | High — batch invariance tracker (#27433, 111 comments), long-stale OOMs | High — KV tiering, Rust frontend parity, MoE fusions; ~15+ PRs referenced | None (24h) | KV offload infrastructure + Rust frontend parity |
| **SGLang** | Serving engine (server/GPU/NPU) | Very high — flaky CI tracker #42752 (486 comments); 2 new P1 correctness bugs today | Very high — AMD/NVIDIA kernels, PD disaggregation, Rust API stack landed | None (24h) | CI health + AMD gfx950/1250 optimization |
| **llama.cpp** | Local runtime (multi-backend) | High — 12 ranked regressions, 3 SYCL/Vulkan blockers | High — 8 landed builds, ~10 open perf PRs | Rolling builds b13345–b13361 | Vulkan FP8 + CUDA MoE decode fusions |
| **Ollama** | Local runtime (desktop/server) | Moderate — auto-start #162 (122 👍), VRAM over-prediction #19463 | Moderate — 3 parser-flush PRs, CUDA MoE kernels #20563 | None (24h) | Anthropic endpoint hardening + tool-parser correctness |
| **LiteLLM** | Gateway/proxy | Very high — 10 ranked P1/P2 issues; cost-accounting cluster | Very high — large MCP fix stack (#58332, #58550, #58724) | None (24h); 2 breaking PRs pending | MCP gateway latency regressions |
| **Unsloth** | Training/fine-tuning (+ local inference) | Moderate — performance-regression cluster (5 issues) | Moderate — Studio UX batch, DeepSeek-V4.1 support | **v0.1.935-beta** | DeepSeek-V4.1-Flash + post-update speed collapse |

**Reading the table:** SGLang and LiteLLM show the highest *churn* (fix-stack velocity), vLLM and llama.cpp the highest *engineering depth* (infrastructure + backend work), Ollama and Unsloth the highest *user-visible regression pressure*.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **Qwen4 / Qwen3.5 hybrids (MTP, MoE)** | Issue #62556 (graph capture tuning) | PR #55496 (router fast paths) | PR #34791 (draft vocab), #34117 (drafter bug) | **PR #20563** (CUDA MoE kernels) | Regression cluster (#22854, #23140) |
| **DeepSeek-V4/V4.1** | — | PR #58730 (Rust thinking-mode) | — | — | **v0.1.935-beta** (MoE+engram offload) |
| **Nemotron 3.5 ASR / Shortcut FP8** | **PR #74891, #47455** | — | — | — | — |
| **Kimi-K3.1 (MXFP4 latent KV)** | — | **PR #54690** (gfx950, ~39% KV reduction) | — | — | — |
| **GLM-5.x / DeepSeek-V3 (HiCache)** | — | **PR #48340** (direct_kernel IO) | — | — | — |
| **Isaac (SigLIP2 vision)** | **PR #74911** (CUDA graph) | — | — | — | — |
| **SAM3 / Zonos3-Mini** | — | — | — | — | **PR #23876**, issue #18234 |
| **Ascend NPU support** | — | **PR #51878, #51708** (Paged Experts, NextN) | — | — | — |

**Who's ahead:**
- **SGLang** leads on **hardware breadth** (AMD gfx950/gfx1250 TLX GEMM, Ascend NPU, MXFP4 KV) and **long-context MoE serving** (Kimi-K3.1, DeepSeek-V3).
- **vLLM** leads on **frontier model landing speed** (Nemotron 3.5 ASR, Isaac, Phi4Flash) and **quantization backend strategy** (bitsandbytes/GGUF moving out-of-tree to reduce core maintenance).
- **llama.cpp** leads on **converter/GGUF ecosystem readiness** (Qwen4 DFlash, POWER9) but its Qwen4 MTP drafter bug (#34117) means builds before b13077 silently discard a ~56% decode gain — a real deployment hazard.
- **Unsloth** is the only project to ship a **named frontier model today** (DeepSeek-V4.1-Flash-1214), but the surrounding runtime is unstable.
- **Ollama** is lagging on model parity (Vulkan correctness unresolved since #16281), betting on **CUDA MoE kernel parity** for Qwen3.5/4 instead.

---

## 4. Performance Frontier

Optimization effort is concentrated in **six clusters**, ranked by today's activity density:

| Cluster | Most Active Work | Concrete Numbers |
|---|---|---|
| **KV cache / offloading** | vLLM tiering hot-path (#73995), batched manager lookups (#74370), HiSparse eviction ordering (#74529); SGLang HiCache `direct_kernel` (#48340), L3 prefetch bug (#45989); llama.cpp prompt-cache pinned-memory pool (#34886) | vLLM batch lookups reduce per-key cascades; SGLang MLA HiCache showed **44.6–66.6% throughput loss at 80% hit rate** (#44656) — hit rate ≠ performance |
| **Quantization** | vLLM NVFP4 DeepGEMM Mega MoE on SM90 (#69767); SGLang MXFP8 DeepEP dispatch (#58403), MXFP4 latent KV (~39% reduction); llama.cpp **Vulkan native FP8** (b13345) | llama.cpp Vulkan scalar FA: **1.76–2.20x** on RDNA1/RADV |
| **Distributed serving / EP** | vLLM elastic EP RFC closed (#20323), TP MoE collectives via torch.compile (#29139); SGLang PD disaggregation roadmap (#58699), Rust API stack | PD abort/NIXL hangs remain the top disaggregation risk |
| **Kernel fusion** | vLLM Inkling2 Mega MoE (one launch/rank); llama.cpp CUDA BF16 residual fused into MMVQ/MMVF (b13361), contiguous per-expert `MUL_MAT_ID` (b13357) | Fusion work targets **decode-path per-token cost** on MoE models |
| **Cold-start / weight loading** | vLLM multimodal encoder `torch.compile` **deprecation** (#74909); SGLang NFS/Lustre checkpoint prefetch (#37806) | Encoder compile costs **8–23s cold-start per model**; GLM-5.2-FP8 704 GiB from Lustre: **>20 min** default load |
| **Gateway-level latency** | LiteLLM MCP gateway: slow-server isolation (#58332), cancellation propagation (#58696), pagination (#58702, #58724) | Slow MCP server added **~10s** to unrelated tool calls; `tools/list` blocked **18–50s** post-v1.108.0 |

**Notable asymmetry:** serving engines are optimizing *memory hierarchy*; local runtimes are still fixing *basic backend correctness*; the gateway is optimizing *network/tool-call latency*. These are three different optimization frontiers — don't benchmark across them.

---

## 5. Layer Positioning

```
┌─────────────────────────────────────────────────────────────────┐
│  GATEWAY / ROUTING          LiteLLM                              │
│                             (provider abstraction, MCP, budgets, │
│                              cost tracking, Anthropic-compat)    │
├─────────────────────────────────────────────────────────────────┤
│  SERVING ENGINES            vLLM          │  SGLang             │
│  (datacenter/GPU)           - Paged attn  │  - Radix tree cache │
│                             - Rust frontend│ - PD disaggregation│
│                             - Broadest    │ - Deepest AMD/NPU  │
│                               model support│   kernel work      │
├─────────────────────────────────────────────────────────────────┤
│  LOCAL RUNTIMES             llama.cpp     │  Ollama             │
│  (edge/desktop/multi-HW)    - Multi-backend│ - Desktop UX      │
│                             - GGUF format  │ - Anthropic-compat │
│                             - Rolling rel. │ - Vulkan gap       │
├─────────────────────────────────────────────────────────────────┤
│  TRAINING / FINE-TUNING     Unsloth                              │
│  (+ local inference)        (LoRA, DeepSeek-V4.1, Studio,        │
│                              browsers/tools, GGUF export)        │
└─────────────────────────────────────────────────────────────────┘
```

**Key differentiators:**
- **vLLM vs SGLang** (same layer): vLLM optimizes for **model breadth + stable APIs** (Rust frontend, OpenAI-compat config UX); SGLang optimizes for **hardware depth + disaggregated serving** (AMD/NPU, PD, HiCache). Choose vLLM for fastest model onboarding; SGLang for AMD/ascend or PD topologies.
- **llama.cpp vs Ollama** (same layer): llama.cpp is the **engine and format authority** (GGUF, Vulkan FP8, 12 backends); Ollama is the **distribution and UX layer** (desktop, Anthropic endpoint, tool parsers). Ollama's bugs today are almost all parser/VRAM-accounting, not kernel — it inherits kernels, owns semantics.
- **Unsloth straddles layers**: it is a **fine-tuning framework that also ships a local inference runtime** (Studio). Its stability issue (#22854) is an inference-runtime regression, not a training one — a reminder that fine-tuning stacks now carry serving risk.
- **LiteLLM is orthogonal** — it sits above all of them, and its failure modes (cost over/under-tracking, MCP stalls) are **billing and reliability** risks, not throughput risks.

---

## 6. Trend Signals & What to Watch

### Trend 1: The KV cache is being tiered like a database buffer pool
vLLM (L2+L3 tiering, HiSparse, NIXL), SGLang (HiCache L2/L3, Mooncake, `direct_kernel`), and llama.cpp (pinned-memory pool for prompt-cache state) are all independently converging on multi-tier KV. **Watch:** SGLang's own benchmark (#44656) shows an 80% cache-hit rate can still cost 44–66% throughput on MLA — **prefix-cache hit rate is no longer a sufficient SLO metric**. Expect "effective KV throughput" to become a first-class dashboard metric in 2027.

### Trend 2: Quantization is moving into the KV cache, not just the weights
MXFP4 latent KV (SGLang, ~39% reduction), NVFP4 DeepGEMM MoE (vLLM SM90), Vulkan FP8 (llama.cpp), and the Qwen4 exact-recall regression from q8_0 KV (#34698) all point the same direction. **Watch:** correctness regressions concentrate in KV-quantized paths — validate exact-recall before adopting any `--kv-cache-dtype`.

### Trend 3: Tool-call parsing is the new "HTTP 500" of the agent era
Ollama (3 flush PRs, NUL-byte rejection, Qwen3.6 500s), SGLang (silent parser drops #58652), and LiteLLM (tool definitions silently stripped #48145) all show **silent or hard-failing tool-call paths**. **For agent developers:** sanitize tool args on ingress, test streaming vs non-streaming parity, and never combine `response_format` + `tools` on Ollama.

### Trend 4: MCP gateway latency is a production risk, not a preview
LiteLLM's `tools/list` **18–50s stall** post-v1.108.0, slow-server cross-contamination (~10s), and 30s dead-stream waits are measured production impacts. **Watch:** if you route agents through LiteLLM MCP, pin the version and add a circuit breaker per MCP server until the fix stack (#58332/#58550/#58724) lands.

### Trend 5: Local-runtime releases are now supply-chain events
Unsloth's v0.1.933/934 bundled llama.cpp runtime caused **widespread decode collapse** on Windows/RDNA/ROCm — a fine-tuning tool shipping a serving regression. Ollama's VRAM over-prediction (#19463) silently evicts `keep_alive=-1` runners. **Decision-maker takeaway:** treat bundled llama.cpp revisions in downstream products as pinned dependencies with their own regression tests; never auto-upgrade on a beta channel in production.

### Trend 6: A clean split on breaking-change discipline
vLLM (bitsandbytes/GGUF out-of-tree, `mm_encoder` compile deprecation), LiteLLM (`/health/drain` auth, budget holds ≥1 token/byte) are **declaring breaking changes with migration notes**. SGLang and llama.cpp ship behavioral fixes without version-numbered breaking changes (e.g., llama.cpp b13359 now *refuses* configs it previously accepted). **Watch:** if you depend on a serving engine's config surface, track PRs — not just releases — for behavioral changes.

### Trend 7: Disaggregation is entering its "hard bugs" era
SGLang's PD abort/NIXL worker hang (#44369), HiCache `buffer_only` prefill OOM (#45989), and deferred decode KV allocation roadmap (#58699) mark the transition from PD *demo* to PD *operations*. **Watch:** PD deployments need request-level abort/timeout handling that most frameworks don't yet provide out of the box.

---

### Watchlist for Agent/Application Developers (Priority Order)
1. **Pin before upgrading** — Unsloth (llama.cpp bundle), LiteLLM (MCP), Ollama (hybrid VRAM).
2. **Instrument effective KV throughput**, not just hit rate — SGLang MLA benchmarks are a leading indicator for all serving engines.
3. **Validate tool-call streaming/non-streaming parity** end-to-end if you touch Ollama, SGLang, or LiteLLM MCP.
4. **Cross-check cost dashboards against invoices** — LiteLLM has 4+ independent cost-tracking bugs open.
5. **Audit Anthropic-compat credential forwarding** — LiteLLM #42172 may leak client OAuth tokens upstream; the endpoint is under active rework on both LiteLLM and Ollama.
6. **Deprioritize `torch.compile` for vision encoders** on vLLM — the deprecation is a net cold-start win (8–23s/model), important for scale-to-zero.

---

*Report generated from 2026-12-16 project digests. No project shipped a GA release today; the ecosystem signal is consolidation, KV-memory hierarchy work, and agent-correctness debt across the local/gateway tiers.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-16

## 1. Today's Highlights

Activity today is dominated by KV-cache offloading infrastructure (tiering, HiSparse, NIXL connectors) and Rust frontend feature-parity work, with several stacked PRs progressing through review. On the bug side, a long-standing MNNVL reduce-scatter CI failure has a fix (PR #74912), and a multimodal video-metadata loss on partial processor-cache hits is being patched (PR #74448). Notably, a deprecation PR proposes removing `torch.compile` for multimodal vision encoders, citing 8–23s cold-start latency per model.

## 2. Releases & Breaking Changes

- No new releases in the last 24h.
- **Deprecation proposed:** [`CompilationConfig.compile_mm_encoder`](https://github.com/vllm-project/vllm/pull/74909) — `torch.compile` for multimodal encoders slated for removal due to fragile startup and high maintenance cost. If you rely on compiled ViT encoders, expect a config change.
- **[CLOSED] Quantization backend migration:** [RFC #39583](https://github.com/vllm-project/vllm/issues/39583) — bitsandbytes and GGUF support moving to an out-of-tree plugin (~0.5% and ~0.1% usage respectively). Users of these formats should plan for plugin-based installation.
- **[Closed] Elastic Expert Parallelism RFC** [#20323](https://github.com/vllm-project/vllm/issues/20323) closed — dynamic EP scaling may land via a different vehicle; watch this space.

## 3. New Model & Hardware Support

- **Nemotron 3.5 ASR Streaming** (`nemotron-3.5-asr-streaming-0.6b`): [feature request #47455](https://github.com/vllm-project/vllm/issues/47455) — 600M multilingual streaming ASR model, OpenMDW-1.1.
- **Nemotron Shortcut FP8 indexer** (`float8_e4m3fn` SDSA): [PR #74891](https://github.com/vllm-project/vllm/pull/74891) (depends on #74061).
- **Isaac (`IsaacForConditionalGeneration`)** encoder CUDA graph support added: [PR #74911](https://github.com/vllm-project/vllm/pull/74911) — SigLIP2 vision tower + MLP projector.
- **Phi4Flash V1 port** remains open: [issue #23957](https://github.com/vllm-project/vllm/issues/23957).
- **riscv64 platform gating**: [PR #36981](https://github.com/vllm-project/vllm/pull/36981) makes `pip install` work on riscv64 by gating deps without wheels (`numba`, `outlines`, etc.).

## 4. Performance & Optimization

- **Batch invariance** tracker [#27433](https://github.com/vllm-project/vllm/issues/27433) (111 comments, 24 👍) — deterministic inference work continues; still open.
- **Inkling2 NVFP4 DeepGEMM Mega MoE on SM90**: [PR #69767](https://github.com/vllm-project/vllm/pull/69767) — fuses token alignment, activation, and combination into one launch per rank, replacing two Humming GEMMs plus standalone kernels.
- **Rust frontend multimodal preprocessing coalescing**: [PR #73990](https://github.com/vllm-project/vllm/pull/73990) — dedupes concurrent identical media items.
- **KV Offload tiering hot-path**: [PR #73995](https://github.com/vllm-project/vllm/pull/73995) reduces `TieringOffloadingManager`/FS-tier scheduler overhead after L2+L3 offloading showed wall-time degradation (#58804).
- **Batched manager lookups** over ordered key slices: [PR #74370](https://github.com/vllm-project/vllm/pull/74370) — one lookup per chunk instead of per-key cascade walks.
- **CUDA graph capture size discussion** [#62556](https://github.com/vllm-project/vllm/issues/62556) — Qwen3.8-Flash-Next B300 recipe leaves captures at 1,024 tokens, forcing eager prefill/mixed steps; raising capture sizes yields significant GDN speedups.
- **TP MoE collectives via torch.compile pass**: [issue #29139](https://github.com/vllm-project/vllm/issues/29139) — eliminate redundant MoE work in tensor-parallel case.

## 5. Stability & Regressions

Ranked by severity:

1. **[Fix available] MNNVL reduce-scatter CI failure** — [PR #74912](https://github.com/vllm-project/vllm/pull/74912) fixes missing `symm_mem_group` fixture attribute; test has failed on every run since #69006 merged.
2. **TP=2 deadlock on dual AMD R9700 (gfx1201/RDNA4)**: [issue #40980](https://github.com/vllm-project/vllm/issues/40980) — GPUs spin at 100%, inference blocked. ROCm 7.2.1, RCCL 2.27.7.
3. **Qwen3.5 GDN kernel CUDA illegal memory access** on H200: [issue #34948](https://github.com/vllm-project/vllm/issues/34948) — nightly vLLM 0.16.0rc2.
4. **[Fix available] Multimodal video metadata loss** on partial processor-cache hits: [PR #74448](https://github.com/vllm-project/vllm/pull/74448).
5. **HiSparse KV eviction ordering**: [PR #74529](https://github.com/vllm-project/vllm/pull/74529) reclaims running unpinned copies before cached prefixes.
6. **Hybrid prefix caching block dependencies**: [PR #73790](https://github.com/vllm-project/vllm/pull/73790) — independent eviction of Mamba state or sliding-window blocks can invalidate cached prefixes.
7. **Extensible KV cache overhead on 8GB GPUs** [#68184](https://github.com/vllm-project/vllm/issues/68184) — ~2.7 GiB reserved; 4B NVFP4 model fails at 4096 context on RTX 4070 Laptop.
8. **Wakeup OOM on 72B / 8×A800(40G)**: [issue #13941](https://github.com/vllm-project/vllm/issues/13941) (long-stale).
9. **Engine process hang**: [issue #17676](https://github.com/vllm-project/vllm/issues/17676) (stale, 44 comments).

## 6. What This Means for Application Developers

- **Routing/gateway builders:** Rust frontend parity is advancing fast. Pooling support is landing in the engine core client ([PR #74549](https://github.com/vllm-project/vllm/pull/74549)), and `GrpcLlm` loopback serving ([issue #71356](https://github.com/vllm-project/vllm/issues/71356)) plus forwarded prompt token IDs ([RFC #65502](https://github.com/vllm-project/vllm/issues/65502)) matter if you render/tokenize at ingress for prefix-cache-aware routing.
- **RL post-training:** Multiple trackers ([LoRA for RL #70525](https://github.com/vllm-project/vllm/issues/70525), [direct weight reload #54477](https://github.com/vllm-project/vllm/issues/54477)) aim to stop frameworks like verl, SkyRL, and TRL from patching vLLM internals. Expect a stabilizing API here.
- **Multimodal pipelines:** Watch the encoder `torch.compile` deprecation — removing it cuts cold-start by 8–23s per model, which matters for autoscaling/scale-to-zero. GPU-side resize/patchify ([#71462](https://github.com/vllm-project/vllm/issues/71462)) is progressing after normalize landed.
- **Determinism-sensitive apps:** Batch invariance work is still open — if you depend on reproducible outputs, track #27433.
- **OpenAI-compatible config UX:** [`--dump-config` proposal](https://github.com/vllm-project/vllm/issues/70265) would let you snapshot resolved serve settings to YAML — useful for reproducible deployments.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-16

## 1. Today's Highlights

No new releases shipped today; activity is dominated by a large backlog of correctness and stability work across CI, PD disaggregation, and AMD/NVIDIA kernels. The issue tracker shows several high-severity correctness bugs reported today (Mamba2 graph capture producing NaN, tool-call parser silent drops, missing metrics), alongside continued optimization PRs for AMD (gfx950/gfx1250), DeepEP MXFP8, and MoE finalize paths. CI health remains the loudest topic, with the flaky-test tracker (#42752, 486 comments) and CUDA coredump tracker (#26340) still the most active threads.

## 2. Releases & Breaking Changes

- **No releases in the last 24h.** No version bumps, deprecations, or migration notes to report.

## 3. New Model & Hardware Support

- **[NPU] Ascend Paged Experts (eager)** — Adds host-pinned expert weights with per-layer on-device slots for large MoE checkpoints exceeding single-NPU memory. [PR #51878](https://github.com/sgl-project/sglang/pull/51878)
- **[NPU] Registered target & NextN megakernel bindings** — Opt-in insertion point for Ascend providers to run full target or recurrent NextN graphs while SGLang retains scheduling/KV/sampling. [PR #51708](https://github.com/sgl-project/sglang/pull/51708)
- **[AMD] Kimi-K3.1 MXFP4 latent KV cache** (`--kv-cache-dtype mxfp4_ds_mla`) on gfx950 — reduces latent MLA KV from 656 B to 400 B per token per layer (~39% reduction). [PR #54690](https://github.com/sgl-project/sglang/pull/54690)
- **[AMD] FLUX.2 gfx1250 TLX GEMM integration** — Opt-in BF16 GEMM via `SGLANG_USE_TLX_GEMM=1`. [PR #56842](https://github.com/sgl-project/sglang/pull/56842)
- **DeepEP low-latency MXFP8 dispatch** — Wires in-kernel E4M3 + UE8M0 for `--deepep-dispatcher-output-dtype mxfp8` (previously a silent no-op on GPUs). [PR #58403](https://github.com/sgl-project/sglang/pull/58403)
- **Rust API stack** (landed, post-merge tracking) — Weight-update safety, parity fixes, shared API design. [Issue #51333](https://github.com/sgl-project/sglang/issues/51333)

## 4. Performance & Optimization

- **[AMD] Kimi-K3.1 prefill MoE with AITER `fmoe_tp_sdma` on gfx950** — fuses latent TP all-reduce with routed experts. [PR #54460](https://github.com/sgl-project/sglang/pull/54460)
- **[AMD] Kimi-K3 DSA decode/verify prologue fusion (Hyperloom)** on MI355X — collapses multiple small GEMM/Norm launches into a fused prologue. [PR #53003](https://github.com/sgl-project/sglang/pull/53003)
- **[AMD] FLUX.2 TLX GEMM** — 7.79% invocation-weighted GEMM time reduction on 256-WGP MI450. [PR #56842](https://github.com/sgl-project/sglang/pull/56842)
- **[NVIDIA] MoE finalize & router fast paths** — Deferred finalize, `moe_finalize_gate_add`, folded shared gate, tiny_gemm router (Qwen4). [PR #55496](https://github.com/sgl-project/sglang/pull/55496)
- **HiCache `direct_kernel` IO backend** on `page_row` for MLA/DSA pools (GLM-5.x, DeepSeek-V3) — removes per-(page, layer) copy descriptors. [PR #48340](https://github.com/sgl-project/sglang/pull/48340)
- **Sampling kernel: compact bounded PyTorch masks** — reduces memory after top-k/top-p/min-p filtering. [PR #56613](https://github.com/sgl-project/sglang/pull/56613)
- **Checkpoint prefetch on NFS/Lustre** — addresses pathological weight-loading times (GLM-5.2-FP8 704 GiB from Lustre: >20 min with defaults). [PR #37806](https://github.com/sgl-project/sglang/pull/37806)
- **Structured outputs GaaD RFC** — proposes using XGrammar to draft tokens for structured output. [Issue #57870](https://github.com/sgl-project/sglang/issues/57870)

## 5. Stability & Regressions

Ranked by severity:

1. **`FalconH1ForCausalLM` Mamba2 graph capture corruption (CRITICAL)** — Default breakable prefill CUDA graph silently captures Mamba2 layers lacking `@eager_on_graph`, corrupting 100% of outputs and producing NaN logprobs at step 0. Reported today, no fix PR yet. [Issue #58646](https://github.com/sgl-project/sglang/issues/58646)
2. **Tool-call parser silent drops (HIGH)** — `Qwen25Detector` and `TrinityDetector` return `("", [])` in non-streaming when `\n` before `</tool_call>` is omitted; also strips `</tool_call>` from plain assistant text in streaming. Reported today. [Issue #58652](https://github.com/sgl-project/sglang/issues/58652)
3. **PD abort / NIXL worker hang (HIGH, closed-inactive)** — Aborted NIXL PD transfers could leave default transfer workers waiting on healthy non-terminal handles. [Issue #44369](https://github.com/sgl-project/sglang/issues/44369)
4. **HiCache `buffer_only` + Mooncake L3 prefill OOM (HIGH)** — Scheduler admits chunked prefill it cannot finish; crashes with "Prefill out of memory" (evictable 0, radix nodes locked). Reported on GLM-5.3 W4AFP8, 8×H200. [Issue #45989](https://github.com/sgl-project/sglang/issues/45989)
5. **Linker prefetch evicts KV before scheduling (MEDIUM)** — With `load_mode="prefetch"`, KV read back from L3 is often evicted before the request is scheduled. [Issue #56396](https://github.com/sgl-project/sglang/issues/56396)
6. **Missing metrics until first event (MEDIUM)** — Retraction and eviction counters absent from `/metrics` until first occurrence; breaks zero-baseline Prometheus alerting. [Issue #58599](https://github.com/sgl-project/sglang/issues/58599)
7. **AMD RDNA KV-cache bug (MEDIUM)** — `hisparse.cuh` hardcodes wave64 on every ROCm target, giving two tokens the same device-buffer slot on RDNA. [Issue #58514](https://github.com/sgl-project/sglang/issues/58514)
8. **Multi-modal prefix-cache identity issue (MEDIUM, closed-inactive)** — Client-declared `mm_hashes` allowed wrong-image KV reuse and cross-tenant image disclosure. [Issue #44641](https://github.com/sgl-project/sglang/issues/44641)
9. **Kimi-K3 `nvidia_kda` prefill NaN (MEDIUM, closed-inactive)** — NaN after ~1,800 tokens; Triton path correct. [Issue #44758](https://github.com/sgl-project/sglang/issues/44758)
10. **CI health** — #42752 reports ongoing flaky tests; #17050 auto-update notes 0 broken, 5 flaky, 910 recently fixed (2026-12-16 09:09 UTC). [#42752](https://github.com/sgl-project/sglang/issues/42752) · [#17050](https://github.com/sgl-project/sglang/issues/17050)

Also worth noting: **Rust processor DeepSeek-V4/V4.1 thinking-mode fix** [PR #58730](https://github.com/sgl-project/sglang/pull/58730), **CuTe PackGQA fix on SM8x** [PR #58729](https://github.com/sgl-project/sglang/pull/58729), and **XPU LoRA int32 rank cast** [PR #56991](https://github.com/sgl-project/sglang/pull/56991).

## 6. What This Means for Application Developers

- **Do not enable default breakable prefill CUDA graphs on Mamba2-based models** until #58646 is fixed — outputs are silently corrupted with no error raised.
- **Tool-calling on Qwen2.5/Trinity models is unreliable** with strict JSON/XML formatting; add defensive parsing or pin a known-good revision until #58652 lands.
- **PD disaggregated deployments**: watch for NIXL abort hangs and HiCache `buffer_only` OOM under GLM-5.3-class workloads. The new deferred decode KV allocation roadmap (#58699) targets exactly this pre-decode waiting window.
- **Long-context prefix-cache users**: HiCache L2 showed 44.6%–66.6% effective throughput loss at 80% hit rate in MLA benchmarks (#44656); benchmark end-to-end, not just hit rate.
- **Metrics-driven autoscaling**: retraction/eviction counters won't appear in `/metrics` until first event — alert thresholds set on zero baselines may never fire.
- **AMD MI350X/MI355X users**: the `mxfp4_ds_mla` KV cache and DSA prologue fusion paths are opt-in and worth testing for long-context Kimi-K3.1 serving (~39% KV memory reduction).
- **Rust API stack consumers**: the 15-PR stack has landed (#49748 top), so weight-update parity fixes and shared API design follow-ups are in flight — expect minor API surface churn.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-16

## 1. Today's Highlights

A heavy backend day: Vulkan landed **native FP8 matmul** (including `MUL_MAT_ID`, strided/batched operands and arbitrary K tails), CPU gained **quantized + asymmetric KV support in tiled flash attention**, and the SYCL backend got **per-tile VRAM accounting** so multi-tile PVC cards stop aborting on oversized loads. CUDA saw a cluster of fusion and memory-layout fixes (BF16 residual into MMVQ/MMVF, contiguous per-expert `MUL_MAT_ID` tiles, indexed-bias in the FA MMA kernel), while several long-running SYCL correctness and determinism regressions remain open.

## 2. Releases & Breaking Changes

Builds b13345–b13361 shipped in the last 24h. No documented breaking changes or config migrations, but note one behavioral fix worth knowing about:

- **`b13359` / [#34435](https://github.com/ggml-org/llama.cpp/pull/34435)** — SYCL now reports memory per-tile on multi-tile PVC and **refuses buffers that exceed per-tile VRAM** rather than aborting. Closes [#34434](https://github.com/ggml-org/llama.cpp/issues/34434). Users with Intel Max 1550-class hardware may see previously-accepted (but silently wrong/aborting) configurations now rejected cleanly.
- **`b13350` / [#34669](https://github.com/ggml-org/llama.cpp/pull/34669)** — RPC backend erases cached graphs server-side on `FREE_BUFFER`; aligns with the client-side change from #34054. Relevant if you run rpc-server topologies.

## 3. New Model & Hardware Support

- **Vulkan: native FP8 matmul** — [#33830](https://github.com/ggml-org/llama.cpp/pull/33830), landed as `b13345`. Adds an FP8 quantization pipeline with activation-scale support, unaligned loads, `MUL_MAT_ID` (MoE), batched/broadcast dense inputs, strided operands and arbitrary K tails. This is the most significant new dtype support on Vulkan in some time.
- **ggml-et (Espressif/EZ-Kit class targets)** — [#34571](https://github.com/ggml-org/llama.cpp/pull/34571), `b13346`. Arbitrary element counts in `unary_f32`; drops the `% 16` restriction via lane-masked vectorized helpers.
- **POWER9 VSX F16 dot product** — PR [#34788](https://github.com/ggml-org/llama.cpp/pull/34788) (open). Adds a `ggml_vec_dot_f16_f32` VSX path for IBM POWER9, replacing the generic SIMD fallback.
- **Qwen4 DFlash draft vocabulary export** — PR [#34791](https://github.com/ggml-org/llama.cpp/pull/34791) (open). Converter fix for Qwen4 DFlash draft models (follow-up to #33695).
- **CUDA FA MMA indexed bias** — PR [#33180](https://github.com/ggml-org/llama.cpp/pull/33180) (open). Extends indexed bias support (from #33063) to the `mma_f16` flash-attention kernel, so large-batch models using it can use MMA instead of tile/vec kernels.

## 4. Performance & Optimization

**Landed:**

- **CUDA BF16 residual fused into MMVQ/MMVF** — `b13361`, [#33381](https://github.com/ggml-org/llama.cpp/pull/33381). Bias read through `x_bias` with runtime type check; `x_res` dropped. Cuts a kernel launch and a memory round-trip per fused op.
- **CUDA `MUL_MAT_ID` tiles kept contiguous per expert** — `b13357`, [#34805](https://github.com/ggml-org/llama.cpp/pull/34805). Direct MoE decode-path improvement.
- **SYCL ESIMD dequant GEMM k-loop shared as `grouped_gemm_core`** — `b13360`, [#32733](https://github.com/ggml-org/llama.cpp/pull/32733). Code-sharing refactor that also removes duplicated kernel logic.
- **ggml-cpu: quantized + asymmetric KV in tiled flash attention** — `b13355`, [#33664](https://github.com/ggml-org/llama.cpp/pull/33664). Lets CPU FA run with the same KV quantization schemes as GPU backends.
- **mtmd: cast F32 K/V to F16 before attention permutation** — `b13358`, [#34737](https://github.com/ggml-org/llama.cpp/pull/34737). Multimodal prefill path; skips cast when already F16.

**In progress (open PRs with numbers):**

- **Vulkan scalar flash attention on AMD RDNA** — [#34153](https://github.com/ggml-org/llama.cpp/pull/34153). Reported **1.76x–2.20x** speedup in `FLASH_ATTN_EXT` backend perf, tested on RX 6800 XT / RADV.
- **Vulkan shared-memory K/V staging on Honeykrisp (Asahi)** — [#34428](https://github.com/ggml-org/llama.cpp/pull/34428). **1.4x–2.5x** faster FA for head sizes > 64 on M3 Max.
- **Vulkan conv3d FP32 accumulation on coopmat** — [#34884](https://github.com/ggml-org/llama.cpp/pull/34884). Fixes visible noise in video VAE long CRS reductions.
- **Pinned host memory pool for prompt-cache state saves** — [#34886](https://github.com/ggml-org/llama.cpp/pull/34886). Nsight showed ~8.6 GB/s on ~2.4 GB (29K-token) state transfers; opt-in pool targets that bottleneck.
- **mmap prefetch disabled on oversized models** — [#34074](https://github.com/ggml-org/llama.cpp/pull/34074). Prevents early-shard eviction on 2-way DGX/RTX setups.
- **HIP: pure-register SWAR IQ2/IQ3 sign negation** — [#33207](https://github.com/ggml-org/llama.cpp/pull/33207). Mask expansion + XOR/add replaces per-byte compare/subtract.
- **MoE cache CPU-share computed in-graph** — [#34267](https://github.com/ggml-org/llama.cpp/pull/34267); **in-graph lookup gated after expert pinning** — [#34577](https://github.com/ggml-org/llama.cpp/pull/34577) (fixes `--moe-cache` never activating under default mmap load).

## 5. Stability & Regressions

Ranked by severity:

1. **Vulkan `dequant_cache` regression on RDNA1** — [#34753](https://github.com/ggml-org/llama.cpp/issues/34753). #34421 enabled `dequant_cache` unconditionally instead of gating to `coopmat2`; on gfx1013 this regresses Qwen4 prefill **-5% to -9%** and grows `prealloc_x`. No fix PR referenced yet — needs a `coopmat2` gate.
2. **SYCL oneDNN BF16 GEMM non-determinism** — [#33941](https://github.com/ggml-org/llama.cpp/issues/33941). Bit-identical inputs produce different outputs; greedy Qwen4-35B-A3B differs between runs (self-KLD 0.008). Vulkan control is deterministic. Serious for reproducible evals.
3. **Vulkan logits host read uncached on Zen2 + gfx1013 APUs** — [#34857](https://github.com/ggml-org/llama.cpp/issues/34857). 26 MB/s, **19.45 ms of a 24.3 ms token**; Vulkan generates 38.4 t/s vs HIP 151.5 t/s on identical file/flags. Proposed fix: `HOST_CACHED` allocation or backend sampling. ~4x generation gap.
4. **CUDA pinned-host memory leak (≥2 GiB CPU spans, Linux 6.11)** — [#34377](https://github.com/ggml-org/llama.cpp/issues/34377). Batch copy leaks pinned memory in `llama-server`.
5. **CUDA q8_0 KV cache +64 MiB compute buffer since #34030** — [#34308](https://github.com/ggml-org/llama.cpp/issues/34308), **CLOSED**. Caused OOM on 6 GB cards with Qwen4-35B-A3B.
6. **Qwen4 exact-recall regression on 406K-token prompts (CUDA)** — [#34698](https://github.com/ggml-org/llama.cpp/issues/34698), **CLOSED**. b13146 good, b13159 bad.
7. **`--spec-type draft-mtp` cuts HIP prefill ~80%** — [#31495](https://github.com/ggml-org/llama.cpp/issues/31495). Vulkan unaffected (+1%). Qwen4's embedded MTP drafter is also silently discarded on builds before b13077 — [#34117](https://github.com/ggml-org/llama.cpp/issues/34117).
8. **Adreno 740 Vulkan: all quantized shader families fail pipeline creation** — [#34833](https://github.com/ggml-org/llama.cpp/issues/34833). Driver 1.3.128, `ErrorUnknown` / occasional SIGSEGV; F16 unquantized path works.
9. **SYCL flash-attention kernel selection aborts on long prompts** — [#34272](https://github.com/ggml-org/llama.cpp/issues/34272). Arc Pro B70, MKL fallback, 14K prompt with `GGML_SYCL_FA_ONEDNN_MAX_KV > 0`.
10. **SYCL MoE crash on Arc B580 (Windows) since b13039** — [#34214](https://github.com/ggml-org/llama.cpp/issues/34214). XMX compat layer (#32728) implicated.
11. **Context checkpoints always invalidated on hybrid/recurrent models** — [#24055](https://github.com/ggml-org/llama.cpp/issues/24055). Long-standing, still open; impacts server prompt caching for SSM/hybrid architectures.
12. **KV cache layout not recreated when `-fa auto` resolves to disabled** — PR [#26460](https://github.com/ggml-org/llama.cpp/pull/26460) (open since Aug). Performance and layout bug on every decode.

Also active: Vulkan multi-GPU layer-split OOM on Vega 10 ([#33499](https://github.com/ggml-org/llama.cpp/issues/33499)), SYCL mid-prefill abort at 260,096 tokens ([#34326](https://github.com/ggml-org/llama.cpp/issues/34326)), CUDA FFN accumulation precision on SM89 ([#34767](https://github.com/ggml-org/llama.cpp/issues/34767), fix in [#34889](https://github.com/ggml-org/llama.cpp/pull/34889)).

## 6. What This Means for Application Developers

- **Vulkan FP8 is now a first-class path.** If you're deploying on Vulkan (AMD/Intel/Adreno), FP8-quantized checkpoints are now usable with full MoE (`MUL_MAT_ID`) and strided/batched input support. Worth benchmarking against your existing Q4/Q5 setups on RDNA2+ and Arc.
- **MoE on CUDA got meaningfully cheaper per token.** The contiguous per-expert `MUL_MAT_ID` tiles plus the in-flight MoE cache PRs ([#34267](https://github.com/ggml-org/llama.cpp/pull/34267), [#34577](https://github.com/ggml-org/llama.cpp/pull/34577)) target exactly the decode path agents hit hardest. The moe-cache PR fixes a real bug where `--moe-cache` silently never activated under default mmap load — if you tried it and saw no benefit, retest.
- **Multimodal prefill on CPU is now more flexible** ([#33664](https://github.com/ggml-org/llama.cpp/pull/33664)) — quantized and asymmetric KV caches work with tiled FA on CPU, which matters for `mtmd`-based vision pipelines on CPU-only or hybrid hosts.
- **Qwen4 MTP drafter: check your build number.** If you ship Qwen4 GGUF files with embedded MTP, anything before b13077 discards the drafter with only a generic warning and no indication a ~56% decode gain is sitting unused ([#34117](https://github.com/ggml-org/llama.cpp/issues/34117)). On HIP specifically, enabling `--spec-type draft-mtp` currently costs ~80% prefill throughput ([#31495](https://github.com/ggml-org/llama.cpp/issues/31495)) — gate it by backend.
- **If you run multi-tile Intel PVC, update.** The per-tile VRAM fix ([#34435](https://github.com/ggml-org/llama.cpp/pull/34435)) converts silent aborts into clean refusals — better failure semantics for orchestration layers, but expect previously-"working" configs to now be rejected until you re-tune.
- **For reproducible evals on Intel GPUs, prefer Vulkan over SYCL today.** The oneDNN BF16 non-determinism ([#33941](https://github.com/ggml-org/llama.cpp/issues/33941)) and the FA selection abort ([#34272](https://github.com/ggml-org/llama.cpp/issues/34272)) both affect SYCL only.
- **Server-side prompt cache transfers are a known hot spot** — the pinned-memory pool PR ([#34886](https://github.com/ggml-org/llama.cpp/pull/34886)) targets ~2.4 GB slot state saves at ~8.6 GB/s. If you run high-concurrency `llama-server` with slot takeover, watch this one.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-16

## 1. Today's Highlights

No releases landed in the last 24 hours, but the PR queue shows a clear push on **stream-boundary correctness in tool-call parsers** — a batch of contributions from Iyanuoluwa007 flushes withheld parser text on `done` for FunctionGemma, Ministral, and GLM-4.6. The Anthropic-compatibility surface (`/v1/messages`) is also under active hardening, with fixes for `stop_reason` reporting, thinking-effort propagation, and a new safety-check gap reported when running Claude Code against Ollama's Anthropic endpoint. Meanwhile, aging but high-traffic issues (#162 auto-start, #20554 phantom "newer version" banner) resurfaced on the updated feed, hinting that staleness in the desktop app experience is the loudest recurring complaint.

## 2. Releases & Breaking Changes

None in the last 24 hours. No API or config changes to flag.

## 3. New Model & Hardware Support

- **CUDA kernels for Qwen3.5/Qwen4 MoE routing** — PR [#20563](https://github.com/ollama/ollama/pull/20563) adds CUDA implementations of the three Metal-only non-GEMM MoE kernels (routing, scatter, combine) in `mlxrunner/model/qwen3_5`, dispatched via `Kernel.Run` so both Metal and CUDA backends execute the fused kernels. Follows #20340. This is a meaningful step toward parity for Qwen3.5/3-Next-class hybrids on NVIDIA hardware.
- **Vulkan correctness remains a gap** — issues [#16281](https://github.com/ollama/ollama/issues/16281) and [#18085](https://github.com/ollama/ollama/issues/18085) still report gibberish output from Qwen2.5-Coder/Qwen3-class models under `OLLAMA_VULKAN=1`, including full-offload on an R7 M440. No fix PR referenced.

## 4. Performance & Optimization

- **VRAM over-prediction for hybrid models** — issue [#19463](https://github.com/ollama/ollama/issues/19463) reports `PredictServerVRAM` in `llm/llama_server.go` over-counts KV cache by **4–8×** for recurrent/SSM-block architectures (Qwen3.5/3.8, Qwen3-Next-style), always billing as f16 regardless of `OLLAMA_KV_CACHE_TYPE`. The reported consequence is eviction of runners loaded with `keep_alive=-1` once predicted usage exceeds the 80% threshold. This is the highest-impact performance/memory item today and directly affects cache-friendly serving topologies.
- **Streaming flush PRs** ([#20572](https://github.com/ollama/ollama/pull/20572), [#20573](https://github.com/ollama/ollama/pull/20573), [#20574](https://github.com/ollama/ollama/pull/20574)) eliminate silent truncation of held-back parser text at end-of-stream for GLM-4.6, Ministral, and FunctionGemma — users see complete output rather than dropped trailing tokens.

## 5. Stability & Regressions

Ranked by severity:

1. **Tool parser 500s on Qwen3.6** — [#16383](https://github.com/ollama/ollama/issues/16383): Qwen3.6 tags register the Qwen3.5 parser/renderer; intermittent tool-call output fails to unmarshal and Ollama returns HTTP 500 with `tools[]` populated.
2. **`response_format` + `tools` conflict** — [#20531](https://github.com/ollama/ollama/issues/20531): combining structured output with tools constrains the entire response to the JSON schema, suppressing tool-call syntax entirely. No fix PR yet.
3. **NUL byte in tool arguments** — [#20319](https://github.com/ollama/ollama/issues/20319): literal U+0000 inside Qwen tool-call arguments causes `qwen3coder.go:87` parse failure and full response rejection.
4. **Unescaped model output breaks XML parser** — [#15574](https://github.com/ollama/ollama/issues/15574): raw `<`/`>` in model output triggers XML syntax errors on `/api/chat`.
5. **`OLLAMA_MODELS` ignored on Windows** — [#17374](https://github.com/ollama/ollama/issues/17374): app settings override the env var; `OLLAMA_KEEP_ALIVE` is respected, isolating the issue to model-path resolution.
6. **OpenCode V1 vs V2 session DB** — [#20538](https://github.com/ollama/ollama/pull/20538): `ollama launch opencode` picks an older CLI against a migrated session DB and exits with `Database is not empty and has no session table`.
7. **Raw HEAD EOF on `ollama launch`** — [#20541](https://github.com/ollama/ollama/issues/20541): connection drop at startup surfaces an unhelpful error across Claude Code, OpenCode, and Pi.
8. **Desktop app UX bugs** — [#20554](https://github.com/ollama/ollama/issues/20554) phantom "newer version" banner (digests match registry), [#20555](https://github.com/ollama/ollama/issues/20555) empty assistant messages and hidden first turn when switching models mid-chat.
9. **Auto-start continues to dominate** — [#162](https://github.com/ollama/ollama/issues/162) (122 👍, 72 comments), [#14237](https://github.com/ollama/ollama/issues/14237), [#14375](https://github.com/ollama/ollama/issues/14375) all refreshed today; a PR (#7097) exists but hasn't merged.

**Fix PRs in flight that map to these:** [#20569](https://github.com/ollama/ollama/pull/20569) (preserve tool calls alongside parsed text — addresses a lost-call variant), [#20571](https://github.com/ollama/ollama/pull/20571) (report `max_tokens` on length-limited tool turns), [#20570](https://github.com/ollama/ollama/pull/20570) (honor `json_object` in `/v1/responses`), [#20566](https://github.com/ollama/ollama/pull/20566) (abort interrupted cloud responses — prevents empty 200s that look complete).

## 6. What This Means for Application Developers

- **Don't combine `response_format` with `tools` yet.** Until [#20531](https://github.com/ollama/ollama/issues/20531) is resolved, structured output modes will silently suppress function calls. If you need both, run them as separate turns.
- **Sanitize tool-call arguments on the way in.** The NUL-byte bug ([#20319](https://github.com/ollama/ollama/issues/20319)) and XML-escaping bug ([#15574](https://github.com/ollama/ollama/issues/15574)) both cause hard failures, not graceful degradation — validate before you pass payloads through.
- **Qwen3.6 is unreliable via the Anthropic-compatible path.** Both the 500-on-tool-call bug and the safety-check gap for Claude Code auto-mode ([#20532](https://github.com/ollama/ollama/issues/20532)) make it a poor default for agent workloads today. Qwen3.5 still parses cleanly more often.
- **Watch the VRAM accounting fix before pinning hybrid models.** If you're running Qwen3.5/3-Next-class models with `keep_alive=-1`, expect spurious eviction until [#19463](https://github.com/ollama/ollama/issues/19463) lands.
- **Parser flush PRs are user-visible quality wins.** Once [#20572](https://github.com/ollama/ollama/pull/20572)/[#20573](https://github.com/ollama/ollama/pull/20573)/[#20574](https://github.com/ollama/ollama/pull/20574) merge, streaming clients stop losing trailing text when a tag may or may not be starting — relevant if you're rendering tokens incrementally.
- **Anthropic endpoint semantics are converging.** [#20571](https://github.com/ollama/ollama/pull/20571) and [#20567](https://github.com/ollama/ollama/pull/20567) tighten `stop_reason` and thinking-effort propagation for `/v1/messages`; if you're routing Claude Code or similar clients through Ollama, re-test after they land.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-16

## Today's Highlights
No releases landed in the last 24h, but the project is in a heavy stabilization cycle: a large cluster of MCP gateway fixes (pagination, cancellation, listing leases, slow-server isolation) is queued from `shrey-berri`, targeting the latency regressions around `tools/list` and cross-server tool calls. Cost-accounting correctness remains the loudest theme in issues — provider-reported `usage.cost` being trusted as USD, Nebius cost miscalculation, Bedrock disconnect under-tracking, and a stuck spend dashboard all saw activity today. Two breaking changes are pending review: drain-endpoint auth enforcement and long-prompt budget holds.

## Releases & Breaking Changes
No new releases in the last 24h. Two PRs carry breaking/migration impact:

- **[PR #55196](https://github.com/BerriAI/litellm/pull/55196)** — `fix(proxy)!`: `/health/drain` now **requires a token**. Deployments with `general_settings.enable_drain_endpoint: true` but no `drain_endpoint_token`/`DRAIN_ENDPOINT_TOKEN` will receive HTTP 401 and no drain will start. Also closes kept-alive connections during drain.
- **[PR #55274](https://github.com/BerriAI/litellm/pull/55274)** — `fix(proxy)!`: with `fail_closed_budget_enforcement: true`, long Claude/Gemini prompts are now held at **≥1 token per byte** in every billed field, so calls can hit budget rejection that previously slipped through under-counted holds.

## New Model & Hardware Support
Pending provider integrations (all open PRs):

- **[PR #55209](https://github.com/BerriAI/litellm/pull/55209)** — EXAONE chat completions via the OpenAI-compatible config path, removing the need for a custom endpoint.
- **[PR #55216](https://github.com/BerriAI/litellm/pull/55216)** — Fronset as an OpenAI-compatible provider (task-based routing to cheapest sufficient model, no custom base URL).
- **[PR #55253](https://github.com/BerriAI/litellm/pull/55253)** — Industrial Data (IDE) inference API, four open-weight models, with cost visibility.
- **[PR #55202](https://github.com/BerriAI/litellm/pull/55202)** — Grounder added to the MCP server registry (`net.grounder/search`).
- **[PR #55256](https://github.com/BerriAI/litellm/pull/55256)** — Cohere v2: returns thinking content and reasoning tokens; fixes 422 on multi-turn thinking/tool-call/citation histories.
- **[PR #55244](https://github.com/BerriAI/litellm/pull/55244)** — Surfaces Claude MCP connector calls on `/chat/completions` and Responses (internal copy of #50977).

## Performance & Optimization
MCP gateway latency work dominates, with concrete numbers:

- **[PR #58332](https://github.com/BerriAI/litellm/pull/58332)** — A slow MCP server could add **~10 seconds** to a tool call against a *different* server; initialization is now awaited only at setup, not per tool call.
- **[PR #50065](https://github.com/BerriAI/litellm/issues/50065)** — (open bug, p1) v1.108.0 `tools/list` blocks **18–50s** on the legacy subscription listener for pre-2026 protocol clients (e.g., Python `mcp` SDK/Open WebUI) — fix PRs #58332/#58550/#58724 are the response.
- **[PR #58702](https://github.com/BerriAI/litellm/pull/58702)** — Compacts cursor/revision packing to stay under the **65,536-char** cursor limit across ~40 servers.
- **[PR #58696](https://github.com/BerriAI/litellm/pull/58696)** — Cancellation propagates before stream headers, eliminating a **30-second** wait for a response that never arrives.
- **[PR #58722](https://github.com/BerriAI/litellm/pull/58722)** / **[PR #58724](https://github.com/BerriAI/litellm/pull/58724)** — Reuse completed listing slots and isolate per-page retry deadlines.

## Stability & Regressions
Ranked by severity:

1. **[Issue #48398](https://github.com/BerriAI/litellm/issues/48398)** (p1, open) — OpenAI-compatible providers' `usage.cost` is trusted as USD without validation → reported **1,000,000× overbilling**. Cost-calculator path affected. No fix PR referenced.
2. **[Issue #58696](https://github.com/BerriAI/litellm/pull/58696)** *(fix)* — MCP handler cancellation can return **HTTP 500** to connected clients; noted as a caveat of the fix.
3. **[Issue #58292](https://github.com/BerriAI/litellm/issues/58292)** (p1, open) — Usage dashboard **stuck on Dec 8** on `main-latest`; costs logged but not cascaded to the Usage page.
4. **[Issue #50065](https://github.com/BerriAI/litellm/issues/50065)** (p1, open) — 18–50s MCP `tools/list` stall post-v1.108.0 upgrade.
5. **[Issue #48145](https://github.com/BerriAI/litellm/issues/48145)** (p1, open) — JSON-defined OpenAI-like providers **silently drop tool definitions** if the model isn't in the catalog (`nano-gpt/z-ai/glm-5.3-flash`); regression vs. 1.81.
6. **[Issue #42172](https://github.com/BerriAI/litellm/issues/42172)** (p1, open) — `anthropic/<model>` with third-party `api_base` forwards the **client's Claude OAuth token** instead of the deployment's `api_key` (regardless of `forward_llm_provider_auth_headers`). Security-relevant; no fix PR.
7. **[Issue #57987](https://github.com/BerriAI/litellm/issues/57987)** (p2, open) — Bedrock `/v1/messages` keeps generating to `max_tokens` after client disconnect; `ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS=0` has no effect → full-response billing.
8. **[Issue #41782](https://github.com/BerriAI/litellm/issues/41782)** (p2, open) — Nebius cost tracking off by ~10× ($250 shown vs. ~$2500 actual).
9. **[Issue #13245](https://github.com/BerriAI/litellm/issues/13245)** (open) — Non-streaming Bedrock calls under-track cost when the client disconnects mid-request.
10. **[Issue #58751](https://github.com/BerriAI/litellm/issues/58751)** (p2, open) — Frequent `litellm.Timeout: APITimeoutError` since ~v1.110, 15 comments, unresolved.

Also active: Gemini intermittent 503/`APIConnectionError` ([#50434](https://github.com/BerriAI/litellm/issues/50434)), Azure AI context-window exceeded via OpenWebUI ([#53716](https://github.com/BerriAI/litellm/issues/53716)), Presidio PII unmasking gaps in `tool_calls[].function.arguments` ([#31950](https://github.com/BerriAI/litellm/issues/31950)) and cross-message token numbering ([#31959](https://github.com/BerriAI/litellm/issues/31959)).

## What This Means for Application Developers
- **MCP is the current risk surface.** If you route tool calls through the LiteLLM MCP gateway, pin your version and test `tools/list` latency and pagination behavior — v1.108.0 has a confirmed 18–50s stall for legacy-protocol clients, with a broad fix stack in review.
- **Don't trust cost dashboards for billing reconciliation right now.** Multiple independent over/under-tracking bugs are open (provider `usage.cost`, Nebius, Bedrock disconnects, stuck usage aggregation). Cross-check against provider invoices before using LiteLLM spend data for chargeback.
- **Audit tool-call parity if you use JSON-defined providers.** Issue #48145 silently strips tool definitions for uncatalogued models — a silent failure mode that can look like model misbehavior.
- **Anthropic + custom `api_base` needs credential review.** #42172 may leak the client's subscription OAuth token upstream; if you route Claude Code through a proxy to a third-party endpoint, verify header forwarding behavior today.
- **Plan for two breaking changes.** If you use `/health/drain` in orchestration or `fail_closed_budget_enforcement` for hard spend caps, review #55196 and #55274 before the next release lands.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-16

## Today's Highlights

Unsloth shipped **v0.1.935-beta**, adding **DeepSeek-V4.1-Flash-1214** support with automatic MoE + engram offloading, plus a redesigned composer `+` menu (search, custom ordering, in-chat image generation) and new Assistants/multi-model features. The issue tracker remains dominated by **post-update performance regressions** on the desktop/llama.cpp runtime — multiple users report decode speed collapsing from ~50–110 t/s to 7–20 t/s after v0.1.933/934. A large batch of Studio UX and correctness PRs landed from the community (browser-use typing, ARIA table parsing, read-aloud math, download resilience).

## Releases & Breaking Changes

- **v0.1.935-beta** — DeepSeek-V4.1-Flash-1214 inference support (MoE + engram offloading), new composer `+` menu with search/ordering/image-gen, Assistants, multi-model. No documented breaking API changes. [Release](https://github.com/unslothai/unsloth/releases)
- **torch 2.14 rollout** (PR [#23869](https://github.com/unslothai/unsloth/pull/23869)) — New Linux aarch64 and Windows x64 installs on the CUDA 13.0 route now get torch 2.14 (up from 2.13). Existing installs are pinned and unaffected.
- **transformers ceiling raised** to 5.27.1 (via #23801); CI now installs 5.27.1. Follow-up fix for SAM3 test configs: PR [#23876](https://github.com/unslothai/unsloth/pull/23876).
- **mlx-vlm ceiling raised to ≤0.8.5** with MLX backend adaptation: PR [#23764](https://github.com/unslothai/unsloth/pull/23764) (depends on unsloth-zoo#3807).

## New Model & Hardware Support

- **DeepSeek-V4.1-Flash-1214** — fast inference with automatic MoE + engram offloading. [Docs](https://unsloth.ai/docs/models/deepseek-v4.1-flash)
- **SAM3** — tiny backbone config given a `model_type` for transformers 5.20+ compatibility: PR [#23876](https://github.com/unslothai/unsloth/pull/23876).
- **Zonos3-Mini** (voice cloning) requested; noted as already supported in audio.cpp: Issue [#18234](https://github.com/unslothai/unsloth/issues/18234).
- **embeddinggemma-2** — request to switch default GGUF from F16 to BF16 (FP16 can produce NaN/degraded embeddings): Issue [#22285](https://github.com/unslothai/unsloth/issues/22285).

## Performance & Optimization

- **Multi-GPU GGUF decode ~12x slower on Windows** — GPUs stuck in P8 (210 MHz core / 405 MHz mem) during generation; ~7–9 t/s vs expected ~90–110 t/s. Open, likely driver/clock-state related: Issue [#22281](https://github.com/unslothai/unsloth/issues/22281).
- **AMD ROCm auto-sizing bug** — empty GPU probe on Windows makes Auto size context to host RAM (1M → 8K on 2× R9700) since #22012/v0.1.931-beta: Issue [#23525](https://github.com/unslothai/unsloth/issues/23525) (closed).
- **Prompt-prefix cache invalidation** — conversation recall block moving to newest user message invalidates prefix cache on every new turn: Issue [#22817](https://github.com/unslothai/unsloth/issues/22817) (closed).
- **Studio download resilience** — model downloads during load now survive short network drops: PR [#23778](https://github.com/unslothai/unsloth/pull/23778).

## Stability & Regressions

Ranked by severity:

1. **Post-update decode speed collapse (critical, widespread)** — v0.1.933/934 bundled llama.cpp runtime drops Qwen4-35B-A3B from 49 t/s → 18–20 t/s on RX 6800 XT ([#22854](https://github.com/unslothai/unsloth/issues/22854), 15 comments) and 70 t/s → 20 t/s on RTX 3060 ([#22937](https://github.com/unslothai/unsloth/issues/22937), closed). Related: [#23585](https://github.com/unslothai/unsloth/issues/23585), [#23388](https://github.com/unslothai/unsloth/issues/23388), [#22880](https://github.com/unslothai/unsloth/issues/22880). **No fix PR identified yet.**
2. **Qwen4-35B-A3B garbled output from token 1** — reproduces on Vulkan and ROCm/HIP, both UD-IQ4_XS and UD-Q3_K_XL: Issue [#23140](https://github.com/unslothai/unsloth/issues/23140). Open.
3. **`LIGHTNING_INDEXER` illegal instruction on sm_86** — qwen4exp aborts on Windows CUDA 12/13 (b13146): Issue [#23685](https://github.com/unslothai/unsloth/issues/23685). Open.
4. **R9700 (gfx1201) GPU memory access fault** mid-training when `lora_dropout > 0`; works with dropout 0: Issue [#22051](https://github.com/unslothai/unsloth/issues/22051). Open.
5. **Reduced context window** with Inkling-2-Mini after v0.1.934-beta despite identical settings: Issue [#23177](https://github.com/unslothai/unsloth/issues/23177). Open.
6. **Studio `/v1/models` omits `context_length` for unloaded models** — OpenAI clients size window wrong on cold start: Issue [#23596](https://github.com/unslothai/unsloth/issues/23596) (closed).
7. **Mistral v0.3 ChatML notebook mismatch** — training prepends `<s>`, chat inference does not: Issue [#23522](https://github.com/unslothai/unsloth/issues/23522) (closed).
8. **Gemini provider intermittent HTTP 503 / long first-token waits**: Issue [#23567](https://github.com/unslothai/unsloth/issues/23567) (closed).

## What This Means for Application Developers

- **Pin your runtime before upgrading.** The v0.1.933/934 llama.cpp bundle is causing broad throughput regressions across NVIDIA and AMD consumer GPUs. If you serve Qwen4-35B-A3B or similar MoE models, hold on 0.1.932 or test 0.1.935 in a staging environment first — the release notes don't mention a fix for the speed regression.
- **DeepSeek-V4.1-Flash-1214 is now viable for local serving** with automatic MoE + engram offloading, useful if you're memory-constrained but want a large MoE model behind an OpenAI-compatible endpoint.
- **OpenAI-compatible cold-start sizing is unreliable** (#23596) — clients that read `context_length` from `/v1/models` should fall back to a configured default when the model isn't loaded.
- **Browser-use and tool-calling got materially better**: real Enter semantics ([#23774](https://github.com/unslothai/unsloth/pull/23774)), correct rich-text typing ([#23775](https://github.com/unslothai/unsloth/pull/23775)), ARIA grid/table parsing ([#23776](https://github.com/unslothai/unsloth/pull/23776), [#23769](https://github.com/unslothai/unsloth/pull/23769)), and no false "stalled plan" nudges when the model is waiting on user input ([#23770](https://github.com/unslothai/unsloth/pull/23770)). If you build agents on Studio, these reduce silent tool-turn failures.
- **ROCm multi-GPU users**: watch the auto-context sizing path — a failed GPU probe can silently shrink your context to host-RAM limits (#23525). Set context explicitly rather than relying on Auto.
- **Training on RDNA4 (gfx1201)**: avoid `lora_dropout > 0` until #22051 is resolved; use dropout 0 as a workaround.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*