# AI Infrastructure Digest 2026-12-09

> Generated: 2026-12-09 05:32 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Ecosystem
**Date: 2026-12-09**

---

## 1. Ecosystem Overview

The AI infrastructure stack is in a high-velocity consolidation phase, with vLLM's v0.35.0 milestone (1,709 commits, 571 contributors) and SGLang's sustained 500-PR activity pace showing that dedicated inference engines are now the primary battleground for model support and kernel optimization. The MoE decode path is the new center of gravity: llama.cpp (graph-side MoE cache, MUL_MAT_ID specialization), Unsloth (MTP refreshes), and SGLang (Step-5-Preview, 352-expert MoE) all converged on expert-routing bottlenecks this week. Meanwhile, the gateway layer (LiteLLM) is dealing with a distinctly different class of problem — billing correctness, rolling-upgrade safety, and guardrail enforcement — signaling that the ecosystem is maturing from "can it serve" to "can it be operated safely at scale." A consistent theme across all six projects is the friction between speculative decoding, KV-cache quantization, and long-context correctness, which is now the dominant source of regressions.

---

## 2. Activity Comparison

| Project | Layer | Issues (24h) | PRs (24h) | Release Status | Notable Signal |
|---|---|---|---|---|---|
| **vLLM** | Serving engine | 215 | 500 | **v0.35.0** (major) | Kimi K3.1 Pro across Blackwell + MI355X |
| **SGLang** | Serving engine | 97 | 500 | None (Torch 2.15/CUDA 13.4 in flight) | KV-cache FP4 recall failures |
| **llama.cpp** | Local runtime | — | — | **b13095, b13093, b13091, b13084** | RPC graph-cache coherency fix; MoE cache |
| **Ollama** | Local runtime | — | — | None (0.40.19 regression window) | Quadratic streaming tool-call fixes |
| **LiteLLM** | Gateway | — | — | **v1.113.0 + v1.108.28 LTS** | Budget-scopes revert (rolling-upgrade hazard) |
| **Unsloth** | Fine-tuning | — | — | **v0.1.931-beta** | Qwen4 MTP refresh; 0.1.930 regressions |

**Read-through:** vLLM and SGLang are clearly the velocity leaders (both at ~500 PRs/24h), which is expected given their role as the two dominant OSS serving engines. llama.cpp ships continuously via numbered builds but at a lower per-commit blast radius. LiteLLM's release cadence is accelerating (LTS patch + minor same day) but with non-trivial upgrade risk. Unsloth's 0.1.930→0.1.931 correction within one cycle is a warning sign for the fine-tuning layer.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **Kimi K3.1 Pro** | ✅ Blackwell + MI355X (full) | ✅ MI35x runtime + draft-KV | — | — | — |
| **Qwen4 / Qwen3.5 family** | ✅ (MoE configs, RTX 4090) | ✅ (H20 MoE configs) | ✅ (Qwen4Exp, qwen4exp QSA) | ✅ (Metal kernels, DFlash2) | ✅ (MTP refresh 3-token) |
| **DeepSeek-V4 Flash** | ⚠️ sm_80 broken | — | — | — | — |
| **Step-5-Preview** | — | ✅ (352-expert MoE) | — | — | — |
| **Nemotron 3.5 ASR** | 📋 Requested | — | — | — | — |
| **InternVL2** | ⚠️ Transformers v5 compat | — | — | — | — |
| **Gemma 4** | ⚠️ Slow on RTX 4090 | — | — | — | ✅ (NF4 embedding) |
| **Granite 4.0** | — | — | ✅ (fix in review) | — | — |
| **inkling-2-mini** | — | — | — | ✅ (DFlash2 head) | ✅ (5.24.0 min) |
| **GLM-5.3-Flash** | — | ⚠️ MTP+CP crash | — | — | — |

**Who's ahead:** vLLM has the broadest *frontier* coverage (Kimi K3.1 Pro, DeepSeek-V4, Nemotron) and is the reference implementation for new flagship open models. SGLang is the strongest on **AMD/ROCm parity** (dflash, Kimi K3.1, MI35x) and is the only engine shipping Step-5-Preview. llama.cpp and Ollama lead on **edge/consumer hardware coverage** (Qwen4Exp QSA, Metal/Vulkan/SYCL, Strix Halo). Unsloth is the only project refreshing **training-side** weights (MTP) tied to a specific model family. The gap that matters: **no project except vLLM has a fully working DeepSeek-V4 path on Ampere**, and Gemma 4 remains a second-class citizen across serving engines.

---

## 4. Performance Frontier

Optimization effort is concentrated in five distinct clusters, with meaningful overlap:

| Cluster | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **KV cache** | TurboQuant (quant), KV offload store priority | FP8-K/FP4-V recipe, fp4_mx_block16 recall | QSA K/V in mmap'd files | — | — |
| **Batching / scheduling** | KV offload prioritization, DCP | Scheduler skip-forward, bidir prefill | — | Binary-search chat truncation | — |
| **Quantization** | MFU weight-byte reporting | NVFP4 Humming (Hopper), fp4_mx_block16 | Q2_0 MoE, IQ sub-block fix | — | NVFP4 QAT amax caching |
| **Distributed serving** | CUDA Docker slim, P/D disaggregation | TP>1 stable-sort, dflash on AMD | RPC graph-cache coherency | — | TP coalesced adapter gathers |
| **Kernels** | Triton unified-attention prefill, SM120 MoE consolidation | CUTLASS MoE, Domino corrector | Metal/Vulkan/CUDA/SYCL micro-opt wave | Qwen4 Metal kernels | Muon Gram-NS, gfx12 K-tail |

**Concentration insight:** The **MoE-decode-critical path** is the single hottest area — every project except LiteLLM has active work there. The **KV cache quantization** frontier is fragmenting: vLLM (TurboQuant), SGLang (FP8-K/FP4-V, fp4_mx_block16), and llama.cpp (QSA mmap) are each pursuing different trade-off points between capacity and exact recall. **Speculative decoding is the most regression-prone optimization** — MTP refresh in Unsloth, DCP drift in vLLM, fa4/MLA rejection in SGLang, and MTP illegal-access in llama.cpp all surfaced today.

---

## 5. Layer Positioning

The six projects occupy four distinct layers, with different success criteria:

| Layer | Projects | Primary Concern | Success Metric |
|---|---|---|---|
| **Serving engine** | vLLM, SGLang | Throughput, frontier model coverage, P/D disaggregation | tok/s/GPU, MoE decode latency |
| **Local runtime** | llama.cpp, Ollama | Hardware breadth, single-user latency, packaging | Time-to-first-token on consumer HW |
| **Gateway** | LiteLLM | Routing, auth, cost accounting, guardrails | Correctness of billing, rollback safety |
| **Training / fine-tuning** | Unsloth | VRAM efficiency, LoRA QLoRA training, quantification for post-training | Steps/sec, VRAM per parameter |

**Strategic implication:** vLLM and SGLang are not direct competitors — they are **alternative bets on the same layer**. vLLM optimizes for breadth and frontier model readiness; SGLang optimizes for AMD/ROCm parity and kernel-level kernel fusion. LiteLLM is the only project in the set whose *most severe bugs are not performance bugs* — they are correctness bugs in billing and guardrails, which suggests the gateway layer is now the **blast-radius layer** for AI applications. Unsloth is the only project whose releases are tightly coupled to a specific model family's MTP weights — a deliberate vertical integration strategy that the serving engines do not attempt.

---

## 6. Trend Signals

**Trend 1 — MoE decode is the new bottleneck.** Every project except LiteLLM has explicit MoE-decode work in flight this week. For agent developers, this means: **MoE model serving is improving rapidly but unevenly**. Pick engines by their MoE decode path, not just their model list.

