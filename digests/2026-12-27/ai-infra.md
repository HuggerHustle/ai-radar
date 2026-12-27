# AI Infrastructure Digest 2026-12-27

> Generated: 2026-12-27 00:34 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Ecosystem
**Digest date: 2026-12-27**

---

## 1. Ecosystem Overview

Today's landscape is dominated by consolidation rather than feature launches: **zero releases across all six projects**, with activity concentrated in correctness fixes, kernel safety audits, and routing-layer stabilization. The serving engines (vLLM, SGLang) are in a hardening phase — vLLM's board is full of KV-offload tracker issues and a coordinated SGLang kernel-contract audit closed multiple OOB-write and int32-overflow bugs. llama.cpp shipped seven builds of pure backend enablement (SYCL/Intel XMX, Vulkan MoE matmuls), while the gateway and local-runtime layers (LiteLLM, Ollama, Unsloth) are dealing with the downstream consequences of agentic workloads: tool-call parsing regressions, stream-guardrail bypasses, and concurrent-slot starvation. Across all projects, the recurring failure domain is the **agent/tool-calling boundary** — parsers, reasoning-channel separation, and confirm/retry semantics — rather than raw model execution. The one clear forward-looking shift is that KV caching is graduating from a GPU-only concern into a tiered, session-aware system (vLLM offload trackers, SGLang weight-cache daemon, OpenAI-style prefix reuse).

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Releases (24h) | Notes |
|---|---|---|---|---|
| **vLLM** | Heavy (clustered: KV offload, Rust frontend parity, batch invariance) | Multiple landed/fixed (Rust memory fix #77774, mHC race #77934, LoRA dtype #78154, streaming parser #76679) | **0** | Consolidation phase; most-active tracker: #27433 batch invariance (115 comments) |
| **SGLang** | 192 updated | 500 updated | **0** | Coordinated kernel-audit wave: 6+ high-severity memory-safety bugs CLOSED |
| **llama.cpp** | Moderate (spec-decode crashes, MoE issues) | Heavy (SYCL batch, MoE perf series) | **7 builds** (b13717–b13725) | Only project with daily releases; all kernel/backend fixes |
| **Ollama** | Dense queue (agent-mode, throughput, memory reporting) | Active (ACP/MCP support #20815/#20891, tokenizer #20737, ACP retry #20941) | **0** | Pending behavior change: context sizing #20883 |
| **LiteLLM** | p2/p3-skewed; cluster of router correctness bugs | Heavy routing/translation fixes (#61867–#61874) | **0** | No p0 incidents open today; #61803 p0 closed |
| **Unsloth** | Agentic stability cluster open (#25766, #26651, #27193, #27194) | Intense merge wave (Daniel Han, ~10 PRs on Studio/multi-slot/RAM parking) | **0** | Only project with active same-day merge churn |

**Reading:** llama.cpp is the only project shipping binaries daily; SGLang has the highest raw PR velocity (500 updated) but much of it is closing audit findings; LiteLLM's issue mix (p2/p3 features) indicates a relatively stable gateway layer compared to the serving engines' correctness churn.

---

## 3. Model Support Race

| Project | Newly supported architectures / models today | Assessment |
|---|---|---|
| **llama.cpp** | **Dory 2.0** (NVIDIA-Nemotron-Labs-Dory2.0-4B — new `Dory2` arch, looped hybrid GDP, open PR #32766); Granite residual-scale fast path; GLM5.3 request closed as stale | **Ahead on novel-architecture enablement** — only project landing a genuinely new model family today, plus broad Intel/Panther Lake hardware enablement |
| **vLLM** | Nemotron Shortcut on Hopper (BF16 SDSA + GDP, #76507 — was Blackwell-only); DeepSeek V4.1 mHC race fix (#77934); ROCm MI355X Qwen3.8-Flash-Next monokernel decode (#65188); DeepSeek V4 / V4.1 hybrid KV layouts flagged as Rust KV-manager driver (#72875) | **Ahead on datacenter model-hardware combinations** — Hopper back-port of Blackwell features is the most actionable item |
| **SGLang** | Mistral 5 MXFP4 experts on SM12x/Marlin (#61983); Mistral Tekken tool-call fix (#61982); MiniMax-M3.1 Quark MXFP4 on AMD TP8 (#54126); Cambricon MLU MoE runner for DeepSeek-V3.2/GLM-5.3 class (#61552) | **Ahead on multi-vendor coverage** — T-Head PPU, Cambricon, Ascend roadmaps filed (#37519, #45615, #56267) |
| **Ollama** | Qwen4 Q4XS GGUF request (#20910); Mistral 5 Nano/Flash cloud request (#20793); ROCm gfx1150 Gemma 4 31B segfault mitigation (#20702) | **Lagging** — requests, not shipped support; hardware mitigation only |
| **LiteLLM** | No new backends; translation fixes for DeepSeek V4.1 token counting (#61873), Claude Opus 5.6 Bedrock inference-profile ARNs (#61870), Gemini `tool_result` orphan bug (#46467 open) | **Translation-layer only** — no hardware/model enablement by design |
| **Unsloth** | EXL3 checkpoint gaps (#21262/#21263); Windows Ryzen iGPU image models (FLUX.1/Kontext/Krea-2, Qwen-Image family); PP full fine-tuning for tied embeddings (Qwen3-1.7B, Llama 3.2, Gemma #27224) | **Ahead on fine-tuning-specific model support** — tied-embedding PP is a distinct capability |

**Verdict:** llama.cpp leads on architecture breadth; vLLM leads on production datacenter model-hardware parity; SGLang leads on accelerator vendor diversity; Unsloth owns the fine-tuning layer.

---

## 4. Performance Frontier

Optimization effort is concentrated in four zones today, in order of activity density:

**a. MoE inference (llama.cpp-led).** The densest single optimization cluster: Vulkan MoE prompt processing **+17%** on Strix Halo (#35907/#35994), CUDA MoE J-column skipping (#35995), Vulkan MoE cache ops extended from CUDA (#34984), HIP RDNA4 MMVQ (#35190), Vulkan GATED_DELTA_NET subgroup reduction (#35618, landed b13723). SGLang contributes Cambricon MLU MoE runner and MiniMax-M3.1 AMD TP8.

**b. KV cache / offloading (vLLM-led, becoming first-class).** vLLM's tracker cluster (#77160, #61886, #63718, #73859, #33689, #66782, #76227) defines a "zero-overhead offload" target with CPU-tier sizing, canonical KV page dedup under PCP/DCP (#77666), and NIXL pull with DCP < TP (#77578). SGLang's absorbed-MLA LoRA overlap contract (#61715) and Mooncake PD tail-slot fix (#46763, closed) are the parallel work. **Direction: GPU-only KV budgeting is ending.**

**c. Kernels & backend enablement (llama.cpp + SGLang).** llama.cpp's SYCL batch: Xe2 DPAS F16 KV decode at head size 128 (#35447, b13724), Panther/Wildcat Lake XMX (#35073, b13721), final XMX online-dequant piece (#32750, b13717). SGLang's kernel audit closed: `apply_token_bitmask_inplace_kernel` (int32 overflow, OOB, row-stride bugs #57735), `get_cutlass_w4a8_moe_mm_data` (blind casts, `3*num_experts` OOB writes #60224), `fused_k_indexer_norm_rope_store` (#61255) — a coordinated safety sweep.

**d. Distributed serving / interactivity (SGLang-led on AMD).** gfx950 DSA indexer sharing KV pages across MTP verify rows: **+4.1% median interactivity standalone**, paired with aiter work **+10.6% interactivity (290.9→321.7 tok/s/user), −9.6% ITL** on GLM-5.2 agentic trace (#45307/#47276). SM90 diffusion NVLink TP (−1.38% e2e, #61574). llama.cpp CUDA strided-batched GEMM for batched `MUL_MAT` (#35989).

**Cross-cutting:** vLLM's Hermes2Pro streaming tool-call parser (#76679) — removes per-token regex recompilation and O(n²) completion checks — is the highest-leverage **application-visible latency** fix of the day. Batch invariance (#27433 vLLM, #28111 llama.cpp SM120 IQ quants) remains the guarantee underpinning lossless speculative decoding.

---

## 5. Layer Positioning

The six projects occupy distinct, complementary layers:

| Layer | Project(s) | Role | Today's signal |
|---|---|---|---|
| **Datacenter serving engine** | vLLM | Production GPU serving, P/D disaggregation, Rust frontend, KV tiering | Deepest operational surface; P/D restart sharp edges (#49238) |
| | SGLang | High-throughput serving, multi-vendor accelerators, AMD DSA/MLA | Broadest hardware roadmap; kernel-safety hardening |
| **Local / edge runtime** | llama.cpp | GGUF inference across CUDA/Vulkan/SYCL/Metal/HIP | Only daily-release cadence; Intel + MoE perf frontier |
| | Ollama | Developer-friendly local runtime + cloud | Agent-mode (`run -x`) gaining ACP/MCP; concurrency still fragile (#20398, #20923) |
| **Gateway / routing** | LiteLLM | Multi-provider proxy, routing, guardrails, observability | Routing correctness stabilization; cache-guardrail bypass (#61874) is the compliance risk |
| **Fine-tuning** | Unsloth | QLoRA/PP fine-tuning, Studio harness, image/video model loading | Merge wave on multi-slot/RAM parking; agent-harness stability cluster open |

**Interface notes:** vLLM and SGLang are converging on KV-cache APIs that gateways and routers will need to consume (note vLLM's `BlockRemoved` ordering fix #75396 explicitly listed as affecting Dynamo/llm-d/Router). Ollama and llama.cpp share a local-runtime niche but are diverging on host-management posture (Ollama now sends hardware telemetry upstream, PR #20506).

---

## 6. Trend Signals

**1. Agentic tool-calling is the dominant failure domain — across every layer.** vLLM (#78051 DeepSeek arg truncation on tool markers, #39697 Qwen3.5 reasoning leak), SGLang (#61614 gpt-oss dotted tool-name truncation, #61982 Mistral Tekken), llama.cpp (#35814 MiniMax-M3 schema gap, #35947 RFC-3339 grammar), LiteLLM (#61828 dropped `tool_reference`, #61870 Bedrock thinking blocks), Ollama (#17921 `tool_choice` ignored since 0.32.15, #20898 Gemma 4 malformed calls), Unsloth (#25766 re-answer, #26651 confirm race, #27194 anyOf schema). **Watch:** this is where silent corruption lives — argument truncation and reasoning-channel leaks are not surfaced to clients.

**2. KV caching is becoming a tiered, session-aware subsystem.** vLLM's offload tracker cluster plus SGLang's Weight Cache Daemon (Qwen3-235B FP8 load **306–327s → <1s**, #33522) plus Ollama's MLX prefix-cache alignment fix (#20640). **Watch:** new session/admission APIs (vLLM #52113) and CPU-tier sizing guidance; gateway/router integration with KV events (vLLM #75396).

**3. Concurrency and streaming semantics are the next stability frontier.** Ollama ~43% decode drop at `OLLAMA_NUM_PARALLEL=4` (#20398) and slot leaks on streaming disconnect (#20923); vLLM Rust frontend 0.2→6.5 GiB at 1,000 concurrent chats (#77774); llama.cpp `-np 2` decode collapse (#34922); LiteLLM TPM oversubscription under in-flight concurrency (#60826). **Watch:** clients that disconnect mid-stream can wedge entire models on local runtimes.

**4. Speculative decoding carries the highest correctness/severity risk.** llama.cpp `draft-dflash2` crashes unresolved (#35476, #35931) and SM120 IQ-quant non-batch-invariance (#28111); SGLang spec-decode SIGKILL on non-greedy requests (#43412, closed) and GDN draft-state rollback bug (#77096 vLLM); adaptive spec-decode roadmaps (#23705 SGLang). **Watch:** pin quant/arch/temperature combos before upgrading; treat greedy vs. non-greedy as separate stability domains.

**5. The hardware race is now multi-vendor, not just NVIDIA Blackwell.** SGLang roadmaps for T-Head PPU, Cambricon MLU, Ascend NPU; llama.cpp Intel Panther/Wildcat Lake XMX + Xe2 DPAS; vLLM ROCm MI355X monokernel + Intel XPU CI expansion; Ollama ROCm gfx1150 mitigation. **Watch:** if you're evaluating non-NVIDIA fleets, SGLang's vendor issues are the support-timeline signals.

**6. Guardrails and caching are interacting badly.** LiteLLM #61874 (cached streamed completions bypass after-delivery guardrails/Presidio) is today's clearest compliance delta — a cache hit can skip the safety path. **Watch:** any system combining response caching with content filtering must audit the cache-hit path, not just the fresh-generation path.

**7. Local runtimes are normalizing agent integration.** Ollama `run -x` gaining ACP over stdio (#20815) and MCP server support (#20891) plus mid-stream malformed tool-call retry (#20941, merged); Unsloth MCP toggles resetting per chat (#26234). **Watch:** MCP/ACP will become the standard local-agent interface; today, persistence and toggle state are unreliable — verify tool availability per session start.

**8. Determinism and batch invariance are becoming product requirements.** vLLM #27433 (115 comments, Thinking Machines lineage) and llama.cpp #28111 show that "same input → same output regardless of batch" is now demanded for lossless speculation and reproducible agents. **Watch:** this will constrain how aggressively kernels can be optimized; expect backend selection to carry determinism flags.

**Actionable for agent/app developers today:** pin versions on DeepSeek V3/V3.1 tool-calling (vLLM #78051), gpt-oss dotted tool names (SGLang #61614), and `draft-dflash2` speculation (llama.cpp); cap concurrent chats on the vLLM Rust frontend with DeepSeek V4/Kimi K3 (#77774); add idempotency keys and approval timeouts at the Unsloth tool-call boundary (#26651, #25766); treat LiteLLM cache hits as a potential guardrail-bypass path (#61874) until merged; and for P/D disaggregation on NIXL, gate decode health on prefill pod restarts (#49238, #75317).

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-27

## 1. Today's Highlights

No new releases landed in the last 24 hours, but issue activity is heavy and clusters around three themes: KV offloading/prefix-cache correctness for agentic workloads, the Rust frontend's push toward feature parity with the Python server, and batch-invariance/determinism work. On the PR side, the day's notable fixes target Rust frontend memory blowups under chat bursts, LoRA dtype validation, and DeepSeek V4.1 mHC race conditions. Overall the project is in a "consolidation" phase — lots of tracking issues and RFC discussion rather than net-new landed features.

---

## 2. Releases & Breaking Changes

No releases in the last 24h. No breaking API/config changes landed today, but several open items are worth flagging for planning:

- **Env-var consolidation** — [#25700](https://github.com/vllm-project/vllm/issues/25700) [RFC] continues to propose demoting attention backend, all2all kernel, and KV cache layout env vars into first-class configs. Watch this if you rely on `VLLM_ATTENTION_BACKEND` or similar.
- **Rust frontend config on stdin** — [PR #73386](https://github.com/vllm-project/vllm/pull/73386) moves resolved Rust frontend config (which can include `VLLM_API_KEY`) off the subprocess command line. This is a security hardening change and may affect tooling that inspects the launch command.
- **Rust frontend log stream parity** — [PR #76448](https://github.com/vllm-project/vllm/pull/76448) (closed) aligns Rust logging with `VLLM_LOGGING_STREAM` / `VLLM_LOGGING_PREFIX`. If you parse stderr, verify behavior after upgrading.

---

## 3. New Model & Hardware Support

- **Nemotron Shortcut on Hopper (BF16 SDSA + GDP)** — [PR #76507](https://github.com/vllm-project/vllm/pull/76507) adds a Hopper path using dense BF16 selection and single-split FlashAttention 4, previously Blackwell-only. Directly relevant if you serve Nemotron on H100/H200.
- **ROCm MI355X Qwen3.8-Flash-Next monokernel decode** — [PR #65188](https://github.com/vllm-project/vllm/pull/65188) proposes persistent FlyDSL kernels for 1–192-row decode at TP2 on `gfx950` (256 CUs), per RFC #60904. Prefill unchanged.
- **Intel XPU CI expansion** — [PR #77347](https://github.com/vllm-project/vllm/pull/77347) broadens XPU test coverage (BMG); [PR #77844](https://github.com/vllm-project/vllm/pull/77844) skips MRV2 mamba prefix-cache tests in Intel E2E Core following a JIT-warmup regression from #77741.
- **NVFP4 draft LM-head validation beyond GB10** — [#66101](https://github.com/vllm-project/vllm/issues/66101) extends the `#59973` speculative-decoding quantization work to a broader Blackwell/model matrix.
- **DeepSeek V4 / V4.1 Flash hybrid KV layouts** — called out explicitly in [#72875](https://github.com/vllm-project/vllm/issues/72875) as a driver for the Rust KV cache manager RFC.

---

## 4. Performance & Optimization

- **Hermes2Pro streaming tool-call parser** — [PR #76679](https://github.com/vllm-project/vllm/pull/76679) removes per-token regex recompilation, replaces O(n²) `is_complete_json` with a streaming check, and optimizes `partial_tag_overlap`. This is the highest-leverage latency fix for tool-calling agents on the day's board.
- **KV offloading overhead** — [#77160](https://github.com/vllm-project/vllm/issues/77160) tracks driving `OffloadingConnector` to near-zero cost when no cache hit occurs and preserving TTFT when it does store.
- **Canonical KV page dedup under PCP/DCP** — [PR #77666](https://github.com/vllm-project/vllm/pull/77666) avoids storing duplicate KV shards when `DCP * PCP` overcounts distinct token shards. Reduces offload footprint for parallel-TP deployments.
- **NIXL pull with DCP < TP** — [PR #77578](https://github.com/vllm-project/vllm/pull/77578) enables a broader NIXL pull topology (follow-up to #50611).
- **Zero-overhead offload target** — [#77160](https://github.com/vllm-project/vllm/issues/77160) quantifies the goal as "no measurable impact when idle," with throughput parity on store+hit.
- **Batch invariance** — [#27433](https://github.com/vllm-project/vllm/issues/27433) (115 comments) remains the most-active perf/correctness tracker, extending the Thinking Machines determinism work.
- **Unbounded streaming-input sessions via RoPE re-anchoring** — [PR #45833](https://github.com/vllm-project/vllm/pull/45833) (experimental, default-off) is aimed at sliding-window attention models where only the position counter exhausts `max_model_len`.

---

## 5. Stability & Regressions

Ranked by severity:

1. **P/D decode segfault on NIXL `loadRemoteMD` after prefill pod restart** — [#49238](https://github.com/vllm-project/vllm/issues/49238). Hard crash in disaggregated serving; highest operational impact for P/D deployments. No fix PR referenced.
2. **Scheduler stops admitting requests while reporting healthy** — [#53130](https://github.com/vllm-project/vllm/issues/53130). Silent degradation with growing deferred backlog. Production-impacting for long-prompt/MoE workloads (GLM, B200).
3. **Prefill shutdown returns HTTP 200 "abort" for un-admitted request → decode exits on missing `remote_block_ids`** — [#75317](https://github.com/vllm-project/vllm/issues/75317). Corrupts client semantics on shutdown and cascades into decode engine restart.
4. **Rust frontend memory blowup under chat bursts** — [PR #77774](https://github.com/vllm-project/vllm/pull/77774). 1,000 concurrent requests bring DeepSeek V4 / Kimi K3 from ~0.2 GiB to ~6.5 GiB on `main`. Fix PR bounds concurrent chat rendering.
5. **DeepSeek V4.1 mHC race on stale mixes** — [PR #77934](https://github.com/vllm-project/vllm/pull/77934) fixes reads before `griddepcontrol.wait` in `_LamportMHCDeviceKernel`. Fix PR present.
6. **Spec-decode GDN draft state not rolled back after partial acceptance** — [#77096](https://github.com/vllm-project/vllm/issues/77096) with `method="draft_model"`. Correctness bug affecting acceptance statistics.
7. **deepseek_v3 / v3.1 arg truncation when string args contain tool-call markers** — [#78051](https://github.com/vllm-project/vllm/issues/78051) (filed yesterday, updated today). Silent content corruption in tool calling.
8. **Rust frontend stalled stderr blocks request handling** — [PR #77915](https://github.com/vllm-project/vllm/pull/77915) moves tracing writes to a background thread. Fix PR present.
9. **`BlockRemoved` emitted before full hash eviction** — [PR #75396](https://github.com/vllm-project/vllm/pull/75396). Affects downstream KV-event consumers (Dynamo, llm-d, Router).
10. **LoRA dtype mismatch crashes with bare `AssertionError`** — [PR #78154](https://github.com/vllm-project/vllm/pull/78154) fixes #78130 by rejecting explicit `--lora-dtype` that differs from model dtype with a clear error.
11. **Qwen3.5 `thinking_token_budget` leaks `reasoning_end_str` into `content`** — [#39697](https://github.com/vllm-project/vllm/issues/39697). Tool-calling/reasoning correctness.
12. **Mistral `thinking_token_budget` never triggers with `[THINK]` tokens** — [#64309](https://github.com/vllm-project/vllm/issues/64309).
13. **FP8 block-scaled weights on sm120 (RTX 5090)** — [#51884](https://github.com/vllm-project/vllm/issues/51884) closed. Verify against your DeepGEMM version.

---

## 6. What This Means for Application Developers

- **Tool-calling parsers are getting faster but are also where bugs hide.** [PR #76679](https://github.com/vllm-project/vllm/pull/76679) will noticeably cut streaming latency for Hermes-format tool calls, but [#78051](https://github.com/vllm-project/vllm/issues/78051) (DeepSeek) and [#39697](https://github.com/vllm-project/vllm/issues/39697) (Qwen3.5 reasoning leak) show that argument/reasoning channel separation is still fragile. If you run agents on DeepSeek V3/V3.1 today, pin your version and avoid tool-call markers inside string arguments until the fix lands.
- **If you're on the Rust frontend with DeepSeek V4 or Kimi K3, cap concurrent chat requests until [PR #77774](https://github.com/vllm-project/vllm/pull/77774) merges.** The measured 6.5 GiB growth at 1,000 concurrent requests is enough to OOM a co-located sidecar.
- **KV offloading is becoming a first-class tiering system.** The cluster of tracker issues ([#77160](https://github.com/vllm-project/vllm/issues/77160), [#61886](https://github.com/vllm-project/vllm/issues/61886), [#63718](https://github.com/vllm-project/vllm/issues/63718), [#73859](https://github.com/vllm-project/vllm/issues/73859), [#33689](https://github.com/vllm-project/vllm/issues/33689), [#66782](https://github.com/vllm-project/vllm/issues/66782), [#76227](https://github.com/vllm-project/vllm/issues/76227)) signals that multi-turn/agentic prefix reuse will be a first-class config surface. If you're building agents with long shared prefixes, expect new session/admission APIs (see [#52113](https://github.com/vllm-project/vllm/issues/52113)) and plan for CPU-tier sizing rather than GPU-only KV budgeting.
- **P/D disaggregation has real operational sharp edges.** [#49238](https://github.com/vllm-project/vllm/issues/49238) and [#75317](https://github.com/vllm-project/vllm/issues/75317) both involve cross-pod state that doesn't recover cleanly on restart/shutdown. If you run NIXL pull-mode P/D in Kubernetes, add decode-side health gating and treat prefill pod restarts as a decode-restart trigger until fixes land.
- **Streaming-response semantics are inconsistent across endpoints.** [#75366](https://github.com/vllm-project/vllm/issues/75366) tracks the fact that on premature termination, clients sometimes see a complete-looking answer. If your client retry logic assumes a well-defined truncation signal today, add an explicit `finish_reason` assertion.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-27

## 1. Today's Highlights

No releases landed in the last 24 hours, but issue and PR activity remains heavy (192 issues, 500 PRs updated). The dominant themes today are **stability hardening** — a wave of CLOSED kernel-contract bugs (OOB writes, int32 overflows, unvalidated strides) suggests a coordinated audit-and-fix push — and **broadening hardware/model coverage**, with active roadmaps for T-Head PPU, Cambricon MLU, and Ascend NPU. On the performance side, AMD/DSA and NVLink TP work continue to show concrete gains for long-context and MoE serving.

---

## 2. Releases & Breaking Changes

None. No new releases published in the last 24h.

---

## 3. New Model & Hardware Support

- **T-Head PPU (Zhenwu 810/810E/M890P)** — roadmap for first-class upstream support: [#37519](https://github.com/sgl-project/sglang/issues/37519)
- **Cambricon MLU backend** — roadmap filed: [#45615](https://github.com/sgl-project/sglang/issues/45615)
- **Cambricon MLU MoE runner + all-to-all backend** — PR adds `--moe-runner-backend mlu` for BF16 gated-SiLU experts, applying to DeepSeek-V3.2 / GLM-5.3 class models: [#61552](https://github.com/sgl-project/sglang/pull/61552)
- **Ascend NPU developer skills** — RFC establishing `$ascend-model-develop` agent workflow for 950DT: [#56267](https://github.com/sgl-project/sglang/issues/56267)
- **Mistral 5 MXFP4 experts on SM12x (Marlin)** — PR to support soft-clamped experts; current selection silently drops the first GEMM clamp limit: [#61983](https://github.com/sgl-project/sglang/pull/61983)
- **Mistral Tekken tool-call parsing** — fix for JSON-array calls without the spaced prefix used by SentencePiece models: [#61982](https://github.com/sgl-project/sglang/pull/61982)
- **MiniMax-M3.1 Quark MXFP4 on AMD** — enable plain TP8 (64 Q heads / 4 KV heads): [#54126](https://github.com/sgl-project/sglang/pull/54126)

---

## 4. Performance & Optimization

- **AMD gfx950 DSA indexer (MTP verify rows)** — sharing KV pages across verify rows: **+4.1% median interactivity** standalone; paired with ROCm/aiter#6697, GLM-5.2 on InferenceX agentic trace reaches **+10.6% interactivity (290.9→321.7 tok/s/user)** and **−9.6% median ITL**: [#45307](https://github.com/sgl-project/sglang/pull/45307), companion [#47276](https://github.com/sgl-project/sglang/pull/47276)
- **SM90 diffusion (MiniMax-H3, TP2×Ulysses2)** — double-overlapped NVLink TP push + cross-block norm1 fusion: **−1.38% e2e**, **−1.43% denoising stage**, 4/4 wins: [#61574](https://github.com/sgl-project/sglang/pull/61574)
- **PCIe-IPC all-reduce on 2-GPU systems** — let it engage by default instead of falling back to custom all-reduce: [#61242](https://github.com/sgl-project/sglang/pull/61242)
- **Qwen3 multi-item scoring** — skip KV cache writes in the FlashInfer path: [#61949](https://github.com/sgl-project/sglang/pull/61949)
- **Fast engine recovery (Weight Cache Daemon)** — Phase 1 already landed (#27139): post-quantized weights served over CUDA IPC drop Qwen3-235B FP8 load from **~306–327s to <1s**; roadmap tracks Phase 2: [#33522](https://github.com/sgl-project/sglang/issues/33522)
- **Adaptive speculative decoding** — roadmap targeting agentic/mixed workloads where acceptance rates drift between low and high phases: [#23705](https://github.com/sgl-project/sglang/issues/23705)
- **Graph memory accounting refactor** — `GraphCaptureUsage` / `GraphUsageLedger` replace the static usage-replacement helpers: [#61951](https://github.com/sgl-project/sglang/pull/61951)

---

## 5. Stability & Regressions

Ranked by severity. Several of today's highest-severity reports were CLOSED (fixes landed or deemed inactive), which is a positive signal for the kernel-audit effort.

**High severity — crashes / memory safety**
- **[CLOSED] Speculative decoding SIGKILLs server on first non-greedy request** — flashinfer verify-sampling JIT fails on pip-installed bundles (bundled cccl vs pip cu13 toolkit), killing the process tree; greedy traffic unaffected: [#43412](https://github.com/sgl-project/sglang/issues/43412)
- **[CLOSED] `apply_token_bitmask_inplace_kernel`** — ignored row strides (silent corruption), signed int32 >2 GiB overflow (CUDA IMA), unguarded negative/OOB indices, float64 `num_warps=64` launch crash: [#57735](https://github.com/sgl-project/sglang/issues/57735)
- **[CLOSED] `get_cutlass_w4a8_moe_mm_data`** — no shape/dtype/stride validation, blind int32 casts, `3*num_experts` OOB writes (type confusion): [#60224](https://github.com/sgl-project/sglang/issues/60224)
- **[CLOSED] `fused_k_indexer_norm_rope_store`** — out-of-range `out_cache_loc` writes a full page past the cache: [#61255](https://github.com/sgl-project/sglang/issues/61255)
- **[OPEN] Absorbed-MLA KV-B LoRA intermediates ignore `SGLANG_OPT_LORA_OVERLAP_MAIN_ALLOC`** — memory-overlap contract violation: [#61715](https://github.com/sgl-project/sglang/issues/61715)
- **[CLOSED] [CPU] `shm_allgather` unvalidated dim index** (CWE-787): [#60743](https://github.com/sgl-project/sglang/issues/60743); **[CLOSED] [CPU] `bmm_cpu` missing third-dim check**: [#60683](https://github.com/sgl-project/sglang/issues/60683)

**Medium severity — correctness**
- **[CLOSED] MLA + FP8 KV: fa3/flashinfer_mla dequantise the entire per-layer KV pool every layer** — **43.7% of a decode step** on DeepSeek-R1 / 8×H200: [#35291](https://github.com/sgl-project/sglang/issues/35291)
- **[OPEN] `gpt-oss` tool parser drops everything before the last dot in tool names** — misroutes calls when `weather.get` and `get` coexist; a 2025 fix PR was closed unmerged: [#61614](https://github.com/sgl-project/sglang/issues/61614)
- **[CLOSED] Non-causal sliding-window attention ignored in TorchNativeAttnBackend**: [#39300](https://github.com/sgl-project/sglang/issues/39300)
- **[CLOSED] Mooncake PD: DSA tail slot mismatch when prefill/decode seq_len diverge on `last_chunk`**: [#46763](https://github.com/sgl-project/sglang/issues/46763)
- **[CLOSED] [AMD] GLM Gluon EP>1 32K prefill reads past the 2-GiB buffer-op window**: [#48483](https://github.com/sgl-project/sglang/issues/48483)

**Low severity / startup & UX**
- **[CLOSED] Default backend auto-selects flashinfer for `head_dim=32` (bge-small-en-v1.5), crashing on first `encode()`** with FlashInfer Internal Error + SIGQUIT: [#59541](https://github.com/sgl-project/sglang/issues/59541)
- **[CLOSED] NGRAM JIT: `size_t` not declared in `result.h`**: [#56136](https://github.com/sgl-project/sglang/issues/56136)
- **[CLOSED] Non-positive `--page-size` bypasses validation, crashes startup**: [#53828](https://github.com/sgl-project/sglang/issues/53828)
- **[CLOSED] `developer` role messages silently dropped by chat templates without role support**: [#40082](https://github.com/sgl-project/sglang/issues/40082)
- **CI health** — 1 broken, 19 flaky, 952 recently fixed on `main`: [#17050](https://github.com/sgl-project/sglang/issues/17050)
- **Minor:** Slack invite link broken: [#60941](https://github.com/sgl-project/sglang/issues/60941)

---

## 6. What This Means for Application Developers

- **Tool-calling reliability is the sharpest edge right now.** If you serve `gpt-oss` or Tekken Mistral models with dotted tool names, verify routing behavior — [#61614](https://github.com/sgl-project/sglang/issues/61614) is unfixed on main and silently truncates names. The Mistral fix in [#61982](https://github.com/sgl-project/sglang/pull/61982) is worth tracking if you use Nemo/tekken checkpoints.
- **Sampling + speculative decoding on pip installs is fragile.** [#43412](https://github.com/sgl-project/sglang/issues/43412) shows non-greedy requests can kill the whole process tree on CUDA-toolkit-less installs. If you rely on spec decode with temperature > 0, pin to a known-good bundle or test before upgrading.
- **Long-context and MoE throughput is improving fastest on AMD.** The gfx950 DSA series ([#45307](https://github.com/sgl-project/sglang/pull/45307), [#47276](https://github.com/sgl-project/sglang/pull/47276)) delivers double-digit interactivity gains on agentic traces — relevant if you're cost-optimizing on MI-series hardware.
- **Restart cost is collapsing.** The Weight Cache Daemon roadmap ([#33522](https://github.com/sgl-project/sglang/issues/33522)) already demonstrates sub-second weight reload for large FP8 models — plan for faster rolling deploys and blue/green cutovers.
- **New accelerator options are coming.** T-Head, Cambricon, and Ascend roadmaps signal multi-vendor expansion; if you're evaluating non-NVIDIA inference fleets, these are the issues to follow for support timelines.
- **Adaptive speculative decoding** ([#23705](https://github.com/sgl-project/sglang/issues/23705)) is designed exactly for agentic workloads with volatile acceptance patterns — expect future config surface here rather than a fixed draft length.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-27

## 1. Today's Highlights

A heavy SYCL batch landed today, spanning Xe2 DPAS flash-attention decode, Panther/Wildcat Lake XMX enablement, and the final piece of the online-dequant XMX series. MoE inference performance got broad attention across CUDA, Vulkan, and SYCL backends, with several PRs targeting expert-sparse and MoE-cache workloads. On the stability front, the highest-severity open item is a CUDA illegal memory access in `draft-dflash2` speculative decoding, which remains unresolved.

## 2. Releases & Breaking Changes

Seven builds shipped in the last 24h (b13717–b13725). None introduce breaking API or config changes; all are kernel/backend fixes and enablement.

- **b13725** — `common : fix --moe-cache-fit giving up early` ([#35961](https://github.com/ggml-org/llama.cpp/pull/35961)). The fit routine now retries with progressively larger reductions, fixing early aborts when primary/secondary device memory asymmetry is large.
- **b13724** — `sycl: use DPAS for F16 KV decode on Xe2 at head size 128` ([#35447](https://github.com/ggml-org/llama.cpp/pull/35447)).
- **b13723** — `vulkan: use one subgroup reduction per token in GATED_DELTA_NET` ([#35618](https://github.com/ggml-org/llama.cpp/pull/35618)).
- **b13722** — `models(granite): skip residual scale = 1.0f` ([#35790](https://github.com/ggml-org/llama.cpp/pull/35790)).
- **b13721** — `sycl: enable XMX ESIMD kernels on Panther Lake and Wildcat Lake` ([#35073](https://github.com/ggml-org/llama.cpp/pull/35073)).
- **b13718** — `sycl: Add kv_rows support for GGML_OP_FLASH_ATTN_EXT` ([#33487](https://github.com/ggml-org/llama.cpp/pull/33487)).
- **b13717** — `sycl: XMX enablement 4/4 — Dense enablement for on-line dequant` ([#32750](https://github.com/ggml-org/llama.cpp/pull/32750)).

## 3. New Model & Hardware Support

- **Panther Lake / Wildcat Lake XMX**: XMX ESIMD kernels now enabled on these Intel platforms ([#35073](https://github.com/ggml-org/llama.cpp/pull/35073), b13721).
- **Xe2 F16 KV decode at head size 128 via DPAS**: new kernel shares each K/V load across up to 16 query heads instead of 8 ([#35447](https://github.com/ggml-org/llama.cpp/pull/35447), b13724).
- **SYCL `kv_rows` for `FLASH_ATTN_EXT`**: enables non-contiguous KV access, a prerequisite for more efficient cache layouts ([#33487](https://github.com/ggml-org/llama.cpp/pull/33487), b13718).
- **Dory 2.0 (NVIDIA-Nemotron-Labs-Dory2.0-4B)**: new `Dory2` architecture with looped hybrid GDP + dense attention + MLP, conversion support, shared recurrent weights, and loop conditioning — open PR across all backends ([#32766](https://github.com/ggml-org/llama.cpp/pull/32766)).
- **GLM5.3 feature request closed as stale** ([#27922](https://github.com/ggml-org/llama.cpp/issues/27922)) — worth noting for anyone tracking upstream Zhihu-family model support.
- **Granite residual-scale fast path**: skips the multiply when scale is `1.0f` across granite and granite-switch ([#35790](https://github.com/ggml-org/llama.cpp/pull/35790), b13722).

## 4. Performance & Optimization

**Landed:**
- **SYCL Xe2 decode**: DPAS path for F16 KV at head size 128 ([#35447](https://github.com/ggml-org/llama.cpp/pull/35447)).
- **Vulkan GATED_DELTA_NET**: one subgroup reduction per token instead of two sequential passes ([#35618](https://github.com/ggml-org/llama.cpp/pull/35618)).
- **SYCL XMX online dequant**: dense enablement completing the 4-part XMX series ([#32750](https://github.com/ggml-org/llama.cpp/pull/32750)).

**In flight, with numbers:**
- **Vulkan MoE prompt processing**: up to **17% faster prompt reads** on Strix Halo-class chips by skipping empty expert tile columns ([#35907](https://github.com/ggml-org/llama.cpp/pull/35907), [#35994](https://github.com/ggml-org/llama.cpp/pull/35994)).
- **CUDA MoE**: skip unneeded J columns in MoE matmuls ([#35995](https://github.com/ggml-org/llama.cpp/pull/35995)).
- **CUDA strided-batched GEMM** for `MUL_MAT` broadcast across dim 3, replacing per-matrix `cublasGemmEx` fallbacks on unaligned batch pointers ([#35989](https://github.com/ggml-org/llama.cpp/pull/35989)).
- **HIP softmax**: skip bounds checks on full K/V blocks, use `__expf` ([#35996](https://github.com/ggml-org/llama.cpp/pull/35996)).
- **HIP RDNA4 MMVQ**: warp count scaled by row length; 2–8 column blocks widened ([#35190](https://github.com/ggml-org/llama.cpp/pull/35190)).
- **Vulkan ARGMAX routed through TOP_K with k=1** for large rows ([#35992](https://github.com/ggml-org/llama.cpp/pull/35992)).
- **Vulkan Intel Xe2 K-quant MMVQ**: 2 rows per workgroup for multi-column (num_cols ≥ 2) on Mesa ANV ([#35836](https://github.com/ggml-org/llama.cpp/pull/35836)).
- **SYCL DPAS decode**: K/V staging overlapped with compute in the q8_0 / head size 128 kernel ([#34832](https://github.com/ggml-org/llama.cpp/pull/34832)).
- **Vulkan MoE cache ops** extended to the Vulkan backend (lookup/fill/book previously CUDA-only) ([#34984](https://github.com/ggml-org/llama.cpp/pull/34984)).
- **Vulkan GATED_DELTA_NET on Intel**: multiple state columns per subgroup to share q/k loads; Xe2 uses 128-wide `S_V` ([#35987](https://github.com/ggml-org/llama.cpp/pull/35987)).

## 5. Stability & Regressions

**High severity:**
- **CUDA illegal memory access in `draft-dflash2` speculation** on RTX 4060 Ti / Windows, reproduced on builds b13586 and b13565. Crash correlates with high-acceptance speculation bursts; no confirmed fix PR yet. ([#35476](https://github.com/ggml-org/llama.cpp/issues/35476))
- **GLM-5.4 (glm-loop) + `--spec-type draft-dflash2` aborts on first request** with "layer input tensor is null" on RTX PRO 6000 Blackwell ([#35931](https://github.com/ggml-org/llama.cpp/issues/35931)).
- **Metal FA head size 256 regression**: ~**2.3× slower** on M4 at long context, traced to #29075 ([#33546](https://github.com/ggml-org/llama.cpp/issues/33546)).

**Medium severity:**
- **SYCL dual Arc Pro B60 MoE**: `--cpu-moe -sm layer` with a 40 GB MoE cache stalls, **~100–1000× slower**; 15 GB cache completes normally. Closed as stale. ([#31510](https://github.com/ggml-org/llama.cpp/issues/31510))
- **DeepSeek-V4.1-Flash gibberish on Vulkan with `-fa` enabled** (correct with `-fa off`) ([#31480](https://github.com/ggml-org/llama.cpp/issues/31480)).
- **SYCL tg regression (~18%)** on Qwen3.5/3.6 between `07ba74b` and `b9fcf77` on Arrow Lake iGPU ([#33632](https://github.com/ggml-org/llama.cpp/issues/33632)).
- **Vulkan Qwen4-35B-A3B (`qwen4exp`) slash-spam** on multi-GPU Polaris10 (7× RX 580), split-mode=layer ([#33862](https://github.com/ggml-org/llama.cpp/issues/33862)).
- **CUDA Windows `--fit` overfills GPU**: VRAM used by other processes is reported as free ([#35752](https://github.com/ggml-org/llama.cpp/issues/35752)).
- **SYCL MoE cache direct I/O fails with EFAULT**, silently falls back to mmap ([#35829](https://github.com/ggml-org/llama.cpp/issues/35829)).
- **Windows offloaded pages stay in working set** after load; `unmap_fragment()` still empty on Windows ([#32373](https://github.com/ggml-org/llama.cpp/issues/32373)).

**Low severity / correctness edge cases:**
- **`json-schema-to-grammar`: `format="time"` / `"date-time"` rejects valid RFC 3339 timestamps** by hardcoding exactly 3 fractional digits. Fix PR open: [#35991](https://github.com/ggml-org/llama.cpp/pull/35991). ([#35947](https://github.com/ggml-org/llama.cpp/issues/35947))
- **CUDA `mul_mat` not batch-invariant for IQ quants at n=5 and n=8 on SM120** — affects lossless speculative decoding guarantees ([#28111](https://github.com/ggml-org/llama.cpp/issues/28111)).
- **MiniMax-M3 tool-call parse failure** on free-form object / array-without-items argument schemas ([#35814](https://github.com/ggml-org/llama.cpp/issues/35814)).
- **`llama-server -np 2` decode collapse**: one slot stalls while the other prefills a 24k-token prompt ([#34922](https://github.com/ggml-org/llama.cpp/issues/34922)).
- **Jinja rendering overhead** with long tool-call histories and early-exit loops ([#32002](https://github.com/ggml-org/llama.cpp/issues/32002)).
- **CUDA pool2d warp kernel OOB read** when a window is fully in padding — closed, fix merged ([#35336](https://github.com/ggml-org/llama.cpp/pull/35336)).
- **SYCL `TIMESTEP_EMBEDDING` padding bug for odd dims** when `dim/2` is a multiple of 256; fix PR open ([#35998](https://github.com/ggml-org/llama.cpp/pull/35998)).

## 6. What This Means for Application Developers

- **MoE workloads are the active optimization frontier.** If you serve Qwen4-35B-A3B or similar sparse models, several in-flight PRs target exactly your pain points — prompt processing on Vulkan, CuBLAS fallback overhead on CUDA, and expert tile waste. Expect measurable prefill gains within days.
- **Speculative decoding remains the sharpest edge.** `draft-dflash2` has two open crashes ([#35476](https://github.com/ggml-org/llama.cpp/issues/35476), [#35931](https://github.com/ggml-org/llama.cpp/issues/35931)) and one correctness caveat ([#28111](https://github.com/ggml-org/llama.cpp/issues/28111) — IQ quants not batch-invariant on SM120). If you rely on lossless greedy speculation, pin your quant/arch combo and test before upgrading.
- **Intel users get substantially better coverage.** Xe2 DPAS decode, Panther/Wildcat Lake XMX, and online-dequant XMX are all landing. On Arc Pro B-class hardware with F16 KV, decode throughput should improve materially.
- **Multi-slot serving still has scaling issues.** [#34922](https://github.com/ggml-org/llama.cpp/issues/34922) shows prefill starving concurrent decode on `-np 2`; if you run shared llama-server instances, benchmark concurrency before committing capacity.
- **Grammar/JSON reliability issues persist.** The RFC 3339 time/date-time bug ([#35947](https://github.com/ggml-org/llama.cpp/issues/35947)) and MiniMax-M3 tool-call schema gaps ([#35814](https://github.com/ggml-org/llama.cpp/issues/35814)) are the kinds of things that fail silently in agents. Validate structured output paths in your test suite rather than trusting the grammar to cover every schema shape.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-27

## Today's Highlights
No releases landed in the last 24h, but the issue/PR queue is dense with work on agent-mode integration (`ollama run -x` gaining ACP and MCP support), a significant default-context change to memory-fitting heuristics, and a batch of multi-request throughput and memory-reporting bugs. The most consequential in-flight change is PR #20883, which replaces Ollama's fixed context sizing (4k/32k/256k based on VRAM) with a "largest context that fits in memory" default — a behavior shift worth tracking for anyone relying on current defaults.

## Releases & Breaking Changes
- **No new releases in the last 24h.**
- **Behavior change incoming (PR #20883, open):** default llama.cpp context sizing moves from fixed tiers to the largest context that fits in memory, unloading other models if needed. This is not yet merged but will materially change memory footprint and model-loading behavior for multi-model hosts. https://github.com/ollama/ollama/pull/20883
- **`ollama create --combine` drops `--draft-quantize` silently** (#20928, open): the flag is accepted but stripped from the request; command reports success with no effect. No fix PR referenced yet. https://github.com/ollama/ollama/issues/20928

## New Model & Hardware Support
- **Qwen4 Q4XS (~26 GB) GGUF** requested (#20910) — smaller quantization for memory-constrained local runs. https://github.com/ollama/ollama/issues/20910
- **Mistral 5 Nano / Flash cloud hosting** requested (#20793) — open weights currently available locally but not on Ollama Cloud. https://github.com/ollama/ollama/issues/20793
- **ROCm gfx1150 mitigation:** PR #20702 disables HIP graphs specifically for Gemma 4 31B on single-GPU Linux ROCm gfx1150 to avoid intermittent segfaults. https://github.com/ollama/ollama/pull/20702
- **Hardware telemetry:** PR #20506 sends machine model, memory, and VRAM to ollama.com via an `X-Ollama-Client-Hardware` header (macOS client/app only, not to third-party hosts). https://github.com/ollama/ollama/pull/20506

## Performance & Optimization
- **Decode throughput drop with concurrency** (#20398, open): with `OLLAMA_NUM_PARALLEL=4`, total generation speed drops ~43% once three non-contiguous slots are in flight; root-caused to non-unified KV cache in bundled llama-server. Proposal: enable `--kv-unified` by default when `OLLAMA_NUM_PARALLEL > 1`. https://github.com/ollama/ollama/issues/20398
- **Tokenizer speedup (PR #20737):** BPE encoding reported 80–202× faster on Go source, 14–81× on other languages; 2.4–11× faster loading, 58% fewer bytes allocated, 95–99% fewer allocations per request. Package also moved to repo root. https://github.com/ollama/ollama/pull/20737
- **MLX prefix cache bug (PR #20640):** preserves reusable aligned prefill checkpoints across soft eviction, so a prefix match actually restores usable state at a batch boundary. https://github.com/ollama/ollama/pull/20640
- **Streaming client disconnect leaks runner slots (PR #20923):** producer goroutine can block forever sending to an unread channel, holding a slot; once all slots are consumed, subsequent requests hang until model unload. https://github.com/ollama/ollama/pull/20923

## Stability & Regressions
Ranked by severity:

1. **glm-ocr regression in 0.35.1+** (#18810, open; #20938, closed-duplicate): "Table Recognition:" returns plain text or loops to 16,384 tokens with HTTP 500 "token repeat limit reached" on Windows 11 / RTX 5060 Ti. Works on 0.34.0. No fix PR referenced. https://github.com/ollama/ollama/issues/18810
2. **`hf.co` model pulls fail mid-download** (#20912, open): pulls abort with `http: no Location header in response` after the main GGUF blob completes, specifically on repos containing `mmproj`. Reproduces on macOS M4 Max / 0.40.26. https://github.com/ollama/ollama/issues/20912
3. **VRAM/size reporting inaccuracies** (#17251 closed, #19996 closed, #19204 closed): `ollama ps` / `/api/ps` under-report `size_vram`, show "100% GPU" when spilling to RAM, and return `size_vram: 0` when buffer-size log lines split across pipe reads. Multiple independent reports all triaged today. https://github.com/ollama/ollama/issues/17251 · https://github.com/ollama/ollama/issues/19996
4. **MLX vision prefix-cache divergence** (#20858, open): a cached-prefix vision request returns different (worse) structured output than a fresh eval under `OLLAMA_KV_CACHE_TYPE=q8_0`. https://github.com/ollama/ollama/issues/20858
5. **GCC 15 build failure** (#19714, closed): missing `#include <cstdint>` in `llama-mmap.h` breaks source builds. Closed. https://github.com/ollama/ollama/issues/19714
6. **`ollama launch pi --model` no longer offers to download missing models** (#20936, open) — CLI regressed to hard error instead of prompting. https://github.com/ollama/ollama/issues/20936
7. **Gemma 4 malformed tool calls** (#20898, open): model uses the program name as the tool instead of the declared `terminal` tool, and clients can't recover the raw text to repair it. Related fix in flight: PR #20239 constrains Gemma 4 tool calls with a grammar. https://github.com/ollama/ollama/issues/20898 · https://github.com/ollama/ollama/pull/20239
8. **`tool_choice` still ignored** (#17921, open, since 0.32.15): forced returns plain text; `none` still calls tools, on both OpenAI and Anthropic compat layers. https://github.com/ollama/ollama/issues/17921

## What This Means for Application Developers
- **Multi-tenant serving needs attention.** #20398 and #20923 both hit concurrent-request throughput and slot exhaustion. If you run `OLLAMA_NUM_PARALLEL > 1`, expect ~40%+ decode degradation under certain slot layouts until `--kv-unified`-style defaults land, and audit for streaming clients that disconnect mid-response — they can wedge the model for everyone.
- **Don't trust `ollama ps` for capacity planning.** Multiple reports show `size_vram` and the "100% GPU" indicator are unreliable on Windows and under split log reads; use `rocm-smi` / `nvidia-smi` for real allocation.
- **Agent-mode is becoming first-class.** `ollama run -x` is gaining ACP over stdio (PR #20815) and MCP server support (PR #20891), plus a retry path for malformed tool calls mid-stream (PR #20941, merged/closed). If you're building editor-integrated or tool-using agents, this is the surface to watch.
- **Ollama is now reporting your hardware upstream** (PR #20506) when requests target ollama.com — relevant if you have data-egress or privacy constraints.
- **Tokenizer gains (PR #20737)** are internal but will show up as lower CPU overhead on high-throughput prompt ingestion once merged; the package path change (`mlxrunner/tokenizer` → `tokenizer/`) is a source-level breaking change for anyone importing it directly.
- **No migration action required today** — but pin your version if you depend on current context-size defaults, since PR #20883 will change them repo-wide when it merges.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-27

## 1. Today's Highlights

The LiteLLM gateway is seeing heavy routing-layer stabilization work today: multiple Claude/agentic-translation regressions around `/v1/messages`, Responses bridging, and guardrails on cached streams are being patched in near-real-time (PRs #61870–#61874). A cluster of router correctness bugs — usage-based routing TPM oversubscription, cooldown readmission bursts, and team-key deployment affinity — were either reported or addressed, signalling hardening of the multi-deployment routing path. No new releases landed in the last 24h, and most open issues skew toward p2/p3 feature requests (budget rollover, quota probing, OCSF audit events) rather than p0 incidents.

## 2. Releases & Breaking Changes

**None.** No new releases in the last 24h. No API/config migrations announced today.

Two closed p0/p2 regression items worth noting as context (fixes already merged, not today's news):
- #61803 (CLOSED, p0) — `/user/daily/activity/aggregated` returned 500 for 30+ day ranges under `database_disable_prepared_statements: true` since 1.114.0 → [link](https://github.com/BerriAI/litellm/issues/61803)
- #61790 (CLOSED, p2) — OTel `gen_ai.response.finish_reasons` emitted as JSON string rather than `string[]` (semconv violation) → [link](https://github.com/BerriAI/litellm/issues/61790)

## 3. New Model & Hardware Support

No new backends or hardware paths today. Ongoing provider-translation work touches existing model families:

- **DeepSeek V4.1** — token counter was over-counting the hidden thinking prompt when thinking was disabled (~25 tokens high vs. bill; Anthropic count endpoint 500 on Python 3.10 for Baseten). Fix PR open → [PR #61873](https://github.com/BerriAI/litellm/pull/61873)
- **Claude Opus 5.6 on Bedrock inference-profile ARNs** — `/v1/responses` tool conversations stopping with 400 due to dropped thinking blocks. Fix PR open → [PR #61870](https://github.com/BerriAI/litellm/pull/61870)
- **Gemini / Vertex** — orphaned `tool_result` messages after history truncation raise unhandled 500 in `convert_to_gemini_tool_call_result`. Open bug → [Issue #46467](https://github.com/BerriAI/litellm/issues/46467)

## 4. Performance & Optimization

No new benchmarks landed today. In-progress routing-perf/correctness proposals:

- **Router readmission under cooldown** — a deployment is fully readmitted at full share the moment cooldown expires, causing a burst of failures every cycle; asks for probe-before-readmit. Open → [Issue #60981](https://github.com/BerriAI/litellm/issues/60981)
- **Usage-based-routing-v2 TPM accounting** — TPM counted only at completion, so concurrent in-flight requests can exceed a deployment's TPM. Open, lift:medium → [Issue #60826](https://github.com/BerriAI/litellm/issues/60826)
- **Latency-based routing + Redis timeout expiry** — fixed: a single timeout could starve a healthy deployment indefinitely. PR closed → [PR #61773](https://github.com/BerriAI/litellm/pull/61773)
- **Proactive capacity routing** — feature request to route around low subscription capacity *before* 429 using normalized per-deployment quota snapshots. Open → [Issue #61602](https://github.com/BerriAI/litellm/issues/61602)

## 5. Stability & Regressions

Ranked by severity (fix PRs exist where noted):

1. **Streamed `/v1/messages` context-window fallback logged as success despite failure** — a failed fallback after overflow was recorded as a successful model call. Fix PR open → [PR #61868](https://github.com/BerriAI/litellm/pull/61868); originating change → [PR #60839](https://github.com/BerriAI/litellm/pull/60839)
2. **Cached streamed `/v1/completions` bypassed after-delivery guardrails and Presidio PII masking** — regressed with #61726 cache replay. Fix PR open → [PR #61874](https://github.com/BerriAI/litellm/pull/61874)
3. **`/v1/messages` → OpenAI-compatible bridge drops `tool_reference` results** (Claude Code ToolSearch returns empty). Open, lift:small → [Issue #61828](https://github.com/BerriAI/litellm/issues/61828)
4. **OpenRouter 404 cools down a deployment for all callers** when one request has "no provider for these parameters." Open → [Issue #61835](https://github.com/BerriAI/litellm/issues/61835)
5. **Team-key deployment affinity lost** in mixed shared/team groups after one rate-limit failover; keys drift to shared deployments. Fix PRs open/merged → [PR #61871](https://github.com/BerriAI/litellm/pull/61871), [PR #61777](https://github.com/BerriAI/litellm/pull/61777)
6. **DB-registered `chatgpt` provider models skip `ChatGPTResponsesAPIConfig`**, streaming fails with "Stream must be set to true." Stale/open → [Issue #28044](https://github.com/BerriAI/litellm/issues/28044)
7. **Proxy exposes models by type as well as name** — unintended model enumeration on the proxy API. Open → [Issue #14257](https://github.com/BerriAI/litellm/issues/14257)
8. **Responses bridge merges text/reasoning/text segments into index 0** — consumers cannot reconstruct ordered segments. Closed/fix landed → [Issue #61565](https://github.com/BerriAI/litellm/issues/61565)
9. **Pass-through routes (`/anthropic`, `/gemini`) skipped tag-selected during-call guardrail** check. Fixed → [PR #61774](https://github.com/BerriAI/litellm/pull/61774)
10. **`ModelNotMappedError` in `litellm/utils.py`** — auto-generated report with no request context. Open → [Issue #59701](https://github.com/BerriAI/litellm/issues/59701)
11. **Empty model list loaded despite valid YAML** on proxy start (Gemini). Open → [Issue #51933](https://github.com/BerriAI/litellm/issues/51933)
12. **Streaming chunk with zero choices rebuilt to have none** → 500 on Azure streams requesting usage. Fix PR open → [PR #61867](https://github.com/BerriAI/litellm/pull/61867)
13. **Guardrail content filter misses SSN/phone/Visa/IPv4 after escaped line break** when block_code_execution runs first. Fix PR closed → [PR #61872](https://github.com/BerriAI/litellm/pull/61872)
14. **Gateway reliability alerts now keyed on HTTP outcomes** (not tool-level errors) — reduces false-positive alerting. PR open → [PR #61869](https://github.com/BerriAI/litellm/pull/61869)

## 6. What This Means for Application Developers

- **Claude Code / Anthropic `/v1/messages` users**: if you run multi-turn tool workflows via Bedrock inference-profile ARNs or through the OpenAI-compatible bridge, expect intermittent 400s and dropped `tool_reference` blocks; #61870 and #61828 are the ones to track. History-truncating agents routing to Gemini should avoid orphaning `tool_result` messages until #46467 lands.
- **Guardrail coverage has gaps on cached streams**: if you rely on Presidio/PII masking or after-delivery guardrails, cached streamed completions can bypass them today (#61874). Treat cache hits as a potential compliance delta until merged.
- **Router behavior is the main risk area**: usage-based-routing-v2 does not reserve TPM for in-flight requests (#60826), and cooldown expiry causes synchronized failure bursts on still-unhealthy deployments (#60981). For production multi-deployment setups, consider conservative `tpm` headroom and monitoring failover bursts until these land.
- **Team-scoped deployment affinity** is being restored (#61871, #61777); if you use team models mixed with shared models and opt-in affinity, deployment pinning may be unstable on the current release.
- **Cost/budget operators**: `GET /spend/logs/v2` still filters only by `startTime`, complicating end-time billing reconciliation (#36666); budget rollover for API keys and proactive upstream quota probing remain requests, not features (#61415, #34734).
- **Observability**: if you consume OTel GenAI attributes, note the `finish_reasons` semconv fix (#61790 is closed) and the corrected gateway reliability alert semantics (#61869) — update dashboards/alerts that assumed the prior string-encoded format.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-27

## 1. Today's Highlights

No new releases landed in the last 24h, but merge activity is intense: Daniel Han (`danielhanchen`) pushed a wave of Studio-focused PRs covering multi-slot context handling, cross-chat RAM parking, and expert-cache gating. A cluster of agentic-tool-calling stability issues (vLLM backend errors, MCP toggles resetting, hung tool confirmations) remains open and unresolved. On the positive side, pipeline-parallel full fine-tuning now works for tied-embedding architectures, and Windows Ryzen iGPU users gain GGUF image-model support.

## 2. Releases & Breaking Changes

None in the last 24h. Note the ongoing Studio refactors under `oobabooga` ([#26062](https://github.com/unslothai/unsloth/pull/26062), [#26064](https://github.com/unslothai/unsloth/pull/26064)) that unify model resolution and trainer-argument construction across `FastLanguageModel`/`FastModel` and all training modes — these fix drift bugs but are internal-behavior changes worth watching on upgrade.

## 3. New Model & Hardware Support

- **Windows Ryzen iGPU (shared RAM) image models (PR [#27233](https://github.com/unslothai/unsloth/pull/27233))**: FLUX.1, FLUX.1 Kontext, and Krea-2 now load on 24 GB Ryzen systems; Qwen-Image / Qwen-Image-Edit / Qwen-Image-Layered on 32 GB. Kontext and Layered previously required more headroom.
- **Pipeline-parallel full fine-tuning for tied embeddings (PR [#27224](https://github.com/unslothai/unsloth/pull/27224))**: `UNSLOTH_PARALLEL="pp=2"` now trains Qwen3-1.7B, Llama 3.2, and Gemma with `full_finetuning=True` — previously refused because input/output embeddings share one weight.
- **sd.cpp pin bump (PR [#27251](https://github.com/unslothai/unsloth/pull/27251))**: moved to the Dec-26 build; CPU-only image decode is 2–3× faster (FLUX.2 klein 4B 1024×1024 on Ryzen AI Max+ 395: 38s vs 51s).
- **EXL3 checkpoint handling gaps**: Studio recognizes EXL3 checkpoints but still lets vLLM/SGLang ([#21263](https://github.com/unslothai/unsloth/issues/21263)) and ExLlamaV3 accept mismatched quantization formats (bitsandbytes, FP8, compressed-tensors) before unloading the current model, then fails ([#21262](https://github.com/unslothai/unsloth/issues/21262)).

## 4. Performance & Optimization

- **Expert cache thresholds relaxed (PR [#27250](https://github.com/unslothai/unsloth/pull/27250))**: Gemma-4-26B and Qwen3.6-35B now get the expert cache with slightly less free VRAM (below the prior 25%-of-experts / 3 GiB cutoffs).
- **Extra llama-server args no longer disable optimizations (PR [#27255](https://github.com/unslothai/unsloth/pull/27255))**: previously any added argument (even `--metrics` or `--temp 0.7`) disabled drafter, expert cache, and context tuning; now only memory-affecting args should.
- **LTX-2.3 video default steps reduced (PR [#27209](https://github.com/unslothai/unsloth/pull/27209))**: full "dev" model starts at 30 steps instead of 40 (~25% faster clips), matching Lightricks guidance.
- **Compacted-chat retrieval latency (PR [#27249](https://github.com/unslothai/unsloth/pull/27249))**: after compaction, subsequent questions no longer stall ~5s each due to per-turn embedding computation (256 parts/question).
- **Multi-slot / RAM parking fixes (PRs [#27254](https://github.com/unslothai/unsloth/pull/27254), [#27256](https://github.com/unslothai/unsloth/pull/27256))**: context/KV auto-detection now respects multi-slot launches (drafter differences); parking is no longer disabled wholesale when the full-context budget slightly misses the 25% RAM share.
- **Repeated Load no longer reloads image/video models (PR [#27187](https://github.com/unslothai/unsloth/pull/27187))**.

## 5. Stability & Regressions (ranked)

1. **Windows system freeze during QLoRA training** — [#27081](https://github.com/unslothai/unsloth/issues/27081) (OPEN, 2 comments). Desktop app hard-freezes Windows mid-training. No fix PR visible; highest severity for training users.
2. **Agent re-answers after final reply due to trailing tool call** — [#25766](https://github.com/unslothai/unsloth/issues/25766) (OPEN, 6 comments). Harness re-generates after a complete answer; affects any agent loop with end-of-turn tool calls.
3. **Intermittent "Error communicating with custom/vllm" in multi-turn agentic calls** — [#27193](https://github.com/unslothai/unsloth/issues/27193) (OPEN, 3 comments). Studio + Basalt v0.11.0 backend; high impact for BYO-inference users.
4. **Tool-confirm race hangs generation** — [#26651](https://github.com/unslothai/unsloth/issues/26651) (OPEN). Approval arriving <1 ms after parse means the call never executes and generation hangs.
5. **JSON Schema tool selection bug with nested `anyOf` + `additionalProperties`** — [#27194](https://github.com/unslothai/unsloth/issues/27194) (OPEN). Reproduced with Qwen, Muse Glimmer, NemoChonk under GitHub Copilot harness.
6. **MCP server toggles reset to OFF every new chat** — [#26234](https://github.com/unslothai/unsloth/issues/26234) (OPEN). Silent loss of tools — no error surfaced.
7. **llama-server abort with Qwen3.8 MTP + tensor split** — [#26547](https://github.com/unslothai/unsloth/issues/26547) (CLOSED, 6 comments). Resolved.
8. **Qwen4-35B slow decode in b13171 llama.cpp fork** — [#23585](https://github.com/unslothai/unsloth/issues/23585) (OPEN, 7 comments). Dual-GPU CUDA 13.3 regression.
9. **Vision image attach fails on Gemma-4-26B GGUF** — [#6305](https://github.com/unslothai/unsloth/issues/6305) (OPEN, 9 comments). Needs valid mmproj; error messaging unclear.
10. **Sandbox escape in Studio terminal tool** — [#4818](https://github.com/unslothai/unsloth/issues/4818) (OPEN, security). Sandboxing bypassable to run `sudo`/`chmod`. Long-standing, low activity — treat as known risk.

## 6. What This Means for Application Developers

- **Agent harnesses need defensive retry logic.** Issues #25766, #26651, and #27193 all describe failure modes at the tool-call boundary (duplicate final answers, hung approvals, intermittent backend errors). If you're building on Studio, add idempotency keys on tool execution and timeouts on tool-confirm flows.
- **MCP + tooling config is not yet persistent.** #26234 means new chats silently lose tools — don't assume server state carries across sessions; re-verify tool availability per conversation startup.
- **Multi-slot deployments get more predictable memory behavior** with PRs #27254/#27256 landing, but the drafter mismatch in multi-slot auto mode is a live concern until merged — pin explicit context/KV settings if you run >1 concurrent slot.
- **Pipeline-parallel fine-tuning for tied-embedding models** (Qwen3-1.7B, Llama 3.2, Gemma) is now viable via `UNSLOTH_PARALLEL="pp=2"` — useful for small-model multi-GPU setups where DDP previously left GPUs idle.
- **CPU-only image generation got materially faster** (2–3× on Ryzen AI Max+ 395) — worth re-benchmarking if you had gated image features behind GPU availability.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*