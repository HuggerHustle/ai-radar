# AI Infrastructure Digest 2026-12-22

> Generated: 2026-12-22 02:38 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Digest
**Date: 2026-12-22 | Projects: vLLM, SGLang, llama.cpp, Ollama, LiteLLM, Unsloth**

---

## 1. Ecosystem Overview

Today's activity shows a maturing ecosystem where **correctness and stability work is outpacing new feature velocity** — vLLM, SGLang, llama.cpp, and Ollama all reported zero releases in the last 24h, yet each logged high-severity regressions (silent KV corruption, worker hangs, hard launch failures, CUDA crashes). The **AMD/ROCm and non-NVIDIA accelerator story is the loudest signal**: vLLM, SGLang, and Unsloth all shipped MI300X/MI355X, gfx942/gfx950, RDNA, and Adreno work simultaneously, suggesting the ecosystem is genuinely diversifying beyond CUDA rather than paying lip service. Meanwhile, **agentic and multimodal workloads are reshaping optimization priorities** — exact visual-token accounting, spec-decode behavior inside JSON tool calls, and agent-safe compaction are now first-class concerns. The gateway and training layers (LiteLLM, Unsloth) are increasingly defined by *security boundaries* (MCP toolset scoping, sandbox isolation, cache-key collisions) rather than raw throughput. Net read: the serving-engine layer is in a hardening phase, the local-runtime layer is grinding through backend bring-up, and the upper layers are converging on agent-safety guarantees.

---

## 2. Activity Comparison

| Project | Layer | Releases (24h) | Issues/PRs (notable) | Headline Severity | CI/Infra Status |
|---|---|---|---|---|---|
| **vLLM** | Serving engine | None | 9 ranked issues; ~10 PRs cited; heavy PR flow | HIGH: TP-worker hang on DeepSeek-V4-Pro + MTP | Active, no queue concern |
| **SGLang** | Serving engine | None | 10 ranked issues; large AMD/NPU PR wave | HIGH: staging allocator deadlock | **CI bottleneck: ~12h H100 queue**, flaky tracker 539 comments |
| **llama.cpp** | Local runtime | 3 breaking builds (b13584/86/88) | 15 ranked issues + many in-review fixes | HIGH: CUDA sm_61 RMSNorm launch failure | Active; multi-backend CI |
| **Ollama** | Local runtime | None | 7 ranked issues; desktop attachment bug cluster | HIGH: Windows CUDA load crash (0.40.21→0.40.25 regression) | CI restructure PR drops slowest job 17m→2m |
| **LiteLLM** | Gateway | None | 63 issues updated, ~500 PRs; 9 ranked | HIGH: budget enforcement bypass (v1.82.3) | Highly active |
| **Unsloth** | Training/fine-tuning | **v0.1.940-beta** | 10 ranked; high-volume PR day | HIGH: AMD QLoRA hard crash (gfx1200) | Heavy Studio UX/PR day |

**Observations:**
- **LiteLLM is the highest-volume project by far** (~500 PRs updated), consistent with an active Rust migration of `/v1/messages` across many providers.
- **SGLang has the worst developer-experience signal** — a ~12-hour CI wait per H100 PR job is a real contributor friction point that will slow the AMD/NPU wave if unaddressed.
- **Unsloth is the only project to ship a release**, and it is a substantive one (agent-safe compaction + Claude Desktop/CLI attach).
- **llama.cpp's three breaking changes in one day** (config path, chat parser API, weight naming) is the most disruptive set for downstream integrators.

---

## 3. Model Support Race

New model/architecture support shipped or landing today, by project:

| Model / Arch | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---|---|---|---|---|---|---|
| **DeepSeek-V4 / V4.1 / V4-Pro** | ✅ Per-layer attention; MTP fixes | ✅ Hyper-conn stats on SM80; MM preprocess cache | — | — | ✅ Rust `/v1/messages` adapter | — |
| **GLM-5.3-Flash / GLM-5-Next** | ✅ MI300X fused-MoE configs | ✅ KPool fusion SM120; MXFP4 MI355X | — | — | — | — |
| **Qwen3.8-Flash-Next / 2.4T-A95B** | ✅ AMD trackers active | ✅ Unified memory QSA+MTP | ⚠️ qwen4exp bugs open | ⚠️ MLX prefix-cache leak | — | — |
| **Qwen3-ASR** | — | — | ✅ Language handling in `/v1/audio/transcriptions` | — | — | — |
| **Kimi K3** | ✅ FlashInfer warp split-K GEMM | — | — | — | — | — |
| **GLM-4 / GLM-4V / GLM-OCR** | — | ✅ Exact visual-token counts | ✅ HF conversion fix (in review) | — | — | — |
| **Muse Glimmer 1.5 30B** | — | — | — | — | — | ✅ ngram-mod + DFlash2 chaining |
| **Falcon (multi_query)** | — | — | ✅ Conversion fix (in review) | — | — | — |
| **Strands Decider v2 (Gemma 4)** | — | — | — | ⚠️ Requested for MLX | — | — |
| **GPT-6.2 Cyber (Bedrock)** | — | — | — | — | ✅ Added | — |
| **VDN-H3 / OpenVDN** | — | ✅ ROCm eager mode | — | — | — | — |
| **PaddleOCR-VL-1.8** | ✅ Vision RoPE reuse | — | — | — | — | — |
| **ERNIE 5.5 / hybrid MLA** | ✅ Per-layer attn (prereq) | — | — | — | — | — |

**Who's ahead:**
- **vLLM and SGLang are neck-and-neck on frontier serving models** (DeepSeek-V4 family, GLM-5.x, Qwen3.8). vLLM leads on breadth of hybrid-attention infrastructure (per-layer attention selection unblocks MLA fusion); SGLang leads on exact multimodal token accounting in its Rust router.
- **llama.cpp owns the long tail** — quirky conversions (Falcon `multi_query`, GLM-4 HF format) that serving engines don't touch.
- **LiteLLM is winning the provider-coverage race** via a provider-by-provider Rust `/v1/messages` port; the Rust migration is a genuine architectural differentiator.
- **Unsloth differentiates on speculative-decoding chaining** (`ngram-mod,draft-dflash`) rather than base-model breadth.

---

## 4. Performance Frontier

Where optimization effort concentrated today, by category:

| Optimization Area | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **KV cache / P/D disagg** | ✅ NIXL bidirectional; DiffKV prefill tiling (3.0× @200K ctx) | ✅ HiCache; unified decode | ⚠️ KV-shift CPY (in review) | ⚠️ MLX prefix-cache leak | — |
| **MoE / fused kernels** | ✅ Fused-MoE MI300X (GLM-5.3, DeepSeek-OCR) | ✅ MegaMoE persistent top-k; KPool query fusion SM120 | ✅ OpenCL MoE dp4a (Adreno) | — | — |
| **Quantization** | ✅ block-FP8 configs | ✅ AMD FP8 value-only amax; deterministic FP8 | ✅ Q4_0/Q8_0 view handling | — | ✅ FLUX.3 FP8 co-residency |
| **Distributed serving** | ✅ ROCm PP transport (MoRI-IO); SM90 sparse decode | ✅ DCP4/MTP; hyper-connection overlap | — | — | — |
| **Speculative decoding** | ⚠️ Budget corruption fix; MTP draft fix | ⚠️ DFLASH non-reproducibility | ⚠️ ngram-mod acceptance collapse in tool calls | — | ✅ ngram-mod + DFlash2 |
| **Attention kernels** | ✅ ViT CUDA graphs (LLaVA/Molmo2) | ✅ DeepSeek-V4 sparse attn | ✅ OpenCL FA disk cache | ⚠️ FA reachable despite disable | — |
| **Tokenizer / CPU hot path** | — | ✅ Mamba2 SSD prefill | ✅ Attention mask fill | ✅ BPE rewrite (ID-pair merges) | ⚠️ 60–90s long-chat re-tokenization |