**Trend 2 — Speculative decoding is not free.** MTP, DFlash, Eagle, and DSpark all show up with regressions this week. Concrete guidance for agent developers:
- vLLM: MTP on Qwen3.5 reduces prefix cache hit rate (#38182)
- llama.cpp: draft-MTP depth ≥2 on Qwen4-35B-A3B can trigger CUDA illegal access (#33673)
- Ollama: spec decode + 128k ctx on Strix Halo/Windows → TDR/BSOD (#20292)
- Unsloth: 0.1.930 had Qwen4 garbage output + 905k ctx miscalc (#22062)

**Trend 3 — KV-cache quantization is fragmenting, and correctness varies by recipe.** FP4 MX-block16 fails exact recall at 32k in SGLang. TurboQuant crashes in vLLM on hybrid attention. Llama.cpp QSA mmaps to disk. **For long-context or exact-recall workloads, stick to BF16 or FP8 until engine-specific recipes stabilize.**

**Trend 4 — Gateway-layer correctness is the new operational risk.** LiteLLM's budget-scopes revert, silent-guardrail failures, and unmanaged-batch re-billing are not performance issues — they are **financial and security blast radius**. Any team running LiteLLM in production should assume *some* spend or guardrail state is currently wrong until they verify.

**Trend 5 — Tool-calling is still the sharpest edge.** vLLM (#39056, #38603), Ollama (#19997, #20266), and llama.cpp's MCP stdio deadlock (#28723) all show tool-calling as a fragile integration point. **Agent developers should validate XML tool-call parsing inside reasoning blocks, streaming tool-call schema, and multi-turn parser stability as release blockers — not as post-launch bugs.**

**What agent/application developers should watch:**

1. **vLLM's Kimi K3.1 Pro P/D disaggregation** — the first reference-class agentic serving demo for a frontier open model.
2. **SGLang's FP8-K/FP4-V recipe** — the most promising path to aggressive KV compression without the recall cliff.
3. **LiteLLM's #57405 revert** — the trigger for whether a safe rolling upgrade across the gateway layer is possible before year-end.
4. **llama.cpp's `LLAMA_KV_MMAP_DIR`** — enables QSA long-context serving on single-GPU nodes, which is a category-change capability for on-prem.
5. **Unsloth's MTP distribution model** — the first time a fine-tuning tool is shipping *inference-time* MTP weights; if this pattern holds, the boundary between training and serving tools will blur.

**Bottom line for decision-makers:** The ecosystem is healthy but **not stable**. Pick one serving engine (vLLM or SGLang) for frontier work, one local runtime (llama.cpp or Ollama) for edge, and treat LiteLLM and Unsloth as **version-sensitive dependencies requiring explicit pinning and rollback plans**. The most common failure mode this week is not "the engine can't serve the model" — it is "the engine silently serves a wrong answer" (DCP drift, stale KV, fp4 recall loss, guardrail deactivation). Validation, not throughput, is where the current risk lives.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-09

## 1. Today's Highlights

vLLM shipped **v0.35.0**, a massive release with **1,709 commits from 571 contributors** (193 first-timers), headlined by full Kimi K3.1 Pro support across NVIDIA Blackwell and AMD MI355X. Meanwhile, **215 issues** and **500 PRs** saw activity in the last 24 hours, with the community's attention split between KV cache quantization (TurboQuant), ROCm performance trackers, and a growing cluster of agentic/RL-serving feature requests. Stability work on the frontend (streaming, tool-calling, stop-string bounds) is also visibly heating up.

---

## 2. Releases & Breaking Changes

- **v0.35.0 released** — Highlights include 1,709 commits and new model coverage. No explicit breaking changes or migration notes appear in the release excerpt; treat as a standard minor with broad surface-area change and review the full changelog before upgrading pinned deployments. ([release](https://github.com/vllm-project/vllm/releases))
- **`VLLM_MAX_STOP_STRINGS` default raised to 8** (PR #71380, open) — Follow-up to the security hardening in #54721 that introduced the bound. If you serve untrusted clients with more than 8 stop strings, verify behavior after this lands. ([PR #71380](https://github.com/vllm-project/vllm/pull/71380))

---

## 3. New Model & Hardware Support

- **Kimi K3.1 Pro** — Fully servable across **NVIDIA Blackwell** and **AMD MI355X**, with specialized decode, DCP, P/D disaggregation, and GQA DSpark drafts. Landed via #66037, #66532, #65685, #66027. ([v0.35.0](https://github.com/vllm-project/vllm/releases))
- **DeepSeek-V4 Flash on sm_80 (A100/A800)** — Requested; currently fails at init with a DeepGEMM assertion on Ampere. No fix PR linked. ([#40851](https://github.com/vllm-project/vllm/issues/40851))
- **NVIDIA Nemotron 3.5 ASR Streaming (0.6B)** — Feature request for multilingual streaming ASR. ([#47455](https://github.com/vllm-project/vllm/issues/47455))
- **InternVL2 / Transformers v5 compat** — Sub-issue of the Transformers v5 migration; good-first-issue. ([#38425](https://github.com/vllm-project/vllm/issues/38425))
- **SM120 fused-MoE backend consolidation** — RFC proposes collapsing 6 overlapping MoE backend paths on RTX 5090 / RTX PRO 6000 into a single supported default matrix. ([#71480](https://github.com/vllm-project/vllm/issues/71480))
- **New MoE kernel configs for RTX 4090** — FP8 fused MoE tuned configs for Qwen3-30B-A3B at TP1/TP2. ([PR #73003](https://github.com/vllm-project/vllm/pull/73003))
- **`TRITON_MLA_SPARSE` for sm80/sm120/sm121** — Requested backend to bring Sparse MLA to non-Hopper parts. ([#38006](https://github.com/vllm-project/vllm/issues/38006))

---

## 4. Performance & Optimization

- **TurboQuant KV cache quantization** — Long-running feature request (129 👍) for online vector quantization with near-optimal distortion for both MSE and inner product; now closed/stale but still the most-engaged issue in the queue. ([#38171](https://github.com/vllm-project/vllm/issues/38171))
- **ROCm MI355X trackers** — Active perf plans for `Qwen3.8-Flash-Next` (gfx950) and `Muse Spark Open PTPC-FP8` (gfx942). ([#59575](https://github.com/vllm-project/vllm/issues/59575), [#64018](https://github.com/vllm-project/vllm/issues/64018))
- **Triton unified-attention prefill tuning** — Larger prefill Q tile (64/128 rows vs. `BLOCK_M=16`) on sm80/sm89 to reduce KV re-reads. ([PR #63746](https://github.com/vllm-project/vllm/pull/63746))
- **Qwen4Exp fused `hc_up_gate_mix_small_m` on SM80** — Replaces unfused `ReplicatedLinear` fallback for Ampere. ([PR #72822](https://github.com/vllm-project/vllm/pull/72822))
- **KV offload store prioritization** — Fenced stores submitted ahead of background stores to reduce step latency on GPU block reuse. ([PR #69359](https://github.com/vllm-project/vllm/pull/69359))
- **CUDA Docker slim-down** — 6-part PR stack trims ~1.5 GB uncompressed from CUDA images and ~181 MB/commit from the CI pull. ([PR #69759](https://github.com/vllm-project/vllm/pull/69759), [#69985](https://github.com/vllm-project/vllm/pull/69985), [#69986](https://github.com/vllm-project/vllm/pull/69986))
- **Configurable Triton unified-attention launch params** — Operator request for a supported knob instead of local patches on RTX PRO 6000. ([#59466](https://github.com/vllm-project/vllm/issues/59466))
- **MFU weight-byte reporting for out-of-tree quant methods** — Exposes `QuantizationConfig.get_weight_byte_size()`. ([PR #65143](https://github.com/vllm-project/vllm/pull/65143))

---

## 5. Stability & Regressions

Ranked by severity:

1. **DCP output drift / gibberish** — `--decode-context-parallel-size` produces incorrect output on v0.21.0 and nightly; correctness-class, no fix PR linked. ([#41623](https://github.com/vllm-project/vllm/issues/41623))
2. **TurboQuant crash on chunked continuation prefill** — Nightly crashes after workspace lock on hybrid attention models (Qwen3.5-9B), tested against PR #39931. ([#41726](https://github.com/vllm-project/vllm/issues/41726))
3. **Eagle 2/3 acceptance-length regression** — Monotonic decay over time in v0.17.1; only recovers on full restart. ([#41838](https://github.com/vllm-project/vllm/issues/41838))
4. **Tool-call loss with reasoning parser** — Qwen3.5-35B-A3B-FP8 drops XML tool calls emitted inside ` thinking` when using `--reasoning-parser qwen3` + `--tool-call-parser qwen3_coder`. ([#39056](https://github.com/vllm-project/vllm/issues/39056))
5. **Streaming trailing `tool_calls` schema violation** — Final chunk emits non-empty `tool_calls` with empty `type`, causing validation errors on clients. ([#38603](https://github.com/vllm-project/vllm/issues/38603))
6. **Missing final output on late streaming EOF** — Fix PR open: emit terminal `RequestOutput` even when the input generator hasn't closed. ([PR #70660](https://github.com/vllm-project/vllm/pull/70660))
7. **Gemma 4 `torch.compile` failure** — Dynamo fails on FX node with fake tensors under structured output. ([#38884](https://github.com/vllm-project/vllm/issues/38884))
8. **Gemma 4 E4B severe slowdown on RTX 4090** — Forced `TRITON_ATTN` fallback yields ~9 tok/s vs. ~100+ tok/s for comparable Llama 3B. ([#38887](https://github.com/vllm-project/vllm/issues/38887))
9. **`reasoning_end_str` leak** — Qwen3.5 `thinking_token_budget` leaks end string into `content`. ([#39697](https://github.com/vllm-project/vllm/issues/39697))
10. **Prefix cache hit rate drops with MTP** — Enabling MTP speculative decoding on Qwen3.5-35B-A3B reduces prefix cache hit rate. ([#38182](https://github.com/vllm-project/vllm/issues/38182))
11. **CuMem wake-up race** — Fix PR open: retry host backup copy instead of clearing `is_asleep` before restore. ([PR #64465](https://github.com/vllm-project/vllm/pull/64465))
12. **Free-threaded Python 3.14t install** — Still a tracking issue for dependency builds. ([#28762](https://github.com/vllm-project/vllm/issues/28762))

---

## 6. What This Means for Application Developers

- **Kimi K3.1 Pro is now first-class on Blackwell and MI355X.** If you're evaluating frontier open models for agentic serving, this is the drop to re-benchmark — P/D disaggregation and GQA DSpark drafting are specifically tuned for it.
- **Tool-calling is the sharpest edge right now.** Two P0-class issues (#39056, #38603) affect Qwen3.5 with reasoning parsers, and one affects streaming clients with strict schema validation. If your agent stack uses Qwen3.5 with `--reasoning-parser qwen3`, validate XML tool calls inside ` thinking` blocks before shipping, and consider pinning to a known-good build.
- **Streaming clients should not assume "no EOF = done."** #70658-class behavior means the last chunk can arrive as `finished=False` with no terminal output; the fix (#70660) is in review. Until merged, add a server-side timeout or client-side completion guard.
- **Prefix caching + spec decode is not additive.** MTP can reduce prefix cache hit rate (#38182) — if you rely on shared system prompts across agent branches, measure hit rate before enabling MTP.
- **Agentic KV cache hints are coming.** The RFC in [#52113](https://github.com/vllm-project/vllm/issues/52113) proposes letting callers declare future reuse (pending tool waits, shared prefixes, dead branches) — worth tracking if you're building long-lived agent sessions, as today's scheduler has no visibility into that intent.
- **RL post-training LoRA gaps are being consolidated.** [#70525](https://github.com/vllm-project/vllm/issues/70525) tracks remaining LoRA internals that frameworks like verl, SkyRL, and TRL currently patch; one owner, one PR per item — expect the patch burden to shrink.
- **Quantization observability improves.** [#65143](https://github.com/vllm-project/vllm/pull/65143) lets out-of-tree quant configs report their own weight byte size, so MFU/MBU estimates stop silently degrading for custom methods.
- **Docker image slimming (#69759–#69987)** will reduce pull times for CI and self-hosted deployments by ~1.5 GB — relevant if you mirror images internally or run ephemeral GPU workers.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-09

## 1. Today's Highlights
No releases landed in the last 24h, but the issue queue stayed very active: 97 issues and 500 PRs were touched. The biggest signals are ongoing KV-cache compression debate (FP8-K/FP4-V and fp4_mx_block16 recall failures), sustained CI/CUDA-coredump churn, and a wave of AMD/ROCm and MoE/quantization performance PRs. A notable correctness thread is growing around Qwen4 nondeterminism on H200 and HiCache stale-KV reloads.

## 2. Releases & Breaking Changes
None in the last 24h. In-flight, non-breaking-but-notable dependency work: PR #51372 upgrades the stack to **Torch 2.15 / CUDA 13.4** — worth tracking if you pin wheels.

## 3. New Model & Hardware Support
- **Step-5-Preview** (`stepfun-ai/Step-5-Preview`): text backbone, sliding-window + sparse attention, 352-expert MoE, Blackwell + BF16 KV — PR #51282.
- **ABot-World 0.5 Iris** (realtime action-controlled world model) requested for diffusion — Issue #56098.
- **MUSA 5.2** kernel/runtime stack (Musa FA3, py3.12/torch 2.13, JIT+AOT) — PR #51735.
- **H20 MoE configs** for Qwen4-35B-A3B (FP8/BF16, TP1/2/4) on Triton 3.8.0 — PR #56573.
- **CPU MoE TopK specializations** for 160/192 experts (GLM-4.5/4.6/4.7, Jais-3) — PR #56310.
- **NVFP4 on Hopper** via Humming W4A16 GEMMs (SM90, TP1/PP1) — PR #55115.

## 4. Performance & Optimization
- NVFP4 prefill up to **1.45x (H100) / 1.41x (H200)** via Humming GEMMs — PR #55115.
- dflash on AMD: fused Domino corrector rollout launches, corrector `d_model` 64–256 — PR #56218; Kimi-K3.1 MI35x runtime with draft-KV + conv fusions — PR #56178; stable-sort candidate pool (TP>1 only) — PR #56278.
- CUTLASS MoE: defer `c2` allocation, release intermediates earlier — PR #55314.
- Fused expert loading in one copy (Qwen3.5-style stacked tensors) — PR #51581.
- `mm.resize_rgb` tables/LUT kept on device across calls (~0.1 ms/call saved) — PR #56193.
- CPU INT4 MoE decode regression from #53508 being fixed — PR #55499.
- Tight device sizing for host-only Mamba checkpoints + `--hicache-mamba-full-memory-ratio` — PR #56513.
- Scheduler: finish fully-cached bidirectional state prefill without a forward — PR #56430.

## 5. Stability & Regressions
Ranked by severity:
1. **KV-cache correctness**: `fp4_mx_block16` loses exact recall at 32k context (Qwen3-4B: 10/32 vs BF16 32/32) — Issue #56197. FP8-K/FP4-V recipe proposed as alternative — Issue #54780. No fix PR yet.
2. **Determinism**: Qwen4 greedy outputs diverge across identical sequential requests on H200 (fused `hc_mix`) — Issue #56486. Related: `--enable-deterministic-inference` failures on granite-4.0-h (#43061) and gpt-oss-20b (#43055), both closed inactive without fix.
3. **HiCache stale KV**: still reloads stale KV after `update_weights_from_disk(flush_cache=True)` in v1.0.0 — Issue #56109. No fix PR linked.
4. **fa4 + MLA on Hopper**: startup now rejects fa4 decode for MLA outside SM100/SM110 instead of crashing mid-decode — PR #56440 (fix landed).
5. **GLM-5.3-Flash MTP + prefill CP**: `cp_interleave_input_ids` crash when prompt pads to a larger prefill-graph bucket — Issue #56122.
6. **Hybrid cache checkpoints (`--hybrid-cache-checkpoints-level 2`)**: identical repeat restores 0 tokens when previous decode crosses a Mamba tracking boundary — Issue #51901.
7. **Kimi-K3 reasoning parser**: quoted markers inside answer text truncate or drop output — Issue #52612.
8. **Radix eviction**: `radix_eviction_policy=priority` ignores `--schedule-low-priority-values-first` and evicts highest-priority prefixes — Issue #52423.
9. **NVFP4 MoE scaling**: `routed_scaling_factor` silently dropped when not fused in topk (FlashInfer CUTLASS NVFP4) — PR #56134 (fix).
10. Docs: Qwen3.8-Flash-Next cookbook `ReferenceError` under `mint dev` — Issue #56358 (closed).

CI/infra trackers remain noisy but stable: CUDA coredump tracker #26340, flaky/CI tracker #42752, main CI tracker #17050 (2 broken, 9 flaky, 929 recently fixed).

## 6. What This Means for Application Developers
- **Don't adopt fp4_mx_block16 KV cache** for long-context or exact-recall workloads yet; stick to fp8_e4m3 or BF16 until #56197 is resolved. If you need aggressive KV compression, watch the FP8-K/FP4-V recipe (#54780).
- **Re-run reproducibility tests on Hopper MLA and Qwen4** — nondeterminism (#56486) and the fa4/MLA rejection (#56440) affect correctness expectations on non-Blackwell hardware.
- **If you hot-reload weights** with `update_weights_from_disk(flush_cache=True)` under HiCache, verify first-token outputs after reload; stale KV (#56109) can silently serve old state.
- **Plan for Torch 2.15 / CUDA 13.4** (#51372) if you build custom kernels or pin CI images.
- **AMD/ROCm users** get material decode-path gains on dflash and Kimi-K3.1 (#56218, #56178, #56278); H20 and Intel Xeon deployments gain new tuned MoE configs (#56573, #56310).
- Track CI flakiness (#42752) if you gate deployments on upstream nightly test signals — the environment is active but not yet clean.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-09

## 1. Today's Highlights

Release b13095 lands an RPC graph-cache coherency fix (client now drops cached graph UIDs when the server frees buffers, closing a stale-graph hazard introduced by #24292), while b13093 completes SYCL XMX type coverage. On the roadmap side, MoE expert caching is the dominant theme of the day: PRs #33963 (graph-side MoE cache lookup/fill) and #34173 (MUL_MAT_ID specialization for the MoE cache bank) both landed in review, targeting the per-layer host round-trip that currently throttles small-ubatch MoE decode. A wave of Vulkan, Metal, and CUDA micro-optimizations (im2col rows, cooperative-matrix on Intel Alchemist, unified-memory blit elimination) is also in flight.

## 2. Releases & Breaking Changes

No API or config breaking changes today. Notable release contents:

- **b13095 — RPC graph cache coherency**: client now forgets cached graph UIDs when a buffer is freed, matching the server's FREE_BUFFER behavior since #24292. Relevant if you use `rpc-server` distributed inference. [#34054](https://github.com/ggml-org/llama.cpp/pull/34054)
- **b13093 — SYCL XMX enablement 2/4**: complete type support for XMX paths. [#32730](https://github.com/ggml-org/llama.cpp/pull/32730)
- **b13091 — server**: stop requests issued while the model is still loading are no longer dropped. [#33901](https://github.com/ggml-org/llama.cpp/pull/33901)
- **b13084 — server router**: model-download progress is now reported to router clients during load (draft-MTP download previously looked like a hang). [#33835](https://github.com/ggml-org/llama.cpp/pull/33835)

## 3. New Model & Hardware Support

- **@-mention media attachments in Web UI** (PR #33146): images, audio, video and PDFs picked via `@` mentions are attached to messages, with names containing spaces supported. [#33146](https://github.com/ggml-org/llama.cpp/pull/33146)
- **QSA K/V cache in mmapped files** (`LLAMA_KV_MMAP_DIR`, PR #34174): lets qwen4exp QSA models run with context larger than device memory by spilling QSA-layer K/V to a sparse unlinked file used as a normal CPU buffer. [#34174](https://github.com/ggml-org/llama.cpp/pull/34174)
- **Direct depthwise conv adoption**: qwen4exp PLE conv moves to `ggml_conv_2d_dw_direct` (PR #34164), and 1D depthwise conv call sites in wavtokenizer-dec, whisper-enc, qwen3tts-gen, muse-spark-audio, soprano, chatterbox-gen follow (PR #34136). Faster on CUDA/Vulkan; im2col fallback retained for backends lacking direct conv.
- **SYCL Q2_0 MoE expert kernels** (PR #33717): single-token and verify-spec paths for 2-bit expert weights (Qwen3.8-Flash-Next / qwen4exp), on by default (`GGML_SYCL_Q2_0_FAST`).
- **Vulkan coopmat on Intel Alchemist** (PR #32706): KHR cooperative matrices re-enabled on Arc Xe1 dGPUs after fixing register spills and other regressions on Arc A380.
- **ANE backend** remains an open research item ([#10453](https://github.com/ggml-org/llama.cpp/issues/10453), 45 👍).
- **CUDA sparse flash attention for quantized K/V** requested for qwen4exp QSA ([#33776](https://github.com/ggml-org/llama.cpp/issues/33776)).

## 4. Performance & Optimization

- **MoE cache graph-side lookup** (PR #33963): eliminates a synchronization + host round-trip per MoE layer for ubatches ≤8 tokens by looking up and filling cache slots inside the graph. [#33963](https://github.com/ggml-org/llama.cpp/pull/33963)
- **MUL_MAT_ID for MoE cache** (PR #34173): the shared GPU expert bank exposed as `src0->ne[2]` currently disables CUDA few-row MMQ above 6,143 experts even when a batch uses only 64–256 entries. This PR specializes for that case. [#34173](https://github.com/ggml-org/llama.cpp/pull/34173)
- **Metal unified-memory blit elimination** (PR #34165): skips redundant async tensor copies on Apple Silicon; reported **up to 2× faster MoE offload** (a 128-token `gpt-oss-20b` run with `-cmoe` transferred 106.3 GiB of expert weights via thousands of blit calls). [#34165](https://github.com/ggml-org/llama.cpp/pull/34165)
- **Vulkan small im2col rows** (PR #34171): workgroup covers 512 consecutive output-row values when `IC*KH*KW < 512`, improving qwen4exp PLE conv (IC*KH*KW=4). [#34171](https://github.com/ggml-org/llama.cpp/pull/34171)
- **Vulkan cm2 matmul partial tile row** (PR #34141): starts the partial last tile row at `M - BM` to avoid the slow clamped A-load path; MUL_MAT_ID gets the same bound in its store callback. [#34141](https://github.com/ggml-org/llama.cpp/pull/34141)
- **Vulkan topk_moe expert selection** (PR #33170, closed): compile-time bound keeps `probs[]`/`selection_probs[]` in registers, drops per-iteration validity checks via `-INFINITY` sentinels. [#33170](https://github.com/ggml-org/llama.cpp/pull/33170)
- **CPU MUL_MAT chunking fix** (b13090): rounds chunk size up to even when `MUL_MAT` falls back to one chunk per thread (NUMA / <4 chunks per thread), so odd `dr0/dr1` no longer defeat the even-range fast path. [#33541](https://github.com/ggml-org/llama.cpp/pull/33541)
- **CUDA GDN fusion** (b13088): fuses conv-state CONCAT/store and prologue chains for gated delta net layers (Qwen3.5/3.6, Qwen4, qwen4exp). [#33868](https://github.com/ggml-org/llama.cpp/pull/33868)
- **Async state-restore upload** (PR #34166): file state restores now read into pinned buffers and upload asynchronously where tensors support it. [#34166](https://github.com/ggml-org/llama.cpp/pull/34166)
- **Vulkan on-demand shader compilation** (PR #33639): bundles a pinned shaderc into ggml-vulkan, ending reliance on wildly varying system shaderc versions. [#33639](https://github.com/ggml-org/llama.cpp/pull/33639)
- **ggml-alloc view-parent reuse** (b13083): fixes a dead branch that treated every view parent as external; enables in-place reuse. [#34030](https://github.com/ggml-org/llama.cpp/pull/34030)

## 5. Stability & Regressions

Ranked by severity:

1. **CUDA illegal memory access with draft-MTP depth ≥ 2 on Qwen4-35B-A3B (qwen4exp)** — [#33673](https://github.com/ggml-org/llama.cpp/issues/33673), open, 10 comments. MTP replay path; no fix PR referenced.
2. **RAM-backed prompt cache cross-contamination** — `--cache-ram` / `--cache-idle-slots` can restore content from an unrelated finished conversation into a fresh slot under concurrent load ([#27148](https://github.com/ggml-org/llama.cpp/issues/27148)). Silent correctness/leak-adjacent issue for multi-tenant servers; still open.
3. **Metal garbage output on granite-4.0-1b at ≥24-token prompts** — [#33854](https://github.com/ggml-org/llama.cpp/issues/33854); block 3 on GPU is the trigger. **Fix PR exists**: #34154 keeps `ffn_down` at F32 for dense Granite with `embedding_scale>2` and closes the issue. [#34154](https://github.com/ggml-org/llama.cpp/pull/34154)
4. **Vulkan coopmat garbage on RX 9070 XT (gfx1201) with Adrenalin 26.11.2** — [#34131](https://github.com/ggml-org/llama.cpp/issues/34131), closed; `GGML_VK_DISABLE_COOPMAT=1` is the workaround.
5. **SYCL F16 NaN on dense Qwen3.8-27B Q4_K_M** since #29107 (IQ3 code reorder); fused GEMM off masks it — [#30892](https://github.com/ggml-org/llama.cpp/issues/30892), closed as stale. Intel Arc Pro B70.
6. **SYCL RMS_NORM launch failure `UR_RESULT_ERROR_UNSUPPORTED_FEATURE` on Arc Pro B60** — [#30301](https://github.com/ggml-org/llama.cpp/issues/30301), open, 16 comments.
7. **Vulkan `ErrorDeviceLost` on RX 7900 XTX** — [#30010](https://github.com/ggml-org/llama.cpp/issues/30010), open, 20 comments.
8. **`--cache-ram` evicts mmap'd `--n-cpu-moe` experts on RAM-tight machines**, request latency seconds→minutes — [#33970](https://github.com/ggml-org/llama.cpp/issues/33970), now closed.
9. **CUDA MMVQ fractional IQ sub-block sums** (PR #34170): integer division dropped remainders, turning an exact IQ2_XXS dot product of -0.375 into 0; fix in review. [#34170](https://github.com/ggml-org/llama.cpp/pull/34170)
10. **Vulkan Strix Halo (APU)**: idle weights evicted from device-local memory within ~1.5 s; ping keep-alive ineffective — [#32124](https://github.com/ggml-org/llama.cpp/issues/32124), open.
11. **Hexagon qf32 branch PHI miscompile** in `hvx_copy_f32_f16_loop_body` with HEXAGON_Tools 21.0.04 — b13085 works around it. [#34016](https://github.com/ggml-org/llama.cpp/pull/34016)
12. **Server `--ignore-eos` semantics** (PR #34168): per-request `logit_bias` previously dropped the EOG ban, and `"ignore_eos": false` kept it, causing 400s when adding grammars. Fix in review. [#34168](https://github.com/ggml-org/llama.cpp/pull/34168)
13. **Server batch-view offset not propagated to `ctx_dft`** in `update_slots()` — [#24840](https://github.com/ggml-org/llama.cpp/issues/24840), open.
14. **MCP stdio server deadlock** on tool-call payloads above ~1–5 KB (Windows) — [#28723](https://github.com/ggml-org/llama.cpp/issues/28723), open.
15. **`--models-dir` + `--host 0.0.0.0`** server startup failure — [#17862](https://github.com/ggml-org/llama.cpp/issues/17862), closed.
16. **mxfp4 tensors defaulting to nvfp4 activations** — [#32683](https://github.com/ggml-org/llama.cpp/issues/32683), open.
17. **Qwen4-35B-A3B greedy output depends on prompt batch split** (chat vs completion endpoint divergence) — [#33751](https://github.com/ggml-org/llama.cpp/issues/33751), open.
18. **WebUI**: editing an assistant message duplicates the reasoning block and corrupts stored content — [#23622](https://github.com/ggml-org/llama.cpp/issues/23622), open.

## 6. What This Means for Application Developers

- **MoE serving is where the momentum is.** Both the graph-side cache lookup (#33963) and the MUL_MAT_ID expert-bank specialization (#34173) target the same bottleneck: small-batch MoE decode where per-layer host synchronization dominates. If you serve qwen4exp/Qwen4-class MoE models with `-cmoe`, expect meaningful decode latency improvements as these land — the Metal unified-memory fix alone (#34165) claims up to 2× for expert offload.
- **Long-context QSA models become practical.** `LLAMA_KV_MMAP_DIR` (#34174) lets you exceed device memory for QSA K/V, trading throughput for capacity. Useful if you're hitting hard context ceilings on single-GPU nodes.
- **Multi-tenant prompt caching needs caution.** #27148 is the one to watch: `--cache-ram` is on by default (8192 MiB) and can serve unrelated conversation content into a fresh slot under concurrency. If you run shared llama-server instances, consider disabling it or isolating instances until fixed.
- **Server operability improved**: stop-while-loading (#33901) and router download progress (#33835) both remove "is it hung?" ambiguity in orchestration layers. The `--ignore-eos` fix (#34168) matters if you combine grammars with per-request `logit_bias`.
- **Backend quality is uneven right now.** Recent SYCL (NaN, RMS_NORM launch), Vulkan-on-AMD (coopmat garbage, device lost, Strix Halo eviction), and CUDA MTP (illegal access) reports cluster on newer hardware/driver combos. Pin your known-good build and keep escapes like `GGML_VK_DISABLE_COOPMAT=1` and `-fa off` in your runbook.
- **IPC/agent plumbing**: the MCP stdio deadlock above ~1–5 KB tool-call payloads (#28723) is still open on Windows — test your agent's tool-call sizes before shipping.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-09

## Today's Highlights
A high-volume optimization day: contributor `0X11Dynamic` landed a cluster of PRs fixing quadratic hot paths in streaming tool calls, `/api/tags`, `/api/generate`, and tokenizer loading — directly mirroring three self-filed issues. On the MLX side, `dhiltgen` and `jaingaurav` pushed Qwen4 custom Metal kernels, batched DFlash2 serving, and multiple GPU-robustness fixes. Meanwhile, AMD Strix Halo VRAM detection and inkling-2-mini memory-fitting regressions continue to dominate the bug queue.

## Releases & Breaking Changes
No new releases in the last 24h.

Two regression-adjacent items worth flagging:
- `gpt-oss` models fail to load since 0.40.19 with `unknown model architecture: 'gptoss'` on Apple Silicon — issue now [CLOSED](https://github.com/ollama/ollama/issues/20267), but confirm the fix in your deployed version.
- `/api/generate` re-tokenizes prompt + full response on every request to fill the deprecated `context` field — [Issue #20298](https://github.com/ollama/ollama/issues/20298).

## New Model & Hardware Support
- **Qwen4 Metal kernels + DFlash2 serving** — custom Metal kernels for hyper-connection glue, MoE routing/experts, MXFP8 small-row projections, shared expert, QSA sparse attention, and streamed PLE rows: [PR #20296](https://github.com/ollama/ollama/pull/20296).
- **Constrained tool calls for MLX models** — extends xgrammar integration to local MLX models, with fallback on setup failure: [PR #20256](https://github.com/ollama/ollama/pull/20256).
- **inkling2 two-stage head** — batched verification + DFlash2 drafts up to 4 requests / 32 rows now use 4-bit GEMM head instead of BF16 fallback: [PR #20294](https://github.com/ollama/ollama/pull/20294).
- Intel OpenVINO inference support remains an open, highly-upvoted request (👍 95): [Issue #2169](https://github.com/ollama/ollama/issues/2169).

## Performance & Optimization
- **Quadratic streaming tool-call parsing fixed** — incremental scan in `tools.Parser` and qwen3coder parser: [PR #20307](https://github.com/ollama/ollama/pull/20307); `strings.Builder` for llama-server tool-call accumulator: [PR #20306](https://github.com/ollama/ollama/pull/20306).
- **Streaming response string concat → `strings.Builder`** in Responses stream converter: [PR #20305](https://github.com/ollama/ollama/pull/20305).
- **`/api/tags` row caching** — reuse previous listing when manifest unchanged: [PR #20302](https://github.com/ollama/ollama/pull/20302) (fixes [Issue #20300](https://github.com/ollama/ollama/issues/20300)).
- **Binary-search chat truncation** — replaces per-message re-tokenize loop (up to 93 `/tokenize` calls in a 100-msg history at num_ctx 4096): [PR #20301](https://github.com/ollama/ollama/pull/20301) (fixes [Issue #20299](https://github.com/ollama/ollama/issues/20299)).
- **GGUF array-string skip without allocation**, **mlx `FromValues` single-memmove copy**, and **go test 72s → 15s**: [PR #20303](https://github.com/ollama/ollama/pull/20303), [PR #20304](https://github.com/ollama/ollama/pull/20304), [PR #20259](https://github.com/ollama/ollama/pull/20259).
- **Speculative decoding measurements** on qwen4:35b-a3b / RTX 4070 Ti SUPER 16GB: `draft_num_predict 2` decodes 27% faster (code) / 13% (chat) vs MTP off; packaged config ties on code, 17% slower on chat, up to 32% slower on first-seen prompts: [Issue #20187](https://github.com/ollama/ollama/issues/20187).

## Stability & Regressions
Ranked by severity:
1. **Windows + ROCm GPU hang / TDR / BSOD** with speculative decoding and num_ctx ≥ 128k on Strix Halo gfx1151; runner exits `0xc0000409`: [Issue #20292](https://github.com/ollama/ollama/issues/20292). No fix PR yet.
2. **`gpt-oss` load failure since 0.40.19** on Apple Silicon ([Issue #20267](https://github.com/ollama/ollama/issues/20267), CLOSED) — confirm local resolution.
3. **AMD Strix Halo VRAM detection regression** in containerized 0.30+ (shows 2GB instead of full system memory): [Issue #16462](https://github.com/ollama/ollama/issues/16462); fix in flight: [PR #19670](https://github.com/ollama/ollama/pull/19670).
4. **MLX GPU command buffer panic on watchdog interruption** — every in-flight request died: [PR #20291](https://github.com/ollama/ollama/pull/20291) recovers interrupted buffers. Related: Metal tensor-op kernel build failure panic → [PR #20280](https://github.com/ollama/ollama/pull/20280).
5. **inkling-2-mini CUDA OOM on 16GB GPUs** — memory fitter ignores DFlash draft (~1.63GB) and vision projector (612MB): [Issue #20166](https://github.com/ollama/ollama/issues/20166). MLX counterpart on 32GB Macs: [Issue #20177](https://github.com/ollama/ollama/issues/20177).
6. **phi4-mini malformed tool-call JSON** (missing `}` / `,`) in multi-turn history: [Issue #19997](https://github.com/ollama/ollama/issues/19997); fix PR: [PR #20297](https://github.com/ollama/ollama/pull/20297).
7. **ministral-3:3b tool parser HTTP 500** on tab-indented code: [Issue #20266](https://github.com/ollama/ollama/issues/20266).
8. **KV cache invalidation on `think` level change** (qwen4 35b): [Issue #20253](https://github.com/ollama/ollama/issues/20253).
9. **Registry malformed `WWW-Authenticate` panic** (slice OOB / DoS): [Issue #17034](https://github.com/ollama/ollama/issues/17034), CLOSED.
10. **Qwen4 512MiB overhead causing 33.4 GiB requirement failure** on 36GB Macs: [Issue #20295](https://github.com/ollama/ollama/issues/20295).

## What This Means for Application Developers
- **Agent / coding-tool builders:** streaming tool-call performance was pathological for large payloads (whole-file writes); the [PR #20307](https://github.com/ollama/ollama/pull/20307) / [#20306](https://github.com/ollama/ollama/pull/20306) / [#20305](https://github.com/ollama/ollama/pull/20305) trio should meaningfully cut tail latency on long generations once merged.
- **High-throughput serving:** `/api/tags` and chat-truncation costs are being addressed; if you poll `/api/tags` for model discovery, expect reduced CPU/IO per call. New `size_cache` field in `/api/ps` ([PR #20150](https://github.com/ollama/ollama/pull/20150)) enables accurate memory reporting per model.
- **Long-context agents on AMD Windows / Strix Halo:** avoid speculative decoding + 128k context until #20292 is resolved; expect TDR / BSOD.
- **macOS / MLX users:** stability improvements for GPU watchdog and kernel build failures are landing; also note the image-decode DoS hardening ([PR #20293](https://github.com/ollama/ollama/pull/20293)) rejects images over 8192×8192.
- **Tool-calling correctness:** phi4-mini and ministral-3 remain fragile with tab-indented content / multi-turn history; validate parser output in your agent loop or prefer models with constrained tool calling (MLX constraint support now landing).
- **Monitoring:** Prometheus `/metrics` endpoint remains unmerged after 2+ years ([Issue #3144](https://github.com/ollama/ollama/issues/3144), 👍 121) — plan external scraping accordingly.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-09

## 1. Today's Highlights

LiteLLM tagged **v1.113.0** and a new **LTS patch v1.108.28** with cosign-verified images now the documented install path. The most consequential work in flight is a **revert of the budget scopes feature ([#57405](https://github.com/BerriAI/litellm/pull/57405))** because its migration breaks rolling upgrades from v1.112/v1.113 — old pods can no longer write daily team spend once the new schema is applied. Alongside that, a cluster of DB/guardrail correctness fixes ([#57412](https://github.com/BerriAI/litellm/pull/57412), [#57424](https://github.com/BerriAI/litellm/pull/57424)) and a new Gateway Chat/Artifacts surface ([#57323](https://github.com/BerriAI/litellm/pull/57323), [#57337](https://github.com/BerriAI/litellm/pull/57337)) show continued investment in both the Rust gateway path and on-prem data-plane features.

## 2. Releases & Breaking Changes

- **v1.113.0** and **v1.108.28 (LTS)** released. The `lts` image tag now tracks the newest LTS patch — pin `ghcr.io/berriai/litellm:lts` for production if you want LTS semantics. ([releases](https://github.com/BerriAI/litellm/releases))
- **⚠️ Budget scopes revert — [PR #57405](https://github.com/BerriAI/litellm/pull/57405) (open).** Removes the budget scopes feature (introduced in #55775 and follow-ups) and restores the daily team spend key. Rationale: a DB that ran the budget scopes migration cannot accept daily team spend writes from older releases, so **rolling upgrades from v1.112/v1.113 lose team spend accounting while old pods are still running**. If you are on a canary/rolling deploy, hold or plan a coordinated cutover. This is a breaking change against the current `main`.
- **Stored `litellm_params` preservation — [PR #57412](https://github.com/BerriAI/litellm/pull/57412) (open, breaking).** Fixes the legacy `POST /model/update` silently dropping `guardrails`, `policies`, `request_timeout`, `cooldown_time`, `thinking`, etc. when the request body didn't mention them (tracked as issue [#48407](https://github.com/BerriAI/litellm/issues/48407)). Behavior change: updates are now merge-style rather than replace-style for these keys.

## 3. New Model & Hardware Support

- **Kimchi as an `openai_like` JSON provider — [PR #43813](https://github.com/BerriAI/litellm/pull/43813) (open).** Adds a JSON-configured entry so gateway users can route traffic to Kimchi without a code-level provider integration.
- **AWS SES v2 as a native email provider — [PR #57208](https://github.com/BerriAI/litellm/pull/57208) (open).** `SESEmailLogger` calls SES v2 `SendEmail` via boto3, letting operators on AWS reuse the IAM role already used for Bedrock for invite/budget-alert mail — no separate SMTP credentials. Closes [#57123](https://github.com/BerriAI/litellm/issues/57123).

## 4. Performance & Optimization

- **OTLP push metrics with delta temporality — [PR #57416](https://github.com/BerriAI/litellm/pull/57416) (open).** The proxy can push operational metrics (requests, spend, tokens, latency, budgets, rate limits, deployment health, cache, fallbacks, managed batches) to any OTLP receiver (OTel Collector, Datadog Agent) instead of being scraped. Notably framed for **two-or-more-worker deployments** where scrape targets are awkward — this is a real observability win for horizontally scaled gateways.
- **Cost path refactors (no billing change) — [PR #57383](https://github.com/BerriAI/litellm/pull/57383), [PR #57394](https://github.com/BerriAI/litellm/pull/57394) (open).** Cost resolution consolidated into one frozen request object; `cost/shared/utils.py` split from 1,523 lines into seven concern-named files. Function bodies unchanged — pure maintainability, but it touches the hottest code path, so watch for subtle regressions.
- **FIPS-mode correctness for AWS signing — [PR #57376](https://github.com/BerriAI/litellm/pull/57376), [PR #57378](https://github.com/BerriAI/litellm/pull/57378) (open).** In `fips_mode`, SigV4 HMACs for Bedrock `/v1/messages`, `s3_v2` log uploads, Secrets Manager reads, and botocore-signed requests were being computed **outside** the AWS-LC FIPS module. Both PRs move HMAC into the FIPS provider's HMAC service. Comma note: aws-sigv4 1.7.0 (released same day) added the required injection point.

## 5. Stability & Regressions

Ranked by severity:

1. **🔴 Team spend lost on rolling upgrade (budget scopes migration)** — [#57405](https://github.com/BerriAI/litellm/pull/57405). Fix PR open; revert is the proposed remedy. Affects anyone mid-rollout across v1.112 ↔ v1.113.
2. **🟠 DB guardrails silently inactive after restart — [#55486](https://github.com/BerriAI/litellm/issues/55486) (closed).** Guardrails created via Admin UI (`guardrail_definition_location="db"`) stop executing with **no warning log** when models come from `config.yaml` / `store_model_in_db=false`. Silent security degradation. Follow-on work in [#57424](https://github.com/BerriAI/litellm/pull/57424).
3. **🟠 Unmanaged batch re-billing — [#56838](https://github.com/BerriAI/litellm/issues/56838) (closed).** With `general_settings.track_unmanaged_batch_cost` on, the `CheckBatchCost` poller billed on every retrieve after the first — a client polling 10× produced 11 spend rows.
4. **🟠 Guardrail/passthrough path escapes — [PR #57396](https://github.com/BerriAI/litellm/pull/57396), [PR #57188](https://github.com/BerriAI/litellm/pull/57188) (open).** `allowed_passthrough_routes`/`denied_passthrough_routes` could be bypassed via double percent-encoded `..` or backslash separators (gateway checks the forwarded path, upstream decodes differently); and URL-path/query `model` on Azure-style, Google `generate-content`, and image routes was not checked against key/JWT allowed-model lists. Fix PRs exist.
5. **🟡 Anthropic advisor token mispricing — [#57059](https://github.com/BerriAI/litellm/issues/57059) (closed).** `AnthropicConfig.calculate_usage` counted `advisor_message` iterations as executor tokens and priced them at executor rates when `advisor_20260301` is used.
6. **🟡 Gemini 503-wrapping-429 misclassified as 503 — [#57133](https://github.com/BerriAI/litellm/issues/57133) (open).** Streamed error bodies reach exception mapping as `bytes`, so JSON body checks fail; a 503 with `"code": 429` misses 429-specific handling (retry/fallback semantics).
7. **🟡 Image settings dropped from cache key — [#56856](https://github.com/BerriAI/litellm/issues/56856) (closed).** `ModelParamHelper.get_all_llm_api_params()` has no image gen/edit fields, so `quality`, `size`, Gemini `imageConfig` are ignored by the response cache key — potential cross-parameter cache collisions.
8. **🟡 Streaming TPM counter never increments — [#40292](https://github.com/BerriAI/litellm/issues/40292) (open, stale).** `model_id` empty in streaming callbacks → rate limiting under-counts streaming traffic.
9. **🟡 Client disconnect before first chunk writes no spend log — [#56851](https://github.com/BerriAI/litellm/issues/56851) (closed).** Proxy returns 499 but skips the spend row — under-billing long-TTFT workloads.
10. **🟡 Responses→Chat bridge final chunk missing `delta.role` — [#56949](https://github.com/BerriAI/litellm/issues/56949) (open).** Breaks strict OpenAI-SDK-compatible clients on empty-content streams.
11. **🟡 Provider param mismatches — [#57390](https://github.com/BerriAI/litellm/issues/57390) (watsonx rejects documented `max_completion_tokens`/`logit_bias`), [#57386](https://github.com/BerriAI/litellm/issues/57386) (AI21 rejects documented `top_p`). With `drop_params=True` these silently no-op instead of erroring.
12. **🟡 Provider base URL / polling bugs — [#56698](https://github.com/BerriAI/litellm/issues/56698)** (Hyperbolic default `api.hyperbolic.xyz` decommissioned → 404), **[#56728](https://github.com/BerriAI/litellm/issues/56728)/[#56731](https://github.com/BerriAI/litellm/issues/56731)** (RunwayML submits to configured `api_base` but polls tasks on hardcoded `api.dev.runwayml.com`). Both closed.
13. **🟡 Claude Code auto-mode vs Copilot — [#57184](https://github.com/BerriAI/litellm/issues/57184) (open).** Proxy forwards `safeguards`/beta to Copilot's `/v1/messages`, which 400s on the field and returns no `safeguard_results` without it — no graceful degradation path today.
14. **🟡 `encrypted_content_affinity` gap — [#40364](https://github.com/BerriAI/litellm/issues/40364) (open, stale).** Multi-turn requests with `reasoning_items` bridged Chat→Responses get routed to the wrong deployment → 400 `invalid_encrypted_content`.

Also noted: security advisory [GHSA-25vv-r7q9-vgfc](https://github.com/BerriAI/litellm/security/advisories/GHSA-25vv-r7q9-vgfc) was reported a month+ ago with no response per [#39283](https://github.com/BerriAI/litellm/issues/39283) (closed/stale) — worth tracking if you run public-facing proxies.

## 6. What This Means for Application Developers

- **Pin deliberately and stage your DB upgrade.** The budget scopes revert means v1.112/v1.113 ↔ older releases are not safely mixed during rollout. If you use team budgets in a multi-pod deployment, either coordinate a single-step cutover or wait for #57405 to land before upgrading. Use the `lts` tag if you want to stay off this moving target.
- **Audit your guardrail wiring.** The silent-DB-guardrail bug ([#55486](https://github.com/BerriAI/litellm/issues/55486)) combined with the `POST /model/update` param-drop bug ([#48407](https://github.com/BerriAI/litellm/issues/48407)) means guardrail configuration can be quietly lost through two independent paths. Verify post-restart behavior and wait for #57412 before editing models via the legacy endpoint.
- **If you bill or meter on LiteLLM, re-check your numbers.** Three separate spend-accounting bugs surfaced today (batch re-billing #56838, advisor token pricing #57059, 499 disconnect #56851). Reconcile recent spend logs against upstream provider invoices, especially if you use the batches API or Anthropic advisor tooling.
- **Streaming is the weak path.** TPM counters, response-cache keys, error classification, and final-chunk shape all have streaming-specific gaps. If you run rate limits or caching policies, test with streamed requests, not just non-streaming.
- **Route-scoping is not a security boundary you should rely on naively.** The passthrough/al lowed-model bypass fixes (#57396, #57188) mean current releases can let a key step outside its allowlists. Until merged, treat `allowed_passthrough_routes` as defense-in-depth, not a control.
- **Useful new capabilities to watch:** Gateway-hosted Artifacts over MCP ([#57337](https://github.com/BerriAI/litellm/pull/57337)) and persistent Gateway Chat with an AI-SDK-compatible API ([#57323](https://github.com/BerriAI/litellm/pull/57323)) — both aimed at teams that want on-prem/air-gapped conversation and artifact hosting without standing up a separate service.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-09

## 1. Today's Highlights

Unsloth shipped **v0.1.931-beta**, refreshing all Qwen4-35B-A3B GGUFs with updated MTP weights for 3-token speculative drafting on NVIDIA and AMD GPUs, alongside improvements to GPU residency in Auto mode. On the fix side, distributor Daniel Han landed a large batch of tensor-parallel, ROCm gfx12, and GGUF packing PRs (including a fix for the R9700 LoRA gradient corruption). However, the 0.1.930-beta line is generating regression reports on Qwen4-35B-A3B and Qwen3-235B-A22B, plus a Vulkan crash on Strix Halo.

## 2. Releases & Breaking Changes

- **v0.1.931-beta — Qwen4 MTP Update** — All `unsloth/Qwen4-35B-A3B-GGUF` files re-uploaded with new MTP layer; 3-token draft on NVIDIA/AMD; better GPU residency in Auto. Users on 0.1.929/0.1.930 should upgrade given the 0.1.930 regressions below. ([HF: Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF))
- **Transformers 5.18 install conflict** — `pip install unsloth transformers==5.18.0` fails despite `pyproject.toml` upper bound on `main`; the pip git branch lags. ([#22264](https://github.com/unslothai/unsloth/issues/22264))
- **Inkling 2 loader errors** — Models fail to load on `transformers==5.18.0` with a generic "not supported yet" error; a PR names the required minimum (5.24.0). ([PR #22223](https://github.com/unslothai/unsloth/pull/22223))
- **`SFTConfig.pad_to_multiple_of` silently dropped** with padded batches in unsloth-zoo 2026.11.12 / main — closed, but verify before relying on it. ([#19567](https://github.com/unslothai/unsloth/issues/19567))

## 3. New Model & Hardware Support

- **Qwen4-35B-A3B MTP refresh** — New MTP layer in GGUF releases, 3-token speculative draft; full details in release notes above.
- **AMD ROCm gfx12 (RDNA4) LoRA fix** — PR pads the K tail of LoRA weight-gradient GEMMs for gfx1201 (R9700) and gfx1200 (RX 9060 XT), addressing garbage/inf grads and memory access faults. ([PR #22339](https://github.com/unslothai/unsloth/pull/22339), fixes [#22051](https://github.com/unslothai/unsloth/issues/22051))
- **GGUF int8 LoRA base expanded** — Opt-in int8 for LoRA bases outside fused kernels, Auto-enabled on sm_75. ([PR #22267](https://github.com/unslothai/unsloth/pull/22267))
- **NF4 storage for frozen untied embeddings** — `UNSLOTH_NF4_EMBEDDING=1` stores frozen extra token tables in NF4; relevant for Gemma-4 E2B/E4B (~4.4 GiB bf16 embedding table). ([PR #22255](https://github.com/unslothai/unsloth/pull/22255))
- **Muon Gram-space Newton-Schulz (CUDA)** — `UNSLOTH_MUON_GRAM_NS=1` opt-in for wide MLP stacks. ([PR #22259](https://github.com/unslothai/unsloth/pull/22259))
- **Strata engine still Linux-only** — Windows x64 ROCm managed Strata remains unsupported. ([#21388](https://github.com/unslothai/unsloth/issues/21388))

## 4. Performance & Optimization

- **Tensor parallel adapter gathers coalesced** — One `all_gather` replaces per-tensor gathers; a 36-layer LoRA-on-7-projections case drops from 504 collectives to 1. ([PR #22269](https://github.com/unslothai/unsloth/pull/22269))
- **Vocab-parallel DPO scoring** — RL log-probs and entropy scored on each rank's vocab slice under `UNSLOTH_TP_VOCAB_PARALLEL=1`; follow-up to #22266 fixes DPO route scoring full logits. ([PR #22292](https://github.com/unslothai/unsloth/pull/22292), [PR #22266](https://github.com/unslothai/unsloth/pull/22266))
- **Multi-GPU GGUF device map fix** — Packed GGUF layers now sized at GGUF bytes when planning device maps; a GGUF LoRA run on Kaggle T4x2 that refused to load with `unsloth_balanced` should now fit. ([PR #22277](https://github.com/unslothai/unsloth/pull/22277))
- **NVFP4 QAT amax caching** — Weight amax cached across optimizer steps, eliminating a second read of every trainable weight per fake quantization. ([PR #22284](https://github.com/unslothai/unsloth/pull/22284))
- **Packed GGUF `offload_layers` default** — Oversized packed GGUF loads now default to `offload_layers = "auto"` instead of OOM at load/first train step. ([PR #22330](https://github.com/unslothai/unsloth/pull/22330))
- **Multi-GPU Windows decode regression** — Reported ~7–9 tok/s vs ~90–110 expected when GGUF MoE is split by layer; GPUs stuck in P8 (210/405 MHz). Likely platform-side, but tracked here. ([#22281](https://github.com/unslothai/unsloth/issues/22281))
- **PolyStrata hybrid MoE** — Community comparison against stock Unsloth on Qwen4-35B-A3B / RTX 5070 Ti; see issue for numbers. ([#22192](https://github.com/unslothai/unsloth/issues/22192))

## 5. Stability & Regressions (ranked)

1. **HIGH — Qwen4-35B-A3B garbage output + 905k ctx miscalc** on v0.1.930-beta / llama.cpp b13042 with `--moe-cache-mib auto` on 16 GB GPU. Reproducible regression from 0.1.929. ([#22062](https://github.com/unslothai/unsloth/issues/22062))
2. **HIGH — Qwen3-235B-A22B fails to load** on 0.1.930-beta; backend killed as "unresponsive" at 262K ctx despite working on prior version. ([#22198](https://github.com/unslothai/unsloth/issues/22198))
3. **HIGH — Vulkan crash on Strix Halo (gfx1151)** — Studio 2026.12.4 injects `--spec-draft-type-k q8_0`, causing mid-generation `0xC0000005`. ([#22180](https://github.com/unslothai/unsloth/issues/22180))
4. **MED — R9700 LoRA training memory fault** with `lora_dropout > 0`; fixed by [PR #22339](https://github.com/unslothai/unsloth/pull/22339). ([#22051](https://github.com/unslothai/unsloth/issues/22051))
5. **MED — Unload → reload fails with 409 Conflict** until app restart (closed). ([#22178](https://github.com/unslothai/unsloth/issues/22178))
6. **MED — Auto-retry missing for OpenRouter 502** mid-stream turns. ([#22134](https://github.com/unslothai/unsloth/issues/22134))
7. **MED — Strata fails to load Qwen4-35B-A3B UD-Q4_K_XL GGUF.** ([#22265](https://github.com/unslothai/unsloth/issues/22265))
8. **LOW — Intel Mac .dmg non-functional.** ([#22230](https://github.com/unslothai/unsloth/issues/22230))
9. **LOW — Inkling 2 Mini message-residual checkpoint skipped** when FlexAttention is on. ([#22248](https://github.com/unslothai/unsloth/issues/22248))
10. **LOW — Studio injected-key-in-search-query** risk; fix PR open. ([PR #22278](https://github.com/unslothai/unsloth/pull/22278))

## 6. What This Means for Application Developers

- **Pin to 0.1.929 or 0.1.931 for Qwen4/Qwen3 work.** The 0.1.930-beta line has multiple open, high-severity regressions on Qwen models and Vulkan/Strix Halo. Treat 0.1.930 as a skip.
- **MTP matters for interactive latency.** The 3-token draft on Qwen4-35B-A3B is the most user-visible throughput improvement in this window; re-pull GGUFs to benefit.
- **Tensor-parallel users get meaningful scaling fixes.** Coalesced adapter gathers and vocab-parallel DPO scoring reduce collective storms and close a correctness gap in RL training under sharded `lm_head`. Relevant if you serve/train across multiple GPUs.
- **Memory-constrained fine-tuners have new knobs:** `UNSLOTH_NF4_EMBEDDING=1` (Gemma-4 embeddings), `UNSLOTH_GGUF_LORA_INT8` (broader coverage), `UNSLOTH_MUON_GRAM_NS=1` (wide MLP Muon), auto `offload_layers` on packed GGUF. All opt-in or default-preserving.
- **AMD RDNA4 is now viable for LoRA training** with the gfx12 K-tail padding fix — previously dropout>0 produced corrupted gradients and crashes.
- **Security-adjacent:** review [PR #22278](https://github.com/unslothai/unsloth/pull/22278) if you enable web search in Studio — keys/tokens in pasted errors could leak into public search queries.
- **Watch the transformers version boundary.** If you depend on `unsloth` + a specific `transformers` release, verify installs on `main` vs pip; [#22264](https://github.com/unslothai/unsloth/issues/22264) and [#22223](https://github.com/unslothai/unsloth/pull/22223) show the upper-bound metadata is not yet consistent across branches.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*