# AI Infrastructure Digest 2026-12-06

> Generated: 2026-12-06 02:14 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Ecosystem
**Digest Date: 2026-12-06**

---

## 1. Ecosystem Overview

The ecosystem is in a **stability-consolidation phase** rather than a feature-launch phase: no new releases landed in vLLM or SGLang, llama.cpp shipped incremental build tags (b13004–b13023), Ollama cut an RC, and LiteLLM pushed a dev tag alongside a new LTS patch. The dominant engineering theme is **correctness under distribution** — non-deterministic greedy decoding, tensor-parallel MoE routing divergence, and KV-cache key collisions appear across multiple projects on the same day, suggesting these are systemic to serving state-of-the-art MoE/hybrid architectures rather than isolated bugs. Simultaneously, **Qwen4-family (Qwen4-35B-A3B / Qwen4Exp) enablement** is the single largest cross-project workstream, spanning SM86/SM120/ROCm/Ascend/Hexagon/Metal in a single day. Competition is shifting from raw throughput toward **admission control, KV economics, and reproducibility guarantees** — the primitives that make inference infra safe for production agents and multi-tenant gateways.

---

## 2. Activity Comparison

| Project | Layer | Issues (active/tracked today) | PRs (active/landed today) | Release Status (last 24h) |
|---|---|---|---|---|
| **vLLM** | Serving engine | ~18 cited (12 stability-classified) | ~12 cited, none merged | No release; RFCs on `--dump-config`, admission gate |
| **SGLang** | Serving engine | ~15 cited (7 stability-classified) | ~10 cited | No release; **1.0 tracker** driving policy changes |
| **llama.cpp** | Local runtime / ggml | ~10 cited | ~16 cited, multiple merged | 7 build tags (b13004–b13023) |
| **Ollama** | Local runtime / UX | ~15 cited | ~7 cited | **v0.40.22-rc0** (RC) |
| **LiteLLM** | Gateway / proxy | ~12 cited | ~10 cited | **v1.114.0-dev.2**, **v1.108.26 LTS** |
| **Unsloth** | Training / fine-tuning | ~13 cited | ~15 cited | No release; heavy merge wave |

**Reading the table:** llama.cpp and Unsloth show the highest raw PR velocity (both merge-heavy); vLLM and SGLang are in issue-driven hardening mode with RFC-heavy pipelines; LiteLLM is the only project shipping tagged releases in both dev and LTS channels today. Ollama's RC cadence is fastest relative to its feature scope.

---

## 3. Model Support Race

**Qwen4 family is the clear battleground**, and no project owns it outright — support is *platform-fragmented*:

| Project | Qwen4 Coverage Today | Notable Gaps |
|---|---|---|
| **vLLM** | NVFP4 KV cache QSA on SM11x/SM12x; SM86 TP=8 GEMM plans; Intel Arc Pro B70; ROCm Triton JIT elimination | Multiple open crashes on SM120/GB10; uneven per-platform support |
| **SGLang** | Qwen4-35B-A3B Day-0 bring-up on **Ascend 950 (arch35)**; GatedDeltaNet verify fusion on Qwen4-FP8 | No NVIDIA consumer-GPU Qwen4 story cited today |
| **llama.cpp** | MTP math corrections (`eh_proj` single matmul, hidden norm); OpenVINO MTP draft graph fix | Requires re-conversion of previously exported MTP drafts |
| **Ollama** | Qwen4 renderer advertises per-model reasoning-effort levels | Qwen4 landscape-image handling broken on MLX + GGUF |
| **Unsloth** | Requested: `qwen4_moe` MLX runtime support | **Qwen4 launch failures unresolved** across web UI, GPU-layer-split, and AMD |

**Secondary architectures** show diverging bets: llama.cpp is aggressively broadening backend reach (Nemotron 3.5 Lightning, LFM3, Falcon-H1, Bonsai 2 via OpenVINO; GLM-5.x/DeepSeek-V4 sparse FA on Volta); SGLang is pursuing **physical AI / robotics** (SANA-Robot-AR, VLA roadmap); LiteLLM is catalog-expanding (NVIDIA NIM, DashScope, IteraCompute) rather than model-architecture-driven.

**Who's ahead:** For **deployment breadth**, llama.cpp (most new backends/hardware pools). For **frontier-model parity**, vLLM and SGLang are neck-and-neck — vLLM leans NVIDIA-centric, SGLang leads on **non-NVIDIA accelerator first-class support** (Ascend, Cambricon MLU, AMD RDNA).

---

## 4. Performance Frontier

Optimization effort is **not evenly distributed** — five distinct fronts:

**KV cache economics (the hottest front).**
- vLLM: NVFP4 KV cache, KV compression RFCs (SpectralQuant, reusable compression layer), Gemma 4 `attention_k_eq_v` dedup, CPU-offload KV hints.
- SGLang: HiCache L3 correctness, proposed quota/eviction contract, unified storage-key scheme for draft KV.
- llama.cpp: context-checkpoint invalidation is the top open perf loss on hybrid/recurrent models (fix PR open).
- Ollama: **VRAM prediction over-counts KV 4–8×** on hybrid/SSM models — a scheduler-visible regression.

