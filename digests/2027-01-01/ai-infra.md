# AI Infrastructure Digest 2027-01-01

> Generated: 2027-01-01 01:51 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Ecosystem
**Window:** 24h ending 2027-01-01

---

## 1. Ecosystem Overview

The AI infrastructure stack is in a consolidation-and-maturation phase: no project shipped a major release today except llama.cpp (**v1.3.0**) and Unsloth (**v0.1.945-beta**), while vLLM, SGLang, Ollama, and LiteLLM all concentrated on **correctness, scheduling, and cost-accounting** rather than headline features. The dominant engineering battlegrounds are **KV-cache tiering/offloading** (vLLM slab allocator + snapshots, SGLang HiCache fixes, llama.cpp disk-backed MoE host tier), **disaggregated P/D serving semantics**, and **multimodal/ViT acceleration** via CUDA Graphs. Hardware enablement is fragmenting across AMD (MI455X/gfx1250, Strix Halo), SM103/GB300, Ascend NPU, and consumer Blackwell (SM120) — with SM120 notably broken in SGLang today. Meanwhile, the **local/runtime tier (Ollama, llama.cpp, Unsloth)** is converging on memory-derived context sizing and MoE expert caching, closing the gap with datacenter engines on capability though not throughput. Across all layers, **speculative decoding and tool-calling parsers** are the two most common sources of stability regressions, and **cost-map/cache-token accounting** has become a first-class correctness concern at the gateway layer.

---

## 2. Activity Comparison

| Project | Layer | Issues (24h) | PRs (24h) | Release Status | CI/Stability Signal |
|---|---|---|---|---|---|
| **vLLM** | Serving engine | 105 touched | 500 touched | None (in-flight API work) | 2 silent weight-corruption bugs; MTP crash open |
| **SGLang** | Serving engine | Active (scheduler cluster) | Heavy merge queue | None | **1 broken / 19 flaky / 910 recently fixed** |
| **llama.cpp** | Local runtime | Active (DFlash2/Muse cluster) | Multiple merge snapshots | **v1.3.0** + 5 build snapshots | Multiple CUDA IMA crashes |
| **Ollama** | Local runtime | Active (scheduler/tool-call) | Overhaul cluster | None | 1 critical deadlock, 1 OOM regression |
| **LiteLLM** | Gateway | High (routing/accounting) | Cost-map wave | None | Deferred-stream failover broken |
| **Unsloth** | Training/fine-tune | Regression-heavy | 12+ landed from maintainer | **v0.1.945-beta** | 9 export-cancel tests red on main |

**Read:** vLLM and SGLang carry the highest raw activity (serving engines absorb the most churn). llama.cpp and Unsloth are the only shippers today. LiteLLM's activity is disproportionately **cost-map maintenance** (promo expirations), not architecture.

---

## 3. Model Support Race

| Model / Arch | vLLM | SGLang | llama.cpp | Ollama | Unsloth | LiteLLM |
|---|---|---|---|---|---|---|
| **DeepSeek-V4.1** | — | ✅ MI455X/gfx1250, DSA | — | — | ✅ cross-version load | ✅ spot tier |
| **Qwen4 / Qwen3.6** | ⚠️ (MTP crash) | ⚠️ (spec-decode hang) | ✅ Qwen4-35B-A3B | — | ✅ accel | ✅ Image 3.5 |
| **MoE frontier (2.6T+)** | ✅ **River-1** (2.66T, 1M ctx) | ✅ Kimi-K3 | ✅ Ergo/DFly2 | ✅ MoE expert cache | — | ✅ Kimi-K3.1 |
| **Multimodal / ViT** | ✅ **Molmo 3** (ViT CUDA Graph) | ✅ Diffusion (GB300/Ascend) | ✅ GLM-5.4, MiniCPM-o 5.5 | ⚠️ qwen2vl regressed | ⚠️ Gemma3 GRPO fail | ✅ Replicate Qwen |
| **Grok 5 Beta** | — | — | — | — | — | ✅ cost row |
| **Niche archs** | River-1-Base | Ideogram4, JoyEcho | Aion, Quark, NemoChonk, Granite Docling | — | — | — |

**Ahead:**
- **vLLM** leads on **frontier-scale MoE + native multimodal CUDA Graph** (River-1, Molmo 3).
- **llama.cpp** leads on **breadth** — v1.3.0 added ~8 architectures in one release, plus ternary quant (TQ1_G) and per-layer expert counts.
- **SGLang** leads on **disaggregated/hardware diversity** (AMD MI455X block-FP8, Ascend NPU fused RoPE, SM103 SubBlock).
- **LiteLLM** is the fast-follower — its cost map lags provider launches by hours to days.

---

## 4. Performance Frontier

Concentration of optimization effort by domain:

| Domain | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **KV cache / prefix** | 🔥 **Slab allocator, snapshots, P/D handoff, snapshot-based hybrid** | 🔥 HiCache L3 prefetch fixes | ✅ Sparse-KV offload | — | — |
| **MoE caching** | TP-agnostic offload | — | 🔥 **Disk-backed host tier + auto-fit** | ✅ Expert cache on 1 GPU | ✅ EP=2 GRPO |
| **Batching / CUDA graphs** | ViT CUDA Graph | — | Metal split-K | — | ✅ DPO/KTO CUDA graphs |
| **Quantization kernels** | — | ✅ SM90 W8A8 GEMV, gfx950 DCP8 | ✅ TQ1_G ternary, FP32 tile scales | — | — |
| **Distributed serving** | P/D handoff, KV Connector V2 | DCP-replicated MLA, NIXL fixes | — | — | pp=2/ep=2 |
| **Small-batch decode** | GDN prefill cutoff 4096 | ✅ **SM90 FP8 GEMV M≤16** | Adreno dp4a GEMM | GPU-side sampling (req) | — |

**Frontier summary:**
- **vLLM** = deepest KV-cache architecture work (hybrid models, cross-instance tiering).
- **SGLang** = best small-batch/Hopper decode kernels and AMD/P/D kernel breadth.
- **llama.cpp** = best on-device MoE memory management (disk tier) and quant-variety.
- **Unsloth** = training-side throughput (EP/PP parallelism, lazy row prep, resume memory).

---

## 5. Layer Positioning

| Layer | Projects | Role | Today's Focus |
|---|---|---|---|
| **Datacenter serving engine** | vLLM, SGLang | High-throughput, multi-GPU, P/D-disaggregated inference | KV tiering, hardware enablement, scheduler correctness |
| **Local runtime** | Ollama, llama.cpp | Single-node / consumer GPU; edge & desktop | Memory-derived context, MoE offload, multimodal hardening |
| **Gateway / control plane** | LiteLLM | Multi-provider routing, cost, guardrails, MCP | Cost-map freshness, cache-token accounting, failover correctness |
| **Training / fine-tuning** | Unsloth | LoRA/QLoRA, GRPO, export pipelines | Parallel training speedups, export correctness, Studio UX |

**Boundary notes:**
- vLLM and SGLang compete directly; SGLang is increasingly **AMD-first** whereas vLLM is **NVIDIA-frontier-first**.
- llama.cpp is the substrate beneath **both** Ollama and Unsloth's local modes — its regressions (DFlash2 IMA) propagate upward.
- LiteLLM is the only true **cross-provider abstraction**; it depends on everyone and is depended on by none for correctness.

---

## 6. Trend Signals

