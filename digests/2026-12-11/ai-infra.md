# AI Infrastructure Digest 2026-12-11

> Generated: 2026-12-11 10:51 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Ecosystem
**Date: 2026-12-11**

---

## 1. Ecosystem Overview

The ecosystem is converging on three shared concerns: **determinism/correctness** (vLLM, SGLang, llama.cpp all report greedy-decoding non-determinism or silent numerical corruption in this cycle), **KV cache as a first-class scheduling primitive** (session-aware reuse, hybrid/SSM memory accounting, P/D disaggregation), and **frontend/protocol transition** (vLLM's Rust server migration, LiteLLM's Rust FIPS bridge, SGLang's expanding gRPC surface). On the performance side, the frontier has shifted from naive kernel throughput to **batch-invariance, MoE expert bandwidth, and speculative-decoding memory economics**. Meanwhile, the safety/ops layer is showing strain: LiteLLM disclosed five CVEs in a hard dependency, Ollama reported a BSOD-on-Windows-ROCm case, and multiple gateways have silently-dropped tool-call or approval controls. The net picture is an ecosystem that is *fast on capability, uneven on correctness*, with application developers increasingly responsible for defenses that higher layers were assumed to provide.

---

## 2. Activity Comparison

| Project | Layer | Issue activity (today) | PR activity (today) | Release status | Notable count signal |
|---|---|---|---|---|---|
| **vLLM** | Serving engine (Python/Rust, GPU) | Very high — multiple critical trackers w/ 40–68 comments | High — ~15+ referenced PRs, mostly non-blocking fixes | No release in 24h | 3 critical determinism/correctness issues; Rust frontend migration trackers |
| **SGLang** | Serving engine (GPU, multimodal-heavy) | High — CUDA coredump + flaky-test trackers active | High — 10+ PRs, incl. 6 perf PRs | No release in 24h | CI: 2 broken / 9 flaky / 911 recently fixed |
| **llama.cpp** | Local runtime (edge/consumer HW) | Medium — ~10 open regressions listed | High — 2 releases (b13170, b13171) + ~10 PRs | **2 builds shipped** | 1 breaking-ish (RPC custom-op), 2 critical CUDA IMA classes |
| **Ollama** | Local runtime / dev UX | High — hybrid/SSM memory bugs dominate | Medium — ~8 PRs, 2 mergeable | No release in 24h | 1 BSOD-class issue, 3 memory-accounting regressions |
| **LiteLLM** | LLM gateway / proxy | High — 1 CVE cluster (5 CVEs), ~5 severe regressions | High — release batch + ~5 fix PRs | **v1.108.30 LTS + 4 dev/RC tags + FIPS backport** | Security event: `orjson` CVE range covers shipped lockfile |
| **Unsloth** | Fine-tuning / local serving runtime | Medium — ~7 open regressions, mostly Studio | High — 1 release + ~6 PRs | **v0.1.932-beta** | Studio maturing into agent runtime; web search broken |

**Reading the table:** llama.cpp, LiteLLM, and Unsloth are shipping; vLLM and SGLang are in pre-release consolidation (heavy issue traffic, no cut). Ollama sits between — high bug signal, low shipment cadence.

---

## 3. Model Support Race

| Model / architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth | LiteLLM |
|---|---|---|---|---|---|---|
| **Qwen4 / Qwen4 MoE (35B-A3B)** | — | ⚠️ open correctness bugs (QSA SM80 fail, token-count fallback) | ✅ qwen4exp (FP8 KV PR open) | ✅ MLX/Metal kernels landing | ✅ **Primary beneficiary of v0.1.932** | — |
| **Qwen3.8-Flash-Next** | ⚠️ non-determinism bug (#54521), ROCm perf plan | ⚠️ HiCache backup fail | — | ✅ MLX/Metal QSA fusion | ✅ | — |
| **GLM-5.3-Flash** | ⚠️ long-decode degeneration; perf work active | ✅ Intel CPU KDA decode | ⚠️ feature request only (18👍, unlanded) | — | — | — |
| **DeepSeek V4 / V4.1** | ⚠️ prefix-cache 0% hit | ✅ VPP upstreaming | ✅ **b13145 landed** (prompt-proc + DSpark) | — | — | — |
| **MiniMax M2.7/M3** | ⚠️ NCCL deadlock + reasoning leak | — | — | — | — | — |
| **Inkling 2 Small** | ✅ PR #73631 (GB300 offload) | — | ✅ padded-vocab logit copy fix | ✅ PR #20371 (registration) | — | — |
| **Gemma 4** | ⚠️ tool-call parsing fixes open | — | ⚠️ grammar loops | ✅ Audio docs + e2b | — | — |
| **Nemotron VL (quantized)** | ✅ PR #71870 | — | — | — | — | — |

**Who's ahead:**
- **llama.cpp** has the cleanest *landed* model-support record this cycle (DeepSeek V4.1, DSpark, RVV F16/F8, SpacemiT IME2), plus an active qwen4exp FP8 KV path.
- **Unsloth** owns the Qwen4 optimization narrative end-to-end (train → serve), but it's a single-family bet.
- **vLLM** has the broadest *breadth* of support work but is carrying the most model-specific correctness debt (Qwen3.8-Flash-Next, GLM-5.3, MiniMax-M3, DeepSeek-V4-Flash).
- **SGLang** is strong on Qwen4/VL feature surface but visibly behind on Qwen4 correctness on older hardware (SM80/A100).
- **Ollama** is racing to register new architectures (Inkling 2) but showing a regression pattern on existing ones (qwen2.5vl unrecognized on 0.40.21).

---

## 4. Performance Frontier

Where each project is spending optimization effort today:

| Concentration area | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **KV cache** | Agentic reuse hints (#52113, #69888); prefix-cache bug | Session-aware KV orchestration; streamed KV events | qwen4exp FP8 KV cache; pinned context checkpoints | **KV type ignored** (f16 forced on MLX); recurrent-block estimator | — |
| **Batching / scheduling** | Batch-invariant MoE kernels (#73632); scheduler deferred-prefill scan | Grouped decode split-loop (**82% GB200 FP8 fix**) | In-graph MoE cache lookup | Per-runner barrier; `loadedMu` contention fix | — |
| **Quantization** | AWQ-on-ROCm path alignment | — | SpacemiT IME2 F8→Q8 repack | — | EXL3 (broken in Studio) |
| **Distributed serving** | NixlConnector P/D; NCCL weight-update retry | FlashInfer one-sided A2A w/ attn TP inside DP-attn | RPC hardening | — | — |
| **Kernels** | Triton tensor descriptors; `torch.accelerator` migration | Triton split-loop; VL mrope on device | Vulkan fused MoE; CUDA MMVF + one-warp-per-row; RVV | MLX QSA / MoE routed-expert / MXFP8 fusion | Qwen4 NVIDIA/AMD/Mac pass |
| **Speculative decoding** | — | DFlash/Kimi MI35x | Draft-context buffer sharing | `draft_ngram` API option | **MTP drafter retention under VRAM pressure** |

**Key takeaway:** KV cache is the shared battleground across *all* layers — but the failure modes differ. vLLM/SGLang are optimizing *reuse*; Ollama is still fixing *accounting*; llama.cpp is fixing *dtype and allocation*. Batch-invariance is emerging as a formal product requirement (vLLM's `VLLM_BATCH_INVARIANT` + `reproducible=True` RFC), which effectively raises the bar for every competitor.

---

## 5. Layer Positioning

| Layer | Projects | What they own | What they don't |
|---|---|---|---|
| **High-throughput serving engine** | vLLM, SGLang | Paged KV, continuous batching, P/D disaggregation, multi-GPU/TP/EP, engine-level SLOs | Developer-local ergonomics; model authoring; auth/billing |
| **Local / on-device runtime** | llama.cpp, Ollama | GGUF/quantized execution across heterogeneous HW (Vulkan, Metal, RPC, RISC-V, Snapdragon) | Datacenter scale-out; centralized policy |
| **LLM gateway / proxy** | LiteLLM | Multi-provider routing, translation shims, budgets, keys, observability, FIPS | Model execution; kernel performance |
| **Training / fine-tuning + local serve** | Unsloth | LoRA/QLoRA, Qwen-family tuning, exporting to llama.cpp-compatible artifacts, now Studio agent runtime | Production-scale serving SLOs |
| **Adjacent (referenced, not profiled)** | NixlConnector, Mooncake, FlashInfer, AITER, MUSA | Transport, caching, kernel backends | — |

The clean production topology today: **Unsloth (fine-tune) → llama.cpp/Ollama (local eval/serve) → vLLM/SGLang (production serve) → LiteLLM (gateway/federation)**. The fault lines are exactly where one layer's assumption leaks into another — e.g., Unsloth's `--lora-scaled` export incompatibility with llama.cpp (#22638), or LiteLLM's Gemini URL-fetch semantics changing what vLLM/SGLang users must handle.

---

## 6. Trend Signals

**T1 — Determinism is becoming a first-class API contract, not a nicety.**
vLLM (`#70917`, `#73632`), SGLang (`#55793`, `#56486`), llama.cpp (`#33941`), and Ollama (hybrid scheduling) all surfaced non-determinism today. **Watch:** vLLM's `SamplingParams(reproducible=True)` — if it lands, it becomes the reference behavior other engines must match.

**T2 — The Rust rewrite of serving frontends is now visible on two layers.**
vLLM (Rust frontend as default, gRPC loopback) and LiteLLM (Rust FIPS bridge) both moved Rust into hot paths today. **Watch:** whether vLLM publishes a migration guide before flipping `vllm serve` defaults — embedders who patch Python internals need the lead time.

**T3 — Tool-calling correctness is the weakest link in the agent stack, and it's leaking across layers.**
Today: llama.cpp (Gemma 4 grammar loops, `parallel_tool_calls=false` ignored), LiteLLM (`require_approval` silently dropped — a **security** failure, not a UX one), Ollama (XML-illegal chars silently drop calls), vLLM (multiple per-family parser PRs). **Action for app developers:** treat tool-call validity and approval enforcement as *application-level* concerns until each upstream ships and you've verified against your pinned version.

**T4 — Silent billing and silent degradation are the cost-control risks of the cycle.**
LiteLLM's detached-stream billing on Bedrock (`#57987`) bills to `max_tokens` after client disconnect, and RPM quota is consumed on rejected requests (`#39309`). **Watch:** per-request cost deltas under aggressive client cancellation — aggregate dashboards will hide this.

**T5 — Speculative decoding is being re-tuned for VRAM economy, not raw speed.**
llama.cpp (draft buffer sharing, pinned checkpoints), Unsloth (#22800 — retain MTP drafter instead of dropping it), Ollama (`draft_ngram`, plus the #20187 data showing the packaged draft-4 config is *slower on chat/first-seen prompts*). **Signal:** benchmark spec-decode per workload, not per model.

**T6 — Hybrid/SSM models are stressing schedulers that were designed for transformer KV.**
Ollama's cluster (#19463, #20227, #20061) shows KV accountants over-predicting 4–8×, ignoring `OLLAMA_KV_CACHE_TYPE`, and thrashing slots on `NUM_PARALLEL>1`. vLLM's DeepSeek-V4-Flash 0% prefix-cache hit (`#42948`) is the same class of bug at scale. **Watch:** whether any project publishes a formal "hybrid model scheduling" contract.

**T7 — Supply-chain risk has moved from the model to the proxy.**
LiteLLM's `orjson` CVE cluster (`#57805`) is the most actionable single item in today's digest. Gateways sit on the trust boundary and inherit dependency risk — **policy implication:** SBOM + lockfile pinning for the gateway layer, separately from the inference layer.

### What to watch next week
1. Whether vLLM flips the Rust frontend default or widens the parity gap on Qwen3.8-Flash-Next determinism.
2. SGLang's `#57059` scheduler assertion fix (logprobs + chunked prefill is a hard crash under load).
3. llama.cpp's CUDA `-fa` IMA cluster — a fix here unblocks multimodal-on-Windows production.
4. Ollama's `#20061` / `#19857` landing — the difference between hybrid models being viable and not on macOS/parallel deployments.
5. LiteLLM's `orjson` remediation path and whether `require_approval` (#57755) gets a targeted patch in the LTS line.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-11

## Today's Highlights
No new releases landed in the last 24h, but activity is intense on the Rust frontend migration: a feature-parity roadmap (#44280, 68 comments), a tracker to make the Rust frontend the `vllm serve` default (#68784), and gRPC gateway loopback work (#71356) are all converging. Meanwhile, determinism and correctness remain the dominant theme — batch-invariance MoE kernels are being added ([#73632](https://github.com/vllm-project/vllm/pull/73632)), and a high-severity non-determinism bug in Qwen3.8-Flash-Next greedy decoding (#54521) is still open. Model-specific breakage (GLM-5.3-Flash long-decode degeneration #56868, MiniMax-M3 reasoning leakage #46042) also continues to draw attention.

---

## Releases & Breaking Changes
No new releases in the last 24h. No confirmed breaking API/config changes today.

Watch item (not yet landed): [#68784](https://github.com/vllm-project/vllm/issues/68784) — "Rust frontend as default" tracking issue. Maintainers plan to switch `vllm serve` to the Rust frontend by default for supported configurations once remaining parity items close. No timeline committed; no migration guidance yet.

---

## New Model & Hardware Support
- **Nemotron VL quantized vision tower/projector** — [PR #71870](https://github.com/vllm-project/vllm/pull/71870): passes quantization config to vision projector and RADIO tower, fixing load failures for quantized checkpoints.
- **Inkling 2 Small CPU offloading on DGX Station GB300** — [PR #73631](https://github.com/vllm-project/vllm/pull/73631): the Inkling2 decoder skips the weight-offload hook, causing OOM at init; PR wires offload into layer construction.
- **Per-model normalization on GPU (`mm_device_do_normalize`)** — [Issue #72871](https://github.com/vllm-project/vllm/issues/72871): tracker for ~40 vision architectures now normalizing on GPU by default.
- **XPU CI fix for unsigned KV checksums** — [PR #73558](https://github.com/vllm-project/vllm/pull/73558): fixes pointer overflow on B50/B70.
- **AWQ on ROCm routed through `choose_mp_linear_kernel`** — [PR #55098](https://github.com/vllm-project/vllm/pull/55098): aligns AWQ with GPTQ path on ROCm.

---

## Performance & Optimization
- **Batch-invariant BF16 MoE (FlashInfer backend)** — [PR #73632](https://github.com/vllm-project/vllm/pull/73632): unquantized MoE currently lacks batch-invariance; this adds FP8/BF16 coverage under `VLLM_BATCH_INVARIANT=1`. Complements [#70917](https://github.com/vllm-project/vllm/issues/70917) (`SamplingParams(reproducible=True)` RFC).
- **GLM-5.3 performance optimization** — [Issue #57406](https://github.com/vllm-project/vllm/issues/57406): ongoing CUDA work on `glm_moe_dsa` (same base as GLM-5.2) with additional optimization headroom.
- **Qwen3.8-Flash-Next on gfx950 / MI355X** — [Issue #59575](https://github.com/vllm-project/vllm/issues/59575): ROCm perf plan tracking MXFP4 MoE, GatedDeltaNet (36 layers), QuerySparse Attention (12 layers).
- **Triton Tensor Descriptor adoption** — [Issue #42545](https://github.com/vllm-project/vllm/issues/42545): migrating kernels from raw pointer arithmetic to `tl.make_tensor_descriptor`.
- **`torch.accelerator` migration** — [Issue #30679](https://github.com/vllm-project/vllm/issues/30679): replacing hardcoded `torch.cuda` calls for non-CUDA device compatibility.
- **Scheduler: scan past deferred prefills on throttled steps** — [PR #72343](https://github.com/vllm-project/vllm/pull/72343): avoids stalls when the first waiting requeue is deferred.
- **Chunked-MM infinite stall fix** — [PR #70112](https://github.com/vllm-project/vllm/pull/70112).

---

## Stability & Regressions (ranked by severity)

**Critical — correctness / determinism**
- **Qwen3.8-Flash-Next non-deterministic greedy decoding (sm121/GB10)** — [#54521](https://github.com/vllm-project/vllm/issues/54521), 55 comments. Five byte-identical `temperature=0` requests return five different completions once context exceeds `indexer_budget` (QSA dense→top-k transition). Persistent `topk` in prefill suspected. No fix PR linked.
- **GLM-5.3-Flash long-decode degeneration** — [#56868](https://github.com/vllm-project/vllm/issues/56868), 43 comments. W4A16 on B300, accumulating reasoning decode degrades output. `0.28.1rc1` reported.
- **MiniMax-M3 reasoning tokens leak into `content`** — [#46042](https://github.com/vllm-project/vllm/issues/46042), streaming + tool calling, persists on main.
- **DeepSeek-V4-Flash prefix-cache 0% hit** — [#42948](https://github.com/vllm-project/vllm/issues/42948): hybrid groups lose first-block cache keys on request reassignment (variant of #32802).

**High — crashes / hangs**
- **NixlConnector keeps dead prefill's GPU memory mapped (MNNVL cuda_ipc)** — [#73115](https://github.com/vllm-project/vllm/issues/73115): replacement engine fails to start on same GPUs; blocks P/D recovery.
- **MiniMax-M2.7 multi-node TP=4 NCCL deadlock** — [#46097](https://github.com/vllm-project/vllm/issues/46097), GB10 + RoCE.
- **Cross-node CUDA graph capture illegal memory access (GB10)** — [#46253](https://github.com/vllm-project/vllm/issues/46253): host-staged NCCL all-reduce captured inside piecewise graph; `splitting_ops` ignored.
- **NixlPushMode reliability inventory** — [#48633](https://github.com/vllm-project/vllm/issues/48633).
- **Bounded retryable NCCL weight updates (RL)** — [#64374](https://github.com/vllm-project/vllm/issues/64374): a one-sided stop currently blocks peers forever.

**Medium — parser / frontend correctness (fix PRs open)**
- Gemma 4 streamed tool-call parsing — [PR #73630](https://github.com/vllm-project/vllm/pull/73630), [PR #66276](https://github.com/vllm-project/vllm/pull/66276), native grammar [PR #69709](https://github.com/vllm-project/vllm/pull/69709).
- Hunyuan A13B reasoning prefix loss — [PR #67509](https://github.com/vllm-project/vllm/pull/67509).
- DeepSeek V3.1 unparsed tool calls dropped — [PR #67491](https://github.com/vllm-project/vllm/pull/67491).
- Cohere renderer 500 on non-string cmd4 grounding — [PR #73303](https://github.com/vllm-project/vllm/pull/73303).
- Responses API drops explicit `system` inputs on `previous_response_id` — [PR #71371](https://github.com/vllm-project/vllm/pull/71371).
- Multimodal cache 500 on `/v1/systemone` image reuse — [PR #73147](https://github.com/vllm-project/vllm/pull/73147).

---

## What This Means for Application Developers
- **Determinism is still not guaranteed, especially on sparse-attention/prefill paths.** If you rely on `temperature=0` for evals or agent replay, validate reproducibility per model+hardware; the Qwen3.8-Flash-Next and GLM-5.3 issues mean "same prompt ⇒ same answer" cannot be assumed for long contexts. Track [#70917](https://github.com/vllm-project/vllm/issues/70917) (`reproducible=True`) and [#73632](https://github.com/vllm-project/vllm/pull/73632) for progress.
- **Tool-calling/reasoning parsing bugs are being actively fixed across several model families.** If you're on Gemma 4, DeepSeek V3.1, Hunyuan A13B, MiniMax-M3, or Cohere cmd4, review the linked PRs before upgrading — several fix streamed output misclassification (reasoning leaking into `content`, tool calls dropped).
- **Agentic KV cache reuse is getting first-class hooks.** See [#52113](https://github.com/vllm-project/vllm/issues/52113) (session-aware KV hints) and [#69888](https://github.com/vllm-project/vllm/issues/69888) (best-effort KV hint retention). Long system/tool prefixes and child-agent resume semantics are the design targets.
- **Plan for a Rust frontend transition.** Parity tracking ([#44280](https://github.com/vllm-project/vllm/issues/44280)) and gRPC loopback ([#71356](https://github.com/vllm-project/vllm/issues/71356)) indicate the Rust API server will eventually become the default. If you embed the Python server or patch frontend internals, start auditing now.
- **AMD/ROCm users should track quality signals.** [#66699](https://github.com/vllm-project/vllm/issues/66699) requests weekly upstream Kimi accuracy verification on AMD hardware — a signal that accuracy on ROCm still needs independent confirmation before production use.
- **P/D disaggregation and KV-transfer reliability remain the top operational risk.** The NixlConnector memory-mapping (#73115), MoRI/MoRIIO hangs (#45749, closed), and NCCL weight-update deadlock (#64374) issues argue for conservative rollout and explicit failure-handling around engine restarts.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-11

## 1. Today's Highlights

No new releases landed, but the issue and PR queues are active around Qwen3.8/Qwen4 multimodal correctness and CUDA/ROCm stability. The CUDA coredump tracker (#26340) and CI flaky-test tracker (#42752) both saw heavy activity, indicating ongoing infrastructure churn. On the feature side, momentum continues on unified memory (#49944), session-aware KV orchestration (#45189), and DeepSeek-V4.1 VPP upstreaming (#55816).

## 2. Releases & Breaking Changes

None in the last 24h.

## 3. New Model & Hardware Support

- **GLM-5.3-Flash on Intel CPU** — PR [#54628](https://github.com/sgl-project/sglang/pull/54628) adds KDA decode and target-verify support for CPU (1/N series).
- **MUSA 5.2 release wheels** — PR [#51735](https://github.com/sgl-project/sglang/pull/51735) extends the build stack to Python 3.12 / PyTorch 2.13 for MUSA hardware.
- **FlashInfer one-sided A2A with attention TP inside DP attention** — PR [#56656](https://github.com/sgl-project/sglang/pull/56656) removes the `--attn-dp-size == --tp-size` restriction for `flashinfer_nvlink_one_sided`, enabling attention TP > 1 in EP deployments.
- **gfx1250 (MI45x) AITER pin readiness** — tracked in issue [#47562](https://github.com/sgl-project/sglang/issues/47562); no automated Scout CI coverage yet, so each pin move is validated manually.

## 4. Performance & Optimization

- **Triton grouped decode split-loop** — PR [#56818](https://github.com/sgl-project/sglang/pull/56818) restores constant split-loop bounds when the loop runs once; reports up to **82% slowdown on GB200 with FP8 KV** under the current runtime-bound loop, now fixed.
- **Qwen-VL mrope row construction on device** — PR [#51056](https://github.com/sgl-project/sglang/pull/51056) eliminates per-request host `torch.arange`/`cat`/H2D copies for extend batches.
- **Qwen-VL image features stay on GPU** — PR [#56128](https://github.com/sgl-project/sglang/pull/56128) keeps features resident for `cuda_ipc`/`cuda_vmm` transfers on many-image requests (extends the 512 MiB chunking from #50007).
- **DFlash/Kimi-K3.1 MI35x** — PR [#56178](https://github.com/sgl-project/sglang/pull/56178) reports draft KV and conv fusions with accept length parity (off 4.749 vs on 4.742 at c1, MI350X).
- **NextN draft shard loading** — PR [#55685](https://github.com/sgl-project/sglang/pull/55685) loads only indexed shards for bundled NextN/DSpark drafts on GLM and DeepSeek checkpoints.
- **DeepSeek-V4 compressor plugin binding** — PR [#56899](https://github.com/sgl-project/sglang/pull/56899) exposes low-ratio compression hooks to NVIDIA megakernel plugins without mirroring internals.

## 5. Stability & Regressions

Ranked by severity:

1. **Scheduler AssertionError under chunked prefill** — Issue [#57059](https://github.com/sgl-project/sglang/issues/57059): `add_input_logprob_return_values` length mismatch kills the scheduler when an echo+logprobs completion runs in a busy chunked-prefill batch (Qwen3.5-4B). No fix PR yet.
2. **Qwen4 greedy nondeterminism on H200** — Issue [#56486](https://github.com/sgl-project/sglang/issues/56486): identical sequential greedy requests diverge across all eight tested prompts with fused `hc_mix`, spec decoding off. Related to #55793 (deterministic mode).
3. **Qwen4-35B-A3B QSA failure on A100 (SM80)** — Issue [#56968](https://github.com/sgl-project/sglang/issues/56968): sparse attention falls into FlashAttention CuTe and fails with an MLIR `crd2idx` error.
4. **Qwen4 multimodal token-count fallback** — Issue [#55490](https://github.com/sgl-project/sglang/issues/55490): every image-bearing request logs a decode+retokenize fallback because `Qwen4VLProcessor` lacks `_get_num_multimodal_tokens` (image `lmsysorg/sglang:qwen4`, sglang 0.5.24.dev1).
5. **Mooncake HiCache backup failure** — Issue [#48145](https://github.com/sgl-project/sglang/issues/48145): Qwen3.8-Flash-Next-FP8 backup fails.
6. **ROCm deterministic-inference batching dependency** — PR [#55945](https://github.com/sgl-project/sglang/pull/55945) addresses MI350X output depending on batch composition for sliding-window models; ordering KV row frees after the in-flight forward.
7. **`fused_add_rmsnorm` BF16 drift at 512-token boundary** — Issue [#56201](https://github.com/sgl-project/sglang/issues/56201), now closed.
8. **Audio parts silently dropped on text-only multimodal requests** — Issue [#55761](https://github.com/sgl-project/sglang/issues/55761): HTTP 200 with no audio features, no error surfaced.
9. **Detokenizer stop-string trimming** — PR [#33151](https://github.com/sgl-project/sglang/pull/33151) fixes anchoring when the model quotes the stop string inside a thinking block.
10. **`return_hidden_states` on `/generate`** — PR [#51475](https://github.com/sgl-project/sglang/pull/51475): `"last"` returned 400 since v0.5.22 due to schema typing; response shape and single-prompt list form also fixed.

CI health: tracker [#17050](https://github.com/sgl-project/sglang/issues/17050) reports **2 broken, 9 flaky, 911 recently fixed** as of 2026-12-11 10:49 UTC. Flaky-test babysitting continues in [#42752](https://github.com/sgl-project/sglang/issues/42752); AMD PR Test tracker in [#45847](https://github.com/sgl-project/sglang/issues/45847).

## 6. What This Means for Application Developers

- **Qwen4/VL users should pin carefully.** Multimodal token accounting and greedy determinism both have open correctness bugs; if you serve image+text traffic with Qwen4, expect log noise (#55490) and verify determinism requirements before relying on repeatable outputs (#56486).
- **Logprobs + chunked prefill is risky today.** If you use `echo` with `logprobs` under load, the scheduler can crash (#57059). Mitigate by avoiding echo+logprobs in mixed batches until fixed.
- **Hopper/GB200 FP8 decode throughput improves** with the grouped-decode kernel fix (#56818) — worth rebasing if you run FP8 KV on Blackwell.
- **Autotune cache behavior is changing** with the FlashInfer managed v2 store work (#56438, #56840); pipeline-parallel deployments now also migrate off per-rank JSON files, reducing cold-start tuning overhead.
- **Live code update roadmap (#55337)** targets ~60 s cold-start on Qwen3-8B/H200, ~39 s of which is process+PyTorch init — relevant if you iterate on SGLang internals in a dev loop.
- **gRPC surface expanding**: proto version reporting (#56837) and streamed KV cache events (#54472) are in flight — useful if you're building KV-aware routers or external clients that need schema negotiation.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-11

## 1. Today's Highlights

A heavy hardware-kernel day: Vulkan lands `LIGHTNING_INDEXER` support on fp16-less devices, RPC hardens custom-op handling, and RISC-V gains F16/F8_E4M3 dot products. On the model side, DeepSeek v4.1 prompt-processing optimizations and DSpark support land, while qwen4exp picks up FP8 KV cache in a still-open PR. Multiple CUDA `-fa` illegal-memory-access reports (Qwen4-35B-A3B, Gemma 4, Qwen3-VL) are converging on the same signature across Windows and Linux.

## 2. Releases & Breaking Changes

- **b13170 — rpc: do not run custom ops on the server ([#34302](https://github.com/ggml-org/llama.cpp/pull/34302))**: Custom op params are client pointers (function + userdata, or internal op id string). The server previously called `supports_op` on them, letting the CPU backend read the `ggml_internal_top_k_rows` id string. RPC clients relying on server-side custom-op validation will now see ops treated as unsupported on the server — this is a correctness/security fix, not a behavior toggle.
- **b13171 — Vulkan `LIGHTNING_INDEXER` on non-fp16 devices ([#33937](https://github.com/ggml-org/llama.cpp/pull/33937))**: Adds a FLOAT16-based path and computes exact lightning-indexer shared memory size. Affects devices whose Vulkan driver lacks fp16 arithmetic — previously these fell back or failed.
- No API or config-schema breaking changes otherwise.

## 3. New Model & Hardware Support

- **DeepSeek v4.1 / DSpark** — b13145 adds prompt-processing optimization and DSpark model support ([#33578](https://github.com/ggml-org/llama.cpp/pull/33578)); includes multi-ubatch SWA masking fix and stale-KV rollback handling.
- **DSV4 BF16 ops** — b13144 adds BF16 for `hc_pre`/`hc_post` on CPU and CUDA plus CUDA `REPEAT` ([#34062](https://github.com/ggml-org/llama.cpp/pull/34062)).
- **RISC-V RVV** — b13159 adds RVV dot products for F16 and F8_E4M3 ([#33440](https://github.com/ggml-org/llama.cpp/pull/33440)).
- **SpacemiT IME2** — PR [#34390](https://github.com/ggml-org/llama.cpp/pull/34390) adds F8_E4M3 acceleration by repacking into the Q8_0 IME2 layout.
- **qwen4exp FP8 KV cache** — PR [#33912](https://github.com/ggml-org/llama.cpp/pull/33912) (open) makes the KV scale a property of the cache rather than call sites.
- **Bilge-9B pre-tokenizer** — PR [#34397](https://github.com/ggml-org/llama.cpp/pull/34397) adds Qwen3-architecture Turkish/English model conversion support.
- **Bienenelfe-1.1** — PR [#32891](https://github.com/ggml-org/llama.cpp/pull/32891) adds sparse attention, K/V sharing, and NVFP4 QAT support.
- **GLM5.3 (flash)** — still an open feature request ([#27922](https://github.com/ggml-org/llama.cpp/issues/27922), 18 👍); not yet landed.

## 4. Performance & Optimization

- **DeepSeek v4.1 prompt processing ([#33578](https://github.com/ggml-org/llama.cpp/pull/33578))** — landed in b13145.
- **Vulkan fused MoE expert kernels ([#33745](https://github.com/ggml-org/llama.cpp/pull/33745))** — fuses gate+up+GLU and down+multi_add for MoE token generation.
- **Vulkan qwen4exp hyper-connection + delta-net fusion ([#34187](https://github.com/ggml-org/llama.cpp/issues/34187))** — reporter measures **+16% decode on RDNA3**; open request.
- **CUDA MMVF for short-row F32 matrices ([#34348](https://github.com/ggml-org/llama.cpp/pull/34348))** — targets MoE routers (128-row, 4+ column F32) that currently fall into 32-row-tiled MMF.
- **CUDA one-warp-per-row BF16 mat-vec ([#34392](https://github.com/ggml-org/llama.cpp/pull/34392))** — for 64 < K ≤ 512 short rows.
- **Draft context compute-buffer sharing ([#34202](https://github.com/ggml-org/llama.cpp/pull/34202))** — draft (MTP/DFlash/Eagle3) graphs allocate in the target's compute buffers; contexts never compute simultaneously.
- **Inkling 2 padded-vocab logit copy removal ([#34150](https://github.com/ggml-org/llama.cpp/pull/34150))** — saves **~391 MiB at ub=512 up to ~1.53 GiB at ub=2048**.
- **MoE cache lookup/fill inside the graph ([#33963](https://github.com/ggml-org/llama.cpp/pull/33963))** — landed in b13146.
- **Pinned context checkpoints ([#34252](https://github.com/ggml-org/llama.cpp/pull/34252))** — `--ctx-checkpoints-pinned` (default 1024 MiB) avoids synchronous ~50 MiB checkpoint copies on hybrid models.

## 5. Stability & Regressions

Ranked by severity:

1. **CUDA illegal memory access with `-fa` on Windows across models ([#34157](https://github.com/ggml-org/llama.cpp/issues/34157), [#33871](https://github.com/ggml-org/llama.cpp/issues/33871))** — Gemma 4, Qwen3.5/Qwen3-VL, mmproj; ~20K-token prefill; OK with `-fa off`. **No fix PR yet** — workaround is disabling flash attention.
2. **CUDA IMA with draft-MTP depth ≥ 2 on Qwen4-35B-A3B ([#33673](https://github.com/ggml-org/llama.cpp/issues/33673))** — MTP replay path. No fix PR identified.
3. **Metal: granite-4.0-1b garbage output at ≥24-token prompts ([#33854](https://github.com/ggml-org/llama.cpp/issues/33854))** — block 3 on GPU is the trigger; CPU path correct. No fix PR.
4. **Vulkan i915 multi-ubatch corruption with >20 s queued GPU work ([#32370](https://github.com/ggml-org/llama.cpp/issues/32370))** — root cause revised to queue depth.
5. **Vulkan integer dot product halving IQ4_XS `MUL_MAT_ID` on gfx906 ([#34142](https://github.com/ggml-org/llama.cpp/issues/34142), CLOSED)** — silent corruption, Q5_K unaffected.
6. **Turnip Adreno 6xx integer-dot wrong results** — fix PR [#33922](https://github.com/ggml-org/llama.cpp/pull/33922) disables integer dot product on affected devices.
7. **SYCL non-determinism ([#33941](https://github.com/ggml-org/llama.cpp/issues/33941))** — oneDNN BF16 GEMM not run-to-run deterministic; self-KLD 0.008 on Qwen4-35B-A3B.
8. **SYCL `LIGHTNING_INDEXER` NaN/inf ([#33634](https://github.com/ggml-org/llama.cpp/issues/33634))** — q4_0/q4_1/q5_1 K, one oneAPI image only.
9. **Vulkan RX 580 regression ([#34033](https://github.com/ggml-org/llama.cpp/issues/34033))** — command submission failure from increased memory usage.
10. **Gemma 4 tool-call grammar loops ([#32561](https://github.com/ggml-org/llama.cpp/issues/32561))** — quoted JSON values rejected, model loops to token cap.
11. **Tool-parser ignores `parallel_tool_calls=false` ([#34132](https://github.com/ggml-org/llama.cpp/issues/34132))** — Qwen3 template allows multiple blocks and leading free text.

## 6. What This Means for Application Developers

- **Tool-calling is the weak spot right now.** Two open issues ([#32561](https://github.com/ggml-org/llama.cpp/issues/32561), [#34132](https://github.com/ggml-org/llama.cpp/issues/34132)) mean Gemma 4 and Qwen3 templates can loop to `max_tokens` or over-emit parallel calls. If you run agentic loops, validate `finish_reason` and enforce your own call-count limits server-side rather than trusting the grammar.
- **Vision + flash attention on CUDA is risky on Windows.** Multiple IMA reports share the `-fa on` + mmproj signature. Pin `-fa off` for multimodal workloads until a fix lands.
- **MoE serving keeps getting cheaper.** Vulkan fused expert kernels, in-graph MoE cache, CUDA router mat-vec work, and disk-backed host cache ([#33248](https://github.com/ggml-org/llama.cpp/pull/33248)) all target the expert-weight bandwidth bottleneck. If you host MoE on a single GPU or with `--cpu-moe`, expect meaningful decode gains on the next pull.
- **Speculative decoding memory improves.** Compute-buffer sharing between draft and target ([#34202](https://github.com/ggml-org/llama.cpp/pull/34202)) plus pinned context checkpoints ([#34252](https://github.com/ggml-org/llama.cpp/pull/34252)) reduce the per-request overhead of MTP/DFlash/Eagle3 drafts — relevant if you run many concurrent speculative sessions.
- **RPC servers got safer but stricter.** After b13170, custom ops are no longer validated server-side; if you built custom-op workflows over RPC, re-test.
- **Non-determinism is backend-specific.** SYCL oneDNN BF16 remains non-deterministic ([#33941](https://github.com/ggml-org/llama.cpp/issues/33941)); if you need reproducible greedy outputs (eval harnesses, regression tests), prefer CUDA/Vulkan or the CPU backend for now.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-11

## 1. Today's Highlights

No new releases landed in the last 24 hours, but issue and PR activity is dominated by **hybrid/SSM model memory-accounting problems** (VRAM over-prediction, KV-cache type being ignored, prompt-cache thrashing across parallel slots) and a **wave of MLX/Metal kernel work** for Qwen4 / Qwen3.8 Flash-Next from dhiltgen. Two mergeable scheduler/loader fixes (#20315, #20376) target long-standing lock contention and unload races, while model-loading regressions continue to surface for `embeddinggemma`, `qwen2.5vl`, and MLX prompt caching.

## 2. Releases & Breaking Changes

None in the last 24h. However, two closed issues flag behavior changes worth tracking:

- **#20129 [CLOSED]** — `embeddinggemma:latest` fails to load after upgrading 0.40.13 → 0.40.19 with `wrong number of tensors; expected 316, got 314`. [ollama/ollama#20129](https://github.com/ollama/ollama/issues/20129)
- **#15107 [CLOSED]** — 10-minute HTTP client timeout in `x/imagegen/server.go` was too low for CPU image generation. [ollama/ollama#15107](https://github.com/ollama/ollama/issues/15107)

## 3. New Model & Hardware Support

- **#20371 [OPEN]** — `inkling2`: register and support **Inkling 2 Small** (`Inkling2ForConditionalGeneration`): 48 layers, 48 Q heads / 8 KV heads, 384 experts. Rejects `loop_config` for the non-looped arch. [ollama/ollama#20371](https://github.com/ollama/ollama/pull/20371)
- **#20375 [OPEN]** — New `draft_ngram` option enables **n-gram speculative decoding** (`ngram-mod`) via Modelfile `PARAMETER draft_ngram true` or per-request option; previously only available with draft models / MTP tensors. [ollama/ollama#20375](https://github.com/ollama/ollama/pull/20375)
- **#20369 [OPEN]** — Docs: new Audio capability page with `ollama run`, cURL, Python and JS examples for `gemma4:e2b`. [ollama/ollama#20369](https://github.com/ollama/ollama/pull/20369)
- **#20353 [OPEN]** — Regression: `qwen2.5vl:7b` fails on 0.40.21 with `unknown model architecture: 'qwen25vl'` and mmproj load failure. [ollama/ollama#20353](https://github.com/ollama/ollama/issues/20353)

## 4. Performance & Optimization

- **#20376 [OPEN]** — Scheduler: replace global `unloadedCh` with a per-runner barrier to eliminate a premature-wake race during runner expiration/reload. [ollama/ollama#20376](https://github.com/ollama/ollama/pull/20376)
- **#20315 [OPEN]** — `Scheduler.load` no longer holds `loadedMu` across GGUF open/parse, VRAM prediction, and process fork/exec — reduces head-of-line blocking under concurrent loads. [ollama/ollama#20315](https://github.com/ollama/ollama/pull/20315)
- **#20061 [OPEN]** — Preflight KV estimator now accounts for recurrent (non-cache-owning) blocks in `qwen35`, `qwen35moe`, `qwen3next`, preventing the scheduler from evicting residents for KV that is never allocated. [ollama/ollama#20061](https://github.com/ollama/ollama/pull/20061)
- **#20364 [OPEN]** — `ollama create` uses **copy-on-write reflinks** for local blob imports, avoiding a full duplicate of 40–100 GB GGUFs on reflink-capable filesystems. [ollama/ollama#20364](https://github.com/ollama/ollama/pull/20364)
- **MLX/Metal (dhiltgen, split from #20296)** — Qwen4 / 3.8 Flash-Next acceleration:
  - **#20343** off-MLX-thread `pread` staging of PLE rows with bounded row cache. [PR](https://github.com/ollama/ollama/pull/20343)
  - **#20339** MXFP8 projection / hyper-connection / shared-expert fusion to cut launch count. [PR](https://github.com/ollama/ollama/pull/20339)
  - **#20342** QSA fused sparse-attention kernels (single-launch projection prep + output gate; single-launch block selection). [PR](https://github.com/ollama/ollama/pull/20342)
  - **#20340** Qwen MoE routed-expert kernels (single-launch router top-k, expert-major prefill ordering). [PR](https://github.com/ollama/ollama/pull/20340)
- **#20187 [OPEN]** — Community benchmark: `qwen4:35b-a3b` (experts spilled to RAM, RTX 4070 Ti SUPER) with `draft_num_predict 2` decodes **+27% on code / +13% on chat** vs MTP off; the packaged draft-4 config ties on code but is **17% slower on chat, up to 32% slower on first-seen prompts**. [ollama/ollama#20187](https://github.com/ollama/ollama/issues/20187)

## 5. Stability & Regressions

Ranked by severity:

1. **#20292 [OPEN]** — **Windows + ROCm (gfx1151/Strix Halo)**: GPU hang / TDR **and BSOD** with speculative decoding + `num_ctx >= 128k`; runner exits `0xc0000409`. No fix PR yet. [ollama/ollama#20292](https://github.com/ollama/ollama/issues/20292)
2. **#19463 [OPEN]** — `PredictServerVRAM` **over-counts KV cache 4–8×** for hybrid/recurrent models and ignores `OLLAMA_KV_CACHE_TYPE`; combined with the >80% eviction trigger, this **kills runners pinned with `keep_alive=-1`**. Addressed in part by #20061. [ollama/ollama#19463](https://github.com/ollama/ollama/issues/19463)
3. **#19857 [OPEN]** — MLX runner ignores `OLLAMA_KV_CACHE_TYPE` (always f16 KV); `qwen3.8:27b-mlx` OOMs at 16K on 24 GB Macs. No fix PR. [ollama/ollama#19857](https://github.com/ollama/ollama/issues/19857)
4. **#20227 [OPEN]** — With `OLLAMA_NUM_PARALLEL>1`, conversations migrate between slots on hybrid/SWA models, forcing **full re-prefill from token 0** (39–50k tokens, 2.5–4 min each). [ollama/ollama#20227](https://github.com/ollama/ollama/issues/20227)
5. **#20209 [OPEN]** — MLX `inkling-2-mini`: **prompt cache never reused between turns**; `think=false` leaks hidden tokens into output. [ollama/ollama#20209](https://github.com/ollama/ollama/issues/20209)
6. **#20357 [OPEN]** — Codex Desktop compaction with `inkling-2-mini:26b-a5b-nvfp4` returns HTTP 500 while `/v1/completions` returns 200; failure is in Ollama's internal compaction step. [ollama/ollama#20357](https://github.com/ollama/ollama/issues/20357)
7. **#15880 [OPEN]** — `qwen3.6:35b-a3b-nvfp4` stuck in thinking loop on a puzzle prompt that works on qwen3.5 (18 comments). [ollama/ollama#15880](https://github.com/ollama/ollama/issues/15880)
8. **#20347 [CLOSED]** — Timeouts / truncated JSON body with `qwen3.8` via opencode (no context-limit hit). [ollama/ollama#20347](https://github.com/ollama/ollama/issues/20347)
9. **#20370 [OPEN]** — Qwen tool calls containing XML-illegal chars (e.g. NUL) are dropped entirely because `encoding/xml` rejects even escaped out-of-range chars. [ollama/ollama#20370](https://github.com/ollama/ollama/pull/20370)
10. **#20353 [OPEN]** — `qwen2.5vl` architecture not recognized on 0.40.21. [ollama/ollama#20353](https://github.com/ollama/ollama/issues/20353)

Lower-severity / config concerns:

- **#20114 [OPEN]** — Default `--fit` free-VRAM target of 1024 MiB (25% of a 4 GB card) offloads layers to CPU despite fitting; forced full-GPU placement is **1.6× faster**. [ollama/ollama#20114](https://github.com/ollama/ollama/issues/20114)
- **#17207 [OPEN]** — Client-side stream status reporting for empty-body responses (401/error paths). [ollama/ollama#17207](https://github.com/ollama/ollama/pull/17207)
- **#19452 [OPEN]** — `/v1/chat/completions` rejects assistant `refusal` content parts with 400; Responses API accepts them. [ollama/ollama#19452](https://github.com/ollama/ollama/pull/19452)

## 6. What This Means for Application Developers

- **Hybrid/SSM model users should pin `OLLAMA_KV_CACHE_TYPE` and watch `keep_alive`.** Issues #19463, #19857, and #20227 show the scheduler can evict or thrash long-lived runners on hybrid models. Until #20061 and #19857 land, treat long-context hybrid workloads as fragile and prefer `OLLAMA_NUM_PARALLEL=1` for interactive chat.
- **Parallelism is not yet safe for prefix-cache reuse on hybrid/SWA models.** If you're building agents on `OLLAMA_NUM_PARALLEL>1`, budget for full re-prefill on slot migration (minutes at 40–50k context).
- **New config observability is coming.** PR #20374 (`/api/status` reporting effective settings) and #20373 (desktop "Custom instructions") remove the need to grep startup logs and AppData — relevant for local agent harnesses.
- **Speculative decoding is becoming tunable from the API.** `draft_ngram` (#20375) and the `draft_num_predict` data in #20187 give you levers, but the default draft-4 config is **slower on chat / first-seen prompts** — benchmark per workload.
- **Windows + ROCm + long context + speculation is currently unsafe** (#20292 BSOD). If you ship on Strix Halo, disable speculative decoding or cap `num_ctx` below 128k until fixed.
- **Tool-call robustness:** XML-illegal characters in Qwen tool calls are silently dropping calls today; #20370 is a targeted fix worth watching if you rely on structured tool output.
- **Local model creation gets cheaper on disk:** CoW reflinks (#20364) eliminate the 40–100 GB duplication from `ollama create` on reflink filesystems (btrfs, XFS reflink, APFS).

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-11

## 1. Today's Highlights

Release activity is centered on the LTS line: **v1.108.30 (LTS)** shipped, alongside a large batch of pre-release tags (`v1.115.0-dev.1`, `v1.114.0-rc.2`, `v1.113.2`) and a Rust FIPS backport to `lts/1.108.x` ([PR #58056](https://github.com/BerriAI/litellm/pull/58056)). The most consequential operational item today is a **security disclosure**: five CVEs against `orjson` 3.10.6–3.13.0, which is a hard dependency of the `proxy` extra ([Issue #57805](https://github.com/BerriAI/litellm/issues/57805)). Meanwhile, the queue shows a persistent theme of translation-layer correctness bugs on the `/v1/messages`, Responses, and Bedrock paths — the exact surfaces most agent frameworks depend on.

## 2. Releases & Breaking Changes

- **v1.108.30 (LTS)** — latest LTS patch. Pull `ghcr.io/berriai/litellm:lts` to track it; cosign verification is documented in the release notes. ([Release](https://github.com/BerriAI/litellm/releases))
- **v1.115.0-dev.1** and **v1.114.0-rc.2** — dev/RC tags on `main`; no migration notes published today.
- **v1.113.2** — patch release.
- **⚠️ Breaking-ish, Gemini route:** [PR #58053](https://github.com/BerriAI/litellm/pull/58053) changes Google AI Studio behavior so **https media URLs are passed to Google instead of downloaded and inlined**. This changes request semantics for anyone relying on LiteLLM fetching presigned/authenticated URLs — Google may not be able to fetch URLs that required proxy-side credentials.
- **Dependency/security:** `proxy` extra pins `orjson>=3.11.6,<4.0`, resolving to 3.13.0 — which is inside the affected CVE range ([Issue #57805](https://github.com/BerriAI/litellm/issues/57805)). See §5.

## 3. New Model & Hardware Support

- **Rust FIPS bridge (backport to LTS):** [PR #58056](https://github.com/BerriAI/litellm/pull/58056) ports main's Rust FIPS work to `lts/1.108.x`. The Rust bridge now performs TLS, AWS SigV4 signing, Vertex AI service-account JWT, and credential cache-key hashing with **aws-lc-rs**, and the FIPS image builds with the `fips` feature. Relevant for FedRAMP/regulated deployments.
- **Soniox real-time STT (`stt-rt-v5`):** open enhancement request for WebSocket streaming transcription through the proxy ([Issue #43677](https://github.com/BerriAI/litellm/issues/43677)). Not yet implemented.
- **Claude Code via official CLI/Agent SDK** as a provider was requested and closed ([Issue #30508](https://github.com/BerriAI/litellm/issues/30508)).
- No new model families, quantization formats, or GPU backend (CUDA/ROCm/Metal) additions landed today.

## 4. Performance & Optimization

- **Duplicate cold-start builds fixed (complexity router):** [PR #58050](https://github.com/BerriAI/litellm/pull/58050) and its follow-up [PR #58054](https://github.com/BerriAI/litellm/pull/58054) address duplicate semantic route-layer builds and duplicate embedding calls when a caller is cancelled mid-build on a cold start. Root cause: `asyncio.to_thread()` awaited inside the lock, so `CancelledError` unwound the lock while the worker thread kept running. Expect lower startup embedding spend under cancel-heavy traffic.
- **Custom callback latency in Prometheus:** [PR #54418](https://github.com/BerriAI/litellm/pull #54418) adds an opt-in histogram with stable callback names to identify slow custom callbacks.
- **Event-loop pinning from guardrails (severe, closed):** [Issue #56119](https://github.com/BerriAI/litellm/issues/56119) — `streaming_end_of_stream_only` guardrails rescanned the entire stream on every chunk, pinning the event loop at 100% CPU and causing `/health/liveliness` to stop responding. Reported as closed; operators using end-of-stream-only guardrails on long streams should confirm the fix on their pinned version.
- **Detached stream billing (open, costly):** [Issue #57987](https://github.com/BerriAI/litellm/issues/57987) — `/v1/messages` to Bedrock keeps generating to `max_tokens` after client disconnect, so the full response is billed. `ANTHROPIC_MESSAGES_MAX_DETACHED_STREAM_DRAINS=0` has no effect. No fix PR referenced yet.

## 5. Stability & Regressions

Ranked by severity for production operators:

1. **`orjson` CVEs (5) affecting every release 3.10.6–3.13.0** — [Issue #57805](https://github.com/BerriAI/litellm/issues/57805). The `proxy` extra requires `orjson`, and `uv.lock` resolves to 3.13.0, inside the vulnerable range. Published 2026-12-10 by Trail of Bits/OpenAI. **No fix PR referenced in today's data.** Treat as the top action item: audit your lockfile and pin/clamp `orjson`.
2. **Every keyed request returns `503 no_db_connection` on 1.112.0 with Cloud SQL** — [Issue #56010](https://github.com/BerriAI/litellm/issues/56010). The native DB pool rejects Cloud SQL server certs whose SAN ends in a dot. Regression introduced by the 1.110.1 → 1.112.0 upgrade. Open, no fix PR referenced.
3. **Config-file models evicted and never restored** with `store_model_in_db: true` — [Issue #40761](https://github.com/BerriAI/litellm/issues/40761). Editing any `litellm_params` field removes the deployment from all running pods until restart; the model group then serves **zero deployments**. Open.
4. **`require_approval` silently dropped during MCP tool parsing** — [Issue #57755](https://github.com/BerriAI/litellm/issues/57755). Documented auto-execution never fires; reproduced on v1.113.0, logic unchanged through v1.114.0-rc.1. Security-relevant if you rely on approval gates.
5. **Bedrock Responses API drops `web_search` for AWS-hosted OpenAI GPT models** — [Issue #58006](https://github.com/BerriAI/litellm/issues/58006). Silently returns 200 with `tools: []` and ungrounded answers. Filed today.
6. **`/v1/messages` to Bedrock keeps billing after client disconnect** — [Issue #57987](https://github.com/BerriAI/litellm/issues/57987). See §4.
7. **Stream crashes with `reasoning` field in delta** — [Issue #27670](https://github.com/BerriAI/litellm/issues/27670) (closed). `TypeError: 'async for' requires an object with aiter method`. Affects Scaleway and similar providers.
8. **`sync completion(num_retries=N)` masks real API errors** — [Issue #57689](https://github.com/BerriAI/litellm/issues/57689) (closed). Missing `tenacity` dependency causes "tenacity import failed" to replace the provider error, destroying the original exception type and status.
9. **Rejected requests still consume RPM quota** — [Issue #39309](https://github.com/BerriAI/litellm/issues/39309). The parallel limiter increments RPM before checking `max_parallel_requests`, so throttled clients burn quota. Open.
10. **`/metrics` returns empty data after 1.88.0 upgrade** — [Issue #30079](https://github.com/BerriAI/litellm/issues/30079). 307 redirect breaks Prometheus scraping. Long-standing, open.

Active fix PRs landed today targeting translation/router stability: tool-call argument repair when truncated mid-string ([PR #58041](https://github.com/BerriAI/litellm/pull/58041)), malformed team `callback_settings` no longer 500ing every request ([PR #57398](https://github.com/BerriAI/litellm/pull/57398)), adaptive router retirement on rename/edit ([PR #57261](https://github.com/BerriAI/litellm/pull/57261)), and Anthropic `/v1/messages` web-search 400s on OpenAI gpt-5 models ([PR #57358](https://github.com/BerriAI/litellm/pull/57358)).

## 6. What This Means for Application Developers

- **Patch `orjson` immediately if you run the proxy.** This is a dependency-level CVE cluster, not a LiteLLM logic bug — pinning or clamping `orjson` in your own image is the fastest mitigation.
- **Do not rely on `require_approval` / MCP auto-execution gating** until [Issue #57755](https://github.com/BerriAI/litellm/issues/57755) is fixed. If your agent trusts the proxy to hold tool calls for human approval, that control is currently a no-op.
- **Cloud SQL + 1.112.0 is a hard outage** ([Issue #56010](https://github.com/BerriAI/litellm/issues/56010)). Pin to 1.110.x or migrate off the native DB pool until fixed.
- **Budget for detached-stream billing** on Bedrock `/v1/messages` ([Issue #57987](https://github.com/BerriAI/litellm/issues/57987)). If your agents cancel requests aggressively (timeouts, user aborts), you are paying for tokens nobody reads. Track cost-per-request deltas, not just aggregates.
- **Gemini media URL semantics changed** ([PR #58053](https://github.com/BerriAI/litellm/pull/58053)). If you passed authenticated/presigned URLs through the proxy expecting LiteLLM to fetch them, verify Google can reach them directly.
- **Router cold-start is cheaper under cancellation** ([PR #58050](https://github.com/BerriAI/litellm/pull/58050), [#58054](https://github.com/BerriAI/litellm/pull/58054)) — relevant if you use the semantic/complexity router behind an ingress that frequently cancels in-flight requests.
- **`/v1/models` still omits reasoning metadata** that `/model/info` exposes ([Issue #57933](https://github.com/BerriAI/litellm/issues/57933)). If your client discovers capabilities from `/v1/models`, you are currently blind to `supports_reasoning`, `reasoning_effort_levels`, and `default_reasoning_effort`.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-11

## 1. Today's Highlights

Unsloth shipped **v0.1.932-beta** with a broad Qwen4 optimization pass spanning NVIDIA, AMD, and Mac backends, plus new speculative decoding improvements and faster MoE long-prompt handling. The release also lands foundational Studio features — Characters, Remote Unsloth connections, and background tool tasks — signaling Unsloth is maturing from a fine-tuning library into a full serving/agent runtime. Meanwhile, a cluster of Studio regressions around model loading, web search, and AMD/Windows stability continues to draw maintainer attention.

## 2. Releases & Breaking Changes

**v0.1.932-beta — "More Qwen4 Optims"**
- Qwen4 faster on NVIDIA, AMD, and Mac
- Improved speculative decoding
- Faster long prompts on MoE models
- New **Characters** feature, **Remote Unsloth** connections, background tool tasks
- Faster image/video generation on AMD

No explicit breaking changes or API deprecations are called out in the release notes. Developers should note that the `--lora-scaled` argument formatting is currently incompatible with `llama.cpp` ([#22638](https://github.com/unslothai/unsloth/issues/22638)) — relevant if you export and serve LoRAs separately.

## 3. New Model & Hardware Support

- **Qwen4 family** (including 35B-A3B MoE, UD-Q4_K_XL, UD-IQ4_XS): primary beneficiary of this release's optimizations. Auto-context and DFlash/MTP speculative decoding tuning is actively being refined ([PR #22800](https://github.com/unslothai/unsloth/pull/22800)).
- **Qualcomm Snapdragon NPU**: community build compiled against HTP/AdrenoCL SDKs, functional but seeking upstream guidance ([#21488](https://github.com/unslothai/unsloth/issues/21488)).
- **ExLlamaV3 / EXL3 quantization**: reported failure loading EXL3 models via the tabbyapi engine in Studio ([#22716](https://github.com/unslothai/unsloth/issues/22716)).
- **MLX (Apple Silicon)**: new PR adds update detection for downloaded MLX models ([#22808](https://github.com/unslothai/unsloth/pull/22808)) and shared run-settings links ([#22807](https://github.com/unslothai/unsloth/pull/22807)).
- **Intel XPU**: BF16 fine-tuning on Intel LTS drivers still silently dies in the RoPE kernel ([#21244](https://github.com/unslothai/unsloth/issues/21244), closed).

## 4. Performance & Optimization

- **Speculative decoding tuning**: PR [#22800](https://github.com/unslothai/unsloth/pull/22800) trims Auto context on constrained VRAM (Colab L4, 22.5 GB, Qwen4-35B-A3B UD-IQ4_XS) to *keep* the MTP drafter rather than drop it — the previous auto-planner spilled to 21.2 GB vs 23.6 GB free and lost speculative gains.
- **MoE long-prompt throughput**: called out as faster in v0.1.932-beta.
- **AMD image/video generation**: explicitly accelerated in this release.
- **Tensor splits without PyTorch**: Studio now honors manual `--tensor-split` even when no GPUs are explicitly selected, using launcher-detected GPUs ([PR #22661](https://github.com/unslothai/unsloth/pull/22661)).
- **torchao low-bit AdamW under TP/FSDP2**: AOT cache key now includes packed state inner layout, avoiding redundant recompiles ([PR #22796](https://github.com/unslothai/unsloth/pull/22796)).
- **Host RAM layer offload**: `offload_layers auto` now promotes host RAM layers at first training step and demotes before evaluate/predict, fixing distillation teacher interference ([PR #22776](https://github.com/unslothai/unsloth/pull/22776)).

## 5. Stability & Regressions

Ranked by severity:

1. **Studio backend unresponsiveness during terminal tool calls** — Ubuntu/Linux, backend dies 3× after read-only terminal calls, watchdog kills it ([#21801](https://github.com/unslothai/unsloth/issues/21801)). No fix PR yet.
2. **Auto context regression (2026.12.5)** — models with Auto context refused alongside others under "Keep multiple models loaded: Always"; contradictory error message ([#22358](https://github.com/unslothai/unsloth/issues/22358)). Open.
3. **Apple M1 startup crash loop** during MPS BF16 capability detection ([#22537](https://github.com/unslothai/unsloth/issues/22537)). Open.
4. **Windows AMD Managed Strata exits with CP932 encoding error** after successful Qwen4-35B-A3B load ([#22399](https://github.com/unslothai/unsloth/issues/22399)). Open.
5. **Web search broken in Studio** — `ddgs` missing Accept header, DuckDuckGo returns 202; Yandex missing from allowlist ([#16664](https://github.com/unslothai/unsloth/issues/16664), [#22306](https://github.com/unslothai/unsloth/issues/22306)). CLI workaround exists.
6. **Vision attachments fail** on vision-capable models ([#6305](https://github.com/unslothai/unsloth/issues/6305), closed).
7. **`fast_lora` correctness bugs** in parallel blocks (FalconH1) and 2D/3D input paths ([#21869](https://github.com/unslothai/unsloth/issues/21869), closed).

## 6. What This Means for Application Developers

- **Qwen4 is the clear flag-bearer right now.** If you're serving Qwen4 MoE models, v0.1.932-beta plus Auto context is meaningfully faster — but be aware Auto context has an active regression ([#22358](https://github.com/unslothai/unsloth/issues/22358)) if you run multi-model setups. Pin to 2026.12.3 if you need stability.
- **Studio is becoming an agent runtime.** Characters, Remote Unsloth, and background tool tasks are aimed squarely at app developers. However, the terminal-tool-call unresponsiveness ([#21801](https://github.com/unslothai/unsloth/issues/21801)) is a production blocker if you rely on tool use.
- **Web search is effectively broken** in Studio across platforms ([#16664](https://github.com/unslothai/unsloth/issues/16664)). If your agent depends on it, use the CLI path or integrate your own search tool.
- **Remote Unsloth connections** unlock hub-and-spoke deployments — worth tracking along with the community multi-user/SSO proposal ([#19842](https://github.com/unslothai/unsloth/issues/19842)).
- **Export compatibility**: verify `--lora-scaled` formatting before shipping adapters to `llama.cpp`-based serving stacks ([#22638](https://github.com/unslothai/unsloth/issues/22638)).
- **Disk-full during Hub downloads** was silently corrupting downloads; a fix PR is open ([#22705](https://github.com/unslothai/unsloth/pull/22705)) — monitor free space in CI until it lands.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*