**Speculative decoding** is in a **correctness-first** moment: vLLM (DFlash `block_size` corruption, batch-invariance), llama.cpp (quantized-target divergence #25618), OpenVINO (Gemma 4 MTP graph fix). Throughput work continues (SGLang's GatedDeltaNet verify fusion; Unsloth's vLLM merged-sync), but the gating issue is trustworthiness.

**Quantization.** Unsloth leads on *training-side* (NVFP4 QAT one-pass Triton, 1.74× on RTX 5090); llama.cpp leads on *inference-side* breadth (F8_E4M3 few-row MMQ, Q2_0 ternary via OpenVINO, automatic delta-KL quant allocation); SGLang overlaps quantization with routing (Qwen2-MoE FP8/NVFP4).

**Distributed / prefill-decode overlap.** vLLM's **layered prefill** (long prompts share GPU with decode) and FlashInfer NVLinkOneSided MegaMoE on B300; SGLang's breakable prefill CUDA graphs; llama.cpp's CUDA weight prefetch PoC.

**Kernels.** Hexagon Gated Delta Net (llama.cpp) is the day's standout — a genuinely new hardware pool optimized. AMD RDNA3/4 is a shared target (llama.cpp Vulkan vision + wave32 fix; SGLang AMD diffusion AITER extension).

**Convergent observation:** Every serving engine is hitting the same wall — **long-context/multi-tenant workloads starve short requests**, and the fixes (admission gates, layered prefill, retraction/allocator fixes) are all landing in the same window.

---

## 5. Layer Positioning

| Layer | Projects | Core Value | Today's Signal |
|---|---|---|---|
| **Serving engine** | vLLM, SGLang | Max-throughput, multi-tenant, datacenter-grade serving | Racing on **admission control, KV compression, prefill/decode overlap**; both bleeding-edge on Qwen4 |
| **Local runtime** | llama.cpp, Ollama | Single-user/edge, hardware breadth, low-friction UX | llama.cpp = widest backend matrix; Ollama = fastest release cadence + strongest UX, weakest multi-tenant isolation |
| **Gateway / proxy** | LiteLLM | Provider translation, auth, budgets, MCP tool plumbing | Correctness work on **prompt-cache ordering, JWT/MCP scopes, spend accounting**; LTS channel is the safe bet |
| **Training / fine-tuning** | Unsloth | LoRA/QAT, Studio UX, memory planning | Strong training-side wins (QAT speed, GC budgeting); **inference engine is the weak link** (Qwen4 launches, prompt-cache invalidation) |

**Key differentiator:** vLLM/SGLang *are* the inference; llama.cpp/Ollama *package* inference for humans; LiteLLM *routes* inference across providers; Unsloth *produces* the weights. Unsloth is unusual in spanning both training and a Studio inference surface — and today's digests show that dual role is straining (inference-engine bugs outnumber training bugs).

---

## 6. Trend Signals

**T1 — Determinism is the new reliability frontier.**
Non-deterministic greedy decoding appears in vLLM (#54521, #61053, #70266, #72100) and llama.cpp (#25618) on the *same day*. Root causes span TP topology, prefix caching, spec-decode config, and quantization. **Implication:** reproducibility guarantees are not yet a product feature — app developers must implement output-hashing drift detection themselves.

**T2 — Multi-tenancy is exposing admission-control debt.**
Long-prefill starvation (vLLM #62574), over-admission past KV capacity (#71763), SGLang hybrid-SWA OOM (#54466), Ollama ROCm cross-request state bleed (#17847/#18528/#17895). **Implication:** if you run shared inference, isolate long-context workloads and cap concurrency until `--max-preemption-rate`-style gates land.

**T3 — Hardware diversification is accelerating, but unevenly.**
Ascend 950, Cambricon MLU, Hexagon HMX, FreeTPU, Volta sparse FA, Intel Arc — real Day-0/Week-0 efforts. But support quality is fragmented: Qwen4 works on one SKU and crashes on the next. **Implication:** treat per-platform issue threads as authoritative; "supported" ≠ "production-ready" on new silicon.

**T4 — Silent failures are being converted to loud errors.**
SGLang 1.0's explicit-error policy, LiteLLM's fail-closed JWT scopes, and multiple "validate outputs, not just HTTP 200" warnings. **Implication:** expect more hard failures on upgrade — pin configs explicitly now.

**T5 — Gateway-layer correctness now has cost consequences.**
LiteLLM's Vertex Claude prompt-cache underutilization, streaming fallback cost → 0.0, and MCP tool-search 500s directly hit agent economics. **Implication:** for agentic workloads, the gateway is a first-class cost/latency lever, not just plumbing.

**What agent/application developers should watch:**
1. **Prompt-cache invalidation vectors** — volatile system-prompt variables (`{{$time}}`), in-place tool-result compaction, and model reloads all trigger full re-prefill (40K–100K tokens on long sessions). Audit for these before optimizing anything else.
2. **Speculative decoding as a transparent drop-in is unsafe on quantized models** — validate against vanilla greedy runs before enabling in agents.
3. **Upgrade windows are tightening** — SGLang 1.0, LiteLLM LTS, and Ollama's runner reshape all introduce breaking or behavior-changing paths; stage upgrades and pin versions.
4. **New hardware pools worth piloting today:** Volta sparse FA, Hexagon GDN, FreeTPU (llama.cpp); Ascend 950 (SGLang) — cheap capacity if your workload tolerates edge support.
5. **Budget for KV compression to land** — the RFC cluster across vLLM/SGLang will meaningfully change long-context memory math within a release or two; design for it now rather than over-provisioning.

---

*Report compiled from project digests dated 2026-12-06. Issue/PR counts reflect items cited in the digests, not full-tracker totals; treat as directional indicators of daily activity.*

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-06

## Today's Highlights

No new releases landed in the last 24h, but issue and PR traffic is heavy. The dominant themes are **Qwen4Exp (Qwen4-35B-A3B) hardware enablement** across SM86/SM120/ROCm, **determinism/batch-invariance bugs** (non-deterministic greedy decoding, TP-rank MoE routing divergence), and **KV-cache/kv-connector correctness** work. A notable pattern: several reports center on long-prefill starvation and admission control under shared serving, directly relevant to anyone running vLLM as a multi-tenant gateway.

## Releases & Breaking Changes

No new releases or breaking changes in the last 24h.

Relevant open proposals to track:
- **`--dump-config` for `vllm serve`** — write resolved startup settings to a YAML loadable by `--config` ([#70265](https://github.com/vllm-project/vllm/issues/70265)). Useful for reproducible deploys and audit.
- **Admission gate** `--max-preemption-rate` / `--preemption-window-seconds` to shed new requests (HTTP 503) when KV cache is thrashing ([PR #70174](https://github.com/vllm-project/vllm/pull/70174)).
- Note: `--speculative-disable-by-batch-size` was already removed in 0.34 in favor of `num_speculative_tokens_per_batch_size` — a context item in [#71275](https://github.com/vllm-project/vllm/issues/71275) if you're still on legacy spec-decode flags.

## New Model & Hardware Support

- **NVFP4 KV cache for Qwen4Exp QSA on SM11x/SM12x** — adds a Triton kernel since pinned FlashInfer lacks an SM12x NVFP4 QSA kernel ([PR #72087](https://github.com/vllm-project/vllm/pull/72087)). Relevant for RTX PRO 6000 / RTX 5090 / DGX Spark.
- **FlashInfer NVLinkOneSided MegaMoE on B300** — `--moe-backend flashinfer_moe_ep_nvlink_one_sided` for DeepSeek-V4.1-Flash prefill and decode, including the DSpark draft ([PR #68366](https://github.com/vllm-project/vllm/pull/68366)).
- **EXAONE package refactor** — consolidates five flat model files into a shared base for `exaone4`/`exaone_moe` ([PR #71805](https://github.com/vllm-project/vllm/pull/71805)).
- **Qwen4Exp on Intel Arc Pro B70** — reporter removed the XPU gate and got it serving; argues the `NotImplementedError` hides 14 non-XPU-specific issues ([#54595](https://github.com/vllm-project/vllm/issues/54595)).
- **SM120 fused-MoE backend consolidation RFC** — proposes collapsing 6 overlapping MoE backend paths for RTX 5090 / RTX PRO 6000 ([#71480](https://github.com/vllm-project/vllm/issues/71480)).

## Performance & Optimization

- **Layered prefill** (RFC #6268 implementation): advance prefill one decoder-layer group per iteration while decode runs at full depth, letting long prompts share GPU with decode and giving MoE prefill larger token batches ([PR #62690](https://github.com/vllm-project/vllm/pull/62690)).
- **ROCm/Qwen4Exp Triton JIT elimination** during serving for GDN state gather/scatter and QSA index expand ([PR #71992](https://github.com/vllm-project/vllm/pull/71992)).
- **SM80 TP=8 skinny GEMM plans** for Qwen3.8-Flash-Next BF16 decode linears — currently falling back to cuBLASLt split-K + `splitKreduce` ([PR #64636](https://github.com/vllm-project/vllm/pull/64636)).
- **PP sampled-token receive posting** — post the receive when consumed rather than immediately after forward, freeing compute that was contending with the next GEMM ([PR #71295](https://github.com/vllm-project/vllm/pull/71295)).
- **Prefill cadence under active-request limits** — preserve `--prefill-schedule-interval` scheduling when saturated ([PR #71821](https://github.com/vllm-project/vllm/pull/71821)).
- **Batch-invariant matmul on A100 (SM8.0)** — no tuned or generic config exists; a single default Triton config (128x128x64) makes decode **2–3× slower** with `VLLM_BATCH_INVARIANT=1` ([#71487](https://github.com/vllm-project/vllm/issues/71487)).
- **Graph mode TTFT regression** — reported ~**25% worse TTFT** than eager mode for Qwen3-30B-A3B, TP4, on 4090D ([#45709](https://github.com/vllm-project/vllm/issues/45709)).

## Stability & Regressions

Ranked by severity:

1. **Non-deterministic greedy decoding on Qwen3.8-Flash-Next FP8** — five byte-identical requests at `temperature=0` return five different completions once context exceeds `indexer_budget` (QSA top-k switch), `persistent_topk` in prefill, sm121/GB10 ([#54521](https://github.com/vllm-project/vllm/issues/54521), 52 comments). High impact for anyone relying on reproducibility.
2. **NVFP4 MoE NaN poisoning** — compressed-tensors NVFP4 MoE with experts whose `input_global_scale` is 0 makes **every token NaN** on FLASHINFER_CUTLASS (GB10/sm_121) ([#70648](https://github.com/vllm-project/vllm/issues/70648)).
3. **TP ranks route same token to different MoE experts** — Inductor autotunes the fused add+RMSNorm reduction per rank, breaking batch invariance under TP with sharded experts ([#61053](https://github.com/vllm-project/vllm/issues/61053)).
4. **Qwen4-35B-A3B NVFP4 TP2 illegal memory access** during decode warmup (`qsa_select_paged_decode`) on 2× RTX 5060 Ti sm_120 ([#72074](https://github.com/vllm-project/vllm/issues/72074)).
5. **DFlash spec decode ignores trained `block_size`** — `num_speculative_tokens < block_size` silently corrupts output ([#72100](https://github.com/vllm-project/vllm/issues/72100)).
6. **Scheduler admission past KV capacity** — `scheduler_reserve_full_isl` admits long prompts that exceed KV cache and then preempts them under chunked prefill ([#71763](https://github.com/vllm-project/vllm/issues/71763)).
7. **KV connector caches not reset on prefix cache reset** — `pause_generation(clear_cache=True)`/`sleep` after RL weight updates skip connector `reset_cache()` ([PR #71621](https://github.com/vllm-project/vllm/pull/71621), fix pending).
8. **Inkling 2 Mini KV capacity over-reported** — conv-state KV groups reserve window + `max_in_flight_tokens`, so reported/admission capacity is ~4× below real usage ([#69715](https://github.com/vllm-project/vllm/issues/69715)).
9. **Inkling 2 Mini prefix caching changes greedy output** for image requests sent one at a time ([#70266](https://github.com/vllm-project/vllm/issues/70266)).
10. **ppc64le image build failure** without RHEL subscription (`No package matches 'protobuf'`) ([#72082](https://github.com/vllm-project/vllm/issues/72082)).
11. **Kimi K3 tool parser leaks `<|close|>message<|sep|>`** into streamed content ([#51399](https://github.com/vllm-project/vllm/issues/51399)).
12. **NIXL notify-only reads** — lookup skipped, may fail for in-place-prepared decode instances ([PR #72060](https://github.com/vllm-project/vllm/pull/72060)).

## What This Means for Application Developers

- **Don't assume greedy determinism.** Multiple open bugs (#54521, #61053, #70266, #72100) show `temperature=0` can vary with context length, TP topology, prefix caching, and spec-decode config. If your app depends on reproducible outputs (evals, caching, diffing), pin versions, disable prefix caching or spec-decode where implicated, and add output-hashing to detect drift.
- **Guard against NaN and crash classes on newer hardware.** NVFP4 MoE (#70648) and Qwen4-NVFP4 on SM120 (#72074) are actively breaking on GB10/RTX 50-series class hardware. Validate outputs, not just request success, and prefer BF16 or tested quantization paths on new silicon until fixes land.
- **Multi-tenant serving needs admission control.** Long-prefill starvation (#62574) and the over-admission bug (#71763) both cause short-request latency spikes and preemption thrash. Watch for `--max-preemption-rate` (#70174) to land; until then cap `max-num-seqs`/concURRency and isolate long-context workloads.
- **Qwen4 family is moving fast but unevenly supported.** SM86/SM120/ROCm have patches and refactors in flight (#71992, #64636, #72030); treat it as bleeding-edge and track the per-platform issue threads before committing to production.
- **Gemma 4 KV and KV compression RFCs matter for memory budgets.** Proposed dedup for `attention_k_eq_v` (#68778), SpectralQuant (#43475), and the reusable KV compression layer (#69439) could meaningfully cut KV footprint — worth evaluating early if you're memory-bound on long context.
- **CPU-offload KV hints and GPU-side image preprocessing** (#69888, #71462) reduce host bottlenecks for multimodal and long-context pipelines; both are still RFCs, not defaults.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-06

## 1. Today's Highlights

Activity is dominated by stability hardening ahead of the **SGLang 1.0** stability release ([#50045](https://github.com/sgl-project/sglang/issues/50045)), with the roadmap explicitly moving silent config changes to named errors. On the perf side, a cluster of kernel PRs targets hybrid GatedDeltaNet speculative verification and MoE quantization overlap ([#55489](https://github.com/sgl-project/sglang/pull/55489), [#55440](https://github.com/sgl-project/sglang/pull/55440)). Several HiCache L3 correctness issues surfaced, including storage-key collisions and cache-invalidation misses.

## 2. Releases & Breaking Changes

No new releases in the last 24h.

The **SGLang 1.0 Release Tracker** ([#50045](https://github.com/sgl-project/sglang/issues/50045)) remains the key forward-looking item: it defines a 1.x compatibility policy and warns that upgrading from 0.5.x may require changes. Notably, the plan is to **replace silent configuration changes with explicit errors that name the offending setting** — expect hard failures instead of quiet fallbacks once 1.0 lands.

## 3. New Model & Hardware Support

- **Qwen4-35B-A3B on Ascend 950 (arch35)** — Day-0 bring-up roadmap for FP8 block-quantized & BF16, MTP and non-MTP variants ([#55298](https://github.com/sgl-project/sglang/issues/55298)).
- **Cambricon MLU backend** — roadmap issue opened for a new accelerator backend ([#45615](https://github.com/sgl-project/sglang/issues/45615)).
- **AMD RDNA3/RDNA4 (gfx1100/gfx1201)** — CI and upstreaming plan for consumer/edge AMD GPUs ([#46900](https://github.com/sgl-project/sglang/issues/46900)).
- **SANA-Robot-AR** — 4.5B world-action model action policy added to `diffusion/sana-robot` ([#55701](https://github.com/sgl-project/sglang/pull/55701)).
- **Physical AI / robotics serving** — new roadmap unifying SGLang Diffusion, `miles_diffusion`, and `miles` for VLA/world-action models ([#53203](https://github.com/sgl-project/sglang/issues/53203)).
- **Apple Silicon / MLX** — feature request for native `/update_weights_from_disk` support (RL rollout workers) ([#55253](https://github.com/sgl-project/sglang/issues/55253)).

## 4. Performance & Optimization

- **GatedDeltaNet verify path** ([#55489](https://github.com/sgl-project/sglang/pull/55489)): CUDA verify conv, tiled ReplaySSM commit, and verify fusion for `Qwen4-35B-A3B-FP8` with ReplaySSM NEXTN; targets Triton conv launch latency and un-tiled ReplaySSM commits.
- **Qwen2-MoE FP8/NVFP4 quant overlap** ([#55440](https://github.com/sgl-project/sglang/pull/55440)): overlaps routed-input activation quantization with router/shared GEMM, removing quant from the critical path behind routing.
- **Breakable prefill CUDA graphs** ([#54256](https://github.com/sgl-project/sglang/pull/54256)): persists breakable-backend prefill graphs so they aren't re-captured at every start.
- **AMD diffusion AITER path on gfx942** ([#47477](https://github.com/sgl-project/sglang/pull/47477)): extends the single-sequence batch kernel beyond the current `USE_AITER_GFX95` gate.
- **dLLM LLaDA2 prompt prefill** ([#51122](https://github.com/sgl-project/sglang/pull/51122)): skips final FFN/logits for committed prompt blocks to cut prompt-processing latency.
- **Goodput SLO metric** ([#45643](https://github.com/sgl-project/sglang/pull/45643)): adds `sglang:num_good_requests_total` under `--goodput-slo`, exposing SLO attainment via `/metrics`.

## 5. Stability & Regressions

Ranked by severity:

1. **HiCache L3 storage-key collision** ([#55639](https://github.com/sgl-project/sglang/issues/55639)) — HF3FS/EIC L3 pipeline stages share keys and load each other's KV. Correctness-critical; no fix PR referenced.
2. **Hybrid-SWA OOM with `--max-running-requests`** ([#54466](https://github.com/sgl-project/sglang/issues/54466)) — HTTP 500 `retract_decode: aborted due to OOM` while the KV pool is nearly empty; radix cache off. Likely allocator/accounting bug rather than true memory exhaustion.
3. **DeepSeek-V4 + HiCache `write_through` TP deadlock** ([#42465](https://github.com/sgl-project/sglang/issues/42465)) — scheduler and detokenizer go silent, `/health` returns 503 under concurrent long prefills. Now CLOSED/inactive.
4. **Multimodal weights updater + transposed FP8 linear weights** ([#55635](https://github.com/sgl-project/sglang/issues/55635)) — `WeightsUpdater` mishandles transposed FP8 weights.
5. **Qwen4VL missing `_get_num_multimodal_tokens`** ([#55490](https://github.com/sgl-project/sglang/issues/55490)) — every image-bearing request logs the decode+retokenize fallback (perf regression, not correctness).
6. **Hybrid cache second-turn full prefill** ([#52720](https://github.com/sgl-project/sglang/issues/52720)) — with `--hybrid-cache-checkpoints-level 2`, turn 2 reports `#cached-token: 0` and re-prefills on Qwen3.5/3.8.
7. **CI health** ([#17050](https://github.com/sgl-project/sglang/issues/17050)): 0 broken, 3 flaky, 933 recently fixed. AMD PR-test failure tracker active ([#45847](https://github.com/sgl-project/sglang/issues/45847)). CUDA coredump tracker ([#26340](https://github.com/sgl-project/sglang/issues/26340)) remains the highest-traffic issue at 421 comments.

Tool-call parser correctness issues (GLM4/Qwen3Coder/Gemma4 detectors silently rewriting or dropping arguments) are all now CLOSED-inactive but worth noting if you run agents on those models: [#42269](https://github.com/sgl-project/sglang/issues/42269), [#42778](https://github.com/sgl-project/sglang/issues/42778), [#42764](https://github.com/sgl-project/sglang/issues/42764), [#42791](https://github.com/sgl-project/sglang/issues/42791).

## 6. What This Means for Application Developers

- **Plan for 1.0 config breakage.** If you rely on implicit defaults, start pinning explicit values now — 1.0 will error on ambiguous configs rather than silently fall back.
- **Agent/function-calling users:** the recently fixed detectors confirm that malformed JSON arguments were being silently rewritten. Pin to builds containing those fixes and validate tool-call round-trips.
- **Multi-tenant / SLO-bound services:** the new goodput metric ([#45643](https://github.com/sgl-project/sglang/pull/45643)) lets you alert on SLO attainment directly instead of stitching TTFT/TPOT histograms.
- **HiCache L3 deployments:** audit your storage-key scheme — cross-instance reuse is L3's job, but key collisions ([#55639](https://github.com/sgl-project/sglang/issues/55639)) can serve the wrong KV. The proposed quota/eviction contract ([#47021](https://github.com/sgl-project/sglang/issues/47021)) is worth tracking if you run a shared filesystem backend.
- **RL practitioners:** weight-sync and runtime examples landed ([#54678](https://github.com/sgl-project/sglang/pull/54678)), and `--hicache-storage-key-scheme unified` now supports speculative draft KV ([#55561](https://github.com/sgl-project/sglang/pull/55561)).
- **gRPC control-plane adopters:** KV cache events are moving to typed gRPC streaming ([#54472](https://github.com/sgl-project/sglang/pull/54472)), removing the need for a ZMQ + msgpack side channel — relevant if you're building KV-aware routers like `llm-d-router` ([#54655](https://github.com/sgl-project/sglang/issues/54655)).

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-06

## 1. Today's Highlights

Hexagon lands a major Gated Delta Net optimization, while Qwen4 MTP correctness work continues across conversion, inference, and speculative decoding paths. A batch of AMD RDNA3/4 Vulkan and CUDA FP8 improvements signals continued tuning for current-gen consumer GPUs. Several long-standing speculative decoding and hybrid/recurrent checkpoint issues remain open, with fix PRs opening (#25592) but not yet merged.

## 2. Releases & Breaking Changes

No breaking API or config changes today. Notable release train:

- **b13023** — [hexagon: optimized Gated Delta Net and improved fusion](https://github.com/ggml-org/llama.cpp/pull/33831)
- **b13019** — [ggml-et: fix inline-asm clobbers/constraints in softmax and ssm_scan](https://github.com/ggml-org/llama.cpp/pull/33689)
- **b13018** — [ggml-cpu: SVE path for `ggml_gemv_q5_K_8x8_q8_K`](https://github.com/ggml-org/llama.cpp/pull/31736)
- **b13017** — [vulkan: vision encoder optimizations on AMD RDNA3/4](https://github.com/ggml-org/llama.cpp/pull/33800)
- **b13016** — [ggml-cpu: fix `-Werror` on non-AVX x86 for f8_e4m3](https://github.com/ggml-org/llama.cpp/pull/33810)
- **b13007** — [CUDA: few-row MMQ for F8_E4M3 weights (Ada/Ampere)](https://github.com/ggml-org/llama.cpp/pull/33584)
- **b13006** — [vulkan: clamp `rms_norm_mul_rope` read to avoid OOB](https://github.com/ggml-org/llama.cpp/pull/33705)
- **b13005** — [qwen4exp: normalize MTP hidden input over full hc\*n_embd width](https://github.com/ggml-org/llama.cpp/pull/33778)
- **b13004** — [qwen4exp: MTP `eh_proj` as single matmul over all streams/tokens](https://github.com/ggml-org/llama.cpp/pull/33702)

Releases reference `llama.app` for distribution.

## 3. New Model & Hardware Support

- **Hexagon backend**: Gated Delta Net prefill optimized with chunked HMX paths, 2-group HMX/HVX ping-pong, odd-stride VTCM bank padding, Wave 4 HVX micro-kernels, and deep HMX GEMMs — [PR #33831](https://github.com/ggml-org/llama.cpp/pull/33831).
- **OpenVINO**: adds Q2_0 (ternary) quantization support, Nemotron 3.5 Lightning, LFM3, Falcon-H1 (multi-sequence Mamba), Bonsai 2; NPU host gather of large embedding tables on by default — [PR #33579](https://github.com/ggml-org/llama.cpp/pull/33579) (closed/merged).
- **FreeTPU backend (draft)**: initial `ggml-freetpu` accelerator, F32 `MUL_MAT` only, quants planned — [PR #33715](https://github.com/ggml-org/llama.cpp/pull/33715).
- **CUDA sparse FlashAttention on Volta**: enables the DSA-layer sparse FA path (GLM-5.x, DeepSeek-V4) on V100 — [PR #33848](https://github.com/ggml-org/llama.cpp/pull/33848).
- **OpenVINO**: fixes Gemma 4 MTP speculative decoding graph conversion — [PR #33839](https://github.com/ggml-org/llama.cpp/pull/33839).
- **Converter**: `qwen4exp` now accepts merged (ModelOpt NVFP4) n-gram PLE table — [PR #33849](https://github.com/ggml-org/llama.cpp/pull/33849).
- **CPU (SVE)**: Q5_K×8 repacked GEMV path when `sve_cnt == QK8_0` and SVE I8MM available — [PR #31736](https://github.com/ggml-org/llama.cpp/pull/31736).

## 4. Performance & Optimization

- **Hexagon (Qwen3.5-4B, 4K prefill)**: reported 4324 → significantly higher throughput via GDN prefill rework and post-norm GLU fusion — [PR #33831](https://github.com/ggml-org/llama.cpp/pull/33831).
- **Vulkan RDNA3/4**: FP16 matmul tuned for vision decoder shapes; FA flip shader extended to head widths divisible by 8 and partial KV tiles — [PR #33800](https://github.com/ggml-org/llama.cpp/pull/33800).
- **Vulkan RDNA3**: magic-bias MMQ accumulation disabled on wave32 (restores ~9% prompt processing on RDNA3.5) — [PR #33651](https://github.com/ggml-org/llama.cpp/pull/33651).
- **CUDA F8_E4M3**: few-row MMQ on Ada and Ampere with dim-0 stride and src1 precision gates — [PR #33584](https://github.com/ggml-org/llama.cpp/pull/33584).
- **CUDA**: tensor override prefetch PoC (`--prefetch-weights`) to overlap weight load with compute — [PR #21067](https://github.com/ggml-org/llama.cpp/pull/21067, draft).
- **CPU softmax**: lossless multi-pass fusion for `soft_max` reduces memory traffic across attention, MoE routing, and logits — [PR #26468](https://github.com/ggml-org/llama.cpp/pull/26468).
- **CPU IQ3_XXS**: AVX512BW/VL dot-product path added — [PR #30853](https://github.com/ggml-org/llama.cpp/pull/30853).
- **Automatic quant type allocation**: degrade-one delta-KL sensitivity replaces estimation — [PR #33794](https://github.com/ggml-org/llama.cpp/pull/33794).

## 5. Stability & Regressions

Ranked by severity:

1. **CUDA/HIP FlashAttention corruption at long context (gfx1201 RDNA4, head_dim 256)** — Qwen3.8-27B first token EOS with high confidence, garbage logits on prefill — [#30884](https://github.com/ggml-org/llama.cpp/issues/30884). No fix PR yet.
2. **Speculative decoding divergence on quantized targets** — greedy output differs from vanilla under draft-mtp/draft-dspark on Q4_K_M; matches on bf16 — [#25618](https://github.com/ggml-org/llama.cpp/issues/25618).
3. **Context checkpoints always invalidated on hybrid/recurrent models** — kills KV reuse; fix PR open at [#25592](https://github.com/ggml-org/llama.cpp/pull/25592) (reimplementation of rejected #24797) — [#24055](https://github.com/ggml-org/llama.cpp/issues/24055).
4. **Gemma 4 + `--mmproj` + MTP abort on startup** (`GGML_ASSERT(ubatch->embd_state)`) — regression from #30257 — [#30698](https://github.com/ggml-org/llama.cpp/issues/30698). Open, no fix.
5. **DFlash2 + `--split-mode tensor` crash** in `ggml-backend-meta.cpp`; works under `layer` split — [#28777](https://github.com/ggml-org/llama.cpp/issues/28777). Open.
6. **HIP/gfx1151 `SOLVE_TRI` rocBLAS `hipErrorInvalidImage`** — affects unfused gated-delta-net path — [#27557](https://github.com/ggml-org/llama.cpp/issues/27557).
7. **Vulkan Intel UHD**: empty/degenerate output after ~23k-token prompt until restart — [#33763](https://github.com/ggml-org/llama.cpp/issues/33763) (closed on 2026-12-05).
8. **Vulkan scaled `MUL_MAT_ID` regression**: Gemma 4 `ffn_down_exps` falls back to CPU, 50–70% slower — [#33263](https://github.com/ggml-org/llama.cpp/issues/33263) (closed).
9. **`rms_norm_mul_rope` OOB read on Vulkan** — fixed in [PR #33705](https://github.com/ggml-org/llama.cpp/pull/33705)/b13006.
10. **`json-schema-to-grammar` `enum`/`const` sibling-constraint loss** — grammar admits enum members schema rejects — [#30750](https://github.com/ggml-org/llama.cpp/issues/30750) (closed). Related: O(N³)/stack-overflow fix [PR #33847](https://github.com/ggml-org/llama.cpp/pull/33847) and grammar left-factoring abort [PR #33846](https://github.com/ggml-org/llama.cpp/pull/33846).

## 6. What This Means for Application Developers

- **Speculative decoding is not yet safe as a transparent drop-in on quantized models.** If you rely on deterministic/greedy outputs for agents, pin `--spec-type`/draft combos only after validating against a vanilla run; #25618 remains open on Q4_K_M. Consider bf16 targets where output consistency is critical.
- **Hybrid/recurrent and SWA models will not get cheap KV reuse across sessions** until #25592 lands; `/slots` and checkpoint-restore flows remain degraded per #24055 and #28194. Budget for full re-prefill or keep sessions long-lived.
- **RDNA3 users**: upgrade to pick up the wave32 bias fix (#33651) and Vulkan vision/FA improvements. **RDNA4 long-context users**: treat flash attention at head_dim 256 with caution (#30884) — validate outputs before shipping.
- **Qwen4 MTP deployments**: b13004/b13005 correct MTP math (hidden norm over full `hc*n_embd`, single `eh_proj` matmul), and OpenVINO draft graphs now work (#33839) — re-quantize/re-convert previously exported MTP drafts.
- **Mutable-bed deployments (OpenVINO, Hexagon, CUDA Volta)**: today's batch meaningfully expands backend coverage — FreeTPU and Volta sparse FA open new hardware pools worth piloting.
- **Grammar-constrained JSON**: fixed stack-overflow and O(N³) paths (#33847, #33846) make many-optional-property schemas viable; upgrade if you generate tool call schemas dynamically.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-06

Source: [github.com/ollama/ollama](https://github.com/ollama/ollama)

---

## 1. Today's Highlights

A release candidate (**v0.40.22-rc0**) lands with new renderer support for Qwen4 reasoning-effort levels, a Metal speedup for **Inkling 2 Mini**, and persistent conversation checkpoints in the MLX runner. The issue tracker is dominated by **ROCm state-leakage and correctness regressions** on Strix Halo / gfx1151 (three separate reports), plus a cluster of VRAM-accounting bugs against the newer `llama-server` `--fit` path. GPU memory accounting and Cross-request state isolation are the two clear themes of the day, with several community PRs already open against both.

---

## 2. Releases & Breaking Changes

- **v0.40.22-rc0** ([release](https://github.com/ollama/ollama/pull/20178))
  - Renderers now advertise only Qwen4's declared reasoning-effort levels ([PR #20178](https://github.com/ollama/ollama/pull/20178)).
  - **Inkling 2 Mini** gets a Metal speedup in `mlxrunner` ([PR #20127](https://github.com/ollama/ollama/pull/20127)).
  - `mlxrunner`: inactive conversation caches are now **persisted** (checkpointed) rather than discarded — see [#20205](https://github.com/ollama/ollama/issues/20205) for the SSD-usage discussion this has already triggered. No migration action required, but operators on space-constrained Macs should watch SSD consumption.

---

## 3. New Model & Hardware Support

- **Qwen4 renderer contract** — reasoning-effort levels are now surfaced per-model instead of globally ([#20178](https://github.com/ollama/ollama/pull/20178)). Relevant to Codex `/model` catalog generation, which currently loses thinking contracts under metadata timeout ([#20194](https://github.com/ollama/ollama/issues/20194), fix PR [#20195](https://github.com/ollama/ollama/pull/20195) open).
- **OpenCL backend request** continues to accumulate support — currently **52 👍**, the highest-signal feature request on the board ([#4373](https://github.com/ollama/ollama/issues/4373)). Targets Intel dGPUs/iGPUs, older Polaris-era AMD, and Qualcomm ARM.
- **`OLLAMA_NO_THINK=true`** global override proposed as a first-class env switch for suppressing thinking on all Chat/Generate calls ([PR #17739](https://github.com/ollama/ollama/pull/17739)).

---

## 4. Performance & Optimization

- **Inkling 2 Mini on Metal** — speedup landed in `mlxrunner` ([PR #20127](https://github.com/ollama/ollama/pull/20127)). No published benchmark numbers in the PR body.
- **Prefill/VRAM fit tightening:**
  - `OLLAMA_GPU_OVERHEAD` currently never reaches the `llama-server` layer-placement path; PR [#20190](https://github.com/ollama/ollama/pull/20190) threads it into the `--fit` target. Directly addresses [#18679](https://github.com/ollama/ollama/issues/18679).
  - Free-VRAM default (`--fit` keeps **1024 MiB** free) reportedly pushes layers to CPU on **4 GB GPUs** even when the model fits — measured at **1.6× slower** ([#20114](https://github.com/ollama/ollama/issues/20114)).
  - `memoryParsingWriter` fix to accumulate repeated buffer lines within a single load, so fit probes don't overwrite final-load measurements ([PR #19324](https://github.com/ollama/ollama/pull/19324)).
- **Deterministic CUDA correctness for Qwen2-VL family** — force fp32 cuBLAS accumulation in `qwen25vl`/`qwen2vl` runners; Go-only, ~106 lines ([PR #18070](https://github.com/ollama/ollama/pull/18070)). Fixes the `'?'×31` garbage decode reported in [#18369](https://github.com/ollama/ollama/issues/18369).
- **MLX runner shutdown** — the current `Client.Close()` path waits unboundedly on `<-c.done` after killing only the direct child. Replacement PR [#20207](https://github.com/ollama/ollama/pull/20207) (re-opened from closed [#20197](https://github.com/ollama/ollama/pull/20197)) properly reaps descendants.

---

## 5. Stability & Regressions

Ranked by severity:

1. **ROCm cross-request state leakage (Strix Halo, gfx1151) — three separate reports.**
   - KV state bleed across sequential requests; responses describe prior request content ([#17847](https://github.com/ollama/ollama/issues/17847)).
   - Qwen3.5-family hybrid GDN models leak recurrent state on warm runners, tracked upstream at `ggml-org/llama.cpp#29092` ([#18528](https://github.com/ollama/ollama/issues/18528)).
   - Wrong output for prompts above ~**4k tokens** on gfx1151, while Vulkan and CPU are correct on the same box ([#17895](https://github.com/ollama/ollama/issues/17895)).
   *Fix status:* no linked PR yet. **Do not run ROCm/gfx1151 in multi-tenant or agentic loops** until resolved.
2. **EmbeddingGemma fails to load after 0.40.13 → 0.40.19 upgrade** — tensor-count mismatch (`expected 316, got 314`), every `/api/embed` returns HTTP 500 ([#20129](https://github.com/ollama/ollama/issues/20129)). Regression on a recently-released embedding model.
3. **VRAM prediction over-counts KV cache 4–8× for hybrid/SSM models** — `PredictServerVRAM` always bills f16 regardless of `OLLAMA_KV_CACHE_TYPE`, evicting `keep_alive=-1` runners ([#19463](https://github.com/ollama/ollama/issues/19463)). Directly explains eviction reports in [#18756](https://github.com/ollama/ollama/issues/18756) (ROCm) and [#16599](https://github.com/ollama/ollama/issues/16599) (mixed NVIDIA split).
4. **CUDA illegal memory access on DGX Spark (GB10)** during large prefill with head-size-256 models, e.g. `qwen3-coder-next:q4_K_M` ([#17596](https://github.com/ollama/ollama/issues/17596)). Deterministic. No PR yet.
5. **Multi-GPU VRAM accounting key mismatch** — scheduler reads discovery names (`CUDA1`) while maps are keyed by child llama-server log names (`CUDA0`) ([#18349](https://github.com/ollama/ollama/issues/18349)); fix PR [#20189](https://github.com/ollama/ollama/pull/20189) open.
6. **Qwen4 image handling** — landscape images misread on both MLX (`nvfp4`) and GGUF (`q4_K_M`) runners; square and portrait are fine ([#20206](https://github.com/ollama/ollama/issues/20206)). New today.
7. **`inkling-2-mini` on MLX** — prompt cache never reused between turns; `think=false` leaks hidden tokens into output ([#20209](https://github.com/ollama/ollama/issues/20209)). New today.
8. **Qwen3-Embedding NFC normalization** — inputs not NFC-normalized produce different embeddings than the reference tokenizer; affects Bengali, Devanagari, Gurmukhi, and accented Latin ([#20191](https://github.com/ollama/ollama/issues/20191)). Silent correctness bug in RAG pipelines.
9. **Windows GPU discovery crash** — bundled `ggml-cuda.dll` faults (`0xc0000005`) during GPU enumeration on RTX 4060 Laptop, driver 610.74 ([#17375](https://github.com/ollama/ollama/issues/17375)).
10. **`/v1/responses` never reports `incomplete`** when `max_output_tokens` truncates generation — status is hardcoded `"completed"`, `IncompleteDetails` field unused ([PR #17239](https://github.com/ollama/ollama/pull/17239) open). Compliance issue for OpenAI-compatible clients.

Also filed today: `ollama launch codex` drops reasoning levels after a shared metadata timeout ([#20194](https://github.com/ollama/ollama/issues/20194), fix in [#20195](https://github.com/ollama/ollama/pull/20195)), missing auth warning in FAQ proxy/tunnel examples ([#20208](https://github.com/ollama/ollama/issues/20208)), and `docs/development.md` missing the UI-build step before `go test` on macOS/Windows ([#20198](https://github.com/ollama/ollama/issues/20198), fix in [#20199](https://github.com/ollama/ollama/pull/20199)).

---

## 6. What This Means for Application Developers

- **Avoid ROCm/gfx1151 for any stateful or concurrent workload right now.** Three independent reports of cross-request state bleed on Strix Halo mean responses can be contaminated by a previous user's prompt. If you're routing multi-tenant traffic to AMD iGPUs, pin to CPU or Vulkan until this closes.
- **Re-audit your VRAM budget if you use hybrid/SSM models** (Qwen3.5/3.8, Qwen3-Next). The scheduler over-predicts KV cache by 4–8× and ignores `OLLAMA_KV_CACHE_TYPE`, so `keep_alive=-1` runners get evicted even when they'd fit. Track [#19463](https://github.com/ollama/ollama/issues/19463).
- **RAG pipelines using Qwen3-Embedding should NFC-normalize inputs client-side** until [#20191](https://github.com/ollama/ollama/issues/20191) is fixed — otherwise identical-looking strings hash to different vectors.
- **OpenAI-compat consumers must not trust `status: "completed"`** on `/v1/responses`. Until [#17239](https://github.com/ollama/ollama/pull/17239) lands, detect truncation by comparing token counts to `max_output_tokens`.
- **Pin your Ollama version before upgrading.** The 0.40.13 → 0.40.19 embedding regression ([#20129](https://github.com/ollama/ollama/issues/20129)) and the 0.40.2 VRAM blow-up on `qwen3.8:27b-mtp_q8` (51G → 127G, [#19833](https://github.com/ollama/ollama/issues/19833), closed) both show the runner reshape is still settling.
- **Env-var ergonomics are in flux.** `OLLAMA_GPU_OVERHEAD` is currently a no-op for `llama-server` runners ([#18679](https://github.com/ollama/ollama/issues/18679)), and `OLLAMA_MAX_VRAM` removal still draws requests for reinstatement ([#16561](https://github.com/ollama/ollama/issues/16561), 3 👍). Don't build config management around these until the fit path stabilizes.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-06

## 1. Today's Highlights
A steady-state day dominated by provider-translation correctness work rather than headline features. Claude-on-Vertex prompt-cache behavior remains the most active correctness thread, with two related issues (one closed, one still open) plus two open PRs targeting interleaved thinking/text ordering on `/v1/responses`. On the infrastructure side, a new stateless JWT audience/scope validator for MCP `true_passthrough` servers is landing across core, dashboard, and request-auth PRs, and a spend-delivery concurrency limit was introduced for multi-pod Postgres deployments.

## 2. Releases & Breaking Changes
- **v1.114.0-dev.2** (dev) — signed Docker image, verify via cosign (identity: `BerriAI/project-releaser` release workflow). [Release](https://github.com/BerriAI/litellm/releases)
- **v1.108.26 (LTS)** — new LTS patch; `ghcr.io/berriai/litellm:lts` now points here. Recommended for production. [Release](https://github.com/BerriAI/litellm/releases)
- No API/config breaking changes announced today. Note: Anthropic structured output migration from beta `output_format` → GA `output_config.format` is in flight ([PR #21635](https://github.com/BerriAI/litellm/pull/21635)) — beta path remains functional during transition.

## 3. New Model & Hardware Support
- **PZERO** — proposed JSON-configured OpenAI-compatible provider ([Issue #38632](https://github.com/BerriAI/litellm/issues/38632), closed).
- **IteraCompute** — OpenAI-compatible provider with namespaced model ID preservation and pricing maps ([PR #46837](https://github.com/BerriAI/litellm/pull/46837)).
- **NVIDIA NIM** — `thinkingmachines/inkling-2-small` via `/v1/messages`, but currently broken on replay (see §5). [Issue #56500](https://github.com/BerriAI/litellm/issues/56500)
- **DashScope** — `wan3.0-video` / `wan2.7-video` async task submission works; status retrieval broken. [Issue #56426](https://github.com/BerriAI/litellm/issues/56426)
- Model catalog: adding `bedrock_invoke_takes_openai_chat_body` flag for Bedrock Qwen3/Mistral rows ([PR #56605](https://github.com/BerriAI/litellm/pull/56605)).

## 4. Performance & Optimization
- **Spend delivery concurrency (multi-pod Postgres):** cap at two parallel spend batches per delivery table to prevent write contention as proxy pods scale ([PR #56511](https://github.com/BerriAI/litellm/pull/56511)).
- **Docker CI build time:** pre-built UI artifacts reused instead of rebuilding in image steps ([PR #29092](https://github.com/BerriAI/litellm/pull/29092)).
- **vLLM per-request metrics** (`--enable-per-request-metrics`) are preserved on non-streaming Chat Completions but dropped on streaming — fix not yet linked ([Issue #56372](https://github.com/BerriAI/litellm/issues/56372), closed as reported).

## 5. Stability & Regressions
Ranked by severity:

1. **HIGH — Vertex Claude prompt-cache underutilization.** Cache writes succeed, cache reads miss on `vertex_ai/` Claude deployments vs. `bedrock/converse/` under real Claude Code traffic. Closed, but no fix PR referenced. [Issue #56268](https://github.com/BerriAI/litellm/issues/56268)
2. **HIGH — `/config/reload` 404 on `litellm-database:main-stable`.** Endpoint missing on current stable DB image; config updates require restart. 4 comments, still open. [Issue #30772](https://github.com/BerriAI/litellm/issues/30772)
3. **HIGH — Anthropic messages ordering.** `messages` emitted before `system`/`tools` in `/v1/messages → Vertex Claude`, breaking prompt caching on every tool-loop round. Closed; related ordering fix is in flight in [PR #54872](https://github.com/BerriAI/litellm/pull/54872) / [PR #55789](https://github.com/BerriAI/litellm/pull/55789) for `/v1/responses`. [Issue #50070](https://github.com/BerriAI/litellm/issues/50070)
4. **HIGH — MCP tool search 500s.** `/mcp-rest/tools/list` path returns 500 for entitled keys. [Issue #54411](https://github.com/BerriAI/litellm/issues/54411)
5. **MED — Gemini → Anthropic tool-call loss.** Parallel `functionCall`s to the same function are dropped and `tool_result` IDs duplicated. [Issue #53345](https://github.com/BerriAI/litellm/issues/53345)
6. **MED — Streaming fallback cost regression.** After mid-stream fallback, `_hidden_params["response_cost"]` becomes `0.0` on every chunk including the final one, corrupting spend. [Issue #43947](https://github.com/BerriAI/litellm/issues/43947)
7. **MED — `gradient_ai` unusable in proxy.** Every request fails with `does not support parameter 'max_retries'`; with `drop_params=True` tools are silently stripped. Two fresh issues today, no PR. [#56582](https://github.com/BerriAI/litellm/issues/56582) / [#56585](https://github.com/BerriAI/litellm/issues/56585)
8. **MED — Snowflake streaming usage.** Streaming Cortex non-Claude models report LiteLLM's local estimate instead of provider usage, breaking budgets. [Issue #56437](https://github.com/BerriAI/litellm/issues/56437)
9. **MED — nvidia_nim thinking-block replay** returns 422 on second turn. [Issue #56500](https://github.com/BerriAI/litellm/issues/56500)
10. **LOW — Lakera v1 guardrail:** setting `category_thresholds` silently disables blocking for unnamed categories. [Issue #30727](https://github.com/BerriAI/litellm/issues/30727)
11. **LOW — Request Logs timezone bug:** picker local times treated as UTC. [Issue #39979](https://github.com/BerriAI/litellm/issues/39979)
12. **LOW — `/model/new` on split gateway/backend ECS:** added models never reach the gateway process. [Issue #39547](https://github.com/BerriAI/litellm/issues/39547)

Unresolved **security disclosure** flagged after a month of no response ([Issue #38889](https://github.com/BerriAI/litellm/issues/38889)) — worth routing to the LiteLLM security contact if your org depends on this proxy.

## 6. What This Means for Application Developers
- **If you run Claude on Vertex through LiteLLM, expect weaker prompt-cache hits than Bedrock.** Budget accordingly and watch the two open PRs (#54872, #55789) that address thinking-block ordering on replay — this is the main lever for cost/latency on long tool-loop agents.
- **On the LTS track, stay on `:lts`.** v1.108.26 is the current patch and the safest target for production proxies; `v1.114.0-dev.2` is dev-only.
- **Multi-pod Postgres deployments:** upgrade to pick up the spend-delivery concurrency cap (#56511) before scaling replica counts — otherwise concurrent spend application can skew budget enforcement.
- **Avoid `gradient_ai/*` in production right now** — the proxy path is entirely broken (two independent 400s). Track the two issues above.
- **MCP `true_passthrough` admins:** stateless JWT audience/scope enforcement is arriving (PRs #56594/#56595/#56596). Plan to populate JWT audiences and scopes in the MCP server dashboard config; enforcement is fail-closed.
- **Streaming cost accounting remains unreliable after fallbacks** (#43947). If you bill from streamed `usage.cost`, reconcile against non-streamed or logged spend until this is patched.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-06

## 1. Today's Highlights
No new releases landed, but the project saw heavy merge activity around inference-engine quality: a new wave of Studio PRs from `danielhanchen` targeting KV-cache/context sizing, CUDA-graph capture correctness, and quant-load progress handling. Community pressure continues to build around multi-engine support (Strata, Basalt, ik_llama.cpp, oMLX/Splash) and MoE streaming on AMD. Meanwhile, several Qwen4 launch failures and cache-invalidation bugs are drawing debug attention.

## 2. Releases & Breaking Changes
None in the last 24h. No API or config migrations announced today.

## 3. New Model & Hardware Support
- **[#21543](https://github.com/unslothai/unsloth/issues/21543)** — Request to add MLX runtime support for `qwen4_moe` architecture (`unsloth/Qwen4-35B-A3B-MLX-4bit`); currently fails to load on macOS.
- **[#16626](https://github.com/unslothai/unsloth/issues/16626)** (👍18) — Proposal for optional native **Strata** engine integration in Studio (MoE streaming on AMD).
- **[#18895](https://github.com/unslothai/unsloth/issues/18895)** — Broader request to allow multiple concurrent engines (Strata + llama.cpp) rather than a single default bundle.
- **[#21630](https://github.com/unslothai/unsloth/issues/21630)** — Add **Basalt** inference engine on Windows.
- **[#21528](https://github.com/unslothai/unsloth/issues/21528)** (👍2) — Add **oMLX** and **Splash** engines on Apple Silicon.
- **[#21488](https://github.com/unslothai/unsloth/issues/21488)** — NPU acceleration for Qualcomm HTP (feature implemented, contributor seeking help).
- **[#21663](https://github.com/unslothai/unsloth/issues/21663)** — Bug: `ik_llama.cpp` engine fails to load any models (`unknown argument`).

## 4. Performance & Optimization
- **[PR #21746](https://github.com/unslothai/unsloth/pull/21746)** — NVFP4 QAT one-pass Triton quantizer: **1.74× faster Qwen3-1.7B step on RTX 5090**; eager torchao quantizer was 43.5% of step time.
- **[PR #21742](https://github.com/unslothai/unsloth/pull/21742)** — Gradient checkpointing planner now prints kept-layer budget; new `UNSLOTH_GC_KEEP_MAX_GB` env var to cap activation-retained VRAM (peak memory currently tracks free VRAM).
- **[PR #21720](https://github.com/unslothai/unsloth/pull/21720)** — Studio KV-cache stepping before context shrink + **32K per-slot floor** for reasoning models; avoids tiny per-slot contexts on spilled loads.
- **[PR #21729](https://github.com/unslothai/unsloth/pull/21729)** / **[#21752](https://github.com/unslothai/unsloth/pull/21752)** — Muon half-Gram kernel retained under DDP (avoids cuBLAS regression on L4/A100); OOM stack shape preserved when L2 flush buffer is tight.
- **[PR #21751](https://github.com/unslothai/unsloth/pull/21751)** — Windows CUDA: pin spilled MoE host weights when RAM fits with headroom (mmap decodes ~½ speed).
- **[PR #21736](https://github.com/unslothai/unsloth/pull/21736)** — Spill-aware context ceiling for hand-set MoE contexts; removes hardcoded 8192 stand-in.
- **[PR #21753](https://github.com/unslothai/unsloth/pull/21753)** / **[#21741](https://github.com/unslothai/unsloth/pull/21741)** — vLLM merged-sync: persistent buffers (router bias, Gemma4 `layer_scalar`), DeepSeek V3 fused experts under per-expert checkpoint names.

## 5. Stability & Regressions
Ranked by severity:

1. **Qwen4 launch failures** — **[#21397](https://github.com/unslothai/unsloth/issues/21397)** (web UI, 7 comments), **[#21711](https://github.com/unslothai/unsloth/issues/21711)** (stuck on "Finding a GPU layer split"), **[#21554](https://github.com/unslothai/unsloth/issues/21554)** (`Your GPU not detected!` app crash, AMD). Multiple independent reports across platforms.
2. **Prompt-cache invalidation causing full re-prefill** — **[#21521](https://github.com/unslothai/unsloth/issues/21521)** (`{{$time}}` variable forces full reprocess each message), **[#21522](https://github.com/unslothai/unsloth/issues/21522)** (tool-result compaction rewrites history → 40K–100K token reprocessing), **[#9037](https://github.com/unslothai/unsloth/issues/9037)** (slot KV only saved on idle unload; long chats redo prefill after model reload).
3. **XPU training crash** — **[#21552](https://github.com/unslothai/unsloth/issues/21552)** (CLOSED) bf16 LoRA on Arc B390 triggers GPU page faults → TDR → DEVICE_LOST within 1–2 s of first step. Follows earlier [#21244](https://github.com/unslothai/unsloth/issues/21244).
4. **Tool-calling prompt bug** — **[#21660](https://github.com/unslothai/unsloth/issues/21660)** — tool-calling nudges model to "continue" erroneously.
5. **Vulkan regression on AMD iGPU** — **[#20518](https://github.com/unslothai/unsloth/issues/20518)** — huge perf loss in inkling 2 mini after update (Radeon 780M).
6. **mmap / RAM behavior on Qwen4** — **[#21549](https://github.com/unslothai/unsloth/issues/21549)** — mmap prevents RAM use for 31B-A3B.
7. **Windows install failure** — **[#21398](https://github.com/unslothai/unsloth/issues/21398)** — chat-only install fails creating `C:\tc` when Long Paths disabled.
8. **Agent sandbox false positive** — **[#21605](https://github.com/unslothai/unsloth/issues/21605)** — dot command in quoted Python heredoc flagged as blocked.
9. **UX** — **[#21169](https://github.com/unslothai/unsloth/issues/21169)** (errors auto-dismiss while unfocused), **[#20560](https://github.com/unslothai/unsloth/issues/20560)** (Android dark-mode status bar).

Fix PRs in flight: Studio CUDA-graph capture fixes ([#21750](https://github.com/unslothai/unsloth/pull/21750)), INT8 render-check bookkeeping ([#21744](https://github.com/unslothai/unsloth/pull/21744)), RDNA MiniMax-H3-Image probes ([#21754](https://github.com/unslothai/unsloth/pull/21754)), and compiled-LoRA tracing fix for torch 2.10 ([#21747](https://github.com/unslothai/unsloth/pull/21747), unblocks `_is_autocast_available` Dynamo failure).

## 6. What This Means for Application Developers
- **Prompt-cache correctness is your biggest latency risk right now.** If your agent injects timestamps (`{{$time}}`), rewrites tool results in place, or triggers model reloads mid-session, expect full-prefill costs (40K–100K tokens on long sessions). Audit your system prompts for volatile variables and avoid compacting history mid-conversation until [#21521](https://github.com/unslothai/unsloth/issues/21521)/[#21522](https://github.com/unslothai/unsloth/issues/21522) land.
- **Hold off on Qwen4 deployments via Studio** until the launch failures ([#21397](https://github.com/unslothai/unsloth/issues/21397), [#21711](https://github.com/unslothai/unsloth/issues/21711), [#21554](https://github.com/unslothai/unsloth/issues/21554)) are resolved; equivalence with Python/notebook loading is unconfirmed.
- **MoE + small VRAM tuning is improving**: the KV-step and 32K-floor PRs ([#21720](https://github.com/unslothai/unsloth/pull/21720)) plus spill-aware ceilings ([#21736](https://github.com/unslothai/unsloth/pull/21736)) directly raise usable context for spilled loads — worth re-testing your configs after merge.
- **Engine-choice is expanding, not consolidating.** If you're locked into llama.cpp today, track [#18895](https://github.com/unslothai/unsloth/issues/18895)/[#16626](https://github.com/unslothai/unsloth/issues/16626) — future Studio versions may let you route per-workload engines, which matters for agent cost/latency profiles.
- **Training throughput**: if you're doing QAT on Ada/Blackwell, PR [#21746](https://github.com/unslothai/unsloth/pull/21746) is a meaningful step-time win (1.74× on RTX 5090), and the new `UNSLOTH_GC_KEEP_MAX_GB` knob ([#21742](https://github.com/unslothai/unsloth/pull/21742)) gives you deterministic VRAM peaks instead of free-memory-dependent behavior.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*