**1. KV cache is becoming a tiered storage problem, not a memory problem.**
vLLM (slab allocator, hybrid snapshots, canonical offload), SGLang (HiCache SWA sizing), and llama.cpp (disk-backed MoE tier) are all independently building **multi-tier cache hierarchies** (device → host → disk). *Watch:* cross-instance KV reuse for hybrid/Mamba models is on the cusp of production-trustworthy — this directly changes cost-per-token economics for long-context workloads.

**2. Speculative decoding is the #1 stability liability across the stack.**
MTP crash in vLLM (Qwen3.6-FP8), DFlash2 illegal-access in llama.cpp (Muse Glimmer 1.5), EAGLE hang in SGLang (Ampere), NGRAM non-determinism in SGLang. *For app developers:* disable speculation when diagnosing, prefer `--split-mode layer` over `tensor`, and pin builds per model/hardware combination.

**3. Tool-call parsing and reasoning loops are the new correctness frontier.**
Ollama's numeric precision loss (large integers silently truncated across Go API, DeepSeek V4.1 parser, OpenAI compact replay) and vLLM's Qwen strict-mode doom loop + Nemotron reasoning parser breakage. *Watch:* if you pass database keys / snowflake IDs through tool calls, audit now — Ollama's Go SDK now returns `json.Number`, a breaking type change.

**4. Cache-token accounting is fragmented and unreliable at the gateway.**
LiteLLM drops `cache_creation_tokens` on Responses, reports 0 for Ollama cached reads, and doesn't map `cache_control` → `prompt_cache_breakpoint` on Azure/Bedrock. Combined with cost-map promo expirations, **spend logs are currently untrustworthy for cache-heavy or frontier-model workloads.** *Watch:* reconcile against provider-side usage before billing.

**5. Multimodal/vision is hardening, audio is broken.**
ViT CUDA Graphs (vLLM), SubBlock attention (SGLang), bounded image dims (llama.cpp) advance vision. But Ultravox audio aborts, qwen2vl spatial grounding regressed, Gemma3 GRPO processor fails. *Watch:* treat vision as production-grade, audio as beta.

**6. Hardware diversification is real but rough.**
Same-day progress on AMD MI455X, Ascend NPU, GB300/SM103 — alongside SM120 consumer Blackwell unusable out-of-the-box in SGLang and an unresolved ROCm gfx1201 regression in Ollama on Windows. *Watch:* benchmark backend choice per workload (Strix Halo: HIP wins prefill 2.1×, Vulkan wins decode 1.5×).

**7. Failover and scheduler correctness are quietly broken in critical paths.**
LiteLLM `fetch_stream()` skips cooldown/fallback on Gemini/Vertex; SGLang's `ignore_eos` requests stall on stale `DecodeProjection` checks; Ollama's scheduler deadlocks permanently on eviction-resurrection; Ollama aborts loads on first-client disconnect. *For production agents:* add application-layer retries and pin known-good versions — none of these are fixed-and-shipped today.

**8. The local tier is closing the capability gap.**
Ollama's adaptive context sizing, MoE expert caching, and llama.cpp's disk host tier mean consumer/prosumer hardware can now serve frontier MoE models with viable throughput. *Watch:* the line between "datacenter engine" and "local runtime" is blurring for cost-sensitive agent workloads.

---

**Bottom line for technical decision-makers:** the ecosystem's innovation energy has shifted from *raw throughput* to *memory hierarchy, cache economics, and correctness under speculation*. The risk surface today is dominated by speculative decoding, tool-call integer handling, cache-token accounting, and failover semantics — all of which are *silent* failure modes. Pin versions, validate outputs, and instrument cache/spend reconciliation before trusting any of these stacks in production agents.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2027-01-01

## 1. Today's Highlights

No releases landed in the last 24h, but the tracker surfaces remain very active: 105 issues and 500 PRs were touched. The dominant themes are the **KV cache manager overhaul** (slab allocator, snapshot-based hybrid prefix caching, KV connector API V2, TP-agnostic offloading) and the **ViT full CUDA Graph tracker** for multimodal serving, which now has a concrete model PR (Molmo 3). On the stability side, two silent weight-loading corruption bugs and a FlashInfer MLA backend misconfiguration error are worth attention.

## 2. Releases & Breaking Changes

None in the last 24h. Relevant in-flight API work to track:

