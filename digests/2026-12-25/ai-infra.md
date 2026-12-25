# AI Infrastructure Digest 2026-12-25

> Generated: 2026-12-25 01:13 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Ecosystem
**Digest window: 2026-12-25**

---

## 1. Ecosystem Overview

The AI infrastructure stack is in a **consolidation-and-hardening phase** rather than a feature-race phase: none of the six projects shipped a major release in the window, yet all six show heavy issue/PR churn (vLLM ~114-comment tracker, SGLang 73 issues / 500 PRs, LiteLLM 74 issues / 500 PRs). The dominant engineering themes are **KV-cache economics** (offloading, PD disaggregation, prefix reuse), **multi-hardware parity** (ROCm, Ascend NPU, SYCL/Xe2, SM120, RDNA), and **correctness under concurrency** (scheduler bugs, streaming translation, tool-call routing). A secondary but consistent pattern is that **agentic workloads are now the primary workload driver** — every digest cites tool-calling, long-context, or multi-turn cache behavior as a top user-facing concern. Meanwhile, gateway-layer security/accounting bugs (LiteLLM p0 credential exfil, budget leaks) and Windows-specific runtime problems (Ollama/Unsloth) suggest the stack's weakest links have shifted from raw throughput to **operational correctness at the edges**.

---

## 2. Activity Comparison

