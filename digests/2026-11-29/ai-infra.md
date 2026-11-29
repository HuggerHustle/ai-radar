# AI Infrastructure Digest 2026-11-29

> Generated: 2026-11-29 01:57 UTC | Projects covered: 6

- [vLLM](https://github.com/vllm-project/vllm)
- [SGLang](https://github.com/sgl-project/sglang)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
- [Ollama](https://github.com/ollama/ollama)
- [LiteLLM](https://github.com/BerriAI/litellm)
- [Unsloth](https://github.com/unslothai/unsloth)

---

## Cross-Project Comparison

# Cross-Project Comparison Report — AI Infrastructure Ecosystem
**Date: 2026-11-29**

---

## 1. Ecosystem Overview

Today's digest shows the inference stack maturing along three axes simultaneously: **runtime consolidation** (vLLM's Rust frontend, SGLang 1.0 hardening, llama.cpp's Metal/HIP/WebGPU kernel parity), **RL/post-training integration** (vLLM upstreaming monkey patches from verl/SkyRL/prime-rl; Unsloth flipping QAT-LoRA defaults), and **gateway-layer hardening** (LiteLLM's Rust JWT migration alongside high-severity multi-tenant bugs). The new model wave — Inkling-2, Qwen3.8 Gated DeltaNet, GLM-5.3, Gemma 4, Kimi-K3 — is exposing real gaps in hybrid/recurrent KV management and MoE placement across *every* engine, not just one. Meanwhile, three projects (vLLM, llama.cpp, LiteLLM) are visibly shifting hot paths from Python into native code, signaling a broader architectural consensus that per-request overhead is now the bottleneck rather than raw FLOPs. The dominant operational risk vector this week is **silent correctness failure** — FP8 double-rounding, tool-parser drops, cross-tenant caches, and HTTP 200-with-empty-body — rather than throughput regressions.

---

## 2. Activity Comparison

| Project | Issues (open/closed notable) | PRs (landed + in review) | Release Status | Dominant Activity |
|---|---|---|---|---|
| **vLLM** | ~12 issues surfaced (bugs, RFCs, perf) | ~15 PRs | No release | RL integration + Rust frontend |
| **SGLang** | ~11 issues (incl. CI trackers) | ~13 PRs | No release | 1.0 planning, SM120, VLA serving |
| **llama.cpp** | ~17 issues | ~10 PRs | **b12828–b12843** (16 builds) | Backend maturity (Metal/HIP/WebGPU) |
| **Ollama** | ~8 issues | ~9 PRs | **v0.40.20-rc0** | DGX Spark instability, mlxrunner |
| **LiteLLM** | ~13 issues (incl. HIGH severity) | ~15 PRs | **v1.113.0-dev.2, v1.112.0-rc.2, v1.111.1, v1.108.21 LTS** | Rust gateway JWT auth |
| **Unsloth** | ~8 issues | ~15 PRs | No release | QAT-LoRA default flip, FSDP2 memory |

**Observations:**
- **llama.cpp** is the most release-active (16 builds in 24h) but each is small and incremental — a hallmark of a project in kernel-by-kernel hardening mode.
- **LiteLLM** is the most release-churn-heavy with four active channels; the LTS tag is the only safe production target.
- **vLLM and SGLang** are both in *pre-release architectural transition* (Rust frontend default / 1.0 hardening) — expect breaking-change risk to concentrate in these two through Q1.
- **Ollama and Unsloth** are running at similar PR volume but with very different risk profiles: Ollama's are stability fixes against a regression wave; Unsloth's are forward-looking feature/correctness work.

---

## 3. Model Support Race

| Model / Architecture | vLLM | SGLang | llama.cpp | Ollama | Unsloth | Leader |
|---|---|---|---|---|---|---|
| **Inkling-2 / Mini** | Issue (#70266 prefix caching) | — | ✅ b12828 tau expansion; multi-GPU issues | ⚠️ MLX panic, think:false bug | — | llama.cpp (but buggy) |
| **Qwen3.8 Gated DeltaNet** | ✅ XPU block-FP8 SP | — | ⚠️ 25× decode collapse >80K | — | — | vLLM |
| **GLM-5.3-NVFP4** | ✅ MLA+DSA caches | — | — | — | — | vLLM |
| **Gemma 4 / 26B** | — | ✅ FP8 prefill SM120 | ✅ WebGPU/Vulkan experts | — | — | Tie (SGLang, llama.cpp) |
| **Kimi-K3** | ✅ AttnRes race fix | ✅ MoE route-quant fix | — | — | — | Tie |
| **Drex v1.5 (9B pointer head)** | ✅ PR #70163 | — | — | — | — | vLLM |
| **Intern-S1 (ViT)** | ✅ Full CUDA graph | — | — | — | — | vLLM |
| **GigaChat 4 / 3.5** | — | — | ✅ in review (#25342) | ✅ issue (#19978) | — | llama.cpp |
| **Qwen3-MoE (transformers 5)** | — | — | — | — | ✅ QAT-LoRA stacked | Unsloth |
| **pi0.5 / VLA policies** | — | ✅ 2 PRs + roadmap | — | — | — | SGLang |

**Who's ahead:**
- **vLLM** leads on *frontier architecture coverage* (GLM-5.3-NVFP4, Drex, Intern-S1, Qwen3.8) — its model-executor abstraction is absorbing new architectures fastest.
- **SGLang** leads on *consumer Blackwell* (SM120 dense prefill, cute-dsl FP8) and is the only project with a credible **Physical AI / VLA roadmap** — a deliberate differentiation bet.
- **llama.cpp** leads on *breadth of backends* (Hexagon HMX, Pascal DP4A, Metal Neural Accelerator forward-detection) but is losing on hybrid-architecture correctness.
- **Unsloth** is the only project with first-class **QAT + MoE expert-stack LoRA** — a narrow but defensible niche.
- **Ollama** is a net follower — GigaChat4 not merged, Inkling-2 buggy, no unique architecture contribution.

---

## 4. Performance Frontier

| Optimization Area | vLLM | SGLang | llama.cpp | Ollama | LiteLLM | Unsloth |
|---|---|---|---|---|---|---|
| **KV cache** | Extensible VMM, waiting-queue LRU, sparse MLA | Unified Memory roadmap, AOT prefix cartridges | KV dequant fusion in FA kernels | mlxrunner snapshot compaction | — | FSDP2 absmax sharding |
| **Batching / scheduling** | Eager-mode SP, context-aware sparse LM head | CUDA graph default max_running_requests | — | memory-aware batching (#19730) | — | decode-batch pruning |
| **Quantization** | FP8 correctness bugs (SM89) | FP8 KV prefill SM120 | Q8_0/HMX FA, scaled MUL_MAT epilogues | — | — | fp8-fp8 QAT fix in flight |
| **Distributed serving** | NIXL/UCX ze_ipc on XPU | — | tensor parallelism single-device (b12835) | — | — | FSDP2 sharding |
| **Kernels** | Triton FP8 cast, Marlin W4A8 | Fused FP8 K/V cast (Gemma-4) | ADD-chain fusion, DPP reductions | — | — | selective dequant |
| **Control-plane / auth** | — | — | — | — | **Rust JWT (12+ PRs)** | — |

**Where the effort concentrates:**
1. **KV cache is the #1 cross-project battleground.** vLLM (VMM/extensible), SGLang (Unified Memory arena + AOT cartridges), llama.cpp (in-kernel dequant fusion), Ollama (snapshot compaction), Unsloth (FSDP2 absmax sharding) — five different projects, five different layers, one shared constraint.
2. **Quantization correctness > speed.** vLLM's SM89 FP8 bug, Unsloth's fp8-fp8 divergence, llama.cpp's Vulkan scaled MUL_MAT regression — all point to the industry having *shipped* FP8 broadly but not yet *validated* it broadly.
3. **Control-plane latency is now a first-class target.** LiteLLM's Rust JWT migration is the clearest example; vLLM's Rust frontend is the same instinct applied to the serving engine.
4. **Consumer Blackwell (SM120) is the emerging hardware tier** — SGLang is the only project actively optimizing for it.

---

## 5. Layer Positioning

| Layer | Project | Role in Stack | Current Strategic Move |
|---|---|---|---|
| **Serving engine (datacenter)** | **vLLM** | High-throughput GPU inference, RL rollout backend | Absorbing RL framework patches upstream; Rust frontend default |
| **Serving engine (datacenter + VLA)** | **SGLang** | Structured generation, multimodal, emerging Physical AI | 1.0 stability release + VLA serving roadmap |
| **Local runtime (cross-platform)** | **llama.cpp** | Edge/desktop/embedded inference, GGUF ecosystem | Backend parity: Metal, HIP, WebGPU, Hexagon, Pascal |
| **Local runtime (opinionated UX)** | **Ollama** | Developer-friendly wrapper over llama.cpp/MLX | Fighting DGX Spark + Inkling-2 regression wave |
| **Gateway (control plane)** | **LiteLLM** | Multi-provider routing, auth, spend, key mgmt | Migrating hot path Python → Rust (JWT/OIDC) |
| **Training / fine-tuning** | **Unsloth** | LoRA/QLoRA/QAT, RL rollout helpers | QAT-LoRA-merged as default; FSDP2 memory |

**Key differentiators:**
- **vLLM vs SGLang**: Both are datacenter engines, but vLLM is optimizing for *RL rollout density* while SGLang is optimizing for *structured generation + embodied AI*. vLLM's Rust frontend is a *performance* play; SGLang's 1.0 is a *correctness* play.
- **llama.cpp vs Ollama**: llama.cpp is the *engine*, Ollama is the *product*. Ollama's bug surface (DGX Spark freeze, Inkling rendering) is downstream of llama.cpp's architecture churn — Ollama absorbs the user-facing pain of upstream instability.
- **LiteLLM is orthogonal** — it sits above *all* of these and is the only project whose performance work targets per-request auth overhead rather than GPU utilization.
- **Unsloth is orthogonal in the other direction** — it sits below the serving layer, producing the quantized artifacts that vLLM/SGLang/llama.cpp then serve. The QAT-LoRA default flip is a *contract change* with downstream engines.

---

## 6. Trend Signals

**Signal 1 — RL post-training is converging into the inference engine.**
vLLM is upstreaming patches from verl, SkyRL, AReaL, ROLL, TRL, and prime-rl. Unsloth is adding non-vLLM rollout decode batching. SGLang has a Physical AI roadmap spanning serving + simulation + post-training. **Implication:** the historical split between "training framework" and "serving engine" is collapsing; expect RL frameworks to become thinner clients over the next two quarters.

**Signal 2 — Hybrid/recurrent architectures are the new correctness frontier.**
Inkling-2 (llama.cpp multi-GPU + KV locality + drafter load), Qwen3.8 Gated DeltaNet (25× decode collapse past 80K), MAMBA unified_cache pruning (SGLang #33713), hybrid sliding-window accounting (vLLM #54703). **Implication:** if you serve any hybrid model, benchmark at *target context length* on *target hardware*, not on short-prompt throughput. Every engine has open bugs here.

**Signal 3 — Native-code migration of hot paths is now the default strategy.**
vLLM (Rust frontend), LiteLLM (Rust JWT/OIDC), llama.cpp (CUDA/Metal/HIP kernels), SGLang (cute-dsl-prims). Python is being pushed to the edges. **Implication:** integration surfaces will change — Python monkey-patching and Python-only behaviors are on borrowed time. Plan migration windows.

**Signal 4 — Silent failure is the dominant production risk, not outages.**
HTTP 200 with empty body (Ollama/ROCm), tool-name cross-tenant corruption (LiteLLM/Bedrock), glm47 tool-parser drops (vLLM), FP8 off-by-one-step (vLLM/SM89), expired-session SpendLog pollution (LiteLLM). **Implication:** status-code-only health checks and status-code-only client validation are now insufficient. Validate response *bodies* and *semantics*.

**Signal 5 — Consumer Blackwell (SM120) and DGX Spark / GB10 are a new hardware tier.**
SGLang shipping SM120 FP8 prefill, Ollama's GB10 freeze regression, vLLM's GB10-class sparse-LM-head motivation, Unsloth's CUDA 13 portable build bug. **Implication:** the "consumer + workstation AI" tier is real and growing, but tooling is 1–2 quarters behind datacenter GPUs. Expect rough edges on GB10 and RTX 50-series through Q1.

**Signal 6 — Prefix caching is going persistent.**
SGLang's AOT KV-Cartridges (#53151), vLLM's waiting-queue LRU eviction (#48485), Ollama's snapshot compaction (#19991). **Implication:** for agent frameworks with large stable system prompts/tool preambles, first-request-after-cold-start prefill cost is about to drop materially. Design your prompt layout to maximize prefix reuse *now* so you benefit when these land.

**Signal 7 — Gateway auth is being rewritten for scale.**
LiteLLM's 12+ PR Rust JWT stack is the clearest evidence that gateway per-request overhead is now a first-class concern for multi-tenant AI platforms. **Implication:** if you operate a shared LLM gateway, budget a migration to the Rust path once the JWT stack stabilizes — and audit `pass_through_endpoints` header forwarding (#32202) today, as that is a live credential-leak vector.

---

### What Agent / Application Developers Should Watch

1. **Pin to LTS/stable, not RC/dev.** LiteLLM LTS (v1.108.21), llama.cpp known-good build, SGLang pre-1.0 tag. The churn is real.
2. **Validate response bodies, not status codes.** At least three silent-failure classes are live today (Ollama ROCm JSON, vLLM glm47 parser, LiteLLM Bedrock tool cache).
3. **Audit multi-tenant surfaces.** Bedrock tool-name cache (#54172) and `pass_through_endpoints` auth forwarding (#32202) are the two highest-severity live issues.
4. **Re-benchmark consumer Blackwell.** Prior RTX 5090 / PRO 6000 numbers are stale after SGLang #53803 + #53433.
5. **Design prompts for prefix caching.** Persistent RadixAttention and AOT cartridges will reward prompt layouts that isolate stable prefixes from volatile suffixes.
6. **Hold DGX Spark / GB10 upgrades.** Ollama #19927 is an unresolved system-freeze regression — do not upgrade past 0.40.17 until closed.

---

## Per-Project Reports

<details>
<summary><strong>vLLM</strong> — <a href="https://github.com/vllm-project/vllm">vllm-project/vllm</a></summary>

# vLLM Digest — 2026-11-29

## 1. Today's Highlights

The dominant theme today is **RL post-training integration**: a cluster of issues and RFCs (#68777, #70525, #54477, #69590) tracks the monkey patches, LoRA gaps, and fault-tolerance requirements that frameworks like verl, SkyRL, and prime-rl still apply against vLLM, with several upstream fixes already in review. On the serving side, the **Rust frontend** (#68784) has a concrete tracking issue for becoming the default in `vllm serve`, and a new `vllm.Render` feature request (#65503) would extend its engine-free render sidecar to completions, Anthropic Messages, and Responses APIs. A handful of correctness bugs landed today across FP8 casting, FP8 checkpoint performance, and tool parsers.

---

## 2. Releases & Breaking Changes

No new releases in the last 24 hours.

- **[Tracking] Rust frontend as default** — #68784 ([link](https://github.com/vllm-project/vllm/issues/68784)). `vllm serve` will default to the Rust frontend for supported configurations "in the near future"; unsupported flag combinations will remain on the Python frontend until the listed items are complete.
- **`--lm-head-config` proposal** — #68711 ([link](https://github.com/vllm-project/vllm/issues/68711)). A single top-level flag to replace the separate `draft_lm_head_quantization` (speculative config) and `lm_head` patterns in `quantization_config.tar*` for draft and verify `lm_head`. Not yet implemented.
- **Retirement of native Llama/Qwen2 models** — #67937 ([link](https://github.com/vllm-project/vllm/issues/67937)). Top-level Llama and Qwen2 checkpoints are now served by the Transformers modeling backend; the native `vllm/model_executor/models/llama.py` path and `use_qwen2_attention` configuration are being burned down.

---

## 3. New Model & Hardware Support

- **Drex v1.5 (9B Qwen3.5 GDN hybrid + pointer head)** — PR #70163 ([link](https://github.com/vllm-project/vllm/pull/70163)). Adds support for `nace-ai/drex-v1.5` via the structured decision API; uses a 2.1M-param pointer head to score options without text generation.
- **GLM-5.3-NVFP4 with MLA + DSA indexer caches** — PR #70520 ([link](https://github.com/vllm-project/vllm/pull/70520)). `HF3FSKVConnector` now supports multiple HF3FS KV cache layouts; fixes #62388.
- **Intern-S1 ViT full CUDA graph** — PR #64634 ([link](https://github.com/vllm-project/vllm/pull/64634)). `SupportsEncoderCudaGraph` for `InternS1ForConditionalGeneration` (images + video).
- **XPU block-FP8 sequence parallelism** — PR #70557 ([link](https://github.com/vllm-project/vllm/pull/70557)) extends dense Qwen3.5 residual SP on XPU to block-scaled FP8 checkpoints (e.g. `Qwen/Qwen3.5-27B-FP8`).
- **NIXL/UCX `ze_ipc` on XPU** — PR #60025 ([link](https://github.com/vllm-project/vllm/pull/60025)) enables UCX Level Zero IPC for XPU KV transfer, fixing the PD disaggregation accuracy test.
- **Sparse-MLA (DSA) on SM80/Ampere** — #66960 ([link](https://github.com/vllm-project/vllm/issues/66960)). DeepSeek-V3.2 / GLM-5.x (`GlmMoeDsaForCausalLM`) still hard-fail at engine init on A100 since the Triton fallback removal; no selectable backend.

---

## 4. Performance & Optimization

- **FP8 checkpoint vs. runtime FP8 regression (closed/stale)** — #48035 ([link](https://github.com/vllm-project/vllm/issues/48035)). Official FP8 checkpoint ~40% slower than runtime FP8 quant of the same model at bs=1 on RTX 4090; v0.24.0 also regressed single-request decode ~28% vs v0.19.1 on a small dense model.
- **Context-Aware Sparse LM Head for spec decode** — #67220 ([link](https://github.com/vllm-project/vllm/issues/67220)). MTP drafters sharing the target `lm_head` read the full vocabulary (e.g. 248,320 × 2,560 rows on Qwen3.8-Flash-Next) per draft token; proposed sparse head saves significant bandwidth on GB10-class machines.
- **DFlash2 best-first tree verification** — #70057 ([link](https://github.com/vllm-project/vllm/issues/70057)). Opt-in verifier for Qwen3.5/GDN on Model Runner V2, starting with greedy decode and a 16-node budget.
- **Eager-mode Sequence Parallelism with fused GEMM-collective** — #61626 ([link](https://github.com/vllm-project/vllm/issues/61626)); PR #61644 ([link](https://github.com/vllm-project/vllm/pull/61644)) lands the first piece.
- **Waiting-Queue-Informed LRU prefix-cache eviction** — #48485 ([link](https://github.com/vllm-project/vllm/issues/48485)). Current APC eviction is oblivious to scheduler waiting-queue demand.
- **Tiny-window SlidingWindowSpec conv state** — #54703 ([link](https://github.com/vllm-project/vllm/issues/54703)). In-flight admission reserve (`cdiv(window - 1 + max_in_flight_tokens, block_size) + 1` blocks per request per group) dominates KV accounting for hybrid models (e.g. Inkling with window = 4).
- **Extensible KV cache with CUDA VMM** — #47363 ([link](https://github.com/vllm-project/vllm/pull/47363)) (demo, stale). Lets sizing account for actual CUDA graph memory rather than pre-capture estimates.

---

## 5. Stability & Regressions

Ranked by severity:

1. **[Bug] Triton fp32→FP8 (e4m3) double-rounds on SM89** — #69199 ([link](https://github.com/vllm-project/vllm/issues/69199)). FP8 KV cache and NVFP4 emulation store values one e4m3 step off on Ada (L4). Silent correctness issue; no fix PR yet.
2. **[Bug] Kimi-K3 AttnRes shared-memory race** — PR #70553 ([link](https://github.com/vllm-project/vllm/pull/70553)). Native `csrc/kimi_k3/attn_res_kernel.cu` returns different outputs for identical inputs when sources span 3 chunks (`num_blocks` 6–8) with `delta` + output norm. **Fix PR open** (adds missing barrier).
3. **[Bug] `kv_load_failure_policy="recompute"` produces wrong outputs** — #49250 ([link](https://github.com/vllm-project/vllm/issues/49250)). When a KV connector rejects a synchronous load (V2 runner). No fix PR linked.
4. **[Bug] Marlin W4A8 corrupts on negative group scales** — #48905 ([link](https://github.com/vllm-project/vllm/issues/48905)). With `VLLM_MARLIN_INPUT_DTYPE=int8` on a W4A16 checkpoint with negative weight group scales (RTX 3090/sm_86). No fix PR linked.
5. **[Bug] glm47 tool parser silently drops unknown-function tool calls** — #67684 ([link](https://github.com/vllm-project/vllm/issues/67684)). Clients are trapped in retry loops with empty responses. No fix yet.
6. **[Bug] step3 tool parser 500 when tool properties is not a dict** — #70542 ([link](https://github.com/vllm-project/vllm/issues/70542)). No fix PR yet.
7. **[Bug] Inkling 2 Mini prefix caching changes greedy output** — #70266 ([link](https://github.com/vllm-project/vllm/issues/70266)). Affects image requests sent one at a time; nightly 2026-11-26.
8. **[Bug] Extensible KV cache keeps ~2.7 GiB free on 8 GB GPU** — #68184 ([link](https://github.com/vllm-project/vllm/issues/68184)). 4B NVFP4 model no longer starts at `max_model_len=4096` on RTX 4070 Laptop.
9. **[Bug] `VLLM_BATCH_INVARIANT=1` loads tuned LoRA shrink configs** (since #70197) — #70406 ([link](https://github.com/vllm-project/vllm/issues/70406)). Closed.
10. **RL weight-update / RPC consistency** — PR #70454 ([link](https://github.com/vllm-project/vllm/pull/70454)) tags MultiprocExecutor RPCs with `call_id` to discard stale replies; PR #70364 ([link](https://github.com/vllm-project/vllm/pull/70364)) blocks `resume_scheduler` while a weight update is incomplete. Open, +14 net lines for the RPC fix.
11. **[Bugfix] DFlash2 NaN in probabilistic draft** — PR #70561 ([link](https://github.com/vllm-project/vllm/pull/70561)), fixing #70538.
12. **[Bugfix] OpenAI frontend logprobs validation** — PR #70512 ([link](https://github.com/vllm-project/vllm/pull/70512)) and PR #70563 ([link](https://github.com/vllm-project/vllm/pull/70563)) reject non-integer `prompt_logprobs`/`top_logprobs` in chat and Responses requests.
13. **Redaction of structured-outputs schema in crash dumps** — PR #47368 ([link](https://github.com/vllm-project/vllm/pull/47368)) (closed). Requests were previously leaking full JSON/regex/grammar schemas into ERROR logs.
14. **[Bugfix] NaNs in LoRA expand with mixed dtypes** — PR #47869 ([link](https://github.com/vllm-project/vllm/pull/47869)) (H20, Punica path).
15. **[Bugfix] MTP draft inherits target `--revision`/`--code-revision`** — PR #61210 ([link](https://github.com/vllm-project/vllm/pull/61210)).

---

## 6. What This Means for Application Developers

- **RL post-training is being stabilized.** If you use verl, SkyRL, AReaL, ROLL, TRL, or prime-rl, the patch surface against vLLM is being actively pushed upstream (#68777, #70525, #68616). Once these land, expect to delete monkey patches rather than upgrade around them.
- **Audit your tool-calling pipelines.** Two parsers (glm47, step3) currently fail silently or 500 on malformed tool schemas. Validate function names and tool `properties` shapes before they reach the parser, or pin to a version known to be safe.
- **FP8 correctness on SM89 (Ada) needs attention.** If you deploy FP8 KV cache or NVFP4 emulation on L4/Ada, #69199 means stored values are off by one e4m3 step. Prefer Ampere/Hopper/Blackwell for these paths until resolved.
- **Rust frontend will become the default.** No action required today, but check #68784's supported-configuration list before you rely on Python-only behaviors.
- **Watch `--lm-head-config` and `vllm.Render`.** Both are interface-unifying proposals that will eventually simplify gateway and speculative-decoding configuration, so avoid hard-coding the current split knobs.
- **Small-GPU KV sizing remains fragile.** The extensible KV cache (#68184) and hybrid sliding-window accounting (#54703) can still surprise you on 8 GB and bandwidth-starved devices — measure `max_model_len` at startup rather than assuming the old numbers.
- **Speculative decoding is getting cheaper but more complex.** Sparse LM heads (#67220), DFlash2 tree verification (#70057), and the new `--lm-head-config` (#68711) all land in the same area; if you tune a drafter today, expect the knobs to change.

</details>

<details>
<summary><strong>SGLang</strong> — <a href="https://github.com/sgl-project/sglang">sgl-project/sglang</a></summary>

# SGLang Digest — 2026-11-29

## 1. Today's Highlights

SGLang 1.0 planning is now public: the release tracker (#50045) frames 1.0 as a **stability release** that replaces silent config changes with explicit errors and defines a 1.x compatibility policy — expect upgrade friction from 0.5.x. Meanwhile, the Unified Memory roadmap (#49944) and an AOT pinned prefix cache proposal (#53151) show active work on consolidating KV/recurrent state into a single arena and making prefix reuse persistent across process restarts. No releases were cut in the last 24h; CI infrastructure remains the dominant source of noise, with the flaky-test tracker (#42752) now at 318 comments and a shared `GITHUB_TOKEN` rate-limit issue (#53552) failing jobs daily around 08:55–09:20 UTC.

## 2. Releases & Breaking Changes

No releases in the last 24h.

Forward-looking compatibility note (not yet landed):
- **[roadmap] SGLang 1.0 Release Tracker** ([#50045](https://github.com/sgl-project/sglang/issues/50045)) — 1.0 is explicitly a hardening release: silent configuration changes become hard errors that name the offending setting, and a 1.x compatibility policy is being defined. Upgrading from 0.5.x may require changes; upgrade notes are being maintained in the issue.

## 3. New Model & Hardware Support

- **[Feat][NVIDIA] DSA dense prefill on SM120** ([PR #51473](https://github.com/sgl-project/sglang/pull/51473)) — makes `SGLANG_DSA_PREFILL_DENSE_ATTN_KV_LEN_THRESHOLD` effective on RTX 5090 / SM120, which was previously excluded from dense one-shot prefill selection. Fixes [#51472](https://github.com/sgl-project/sglang/issues/51472).
- **FP8 prefill attention on SM120 via FlashInfer cute-dsl-prims** ([PR #53803](https://github.com/sgl-project/sglang/pull/53803), feature request [#52389](https://github.com/sgl-project/sglang/issues/52389)) — routes eligible FP8 prefill (`--kv-cache-dtype fp8_e4m3`) to cute-dsl primitives instead of BF16/FP16 FA2. Reported 2–2.35× vs FA2 with FP8 KV on SM12x.
- **Dynamic LoRA on GGUF transformers** ([PR #48159](https://github.com/sgl-project/sglang/pull/48159)) — GGUF loading previously rejected LoRA and runtime LoRA assumed dense per-layer weights; this unblocks MiniMax-H3 GGUF + style adapters.
- **Physical AI / VLA serving roadmap** ([#53203](https://github.com/sgl-project/sglang/issues/53203)) — new roadmap for a unified serving/simulation/post-training stack across `multimodal_gen`, `miles_diffusion`, and `miles` for dVLA policies, world-action models, and interactive world models. Early stage.
- **Unified Memory roadmap** ([#49944](https://github.com/sgl-project/sglang/issues/49944)) — full-attention KV, sliding-window KV, recurrent state, and request state sharing one GPU arena with dynamic capacity adaptation instead of fixed partitions.

## 4. Performance & Optimization

- **Fuse FP8 K/V cast into pool store + FP8 Q write from RoPE (Gemma-4)** ([PR #52981](https://github.com/sgl-project/sglang/pull/52981)) — eliminates several small elementwise kernels per layer per step in `set_kv_buffer` and FA3's `prepare_paged_mha_query` under `--kv-cache-dtype fp8_e4m3`.
- **CUDA graph default `max_running_requests` on 20–35 GiB GPUs** ([PR #53433](https://github.com/sgl-project/sglang/pull/53433), fixes [#53431](https://github.com/sgl-project/sglang/issues/53431)) — A10/4090/5090 class GPUs derive a running limit from KV capacity (thousands) while decode graphs stop at 48, so loaded servers ran mostly eager. This defaults the limit to the graph range.
- **pi0.5 prefix model: skip unused last-layer output** ([PR #53795](https://github.com/sgl-project/sglang/pull/53795)) — PaliGemma prefix is ~4.5 TFLOP / ~950 tokens / ~26 ms compute-bound on RTX 5090; action expert only needs per-layer K/V, so last-layer attention output and MLP are skipped.
- **pi0.5: 16 action graphs with recapture instead of eager fallback** ([PR #53796](https://github.com/sgl-project/sglang/pull/53796)) — robot state changes per request, so prefix lengths churn; graph pool raised from 4 to 16 entries.
- **Qwen-Image-2.1: build VAE decoder JIT modules together at mount** ([PR #52638](https://github.com/sgl-project/sglang/pull/52638)) — cold-cache first decode built nine kernels at ~6 s each; parallel build at mount removes that serialization.
- **Z-Image Ulysses layout fix** ([PR #49879](https://github.com/sgl-project/sglang/pull/49879)) — 30 heads don't divide across Ulysses degree 8, and spatial SP rounding added 32 attention-visible tokens at 1088×1920 even when already 32-aligned.
- **Thinking-budget logit processor: avoid full-prompt copies** ([PR #47356](https://github.com/sgl-project/sglang/pull/47356)) — `origin_input_ids + output_ids` was materialized every decode step to locate `think_start_id`.
- **KDA varlen prefill free of host syncs under torch.compile** ([PR #53610](https://github.com/sgl-project/sglang/pull/53610)) — host-side token count specialization was breaking warmed graphs on the first new batch size.
- **MoE route-quant padded-rows flag write gated** ([PR #53607](https://github.com/sgl-project/sglang/pull/53607)) — `_Handoff.__setattr__` broke `torch.compile(fullgraph=True)` on Kimi-K3 prefill under OOT platforms.

## 5. Stability & Regressions

Ranked by severity:

1. **`--completion-template` injects literal `"None"` into prompts** ([#53766](https://github.com/sgl-project/sglang/issues/53766), open) — `/v1/completions` without a `suffix` gets "None" text in the prompt. Silent correctness corruption of inputs; no fix PR referenced.
2. **`extend_attention_fwd_unified` reads wrong tree-mask bits on sliding-window layers** ([#51096](https://github.com/sgl-project/sglang/issues/51096), closed) — affects the Triton extend backend under deterministic inference; wrong attention masks.
3. **Gemma-4 multimodal: single non-RGB image crashes vision tower and kills scheduler** ([#26751](https://github.com/sgl-project/sglang/issues/26751), closed) — grayscale/RGBA JPEGs hit a 256 vs 768 matmul mismatch, restarting the pod and dropping all in-flight requests. Long-lived; now closed.
4. **`--strip-thinking-cache` + retraction double-free of KV slots** ([#41617](https://github.com/sgl-project/sglang/issues/41617), closed) — `release_kv_cache` frees KV the radix tree still owns.
5. **hy_v4 `_topk` hard-depends on FlashInfer JIT (nvcc)** ([#53683](https://github.com/sgl-project/sglang/issues/53683), open) — blocks decode CUDA-graph capture on non-CUDA accelerators.
6. **Hopper tiny BF16 GEMV accepts misaligned data pointers** ([#53767](https://github.com/sgl-project/sglang/issues/53767), open) — `float4` loads from unaligned views; opt-in SM90 path only.
7. **unified_cache: MAMBA nodes pruned instead of downgraded on eviction** ([#33713](https://github.com/sgl-project/sglang/issues/33713), open) — silently breaks host-tier loadback for hybrid-KDA models; requests report `cached_tokens=0`.
8. **Worker sends SIGQUIT to PID 1 when launcher died during startup** ([#41539](https://github.com/sgl-project/sglang/issues/41539), closed) — process-tree teardown path fires against the wrong parent under certain `psutil` conditions.
9. **SSRF / path-traversal class issues in `multimodal_gen` and `/rollout/generate`** ([#51701](https://github.com/sgl-project/sglang/issues/51701), [#51555](https://github.com/sgl-project/sglang/issues/51555), both closed) — unvalidated `video_path` / `image_path` / `extra_sampling_params` allowed arbitrary URL fetches and directory creation. Relevant if you expose these endpoints beyond a trusted boundary; verify your pinned build includes the fixes.
10. **CI: shared `GITHUB_TOKEN` 15k/h quota exhausted daily ~08:55–09:20 UTC** ([#53552](https://github.com/sgl-project/sglang/issues/53552), open) — all workflows fail with "API rate limit exceeded" during that window. Flaky-test tracker [#42752](https://github.com/sgl-project/sglang/issues/42752) (318 comments) and CI tracker [#17050](https://github.com/sgl-project/sglang/issues/17050) (6 broken / 22 flaky / 933 recently fixed as of 2026-11-29 01:55 UTC) remain the canonical sources.
11. **NPU Qwen3.8-27B 128K tutorial config silently kills the server** ([#50457](https://github.com/sgl-project/sglang/issues/50457), open) — mamba slot rule terminates rather than erroring with guidance; relevant for Ascend 910B operators.

Fixes landing in this window: SM120 block-FP8 activation scale format ([#41606](https://github.com/sgl-project/sglang/issues/41606), closed), trtllm_mha ENCODER_ONLY window page-table mismatch ([PR #53257](https://github.com/sgl-project/sglang/pull/53257)), S3 connector pagination beyond 1000 objects ([PR #53035](https://github.com/sgl-project/sglang/pull/53035)), diffusion LoRA unmerge host copies / OOM ([PR #52585](https://github.com/sgl-project/sglang/pull/52585)).

## 6. What This Means for Application Developers

- **Pin your version and read the upgrade notes before 1.0.** The 1.0 tracker commits to turning silent config drift into loud errors. If you rely on deprecated flags or unspecified defaults, budget a migration pass rather than a drop-in bump.
- **Prefix caching is getting persistent.** The KV-Cartridges AOT proposal ([#53151](https://github.com/sgl-project/sglang/issues/53151)) targets pinned RadixAttention prefixes that survive eviction. If your agent has a large, stable system prompt or tool preamble, this is the feature to watch — it directly cuts prefill cost on the first request after a cold start.
- **Unified Memory will change your capacity planning.** Today, full-attention KV, sliding-window KV, and recurrent state are partitioned up front; the roadmap moves to one dynamic arena. Hybrid models (Mamba/KDA) will benefit most, but per-pool sizing heuristics you use today will stop being meaningful.
- **Audit exposed multimodal/rollout endpoints.** The SSRF and directory-creation findings in `multimodal_gen` and `/rollout/generate` mean URL-accepting parameters should be treated as untrusted input. If these routes are internet-facing in your deployment, add allowlisting at the gateway layer regardless of server-side fixes.
- **FP8 KV on consumer Blackwell is now a real option.** With cute-dsl-prims FP8 prefill ([#53803](https://github.com/sgl-project/sglang/pull/53803)) and the CUDA graph running-limit fix ([#53433](https://github.com/sgl-project/sglang/pull/53433)), RTX 5090 / PRO 6000 class deployments should be re-benchmarked — prior numbers were likely leaving both decode-graph occupancy and prefill throughput on the table.
- **Robot/VLA workloads are becoming first-class.** The pi0.5 latency work (26 ms prefix → materially less, plus 16 cached action graphs) and the Physical AI roadmap suggest that if you're serving embodied policies, SGLang is actively optimizing your specific bottleneck rather than treating you as an LLM edge case.

</details>

<details>
<summary><strong>llama.cpp</strong> — <a href="https://github.com/ggml-org/llama.cpp">ggml-org/llama.cpp</a></summary>

# llama.cpp Digest — 2026-11-29

## Today's Highlights

A large batch of releases landed (b12828–b12843), dominated by backend maturity work: Metal ADD-chain fusion, HIP DPP-based sum reductions, WebGPU CONV_TRANSPOSE_1D, and a significant tokenization speedup via redundant UTF-8 conversion removal. The issue tracker is increasingly shaped by the new wave of hybrid/MoE architectures (Inkling-2, Qwen3.8 Gated DeltaNet, Raon-1, Gemma 4), with several reports of tensor-count mismatches, KV-cache placement bugs, and multi-GPU split anomalies. On the PR side, the long-running thread of scaled `MUL_MAT`/`MUL_MAT_ID` epilogue ports continues across WebGPU and OpenCL, closing the gap left by #28898.

## Releases & Breaking Changes

- **b12843** — `llama-perplexity` now honors `--chunks` when used with `--kl-divergence`; previously statistics were computed across the full `n_chunk` from the logits file header rather than the user-specified value. [PR #32257](https://github.com/ggml-org/llama.cpp/pull/32257)
- **b12842** — Tokenization speedup: removed two redundant UTF-8 conversions and a per-byte string copy in `unicode_byte_encoding_process()`. [PR #33164](https://github.com/ggml-org/llama.cpp/pull/33164)
- **b12840** — Metal: ADD chain fusion decoupled from batch size (fixes missed packing for bias + residual adds in multi-token batches). [PR #33217](https://github.com/ggml-org/llama.cpp/pull/33217)
- **b12839** — HIP: added DPP-based path for the sum reduction operator (widths 2/4/8/16). [PR #32215](https://github.com/ggml-org/llama.cpp/pull/32215)
- **b12835** — Tensor parallelism: data can now be assigned to a single device. [PR #32983](https://github.com/ggml-org/llama.cpp/pull/32983)
- **b12833** — WebGPU: `CONV_TRANSPOSE_1D` support. [PR #32719](https://github.com/ggml-org/llama.cpp/pull/32719)
- **b12832** — ggml: added `CONCAT` backward pass (autograd coverage). [PR #32151](https://github.com/ggml-org/llama.cpp/pull/32151)
- **b12831** — ggml-cpu: s390x vector intrinsic optimizations.
- **b12830** — Chat parser: allows K2 Horizon tool calls emitted without a closed thinking block. [PR #32993](https://github.com/ggml-org/llama.cpp/pull/32993)
- **b12828** — Model: Inkling 2 tau expansion moved after embeddings. [PR #33186](https://github.com/ggml-org/llama.cpp/pull/33186)

No public API/ABI breaks today. The `libllama` API changelog thread ([#9289](https://github.com/ggml-org/llama.cpp/issues/9289)) remains the canonical reference for 3rd-party integrators.

## New Model & Hardware Support

- **WebGPU**: `CONV_TRANSPOSE_1D` (b12833); incoming scaled `MUL_MAT`/`MUL_MAT_ID` weight-scale epilogue ([PR #33266](https://github.com/ggml-org/llama.cpp/pull/33266)), matching Metal (#28898), Vulkan (#29791), and OpenCL (#33240). This removes CPU fallback for scaled Q8_0 experts (e.g., Gemma 4 26B on WebGPU).
- **Metal**: Neural Accelerator detection now checks GPU family rather than hardcoding M5/M6/A19/A20, so future Apple silicon uses the tensor API automatically ([PR #33272](https://github.com/ggml-org/llama.cpp/pull/33272)).
- **Hexagon (v73)**: FP16 HMX flash attention for Q8_0 K/V; Q8_0 decode follows the same HMX/HVX choice as F16 ([PR #33278](https://github.com/ggml-org/llama.cpp/pull/33278)).
- **HIP**: DPP sum reduction (b12839); CU_CHECK macro shadowing fix for VMM paths on gfx1201 ([PR #33227](https://github.com/ggml-org/llama.cpp/pull/33227)).
- **Pascal DP4A (CUDA)**: Dedicated `MMVQ_PARAMETERS_PASCAL_DP4A` table for CC 6.1/6.2 (GTX 10xx, P40, P4), previously falling through to generic params ([PR #25479](https://github.com/ggml-org/llama.cpp/pull/25479)).
- **Model support in flight**: GigaChat 3.5 (432B-A28B, DeepSeek-V3-style MLA + hybrid attention) under review ([PR #25342](https://github.com/ggml-org/llama.cpp/pull/25342)).

## Performance & Optimization

- **Tokenization**: Unicode path speedup via elimination of redundant UTF-8 encode/decode cycles (b12842).
- **Metal**: ADD chain fusion now applies regardless of batch size (b12840) — relevant for token-by-token decode where fusion was previously disabled.
- **CUDA flash attention**: Fused q8_0/q4_0/f8_e4m3 KV dequant inside the MMA FA kernels, eliminating a separate materialization pass of K/V as f16 in scratch memory ([PR #31802](https://github.com/ggml-org/llama.cpp/pull/31802)).
- **Vulkan**: Taylor-series implementations for ELU/EXPM1/XIELU on Metal and Vulkan ELU ([PR #33226](https://github.com/ggml-org/llama.cpp/pull/33226)).
- **CPU**: F32 `src1` default for GGML_TYPE_F16 matmuls (avoids F16 conversion) — tracked in [PR #31854](https://github.com/ggml-org/llama.cpp/pull/31854), now closed.
- **Server defaults**: Thread polling disabled by default to avoid CPU busy-waiting under GPU offload ([PR #32345](https://github.com/ggml-org/llama.cpp/pull/32345), closed).

## Stability & Regressions

Ranked by severity:

1. **Qwen3.8-27B decode collapse (~25x) past ~80K context** — hybrid Gated DeltaNet; prompt processing unaffected. Reproduced on master `8144f31` and b10488 (Windows CUDA 13.3). [Issue #27623](https://github.com/ggml-org/llama.cpp/issues/27623) — *no fix PR yet.*
2. **Vulkan scaled `MUL_MAT_ID` regression (Gemma 4 ffn_down_exps)** — 50–70% slowdown since #28898; experts fall back to CPU. First bad: `a386950`. [Issue #33263](https://github.com/ggml-org/llama.cpp/issues/33263) — *PR #33266 addresses WebGPU; Vulkan/WIP.*
3. **Inkling-2-Mini CUDA0 compute buffer ~7.2–7.8 GB regardless of `-ngl`/`--fit off`** — leaks allocation even at `-ngl 0`. [Issue #32910](https://github.com/ggml-org/llama.cpp/issues/32910).
4. **Inkling-2-Mini multi-GPU placement** — default split and `--fit` place all physical weights on device 0; `--n-cpu-moe` only unloads device 0; Vulkan FA pipeline crash on Arc B70. [Issue #33040](https://github.com/ggml-org/llama.cpp/issues/33040).
5. **Inkling-2-Mini KV cache locality mismatch** — layer placement vs. KV cache divergent in looped MoE execution. [Issue #32785](https://github.com/ggml-org/llama.cpp/issues/32785).
6. **Inkling-2-Mini DFlash/DSpark drafter fails to load** — padded vs. unpadded vocab_size mismatch (201024 vs 200058). [Issue #33091](https://github.com/ggml-org/llama.cpp/issues/33091).
7. **SYCL FLASH_ATTN_EXT segfault** — reproduced via `test-backend-ops -b SYCL0 -o FLASH_ATTN_EXT`. [Issue #33027](https://github.com/ggml-org/llama.cpp/issues/33027) — closed.
8. **HIP VMM pool growth failure on gfx1200** — `cuMemSetAccess` returns `hipErrorInvalidValue`. [Issue #32350](https://github.com/ggml-org/llama.cpp/issues/32350).
9. **RDNA4 (gfx1201) FA garbage output at long context** with head_dim 256 — immediate EOS post-prefill. [Issue #30884](https://github.com/ggml-org/llama.cpp/issues/30884).
10. **Control vectors written into KV cache** — behavior diverges from LoRAs in multi-turn chats. [Issue #32341](https://github.com/ggml-org/llama.cpp/issues/32341).
11. **Stack overflow in `unicode_regex_split_stl`** — o200k/GPT-4o pre-tokenizer regex recurses per character; ~26K unbroken run crashes the process. [Issue #27783](https://github.com/ggml-org/llama.cpp/issues/27783).
12. **`json-schema-to-grammar` copies raw control chars into GBNF** (e.g., NUL from `\u0000`) → grammar parse failure. [Issue #31199](https://github.com/ggml-org/llama.cpp/issues/31199).
13. **Hash table exhaustion in scheduler** with Phi-4 + quantized KV — fix PR: [PR #33279](https://github.com/ggml-org/llama.cpp/pull/33279).
14. **Server shutdown hang** — response readers wait for SSE ping interval; fix terminates queue and returns 503. [PR #33204](https://github.com/ggml-org/llama.cpp/pull/33204), fixes [#33176](https://github.com/ggml-org/llama.cpp/issues/33176).
15. **`convert_hf_to_gguf.py` tensor count regression** for Qwen 3.8 27B (770 reported vs 866 expected). [Issue #32918](https://github.com/ggml-org/llama.cpp/issues/32918).
16. **`--bash-completion` wrong for unified binary**. [Issue #33083](https://github.com/ggml-org/llama.cpp/issues/33083).
17. **SYCL regression**: full-intel with MTP ~2x slower around 1.0.0-dev. [Issue #33084](https://github.com/ggml-org/llama.cpp/issues/33084).

## What This Means for Application Developers

- **Hybrid/recurrent architectures need scrutiny before production rollout.** The Inkling-2 and Qwen3.8 Gated DeltaNet issues cluster around feed-forward placement, KV cache locality, and long-context decode. If you're serving these, pin to a known-good build and benchmark at your target context length — prompt processing metrics alone will mask the decode cliff.
- **Multi-GPU MoE placement is not yet trustworthy by default.** The Inkling-2 reports show `--fit` and default splits concentrating weights on device 0; validate tensor counts and per-device memory with `--verbose` before scaling out.
- **Perplexity/KL-divergence evaluation just got correct** (b12843). If you were using `--chunks N` for quality evals, prior results were computed over the full file — re-run.
- **WebGPU and OpenCL are converging on Metal's scaled-matmul epilogue.** Applications relying on quantized experts (Gemma 4-class) should track PR #33266 to avoid CPU fallback.
- **Server shutdown is being tightened** ([PR #33204](https://github.com/ggml-org/llama.cpp/pull/33204)): in-flight HTTP requests will return a clean 503 rather than hanging through the SSE ping window — relevant for orchestrators that drain nodes.
- **Metal Neural Accelerator detection is now forward-looking** ([PR #33272](https://github.com/ggml-org/llama.cpp/pull/33272)): builds today will use the tensor API on unreleased Apple silicon without a rebuild.
- **Tokenization latency is improving** (b12842); agent frameworks making many small tokenize calls per turn should see measurable gains.
- **The `libllama` API changelog thread ([#9289](https://github.com/ggml-org/llama.cpp/issues/9289))** remains your source of truth for integration-level changes as 1.x stabilization proceeds.

</details>

<details>
<summary><strong>Ollama</strong> — <a href="https://github.com/ollama/ollama">ollama/ollama</a></summary>

# Ollama Digest — 2026-11-29

## 1. Today's Highlights

A relatively quiet release day (only an RC bump of llama-server landed), but the issue tracker is dominated by **DGX Spark / GB10 instability** and a wave of **Inkling-2-mini rendering bugs** across MLX, CUDA, and the thinking-off path. On the infrastructure side, the mlxrunner memory-management series from `dhiltgen` (#19991, #19730, #19769) is converging toward a coherent memory-aware batching and KV-retention story, while API-compatibility gaps against OpenAI (`logprobs`, `max_tokens: 0`) continue to accumulate.

## 2. Releases & Breaking Changes

- **v0.40.20-rc0** — single change: `bump llama-server` ([PR #19953](https://github.com/ollama/ollama/pull/19953)). No API or config changes.
- **Go toolchain bump** (closed): Go 1.26.11, `x/net` 0.63.0 ([PR #19992](https://github.com/ollama/ollama/pull/19992)) — build-only, no runtime impact.
- No breaking changes or migration notes today.

## 3. New Model & Hardware Support

- **GigaChat4 architecture request** — `gigachat4` (`ai-sage/GigaChat4-37B-A4B`), synced against llama.cpp baseline `0541e50e2f` (Nov 20). Not yet merged ([Issue #19978](https://github.com/ollama/ollama/issues/19978)).
- **Windows junction model stores** — PR open to support `~/.ollama` as a directory junction on `d:\`, fixing empty `ollama list` ([PR #19987](https://github.com/ollama/ollama/pull/19987), [Issue #19989](https://github.com/ollama/ollama/issues/19989)).
- **Mixed GPU host installer** — `install.sh` currently picks ROCm when an NVIDIA card has no driver yet but an AMD iGPU is present. Fix in review to prefer NVIDIA path ([PR #19981](https://github.com/ollama/ollama/pull/19981), [Issue #19973](https://github.com/ollama/ollama/issues/19973)).

## 4. Performance & Optimization

- **cgroup CPU quota ignored** — `n_threads` is derived from host core count, not `cpu.max`/`cpuset`, causing **~45× throughput collapse** in CPU-limited containers due to spin-wait barrier convoying against CFS throttling ([Issue #17916](https://github.com/ollama/ollama/issues/17916)). No fix PR yet; high impact for containerized deployments.
- **mlxrunner memory pressure handling** — `#19730` adds memory-aware batching and cache retention for single integrated CUDA GPUs (RTX Spark, DGX Spark), with default parallel capacity derived from available memory ([PR #19730](https://github.com/ollama/ollama/pull/19730)). Depends on `#19991`.
- **mlxrunner snapshot compaction** — small scoring-cache snapshots were pinning larger allocations, evicting reusable history; `#19991` gives partial snapshots compact storage ([PR #19991](https://github.com/ollama/ollama/pull/19991)).
- **macOS memory headroom** — `getMemoryHeadroom` omits inactive anonymous pages, causing premature prefix-cache eviction; fix under review ([PR #19907](https://github.com/ollama/ollama/pull/19907)).
- **Parallelism visibility** — `/api/ps` will expose `num_parallel` per runner ([PR #19988](https://github.com/ollama/ollama/pull/19988)).
- **GPU bootstrap timeout** — fixed 30 s discovery timeout in `discover/runner.go` silently falls back to CPU when libraries are cold on Lustre/network FS ([Issue #19971](https://github.com/ollama/ollama/issues/19971)).

## 5. Stability & Regressions

Ranked by severity:

1. **DGX Spark (GB10) system-wide freeze on upgrade 0.34.4 → 0.40.18** — previously stable models now destabilize and eventually freeze the host. Root cause under investigation ([Issue #19927](https://github.com/ollama/ollama/issues/19927)).
2. **Inkling-2-mini OOM / high CPU on DGX Spark** — hard reboot required when running via Docker ([Issue #19879](https://github.com/ollama/ollama/issues/19879), CLOSED — but see #19927 for the broader regression).
3. **Inkling-2-mini MLX panic on M2 Pro** — kernel load failure `custom_kernel_relative_attention_bf16_probabilities` on macOS 26.1 ([Issue #19900](https://github.com/ollama/ollama/issues/19900)). No fix PR.
4. **JSON schema + ROCm (Windows) regression in 0.40.18** — `Unexpected empty grammar stack after accepting piece: @` mid-load; returns **HTTP 200 with empty body** ([Issue #19918](https://github.com/ollama/ollama/issues/19918)). Silent failure mode — dangerous for production.
5. **Renderer drops later system messages** — Qwen3-Coder, OLMo3, OLMo3-Think silently discard every system message after the first ([Issue #19975](https://github.com/ollama/ollama/issues/19975)). Fix PR open ([PR #19977](https://github.com/ollama/ollama/pull/19977)).
6. **Inkling2 `think: false` empty content** — the model writes a level-0 thought frame even with thinking off, consuming `num_predict` and returning empty content ([Issue #19985](https://github.com/ollama/ollama/issues/19985)). Fix PR open ([PR #19986](https://github.com/ollama/ollama/pull/19986)).
7. **Manifest fetch deadlock** — large model pulls (23 GB) hang permanently; only server restart unblocks ([Issue #19972](https://github.com/ollama/ollama/issues/19972)).
8. **HF pull substring matching** — `:Q2_0` matches `PQ2_0.gguf`, then fails with tensor size overflow ([Issue #19976](https://github.com/ollama/ollama/issues/19976)).

## 6. What This Means for Application Developers

- **Do not upgrade DGX Spark / GB10 hosts to 0.40.18+** until #19927 is resolved. If you are on 0.40.17 or earlier, hold.
- **Containerized deployments:** set explicit thread counts in your Ollama config. The default `n_threads` ignores cgroup limits and can tank throughput by ~45× (#17916). This is the single highest-leverage operational fix available today.
- **JSON-schema users on Windows/ROCm:** treat HTTP 200 with an empty body as a failure mode, not a valid response. Validate response bodies, not just status codes (#19918).
- **Multi-turn agents using Qwen3-Coder / OLMo3:** inline system messages beyond the first are silently dropped. Until #19977 lands, merge all system content into a single leading message.
- **Inkling-2-mini adopters:** avoid `think: false` with small `num_predict` until #19986 ships; and be aware that reasoning-effort semantics differ from other models (there is no true "off").
- **OpenAI-compat clients:** `logprobs: true` without `top_logprobs` omits the `top_logprobs` key, and `max_tokens: 0` generates tokens instead of returning empty (#19960, #19965). If your client validates against OpenAI's schema, patch defensively.
- **Watch the mlxrunner series** (#19991 → #19730 → #19769): memory-aware batching, snapshot compaction, and batched DFlash2 proposals are converging and should meaningfully improve multi-request throughput on unified-memory Macs and integrated CUDA GPUs once merged.

</details>

<details>
<summary><strong>LiteLLM</strong> — <a href="https://github.com/BerriAI/litellm">BerriAI/litellm</a></summary>

# LiteLLM Digest — 2026-11-29

## 1. Today's Highlights

LiteLLM is in an active release cycle across three channels: `v1.113.0-dev.2` (dev), `v1.112.0-rc.2` (RC), and `v1.111.1`/`v1.108.21` (stable/LTS), all with cosign-verified container images. The dominant engineering thread today is a large, coordinated Rust gateway effort landing native JWT authentication (JWKS/OIDC IO, `Credential::Jwt`, JWT-to-key mapping) via a dozen linked PRs from `yujonglee-berri`. On the stability side, several high-severity correctness and security-adjacent bugs drew attention, most notably a process-global Bedrock tool-name cache that leaks across tenants and a `pass_through_endpoints` header-forwarding path that can leak the proxy's `Authorization` upstream.

## 2. Releases & Breaking Changes

- **[v1.113.0-dev.2](https://github.com/BerriAI/litellm/releases)** — dev channel; cosign-verifiable image at `ghcr.io/berriai/litellm:v1.113.0-dev.2`.
- **[v1.112.0-rc.2](https://github.com/BerriAI/litellm/releases)** — release candidate.
- **[v1.111.1](https://github.com/BerriAI/litellm/releases)** — stable patch.
- **[v1.108.21 (LTS)](https://github.com/BerriAI/litellm/releases)** — LTS patch; note the `ghcr.io/berriai/litellm:lts` tag always tracks the newest LTS patch. Recommended for production fleets that want to avoid the current RC/dev churn.
- All releases require `cosign verify` against the project-releaser OIDC identity (snippet included in each release note). No config or API breaking changes were announced in this window.

## 3. New Model & Hardware Support

- **PZERO provider request** ([#38632](https://github.com/BerriAI/litellm/issues/38632)) — feature request to add PZERO as a JSON-configured OpenAI-compatible provider so `litellm.completion(model="pzero/<id>")` routes natively. Still open.
- **Vertex AI Gemini 3.7 Flash location handling** ([#37989](https://github.com/BerriAI/litellm/issues/37989)) — bug: model defaults to unsupported `us-central1`; Google only serves it in `global`, `us`, `eu`. Closed, but worth confirming your deployment region. Related docs update [#37990](https://github.com/BerriAI/litellm/issues/37990).
- **A2A protocolVersion 1.0 securitySchemes** ([PR #54948](https://github.com/BerriAI/litellm/pull/54948)) — fixes agent card formatting to the strict A2A 1.0 shape; relevant if you serve A2A agents.
- No new CUDA/ROCm/Metal/quantization backend announcements today.

## 4. Performance & Optimization

No throughput/latency benchmarks landed in this window. The most consequential optimization-adjacent work is the **Rust gateway JWT path**, which moves authentication (JWKS fetch, OIDC discovery, JWT-to-key mapping, team/model admission) out of Python into the native gateway to reduce per-request overhead:

- [#54580](https://github.com/BerriAI/litellm/pull/54580) native JWT JWKS/OIDC IO + document cache
- [#54581](https://github.com/BerriAI/litellm/pull/54581) read-only JWT-to-key mapping (`Via::MappedJwt`)
- [#54708](https://github.com/BerriAI/litellm/pull/54708), [#54844](https://github.com/BerriAI/litellm/pull/54844), [#54842](https://github.com/BerriAI/litellm/pull/54842) native team/membership/model reads
- [#54853](https://github.com/BerriAI/litellm/pull/54853), [#54856](https://github.com/BerriAI/litellm/pull/54856) native JWT serving & user signing
- [#54994](https://github.com/BerriAI/litellm/pull/54994) FIPS image built from main Dockerfile via `FLAVOR=fips`

Note the caveats: many JWT callers still fall back to Python (team spend, budget reservation not yet native), so expect a gradual rather than step-function latency improvement.

## 5. Stability & Regressions

Ranked by severity:

- **HIGH — Cross-tenant tool-name corruption (Bedrock Converse)** [#54172](https://github.com/BerriAI/litellm/issues/54172): a process-global `bedrock_tool_name_mappings` cache rewrites tool names across requests and API keys. In multi-tenant proxies this can cause wrong tool invocation. No fix PR referenced yet.
- **HIGH — Auth header leak in pass-through endpoints** [#32202](https://github.com/BerriAI/litellm/issues/32202): `pass_through_endpoints` + `forward_headers: true` forwards the proxy `Authorization` upstream (key leak) and fails to strip the `x-pass-` prefix, contradicting documented behavior. Still open.
- **MEDIUM — Spend table growth controlled by unauthenticated client** [#42689](https://github.com/BerriAI/litellm/issues/42689) (closed): every failed auth with a distinct key wrote its own spend rows to `LiteLLM_SpendLogs`/daily spend tables — a DoS-adjacent vector. Verify the fix is in your version.
- **MEDIUM — Expired UI session tokens pollute SpendLogs** [#35789](https://github.com/BerriAI/litellm/issues/35789) (closed): dashboard 401s recorded as failed LLM requests, skewing cost/usage analytics.
- **MEDIUM — `nvidia_nim` ignores `max_retries`** [#54967](https://github.com/BerriAI/litellm/issues/54967) / fix [PR #54972](https://github.com/BerriAI/litellm/pull/54972): failed NIM calls sent 3× regardless of `max_retries=0`. Fix in review.
- **MEDIUM — Router double-calls alias fallback target** [PR #54973](https://github.com/BerriAI/litellm/pull/54973): `attempted_targets` didn't record the resolved alias target, causing duplicate timeouts/429s.
- **MEDIUM — Anthropic over-billing on refusals** [PR #54722](https://github.com/BerriAI/litellm/pull/54722): refusals Anthropic doesn't bill were priced by LiteLLM, inflating spend.
- **LOW — Malformed requests reported as 500/APIConnectionError** [#47950](https://github.com/BerriAI/litellm/issues/47950): client validation failures surface as server errors and get retried.
- **LOW — InfinityError mutable default argument** [#38909](https://github.com/BerriAI/litellm/issues/38909): shared header dict across instances.
- **LOW — PostHog batch callback event loss** [#38904](https://github.com/BerriAI/litellm/issues/38904): events dropped on flush/send failure.
- **Unresolved security report** [#38889](https://github.com/BerriAI/litellm/issues/38889): researcher reports a high-impact vulnerability with no maintainer response after a month — worth tracking if you operate a public proxy.
- **Lens dashboard integration bugs** [#54592](https://github.com/BerriAI/litellm/issues/54592), [#54802](https://github.com/BerriAI/litellm/issues/54802) (both closed): bundled Lens UI called stale Lens 0.2 paths; fixed against 0.3+.

## 6. What This Means for Application Developers

- **Pin to LTS for production.** With three active release channels, use `ghcr.io/berriai/litellm:lts` (v1.108.21) unless you specifically need dev/RC features, and keep cosign verification in your CI.
- **Audit multi-tenant tool-calling on Bedrock.** If you run Bedrock Converse behind a shared proxy, [#54172](https://github.com/BerriAI/litellm/issues/54172) can cause cross-request tool-name collisions — isolate deployments or apply the mapping fix once available.
- **Re-check pass-through header config.** If you use `pass_through_endpoints` with `forward_headers: true`, validate you are not leaking the proxy's `Authorization` upstream ([#32202](https://github.com/BerriAI/litellm/issues/32202)); strip headers at your edge as a stopgap.
- **Set `max_retries` explicitly for NIM.** Until [PR #54972](https://github.com/BerriAI/litellm/pull/54972) merges, `nvidia_nim` deployments silently retry 3×; budget accordingly.
- **Watch the Rust gateway.** The JWT-native PR stack ([#54578](https://github.com/BerriAI/litellm/pull/54578)–[#54870](https://github.com/BerriAI/litellm/pull/54870)) is the direction of travel for auth performance; teams using JWT/OIDC callers should plan to test against the upcoming release.
- **Cost accuracy:** apply the Anthropic refusal-pricing fix ([#54722](https://github.com/BerriAI/litellm/pull/54722)) and expired-session logging fix ([#35789](https://github.com/BerriAI/litellm/issues/35789)) before trusting spend dashboards for chargeback.

---
*Sources: github.com/BerriAI/litellm releases, issues, and PRs as of 2026-11-29.*

</details>

<details>
<summary><strong>Unsloth</strong> — <a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></summary>

# Unsloth Digest — 2026-11-29

## 1. Today's Highlights

A large batch of QAT (quantization-aware training) correctness work landed or is in flight: merged QAT-LoRA is becoming the **default** for QAT + LoRA, and stacked PRs extend it to MoE expert stacks and fix a broken fp8-fp8 training path. Separately, a notable **AMD/unified-memory loading bug** on Ryzen 8700G + Radeon 780M was closed, and a **CUDA 13 portable llama.cpp build** was reported to silently fall back to CPU due to a missing CUDA runtime.

## 2. Releases & Breaking Changes

No new releases in the last 24h. However, several **behavioral defaults** are changing in open PRs:

- **QAT + LoRA default flip**: `qat_lora_merged = True` becomes the default, training `Q(W + s·B·A)` so the quantized export *is* the trained model ([#20218](https://github.com/unslothai/unsloth/pull/20218)). This changes export semantics for existing QAT-LoRA workflows — checkpoints will differ from prior base-only-QAT exports.
- **bitsandbytes stand-in**: ongoing work to run QLoRA without real bitsandbytes, now covering compile/CUDA-graph parity and decode paths ([#20207](https://github.com/unslothai/unsloth/pull/20207), [#20096](https://github.com/unslothai/unsloth/pull/20096)).

No migration notes required beyond verifying QAT export expectations if you pin to `qat_lora_merged`.

## 3. New Model & Hardware Support

- **MoE QAT-LoRA on packed expert stacks** (Qwen3-MoE on transformers 5) — training LoRA on `Q(W + s·B·A)` for `target_parameters` LoRA, merged onto rounded stacks ([#20238](https://github.com/unslothai/unsloth/pull/20238), stacked on [#20232](https://github.com/unslothai/unsloth/pull/20232)).
- **Studio Mac / MPS GGUF DiT**: keep diffusion-transformer weights dense on MPS where host RAM allows, avoiding per-step dequantization ([#20170](https://github.com/unslothai/unsloth/pull/20170), closed/merged-track).
- **Strata inference engine (proposal)**: optional native integration in Unsloth Studio for MoE streaming / AMD — feature request, 15 👍, not yet implemented ([#16626](https://github.com/unslothai/unsloth/issues/16626)).
- **Native Arch desktop packaging** requested (tar.gz/other) due to AppImage instability ([#20193](https://github.com/unslothai/unsloth/issues/20193)).

## 4. Performance & Optimization

- **FSDP2 QLoRA memory**: shard bitsandbytes 4-bit `absmax` alongside packed bytes, eliminating whole-`absmax` replication. Stated savings: ~1.1 GB/GPU at 70B and ~6.3 GB/GPU at 405B with double quantization (4× without) ([#20132](https://github.com/unslothai/unsloth/pull/20132), closed).
- **Decode batching for non-vLLM rollouts**: drop finished rows from the decode batch in GRPO/RLOO `generate` loops (Windows, AMD consumer, FastModel paths) ([#20211](https://github.com/unslothai/unsloth/pull/20211)).
- **Selective dequantization**: decode 2–16 rows without dequantizing the whole weight in the bnb stand-in, targeting Colab T4/L4 parity ([#20207](https://github.com/unslothai/unsloth/pull/20207)).
- **Mac diffusion throughput**: 1.2–1.7× per image, bit-identical outputs, via dense-weight retention on MPS ([#20170](https://github.com/unslothai/unsloth/pull/20170)).
- **MoE load diagnostics**: new `UNSLOTH_LOG_MOE_LOAD` per-rank view (expert-parallel rank load, dead experts) ([#20200](https://github.com/unslothai/unsloth/pull/20200)).

## 5. Stability & Regressions

Ranked by severity:

1. **fp8-fp8 QAT does not train** — `qat_scheme="fp8-fp8"` (and fp8 activations of `fp8-int4`) diverges (loss 2.0 → 14–17) on Qwen3-0.6B; a fake-quantizer gradient rounding fix is open ([#20234](https://github.com/unslothai/unsloth/pull/20234)).
2. **CUDA 13 portable llama.cpp ships without CUDA runtime** — silently runs on CPU ([#19341](https://github.com/unslothai/unsloth/issues/19341), open, 2 comments).
3. **Optimizer state corruption**: `InBackwardOptimizer.step()`/`_step_params()` leaves `_done` populated on exception, bricking subsequent backward passes with spurious `RuntimeError` ([#20106](https://github.com/unslothai/unsloth/issues/20106), open, no fix PR yet).
4. **AMD unified memory misload**: incorrect loading into unified memory on Ryzen 8700G + Radeon 780M — closed ([#19309](https://github.com/unslothai/unsloth/issues/19309)).
5. **MCP tool interference**: server-side tools override client-provided MCP tools in the OpenAI-compatible API ([#19593](https://github.com/unslothai/unsloth/issues/19593)); intermittent `missing Mcp-Param-owner` header on GitHub MCP `create_or_update_file` payloads ([#19876](https://github.com/unslothai/unsloth/issues/19876)).
6. **Test regressions on main**: torchao staging test red since #20150; fix filed ([#20236](https://github.com/unslothai/unsloth/pull/20236)).
7. **SFT truncation semantics**: pre-tokenized rows ignore `max_length` unless `padding_free=True` ([#20217](https://github.com/unslothai/unsloth/pull/20217)); default packing with `keep_end` cuts completions ([#20216](https://github.com/unslothai/unsloth/pull/20216)); MLX SFT missing EOS on plain prompt/completion rows ([#20011](https://github.com/unslothai/unsloth/pull/20011)).
8. **lora_dtype bf16 on fp16 models**: crashes or degrades training on T4/V100 ([#20239](https://github.com/unslothai/unsloth/pull/20239), open fix).
9. **Studio diffusion CUDA graph crash/NaN** on warm-home 16 GB (Qwen-Image-2.1 Turbo); re-record fix filed ([#20235](https://github.com/unslothai/unsloth/pull/20235), closed).
10. **Studio UI issues**: Xcode MCP connection failure (closed, [#20104](https://github.com/unslothai/unsloth/issues/20104)); image swap unreachable without loaded image model ([#20155](https://github.com/unslothai/unsloth/issues/20155)); WebVTT parser treats CR-delimited files as plain text (closed, [#19472](https://github.com/unslothai/unsloth/issues/19472)).

## 6. What This Means for Application Developers

- **If you ship QAT checkpoints**: expect export semantics to shift with the merged-QAT-LoRA default ([#20218](https://github.com/unslothai/unsloth/pull/20218)). Validate quantized exports against downstream eval before bumping.
- **Multi-GPU QLoRA**: FSDP2 absmax sharding ([#20132](https://github.com/unslothai/unsloth/pull/20132)) meaningfully reduces per-GPU memory at 70B/405B — relevant if you were previously OOM-constrained at higher shard counts.
- **Non-vLLM rollout throughput on Windows/AMD**: decode-batch pruning ([#20211](https://github.com/unslothai/unsloth/pull/20211)) is the main lever for GRPO/RLOO on consumer hardware.
- **AMD Windows users**: the Ryzen 8700G unified-memory bug is closed, but the CUDA 13 portable build issue ([#19341](https://github.com/unslothai/unsloth/issues/19341)) means verifying the CUDA runtime is present — otherwise you're silently on CPU.
- **Agent/MCP builders**: two open MCP bugs (server-tool precedence [#19593](https://github.com/unslothai/unsloth/issues/19593), header mismatch on large payloads [#19876](https://github.com/unslothai/unsloth/issues/19876)) warrant pinning client tool definitions and chunking large `create_or_update_file` calls until resolved.
- **Fine-tuning on MLX or pre-tokenized datasets**: three SFT correctness PRs are open ([#20011](https://github.com/unslothai/unsloth/pull/20011), [#20216](https://github.com/unslothai/unsloth/pull/20216), [#20217](https://github.com/unslothai/unsloth/pull/20217)) — audit EOS/truncation behavior if your completions sit at row ends.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*