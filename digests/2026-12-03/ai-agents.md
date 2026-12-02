# OpenClaw Ecosystem Digest 2026-12-03

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-02 16:43 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-03

## 1. Today's Overview

OpenClaw shows **very high sustained activity**: 500 issues and 500 PRs updated in the last 24 hours, with a healthy merge ratio (212 of 500 PRs merged/closed, ~42%). Two releases landed today — a stable `v2026.12.1` (3,466 commits, 3,184 PRs, 180 contributors) and a beta `v2026.12.1-beta.4` focused on gateway restart/reconnect reliability. The active issue backlog (398 open) is dominated by session-state, memory-provenance, and gateway lifecycle bugs, many carrying P0/P1 severity tags and diamond-lobster issue ratings. Overall project health is **strong on throughput but strained on stability**: recurring regressions around memory provenance, session writers, and gateway restarts suggest architectural debt in the session/memory subsystem. Maintainer attention is the bottleneck — many high-quality issues carry `clawsweeper:needs-maintainer-review`.

## 2. Releases

### v2026.12.1 (stable)
- **Scale:** 3,466 commits · 3,184 PRs · 180 contributors.
- **Notes:** Release notes and changelog contain identical content in two formats — see [docs.openclaw.ai/release](https://docs.openclaw.ai/release).

### v2026.12.1-beta.4
- **Highlights — Gateway restarts and reconnects:**
  - Accepted messages stay queued across graceful restarts.
  - Retry notices now warn when earlier work may already have run.
  - Channel turns can continue after a scheduled account reconnect.
  - PRs: [#204848](https://github.com/openclaw/openclaw/pull/204848), [#208406](https://github.com/openclaw/openclaw/pull/208406), [#208736](https://github.com/openclaw/openclaw/pull/208736) — thanks @obviy.
- **Breaking changes / migration notes:** Not explicitly documented in the release payload. Operators upgrading across 2026.11.x should be aware of ongoing **candidate-doctor legacy-main migration failures** ([#205202](https://github.com/openclaw/openclaw/issues/205202)) and **shared-state schema migration issues on macOS in-place updates** ([PR #210883](https://github.com/openclaw/openclaw/pull/210883)).

## 3. Project Progress

**Merged/closed PRs today (212 total).** Notable themes from the visible PR queue:

- **Gateway/reconnect resilience (release-driven):** queued-message persistence and channel-turn continuation after reconnect — directly shipping in beta.4.
- **Recovery & access preservation:** [PR #210598](https://github.com/openclaw/openclaw/pull/210598) (preserve expected access during recovery) and [PR #210599](https://github.com/openclaw/openclaw/pull/210599) (retained workspace ownership) — a coordinated pair targeting session recovery correctness.
- **ACP session restoration:** [PR #210641](https://github.com/openclaw/openclaw/pull/210641) restores earlier chat when reopening an attached session (closes #210629).
- **Platform polish:** iOS fixes for sidebar unpins on refresh failure ([#210372](https://github.com/openclaw/openclaw/pull/210372)), interrupted chat uploads ([#210820](https://github.com/openclaw/openclaw/pull/210820)), and avatar color consistency ([#210891](https://github.com/openclaw/openclaw/pull/210891)); Android final AAB artifact validation ([#210872](https://github.com/openclaw/openclaw/pull/210872)).
- **Memory safety:** [PR #209328](https://github.com/openclaw/openclaw/pull/209328) keeps recalled untrusted notes out of trusted memory (closes #209230) — directly addressing the largest community concern.
- **MCP OAuth:** [PR #203443](https://github.com/openclaw/openclaw/pull/203443) adds pre-registered OAuth client support for MCP servers (closes #116052).

Several old issues were closed today, including memory-provenance bootstrap exclusion ([#153426](https://github.com/openclaw/openclaw/issues/153426)), view_image base64 bloat ([#143973](https://github.com/openclaw/openclaw/issues/143973)), and memory-core-index reload deadline ([#186981](https://github.com/openclaw/openclaw/issues/186981)).

## 4. Community Hot Topics

| Rank | Item | Comments | Signal |
|---|---|---|---|
| 1 | [#191944](https://github.com/openclaw/openclaw/issues/191944) — `gateway stop`/`--force` fail on macOS (ProcessInspectionError) | 40 | UX friction, P2, multi-version persistent |
| 2 | [#150635](https://github.com/openclaw/openclaw/issues/150635) — nightly eviction starves dreaming deep-phase promotion | 33 | Session-state + data-loss, longstanding |
| 3 | [#153426](https://github.com/openclaw/openclaw/issues/153426) — `MEMORY.md`/`USER.md` silently excluded via provenance ratchet | 30 (closed) | P0, security + session-state |
| 4 | [#120385](https://github.com/openclaw/openclaw/issues/120385) — Code Mode catalog incomplete for cron/memory-flush | 28 (closed) | Session-state |
| 5 | [#203442](https://github.com/openclaw/openclaw/issues/203442) — Doctor fails on plugin deepseek source prep during update | 24 | Update blocker |
| 6 | [PR #210294](https://github.com/openclaw/openclaw/pull/210294) — remove source/test line-count limits | (XL scope) | Dev-experience policy change |

**Underlying needs:** The cluster of memory-provenance issues ([#153426](https://github.com/openclaw/openclaw/issues/153426), [#205456](https://github.com/openclaw/openclaw/issues/205456), [#209164](https://github.com/openclaw/openclaw/issues/209164)) reveals a single root pain: **untrusted labels never clear, are silently applied, and have no recovery path** — a 30-comment closed issue and a fresh 9-comment feature request (#209164) filed days apart confirm the fix may not have fully resolved user experience. Gateway lifecycle issues (#191944, #190307, #161158) point to **process management and readiness budgets being hardcoded/non-configurable**.

## 5. Bugs & Stability

Ranked by severity:

**P0 / Release-blocker:**
- [#141443](https://github.com/openclaw/openclaw/issues/141443) — Linux AppImage blank/black window on CachyOS Wayland (P0, crash-loop). **No fix PR visible.**
- [#153426](https://github.com/openclaw/openclaw/issues/153426) — Memory provenance permanently excludes curated roots (P0, security). **Closed today** — verify fix coverage against #205456/#209164.
- [#196820](https://github.com/openclaw/openclaw/issues/196820) — Control UI ~100% CPU `Element.getAnimations()` loop (P1, regression, crash-loop). **No fix PR.**

**P1:**
- [#206032](https://github.com/openclaw/openclaw/issues/206032) — Invalid background result placement marker blocks replies; gateway restart does not recover. Fix likely: [PR #210822](https://github.com/openclaw/openclaw/pull/210822) ("keep automatic resets working after a placed background result") — **directly targeted.**
- [#190307](https://github.com/openclaw/openclaw/issues/190307) — Gateway restart leaves agents permanently "degraded". **No fix PR.**
- [#196512](https://github.com/openclaw/openclaw/issues/196512) — Matrix E2EE crypto stores refused after reload/stop during startup (data-loss + message-loss). **No fix PR.**
- [#204283](https://github.com/openclaw/openclaw/issues/204283) — Discord provider never reaches client init with `commands.nativeSkills` enabled. **No fix PR.**
- [#192524](https://github.com/openclaw/openclaw/issues/192524) — Scheduled agentTurn refused for `aws-sdk` auth provider (Bedrock instance role). Has linked open PR.
- [#203442](https://github.com/openclaw/openclaw/issues/203442) — Update activation Doctor plugin failure (P1). **No fix PR.**

**P2 regressions of note:**
- [#204283](https://github.com/openclaw/openclaw/issues/204283) (Discord), [#196820](https://github.com/openclaw/openclaw/issues/196820) (Control UI), [#205202](https://github.com/openclaw/openclaw/issues/205202) (update blocker, `queueable-fix` tag present).
- [#143017](https://github.com/openclaw/openclaw/issues/143017) — prompt-cache prefix rewrites measured at 21.3M cache-write tokens — significant cost/performance regression with production wire captures.

**Assessment:** Stability load is concentrated in **session state** (writer claims, admission, rotation) and **update/migration paths**. Several fixes are in flight (#210822, #210883, #210598) but the P0s (#141443, #196820) lack visible remediation.

## 6. Feature Requests & Roadmap Signals

| Feature | Issue | Likelihood in next release |
|---|---|---|
| MCP Events consumption → agent run per event | [#166586](https://github.com/openclaw/openclaw/issues/166586) | Medium — aligns with MCP OAuth work (#203443) |
| WhatsApp progress drafts (edit own messages) | [#189815](https://github.com/openclaw/openclaw/issues/189815) | Medium — parity gap vs. Discord/Telegram/Slack |
| Voice-call language setting (non-English) | [#164965](https://github.com/openclaw/openclaw/issues/164965) | Medium — narrow scope, clear spec |
| Teams SharePoint site dynamic resolution | [#136271](https://github.com/openclaw/openclaw/issues/136271) | Low-Medium — enterprise ask |
| Expose auth profile in usage footer | [#169428](https://github.com/openclaw/openclaw/issues/169428) | Medium — small, well-defined |
| Memory provenance redesign ("not fit for use") | [#209164](https://github.com/openclaw/openclaw/issues/209164) | **High** — directly tied to #209328 PR and recent #153426 closure |
| Cron automation auto-recovery on account return | [PR #210871](https://github.com/openclaw/openclaw/pull/210871) | **High** — PR open today |

**Prediction:** The **memory provenance remediation** (recovery path + trust-clear mechanism) is the most likely headline feature in the next minor release, given multiple overlapping issues, an open fix PR, and a same-week feature request escalating it from bug to design gap.

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Silent, irreversible state changes** are the dominant theme: memory provenance flags that "never clear on their own. Nobody is told, there is no CLI, no doctor, no way out" ([#209164](https://github.com/openclaw/openclaw/issues/209164)).
- **Update fragility:** Multiple users blocked upgrading (11.9→11.10, 11.4→11.5, macOS in-place app updates) with "client credentials need recovery" and legacy-session-store errors ([#205202](https://github.com/openclaw/openclaw/issues/205202), [PR #210883](https://github.com/openclaw/openclaw/pull/210883)).
- **Diagnosability:** Users repeatedly note errors surface only as generic strings (`The CLI command failed.`, `⚠️ 🛠️ Exec failed`) while the real remedy is hidden ([PR #204381](https://github.com/openclaw/openclaw/pull/204381), [#167609](https://github.com/openclaw/openclaw/issues/167609)).
- **Process control:** Hardcoded 60s readiness budgets and non-inspectable process ancestry frustrate operators on cold starts ([#161158](https://github.com/openclaw/openclaw/issues/161158), [#191944](https://github.com/openclaw/openclaw/issues/191944)).

**Positive signals:** High-quality, reproducible bug reports (wire captures, `VACUUM INTO` schema dumps, token-cost measurements) indicate a technically engaged user base. The volume of same-day fix PRs responsive to filed issues (e.g., #210822, #210871) shows maintainers are listening — the gap is **shipping** fixes, not acknowledging them.

**Use cases observed:** Discord/Telegram/Matrix-heavy multi-channel deployments, cron/scheduled automations, ACP delegation, Bedrock/AWS-auth enterprise setups, iOS/Android native clients, local model services.

## 8. Backlog Watch — Needs Maintainer Attention

Prioritized by age × severity × stagnation:

1. **P0, no fix PR:** [#141443](https://github.com/openclaw/openclaw/issues/141443) — Linux AppImage Wayland blank window (since 2026-09-07; ~87 days). *Highest-priority unremediated release-blocker.*
2. **P1, no fix PR, no live repro:** [#190307](https://github.com/openclaw/openclaw/issues/190307) — agents permanently degraded after restart (16 comments, since 2026-11-01).
3. **P1, data-loss:** [#196512](https://github.com/openclaw/openclaw/issues/196512) — Matrix E2EE store refusal (since 2026-11-10).
4. **Diamond-lobster, needs-product-decision, stale:** [#112638](https://github.com/openclaw/openclaw/issues/112638) — `session.maintenance` enforce mode does not bound the store; thread/channel entries exempt from all reclaim (since 2026-07-22). **Architectural; blocks reliable storage budgeting.**
5. **Diamond-lobster, stale:** [#143017](https://github.com/openclaw/openclaw/issues/143017) — 21.3M cache-write token regression (since 2026-09-09); cost impact at scale.
6. **Stale, needs-product-decision:** [#136271](https://github.com/openclaw/openclaw/issues/136271) (Teams SharePoint, 14 comments) and [#130257](https://github.com/openclaw/openclaw/issues/130257) (unattributable delegated ACP spend, $14.14 child vs. $0.04 parent) — the latter is a **cost-accounting correctness** issue worth escalating.
7. **Stale cluster:** [#167609](https://github.com/openclaw/openclaw/issues/167609), [#160494](https://github.com/openclaw/openclaw/issues/160494), [#160719](https://github.com/openclaw/openclaw/issues/160719) — all session-state, all `diamond lobster`, all awaiting maintainer review for weeks.

**Recommendation:** The session-state/memory cluster (roughly #112638, #143017, #150635, #160494, #160719, #167609, #190307, #196512, #209164) is a coherent subsystem-level workstream deserving a dedicated maintainer triage pass — piecemeal fixes risk reintroducing the "silent, irreversible" failure mode users consistently report.

---
*Sources: GitHub OpenClaw repository activity, 2026-12-02 → 2026-12-03. Comment counts and 👍 as of data snapshot.*

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report
## Personal AI Assistant / Agent Open-Source Ecosystem
**Date: 2026-12-03** | Projects: OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape in late 2026 is **simultaneously maturing and fragmenting**. The five tracked projects span a wide maturity spectrum — from OpenClaw's high-throughput reference implementation (3,184 PRs in a single release) to IronClaw's dormancy and QwenPaw's early-stage maintenance velocity — yet they converge on a strikingly consistent set of hard problems: **session-state durability, memory provenance, process lifecycle management, and trust/security boundaries around autonomous behavior**. A second consensus is emerging around **architectural debt in session/memory subsystems**: OpenClaw, Hermes, and ZeroClaw all show regressions clustered in the same code paths, suggesting the industry collectively under-invested in durable state contracts while racing to ship features. Meanwhile, ZeroClaw's coordinated v1.0 refactor (durable session event contract + kernel extraction) and Hermes' 109-comment doc-chain RFC signal that the ecosystem is entering a **consolidation phase**, where reliability and governance — not raw capability — become the differentiators.

---

## 2. Activity Comparison

| Project | Issues Updated (24h) | PRs Updated (24h) | Merge Rate (24h) | Release Status | Health Score* | Phase |
|---|---|---|---|---|---|---|
| **OpenClaw** | 500 (398 open) | 500 | 42% (212 merged) | ✅ `v2026.12.1` stable + `beta.4` | **8.5 / 10** | High-throughput, stability-strained |
| **Hermes Agent** | 50 | 50 | 44% (22 merged) | ✅ `v0.23.6` patch (586 PRs rolled up) | **8.0 / 10** | Ecosystem growth, stabilization |
| **ZeroClaw** | 39 (24 open) | 50 (47 open) | **6%** (3 merged) | ❌ None (v0.9.0 baseline) | **6.5 / 10** | Architecture-heavy, review-constrained |
| **QwenPaw** | 16 (13 open) | 36 (32 open) | 11% (4 merged) | ❌ None (`v2.3.0.post1`) | **6.0 / 10** | Active, review-constrained |
| **IronClaw** | 0 | 0 | — | ❌ None | **N/A** | Dormant |

*Health score is a composite of throughput, merge ratio, release cadence, P0/P1 backlog severity, and review responsiveness. Not a project-official metric.*

**Key observations:**
- **Throughput tier:** OpenClaw (10× peers) > Hermes ≈ ZeroClaw > QwenPaw >> IronClaw.
- **Merge efficiency:** OpenClaw and Hermes sustain healthy ~42–44% merge ratios; ZeroClaw (6%) and QwenPaw (11%) are **review-bottlenecked** — a leading indicator of maintainer fatigue.
- **Release discipline:** Only OpenClaw and Hermes shipped in the window; ZeroClaw and QwenPaw have accumulated open PR backlogs that risk bit-rot.

---

## 3. OpenClaw's Position

### Advantages vs. peers
| Dimension | OpenClaw | Nearest Peer | Gap |
|---|---|---|---|
| Release scale | 3,466 commits / 3,184 PRs / 180 contributors | Hermes ~586 PRs/window | **~5× larger** |
| Daily issue volume | 500 | 50 (Hermes) | **10×** |
| Multi-channel maturity | Discord, Telegram, Matrix, Slack, WhatsApp, iOS, Android | Hermes: desktop-centric | Broader surface |
| Enterprise auth | Bedrock, AWS, MCP OAuth | ZeroClaw: scoped HTTP creds (stalled) | More production-ready |

### Technical approach differences
- **Monolithic gateway architecture** vs. ZeroClaw's emerging **kernel/event-contract separation** and Hermes' **plugin-catalog model**.
- OpenClaw optimizes for **breadth** (channels, providers, platforms); ZeroClaw optimizes for **architectural correctness** (durable session events, taint/egress security model); Hermes optimizes for **extensibility** (community plugin ecosystem).

### Community size comparison
OpenClaw's 180 contributors and 500-issue day dwarfs peers by an order of magnitude. However, this scale **amplifies disciplin problems**: recurring regressions (#153426, #205456, #209164) show fix propagation lagging issue discovery. OpenClaw is the ecosystem's de facto reference — but its **session/memory subsystem debt is now a shared industry lesson**, echoed in Hermes' compression-reset bugs and ZeroClaw's session-event refactor.

**Verdict:** OpenClaw leads on **adoption and surface area**, but its stability trajectory is a cautionary tale — **scale without architectural consolidation produces compounding regressions** that smaller, more deliberate projects (ZeroClaw) are now actively avoiding.

---

## 4. Shared Technical Focus Areas

Four cross-cutting requirements emerge from independent community feedback:

### 4.1 Session-State Durability & Correctness
- **OpenClaw:** Gateway restarts leave agents "degraded" (#190307); session-writer claim bugs; pending session event contract work.
- **Hermes:** Compression auto-reset strands long-lived chats (#149057); renderer/gateway disagree on session state (#133770, #162981).
- **ZeroClaw:** Durable session event contract + SQLite storage stack (#12916–#12928) — the **most explicit architectural response**.
- **Shared need:** A **durable, replayable session contract** independent of the transport/renderer layer.

### 4.2 Memory Provenance & Trust Boundaries
- **OpenClaw:** `MEMORY.md`/`USER.md` silently excluded via provenance ratchet (#153426); no recovery path (#209164, "not fit for use").
- **Hermes:** Doc-chain substrate RFC (#143379, 109 comments) demanding provenance-preserving memory across compression.
- **ZeroClaw:** Cross-agent memory leak (#11912); untrusted-content guardrail RFC (#12842).
- **Shared need:** **Explicit, inspectable, reversible trust labels** on memory — silent irreversibility is the #1 user-reported trust-killer.

### 4.3 Process Lifecycle & Resource Control
- **OpenClaw:** Hardcoded 60s readiness budgets (#161158); macOS process inspection failures (#191944); cache-write token regression (#143017).
- **Hermes:** Kanban orphaned process groups (#80280); Android/Electron desktop state races.
- **QwenPaw:** Subagent toolkit ContextVar leak (#8954) — breaks Code Mode entirely.
- **Shared need:** **Configurable, inspectable process supervision** with clear failure diagnostics.

### 4.4 Silent Failure & Diagnosability
- **OpenClaw:** Generic `The CLI command failed.` errors hiding real remedies (#167609).
- **ZeroClaw:** SOP.toml silently dropped, `validate` reports success (#9786, #9901); autonomous skill creation never firing (#12655).
- **QwenPaw:** Falsy-value handling (`or` defaults swallowing `0`, #9015); silent provider whitelist mismatch (#9002).
- **Shared need:** **Fail-loud contracts** — validation must reflect actual runtime behavior.

---

## 5. Differentiation Analysis

| Axis | OpenClaw | Hermes | ZeroClaw | QwenPaw | IronClaw |
|---|---|---|---|---|---|
| **Primary focus** | Multi-channel breadth | Plugin ecosystem + desktop | v1.0 architecture | Console UX + Chinese market | (unknown) |
| **Target users** | Operators, multi-platform | Extenders, self-hosters | Security-conscious enterprises | Domestic (CN) + IM-heavy | — |
| **Architecture** | Monolithic gateway | Plugin catalog, Electron desktop | Kernel/event-contract split | AgentScope-based, Code Mode | — |
| **Security posture** | Reactive (fix-driven) | RFC-driven | **Proactive (taint/egress)** | Emerging | — |
| **Release cadence** | Weekly stable + beta | Patch rollups → minor | None (pre-v1.0) | None (post-patch) | — |
| **Distinctive bet** | Channel parity | Extensibility | Durable session events | Enterprise upstreaming | — |

**Striking contrast:** ZeroClaw is the only project where **security and session architecture are being redesigned proactively** (RFC #12842, #12916 stack) rather than patched reactively. OpenClaw, despite its scale, exhibits the **classic "fast-shipping monolith" pattern** — high capability, accumulating debt. Hermes occupies a pragmatic middle: mature plugin ecosystem, recurring desktop-state bugs. QwenPaw is functionally respected but UX-criticized ("disaster-level" UI, #8817).

---

## 6. Community Momentum & Maturity

### Activity tiers
| Tier | Projects | Characteristics |
|---|---|---|
| **T1 — High volume** | OpenClaw | 500 issues/PRs daily; scale-driven; stability risk |
| **T2 — Healthy mid** | Hermes | 50/50; strong merge ratio; ecosystem momentum |
| **T3 — Deliberate** | ZeroClaw | Review-constrained but **architecturally ambitious** |
| **T4 — Early/stalled** | QwenPaw | Active contributors, slow merges |
| **T5 — Dormant** | IronClaw | No activity |

### Iterating rapidly
- **OpenClaw** — fastest feature velocity, but **regression-prone**.
- **Hermes** — plugin catalog expanding fastest; core batching into v0.24.0.

### Stabilizing / consolidating
- **ZeroClaw** — deliberately slowing merges to land v1.0 architecture (correct trade-off).
- **Hermes** — approaching structural fix window (v0.24.0 curated notes).

### At risk
- **QwenPaw** — 32 open PRs vs. 4 merges signals **contributor fatigue risk**; enterprise adopter (#8959) blocked on governance.
- **IronClaw** — no momentum signal; treat as inactive.

---

## 7. Trend Signals

Extracted from cross-project community feedback — actionable for AI agent developers:

### 7.1 Memory provenance is the new "auth" — treat it as a first-class subsystem
Three of five projects (OpenClaw, Hermes, ZeroClaw) independently surface memory-trust issues. **Design implication:** Ship an explicit provenance API (label, inspect, clear, recover) *before* memory features, not after. Silent irreversibility erodes trust faster than missing features.

### 7.2 Durable session contracts are the ecosystem's architectural frontier
ZeroClaw's SQLite session-event stack, Hermes' compression-reset fix, and OpenClaw's gateway-restart work all point the same direction: **transport-independent, replayable session state**. Developers building new agents should adopt an **event-sourced session model** from day one.

### 7.3 Fail-loud is a competitive moat
Every project's top complaint is **silent failure** (SOP validation, provenance ratchet, provider whitelists). The market rewards **diagnostic transparency** — users will pay (in adoption and contribution) for systems that explain *what went wrong and how to fix it*.

### 7.4 Security posture is differentiating; reactive patching is not enough
ZeroClaw's taint/sink/egress RFC (#12842) and MCP env-leak (#12143) vs. OpenClaw's reactive memory-provenance patches illustrate a split: **proactive security architecture** (ZeroClaw) vs. **reactive remediation** (OpenClaw). For enterprise adoption, the former wins.

### 7.5 Multi-account / multi-tenant is an emerging requirement
Hermes (#54011 per-credential `base_url`), ZeroClaw (#12408 scoped HTTP creds), and OpenClaw (MCP OAuth #203443) all address **credential scoping**. Agent frameworks should assume **N accounts per provider** in their credential model.

### 7.6 Autonomy primitives — deliberate silence is a feature
ZeroClaw's #8410 ("intentional no-reply") is a signal: as agents move into **notification/assistant roles**, the ability to *correctly do nothing* becomes a core UX primitive, not an edge case.

### 7.7 Review capacity is the ecosystem's binding constraint
ZeroClaw (6% merge rate), QwenPaw (11%), and even OpenClaw's `needs-maintainer-review` tags reveal a **structural maintainer bottleneck**. Tooling — not just contributors — is the ecosystem's next unlock (cf. ZeroClaw's RFC #12818 "verified approvals" fast lane).

---

**Bottom line for decision-makers:** The ecosystem is transitioning from *capability races* to *reliability and governance races*. OpenClaw owns scale; Hermes owns extensibility; ZeroClaw is building the **architectural foundation** the others will eventually need. Developers choosing a framework should weight **session/memory architecture and security posture** over feature count — the former determines long-term total cost of ownership, and evidence from late 2026 suggests most projects under-indexed on it.

*Data source: GitHub activity snapshots for 2026-12-03 across all five repositories. All figures reflect the prior 24-hour window unless otherwise noted.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date: 2026-12-03** | Repository: [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent shows **very high activity** with 50 issues and 50 PRs updated in the last 24 hours, plus a patch release (v0.23.6) rolling up ~586 PRs since v0.23.5. The project is in a **stabilization phase**: most merged/closed PRs today are plugin-catalog entries (community ecosystem growth), while the issue tracker is dominated by stability work around **sessions, desktop UI state, and SQLite persistence performance**. Notably, one of the highest-comment issues of the day is a large-scale security/compression RFC (#143379, 109 comments), signaling active architectural debate. Overall project health is **strong but strained** — high velocity with a visible backlog of P2 desktop/session bugs that recur across releases.

---

## 2. Releases

### v0.23.6 (December 1, 2026) — Patch Release
- **Nature:** Rollup release aggregating ~586 PRs merged since v0.23.5, shipped to the GitHub release (CLI + installers), Microsoft Store app, Docker, and Hermes Cloud.
- **Breaking changes:** None documented.
- **Migration notes:** None required — patch-level tag. Full curated notes are deferred to **v0.24.0**, so users should expect the detailed changelog with the next minor release.
- **Implication:** This is a packaging/distribution stabilization tag rather than a feature release; no action needed beyond a standard update.

---

## 3. Project Progress

22 PRs were merged/closed today (of 50 updated). The dominant theme is **plugin-catalog ecosystem expansion**, with a smaller set of core fixes:

**Plugin catalog additions/updates (majority of closures):**
- [PR #162123](https://github.com/NousResearch/hermes-agent/pull/162123) — `offline-info` plugin: local GNU Info manual search, fully offline
- [PR #162261](https://github.com/NousResearch/hermes-agent/pull/162261) — `tekyous` interactive tech-stack builder (Agent Plugins v1 package)
- [PR #161985](https://github.com/NousResearch/hermes-agent/pull/161985) — `checkpoint-resume` 0.2.2: re-arms working-status digest after context compaction
- [PR #161949](https://github.com/NousResearch/hermes-agent/pull/161949) — `Fintan`: sends skills to a locally-running self-learning model
- [PR #161626](https://github.com/NousResearch/hermes-agent/pull/161626) — `assetfeed` plugin (web/MCP/vision tools)
- [PR #161309](https://github.com/NousResearch/hermes-agent/pull/161309) — `uniichat-recall` community memory provider (addressed prior review feedback from #153629)
- [PR #162060](https://github.com/NousResearch/hermes-agent/pull/162060) — `ha-sidebar-navigator` 0.9.3: **fixes a session-row React crash** (hook-count change on open)
- [PR #160560](https://github.com/NousResearch/hermes-agent/pull/160560) — `home-dashboard` 1.10.4: closes three review items (confined attach behavior)
- [PR #158996](https://github.com/NousResearch/hermes-agent/pull/158996) — `hermes-tingle` 0.9.22: addresses Cron-trigger catalog review finding
- [PR #149142](https://github.com/NousResearch/hermes-agent/pull/149142) — three bundled entries: `agentmail-frontdoor`, `odoo-prod-guard`, `fleet-memory`
- Others: `modular` 0.1.2 (#162061), `chime-scheduler` 1.2.0 (#161999), `Titan Memory` 0.2.0 (#161208), `playbox-witness` (#153141)

**Core/infra:**
- [PR #162989](https://github.com/NousResearch/hermes-agent/pull/162989) — auto-fix lint/formatting bot merge (CI hygiene)

**Takeaway:** Today's throughput was ecosystem-heavy. Core agent work (per the release note, 586 PRs in the window) is being batched into v0.24.0 rather than landing visibly day-by-day.

---

## 4. Community Hot Topics

| Rank | Item | Comments | Signal |
|---|---|---|---|
| 1 | [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) — RFC: Doc-Chain Substrate Network (read/governance/compaction) | **109** | Architectural debate on durable records surviving context compression with provenance intact |
| 2 | [#133770](https://github.com/NousResearch/hermes-agent/issues/133770) — Desktop batch clarify card mounted twice | 8 | Persistent UI duplication bug surviving restart |
| 3 | [#149057](https://github.com/NousResearch/hermes-agent/issues/149057) — compression timeout auto-reset strands long-lived bot chats | 8 | Session-lineage SQL walks only `compression`, not `session_reset` boundaries |
| 4 | [#80280](https://github.com/NousResearch/hermes-agent/issues/80280) — Kanban timed-out workers leave descendant process groups alive *(closed)* | 7 | Process-group lifetime safety violation |
| 5 | [#54011](https://github.com/NousResearch/hermes-agent/issues/54011) — Per-credential `base_url` override in credential pools | 6 | Multi-account same-provider rotation (e.g., Cloudflare Workers AI) |

**Underlying needs:**
- **#143379** reflects a deep concern: users want the agent's **memory/record layer to be trustworthy across compressions** — provenance-preserving, re-readable, and governable. This is the single largest community discussion and likely shapes the memory roadmap.
- **#133770 / #149057** cluster around **session-state correctness in the desktop** — the UI and the persistence layer disagree, which erodes trust in long-running chats.
- **#80280 / #77862** show a recurring **process-lifecycle management** gap in the Kanban dispatcher (signaling PID vs. process group).
- **#54011** is a practical multi-tenant/rotation need for provider endpoints that differ per account, not just per key.

---

## 5. Bugs & Stability

**P1 — High severity:**
- [#149057](https://github.com/NousResearch/hermes-agent/issues/149057) — `context_compression_timeout` auto-reset strands long-lived bot chats; `_CHAIN_STEP_SQL` fails to walk `session_reset` boundaries accepted by `validate_local_lineage`. *No fix PR identified today; open with 8 comments.*

**P2 — Notable:**
- [#133770](https://github.com/NousResearch/hermes-agent/issues/133770) — Desktop batch clarify card rendered twice; persists across restart and answering (storage is clean — UI-layer duplication).
- [#147996](https://github.com/NousResearch/hermes-agent/issues/147996) — `[SILENT]` reply to background-process notification shown as a user-visible message in Desktop (gateway suppresses correctly; desktop renderer does not).
- [#156029](https://github.com/NousResearch/hermes-agent/issues/156029) — Desktop unsent new-chat draft orphaned by key rotation, then pruned as dead session — **potential data loss**.
- [#161509](https://github.com/NousResearch/hermes-agent/issues/161509) — Desktop interrupt RPC races: stale result can clear another chat's busy state or hide a continuing answer.
- [#159855](https://github.com/NousResearch/hermes-agent/issues/159855) — Slash command in fresh chat loses entire composer draft when submission-destination guard refuses it.
- [#162981](https://github.com/NousResearch/hermes-agent/issues/162981) — **Group-room pane loses room binding after reconnect; composer silently targets last private chat** — message misrouting, privacy-adjacent.
- [#162979](https://github.com/NousResearch/hermes-agent/issues/162979) — Local skins lose `customCSS` on boot path (custom skin styling inert).
- [#162830](https://github.com/NousResearch/hermes-agent/issues/162830) — Responses-API reasoning content dropped when `summary: []` and text is in `content[].text`.
- [#162946](https://github.com/NousResearch/hermes-agent/issues/162946) — Terminal `&` background guard false-positive on `&` inside quoted heredoc bodies.

**P3/P4:**
- [#141434](https://github.com/NousResearch/hermes-agent/issues/141434) — Session colour override doesn't repaint (React Compiler memoizes `sessionColorFor`).
- [#137752](https://github.com/NousResearch/hermes-agent/issues/137752) — ACP adapter never emits compaction status to GUI clients.
- [#54510](https://github.com/NousResearch/hermes-agent/issues/54510) — `kanban_create` rejects missing assignee even with `triage=true`; **a fix-adjacent duplicate was closed today** — [#162954](https://github.com/NousResearch/hermes-agent/issues/162954) (CLOSED, 2026-12-02), suggesting a fix landed or was consolidated.

**Closed fixes today:**
- [#80280](https://github.com/NousResearch/hermes-agent/issues/80280) (Kanban orphaned process groups) — CLOSED
- [#155093](https://github.com/NousResearch/hermes-agent/issues/155093) / [#152507](https://github.com/NousResearch/hermes-agent/issues/152507) (local-lineage receipt re-parsing perf) — CLOSED, though **a new boot-path variant was filed today**: [#162953](https://github.com/NousResearch/hermes-agent/issues/162953) — the fix did not cover gateway boot receipt scanning.

**Theme:** Desktop/session-state bugs dominate P2 reports, and several exhibit the same root pattern — **renderer and gateway disagree on session-scoped state**. The local-policy receipt parsing performance issue is **recurring across code paths** (listing → boot → index needs, see [#160218](https://github.com/NousResearch/hermes-agent/issues/160218)).

---

## 6. Feature Requests & Roadmap Signals

**Likely near-term (fixes already in motion / high traction):**
- **MCP server editing in the dashboard** ([#160914](https://github.com/NousResearch/hermes-agent/issues/160914)) — small, well-scoped UI addition; strong candidate for v0.24.x.
- **Credential pool `base_url` override** ([#54011](https://github.com/NousResearch/hermes-agent/issues/54011)) — provider-layer refactor tracker [#144268](https://github.com/NousResearch/hermes-agent/issues/144268) explicitly targets provider hooks; this lands naturally with that work.
- **`cronjob` full prompt exposure for sandboxed agents** ([#18374](https://github.com/NousResearch/hermes-agent/issues/18374), 6 👍) — highest-reaction feature request; low-risk API addition.

**Medium-term:**
- **Dashboard custom domain + Tailscale simultaneously** ([#158162](https://github.com/NousResearch/hermes-agent/issues/158162)) — real deployment need (Cloudflare Tunnel + Tailscale Serve).
- **`hermes doctor` `doctor.ignore` config** ([#17956](https://github.com/NousResearch/hermes-agent/issues/17956), 3 👍) — quality-of-life for long-term users drowning in opt-out warnings.
- **Per-profile role-map/role-tools capability gating in gateway runtime** ([#26085](https://github.com/NousResearch/hermes-agent/issues/26085)) — security-adjacent; files exist but aren't consumed.

**Longer-horizon / design-dependent:**
- Desktop custom background/wallpaper ([#57848](https://github.com/NousResearch/hermes-agent/issues/57848)) and **theme-supplied accent slots** ([#162982](https://github.com/NousResearch/hermes-agent/issues/162982), filed today) — personalization track, tied to pending accent-picker persistence (#91107).
- The **doc-chain substrate RFC** ([#143379](https://github.com/NousResearch/hermes-agent/issues/143379)) is a roadmap-level conversation that could define Hermes' memory durability story for v0.25+.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction signals):**
- **Session/draft data loss in Desktop** — orphaned drafts (#156029), lost composer text on refused slash commands (#159855), misrouted group-room messages (#162981). Users are losing work or sending messages to the wrong context — the most serious satisfaction risk.
- **Duplicated/stale UI state** — double-mounted clarify cards (#133770), memoized colors not repainting (#141434), `[SILENT]` leaking as a message (#147996): perceived as "the UI lies about what the agent is doing."
- **Long-session reliability** — compression auto-reset stranding chats (#149057) undermines the core promise of persistent assistants.
- **Performance on large state stores** — recurring complaint that receipt JSON parsing runs on hot paths (listing, boot) — power users with long histories feel it.

**Positive/constructive:**
- Vibrant **plugin ecosystem contributions** — many owner-submitted catalog PRs (offline-info, tekyous, Fintan, checkpoint-resume, assetfeed, fleet-memory) show users building on Hermes and wanting first-class discoverability.
- Constructive RFC culture: even a 100+ comment design debate is structured and proposal-driven.
- Multi-account / self-hosted deployment scenarios (Cloudflare, Tailscale, local models) indicate adoption by technically sophisticated users running real infrastructure.

---

## 8. Backlog Watch

Long-lived or under-attended items needing maintainer attention:

| Item | Age | Why it matters |
|---|---|---|
| [#18374](https://github.com/NousResearch/hermes-agent/issues/18374) — `cronjob` include\_prompt | Since 2026-05-01 (**~7 months**), 6 👍 | Top-reacted feature request, still open; small surface area |
| [#26085](https://github.com/NousResearch/hermes-agent/issues/26085) — role-map/role-tools not consumed by gateway | Since 2026-05-15 (~6.5 months) | **Capability gating/security gap**; config exists but is silently inert |
| [#54011](https://github.com/NousResearch/hermes-agent/issues/54011) — per-credential base\_url | Since 2026-06-28 (~5 months) | Blocks legitimate multi-account provider use |
| [#17956](https://github.com/NousResearch/hermes-agent/issues/17956) — `doctor.ignore` | Since 2026-04-30 (**~7 months**) | Trivial to implement; chronic noise for long-term users |
| [#143379](https://github.com/NousResearch/hermes-agent/issues/143379) — Doc-chain RFC | Since 2026-10-23, **109 comments** | Needs an explicit maintainer decision/roadmap answer to avoid design churn |
| [#80280](https://github.com/NousResearch/hermes-agent/issues/80280) & [#77862](https://github.com/NousResearch/hermes-agent/issues/77862) — Kanban process-group termination | Aug 2026; one closed today | **Verify the fix covers both** (they describe the same defect via different code paths) |
| [#137752](https://github.com/NousResearch/hermes-agent/issues/137752) — ACP compaction updates | Since 2026-10-13 | Third-party GUI clients (Zed, Patchbay) are blind to compaction; ecosystem integration risk |

**Health verdict:** Strong contributor momentum and a healthy release cadence; the main risks are (a) a **cluster of Desktop session-state correctness bugs** that erode user trust faster than catalog growth can offset, and (b) **recurring performance fixes that patch one code path at a time** instead of addressing the local-policy receipt schema/indexing holistically. The v0.24.0 curated notes should be watched as the moment these structural items are addressed.

*Data source: GitHub activity snapshot for 2026-12-03; counts reflect items updated in the prior 24h. All links point to the NousResearch/hermes-agent repository.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-03

## 1. Today's Overview

QwenPaw shows **high-velocity maintenance activity** with 16 issues and 36 PRs updated in the last 24 hours, though no new releases were cut. The issue mix is heavily bug-focused: 13 of 16 issues remain open, with several fresh regressions reported on 2026-12-02 (issues #9014–#9026) suggesting active testing of the recent `v2.3.0.post1` line. PR throughput is strong with 32 open PRs, but only 4 were merged/closed today — indicating a growing review backlog relative to merge rate. The community is engaged on both stability (subagent toolkit leaks, plugin hot-reload) and strategic direction (enterprise upstreaming, WebRouter integration, UI/UX overhaul). Overall project health is **active but review-constrained**: contributor supply outpaces maintainer merge capacity.

## 2. Releases

**No new releases in the last 24 hours.** The most recent baseline referenced by users is `v2.3.0.post1` (issue #9014) and `v2.2.2.post1` (issue #8959). No changelog, breaking changes, or migration notes to report.

## 3. Project Progress

**Merged/Closed PRs today (4):**
- [#7937 [CLOSED] fix(workspace): stop prefix-matching the workspace root when validating zip uploads](https://github.com/agentscope-ai/QwenPaw/pull/7937) — Security-adjacent path traversal fix; `startswith` replaced with proper path-boundary validation. A long-running PR (opened 2026-09-22) finally closed.
- Additional 3 closed PRs not surfaced in the top-20 listing.

**Issues closed today (3):**
- [#9017 [CLOSED] 会话区会重合 (chat panels overlap)](https://github.com/agentscope-ai/QwenPaw/issues/9017)
- [#9018 [CLOSED] duplicate of #9017](https://github.com/agentscope-ai/QwenPaw/issues/9018)
- [#9014 [CLOSED] 模型输出超长文本/表格时右侧文字遮挡](https://github.com/agentscope-ai/QwenPaw/issues/9014) — with a corresponding fix PR [#9023](https://github.com/agentscope-ai/QwenPaw/pull/9023) addressing markdown table row inflation.

**Features advancing (open PRs):**
- Console/UX: [#8648 local engine + GPU + auto-update controls](https://github.com/agentscope-ai/QwenPaw/pull/8648), [#9010 code highlighting in previews](https://github.com/agentscope-ai/QwenPaw/pull/9010), [#9008 hourly memory schedule preset](https://github.com/agentscope-ai/QwenPaw/pull/9008), [#9012 private admin notes](https://github.com/agentscope-ai/QwenPaw/pull/9012)
- Runtime/i18n: [#9009 Chinese localization of protected execution contract](https://github.com/agentscope-ai/QwenPaw/pull/9009)
- Provider fixes: [#9021 Aliyun Token Plan decision provider](https://github.com/agentscope-ai/QwenPaw/pull/9021), [#8974 `max_input_tokens` discovery](https://github.com/agentscope-ai/QwenPaw/pull/8974), [#8825 fallback to global default when run-config provider disabled](https://github.com/agentscope-ai/QwenPaw/pull/8825)

## 4. Community Hot Topics

| Item | Comments | Signal |
|---|---|---|
| [#8954 Subagent leaks parent `_execution_toolkit` → `ToolNotFoundError`](https://github.com/agentscope-ai/QwenPaw/issues/8954) | 8 | **Highest engagement.** Core architecture bug in Code Mode subagent spawning; ContextVar inheritance is broken. |
| [#8959 企业版 Platform-Worker 技术评审/上游整合建议](https://github.com/agentscope-ai/QwenPaw/issues/8959) | 4 (+1 👍) | Enterprise fork wants to upstream; strategic governance question. |
| [#7945 希望增加 @所有人/@ALL 过滤能力](https://github.com/agentscope-ai/QwenPaw/issues/7945) | 3 | IM noise filtering — long-standing (since Sept), still unaddressed. |
| [#9005 Plugin hot-reload breaks tools for rest of turn](https://github.com/agentscope-ai/QwenPaw/issues/9005) | 3 | Plugin lifecycle regression, generation-counter bug. |
| [#8802 连续调用 MCP 后上下文超限中断](https://github.com/agentscope-ai/QwenPaw/issues/8802) | 2 | Context-length exhaustion under multi-MCP-tool workloads. |

**Underlying needs:** Users are pushing on three fronts — (a) **agent runtime correctness** (subagent isolation, plugin lifecycle, context budgeting), (b) **enterprise integration pathways** (upstreaming a production fork), and (c) **noise reduction in IM channels**. The enterprise review thread is notable: a deployed production fork requesting architectural guidance signals QwenPaw is being adopted beyond hobbyist use.

## 5. Bugs & Stability

Ranked by severity:

1. **CRITICAL — [#8954 Subagent toolkit leak](https://github.com/agentscope-ai/QwenPaw/issues/8954)**: Child sessions inherit parent's `_execution_toolkit` ContextVar; every `run_code` fails with `ToolNotFoundError`. Breaks subagent spawning entirely in Code Mode. No fix PR visible yet.
2. **HIGH — [#8802 MCP context-length exhaustion](https://github.com/agentscope-ai/QwenPaw/issues/8802)**: 20 successful MCP calls in one turn then `MODEL_CONTEXT_LENGTH_EXCEEDED` abort. Related to #8312. No fix PR.
3. **HIGH — [#9005 Plugin hot-reload invalidates tools mid-turn](https://github.com/agentscope-ai/QwenPaw/issues/9005)**: "generation 29 is no longer active" — tools unusable until next turn. No fix PR.
4. **MEDIUM — [#9002 Decision-model provider whitelist mismatch](https://github.com/agentscope-ai/QwenPaw/issues/9002)**: UI accepts any provider; resolver hard-whitelists `{typesafe, qwenpaw-local}`, causing silent fail-closed approvals. **Fix PR exists: [#9021](https://github.com/agentscope-ai/QwenPaw/pull/9021)**.
5. **MEDIUM — [#9015 Browser `timeout=0` coerced to 30s default](https://github.com/agentscope-ai/QwenPaw/issues/9015)**: `params.get("timeout") or 30_000` treats explicit zero as falsy. No fix PR.
6. **MEDIUM — [#9024 Legacy chat timestamps break session lookup](https://github.com/agentscope-ai/QwenPaw/issues/9024)**: offset-naive vs offset-aware `TypeError` in `ChatManager`. No fix PR.
7. **LOW-MEDIUM — [#9026 Pre-1980 skill file blocks backup](https://github.com/agentscope-ai/QwenPaw/issues/9026)**: ZIP timestamp `ValueError`; edge case but data-loss-adjacent (backup job deletes temp archive).
8. **LOW — [#9025 Git exclusion with pattern chars in project names](https://github.com/agentscope-ai/QwenPaw/issues/9025)**: `[lang]`, `#docs`, `!notes` break `git check-ignore`.
9. **UI regressions (closed)**: [#9017](https://github.com/agentscope-ai/QwenPaw/issues/9017)/[#9018](https://github.com/agentscope-ai/QwenPaw/issues/9018) overlapping panels, [#9014](https://github.com/agentscope-ai/QwenPaw/issues/9014) text occlusion — fix PR [#9023](https://github.com/agentscope-ai/QwenPaw/pull/9023) open.

**Pattern:** Several bugs cluster around **falsy-value handling** (`or` defaults swallowing `0`), **timestamp/type coercion**, and **lifecycle generation counters** — suggesting a need for defensive-coding review in the runtime layer.

## 6. Feature Requests & Roadmap Signals

- **[#8947 WebRouter as a `web_search` provider](https://github.com/agentscope-ai/QwenPaw/issues/8947)** — External maintainer offering an Apache-2.0 multi-search-API abstraction. Low-effort integration, likely candidate for next minor release.
- **[#9019 接入国产决策模型 zleap](https://github.com/agentscope-ai/QwenPaw/issues/9019)** — Domestic (Chinese) decision model support; pairs with #9002/#9021 provider-allowlist work.
- **[#8817 WEB UI/UX 专项优化](https://github.com/agentscope-ai/QwenPaw/issues/8817)** — Detailed, blunt critique: inconsistent components, poor small-screen adaptation, no loading states, per-agent vector/rerank config instead of shared model selection. Multiple open console PRs (#8648, #9010, #9008) partially address this.
- **[#7945 @all/@ALL filtering](https://github.com/agentscope-ai/QwenPaw/issues/7945)** — Already implemented for Feishu in PR [#9022](https://github.com/agentscope-ai/QwenPaw/pull/9022) (default-on "Ignore @all"); likely to generalize to DingTalk/WeChat.

**Prediction for next version:** WebRouter provider, generalized @all filtering across IM channels, decision-model provider expansion (Aliyun/zleap), and console polish (code highlighting, memory schedule presets).

## 7. User Feedback Summary

**Pain points:**
- **UI/UX dissatisfaction is the loudest qualitative signal** — #8817 describes the interface as "灾难级别" (disaster-level): mismatched component radii, overlapping layouts, no loading feedback on long sessions, AI-flavored clutter. This is a satisfaction risk for adoption.
- **IM noise**: bots responding to broadcast @mentions is a real workflow disruption (#7945).
- **Configuration fragmentation**: users want shared model selection for memory vector/rerank models rather than per-agent duplication (#8817).
- **Enterprise adopters** (#8959) are satisfied enough to run in production but blocked on upstreaming process — a sign of product-market fit with a governance gap.

**Use cases observed:** Code Mode subagent orchestration (#8954), multi-MCP tool pipelines (#8802), Feishu/DingTalk/WeChat channel deployment (#8825, #7945), local llama-server/MLX management (#8935, #8648).

**Satisfaction:** Mixed — functional capability is respected (production deployments, active contribution), but presentation and runtime robustness draw sharp criticism.

## 8. Backlog Watch

Long-unanswered or stalled items needing maintainer attention:

- **[#7945 @all filtering](https://github.com/agentscope-ai/QwenPaw/issues/7945)** — Open since **2026-09-23** (70+ days), only 3 comments, no maintainer response. Now partially addressed by #9022 but the issue itself is stale.
- **[#8802 MCP context exhaustion](https://github.com/agentscope-ai/QwenPaw/issues/8802)** — Open since 2026-11-18, references #8312, no fix PR. High-severity with no owner.
- **[#8954 Subagent toolkit leak](https://github.com/agentscope-ai/QwenPaw/issues/8954)** — Highest-comment issue, open since 2026-11-27, no linked fix PR despite being a hard blocker for Code Mode.
- **[#8935](https://github.com/agentscope-ai/QwenPaw/pull/8935) / [#8934](https://github.com/agentscope-ai/QwenPaw/pull/8934) XXL PRs** — Open since 2026-11-26, large surface area, likely slow review; risk of bit-rot.
- **[#8648 Console engine/GPU/auto-update PR](https://github.com/agentscope-ai/QwenPaw/pull/8648)** — Open since 2026-11-09 (24 days), part of a 3-PR stack; stacked dependencies can stall.

**Recommendation:** The maintainer team should triage #8954 and #8802 first (runtime correctness), respond to the enterprise thread #8959 (strategic), and either merge or explicitly defer the XXL PR stack to prevent contributor fatigue.

---
*Data source: github.com/agentscope-ai/QwenPaw — snapshot 2026-12-03. All links point to the canonical repository.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-03

## 1. Today's Overview

ZeroClaw is in a **high-activity, architecture-heavy phase**. In the last 24 hours the project saw **39 issues updated** (24 open/active, 15 closed) and **50 PRs updated** (47 open, only 3 merged/closed), with **no new releases**. The dominant signal today is a large coordinated refactor by a single contributor (`NiuBlibing`) — roughly a dozen PRs introducing a durable session event contract, a new `zeroclaw-kernel` crate, and SQLite session storage — which suggests the project is consolidating toward its v1.0.0 roadmap (Issue [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)). Merge throughput is low relative to open PR volume (3/50), and several PRs carry `needs-author-action`, indicating review is the current bottleneck — a concern the project itself is raising in RFC [#12818](https://github.com/zeroclaw-labs/zeroclaw/issues/12818). Overall health is **good but review-constrained**: issues are being triaged and closed steadily, security work is active, but the open-PR backlog is growing faster than it is draining.

## 2. Releases

No new releases in the last 24 hours. The most recent version referenced in issues is `zeroclaw 0.9.0 (6c78ba5)`. The v1.0.0 release ordering and target dates are tracked in [#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712).

## 3. Project Progress

Only **3 PRs were merged/closed** today, all dashboard/web fixes by `GaijinSystems`:

- **PR [#12639](https://github.com/zeroclaw-labs/zeroclaw/pull/12639)** (closed) — `fix(web)`: show `$0.00` instead of `<$0.01` for agents with zero spend. Resolves [#12638](https://github.com/zeroclaw-labs/zeroclaw/issues/12638).
- **PR [#12515](https://github.com/zeroclaw-labs/zeroclaw/pull/12515)** (closed) — `fix(web)`: strip the runtime's `[CURRENT DATE & TIME: …]` prefix and restore synthetic timestamps in reloaded chats. Resolves [#12507](https://github.com/zeroclaw-labs/zeroclaw/issues/12507).

On the issue side, **15 issues closed**, notably:

- [#9492](https://github.com/zeroclaw-labs/zeroclaw/issues/9492) — `auth refresh` dead-end when an external client rotated the shared OpenAI-Codex refresh token (security-adjacent, P1).
- [#12104](https://github.com/zeroclaw-labs/zeroclaw/issues/12104) — OpenAI Responses dropping tool-result image attachments.
- [#12655](https://github.com/zeroclaw-labs/zeroclaw/issues/12655) — autonomous skill creation never firing.
- [#12283](https://github.com/zeroclaw-labs/zeroclaw/issues/12283) — `resolve_peer_set` applying peer-group `ignore` per group, allowing outbound sends to ignored peers.
- [#12661](https://github.com/zeroclaw-labs/zeroclaw/issues/12661), [#12569](https://github.com/zeroclaw-labs/zeroclaw/issues/12569), [#12097](https://github.com/zeroclaw-labs/zeroclaw/issues/12097), [#12106](https://github.com/zeroclaw-labs/zeroclaw/issues/12106), [#12686](https://github.com/zeroclaw-labs/zeroclaw/issues/12686) — smaller CLI/plugin/security/dashboard fixes.

**Features advanced (open, in review):** the session-event storage stack ([#12916](https://github.com/zeroclaw-labs/zeroclaw/pull/12916), [#12917](https://github.com/zeroclaw-labs/zeroclaw/pull/12917), [#12918](https://github.com/zeroclaw-labs/zeroclaw/pull/12918), [#12919](https://github.com/zeroclaw-labs/zeroclaw/pull/12919), [#12920](https://github.com/zeroclaw-labs/zeroclaw/pull/12920), [#12923](https://github.com/zeroclaw-labs/zeroclaw/pull/12923), [#12926](https://github.com/zeroclaw-labs/zeroclaw/pull/12926), [#12928](https://github.com/zeroclaw-labs/zeroclaw/pull/12928)), SimpleX channel support ([#12316](https://github.com/zeroclaw-labs/zeroclaw/pull/12316)), and scoped HTTP credential management ([#12408](https://github.com/zeroclaw-labs/zeroclaw/pull/12408)).

## 4. Community Hot Topics

Ranked by comment count:

1. **[#5316](https://github.com/zeroclaw-labs/zeroclaw/issues/5316)** (7 comments, open since 2026-04-05) — "Complete SearXNG configuration and web-search failure recovery." Users want privacy-focused search plus CAPTCHA detection for DuckDuckGo. **Underlying need:** autonomous agents need reliable, non-blocked web access; current search tool is fragile.
2. **[#8410](https://github.com/zeroclaw-labs/zeroclaw/issues/8410)** (6 comments) — "Channel tasks need a first-class intentional no-reply outcome." Conditional channel tasks ("if new email, inform; otherwise stay silent") still emit visible responses. **Need:** agents should be able to *deliberately* say nothing — a core UX primitive for notification-style assistants.
3. **[#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)** (5 comments, 1 👍) — **Roadmap to v1.0.0 tracker.** The community's planning anchor; watch this for release sequencing.
4. **[#9786](https://github.com/zeroclaw-labs/zeroclaw/issues/9786)** (5 comments, P1) — Malformed `SOP.toml` silently dropped; `sop validate` reports false success. **Need:** diagnosability — silent failures are the top trust-killer for SOP users.
5. **[#10891](https://github.com/zeroclaw-labs/zeroclaw/issues/10891)** (5 comments) — Carry channel provenance through runtime admission/steering (slice of #6971 / #8583). Ties into the security RFC [#12842](https://github.com/zeroclaw-labs/zeroclaw/issues/12842).

**Pattern:** the hottest discussions cluster around **agent autonomy primitives** (no-reply, provenance, provenance-aware security) and **diagnosability** (SOP silent failures, web search recovery). The community is maturing from "make it work" to "make it trustworthy and controllable."

## 5. Bugs & Stability

Ranked by severity from today's updated issues:

**S0 / Security-critical**
- **[#12922](https://github.com/zeroclaw-labs/zeroclaw/issues/12922)** (NEW, 2026-12-02) — Approval prompts on Slack, Discord, Lark and other channels render **model-written arguments as markup**, enabling formatting/possibly injection abuse. Author self-flags the rating as uncertain but it's the day's most serious new report. **Fix PR exists:** [#12554](https://github.com/zeroclaw-labs/zeroclaw/pull/12554) (Matrix, inert-text rendering). **Related open fix PRs:** [#12925](https://github.com/zeroclaw-labs/zeroclaw/pull/12925), [#12921](https://github.com/zeroclaw-labs/zeroclaw/pull/12921).

**S1 — workflow blocked**
- **[#12143](https://github.com/zeroclaw-labs/zeroclaw/issues/12143)** — MCP stdio servers inherit the daemon's **entire environment**, including `ZEROCLAW_*` provider keys, channel tokens, and the audit signing key, while every other spawner uses an allowlist. **Credential disclosure to third-party code.** No fix PR linked — high priority.
- **[#12773](https://github.com/zeroclaw-labs/zeroclaw/issues/12773)** — Quickstart can't configure Lark/Feishu (never asks for `app_id`/`app_secret`), writes an invalid channel block dropped on reload. No fix PR.
- **[#9901](https://github.com/zeroclaw-labs/zeroclaw/issues/9901)** — Unknown SOP step bullets silently treated as prose; `validate` reports valid. No fix PR.

**S2 — degraded behavior**
- **[#11912](https://github.com/zeroclaw-labs/zeroclaw/issues/11912)** — **Cross-agent memory leak:** shared memory content injected into unrelated agents' provider context, bypassing per-agent scoping. Security-tagged, no fix PR.
- **[#12649](https://github.com/zeroclaw-labs/zeroclaw/issues/12649)** — Channel-routed tools registered/approval-gated even when channel doesn't exist.
- **[#12685](https://github.com/zeroclaw-labs/zeroclaw/issues/12685)** — Telegram `callback_query` with arbitrary `callback_data` silently dropped (no pass-through).
- **[#9786](https://github.com/zeroclaw-labs/zeroclaw/issues/9786)** — SOP.toml silent-drop (see above).

**S3 — minor**
- [#12601](https://github.com/zeroclaw-labs/zeroclaw/issues/12601) — PR risk test-only proof reads base-side source at `base.sha` instead of merge-base (tooling).
- [#12920](https://github.com/zeroclaw-labs/zeroclaw/pull/12920) and the session stack are too new to assess for regressions.

**Key takeaway:** two credential/isolation leaks ([#12143](https://github.com/zeroclaw-labs/zeroclaw/issues/12143), [#12283](https://github.com/zeroclaw-labs/zeroclaw/issues/12283)) and one cross-agent memory leak ([#11912](https://github.com/zeroclaw-labs/zeroclaw/issues/11912)) remain open without linked fix PRs — these should be the maintainers' top stability priority.

## 6. Feature Requests & Roadmap Signals

**Likely for the next minor version (v0.9.x → v1.0 runway):**
- **Durable session event contract + SQLite storage** — the [#12916](https://github.com/zeroclaw-labs/zeroclaw/pull/12916)/[#12917](https://github.com/zeroclaw-labs/zeroclaw/pull/12917)/[#12918](https://github.com/zeroclaw-labs/zeroclaw/pull/12918)/[#12919](https://github.com/zeroclaw-labs/zeroclaw/pull/12919)/[#12920](https://github.com/zeroclaw-labs/zeroclaw/pull/12920)/[#12923](https://github.com/zeroclaw-labs/zeroclaw/pull/12923)/[#12926](https://github.com/zeroclaw-labs/zeroclaw/pull/12926)/[#12928](https://github.com/zeroclaw-labs/zeroclaw/pull/12928) stack is the day's clearest release-bound work.
- **Agent-kernel approval extraction** ([#12919](https://github.com/zeroclaw-labs/zeroclaw/pull/12919)) — foundational for v1.0 architecture.
- **Unified read projections** ([#12926](https://github.com/zeroclaw-labs/zeroclaw/pull/12926), [#12928](https://github.com/zeroclaw-labs/zeroclaw/pull/12928)) — API surface consolidation.

**Medium-term roadmap signals:**
- **Privacy-first web search** (SearXNG + CAPTCHA recovery, [#5316](https://github.com/zeroclaw-labs/zeroclaw/issues/5316)) — parked, but a clear user priority.
- **Intentional no-reply primitive** ([#8410](https://github.com/zeroclaw-labs/zeroclaw/issues/8410)) — needed for notification-style assistants.
- **Free-form `ask_user` over gateway WS** ([#7776](https://github.com/zeroclaw-labs/zeroclaw/issues/7776)) — currently fails fast.
- **Signal Markdown → native styles** ([#7890](https://github.com/zeroclaw-labs/zeroclaw/issues/7890)) — quality-of-life for Signal users.
- **Security R&D:** untrusted-content guardrail RFC ([#12842](https://github.com/zeroclaw-labs/zeroclaw/issues/12842)) proposes turn taint, sink rules, and egress filtering — likely to shape v1.0 security model.
- **Process:** RFC [#12818](https://github.com/zeroclaw-labs/zeroclaw/issues/12818) proposes a "verified approvals" maintenance fast lane to relieve review bottleneck.

## 7. User Feedback Summary

**Pain points expressed today:**
- **Silent failures are the #1 frustration.** Multiple issues ([#9786](https://github.com/zeroclaw-labs/zeroclaw/issues/9786), [#9901](https://github.com/zeroclaw-labs/zeroclaw/issues/9901), [#12655](https://github.com/zeroclaw-labs/zeroclaw/issues/12655), [#12649](https://github.com/zeroclaw-labs/zeroclaw/issues/12649)) describe features that "install cleanly / validate successfully" but behavior silently diverges from expectation. Users want fail-loud diagnostics.
- **Setup/onboarding friction:** [#12773](https://github.com/zeroclaw-labs/zeroclaw/issues/12773) (Lark quickstart) and [#12661](https://github.com/zeroclaw-labs/zeroclaw/issues/12661) (pairing-code 403) show first-run paths still break — a retention risk.
- **Trust in agent behavior:** users want conditional tasks to stay *silent* ([#8410](https://github.com/zeroclaw-labs/zeroclaw/issues/8410)) and want approval prompts to be *inert* markup ([#12922](https://github.com/zeroclaw-labs/zeroclaw/issues/12922)) — autonomy controls are the core satisfaction lever.
- **Privacy demand:** SearXNG requests ([#5316](https://github.com/zeroclaw-labs/zeroclaw/issues/5316)) and security RFCs ([#12842](https://github.com/zeroclaw-labs/zeroclaw/issues/12842), [#12143](https://github.com/zeroclaw-labs/zeroclaw/issues/12143)) indicate a user base that is security-conscious and expects enterprise-grade isolation.

**Satisfaction signals:** the v1.0 roadmap tracker ([#12712](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)) being actively discussed and the volume of contributor PRs (`NiuBlibing`, `CjS77`, `ump45nose`, `GaijinSystems`, `CastelloBrancoTecnologia`) show an engaged community willing to invest effort. No explicit dissatisfaction/venting threads were observed today.

## 8. Backlog Watch

Issues/PRs needing maintainer attention (oldest-stale or unlinked fixes):

| Item | Age | Why it matters |
|---|---|---|
| [#5316](https://github.com/zeroclaw-labs/zeroclaw/issues/5316) | ~8 months | Hottest issue; parked (`status:parking-lot`) — SearXNG privacy search is stuck. Needs scoping decision. |
| [#8410](https://github.com/zeroclaw-labs/zeroclaw/issues/8410) | ~5 months | No-reply primitive; accepted but no PR. High user-visible impact. |
| [#9786](https://github.com/zeroclaw-labs/zeroclaw/issues/9786) / [#9901](https://github.com/zeroclaw-labs/zeroclaw/issues/9901) | ~4 months, P1 | SOP diagnostic gaps, no fix PRs — reliability of a core workflow. |
| [#12143](https://github.com/zeroclaw-labs/zeroclaw/issues/12143) | ~1 month, S1 | MCP env-inheritance credential disclosure; **no fix PR**. Highest security urgency. |
| [#11912](https://github.com/zeroclaw-labs/zeroclaw/issues/11912) | ~1.5 months | Cross-agent memory leak; no linked PR. |
| [#7776](https://github.com/zeroclaw-labs/zeroclaw/issues/7776) | ~6 months | Gateway `ask_user`; parked. |
| [#7890](https://github.com/zeroclaw-labs/zeroclaw/issues/7890) | ~6 months, P3 | Signal Markdown rendering; parked. |
| PR [#12322](https://github.com/zeroclaw-labs/zeroclaw/pull/12322) | ~1 month, `needs-author-action` | Bundled SQLite upgrade removing RUSTSEC-2026-0459 waiver — security dependency; needs author follow-up. |
| PR [#12408](https://github.com/zeroclaw-labs/zeroclaw/pull/12408) | ~3 weeks, XL, `needs-author-action` | Scoped HTTP credentials — security feature stalled waiting on author. |
| PR [#12316](https://github.com/zeroclaw-labs/zeroclaw/pull/12316) | ~1 month, XL, draft | SimpleX channel — draft, needs review path. |

**Recommendation for maintainers:** unblock

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*