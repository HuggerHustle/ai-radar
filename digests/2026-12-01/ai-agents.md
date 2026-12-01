# OpenClaw Ecosystem Digest 2026-12-01

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-01 09:51 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-01

## 1. Today's Overview

OpenClaw remains in a very high-velocity development phase, with 500 issues and 500 PRs updated in the last 24 hours, and 2 new releases shipped (v2026.11.13 stable and v2026.12.1-beta.3). The activity split is balanced: 165 issues closed vs. 335 open/active, and 203 PRs merged/closed vs. 297 open — indicating sustained triage throughput but a growing open backlog. However, project health signals are mixed: several **P0/P1 stability issues** remain unresolved (SQLite WAL corruption, Gateway crash-loops, Windows sleep/resume failures), and a notable share of top-commented issues are long-running (some open since September). The release cadence is aggressive (beta.3 within days of the .13 stable), suggesting active stabilization work ahead of a 2026.12 stable cut.

---

## 2. Releases

### v2026.12.1-beta.3 (pre-release)
- **Fixes:**
  - **Gateway recovery:** Webhook deliveries remain available while crash-loop safe mode pauses channels ([#208356](https://github.com/openclaw/openclaw/issues/208356), related [#208355](https://github.com/openclaw/openclaw/issues/208355)) — credit @brandon-julio-t, @obviyus.
  - **Conversation isolation:** Claude forks and their compaction are now kept separate (note truncated in source data).
- ⚠️ **Note:** Release notes are sparse and partially truncated. No breaking changes or migration notes were published for this beta. Users on the beta channel should treat this as a targeted fix release.

### v2026.11.13 (stable)
- **Scale:** 706 commits · 511 PRs · 54 contributors — a large consolidated stable release.
- Release notes and changelog are published in two mirrored formats at [docs.openclaw.ai/releases](https://docs.openclaw.ai/releases/).
- ⚠️ **Caution:** Multiple open issues report **update path failures** into the 2026.11.x line (see Bugs & Stability), so users upgrading from older stable builds (2026.10.x, 2026.11.3–11.9) should review the migration notes before updating.

---

## 3. Project Progress

**Merged/closed PRs today (highlights):**
- [#207812](https://github.com/openclaw/openclaw/pull/207812) — **CLOSED**: Members can now self-link chat accounts (Slack, Telegram, Discord) via a profile code, removing the `operator.admin` requirement. Significant auth/UX improvement.
- [#209917](https://github.com/openclaw/openclaw/pull/209917) — **CLOSED**: CI optimization avoiding full builds for handoff lifecycle tests (91.5s saved per cold invocation).
- [#209916](https://github.com/openclaw/openclaw/pull/209916) — **CLOSED**: CI fix for session-cleanup regression following #209887.

**Closed issues of note:**
- [#209690](https://github.com/openclaw/openclaw/issues/209690) — WhatsApp 405 `client_too_old` channel outage (P1, message-loss) resolved same-day it was filed — fast turnaround on a high-impact regression.
- [#209350](https://github.com/openclaw/openclaw/issues/209350) — chrome-devtools-mcp child process leak (10.3 GiB peak RAM) closed.
- [#112313](https://github.com/openclaw/openclaw/issues/112313) — Long-standing dead-lettered outbound queue entries (diamond lobster rating, open since July) finally closed.

**In-flight advances:** Ask OpenClaw read-only diagnostics ([#205497](https://github.com/openclaw/openclaw/pull/205497), [#205492](https://github.com/openclaw/openclaw/pull/205492)), agent-voice TTS for apps ([#204053](https://github.com/openclaw/openclaw/pull/204053)), and memory provenance hardening ([#209842](https://github.com/openclaw/openclaw/pull/209842)).

---

## 4. Community Hot Topics

| Rank | Item | Comments | Underlying Need |
|---|---|---|---|
| 1 | [#204775](https://github.com/openclaw/openclaw/issues/204775) — Design: prepared-release updates (state, ownership, plan) | 103 | **Update reliability is the #1 community concern.** Users want atomic, rollback-safe updates with clear ownership semantics. |
| 2 | [#191944](https://github.com/openclaw/openclaw/issues/191944) — macOS `gateway stop` fails: "Process ancestry could not be fully inspected" | 39 | Process lifecycle management on macOS needs a more robust inspection fallback. |
| 3 | [#192547](https://github.com/openclaw/openclaw/issues/192547) — Reduce Gateway startup memory on constrained ARM64 hosts | 30 | Self-hosters on Raspberry Pi / low-RAM VPS are hitting OOM before first model response. |
| 4 | [#207162](https://github.com/openclaw/openclaw/issues/207162) — **P0**: SQLite WAL inode replaced under live Gateway → B-tree corruption + SIGKILL | 22 | Data integrity crisis on Linux ext4; users want WAL lifecycle guarantees. |
| 5 | [#140010](https://github.com/openclaw/openclaw/issues/140010) — Windows sleep/resume: 30–60s WebSocket reconnect failures | 18 | Laptop users experience unreliable gateway reachability after wake. |

**Analysis:** The community is disproportionately focused on **update-path reliability and process lifecycle correctness** — not new features. Issues #204775 and #191944 are the clearest signals: the update mechanism (state ownership, rollback, candidate startup validation) is the project's current critical path. Meanwhile, #207162 (P0 data-loss) and the memory/ARM64 cluster indicate self-hosted and constrained-environment users are underserved.

---

## 5. Bugs & Stability

Ranked by severity:

**🔴 P0 — Critical**
- [#207162](https://github.com/openclaw/openclaw/issues/207162) — SQLite WAL sidecar inode replaced under live Gateway on 2026.11.10 (Linux ext4) → B-tree corruption and SIGKILL. **No fix PR yet**; labeled `needs-maintainer-review`, `data-loss`.
- [#137177](https://github.com/openclaw/openclaw/issues/137177) — Built-in `@wecom/wecom-openclaw-plugin@2026.7.2` can no longer be installed (P0, ux-release-blocker).
- [#203065](https://github.com/openclaw/openclaw/issues/203065) — macOS: app-owned bundled Gateway stuck on 2026.11.4; stale-service replacement skipped; credential recovery loop (P0). **Fix shape clear, queueable.**

**🟠 P1 — High**
- [#140010](https://github.com/openclaw/openclaw/issues/140010) — Windows sleep/resume WebSocket reconnect failures (30–60s+).
- [#200224](https://github.com/openclaw/openclaw/issues/200224) — 2026.11.5 beta rejects retired `agents.defaults.heartbeat`, but removing it re-enables heartbeats — update deadlock.
- [#190307](https://github.com/openclaw/openclaw/issues/190307) — Gateway restart leaves agents permanently "degraded" (admission timeout).
- [#209349](https://github.com/openclaw/openclaw/issues/209349) — Gateway main-thread stalls in `findPluginCapturedPackage`; 19s freeze during Google OAuth/plugin reload.
- [#206032](https://github.com/openclaw/openclaw/issues/206032) — Invalid background result placement marker blocks replies in existing sessions.

**🟡 P2 — Notable regressions**
- [#171831](https://github.com/openclaw/openclaw/issues/171831) — Windows 2026.10.2 perf regression: startup 320s vs 55s (vs 2026.9.4).
- [#205430](https://github.com/openclaw/openclaw/issues/205430) / [#205202](https://github.com/openclaw/openclaw/issues/205202) — Multiple **update blockers** (2026.11.3→11.10, 2026.11.9→11.10) failing at `candidate-doctor` with session-repair errors.

**Fix PR status:** Several P0/P1 items lack merged fix PRs. #203065 and #209690 (closed) had fix-shape-clear status; #207162, #140010, and #190307 remain `no-new-fix-pr` / `needs-maintainer-review` — these are the highest-priority gaps.

---

## 6. Feature Requests & Roadmap Signals

**Most likely to land in 2026.12 stable or 2026.12.2:**
- **Self-service chat account linking** ([#207812](https://github.com/openclaw/openclaw/pull/207812)) — already merged; strongly signals a shift toward multi-user Gateway deployments.
- **Ask OpenClaw read-only diagnostics** ([#205497](https://github.com/openclaw/openclaw/pull/205497), [#205492](https://github.com/openclaw/openclaw/pull/205492)) — stacked PRs, part of #203784/#203737; likely a headline feature.
- **Per-agent voice in app replies** ([#204053](https://github.com/openclaw/openclaw/pull/204053)) — closes #204041, waiting on maintainer.

**User-requested, longer horizon:**
- [#140213](https://github.com/openclaw/openclaw/issues/140213) — Multiple policy aliases resolving to one configured model.
- [#136271](https://github.com/openclaw/openclaw/issues/136271) — Dynamic SharePoint site resolution for msteams channel uploads.
- [#137110](https://github.com/openclaw/openclaw/issues/137110) — Telegram `sendDice` support in the message tool (P3).
- [#150238](https://github.com/openclaw/openclaw/issues/150238) — Context budget / skip policy for Skill Workshop on oversized sessions.

**Prediction:** The next stable will prioritize **update reliability + memory provenance correctness** over net-new channel features, given the volume of update-path and provenance issues.

---

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Update reliability is the dominant complaint.** Users report update failures at `package-swap`, `candidate-doctor`, and `candidate-gateway-startup` stages across Windows, macOS, and WSL2, often with rollback leaving the gateway stopped ([#200756](https://github.com/openclaw/openclaw/issues/200756), [#205430](https://github.com/openclaw/openclaw/issues/205430), [#193001](https://github.com/openclaw/openclaw/issues/193001), [#139082](https://github.com/openclaw/openclaw/issues/139082)).
- **Memory provenance is "not fit for use" as shipped** ([#209164](https://github.com/openclaw/openclaw/issues/209164)) — one flagged write silently drops an entire curated memory file, with no clear path to re-trust it ([#205456](https://github.com/openclaw/openclaw/issues/205456)). This is eroding trust in a core feature.
- **Windows platform friction** persists across sleep/resume, cold boot (5–7 min hangs), and antivirus interference ([#139468](https://github.com/openclaw/openclaw/issues/139468)).
- **Data-loss fear** is legitimate: the P0 WAL corruption issue is a field incident on production stable.

**Positive signals:**
- Fast same-day resolution of [#209690](https://github.com/openclaw/openclaw/issues/209690) (WhatsApp outage) shows responsive triage.
- Contributors are actively authoring fixes (54 contributors in the .13 release); CI/test-infra PRs from @vincentkoc indicate investment in developer productivity.
- Self-linking accounts and Ask OpenClaw diagnostics respond directly to long-standing UX friction.

**Use cases observed:** Multi-agent fleets (19–35 agents), Telegram/WhatsApp/Discord group routing, ARM64 self-hosting, Windows laptop/desktop, Apple Watch Talk, and Slack huddle realtime audio.

---

## 8. Backlog Watch

Long-unanswered or stale items needing maintainer attention:

| Issue/PR | Age | Why it matters |
|---|---|---|
| [#134993](https://github.com/openclaw/openclaw/issues/134993) — Gateway pegs one CPU core (filesystem discovery busy loop) | Since 2026-09-01 | P1 crash-loop, macOS arm64; `no-new-fix-pr`, `needs-maintainer-review`. |
| [#140010](https://github.com/openclaw/openclaw/issues/140010) — Windows sleep/resume reconnect failures | Since 2026-09-06 | P1, high-comment, affects every Windows laptop user. |
| [#140161](https://github.com/openclaw/openclaw/issues/140161) — Windows scheduled-task cold boot hangs 5–7 min | Since 2026-09-06 | P1 crash-loop, blocks a common deployment mode. |
| [#139468](https://github.com/openclaw/openclaw/issues/139468) — Norton 360 kills task-launched gateway | Since 2026-09-05 | P2 regression, needs live repro; security-software interaction. |
| [#135704](https://github.com/openclaw/openclaw/issues/135704) — iMessage reply_to_guid bypasses echo cache | Since 2026-09-02 | P1 message-loss, linked PR open but stalled. |
| [#142116](https://github.com/openclaw/openclaw/issues/142116) — Telegram lane ingress wedged after restart recovery | Since 2026-09-08 | P1 session-state/message-loss; `needs-info` blocking. |
| [#193403](https://github.com/openclaw/openclaw/pull/193403) — Preserve fenced identity examples during import | Since 2026-11-05 | Diamond-lobster-rated fix, `waiting on maintainer` — low-risk, high-value. |

**Assessment:** A cluster of **Windows and macOS platform-stability issues has been open for ~3 months with no fix PRs**, which suggests either maintainer bandwidth constraints on platform-specific work or insufficient live repro evidence. These represent the largest unresolved risk to user retention outside the core update path. Prioritizing a Windows/macOS stability sprint, alongside the P0 SQLite corruption fix, would materially improve project health heading into the 2026.12 stable release.

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report
## Open-Source Personal AI Assistant & Agent Ecosystem
**Data window: 2026-12-01 (24h activity)**

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape on 2026-12-01 is bifurcated between **high-velocity core platforms** (OpenClaw, Hermes Agent, QwenPaw, ZeroClaw) and **dormant or nascent projects** (IronClaw, with zero activity). Across active projects, development energy is overwhelmingly directed at **reliability, correctness, and lifecycle hardening** rather than net-new capabilities — a sign the ecosystem is transitioning from "feature race" to "production-readiness race." A consistent, cross-project pain pattern has emerged: **update-path reliability, credential/secret handling, cost-accounting truthfulness, and channel-bridge resilience** are the recurring failure surfaces. Meanwhile, **merge/review throughput — not contributor supply — is the binding constraint** for at least two of the four active projects, indicating maintainer bandwidth is becoming the ecosystem's scarcest resource.

---

## 2. Activity Comparison

| Project | Issues Updated (24h) | Issues Open/Closed | PRs Updated (24h) | PRs Merged/Closed | Releases (24h) | Stability Posture | Health Score |
|---|---|---|---|---|---|---|---|
| **OpenClaw** | 500 | 335 / 165 | 500 | 203 | 2 (1 stable, 1 beta) | Mixed — P0 data-loss open | **B+** (high throughput, unresolved P0) |
| **Hermes Agent** | 50 | 44 / 6 | 50 | **0** | 2 (canary only) | ⚠️ Merge bottleneck | **C+** (velocity high, integration stalled) |
| **QwenPaw** | 4 | ~2 / 2 | 41 | 15 | 0 | Stabilizing (2.3.x beta) | **B** (strong merge rate, critical Feishu bug open) |
| **ZeroClaw** | 42 | 40 / 2 | 50 | 2 | 0 | Pre-v1.0, review backlog | **C+** (48 open PRs, XL review queue) |
| **IronClaw** | 0 | — | 0 | 0 | 0 | Dormant | **N/A** |

**Health scoring rationale:** Composite of merge throughput, unresolved severity-weighted bugs, and release cadence. OpenClaw scores highest on throughput and release velocity but is dragged by a P0 SQLite data-loss incident with no fix PR. Hermes and ZeroClaw both exhibit a **structural review bottleneck** (0 and 2 merges respectively against 50 open PRs each). QwenPaw demonstrates the healthiest merge ratio (15/41) but carries an unfixed critical channel-outage bug.

---

## 3. OpenClaw's Position

**Scale advantage — by an order of magnitude.** OpenClaw operates at roughly **10× the issue/PR volume** of any peer (500 vs. 42–50 daily updates), with a consolidated stable release of 706 commits and 54 contributors. No other project in the set approaches this contributor base or release cadence (2 releases in 24h).

**Advantages vs. peers:**
- **Ecosystem gravity:** OpenClaw functions as the *de facto* reference implementation — the digest framing itself treats it as "core reference." Peer projects (Hermes, ZeroClaw) implicitly track its feature surface (multi-channel routing, MCP, memory provenance, self-hosted gateway).
- **Release discipline:** Only OpenClaw shipped a stable tag in the window; others are on canary/beta lines.
- **Breadth of channels:** WhatsApp, Telegram, Discord, Slack, WeCom, iMessage, Apple Watch — a wider platform matrix than any peer.

**Technical approach differences:**
- OpenClaw runs a **Gateway-centric architecture** with a crash-loop "safe mode," candidate-doctor update validation, and WAL-backed SQLite state — a heavier, more stateful design than QwenPaw's plugin-centric model or ZeroClaw's runtime-ingress migration.
- This architectural depth is precisely what generates its P0 surface (WAL corruption, gateway stalls) — **complexity tax on being the most capable platform.**

**Community size comparison:** OpenClaw's contributor count (54 in one release) exceeds the *total active PR count* of Hermes and ZeroClaw combined. It is the ecosystem's clear center of mass, which also means its stability incidents (the P0 WAL bug) have outsized ecosystem impact.

---

## 4. Shared Technical Focus Areas

The following requirements recur across **multiple projects**, indicating ecosystem-level gaps:

| Theme | Projects | Specific Need |
|---|---|---|
| **Update/restart reliability** | OpenClaw, Hermes, (ZeroClaw roadmap) | Atomic, rollback-safe updates; OpenClaw reports failures at `package-swap`/`candidate-doctor`; Hermes has a stuck restart-obligation state machine (#147873) and update timeouts (#146578). |
| **Credential/secret correctness** | Hermes, ZeroClaw, OpenClaw | Hermes: stale `auth.json` shadowing, empty-pool fail-open (#92124), sudo password caching (#145030). ZeroClaw: MITM egress proxy RFC (#12001). OpenClaw: credential recovery loops (#203065). |
| **Cost/usage observability truthfulness** | ZeroClaw, OpenClaw | ZeroClaw's cost dashboard reports $0.00 / "free" (#11204, #10782, #12660); OpenClaw tracks memory provenance trust (#209164). |
| **Channel-bridge resilience** | QwenPaw, Hermes, OpenClaw, ZeroClaw | Silent channel death: QwenPaw Feishu (#8991) & QQ (#8962); Hermes WhatsApp pairing (#73700); OpenClaw Windows WebSocket reconnect (#140010). |
| **Silent-failure / truthfulness gap** | ZeroClaw, Hermes, QwenPaw, OpenClaw | System *reports* success but does nothing: ZeroClaw skill creation (#11332/#12655), plugin verify (#11336); Hermes false-negative liveness (#132329); QwenPaw misleading "Image loaded" (#8629); OpenClaw degraded-agent state (#190307). |
| **MCP reliability** | ZeroClaw, Hermes, OpenClaw | ZeroClaw connection poisoning (#10807, S1); Hermes OAuth token rotation (#162048), timeout parking (#88661); OpenClaw chrome-devtools-mcp leak (resolved). |
| **Windows platform hardening** | OpenClaw, QwenPaw, Hermes, ZeroClaw | Sleep/resume, path canonicalization (`\\?\C:\`), AV interference, cold-boot hangs — a **cross-project, cross-continent** weakness. |

**Key insight:** The "silent failure" pattern is the ecosystem's most damning shared weakness. Four independent projects each independently surfaced cases where the system's *self-report contradicts its actual state*. This is a **trust-eroding, cross-cutting architectural debt** — not a per-project bug.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|---|---|---|---|---|
| **Feature focus** | Full multi-channel gateway, memory provenance, voice | Desktop UX, plugin/session API, refactor to `bots/` package | Plugin-centric creator/media, Record & Replay | Runtime/provider registry, Goal V1, v1.0 milestone |
| **Target user** | Self-hosters, multi-agent fleets, enterprise gateway operators | Desktop power users, plugin developers | Technical desktop users, content/creator workflows | Self-hosted operators, production infra users |
| **Architecture** | Gateway-centric, stateful, WAL-backed | Package-refactor phase (tools→bots), canary CI/CD | Plugin SDK 1.2.0, channel-worker model | Runtime-ingress migration, canonical provider registry |
| **Maturity stage** | 2026.11.x stable, aggressive cadence | v0.23.5 canary, pre-0.24 structural release | 2.3.x beta, stabilization | Pre-v1.0.0, roadmap-tracked |
| **Release discipline** | Highest (2/24h) | Canary-only | Beta-only | None today |
| **Review throughput** | High (203 merges) | ⚠️ Zero | Moderate (15 merges) | Low (2 merges) |

**Notable:** QwenPaw is the most **merge-efficient** project (37% PR closure rate) and the most focused on **LLM-output parsing robustness** — a differentiated investment in structured-extraction correctness (balanced-JSON, RFC 6901, schema coercion) that peers do not emphasize. ZeroClaw is the most **roadmap-driven**, with explicit v1.0 milestone tracking and a canonical provider-registry effort — positioning for a formal 1.0. Hermes is mid-**architectural refactor** (bots/, terminal_backends/), signaling preparation for a structural 0.24 release.

---

## 6. Community Momentum & Maturity

**Activity tiers:**

- **Tier 1 — Hyperscale (OpenClaw):** 500+ daily updates, 54 contributors/release, dual-track stable+beta. Iterating *aggressively* while simultaneously shipping stability fixes. Momentum is unmatched; risk is a growing open backlog (335 open issues) and unresolved P0.
- **Tier 2 — High-velocity, integration-constrained (Hermes, ZeroClaw):** Both touch 50 PRs/24h but merge 0–2. **Rapid iteration, stalled integration.** This is a *maintainer-bandwidth* pattern, not a contributor-supply problem — external PRs sit 5+ weeks (Hermes), and XL stacks await review (ZeroClaw).
- **Tier 3 — Focused stabilization (QwenPaw):** Lower volume (41 PRs, 4 issues) but the **highest merge ratio** and a clear hardening narrative (2.3.x beta, Windows fixes, parsing robustness). The healthiest *sustainable* cadence in the set.
- **Tier 4 — Dormant (IronClaw):** No activity; excluded from momentum analysis.

**Maturity assessment:** Only OpenClaw has reached "production stable" maturity — and even it is mid-stabilization ahead of a 2026.12 cut. Hermes and ZeroClaw are pre-stable and bottlenecked. QwenPaw is the closest analog to a disciplined stabilization release. **No project in the set has achieved "boring, reliable" status**, which is itself the ecosystem's defining characteristic in late 2026.

---

## 7. Trend Signals

**Seven industry trends extracted from cross-project community feedback:**

1. **Reliability > Features.** The dominant community energy (OpenClaw's #204775 with 103 comments on update design; Hermes' restart-lifecycle bugs; ZeroClaw's cost-truthfulness cluster) is about *trustworthy operation*, not new capabilities. **Developers should treat update-path atomicity and rollback as table-stakes.**

2. **Silent failure is the new critical bug class.** Four projects independently surface "reports success, does nothing" failures (ZeroClaw skills/plugins, Hermes liveness, QwenPaw image handling, OpenClaw degraded agents). **Invest in self-verifying subsystems that assert actual state, not assumed state.**

3. **Cost/observability truthfulness is a trust currency.** ZeroClaw's $0.00 dashboard bug (#11204) and OpenClaw's memory-provenance distrust (#209164) show operators will not tolerate a dashboard that lies. **Instrumentation correctness is a first-class feature.**

4. **Credential handling is the #1 systemic friction.** At least 8 of Hermes' top-30 issues, plus ZeroClaw's MITM-proxy RFC and OpenClaw's credential-recovery loops, point to **secret/credential lifecycle as the ecosystem's most under-engineered surface.**

5. **Channel-bridge fragility scales poorly.** WhatsApp, Feishu, QQ, WeChat, and email bridges all show silent-death or pairing failures across projects. **A shared reconnect/supervision abstraction is a clear ecosystem-level opportunity** (QwenPaw's QQ and Feishu bugs share a likely root cause).

6. **Merge throughput is the ecosystem bottleneck.** With Hermes at 0 merges and ZeroClaw at 2 against 50 open PRs each, **contributor supply is abundant but review bandwidth is scarce.** Projects that solve review automation / maintainer scaling will out-compete peers.

7. **Windows remains the neglected platform.** Four projects independently report Windows-specific friction (path canonicalization, sleep/resume, AV interference, cold-boot hangs). **Cross-platform correctness on Windows is a low-cost, high-impact differentiator** for any project willing to invest.

**Value for AI agent developers:** The ecosystem is signaling that the **hard problems have shifted from "can the agent do X?" to "can the agent do X *reliably, observably, and recoverably*?"** Builders should prioritize (a) verifiable state over assumed state, (b) atomic update/rollback primitives, (c) credential lifecycle correctness, and (d) channel-worker supervision — these are the surfaces where every peer project is bleeding trust today.

---

*Report compiled 2026-12-01 from public GitHub activity digests. Data window: last 24 hours.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date: 2026-12-01** | Source: [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent shows **very high development velocity** on 2026-12-01, with 100 combined Issues/PRs updated in the last 24 hours and two canary releases cut on v0.23.5. However, the activity profile skews heavily toward **accumulation rather than resolution**: 50 PRs were updated but **zero were merged or closed**, and 44 of 50 issues remain open/active. A notable pattern is a large batch of "salvage" PRs opened by maintainer `teknium1` consolidating previously-reviewed community fixes (auth, secrets, dashboard, cron), suggesting the project is clearing a review backlog ahead of a stable release. The open-issue mix reveals persistent friction concentrated in **authentication/credential handling, multi-profile configuration, and platform bridge reliability** rather than core agent capability.

**Activity assessment: High activity, low merge throughput — a bottleneck to watch.**

---

## 2. Releases

Two canary builds were published on the v0.23.5 line:

| Release | Date | Notes |
|---|---|---|
| `canary.20261201T024413Z-v0.23.5` | Dec 01, 2026 | Desktop builds (macOS Apple Silicon DMG linked) |
| `canary.20261130T232922Z-v0.23.5` | Nov 30, 2026 | Same v0.23.5 canary line |

**Analysis:**
- These are **canary/pre-release channel builds**, not stable releases. No semantic-version bump occurred (both remain v0.23.5 canaries), implying rolling commits on the same minor.
- **No breaking changes or migration notes** are documented in the release bodies — the release notes contain only the download table, no changelog section.
- The ~2.5-hour gap between builds indicates an active CI/CD pipeline with frequent canary promotion. Users on stable should not expect these changes until a stable tag is cut.

> ⚠️ **Documentation gap:** Neither release includes a human-readable changelog. Maintainers may want to auto-generate a commit/PR summary into the release body.

---

## 3. Project Progress

**Merged/closed PRs today: 0.** This is the most significant data point in the digest — no code was integrated via PR merge in the 24h window despite 50 open PRs being touched.

**Issues closed today (6):**
- [#18990](https://github.com/NousResearch/hermes-agent/issues/18990) — Re-enable vision for Kimi Coding provider (remove from `_PROVIDERS_WITHOUT_VISION`). Community fix appears to have landed.
- [#132550](https://github.com/NousResearch/hermes-agent/issues/132550) — Desktop renderer freeze (`RangeError: Invalid array length` via TooltipProvider) — resolved against pinned fix.
- [#88661](https://github.com/NousResearch/hermes-agent/issues/88661) — MCP tool timeout parking the server connection / toolset unregistering.
- [#137825](https://github.com/NousResearch/hermes-agent/issues/137825) — OAuth MCP server falsely reporting "not connected" after first call failure.

**In-flight refactors (open PRs):**
- [#162003](https://github.com/NousResearch/hermes-agent/pull/162003) — Bot Mode/Bot Desktop moved from `tools/` → new `bots/` package (backward-compat shims retained).
- [#162014](https://github.com/NousResearch/hermes-agent/pull/162014) — Terminal backends moved from `tools/environments/` → `terminal_backends/`.

These two refactors signal an **architectural cleanup phase**, likely prep for a 0.24 or 1.0 structural release. Both preserve old module-name compatibility.

---

## 4. Community Hot Topics

Ranked by comment count:

### 🔥 #49422 — Customizable Enter/Shift+Enter send behavior (12 comments, 6 👍)
[Issue #49422](https://github.com/NousResearch/hermes-agent/issues/49422) · `type/feature`, `comp/desktop`
> User requests configurable keyboard shortcuts for send vs. newline in the Desktop client, citing WeChat/QQ/Feishu as UX models.

**Underlying need:** The default "Enter sends" is a **high-frequency accidental-trigger friction point**, especially for multilingual (CJK) users who compose with IMEs. The 6 upvotes and 6-month lifespan (created June, still active Dec) suggest this is a widely-felt but under-prioritized UX gap. High merge candidate for a Desktop polish release.

### 🔥 #147873 — Stuck "owed-restart obligation" warning (12 comments)
[Issue #147873](https://github.com/NousResearch/hermes-agent/issues/147873) · `type/bug`, `P2`, `os/macos`
> A gateway PID recorded as both `mapped` and `stopped_unmapped` makes the restart-obligation state machine never clear; every CLI call prints a spurious warning.

**Underlying need:** State-machine robustness in the update/restart lifecycle. This is a **correctness bug that erodes trust in `hermes update`**.

### #73700 — WhatsApp bridge pairing fails with HTTP 405 (9 comments)
[Issue #73700](https://github.com/NousResearch/hermes-agent/issues/73700) · `P2`, `cause/upstream`
> Stale WA Web version from `fetchLatestBaileysVersion()` breaks the noise handshake.

**Underlying need:** Platform-bridge dependency drift. Marked `cause/upstream`, but the user-facing impact (no QR pairing) is severe and ongoing since July.

**Pattern:** The hottest topics cluster around **Desktop UX, update/restart lifecycle, and third-party platform bridges** — not the core reasoning agent.

---

## 5. Bugs & Stability

Ranked by severity (P1 → P3):

### 🔴 P1
- **[#132329](https://github.com/NousResearch/hermes-agent/issues/132329)** — Desktop shows "The reply was cut off" (`stream_drop`) during context compaction, even though the backend reports the session idle and no WebSocket drop occurred. **A false-negative liveness detection** — one of the most damaging UX classes because it makes working sessions look broken. No fix PR visible.

### 🟠 P2 (selected)
- **[#145030](https://github.com/NousResearch/hermes-agent/issues/145030)** — Wrong sudo password is never detected (sudo 1.9 prints "1 incorrect password attempt"; localized output). Wrong password **stays cached, silently pipes to every subsequent sudo**. Security-adjacent; relates to the new sudo-refusal guard PR [#162352](https://github.com/NousResearch/hermes-agent/pull/162352).
- **[#138759](https://github.com/NousResearch/hermes-agent/issues/138759)** — `sdk_transform_bypass` sends `messages` twice → HTTP 400 `duplicate field reasoning_content` on strict serde gateways. **Fix PR likely warranted; no dedicated PR found.**
- **[#137986](https://github.com/NousResearch/hermes-agent/issues/137986)** — Android Gboard taps never reach the PTY (only `beforeinput`, no `keydown`). 3 👍. Mobile dashboard input is effectively broken on affected devices.
- **[#92124](https://github.com/NousResearch/hermes-agent/issues/92124)** — Auxiliary key_env resolution race sends **unauthenticated requests** on startup (fail-open on empty credential). Security-boundary tagged.
- **[#162048](https://github.com/NousResearch/hermes-agent/issues/162048)** — MCP OAuth reuses a rotated refresh token → servers with reuse detection **revoke the sign-in** (RFC 9700 §4.14.2). New (Nov 30).
- **[#119105](https://github.com/NousResearch/hermes-agent/issues/119105)** — Empty credential pool produces generic error; `doctor` misleadingly reports "API key configured."

### 🟡 P3
- **[#75479](https://github.com/NousResearch/hermes-agent/issues/75479)** — Pricing/accounting omits `api_key` in `/models` probe → 401s on LiteLLM.
- **[#146578](https://github.com/NousResearch/hermes-agent/issues/146578)** — `hermes update` timeout on partial-clone installs (10s limit vs ~9.8s lazy fetch).
- **[#40840](https://github.com/NousResearch/hermes-agent/issues/40840)** — Windows tools wizard writes ESC (`\x1b`) as `SEARXNG_URL`, permanently breaking `web_search`. See related fix PR [#162354](https://github.com/NousResearch/hermes-agent/pull/162354).

**Fix PRs present:** [#162352](https://github.com/NousResearch/hermes-agent/pull/162352) (sudo stdin refusal hardening), [#162354](https://github.com/NousResearch/hermes-agent/pull/162354) (control-byte .env sanitization), [#162330](https://github.com/NousResearch/hermes-agent/pull/162330) (Bitwarden 429/5xx cache fallback).

---

## 6. Feature Requests & Roadmap Signals

| Issue | Request | Likelihood for next minor |
|---|---|---|
| [#49422](https://github.com/NousResearch/hermes-agent/issues/49422) | Configurable Enter/Ctrl+Enter send behavior | **High** — small surface, high demand, Desktop focus |
| [#162331](https://github.com/NousResearch/hermes-agent/issues/162331) | Public plugin API to read/resume a session's goal | **Medium** — filed by `hermes-lyra[bot]`; 10 sessions observed stuck, so there's internal motivation |
| [#121131](https://github.com/NousResearch/hermes-agent/issues/121131) | GitHub auth path in `setup tools` wizard + `gh` CLI recognition | **Medium** — onboarding friction |

**Roadmap signal:** The two open refactor PRs ([#162003](https://github.com/NousResearch/hermes-agent/pull/162003), [#162014](https://github.com/NousResearch/hermes-agent/pull/162014)) plus the "salvage" batch strongly suggest **v0.24 is a structural + hardening release**, not a feature release. Expect auth/secret correctness fixes to dominate the next stable tag.

---

## 7. User Feedback Summary

**Pain points (by frequency):**
1. **Credential/auth confusion is the #1 theme.** At least 8 of the top 30 issues concern API keys, credential pools, OAuth refresh, or `.env` parsing ([#21950](https://github.com/NousResearch/hermes-agent/issues/21950), [#86446](https://github.com/NousResearch/hermes-agent/issues/86446), [#159353](https://github.com/NousResearch/hermes-agent/issues/159353), [#143023](https://github.com/NousResearch/hermes-agent/issues/143023), [#55335](https://github.com/NousResearch/hermes-agent/issues/55335)). Users report keys in `config.yaml` being silently shadowed by stale `auth.json`, and `doctor` giving misleading diagnostics.
2. **Update/restart lifecycle trust.** [#147873](https://github.com/NousResearch/hermes-agent/issues/147873) and [#146578](https://github.com/NousResearch/hermes-agent/issues/146578) both erode confidence in `hermes update`.
3. **Platform bridge fragility.** WhatsApp, WeChat, Google Chat, and email platforms each have open delivery/pairing bugs.

**Satisfaction signals:** The kimi-vision issue [#18990](https://github.com/NousResearch/hermes-agent/issues/18990) closing and the desktop freeze [#132550](https://github.com/NousResearch/hermes-agent/issues/132550) resolution show the team **does** ship fixes for well-scoped bugs.

**Dissatisfaction signals:** The **zero-merge day** combined with 6-month-old open issues ([#49422](https://github.com/NousResearch/hermes-agent/issues/49422), [#73700](https://github.com/NousResearch/hermes-agent/issues/73700), [#57931](https://github.com/NousResearch/hermes-agent/issues/57931)) suggests a **review-throughput problem** that contributors and users may perceive as stagnation.

**Localization note:** Multiple auth/stderr issues involve localized (non-English) sudo/system output being misparsed — an internationalization robustness gap.

---

## 8. Backlog Watch

Long-lived or high-impact items needing maintainer attention:

| Item | Age | Why it matters |
|---|---|---|
| [#49422](https://github.com/NousResearch/hermes-agent/issues/49422) Enter/Ctrl+Enter config | ~5.5 months | Top-reacted feature; trivially scoped |
| [#73700](https://github.com/NousResearch/hermes-agent/issues/73700) WhatsApp HTTP 405 pairing | ~4 months | Platform fully unusable for affected users |
| [#57931](https://github.com/NousResearch/hermes-agent/issues/57931) Mem0 OSS false "API key not set" | ~5 months | Blocks self-hosted memory users |
| [#75479](https://github.com/NousResearch/hermes-agent/issues/75479) `api_key` omitted in `/models` probe | ~4 months | Causes spurious 401s on LiteLLM |
| [#145243](https://github.com/NousResearch/hermes-agent/pull/145243) / [#145240](https://github.com/NousResearch/hermes-agent/pull/145240) Google Chat & email PRs | ~5 weeks | Community PRs **still unmerged** — pending review |
| [#144701](https://github.com/NousResearch/hermes-agent/pull/144701) Gateway bounded control reads | ~5 weeks | Latency/queue fix; no merge |

**Key risk:** Several community-authored fix PRs by `skygunner` and `AbdullahPesteli` have been open for 5+ weeks without merge. If this persists, it may **discourage external contribution** — especially given today's zero-merge count.

---

### 📊 Health Snapshot

| Metric | Value | Signal |
|---|---|---|
| Issues updated (24h) | 50 (44 open / 6 closed) | Healthy engagement |
| PRs updated (24h) | 50 (50 open / **0 merged**) | ⚠️ Merge bottleneck |
| Releases | 2 canaries | Active CI |
| Dominant issue theme | Auth/credentials | Needs systemic fix |
| Maintainer activity | High (salvage PR batch) | Triage underway |
| External PR latency | 5+ weeks | ⚠️ Contributor friction |

**Bottom line:** Hermes Agent is **highly active but integration-constrained**. The volume of in-flight work is strong; the lack of merges today is the metric most worth monitoring over the coming week.

---
*Generated for 2026-12-01 from public GitHub activity. Data window: last 24 hours.*

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-01

## 1. Today's Overview

QwenPaw shows **very high development velocity** today, driven almost entirely by pull request activity: 41 PRs updated in the last 24 hours (26 open, 15 merged/closed) against only 4 issue updates. The project is in an active stabilization phase around the 2.3.x beta line (`2.3.1b1`/`2.3.1b2`), with a clear pattern of small, targeted correctness fixes submitted by a handful of prolific contributors. No new releases were cut. The most notable signal is a cluster of defensive-programming fixes in the `qwenpaw-creator` plugin and media/video-memory modules, suggesting the team is hardening LLM-output parsing paths before a stable release. Meanwhile, two channel-reliability bugs (Feishu long-connection loss, QQ reconnect) point to ongoing fragility in messaging-channel integrations.

## 2. Releases

**No new releases in the last 24 hours.** The latest referenced versions in issues/PRs are `2.3.1b1` and `2.3.1b2` (beta), with users on stable `2.2.2.post1`. Release notes are omitted per data availability.

## 3. Project Progress

Today's merged/closed PRs indicate progress in three areas:

**Bug fixes closed:**
- [#8946](https://github.com/agentscope-ai/QwenPaw/pull/8946) — `fix(feishu): keep fenced code intact in table cards` (size/L). Closes the code-block-as-table regression in [#8945](https://github.com/agentscope-ai/QwenPaw/issues/8945).
- [#8997](https://github.com/agentscope-ai/QwenPaw/pull/8997) — `fix(backup): gate agent startup during restore to prevent Windows lock races` (size/L). Addresses `restore_target_busy` / `PermissionError` races during directory swap.
- [#8994](https://github.com/agentscope-ai/QwenPaw/pull/8994) — `fix(windows): fix verbatim-path SQLite URI 500 on chat creation` (size/L). Fixes `HTTP 500` on `POST /api/chats` caused by Tauri's `\\?\C:\...` canonicalized paths.
- [#8983](https://github.com/agentscope-ai/QwenPaw/pull/8983) — `fix(console): show quote action after mouse release and fix inline math line breaks` (size/S).
- [#8842](https://github.com/agentscope-ai/QwenPaw/pull/8842) — `fix(console): stop the web_search config modal from saving untouched values` (size/S), closing #8836.

**Platform/UX fixes in review:**
- [#8999](https://github.com/agentscope-ai/QwenPaw/pull/8999) — QR sign-in state handling (treating expired QR `401` as sign-out is corrected).
- [#8998](https://github.com/agentscope-ai/QwenPaw/pull/8998) — prefill new chat drafts from prompt links (new feature).
- [#8963](https://github.com/agentscope-ai/QwenPaw/pull/8963) — QQ Gateway reconnect resilience after WebSocket cleanup errors (fixes #8962).

**Notable in-progress work:** [#7798](https://github.com/agentscope-ai/QwenPaw/pull/7798) (size/XXXL), an independently installable **Record & Replay** plugin for macOS 14+, still open since September and updated today — a long-running feature effort worth tracking.

The dominant theme today is **Windows Desktop hardening** (three separate Windows-focused fixes) and **parsing robustness** in the creator plugin.

## 4. Community Hot Topics

Activity is concentrated in issues rather than PR comments:

- **[#8629](https://github.com/agentscope-ai/QwenPaw/issues/8629)** — *Oversized historical image re-sent on every model call; stripped retry keeps misleading "Image loaded: <name>" text* (2 comments, updated today, opened 2026-11-08). **Underlying need:** users want correct, honest request-scoped media-rejection handling. When a provider rejects an image for dimension/pixel limits, QwenPaw retries without it but both re-sends the oversized image on every call and misreports a successful load — a cost and trust problem.

- **[#8991](https://github.com/agentscope-ai/QwenPaw/issues/8991)** — *Feishu channel loses connection completely after server-side long-connection rotation: 14 minutes without reconnect, all replies fail with `CHANNEL_NOT_CONNECTED`* (2 comments, opened 2026-11-30). **Underlying need:** reliable, self-healing channel connections. This is the highest-impact open issue: the app process stays healthy and the agent works, but the Feishu channel silently dies with **no reconnect logs, warnings, or errors**, requiring manual intervention.

- **[#8993](https://github.com/agentscope-ai/QwenPaw/issues/8993)** — *Legacy plugin lifecycle integration test exceeds subprocess deadline on Windows* (1 comment). **Underlying need:** CI/test reliability on Windows; the P0 legacy plugin test spawns four fresh Python processes and exceeds `timeout=30`.

- **[#8945](https://github.com/agentscope-ai/QwenPaw/issues/8945)** (CLOSED) — Feishu table cards mis-parsing code blocks (fixed by #8946).

The PR side is dominated by the same author (`passionworkeer`) iterating on a consistent theme — see Section 6.

## 5. Bugs & Stability

Ranked by severity:

| Severity | Item | Status |
|---|---|---|
| **Critical** | [#8991](https://github.com/agentscope-ai/QwenPaw/issues/8991) — Feishu channel permanently disconnects after long-connection rotation; 14-min outage, silent failure, manual recovery required. | OPEN — no fix PR yet. Highest-priority gap. |
| **High** | [#8629](https://github.com/agentscope-ai/QwenPaw/issues/8629) — Oversized historical image re-sent on every model call + misleading UI text. Cost and correctness impact. | OPEN since 2026-11-08 (23 days). |
| **Medium** | [#8993](https://github.com/agentscope-ai/QwenPaw/issues/8993) — Windows integration test exceeds subprocess deadline. CI reliability only. | OPEN. |
| **Low (fixed)** | [#8945](https://github.com/agentscope-ai/QwenPaw/issues/8945) — Feishu renders `|` lines inside code fences as tables/headings. | CLOSED; fix in [#8946](https://github.com/agentscope-ai/QwenPaw/pull/8946). |

**Fix PRs exist for:** the Feishu code-block rendering (#8946, closed) and the QQ reconnect issue ([#8963](https://github.com/agentscope-ai/QwenPaw/pull/8963), under review — a sibling failure mode to #8991). **No fix PR exists for #8991 or #8629.** The pattern of silent channel-thread death (QQ in #8962, Feishu in #8991) suggests a **shared architectural weakness in channel worker supervision/reconnect logic** that may warrant a holistic fix rather than per-channel patches.

## 6. Feature Requests & Roadmap Signals

No explicit feature-request issues today; roadmap signals come primarily from open PRs:

- **[#7798](https://github.com/agentscope-ai/QwenPaw/pull/7798)** — *Record & Replay* as an independently installable plugin (macOS 14+, universal binary, installable via plugin manager on plugin SDK 1.2.0). This is the largest feature in flight and a strong candidate for an upcoming minor release.
- **[#8998](https://github.com/agentscope-ai/QwenPaw/pull/8998)** — prefill new chat drafts from prompt links (small but user-facing).
- **Robustness/parsing hardening cluster** by `passionworkeer` — a large set of correctness fixes that collectively signal investment in LLM-output coercion and structured extraction:
  - [#8915](https://github.com/agentscope-ai/QwenPaw/pull/8915) — balanced-JSON candidate validation
  - [#8917](https://github.com/agentscope-ai/QwenPaw/pull/8917) — longest-valid-JSON scanning in `extract_json`
  - [#8911](https://github.com/agentscope-ai/QwenPaw/pull/8911) — `allOf` support in `_schema_permits_string`
  - [#8933](https://github.com/agentscope-ai/QwenPaw/pull/8933) / [#8932](https://github.com/agentscope-ai/QwenPaw/pull/8932) — video-memory theme coercion, segment capping
  - [#8905](https://github.com/agentscope-ai/QwenPaw/pull/8905) — RFC 6901 JSON-pointer index enforcement
  - [#8907](https://github.com/agentscope-ai/QwenPaw/pull/8907), [#8909](https://github.com/agentscope-ai/QwenPaw/pull/8909) — empty-text-block and null-item guards
  - [#8974](https://github.com/agentscope-ai/QwenPaw/pull/8974) — `max_input_tokens` recognition in OpenAI-compatible discovery

**Prediction:** The next release is likely to be a **2.3.1 stable** consolidating these parsing/robustness fixes plus Windows Desktop fixes; Record & Replay (#7798) remains a later, larger feature.

## 7. User Feedback Summary

- **Reliability is the top pain point.** Issue #8991 describes a production-impacting silent outage on Feishu, and #8629 describes repeated wasteful re-sending of oversized images with misleading status text. Both are trust-eroding failures where the system *appears* healthy while being broken.
- **Channel/file-format edge cases frustrate users.** Feishu users hit incorrect rendering of code blocks/pipelines (#8945) — a content-fidelity issue for technical users sharing code.
- **Windows Desktop remains a friction area**, with three separate bug reports/fixes in 24h (#8994 chat creation 500, #8997 restore lock races, #8993 test timeout).
- **Positive signal:** users are upgrading to betas (`2.3.1b1`/`b2`) and reproducibly filing high-quality, well-documented bug reports (version, commit hash, timestamps, logs) — a healthy, engaged technical user base.

## 8. Backlog Watch

Items needing maintainer attention:

- **[#8629](https://github.com/agentscope-ai/QwenPaw/issues/8629)** — Open since **2026-11-08 (23 days)**, 2 comments, no linked fix PR. A cost/correctness bug that has lingered; deserves triage or an owner.
- **[#7798](https://github.com/agentscope-ai/QwenPaw/pull/7798)** — Open since **2026-09-16 (~11 weeks)**, size/XXXL. A large, likely strategically important feature that has not landed; may need review bandwidth or a rebase plan.
- **[#8739](https://github.com/agentscope-ai/QwenPaw/pull/8739)** — Open since 2026-11-14, console terminal-dock resize bug; small (size/XS) but has sat for over two weeks.
- **[#8991](https://github.com/agentscope-ai/QwenPaw/issues/8991)** — New (2026-11-30) but critical severity; urgent maintainer response recommended given the silent-failure profile and apparent architectural root cause.

---

**Health assessment:** Development throughput is excellent (41 PRs touched, 15 merged/closed), tests and Windows paths are being actively hardened, and the contributor bench (notably `passionworkeer`, `wangfei010313`, `jinglinpeng`) is productive. The main risk is **channel-connection reliability** (Feishu/QQ) and the **aging image-handling bug #8629**, both of which affect production trust more than the numerous small parsing fixes currently landing.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-01

## 1. Today's Overview

ZeroClaw remains a highly active project with 42 issues and 50 PRs updated in the last 24 hours, though the merged/closed ratio (2 closed vs. 48 open PRs) indicates a significant review backlog. No new releases were shipped today, and the project is still pre-v1.0.0, with a public roadmap tracker (#12712) pointing toward that milestone. Activity is heavily concentrated in the runtime, provider, and channel subsystems, with several P1/high-risk bugs around cost accounting and MCP reliability remaining open. The project shows healthy contributor engagement but is carrying a large volume of long-running, high-complexity PRs (many tagged `size:XL`) that appear stalled in review.

---

## 2. Releases

**No new releases today.** No releases to detail.

---

## 3. Project Progress

Only 2 PRs were merged/closed in the last 24h, and two issues were closed:

- **Closed Issue #12228** — [cron update --agent reports success but never reassigns the job's agent](https://github.com/zeroclaw-labs/zeroclaw/issues/12228) — S2 degraded behavior in cron CLI now resolved.
- **Closed Issue #9883** — [Inbound WebP conversion decodes unbounded before the shared image validator runs](https://github.com/zeroclaw-labs/zeroclaw/issues/9883) — S1/P1 security fix (unbounded decode) landed.

On the PR side, **PR #12406** (Parallel web search provider) was closed and may have been merged. The bulk of today's progress is in-flight rather than landed: sustained work continues on the **Goal V1** series (#11882–#11884) and **canonical provider registry** work (#12450, #12452, #12453).

---

## 4. Community Hot Topics

Ranked by comment activity:

1. **[Issue #11204](https://github.com/zeroclaw-labs/zeroclaw/issues/11204)** (7 comments) — OpenRouter cost never ingested; all tokens classified as "free." Directly undermines the cost dashboard — a core trust feature.
2. **[Issue #11332](https://github.com/zeroclaw-labs/zeroclaw/issues/11332)** (7 comments) — Skill review/creation never runs for channel, webhook, or gateway turns. The learning loop is silently inert outside CLI/cron.
3. **[Issue #11336](https://github.com/zeroclaw-labs/zeroclaw/issues/11336)** (6 comments) — `plugin info`/`list --verify` report `[loads]` for plugins the runtime refuses to register. Trust gap between CLI verification and runtime truth.
4. **[Issue #7943](https://github.com/zeroclaw-labs/zeroclaw/issues/7943)** (6 comments) — Feature request for a backend-agnostic realtime voice-host channel (parking-lot).
5. **[Issue #10807](https://github.com/zeroclaw-labs/zeroclaw/issues/10807)** (5 comments, in-progress) — MCP connection permanently poisoned by a single failed recovery attempt.

**Underlying need:** The most-commented threads cluster around two themes — **observability/truthfulness** (cost, plugin status, learning-loop firing) and **resilience** (MCP recovery, voice channels). Users are consistently hitting cases where the system *reports* success but *doesn't* do the work.

---

## 5. Bugs & Stability

Ranked by severity:

| Severity | Issue | Summary |
|---|---|---|
| **S1** | [#10807](https://github.com/zeroclaw-labs/zeroclaw/issues/10807) (in-progress) | MCP connection permanently poisoned by one failed recovery attempt |
| **P1** | [#11204](https://github.com/zeroclaw-labs/zeroclaw/issues/11204) | OpenRouter usage/cost never ingested — dashboard shows $0.00 |
| **P1** | [#10782](https://github.com/zeroclaw-labs/zeroclaw/issues/10782) | Channel reply-intent precheck discards LLM usage — classifier cost never recorded |
| **P2** | [#11332](https://github.com/zeroclaw-labs/zeroclaw/issues/11332) | Skill review/creation never runs for channel/webhook/gateway turns |
| **P2** | [#11336](https://github.com/zeroclaw-labs/zeroclaw/issues/11336) | Plugin verification false-positive on registration |
| **P2** | [#12655](https://github.com/zeroclaw-labs/zeroclaw/issues/12655) | Autonomous skill creation never fires — output shape mismatch |
| **P2** | [#12606](https://github.com/zeroclaw-labs/zeroclaw/issues/12606) | `a2a.client.peers` cannot be set via config set/patch (wrong prefix) |
| **P3** | [#12660](https://github.com/zeroclaw-labs/zeroclaw/issues/12660) | Agent card "this month" spend is actually all-time |
| **P3** | [#11675](https://github.com/zeroclaw-labs/zeroclaw/issues/11675) | ACP session store re-stamps `created_at` on transcript replacement |

**Fix PRs in flight:** [#12878](https://github.com/zeroclaw-labs/zeroclaw/pull/12878) (MCP stdio env leakage), [#12639](https://github.com/zeroclaw-labs/zeroclaw/pull/12639) (spend display), plus ongoing work on #10807. The **cost-accuracy grouping** (#11204, #10782, #12660) is a recurring pattern worth a focused fix.

---

## 6. Feature Requests & Roadmap Signals

- **[#12712 Roadmap to v1.0.0](https://github.com/zeroclaw-labs/zeroclaw/issues/12712)** — tracker defining release order and target dates.
- **[#7943](https://github.com/zeroclaw-labs/zeroclaw/issues/7943)** — Realtime voice-host channel (parking-lot, likely post-v1.0).
- **[#10891](https://github.com/zeroclaw-labs/zeroclaw/issues/10891)** / **[#11012](https://github.com/zeroclaw-labs/zeroclaw/issues/11012)** — Channel provenance through runtime admission; runtime ingress/adapter migration tracker.
- **[#12001](https://github.com/zeroclaw-labs/zeroclaw/issues/12001)** — RFC: MITM egress proxy to hide secrets from the agent.
- **[#12181](https://github.com/zeroclaw-labs/zeroclaw/issues/12181)** — Web managed document upload (Phase 2 slice).
- **[#11768](https://github.com/zeroclaw-labs/zeroclaw/issues/11768)** — Honor `Retry-After` on provider 429s.
- **[#7776](https://github.com/zeroclaw-labs/zeroclaw/issues/7776)** — Free-form `ask_user` over gateway WebSocket.

**Prediction:** The v1.0.0 milestone is the dominant driver. Canonical provider registry (#12450/#12452/#12453), Goal V1 (#11882–#11884), and runtime ingress (#11012) are the most likely to ship before the milestone. Voice-host, MITM proxy, and ACP migration are larger efforts likely landing in post-v1.x or later.

---

## 7. User Feedback Summary

- **Pain points heavily center on cost/observability accuracy.** Multiple users (#11204, #10782, #12660) report the dashboard and reporting layer lying about spend — especially painful for self-hosted operators using OpenRouter or local models.
- **"Silent failure" is a recurring complaint.** Skill creation (#11332, #12655), plugin verification (#11336), and cron agent reassignment (#12228) all share a pattern: the system reports success while doing nothing.
- **Reliability concerns** around MCP connections (#10807, S1) and 429 handling (#11768) suggest production users are running ZeroClaw against real, flaky infrastructure.
- **Positive signal:** contributors are actively filing well-documented follow-ups (`#12188`, `#12317`, `#11767`), which suggests a mature, engaged user base rather than dissatisfaction churn.

---

## 8. Backlog Watch

Long-standing or high-impact items needing maintainer attention:

- **[#7943](https://github.com/zeroclaw-labs/zeroclaw/issues/7943)** — Voice-host channel, open since June 2026, status `parking-lot`.
- **[#7776](https://github.com/zeroclaw-labs/zeroclaw/issues/7776)** — Free-form `ask_user` on gateway, open since June 2026.
- **[#10574](https://github.com/zeroclaw-labs/zeroclaw/issues/10574)** — WASM observer lifecycle callbacks, status `icebox`.
- **[PR #11882](https://github.com/zeroclaw-labs/zeroclaw/pull/11882)**, **[#11883](https://github.com/zeroclaw-labs/zeroclaw/pull/11883)**, **[#11884](https://github.com/zeroclaw-labs/zeroclaw/pull/11884)** — Goal V1 series, open since October 2026, XL size, awaiting review.
- **[PR #12450](https://github.com/zeroclaw-labs/zeroclaw/pull/12450)**, **[#12452](https://github.com/zeroclaw-labs/zeroclaw/pull/12452)**, **[#12453](https://github.com/zeroclaw-labs/zeroclaw/pull/12453)** — Canonical provider registry stack, XL, blocked on reviews/needs-author-action.
- **[PR #12316](https://github.com/zeroclaw-labs/zeroclaw/pull/12316)** — SimpleX messaging + voice notes + encrypted calls, still Draft since Nov 9.
- **[PR #10611](https://github.com/zeroclaw-labs/zeroclaw/pull/10611)** — Anthropic/Bedrock adaptive-thinking support, open since September 2026, needs-author-action.

**Health note:** With 48 open PRs vs. 2 merged and a growing set of `size:XL` PRs awaiting review, the project's main bottleneck is **reviewer throughput**, not contributor supply. Prioritizing the cost-accuracy bug cluster and unblocking the Goal V1 / provider-registry stacks would materially improve both velocity and user trust.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*