**Concentration thesis:**
1. **MoE and quantization dominate** — every engine with a GPU story is chasing fused-MoE configs and FP8 paths, especially on AMD. GLM-5.3-Flash and DeepSeek-OCR are the current optimization targets of choice.
2. **KV cache is now a correctness problem, not just a perf problem** — vLLM's NIXL TP-mismatch bug (#65094) silently corrupts KV, and Ollama's MLX prefix-cache leak grows unbounded. This is maturation pressure.
3. **The CPU/tokenizer hot path is back in scope** — Ollama's BPE rewrite and Unsloth's long-chat re-tokenization findings show that at high RPS or long contexts, encode cost rivals decode cost.
4. **Speculative decoding is the least-trustworthy optimization** — three separate projects reported spec-decode bugs today (vLLM budget corruption, SGLang non-reproducibility, llama.cpp tool-call acceptance collapse, Unsloth Windows regression). Treat spec-decode as a tuning knob, not a default.

---

## 5. Layer Positioning

The six projects occupy distinct and only partially overlapping layers:

| Layer | Project(s) | Primary Concern | Key 2026-12-22 Signal |
|---|---|---|---|
| **High-throughput serving engine** | vLLM, SGLang | Datacenter GPU utilization, P/D disagg, multi-model fleets | AMD/ROCm at parity-or-better on attention; NIXL correctness is the risk |
| **Local / edge runtime** | llama.cpp, Ollama | Single-user latency, broad hardware, turn-key UX | Backend bring-up (OpenCL/Adreno, Vulkan, Metal, NPU) is the work |
| **LLM gateway / control plane** | LiteLLM | Auth, budgets, routing, MCP, provider normalization | Security boundaries (toolset scoping, sandbox isolation) are the top risk |
| **Training / fine-tuning / Studio** | Unsloth | Post-training, LoRA/QLoRA, agent UX | Agent-safe compaction; non-NVIDIA training is not yet first-class |

**Implications for stack design:**
- **vLLM vs SGLang is a deployment-shape decision**, not a quality decision: vLLM leads on hybrid-attention and ROCm PP; SGLang leads on multimodal routing precision and its Rust processor. Both are in hardening mode.
- **llama.cpp and Ollama are converging** — Ollama vendors llama.cpp and now ships CI/tokenizer improvements that rival llama.cpp's own. Ollama's differentiator is the desktop app and model library; llama.cpp's is raw hardware breadth.
- **LiteLLM is the only project in the set whose failures are security-relevant** (permission escalation, sandbox scoping, cache-key collisions). It should be treated as a trust boundary in your architecture, not just a router.
- **Unsloth is the only project bridging training and serving** — the Claude Desktop/CLI attach feature is a small but strategically interesting move toward local-agent development loops.

---

## 6. Trend Signals

Five signals worth acting on:

### 6.1. **Non-NVIDIA is real, but it is eval-only for production**
Every serving engine and one training framework shipped AMD/Intel/NPU work today. But: ROCm QLoRA on RDNA4 is a *hard crash with no fallback*, Vulkan on Arc produces non-finite logits, and MI300X still falls back to generic Triton MoE. **Action:** budget non-NVIDIA as eval capacity in 2027 Q1; keep production on CUDA until the correctness backlog clears.

### 6.2. **Silent correctness bugs are the new frontier**
Three of today's top-severity items are *silent* — vLLM NIXL TP-mismatch (#65094), SGLang `row_parallel_weight_loader` row drop (#57699), LiteLLM budget bypass (#26672). None throw errors; all produce wrong output or wrong spend. **Action:** if you run P/D disaggregation, asymmetric TP, or LiteLLM budgets, deploy output-hash validators and spend anomalies alerts *today*, not after the fix lands.

### 6.3. **Speculative decoding is over-trusted in agent workloads**
llama.cpp's finding that ngram-mod acceptance drops **79% → 10.9%** inside JSON-escaped tool calls is the single most under-appreciated data point in today's digests. Benchmarks on plain text will not predict agent performance. **Action:** re-benchmark spec-decode against your real tool-call distribution; consider disabling it for coding agents.

### 6.4. **MCP and tool-calling are becoming the gateway's core responsibility**
LiteLLM's MCP toolset permission escalation (#48167), tool listing latency regression (#50065), and dropped `tool_result.is_error` (#44979) all point the same direction: **the gateway is now the enforcement point for agent tool permissions.** As MCP adoption grows, expect gateway correctness to become an audit/compliance concern, not just an ops concern.

### 6.5. **Agent-safe context management is the new feature battleground**
Unsloth's v0.1.940-beta (resumable compaction across tool calls, file edits, reasoning traces) and llama.cpp's `common_chat_dialect` reasoning-effort caps are early moves in what will become a standard layer. **Action:** if you're building long-running agents, track compaction semantics as a first-class evaluation criterion — the projects that get this right will win agent workloads.

### What application/agent developers should watch
- **Pin builds aggressively.** Regressions across vLLM (0.40.x), Ollama (0.40.25), and llama.cpp (b12991+) are version- and flag-specific.
- **Treat the gateway as a security boundary.** Audit MCP toolset scoping and sandbox isolation before scaling agent fleets.
- **Expect provider quirks to be normalized but not eliminated.** LiteLLM's Rust `/v1/messages` migration improves consistency but will still surface provider-specific tool-calling and streaming edge cases — test your integration per provider.
- **Plan for multimodal cost changes.** Exact visual-token accounting (SGLang router) and ViT CUDA graphs (vLLM) will shift per-request costs downward; re-run capacity models once these land.

---

*Report compiled from 2026-12-22 digests for vLLM, SGLang, llama.cpp, Ollama, LiteLLM, and Unsloth. Severity rankings reflect each digest's own assessment; cross-project severity comparisons are approximate.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-22

## 1. Today's Highlights

