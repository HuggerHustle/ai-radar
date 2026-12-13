# OpenClaw Ecosystem Digest 2026-12-13

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-13 09:04 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-13

## 1. Today's Overview

OpenClaw remains a highly active project with 500 issues and 500 PRs touched in the last 24 hours, split roughly 60/40 between open and closed/merged states — a healthy sign of sustained maintenance throughput. A single beta release (v2026.12.12-beta.2) shipped, headlined by GPT-6.3 Astra/Codex integration, but the issue tracker is dominated by a dense cluster of **integration, session-state, and regression bugs** at P0/P1 severity, several dating back to September–October releases. Several long-running P0/P1 issues (e.g., #119720, #194664, #141191) closed today, suggesting maintainers are actively burning down a backlog of high-severity defects. However, the volume of open P1 crash-loop and message-loss reports (Gateway event-loop blocking, ARM64 memory, subagent spawn failures) indicates the project is still stabilizing core session/plugin infrastructure. A large batch of "source comment cleanup" PRs from @vincentkoc and @steipete is draining loose ends in the session subsystem.

---

## 2. Releases

### v2026.12.12-beta.2

**Highlights:**
- Enables **GPT-6.3 Astra** with the bundled Codex runtime, including **Persistent reasoning** selection on supported OpenClaw routes.
- OpenClaw retains Astra's supported context and speed settings.
- Related PRs: #218671, #218618, #218616, #218626 (#218613, #218621 related). Credits: @VACInc, @VictorSes.

**Breaking changes / migration notes:** None documented in the release notes.

**Assessment:** This is a small, focused beta. It's a model-support update rather than a structural change, and it does not appear to address the P0/P1 stability issues currently open in the tracker. Users on stable channels should not expect the crash-loop and session-state fixes from this release yet.

---

## 3. Project Progress

Today's PR activity was dominated by **merged/closed maintenance work** (301 merged/closed) alongside curated cleanup branches:

- **Session subsystem cleanup (bulk-merged):** A large sequence of "remove source comments" refactors by @vincentkoc landed across session storage, identity, cold storage, conversation routing, and session-store migration: #220393, #220391, #220389, #220385, #220383, #220382, #220379, #220373, #220372. These are behavior-preserving comment cleanups tied to tracking issue #215294 — no functional change, but they reduce review noise in the session module.
- **Lint/CI hygiene:** #220384 (remove retired lint entries) and #220332 (unblock Markdown reference scanning lint) — housekeeping to keep lint inventory accurate.
- **Plugin lifecycle fix:** #218865 — reinstalling a plugin with `--force` now clears the `enabled: false` marker left by uninstall, preventing startup repair from silently refusing to reinstall.
- **Gateway plugin-update safety:** #218846 — avoids leaving the Gateway stopped when a plugin update target is unavailable (follow-up to #218092).
- **Model discovery fix:** #220380 — cold discovery no longer omits a companion provider that shares another provider's credential.

**Closing trend:** Several historic P0/P1 issues were closed today (#119720, #194664, #141191, #48003, #142922), indicating meaningful progress on the Gateway event-loop and Codex continuation problems.

---

## 4. Community Hot Topics

Ranked by comment volume (the strongest signal of contention/impact):

| # | Item | Type | Comments | Theme |
|---|------|------|----------|-------|
| 1 | [#160959](https://github.com/openclaw/openclaw/issues/160959) | P0 Bug | 92 | Gateway blocks for minutes on large external plugins (2026.9.6 regression) |
| 2 | [#192547](https://github.com/openclaw/openclaw/issues/192547) | P2 Bug | 32 | Reduce Gateway startup memory on ARM64 hosts |
| 3 | [#119720](https://github.com/openclaw/openclaw/issues/119720) | P1 Bug (CLOSED) | 30 | Synchronous agent persistence blocks Gateway event loop |
| 4 | [#123792](https://github.com/openclaw/openclaw/issues/123792) | P2 Bug | 23 | Assistant turns render twice with CLI backends |
| 5 | [#48003](https://github.com/openclaw/openclaw/issues/48003) | P1 Bug (CLOSED) | 22 | Steer mode doesn't inject messages mid-turn |
| 6 | [#205007](https://github.com/openclaw/openclaw/issues/205007) | P2 Security (CLOSED) | 20 | Incoherent/abusive device-takeover report |
| 7 | [#194664](https://github.com/openclaw/openclaw/issues/194664) | P0 Bug (CLOSED) | 14 | Codex protected continuation blocks all follow-ups |
| 8 | [#101793](https://github.com/openclaw/openclaw/issues/101793) | P1 Bug | 14 | Assistant text before tool call dropped on Signal |

**Underlying needs analysis:**

- **#160959 (92 comments)** is the single most contested issue. The core complaint is a **startup latency cliff introduced by plugin source capture** (a "blocking the event loop for minutes" problem). The `clawsweeper:source-repro` + `P0` tags and diamond-lobster rating indicate the community has a clean, reproducible failure and is waiting for a maintainer-owned fix. This is a **developer-experience and production-readiness** issue: users with large plugin monorepos cannot run the Gateway.
- **#192547 (ARM64 memory)** reflects a growing **edge/self-hosted deployment user base** (Pi, ARM servers) straining against Gateway's readiness memory barrier. This is a product-maturity signal — the project is being pushed onto constrained hardware.
- **#123792 (double rendering)** and **#101793 (dropped text on Signal)** are **correctness/UX-fidelity** complaints about CLI and channel backends, where the model's output is persisted or delivered inconsistently. The community clearly cares about message fidelity across all surfaces.

---

## 5. Bugs & Stability

**P0 / Crash-Loop**

| Issue | Status | Severity | Fix PR? |
|-------|--------|----------|---------|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) — Gateway blocks for minutes on large external plugins | OPEN | P0 crash-loop | Yes (no-new-fix-pr) |
| [#213334](https://github.com/openclaw/openclaw/issues/213334) — Update ownership detection fails for npm→managed Windows installs | OPEN | P0 release-blocker | Yes |
| [#194664](https://github.com/openclaw/openclaw/issues/194664) — Codex protected continuation blocks follow-ups | CLOSED ✅ | P0 | Yes |
| [#141191](https://github.com/openclaw/openclaw/issues/141191) — SecretRef rejects documented model API key (zai) | CLOSED ✅ | P0 | — |

**P1 / High**

- [#192547](https://github.com/openclaw/openclaw/issues/192547) — ARM64 startup OOM (32 comments).
- [#192524](https://github.com/openclaw/openclaw/issues/192524) — Scheduled `agentTurn` refused for `auth: "aws-sdk"` Bedrock providers (2026.10.10 regression).
- [#206030](https://github.com/openclaw/openclaw/issues/206030) — Post-migration reclamation can't drain transcript backlog → session DB degraded.
- [#200148](https://github.com/openclaw/openclaw/issues/200148) — macOS `/restart` (SIGUSR2) hangs forever after failed gateway close.
- [#218558](https://github.com/openclaw/openclaw/issues/218558) — Subagent spawn from incognito session dies at "storage admission ended."
- [#142610](https://github.com/openclaw/openclaw/issues/142610) — Meeting voice consult always fails with "Gateway is draining."
- [#142922](https://github.com/openclaw/openclaw/issues/142922) — CLOSED ✅ — Delegation loses active run authority.
- [#187309](https://github.com/openclaw/openclaw/issues/187309) — Recurring SQLite WAL/SHM identity mismatch after active-leases close.

**Recently filed / New**

- [#218632](https://github.com/openclaw/openclaw/issues/218632) — Discord native exec approval card never sent (2026.10.33), despite approval being created and listed.
- [#218558](https://github.com/openclaw/openclaw/issues/218558) — Incognito subagent spawn fails (2026.12.8 / 12.3).

**Assessment:** The open P0 cluster is concentrated in **plugin loading** and **session/run admission**, both of which recur across multiple issues (e.g., plugin source materialization ties #160959 and #193736). There is **no single merged fix** for #160959, the highest-comment issue, which remains the top stability risk. The volume of "closed today" P0/P1s is a positive signal, but the remaining open set is still substantial.

---

## 6. Feature Requests & Roadmap Signals

**Open feature requests with traction:**

- [#218360](https://github.com/openclaw/openclaw/issues/218360) — `/private` command for DM sessions that are never saved to memory (privacy/incognito parity, 7 comments). **Signals:** user demand for explicit, durable privacy controls.
- [#212209](https://github.com/openclaw/openclaw/issues/212209) — Gateway-wide switch to disable Computer Use without disabling vision/tools (CLOSED, P3). Likely landed in a future release.
- [#138279](https://github.com/openclaw/openclaw/issues/138279) — Ship official Linux aarch64 companion builds (deb + AppImage) (CLOSED). Alignment with the ARM64 memory pressure thread suggests **ARM support is a recurring theme**.
- [#217293](https://github.com/openclaw/openclaw/issues/217293) — Favicons next to inline links in native iOS chat (CLOSED, P3).
- [#212210](https://github.com/openclaw/openclaw/issues/212210) — Heartbeat/UI reconnect behavior on high-latency links (P2, 6 comments).

**Prediction for next versions (v2026.12.x — v2027.1):**

1. **Persistent reasoning / model routing polish** — Astra/Codex integration is the freshest release direction; follow-up fixes (#218290, #208983) suggest more context-window and history-limit tuning is coming.
2. **Privacy/incognito hardening** — the `/private` feature and the incognito subagent failure (#218558) both point to a **private-session mode** as a roadmap item.
3. **iOS parity features** — several iOS PRs (#220017, #220390, #220388, #220394) are queued and likely to land soon.
4. **ARM64 / constrained-host support** — the memory and storefront-linux issues (#192547, #138279) suggest a first-class ARM effort.

---

## 7. User Feedback Summary

**Pain points expressed:**

- **"It works but starts slowly / blocks."** #160959 and #192547 show users hitting real-world ceilings in production: large plugin repos and small ARM hosts. The sentiment is frustration that a *newer* version regressed performance.
- **"My messages get lost or duplicated."** #123792 (double render), #101793 (Signal drop), #206030 (degraded session DB), and #207576 (Memory Wiki stuck "rebuilding" while doctor says healthy) all sit in the "I can't trust the transcript" category. This is a classic **trust/session-integrity** complaint.
- **"Updates are scary."** #213334 (Windows update ownership), #213569 (macOS/Windows staged trial that never activates), and #213334 both point to a **fragile update/install path** on non-Linux platforms. Users want predictable, self-healing updates.
- **"I want privacy controls."** #218360 (`/private`) is a direct, articulate feature request from a user who reads the docs and understands the memory model.

**Satisfaction signals:** The rapid turn-around on closed P1s (#48003, #194664, #119720) and the large refactor/cleanup batch today show active maintainer engagement. The community is clearly **technically sophisticated** (several reporters supply 40+ KB reproductions, node versions, and synthetic module graphs), which raises the bar for maintainer responsiveness.

---

## 8. Backlog Watch

These items need maintainer attention due to age, absence of a fix, and/or high impact:

| Item | Age | Why it matters |
|------|-----|----------------|
| [#160959](https://github.com/openclaw/openclaw/issues/160959) — Gateway blocks on large plugins | Since 2026-09-29 | 92 comments, P0, still `no-new-fix-pr`. Highest-priority open issue. |
| [#192547](https://github.com/openclaw/openclaw/issues/192547) — ARM64 memory | Since 2026-11-04 | P2 but blocks a whole deployment class; 32 comments. |
| [#101793](https://github.com/openclaw/openclaw/issues/101793) — Signal dropped pre-tool text | Since 2026-07-07 | P1, `needs-product-decision`, no fix PR despite 14 comments and a clean repro. |
| [#142610](https://github.com/openclaw/openclaw/issues/142610) — Meeting voice "Gateway is draining" | Since 2026-09-08 | P1, `linked-pr-open`, long-running. |
| [#187309](https://github.com/openclaw/openclaw/issues/187309) — SQLite WAL/SHM identity mismatch | Since 2026-10-29 | P1 data-integrity, no fix PR. |
| [#192524](https://github.com/openclaw/openclaw/issues/192524) — Bedrock `aws-sdk` auth refusal | Since 2026-11-04 | P1 auth-provider, `needs-security-review`, `linked-pr-open`. |
| [#209573](https://github.com/openclaw/openclaw/issues/209573) — 79k-event transcript accumulation | Since 2026-11-30 | P2 but silent scaling ceiling for long-lived sessions; no fix PR. |

**Backlog health verdict:** The maintainer team is clearly moving through the backlog (12 of the top 50 hot issues are closed), but the **P0/P1 cluster in plugin loading and session admission has no merged fix visible in the last 24h**, which is the single biggest risk to project health this cycle. The unaddressed 79k-event transcript leak (#209573) is a slow-burn scaling risk worth watching.

---

*Digest compiled from GitHub activity snapshot for 2026-12-13. All links refer to the openclaw/openclaw repository.*

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: Personal AI Assistant / Agent Open-Source Ecosystem
**Date: 2026-12-13** | Sources: OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw daily digests

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape on 2026-12-13 is defined by **maturity diverging from launch velocity**. The flagship reference implementation (OpenClaw) is actively burning down a large P0/P1 stability backlog while sustaining ~1,000 issue/PR touches per day, signaling both scale and accumulated architectural debt. Second-tier entrants (Hermes Agent, ZeroClaw, QwenPaw) are converging on similar subsystems — memory persistence, gateway/session admission, config safety, and multi-channel delivery — indicating the category has standardized its feature surface but not yet its reliability guarantees. IronClaw's dormancy and ZeroClaw's pre-v1.0 congestion suggest the ecosystem's **long tail is thinning**: projects without sustained contributor throughput or a clear release roadmap are at risk of stalling.

---

## 2. Activity Comparison

| Project | Issues (touched/24h) | PRs (touched/24h) | Merged/Closed | Releases (24h) | Health Score | Primary Phase |
|---|---|---|---|---|---|---|
| **OpenClaw** | ~500 | ~500 | 301 | 1 beta (v2026.12.12-beta.2) | **B+** | Scale + stabilization |
| **Hermes Agent** | 50 | 50 | 13 | 3 (1 stable v1.0.3, 2 canary) | **B** (canary RED) | Post-release patch cycle |
| **ZeroClaw** | 14 | 50 | 3 | 0 | **B** | Pre-v1.0 velocity, review-bound |
| **QwenPaw** | 7 | 12 | 0 (2 closed no-merge) | 0 | **B−** | Stabilization, contributor-driven |
| **IronClaw** | 0 | 0 | 0 | 0 | **D** (inactive) | Dormant |

*Health score synthesized from throughput, merge ratio, release cadence, and open P0/P1 exposure.*

---

## 3. OpenClaw's Position

**Advantages vs peers**
- **Scale advantage:** ~10× the daily issue/PR volume of Hermes and ZeroClaw, giving OpenClaw the broadest real-world telemetry and fastest defect-discovery loop.
- **Release discipline:** Shipped a beta while peers either slipped (Hermes canary RED) or released nothing (ZeroClaw, QwenPaw).
- **Ecosystem gravity:** Model-support updates (GPT-6.3 Astra/Codex) land first here; other projects are effectively downstream consumers of integration patterns.
- **Backlog burn-down:** 12 of top-50 hot issues closed today, including longstanding P0s (#194664, #119720) — evidence of maintainer capacity peers lack.

**Technical approach differences**
- Heavier architectural surface (Gateway event loop, plugin source capture, session-store migration, secrets subsystem) than QwenPaw (CLI/channel focus) or ZeroClaw (memory/config focus).
- The P0 cluster in **plugin loading** is a direct consequence of OpenClaw's extensibility ambitions — a problem Hermes avoids by scoping plugins to a catalogue rather than a monorepo.

**Community size comparison**
- Contributors span multiple named maintainers (@vincentkoc, @steipete, @VACInc) and a long tail of high-quality reporters (40+ KB reproductions, synthetic module graphs). By contrast, QwenPaw's bug cluster today originated from essentially **one** contributor (`yaozy2020`), and ZeroClaw's PR queue is dominated by **two** (vrurg, JordanTheJet) — a 5–10× contributor breadth gap.

---

## 4. Shared Technical Focus Areas

| Emerging Requirement | OpenClaw | Hermes | ZeroClaw | QwenPaw | Specific Need |
|---|---|---|---|---|---|
| **Memory/session persistence correctness** | #206030, #187309 (WAL/SHM) | #155907 (`database is locked`) | #13308 (cross-agent delete), #13309 (note split), #13267 (embedder=none) | #9227 (missing transcript DB) | Durable, agent-isolated, concurrency-safe stores |
| **Config write safety / concurrency** | SecretRef P0 (#141191) | #96715 (false warnings), #149921 | **#9284 (5-month-old P1 race)** | — | Transactional config mutation, runtime-read-aware validation |
| **Session/run admission & overflow** | #218558, #142922, #209573 (79k events) | #148272 (`/compact` unreachable), #167700/701 | — | — | Compaction, incognito/private sessions, run-authority handoff |
| **Privacy & credential hygiene** | `/private` (#218360), secret scrub | #168290 (API key leak) | #13287 (PII masking), #12553 (bearer scrub), #12447 (Wazuh) | — | Explicit privacy controls, log redaction, compliance-ready deployment |
| **ARM64 / constrained-host support** | #192547, #138279 | — | #13306 (Android ARM64 CI cap) | #8649 (llama.cpp GPU) | Memory ceilings, edge/self-hosted parity |
| **Channel fidelity & delivery** | Signal drop (#101793), Discord approval (#218632) | #134092 (cron `delivery_queued`), #168888 | #13305 (Forgejo mention drop) | WebSocket 500 (#9219) | Message integrity across heterogeneous channels |
| **Install/update predictability** | #213334 (Windows npm→managed) | #75724, #142998 (Windows backup/update) | — | — | Self-healing, content-aware updaters |

**Key signal:** **Memory persistence and config write safety** appear in *every* active project — these are the ecosystem's unresolved primitives, not project-specific bugs. **Privacy controls** are crossing from feature request to table stakes (present in three of four active projects).

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | ZeroClaw | QwenPaw |
|---|---|---|---|---|
| **Feature focus** | Full-stack platform (plugins, models, channels, iOS/Desktop) | Desktop-first voice/UX + task automation (cron, Bot Chat) | Memory + config + multi-forge (GitHub/Gitea/Forgejo) | Agent stack + Console + local models (llama.cpp/MLX) |
| **Target users** | Developers w/ large plugin monorepos; multi-surface power users | Desktop end-users, automation users, Bot Mode operators | Security-conscious, multi-agent production deployments | Self-hosters, reverse-proxy/standalone deployers, local-model users |
| **Architecture** | Gateway-centric, event-loop-driven, plugin source capture | App/Desktop/Webapp + canary CI, plugin catalogue | Daemon + RPC dispatch, SQLite memory backend | CLI + Console + SDK channels |
| **Primary moat** | Breadth + model-integration speed | Desktop UX polish (Dictate/Talk/wake word) | Memory correctness ambition + forge parity | Local-model GPU control + deployment flexibility |
| **Weakest seam** | Plugin loading P0, session admission | Windows update/backup, config noise | Months-old P1 (#9284), review bottleneck | Mobile absence, CI flakiness |
| **Release posture** | Beta cadence, model-tracking | Aggressive (3 releases/24h, unstable canary) | Roadmap-gated (v1.0.0 tracker #12712) | Silent (no release, no merge) |

---

## 6. Community Momentum & Maturity

**Activity tiers**
- **Tier 1 — Scale leader:** **OpenClaw** (~500/500). High throughput with demonstrated backlog burn-down; maturity high but stability still converging on plugin/session infrastructure.
- **Tier 2 — High-velocity iterators:** **Hermes Agent** (50/50, 3 releases) and **ZeroClaw** (14/50). Both rapidly iterating; both showing classic scaling strain (Hermes canary RED, ZeroClaw stacked-PR congestion).
- **Tier 3 — Contributor-driven stabilization:** **QwenPaw** (7/12, zero merges). Single-contributor bug cluster, review bottleneck on month-old XL PRs.
- **Tier 0 — Dormant:** **IronClaw** (no activity).

**Rapidly iterating vs stabilizing**
- **Iterating:** Hermes (canary cadence, desktop UX churn) and ZeroClaw (Goal V1 stack, config-safety PRs).
- **Stabilizing:** OpenClaw (closing historic P0s, bulk comment-cleanup refactors) and QwenPaw (patch-oriented fixes on `main`).
- **At risk:** ZeroClaw's review queue and Hermes' accumulated P2 backlog (~4-month-old items) — both would benefit from a focused **stability sprint** before further feature pushes.

---

## 7. Trend Signals

1. **Memory is the new battleground.** Cross-agent deletion (ZeroClaw #13308), WAL/SHM identity drift (OpenClaw #187309), and default-config recall failure (#13267) indicate memory subsystems are the least-trustworthy layer — a direct opening for a project that can demonstrate provable memory isolation and durability.
2. **Privacy is transitioning from feature to requirement.** `/private` (OpenClaw), PII masking (#13287), credential scrubbing (#12553), and API-key leak (#168290) collectively show regulated-environment adoption is arriving — vendors should treat log redaction and session anonymity as baseline, not roadmap.
3. **Constrained hardware is mainstream.** ARM64 memory pressure (OpenClaw #192547, #138279) and Android ARM64 CI caps (ZeroClaw #13306) plus local-model GPU controls (QwenPaw #8649) confirm edge/self-hosted is a first-class deployment class.
4. **Channel heterogeneity is a reliability tax.** Silent drops (Forgejo #13305, Signal #101793, Discord #218632) recur across projects — **observability of delivery failure** (not just delivery) is the unmet need.
5. **Update/install paths are the trust cliff.** Windows backup aborts, stale trial activations, and npm→managed ownership failures across OpenClaw and Hermes show that install/upgrade reliability, not model quality, is the most common user-facing trust breaker.
6. **Single-contributor concentration is the ecosystem's fragility.** QwenPaw's bug cluster and ZeroClaw's PR queue both hinge on 1–2 individuals — projects should prioritize maintainer diversification and CI/triage capacity as existential, not administrative, work.

**Value for AI agent developers:** Prioritize **transactional memory stores, runtime-read-aware config validation, content-aware updaters, and explicit privacy primitives** — these are the four recurring gaps where user trust is currently lost, and where a reliable implementation would be immediately differentiating across the ecosystem.

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date: 2026-12-13** | Repository: [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent remains in a high-velocity patch-and-stabilize cycle following the v1.0.3 stable release on December 12, 2026. Activity is intense: **50 issues** and **50 PRs** updated in the last 24 hours, with **3 releases** cut (one stable roll-up and two canaries). The project is currently in a "red canary" state — the latest canary build `canary.20261213T065224Z-v1.0.3` failed CI with 5 red jobs ([Issue #163973](https://github.com/NousResearch/hermes-agent/issues/163973)), which is the single most-commented item today (46 comments). Overall health is mixed: strong throughput and a large stable release, but a persistent trail of accumulated bugs (some open since August) and recurring install-update/desktop regressions suggest the release cadence is outpacing stabilization.

---

## 2. Releases

Three releases were published/rolled in this window:

| Version | Date | Notes |
|---|---|---|
| [v1.0.3](https://github.com/NousResearch/hermes-agent/releases) | Dec 12, 2026 | **Stable patch release.** Rolls up ~372 PRs merged since v1.0.2. Ships to all channels: macOS (.dmg/.zip), Windows installers, Linux AppImages, Microsoft Store app, CLI, Docker, and Hermes Cloud. |
| canary.20261213T065224Z-v1.0.3 | Dec 13, 2026 | Latest canary — **currently RED** (5 failing jobs). |
| canary.20261212T203744Z-v1.0.3 | Dec 12, 2026 | Prior canary snapshot. |

**Migration notes:** v1.0.3 is a patch roll-up; no breaking changes were announced in the release notes. Users on v1.0.0–v1.0.2 should upgrade, but Windows users should be aware of two open pre-update backup issues ([#75724](https://github.com/NousResearch/hermes-agent/issues/75724), [#142998](https://github.com/NousResearch/hermes-agent/issues/142998)) before running `hermes update --backup`.

---

## 3. Project Progress

**13 PRs were merged/closed** in the last 24h. Notable closed items:

- **[PR #169124](https://github.com/NousResearch/hermes-agent/pull/169124)** — Desktop voice: "Dictate" simplified to an on/off switch with live words; "Talk" hands off the mic. UX cleanup.
- **[PR #169125](https://github.com/NousResearch/hermes-agent/pull/169125)** — Fixes two desktop wake-word bugs (glitchy new-chat spawn, missing toggle state).
- **[PR #169130](https://github.com/NousResearch/hermes-agent/pull/169130)** — Fixes an undefined `--portal-status-error` design token that broke the desktop lint on `main` (follow-up to #169125).
- **[PR #167349](https://github.com/NousResearch/hermes-agent/pull/167349)** — Adds "Warlock" (58 Lexicon/Arcana/Pitlord tools + 5 skills) to the plugin catalogue.
- **[PR #169129](https://github.com/NousResearch/hermes-agent/pull/169129)** — Automated `pnpm run fix` JS formatting pass.

**In-flight areas advancing:** compaction/session-overflow handling ([#167700](https://github.com/NousResearch/hermes-agent/pull/167700), [#167701](https://github.com/NousResearch/hermes-agent/pull/167701), [#168607](https://github.com/NousResearch/hermes-agent/pull/168607)), multiplexed gateway MCP discovery ([#168867](https://github.com/NousResearch/hermes-agent/pull/168867)), Windows local gateway timing ([#168868](https://github.com/NousResearch/hermes-agent/pull/168868)), and a visual Workflows editor for Desktop/Webapp/Dashboard ([#161313](https://github.com/NousResearch/hermes-agent/pull/161313)).

---

## 4. Community Hot Topics

Ranked by comment count:

1. **[#163973](https://github.com/NousResearch/hermes-agent/issues/163973)** — *Canary release is red (5 jobs)* — **46 comments**. Bot-maintained, rewritten in place each canary. The volume of comments signals recurring CI instability on the release pipeline. **Underlying need:** reliable release automation; the canary-red loop is becoming a maintenance tax.
2. **[#134092](https://github.com/NousResearch/hermes-agent/issues/134092)** — *Cron job stuck in `delivery_queued` after Bot Chat delivery settles* (12 comments, open since Oct 6). **Need:** correct job lifecycle state reconciliation for mailbox-based delivery.
3. **[#96715](https://github.com/NousResearch/hermes-agent/issues/96715)** — *`hermes config set` false "not recognized" warning on 242 runtime-read paths* (9 comments, open since Aug 27). **Need:** config validator must walk runtime-read paths, not just `DEFAULT_CONFIG`.
4. **[#75724](https://github.com/NousResearch/hermes-agent/issues/75724)** — *Pre-update backup aborts on non-SQLite `.db` files on Windows* (9 comments, open since Jul 31). **Need:** file-type detection by content, not suffix.
5. **[#168875](https://github.com/NousResearch/hermes-agent/issues/168875)** — *GPT-Live on ChatGPT subscription rejects `session.thinking.append`* (6 comments, filed Dec 12). **Need:** align delegation/append wire format with OpenAI's supported Realtime verbs.

**Pattern:** The most-commented items are *long-lived, low-severity but high-friction* bugs around config, cron, and backup — not flashy features. This suggests a stability-debt backlog that users keep bumping into.

---

## 5. Bugs & Stability

Ranked by severity (P1 none observed; P2/P3 dominate):

**P2 — High friction / functional breakage:**
- **[#168875](https://github.com/NousResearch/hermes-agent/issues/168875)** — GPT-Live append rejected on subscription auth (desktop voice broken for that path). *No fix PR yet.*
- **[#148272](https://github.com/NousResearch/hermes-agent/issues/148272)** — `/compact` unreachable in Bot Mode; sessions can't shrink. *Open since Nov 3.*
- **[#155907](https://github.com/NousResearch/hermes-agent/issues/155907)** — `database is locked` in cron `adopt_claimed_execution` under multi-job concurrency; schema DDL re-runs per connection.
- **[#159591](https://github.com/NousResearch/hermes-agent/issues/159591)** — Plugin tools see empty session surface when `hermes serve` runs without a session authority.
- **[#165749](https://github.com/NousResearch/hermes-agent/issues/165749)** — `delegation.child_timeout_seconds` resets on heartbeats; slow subagents never terminate.
- **[#169095](https://github.com/NousResearch/hermes-agent/issues/169095)** — Desktop "Confirm and Continue" on a clarify card can silently drop the answer (turn later reports `timed_out`).
- **[#169128](https://github.com/NousResearch/hermes-agent/issues/169128)** — Gateway crash masks `state.db` corruption with a misleading "launch session authority cannot be removed" error.
- **[#168888](https://github.com/NousResearch/hermes-agent/issues/168888)** — Peer-route member dispatch can't carry attachments; refusal not logged.

**P3 — Lower severity:**
- **[#169038](https://github.com/NousResearch/hermes-agent/issues/169038)** — Setup fails with HTTP 403 for users in Iran (network/geo issue).
- **[#148859](https://github.com/NousResearch/hermes-agent/issues/148859)** — Desktop renders `$260.02` as `\$260.02` inside inline code spans.
- **[#167022](https://github.com/NousResearch/hermes-agent/issues/167022)** — Surrogate sanitization mutates signed Anthropic thinking blocks, breaking replay signatures.

**Fix PRs exist for:** compaction/session retention ([#167700](https://github.com/NousResearch/hermes-agent/pull/167700), [#167701](https://github.com/NousResearch/hermes-agent/pull/167701)), cron drain-gate ([#160959](https://github.com/NousResearch/hermes-agent/pull/160959)), MCP discovery bounding ([#168867](https://github.com/NousResearch/hermes-agent/pull/168867)), ACP clarify free-text ([#169091](https://github.com/NousResearch/hermes-agent/pull/169091)), and ACP reattach after authority retirement ([#169127](https://github.com/NousResearch/hermes-agent/pull/169127)).

**Security note:** [#168290](https://github.com/NousResearch/hermes-agent/issues/168290) — `_summarize_api_error` leaks API keys echoed in JSON error bodies (including custom prefixes/encoded variants). Tagged `type/security`, P3, but should be prioritized.

---

## 6. Feature Requests & Roadmap Signals

User-requested features gaining traction:

- **[#149740](https://github.com/NousResearch/hermes-agent/issues/149740)** *(P2, 4 comments)* — Official Firefox + Chrome extensions so Hermes can drive the user's *real* browser with per-site permissions. This is a core philosophical ask ("do what I can do") and likely a multi-release effort.
- **[#165985](https://github.com/NousResearch/hermes-agent/issues/165985)** *(P2, 1👍)* — RoomLink rejects plain-HTTP LAN addresses, blocking cross-machine Group Chat on private networks. **Likely near-term fix** — small surface, common self-hosted setup.
- **[#165736](https://github.com/NousResearch/hermes-agent/issues/165736)** *(P3, 2👍)* — Desktop Settings redesign: visible back arrow + Settings tree. **Front-end polish; plausible for next minor.**
- **[#93195](https://github.com/NousResearch/hermes-agent/issues/93195)** *(P3, 1👍)* — Authenticated reverse-proxy (X-Remote-User) single login for dashboard. Enterprise/self-host ask.

**Prediction:** LAN RoomLink + Settings navigation are the most likely to land in v1.0.4/v1.1; browser extensions are a larger roadmap item.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Update/backup fragility** on Windows — non-SQLite `.db` files abort backups ([#75724](https://github.com/NousResearch/hermes-agent/issues/75724)); in-place desktop updates keep stale PM dependency generations ([#142998](https://github.com/NousResearch/hermes-agent/issues/142998)); stale code continues serving turns after `--no-gateway-restart` ([#167107](https://github.com/NousResearch/hermes-agent/issues/167107)).
- **Config noise** — false "not recognized" warnings ([#96715](https://github.com/NousResearch/hermes-agent/issues/96715)) and spurious "empty section" warnings ([#149921](https://github.com/NousResearch/hermes-agent/issues/149921)) erode trust in CLI feedback.
- **Bot Mode limits** — no way to compact a forever-chat ([#148272](https://github.com/NousResearch/hermes-agent/issues/148272)).
- **Geo/network** — setup fails for Iranian users ([#169038](https://github.com/NousResearch/hermes-agent/issues/169038)).
- **Skills curator loop** — bundled-skill prune/re-seed creates unbounded timestamped archive dupes ([#166857](https://github.com/NousResearch/hermes-agent/issues/166857)).

**Satisfaction signals:**
- Enthusiastic, detailed bug reports with reproduction steps (e.g., #155907, #168875) indicate a technically engaged user base.
- Positive feature engagement on desktop UX (wake word, Dictate) — users are using voice/desktop heavily.
- Community PRs against the plugin catalogue (Warlock, hermes-pilot pin) show ecosystem growth.

---

## 8. Backlog Watch

Long-open items needing maintainer attention:

| Issue/PR | Age | Why it matters |
|---|---|---|
| [#75724](https://github.com/NousResearch/hermes-agent/issues/75724) Windows backup aborts on non-SQLite `.db` | ~4.5 months | Blocks safe updates for Windows users with Kanban workspaces. |
| [#96715](https://github.com/NousResearch/hermes-agent/issues/96715) False config-key warnings | ~3.5 months | 242 runtime-read paths affected; noisy UX. |
| [#134092](https://github.com/NousResearch/hermes-agent/issues/134092) Cron stuck `delivery_queued` | ~2 months | Job state never reconciles; affects automation reliability. |
| [#93195](https://github.com/NousResearch/hermes-agent/issues/93195) Reverse-proxy dashboard auth | ~3.5 months | Enterprise/self-host blocker. |
| [#149740](https://github.com/NousResearch/hermes-agent/issues/149740) Official browser extensions | ~1 month | High strategic value; needs scoping decision. |
| [#163973](https://github.com/NousResearch/hermes-agent/issues/163973) Canary red | recurring | Release pipeline health; 46 comments with no resolution. |

**Recommendation:** The project would benefit from a focused "stability sprint" addressing the ~4-month-old config/backup/cron cluster before the next feature push. The red canary and accumulated P2 backlog suggest CI and triage capacity may be the current bottleneck.

---

*Digest generated from GitHub activity data for 2026-12-13. All links point to the NousResearch/hermes-agent repository.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-13

## 1. Today's Overview

QwenPaw shows **moderate-to-high maintenance activity** with 7 open issues and 12 PRs updated in the last 24 hours, but **zero new releases** and **zero merged/closed PRs today** (the two closed PRs were closed without merge). The project is currently in a **bug-fixing and stabilization phase**, with a noticeable cluster of issues and fix PRs originating from a single contributor (`yaozy2020`/`lorenzozanee`) targeting the same `main` commit `daf4fbc`. Issue #7976 (official mobile app request) resurfacing after ~3 months signals **accumulating feature demand** from the user base. No new versions or breaking changes were shipped, so the codebase remains at the `2.3.1b3` beta state.

---

## 2. Releases

**None.** No new releases were published in the last 24 hours, and the "Latest Releases" section is empty. The project remains on `main` at commit `daf4fbcc6ebaf3936bdf51ccac465cd2aa51932d` (version `2.3.1b3`).

---

## 3. Project Progress

No PRs were **merged** today. Two PRs were closed without merging (flagged `Close-and-review-later`):

- **PR #9227** — `fix(chats): tolerate a missing per-session transcript database at startup` ([link](https://github.com/agentscope-ai/QwenPaw/pull/9227)) — Closed, not merged. Would have fixed workspace startup aborting when `transcript_catalog.db` references a missing `transcripts/<storage_id>.db`.
- **PR #9226** — `fix(channels): stop replaying Date/Server on SDK WebSocket upgrade` ([link](https://github.com/agentscope-ai/QwenPaw/pull/9226)) — Closed, not merged. Overlaps with open PR #9228 addressing the same root cause (Issue #9219).

**In-flight feature work** (open PRs, no merge yet):
- **PR #9233** — `feat(backup): make conversation history optional` ([link](https://github.com/agentscope-ai/QwenPaw/pull/9233)) — new backup control.
- **PR #8649** — `feat(local-models): add llama.cpp GPU controls and runtime auto-update` ([link](https://github.com/agentscope-ai/QwenPaw/pull/8649)) — part 1 of a 3-PR stacked feature (with #8647 MLX, #8648 Console).
- **PR #8719** — `feat(console): support runtime base-path deployment` ([link](https://github.com/agentscope-ai/QwenPaw/pull/8719)) — size/XXXL, under review, addresses reverse-proxy sub-path deployments.

---

## 4. Community Hot Topics

| Item | Type | Comments | 👍 | Link |
|---|---|---|---|---|
| #9231 — Configurable `summary_model` for scroll continuation-summary | Issue | 2 | 0 | [link](https://github.com/agentscope-ai/QwenPaw/issues/9231) |
| #7976 — Official QwenPaw mobile app (Android) | Issue | 2 | **1** | [link](https://github.com/agentscope-ai/QwenPaw/issues/7976) |
| #9220 — `app --port 0` leaves Relay target at port 0 | Issue | 2 | 0 | [link](https://github.com/agentscope-ai/QwenPaw/issues/9220) |
| #9222 — Inline `chats create` returns HTTP 422 | Issue | 2 | 0 | [link](https://github.com/agentscope-ai/QwenPaw/issues/9222) |
| #9219 — WebSocket upgrade HTTP 500 (duplicate Date) | Issue | 2 | 0 | [link](https://github.com/agentscope-ai/QwenPaw/issues/9219) |

**Underlying needs analysis:**
- **#7976 (mobile app)** is the only item with a reaction and the oldest open item (created 2026-09-24). The user built a *non-official* Android client as a stopgap and explicitly asks the team to ship an official, maintainable one — a clear signal that **mobile access is a real gap** in the product.
- **#9231 (configurable summary model)** reflects power users wanting **fine-grained control over background LLM costs/quality** — they already have a configurable `decision_model` for compaction and want symmetry for scroll summarization.
- The cluster of `yaozy2020` bug reports (#9219, #9220, #9222, #9232, #9234) points to **edge-case hardening needs** around CLI argument handling, port binding, and CI workflows — likely from a contributor stress-testing the standalone deployment path.

---

## 5. Bugs & Stability

Ranked by severity (all reported/updated 2026-12-12 → 2026-12-13):

| Severity | Issue | Description | Fix PR? |
|---|---|---|---|
| **High** | [#9220](https://github.com/agentscope-ai/QwenPaw/issues/9220) | `app --port 0` leaves Relay target at port 0 and channel ingress without host port after startup — breaks dynamic-port deployments. | ✅ PR [#9230](https://github.com/agentscope-ai/QwenPaw/pull/9230) (open) |
| **High** | [#9219](https://github.com/agentscope-ai/QwenPaw/issues/9219) | SDK channel WebSocket upgrade returns HTTP 500 when worker and Uvicorn both supply `Date` — breaks two-workspace SDK channel tests. | ✅ PR [#9228](https://github.com/agentscope-ai/QwenPaw/pull/9228) (open); PR #9226 closed |
| **Medium** | [#9222](https://github.com/agentscope-ai/QwenPaw/issues/9222) | Inline `qwenpaw chats create` returns HTTP 422 due to empty chat ID (`string_too_short` on `storage_id`). | ✅ PR [#9223](https://github.com/agentscope-ai/QwenPaw/pull/9223) (open) |
| **Medium** | [#9232](https://github.com/agentscope-ai/QwenPaw/issues/9232) | Two `ToolsPage` load-recovery tests time out waiting for dialog close in Console CI. | ❌ none yet |
| **Low (tooling)** | [#9234](https://github.com/agentscope-ai/QwenPaw/issues/9234) | AI Code Review leaves old approvals pending after pushes/PR closure → spurious failure notifications 30 days later. | ❌ none yet |

**Stability assessment:** The bug cluster is **concentrated in the CLI/standalone startup and channel ingress paths**, not in core agent logic. Notably, **4 of 5 bugs already have candidate fix PRs open**, indicating a responsive contributor base. The `app --port 0` and WebSocket `Date` bugs are the most impactful for production deployments behind reverse proxies.

---

## 6. Feature Requests & Roadmap Signals

| Request | Issue | Likelihood for next version |
|---|---|---|
| Configurable `summary_model` (or reuse `decision_model`) for scroll continuation-summary | [#9231](https://github.com/agentscope-ai/QwenPaw/issues/9231) | **Medium** — small, well-scoped, follows existing `decision_model` pattern. |
| Official Android mobile app | [#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976) | **Low near-term** — large scope, but strong user demand (has the only 👍). |
| Optional conversation history in backup | PR [#9233](https://github.com/agentscope-ai/QwenPaw/pull/9233) | **Medium** — PR already open, default-on flag preserves compatibility. |
| Runtime base-path deployment (Console) | PR [#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) | **Medium-High** — size/XXXL, under review, fixes a real reverse-proxy deployment gap (#8714). |
| llama.cpp GPU controls + runtime auto-update | PR [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) | **Medium** — part of a 3-PR stack; merge order matters. |

**Prediction:** The next minor release will most likely bundle the **port-binding fix (#9230)**, **WebSocket Date fix (#9228)**, and **inline `chats create` fix (#9223)** as a patch-level stability release, with the **base-path deployment (#8719)** and **local-model GPU controls (#8649)** as the headline features if they clear review.

---

## 7. User Feedback Summary

**Pain points:**
- **Mobile gap** (#7976): Users want to securely connect to their own QwenPaw server from phones; one user resorted to building an unofficial Android client. This is the clearest **unmet need**.
- **Deployment friction**: Multiple reports (#9220, #9219, #9224) show users deploying QwenPaw with dynamic ports, IPv6 hosts, and reverse proxies — and hitting edge cases the current code doesn't handle. This suggests **real-world self-hosting is a primary use case** and needs hardening.
- **CLI ergonomics** (#9222): Documented inline `chats create` fails while the `-f` file form works — a frustrating inconsistency for new users.
- **CI/tooling noise** (#9234): Stale AI Code Review approvals generate failure notifications 30 days later, annoying maintainers and contributors.

**Satisfaction signals:** Users are actively contributing fixes (multiple first-time contributors: #9213, #9223) and building integrations (unofficial mobile client), indicating **strong engagement** despite the friction. No expressions of dissatisfaction with core agent functionality were observed.

---

## 8. Backlog Watch

| Item | Age | Why it needs attention |
|---|---|---|
| [#7976](https://github.com/agentscope-ai/QwenPaw/issues/7976) — Official mobile app | **~80 days** (created 2026-09-24) | Oldest open issue, has the only reaction, clear unmet need, but no maintainer roadmap response visible. |
| [#8649](https://github.com/agentscope-ai/QwenPaw/pull/8649) — llama.cpp GPU controls | **~34 days** (created 2026-11-09) | Under review for over a month; blocks stacked PRs #8647 and #8648. |
| [#8719](https://github.com/agentscope-ai/QwenPaw/pull/8719) — Runtime base-path deployment | **~30 days** (created 2026-11-13) | size/XXXL, under review, fixes a real deployment issue (#8714); risk of staleness given today's CI test flakiness (#9232). |
| [#9232](https://github.com/agentscope-ai/QwenPaw/issues/9232) — Console CI test timeouts | **1 day** | New, no fix PR yet; could block Console-related PRs like #8719 if flakiness persists. |

**Maintainer attention recommended on:** (1) providing a roadmap signal on the mobile app request, and (2) resolving the review bottleneck on the long-running #8649/#8719 PRs, which are blocking two multi-PR feature stacks.

---

*Generated from GitHub activity data for 2026-12-13. All links point to the agentscope-ai/QwenPaw repository.*

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-13

## 1. Today's Overview

ZeroClaw shows **high-velocity, healthy activity** today: 14 active issues were touched and 50 PRs were updated in the last 24 hours, with 47 remaining open and 3 merged/closed. No new releases shipped, consistent with the project being mid-cycle toward the v1.0.0 roadmap (tracked in #12712). The issue mix skews heavily toward **memory subsystem correctness** (5 of 14 issues) and **config/runtime safety**, including one S0 data-loss bug (#13308) and several S2 degradations. The PR pipeline is robust but congested — a large share of open PRs are `size:XL` drafts stacked on each other (notably vrurg's Goal V1 series #12995/#13092/#11882), suggesting the merge queue may become a bottleneck. Overall: **active and progressing, with emerging stability debt in memory persistence and config writes.**

---

## 2. Releases

**None.** No new versions in the last 24h. The project remains in pre-v1.0.0 development; version planning lives in the roadmap tracker #12712.

---

## 3. Project Progress

Three PRs were merged/closed today (only one is visible in the top-20 sample):

- **[CLOSED] #13306** — `fix(ci): bound Android dist builds like other Linux ARM64 legs` — Applies `--jobs 2` cap and memory-swap helper to `aarch64-linux-android` builds, aligning CI resource limits across ARM64 targets. *Infrastructure hardening, not user-facing.* ([PR #13306](https://github.com/zeroclaw-labs/zeroclaw/pull/13306))

**Notable in-flight fixes advancing today** (open but updated):
- **#13310** — SQLite no longer silently overwrites superseded memories ([PR #13310](https://github.com/zeroclaw-labs/zeroclaw/pull/13310))
- **#13311** — Fix Gitea PR comment number parsing from `pull_request_url` ([PR #13311](https://github.com/zeroclaw-labs/zeroclaw/pull/13311))
- **#13307** — Serialize memory budget checks and eviction in a write transaction ([PR #13307](https://github.com/zeroclaw-labs/zeroclaw/pull/13307))
- **#12553** — Scrub bearer headers, URL passwords, and credential query keys ([PR #12553](https://github.com/zeroclaw-labs/zeroclaw/pull/12553))

---

## 4. Community Hot Topics

Ranked by comment activity in the window:

1. **[Issue #12712 — Roadmap to v1.0.0](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)** (8 comments, 1 👍) — The central planning tracker. Replaces the version plan in FND-001 §6. **Underlying need:** community wants visibility into release ordering and scope for v1.0.0.

2. **[Issue #9284 — config flush can overwrite concurrent writes](https://github.com/zeroclaw-labs/zeroclaw/issues/9284)** (7 comments, P1, risk:high) — Open since July, still active. `RpcDispatcher::flush_config` clones under a read lock then awaits `save_dirty()`, creating a race window. **Underlying need:** safe concurrent config mutation in multi-agent daemons.

3. **[Issue #12447 — Wazuh investigation tool](https://github.com/zeroclaw-labs/zeroclaw/issues/12447)** (5 comments) — Opt-in SIEM integration with scoped credentials and sanitized evidence. **Underlying need:** enterprise/security-ops adoption.

4. **[Issue #12816 — VisionOverrideProvider only when vision is set](https://github.com/zeroclaw-labs/zeroclaw/issues/12816)** (2 comments) — Regression from #9720 where all factory providers get wrapped unconditionally. Paired with [PR #13150](https://github.com/zeroclaw-labs/zeroclaw/pull/13150).

**PR-side hot topics** are dominated by vrurg's stacked Goal V1 series ([#12995](https://github.com/zeroclaw-labs/zeroclaw/pull/12995), [#13092](https://github.com/zeroclaw-labs/zeroclaw/pull/13092), [#11882](https://github.com/zeroclaw-labs/zeroclaw/pull/11882)) and JordanTheJet's config-safety XL PRs ([#13292](https://github.com/zeroclaw-labs/zeroclaw/pull/13292), [#13294](https://github.com/zeroclaw-labs/zeroclaw/pull/13294)).

---

## 5. Bugs & Stability

Ranked by severity:

| Severity | Issue | Summary | Fix PR? |
|---|---|---|---|
| **S0 — data loss/security** | [#13308](https://github.com/zeroclaw-labs/zeroclaw/issues/13308) | `memory clear` deletes another agent's memory sharing the same key on SQLite backend | Related: [#13310](https://github.com/zeroclaw-labs/zeroclaw/pull/13310) |
| **S2 — degraded** | [#13305](https://github.com/zeroclaw-labs/zeroclaw/issues/13305) | Forgejo Git channel silently drops `@bot` mentions in PR comments | ✅ [#13311](https://github.com/zeroclaw-labs/zeroclaw/pull/13311) |
| **S2 — degraded** | [#13267](https://github.com/zeroclaw-labs/zeroclaw/issues/13267) | With default `embedder=none`, per-turn memory injection never returns consolidated/daily memories | ❌ none yet |
| **S2 — degraded** | [#13309](https://github.com/zeroclaw-labs/zeroclaw/issues/13309) | Snapshot-key-like heading inside a note body splits it into two memories on recovery | ❌ none yet |
| **P1, risk:high** | [#9284](https://github.com/zeroclaw-labs/zeroclaw/issues/9284) | Config flush can overwrite concurrent writes | ❌ long-open |
| **Regression** | [#12816](https://github.com/zeroclaw-labs/zeroclaw/issues/12816) | VisionOverrideProvider wraps every provider since #9720 | ✅ [#13150](https://github.com/zeroclaw-labs/zeroclaw/pull/13150) |

**Theme:** the memory subsystem is the clear stability hotspot — three distinct bugs (#13267, #13308, #13309) all filed or updated within 48h, plus two open memory PRs (#13307, #13310) racing to fix them.

---

## 6. Feature Requests & Roadmap Signals

Active enhancement requests, with a prediction of likely v0.10 / v1.0 inclusion:

- **[#13258 — Change an agent's model without reloading the daemon (v0.10)](https://github.com/zeroclaw-labs/zeroclaw/issues/13258)** — Explicitly tagged "in v0.10." *High likelihood for next release.*
- **[#13287 — Opt-in masking of personal identity numbers to model providers](https://github.com/zeroclaw-labs/zeroclaw/issues/13287)** — Privacy/compliance driven. Aligns with the credential-scrubbing work in [#12553](https://github.com/zeroclaw-labs/zeroclaw/pull/12553). *Moderate.*
- **[#13268 — `/ws/chat` opt-out of memory consolidation + 20-char floor](https://github.com/zeroclaw-labs/zeroclaw/issues/13268)** — Pairs with #13267 bug; likely addressed together.
- **[#12041 — Gitea/Forgejo feature parity with GitHub](https://github.com/zeroclaw-labs/zeroclaw/issues/12041)** — Reinforced by today's #13305 bug. *Ongoing channel work.*
- **[#12447 — Wazuh investigation tool](https://github.com/zeroclaw-labs/zeroclaw/issues/12447)** — Enterprise SIEM; larger scope, likely post-1.0.
- **[#13301 — Optional `objective` param for Keenable search](https://github.com/zeroclaw-labs/zeroclaw/issues/13301)** — Small, provider-specific.

**Roadmap trackers to watch:** [#12712 (v1.0.0 roadmap)](https://github.com/zeroclaw-labs/zeroclaw/issues/12712) and [#12707 (OIDC refresh grants, ADR-017)](https://github.com/zeroclaw-labs/zeroclaw/issues/12707).

---

## 7. User Feedback Summary

**Pain points expressed today:**
- **Memory reliability is the dominant complaint.** Users report that default configuration (`embedder=none`) breaks recall entirely (#13267), that `memory clear` is destructive across agents (#13308), and that note formatting collides with internal markers (#13309). This is the strongest signal of user frustration in the window.
- **Silent failures are a recurring theme.** #13305 (Forgejo drops mentions with *no log line*) and #9284 (config flush race) both describe failures that occur without warning — users are asking for observability as much as fixes.
- **Privacy/security consciousness is rising.** #13287 (PII masking) and #12447 (scoped Wazuh credentials) show users deploying ZeroClaw in regulated or security-sensitive environments.
- **Operational flexibility requested.** #13258 (hot-swap agent model) reflects multi-agent production use where daemon restarts are costly.

**Satisfaction signal:** The high issue/PR volume and low 👍 counts suggest an engaged but pragmatic user base — people filing bugs rather than upvoting feature requests, which is typical of a technically sophisticated audience.

---

## 8. Backlog Watch

Items needing maintainer attention:

- **[#9284 — config flush race condition](https://github.com/zeroclaw-labs/zeroclaw/issues/9284)** — **Open since 2026-07-23 (~5 months)**, P1, risk:high, `status:accepted` but no fix PR. This is the oldest high-severity item and deserves prioritization; it directly relates to JordanTheJet's config-safety PRs (#13292, #13294) and may be partially addressed there.
- **[#9447 — Anthropic: reject truncated responses and invalid stream terminals](https://github.com/zeroclaw-labs/zeroclaw/pull/9447)** — Open since **2026-07-27 (~5 months)**, `size:XL`, `trusted contributor`, `needs-maintainer-review`. A long-pending provider reliability fix stuck in review.
- **[#11882 — Goal V1 proposal 5/12](https://github.com/zeroclaw-labs/zeroclaw/pull/11882)** — Draft since 2026-10-19; part of a 12-PR stacked series. The whole Goal V1 effort risks stalling without merge sequencing decisions.
- **[#12041 — Gitea/Forgejo parity](https://github.com/zeroclaw-labs/zeroclaw/issues/12041)** — Open since 2026-10-26 with only 1 comment, yet today's #13305 bug confirms the gap is real and user-impacting.
- **[#11701 — bounded agent-rename recovery exception](https://github.com/zeroclaw-labs/zeroclaw/pull/11701)** — Open since 2026-10-13, `needs-author-action`; a small doc-only PR that has lingered.

**Health note:** The project is vibrant but shows classic scaling strain — many large stacked PRs awaiting review, and a handful of months-old P1 items. Clearing #9284 and the #9447 review would meaningfully reduce backlog risk.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*