| Project | Layer | Issues updated (24h) | PRs updated (24h) | Releases (24h) | Notable state |
|---|---|---|---|---|---|
| **vLLM** | Server/inference engine | Heavy (tracker #27433 at 114 comments) | Heavy; several merged-adjacent | None | RFC on separating client vs. trusted-service requests (#74656); SIGTERM bug open |
| **SGLang** | Server/inference engine | 73 issues | ~500 PRs | None | Two PD-disaggregation roadmaps; kernel memory-safety bugs open |
| **llama.cpp** | Local/edge runtime | Moderate; long-tail regressions | Steady | **9 builds (b13700–b13708)** | SYCL F16-KV FA, OpenCL kernels, NEON i8mm determinism |
| **Ollama** | Local runtime + agent host | Moderate | Active | **v0.40.26** | Context auto-sizing PR (#20883); 95–98% tokenizer alloc reduction (#20737) |
| **LiteLLM** | LLM gateway/proxy | 74 issues | ~500 PRs | None | Two p0s closed, one p0 credential-exfil **open** (#31467) |
| **Unsloth** | Fine-tuning + Studio | High (many regressions filed) | Active | **v0.1.942-beta** | Background data-prep, GRPO dedup; Windows SAC/Defender blocks |

**Read:** The two server engines (vLLM, SGLang) and the gateway (LiteLLM) are volume-heavy with **zero releases** — a classic "big refactor in flight" signature (KV layout unification, PD disaggregation, streaming/caching rewrites). llama.cpp and the local runtimes (Ollama, Unsloth) are the only projects shipping user-visible binaries today, which is consistent with their role as **fast-moving downstream consumers** of ggml/kernel work.

---

## 3. Model Support Race

**Server engines (breadth-oriented, hardware-tuned):**

| Model/Arch | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **Qwen4 family** | Tokenizer dropdown request (#72851); FP8 on MI300X/MI325X verified | Qwen3.5/3.8 focus; Qwen3.8-Flash-Next ROCm tuning | Qwen4-35B-A3B decode regressions tracked | Qwen4-Exp thinking-boundary bug open | Qwen4-35B-A3B ~30% faster writes (DFlash) |
| **DeepSeek-V4** | SM12x kernel gap (#41063), IQ2/IQ3 DC-bias report | DeepSeek-V4-Flash BF16 on Ascend 950; V4.1-Flash CP8 crash | Edge-case quant concerns | — | — |
| **Mistral 5** | Nano on R9700 with CPU-pinned experts (#77591) | — | Nano FA ROCm fix landed | — | Flash 422B-A24B MoE request open |
| **Kimi K3** | Specialized decode W_UV staleness bug (#75902) | — | — | — | — |
| **Nemotron 3.5 ASR** | Streaming ASR support issue (#47455) | — | — | Dory2.0 (Nemotron-Labs) fails to load (#20873) | — |
| **Gemma 4** | — | — | Tool-arg key-order fix (#35174) | Tool-call grammar PR (#20239) | 26B mid-chat stop bug (#26150) |
| **Multimodal/video** | — | VILA1.5-3B in-tree; Ascend Q4 multimodal roadmap | Video via `vllm-d3` under `/v1/systemone` (b13707) | ACP/MCP stdio transports | LTX-2.5 RDNA4 video, ComfyUI model import request |
| **Emerging/niche** | Daughter EIM-1 character model (#77682) | MiniMax M3.1 Flash on Ascend arch35 | TQ1_G ternary proposal (closed), Molmo3-4B discussion | — | Strata engine `.strata` files |

**Who's ahead:**
- **Model breadth:** vLLM and SGLang lead decisively — both are tracking Qwen4, DeepSeek-V4, Mistral 5, Kimi K3, Nemotron ASR, and multimodal in parallel. vLLM's coverage is broader on NVIDIA/ROCm; SGLang is the clear leader on **Ascend NPU bring-up** (MXFP8 DeepEP, PagedMoE offload, DeepSeek-V4 BF16 rollouts).
- **Local/edge depth:** llama.cpp and Ollama trade places — llama.cpp handles exotic quants and backends (TQ1_G, RVV Mamba-2), while Ollama moves faster on **hosted-model integrations** (Muse Glimmer, Gemma 4 grammar) and agent transports.
- **Fine-tuning:** Unsloth uniquely targets training-side model support (Mistral 5 Flash MoE, GRPO/DPO image dedup) — a distinct lane.
- **Gap to watch:** vLLM's SM12x (RTX 50/GB10) coverage for DeepSeek-V4 remains **incomplete end-to-end** (#41063); SGLang opened RTX PRO 6000 Blackwell (SM120) perf tracking (#60660). NVIDIA's newest consumer silicon is still catching up at the kernel level.

---

## 4. Performance Frontier

Optimization effort today is concentrated in **five distinct battlegrounds**, and notably only two of them are "raw kernels":

**A. KV cache — now the single biggest cross-project theme (all 6 projects)**
- vLLM: KV offload store overlap (#77192), zero-overhead OffloadingConnector (#77160), canonical TP-agnostic layouts (#61886, #77424)
- SGLang: **two roadmaps** — PD-disaggregation KV transfer (#60553) and deferred decode KV allocation (#58699); HiCache sliding-window trim (#61353); INT8 DSA KV on Ascend A3 (#51010)
- Ollama: `--kv-unified` would recover **~43% decode throughput** under 3+ concurrent sequences (#20398)
- llama.cpp: SYCL F16-KV FA on Xe2 (b13708), HIP kv_rows FA on RDNA3/4 (#35400)
- LiteLLM: Ollama cached-prompt tokens now billed at cached rate (#61555)
- Unsloth: Vulkan `q4_0` KV regression vs upstream (#25596)

**B. Prefill/decode specialization (ROCm + SM100/SM120)**
- vLLM: ROCm sparse GQA prefill **1.2–1.4×** on Qwen3.8-Flash-Next (#62590); 64 split-KV segments on gfx942 → **batch-1 TPOT −14% @8K, −36% @32K** (#66485); DiffKV SM80 tiling **3.0×** on 200K chunks (#61095); CUDA FA GQA-4 SM100 tuning (#35713 in llama.cpp)
- SGLang: Ascend 950 MXFP8 DeepEP dispatch (**eliminates one requant per MoE layer per decode step**, #60200); KDA contiguous state (#60202); NVIDIA DP attention replicated-input gather by TP rank (#60015)
- llama.cpp: Vulkan 2-row K-quant MMVQ on Intel Xe2 (#35836)

**C. Quantization and kernel coverage**
- gfx942 MXFP4 MoE tiles (#66484), MI325X TP4 FP8 fused-MoE config (#64662), llama.cpp NEON i8mm determinism fix (b13704), RISC-V RMM rounding (b13703), Unsloth MXFP4 expert offloading (Mistral 5 Flash request)

**D. Distributed serving / parallelism**
- SGLang DP attention gather (TP16/attention-DP4), HiCache, PD disaggregation; vLLM NIXL PUSH_REG orphan registrations (#73437), FlashInfer PCIe IPC all-reduce RFC (#71638); Unsloth `offload_layers` **extended to FSDP2, TP, PP, EP** (#26135 — previously silently accepted but non-functional in PP)

**E. Host/runtime overhead (the "boring but real" layer)**
- Ollama tokenizer rewrite: **95% fewer allocs/warm chat, 98.8% code prompt; p99 60µs→46µs** (#20737); Unsloth background data prep (#25949) and per-step image dedup (#25944, **8× fewer image passes under GRPO**); LiteLLM `/v1/responses` event-loop stall fix (#59646)

**Synthesis:** 2026 optimization is **memory-hierarchy-driven**, not FLOP-driven. KV layout, offload overlap, and expert placement dominate; raw kernel tuning is incremental (1.2–3× tier) rather than step-change.

---

## 5. Layer Positioning

| Layer | Project(s) | Core job | Distinctive concern |
|---|---|---|---|
| **Serving engine (datacenter)** | **vLLM, SGLang** | Max-throughput multi-model orchestration, tensor/pipeline/DP parallel, PD disaggregation | Kernel/model coverage breadth; scheduler correctness under concurrency; Ascend/ROCm/SM12x parity |
| **Local/edge runtime** | **llama.cpp, Ollama** | Single-host inference, quantized models, desktop/embedded deployment | Backend regressions (Vulkan/SYCL); mmap/context policy; OpenAI-compat surface |
| **Gateway / proxy** | **LiteLLM** | Multi-provider routing, cost/budget accounting, auth, caching, guardrails | **Security (credential exfil, auth bypass), spend-log correctness, streaming translation fidelity** |
| **Fine-tuning / training** | **Unsloth** | LoRA/QLoRA, GRPO/DPO/RLHF pipelines, Studio UX | Pipeline overlap, Windows signing/SAC, compaction/search correctness |

**Key structural observations:**
- **vLLM and SGLang are now co-primary engines**, differentiated mainly by hardware ecosystem (vLLM broader on NVIDIA/ROCm/Ascend begin; SGLang faster on Ascend NPU feature bring-up and PD disaggregation roadmaps).
- **Ollama is trending from "local model server" to "agent host"** — ACP + MCP over stdio (#20815, #20891), agent-mode directory writes (#20892), context auto-sizing (#20883). This is a positioning shift worth noting for anyone choosing between Ollama and llama.cpp as a desktop substrate.
- **llama.cpp remains the upstream substrate** that local runtimes build on (Unsloth bundles it, Ollama's MLX runner tracks parallel concepts), yet it is also the one that ships breaking-adjacent changes fastest (9 builds/24h).
- **LiteLLM is the only gateway** in the set and, correspondingly, the only project where **p0 security bugs** (not perf) top the severity list — a signal that the gateway layer is where the systemic risk has migrated.
- **Unsloth is the only training-side entry;** its `offload_layers` extension to TP/PP/EP/FSDP2 (#26135) blurs the line into serving territory for large frozen-decoder models.

---

## 6. Trend Signals

**T1 — KV cache is the new optimization frontier.**
Six of six projects have active KV work: offload overlap, canonical layouts, PD-disaggregation, prefix-cache retention, unified slots, INT8 KV on Ascend. The recurring insight (SGLang #60553/#58699) is that for cached-prefix workloads **KV prep/transfer latency, not prefill compute, is the bottleneck** — and vLLM's cache-hit-rate sensitivity to admission policy (#66782, #76227) confirms this at request level. **Application developers should expect config surface changes throughout 2027.**

**T2 — Agentic correctness is the highest-variance surface.**
Tool-call parsing appears in **every single digest**: llama.cpp (3 open parser bugs + parallel_tool_calls broken), Ollama (Muse Glimmer/Gemma 4 grammar), LiteLLM (tool name/ID corruption on partial streams, #44392/#46543), Unsloth (trailing tool-call duplicate generation, #25766). Combined with LiteLLM's streaming translation bugs and Ollama's echo+logprobs scheduler assertion, **the agent loop — not the model — is where failures now originate.**

**T3 — Memory-layer offloading is maturing across the stack.**
vLLM (KV offload, CPU-pinned experts #77591), SGLang (NPU PagedMoE expert offload #58891), Unsloth (MXFP4 expert offload for Mistral 5 Flash; `offload_layers` extended), llama.cpp (CPU soft-max fusion #26468). Models with hundreds of billions of MoE parameters are served **within fixed VRAM budgets** by moving the long tail of expert weights and KV to host/NVMe — this is quietly the most consequential architectural shift of the cycle.

**T4 — Hardware diversification has reached feature parity concerns.**
Ascend NPU (SGLang's MXFP8/DeepEP/KDA cluster), ROCm MI300X/MI325X (vLLM's tuned Triton configs), Intel Xe2/Battlemage (llama.cpp SYCL F16-KV), RDNA3/4 (HIP kv_rows, LTX video), Windows ARM64 (llama.cpp Haiku, Unsloth Win11 ARM). The interesting implication: **Kimi K3, DeepSeek-V4, Qwen4 support matrices now differ by GPU vendor**, and vLLM's SM12x gap (#41063) shows NVIDIA's newest consumer silicon is not uniformly first-class even within its own ecosystem.

**T5 — Security and accounting are the gateway's unsolved problems.**
LiteLLM's open p0 (credential exfil via `api_base` override, #31467) is the most user-impacting bug in this entire digest. Three p0s closed in the window (memory leak, ID-JAG empty-scope bypass, access-group bypass) but the pattern — **auth/cost paths receive less scrutiny than inference paths** — is consistent. Combined with spend-log drop under DB outage (#61012) and budget over-reservation on `/v1/systemone` (#61208), **charge-back and access control should not be trusted as source-of-truth** until the gateway layer hardens.

**T6 — Local-first agents are becoming a platform category.**
Ollama's ACP/MCP stdio transports + directory-write diffing + context auto-sizing, Unsloth's in-chat Git workflow + persistent side panel + folder projects, llama.cpp's `/v1/systemone` video ingestion. The desktop/edge runtime is **no longer just "a model server" — it is being positioned as an IDE-adjacent agent host**.

---

### What Agent & Application Developers Should Watch

1. **Pin to known-good builds.** Every project in this digest had a throughput or memory-safety regression open today (vLLM SIGTERM 500s, SGLang fused_k_indexer page-overwrite, llama.cpp Vulkan iGPU 2.5× decode, Ollama `--kv-unified` −43%, LiteLLM memory leak, Unsloth `--load-mode none` override). Treat release notes as a starting point, not a ship signal.
2. **Guard the agent loop on your side.** Add idempotency keys/final-reply flags for Unsloth (#25766); buffer tool calls until full fragments arrive for LiteLLM/Ollama (#44392, #46543); avoid hyphens in OpenAI tool names on SGLang/LFM2 (#60422).
3. **Assume KV config will move.** Design serving topology so KV strategy (full vs. sliding vs. paged vs. offloaded) is a config concern, not an architectural assumption.
4. **Lock down the gateway.** If user-controlled `api_base` can reach your proxy, treat it as SSRF/credential-exfil today (#31467). Enable `redact_tokens_in_spend_logs` explicitly (#61520). Don't rely on spend logs under DB instability (#61012).
5. **Budget for hardware-asymmetric model support.** If you depend on DeepSeek-V4-Flash on consumer NVIDIA (RTX 50/GB10) or on Ascend, check the relevant kernel-coverage tracker before committing hardware.
6. **Windows desktop deployments are a distinct risk tier.** SAC/Defender blocks (Ollama CWE-428 #20671; Unsloth #25581), OpenMP thread leaks, and Vulkan regressions make Windows a higher-variance target than Linux/macOS for local agent runtimes.

---

*Sources: 2026-12-25 digests for vLLM, SGLang, llama.cpp, Ollama, LiteLLM, Unsloth. Issue/PR counts as reported by each digest; release windows cover 2026-12-24/25 UTC.*


---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-25

## 1. Today's Highlights

No new releases landed in the last 24 hours, but the issue/PR churn is heavy on **KV offloading, canonical layouts, and the Rust frontend**. The most active tracker remains the Batch Invariant feature (#27433, 114 comments), now feeding compile-level fix PRs such as deterministic-mode preservation (#75814). On the hardware side, ROCm and SM12x tuning continues to dominate merged-adjacent PRs, while a long tail of Kimi-K3/K3.1 and DeepSeek-V4 kernel-coverage work keeps the model-support backlog large.

## 2. Releases & Breaking Changes

None in the last 24h. Two in-flight changes worth tracking for config/API impact:

- **[RFC][Frontend] Separate client requests from trusted service operations (#74656)** — proposes distinguishing router-originated placement/auth metadata from untrusted client prompts; four-week feedback period runs through 2027-01-12. Could affect gateway-facing request schemas. [vllm-project/vllm#74656](https://github.com/vllm-project/vllm/issues/74656)
- **Graceful shutdown bug (#70844)** — API server keeps accepting requests after SIGTERM and returns 500s until engine teardown finishes. Not a breaking change yet, but a known operational hazard for rolling restarts. [vllm-project/vllm#70844](https://github.com/vllm-project/vllm/issues/70844)

## 3. New Model & Hardware Support

- **Mistral 5 Nano on R9700 (#77591)** — keeps some routed experts per layer in pinned CPU memory so a 1M-token KV cache fits alongside ~28.31 GiB of weights per 32 GB card. [vllm-project/vllm#77591](https://github.com/vllm-project/vllm/pull/77591)
- **Daughter (EIM-1) poetry model (#77682)** — character-level model without a Transformers config or tokenizer. [vllm-project/vllm#77682](https://github.com/vllm-project/vllm/pull/77682)
- **Qwen4 native tokenizer (#72851)** — feature request to drop the `--trust-remote-code` requirement. [vllm-project/vllm#72851](https://github.com/vllm-project/vllm/issues/72851)
- **Nemotron 3.5 ASR Streaming (#47455)** — 600M multilingual streaming ASR, OpenMDW-1.1. [vllm-project/vllm#47455](https://github.com/vllm-project/vllm/issues/47455)
- **Qwen4-35B-A3B FP8 recipe verified on MI300X/MI325X (#72457)**. [vllm-project/vllm#72457](https://github.com/vllm-project/vllm/pull/72457)
- **SM12x gap tracking (#41063)** — DeepSeek-V4-Flash still lacks full DeepGEMM SM 12.x kernel coverage on RTX 50 / GB10. [vllm-project/vllm#41063](https://github.com/vllm-project/vllm/issues/41063)
- **Rust frontend tiktoken fidelity fix (#75473)** — uses fastokens so long byte pieces match tiktoken's left-to-right merge order. [vllm-project/vllm#75473](https://github.com/vllm-project/vllm/pull/75473)

## 4. Performance & Optimization

- **ROCm sparse GQA prefill tuning (#62590, closed)** — `qsa_sparse_paged_attention` on gfx942/gfx950 now uses one warp per program above 512 programs, except BF16 K/V with `BLOCK_M >= 16` on gfx942 (`BLOCK_N=32`). Reported **1.2–1.4×** prefill speedup for Qwen3.8-Flash-Next. [vllm-project/vllm#62590](https://github.com/vllm-project/vllm/pull/62590)
- **MI325X TP4 FP8 fused-MoE config (#64662, closed)** — tuned Triton config for Qwen3.8-Flash-Next-FP8 (E=512, hidden 2560, MoE intermediate 640); removes slow fallback when `refine_fp8_moe_block_shape` shrinks 128×128 blocks to 32×32. [vllm-project/vllm#64662](https://github.com/vllm-project/vllm/pull/64662)
- **gfx942 MXFP4 MoE tiles (#66484, closed)** — pins matmul tiles for gpt-oss on gfx942 (no FP4 instructions; upcast path). [vllm-project/vllm#66484](https://github.com/vllm-project/vllm/pull/66484)
- **64 split-KV segments on gfx942 (#66485, closed)** — extends the SM120 under-filled-decode rule to CDNA; **batch-1 TPOT -14% at 8K, -36% at 32K** on MI325X with `TRITON_ATTN`. [vllm-project/vllm#66485](https://github.com/vllm-project/vllm/pull/66485)
- **DiffKV prefill tiling on SM80 (#61095)** — `BLOCK_M=128` + KV tile 64 gives **3.0×** on 200K-context chunks for GPUs without FA3/FA4. [vllm-project/vllm#61095](https://github.com/vllm-project/vllm/issues/61095)
- **KV offload store overlap (#77192)** — copies can overlap compute once data is old, recovering up to one forward pass of tail overlap per submission. [vllm-project/vllm#77192](https://github.com/vllm-project/vllm/pull/77192)
- **Zero-overhead OffloadingConnector tracker (#77160)** — target is no measurable cost when the connector never gets a cache hit. [vllm-project/vllm#77160](https://github.com/vllm-project/vllm/issues/77160)
- **FlashInfer PCIe IPC all-reduce RFC (#71638)** — proposes auto-enabling `FLASHINFER_PCIE_IPC` for small TP all-reduces on single-node PCIe hosts with full peer access. [vllm-project/vllm#71638](https://github.com/vllm-project/vllm/issues/71638)
- **Batch Invariant tracker (#27433)** — 114 comments; compile/determinism follow-ups still open. [vllm-project/vllm#27433](https://github.com/vllm-project/vllm/issues/27433)

## 5. Stability & Regressions

Ranked by severity:

1. **API server accepts requests after SIGTERM, returns 500s (#70844)** — affects Kubernetes/Envoy rolling restarts with pooled upstream connections. No linked fix PR in this window. [vllm-project/vllm#70844](https://github.com/vllm-project/vllm/issues/70844)
2. **Kimi K3 specialized decode stale gathered W_UV (#75902)** — with decode context parallelism, the all-gathered `W_UV` copy is not refreshed on weight reload; fix PR open. [vllm-project/vllm#75902](https://github.com/vllm-project/vllm/pull/75902)
3. **Qwen3.6-35B-A3B MXFP4 on Intel XPU drops more json_schema items (#70127)** — regression after #64687; no fix PR listed yet. [vllm-project/vllm#70127](https://github.com/vllm-project/vllm/issues/70127)
4. **NIXL PUSH_REG orphan registrations (#73437)** — unmatched decode-side registrations accumulate; fix PR open. [vllm-project/vllm#73437](https://github.com/vllm-project/vllm/pull/73437)
5. **Mamba step self-preemption bug (#72171)** — replace self-preemption with waiting for in-flight steps; fix PR open. [vllm-project/vllm#72171](https://github.com/vllm-project/vllm/pull/72171)
6. **Scheduler-owned KV transfer obligations RFC (#60986)** — asserts and premature block release in `_update_from_kv_xfer_finished`. [vllm-project/vllm#60986](https://github.com/vllm-project/vllm/issues/60986)
7. **Harmony `previous_input_messages` silently ignored on non-Harmony models (#68597)** — fix PR now rejects with 400 instead of rendering without history. [vllm-project/vllm#68597](https://github.com/vllm-project/vllm/pull/68597)
8. **CI: two H100 nightly accuracy cases can exceed 600s `/health` wait (#77683)** — DeepSeek load rose from 143 to 433 seconds on Dec 24. [vllm-project/vllm#77683](https://github.com/vllm-project/vllm/pull/77683)

## 6. What This Means for Application Developers

- **If you run long-context or agentic traffic**, the KV offload track is the one to watch: request-level promotion semantics (#66782), unified store admission (#76227), prefetch-hint consumption (#70499), and canonical TP-agnostic layouts (#61886, #77424) are all converging. Cache hit rates on multi-turn traces are already measurably sensitive to admission policy.
- **Anthropic API users**: `/v1/messages` hardening for Claude Code (#58647) is active, and the Responses API now correctly rejects `previous_input_messages` on non-Harmony models rather than silently dropping history (#68597). If you relied on the silent behavior, expect a 400.
- **Rolling restarts**: budget for the SIGTERM bug (#70844) — behind a pooling gateway, requests can hit a draining replica and fail with 500. Consider connection draining or readiness gating until fixed.
- **ROCm users**: several tuned configs for MI300X/MI325X are landing (Qwen3.8-Flash-Next, gpt-oss, Mistral 5 Nano recipes) — worth re-benchmarking if you previously saw fallback kernels.
- **Rust frontend (`VLLM_USE_RUST_FRONTEND=1`)**: still experimental. Feature-parity tracker is #44280, and tokenizer fidelity fixes are ongoing (#75473); don't move production traffic yet unless you're testing.
- **SM12x (RTX 50/GB10) users**: DeepSeek-V4-Flash still isn't fully covered end-to-end; check #41063 before committing hardware to that workload.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-25

## 1. Today's Highlights

No new releases landed in the last 24 hours, but traffic is heavy: 73 issues and 500 PRs were updated. The dominant themes are **PD disaggregation and KV cache optimization** (two roadmaps plus a tracking issue on protocol unification), **Ascend NPU feature bring-up** (MXFP8 DeepEP, PagedMoE offload, DeepSeek-V4 BF16 rollouts), and a cluster of **kernel-level memory-safety bugs** in indexer/MoE paths reported by a single author. On the negative side, the project's public Slack invite remains broken, with two separate issues filed ([#3929](https://github.com/sgl-project/sglang/issues/3929), [#60941](https://github.com/sgl-project/sglang/issues/60941)) — worth noting for anyone onboarding.

## 2. Releases & Breaking Changes

- **No new releases in last 24h.** No API or config migrations to report.
- **In-flight config/behavior changes to watch:** the `SGLANG_ENABLE_UOCR_SHM_WRAP_MODEL_DATA` env flag was removed by #60271, and a follow-up fix landed today ([PR #61354](https://github.com/sgl-project/sglang/pull/61354)) to clean up stale test patches. If you pin that flag, update your configs.
- **V1 profiling scheduler removed** in [PR #55916](https://github.com/sgl-project/sglang/pull/55916) — profiling is now unified through platform hooks. Out-of-tree platform authors should migrate to the hook interface.

## 3. New Model & Hardware Support

- **VILA1.5-3B** in-tree support added ([PR #58191](https://github.com/sgl-project/sglang/pull/58191)) — fixes loading of `llava_llama`/`LlavaLlamaModel` checkpoints with nested `llm_cfg`/`vision_tower_cfg`.
- **MiniMax M3.1 Flash on Ascend arch35** with ModelSlim MXFP8 + DSpark ([PR #58567](https://github.com/sgl-project/sglang/pull/58567)).
- **DeepSeek-V4-Flash BF16 rollouts on Ascend 950** ([PR #60692](https://github.com/sgl-project/sglang/pull/60692)) — native BF16 checkpoint loading with BF16 KV/index keys for post-training rollouts.
- **Apple Silicon serving redesign RFC** ([#32321](https://github.com/sgl-project/sglang/issues/32321)) — Torch-owned SRT path with an exported whole-model MLX region; implementation tracked in PR #36164.
- **Attention backend capability declaration RFC** ([#60673](https://github.com/sgl-project/sglang/issues/60673)) — would make FA3 hardware-agnostic and let OOT plugins register backends without SRT enum changes.
- **Ascend NPU Q4 multimodal roadmap** updated ([#43519](https://github.com/sgl-project/sglang/issues/43519)).
- **INT8 DSA KV cache on Ascend A3** ([PR #51010](https://github.com/sgl-project/sglang/pull/51010)) — reuses the A5 FP8 path via shared C8 storage; lightning-indexer KV dtype now independently configurable.

## 4. Performance & Optimization

- **PD disaggregation KV transfer roadmap** ([#60553](https://github.com/sgl-project/sglang/issues/60553)) — targets the case where long cached prefixes mean KV prep/transfer, not prefill compute, is the bottleneck.
- **Deferred Decode KV allocation + late decode DP placement** ([#58699](https://github.com/sgl-project/sglang/issues/58699)) — observations show requests spend seconds to >10s waiting in the prefill queue while KV prep happens unnecessarily early on the decode side.
- **Ascend 950 MXFP8 DeepEP low-latency dispatch** ([PR #60200](https://github.com/sgl-project/sglang/pull/60200)) — eliminates one activation requant per MoE layer per decode step by having the dispatcher emit MXFP8 directly.
- **Ascend 950 KDA decode state-contiguous tile orientation** ([PR #60202](https://github.com/sgl-project/sglang/pull/60202)) — converts strided state gathers into contiguous bulk copies; state I/O dominates KDA decode.
- **NPU PagedMoE expert offload** ([PR #58891](https://github.com/sgl-project/sglang/pull/58891)) — keeps expert weights in pinned host memory with paged cache and next-layer prefetch.
- **NVIDIA DP attention replicated-input gather by TP rank** ([PR #60015](https://github.com/sgl-project/sglang/pull/60015)) — with TP16/attention-DP4, lanes gather complete rows in DP order instead of scattered reads.
- **RTX PRO 6000 Blackwell (SM120) perf tracking** opened ([#60660](https://github.com/sgl-project/sglang/issues/60660)) — kernel settings and serving configs across GPU variants.
- **HiCache sliding-window trim for requests finishing in prefill** ([PR #61353](https://github.com/sgl-project/sglang/pull/61353)) — closes a SWA row leak for requests that generate exactly one token after prefill.
- **LoRA dynamic adapter CPU prep off the scheduler thread** ([PR #51328](https://github.com/sgl-project/sglang/pull/51328)) — moves weight normalization, pinned allocation, and small H2D copies to a background path.
- **AMD AITER spec-v2 host seq_lens mirror opt-out** ([PR #48897](https://github.com/sgl-project/sglang/pull/48897), closed) — resolves lengths on the forward stream when no backend needs the host mirror.

## 5. Stability & Regressions

Ranked by severity; kernel memory-safety issues are highest priority as they can silently corrupt output or crash the process.

- **`fused_k_indexer_norm_rope_store` writes a full page past the cache** ([#61255](https://github.com/sgl-project/sglang/issues/61255)) — host/kernel contract bug: index values not validated, only shapes/dtype/stride. Out-of-range `out_cache_loc` corrupts memory beyond the cache page.
- **`hash_topk` out-of-range `input_id` reads past `tid2eid`** ([#61250](https://github.com/sgl-project/sglang/issues/61250)) — silent wrong MoE routing or CUDA IMA depending on memory layout. Same root cause: launcher validates shapes but not token-id values used as row indices.
- **Scheduler AssertionError in `add_input_logprob_return_values`** ([#57059](https://github.com/sgl-project/sglang/issues/57059)) — reproducible with echo+logprobs in a busy chunked-prefill batch on Qwen3.5-4B; `len(input_token_logprobs_val) != relevant_tokens_len`. No fix PR yet.
- **HiCache aborts a running `ignore_eos` request with OOM despite retracting all others** ([#60581](https://github.com/sgl-project/sglang/issues/60581)) — occurs while a finished request's KV is still being backed up to host.
- **`RMSNorm.forward_cuda` crashes on `--dtype float32`** ([#61294](https://github.com/sgl-project/sglang/issues/61294)) — missing dtype guard on the default path.
- **GDN fused decode `conv_state_indices.shape == (batch,)` assertion** ([#61178](https://github.com/sgl-project/sglang/issues/61178)) — confirmed still present in v1.0.1 (`triton_gdn_fused_proj.py:593`), Qwen3.5 hybrid embedding server.
- **`softcap.py` CUDA invalid argument at ≥65536 tokens** ([#56470](https://github.com/sgl-project/sglang/issues/56470)) — Triton wrappers place `num_tokens` on `gridDim.y`, hardware limit 65535.
- **MiniCPM-V/o Resampler pos-embed cache unbounded growth** ([#58823](https://github.com/sgl-project/sglang/issues/58823)) — wide image followed by tall image needs ~29 GiB and OOM-kills the process.
- **LFM2 tool-call parser drops calls when tool names contain hyphens** ([#60422](https://github.com/sgl-project/sglang/issues/60422)) — agent sees an empty response; hyphens are valid in OpenAI tool names.
- **`ZmqEventPublisher.offset_endpoint_port` corrupts ephemeral port 0 and misclassifies hosts containing "inproc"** ([#61299](https://github.com/sgl-project/sglang/issues/61299)).
- **`state_capturer` crashes when host or device cache is disabled** ([#57015](https://github.com/sgl-project/sglang/issues/57015)).
- **DeepSeek-V4.1-Flash pre_from_prev + CP8 vision MoE router shape mismatch** ([#52215](https://github.com/sgl-project/sglang/issues/52215)) — crash on first prefill.
- **CI status** ([#17050](https://github.com/sgl-project/sglang/issues/17050)): 1 broken, 19 flaky, 955 recently fixed as of 2026-12-25 00:49 UTC. AMD PR test tracker ([#45847](https://github.com/sgl-project/sglang/issues/45847)) also active.

## 6. What This Means for Application Developers

- **If you serve long-context or agentic workloads**, the PD disaggregation and KV transfer roadmaps ([#60553](https://github.com/sgl-project/sglang/issues/60553), [#58699](https://github.com/sgl-project/sglang/issues/58699)) are directly relevant — the identified bottleneck is KV prep/transfer latency for cached-prefix requests, not prefill compute. Expect config surface changes here in coming releases.
- **Avoid float32 serving and >65k-token softcap batches** until [#61294](https://github.com/sgl-project/sglang/issues/61294) and [#56470](https://github.com/sgl-project/sglang/issues/56470) are fixed.
- **Check your chunked-prefill + logprobs usage**: [#57059](https://github.com/sgl-project/sglang/issues/57059) can kill the scheduler under load. If you rely on `return_sampling_mask` or echo with logprobs in a busy batch, pin a known-good build.
- **Hyphenated tool names break LFM2 agents** ([#60422](https://github.com/sgl-project/sglang/issues/60422)) — if you're building OpenAI-compatible tool-calling on LFM2, avoid hyphens or wait for the parser fix.
- **Out-of-tree platform authors**: the profiling unification ([PR #55916](https://github.com/sgl-project/sglang/pull/55916)) and the proposed attention backend capability RFC ([#60673](https://github.com/sgl-project/sglang/issues/60673)) both aim to reduce SRT coupling — good time to review the hook interfaces.
- **NPU users** get meaningful decode-step wins this cycle (MXFP8 DeepEP dispatch, KDA contiguous state, PagedMoE offload) — worth benchmarking on Ascend 950/A3 if MoE or recurrent decode dominates your latency.
- **Slack onboarding is still broken** ([#3929](https://github.com/sgl-project/sglang/issues/3929), [#60941](https://github.com/sgl-project/sglang/issues/60941)) — use GitHub Discussions/issues for community support in the meantime.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-25

## 1. Today's Highlights

The project shipped a steady stream of backend polish today, with SYCL getting F16-KV flash-attention attention support on Xe2, OpenCL gaining `q8_0` get-rows and `F32 POOL_2D` kernels, and a NEON i8mm determinism fix aligning q4_K×q8_K results with the SVE path. Two user-facing items stand out for server operators: a new embeddings pool-span API (`--pooling none` + `pool_groups`) landed in the server, and multimodal video input via `vllm-d3` landed under `/v1/systemone`. On the regression front, a Vulkan decode slowdown on Intel iGPUs (issue #35715) and persistent context-checkpoint invalidation on hybrid/recurrent models (#24055) remain open and are worth watching.

---

## 2. Releases & Breaking Changes

Nine build-tagged releases landed in the last 24h (b13700–b13708). None carry formally breaking API changes, but two are behavior-relevant:

- **b13707 — server: read videos with vllm-d3 in `/v1/systemone`** ([PR link](https://github.com/ggml-org/llama.cpp/pull/35240)) — adds video ingestion via the vllm-d3 pipeline. Video limits are hard-coded in `mtmd`; no new GGUF metadata. Operators ingesting video through the OpenAI-style `/v1/systemone` endpoint should re-verify MIME handling.
- **b13699 — server: embeddings pool span API** ([PR #34451](https://github.com/ggml-org/llama.cpp/pull/34451)) — adds per-span embeddings with `--pooling none` and fixes a bug where `--pooling last` on causal models split the prompt into multiple batches and cleared spans. Clients using `/embedding` with custom pooling should re-read the response shape.

Other releases are backend-local: b13708 (SYCL), b13706/b13705 (OpenCL), b13704/b13703 (ggml-cpu NEON/RISC-V), b13702 (Haiku build), b13701/b13700 (mtmd text/image handling). No migration steps required for typical server deployments.

---

## 3. New Model & Hardware Support

- **Haiku OS build support** — [PR #33168](https://github.com/ggml-org/llama.cpp/pull/33168) / b13702.
- **OpenCL: `q8_0` get-rows** — [PR #32204](https://github.com/ggml-org/llama.cpp/pull/32204) / b13706; **`F32 POOL_2D`** — [PR #35763](https://github.com/ggml-org/llama.cpp/pull/35763) / b13705.
- **SYCL: F16-KV + re-tiled Q8_0 decode arms for fattn-dpas on Xe2** — [PR #32486](https://github.com/ggml-org/llama.cpp/pull/32486) / b13708. Closes a gap where F16-KV models fell through to `flash_attn_ext_vec` on Battlemage.
- **Vulkan: non-contiguous F32 `SUM`** — [PR #35828](https://github.com/ggml-org/llama.cpp/pull/35828) (open). Covers remaining unsupported sliced `SUM` cases in `test-backend-ops` (part of #14909).
- **HIP: kv_rows flash attention on RDNA3/RDNA4** — [PR #35400](https://github.com/ggml-org/llama.cpp/pull/35400) (open). Currently `ggml_cuda_get_best_fattn_kernel` rejects kv_rows FA on `amd_wmma_available`, forcing Qwen4-35B-A3B to attend over the full cache. This PR enables selective-cache attention on those GPUs.
- **Proposed: TQ1_G ternary quantization** (Loyal Puli / Muse-Glimmer, type id 144) with CPU/Metal/CUDA backends — [PR #35832](https://github.com/ggml-org/llama.cpp/pull/35832) (closed; worth tracking for future rework).
- **Model port discussion: Molmo3-4B** (multimodal with native grounding outputs) — [issue #34191](https://github.com/ggml-org/llama.cpp/issues/34191).
- **Feature request: SenseNova-Loop architecture support** — [issue #31571](https://github.com/ggml-org/llama.cpp/issues/31571) (+13 👍).

---

## 4. Performance & Optimization

Concrete numbers where the PR cites them:

- **Vulkan: 2-row K-quant MMVQ on Intel Xe2 / Mesa ANV** — [PR #35836](https://github.com/ggml-org/llama.cpp/pull/35836) (open). Uses 2 rows per workgroup for `Q3_K/Q4_K/Q5_K/Q6_K` integer MMVQ when `num_cols >= 2`, 1 row for single-token decode. Measured on Intel Arc Pro B60 (BMG G21) under Mesa 26.3.
- **CUDA: FA decode tuned for GQA-4 on SM100** — [PR #35713](https://github.com/ggml-org/llama.cpp/pull/35713) (open). Prefers MMA for single-token FA at ≥8192 padded KV rows; improved Llama 3.1 8B decode throughput at long context on B200. Deliberately skips the first few request steps.
- **Humble but important:** `ggml-cpu` NEON q4_K×q8_K now uses fused multiply-add to match the SVE path — [PR #33543](https://github.com/ggml-org/llama.cpp/pull/33543) / b13704. This is a *correctness-vs-compiler* fix, not a raw speedup, but it removes Clang-vs-GCC numerical divergence.
- **RISC-V: explicit RMM rounding** in `quantize_row_q8_0` / `q8_1` — [PR #35399](https://github.com/ggml-org/llama.cpp/pull/35399) / b13703. Matches scalar `roundf` regardless of the caller's `frm` CSR.
- **HIP: compress embedded device code by default** — [PR #35094](https://github.com/ggml-org/llama.cpp/pull/35094) (closed). Fixes `ubuntu-24-rocm` link failures from the FA MMA f16 bias work in #33180; reduces `.so` size.
- **OpenCL GMEM kernels** in flight: `MUL_MAT` — [PR #32286](https://github.com/ggml-org/llama.cpp/pull/32286); `FLASH_ATTN_EXT` — [PR #32302](https://github.com/ggml-org/llama.cpp/pull/32302). Motivated by FastWan.
- **CPU soft-max fusion** — [PR #26468](https://github.com/ggml-org/llama.cpp/pull/26468) (closed, memory-traffic reduction for CPU `GGML_OP_SOFT_MAX`, used in MoE routing, sampler, and FA-off attention).
- **RVV Mamba-2 SSM_SCAN** reuse of B/C across head rows — [PR #33435](https://github.com/ggml-org/llama.cpp/pull/33435) (open). Targets A100-class cores with VLEN=1024 where per-row `vsetvl` dominates.
- **DFlash2 arena separation + scheduler reuse** — [PR #35740](https://github.com/ggml-org/llama.cpp/pull/35740) (open). Draft model's inject/draft steps no longer stomp each other's compute graph, restoring graph reuse across tokens.

---

## 5. Stability & Regressions

Ranked by likely production impact:

1. **Vulkan decode regression on Intel Raptor Lake iGPU (open)** — [issue #35715](https://github.com/ggml-org/llama.cpp/issues/35715). Qwen4-35B-A3B decode ~2.5× slower since b13151; `GGML_VK_DISABLE_FUSION=1` restores throughput. **No fix PR referenced yet.** Mitigation: disable fusion or pin to ≤b13151 on affected iGPUs.
2. **Context checkpoints always invalidated on hybrid/recurrent models (open)** — [issue #24055](https://github.com/ggml-org/llama.cpp/issues/24055) (25 comments). Eliminates the point of checkpointing on those architectures. No fix PR noted.
3. **SYCL MKL FA fallback aborts on long prompts when `GGML_SYCL_FA_ONEDNN_MAX_KV > 0`** — [issue #34272](https://github.com/ggml-org/llama.cpp/issues/34272). Arc Pro B70 (BMG-G31), MoE, ~14k prompts. Mitigation: set `GGML_SYCL_FA_ONEDNN_MAX_KV=0`.
4. **SYCL non-contiguous input aborts / wrong values** — [issue #35537](https://github.com/ggml-org/llama.cpp/issues/35537). Several ops affected on `bmg-g21`.
5. **Vulkan: random all-NaN logits on Radeon 680M, gone with integer dot product disabled** — [issue #31509](https://github.com/ggml-org/llama.cpp/issues/31509). Since b10343. Mitigation: disable integer dot product.
6. **CUDA illegal memory access in `SET_ROWS` after SWA checkpoint invalidation** (Gemma 4 E4B + q8_0 KV + draft-mtp) — [issue #32900](https://github.com/ggml-org/llama.cpp/issues/32900).
7. **Vulkan: iGPU CPU-resident layers consume device memory via host buffer** — [issue #31538](https://github.com/ggml-org/llama.cpp/issues/31538).
8. **Qwen4-35B-A3B greedy output depends on prompt batch split** — [issue #33751](https://github.com/ggml-org/llama.cpp/issues/33751). `/v1/chat/completions` differs from `/completion`; NOT caused by the chat parser.
9. **Server: queued requests not scheduled when all slots free** — [issue #34906](https://github.com/ggml-org/llama.cpp/issues/34906). Potential throughput cliff under load.
10. **IQ2/IQ3 quantizers map exact zeros to +1, injecting DC bias on MXFP4-derived models** — [issue #35179](https://github.com/ggml-org/llama.cpp/issues/35179) (DeepSeek-V4.1-Flash class).
11. **llama-server `--list-devices` reports 0 MiB on RTX 5090 and OOM on empty cards** — [issue #34271](https://github.com/ggml-org/llama.cpp/issues/34271).
12. **Tool-call parsers:** autoparser grammar ignores `parallel_tool_calls=false` — [issue #34132](https://github.com/ggml-org/llama.cpp/issues/34132); Qwen3-Coder tool markup inside code examples triggers false tool calls / HTTP 500 empty grammar stack — [issue #32853](https://github.com/ggml-org/llama.cpp/issues/32853); Gemma 4 out-of-order tool arguments silently dropped — fix landed in [PR #35174](https://github.com/ggml-org/llama.cpp/pull/35174) (closed, key-order enforcement relaxed).
13. **Closed today:** #13164 (Qwen3 30B A3B server crash), #35129 (Mistral 5 Nano FA on ROCm after ubatch 64), #31472 (DFlash/dspark temp-0 divergence — closed stale), #31704 (cancelled embedding leak), #31298 (glm-ocr chat_template), #31805 (allOf non-object grammar), #32587 (embeddings pool span — fulfilled by b13699).

---

## 6. What This Means for Application Developers

- **Server embeddings got a real API surface.** The `pool_groups` / span API in b13699 lets you request mean pooling over named token spans in one call, without falling back to client-side pooling. If you're building retrieval pipelines, this is the cleanest path today; be aware that `--pooling last` batching semantics were also fixed in the same release, so re-test any prompt that previously crossed a batch boundary.
- **Video in, via `/v1/systemone`.** The `vllm-d3` integration gives multimodal servers a video ingestion route, but limits are hard-coded in `mtmd` — treat them as fixed until GGUF metadata is plumbed through. Don't design around configurable video length yet.
- **Pick your backend against the regression list.** If you run Vulkan on Intel iGPUs, either disable fusion or pin below b13151 until #35715 is resolved. On SYCL/Xe2, keep `GGML_SYCL_FA_ONEDNN_MAX_KV=0` unless you're on a short-prompt workload. On RDNA2, disable integer dot product if you see NaN logits.
- **Tool-calling remains the highest-variance surface.** Three of today's items (#34132, #32853, and the now-fixed #35174) involve parsers either losing constraints or firing on text that looks like markup. If you rely on `parallel_tool_calls=false` or `tool_choice=required`, validate server-side enforcement in your integration tests — the grammar doesn't currently guarantee it.
- **Speculative decoding is getting cheaper but not yet free of correctness caveats.** The DFlash2 graph-reuse fix (#35740) is real perf work, and #31472 (temp-0 divergence with `draft-dflash`/`draft-dspark` at 100% acceptance) was closed stale, not fixed. At `--temp 0`, don't assume spec decoding is output-identical to autoregressive decoding.
- **Quantization edge cases matter if you serve MoE/MXFP4-derived models.** The IQ2/IQ3 zero→+1 DC-bias report (#35179) affects models with a large fraction of exact-zero weights; if you serve DeepSeek-V4.1-Flash-class models, logit drift is plausible until addressed.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-25

## 1. Today's Highlights

Ollama shipped **v0.40.26**, tightening tool-calling reliability for Muse Glimmer 1.0/1.5 and improving MLX prompt-cache retention in Claude Code workflows. The PR queue is dominated by **long-running stability and performance work**: a new default context-sizing policy (#20883), a tokenizer moved to repo root with ~95–98% fewer per-request allocations (#20737), and a substantial rewrite of `ollama ps` memory accounting (#20886, closes #17251). Meanwhile, several closed bugs around **Glimmer tool-call parsing** and **MLX prefix-cache invalidation** (e.g., #20451, #20517, #19792) are being replaced by targeted PRs, suggesting the parser and cache layers are still the most volatile parts of the stack.

## 2. Releases & Breaking Changes

- **v0.40.26** — https://github.com/ollama/ollama/releases
  - More reliable tool calling for **Muse Glimmer 1.0 and 1.5** (#20728, #20855).
  - MLX runner: **prompt cache is now retained** when a client edits a reply before resubmitting in Claude Code.
  - Faster streaming of long responses through the OpenAI-compatible endpoint.
- **Behavioral change incoming (PR #20883)** — default context now sized to **largest that fits in GPU memory**, replacing fixed 4k/32k/256k tiers. App gets an "Auto" context slider; Windows fit accounts for non-Ollama memory pressure. Plan for higher default VRAM/context footprints. https://github.com/ollama/ollama/pull/20883
- **Config surface (PR #20887)** — `ollama serve` can now read env vars from a `server.json` / `env` object, reducing duplication across systemd, launchd, and shell launchers. https://github.com/ollama/ollama/pull/20887

## 3. New Model & Hardware Support

- **Dory2.0 architecture request (#20873)** — NVIDIA-Nemotron-Labs-*Dory2.0-4B* (looped hybrid Gated-Delta-Product LM, elastic `dory2.num_loops` 1–4, 256K context). Currently **fails to load** on 0.40.x. https://github.com/ollama/ollama/issues/20873
- **Gemma 4 tool calls (PR #20239)** — constrained decoding via grammar to match the chat template's exact call format (bare keys, `<|"|>` strings). Fixes silent drops on keys with spaces (#18390). https://github.com/ollama/ollama/pull/20239
- **MLX runner — causal media prefix reuse (PR #20859)** — blocks prefix-cache restores across vision/multimodal expansions, preventing reuse of vision-dependent KV state. https://github.com/ollama/ollama/pull/20859
- **Agent Client Protocol / MCP over stdio (PRs #20815, #20891)** — `ollama run -x` gains ACP and MCP server transport. https://github.com/ollama/ollama/pull/20891

## 4. Performance & Optimization

- **Tokenizer + BPE rewrite (PR #20737)** — package moved to repo root; **95% fewer bytes allocated per warm chat, 98.8% fewer per warm code prompt**; cold-chat p99 down from 60 µs → 46 µs. https://github.com/ollama/ollama/pull/20737
- **KV cache unified slots (#20398)** — recommendation to enable `--kv-unified` by default when `OLLAMA_NUM_PARALLEL > 1`; current behavior drops decode throughput **~43%** with 3+ concurrent non-contiguous sequences. https://github.com/ollama/ollama/issues/20398
- **CI test speedup (PR #20730)** — slowest Go job **15m21s → 3m52s** (macOS), race job 13m32s → 5m31s. https://github.com/ollama/ollama/pull/20730
- **Context auto-sizing (PR #20883)** — removes a class of "why is it only using 4k context" issues, at the cost of higher baseline memory use. https://github.com/ollama/ollama/pull/20883
- **Glimmer parser whitespace rescanning (PR #20889)** — a literal `<|eom|>` in a tool argument previously triggered >15 s rescans on 512 KiB trailing text. https://github.com/ollama/ollama/pull/20889
- **Agent/CLI directory reads (PR #20892)** — honors umask and shows write diffs, reducing surprise on agent-mode filesystem ops. https://github.com/ollama/ollama/pull/20892

## 5. Stability & Regressions (ranked)

1. **Blob upload deadlock on 307 redirects (#20893)** — `b.nextURL <- nextURL` before `resp.Location()` can deadlock or corrupt the URL on malformed redirects. **Fix PR open**. https://github.com/ollama/ollama/pull/20893
2. **Blob download race (#20868)** — concurrent `downloadBlob` waiters read `b.done`/`b.Total` while `Prepare` is still mutating them. **Fix PR open**. https://github.com/ollama/ollama/pull/20868
3. **Windows autostart CWE-428 (#20671)** — unquoted autostart path; profiles with spaces trigger "How do you want to open this file?" at login. Open, no fix PR. https://github.com/ollama/ollama/issues/20671
4. **Qwen4-Exp thinking boundary (#20854)** — entire reply labeled as reasoning when `` is a special token; `--hidethinking` returns nothing. Open. https://github.com/ollama/ollama/issues/20854
5. **`/api/chat` image tokenizer crash (#19911, CLOSED)** — message text containing `[img-` caused HTTP 400 "Failed to tokenize prompt" on vision models. Resolved. https://github.com/ollama/ollama/issues/19911
6. **`ollama ps` VRAM undercounting (#17251, fix PR #20886)** — draft weights overwriting main weights; sliding-window KV overwriting full KV; only last mapped buffer counted. **Fix PR open**. https://github.com/ollama/ollama/pull/20886
7. **MLX DFlash2 prefix-cache eviction (#20517, CLOSED)** — any rewind past the draft's sliding window dropped the entire prefix cache. Resolved. https://github.com/ollama/ollama/issues/20517
8. **`/v1/systemone` empty-state rejection (#20867)** — non-`vllm-d3` decision encodings (e.g. `clef`) return `state must not be empty`. Open. https://github.com/ollama/ollama/issues/20867
9. **Anthropic API context limit surfacing (PR #20774, CLOSED)** — `/v1/messages` now returns HTTP 400 with token counts for oversized prompts and partial replies on mid-generation fill, instead of silently dropping messages. https://github.com/ollama/ollama/pull/20774

## 6. What This Means for Application Developers

- **Tool-call reliability is materially improving** for Muse Glimmer and Gemma 4, but the parser surface is still churning. If you rely on namespaced tool calls or keys containing spaces/non-standard characters, pin your Ollama version and re-test on upgrade.
- **Context sizing defaults are about to change (#20883).** Apps that hard-code a context or assume a 4k default will now see larger VRAM footprints by default on capable hardware; local dev boxes may OOM where they previously didn't. Expose the context setting to users.
- **Better Anthropic-compat semantics (#20774)** — clients can now detect oversized requests and mid-reply context exhaustion instead of getting a silently truncated answer. This is a meaningful improvement for long-running agent loops; add compaction logic to your client.
- **`--kv-unified` matters for concurrency** — if you self-host with `OLLAMA_NUM_PARALLEL > 1`, expect the current ~43% decode-throughput penalty with non-adjacent slots (#20398) until it becomes default.
- **Agent transports are expanding** — ACP and MCP over stdio in `ollama run -x` (#20815, #20891) plus directory listing with write diffs (#20892) point toward Ollama as a first-class agent host rather than just a model server. Worth prototyping if you're building IDE or CLI agents.
- **Windows desktop deployments**: watch #20671 before shipping to enterprise users with spaced profile paths.

*Sources: github.com/ollama/ollama — issues, PRs, and releases updated 2026-12-24/25.*

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-25

## 1. Today's Highlights

No new releases landed in the last 24h, but the issue tracker remains highly active (74 issues updated, 500 PRs touched) with a clear pattern: **cost/budget accounting correctness** and **streaming translation fidelity** dominate. Several high-severity bugs were closed today (memory leak on v1.106.x, latency-based-routing Redis overwrite, auth bypass via empty scope claim), while a `p0`-tagged auth bug about global credential exfiltration via `api_base` override sits open. On the PR side, a large batch of streaming/caching/billing fixes from `mateo-berri` and `devin-ai-integration[bot]` advanced toward merge.

---

## 2. Releases & Breaking Changes

- **No new releases in the last 24h.**
- **Docs correction needed**: `redact_tokens_in_spend_logs` is documented as on-by-default but has been opt-in since #51729 (v1.115.0). Token-shaped secrets in prompts are stored in clear unless explicitly enabled. → [Issue #61520](https://github.com/BerriAI/litellm/issues/61520)
- **Security advisory metadata issue**: GHSA-mpqq-3cc5-fgh2 has malformed affected-version ranges (one empty, one unbounded), which could cause downstream scanners to mis-scope exposure. → [Issue #57510](https://github.com/BerriAI/litellm/issues/57510)
- **Regression note for v1.106.4 users**: memory growth regression (now closed) affected the v1.105.1 → v1.106.4 upgrade path; rollback was the workaround. → [Issue #48678](https://github.com/BerriAI/litellm/issues/48678)

---

## 3. New Model & Hardware Support

- **Vertex AI partner models via Responses API** (feature request): support for Meta Muse, OpenAI GPT 6.x and similar publisher-scoped, OpenAI-compatible Responses endpoints inside the `vertex_ai/` provider. → [Issue #51074](https://github.com/BerriAI/litellm/issues/51074)
- **Azure `gpt-live-1.2` cost-map pricing** (PR, closed): adds `azure/gpt-live-1.2` @ $3/hr and `azure/eu/gpt-live-1.2` @ $3.60/hr; previously logged at $0 and never counted against budgets. → [PR #61478](https://github.com/BerriAI/litellm/pull/61478) / [PR #61573](https://github.com/BerriAI/litellm/pull/61573)
- **Ollama credentialed clouds** (PR): dashboard/Ollama credential form now supports an optional API key (needed for Ollama Cloud and key-protected endpoints). → [PR #61007](https://github.com/BerriAI/litellm/pull/61007)

---

## 4. Performance & Optimization

- **`/v1/responses` event-loop stall fixed** (PR): streamed responses through the Chat Completions bridge were rebuilding the response twice — once on a worker thread and again on the event loop, serializing other requests on that worker. Now reuses the built response. → [PR #59646](https://github.com/BerriAI/litellm/pull/59646)
- **Vertex Gemini image routes — per-request OAuth token fetch**: every `/v1/images/generations` and `/v1/images/edits` call rebuilds credentials and fetches a new token because `VertexBase` caches per-instance. Latency and quota impact on high-volume image workloads. → [Issue #53338](https://github.com/BerriAI/litellm/issues/53338)
- **Async OIDC/Google `api_key` stale-fetch**: after a metadata server failure, the next call can reuse the failed fetch rather than retrying — relevant to cold-start and token-refresh storms. → [Issue #53944](https://github.com/BerriAI/litellm/issues/53944)

---

## 5. Stability & Regressions

Ranked by severity:

- **P0 — Global credential exfiltration via `api_base` override** (open): the common pattern `api_key = api_key or litellm.gdc_key or get_secret_str(...)` combined with a caller-supplied `api_base` can send a proxy's credentials to an attacker-controlled endpoint. Highest-impact open item today. → [Issue #31467](https://github.com/BerriAI/litellm/issues/31467)
- **P0 — Memory leak ~100 MB/min/pod on v1.106.4** (closed): upgrade from v1.105.1 caused linear memory growth, CPU doubling, and liveness failures in ~27 min. Rollback fixed it. → [Issue #48678](https://github.com/BerriAI/litellm/issues/48678)
- **P0 — ID-JAG empty `scope` claim mints full proxy credential** (closed): a signed assertion with a present-but-empty `scope` was treated as full-access. → [Issue #50627](https://github.com/BerriAI/litellm/issues/50627)
- **P1 — `allow_requests_on_db_unavailable` silently drops spend logs** (open): readiness flaps between connected/disconnected; with `--iam_token_db_auth` and one worker per instance, accounting is lost during DB blips. → [Issue #61012](https://github.com/BerriAI/litellm/issues/61012)
- **P1 — Content Filter blocks all subsequent requests after one jailbreak detection** (open): a `pre_call` BLOCK guardrail permanently poisons the session state. → [Issue #47248](https://github.com/BerriAI/litellm/issues/47248)
- **P0/CLOSED — Access-group bypass with empty `models` list** (v1.82.3): keys with `access_group_ids` but no native `models` could call any deployment. → [Issue #46951](https://github.com/BerriAI/litellm/issues/46951)
- **Streaming translation — tool call names/IDs rebuilt from last fragment only** (open): `get_` + `weather` becomes `weather`; same for `call_id`. Breaks agent tool routing. → [Issue #44392](https://github.com/BerriAI/litellm/issues/44392)
- **Ollama streaming replaces tool call IDs with random UUIDs** (open), breaking multi-turn tool correlation. → [Issue #46543](https://github.com/BerriAI/litellm/issues/46543)
- **Azure image generation `stream=true` returned 500 "Expecting value"** — fix PR open. → [PR #61461](https://github.com/BerriAI/litellm/pull/61461)
- **Budget reservation on `/v1/systemone` and `/v1/decisions` far exceeds real cost** (open), causing spurious `422 budget_exceeded` on small keys. → [Issue #61208](https://github.com/BerriAI/litellm/issues/61208)
- **Missing-cost responses release reservations without recording spend** (open) — silent budget leak. → [Issue #35525](https://github.com/BerriAI/litellm/issues/35525)

**Fixes landed / in flight today:**
- Bedrock invoke streaming now bills completion tokens (OpenAI-shaped chunks). → [PR #53850](https://github.com/BerriAI/litellm/pull/53850) / LTS [PR #53851](https://github.com/BerriAI/litellm/pull/53851)
- `/v1/messages` keyed cache hits return Anthropic-shaped bodies on all bridges. → [PR #61397](https://github.com/BerriAI/litellm/pull/61397)
- Claude 4.x tool follow-ups after thinking-block/text interleaving no longer 400. → [PR #61570](https://github.com/BerriAI/litellm/pull/61570)
- Proxy sets a config file's own `environment_variables` before resolving `os.environ/` references. → [PR #61453](https://github.com/BerriAI/litellm/pull/61453)
- In-request sub-calls (router classifiers, semantic cache embeddings, MCP loops) no longer log under the parent's record ID. → [PR #61402](https://github.com/BerriAI/litellm/pull/61402)
- Latency-based-routing Redis overwrite fixed. → [Issue #61479](https://github.com/BerriAI/litellm/issues/61479)
- Ollama cached prompt tokens now priced at cached input rate. → [PR #61555](https://github.com/BerriAI/litellm/pull/61555)

---

## 6. What This Means for Application Developers

- **Lock down `api_base`**: if your app or any wrapper passes a user-controlled `api_base`, treat it as an SSRF/credential-exfil vector today. Validate against an allowlist until [#31467](https://github.com/BerriAI/litellm/issues/31467) lands.
- **Don't rely on spend logs as your source of truth** during DB outages — `allow_requests_on_db_unavailable: true` will silently drop them ([#61012](https://github.com/BerriAI/litellm/issues/61012)). Reconcile with provider billing if you charge back.
- **Agent/tool-calling stacks**: two open streaming bugs ([#44392](https://github.com/BerriAI/litellm/issues/44392), [#46543](https://github.com/BerriAI/litellm/issues/46543)) corrupt tool names/IDs on partial-fragment streams. If you run Ollama or non-OpenAI streamers in the tool loop, pin IDs yourself or buffer until the full tool call arrives.
- **Streaming guardrails**: `streaming_buffer_until_moderated` still defaults to `false`, so custom `apply_guardrail` post-call checks sample every Nth chunk while the rest reach the client ([#56527](https://github.com/BerriAI/litellm/issues/56527)). Set it explicitly if moderation latency is acceptable.
- **Hybrid Anthropic/OpenAI gateways**: the `/v1/messages` cache-shape fix ([#61397](https://github.com/BerriAI/litellm/pull/61397)) is worth tracking if you run both SDKs against one proxy — cache hits previously returned OpenAI bodies that crashed the Anthropic client.
- **Docs drift**: audit any config relying on defaults documented older than v1.115.0 — token redaction in spend logs is now opt-in ([#61520](https://github.com/BerriAI/litellm/issues/61520)), and the ID-JAG scope handling on your version may predate the fix ([#50627](https://github.com/BerriAI/litellm/issues/50627)).

---
*Generated from github.com/BerriAI/litellm activity on 2026-12-24/25. Comment counts shown as reported; several PRs list `Comments: undefined`. No releases in window.*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-25

## 1. Today's Highlights

Unsloth shipped **v0.1.942-beta**, a substantial Studio UX release adding Git integration directly in chat, a persistent side panel, and folder-based project organization. On the performance side, a wave of `danielhanchen` PRs landed targeting inference throughput (Qwen4 DFlash drafter on tight-fit NVIDIA cards, LTX video on RDNA4), finetuning pipeline overlap (background data prep), and several long-standing Studio scaling bugs around compaction and token counting. Stability remains noisy: Windows Smart App Control / Defender continues to block signed and unsigned binaries, and multiple GPU-detection and mmap regressions were reported against recent builds.

---

## 2. Releases & Breaking Changes

**v0.1.942-beta — Git in Chat + New Side Panel + Folders**
- In-chat Git workflow: commit, push, browse history without leaving the conversation.
- New side panel hosts files, diffs, and side chats alongside the active conversation; an "Activity" view consolidates everything about a chat.
- Folder-based project organization is now first-class.
- URL: unslothai/unsloth (release channel)

No API or config breaking changes were announced in the release notes, but note the behavioral regression introduced in **0.1.941** where an explicit `--load-mode none` is overridden and mmap is forced on oversized models — see §5.

---

## 3. New Model & Hardware Support

- **Mistral 5 Flash 422B-A24B (MoE) GGUF with MXFP4 expert offloading** — feature request open for Studio support. [#25566](https://github.com/unslothai/unsloth/issues/25566)
- **Strata engine / Qwen4-35B-A3B-Strata `.strata` files** — Desktop cannot discover or load these for the built-in Strata engine. [#22388](https://github.com/unslothai/unsloth/issues/22388)
- **Custom image models in chat** — request to allow user-imported ComfyUI-style model folders to be selected as chat image backends, not just featured "Discover models." [#24676](https://github.com/unslothai/unsloth/issues/24676)
- **Per-model reasoning effort levels from `/models`** — Custom connections with `reasoning_effort` style currently expose a single global picker; request to read per-model ladders from the `/models` endpoint. [#21510](https://github.com/unslothai/unsloth/issues/21510)
- **Ryzen AI Max / RDNA Linux image models** — PR #26099 enables Qwen-Image-2.1, Z-Image-Turbo, and FLUX.2 klein on 32 GB Ryzen AI PCs under Linux by not treating the GPU's half-RAM default as a hard ceiling. [#26099](https://github.com/unslothai/unsloth/pull/26099)

---

## 4. Performance & Optimization

**Inference / serving**
- **Qwen4-35B-A3B ~30% faster writes on cards where it just fits** — restores the DFlash drafter for tight-memory NVIDIA cards (previously only slightly smaller footprints got a drafter). Requires `llama.cpp b13656-mix-852f6...`. [#26151](https://github.com/unslothai/unsloth/pull/26151)
- **LTX-2.5 full-size video steps on Radeon RX 9060 XT** — per-step time drops from ~38 s to ~17.5 s (≈18.5 s average), cutting about a minute per clip with bit-identical output. [#26153](https://github.com/unslothai/unsloth/pull/26153)
- **First image ~2–3 s sooner on Ryzen AI Max (Windows)** — Z-Image-Turbo ~3 s and Qwen-Image-2.1 ~2 s faster to first picture when the Images page was warm; pixel-identical output. [#26127](https://github.com/unslothai/unsloth/pull/26127)
- **Long chats with tools: incremental token counting** — Studio no longer re-sends the entire prompt to `llama-server`'s tokenizer for every candidate count; only new spans are counted, keeping results exact. Most impactful at compaction. [#26148](https://github.com/unslothai/unsloth/pull/26148)
- **GGUF image batches stream results per-image** — on single-GPU sd.cpp, each finished image appears immediately and **Stop** preserves completed ones. [#26071](https://github.com/unslothai/unsloth/pull/26071)
- **Idle batch speed test no longer resets on interruption** — retains finished rounds instead of restarting from zero and pinning the GPU for up to 10 minutes. [#26154](https://github.com/unslothai/unsloth/pull/26154)

**Finetuning**
- **Background batch preparation for SFT/DPO/GRPO** — CPU-side decode/resize/tokenize for image/audio/video data now runs on a background thread while the GPU trains the previous step, eliminating per-step CPU stalls. [#25949](https://github.com/unslothai/unsloth/pull/25949)
- **GRPO/DPO image dedup per step** — each distinct image is processed once instead of once per generation (8× per step with 4 answers for GRPO; 2× for DPO). [#25944](https://github.com/unslothai/unsloth/pull/25944)
- **`offload_layers` extended to FSDP2, tensor, pipeline, and expert parallel** — previously restricted to single-GPU/DDP/context-parallel; pipeline parallel previously accepted the flag without actually splitting offloaded layers. [#26135](https://github.com/unslothai/unsloth/pull/26135)

**Regression watch (perf)**
- Unsloth's bundled `llama.cpp` build is reportedly slower than upstream on `q4_0` KV cache under Windows Vulkan, with repeated graph reallocations (`splits = 22`). [#25596](https://github.com/unslothai/unsloth/issues/25596)

---

## 5. Stability & Regressions

Ranked by severity for production-facing Studio users.

1. **Agent re-answers after final reply when a trailing tool call fires at turn end** (v0.1.941) — the harness feeds a late tool result back, triggering a duplicate generation. High impact for agentic loops. [#25766](https://github.com/unslothai/unsloth/issues/25766)
2. **Studio 0.1.941 forces mmap on oversized models, decode collapses ~22 → ~3 tok/s** on Windows iGPU; explicit `--load-mode none` is overridden. Direct throughput regression from 0.1.940. [#25647](https://github.com/unslothai/unsloth/issues/25647)
3. **Windows Smart App Control blocks `libtorchaudio.pyd`** (`0xc0e90002`) — GPU not detected on Win11 ARM64 (RTX Spark). Marked CLOSED. [#22805](https://github.com/unslothai/unsloth/issues/22805) · [#20702](https://github.com/unslothai/unsloth/issues/20702)
4. **Defender flags 0.1.941 Windows installer as `Trojan:Win32/WacatacH!ml`** — SAC refuses the installer; 0.1.940 is clean. Marked BLOCKED. [#25581](https://github.com/unslothai/unsloth/issues/25581)
5. **Gemma-4-26B silently stops mid-chat on 8–16 GB NVIDIA cards** (Linux + Windows) — server exits after a normal reply with no useful error. Fix PR open: [#26150](https://github.com/unslothai/unsloth/pull/26150)
6. **Context budget failures near the auto-compaction threshold** despite sufficient remaining context (256K window, 75% threshold) — tool calls start erroring. [#25533](https://github.com/unslothai/unsloth/issues/25533)
7. **Reopening saved Side Chats crashes** in 0.1.942-beta: `e.createdAt?.getTime is not a function` on pre-upgrade chats. [#25927](https://github.com/unslothai/unsloth/issues/25927)
8. **Model Hub → On Device crash when a cached model has null tags** (0.1.942-beta). [#26095](https://github.com/unslothai/unsloth/issues/26095)
9. **Compacted long chats partially unsearchable** — only the first ~256 embedded passages were searchable until later requests arrived. Fix PR open: [#26165](https://github.com/unslothai/unsloth/pull/26165)
10. **Prompt-quoted text can terminate its own `<chunk>`/`<recalled_conversation>`/`<remembered_facts>` block** — content after an embedded closing tag leaks out of the quote. Fix PR open: [#26158](https://github.com/unslothai/unsloth/pull/26158)
11. **OpenMP thread leak per tool call** (Windows, `libiomp5md.dll`, ~11 threads/call, memory growth). [#25444](https://github.com/unslothai/unsloth/issues/25444)
12. **Backend hangs at startup when a mapped network drive is unreachable** (`psutil.disk_partitions(all=True)`) — 300 s timeout then failure. [#24975](https://github.com/unslothai/unsloth/issues/24975)
13. **llama.cpp update download has no HTTP Range resume** — any interruption restarts the full 314 MiB bundle. [#25759](https://github.com/unslothai/unsloth/issues/25759)
14. **UnicodeDecodeError on project folder change** due to `.DS_Store` in `~/.unsloth/studio`. [#25461](https://github.com/unslothai/unsloth/issues/25461)
15. **Power outage during Python tool execution corrupts chats and hangs Desktop** (Ubuntu 26.04). [#25006](https://github.com/unslothai/unsloth/issues/25006)

---

## 6. What This Means for Application Developers

- **Agent loops need trailing-tool-call guards.** Issue #25766 is the kind of bug that silently doubles token spend and confuses downstream state machines. If you're orchestrating agents on Unsloth Studio, add an idempotency key or a "final reply emitted" flag on your side until the fix lands.
- **Pin Studio versions in production.** The 0.1.940 → 0.1.941 jump introduced a hard throughput regression (#25647) and a Defender/SAC block (#25581). Treat 0.1.940 as the last known-clean Windows baseline, and validate 0.1.942 in a staging environment before rolling out.
- **Windows is a first-class deployment risk right now.** Smart App Control, Defender heuristics, and OpenMP thread leaks all hit Windows specifically. If you ship a desktop agent, budget for signing infrastructure and provide a Linux/macOS fallback path.
- **Compaction and context accounting are still maturing.** Issues #25533 and #26165 mean long-running chat sessions near the auto-compaction threshold can misbehave. For RAG or long-horizon agents, set your compaction threshold conservatively (well under the configured value) and avoid relying on recalled-conversation search for correctness.
- **Finetuning throughput is improving materially.** The background data-prep PR (#25949) and GRPO/DPO image dedup (#25944) directly reduce wall-clock time for multimodal training runs — worth rebasing internal forks once merged.
- **`offload_layers` is now viable across parallelism strategies** (#26135), which unblocks serving large frozen-decoder models on constrained multi-GPU topologies (FSDP2, TP, EP, PP) without hand-rolling host-RAM streaming.
- **Watch the Vulkan `q4_0` KV regression** (#25596) if you're on Windows + Vulkan. Consider `q8_0` KV or upstream llama.cpp for now.

---

*Generated from github.com/unslothai/unsloth activity on 2026-12-25. PR comment counts were unavailable in the source data and are omitted.*

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*