No releases landed in the last 24h, but activity remains heavily focused on **ROCm/MI300X–MI355X performance tuning** (three new fused-MoE config PRs for GLM-5.3-Flash and DeepSeek-OCR) and **KV connector correctness** (NIXL bidirectional-transfer and P/D scale-mismatch fixes). The multimodal ViT CUDA-graph tracker (#38175) continues to draw the most discussion, with LLaVA-NeXT and Molmo2 encoder-graph PRs updated today. On the stability side, a TP-worker hang under DeepSeek-V4-Pro with MTP speculative decoding (#41530) remains open and is the highest-severity unresolved issue.

## 2. Releases & Breaking Changes

None in the last 24h. No new versions, API changes, or migration notes to report.

## 3. New Model & Hardware Support

- **Transformers backend: per-layer attention selection** — PR #76588 lets the Transformers backend pick the attention class per layer instead of once per model, unblocking MLA fusion on hybrid models (ERNIE 5.5, DeepSeek-V4 family, GLM-5-Next). Part of RFC #72770. [PR #76588](https://github.com/vllm-project/vllm/pull/76588)
- **ViT encoder CUDA graphs (tracker #38175)** — Two encoder-graph PRs updated today: LLaVA-NeXT (fixed-tile CLIP/SigLIP towers + AnyRes) and Molmo2 (full image span incl. special tokens, padded pooling rows). [PR #74543](https://github.com/vllm-project/vllm/pull/74543) · [PR #72510](https://github.com/vllm-project/vllm/pull/72510) · [Issue #38175](https://github.com/vllm-project/vllm/issues/38175)
- **ROCm pipeline-parallel transport (MoRI-IO)** — New `VLLM_PP_TRANSPORT=mori_io` backend for PP on ROCm, targeting MI355X where RCCL handling is a bottleneck. [PR #68582](https://github.com/vllm-project/vllm/pull/68582)
- **Kimi K3 decode** — Switches to FlashInfer's upstream warp split-K BF16 GEMM, dropping a stale in-tree copy that predated three synchronization fixes. [PR #76602](https://github.com/vllm-project/vllm/pull/76602)
- **Humming weights in `vllm preload`** — Enables the weight cache to serve Humming-processed weights (currently rejected with `UnsupportedQuantForIPCError`), a prerequisite for Humming becoming the default over Marlin. [PR #76628](https://github.com/vllm-project/vllm/pull/76628)

## 4. Performance & Optimization

- **GLM-5.3-Flash on MI300X (gfx942), block-FP8** — Two new fused-MoE configs for E=288 routed experts: TP8 (N=256) and TP4 (N=512). Currently falls back to the generic Triton FP8 MoE path under ROCm defaults, leaving performance on the table. [PR #76616 (TP8)](https://github.com/vllm-project/vllm/pull/76616) · [PR #76615 (TP4)](https://github.com/vllm-project/vllm/pull/76615)
- **DeepSeek-OCR / Unlimited-OCR (bf16) on MI300X** — fused-MoE config for E=64, N=896 at TP1, replacing the unquantized Triton fallback. [PR #76614](https://github.com/vllm-project/vllm/pull/76614)
- **SM90 sparse decode for 8/16/32 query heads** — Native sparse decode (vs. padding to 64) for DeepSeek-V4.1-Flash at TP4/TP8; PR closed today. [PR #71811](https://github.com/vllm-project/vllm/pull/71811)
- **DiffKV prefill tiling on SM80** — `BLOCK_M=128` + KV tile 64 reported at **3.0× on 200K-context chunks** for `TRITON_ATTN_DIFFKV` (GQA 16 q-heads/KV-head). [Issue #61095](https://github.com/vllm-project/vllm/issues/61095)
- **PaddleOCR-VL-1.8 vision RoPE** — Reuses RoPE tables across all 27 encoder layers and rotates Q/K in place. [PR #74447](https://github.com/vllm-project/vllm/pull/74447)
- **AMD trackers still active**: Qwen3.8-Flash-Next (MI355X, MXFP4 MoE + GatedDeltaNet + sparse attention), Qwen3.8-2.4T-A95B, Muse Spark (gfx942 PTPC-FP8), Amazon-FMR Ergo. [Issue #59575](https://github.com/vllm-project/vllm/issues/59575) · [Issue #57149](https://github.com/vllm-project/vllm/issues/57149) · [Issue #64018](https://github.com/vllm-project/vllm/issues/64018) · [Issue #73716](https://github.com/vllm-project/vllm/issues/73716)

## 5. Stability & Regressions

Ranked by severity:

1. **[HIGH — open, no fix PR] TP worker hang → `EngineDeadError`** on DeepSeek-V4-Pro, TP=8, with MTP speculative decoding; RPC to `sample_tokens` times out. 26 comments, no linked fix. [Issue #41530](https://github.com/vllm-project/vllm/issues/41530)
2. **[HIGH — fix PR open] NIXL P/D KV written to wrong tokens** when P and D run different TP sizes (e.g. MiMo-V2-Flash at TP8/TP4) — silent corruption, not an error. [PR #65094](https://github.com/vllm-project/vllm/pull/65094)
3. **[HIGH — fix PR open] NIXL `bidirectional_kv_xfer=false` stall** — forwarding decode KV metadata makes the scheduler wait on a read the connector never registers; requests hang in `WAITING_FOR_REMOTE_KVS` until client timeout. [PR #76630](https://github.com/vllm-project/vllm/pull/76630)
4. **[MEDIUM — fix PR open] Spec-decode budget corruption with NaN confidences** — verifier budgeted 1 draft but admitted 5 on DeepSeek-V4.1-Flash + DSpark; NaN float bits ranked above the GPU search range. [PR #69440](https://github.com/vllm-project/vllm/pull/69440)
5. **[MEDIUM — fix PR open] Mistral 5 MTP draft** feeds the shortcut MoE the post-attention residual instead of the block input. [PR #75718](https://github.com/vllm-project/vllm/pull/75718)
6. **[MEDIUM — fix PR open] `--shutdown-timeout` ineffective with `--api-server-count > 1`** — API servers stopped before engines, so in-flight requests fail with HTTP 500 / `EngineDeadError` instead of draining. [PR #61562](https://github.com/vllm-project/vllm/pull/61562)
7. **[MEDIUM — open] Extensible KV cache memory overhead** — ~2.7 GiB held free on an 8 GB RTX 4070, preventing a 4B NVFP4 model from starting at 4096 context. [Issue #68184](https://github.com/vllm-project/vllm/issues/68184)
8. **[LOW — open] Prometheus scheduler gauge ordering** — with multiple API servers, a late busy snapshot can overwrite an idle one (`mostrecent` compares frontend write times). Fix PR open. [PR #76629](https://github.com/vllm-project/vllm/pull/76629)
9. **[LOW — open] DeepGEMM auto-disable bypassed** when `VLLM_USE_DEEP_GEMM` / `VLLM_MOE_USE_DEEP_GEMM` is exported, since `envs.is_set()` only checks presence. Fix PR open. [PR #73892](https://github.com/vllm-project/vllm/pull/73892)

## 6. What This Means for Application Developers

- **If you run P/D disaggregation over NIXL**: upgrade past #65094 and #76630 before scaling TP asymmetrically between prefill and decode pools. The TP-mismatch bug corrupts KV silently — no error, wrong output — so it is the single most dangerous item in today's list for production fleets.
- **If you serve DeepSeek-V4-Pro with MTP speculative decoding at TP=8**: be aware of the unresolved worker hang (#41530). Have retry/restart logic at the router layer and monitor for `EngineDeadError` on `sample_tokens`.
- **Multimodal workloads are getting cheaper**: ViT CUDA graphs (#38175) are landing per-architecture (LLaVA-NeXT, Molmo2, Qwen3-VL family). Expect measurable per-request latency drops for image-heavy traffic once these merge; no action needed on your side.
- **ROCm/MI300X operators**: the new fused-MoE configs for GLM-5.3-Flash and DeepSeek-OCR are pure drop-in throughput wins — worth tracking if you're on gfx942 and currently hitting the generic Triton MoE path.
- **Hybrid attention models (DeepSeek-V4, ERNIE 5.5, GLM-5-Next) on the Transformers backend**: per-layer attention selection (#76588) is the prerequisite for serving these without disabling MLA globally — relevant if you're evaluating `--model-impl transformers` as a fallback path.
- **RL post-training users**: the RL fault-tolerance RFC (#69590) and AuxOutput connector roadmap (#45221) are advancing; the proposed 4-step lifecycle (detect → safe retry → quarantine → recover) is worth reading if you operate training-inference loops behind Kubernetes or Ray. [Issue #69590](https://github.com/vllm-project/vllm/issues/69590) · [Issue #45221](https://github.com/vllm-project/vllm/issues/45221)

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-22

## 1. Today's Highlights

No releases landed in the last 24h; activity is dominated by a large wave of AMD/ROCm and NPU enablement work plus several weight-loading and scheduler correctness bugs with real serving impact. The CI queue on `1-gpu-h100` runners is now waiting ~12 hours per PR job, and the flaky-test tracker #42752 has ballooned to 539 comments — CI capacity is currently the project's biggest bottleneck. On the feature side, SGLang Diffusion's Physical AI/Robotics roadmap (#53203) is drawing active discussion, and `sgl-router` is gaining exact multimodal token accounting.

## 2. Releases & Breaking Changes

None in the last 24h. Note that several open PRs change behavior that operators should track:

- [#59989](https://github.com/sgl-project/sglang/pull/59989) — XPU FP8: quantize online FP8 linear weights at load time instead of post-load, changing peak memory behavior for unquantized checkpoints at startup.
- [#55965](https://github.com/sgl-project/sglang/pull/55965) — routes `apply_fp8_linear` through a deterministic Triton schedule when `enable_deterministic_inference=True`, closing a batch-invariance hole on SM89+.

## 3. New Model & Hardware Support

- **GLM-5.3 MXFP4 on MI355X (gfx950)** — first bring-up (block-FP8 attention + indexer), TP4/DCP4 with `--dcp-replicate-q-proj` and MTP 3 behind a PD 1P1D router: [#60283](https://github.com/sgl-project/sglang/pull/60283)
- **VDN-H3 (`hybrid_window_attn_h3`) on ROCm** — OpenVDN's model can now serve on AMD GPUs in eager mode: [#55356](https://github.com/sgl-project/sglang/pull/55356)
- **Qwen3.8-Flash-Next unified memory** for compressed QSA + MTP (`--enable-unified-memory`), with compressed QSA keys placed in `FullLayerParts` composite pages: [#54731](https://github.com/sgl-project/sglang/pull/54731)
- **Exact visual-token computation** for GLM-5.3/GLM-4V/GLM-OCR and DeepSeek-V4.1 in the Rust `sglang-processor`: [#60379](https://github.com/sgl-project/sglang/pull/60379)
- **Multimodal-aware routing** — `sgl-router` now computes visual token counts for bucket selection instead of heuristics: [#58914](https://github.com/sgl-project/sglang/pull/58914)
- **NPU**: Ascend A5 TP8/attention-DP8 Engram column lookups via direct all-to-all: [#60371](https://github.com/sgl-project/sglang/pull/60371); fast-prep path for the Ascend MegaMoE ascendc kernel on arch22/arch35: [#58266](https://github.com/sgl-project/sglang/pull/58266)

## 4. Performance & Optimization

- **KPool query fusion on SM120 (GLM-5.3-Flash)** — fused Hadamard + FP8 gate quantization cuts hot query prep from 4.99 µs → 2.05 µs at 128 token rows: [#52046](https://github.com/sgl-project/sglang/pull/52046)
- **DeepSeek-V4 hyper-connection stats moved to a side stream on SM80**, overlapping the preceding all-reduce (previously SM90/Blackwell only): [#54162](https://github.com/sgl-project/sglang/pull/54162)
- **MegaMoE decode (NVIDIA)** — persistent top-k reduce removes full-workspace-capacity launch overhead per decode step: [#39832](https://github.com/sgl-project/sglang/pull/39832)
- **HiCache / unified decode** — reduced host work for single-token decode within existing pages: [#60340](https://github.com/sgl-project/sglang/pull/60340); retryable host resource cleanup: [#53415](https://github.com/sgl-project/sglang/pull/53415)
- **Mamba2 SSD prefill** — `einops.rearrange` replaced with `flatten`/`unflatten` to skip pattern parsing: [#56382](https://github.com/sgl-project/sglang/pull/56382)
- **DeepSeek-V4.1 multimodal preprocess cache** — resent 1708×961 screenshots served from cache (4.7 MiB uint8 per image, shared across ranks): [#58559](https://github.com/sgl-project/sglang/pull/58559)
- **AMD FP8 quantization** — value-only amax reduction: [#57262](https://github.com/sgl-project/sglang/pull/57262)

## 5. Stability & Regressions

Ranked by severity:

1. **Staging allocator deadlock/crash** — unsynchronized `STAGING_REQ` handler vs room teardown raises `AttributeError` on `decode_thread` and deadlocks the `StagingAllocator` ring on main (`1ba8d290`): [#60084](https://github.com/sgl-project/sglang/issues/60084). No fix PR noted yet.
2. **KV cache salt ignored on LMCache external path** — token-only storage keys break tenant isolation despite documented `cache_salt` contract: [#37160](https://github.com/sgl-project/sglang/issues/37160) (closed inactive — treat as unresolved).
3. **Greedy decoding non-reproducible across restarts** with FlashInfer autotune + DFLASH speculative decoding: [#39597](https://github.com/sgl-project/sglang/issues/39597).
4. **`get_cutlass_w4a8_moe_mm_data` type confusion + OOB write** — no shape/dtype/stride validation, blind int32 casts and `3*num_experts` writes into caller buffers: [#60224](https://github.com/sgl-project/sglang/issues/60224).
5. **Silent weight-loading corruption** — `row_parallel_weight_loader` drops rows beyond `tp_size × shard_size`: [#57699](https://github.com/sgl-project/sglang/issues/57699); duplicate tensors across shards resolved silently, wrong copy wins: [#57444](https://github.com/sgl-project/sglang/issues/57444).
6. **Scheduler latch bug** — sibling refused with `NO_TOKEN` stays latched out after its leader publishes the shared prefix: [#59884](https://github.com/sgl-project/sglang/issues/59884).
7. **ROCm correctness** — Phi-3-mini-4k-instruct incoherent output with aiter attention backend on MI300X (triton OK): [#59561](https://github.com/sgl-project/sglang/issues/59561); deterministic-inference fails at startup on RDNA (99 KB LDS needed, 64 KB available): [#48968](https://github.com/sgl-project/sglang/issues/48968).
8. **CI**: H100 PR jobs wait ~12 hours, per-PR H100 work up a third in a week: [#59004](https://github.com/sgl-project/sglang/issues/59004). Flaky tracker at 1 broken / 19 flaky: [#17050](https://github.com/sgl-project/sglang/issues/17050), [#42752](https://github.com/sgl-project/sglang/issues/42752).
9. **Router**: `/v1/messages` rejects Anthropic `tool_addition` blocks with HTTP 400: [#60215](https://github.com/sgl-project/sglang/issues/60215).
10. **Long-prompt starvation** — `shortest-prefill-first` starves long uncached prompts; aging off by default: [#59442](https://github.com/sgl-project/sglang/issues/59442). Scheduler admission fixes in flight: [#54208](https://github.com/sgl-project/sglang/pull/54208), [#54197](https://github.com/sgl-project/sglang/pull/54197), plus Gemma 3 image chunking fix [#54202](https://github.com/sgl-project/sglang/pull/54202).

## 6. What This Means for Application Developers

- **If you serve long-context agentic workloads**, avoid `--schedule-policy shortest-prefill-first` until aging lands (#59442); PD-disaggregation designs are also moving toward deferred decode KV allocation (#58699).
- **If you rely on LMCache with per-tenant `cache_salt`**, audit your isolation now (#37160) — cache keys may be shared across tenants.
- **If you quantize at load time** (npu/xpu fp8), the upcoming load-time quantization changes (#59989) will lower peak memory but change first-start timing.
- **Multimodal routing** is getting accurate: exact visual-token counts in `sgl-router` (#58914, #60379) mean bucket selection and load balancing will better reflect true prefill cost for image-heavy requests.
- **Reproducibility-sensitive apps** (evals, caching by output hash) should disable FlashInfer autotune or pin seeds until #39597 is resolved, and keep an eye on #55965 for deterministic FP8 paths.
- **CI latency is a contributor concern, not a runtime one** — if you're submitting PRs, expect long queue times (#59004) and check the flaky tracker before re-running failed jobs.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-22

## Today's Highlights

A heavy OpenCL/Adreno day: the project landed disk-cached flash-attention programs, view_src correctness fixes in Q4_0/Q8_0 readbacks, and host-side groundwork for MoE dp4a bin kernels, alongside a WebGPU multi-adapter change and a config-directory migration. On the stability side, the long-running Pascal (sm_61) fused RMSNorm→q8_1 launch-failure regression now has multiple reports and a dedicated PR, and several Vulkan/Metal flash-attention performance regressions remain open with concrete benchmarks. Chat parsing was refactored into an OOP `common_chat_dialect` with reasoning-effort caps, which is the most developer-visible API change of the day.

## Releases & Breaking Changes

- **b13588 — config path migration**: user config moves from `~/.config/llama.cpp` to `~/.config/llama`, and llama's own files move to `~/.llama`. `config.ini` is migrated automatically on first tool start. Packagers and deployment scripts that hardcode the old paths must update. [PR #35229](https://github.com/ggml-org/llama.cpp/pull/35229)
- **b13586 — chat parser refactor**: chat parsers consolidated into a `common_chat_dialect` OOP base class; dialects can now declare supported reasoning-effort levels. Downstream code that inspected parser structs directly may need adjustment. [PR #35332](https://github.com/ggml-org/llama.cpp/pull/35332)
- **b13584 — weight naming change**: per-split host weight copies are now named `<backend>#<weight>#s<split>` (previously `s<split>#<backend>#<weight>`). Eval callbacks parsing names between the first two `#` (e.g. `llama-imatrix --cpu`) were reading the backend name; tooling that parses these names must be updated. [PR #34482](https://github.com/ggml-org/llama.cpp/pull/34482)

## New Model & Hardware Support

- **WebGPU multi-adapter**: all compatible adapters are now exposed as separate devices, improving multi-GPU selection on WebGPU. [PR #34298](https://github.com/ggml-org/llama.cpp/pull/34298)
- **OpenCL MoE dp4a bin kernels (host side)**: host-side changes for q4_1/q5_0/q5_1/q5_k MoE GEMM bin kernels targeting Adreno X2; kernels ship in upcoming QPM releases. [PR #33640](https://github.com/ggml-org/llama.cpp/pull/33640)
- **Qwen3-ASR language handling**: `/v1/audio/transcriptions` now uses the request language for Qwen3-ASR and always continues the language prefix. [PR #34309](https://github.com/ggml-org/llama.cpp/pull/34309)
- **Falcon multi_query conversion fix (in review)**: `multi_query: true` + `new_decoder_architecture: false` now uses a single KV head, unblocking official `tiiuae/falcon-7b` / `falcon-7b-instruct` conversion. [PR #35478](https://github.com/ggml-org/llama.cpp/pull/35478)
- **GLM-4 HF conversion fix (in review)**: reads `rms_norm_eps` / `max_position_embeddings` fallbacks for HF-format `GlmForCausalLM` checkpoints. [PR #33780](https://github.com/ggml-org/llama.cpp/pull/33780)

## Performance & Optimization

- **OpenCL flash-attention disk cache** (b13591): FA programs are cached on disk, and work-group rejections are remembered so kernels that compile but fail the work-group check are no longer rebuilt on every launch. [PR #31484](https://github.com/ggml-org/llama.cpp/pull/31484)
- **OpenCL contiguous f32 leaky ReLU** (b13590): adds a fused path for contiguous f32 tensors. [PR #34465](https://github.com/ggml-org/llama.cpp/pull/34465)
- **OpenCL Q4_0/Q8_0 view handling** (b13594): `get_tensor` now follows `view_src` and accumulates `view_offs`, fixing silent corruption on view readbacks. [PR #35439](https://github.com/ggml-org/llama.cpp/pull/35439)
- **OpenCL QK-norm + RoPE fusion (in review)**: fuses Q/K RMSNorm + RoPE, K/V scaling and V materialization; also fixes CAST self-reference counting in the fusion checker. [PR #28446](https://github.com/ggml-org/llama.cpp/pull/28446)
- **Adreno narrow q4_0 trans-weight GEMM (in review)**: relaxes the `ne0/ne1 >= 512` gate so narrow q4_0 weights stop falling back to the slow `kernel_mul_mm_q4_0_f32_l4_lm` path (~5–11 GFLOPS on Adreno 740). [PR #30646](https://github.com/ggml-org/llama.cpp/pull/30646)
- **Attention mask fill optimization (in review)**: converts zero/negative-infinity once per mask in `llm_graph_input_attn_no_cache` instead of per visible token pair. [PR #35270](https://github.com/ggml-org/llama.cpp/pull/35270)
- **OpenCL KV-shift CPY + FWHT row math (in review)**: adds F32→q8_0/q4_0 CPY for quantized-K-cache shift and 32-bit row index math in `kernel_fwht` (up to 4x faster shift). [PR #35030](https://github.com/ggml-org/llama.cpp/pull/35030)
- **Open items with numbers**: Vulkan qwen4exp hyper-connection/delta-net fusion claims +16% decode on RDNA3 ([#34187](https://github.com/ggml-org/llama.cpp/issues/34187)); Metal FA vec decode at head size 256 is ~2.3x slower on M4 at long context since #29075 ([#33546](https://github.com/ggml-org/llama.cpp/issues/33546)); Vulkan scalar FA at head size 256 spills registers on Vega iGPU, ~30x slower above 1k KV ([#34519](https://github.com/ggml-org/llama.cpp/issues/34519)); CUDA ADD/GELU slower on B200 since the PDL commit ([#30004](https://github.com/ggml-org/llama.cpp/issues/30004)).

## Stability & Regressions

Ranked by severity:

1. **CUDA sm_61 fused RMSNorm→q8_1 launch failure (regression)** — "too many resources requested for launch" on Pascal; works in build 12991, broken in 13496. Affects a large installed base of GTX 10-series / P4 / P40-class hardware. No fix PR linked yet. [#35175](https://github.com/ggml-org/llama.cpp/issues/35175) (see also [#34949](https://github.com/ggml-org/llama.cpp/issues/34949), closed)
2. **Server SIGSEGV with multimodal embeddings + draftless speculation** — null draft-model deref when a non-causal model receives an embd batch with `ngram-mod`/`ngram-simple` spec. Fix PR open. [PR #35475](https://github.com/ggml-org/llama.cpp/pull/35475) / [#35366](https://github.com/ggml-org/llama.cpp/issues/35366)
3. **CUDA illegal memory access on ~20K-token prefill with Qwen4-35B-A3B when `-fa on`** — OK with `-fa off`; Windows, RTX 4080 SUPER. [#33871](https://github.com/ggml-org/llama.cpp/issues/33871)
4. **qwen4exp + `--spec-type draft-mtp` aborts with `GGML_ASSERT(buffer)` in `llm_graph_input_kpool::set_input`** on server start; reporter provides a fix that applies cleanly to master. [#30860](https://github.com/ggml-org/llama.cpp/issues/30860)
5. **DFlash2 draft + `--split-mode tensor` GGML_ASSERT crash** in `ggml-backend-meta.cpp`; layer split is fine. [#28777](https://github.com/ggml-org/llama.cpp/issues/28777)
6. **draft-mtp halves prompt processing on multi-GPU layer split** (single GPU unaffected). [#27428](https://github.com/ggml-org/llama.cpp/issues/27428)
7. **qwen4exp `-sm tensor` decode collapse to ~10 t/s** after #34164 (depthwise conv assigned to CPU); 2×RTX 3060, last good b13118. [#34598](https://github.com/ggml-org/llama.cpp/issues/34598)
8. **Vulkan random all-NaN logits on Radeon 680M**, disappears with integer dot product disabled. [#31509](https://github.com/ggml-org/llama.cpp/issues/31509)
9. **Vulkan coopmat1 FA on RDNA3/RDNA3.5**: output shifts by 1 fp16 ulp when a masked KV cell's V is negative (0 × negative V = −0). [#34760](https://github.com/ggml-org/llama.cpp/issues/34760)
10. **iGPU CPU-resident layers consume device memory via the Vulkan host buffer**. [#31538](https://github.com/ggml-org/llama.cpp/issues/31538)
11. **Qwen4 template can't disable thinking** — server injects `enable_thinking=true`, so `reasoning_effort="off"` returns HTTP 500. [#33743](https://github.com/ggml-org/llama.cpp/issues/33743)
12. **Muse-Glimmer thinking stays on with `-rea off`**; also emits broken `tool_calls` intermittently. [#35211](https://github.com/ggml-org/llama.cpp/issues/35211), [#35250](https://github.com/ggml-org/llama.cpp/issues/35250)
13. **Speculative decoding acceptance collapse in agent tool calls**: `--spec-type ngram-mod` drops from 79% to 10.9% acceptance inside JSON-escaped coding-agent tool calls. [#33299](https://github.com/ggml-org/llama.cpp/issues/33299)
14. **Vulkan benchmark slowdown between b12359 and b12774**. [#33251](https://github.com/ggml-org/llama.cpp/issues/33251)
15. **Slot cache retains stale tokens when generation stops inside an accepted draft** — fix PR open. [PR #32771](https://github.com/ggml-org/llama.cpp/pull/32771)

Also fixed in review: SYCL FA mask scan reads past the mask when one mask is shared across sequences (`mask->ne[3] == 1`, `Q->ne[3] > 1`) — [PR #35355](https://github.com/ggml-org/llama.cpp/pull/35355); Metal `kernel_mul_mv_t_t_4_impl` row-bounds guard for odd `ne01` — [PR #35480](https://github.com/ggml-org/llama.cpp/pull/35480); OpenCL argsort pointer casts rejected by Rusticl — [PR #35477](https://github.com/ggml-org/llama.cpp/pull/35477); Adreno 830 invalid work-group size in q6_K tiled GEMM — [PR #31485](https://github.com/ggml-org/llama.cpp/pull/31485); WebGPU CI exit-time crashes from an undestroyed device — [PR #35135](https://github.com/ggml-org/llama.cpp/pull/35135).

## What This Means for Application Developers

- **Audit your config paths now.** The `~/.config/llama.cpp` → `~/.config/llama` and `~/.llama` migration is automatic for llama tools but will silently break container images, CI scripts, and sidecar configs that reference the old locations.
- **Re-check any weight-name parsing.** If you hook eval callbacks or parse tensor names (imatrix tooling, custom quant pipelines), the `s<split>#<backend>#<weight>` → `<backend>#<weight>#s<split>` change will produce wrong backend attribution.
- **Reasoning-effort is now a first-class dialect capability.** The `common_chat_dialect` refactor lets gateways validate `reasoning_effort` against what a model's dialect actually supports — but note the open Qwen4 bug where the server injects `enable_thinking=true` regardless, causing HTTP 500 on `reasoning_effort="off"`. If you expose reasoning controls to end users, treat that path as unreliable until fixed.
- **Speculative decoding is not uniformly safe for agent workloads.** The ngram-mod acceptance collapse inside JSON-escaped tool calls means benchmarks on plain text will substantially overstate gains for coding agents. Validate spec settings against your actual tool-call traffic.
- **Pascal users should pin a known-good build.** The sm_61 fused RMSNorm regression is a hard launch failure, not a slowdown; if you serve on P4/P40/GTX 10-series, stay on builds ≤12991 until a fix lands.
- **OpenCL/Adreno is the most actively improving backend.** Disk-cached FA programs and the MoE dp4a host changes materially reduce first-token and repeated-launch overhead on mobile/embedded targets; if you deploy on Snapdragon, the upcoming QPM kernel releases are worth tracking.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-22

## 1. Today's Highlights

No releases landed in the last 24h, but activity is high on the regression and performance front: a Windows CUDA load crash (`0xc0000409` / "shared object initialization failed") reported against 0.40.25 as a regression from 0.40.21 is the most severe open item. In parallel, maintainer jmorganca is landing substantial tokenizer and CI speedups, and a long-standing community request to surface tokens/sec in the desktop app is gaining traction. Attachment-handling bugs in the desktop app (docx, UTF-16/Windows-1252, rename/edit erasing attachments) form a notable cluster of new issues, all filed by the same reporter on 2026-12-21, with fix PRs already open.

## 2. Releases & Breaking Changes

- **No new releases in the last 24h.**
- Note for CI/infra users: PR [#20730](https://github.com/ollama/ollama/pull/20730) (replacing [#20259](https://github.com/ollama/ollama/pull/20259)) restructures Go test jobs — slowest job drops from 17m29s to 2m42s, total runner time from 46m46s to 7m17s. Not a breaking change, but worth tracking if you build from source.
- PR [#20774](https://github.com/ollama/ollama/pull/20774) reports context limits on `/v1/messages` but is explicitly **do-not-merge** until default context size is raised — relevant to Claude Code integration users (`ollama launch claude`).

## 3. New Model & Hardware Support

- **Strands Decider v2 (Gemma 4 base, E2B–31B) requested for MLX engine** — [#20738](https://github.com/ollama/ollama/issues/20738). v1 (Qwen3.5 2B + pointer head) already ships; v2 checkpoints are Gemma 4-based.
- **MLX + HuggingFace pull gap** — [#20170](https://github.com/ollama/ollama/issues/20170): pulling MLX models from HF fails with `400: Repository is not GGUF or is not compatible with llama.cpp`, despite MLX support existing on ollama.com.
- **mistral-5-nano library page inconsistency** — [#20782](https://github.com/ollama/ollama/issues/20782): page advertises image input, but all 7 tags are text-only.
- **KZ22 (.kz) checkpoint import proposal** — [#20776](https://github.com/ollama/ollama/issues/20776): request for import support or a standalone converter to verified GGUF.
- **Windows CUDA detection** — PR [#20778](https://github.com/ollama/ollama/pull/20778) skips spurious "missing CUDA device" errors on NVIDIA-less Windows hosts; companion [#20777](https://github.com/ollama/ollama/pull/20777) (closed) made the runner reject CUDA startup without a visible GPU rather than panicking in `ClearStreams`.

## 4. Performance & Optimization

- **BPE tokenizer rewrite** — PR [#20770](https://github.com/ollama/ollama/pull/20770) fixes [#20769](https://github.com/ollama/ollama/issues/20769) by looking up merges by token ID pair instead of hashing `left + " " + right` strings for every candidate pair. Combined with PR [#20737](https://github.com/ollama/ollama/pull/20737) (moves tokenizer to repo root, shared 4 MiB piece cache, early independent-pair merges, direct vocab load instead of `encoding/json`), the maintainer reports measurable Encode/load improvements versus base.
- **Harmony parser memory waste** — [#20743](https://github.com/ollama/ollama/issues/20743): `lifetimeAcc` in `harmony/harmonyparser.go` accumulates every streamed chunk but is never read, doubling memory for all gpt-oss-class responses.
- **qwen3.8-flash-next MLX prefix-cache leak** — [#19891](https://github.com/ollama/ollama/issues/19891): paged-out prefix-cache snapshots never evicted, ~0.6 GiB growth per distinct prompt on M5 Ultra 256 GB.
- **Concurrent blob download coordination** — PR [#20781](https://github.com/ollama/ollama/pull/20781): shared tensor blobs can race the cache check and write the same temp file; fix coordinates downloads and avoids redundant network transfers.
- **VRAM recovery underflow guard** — PR [#20779](https://github.com/ollama/ollama/pull/20779): `Scheduler.waitForVRAMRecovery` no longer underflows `uint64` when free memory dips below the pre-unload baseline.

## 5. Stability & Regressions

Ranked by severity:

1. **Windows CUDA load crash, regression from 0.40.21 → 0.40.25** — [#20755](https://github.com/ollama/ollama/issues/20755): larger models crash during warmup with `0xc0000409` and `CUDA error: shared object initialization failed`; failing call is `cudaFuncSetAttribute(..., cudaFuncAttributeMaxDynamicSharedMemorySize, ...)` in FlashAttention. No fix PR yet.
2. **RTX 3080 Ti Laptop + muse-glimmer-1.5:30b IQ3_S crash** — [#20761](https://github.com/ollama/ollama/issues/20761): illegal memory access / `0xc0000409` on 0.40.25 cuda_v12; model ~19 GB on 16 GB sm_86. Suspected related to above.
3. **Intermittent CUDA crash in `fattn-mma-f16.cuh` on RTX 5060 (Blackwell)** — [#20655](https://github.com/ollama/ollama/issues/20655): `OLLAMA_FLASH_ATTENTION=0` does not reliably disable FA, leaving the f16 mma kernel path reachable.
4. **gpt-oss tool-call parsing** — [#17638](https://github.com/ollama/ollama/issues/17638): Ollama returns HTTP 500 "error parsing tool call" on a tool call its own model generated. Related fix in progress: [#20397](https://github.com/ollama/ollama/pull/20397) keeps NUL bytes in Qwen tool-call arguments instead of rejecting the whole response.
5. **Attachment corruption cluster (desktop app)** — [#20773](https://github.com/ollama/ollama/issues/20773) (UTF-16/Windows-1252 text becomes `[Binary file]`, fix in [#20775](https://github.com/ollama/ollama/pull/20775)), [#20767](https://github.com/ollama/ollama/issues/20767) (.docx never read), [#20764](https://github.com/ollama/ollama/issues/20764) (editing a message replaces same-named attachments), [#20740](https://github.com/ollama/ollama/issues/20740) (renaming a chat empties attachment bytes).
6. **Linux ROCm/CUDA iGPU: `use_mmap: true` ignored** — [#20751](https://github.com/ollama/ollama/issues/20751): always starts `--load-mode dio`; memory accounting drops host-resident model buffers under full offload.
7. **Streaming error message truncation** — [#20780](https://github.com/ollama/ollama/pull/20780) (fix): multiline JSON error bodies were reported as `400 Bad Request: {`.

## 6. What This Means for Application Developers

- **Windows GPU users on 0.40.25 should pin to 0.40.21** until #[20755](https://github.com/ollama/ollama/issues/20755) is resolved; the crash is a load-time regression affecting larger models with FlashAttention.
- **If you attach files in the desktop app**: avoid `.docx`, UTF-16/ANSI text, duplicate filenames, and chat renames until the flagged cluster lands fixes. [#20775](https://github.com/ollama/ollama/pull/20775) is the first of these to have a fix in flight.
- **Agent builders on gpt-oss should handle tool-call 500s defensively** — the parser rejects its own output on NUL bytes in arguments ([#20397](https://github.com/ollama/ollama/pull/20397) pending); consider input sanitization as interim mitigation.
- **Long-running MLX sessions** (KEEP_ALIVE=-1, variable prompts) risk unbounded memory growth per distinct prompt ([#19891](https://github.com/ollama/ollama/issues/19891)); plan for periodic restarts if you're on 0.40.17 + `qwen3.8-flash-next`.
- **Cloud-routed models**: [#20772](https://github.com/ollama/ollama/pull/20772) preserves the `:cloud` suffix when forwarding, avoiding 404s when clients reuse returned model names — relevant if you proxy Ollama behind your own gateway.
- **Tokenizer perf gains** ([#20737](https://github.com/ollama/ollama/pull/20737) + [#20770](https://github.com/ollama/ollama/pull/20770)) will matter most for high-RPS short-prompt workloads; the shared 4 MiB piece cache and ID-pair merge lookups target the hot BPE encode path.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-22

## 1. Today's Highlights

No new releases shipped in the last 24h, but the issue tracker is active with 63 updated issues and ~500 updated PRs. The dominant themes today are **MCP gateway correctness** (tool listing latency and permission bypasses), a **budget enforcement regression** in v1.82.3, and a large-scale **Rust migration of `/v1/messages`** across many providers. Security-adjacent bugs (sandbox scoping, toolset permission escalation, cache-key collisions) are the most actionable items.

## 2. Releases & Breaking Changes

No new releases in the last 24 hours.

Notable packaging/config issues affecting upgrades:
- **v1.114.0 PyPI wheels ship without the Admin UI** — `litellm/proxy/_experimental/out/` is missing; `/ui` returns 404 after upgrading from 1.113.5. ([#59341](https://github.com/BerriAI/litellm/issues/59341))
- **v1.108.0 MCP regression** — upgrading from 1.106.6 introduced 18–50s blocks on `tools/list` for pre-2026 protocol clients. ([#50065](https://github.com/BerriAI/litellm/issues/50065))

## 3. New Model & Hardware Support

- **AWS Bedrock: Daybreak Red GPT-6.2 Cyber** added; existing GPT-6 Cyber rows updated to text-only modality. ([PR #60365](https://github.com/BerriAI/litellm/pull/60365))
- **Vertex AI Decisions provider ported to Rust** on `/v1/decisions` and `/v1/systemone`. ([PR #60361](https://github.com/BerriAI/litellm/pull/60361))
- **Google-native POST `/v1beta/decisions`** now served through the proxy model list, applying key access/budgets/rate limits. ([PR #59532](https://github.com/BerriAI/litellm/pull/59532))
- **Rust `/v1/messages` adapters enabled** for DeepSeek, Eden AI, Tencent, MiniMax, DashScope, OpenCode Go, and the `providers.json` host set. ([#60352](https://github.com/BerriAI/litellm/pull/60352), [#60351](https://github.com/BerriAI/litellm/pull/60351), [#60350](https://github.com/BerriAI/litellm/pull/60350), [#60349](https://github.com/BerriAI/litellm/pull/60349), [#60311](https://github.com/BerriAI/litellm/pull/60311), [#60310](https://github.com/BerriAI/litellm/pull/60310))

## 4. Performance & Optimization

- **MCP `tools/list` latency regression**: 18–50s blocks on legacy subscription listeners (v1.108.0+). No fix PR linked. ([#50065](https://github.com/BerriAI/litellm/issues/50065))
- **Response cache key collision risk**: cache key is built by concatenating `name: value` fields with no separator or length prefix, allowing distinct requests to share an entry. ([#59079](https://github.com/BerriAI/litellm/issues/59079))
- **Proxy memory retention on failed calls**: request bodies up to 20 MiB stay resident until full GC; ~1 GiB growth per burst of 16 failed calls. ([#52278](https://github.com/BerriAI/litellm/issues/52278), closed)
- **Prometheus `LATENCY_BUCKETS` gap (0.1s–0.5s)** inflates `histogram_quantile` P95 up to ~4×, causing false-positive overhead alerts. ([#54682](https://github.com/BerriAI/litellm/issues/54682))
- **Rust migration of `/v1/messages`** continues — reduces Python-side translation overhead for listed providers.

## 5. Stability & Regressions

Ranked by severity:

1. **Budget enforcement bypassed (v1.82.3)** — key/user `max_budget` not enforced despite spend exceeding limits. Highest-comment issue today (24). ([#26672](https://github.com/BerriAI/litellm/issues/26672))
2. **MCP virtual key permission escalation** — a key restricted to a deleted MCP toolset can list/call **every** tool on the server; team-scoped equivalents are correctly denied. ([#48167](https://github.com/BerriAI/litellm/issues/48167))
3. **Code interpreter sandbox not scoped per key** — two keys sharing a session id run in one sandbox and see each other's files. Fix PR open. ([PR #60374](https://github.com/BerriAI/litellm/pull/60374))
4. **`/v1/messages/count_tokens` 404s** for Bedrock Claude Fable 5.1/5.2, Opus 5.6, Sonnet 5.6 — missing `token_count_model` in cost map. ([#60296](https://github.com/BerriAI/litellm/issues/60296))
5. **Anthropic→OpenAI translation drops `tool_result.is_error`**, silently hiding tool failures. ([#44979](https://github.com/BerriAI/litellm/issues/44979))
6. **v1.114.1 upgrade errors**: `AttributeError: 'NoneType' has no attribute '__aiter__'` and Vertex rate-limit cascades. ([#59922](https://github.com/BerriAI/litellm/issues/59922))
7. **Router fixes in flight** (all open PRs from `nnayan`): `context_window_fallback` ignored when `num_retries=0` ([#60100](https://github.com/BerriAI/litellm/issues/60100)); stream fallback ping-pongs until `max_fallbacks` ([#60105](https://github.com/BerriAI/litellm/issues/60105)); model rate-limit check hardcodes `num_retries=0`, blocking failover ([#60098](https://github.com/BerriAI/litellm/issues/60098)); per-request provider-prefixed fallback keys never match bare groups ([#60103](https://github.com/BerriAI/litellm/issues/60103)).
8. **MCP gateway `initialize` omits upstream `instructions`** for per-user-auth servers until a `tools/list` runs (closed). ([#60147](https://github.com/BerriAI/litellm/issues/60147))
9. **Responses bridge loses deferred Anthropic `web_search` results** when mixed with client tools (closed). ([#59640](https://github.com/BerriAI/litellm/issues/59640))

## 6. What This Means for Application Developers

- **Pin away from v1.82.3 and v1.114.1** if you rely on budget enforcement or Vertex streams; v1.114.0 also breaks the Admin UI on pip installs. Verify cost/budget behavior after any upgrade.
- **Audit MCP toolset permissions now** if you use virtual keys with `object_permission.mcp_toolsets` — a deleted toolset leaves a key effectively unrestricted in the current release. Treat this as a security-adjacent bug. ([#48167](https://github.com/BerriAI/litellm/issues/48167))
- **Isolate code-interpreter sessions by key** until [PR #60374](https://github.com/BerriAI/litellm/pull/60374) lands; do not assume session ids are per-tenant.
- **Do not rely on response caching for correctness-sensitive paths** until the cache-key separator bug is fixed — enable per-field hashing on your side or disable caching. ([#59079](https://github.com/BerriAI/litellm/issues/59079))
- **Tool-error handling**: if you route Anthropic tool blocks through LiteLLM to OpenAI-style backends, `is_error` is currently dropped — surface failures another way. ([#44979](https://github.com/BerriAI/litellm/issues/44979))
- **Fallback reliability is being hardened**; if you depend on `fallbacks`, `context_window_fallbacks`, or `enforce_model_rate_limits`, review the open router PRs above and consider holding off on config changes until they merge.
- **Expect continued `/v1/messages` Rust migration** — the firewall set is expanding provider-by-provider; behavior should be identical, but validate provider-specific quirks (tool calls, streaming) on your integration.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-22

## 1. Today's Highlights

Unsloth shipped **v0.1.940-beta** with substantially reworked auto-compaction: configurable thresholds, graceful recovery across in-flight tool calls, file edits, and reasoning traces, plus the ability to connect **Claude Desktop and Claude CLI** to a local Unsloth-served model. The issue tracker is dominated by backend stability on non-NVIDIA hardware (ROCm gfx1200/gfx1201, Vulkan on Intel Arc) and a cluster of Windows-specific memory/scheduling bugs. A high-volume PR day landed a wide set of Studio UX and correctness fixes — model-scoped chat state, API key access to connected models, image handling in tool calls, and RAG parser hygiene.

## 2. Releases & Breaking Changes

- **v0.1.940-beta — Compaction Improvements** — Auto-compaction thresholds are now user-selectable; compaction is now resumable across running tool calls, file edits, and reasoning traces (previously these were drop points). Claude Desktop / Claude CLI can now attach to a local model via Unsloth. No documented breaking API changes, but if you depend on compaction timing or token-budget behavior, re-validate agent loops. [Release notes](https://github.com/unslothai/unsloth/releases)

## 3. New Model & Hardware Support

- **Muse Glimmer 1.5 30B on CUDA** — Studio now chains `ngram-mod` ahead of `DFlash2` speculative decoding (`--spec-type ngram-mod,draft-dflash`, `n-match 24 / n-min 48 / n-max 64`) when Auto selects DFlash2 on discrete CUDA. [PR #24842](https://github.com/unslothai/unsloth/pull/24842)
- **AMD APU / ROCm fit targeting** — Work in progress to keep llama.cpp `--fit` inside physical RAM on paged Windows ROCm APUs (Strix Halo gfx1151 reported 110 GB "free" from the WDDM shared heap vs. 64 GB actual). [PR #18352](https://github.com/unslothai/unsloth/pull/18352)
- **FLUX.3 FP8 co-residency on AMD APUs** — Pricing path for `unsloth/flux-3-image-klein-FP8` beside a chat model is being fixed so the GTT pool fit check passes. [PR #22602](https://github.com/unslothai/unsloth/pull/22602)
- **Custom image models in chat** — The Create Image picker now (proposed) lists custom checkpoints (e.g., ComfyUI folders) and survives model unload. [PR #24850](https://github.com/unslothai/unsloth/pull/24850)
- **Third-party inference engines** — Feature request for a managed/extension interface for HRX-Loom on AMD Strix Halo. [Issue #24596](https://github.com/unslothai/unsloth/issues/24596)
- **Accelerator-agnostic kernel tests** — Test suite being converted away from hard `torch.cuda` assumptions to "any supported accelerator." [PR #24342](https://github.com/unslothai/unsloth/pull/24342)

## 4. Performance & Optimization

- **Speculative decode regression (Windows, closed)** — `GGML_CUDA_KEEPALIVE=1` (Studio Windows single-GPU default) caused a **3–4× decode regression** with MTP speculative decoding. Closed; verify your build if you saw this. [Issue #24671](https://github.com/unslothai/unsloth/issues/24671)
- **AMD `--fit-target` tuning** — Qwen4-35B-A3B on RX 7900 GRE (ROCm) measured **54–57 tok/s at default `--fit-target 512` vs ~75 tok/s at 992**. Worth tuning per workload. [Issue #24637](https://github.com/unslothai/unsloth/issues/24637)
- **Long-chat prompt overhead** — Studio re-tokenizes the entire history on every message: **60–90 s pre-generation stall** on a ~180-message / ~46 MB chat, despite ~100 tok/s generation. Open. [Issue #21257](https://github.com/unslothai/unsloth/issues/21257)
- **Prefix cache invalidation** — A conversation-recall block was repositioned to the newest user message, invalidating the prompt-prefix cache on every turn. Closed. [Issue #22817](https://github.com/unslothai/unsloth/issues/22817)
- **UI jank under load** — "Working…" glint redraws the page; long-chat area gate fails at **4.7× the CPU cost limit** (582 ms vs 125 ms at 40 turns). Fix PR open. [PR #24895](https://github.com/unslothai/unsloth/pull/24895)
- **Windows host-buffer double counting** — `block_swap` double-counts host buffers when a pagefile exists, and an uncapped 15% host reserve forces unnecessary disk spill on 96 GB RAM. Closed. [Issue #24692](https://github.com/unslothai/unsloth/issues/24692)

## 5. Stability & Regressions

Ranked by severity:

1. **AMD QLoRA hard crash (open)** — `HIP error: an illegal memory access` in three fused kernels on gfx1200 (RX 9060 XT, RDNA4); plain PyTorch/PEFT has no SDPA kernel for this arch, so there is no workaround path. [Issue #18403](https://github.com/unslothai/unsloth/issues/18403)
2. **ROCm non-finite logits (open)** — R9700 / gfx1201 with Qwen4-35B-A3B ends requests with "the model produced non-finite logits; slot state reset," with and without speculative decoding. [Issue #24619](https://github.com/unslothai/unsloth/issues/24619)
3. **Vulkan non-finite logits (open)** — Reproducible on Intel Arc A770 with Qwen3-14B GGUF, failing before generation completes. [Issue #24771](https://github.com/unslothai/unsloth/issues/24771)
4. **llama-server crash on vision decode (open)** — `GGML_ASSERT(bcj.nodes[i])` in `ggml-backend-meta.cpp` during mtmd image decode after a context-checkpoint rollback under 2-GPU tensor split (ROCm gfx1100). [Issue #24663](https://github.com/unslothai/unsloth/issues/24663)
5. **Desktop SIGFPE on Wayland output loss (open)** — `libwebkit2gtk` divide-by-zero when all outputs disappear (e.g., after RDP disconnect); takes down the embedded llama-server with it. [Issue #24840](https://github.com/unslothai/unsloth/issues/24840)
6. **Metal decode fallback (closed)** — Inkling 2 decode attention fell back to CPU since llama.cpp b12966, causing 2–5× slower generation on macOS. [Issue #24213](https://github.com/unslothai/unsloth/issues/24213)
7. **Training correctness (closed)** — `train_on_responses_only(..., response")` misclassified` markers on Qwen4 and **dropped 100% of thinking rows**; layer-major gradient accumulation was silently disabled in SFTTrainer due to an `_INSTANCE_OK` miss. [Issue #24690](https://github.com/unslothai/unsloth/issues/24690) · [Issue #24691](https://github.com/unslothai/unsloth/issues/24691)
8. **RAG OCR loop (closed)** — Since v0.1.932-beta, scanned PDFs without Tesseract caused a retry loop in `folder_sync.py`/`pdf_ocr.py` that blocked the backend and broke model loading. [Issue #23705](https://github.com/unslothai/unsloth/issues/23705)
9. **API/serialization bugs (open)** — System-role message repositioned to the start of the message list in chat completions; MCP images added twice when returned as both `ImageContent` and inline JSON (closed). [Issue #24554](https://github.com/unslothai/unsloth/issues/24554) · [Issue #24752](https://github.com/unslothai/unsloth/issues/24752)
10. **llama.cpp compat (closed)** — Improper `--lora-scaled` parameter formatting broke llama.cpp compatibility for exported adapters. [Issue #22638](https://github.com/unslothai/unsloth/issues/22638)

## 6. What This Means for Application Developers

- **Compaction is now agent-safe.** If you run long tool-calling or file-editing agents, v0.1.940-beta is the first release where compaction is designed to recover mid-flight rather than truncate state. Re-test your context-budget assumptions and tune thresholds per workload.
- **Claude Desktop / CLI as a local client is now supported.** You can point Anthropic's tooling at a Unsloth-served local model, which is useful for offline or air-gapped agent development and for cost-controlled evals.
- **Pin your runtime.** Several regressions were tied to specific build flags (`GGML_CUDA_KEEPALIVE`, `--fit-target`, llama.cpp build numbers) rather than the Unsloth version alone. Record flags alongside versions in your deployment manifests.
- **AMD and Intel are usable but not yet first-class.** ROCm QLoRA on RDNA4 is a hard blocker with no fallback; non-finite logits on gfx1201 and Vulkan/Arc are open. Treat non-NVIDIA as eval-only for now, and budget for `--fit-target` tuning.
- **Prompt caching matters at scale.** The 60–90 s long-chat stall is client-side re-tokenization, not model latency. If you build on the Studio API, keep sessions short or send deltas — don't assume the server is the bottleneck.
- **Windows memory behavior is still settling.** Pagefile-aware host-buffer accounting and APU fit targeting are actively changing; re-measure VRAM/RAM headroom after upgrading if you size models close to the limit.
- **Studio API surface is expanding.** API keys can now reach models added under Settings → Connections (PR open), and stop strings are being scoped to the answer when clients send their own tools — relevant if you proxy Studio behind your own gateway. [PR #24879](https://github.com/unslothai/unsloth/pull/24879) · [PR #24887](https://github.com/unslothai/unsloth/pull/24887)

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*