- **[KV Connector] Add opt-in KVConnector API V2 with dedicated channel and worker thread** — decouples connector transfers from model execution steps; opt-in for now, but signals a V1→V2 migration path. [PR #75709](https://github.com/vllm-project/vllm/pull/75709)
- **[Feature][KV Connector] Allow per-request KV load failure policies** — adds request-level `"fail"` vs `"recompute"` behavior instead of an engine-wide setting. [PR #76795](https://github.com/vllm-project/vllm/pull/76795)

## 3. New Model & Hardware Support

- **River-1 (River-1-Base)**: 2.66T-param MoE (52.8B active), 1M-token context; native support added because the HF Transformers remote code doesn't use the standard attention interface. [PR #79470](https://github.com/vllm-project/vllm/pull/79470)
- **Molmo 3**: ViT encoder CUDA Graph support for image inputs (video falls back to eager). Part of the multimodal encoder CUDA graph workstream. [PR #79473](https://github.com/vllm-project/vllm/pull/79473) · tracker [Issue #38175](https://github.com/vllm-project/vllm/issues/38175)
- **AMD Ryzen AI Halo (Strix Halo)**: request for upstream CI coverage as an AMD alternative to DGX Spark for agentic workloads. [Issue #66915](https://github.com/vllm-project/vllm/issues/66915)
- **CPU / triton-cpu**: build fix to avoid AVX-512 codegen on hosts lacking AVX-512F (fixes SIGILL on Xen guests). [PR #74007](https://github.com/vllm-project/vllm/pull/74007)

## 4. Performance & Optimization

- **GDN prefill cutoff lowered to 4096** for single-prefill steps: FlashInfer's regular kernel is now chosen below 8,192→4,096 tokens because the chunk-parallel kernel's fixed launch cost dominates in the 4–8k range. [PR #74853](https://github.com/vllm-project/vllm/pull/74853)
- **KV prefix snapshots for hybrid models**: cache attention KV, sliding window, and recurrent state as one unit so a prefix is only evicted when *all* layers can no longer resume it — avoids memory held for unusable partial prefixes. [PR #79260](https://github.com/vllm-project/vllm/pull/79260)
- **P/D handoff: pass last prompt hidden states** instead of recomputing the last prompt token on the decoder. [PR #74410](https://github.com/vllm-project/vllm/pull/74410)
- **Zero-overhead OffloadingConnector** tracking: goal is no measurable impact when idle or on cache miss, preserving throughput and TTFT. [Issue #77160](https://github.com/vllm-project/vllm/issues/77160)
- **Detokenizer quadratic-copy fix**: `BaseIncrementalDetokenizer.update` copies the entire output string per token; PR avoids quadratic frontend CPU cost. [PR #62262](https://github.com/vllm-project/vllm/pull/62262)
- **Batch invariance** feature/performance work continues (121 comments, most-active issue). [Issue #27433](https://github.com/vllm-project/vllm/issues/27433)
- **Live engine reconfiguration** RFC (hot reload / warm restart) to eliminate multi-minute restarts for large models. [Issue #73184](https://github.com/vllm-project/vllm/issues/73184)

## 5. Stability & Regressions

Ranked by severity:

1. **MTP speculative decoding crash (illegal memory access)**, Qwen3.6-27B-FP8, v0.19.1, `num_spec_tokens=5`, long sequences. No fix PR referenced. [Issue #40756](https://github.com/vllm-project/vllm/issues/40756)
2. **Silent weight-loading corruption**: duplicate tensor keys across shards resolved silently, winner disagrees with `weight_map`. [Issue #73786](https://github.com/vllm-project/vllm/issues/73786)
3. **Sharded loader silently truncates oversized tensors** (no warning, unlike undersized case). [Issue #74846](https://github.com/vllm-project/vllm/issues/74846)
4. **FlashInfer + MTP crash on SM121 (DGX Spark)**, Nemotron-3-Super-120B-A12B-NVFP4, GQA=16; Triton backend works. Stale. [Issue #37754](https://github.com/vllm-project/vllm/issues/37754)
5. **`FLASHINFER_MLA_SPARSE` on non-MLA model** fails with `no attribute 'qk_nope_head_dim'` instead of a "backend not supported" error — poor diagnostics, easy misconfiguration. [Issue #79408](https://github.com/vllm-project/vllm/issues/79408)
6. **Reasoning/tool-calling**: Qwen3.* doom loop on strict-mode zero-arg tools (token 197), and `--reasoning-config` breaking the Nemotron v3 parser (`content: null`, uncapped thinking). [Issue #50989](https://github.com/vllm-project/vllm/issues/50989) · [Issue #39103](https://github.com/vllm-project/vllm/issues/39103)
7. **Reasoning loop breaker** PR (opt-in, MRv2) forces the reasoning end sequence on confirmed token cycles. [PR #52677](https://github.com/vllm-project/vllm/pull/52677)

## 6. What This Means for Application Developers

- **Hybrid-model prefix caching is becoming trustworthy.** With snapshot-based caching and canonical-layout offloading (TP/DCP/PP-agnostic), cross-instance KV reuse for Mamba/hybrid architectures is moving from "works sometimes" to a supported tiering story. If you rely on prefix-cache hits for cost/latency, watch [Issues #61886](https://github.com/vllm-project/vllm/issues/61886), [#73859](https://github.com/vllm-project/vllm/issues/73859), [#75715](https://github.com/vllm-project/vllm/issues/75715).
- **Disaggregated P/D serving is getting cleaner semantics**: per-request load-failure policies let you treat required prefill handoffs differently from optional prefix-cache hits — useful if you currently work around engine-wide `fail`/`recompute` settings. [PR #76795](https://github.com/vllm-project/vllm/pull/76795)
- **Multimodal latency should improve** as ViT CUDA Graphs roll out model-by-model; if you serve VLMs with many images per request, this is the tracker to follow. [Issue #38175](https://github.com/vllm-project/vllm/issues/38175)
- **Verify your weight shards if using custom/derived checkpoints.** Two open bugs report silent disagreement between loaded tensors and `weight_map`; validate outputs rather than assuming the loader is correct. [Issue #73786](https://github.com/vllm-project/vllm/issues/73786)
- **Avoid MTP speculative decoding on FP8 Qwen3.6 long-context workloads** until [#40756](https://github.com/vllm-project/vllm/issues/40756) is resolved; on DGX Spark/SM121, prefer Triton attention over FlashInfer with MTP.
- **Tool-calling agents on Qwen**: strict mode with zero-argument tools can degenerate into loops; add client-side repetition guards. For Nemotron v3, avoid `--reasoning-config` for now.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2027-01-01

## 1. Today's Highlights
No new releases landed in the last 24 hours, but the merge queue is heavily focused on **Rust frontend parity fixes** (detokenization, special-token handling) and **AMD/Blackwell hardware enablement** (DeepSeek-V4.1 on gfx1250/MI455X, SM103 SubBlock attention on GB300). A cluster of scheduler-correctness work is active around the new `DecodeProjection` admission path introduced in #56979, with follow-up fixes for `ignore_eos` queue capacity and KV-memory accounting. CI instability remains the dominant operational signal — the flaky-test tracker tops 600 comments and the main CI tracker reports 1 broken / 19 flaky tests as of this morning.

## 2. Releases & Breaking Changes
None — no releases published in the last 24h.

## 3. New Model & Hardware Support
- **AMD gfx1250 (MI455X)**: DeepSeek-V4.1-Flash block-FP8 serving fixed — adds a `per_token_group_quant` path and FP4 indexer kernel for gfx1250. [PR #63442](https://github.com/sgl-project/sglang/pull/63442) (closed/merged)
- **AMD MI355X / Kimi-K3**: non-DSA and DCP-replicated MLA monokernel handoffs, including packed MXFP4 shared-expert weight reads. [PR #63218](https://github.com/sgl-project/sglang/pull/63218)
- **NVIDIA GB300 (SM103)**: SubBlock attention enabled for diffusion models (FlashInfer 0.7.7 CuTe-DSL blk64); also fixes ragged KV tile handling. [PR #61740](https://github.com/sgl-project/sglang/pull/61740)
- **Ascend NPU**: fused Triton fast path for interleaved RoPE across diffusion models (FLUX, Wan, HunyuanVideo); DeepSeek-V4.1 static verify metadata now captured inside NPUGraph on A2/A3. [PR #63396](https://github.com/sgl-project/sglang/pull/63396), [PR #63685](https://github.com/sgl-project/sglang/pull/63685)
- **Diffusion model roadmap**: new model support tracking issue (Ideogram4/JoyEcho landed, omni-dreams open). [Issue #27214](https://github.com/sgl-project/sglang/issues/27214)

## 4. Performance & Optimization
- **Hopper small-batch decode**: new SM90 W8A8 block-32 FP8 GEMV for `M <= 16`, plus K=5120 support in block-128 GEMV — targets layers that previously fell through to under-utilized DeepGEMM at tiny batch sizes. [PR #63350](https://github.com/sgl-project/sglang/pull/63350)
- **AMD gfx950 DCP8 decode (Kimi-K3.1 DSA)**: merges `q_b_proj` and `indexer.wq_b` GEMMs on shared `q_lora` and replaces `torch.bmm` with `mla_v_absorb` where faster. [PR #60241](https://github.com/sgl-project/sglang/pull/60241)
- **Diffusion SP sharding**: sequence-sharding for Ideogram4 attention with 4/8-GPU SP cookbook options; previously full unsharded sequences were passed into USPAttention. [PR #63662](https://github.com/sgl-project/sglang/pull/63662)
- **Diffusion cold start**: `parallel_safetensors` reader now honors key filters, avoiding fallback to the slower mapping reader. [PR #62073](https://github.com/sgl-project/sglang/pull/62073)
- **Grammar decoding**: skips uniform token-mask blocks and writes `-inf` directly for fully-disallowed half-precision blocks. [PR #63596](https://github.com/sgl-project/sglang/pull/63596)
- **Diffusion direct GPU loading**: fp32 DiT checkpoints now load in ~46.5 GiB instead of 94.5 GiB (Wan 2.1 I2V-14B on 80GB card, was OOM). [PR #62016](https://github.com/sgl-project/sglang/pull/62016)

## 5. Stability & Regressions
Ranked by severity:

1. **Scheduler queue closes while KV memory is free** — after #56979, two checks still charge `ignore_eos` requests against `remaining_total` instead of `DecodeProjection`, causing spurious admission stalls. Fix PR open. [Issue #63689](https://github.com/sgl-project/sglang/issues/63689) → [PR #63703](https://github.com/sgl-project/sglang/pull/63703)
2. **CUDA computation corruption** — releasing an auxiliary result during a subsequent `maybe_execute_in_parallel` call can corrupt results. No fix PR yet. [Issue #61703](https://github.com/sgl-project/sglang/issues/61703)
3. **DeepSeek-V4 HiCache SWA host pool mis-sizing** — SWA host pool is derived from the small fixed SWA device pool (362K tokens), so idle prefixes miss the host tier long before the KV host pool fills. [Issue #42548](https://github.com/sgl-project/sglang/issues/42548)
4. **HiCache L3 prefetch eviction** — L3 prefetch hits are evicted before admission under L2 pressure. [Issue #49221](https://github.com/sgl-project/sglang/issues/49221)
5. **SM120 consumer Blackwell unusable out-of-the-box** — RTX 50-series cannot run any model with the CUDA 13 wheel install. [Issue #49209](https://github.com/sgl-project/sglang/issues/49209)
6. **Hybrid Mamba + EAGLE KV sizing error message** — advises raising `--mem-fraction-static` when the Mamba state cache is actually the constraint. [Issue #47830](https://github.com/sgl-project/sglang/issues/47830)
7. **EAGLE speculative decoding hang on Ampere** — Qwen3.8-27B AWQ, TP=2, 2×A2, hangs in `tree_speculative_sampling_target_only` at 100% GPU util / low power. [Issue #35822](https://github.com/sgl-project/sglang/issues/35822)
8. **NGRAM speculative decoding non-determinism** — violates `--enable-deterministic-inference` on Qwen3-0.6B. [Issue #50395](https://github.com/sgl-project/sglang/issues/50395)
9. **Vendored flash_attn regressions** — pre-#3169 32-bit LSE/oaccum offsets (infllm_v2) and missing `_clamp_local_window` (#3173) in `flash_attn/cute`. [Issue #54052](https://github.com/sgl-project/sglang/issues/54052)
10. **Dockerfile Pillow constraint leak** — public Dockerfile can resolve Pillow 13.x despite `pillow<13` declaration. [Issue #50989](https://github.com/sgl-project/sglang/issues/50989)
11. **Rust frontend parity gaps** — `SGLANG_RUST_SERVER=1` drops gpt-oss channel markers during decode and returns HTTP 200 + empty string for out-of-vocabulary `/v1/detokenize` IDs (Python returns 400). Both have fix PRs open. [PR #55688](https://github.com/sgl-project/sglang/pull/55688), [PR #55687](https://github.com/sgl-project/sglang/pull/55687)
12. **NIXL disaggregation** — negative KV indices now rejected before unsigned array conversion (previously wrapped silently on NumPy 2.4.4). Fix PR open. [PR #59851](https://github.com/sgl-project/sglang/pull/59851)

CI health: [Issue #17050](https://github.com/sgl-project/sglang/issues/17050) reports 1 broken / 19 flaky / 910 recently fixed as of 01:25 UTC; flaky-test tracker [#42752](https://github.com/sgl-project/sglang/issues/42752) shows 602 comments.

## 6. What This Means for Application Developers
- **If you're on the Rust frontend**, expect behavioral differences from Python on `/v1/detokenize` error codes and special-token preservation for models like gpt-oss — fixes are in flight but not merged. Validate output formatting before relying on `SGLANG_RUST_SERVER=1` in production.
- **Prioritize auditing `ignore_eos` / fixed-length request paths** if you run high-concurrency prefill-decode serving. The scheduler admission fix (#63689/#63703) is the highest-impact correctness item open today.
- **Multi-tier cache users (HiCache)** should not assume host-tier prefixes will be retained for long idle prefixes on DeepSeek-V4 SWA configurations until #42548 lands; size `--hicache-ratio` conservatively or expect misses.
- **SM120 consumer-GPU users** should pin to a known-good wheel rather than the CUDA 13 install until #49209 is resolved.
- **New hardware paths are maturing**: GB300 diffusion serving, Ascend NPU diffusion RoPE, and MI455X DeepSeek-V4.1 support all moved forward today — good window to start evaluation on these platforms, but expect rough edges given the volume of in-flight AMD/NPU patch activity.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2027-01-01

## 1. Today's Highlights

The project shipped **v1.3.0**, a substantial release headlined by a disk-backed host tier for MoE caching (with warmup and automatic fitting), BF16 activations, and sparse-KV offload — alongside a large batch of new model architectures. On the correctness side, the Vulkan MoE cache is being brought up with dedicated internal ops, and a set of CUDA/Jinja fixes landed. Meanwhile, instability reports cluster around **DFlash2 speculative decoding** and the new **Muse Glimmer 1.5** model, with multiple CUDA illegal-memory-access crashes reported across Windows and Linux builds.

---

## 2. Releases & Breaking Changes

**v1.3.0** — [release](https://github.com/ggml-org/llama.cpp/releases)
- Adds a **disk-backed host tier** to MoE caching, with warmup and automatic fitting.
- **BF16 activations** and **sparse-KV offload** support.
- Broad model support expansion (see §3).

Build snapshots today: **b13876** (SYCL DPAS FA kernel fix, [#36074](https://github.com/ggml-org/llama.cpp/pull/36074)), **b13875** (Jinja `le`/comparison aliases, [#36435](https://github.com/ggml-org/llama.cpp/pull/36435)), **b13874** (Vulkan Xe2 int8 coopmat constant, [#36405](https://github.com/ggml-org/llama.cpp/pull/36405)), **b13871** (mtmd image dimension bounding, [#35120](https://github.com/ggml-org/llama.cpp/pull/35120)), **b13870** (Vulkan MoE cache ops, [#34984](https://github.com/ggml-org/llama.cpp/pull/34984)).

No API/config breaking changes noted; the release is additive. Note the **Jinja template engine** is receiving ongoing correctness fixes (see §5) that may subtly change chat-template rendering.

---

## 3. New Model & Hardware Support

**New architectures in v1.3.0:** Aion Instruct, Quark, Mistral NemoChonk Nano/Flash, GLM-5.4, MiniCPM-o 5.5, Granite Docling V2, Glimmer 1.5, HY4 Flash DFly2.

- **DFly2 with quantized KV cache + mmproj** — speculative decoding now allowed with quantized KV; sparse HY4 Flash layers write MLA keys without Hadamard rotation ([#36345](https://github.com/ggml-org/llama.cpp/pull/36345)).
- **Per-layer expert count (`n_expert_arr`)** for non-uniformly pruned MoE models (Ergo 1.0 Compact) — in progress ([#33735](https://github.com/ggml-org/llama.cpp/pull/33735)).
- **TQ1_G ternary quant** (1.8125 bpw, per-16 2-bit gains) proposed for Loyal Puli 1.5 30B ([#35906](https://github.com/ggml-org/llama.cpp/issues/35906)).
- **Vulkan MoE cache ops** landed as compute shaders ([#34984](https://github.com/ggml-org/llama.cpp/pull/34984)).

---

## 4. Performance & Optimization

- **Vulkan MoE cache** internal ops (assign/fill/book) — foundation for MoE weight caching on Vulkan ([#34984](https://github.com/ggml-org/llama.cpp/pull/34984)).
- **Metal 4 tensor_ops split-K** for underfilled small-M/large-K matmuls, with FP32 reduction ([#36035](https://github.com/ggml-org/llama.cpp/pull/36035)).
- **Adreno OpenCL**: recordable command queue extension for token generation on Adreno 840 — decode is submit-bound (20–30 µs host cost per kernel) ([#34568](https://github.com/ggml-org/llama.cpp/pull/34568)); 2–31 token batches routed to dp4a library GEMM on X1E for speculative decoding ([#36245](https://github.com/ggml-org/llama.cpp/pull/36245)); two-row q4_K GEMV + fused GLU for kernel-library layout ([#35759](https://github.com/ggml-org/llama.cpp/pull/35759)).
- **CUDA Q8_1 tile scales multiplied in FP32** without MMA — fixes FP16 underflow in K-quant block-scale products ([#36369](https://github.com/ggml-org/llama.cpp/pull/36369)).
- **Vulkan mul_mm** keeps f16 accumulators packed across the loop (Renoir iGPU) ([#36461](https://github.com/ggml-org/llama.cpp/pull/36461)).
- **HIP Q6_K MMQ at all batch sizes on RDNA3.5** requested ([#35126](https://github.com/ggml-org/llama.cpp/issues/35126)).
- **Strix Halo backend split** measured: HIP ~2.1× faster at PP (249 vs 116 t/s), Vulkan ~1.5× faster at decode (149 vs 99 t/s) on the same commit ([#34688](https://github.com/ggml-org/llama.cpp/issues/34688)).

---

## 5. Stability & Regressions

Ranked by severity:

1. **CUDA illegal memory access with DFlash2 drafter on large prompts** — Muse Glimmer 1.5 30B + DFlash-2 kills the server mid-prefill (74K–190K tokens); 0/40 faults with drafter off. Reproduced on official Windows builds b13714/b13723 and local Linux ([#36051](https://github.com/ggml-org/llama.cpp/issues/36051)). Related crash on single RTX 4060 Ti following high-acceptance speculation bursts ([#35476](https://github.com/ggml-org/llama.cpp/issues/35476)).
2. **DFlash2 + `--split-mode tensor` GGML_ASSERT crash** in `ggml-backend-meta.cpp`; works with `--split-mode layer` ([#28777](https://github.com/ggml-org/llama.cpp/issues/28777)).
3. **CUDA Xid 13 / illegal access** in `launch_fattn<128,1,8,...>` on sm_89 with `nemotron_h_moe` ([#36037](https://github.com/ggml-org/llama.cpp/issues/36037)).
4. **CPU backend SIGSEGV** in `ggml_vec_dot_f16_f32` / `flash_attn_ext_f16_one_chunk` under load — occurs with FA on **and** off ([#36328](https://github.com/ggml-org/llama.cpp/issues/36328)).
5. **Qwen4-35B-A3B greedy output depends on prompt batch split** — `/v1/chat/completions` diverges from `/completion` ([#33751](https://github.com/ggml-org/llama.cpp/issues/33751)).
6. **Masked-V sign correctness in FA**: Vulkan coopmat1 (RDNA3/3.5) and HIP (gfx1103) output changes by 1 fp16 ulp when a masked KV cell's V is negative ([#34760](https://github.com/ggml-org/llama.cpp/issues/34760), [#34796](https://github.com/ggml-org/llama.cpp/issues/34796)).
7. **mtmd Ultravox audio aborts** — `build_stack` uses `GGML_PAD` requiring power-of-two ([#36403](https://github.com/ggml-org/llama.cpp/issues/36403)).
8. **Q2_0 quantization ignores imatrix**, never emits q=3 or negative scales; zeroes 79–92% of weights ([#34834](https://github.com/ggml-org/llama.cpp/issues/34834)).
9. **Windows ROCm 10.0 zips missing ROCm libraries** → silent CPU fallback ([#33039](https://github.com/ggml-org/llama.cpp/issues/33039)).
10. **Server checkpoint pruning bug** — erases all checkpoints between oldest and last `checkpoint-min-step` tokens ([#36351](https://github.com/ggml-org/llama.cpp/issues/36351)); a fix retaining spaced checkpoints was opened ([#36415](https://github.com/ggml-org/llama.cpp/pull/36415), closed).

Fix PRs in flight: CUDA GROUP_NORM partial-group fix ([#35738](https://github.com/ggml-org/llama.cpp/pull/35738)), Vulkan ADD/RMS_NORM adjacency ([#35346](https://github.com/ggml-org/llama.cpp/pull/35346)).

---

## 6. What This Means for Application Developers

- **Speculative decoding is the current risk hotspot.** DFlash2 + large prompts + quantized KV or tensor-parallel splits can crash the server. If you rely on speculation, pin to a known-good build, test with `--model-draft` disabled to isolate faults, and prefer `--split-mode layer` over `tensor` for now.
- **MoE caching got a big upgrade** (disk-backed host tier, auto-fit, warmup) — good news for memory-constrained serving of MoE models; validate cold-start latency since warmup behavior changed.
- **Vulkan is becoming first-class for MoE** with the new internal cache ops, but early — expect correctness edge cases on Intel Xe2 and AMD RDNA.
- **Multimodal paths need hardening**: mtmd image dimensions are now bounded (a fix for the unbounded-buffer issue, [#34273](https://github.com/ggml-org/llama.cpp/issues/34273)), but audio (Ultravox) is currently broken and qwen2vl spatial grounding regressed ([#36427](https://github.com/ggml-org/llama.cpp/issues/36427)). Test vision/audio inputs explicitly before shipping.
- **Jinja template correctness is actively changing** — if you depend on strict chat-template semantics (macros, filters, `selectattr`), re-run template tests against b13875+.
- **Backend choice now materially changes throughput**: on Strix Halo, HIP wins on prefill, Vulkan on decode — benchmark both per workload rather than assuming one backend.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2027-01-01

## Today's Highlights
No new releases landed in the last 24h, but the project is in the middle of a significant scheduler and memory-management overhaul: PR #20883 proposes fitting context size to actual free VRAM via llama.cpp's `--fit` flag, with companion work on MoE expert caching (#21038) and safer model loading (#21151). A cluster of fixes also landed for JSON number precision loss in tool calls (#21174, #20970, #20801, #20430), a class of bug that silently corrupted large integer IDs across multiple model parsers. Meanwhile, a high-severity scheduler deadlock (#17408) and a CUDA OOM regression in 0.40.26 (#21117) remain open.

## Releases & Breaking Changes
- **No new releases in the last 24h.**
- **Go SDK breaking change (in merged PR #21174):** tool-call arguments and schema fields are now decoded as `json.Number` instead of `float64`. Callers that type-assert numeric tool arguments will need to update. [PR #21174](https://github.com/ollama/ollama/pull/21174)
- **Docs correction needed:** the Modelfile reference still documents `num_ctx` default as 2048, but the server now selects VRAM-based defaults (4096 / 32768 / 262144 depending on memory tier). [Issue #21144](https://github.com/ollama/ollama/issues/21144)

## New Model & Hardware Support
- **MoE expert caching on constrained GPUs (in review):** PR #21038 automatically caches frequently-used MoE experts on a single discrete Linux CUDA GPU when most of the model lives in RAM, keeping attention on-GPU. No API or Modelfile changes required. [PR #21038](https://github.com/ollama/ollama/pull/21038)
- **Terminal backend:** Witty terminal recognition requested for Kitty graphics protocol support (`TERM=xterm-witty`, `TERM_PROGRAM=witty`). [Issue #21147](https://github.com/ollama/ollama/issues/21147)
- No new model architectures announced today.

## Performance & Optimization
- **Adaptive context sizing (open):** PR #20883 replaces fixed VRAM-tier context defaults (4k/32k/256k) with llama.cpp's `--fit`, selecting the largest context that fits in free memory, with a 4k floor per request (16k when tools are enabled). [PR #20883](https://github.com/ollama/ollama/pull/20883)
- **GPU-side sampling requested:** Issue #21145 asks to enable GPU backend sampling per request for normal `/completion` and `/chat` traffic, avoiding a full-vocab logits copy to CPU every decode step (~151k vocab × 4 bytes × active slots for Qwen3). Currently only enabled for MTP draft paths. [Issue #21145](https://github.com/ollama/ollama/issues/21145)
- **Benchmark parity gap:** `ignore_eos` is missing from Ollama's OpenAI-compatible endpoints, preventing fixed-length output benchmarking like vLLM/llama.cpp offer. [Issue #21109](https://github.com/ollama/ollama/issues/21109)
- **ROCm regression (open, unresolved):** AMD RX 9070 (gfx1201) on Windows 10 dropped from ~53 tok/s on qwen3:14b Q4 (0.24.0) to significantly lower throughput on 0.30.6 with bundled ROCm libraries. [Issue #16624](https://github.com/ollama/ollama/issues/16624)

## Stability & Regressions
Ranked by severity:

1. **Scheduler deadlock (critical, open):** pending load blocks forever in the evict path when the eviction target is resurrected by a concurrent request. Once triggered, *every* load request hangs. Reproduced on 0.31.1, logic unchanged on main. [Issue #17408](https://github.com/ollama/ollama/issues/17408)
2. **CUDA OOM regression in 0.40.26 (high, open):** GLM 5.3 Flash that ran on dual RTX 6000 Pro under 0.40.25 now fails with `ggml-cuda.cu:115: CUDA error`. [Issue #21117](https://github.com/ollama/ollama/issues/21117)
3. **Model load aborted on first client disconnect (high, fix in review):** if the client that initiated the load disconnects, Ollama kills llama-server even when another client is waiting for the same model. PR #21151 tracks live contexts and cancels only when no waiter remains. [Issue #21149](https://github.com/ollama/ollama/issues/21149) → [PR #21151](https://github.com/ollama/ollama/pull/21151)
4. **Numeric precision loss in tool calls (high, largely fixed):** large integers like `9007199254740993` silently became `9007199254740992` across the Go API, DeepSeek V4.1 parser, OpenAI `/v1/responses/compact` replay, and schema `enum`/`default` fields. Multiple merged PRs (#21174, #20970, #20801, #20430) close the class. [Issue #18942](https://github.com/ollama/ollama/issues/18942), [Issue #20452](https://github.com/ollama/ollama/issues/20452)
5. **Vulkan device lost on Intel Arc 130V (medium, closed):** `gemma4:12b` crashed on Lunar Lake iGPU with any GPU offload since 0.40.x; worked on 0.34.4. Marked closed. [Issue #19158](https://github.com/ollama/ollama/issues/19158)
6. **Token repeat abort too aggressive (medium, open):** the 100-identical-token guard in `llm/llama_server.go` misses phrase-level loops yet also cuts off legitimate repetition. [Issue #21164](https://github.com/ollama/ollama/issues/21164)
7. **Empty-response bug on falcon3:10b (low, long-standing):** intermittent empty completions traced to structured output handling. [Issue #8157](https://github.com/ollama/ollama/issues/8157)
8. **Windows update/version banner loop (low, open):** "A newer version is available" persists after a no-op pull even when all layer digests match the registry. [Issue #20554](https://github.com/ollama/ollama/issues/20554)

## What This Means for Application Developers
- **Audit your tool-call ID handling now.** If your agent passes integer IDs (database keys, timestamps in ms, snowflake IDs) through Ollama tool calls, upgrade to a build containing #21174/#20970/#20801 and verify end-to-end. The Go SDK now returns `json.Number` — update any `float64` type assertions.
- **Pin versions if you're on 0.40.26 with multi-GPU CUDA.** The OOM regression (#21117) has no fix PR yet; 0.40.25 is the safer fallback.
- **Long-running agents should watch #21149.** If you run concurrent requests against a cold model, a cancelled client can currently abort a load other requests are waiting on. The fix PR is open.
- **Expect context-length behavior to shift.** Once #20883 lands, effective `num_ctx` will be memory-derived rather than tier-based — do not hardcode assumptions about 4k/32k/256k defaults. The `--fit-ctx` floor of 16k with tools is worth noting for tool-heavy agents.
- **Benchmarking harnesses:** `ignore_eos` is not yet available; fixed-length output comparisons against vLLM/llama.cpp are not directly reproducible on Ollama today (#21109).
- **AMD Windows users:** the gfx1201 ROCm regression remains open — validate throughput before upgrading from 0.24.0-era builds.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2027-01-01

## 1. Today's Highlights
The new year brought a wave of cost-map maintenance PRs as numerous promotional pricing windows expired on 2026-12-31 (Gemini, Databricks, TypeSafe Jev 1.16, Azure GPT-5.6 Sol) and new models landed (xAI Grok 5 Beta, Together spot tiers, Replicate Qwen Image). No new releases shipped in the last 24h. Meanwhile the issue tracker remains active on routing/translation correctness — notably a stream-failure cooldown bug on Gemini/Vertex, `additional_drop_params` merge semantics, and cache-token accounting gaps across Responses, Ollama, and Anthropic-style `cache_control`.

## 2. Releases & Breaking Changes
No releases in the last 24h.

One config-semantics change is proposed and worth tracking:
- **`additional_drop_params` merge behavior** — PR [#62906](https://github.com/BerriAI/litellm/pull/62906) changes the router so a deployment's `additional_drop_params` and a request's `additional_drop_params` are **merged** rather than the request list replacing the deployment list. Marked breaking (`fix(router)!`); fixes [#62870](https://github.com/BerriAI/litellm/issues/62870) where `temperature` dropped by the deployment could leak to the provider when the request also set `additional_drop_params`.

## 3. New Model & Hardware Support
- **xAI Grok 5 Beta** — new cost-map row added at beta promo prices: [#62918](https://github.com/BerriAI/litellm/pull/62918); batch/image-rate corrections: [#62914](https://github.com/BerriAI/litellm/pull/62914).
- **Together AI spot tiers** — Kimi-K3.1-Pro-spot added; DeepSeek-V4.1-Flash-1214-spot repriced: [#62922](https://github.com/BerriAI/litellm/pull/62922).
- **Replicate** — Qwen Image 3.5 image row added: [#62919](https://github.com/BerriAI/litellm/pull/62919).
- **New custom/OpenAI-compatible providers proposed** — Scrokroad: [#59694](https://github.com/BerriAI/litellm/pull/59694); Maple Proxy (attestation + encrypted transport to enclave): [#58962](https://github.com/BerriAI/litellm/issues/58962); wildcard model-discovery for custom providers: [#20064](https://github.com/BerriAI/litellm/issues/20064).
- **Cost-map expiry maintenance** — post-promo repricing for Vertex/Gemini Flash, TTS, Robotics-ER 2: [#62920](https://github.com/BerriAI/litellm/pull/62920), [#62926](https://github.com/BerriAI/litellm/pull/62926); Databricks Gemini 3.7/3.8 Flash + Jev 1.16: [#62921](https://github.com/BerriAI/litellm/pull/62921); TypeSafe Jev 1.16: [#62917](https://github.com/BerriAI/litellm/pull/62917); Azure GPT-5.6 Sol 2027 rates: [#62374](https://github.com/BerriAI/litellm/pull/62374); Fireworks Kimi K3.2 Flash Flex free cached input through 2027-02-01: [#62925](https://github.com/BerriAI/litellm/pull/62925); India Bedrock Claude Haiku 5.5 token counter fix: [#62923](https://github.com/BerriAI/litellm/pull/62923).

## 4. Performance & Optimization
- **Prompt compression context selection** — fixed a bug where Anthropic-style `tool_result` messages (sent with `role: user`) were mistaken for the user's request, causing wrong context to be compressed/retained on `/v1/messages`. Fix landed: [#61880](https://github.com/BerriAI/litellm/issues/61880) (CLOSED).
- **`thinking.budget_tokens` clamping** — client-supplied budgets are forwarded unchanged, violating Anthropic's `1024 <= budget_tokens < max_tokens` rule; strict upstreams 400 and Claude Code then falls back to non-streaming. In progress: [#62018](https://github.com/BerriAI/litellm/issues/62018).
- **Cache accounting efficiency/correctness** — multiple token-counting fixes in flight (see §5) that affect spend attribution and therefore cache-economics decisions.

## 5. Stability & Regressions
Ranked by severity:

**High — routing failover broken on deferred-stream providers**
- `Router._acompletion` calls `CustomStreamWrapper.fetch_stream()` lazily for Gemini/Vertex; a failure inside `fetch_stream()` skips the failure callbacks and the cooldown, so fallbacks don't trigger and a bad deployment stays in rotation. [#42757](https://github.com/BerriAI/litellm/issues/42757)

**Medium — translation/bridge correctness on the Responses, Chat, and Messages paths**
- Chat-to-Responses bridge sends empty `input_file` for standard base64 file blocks: [#62869](https://github.com/BerriAI/litellm/issues/62869)
- Client `cache_control` not translated to `prompt_cache_breakpoint` for Azure chat / Bedrock Mantle GPT-5.6+: [#62868](https://github.com/BerriAI/litellm/issues/62868)
- Chat completions send `temperature`/`top_p`/`top_k` and forced `tool_choice` alongside `thinking` to Anthropic even with `drop_params`: [#62810](https://github.com/BerriAI/litellm/issues/62810) (CLOSED)
- Responses bridge drops function calls when the model emits a message first (azure/openai responses): [#62656](https://github.com/BerriAI/litellm/issues/62656) (CLOSED)
- Messages-to-Chat bridge sends `strict: true` for schemas OpenAI rejects and ignores `strict: false`: [#62539](https://github.com/BerriAI/litellm/issues/62539)
- `stream_chunk_builder` leaks previous args/`provider_specific_fields` on reused tool-call index: [#62363](https://github.com/BerriAI/litellm/issues/62363) (CLOSED)
- Bedrock Converse tool choices not normalized to Responses format: fix PR [#62895](https://github.com/BerriAI/litellm/pull/62895)
- `/a2a/{agent_id}` returns JSON-RPC errors as HTTP 400 and drops null request id: [#49869](https://github.com/BerriAI/litellm/issues/49869)

**Medium — spend/budget accounting drift**
- Responses usage transform ignores `cache_creation_tokens` → cache writes reported as 0: [#62875](https://github.com/BerriAI/litellm/issues/62875)
- Responses disconnect prices locally-estimated tokens as uncached usage: [#52589](https://github.com/BerriAI/litellm/issues/52589)
- Ollama `prompt_eval_cached_count` never mapped → cached_tokens always 0: [#45021](https://github.com/BerriAI/litellm/issues/45021)
- "Spend Per User Within Team" undercounts once spend logs are purged by retention: [#49215](https://github.com/BerriAI/litellm/issues/49215)
- `GET /spend/logs/v2` filters only by `startTime`, no end-time filter: [#36666](https://github.com/BerriAI/litellm/issues/36666)

**Low — auth, UI, moderation**
- SSO user counting breaks login when SSO users are limited to a subset: [#31734](https://github.com/BerriAI/litellm/issues/31734)
- `artifacts_enabled: false` still lists built-in artifacts MCP tools: [#60970](https://github.com/BerriAI/litellm/issues/60970) (CLOSED)
- `/mcp-rest/tools/call` returns 500 instead of 400 for non-object `arguments`: [#62339](https://github.com/BerriAI/litellm/issues/62339) (CLOSED)
- `timeout` ignored on moderation requests: [#62659](https://github.com/BerriAI/litellm/issues/62659) (CLOSED)
- Logger packages (Sentry/Slack/Supabase) auto-installed at runtime without pinned versions: [#62802](https://github.com/BerriAI/litellm/issues/62802) (CLOSED)

**Guardrail/MCP correctness (in-flight fixes)**
- `post_mcp_call` guardrails attached by key/team/policy never ran and were unmaskable/opt-outable: fix PR [#41334](https://github.com/BerriAI/litellm/pull/41334)
- Cisco AI Defense redaction handling ignored masked text: fix PR [#60151](https://github.com/BerriAI/litellm/pull/60151)
- Convention tool defaults snapshot caused new non-delete tools to be hidden and delete tools to be exposed: fix PR [#43118](https://github.com/BerriAI/litellm/pull/43118)

**CI/test flakiness (infra hygiene)**
- Azure GPT-5.6 chat now expected to send prompt cache breakpoint (test updated for #62890 behavior): [#62924](https://github.com/BerriAI/litellm/pull/62924)
- Spend-log vacuum flake in `test_recover_key_metadata_from_spend_logs...`: [#62916](https://github.com/BerriAI/litellm/pull/62916)
- MCP conformance test pinned into CI: [#43333](https://github.com/BerriAI/litellm/pull/43333)

## 6. What This Means for Application Developers
- **Verify failover actually fires on Gemini/Vertex.** If you rely on Router fallbacks with streamed Gemini/Vertex calls, a failure inside `fetch_stream()` may bypass cooldown and fallback logic ([#42757](https://github.com/BerriAI/litellm/issues/42757)). Consider pinning an older LiteLLM or adding application-layer retries until fixed.
- **Watch your `additional_drop_params` semantics.** If you set this per-deployment and per-request, know that a request-level list currently overwrites the deployment list; the fix ([#62906](https://github.com/BerriAI/litellm/pull/62906)) makes them merge — plan for that behavior change.
- **Cache-token accounting is inconsistent across providers/formats.** Ollama cached reads report 0 ([#45021](https://github.com/BerriAI/litellm/issues/45021)), Responses `cache_creation_tokens` are dropped ([#62875](https://github.com/BerriAI/litellm/issues/62875)), and Anthropic `cache_control` isn't mapped to prompt cache breakpoints on Azure/Bedrock Mantle GPT-5.6+ ([#62868](https://github.com/BerriAI/litellm/issues/62868)). Cache-heavy workloads should cross-check provider-side usage against LiteLLM spend logs before trusting cost attribution.
- **Anthropic + thinking: avoid sending sampling params.** Requests combining `reasoning_effort`/`thinking` with `temperature`/`top_p`/`top_k` or forced `tool_choice` can 400 even with `drop_params`. Strip these client-side ([#62810](https://github.com/BerriAI/litellm/issues/62810)).
- **Cost-map freshness matters today.** Many promo rates expired at UTC midnight; if you bill or budget from spend logs, upgrade the cost map promptly or spend will be over/under-counted (see §3 PRs, e.g. Azure GPT-5.6 Sol [#62374](https://github.com/BerriAI/litellm/pull/62374) and Gemini [#62926](https://github.com/BerriAI/litellm/pull/62926)).
- **MCP tool exposure hardening.** If you attach guardrails by key/team/policy for MCP output, they have not been running; the fix is in [#41334](https://github.com/BerriAI/litellm/pull/41334). Also audit your saved tool allowlists given [#43118](https://github.com/BerriAI/litellm/pull/43118) exposed-and-blocked mismatches.

---
*Generated for the 24h window ending 2027-01-01 from github.com/BerriAI/litellm.*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2027-01-01

## Today's Highlights
Unsloth shipped **v0.1.945-beta**, a Creative Studio maintenance release (350+ fixes) that also brings faster Qwen4 first-token startup and broader GPU coverage. Meanwhile, a large batch of training/inference PRs landed from maintainer danielhanchen, including a GRPO expert-parallel optimization (~12% step reduction), CUDA-graph speedups for DPO/KTO pipeline parallel (~20% on short rows), and several export/checkpoint correctness fixes. The issue tracker is dominated by **regressions in the desktop app** — memory bloat, decode-speed collapses, and GPU/VRAM contention — with several already fixed in recent betas.

## Releases & Breaking Changes
- **v0.1.945-beta** — Creative Studio Fixes + Faster Qwen4. Ships 350+ improvements, persists user work across Images/Video/Audio pages, faster first-run model startup, Qwen4 acceleration on additional GPUs. ([release notes](https://github.com/unslothai/unsloth))
- No API/config breaking changes announced today. Note that PR [#29263](https://github.com/unslothai/unsloth/pull/29263) changes export behavior for non-LoRA-trained weights (see Stability), which may affect downstream merge pipelines — worth reviewing if you rely on `save_pretrained_merged`.

## New Model & Hardware Support
- **Qwen4** — faster first-run and broader GPU support via v0.1.945-beta.
- **DeepSeek-V4.1** — cross-version load compatibility: models saved on Transformers 5 now load on older Transformers; fixes `DeepseekV41Config` recognition in torchao FP8/INT8 export paths. ([PR #29289](https://github.com/unslothai/unsloth/pull/29289), [PR #29303](https://github.com/unslothai/unsloth/pull/29303))
- **Intel Arc (Meteor Lake, XPU)** — issue [#28205](https://github.com/unslothai/unsloth/issues/28205) reports desktop installer pulls CPU-only PyTorch instead of XPU on Fedora; closed but indicates backend detection needs attention.
- **AMD ROCm (MI300X / gfx942, ROCm 7.14)** — flash-attention backward stride assertion on `_scaled_dot_product_flash_attention_backward`, forcing MATH fallback. Open. ([#17548](https://github.com/unslothai/unsloth/issues/17548))
- **AMD audio.cpp** — request to ship ROCm/HIP bundles and Vulkan fallback; currently audio models run on CPU on Radeon. ([#13042](https://github.com/unslothai/unsloth/issues/13042))
- **Apple Silicon** — Studio now avoids starting Macs with near-zero context when a model "just fits" (fixes 256–768 token effective context). ([PR #29308](https://github.com/unslothai/unsloth/pull/29308))

## Performance & Optimization
- **Expert-parallel GRPO** — each GPU retains its gathered experts across rollouts instead of re-gathering per step; ~12% faster steps with `UNSLOTH_PARALLEL=ep=2`. ([PR #29242](https://github.com/unslothai/unsloth/pull/29242))
- **CUDA graphs for DPO/KTO under pipeline parallel** — ~20% faster on short rows with `UNSLOTH_PARALLEL=pp=2`. ([PR #29305](https://github.com/unslothai/unsloth/pull/29305))
- **SFTTrainer lazy row prep** — with `max_steps`, only the rows actually read are tokenized/masked (e.g., 480 of 100k rows instead of all 100k). ([PR #29186](https://github.com/unslothai/unsloth/pull/29186))
- **Resume memory** — resuming `trainer.train(resume_from_checkpoint=True)` now frees old AdamW/Muon optimizer state before the first resumed step, avoiding double state residency. ([PR #29309](https://github.com/unslothai/unsloth/pull/29309))
- **GGUF/offload GRPO compile** — first step no longer compiles each layer kind twice when `offload_layers` is set. ([PR #29254](https://github.com/unslothai/unsloth/pull/29254))

## Stability & Regressions
Ranked by severity (fix status noted):

1. **Memory bloat + medium/large context failure** — v0.1.943-beta shows higher overall memory use and context-size failures. ([#28094](https://github.com/unslothai/unsloth/issues/28094), 22 comments, open)
2. **Severe decode regression on RTX 3060** — after 2025-12-30 update, `Qwen4-35B-A3B` throughput dropped sharply. ([#28774](https://github.com/unslothai/unsloth/issues/28774), open)
3. **Export silently keeps original weights** — non-LoRA-trained weights (heads, norms, unfrozen layers), or 4-bit/FP8 with LoRA, are lost on GGUF export without warning. Fix PR open. ([#29263](https://github.com/unslothai/unsloth/pull/29263))
4. **Rank files not reused on resume** — multi-GPU checkpoint rank files ignored when a single-card run reuses the same folder. ([#29259](https://github.com/unslothai/unsloth/pull/29259))
5. **Classifier checkpoint mismatch** — LoRA classifiers on DeBERTa/BERT reload with divergent answers; PR fixes accuracy + save. ([#29250](https://github.com/unslothai/unsloth/pull/29250))
6. **Qwen4-35B slow decode** in llama.cpp fork b13171, dual-GPU CUDA 13.3. ([#23585](https://github.com/unslothai/unsloth/issues/23585))
7. **mmap forced on oversized models** — Studio 0.1.941 overrides explicit `--load-mode none`, dropping 22 → 3–4 tok/s on Windows iGPU. ([#25647](https://github.com/unslothai/unsloth/issues/25647))
8. **Voice + chat VRAM contention** — loading a voice model on Auto evicts Qwen4-35B-A3B from 92–96 to 20–22 tok/s. ([#28297](https://github.com/unslothai/unsloth/issues/28297), closed)
9. **Windows AMD 4 GB RAM margin** — Linux-origin margin forces slow load path on Windows, 2–3× slowdown. ([#28293](https://github.com/unslothai/unsloth/issues/28293), closed)
10. **Model splitting to SSD on load** — unexpected disk spillage. ([#28524](https://github.com/unslothai/unsloth/issues/28524))
11. **GRPO vision-model failure** — `AttributeError: 'Gemma3Processor' object has no attribute 'pad_token_id'` when TRL loads processor; fix PR open. ([#29307](https://github.com/unslothai/unsloth/pull/29307))
12. **Export cancel test suite red on main** — 9 tests failing (`test_export_cancel_leftovers.py`), blocking clean CI. ([#29306](https://github.com/unslothai/unsloth/pull/29306))
13. **Wayland 150% scaling UI slowness** — new framebuffer allocated per frame on 4K/high-refresh. ([#28484](https://github.com/unslothai/unsloth/issues/28484))
14. **CUDA context leak** — Studio image-model list holds ~0.2 GB until restart. ([#27791](https://github.com/unslothai/unsloth/issues/27791), closed)

## What This Means for Application Developers
- **Pin your beta.** v0.1.943-beta carries multiple open regressions (memory growth, decode collapse). v0.1.945-beta is the safer current target, but validate Qwen4 throughput on your hardware before rolling out — the 23585/28774 reports show model+GPU-specific sensitivity.
- **Audit export paths.** If your pipeline uses `save_pretrained_merged` on partially-finetuned models (non-LoRA weights, FP8/4-bit, or alongside a LoRA), verify outputs against expectations — a fix is in flight but not yet shipped.
- **Multi-GPU resume is fragile.** Teams running pipeline/expert parallel (`UNSLOTH_PARALLEL=pp=2`/`ep=2`) should test checkpoint resume end-to-end; rank-file handling was recently incorrect.
- **Agent/agentic workloads are coming.** PR [#23523](https://github.com/unslothai/unsloth/pull/23523) proposes a native always-on "Unsloth Agent" with scheduled jobs, memory, heartbeat, and Telegram I/O — worth tracking if you're evaluating a local agent runtime. Community demand for native multi-agent orchestration with supervisor/subagent patterns is also high. ([#10776](https://github.com/unslothai/unsloth/issues/10776))
- **On-device UX is maturing but rough.** Studio now avoids pathological low-context Mac starts and surfaces picture-encoder slowness reasons ([#29302](https://github.com/unslothai/unsloth/pull/29302)), but VRAM arbitration between models (chat/voice/image) remains a known pain point.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*