# AI Infrastructure Digest 2026-12-31

> Generated: 2026-12-31 01:37 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Ecosystem
**Digest date: 2026-12-31**

---

## 1. Ecosystem Overview

The ecosystem is in a **correctness-and-control phase** rather than a feature-explosion phase. Mature serving engines (vLLM, SGLang) are investing in KV offloading/tiering, live reconfiguration, and distributed-collective correctness, while a wave of regressions (DCP + speculative decoding in vLLM; PP/collective deadlocks in SGLang) shows that scale-out features have outrun their test coverage. Local runtimes (llama.cpp, Ollama) are absorbing new model architectures at high velocity but repeatedly regress on GPU/backend backends (Vulkan, ROCm, CUDA OOM). Gateways (LiteLLM) and training frameworks (Unsloth) are increasingly the surface where **cost accounting, tool calling, and prompt-caching semantics** break — a sign that the frontier has shifted from raw token throughput to *agent-grade reliability*.

---

## 2. Activity Comparison

| Project | Layer | Issues (active/notable) | PRs (active/notable) | Releases (last 24h) | Dominant signal |
|---|---|---|---|---|---|
| **vLLM** | Serving engine | ~15 ranked + long-running RFCs (#25700, #73184) | ~15+ (many perf/offload) | **None** | Spec-decode + DCP correctness cluster |
| **SGLang** | Serving engine | 10 ranked + flaky tracker (#42752, 601 cmts) | Multiple NPU/AMD/NVIDIA PRs | **None** | 3 critical PP/collective bugs |
| **llama.cpp** | Local runtime | 13 ranked + trackers | ~10 merged/open | **6+ builds** (b13833–b13844) | New arch + server API fixes |
| **Ollama** | Local runtime | 7 ranked + top-voted #5245 (174 👍) | 3 new PRs from maintainer | **None** | CUDA OOM + layer-spill regressions |
| **LiteLLM** | Gateway | 5 ranked (incl. P0 #62572) | Multiple router-resilience PRs | **v1.117.0-rc.1** | Cross-replica state + billing bugs |
| **Unsloth** | Training/fine-tuning | 10 ranked | ~7 (incl. MoE LoRA fixes) | **v0.1.944-beta** | ROCm correctness regressions |

**Takeaways:** Only llama.cpp, LiteLLM, and Unsloth shipped releases today. The two pure serving engines (vLLM, SGLang) are in RFC/refactor mode with **zero releases but high issue severity** — consistent with stabilizing before a config-surface change.

---

## 3. Model Support Race

| New model / arch | vLLM | SGLang | llama.cpp | Ollama | Unsloth |
|---|---|---|---|---|---|
| **Qwen4-35B-A3B** | MTP output-flip bug (#74051) | B200/GB200 perf tracking (#57311) | 3 open regressions (#34920, #33751, #36250) | — | ROCm regressions (#23735, #24619) |
| **GLM-5.x** | GLM-5.4 vision (PR #79178); 5.3-Flash CUDA crash (#78016) | GLM-5.4 NVFP4 PP garble (#61988) | — | GLM 5.3 Flash OOM (#21117) | — |
| **DeepSeek V4.1** | — | SM90 fused prefill kernels (#63044) | — | Parser fix merged (#21127) | — |
| **Kimi K3.1** | — | AMD gfx950 DCP8 decode (#60241) | — | — | — |
| **Mistral5 NemoChonk** | ROCm gfx950 path (#75400) | — | — | — | — |
| **Granite Docling V2** | — | — | **Merged (b13844)** | — | — |
| **HY4 Flash** | — | — | **DFly2 spec drafting (b13841)** | — | — |
| **Gemma4** | — | — | — | Vision fix on Jetson (#16952) | — |
| **IQuest-Q1** | — | **Ascend NPU (PR #56941)** | — | — | — |

**Verdict:** llama.cpp ships new-architecture support fastest (Docling V2, HY4 Flash, ERNIE 5.5 in flight). SGLang leads on **accelerator breadth** (Ascend NPU, AMD gfx950, Blackwell). vLLM leads on **production flagship models** (GLM-5.4, Mistral5) but with more correctness debt. Ollama trails on new-arch coverage but is closing tool-call gaps. Notably, **Qwen4-35B-A3B appears in regressions across four projects simultaneously** — it is the current stress-test model for the ecosystem.

---

## 4. Performance Frontier

| Optimization axis | Most active project(s) | Concrete signals |
|---|---|---|
| **KV cache / offloading/tiering** | **vLLM** | THP & hugetlbfs CPU-tier backends (#74138, #75105), admission policy (#76227), zero-overhead connector (#77160), GPU offload crash recovery (#73343). Ecosystem's most mature tiering story. |
| **Distributed serving (PP, DP, EP)** | **SGLang** | PP cost model (#62550), 1M DSA indexer chunking (#61883), but also the day's 3 critical collective bugs. |
| **Quantization / low-bit kernels** | **llama.cpp**, **vLLM** | llama.cpp: IQ2/IQ3 matvec (#36354), MKV KV types (#34119), PQ1/PQ2 proposals. vLLM: NVFP4 MoE on gfx950 (#47553), sparse MLA top-k sizing (#79160). |
| **Kernel fusion / attention** | **SGLang** | DeepSeek-V4.1 fused SM90 prefill (#63044); AMD `q_b_proj`+indexer GEMM merge (#60241); NPU DeepSelect for spec logprobs (#61076). |
| **LoRA/MoE training precision** | **Unsloth** | MoE LoRA bf16 rounding fixed (#28870), FP8 LoRA delta preservation (#28874), illegal-memory crash fix on gfx110x (#28873). |
| **Observability / cost** | **LiteLLM** | 10 GB Usage-page memory blowup (#62360); double-billing fixes (#62203, #62723). |

**Pattern:** Serving engines optimize **KV/memory hierarchy**; local runtimes optimize **quantization math**; training frameworks optimize **precision fidelity**; the gateway optimizes **accounting correctness**. Fusion work is concentrated in SGLang's NVIDIA/AMD paths.

---

## 5. Layer Positioning

| Layer | Projects | Primary consumers | Invariant they protect |
|---|---|---|---|
| **Serving engine (datacenter)** | vLLM, SGLang | Platform teams, model vendors | Throughput-under-SLA at scale; correctness under distributed decoding |
| **Local runtime (edge/dev)** | llama.cpp, Ollama | App developers, desktop users | Model coverage + backend portability; single-machine ergonomics |
| **Gateway / proxy** | LiteLLM | Platform/FinOps, multi-provider apps | Cost/rate-limit correctness, auth isolation, provider abstraction |
| **Training / fine-tuning** | Unsloth | Model authors, adapter builders | Gradient/LoRA numerical fidelity; consumer-GPU affordance |

**Structural note:** vLLM and SGLang are converging on the same feature set (KV tiering, spec decode, multi-hardware) yet **diverge on distribution strategy** — vLLM via RFC-driven config unification (#25700), SGLang via NPU/AMD backend breadth. LiteLLM is the only project whose bugs are *cross-replica state races* — it is the layer where horizontally scaled deployments first break. Unsloth's Creative Studio release signals **layer expansion** from training-only into generative media, blurring the boundary with local runtimes.

---

## 6. Trend Signals

**1. Speculative decoding is not yet safe for structured output.**
Three independent vLLM reports (#72719, #73922, #74051) show DCP + spec decode breaking guided decoding and greedy determinism. SGLang has its own spec-verification work (DeepSelect, #61076). **Agent developers: avoid spec decode for tool-calling/JSON-constrained workloads until cross-reported fixes land.** This is the single highest-severity application-facing signal today.

**2. KV offloading is becoming a real memory hierarchy.**
vLLM's THP/hugetlbfs backends, admission policies for agentic traces, and tiering specs indicate that **long-context agent memory will be CPU/EC-backed by default**. Plan for configurable tiers, not a single offload flag.

**3. Prompt caching is now a cost-critical, fragile path.**
LiteLLM's **P0 #62572** silently strips Claude Code's billing header → prompt-caching disabled → potentially 10–100× cost increase with no error. Combined with llama.cpp's `timings.cache_n` cross-client leak (#32336) and Ollama's context auto-sizing change (#20883), **cache semantics are the most under-tested high-impact surface** for cost-sensitive deployments.

**4. Default context size is becoming non-deterministic.**
Ollama PR #20883 replaces fixed VRAM tiers with "largest context that fits." Great for UX, hostile to CI, benchmarks, and cost modeling. **Pin `num_ctx` explicitly in every non-interactive environment.**

**5. Accelerator breadth is real, but so is accelerator risk.**
SGLang (Ascend, gfx950, Blackwell), vLLM (ROCm/Intel), llama.cpp (Xe2, Adreno, Hexagon), and Unsloth (Intel Arc gap) all show multi-vendor momentum — yet **ROCm + Qwen4-35B-A3B is currently unfixable across three projects** (#23735, #24619, #23585). Multi-vendor ≠ drop-in portability.

**6. Gateway reliability is the new bottleneck for agents.**
LiteLLM's cross-replica 429s (#60721), budget-vs-spend disagreement (#27735), and per-caller credential cooldown bug (#61835) all surface only at scale. **If you run agents behind LiteLLM in multi-replica mode: run one replica or accept conservative rate limits until these land.**

**7. OS/platform packaging is back.**
Unsloth's signed Windows binaries (Smart App Control), Ollama's Windows autostart CWE-428, and llama.cpp's CUDA 11.4/Jetson build failures show **enterprise fleet deployment friction is now a first-class concern** — not a side note.

### What to watch next
- **vLLM live-reconfiguration RFC (#73184)** — if merged, it collapses restart cost and changes deployment cadence economics.
- **SGLang PP/collective bugs (#63165–67)** — resolution timeline signals whether distributed weight updates are production-viable in 2027.
- **LiteLLM P0 #62572** — any Claude Code + OpenAI-compatible stack should pin versions until fix lands.
- **Unsloth MoE LoRA precision fixes** — re-train and re-benchmark any MoE adapter trained pre-#28870/#28874.
- **llama.cpp hybrid/recurrent regressions (#24055, #34920)** — Mamba-class adoption is gated on these being fixed.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-12-31

## Today's Highlights

No new releases landed in the last 24 hours, but the project is deep in design-phase work on several fronts. The most active threads are KV offloading (admission policy, layout support, HiSparse interaction), live engine reconfiguration (hot reload / warm restart), and CUDA graph lifecycle in the new Model Runner V2. On the bug side, a cluster of DCP + speculative decoding correctness issues on H200/MI300X and a Hopper CUDA-graph capture failure for GLM-5.3-Flash are the items most likely to affect production deployments.

## Releases & Breaking Changes

None in the last 24h. Note two long-running RFCs that will eventually change configuration surfaces:

- **[RFC]: Limit the use of envvars in vLLM** ([#25700](https://github.com/vllm-project/vllm/issues/25700)) — 50 comments, 7 👍. Proposes migrating attention backend, all2all kernel backend, and KV cache layout envvars into first-class configs. Expect deprecation warnings before removal.
- **[RFC]: Live engine reconfiguration: hot reload and planned warm restart** ([#73184](https://github.com/vllm-project/vllm/issues/73184)) — targets eliminating full engine restarts (process startup, weight load, KV profiling, torch.compile, CUDA graph capture) for config changes.

## New Model & Hardware Support

- **Mistral5 NemoChonk on ROCm gfx950** — [PR #75400](https://github.com/vllm-project/vllm/pull/75400) adds a separate ROCm path for Flash/Nano, validated on MI355X with three-token MTP. Complements the NVIDIA path merged in #75326.
- **GLM-5.4 vision encoder temporal slicing** — [PR #79178](https://github.com/vllm-project/vllm/pull/79178) runs the encoder in slices of temporal groups to bound peak activation (16.1 GiB/rank on 8×MI355X with full-input forward).
- **`mm_device_do_normalize` rollout** — [#72871](https://github.com/vllm-project/vllm/issues/72871) tracks ~40 architectures that now fuse image rescale/normalize into the vision tower kernel (uint8 pixels sent from the processor instead of CPU-normalized floats). On by default where supported.
- **NVFP4 MoE on gfx950/gfx942** — [PR #47553](https://github.com/vllm-project/vllm/pull/47553) (closed/stale) integrated a flydsl NVFP4 MoE kernel as `--moe-backend flydsl`; worth tracking if you run NVFP4 MoE on MI300/325/350/355.

## Performance & Optimization

- **KV offload CPU tier backends** — Two opt-in backends for the shared CPU region used by `CPUOffloadingSpec`/`TieringOffloadingSpec`: **THP** ([#74138](https://github.com/vllm-project/vllm/pull/74138), 2 MiB huge pages via `madvise(MADV_HUGEPAGE)`) and **hugetlbfs** ([#75105](https://github.com/vllm-project/vllm/pull/75105)). Both target reduced TLB overhead for large offload tiers.
- **Zero-overhead OffloadingConnector** — [#77160](https://github.com/vllm-project/vllm/issues/77160) tracks making an idle connector have no measurable impact on TTFT/throughput when there are no cache hits.
- **Sparse MLA top-k buffer sizing** — [PR #79160](https://github.com/vllm-project/vllm/pull/79160) bounds physical top-k buffers by decode rows in the fallback index-group builder, cutting per-layer memory when the builder isn't overridden.
- **Bounded CPU thread budget for multimodal preprocessing** — [PR #76160](https://github.com/vllm-project/vllm/pull/76160) addresses single-image latency when `OMP_NUM_THREADS` is unset (PyTorch defaults to one intra-op thread).
- **Qwen PLE disk_offload I/O** — [PR #66464](https://github.com/vllm-project/vllm/pull/66464) replaces per-row buffered `preadv` with a batched `O_DIRECT` reader (io_uring, pread fallback); [PR #66941](https://github.com/vllm-project/vllm/pull/66941) prefetches the next prefill chunk's PLE rows during the current step.
- **ROCm regression to watch** — [#70172](https://github.com/vllm-project/vllm/issues/70172): `--kv-cache-dtype-skip-layers` makes fp8 KV decode ~14× slower on MI300X because custom paged attention is disabled by stride-padded blocks.

## Stability & Regressions

Ranked by likely production impact:

1. **GLM-5.3-Flash TP8+MTP fails to start on H20 (SM90)** — [#78016](https://github.com/vllm-project/vllm/issues/78016). `CUDA_ERROR_INVALID_CLUSTER_SIZE` during CUDA graph capture on the new Hopper specialized-decode path in v0.36.0. Blocks startup entirely; no fix PR referenced yet.
2. **Qwen3.6-35B-A3B DCP=2 + MTP: NaN logits, structured output 500s** — [#72719](https://github.com/vllm-project/vllm/issues/72719). Grammar rejects token 0; 21 comments, active. Affects anyone combining decode context parallel with speculative decoding and guided decoding.
3. **DCP 2 + ngram spec decode + TRITON_MLA produces repeated draft tokens** — [#73922](https://github.com/vllm-project/vllm/issues/73922). Occurs even with `--enforce-eager`; with CUDA graphs it fails at start (`max_query_len <= reorder_batch_threshold`). Same reporter as #72719 — likely related root cause in DCP + speculation.
4. **Default prefix-cache retention fills KV cache on hybrid Mamba models** — [#74863](https://github.com/vllm-project/vllm/issues/74863). Causes preemptions since #67053; affects hybrid (Mamba/attention) deployments using default retention.
5. **Qwen4-35B-A3B FP8: MTP changes greedy output** — [#74051](https://github.com/vllm-project/vllm/issues/74051). Speculation flips a literal-output case (model refuses vs. reproduces a synthetic token). Correctness-sensitive for agent/qualification workloads.
6. **Sharded weight loader silently truncates oversized tensors** — [#74846](https://github.com/vllm-project/vllm/issues/74846). No warning, unlike the undersized case; silent corruption risk during load.
7. **AsyncLLM streaming session mutates caller's prompt list in place** — [#54215](https://github.com/vllm-project/vllm/issues/54215). Long-standing (since Aug); later chunk tokens appended to the caller's list.
8. **Pooling throughput regression ~18% from torch 2.11** — [#52630](https://github.com/vllm-project/vllm/issues/52630). H100 PCIe, vLLM v0.20.0+. Relevant if you use embedding/pooling endpoints.
9. **Mistral `[THINK]` token budget never triggers** — [#64309](https://github.com/vllm-project/vllm/issues/64309). `thinking_token_budget` inert for `tokenizer_mode=mistral`.
10. **KV offload crash recovery** — [PR #73343](https://github.com/vllm-project/vllm/pull/73343) reclaims `/dev/shm` regions orphaned by a crash during startup; [PR #77336](https://github.com/vllm-project/vllm/pull/77336) finishes pending drains when the manager goes idle (stale CPU hits with `cpu.invalidate`).
11. **EC filesystem tier eviction accounting** — [PR #79110](https://github.com/vllm-project/vllm/pull/79110) fixes capacity checks that omitted temporary cleanup bytes.
12. **Attention `num_output_heads` over-applied** — [PR #79199](https://github.com/vllm-project/vllm/pull/79199) restricts it to replicated-Q cases (regression from #71466 affecting `-tp.q_proj`).

## What This Means for Application Developers

- **Speculative decoding + DCP is not yet safe for structured/agentic workloads.** If you run MTP or ngram speculation with decode context parallel on H200, pin to a known-good version and validate guided-decoding and greedy determinism before upgrading. Two independent correctness reports (#72719, #73922) plus an MTP output-flip report (#74051) all landed in the same window.
- **KV offloading is maturing into a real tiering system.** Admission policy for agentic/multi-turn traces ([#76227](https://github.com/vllm-project/vllm/issues/76227)), TP-agnostic canonical layouts ([#61886](https://github.com/vllm-project/vllm/issues/61886)), HiSparse interaction ([#73859](https://github.com/vllm-project/vllm/issues/73859)), and new CPU memory backends (THP, hugetlbfs) are all in flight. If you're designing long-context agent memory, plan for a CPU tier with configurable backing rather than treating offload as a single flag.
- **Multimodal preprocessing is moving to the GPU by default.** `mm_device_do_normalize` is on for ~40 architectures; if you have custom processors or rely on CPU-side pixel normalization semantics, verify parity.
- **Hot reload is coming.** The live-reconfiguration RFC (#73184) would let you change engine config without the multi-minute restart cost — worth tracking if your deployment cadence is constrained by torch.compile and CUDA graph capture today.
- **Watch the envvar-to-config migration (#25700).** Many operational knobs (attention backend, all2all backend, KV layout) will move to configs; scripts and launch wrappers that set envvars should be prepared to migrate.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-12-31

## 1. Today's Highlights

No releases landed in the last 24 hours, but activity is heavy across NPU, AMD, and NVIDIA backends: multiple DeepSeek-V4.1 / IQuest-Q1 / Kimi-K3.1 optimization and hardware-support PRs are in flight. On the correctness side, several serious PP-and-collectives bugs were filed against `main` (commit `0bcaed9`), including an unhandled mid-loop abort in `WeightExporter.send_weights_to_remote_instance()` that can hang NCCL collectives — worth watching for anyone running distributed weight updates. CI flakiness remains the loudest signal, with the flaky-tracker issue alone at 601 comments.

## 2. Releases & Breaking Changes

No new releases in the last 24h.

One documentation/breaking-change item is worth flagging: `--enable-dp-attention` was removed in SGLang 1.0 (now rejected with a migration hint pointing to `--attn-dp-size`), but the docs still instruct users to pass it.
- https://github.com/sgl-project/sglang/issues/63235

A related doc-sync PR fixes 13 rows in `server_arguments.mdx` where the accepted-values column had drifted from the CLI.
- https://github.com/sgl-project/sglang/pull/63380

## 3. New Model & Hardware Support

- **[NPU] IQuest-Q1 on Ascend** — Adds Ascend NPU support for IQuest-Q1, extending hardware compatibility and validating inference accuracy on the platform.
  https://github.com/sgl-project/sglang/pull/56941
- **[NPU] AscendOps ↔ DeepGEMM MegaMoE** — Connects AscendOps to DeepGEMM MegaMoE so routed experts and the shared FFN run in one collective call; CANN remains the default, provider is switchable independently of the router.
  https://github.com/sgl-project/sglang/pull/63114 · adapter: https://github.com/sgl-project/sglang/pull/63113
- **[XPU] GGUF on Intel GPU** — Tracking issue for GGUF quantization support on XPU (currently CUDA/MUSA/NPU only); targets Qwen3.6/3.8/3.5-family and Gemma4 GGUF checkpoints.
  https://github.com/sgl-project/sglang/issues/52458
- **[Apple Silicon] MLX region RFC** — Ongoing redesign of Apple Silicon serving: Torch-owned SRT path with an exported whole-model MLX region.
  https://github.com/sgl-project/sglang/issues/32321
- **[NCCL] 2.30 integration** — Roadmap issue closed as inactive, but relevant capabilities (NCCL EP, cross-group M-to-N transfer/reshard, zero-SM one-sided comms, communicator checkpointing) remain unimplemented.
  https://github.com/sgl-project/sglang/issues/32774

## 4. Performance & Optimization

- **[NVIDIA] DeepSeek-V4.1 fused SM90 prefill index kernels** — Fuses the FP8 logits GEMM, score tiles, and top-k into in-kernel top-k on SM90, eliminating separate sgl-kernel steps for the ratio-2 full top-k path.
  https://github.com/sgl-project/sglang/pull/63044
- **[NVIDIA] 1M DSA indexer chunking + breakable prefill CG** — Part of an 8-PR stack toward long-context DSA serving, with MRoPE/MTP fixes.
  https://github.com/sgl-project/sglang/pull/61883
- **[AMD] gfx950 DCP8 decode** — Merges `q_b_proj` and `indexer.wq_b` into a single BF16 GEMM and replaces `torch.bmm` with `mla_v_absorb` for replicated `w_vc` on Kimi-K3.1 DSA layers.
  https://github.com/sgl-project/sglang/pull/60241
- **[NPU] KDA prefill D2H sync removal** — Eliminates two per-layer host-blocking stream syncs in Ascend KDA prefill (`valid_state_mask.nonzero()` and `cu_seqlens` copies).
  https://github.com/sgl-project/sglang/pull/58465
- **[NPU] DeepSelect for greedy spec logprobs** — Replaces `torch.topk` (`aclnnTopkV2`) for uniform Top-5 logprobs during speculative verification; measured 76.7 µs @ 32 rows and 237.0 µs @ 128 rows on vocab 129,280 — clear headroom on 950DT.
  https://github.com/sgl-project/sglang/pull/61076
- **[Blackwell] Qwen4-35B-A3B perf tracking** — Open PRs benchmarked on B200/GB200/B300/GB300; p90 normalized interactivity and tokens/GPU-s reported, baselines differ so gains are not additive.
  https://github.com/sgl-project/sglang/issues/57311
- **PP cost model** — Work-in-progress block-cost calibration and module-based estimator for balanced pipeline parallelism.
  https://github.com/sgl-project/sglang/issues/62550

## 5. Stability & Regressions

Ranked by severity (all verified against `main` @ `0bcaed9` unless noted):

1. **[Critical] `WeightExporter.send_weights_to_remote_instance()` aborts mid-loop without signaling `load_model_from_remote_instance_by_nccl()`** — Causes collective mismatch / NCCL hang. Prior PR #60235 validates parameter-name digests pre-transfer but does not handle mid-loop exceptions.
   https://github.com/sgl-project/sglang/issues/63167
2. **[Critical] `agree_on_copy_engine()` Gloo collective mismatch / deadlock** — Triggered when `resolve_physical_device_index()` raises on one PP rank; the bare `except` re-raises on one rank only while peers proceed to the collective.
   https://github.com/sgl-project/sglang/issues/63166
3. **[Critical] Paused PP + Attention-DP scheduler deadlock in `_pp_finish_shutdown()`** — `_pp_may_launch()` short-circuits on `pause_state.may_launch()` before reaching `shutdown_vote_pending()`, so the `dist.barrier` never completes.
   https://github.com/sgl-project/sglang/issues/63165
4. **[High] GLM-5.4 NVFP4 PP on GB300: decode output garbles past ~4K context** — Reproducible with decode CUDA graphs; correct with `--disable-decode-cuda-graph`. Prefill is unaffected. Marked CLOSED on 12-30, worth verifying the fix.
   https://github.com/sgl-project/sglang/issues/61988
5. **[Medium] Server exits with code 0 after scheduler crash when running as PID 1** — Silent clean-exit masks container failures in orchestrators.
   https://github.com/sgl-project/sglang/issues/59843
6. **[Medium] `--tool-call-parser auto` finds no parser** on Qwen2.5-0.5B, Qwen3 2507, and Ling-mini-2.0, so tool calls come back as plain text — relevant to agentic stacks relying on auto-detection.
   https://github.com/sgl-project/sglang/issues/48172
7. **[Medium] InternLM streaming emits a phantom nameless `{}` tool call** after dropping an undefined tool.
   https://github.com/sgl-project/sglang/issues/63106
8. **[Low] Multi-turn `server_traffic` sends `stream_options` when the request overrides `stream: false`**
   https://github.com/sgl-project/sglang/issues/63096
9. **[Low] `dequantize_block_iq4_nl` lacks an element-count guard** for valid IQ4_NL tensors with `k % 256 != 0`
   https://github.com/sgl-project/sglang/issues/60366
10. **[Low] Gemma 4 video preprocessing fails for Torch tensor frames** — `_video_decoder_to_tensor()` unconditionally calls `torch.from_numpy()`.
    https://github.com/sgl-project/sglang/issues/53172

CI health note: the flaky-test tracker (#42752) sits at 601 comments and #17050 auto-reports 1 broken, 19 flaky, 913 recently fixed as of 2026-12-31 01:08 UTC.
- https://github.com/sgl-project/sglang/issues/42752 · https://github.com/sgl-project/sglang/issues/17050

## 6. What This Means for Application Developers

- **Avoid `--enable-dp-attention`** — it was removed in 1.0. If you see the helpful rejection message, switch to `--attn-dp-size`. Doc drift is being cleaned up (PR #63380), but CI on your own pipelines should be updated now.
- **Be cautious with distributed weight updates / elastic-EP** — the three PP/collective issues (#63165, #63166, #63167) can manifest as multi-hour hangs rather than clean failures. If you run PP with attention-DP or remote-instance weight loading, pin to a known-good commit until fixes land.
- **Tool-calling detection regressions** — if you rely on `--tool-call-parser auto` for Qwen or Ling models (#48172) or stream tool calls from InternLM (#63106), explicitly specify the parser or downgrade to a known-good version. This is the highest-impact issue for agent frameworks.
- **Long-context and agentic workloads are improving fast** — the 1M DSA indexer chunking stack (#61883) and the Agentic Cache Scheduling roadmap (#43098, covering supernode-wide KV sharing across L1/L2) are the two biggest upcoming wins for agent traffic patterns with heavy prefix reuse.
- **Hardware breadth is expanding** — NPU (IQuest-Q1, DeepGEMM MegaMoE), AMD gfx950 (Kimi-K3.1 DSA), and Blackwell (Qwen4-35B-A3B perf tracking) all saw movement today, meaning fewer excuses to lock workloads to a single accelerator vendor.
- **LoRA on `/v1/responses` is broken for adapter routing** — requests echo the adapter name but generate with `lora_path=None` (PR #63237 in review). If you serve multiple LoRAs behind the Responses API, track this PR.
- **Production supervision** — the PID-1 exit-code-0 bug (#59843) means your orchestrator will not see scheduler crashes. Add a liveness probe on the HTTP endpoint rather than relying on process exit status.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-12-31

## 1. Today's Highlights

A very active release day: **Granite Docling V2 multimodal support** landed in core `mtmd` (part 1), a notable **Anthropic `/v1/messages` streaming lifecycle fix** shipped in the server, and **native DFly2 speculative drafting for HY4 Flash** was merged into the speculative framework. On the backend side, CUDA saw an important **misaligned MUL_MAT view fix** and a new **fusion debug API** for testing, while the Vulkan and CPU issue trackers continue to surface correctness problems on hybrid/recurrent models.

---

## 2. Releases & Breaking Changes

No breaking changes or API/config migrations are present in this window. All items are incremental builds (`b13833`–`b13844`).

- **b13844** — `mtmd`: core support for Granite Docling V2 (part 1) ([#33607](https://github.com/ggml-org/llama.cpp/pull/33607))
- **b13843** — `server`: fix Anthropic `/v1/messages` streaming content block lifecycle, incl. gpt-oss text-before-thinking and held-back final flushes ([#35853](https://github.com/ggml-org/llama.cpp/pull/35853))
- **b13842** — `server`: wake the yield worker only when a task is queued (speculative decode no longer over-wakes) ([#36248](https://github.com/ggml-org/llama.cpp/pull/36248))
- **b13841** — `speculative`: native DFly2 drafting for HY4 Flash ([#35929](https://github.com/ggml-org/llama.cpp/pull/35929))
- **b13840** — `jinja`: handle negative width in `indent` filter ([#36333](https://github.com/ggml-org/llama.cpp/pull/36333))
- **b13839** — `tests`: use MUL_MAT error limit in `test_mul_mat_vec_strided` (fixes CUDA F16 false failures) ([#36324](https://github.com/ggml-org/llama.cpp/pull/36324))
- **b13838** — `server`: do not share prompt between questions on non-causal decision models ([#35597](https://github.com/ggml-org/llama.cpp/pull/35597))
- **b13837** — `CUDA`: avoid reading misaligned MUL_MAT views in pairs (fixes `misaligned address` aborts) ([#36267](https://github.com/ggml-org/llama.cpp/pull/36267))
- **b13836** — `CUDA`: add fusion debug API for `test-fusion` ([#36126](https://github.com/ggml-org/llama.cpp/pull/36126))
- **b13833** — `SYCL`: merge fp32 & fp16 code path into one built package ([#35351](https://github.com/ggml-org/llama.cpp/pull/35351))

---

## 3. New Model & Hardware Support

- **Granite Docling V2 (2B)** — core runtime + `mtmd` vision graph, image preprocessing/tiling, visual token ordering, and 500M coarse/fine support ([#33607](https://github.com/ggml-org/llama.cpp/pull/33607), merged as b13844).
- **HY4 Flash** — native DFly2 speculative drafting added; uses the target's normalized state and sparse MLA rows ([#35929](https://github.com/ggml-org/llama.cpp/pull/35929)).
- **Boris-2 / Haidass-2.0** — native `boris2` architecture support for HF conversion + inference graph (open PR, [#36329](https://github.com/ggml-org/llama.cpp/pull/36329)).
- **ERNIE 5.5** — base model architecture + converter path, supersedes #31925 (open PR, [#33875](https://github.com/ggml-org/llama.cpp/pull/33875)).
- **Volta (`sm_70`) Flash Attention with `kv_rows`** — enabling CUDA kv_rows FA on Volta while keeping `KV_indirection` disabled on regular runs (open PR, [#33803](https://github.com/ggml-org/llama.cpp/pull/33803)).
- **Intel Xe2 / Adreno / Arm SVE** — several backend kernels in flight: Vulkan Xe2 matvec optimization ([#35859](https://github.com/ggml-org/llama.cpp/pull/35859)), OpenCL Adreno q4_0 GEMM fix and `cl_khr_3d_image_writes` fix ([#36357](https://github.com/ggml-org/llama.cpp/pull/36357), [#36356](https://github.com/ggml-org/llama.cpp/pull/36356)), and tinyBLAS dispatch on Arm SVE ([#33613](https://github.com/ggml-org/llama.cpp/pull/33613)).
- **XDNA backend** — the long-running feature request continues to attract traction (44 comments, 43 👍) ([#21725](https://github.com/ggml-org/llama.cpp/issues/21725)).

---

## 4. Performance & Optimization

- **Speculative decode yield overhead** — yield worker now woken only when a task is queued; a spec round previously yielded three times, each waking the worker and re-blocking (b13842, [#36248](https://github.com/ggml-org/llama.cpp/pull/36248)).
- **IQ2/IQ3 matrix-vector** — CUDA PR replaces software-emulated `__vcmpne4`/`__vsub4` with multiply+xor+add; cited baseline: Qwen3 8B 12-layer on RTX 3060 at **171 t/s IQ3_S vs 222 t/s Q3_K_S** (open PR, [#36354](https://github.com/ggml-org/llama.cpp/pull/36354)).
- **CUDA MUL_MAT + ADD fusion** — propagation of F32 accumulation precision into MMVF for Limite's F16 FFN down-projections (open PR, [#34889](https://github.com/ggml-org/llama.cpp/pull/34889)).
- **Vulkan Xe2 matvec** — reduces shader spills on Linux; gains at `n=1`, larger at `1<n<=8` (open PR, [#35859](https://github.com/ggml-org/llama.cpp/pull/35859)).
- **HIP long-context decode** — conditional 128-byte padding after selected F16 KV rows on RDNA 3.5 targeting long-context decode (draft PR, [#35769](https://github.com/ggml-org/llama.cpp/pull/35769)).
- **KV cache quantization research** — new `MKV2`/`MKV4` Lloyd-Max KV types (2.25/4.25 bpw) proposed for CPU ([#34119](https://github.com/ggml-org/llama.cpp/pull/34119)); sparse KV + hybrid state paging via "MongrelKV" proposed for the server ([#36268](https://github.com/ggml-org/llama.cpp/pull/36268)).

---

## 5. Stability & Regressions

Ranked by severity:

1. **Vulkan all-NaN logits on Radeon 680M** — random NaNs, disappears when integer dot product is disabled; observed since b10343 ([#31509](https://github.com/ggml-org/llama.cpp/issues/31509)). No fix PR yet.
2. **Context checkpoints always invalidated on hybrid/recurrent models** — breaks long-session caching for recurrent architectures ([#24055](https://github.com/ggml-org/llama.cpp/issues/24055)). No fix PR yet.
3. **Qwen4-35B-A3B output collapses under multi-slot concurrency** — endless `"////"` with `-np 4 -kvu` and prompts >512 tokens on `8d406b0`; `dd3417b` is fine ([#34920](https://github.com/ggml-org/llama.cpp/issues/34920)). Regression, bisected to a known-good commit.
4. **Qwen4-35B-A3B greedy output depends on prompt batching** — `/v1/chat/completions` differs from `/completion` due to `-ub`/checkpoint split ([#33751](https://github.com/ggml-org/llama.cpp/issues/33751)). Open, active discussion.
5. **Vulkan `GGML_ASSERT(src0->ne[3] == p.channels)` on Qwen4-35B-A3B** ([#36250](https://github.com/ggml-org/llama.cpp/issues/36250)). Open.
6. **Vulkan coopmat2 large-tile f32 accumulation causes device lost on RTX 5090** ([#35145](https://github.com/ggml-org/llama.cpp/issues/35145)).
7. **V100 (sm_70) prefill regression for hybrid (GDN) models** — Volta FATTN config halves `nbatch_V2` vs 0.4.1, slowdown grows with context ([#32810](https://github.com/ggml-org/llama.cpp/issues/32810)).
8. **RDNA1 (gfx1010) ~45% prompt-processing regression** between b10455 and b11429 for a GDN-hybrid model ([#30039](https://github.com/ggml-org/llama.cpp/issues/30039)).
9. **Hexagon NPU issues** — Qwen2-VL 7B broken on v81/v73 ([#36211](https://github.com/ggml-org/llama.cpp/issues/36211)); HVX matmul weight prefetch regression ([#35500](https://github.com/ggml-org/llama.cpp/issues/35500)); `dspqueue_peek` AEE_ENOMORE host hang ([#30309](https://github.com/ggml-org/llama.cpp/issues/30309)).
10. **Server: `/v1/messages` silently drops document blocks** — models hallucinate PDF contents ([#36284](https://github.com/ggml-org/llama.cpp/issues/36284)). Privacy-relevant adjacent issue: `timings.cache_n` leaks prompt-match length across clients on shared slots ([#32336](https://github.com/ggml-org/llama.cpp/issues/32336)).
11. **Jinja `replace(old, new, 0)` performs unbounded replacement** instead of no-op ([#33300](https://github.com/ggml-org/llama.cpp/issues/33300)).
12. **CUDA pool2d OOB** when padding > kernel on both axes ([#35313](https://github.com/ggml-org/llama.cpp/issues/35313)); **CUDA 11.4 / Jetson build failures** ([#32847](https://github.com/ggml-org/llama.cpp/issues/32847)).
13. **POWER9 VSX `ggml_vec_dot_iq1_s_q8_K` is wrong** — presents as every GPU backend failing `iq1_s` MUL_MAT ([#36207](https://github.com/ggml-org/llama.cpp/issues/36207)).

*Fixes landed today:* CUDA misaligned MUL_MAT views ([#36267](https://github.com/ggml-org/llama.cpp/pull/36267)), Anthropic streaming lifecycle ([#35853](https://github.com/ggml-org/llama.cpp/pull/35853)), server yield-worker over-wake ([#36248](https://github.com/ggml-org/llama.cpp/pull/36248)).

---

## 6. What This Means for Application Developers

- **Anthropic API compatibility improves.** If you proxy Claude-compatible clients through `llama-server`, the `/v1/messages` streaming fix matters — content block ordering and held-back final flushes were previously malformed for reasoning models like gpt-oss. Audited today, still watch for [#36284](https://github.com/ggml-org/llama.cpp/issues/36284) dropping document blocks silently.
- **Speculative decode is broadening.** Native DFly2 drafting for HY4 Flash and the yield-worker fix mean spec decoding is cheaper per round and now covers more model families. If you ship latency-sensitive decode, re-benchmark with a current build.
- **Multimodal document pipelines gain a new option.** Granite Docling V2 support is landing in parts; part 1 covers runtime/vision graph. Hold off on production use until part 2 completes, but start validation now.
- **Hybrid/recurrent models still have sharp edges.** Two open regressions ([#24055](https://github.com/ggml-org/llama.cpp/issues/24055), [#34920](https://github.com/ggml-org/llama.cpp/issues/34920)) hit checkpoint invalidation and multi-slot concurrency — if you run GDN/hybrid models behind a multi-slot server, pin a known-good build (e.g. `dd3417b`) and test your slot count specifically.
- **Backend correctness is improving but uneven.** CUDA misaligned-view and F16 error-limit fixes landed; Vulkan NaN and coopmat2 device-loss issues remain open. For QA, prefer CUDA or CPU on bleeding-edge builds, and treat Vulkan on RDNA1/RDNA2 as “test before deploy.”
- **Cheap-to-serve MoE on CPU is being explored.** The PQ1/PQ2/PTQ1 quant proposals ([#36355](https://github.com/ggml-org/llama.cpp/pull/36355)) and MKV KV types ([#34119](https://github.com/ggml-org/llama.cpp/pull/34119)) target RAM-constrained CPU inference — relevant if you plan to edge-deploy small MoE models.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-12-31

## 1. Today's Highlights

Ollama's 0.40.x line is showing strain: a CUDA OOM regression (0.40.26) and a GPU-to-CPU layer-spill regression on large-context models landed alongside three new PRs from maintainer jmorganca targeting context auto-sizing, Windows update UX, and agent file-approval correctness. Meanwhile, long-standing import limitations (multi-file GGUF, quantization validation) and tool-call edge cases continue to dominate issue traffic, with the highest-signal fix activity concentrated in the OpenAI-compatible server layer.

## 2. Releases & Breaking Changes

No new releases in the last 24h.

In-flight work worth tracking:
- **[PR #20883](https://github.com/ollama/ollama/pull/20883) — "server: use the largest context that fits in memory by default"** (open). Replaces the old 4k/32k/256k VRAM-tier heuristic with llama.cpp `--fit`, setting a 4k minimum (16k with tools). This is a **behavior change**: context length and residency will become non-deterministic across machines. Applications that hard-coded assumptions about default `num_ctx` should pin it explicitly.
- **[PR #21124](https://github.com/ollama/ollama/pull/21124)** and related **[Issue #21122](https://github.com/ollama/ollama/issues/21122)**: incomplete tool calls at `max_tokens`/`num_predict` currently return HTTP 500 instead of `finish_reason: "length"`. Fix is in flight; clients relying on tool-call streaming should handle both shapes during transition.

## 3. New Model & Hardware Support

- **[PR #21127](https://github.com/ollama/ollama/pull/21127) (closed)** — DeepSeek V4.1 parser now advances past malformed tool-call blocks instead of re-parsing and re-erroring indefinitely. Relevant for anyone serving DeepSeek V4.1 with tools.
- **[PR #16952](https://github.com/ollama/ollama/pull/16952) (closed)** — Gemma4 vision fix on Jetson Orin AGX: `PostLoad()` was never invoked, so `InitClamp()` never ran and the vision encoder's ClippableLinear layer was uninitialized. Also addresses projector offload.
- **[PR #12427](https://github.com/ollama/ollama/pull/12427) (closed)** — ROCm 7 support fixes, particularly for the gfx1103 platform (previously required a self-built ROCm 7 via TheRock).
- **[Issue #20776](https://github.com/ollama/ollama/issues/20776)** — Kestrel `.kz` checkpoint import (restores to existing GGUF); upstream feedback requested on whether to support at import time or via standalone converter.
- **[Issue #5245](https://github.com/ollama/ollama/issues/5245)** — multi-file GGUF import (sharded models) still open, 174 👍, 116 comments. The most-upvoted capability gap.

## 4. Performance & Optimization

- **[PR #15090](https://github.com/ollama/ollama/pull/15090) (closed)** — TurboQuant KV cache (`OLLAMA_KV_CACHE_TYPE=tq3` / `tq4`): randomized Hadamard rotation applied to key vectors before quantized storage, based on arXiv 2504.19874. Follow-up wiring in **[PR #15125](https://github.com/ollama/ollama/pull/15125) (closed)**. Not yet in a release.
- **[PR #14804](https://github.com/ollama/ollama/pull/14804) (closed)** — bypasses CPU host fallback for tied embeddings on unified memory (Gemma3). Legacy VRAM-saving routing was forcing `token_embd.weight` to CPU unnecessarily on Apple Silicon.
- **[Issue #21108](https://github.com/ollama/ollama/issues/21108)** — **regression, not an optimization**: 0.40.26 spills 46/53 layers to CPU for a large-context model with a DFlash draft at `num_ctx=1006592`, despite 0.40.25 keeping it fully on GPU. ~5x slower; no diagnostic output. Vision projector still on GPU, which suggests a scheduling decision change.
- **[Issue #19182](https://github.com/ollama/ollama/issues/19182)** — with `OLLAMA_MAX_LOADED_MODELS=1`, a pending eviction is cancelled when the resident model's in-flight request carries `keep_alive`; the queued request stalls for the full keep-alive window. Scheduling bug with real latency impact.

## 5. Stability & Regressions

Ranked by severity:

1. **[Issue #21117](https://github.com/ollama/ollama/issues/21117) — CUDA OOM regression in 0.40.26.** GLM 5.3 Flash on dual RTX 6000 Pro OOMs; 0.40.25 worked. Hard blocker for affected users. **No fix PR referenced yet.**
2. **[Issue #21108](https://github.com/ollama/ollama/issues/21108) — GPU-to-CPU layer spill regression on large-context + DFlash draft models.** Silent 5x slowdown, no warning. **No fix PR yet.**
3. **[Issue #19158](https://github.com/ollama/ollama/issues/19158) — Intel Arc 130V (Lunar Lake) Vulkan `device lost`** with Gemma4:12b and any GPU offload since 0.40.x; worked on 0.34.4. Vulkan backend regression attributable to the llama-server runner migration.
4. **[Issue #21122](https://github.com/ollama/ollama/issues/21122) — truncated tool calls return HTTP 500** instead of a proper `finish_reason`; OpenAI-compat endpoint violation. **Fix PR: [#21124](https://github.com/ollama/ollama/pull/21124).**
5. **[Issue #20469](https://github.com/ollama/ollama/issues/20469) — model stuck at "Loading…"** (no version context). Low reproducibility but no workaround reported.
6. **[Issue #20671](https://github.com/ollama/ollama/issues/20671) — unquoted Windows autostart path (CWE-428).** Breaks login launch for user profiles containing spaces. Security-adjacent but low severity.
7. **[Issue #20378](https://github.com/ollama/ollama/issues/20378) (closed)** — macOS app hangs at launch when an SMB login item is mounted; main thread blocked on `NetFSMountURLSync`. Server process unaffected.

Also notable: **[Issue #17735](https://github.com/ollama/ollama/issues/17735)** — `/save` fails for nemotron-3.5-lightning (`nemotron_h_moe`) with "pull model manifest: file does not exist" despite valid local manifest. **Fix PR: [#21139](https://github.com/ollama/ollama/pull/21139)** (jmorganca) — saves from the running model on parent-lookup 404.

## 6. What This Means for Application Developers

- **Pin your `num_ctx` if you care about reproducibility.** PR #20883 will make default context a function of free memory. Fine for single-tenant dev boxes; a deployment hazard for CI, benchmark comparisons, or cost modeling.
- **Handle truncated tool calls gracefully today.** If you stream tool calls and clients see HTTP 500 from Ollama, it's likely a mid-call truncation, not a malformed request. Until #21124 ships, either raise `max_tokens` or retry with the same messages.
- **0.40.26 has two independent GPU regressions** (CUDA OOM on multi-GPU, large-context CPU spill). If you're on 0.40.25 and stable, consider holding the upgrade until #21117 and #21108 have fixes. If you're on 0.40.26 and seeing unexplained slowdowns, check the runner logs for layer placement — the regression is silent.
- **Vulkan on Lunar Lake iGPUs is effectively broken** since the 0.40.x runner switch. If you ship to Intel iGPU users, either pin 0.34.4 or plan around CPU-only inference.
- **Multi-file GGUF import remains unsupported.** For sharded large models, concatenate/merge before `ollama create` or use a converter. This is the top-voted open feature request.
- **Agent file-approval semantics are being tightened** in [PR #21141](https://github.com/ollama/ollama/pull/21141): relative vs. absolute paths will honor the same approval, symlinked working directories will preview the real target, and file-missing errors will show `path: reason`. If you've built custom approval UX on top of Ollama's agent tools, expect the path-resolution contract to firm up.
- **RTL rendering support is landing** in [PR #21102](https://github.com/ollama/ollama/pull/21102) (chat messages, markdown, lists, tables). Relevant if you fork the desktop UI for non-Latin deployments.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-12-31

## 1. Today's Highlights

Release cadence continues with `v1.117.0-rc.1`, and the day's issue traffic is dominated by **cross-replica state bugs** (Redis-shared `max_parallel_requests`), **budget/spend accounting errors**, and a **P0 regression in the Messages→Chat bridge that breaks Claude Code prompt caching** on the LTS `1.108.x` line. On the PR side, `mateo-berri` has landed a cluster of router-resilience fixes (per-caller credential isolation, OpenRouter 404 handling, Anthropic toolset replay) that directly target the instability reported in issues.

---

## 2. Releases & Breaking Changes

- **v1.117.0-rc.1** released (signed; cosign verification via `ghcr.io/berriai/litellm`). No changelog body was provided in the data — treat as a release candidate, not production-ready.
- No confirmed API/config deprecations in the captured data. However, note the **heads-up in [#62072](https://github.com/BerriAI/litellm/issues/62072)**: OpenAI shuts down `gpt-4o-transcribe` on **2027-02-26**; LiteLLM's `transformation.py` still references it, and callers should migrate to `gpt-transcribe` before that date.

---

## 3. New Model & Hardware Support

- **[PR #62111](https://github.com/BerriAI/litellm/pull/62111)** — Adds **RunAIAPI** provider plus pricing catalog (fixes #61958).
- **[PR #61712](https://github.com/BerriAI/litellm/pull/61712)** — Cost-map additions for **OCI grok-4.3 / 4.6 / 4.7**; dates eight retired OCI grok models (2026-08-15) and drops unserved rows.
- **[PR #62491](https://github.com/BerriAI/litellm/pull/62491)** — Adds **Databricks `system.ai`** model-service rows (61 models) and updates seven Databricks prices.
- **[PR #62565](https://github.com/BerriAI/litellm/pull/62565)** — Adds **fal_ai Qwen Image 3.5** (text-to-image and edit) plus **Speridlabs Mundus Pro** pricing.
- **[PR #61596](https://github.com/BerriAI/litellm/pull/61596)** — Gemini Live `/v1/realtime`: context-window compression, `goAway` and `toolCallCancellation` forwarding; unlocks sessions beyond 15 min (audio) / 2 min (audio+video).
- **[PR #49367](https://github.com/BerriAI/litellm/pull/49367)** — Bedrock Converse now drops `temperature`/`top_p` for **Grok 4.6/4.7 and Kimi K3/K3.1**, which Bedrock rejects even with `drop_params`.

---

## 4. Performance & Optimization

- **[Issue #62360](https://github.com/BerriAI/litellm/issues/62360)** (p1, open) — **Ten-GB-class memory blowup** on the Usage page: four endpoints load *every* distinct tag in `LiteLLM_DailyTagSpend` into memory with no limit. Measured on v1.115.1 with 1M distinct tags over 30 days; a single admin page open can OOM a pod. No fix PR referenced yet — this is the highest-impact perf issue today.
- **[PR #62723](https://github.com/BerriAI/litellm/pull/62723)** — OpenAI Agents API pass-through now bills subagent tokens **once** (root turn already includes them). Reduces token-accounting overhead and prevents double-billing, but also avoids redundant ledger writes.
- **[PR #62203](https://github.com/BerriAI/litellm/pull/62203)** — Fixes double-billing of content-policy rescues on `/v1/messages` (was billing refusal twice, never the answer).

---

## 5. Stability & Regressions

Ranked by severity:

- **P0 — [Issue #62572](https://github.com/BerriAI/litellm/issues/62572)** (regression in `1.108.x` LTS): The Messages→Chat bridge (`use_chat_completions_url_for_anthropic_messages: true`) **always strips Claude Code's `x-anthropic-billing-header` block**, breaking prompt caching on OpenAI-compatible upstreams with no opt-out. Direct cost/latency impact for Claude Code users on LTS.
- **P1 — [Issue #60721](https://github.com/BerriAI/litellm/issues/60721)** (open): With **two proxy replicas sharing Redis**, `max_parallel_requests` returns 429s *below* the configured limit. Root cause: each replica keeps a local in-flight count and the pre-decrement check races across replicas. Fix PR not yet referenced.
- **P1 — [Issue #27735](https://github.com/BerriAI/litellm/issues/27735)** (open): `BudgetExceededError` fires on stale spend while `/key/info` reports spend below `max_budget` for team-scoped virtual keys. Related to #27639.
- **P2 — [Issue #61835](https://github.com/BerriAI/litellm/issues/61835)** / **fix [PR #61836](https://github.com/BerriAI/litellm/pull/61836)**: A single OpenRouter "no provider supports this request" 404 **cools the deployment down for every caller**. The PR retries on another deployment instead of pausing the whole deployment — critical for multi-tenant setups.
- **P2 — [Issue #62018](https://github.com/BerriAI/litellm/issues/62018)**: Client-supplied `thinking.budget_tokens` is never clamped to Anthropic's `1024 ≤ budget < max_tokens` rule; strict upstreams 400, and Claude Code then silently drops to non-streaming. Regression-adjacent to the earlier #38836 fix.
- **P2 — Follow-ups to today's fix PRs** (from `mateo-berri`): the router-level fixes in **[PR #62551](https://github.com/BerriAI/litellm/pull/62551)** (per-caller `extra_headers` 401/403 no longer cools the shared deployment), **[PR #62737](https://github.com/BerriAI/litellm/pull/62737)** (Claude web-search resend now replays results instead of restarting the chain), and **[PR #61457](https://github.com/BerriAI/litellm/pull/61457)** (Claude code-execution steps preserved on `/v1/responses` resend — fixes "invalid thinking signature" 400s) all target the class of bugs surfaced in #61835 and the Anthropic bridge regressions.

---

## 6. What This Means for Application Developers

- **If you run Claude Code or any `/v1/messages` client against OpenAI-compatible upstreams:** audit your version against [#62572](https://github.com/BerriAI/litellm/issues/62572). The removed billing-header block silently disables prompt caching — you may be paying 1–2 orders of magnitude more per turn without any error surfacing. A workaround is not documented; pinning to a pre-1.108 build is the interim option until a fix PR lands.
- **If you run LiteLLM in multi-replica mode with shared Redis:** expect spurious 429s under load ([#60721](https://github.com/BerriAI/litellm/issues/60721)). Per-replica in-flight counters are not a distributed primitive; either run a single replica or make `max_parallel_requests` slack generous until the race is fixed. The deployment-wide cooldown fix ([#61836](https://github.com/BerriAI/litellm/pull/61836)) also matters here — one caller's bad request should not take your whole deployment down.
- **Budget and cost observability is not currently trustworthy for team-scoped keys.** Combine [#27735](https://github.com/BerriAI/litellm/issues/27735) (stale budget check) with double-billing fixes in [#62723](https://github.com/BerriAI/litellm/pull/62723) / [#62203](https://github.com/BerriAI/litellm/pull/62203): reconcile your own logs against `LiteLLM_DailyTagSpend` until these land. Separate your Usage-page queries from the API pod to avoid the 10 GB memory blowup ([#62360](https://github.com/BerriAI/litellm/issues/62360)).
- **Cost map is filling in fast for new models:** OCI grok, Databricks `system.ai`, and fal_ai Qwen Image 3.5 are now priced ([PRs #61712](https://github.com/BerriAI/litellm/pull/61712), [#62491](https://github.com/BerriAI/litellm/pull/62491), [#62565](https://github.com/BerriAI/litellm/pull/62565)) — if you were logging *zero cost* for these, spend tracking should now be accurate. If you run OCI grok, note the eight retired model rows are now dated as of 2026-08-15.
- **Gemini Live agents** can now run longer sessions with compression enabled ([PR #61596](https://github.com/BerriAI/litellm/pull/61596)) — relevant if you are building voice or multimodal realtime agents and were previously forced to reconnect every 15 minutes.

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-12-31

## 1. Today's Highlights

Unsloth shipped **v0.1.944-beta**, introducing **Creative Studio** — a unified image/video/audio generation and editing surface (music, voice cloning, audio generation) — alongside **signed Windows library binaries** to work around Smart App Control blocking unsigned DLLs/PYDs. On the engineering side, Daniel Han landed a cluster of correctness and memory fixes for MoE LoRA training on AMD RDNA3/RDNA3.5 (gfx110x/gfx115x) and FP8 checkpoints, plus several Studio-side load-time and RAM-footprint improvements. Meanwhile, the issue tracker remains dominated by AMD ROCm regressions on Qwen4-35B-A3B and CUDA-pin/slot-management bugs affecting long-context chat.

## 2. Releases & Breaking Changes

- **[v0.1.944-beta — Unsloth Creative Studio](https://github.com/unslothai/unsloth/releases)** — New unified UI for image, video, music, voice cloning, and audio generation at [unsloth.ai/creative](https://unsloth.ai/creative). This is a significant expansion of Unsloth's surface area beyond training/inference into generative media.
- **[Windows-signed-files release](https://github.com/unslothai/unsloth/releases)** — Signed copies of the Windows library files Unsloth installs. Not an installable version; relevant because **Windows Smart App Control refuses unsigned libraries** ([#22805](https://github.com/unslothai/unsloth/issues/22805) tracked `libtorchaudio.pyd` being blocked with `0xc0e90002`). Versions after v0.1.943-beta consume these. Developers on locked-down Windows fleets should verify signature behavior after upgrading.
- **Installer change ([PR #28694](https://github.com/unslothai/unsloth/pull/28694), closed/merged)** — `install.sh` / `install.ps1` no longer download dependency versions that setup immediately replaces. Fresh installs pull **72–145 MB less**; `tomlkit` dropped as a transitive dep.

## 3. New Model & Hardware Support

- **Intel Arc XPU gap (open)** — [Issue #28205](https://github.com/unslothai/unsloth/issues/28205): Desktop installs CPU-only PyTorch on Meteor Lake Arc iGPUs on Fedora 45 instead of the XPU build. No fix PR yet.
- **AMD gfx1201 (Radeon AI PRO R9700) detection failure** — [Issue #22093](https://github.com/unslothai/unsloth/issues/22093): Desktop does not detect the GPU. Open.
- **Managed Strata engine is Linux-only** — [Issue #21388](https://github.com/unslothai/unsloth/issues/21388): the Strata inference engine shipped in v0.1.928-beta has no Windows x64 ROCm path; `engine_strata.py` inherits `systems = ("Linux",)`.
- **Multi-GPU teacher distillation** — [PR #28879](https://github.com/unslothai/unsloth/pull/28879): fixes `DistillationTrainer` failing at step 1 when a teacher model is sharded across two GPUs (student/teacher `lm_head` device mismatch). Relevant for anyone distilling large teachers.

## 4. Performance & Optimization

- **MoE LoRA numerical fidelity on Radeon + multi-LoRA runs** — [PR #28870](https://github.com/unslothai/unsloth/pull/28870): small LoRA updates on MoE experts were being **rounded to bf16, retaining only 7–9%** of the update on Radeon; now full precision reaches output. Also fixes multi-LoRA-in-one-run rounding.
- **FP8 checkpoint LoRA rounding** — [PR #28874](https://github.com/unslothai/unsloth/pull/28874): in bf16, values near 1.0 have ~0.008 steps, so early-training LoRA deltas were being rounded away. Fix adds LoRA directly, preserving small updates. **Directly affects low-LR / early-training convergence.**
- **MoE LoRA illegal memory access on gfx110x/gfx115x** — [PR #28873](https://github.com/unslothai/unsloth/pull/28873): 16-bit LoRA on MoE experts crashed on RX 7000 / Strix Halo under Linux. Reported **6/17 runs crashed before, 0/17 after**.
- **Studio load latency** — [PR #28866](https://github.com/unslothai/unsloth/pull/28866): a text model on disk took **28 s to load** when Hugging Face was slow/refusing; now HF answers are cached. New/changed tokens or post-update first loads still incur a wait.
- **First-run RAM reduction** — [PR #28869](https://github.com/unslothai/unsloth/pull/28869): LTX-2.5 first start needs **~2.5 GB less RAM** during first-prompt VAE kernel build.
- **RAM-aware download suggestions** — [PR #28876](https://github.com/unslothai/unsloth/pull/28876): "Best for this PC" now factors RAM, not just GPU. On 16 GB machines, 8 image / 3 video models were being marked "best" despite not fitting in RAM.
- **ROCm regression (open, high-impact)** — [Issue #23735](https://github.com/unslothai/unsloth/issues/23735): **Qwen4-35B-A3B prompt processing −18–22%** on RX 7900 XT/XTX (gfx1100), cliff isolated to a libllama × CUDA-pin interaction since `b13121-mix-3cb2ae4`. 18 comments, still under investigation.
- **CUDA decode regression (open)** — [Issue #23585](https://github.com/unslothai/unsloth/issues/23585): Qwen4-35B slow decode in `b13171` llama.cpp fork build, dual-NVIDIA CUDA 13.3.

## 5. Stability & Regressions

Ranked by severity:

1. **ROCm non-finite logits → slot reset** — [Issue #24619](https://github.com/unslothai/unsloth/issues/24619) (open, 17 comments): R9700/gfx1201 emits `"the model produced non-finite logits; the slot state was reset"` with Qwen4-35B-A3B, with and without speculative decoding. Cross-referenced with #24126 and llama.cpp#725. **No fix PR.**
2. **ROCm Qwen4 prompt-processing regression** — [Issue #23735](https://github.com/unslothai/unsloth/issues/23735), closed but with the underlying interaction isolated; see above.
3. **Windows ROCm llama-server crash** — [Issue #20432](https://github.com/unslothai/unsloth/issues/20432) (closed): `0xC0000374` heap corruption on Radeon 890M / gfx1150 iGPU, HIP 7.14.
4. **AMD QLoRA hangs + GPU reset** — [Issue #11498](https://github.com/unslothai/unsloth/issues/11498) (closed): QLoRA training on RX 7900 XTX repeatedly triggers AMDGPU VM fault + GPU reset.
5. **Long-chat prefill redo on model reload** — [Issue #9037](https://github.com/unslothai/unsloth/issues/9037) (open, 👍2): slot KV is only persisted on idle auto-unload, so long chats re-prefill fully after a reload.
6. **Windows + AMD `--fit-target` default hurts throughput** — [Issue #24637](https://github.com/unslothai/unsloth/issues/24637) (closed): Qwen4-35B-A3B ran **54–57 tok/s at default 512 vs. ~75 tok/s at 992**.
7. **v0.1.943-beta memory + context failures** — [Issue #28094](https://github.com/unslothai/unsloth/issues/28094) (open): higher memory usage overall; medium/large context sizes fail on Windows 11 + 3060 Ti.
8. **Qwen4-35B garbage output with `--moe-cache-mib auto`** — [Issue #22062](https://github.com/unslothai/unsloth/issues/22062) (open): `/////` output and auto-context miscalculating up to 905k on a 16 GB GPU.
9. **"Keep multiple models loaded: Always" regression** — [Issue #22358](https://github.com/unslothai/unsloth/issues/22358) (open): Auto-context model refused alongside another with a self-contradicting error (`needs 0.5 GB, 16.1 GB free`).
10. **Prompt processing on CPU despite GPU decode** — [Issue #27960](https://github.com/unslothai/unsloth/issues/27960) (open): observed on Pascal GPUs, `b13729-mix`.

## 6. What This Means for Application Developers

- **If you run Qwen4-35B-A3B on AMD ROCm, pin your build.** Multiple open, unfixed regressions (#23735, #24619, #23585) span prompt-processing throughput and correctness (non-finite logits). This model + ROCm is currently a risky combination for production.
- **MoE LoRA training just got materially more correct** on both AMD (#28870) and FP8 checkpoints (#28874). If you trained MoE adapters with low LR and saw poor convergence, re-run — prior behavior silently discarded up to 93% of small updates on Radeon.
- **Windows fleet deployment requires the new signed binaries.** Smart App Control will block unsigned `.pyd` files; post-v0.1.943-beta ships signed copies. Plan your upgrade accordingly.
- **Creative Studio changes the product surface.** Unsloth is no longer purely a training/inference framework; if you build on Studio, expect new audio/video/image APIs and UI churn ([#27962](https://github.com/unslothai/unsloth/issues/27962) already reports UX regressions in the new Image section).
- **Studio embedding/load behavior is settling down.** If you were working around HF-dependent 28 s load stalls ([#28866](https://github.com/unslothai/unsloth/pull/28866)) or the "needs 0.5 GB, 16.1 GB free" contradiction ([#22358](https://github.com/unslothai/unsloth/issues/22358)), the former is fixed; the latter remains open.
- **Watch the Intel Arc XPU story** ([#28205](https://github.com/unslothai/unsloth/issues/28205)) — if Intel is on your roadmap, installs currently fall back to CPU-only PyTorch.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*