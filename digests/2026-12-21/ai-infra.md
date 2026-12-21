# AI Infrastructure Digest 2026-12-21

> Generated: 2026-12-21 00:21 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Infrastructure Digest — 2026-12-21

## 1. Ecosystem Overview

The AI infrastructure stack is in a **kernel-and-connector consolidation phase**: no project in this set shipped a release in the last 24 hours, yet the combined surface shows 500+ touched PRs at vLLM alone and heavy in-flight work on Blackwell/RDNA4/non-NVIDIA silicon. Two structural migrations are underway simultaneously — **Marlin→Humming** at vLLM and **GPT-NeoX activation correction** at llama.cpp — both of which change numerics for existing deployments and will force regression re-baselining. Reliability reports cluster around the same three risk classes across engines: **P/D disaggregation under orchestration** (vLLM #75317, SGLang #45357), **hybrid-attention + speculative decoding correctness** (GLM-5.3-Flash, Qwen3.5-GDN, DeepSeek-V4.1), and **cache-tier durability** (SGLang HiCache O_DIRECT, Ollama fsync/digest, LiteLLM RAM growth). Meanwhile, hardware diversification is the clearest forward signal: AMD gfx942/gfx950/gfx1250, Intel/Qualcomm MLU, Ascend NPU, Apple MLX, Adreno OpenCL, and ppc64le all received first-class attention today.

## 2. Activity Comparison

| Project | Updated Issues | Touched PRs | Releases in 24h | Breaking-change surface |
|---|---|---|---|---|
| **vLLM** | 89 | ~500 | None | Transformers v5 required; Marlin deprecation planned (#65560) |
| **SGLang** | Tracker #42752 at 501 comments; 17 flaky / 994 fixed | Heavy (perf + parser) | None | `--context-length` silent-derive footgun (#45622, closed); router/hicache RFC (#45189) |
| **llama.cpp** | Multiple open CUDA/HIP/SYCL regressions | Dense (OpenCL/CUDA/HIP/Metal/Vulkan) | **b13549** (GPT-NeoX activation) | GPT-NeoX GELU→GELU_ERF; outputs change |
| **Ollama** | ~16 ranked stability items | ~10 fix PRs | None | `OLLAMA_READ_ONLY` proposed (PR #20692) |
| **LiteLLM** | 42 | 373 | None | 1.114.0 wheels missing Admin UI + enterprise hooks (#59341, #60039) |
| **Unsloth** | 12 ranked stability items | Large maintainer PR wave | None | None; agent worker + `start doctor` additions |

**Reading:** vLLM and LiteLLM carry the largest absolute change volume; SGLang is unusual in that a single CI tracker (#42752) now absorbs the majority of issue traffic, masking real regressions. llama.cpp is the only project with an actual shipped release today, and it is **numerics-breaking** for GPT-NeoX/Pythia users.

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth | LiteLLM |
|---|---|---|---|---|---|---|
| **Qwen3.8-Flash-Next / Qwen4 MoE** | ✅ NVFP4 fused CuTeDSL MoE default-targeted (#72606); MI355X plan (#59575) | — | — | — | ⚠️ ROCm non-finite + Q6/Q8 load failures (#24619, #24597) | — |
| **GLM-5.3 / GLM-5.3-Flash** | ✅ SM103 GEMM 1.11–2.37× cuBLAS (#64504); gfx942 MonoKernel MTP (#76049) | ✅ MTP+prefill CP crash open (#56122); media affinity (#59075) | — | — | — | — |
| **DeepSeek-V4 / V4.1** | ✅ RFC on sparse+compressed attention (#72770); FlashInfer PCIe all-gather (#65359) | ✅ SM120 mixed KV FP4 attention (#58522); CP8 vision MoE crash (#52215) | — | — | — | — |
| **Muse Glimmer 1.5** | ✅ Vision+video, hybrid INT4/FP16-SWA KV (#75696) | ✅ `muse_glimmer` SM121 CUTLASS FP4 (#59980) | — | ⚠️ Vision 500s on 4090; fixed via b13514 (#20712, #20713) | — | — |
| **Mistral-Large-4 / Mistral 5** | ⚠️ Responses API rejects `input_text` (#64789) | ✅ Multi-LoRA + DSpark MLA (#58032, #58071) | ⚠️ HIP FA multi-tilt bug (#35129) | — | — | — |
| **Quark (hybrid SWA+conv+GQA)** | — | — | ✅ Full support (#34041) | — | — | — |
| **MiniMax-M3.1-Flash** | — | ✅ H200 FP8-KV sparse prefill (#55242) | — | — | — | — |
| **LFM3-Audio / Omni TTS** | — | — | — | — | ✅ MLX TTS (#24726) | — |
| **Azure `gpt-6.x-terra/astra`** | — | — | — | — | — | ⚠️ Pricing/metadata gaps (#48571, #60021) |

**Who leads:** vLLM and SGLang are in a **track-for-track race on frontier Chinese MoE models** (GLM-5.3, DeepSeek-V4.1, Qwen3.8) with different trade-offs — vLLM goes deeper on quantization kernels and prefill/decode disaggregation; SGLang goes wider on structured-attention drafts (DSpark, MTP) and multi-LoRA. llama.cpp leads on **boutique hybrid architectures** (Quark) and quantized long-context (QSA K/V mmap, #34174). Unsloth's model surface is entirely downstream of llama.cpp/MLX and currently shows AMD-specific correctness risk.

## 4. Performance Frontier

Concentration of optimization effort today, by axis:

| Axis | vLLM | SGLang | llama.cpp | Ollama | Unsloth | LiteLLM |
|---|---|---|---|---|---|---|
| **Kernels / GEMM** | ★★★ SM103 BF16 GEMM, SM120 M-bucket, CuTeDSL MoE, gfx942 MonoKernel | ★★★ SM120/121 FP4 attn, gfx942 index scoring, gfx942 DSpark | ★★★ OpenCL Adreno int8 FA, POWER10 MMA, CUDA MMQ requant, Metal M5 | ★ CUDA IHVs via version bumps | ★ CPU FP4 NVFP4 (+22–28% prefill) | — |
| **KV cache** | ★★★ NIXL host prefix reuse, view re-derivation fix, FS-tier portability | ★★★ HiCache O_DIRECT sidecar fix; KV reuse within prefill batch | ★★ QSA K/V mmap (in review) | ★ MLX aligned-prefill reuse | ★★ `--kv-resident-seqs`; single-slot prompt reuse | ⚠️ Vertex Claude cache-order fix (~40% miss resolved) |
| **Batching / scheduling** | ★★ NIXL push/pull reliability inventory | ★★★ Batch-adaptive draft tokens; PPD prefill-on-decode | ★ Attention-mask fill (~7 ms/2K batch) | — | — | ★ Router max_parallel_requests slot TTL fix |
| **Quantization** | ★★★ Marlin→Humming migration (INT4/8, FP8, MXFP8/4, NVFP4) | ★★ Block-FP8 DWDP; FP8-KV paths | ★★★ IQ2_S→Q8_0 MMA requant; GPT-NeoX numerics | ★ Quant selection via llama.cpp | ★ NVFP4 CPU path | — |
| **Distributed serving** | ★★★ Wide-EP, P/D, PP=4+NCCL regressions | ★★ PD PP8 hang; DSpark; Ascend EPLB over HCCL | ★★ RPC load parallelism (20–60% faster load); plugin framework | — | — | ⚠️ MCP scaling with server count (#59176) |

**Frontier positioning:** **Kernel-and-quantization engineering is where 60%+ of PR volume sits** — the SM103 vs cuBLAS numbers (1.11–2.37×) and the MI355X/gfx950 plans indicate the competitive battleground has shifted from "does it run" to "which GEMM table wins at M ≤ 4." **KV tiering is the second front**: vLLM's NIXL work, SGLang's HiCache fixes, llama.cpp's QSA mmap, and Ollama/MLX's aligned-prefill reuse are all attacking the same problem from shared (NIXL), host (NVMe), and device-local (mmap) vantage points. Notably, **not a single project** made progress on prefill/decode disaggregation *scheduling* correctness today — all P/D activity was on fixing or documenting failures.

## 5. Layer Positioning

| Layer | Project | Core role | Today's distinctive focus |
|---|---|---|---|
| **Serving engine (datacenter)** | **vLLM** | High-throughput frontier-model inference; disaggregated P/D; multi-vendor silicon | Quantization-kernel depth; KV connector protocol (NIXL); CUDA graph for ViT |
| **Serving engine (structured + draft-heavy)** | **SGLang** | Radix-cache serving; speculative decoding; structured output/parsers | Draft-graph capture; multi-LoRA; router/hicache session semantics |
| **Local runtime** | **llama.cpp** | Portable GGUF execution across CPU/GPU/NPU; the reference for quantization formats | Backend breadth (OpenCL-Adreno, POWER10, Vulkan, Metal, HIP) |
| **Local runtime (UX layer)** | **Ollama** | Opinionated llama.cpp wrapper; REST + CLI + model store | Guardrails (`OLLAMA_READ_ONLY`), storage durability, small-GPU fit |
| **Gateway** | **LiteLLM** | Multi-provider proxy, key/budget management, MCP, observability | Cost fidelity, MCP resource scaling, OTel correctness |
| **Training/fine-tuning** | **Unsloth** | LoRA/QLoRA fine-tuning + Studio agent runtime | Agent tool-surface tightening; diagnostics (`start doctor`); portable-resume correctness |

**Boundary notes:** the two engine projects are converging on each other's strengths (SGLang adding FP4 kernels; vLLM adding structured-attention RFCs). llama.cpp is the *upstream dependency* for Ollama and (indirectly) for the GGUF path Unsloth leans on — meaning a regression in one propagates quietly to two others (see GPT-NeoX numerics change reaching Ollama users via version bumps). LiteLLM is the **only true cross-vendor fan-in layer** in this set and is the natural place to enforce policy (budgets, cache-cost attribution, MCP approval) that the engines do not.

## 6. Trend Signals — What to Watch

**Six trends extracted from today's activity:**

1. **Numerics are becoming a deployment risk, not a kernel detail.** Marlin→Humming (vLLM), GPT-NeoX GELU fix (llama.cpp b13549), IQ2_S→Q8_0 requant, and Unsloth's CPU FP4 row tuning all change outputs. *Action:* every gate that pins a build must now re-baseline against a golden-prompt set when engines land numerics changes.

2. **KV caching is being pulled apart into protocol (NIXL), storage tier (HiCache/FS/NVMe), and view (Triton re-derivation).** Reliability issues in each (vLLM #75317, SGLang #45563, Ollama #20704, LiteLLM #59899) show that **cache correctness is the new top-1 correctness risk** across the stack. *Action:* if you do cache-cost attribution or cache-hit reasoning, mitigate the `/v1/messages` reporting gap in SGLang (#53540) and re-measure Vertex Claude hits after the LiteLLM ordering fix.

3. **AMD is the acceleration surface with the most unfinished edges.** RDNA3/4 CI (SGLang #46900), R9700 non-finite logits (Unsloth #24619), gfx942 MonoKernel wins, and aiter correctness regressions (SGLang #59561) coexist. *Action:* treat ROCm as fast-moving but pin carefully; `triton` over `aiter` on Phi-3/Gemma; avoid Qwen4 A3B Q6/Q8 on ROCm until fixed.

4. **Agent runtimes are hardening ahead of agent demand.** LiteLLM is fighting MCP CPU scaling and tool-hijack bugs (#59176, #37031); Unsloth added read-only-by-default subagents and `--tools minimal|coding|auto`; llama.cpp server cache and tool-parser fixes (SGLang #57043, #54902, #58784) continue. *Action:* agents are the *load*, and the surrounding plumbing is where the failures land — pre-validate tool_choice determinism before shipping.

5. **Multi-silicon means multi-numerics — batch-invariance is emerging as a first-class contract.** vLLM's `VLLM_BATCH_INVARIANT=1` MTP fix (#75532), split-invariance gap in SGLang (#46259), and llama.cpp's backend-dependent requant (IQ2_S→Q8_0) all confirm that **"same prompt, same output" is now a feature you have to fight for.** *Action:* for evals/distillation/RL, pin spec-algo and chunked-prefill settings together — not independently.

6. **Durability, resource hygiene, and spend fidelity are the gateway/runtime tax.** Ollama lacks fsync-before-rename (#20704) and digest verification (#17520); LiteLLM has a 61-comment RAM leak (#12685) and silent $0 passthrough billing (#42206). *Action:* backup `~/.ollama` if availability matters; recycle LiteLLM proxies on a schedule; verify key-budget enforcement on passthrough routes.

**Top watch-list by role:**

- **Application/agent developers:** (a) pin against the 1.114.x LiteLLM regressions; (b) gate tool-calling paths on DeepSeek-V4/Claude Code with `tool_choice="none"` determinism; (c) plan for periodic LiteLLM proxy restarts and Ollama model-store backups; (d) if on CUDA + FA + MTP, watch vLLM #74711 and llama.cpp #33871 — disabling FA or reducing MTP depth is the current workaround.
- **Platform engineers:** (a) don't scale shared-prefiller P/D topologies past #75317 and #45357 without incident drill; (b) hold FS-tier KV offload where page sizes are heterogeneous (#75711); (c) treat ROCm gfx1201/R9700 as leading-edge; (d) size MCP-server count deliberately on any shared LiteLLM gateway.
- **Training/RL engineers:** (a) review Unsloth #24691 (silent gradient-accumulation path disable) and #24690 (`train_on_responses_only` sentinel misclassification on Qwen4) before shipping; (b) track vLLM #70948 for batch-invariant rollout logprobs — the enabling piece for trainer↔rollout bit-parity.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-21

## 1. Today's Highlights

No new releases landed in the last 24h, but the issue tracker is active with 89 updated items and 500 touched PRs. The dominant themes are **GPU-side multimodal preprocessing** (normalize/resize/patchify trackers), **KV connector reliability** (NIXL push/pull mode, external memory backing, FS-tier portability), and a broad **Marlin → Humming** kernel migration across NVIDIA architectures. A large batch of ROCm/AMD performance work (gfx950/MI355X, gfx942, gfx1250) also moved forward today.

---

## 2. Releases & Breaking Changes

**None in the last 24h.** Note two in-flight items with migration implications for integrators:

- **Transformers v5 is now required** — some tests remain skipped/capped; tracker for restoring coverage: [#38379](https://github.com/vllm-project/vllm/issues/38379)
- **Marlin deprecation planned** — replacement by Humming covers INT4/INT8 GPTQ/AWQ, FP8, MXFP8, MXFP4, NVFP4, MXFP6; tracking issue: [#65560](https://github.com/vllm-project/vllm/issues/65560)

---

## 3. New Model & Hardware Support

- **Muse Glimmer 1.5** — new model PR adding 1.5 vision & video support, hybrid INT4-global/FP16-SWA KV cache: [#75696](https://github.com/vllm-project/vllm/pull/75696)
- **ROCm gfx1250 (MI455X)** — MXFP4 experts for Ergo (non-gated ReLU² activation); currently fails backend selection on gfx1250: [#75064](https://github.com/vllm-project/vllm/pull/75064)
- **ERNIE 5.5 / DeepSeek-V4 family** — RFC to close gaps for sparse & compressed attention under `--model-impl transformers`: [#72770](https://github.com/vllm-project/vllm/issues/72770)
- **Phi4Flash V1 port** — V0 removal looms; Mamba layer adaptation needed: [#23957](https://github.com/vllm-project/vllm/issues/23957)
- **ViT Full CUDA Graph** — RFC to eliminate per-layer launch overhead for multimodal encoders (Qwen3-VL, GLM-V, Kimi K2.5): [#38175](https://github.com/vllm-project/vllm/issues/38175)

---

## 4. Performance & Optimization

- **GLM-5.3 on SM103 (B300)** — extended low-latency BF16 GEMM table with TP4 projections; claims **1.11–2.37x over cuBLAS** per projection at M ≤ 4: [#64504](https://github.com/vllm-project/vllm/pull/64504)
- **Qwen3.8-Flash-Next NVFP4** — fused CuTeDSL MoE backend (`qwen4_mega_moe`) targeted to become default on DEP2/4/8: [#72606](https://github.com/vllm-project/vllm/pull/72606)
- **MI355X / gfx950 Qwen3.8-Flash-Next** — optimization plan for GatedDeltaNet + QuerySparse Attention + MXFP4 MoE: [#59575](https://github.com/vllm-project/vllm/issues/59575)
- **SM120 batch-invariant BF16 matmul** — generic M-bucket fallback to avoid 128×128×64 tile fallback on RTX PRO 6000 / RTX 50: [#75531](https://github.com/vllm-project/vllm/pull/75531)
- **FlashInfer `PcieIpcAllGatherWorkspace`** — proposed for latency-bound TP all-gathers (DeepSeek-V4.1-Flash Engram/compressor/drafter): [#65359](https://github.com/vllm-project/vllm/issues/65359)
- **K/V cache view re-derivation** — Triton and eager attention backends recompute views every call (same class as #59534): [#64572](https://github.com/vllm-project/vllm/issues/64572)
- **GLM-5.3-Flash MonoKernel on gfx942** — MTP verify steps for 5 draft tokens, extending #75958: [#76049](https://github.com/vllm-project/vllm/pull/76049)
- **Batch-invariant MTP for Qwen GDN on CUDA** — unblocks speculative decoding under `VLLM_BATCH_INVARIANT=1`: [#75532](https://github.com/vllm-project/vllm/pull/75532)
- **NIXL host prefix reuse** — staged prefixes reused across interleaved turns: [#75394](https://github.com/vllm-project/vllm/pull/75394)
- **Docker image slimming** — CUDA image ~111 MB smaller, deduped layers across CUDA/ROCm/XPU: [#76068](https://github.com/vllm-project/vllm/pull/76068)

---

## 5. Stability & Regressions

Ranked by severity:

1. **P/D decode engine crash** — Prefill shutdown returns HTTP 200 "abort" for a not-yet-admitted request; decode engine then exits on missing `remote_block_ids` (NIXL pull mode, wide-EP, K8s): [#75317](https://github.com/vllm-project/vllm/issues/75317)
2. **PP=4 + NCCL transport + ngram spec decode** — engine stalls, then `RPC call to take_draft_token_ids timed out` (H200/SM90): [#74711](https://github.com/vllm-project/vllm/issues/74711)
3. **KV Offload FS-tier portability** — files sized by host page size; 64 KiB-page hosts (GH200/GB200) cannot load/delete files written on 4 KiB-page hosts: [#75711](https://github.com/vllm-project/vllm/issues/75711)
4. **`top_logprobs` correctness** — chat/Responses API lists the *sampled* token instead of the k-th most likely when sampling picks outside top-k: [#72314](https://github.com/vllm-project/vllm/issues/72314)
5. **Mistral Large 4 Responses API** — rejects `input_text` content with `--tokenizer-mode mistral`: [#64789](https://github.com/vllm-project/vllm/issues/64789)
6. **Muse Spark router logits (SM90)** — prefix-cache reuse changes greedy answer; fix PR stabilizes across token tiles: [#75681](https://github.com/vllm-project/vllm/pull/75681)
7. **Qwen3.8-Flash-Next Thai orthography** (CLOSED) — corrupted output vs. clean llama.cpp at same QSA budget: [#54739](https://github.com/vllm-project/vllm/issues/54739)
8. **Mamba/MTP KV boundary race** — decoded block evicted before prefix-cache key exists under async MTP; fix PR: [#75294](https://github.com/vllm-project/vllm/pull/75294)

Also note: **NixlPushMode reliability inventory** [#48633](https://github.com/vllm-project/vllm/issues/48633) and **NIXL prefiller KV pinning bound** [#72414](https://github.com/vllm-project/vllm/issues/72414) — both address shared-prefiller stall risks in orchestrated deployments (llm-d/Dynamo).

---

## 6. What This Means for Application Developers

- **RL/agentic training pipelines**: LoRA-for-RL post-training gaps are being consolidated ([#70525](https://github.com/vllm-project/vllm/issues/70525)), and batch-invariant kernels ([#70948](https://github.com/vllm-project/vllm/issues/70948)) aim to make rollout logprobs bit-identical to the trainer's. If you currently patch vLLM's LoRA internals, watch this tracker.
- **Multimodal serving costs are dropping**: normalize already moved to GPU (~40 archs, on by default); resize + patchify is next ([#71462](https://github.com/vllm-project/vllm/issues/71462), [#72871](https://github.com/vllm-project/vllm/issues/72871)). Expect lower CPU-side latency for large images without config changes.
- **P/D disaggregation users on Kubernetes**: review #75317 and #72414 before scaling shared-prefiller topologies — failure modes include silent decode-engine exits and prefiller stalls.
- **KV offload across heterogeneous fleets**: if you mix 4 KiB and 64 KiB page-size hosts, hold off on FS-tier KV offload until #75711 is resolved.
- **Serving GLM-5.3, Qwen3.8-Flash-Next, or Ergo on newer AMD/NVIDIA SKUs**: several specialized kernels (SM103 GEMM, gfx942 MonoKernel, gfx1250 MXFP4, CuTeDSL MoE) are landing or in review — check backend selection flags before benchmarking.
- **Logprob consumers (evals, distillation)**: verify against #72314 if you rely on `top_logprobs` ordering when the sampled token falls outside top-k.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-21

## 1. Today's Highlights
No new releases landed in the last 24h. Activity is dominated by ongoing CI/flakiness cleanup (Issue #42752 has ballooned to 501 comments, with the CI tracker reporting 17 flaky / 994 recently-fixed tests) and a wave of performance PRs targeting NVIDIA Blackwell/Blackwell-class (SM120/SM121) and AMD gfx942/gfx1100 paths. Correctness reports continue to concentrate on hybrid-attention and speculative-decoding paths (GLM-5.3-Flash, DeepSeek-V4.1, Qwen3.5 GDN), several of which are now marked `[inactive]` and closed.

## 2. Releases & Breaking Changes
- **No new releases in the last 24h.**
- In-flight API/behavior surface changes to watch:
  - `--context-length` unset silently derives from model config with no log line — flagged as a potential silent truncation footgun ([#45622](https://github.com/sgl-project/sglang/issues/45622), closed).
  - Router/hicache session-aware KV orchestration RFC proposes new async storage-hint semantics ([#45189](https://github.com/sgl-project/sglang/issues/45189)).

## 3. New Model & Hardware Support
- **AMD RDNA3/RDNA4 (gfx1100/gfx1201)**: upstreaming + CI plan on `main` ([#46900](https://github.com/sgl-project/sglang/issues/46900)); companion RFC proposes a `HostShmAllreduce` fallback for non-XGMI / non-P2P PCIe multi-GPU setups (RDNA + consumer CUDA) ([#59387](https://github.com/sgl-project/sglang/issues/59387)).
- **Ascend NPU**: HiSparse adapter RFC to extend the GPU feature to NPU KV layouts/operators ([#45547](https://github.com/sgl-project/sglang/issues/45547)); async EPLB expert migration staged over HCCL ([#50784](https://github.com/sgl-project/sglang/pull/50784)).
- **Mistral-Large-4**: multi-LoRA support (TRL recipe, frozen routed MoE, NVFP4 & FP8) ([#58032](https://github.com/sgl-project/sglang/pull/58032)); DSpark MLA draft optimizations ([#58071](https://github.com/sgl-project/sglang/pull/58071)).
- **Dense DWDP expanded**: block-FP8 projections, generic family registry, DeepSeek MLA/shared experts ([#59401](https://github.com/sgl-project/sglang/pull/59401)).
- **Router media affinity** extended to Qwen3.8, GLM-5.3, Kimi-K3 token sets ([#59075](https://github.com/sgl-project/sglang/pull/59075)).
- **MLU backend CI** RFC to keep MLU tests continuously usable ([#32300](https://github.com/sgl-project/sglang/issues/32300), closed).

## 4. Performance & Optimization
- **SM120 attention**: read Qwen sparse FP4 and DeepSeek V4.1 mixed KV pages via FlashInfer (block-scaled FP4 KV pool; 528 B FP8 window + 288 B FP4 compressed pages) ([#58522](https://github.com/sgl-project/sglang/pull/58522)).
- **SM121**: switch `muse_glimmer` from Marlin FP4 GEMM (≤64 rows/launch) to `flashinfer_cutlass` FP4 GEMM ([#59980](https://github.com/sgl-project/sglang/pull/59980)).
- **MiniMax-M3.1-Flash on H200 (SM90)**: FP8-KV sparse prefill on dense paths — naive Triton path costs 1.9 ms for 8k-token prompt and 5.0 ms for longer contexts per layer ([#55242](https://github.com/sgl-project/sglang/pull/55242)).
- **AMD gfx942**: minimax index scoring speedup + DSpark draft graph capture on 4x MI300X (ROCm 1.0.1 daily image) ([#59596](https://github.com/sgl-project/sglang/pull/59596)).
- **Cosmos3-LiDAR diffusion**: fuse QK L2-norm, AxialRoPE, and circular pad in FP32 VAE path ([#56315](https://github.com/sgl-project/sglang/pull/56315)).
- **Multimodal preprocess cache** for DeepSeek-V4.1 screenshots: 4.7 MiB uint8 per 1708×961 image, shared across scheduler ranks ([#58559](https://github.com/sgl-project/sglang/pull/58559)).
- **KV reuse**: share a prompt's KV among requests admitted in the same prefill batch ([#48963](https://github.com/sgl-project/sglang/issues/48963)).
- **Speculative decoding**: batch-size-adaptive `draft_token_num` for NgramVerifyInput / CustomSpecAlgo tree workers ([#59631](https://github.com/sgl-project/sglang/issues/59631)). Also RFC for online latency correction in DSpark confidence-scheduled verification ([#45515](https://github.com/sgl-project/sglang/issues/45515), closed).

## 5. Stability & Regressions
Ranked by severity:
1. **CI flakiness/infrastructure** — 501-comment tracker on `PR Test Base/Extra` flaky tests ([#42752](https://github.com/sgl-project/sglang/issues/42752)); AMD failure tracker ([#45847](https://github.com/sgl-project/sglang/issues/45847)); overall CI tracker reports 0 broken, 17 flaky, 994 recently fixed ([#17050](https://github.com/sgl-project/sglang/issues/17050)).
2. **Qwen3-VL OOM crash**: concurrent large images encoded in a single ViT forward OOMs the scheduler and kills the server ([#55738](https://github.com/sgl-project/sglang/issues/55738)).
3. **GLM-5.3-Flash MTP + prefill CP crash**: draft prefill extend fails in `cp_interleave_input_ids` when prompt pads into a larger prefill-graph bucket ([#56122](https://github.com/sgl-project/sglang/issues/56122)).
4. **DeepSeek-V4.1 + CP8 crash**: vision MoE router `input_ids` shape mismatch in `moe_fused_gate` (a2a=none) on first prefill ([#52215](https://github.com/sgl-project/sglang/issues/52215)).
5. **FlashInfer prefill not split-invariant**: radix-cache hit or chunked prefill flips greedy output on Qwen3.5 hybrid GDN model; reproduced on v0.5.19 and still present on `main` ([#46259](https://github.com/sgl-project/sglang/issues/46259)).
6. **ROCm aiter correctness**: Phi-3-mini-4k-instruct returns incoherent text with aiter attention backend on MI300X (triton fine), retested on v1.0.1 ([#59561](https://github.com/sgl-project/sglang/issues/59561)). Gemma 2/3 runaway under aiter unified attention is now closed, but historical GSM8K drop 0.83→0.57 signals ongoing aiter risk ([#41152](https://github.com/sgl-project/sglang/issues/41152)).
7. **HiCache O_DIRECT data-loss class**: NIXL L3 never writes DSA indexer sidecar under O_DIRECT; 0-byte objects restored as hits silently change output (EAGLE accept collapse) ([#45563](https://github.com/sgl-project/sglang/issues/45563)).
8. **PD PP8 + HiCache hang**: PP0–PP3 block in HiCache PP-sync drain under agentic multi-turn workload ([#45357](https://github.com/sgl-project/sglang/issues/45357)).
9. **/flush_cache hang** when a DP rank is silent — no deadline, blocks subsequent flushes ([#45512](https://github.com/sgl-project/sglang/issues/45512)).
10. **DSpark spec decode**: FlashInfer softmax outputs q > 1.0 → unconditional accept-kernel rejection ([#45517](https://github.com/sgl-project/sglang/issues/45517)). Tool-calling: DeepSeek-V4 leaks raw DSML under `tool_choice="none"` ([#35736](https://github.com/sgl-project/sglang/issues/35736), closed). Parser fixes in flight: skipped-think recovery ([#57043](https://github.com/sgl-project/sglang/pull/57043)), literal `<param_key>` tags in JSON args ([#54902](https://github.com/sgl-project/sglang/pull/54902)), anyOf-without-type in `trim_schema` ([#58784](https://github.com/sgl-project/sglang/pull/58784)).

## 6. What This Means for Application Developers
- **Tool-calling reliability is improving but still noisy.** Several parser fixes land for edge-case JSON/template tags ([#54902](https://github.com/sgl-project/sglang/pull/54902), [#58784](https://github.com/sgl-project/sglang/pull/58784), [#57043](https://github.com/sgl-project/sglang/pull/57043)), but if you depend on strict determinism with `tool_choice="none"` or DeepSeek-V4 reasoning blocks, pin versions and validate outputs.
- **Cache observability**: with `--enable-cache-report`, `/v1/messages` currently drops `cache_read_input_tokens` on miss rather than reporting 0 ([#53540](https://github.com/sgl-project/sglang/pull/53540)). If you do cache-cost attribution, account for this until merged.
- **Agentic multi-turn**: session-aware KV routing ([#45189](https://github.com/sgl-project/sglang/issues/45189)) and PPD-style prefill-on-decode-worker ([#45416](https://github.com/sgl-project/sglang/issues/45416)) are the incoming wins for turn-to-turn latency; media-affinity routing for Qwen3.8/GLM-5.3/Kimi-K3 ([#59075](https://github.com/sgl-project/sglang/pull/59075)) reduces re-upload cost in computer-use agents.
- **Multimodal workloads**: Qwen3-VL concurrent large-image OOM ([#55738](https://github.com/sgl-project/sglang/issues/55738)) is your top crash risk — throttle concurrency or cap image size until patched.
- **ROCm users**: avoid the `aiter` attention backend for Phi-3 and sliding-window Gemma models; triton remains the safe path ([#59561](https://github.com/sgl-project/sglang/issues/59561), [#41152](https://github.com/sgl-project/sglang/issues/41152)).
- **Speculative decoding**: DSpark accept-kernel numeric bug ([#45517](https://github.com/sgl-project/sglang/issues/45517)) and split-invariance issues with chunked prefill + radix cache ([#46259](https://github.com/sgl-project/sglang/issues/46259)) mean deterministic-output workflows should disable chunked prefill or freeze draft algorithms until resolved.
- **Hardware expansion**: SM120/SM121 FP4 paths ([#58522](https://github.com/sgl-project/sglang/pull/58522), [#59980](https://github.com/sgl-project/sglang/pull/59980)) and RDNA PCIe fallback allreduce ([#59387](https://github.com/sgl-project/sglang/issues/59387)) are worth tracking if you're planning consumer/prosumer GPU deployments or non-NVLink Blackwell fleets.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-21

## 1. Today's Highlights
A dense OpenCL/Adreno optimization push dominates the release train, spanning int8 flash-attention scores for head 512, gated delta-net chunked prefill with recurrent-cache fusion, and residual-into-rms_norm fusion. CUDA landed MMQ re-quantization of IQ2_S to Q8_0 on load plus simplified MMVQ kernel launches. On the stability side, two CUDA illegal-memory-access reports on Qwen4-35B-A3B (with `-fa` on and MTP replay) remain open and are the highest-severity items to watch.

## 2. Releases & Breaking Changes
- **b13549 — GPT-NeoX default activation fix**: switches GPT-NeoX to `GELU_ERF` and adds save/load of hidden-activation metadata, with a warning for mismatched configs. Closes long-standing issue [#31456](https://github.com/ggml-org/llama.cpp/issues/31456). Existing GPT-NeoX/Pythia GGUFs may produce different (corrected) outputs; re-validate perplexity if you depend on the old tanh-GELU behavior. [PR #33441](https://github.com/ggml-org/llama.cpp/pull/33441)
- No version bump or API breakage in this window; `v0.7.0` (PR [#30603](https://github.com/ggml-org/llama.cpp/pull/30603)) was closed out previously and its release notes are referenced in today's stream.

## 3. New Model & Hardware Support
- **Quark (QuarkForCausalLM)** added: 16-layer hybrid — 12 local layers blending sliding-window attention (window 256, per-head sinks) with a gated short convolution, plus 4 global GQA layers; per-layer gated residuals from layer 0, YaRN on 1M-context checkpoints. [PR #34041](https://github.com/ggml-org/llama.cpp/pull/34041)
- **Hexagon toolchain manifest**: build now consumes a ggml toolchain manifest, sharing SDK/Android container selection and compiler validation across backends. [PR #34965](https://github.com/ggml-org/llama.cpp/pull/34965)
- **POWER10 (ISA 3.1) MMA kernels for Q4_K (8x4 repack)** — first repacked Q4_K path on ppc64le, using `xvi8ger4pp`. [PR #35323](https://github.com/ggml-org/llama.cpp/pull/35323)
- **Adreno 850 OpenCL**: new compiler-version parsing treats unparsed changelist strings as E17; enables correct device feature gating. [PR #30555](https://github.com/ggml-org/llama.cpp/pull/30555)
- **arm64 Windows Vulkan+OpenCL Adreno zip** added to CI releases for winget. [PR #35327](https://github.com/ggml-org/llama.cpp/pull/35327)

## 4. Performance & Optimization
- **OpenCL int8 attention scores for head 512** in coopmat flash-attention prefill (gemma-4 E4B global layers), plus shared score work at head 256 on Adreno 850. [PR #35324](https://github.com/ggml-org/llama.cpp/pull/35324)
- **OpenCL gated delta-net chunked prefill** with recurrent-cache fusions and mamba2 `ssm_scan` row fold. [PR #30183](https://github.com/ggml-org/llama.cpp/pull/30183)
- **OpenCL fused residual-add into rms_norm×w** — collapses `add → rms_norm → mul` into one dispatch for every pre-norm block. [PR #30184](https://github.com/ggml-org/llama.cpp/pull/30184)
- **CUDA MMQ re-quant of IQ2_S → Q8_0 on load** for the MMA path with exact max sub-block repacking (c=2). [PR #35307](https://github.com/ggml-org/llama.cpp/pull/35307)
- **CUDA MMVQ launch simplification** (single launch site, shared MoE fusion check, retained small-K/GB10 specializations). [PR #35142](https://github.com/ggml-org/llama.cpp/pull/35142)
- **CUDA small_k MMVQ on Hopper**: batch-1 token generation 1.02–1.10× faster on H200/H100 SXM for Q4_0/Q8_0/Q4_K/Q5_K/Q6_K. [PR #34982](https://github.com/ggml-org/llama.cpp/pull/34982)
- **HIP RDNA4 MMVQ warp sizing** by row length with widened 2–8 column blocks. [PR #35190](https://github.com/ggml-org/llama.cpp/pull/35190)
- **Metal M5 few-row MMA cap raised to 32 src1 rows** for Q4_0/Q8_0/Q4_K. [PR #34845](https://github.com/ggml-org/llama.cpp/pull/34845)
- **Vulkan**: Xe flash-attention prefill path enabled on Alchemist dGPUs. [PR #34423](https://github.com/ggml-org/llama.cpp/pull/34423)
- **RPC load parallelism** (`GGML_RPC_LOAD_THREADS`) targets 20–60% lower model load time by parallelizing cached tensor hashing. [PR #26291](https://github.com/ggml-org/llama.cpp/pull/26291)
- **Attention-mask fill optimization**: avoids per-element `ggml_fp32_to_fp16` calls inside the O(n²) loop (~7 ms CPU saved on a 2048-token batch). [PR #35270](https://github.com/ggml-org/llama.cpp/pull/35270)

## 5. Stability & Regressions
Ranked by severity:

1. **CUDA illegal memory access on Qwen4-35B-A3B** (`qwen4exp`) — two open reports: MTP replay path with `draft-mtp depth ≥ 2` ([#33673](https://github.com/ggml-org/llama.cpp/issues/33673)) and ~20K-token prefill with `-fa on`, OK with `-fa off` ([#33871](https://github.com/ggml-org/llama.cpp/issues/33871)). No fix PR linked yet.
2. **Vulkan `dequant_cache` regression on AMD RDNA1** — Qwen4 prefill -5% to -9%, prealloc_x growth; cache is enabled unconditionally but was tuned for coopmat2. [Issue #34753](https://github.com/ggml-org/llama.cpp/issues/34753)
3. **HIP prefill regression with MTP speculative decoding** — `--spec-type draft-mtp` cuts prompt throughput ~74–80% on HIP (Vulkan unaffected). [Issue #31495](https://github.com/ggml-org/llama.cpp/issues/31495)
4. **Multimodal (mtmd) prompt processing ~3.5× slower on aarch64 CPU** since b12211 (F16 mmproj); text-only unaffected. [Issue #32712](https://github.com/ggml-org/llama.cpp/issues/32712)
5. **SYCL bf16 GEMV slow path** — non-contiguous bf16 src0 misses F16 fast-path chain; measured 1319× slowdown on a single Qwen4-A3B `ple_conv1d` op (83.9% of decode device time). [Issue #34322](https://github.com/ggml-org/llama.cpp/issues/34322)
6. **Vulkan RADV gfx1100**: Qwen4-35B-A3B IQ3_S + `--ple` degenerates into `'0000...'`/`'/'` spam; works on ROCm. [Issue #34525](https://github.com/ggml-org/llama.cpp/issues/34525)
7. **Vulkan coopmat1 FA numeric**: output shifts by 1 fp16 ulp when a masked KV cell's V is negative (0 × negative V = −0) on RDNA3/3.5. [Issue #34760](https://github.com/ggml-org/llama.cpp/issues/34760)
8. **Server cache reuse disabled for IMROPE models (Qwen3.5)** — full re-prefill on every follow-up turn. [Issue #32316](https://github.com/ggml-org/llama.cpp/issues/32316)
9. **ROCm/HIP**: Mistral 5 Nano flash-attention multi-tilt bug after ubatch 64. [Issue #35129](https://github.com/ggml-org/llama.cpp/issues/35129)
10. **Build**: `__builtin_ia32_sttilecfg` compile failure on GCC 13 + CUDA. [Issue #35091](https://github.com/ggml-org/llama.cpp/issues/35091)

Fixed/closed today: HIP `--split-mode tensor` load hang since #33482 ([#34919](https://github.com/ggml-org/llama.cpp/issues/34919), closed); CUDA pool2d warp OOB read fix PR opened ([#35336](https://github.com/ggml-org/llama.cpp/pull/35336)); circular padding of empty dims now rejected at graph construction ([#35335](https://github.com/ggml-org/llama.cpp/pull/35335)).

## 6. What This Means for Application Developers
- **Quantization choice is increasingly backend-dependent.** IQ2_S on CUDA now gets silently re-quantized to Q8_0 for MMQ — great for throughput, but validate quality if you rely on IQ2_S's exact numerics. Similarly, GPT-NeoX now uses exact erf GELU; regenerate reference outputs for regression suites.
- **Long-context and hybrid architectures are the active frontier.** Quark and gated delta-net support mean more efficient attention variants (sliding-window + conv hybrid, Mamba-style SSM) are landing directly in llama.cpp. If you serve 100K+ context, keep an eye on the QSA K/V mmap PR ([#34174](https://github.com/ggml-org/llama.cpp/pull/34174)) as a way to overflow context to host memory.
- **Agent workloads on CUDA + flash-attention + MTP need caution.** The two open Qwen4-35B-A3B IMA reports ([#33673](https://github.com/ggml-org/llama.cpp/issues/33673), [#33871](https://github.com/ggml-org/llama.cpp/issues/33871)) both involve `-fa on`; disabling FA is a known workaround. If you use speculative decoding on HIP, expect large prefill penalties today.
- **Prompt-cache behavior matters for multi-turn apps.** IMROPE models (Qwen3.5) currently re-prefill every turn ([#32316](https://github.com/ggml-org/llama.cpp/issues/32316)) — budget for it or pin an earlier build if latency-sensitive.
- **RPC/plugin story is maturing.** The distilled plugin framework ([#34655](https://github.com/ggml-org/llama.cpp/pull/34655)) and RPC load-thread parallelism ([#26291](https://github.com/ggml-org/llama.cpp/pull/26291)) point toward faster distributed and heterogeneous deployments; worth tracking if you run multi-node inference.

---
*Sources: [llama.cpp releases b13549–b13559](https://github.com/ggml-org/llama.cpp/releases), [issue tracker](https://github.com/ggml-org/llama.cpp/issues), [pull requests](https://github.com/ggml-org/llama.cpp/pulls).*

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-21

## Today's Highlights

No new releases landed in the last 24 hours, but the issue tracker is unusually active around **GPU-runner crashes and correctness bugs**: a Pascal (sm_61) regression in 0.40.23 that breaks `qwen3:32b`, an intermittent ROCm segfault on gfx1150 with `gemma4:31b`, and a CUDA illegal-memory-access on DGX Spark. In parallel, a cluster of storage-durability and normalization bugs surfaced with same-day fix PRs (fsync-before-rename, float32 embedding overflow, UTF-8 truncation, transcription spacing).

## Releases & Breaking Changes

None in the last 24h. However, two configuration-relevant landings are in flight that should be tracked by anyone running Ollama behind a shared listener:

- **`OLLAMA_READ_ONLY` proposed** — an opt-in guard that 403s state-changing routes (pull, push, create, copy, delete, blob upload, signout) while leaving generation, embeddings, show, and list working. [PR #20692](https://github.com/ollama/ollama/pull/20692)
- **Windows silent-install behavior fix** — `app/ollama.iss` was launching `ollama app.exe` after silent updates; `skipifsilent` is being added. [Issue #20715](https://github.com/ollama/ollama/issues/20715) · [PR #20716](https://github.com/ollama/ollama/pull/20716)

## New Model & Hardware Support

- **Model request: Terminus 1** — 1.7B multilingual (spark2_5 hybrid sliding/full attention, 32K trained ctx). No maintainer response yet. [Issue #20528](https://github.com/ollama/ollama/issues/20528)
- **Feature request: native text-to-image via sdcpp backend** — mirrors the existing llamacpp design; would extend the unified CLI/REST surface beyond text. [Issue #20717](https://github.com/ollama/ollama/issues/20717)
- **ROCm gfx1150 (Radeon 890M)** — mitigation PR disables HIP graphs specifically for Gemma 4 31B on single-GPU Linux gfx1150 to work around intermittent segfaults. [PR #20702](https://github.com/ollama/ollama/pull/20702)
- **llama.cpp bump to b13514** — explicit fix for Muse Glimmer 1.5 vision requests returning HTTP 500 or "token repeat limit reached" when the vision projector runs on GPU. [PR #20713](https://github.com/ollama/ollama/pull/20713)

## Performance & Optimization

- **Small-GPU memory fit** — llama.cpp `--fit` keeps a fixed 1024 MiB free, which on a 4 GiB card strands layers on CPU. Report: `qwen2.5-coder:7b-instruct-q3_K_M` at ctx 4096 loaded 22/29 layers and did 8.5 tok/s; with `num_gpu 99` all 29 layers loaded at 13.1 tok/s. PR scales the free-memory target with GPU size. [PR #20116](https://github.com/ollama/ollama/pull/20116)
- **Harmony parser buffer leak** — `HarmonyParser.lifetimeAcc` is appended to on every `AddContent` but never read, keeping a second full copy of streamed output alive per request. Dead-buffer removal proposed. [PR #20723](https://github.com/ollama/ollama/pull/20723)
- **OpenAI `/v1/responses` quadratic concat** — 512 parts × 256 bytes assembling 128 KiB allocates ~34 MiB due to repeated `+=`. One-shot join proposed. [PR #20714](https://github.com/ollama/ollama/pull/20714)
- **MLX aligned-prefill cache reuse** — long cached prefixes still triggered full prompt reprocessing on models requiring aligned prefill. Preserve reusable aligned checkpoints during soft eviction. [PR #20640](https://github.com/ollama/ollama/pull/20640)
- **OpenAI timings precision** — `ToTimings` truncates to whole milliseconds; a 0.5 ms prompt reports 0 tok/s, 12.5 ms generation reports 166.67 instead of 160 tok/s. Sub-ms precision PR (currently closed). [PR #20703](https://github.com/ollama/ollama/pull/20703)

## Stability & Regressions

Ranked by severity:

1. **Pascal (sm_61) regression in 0.40.23** — `qwen3:32b` fails to load on GTX 1060 with "CUDA error: too many resources requested for launch"; 0.40.22 works. Blocks all `/api/chat` requests; runner crashes ~90 s after load. [Issue #20619](https://github.com/ollama/ollama/issues/20619)
2. **ROCm gfx1150 segfault** — `gemma4:31b` on Radeon 890M (AMD Ryzen AI APU) intermittently SIGSEGVs during generation with plain-text prompts. Mitigation PR exists. [Issue #20691](https://github.com/ollama/ollama/issues/20691) · [PR #20702](https://github.com/ollama/ollama/pull/20702)
3. **CUDA illegal memory access on DGX Spark** — `nemotron-3-nano:4b` intermittently returns HTTP 500 with Xid 31 after one successful request. [Issue #20628](https://github.com/ollama/ollama/issues/20628)
4. **MLX prefix-cache memory leak** — `qwen3.8-flash-next:125b-mlx` on M5 Ultra grows ~0.6 GiB per distinct prompt; snapshots are paged out but never evicted. [Issue #19891](https://github.com/ollama/ollama/issues/19891)
5. **Windows RTX 5090 runner disconnect** — Ollama 0.40.13 intermittently loses the internal model runner during native tool-calling, returning HTTP 500 on `/tokenize`, and web-search flows in Open WebUI. Affects Muse Glimmer 30B and others. [Issue #19439](https://github.com/ollama/ollama/issues/19439)
6. **Blob/manifest durability** — writes lack `fsync` before rename, leaving 0-byte files after power loss that break delete and GC. [Issue #20704](https://github.com/ollama/ollama/issues/20704)
7. **Corrupted blob silently accepted** — digest-mismatched blobs are kept; `list` reports healthy, restart and `pull` do not repair. [Issue #17520](https://github.com/ollama/ollama/issues/17520)
8. **Embedding normalization overflow** — large finite float32 values overflow the sum-of-squares to inf, scale becomes 0, `/api/embed` returns all-zero vectors silently. Fix PR accumulates in float64. [Issue #20719](https://github.com/ollama/ollama/issues/20719) · [PR #20720](https://github.com/ollama/ollama/pull/20720)
9. **Muse Glimmer 1.5 vision on RTX 4090** — HTTP 500 / token repetition; workaround is `LLAMA_ARG_MMPROJ_OFFLOAD=0`. Version bump to b13514 is the proper fix. [Issue #20712](https://github.com/ollama/ollama/issues/20712) · [PR #20713](https://github.com/ollama/ollama/pull/20713)
10. **Transcription punctuation spacing** — clip boundaries insert a space before leading punctuation (`hello , world`). Fix PR joins without extra separators. [Issue #20721](https://github.com/ollama/ollama/issues/20721) · [PR #20722](https://github.com/ollama/ollama/pull/20722)
11. **UTF-8 truncation in web tools** — page text truncated at byte offset, splitting multi-byte runes and delivering invalid UTF-8 to the model. [PR #20705](https://github.com/ollama/ollama/pull/20705)
12. **Compaction call/result mismatch** — repeated compaction can retain a summary result without its matching call, breaking Codex Desktop sessions using DeepSeek. [Issue #19623](https://github.com/ollama/ollama/issues/19623)
13. **Windows GPU probe console flashes** — short-lived black console windows flash from GPU discovery subprocesses under `ollama serve`. [Issue #18954](https://github.com/ollama/ollama/issues/18954)
14. **Windows autostart unquoted path (CWE-428)** — profile paths with spaces trigger the "How do you want to open this file?" prompt at login. [Issue #20671](https://github.com/ollama/ollama/issues/20671)
15. **Registry push retry stuck on 404** — retrying a PATCH after a lost response resends the same Content-Range, failing with `BLOB_UPLOAD_INVALID` forever. [PR #20709](https://github.com/ollama/ollama/pull/20709)
16. **`glm-ocr` regression in 0.35.1** — "Table Recognition:" returns plain text / loops with "token repeat limit reached" on some document images. [Issue #18810](https://github.com/ollama/ollama/issues/18810)

## What This Means for Application Developers

- **Pin versions in production.** The 0.40.22 → 0.40.23 jump broke `qwen3:32b` on Pascal, and multiple 0.40.x reports (RTX 5090 tool calling, Muse Glimmer vision on 4090) sit in the same release window. Treat minor bumps as candidate regressions until you've validated your exact GPU + model + tool-calling path.
- **Tool calling is the highest-risk surface right now.** Issue #19439 and #20712 both implicate vision/tool-call runs on Windows+high-end NVIDIA. If you're building agents on Open WebUI or similar gateways, budget for retries and monitor `/tokenize` 500s as a leading signal of runner disconnect.
- **If you expose Ollama beyond localhost, watch `OLLAMA_READ_ONLY`.** Today the only defense against remote pull/push/delete is an external proxy; PR #20692 would let you reject state-changing routes at the server. Worth tracking for edge/multi-tenant deployments.
- **Embedding consumers should sanity-check for all-zero vectors** after any large-magnitude input; PR #20720 fixes the float64 accumulation but is not yet merged.
- **Storage-side guarantees are weak today.** The fsync and digest-verification issues (#20704, #17520) mean a power loss or bad pull can silently corrupt your model store with no repair path. Back up `~/.ollama` (or your configured store) if you depend on model availability.
- **Quantized small-GPU setups may be leaving throughput on the table** — see the 8.5 → 13.1 tok/s delta in PR #20116. If you're CPU/GPU-split on a 4–8 GiB card, `num_gpu` tuning is worth an experiment until that PR lands.
- **Muse Glimmer 1.5 users on multi-modal workloads** have two options now: set `LLAMA_ARG_MMPROJ_OFFLOAD=0` or wait for the b13514 version bump (PR #20713).

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-21

## Today's Highlights

No releases in the last 24h, but issue and PR traffic is heavy (42 issues, 373 PRs updated). The dominant theme is **memory and resource growth at scale**: a 61-comment RAM-leak thread (#12685) and a new report that MCP request cost scales linearly with server count (#59176) both point at long-running proxy deployments degrading over time. Separately, several regressions tied to the 1.114.x line surfaced — missing Admin UI in PyPI wheels (#59341), broken provider metadata after upgrade (#59922), and a Databricks tool-only response crash (#48637).

## Releases & Breaking Changes

No releases published in the last 24h.

Packaging/regression notes that affect upgrade decisions:
- **1.114.0 PyPI wheels ship without the Admin UI** (`_experimental/out` missing), so `/ui` returns 404 on pip-based installs. [#59341](https://github.com/BerriAI/litellm/issues/59341)
- **Anthropic batch pass-through cost is always $0 on pip installs** — the wheel has no `litellm/enterprise`, so the `managed_files` hook never registers and `CheckBatchCost` has nothing to price. [#60039](https://github.com/BerriAI/litellm/issues/60039)
- **Databricks tool-only responses crash** in `resolve_reasoning_and_content` with `KeyError: content` when reasoning is disabled. [#48637](https://github.com/BerriAI/litellm/issues/48637)
- **Bedrock rerank deployments with `model_id` + `base_model` are never created** since v1.106.2; `_PricingModelInfo` rejects `mode='rerank'`. [#48545](https://github.com/BerriAI/litellm/issues/48545)

## New Model & Hardware Support

- **Azure `gpt-6.3-astra` audio metadata gap**: the cost map reports audio input for the OpenAI entry but not the Azure entries, so catalogs show text/image only. [#60021](https://github.com/BerriAI/litellm/issues/60021)
- **Azure Foundry `gpt-6.1-terra` pricing missing** (0 entries) despite GA availability. [#48571](https://github.com/BerriAI/litellm/issues/48571)
- **Models table ignores `input_cost_per_second`** — duration-billed models show `-` in the Costs column. [#60024](https://github.com/BerriAI/litellm/issues/60024)

No new CUDA/ROCm/Metal/quantization backends in this window.

## Performance & Optimization

- **Heavy RAM usage over time** (61 comments, 22 👍): proxy RAM grows across days of mixed proxy/pass-through traffic and is never released until restart; monitoring eventually triggers alerts. This remains the highest-signal scalability issue open. [#12685](https://github.com/BerriAI/litellm/issues/12685)
- **MCP per-request cost grows with server count**: with 30 MCP servers, a warm `tools/call` through `/mcp` costs ~2× the CPU on v1.113.5 vs v1.104.x; py-spy points at `proxy/mcp_server` re-serializing each server config 4× per request and deep-copying all servers in `CatalogSnapshots`. [#59176](https://github.com/BerriAI/litellm/issues/59176)
- **Prompt-cache miss fix**: Vertex AI Claude `/v1/messages` was putting `messages` before `system`/`tools`, causing ~40% prompt-cache misses on multi-turn conversations (Python and Rust transports). Marked CLOSED. [#59899](https://github.com/BerriAI/litellm/issues/59899)
- **Router max_parallel_requests slot counter expires after 600s while calls are in flight**, admitting a second full cap alongside the first batch — PR open. [#53086](https://github.com/BerriAI/litellm/pull/53086)
- **Cache read rate override fix**: a deployment's own cache read price was being replaced by the model's long-context rate on long prompts — PR open. [#59661](https://github.com/BerriAI/litellm/pull/59661)

## Stability & Regressions

Ranked by severity:

1. **[P1] Admin UI missing from 1.114.0 wheels** — `/ui` 404s on pip installs; API still works. [#59341](https://github.com/BerriAI/litellm/issues/59341)
2. **[P1] Bedrock rerank deployment never created** — startup validation error, deployment silently skipped. [#48545](https://github.com/BerriAI/litellm/issues/48545)
3. **[P1] MCP CPU scaling with server count** — 2× regression vs 1.104.x, grows with servers. [#59176](https://github.com/BerriAI/litellm/issues/59176)
4. **[P2] RAM growth never released** — long-running proxy degradation. [#12685](https://github.com/BerriAI/litellm/issues/12685)
5. **[P2] MCP auto-execute hijacks client-side `tool_use`** from Claude Code and similar agentic clients when `require_approval: "never"`, breaking all non-MCP tools with "Error executing tool". [#37031](https://github.com/BerriAI/litellm/issues/37031)
6. **[P2] Post-upgrade errors on 1.114.1** — `'NoneType' object has no attribute '__aiter__'` plus Vertex AI 429s after model list update. [#59922](https://github.com/BerriAI/litellm/issues/59922)
7. **[P2] Databricks tool-only response crash** — `KeyError: content`. [#48637](https://github.com/BerriAI/litellm/issues/48637)
8. **[P2] Azure realtime transcription sessions build deprecated preview URL** — 404 on GA. [#60017](https://github.com/BerriAI/litellm/issues/60017)
9. **[P2] OTel v1 dangling-span write** after `post_call_failure_hook` writes to an already-ended span. [#55684](https://github.com/BerriAI/litellm/issues/55684)
10. **[P2] `websearch_interception` on `/v1/responses`** breaks forced `tool_choice` (400 for `web_search`, empty output for `required`). [#59720](https://github.com/BerriAI/litellm/issues/59720)
11. **[P2] Message redaction does not reach `raw_gen_ai_request` span** — raw provider payload still attached. [#44504](https://github.com/BerriAI/litellm/issues/44504)
12. **[P2] TPM reservation counts Responses `input_audio` data URL as text**. [#59666](https://github.com/BerriAI/litellm/issues/59666)
13. **[P2] Per-user usage inflated** — every request counted once per tag in User Agent Activity. [#56326](https://github.com/BerriAI/litellm/issues/56326)
14. **[P2] `llm_requests_hanging` false positives** under sustained fast load due to mismatched TTLs. [#43285](https://github.com/BerriAI/litellm/issues/43285)
15. **[P3] Intentional budget rejections flagged as bugs** with the one-click bug banner. [#48561](https://github.com/BerriAI/litellm/issues/48561)

Fix PRs exist for several: MCP JWT signing on scoped policy lists ([#59893](https://github.com/BerriAI/litellm/pull/59893)), Databricks Grok reasoning replay ([#59892](https://github.com/BerriAI/litellm/pull/59892)), MCP proxy startup on non-text descriptions ([#59891](https://github.com/BerriAI/litellm/pull/59891)), unprefixed base model provider metadata ([#60122](https://github.com/BerriAI/litellm/pull/60122), [#60123](https://github.com/BerriAI/litellm/pull/60123)), and rollup batch requeue on malformed prisma replies ([#60060](https://github.com/BerriAI/litellm/pull/60060)).

## What This Means for Application Developers

- **Pin your proxy version if you rely on the Admin UI or batch cost tracking.** The 1.114.0 wheel regression and the $0 Anthropic batch spend bug both hit pip-based deployments; verify these paths after any upgrade.
- **Long-running proxies need memory hygiene.** If you run the gateway for days without restart, watch RSS — #12685 is unfixed and the only known mitigation is restarting. Plan for periodic recycling or resource limits.
- **MCP-heavy configs should be sized deliberately.** Per-request CPU scales with the number of configured MCP servers (#59176). If you have dozens of servers, expect elevated baseline CPU and consider whether all are needed on one gateway.
- **Agentic clients + MCP auto-execute is a footgun.** If you serve Claude Code or similar clients that send their own tools, `require_approval: "never"` on an MCP tool can hijack the tool-use loop and break client-side tools (#37031). Prefer approval gating until fixed.
- **Prompt caching on Vertex AI Claude improved.** If you were paying full cache-write costs on multi-turn `/v1/messages` traffic, the ~40% miss rate from key ordering is resolved (#59899) — worth re-measuring your cache hit ratio.
- **Watch your spend accounting on passthrough routes.** Typesafe passthrough calls logging $0 ([#42206](https://github.com/BerriAI/litellm/pull/42206)) and batch passthrough ([#60039](https://github.com/BerriAI/litellm/issues/60039)) can silently under-bill, which means key budgets won't enforce as expected.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-21

## 1. Today's Highlights

No new releases in the last 24h, but a large wave of open PRs from maintainer `danielhanchen` reshapes Studio's **agent worker and tooling surface** — read-only defaults for Claude/Codex subagents, tool-set selection for Claude Code and Pi, real-agent CI fixtures, and a new `unsloth start doctor` diagnostics command. Multiple **AMD ROCm and Apple Silicon regressions** surfaced in parallel: Qwen4-35B-A3B issues on R9700 (non-finite logits), Windows/AMD throughput cliffs tied to expert RAM locking and `--fit-target` defaults, and a Metal lazy-embedding discount being disabled by pass-through LoRAs. Fix PRs are landing for the Rockchip-style edge cases around download-speed validation, gradient accumulation resume, and AppImage tray/WebKit startup.

## 2. Releases & Breaking Changes

None. No new tags in the last 24h.

## 3. New Model & Hardware Support

- **LFM3-Audio / Omni TTS on MLX** — PR #24726 extends MLX support from speech-to-speech to TTS, surfacing both models in the Studio Audio page and enabling Speak / Read-Aloud in chat. https://github.com/unslothai/unsloth/pull/24726
- **Hermes and OpenClaw gateway workers** — PR #24720 adds local delegation for API-key-backed Hermes and OpenClaw agents, plus an Agents-tab health panel. https://github.com/unslothai/unsloth/pull/24720
- **Claude Code and Pi tool-set selection** — PR #24718 adds `--tools minimal|coding|auto` for both clients. https://github.com/unslothai/unsloth/pull/24718
- **Python sandbox accepts chat images** — PR #24481 passes image attachments into the Python sandbox so vision models can inspect crops programmatically. https://github.com/unslothai/unsloth/pull/24481
- **Chat image via custom model folders** (ComfyUI-style) — feature request #24676. https://github.com/unslothai/unsloth/issues/24676

## 4. Performance & Optimization

- **CPU FP4 dot for NVFP4 weights** — PR #24731 sets `GGML_CPU_FP4_ROWS4=2` on llama-server launches where NVFP4 runs on CPU; reported **+22–28% CPU prefill**, kill switch `UNSLOTH_CPU_FP4_ROWS4=off`. https://github.com/unslothai/unsloth/pull/24731
- **Metal lazy-embedding bug** — PR #24729 fixes #24685, where any pass-through adapter (`--lora`, `--lora-scaled`, `--control-vector*`) disabled both Metal embedding discounts. https://github.com/unslothai/unsloth/pull/24729
- **KV preemption and `--kv-resident-seqs`** — PR #24712 lets llama-server park KV in host RAM without costing user slots and caps resident windows only where it buys context. https://github.com/unslothai/unsloth/pull/24712
- **Single-slot prompt reuse** — PR #24721 reserves room for a short title alongside one saved GGUF state within existing host memory limits. https://github.com/unslothai/unsloth/pull/24721
- **Reported regressions (open):** Qwen4-35B-A3B on Windows + AMD RX 7900 GRE runs **13–34 tok/s without expert RAM locking vs ~79 tok/s locked** (#24172, closed), and **54–57 tok/s at default `--fit-target 512` vs ~75 tok/s at 992** (#24637). `GGML_CUDA_KEEPALIVE=1` (Studio Windows single-GPU default) causes a **3–4× decode regression** with MTP speculative decoding (#24671). https://github.com/unslothai/unsloth/issues/24172 · https://github.com/unslothai/unsloth/issues/24637 · https://github.com/unslothai/unsloth/issues/24671

## 5. Stability & Regressions

Ranked by severity:

1. **ROCm non-finite logits (R9700 / gfx1201)** — #24619: server aborts requests with `the model produced non-finite logits; the slot state was reset` on Qwen4-35B-A3B, with and without speculative decoding. Related to #24126. No fix PR yet. https://github.com/unslothai/unsloth/issues/24619
2. **llama.cpp load failure on ROCm for Qwen4-35B-A3B (Q6/Q8)** — #24597, open, Unsloth fork binary on ROCm. https://github.com/unslothai/unsloth/issues/24597
3. **Desktop AppImage WebKit SIGTRAP crash-loop on Arch/CachyOS** — #24651, triggered after loading a model when `libayatana-appindicator` is missing. **Fix PR #24660** falls back to host WebKitGTK instead of the bundled runtime. https://github.com/unslothai/unsloth/issues/24651 · https://github.com/unslothai/unsloth/pull/24660
4. **Rockchip/uv install failures** — #24546 (closed): `uv 0.14.0` rejects `amdclang++` in `rocm-sdk-core` console scripts, breaking the AMD ROCm PyTorch path in `install.sh`. https://github.com/unslothai/unsloth/issues/24546
5. **Docker images not published since v0.1.935** — #24582: pip shim selfcheck fails on `uv 0.13.17`'s new `--tls-ca-store` flag; CI/publishing failure, not local. https://github.com/unslothai/unsloth/issues/24582
6. **`train_on_responses_only(..., response_part="")` misclassification** — #24690: real `` markers on Qwen4 are treated as forged, dropping 100% of thinking rows. https://github.com/unslothai/unsloth/issues/24690
7. **Layer-major gradient accumulation silently disabled on SFTTrainer** — #24691: `_INSTANCE_OK` misses `_save_optimizer_and_scheduler` injected by `install_portable_resume`. **Fix PR #24695**. https://github.com/unslothai/unsloth/issues/24691 · https://github.com/unslothai/unsloth/pull/24695
8. **Windows `block_swap` double-counts host buffers** — #24692: `_host_swaps=True` with pagefile + uncapped 15% `_host_reserve` causes unnecessary disk spill on 96 GB RAM. https://github.com/unslothai/unsloth/issues/24692
9. **`set_download_speed_limit_mbps(False)` silently clears limit** — #24632 (closed): `False == 0` bypasses `normalize_speed_limit_mbps`. **Fix PR #24634**. https://github.com/unslothai/unsloth/issues/24632 · https://github.com/unslothai/unsloth/pull/24634
10. **Studio Remote Access: misleading shutdown errors, empty conversation lists** — #24711. **Fix PRs #24732 (browser read retries).** https://github.com/unslothai/unsloth/issues/24711 · https://github.com/unslothai/unsloth/pull/24732
11. **Studio web_search always returns "No results found"** — #16664: ddgs request lacks `Accept` header (DuckDuckGo returns 202) and `yandex` is missing from the engine allow-list. https://github.com/unslothai/unsloth/issues/16664
12. **Desktop splash-screen freeze on Ubuntu/WebKit** — #24580, open, no fix PR referenced. https://github.com/unslothai/unsloth/issues/24580
13. **Long image generations complete but not shown until queue state changes** — #24588 (distinct from fixed #13781). https://github.com/unslothai/unsloth/issues/24588

## 6. What This Means for Application Developers

- **Agent runtime is hardening fast.** The read-only-by-default posture for explicit Claude/Codex workers (#24719) and the `--tools minimal|coding|auto` selector (#24718) mean you can now run agent subagents with tighter blast radius and predictable tool surfaces. If you rely on automatic routing, editing behavior is unchanged; only *explicitly restricted* parents stay restrictive.
- **Diagnostics are getting first-class.** `unsloth start doctor [agent] --json` (#24715) checks PATH, Studio access, loaded model, per-request context, cache allocation and client budget warnings without starting a client. Pair with the Agents-tab health panel (#24720) for production triage.
- **AMD ROCm is the rocky edge right now.** If you are on R9700/gfx1201 or RX 7900, pin away from Qwen4-35B-A3B Q6/Q8 until #24597 and #24619 land, and watch `--fit-target` and `GGML_CUDA_KEEPALIVE` settings — they are worth 2–4× on this class of hardware.
- **Check for the gradient-accumulation trap if you use `install_portable_resume`.** #24691 silently disables the layer-major path on SFTTrainer; #24695 is the fix. Similarly, review `train_on_responses_only` sentinel handling on Qwen4 (#24690) before shipping thinking-mode SFT.
- **LLM gateway builders**: PR #24722 adds opt-in compatibility tests against real Claude print and Codex app-server clients; PR #24728 strengthens cache-token accounting in CI (distinguishing graph reuse from evaluated input in Chat Completions and Responses). Worth reading if you emulate either upstream API.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*