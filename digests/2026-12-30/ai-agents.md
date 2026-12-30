# OpenClaw Ecosystem Digest 2026-12-30

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-30 01:50 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-30

## 1. Today's Overview

OpenClaw shows **very high activity** with 500 issues and 500 PRs updated in the last 24 hours, a healthy open/closed balance (276 active issues vs. 224 closed; 305 open PRs vs. 195 merged/closed), and a fresh release (v2026.12.23, 209 commits / 183 PRs / 69 contributors). Activity is broad but heavily weighted toward **bug triage and stability work** across session-state, gateway, and channel integrations. The issue tracker is dominated by long-lived, high-severity bugs (P0/P1) that carry multiple clawsweeper labels, indicating an active automated triage pipeline but also a growing maintenance backlog with several items stale since September–November. Release cadence is rapid (weekly versioned releases), and the project appears to be in a mature, high-throughput phase where the primary risk is **accumulating unresolved P0/P1 regressions** rather than lack of contribution.

## 2. Releases

**v2026.12.23** (latest, released 2026-12-23)
- Scale: 209 commits · 183 pull requests · 69 contributors
- Notes: [docs.openclaw.ai/releases](https://docs.openclaw.ai/releases/20...)
- Metadata tag: `openclaw-release-publication:docs-v1`
- The provided snapshot does not include explicit breaking-change or migration sections; release notes and changelog are stated to contain identical content in two formats. **No confirmed breaking changes or migration notes are available in this data.**

## 3. Project Progress

- **195 PRs merged/closed** in the last 24h window, spanning CLI, gateway, agents, UI, extensions (codex, browser, memory-core, acpx, voice-call), and docs.
- Notable fixes advanced/landed:
  - `fix(cron)`: clear stale nested failure destination on mode switch ([#235621](https://github.com/openclaw/openclaw/pull/235621))
  - `fix(install)`: install-cli now names a next step when Alpine apk Node has unsafe SQLite ([#235931](https://github.com/openclaw/openclaw/pull/235931), closed)
  - `fix(doctor)`: report why plugin session repair lost its lease ([#235940](https://github.com/openclaw/openclaw/pull/235940), closed)
  - `fix(memory)`: skip unused read spies and reuse reindex test setup ([#235907](https://github.com/openclaw/openclaw/pull/235907), closed)
  - `fix(acpx)`: report exhausted Antigravity generation as failed ([#235946](https://github.com/openclaw/openclaw/pull/235946), closed)
- A large cluster of **P1 security/session-state PRs** is in review (voice-call resource bounding, shared sandbox workspace separation, Codex sandbox read policy, nativeControlAuth matching), signaling the project is actively hardening boundaries rather than purely adding features.

## 4. Community Hot Topics

Sorted by comment count (issues):

1. [#185111](https://github.com/openclaw/openclaw/issues/185111) — **47 comments**, P1, diamond lobster. Large-session context reads scan full transcript before applying model-context limits (19–25s snapshot reads on a 231k-event Telegram session). *Underlying need: performance ceiling on long-lived sessions.*
2. [#200224](https://github.com/openclaw/openclaw/issues/200224) — **22 comments**, P0. Beta update refuses retired `agents.defaults.heartbeat`, but removing it on stable re-enables heartbeats. *Need: safe config migration path.*
3. [#130257](https://github.com/openclaw/openclaw/issues/130257) — **22 comments**, P2. Tasks ledger records no tokens/cost for delegated ACP runs (parent $0.04 vs. child $14.14). *Need: cost attribution for sub-agents.*
4. [#130247](https://github.com/openclaw/openclaw/issues/130247) — **21 comments**, P3. Cron jobs cannot end: no `--until`/`--max-runs`, no cumulative run counter. *Need: schedulable run lifecycle.*
5. [#156571](https://github.com/openclaw/openclaw/issues/156571) — **16 comments**, P1, 1👍. Model-catalog worker leaks 1–3 GB/min of plugin source captures into tmp, filling disk. *Need: temp-file lifecycle management.*

Most active PRs: [#235621](https://github.com/openclaw/openclaw/pull/235621), [#235954](https://github.com/openclaw/openclaw/pull/235954), [#234982](https://github.com/openclaw/openclaw/pull/234982), [#235948](https://github.com/openclaw/openclaw/pull/235948) (all opened/updated today).

**Pattern:** The community's most engaged threads cluster around **long-session scaling, cost/observability, and config/update safety** — i.e., operational maturity concerns, not missing headline features.

## 5. Bugs & Stability

Ranked by severity:

**P0 / crash-loop / release-blocker**
- [#200224](https://github.com/openclaw/openclaw/issues/200224) — heartbeat migration deadlock on beta update (no fix PR; needs maintainer review).
- [#164800](https://github.com/openclaw/openclaw/issues/164800) — managed update stalls after Doctor with Gateway stopped (crash-loop, stable maturity, no fix PR).
- [#152252](https://github.com/openclaw/openclaw/issues/152252) — config write stamps `utilityModelSeparation`; older Gateway hard-fails startup (exit 78), systemd stays down.
- [#173204](https://github.com/openclaw/openclaw/issues/173204) — Control UI "Add agent" spins forever; no RPC reaches gateway.
- [#228040](https://github.com/openclaw/openclaw/issues/228040) — macOS app Reload doesn't clear stale WKWebView cache after Gateway update.

**P1**
- [#185111](https://github.com/openclaw/openclaw/issues/185111) — large-session context read latency (see Hot Topics).
- [#156571](https://github.com/openclaw/openclaw/issues/156571) — model-catalog tmp file leak (1–3 GB/min, ~1👍).
- [#164979](https://github.com/openclaw/openclaw/issues/164979) — GPT-Live outbound calls: callee "hello" reaches model before opening line (message-loss).
- [#150795](https://github.com/openclaw/openclaw/issues/150795) — `ask_user` after `sessions_yield` never reaches Telegram (security, message-loss).

**P2 regressions (notable)**
- [#213334](https://github.com/openclaw/openclaw/issues/213334) — update ownership detection fails for npm global installs on Windows (regression).
- [#233391](https://github.com/openclaw/openclaw/issues/233391) — single short-message save re-reads whole chat window; other chats block.
- [#216716](https://github.com/openclaw/openclaw/issues/216716) — main session transcript grows unbounded; `/new` never rotates session id.
- [#208720](https://github.com/openclaw/openclaw/issues/208720) — Windows chat spends minutes in local turn prep (153s+ observed).
- [#208896](https://github.com/openclaw/openclaw/issues/208896) — agent DB write holds of 6–12s on 3 GB agent DB.

**Fix PRs present:** Several P2 items have queueable/clear fix shapes ([#164941](https://github.com/openclaw/openclaw/issues/164941), [#204135](https://github.com/openclaw/openclaw/issues/204135), [#233391](https://github.com/openclaw/openclaw/issues/233391)), and multiple closed PRs today address adjacent lease/install issues ([#235940](https://github.com/openclaw/openclaw/pull/235940), [#235931](https://github.com/openclaw/openclaw/pull/235931)). The P0 cluster remains largely without landed fixes.

## 6. Feature Requests & Roadmap Signals

Active feature requests:
- [#164965](https://github.com/openclaw/openclaw/issues/164965) — voice-call call-language setting (classic calls hardcoded en-US).
- [#56349](https://github.com/openclaw/openclaw/issues/56349) — unbypassable outbound policy enforcement (single pre-send boundary).
- [#162164](https://github.com/openclaw/openclaw/issues/162164) — opt-in personal identity in iOS/macOS while preserving Shared owner.
- [#199209](https://github.com/openclaw/openclaw/issues/199209) — consistent naming ("OpenClaw" vs "Control UI" vs "dashboard").

In-flight feature PRs likely shaping the next release:
- [#232415](https://github.com/openclaw/openclaw/pull/232415) — one-turn Fast mode selection for `sessions_send`/Gateway agent request.
- [#233846](https://github.com/openclaw/openclaw/pull/233846) — honor timeout preferences across Gateway calls, jobs, runtime workers (split 2 of 4).
- [#234961](https://github.com/openclaw/openclaw/pull/234961) — bound inbound voice-call + realtime stream resources.

**Prediction:** The next version will lean toward **operational hardening** (timeouts, resource bounds, sandbox isolation, auth) rather than large user-facing features. Voice-call language support and outbound policy enforcement are strong candidates for 2027.Q1 if maintainer bandwidth allows.

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Long-session degradation** is the dominant theme: context snapshot reads (19–25s), transcript hydration at ~76k active events, unbounded main-session transcripts, `/new` not rotating session ids, and blocked chat saves. Users on Telegram and Docker/self-hosted vLLM are most affected.
- **Update/upgrade fragility**: managed updates stalling after Doctor, config keys causing exit-78 startup failures, npm→managed migration misclassification on Windows, macOS APFS renumbering breaking repair.
- **Cost opacity**: delegated ACP sub-agent spend is unattributable ($0.04 parent vs. $14.14 child).
- **Channel reliability**: Telegram outbound silently skipped, scheduled edits failing on alias authority, GPT-Live identity answering as generic ChatGPT.
- **UI/UX friction**: Add-agent infinite spinner, Workboard "No cards match" despite data, avatar uploads inlining base64 into `IDENTITY.md`.
- Positive signal: high contributor count (69) and rapid weekly releases suggest an engaged, functioning community despite the backlog.

## 8. Backlog Watch

Long-unanswered / maintainer-attention-needed items:

| Issue | Age | Severity | Status |
|---|---|---|---|
| [#56349](https://github.com/openclaw/openclaw/issues/56349) outbound policy enforcement | since 2026‑03‑28 | P2, security | needs product + security review |
| [#130247](https://github.com/openclaw/openclaw/issues/130247) cron cannot end | since 2026‑08‑26 | P3 | stale, no fix PR |
| [#130257](https://github.com/openclaw/openclaw/issues/130257) ACP cost attribution | since 2026‑08‑26 | P2 | stale, no fix PR |
| [#152252](https://github.com/openclaw/openclaw/issues/152252) config exit-78 crash | since 2026‑09‑18 | P0 | bulk-filed, no fix PR |
| [#150795](https://github.com/openclaw/openclaw/issues/150795) ask_user/Telegram loss | since 2026‑09‑17 | P1, security | needs live repro |
| [#164800](https://github.com/openclaw/openclaw/issues/164800) managed update stall | since 2026‑10‑04 | P0, crash-loop | needs info |
| [#164941](https://github.com/openclaw/openclaw/issues/164941) agent DB maintenance lease | since 2026‑10‑04 | P2 | fix-shape clear, queueable |
| [#173204](https://github.com/openclaw/openclaw/issues/173204) Add-agent spinner | since 2026‑10‑15 | P0 | needs info |
| [#209573](https://github.com/openclaw/openclaw/issues/209573) 79k active transcript events | since 2026‑11‑30 | P2 | waiting on maintainer |
| [PR #174071](https://github.com/openclaw/openclaw/pull/174071) browser click timeout on history update | since 2026‑10‑16 | P2 | waiting on author |

**Assessment:** OpenClaw is a **high-velocity, contributor-rich project** with a functioning triage pipeline (visible via consistent clawsweeper labeling and severity rating). The main health risk is the **growing tail of stale P0/P1 items** — especially update/config safety and long-session performance — where fix shapes are clear but maintainer review or product decisions are the bottleneck. Prioritizing the P0 cluster (heartbeat migration, exit-78 startup, update stall, Add-agent spinner) would materially improve release-blocker posture for the next version.

---
*Generated from the provided GitHub snapshot; links point to `openclaw/openclaw`. Some release-notes URLs in the source were truncated ("…/20"), so they are not reproduced in full.*

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report: AI Agent & Personal AI Assistant Open-Source Ecosystem
**Reporting date:** 2026-12-30 | **Projects analyzed:** OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent open-source landscape in late 2026 is **maturing rapidly into an operations-focused discipline**, where the dominant engineering concerns have shifted from "can the agent do it?" to "can the agent do it safely, cheaply, and at scale?" The five projects surveyed reveal a clear segmentation: a high-throughput reference implementation (OpenClaw), a security-conscious research-adjacent agent (Hermes), a consolidation-phase Chinese-ecosystem agent (QwenPaw), a security-hardening-first project (ZeroClaw), and a dormant entrant (IronClaw). Across all active projects, the most engaged community threads cluster around **long-session performance, cost/observability, credential scoping, cross-platform parity, and update/migration safety** — signals that the ecosystem's adopters are moving from experimentation into production deployment. Meanwhile, the prevailing structural challenge is not contribution volume but **maintainer review bandwidth**: nearly every active project shows an open-heavy issue/PR ratio and multi-month stalled PRs, indicating the ecosystem's bottleneck has migrated from code generation to governance.

---

## 2. Activity Comparison

| Project | Issues (24h updated) | PRs (24h updated) | Open/Closed Balance | Release Status | Health Score* |
|---|---|---|---|---|---|
| **OpenClaw** | 500 | 500 | 276 open / 224 closed issues; 305 open / 195 merged PRs | ✅ v2026.12.23 (weekly cadence) | **8.5 / 10** — High velocity, growing P0 tail |
| **Hermes Agent** | 50 | 50 | 41 open / 9 closed issues; 46 open / 4 merged PRs | 🟡 Canary `v1.1.2+canary` (daily-ish) | **7.0 / 10** — Security-strong, merge lag |
| **IronClaw** | 0 | 0 | — | ❌ No activity | **N/A — Dormant** |
| **QwenPaw** | 14 | 25 | 13 open / 1 closed issues; 22 open / 3 closed PRs | ❌ No release today (stable `2.3.1.post1`) | **6.5 / 10** — Responsive triage, regression-prone |
| **ZeroClaw** | 27 | 50 | 22 open / 5 closed issues; 46 open / 4 merged PRs | ❌ No release (3 advisory-scan failures) | **6.0 / 10** — High velocity, review bottleneck |

\* **Health score** is a composite assessment (0–10) weighing throughput, merge rate, release cadence, unresolved critical bugs, security posture, and backlog age. It is directional, not a formal metric.

**Reading the table:** OpenClaw operates at roughly **10× the update volume** of its nearest peer, reflecting its status as the ecosystem's reference implementation. ZeroClaw and Hermes both exhibit a "high-input, low-output" pattern (≈46:4 open:merged PRs), which is the single most consistent health risk across the ecosystem. QwenPaw is smaller but shows the most responsive same-day fix behavior. IronClaw's zero activity should be treated as either a maintenance hiatus or project abandonment pending confirmation.

---

## 3. OpenClaw's Position

### Advantages vs. Peers
- **Scale moat:** 500 issues + 500 PRs updated daily, 69 contributors per release cycle, and weekly versioned releases. No peer approaches this cadence (Hermes and ZeroClaw run ~50/50 daily with 4–9 merged items; QwenPaw runs ~14/25).
- **Reference status:** OpenClaw is positioned as the "core reference" — its architectural decisions (session state model, gateway/channel abstraction, clawsweeper triage pipeline) are implicitly the ecosystem baseline others react to.
- **Breadth of integration:** Active work spans CLI, gateway, agents, UI, extensions (codex, browser, memory-core, acpx, voice-call) — a surface area no competitor matches.

### Technical Approach Differences
- **From peers:** OpenClaw emphasizes **operational hardening at scale** (timeouts, resource bounds, sandbox isolation, nativeControlAuth matching) rather than the security-review-driven PR clusters seen in Hermes/ZeroClaw. Its release rhythm is production-oriented (weekly versioned), whereas Hermes ships canary builds and QwenPaw ships patch/post releases.
- **Architecture signal:** OpenClaw's P0 cluster — heartbeat migration deadlock, exit-78 config crashes, managed-update stalls — is a *class* of problem unique to a project with a large installed base and complex managed-update paths. Peers have not yet accumulated this debt because they have fewer production deployments.

### Community Size Comparison
- **Contributors:** 69 per release cycle (OpenClaw) vs. repeat-commentator/small-contributor bases in ZeroClaw (vadelma-agent, tidux, IftekharUddin, atheerium) and QwenPaw (multiple first-time contributors).
- **Engagement depth:** OpenClaw's top thread has 47 comments; Hermes's has 8; QwenPaw's has 4. This ~6–10× engagement gap mirrors the scale difference.
- **Risk:** OpenClaw's size also produces its primary weakness — a growing tail of stale P0/P1 issues (some since September) where fix shapes are clear but **maintainer review is the bottleneck**.

---

## 4. Shared Technical Focus Areas

The following requirements surface independently across **two or more** projects, indicating ecosystem-level demand rather than project-specific bugs:

| Cross-Cutting Need | Projects | Specific Evidence |
|---|---|---|
| **Long-session / context scaling** | OpenClaw, Hermes, QwenPaw | OpenClaw #185111 (19–25s snapshot reads, 231k events); Hermes #14821 (72 cron sessions/day); QwenPaw #9508 (base64 media stalls near compaction) |
| **Cost & token observability** | OpenClaw, QwenPaw | OpenClaw #130257 (ACP cost unattributable: $0.04 parent vs $14.14 child); QwenPaw #9540 (~5.3K chars duplicated per request) |
| **Credential scoping / privacy isolation** | Hermes, ZeroClaw | Hermes PR #178317 (opt-in private memory, owner-only); ZeroClaw RFC #12422 (scoped operator-managed outbound credentials) |
| **Session lifecycle control** | OpenClaw, Hermes | OpenClaw #130247 (cron cannot end — no `--until`/`--max-runs`); Hermes #14821 (named/resumable cron sessions) |
| **Update / migration safety** | OpenClaw, QwenPaw | OpenClaw #200224 (heartbeat migration deadlock), #152252 (exit-78 startup); QwenPaw #9552/#9549 (backup/restore broken) |
| **Cross-platform parity (macOS/Windows)** | Hermes, QwenPaw, ZeroClaw | Hermes #177496 (`max_in_progress=None` on macOS); QwenPaw #9530 (Windows subprocess hang); ZeroClaw #13830 (Docker/DinD sandbox mounts) |
| **Multi-agent / multi-instance coordination** | Hermes, ZeroClaw | Hermes #14853 (Discord agents can't see each other, top reaction); ZeroClaw Goal Mode V1 (17-slice) + Compose execution scopes |
| **OpenAI-compatible API surface** | ZeroClaw | ZeroClaw #8550 (`/v1/chat/completions` — blocks Open WebUI, LobeChat integration) |
| **Supply-chain / dependency hygiene** | ZeroClaw | Three consecutive advisory-scan failures (RUSTSEC-2026-0691..0704, 0724), 10 advisories unresolved 8+ days |

**Synthesis:** The two strongest recurring themes are **(a) session/context lifecycle management** (all three active peers + OpenClaw) and **(b) trust boundaries** — credential scoping, privacy isolation, and sandbox/proxy correctness. Notably, **no project's top community thread is a headline feature request**; the engagement is concentrated on operational maturity.

---

## 5. Differentiation Analysis

### Feature Focus
- **OpenClaw** — Broad platform play: voice-call, browser, codex/acpx, memory-core. Emphasis on **operational hardening at scale** (resource bounds, sandbox isolation, auth matching). Feature direction: one-turn fast mode, cross-call timeout preferences.
- **Hermes Agent** — Security-and-privacy-first with a **multi-agent collaboration** bet (Discord channel orchestration). Strong accessibility posture (`display.reduced_motion`). Emphasis on A2A audit masking, prompt redaction, skill-scan rules.
- **QwenPaw** — Ecosystem-integrated agent (Qianwen AI provider presets, SystemOne decision models, ChatNext). Focused on **provider onboarding and UI polish** (MCP card alignment, Markdown renderer deferral). Tightest Chinese-ecosystem alignment.
- **ZeroClaw** — **Security hardening and credential architecture** as primary identity (Firejail sandboxing, shell-tool allowlist, OIDC refresh grants, RFC-driven credential model). Goal Mode is the flagship multi-agent roadmap.
- **IronClaw** — No active differentiation signal in this window.

### Target Users
- **OpenClaw:** Production/self-hosted operators, multi-channel deployments (Telegram, Docker, self-hosted vLLM), enterprise-adjacent.
- **Hermes Agent:** Power users and researchers running specialized multi-instance setups; privacy-sensitive and accessibility-conscious users.
- **QwenPaw:** Chinese-ecosystem developers and enterprise users integrating Alibaba-adjacent providers; UI-centric users.
- **ZeroClaw:** Security-conscious operators, enterprise contributors (e.g., Wagent, LLC / aiapi.network corporate CLA), sandbox-heavy deployments.

### Technical Architecture
- **OpenClaw:** Gateway/channel abstraction + agents + extensions; modular, high-throughput, managed-update-aware.
- **Hermes Agent:** TUI + Desktop + gateway; profile isolation, shell-hook guards, A2A protocol emphasis; known god-file debt (DiscordAdapter, 9,841 lines).
- **QwenPaw:** Console + Harness architecture; ChatNext as emerging default; multi-Harness switching in review (XXXL scope).
- **ZeroClaw:** Rust-based (RUSTSEC advisories); cron scheduler extraction into `zeroclaw-cron`; precondition gates; Firejail sandboxing.

**Key architectural divergence:** OpenClaw and Hermes compete on **integration surface and configuration depth**; ZeroClaw and QwenPaw compete on **hardening and ecosystem integration** respectively. This is a classic platform-vs.-specialist split, with no project yet claiming full dominance in the security-and-scale quadrant.

---

## 6. Community Momentum & Maturity

### Activity Tiers

| Tier | Projects | Characteristics |
|---|---|---|
| **Tier 1 — Hyper-scale, iterating fast** | OpenClaw | Weekly releases; 500/500 daily updates; broad contributor base; risk = backlog accumulation |
| **Tier 2 — High-velocity, security-focused** | Hermes Agent, ZeroClaw | ~50/50 daily updates; active security PR clusters; risk = merge/review bottleneck |
| **Tier 3 — Focused, responsive** | QwenPaw | ~14/25 daily updates; same-day fix PRs; risk = regression density on stable line |
| **Tier 4 — Dormant** | IronClaw | Zero activity; status unconfirmed |

### Iterating vs. Stabilizing
- **Rapidly iterating:** OpenClaw (feature + hardening mix), ZeroClaw (security architecture via RFC #12422 and Goal Mode V1), Hermes (security sweep + multi-agent exploration).
- **Stabilizing:** QwenPaw is explicitly in a **post-release stabilization phase** (2.3.1.post1 → 2.3.2), with backup/restore and notification subsystems identified as squad-level fix targets.
- **Consolidating:** ZeroClaw shows a pattern of **consolidation sprints** (closing April-opened Hermes issues is the parallel; QwenPaw's same-day fix clusters are its analog).

### Maturity Signals
- **OpenClaw:** Mature, production-grade — evidenced by managed-update path complexity and enterprise-grade P0 class of bugs.
- **Hermes:** Maturing — security review sweep and batch backlog burn-down (April issues closed today) suggest deliberate cleanup.
- **QwenPaw:** Mid-maturity — responsive but regression-prone; contributor pipeline healthy (first-time contributors active).
- **ZeroClaw:** Maturing rapidly on security — enterprise contributor interest (corporate CLA request) confirms commercial pull.
- **IronClaw:** Unknown.

---

## 7. Trend Signals

The following industry trends are extractable from cross-project community feedback, with direct value for AI agent developers:

### Trend 1 — The "Operations Tax" Is Now the Dominant Cost Center
Across OpenClaw, Hermes, and QwenPaw, the highest-engagement threads are **not** about agent capability but about **session bloat, cost opacity, and config safety**. For developers: **instrument token/cost attribution and session lifecycle primitives from day one** — retrofitting these is costly and becomes the top user complaint. OpenClaw's $0.04 vs. $14.14 sub-agent cost gap and QwenPaw's 5.3K-char-per-request duplication are cautionary examples.

### Trend 2 — Security Is Shifting Left into Architecture, Not Patches
Hermes (A2A audit masking, skill-scan rules, profile isolation) and ZeroClaw (RFC #12422 credential scoping, shell allowlist bounds, Firejail) are both treating security as **cross-cutting architecture** rather than point fixes. ZeroClaw's RFC-driven approach — with six dependent PRs — is the model to watch. For developers: **scoped, write-only credentials and unbypassable outbound policy boundaries** are emerging as table-stakes (cf. OpenClaw #56349).

### Trend 3 — Multi-Agent Coordination Is the Next Frontier — and It's Unsolved
Hermes's top-reacted issue (#14853, agents can't see each other in Discord) and ZeroClaw's Goal Mode V1 series both point to **multi-agent orchestration** as the leading strategic demand. Loop/cascade prevention is a recurring sub-concern. For developers: **inter-agent visibility + loop control primitives** are an underexploited differentiation opportunity.

### Trend 4 — Cross-Platform Parity Is a Silent Quality Killer
macOS/Windows defects appear in Hermes, QwenPaw, and ZeroClaw digests, often traced to **Linux-only fallback logic** (Hermes `max_in_progress=None`; QwenPaw Windows subprocess hangs). For developers: **platform parity testing should be a CI gate**, not a post-release fix.

### Trend 5 — Supply-Chain Hygiene Is Being Deprioritized at Peril
ZeroClaw's three consecutive advisory-scan failures (10 RUSTSEC advisories, 8+ days unresolved) contrast sharply with its security-hardening identity. For developers: **dependency-vulnerability SLAs are becoming a trust signal** — inconsistency here undermines security positioning.

### Trend 6 — The Maintainer Bandwidth Ceiling Is the Ecosystem's Real Bottleneck
Every active project shows an open-heavy ratio and multi-month stalled PRs (#47946, #26506, #71259 in Hermes; #8020 in QwenPaw; #12744 in ZeroClaw). For developers and adopters: **project health assessments should weight merge/close throughput over contribution volume** — a 46:4 open:merged ratio is a latency warning, not a popularity signal.

### Trend 7 — OpenAI-Compatible API Surface Remains a Fragmentation Risk
ZeroClaw's #8550 (open ~6 months) shows that lack of a standard-compatible endpoint **blocks entire client ecosystems** (Open WebUI, LobeChat). For developers: **interoperability with the OpenAI API contract is a low-cost adoption multiplier** and should be prioritized early.

---

## Summary Scorecard

| Dimension | OpenClaw | Hermes | QwenPaw | ZeroClaw |
|---|---|---|---|---|
| Velocity | ★★★★★ | ★★★★ | ★★★ | ★★★★ |
| Merge throughput | ★★★★ | ★★ | ★★★ | ★★ |
| Security posture | ★★★★ | ★★★★★ | ★★★ | ★★★★ (debt risk) |
| Release discipline | ★★★★★ | ★★★★ (canary) | ★★★ | ★★ |
| Backlog health | ★★★ | ★★ | ★★★ | ★★ |
| Community breadth | ★★★★★ | ★★★ | ★★ | ★★★ |

**Bottom line for technical decision-makers:** OpenClaw remains the reference platform and the safe default for production deployments, but adopters should monitor its P0 backlog. Hermes and ZeroClaw are the projects to watch for **security-architecture leadership**, contingent on resolving their merge bottlenecks. QwenPaw is the right choice for Chinese-ecosystem integration but warrants a stabilization window before the next production rollout. IronClaw requires status clarification before consideration. Across the board, the ecosystem's value is converging on **operational excellence — cost, session, credential, and update management — rather than raw agent capability.**

---
*Report compiled from 2026-12-30 community digests. Health scores are directional composites; links reference original project repositories.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date:** 2026-12-30 | **Repo:** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent shows **very high sustained activity** heading into the new year: 50 issues and 50 PRs updated in the last 24h, with a fresh canary release (`v1.1.2+canary.20261229T064713Z`). The issue tracker is dominated by **long-lived, high-signal bugs** rather than fresh regressions — many hot items date from April–October 2026 but remain active, indicating a deep backlog the maintainers are still churning through. A notable cluster of **security-hardening PRs** landed or advanced today (A2A audit masking, TUI gateway system-prompt redaction, skill-scan rules, operator profile isolation), suggesting an ongoing security review sweep. However, the **open-to-closed ratio is lopsided** (41 open vs. 9 closed issues; 46 open vs. 4 merged PRs), which is worth watching — throughput of merged fixes is not keeping pace with incoming reports.

---

## 2. Releases

**New release:** `canary.20261229T064713Z-v1.1.2` (canary channel, released 2026-12-29)

- Distributed as a canary build; includes Hermes Desktop downloads (macOS Apple Silicon DMG listed, builds table truncated in the provided data).
- **No changelog, breaking-change, or migration notes** were included in the release body — only download metadata was captured.
- Because this is a **canary** channel release, it is not recommended for stable/production users. No actionable migration guidance is available from the provided data.

> ⚠️ Data note: the release description is incomplete (truncated `HERMES_BUILDS_TABLE`). A full digest would require the complete release notes.

---

## 3. Project Progress

Merged/closed PRs today are limited (4 total), but several **closed issues confirm fixes already landed on main** (tagged `sweeper:implemented-on-main`):

| Item | Status | Notes |
|---|---|---|
| [#14907](https://github.com/NousResearch/hermes-agent/issues/14907) — TUI slash-command popups hidden by blocked composer guard | ✅ Closed | Fixed on main, priority-1 bug |
| [#14897](https://github.com/NousResearch/hermes-agent/issues/14897) — Hermes Dashboard can't open URL in WSL | ✅ Closed | Fixed on main |
| [#14715](https://github.com/NousResearch/hermes-agent/issues/14715) — `/usage` crashes when `context_compressor` is None | ✅ Closed | Fixed on main |
| [#14714](https://github.com/NousResearch/hermes-agent/issues/14714) — `save_config_value()` writes into repo `cli-config.yaml` | ✅ Closed | Config-hygiene fix |
| [#105461](https://github.com/NousResearch/hermes-agent/issues/105461) — Resuming high-pinned session re-seeds composer draft | ✅ Closed | Overrides config default |
| [#160525](https://github.com/NousResearch/hermes-agent/issues/160525) — Gateway cross-profile transcript leak | ✅ Closed | Security-relevant |
| [#168941](https://github.com/NousResearch/hermes-agent/issues/168941) — `reload-plugins` leaves hooks unregistered | ✅ Closed | Security/hook-integrity |

**Security-hardening PRs advancing today** (open, updated 2026-12-30):
- [#179132](https://github.com/NousResearch/hermes-agent/pull/179132) — arm routed profile's shell-hook guards before first tool call
- [#179453](https://github.com/NousResearch/hermes-agent/pull/179453) — skill scan flags env dumps, token-store reads, hidden tag text
- [#178987](https://github.com/NousResearch/hermes-agent/pull/178987) — mask credentials in A2A audit log
- [#123716](https://github.com/NousResearch/hermes-agent/pull/123716) — redact system prompt from headless serve stdio fallback
- [#110815](https://github.com/NousResearch/hermes-agent/pull/110815) — isolate operator user profile from non-operator/shared sessions (fixes #110686)

---

## 4. Community Hot Topics

Ranked by comment count:

1. **[#14853](https://github.com/NousResearch/hermes-agent/issues/14853)** (8 comments, 👍6) — *Multi-Agent Discord channel collaboration.* Users running 3+ specialized Hermes instances in shared Discord channels report agents **cannot see each other's messages**, blocking collaborative workflows. This is the single most-reacted issue and reflects a real emerging use case: **multi-agent orchestration via messaging platforms**. A cascade-prevention concern is also raised — signaling demand for both visibility *and* loop control.

2. **[#145299](https://github.com/NousResearch/hermes-agent/issues/145299)** (8 comments, 👍2) — *Desktop reasoning-effort not persisted across new chats; older chats overwrite it.* Persistent UX friction in the Desktop client.

3. **[#14821](https://github.com/NousResearch/hermes-agent/issues/14821)** (7 comments) — *Named/resumable sessions for cron jobs.* A job running every 20 min generates **72 sessions/day** of bloat. Clear scalability pain point.

4. **[#165036](https://github.com/NousResearch/hermes-agent/issues/165036)** (6 comments) — *Shared persistent browser profile per task* (VM/headless use case). Users want to avoid VNC into headless VMs for browser auth.

5. **[#87036](https://github.com/NousResearch/hermes-agent/issues/87036)** (5 comments, 👍2) — *Sticky `reasoning_effort` has no safety valve* — un-clearable, unvalidated, can 400 every new session.

6. **[#177496](https://github.com/NousResearch/hermes-agent/issues/177496)** (5 comments) — *`kanban.max_in_progress` resolves to `None` on macOS/Windows*, causing the whole backlog to dispatch. Cross-platform parity bug.

**Underlying needs:** (a) multi-agent/multi-instance coordination, (b) session lifecycle control (cron, resume, persistence), (c) cross-platform behavioral parity, (d) headless/remote operation without a GUI.

---

## 5. Bugs & Stability

Ranked by severity (P2 = high in this tracker):

| Severity | Issue | Summary | Fix PR? |
|---|---|---|---|
| 🔴 P2 | [#87036](https://github.com/NousResearch/hermes-agent/issues/87036) | Sticky `reasoning_effort` can 400 **every new session**, unvalidated, silently overrides `config.yaml` | No |
| 🔴 P2 | [#145299](https://github.com/NousResearch/hermes-agent/issues/145299) | Desktop reasoning-effort not retained; older chat overwrites new-chat pick | No |
| 🔴 P2 | [#177496](https://github.com/NousResearch/hermes-agent/issues/177496) | `max_in_progress=None` on macOS → whole backlog spawns on dispatch | No |
| 🔴 P2 | [#179473](https://github.com/NousResearch/hermes-agent/issues/179473) | **New today** — DeepSeek on OpenRouter Anthropic endpoint 400s: unsigned thinking block | No |
| 🔴 P2 | [#14959](https://github.com/NousResearch/hermes-agent/issues/14959) | `api_server` has no image delivery → `image_generate` unreachable from Open WebUI | ✅ [#14964](https://github.com/NousResearch/hermes-agent/pull/14964) |
| 🔴 P2 | [#84335](https://github.com/NousResearch/hermes-agent/issues/84335) | Docker-backend sandbox mounts resolve empty under DinD sidecar (👍2) | No |
| 🔴 P2 | [#77362](https://github.com/NousResearch/hermes-agent/issues/77362) | Cron skill-load failure falls through to **contextless LLM call** instead of hard-abort | No |
| 🟠 P3 | [#176291](https://github.com/NousResearch/hermes-agent/issues/176291) | Windows Store v1.1.1: `message_agent` reply notification fails (exit 126) | No |
| 🟠 P3 | [#151097](https://github.com/NousResearch/hermes-agent/issues/151097) | Long reasoning streams keep buffering after inference goes idle | No |
| 🟠 P3 | [#38687](https://github.com/NousResearch/hermes-agent/issues/38687) | **Security (CVSS 5.5/6.8)** — TUI-gateway skill install review bypass | Partial |

**Stability signals:**
- **New today:** [#179473](https://github.com/NousResearch/hermes-agent/issues/179473) (DeepSeek/OpenRouter) — fresh provider-integration regression.
- **Resource leak:** [#62101](https://github.com/NousResearch/hermes-agent/issues/62101) — cron jobs leak one `codex app-server` subprocess **per run** under `codex_app_server` runtime; accumulates until gateway restart.
- **Platform parity:** Multiple macOS/Windows-specific defects ([#177496](https://github.com/NousResearch/hermes-agent/issues/177496), [#174033](https://github.com/NousResearch/hermes-agent/issues/174033), [#157098](https://github.com/NousResearch/hermes-agent/issues/157098)) suggest the memory-derived fallback logic is **Linux-only** by design and breaks elsewhere.

---

## 6. Feature Requests & Roadmap Signals

Most-requested / most-likely-to-ship:

| Feature | Issue | Signal Strength | Prediction |
|---|---|---|---|
| Multi-agent Discord collaboration (history injection + cascade prevention) | [#14853](https://github.com/NousResearch/hermes-agent/issues/14853) | 🔥🔥🔥 (top reaction) | Likely a **roadmap item**, complex scope (mixed-scope tag) |
| Named/resumable cron sessions | [#14821](https://github.com/NousResearch/hermes-agent/issues/14821) | 🔥🔥 | Medium-term; needs-decision tag |
| Shared persistent browser profile per task | [#165036](https://github.com/NousResearch/hermes-agent/issues/165036) | 🔥🔥 | Plausible near-term (VM/headless demand) |
| Telegram secure message mode (spoiler/protected/TTL) | [PR #47946](https://github.com/NousResearch/hermes-agent/pull/47946) | 🔥 | PR open since June; could merge |
| Opt-in `privacy.private_memory` (owner-only MEMORY.md/USER.md) | [PR #178317](https://github.com/NousResearch/hermes-agent/pull/178317) | 🔥 | Strong candidate — addresses #110686 |
| Images embedded in CLI/TUI replies | [PR #162690](https://github.com/NousResearch/hermes-agent/pull/162690) | 🔥 | ci-reviewed, near-ready |
| `display.reduced_motion` (screen-reader accessibility) | [PR #119675](https://github.com/NousResearch/hermes-agent/pull/119675) | 🔥 | Accessibility win, low risk |

**Prediction:** The strongest near-term shipping candidates are **privacy/security PRs** (#178317, #178987, #179453, #179132) and the **image-in-reply UX** (#162690), given they are already ci-reviewed or security-motivated. The multi-agent Discord feature is the biggest *strategic* signal but has the largest scope.

---

## 7. User Feedback Summary

**Pain points (real user quotes/context):**
- **Session bloat:** "A job running every 20 minutes creates 72 new sessions per day." ([#14821](https://github.com/NousResearch/hermes-agent/issues/14821))
- **Un-clearable UI state:** Users cannot reset reasoning effort; it silently overrides config and breaks new sessions ([#87036](https://github.com/NousResearch/hermes-agent/issues/87036)).
- **Headless/remote operation friction:** "I run Hermes on a VM I'm not sitting at… VNC is a last resort." ([#165036](https://github.com/NousResearch/hermes-agent/issues/165036))
- **Cross-platform inconsistency:** macOS/Windows users hit uncapped dispatch and dropped profiles that Linux users don't ([#177496](https://github.com/NousResearch/hermes-agent/issues/177496), [#174033](https://github.com/NousResearch/hermes-agent/issues/174033)).
- **Provider integration:** Pollinations API returns 403 ([#31995](https://github.com/NousResearch/hermes-agent/issues/31995)); DeepSeek/OpenRouter 400s ([#179473](https://github.com/NousResearch/hermes-agent/issues/179473)).
- **Privacy concern:** A Discord user asked "who am I?" and received the **owner's profile** as the answer ([#110686](https://github.com/NousResearch/hermes-agent/issues/110686) → PR #178317).

**Satisfaction signals:**
- High 👍 on multi-agent Discord (6) and Docker sandbox issue (2) → engaged power users.
- Accessibility PR ([#119675](https://github.com/NousResearch/hermes-agent/pull/119675)) and reduced-motion support show the project is responsive to inclusive design.
- **Dissatisfaction:** Frustration is mostly about *persistence/state* (config, sessions, effort) and *platform parity*, not core agent capability.

---

## 8. Backlog Watch

Long-open, high-value items needing maintainer attention:

| Item | Opened | Age | Why it matters |
|---|---|---|---|
| [#38687](https://github.com/NousResearch/hermes-agent/issues/38687) — TUI-gateway skill install review (CVSS 5.5/6.8) | 2026-06-04 | ~7 mo | **Security**, medium severity, still open |
| [PR #47946](https://github.com/NousResearch/hermes-agent/pull/47946) — Telegram secure message mode | 2026-06-17 | ~6.5 mo | Feature PR stalled |
| [#75734](https://github.com/NousResearch/hermes-agent/issues/75734) — Decompose DiscordAdapter god-file (9,841 lines) | 2026-08-01 | ~5 mo | Maintainability; architecture |
| [PR #26506](https://github.com/NousResearch/hermes-agent/pull/26506) — Close shared Anthropic SDK client (connection leak) | 2026-05-15 | ~7.5 mo | Resource leak in gateway process |
| [#62101](https://github.com/NousResearch/hermes-agent/issues/62101) — Cron leaks codex subprocess per run | 2026-07-10 | ~5.5 mo | Resource exhaustion; needs triage |
| [PR #71259](https://github.com/NousResearch/hermes-agent/pull/71259) — systemd user scopes for Kanban workers | 2026-07-25 | ~5 mo | needs-decision, stalled |
| [#14985](https://github.com/NousResearch/hermes-agent/pull/14985) — Non-streaming to preserve usage data (Volcengine/Tencent) | 2026-04-24 | ~8 mo | Provider compatibility; behavior-change |
| [#14907](https://github.com/NousResearch/hermes-agent/issues/14907) / [#14715](https://github.com/NousResearch/hermes-agent/issues/14715) / [#14714](https://github.com/NousResearch/hermes-agent/issues/14714) | 2026-04 | ~8 mo | **Just closed** — good sign of backlog burn-down |

**Observation:** Several PRs have been open **5–8 months** without merge (#47946, #26506, #71259, #14985). The `sweeper:needs-decision` and `salvage-*` tags indicate these are in a triage limbo — a maintainer bandwidth bottleneck rather than lack of interest. The batch of April-opened issues closed today (#14714, #14715, #14897, #14907) suggests a **deliberate cleanup sprint** may be underway, which is a positive health signal.

---

### Project Health Snapshot

| Metric | Value | Assessment |
|---|---|---|
| 24h issue throughput | 50 updated (9 closed) | ⚠️ Open-heavy |
| 24h PR throughput | 50 updated (4 merged) | ⚠️ Merge rate low |
| New regressions | 1 (#179473) | ✅ Low |
| Security PRs advancing | 5+ | ✅ Strong |
| Backlog age | Several 5–8 mo items | ⚠️ Needs attention |
| Release cadence | Canary, daily-ish | ✅ Active |

**Bottom line:** Hermes Agent is a **high-velocity, security-conscious project with a growing multi-agent user base**, but its **merge/close throughput lags incoming reports**, and a handful of long-stalled PRs (some security-relevant) need maintainer decisions. The most strategic community signal is the demand for **multi-agent collaboration and session lifecycle control**.

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-30

## 1. Today's Overview

QwenPaw shows **high maintenance activity** with 14 issues and 25 PRs updated in the last 24 hours, though only 1 issue and 3 PRs were closed. The project is in a **bug-fixing-heavy phase** following the 2.3.1.post1 release, with a cluster of regressions around backup/restore, background task notifications, and provider configuration. No new releases were cut today. Notably, several issues are being addressed by same-day PRs (e.g., #9530→#9545, #9535→#9546, #9544→#9548), indicating responsive triage. However, the volume of open bugs (13 active) and long-lived PRs (e.g., #8020 open since September) suggests the maintainer queue is under pressure.

## 2. Releases

**None.** No new releases were published in the last 24 hours. The current stable line remains `2.3.1.post1`, with `2.3.2b1` appearing in issue reports as an active beta snapshot (`56acedc`).

## 3. Project Progress

Only **3 PRs were merged/closed** today:
- **[#9543](https://github.com/agentscope-ai/QwenPaw/pull/9543)** (closed) — `fix(telegram): preserve inline code text in Markdown link labels`. Fixes the Telegram formatter bug reported in [#9542](https://github.com/agentscope-ai/QwenPaw/issues/9542). First-time contributor.

The remaining 22 open PRs advanced review but did not land. Notable in-flight work:
- **[#9555](https://github.com/agentscope-ai/QwenPaw/pull/9555)** — Adds Qianwen AI Token Plan / pay-as-you-go provider presets, directly closing feature request [#8759](https://github.com/agentscope-ai/QwenPaw/issues/8759).
- **[#9546](https://github.com/agentscope-ai/QwenPaw/pull/9546)** — Fixes custom SystemOne decision model saving ([#9535](https://github.com/agentscope-ai/QwenPaw/issues/9535)).
- **[#9545](https://github.com/agentscope-ai/QwenPaw/pull/9545)** — Fixes Windows `run_code` subprocess hang ([#9530](https://github.com/agentscope-ai/QwenPaw/issues/9530)).
- **[#9548](https://github.com/agentscope-ai/QwenPaw/pull/9548)** — Fixes MCP card alignment ([#9544](https://github.com/agentscope-ai/QwenPaw/issues/9544)).
- **[#9551](https://github.com/agentscope-ai/QwenPaw/pull/9551)** — Defers Markdown code renderer on empty chats ([#9550](https://github.com/agentscope-ai/QwenPaw/issues/9550)).

## 4. Community Hot Topics

Most-commented items today (all with 4 comments or fewer, indicating modest discussion depth):

| Item | Comments | Theme |
|---|---|---|
| [#9552](https://github.com/agentscope-ai/QwenPaw/issues/9552) | 4 | Backup/restore broken — cannot back up workspace, cannot restore model config |
| [#9540](https://github.com/agentscope-ai/QwenPaw/issues/9540) | 4 | `recall_history` schema duplicates ~5.3K chars per request; unoverridable |
| [#9549](https://github.com/agentscope-ai/QwenPaw/issues/9549) | 3 | Backup fails with `conversation deletion cleanup is pending` |
| [#9412](https://github.com/agentscope-ai/QwenPaw/issues/9412) | 3 | (CLOSED) Background task notifications target wrong session |

**Underlying needs:** Users are hitting **data-integrity and cost-efficiency** concerns. The backup/restore cluster (#9552, #9549) points to a fragile session-manifest lifecycle. The context-bloat issue (#9540) reflects growing sensitivity to **token cost and context hygiene** in long-running agent sessions.

## 5. Bugs & Stability

Ranked by severity (all reported/updated 2026-12-29):

1. **🔴 Critical — Data loss risk: Backup/restore broken** — [#9552](https://github.com/agentscope-ai/QwenPaw/issues/9552): Workspace backup fails; model parameters (keys, multimodal flags, thinking strength) are not restored. [#9549](https://github.com/agentscope-ai/QwenPaw/issues/9549): Backup aborts with `RuntimeError: conversation deletion cleanup is pending`, blocking all further backups. **No fix PR yet.**
2. **🟠 High — Session permanently broken by audio block** — [#9536](https://github.com/agentscope-ai/QwenPaw/issues/9536): `supports_audio=false` is ignored; error 3209 unrecognized; one audio block bricks the session. **No fix PR.**
3. **🟠 High — Background task notification hard-cancelled** — [#9553](https://github.com/agentscope-ai/QwenPaw/issues/9553): Wake turn killed at `WAKE_TIMEOUT_SECONDS=600` while the agent is still working on the requested task. **No fix PR.**
4. **🟡 Medium — Windows subprocess hang** — [#9530](https://github.com/agentscope-ai/QwenPaw/issues/9530): Inherited worker stdin hangs Python subprocesses in `run_code`. **Fix PR [#9545](https://github.com/agentscope-ai/QwenPaw/pull/9545) open.**
5. **🟡 Medium — Custom decision models unsaveable** — [#9535](https://github.com/agentscope-ai/QwenPaw/issues/9535): Model shows "available" but save fails with `unsupported_provider`. **Fix PR [#9546](https://github.com/agentscope-ai/QwenPaw/pull/9546) open.**
6. **🟡 Medium — Notification sweep hides valid caller** — [#9554](https://github.com/agentscope-ai/QwenPaw/issues/9554): 500-record window can mask valid callers from missing chats. **No fix PR.**
7. **🟢 Low — Telegram inline-code label loss** — [#9542](https://github.com/agentscope-ai/QwenPaw/issues/9542): **Fixed by [#9543](https://github.com/agentscope-ai/QwenPaw/pull/9543) (closed).**
8. **🟢 Low — MCP card misalignment** — [#9544](https://github.com/agentscope-ai/QwenPaw/issues/9544): **Fix PR [#9548](https://github.com/agentscope-ai/QwenPaw/pull/9548) open.**
9. **🟢 Low — Scroll context retains inline base64 media** — [#9508](https://github.com/agentscope-ai/QwenPaw/issues/9508): Session stalls near compaction trigger. **No fix PR.**

## 6. Feature Requests & Roadmap Signals

- **[#8759](https://github.com/agentscope-ai/QwenPaw/issues/8759)** — Built-in Qianwen AI Platform provider preset (pay-as-you-go + Token Plan). **Strong signal:** PR [#9555](https://github.com/agentscope-ai/QwenPaw/pull/9555) already implements this and is likely to land next.
- **[#9550](https://github.com/agentscope-ai/QwenPaw/issues/9550)** — Defer default Markdown code renderer on empty chats. **PR [#9551](https://github.com/agentscope-ai/QwenPaw/pull/9551) open**, likely a quick win for startup performance.

**Roadmap prediction:** The next minor release (2.3.2) will likely bundle: Qianwen provider presets, SystemOne decision model fix, Windows code-mode fix, and the Markdown renderer deferral. Larger in-flight features — full-duplex voice chat ([#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417)), multi-Harness switching ([#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165)), and ChatNext default ([#9425](https://github.com/agentscope-ai/QwenPaw/pull/9425)) — are XXXL-scope and likely targeted at a later milestone.

## 7. User Feedback Summary

**Pain points:**
- **Backup/restore reliability** is the dominant frustration — users cannot trust workspace snapshots, and re-entering model credentials manually is described as "极度繁琐" (extremely tedious).
- **Token cost visibility** — users are auditing per-request context overhead (#9540) and inline media retention (#9508), signaling a need for context-budget tooling.
- **Cross-platform stability** — Windows subprocess hangs (#9530) and macOS-specific audio handling (#9536) show platform-parity gaps.
- **Provider onboarding friction** — users want first-class presets for ecosystem-adjacent platforms rather than manual `base_url` edits (#8759).

**Satisfaction signals:** Fast same-day fix PRs for several bugs indicate a responsive maintainer/contributor community. Dissatisfaction centers on regressions in 2.3.1.post1 that affect core workflows (backup, sessions, notifications).

## 8. Backlog Watch

Long-unanswered or stalled items needing maintainer attention:

- **[#8020](https://github.com/agentscope-ai/QwenPaw/pull/8020)** — `feat(providers): add cooldown to model fallback candidates`. **Open since 2026-09-29 (~92 days)** with no comments. Addresses repeated backoff cost on every request when the primary is down. High-value reliability improvement stalled.
- **[#8648](https://github.com/agentscope-ai/QwenPaw/pull/8648)** — llama.cpp accelerator status/runtime switches. **Open since 2026-11-09 (~51 days)**, marked "Under Review."
- **[#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165)** — Multi-Harness switching in Console. **Open since 2026-12-09 (~21 days)**, XXXL scope, "Under Review."
- **[#9097](https://github.com/agentscope-ai/QwenPaw/pull/9097)** — Restore running indicator in tab favicon. **Open since 2026-12-06 (~24 days)**; a regression-revert fix that has not landed.
- **[#9412](https://github.com/agentscope-ai/QwenPaw/issues/9412)** — Background task notification misrouting. **Closed 2026-12-29 after 7 days** — good resolution, but related issues (#9553, #9554) suggest the notification subsystem still needs deeper hardening.

---

**Health assessment:** QwenPaw is **actively maintained but regression-prone** at the 2.3.1.post1 line. The contributor pipeline is healthy (multiple first-time contributors, same-day fixes), but the backup/restore and notification subsystems warrant a focused stabilization sprint before the next release.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-30

## 1. Today's Overview

ZeroClaw shows **extremely high activity** with 27 issues and 50 PRs updated in the last 24 hours, though only 5 issues were closed and 4 PRs merged/closed — indicating a **review bottleneck** rather than stagnation. The project is in an intense security-hardening phase, with multiple S0/S1 severity bugs surfacing around the shell tool allowlist, Firejail sandboxing, and credential scoping. A notable RFC (#12422) on operator-managed outbound credentials is driving cross-cutting design work, with 32 comments making it the hottest discussion. Three consecutive advisory-scan failures (Dec 22, 28, 29) signal unresolved dependency vulnerabilities. No releases were published.

## 2. Releases

**None.** No new releases in the reporting window.

## 3. Project Progress

Only 4 PRs were merged/closed today, but several important items landed in the preceding window:

- **#12373 [CLOSED]** — Write-only WebUI credential management and scoped secret references. This closes a long-running enhancement tied to RFC #12422, unblocking six downstream credential consumers.
- **#9965 [CLOSED]** — Hardened runtime-written executable test fixtures under the parallel runtime gate (P1 test reliability).
- **#13791 [CLOSED]** — Fixed Matrix replies incorrectly stripping legitimate Markdown blockquotes.
- **#10763 [CLOSED]** — Fixed release announcement weighted-length validation for X.

**In-flight high-value PRs** advancing toward merge:
- **#13083** — Compose execution scopes and capture approval replies across RPC/WebSocket/channels (XL).
- **#13488** — Extract cron scheduler into `zeroclaw-cron` with precondition gates (XL).
- **#11881/#11888/#11889** — Goal Mode V1 slices 4, 11, 12 of 17 (long-running draft series).
- **#13849** — Security fix: check allowlisted tool arguments by what they actually run (addresses #13848).
- **#13854** — Stop a reply at `ask_user` before running later tools (addresses #13847).

## 4. Community Hot Topics

| Item | Comments | Signal |
|---|---|---|
| [#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) RFC: Scoped operator-managed outbound credentials | 32 | Highest-engagement item; foundational to credential architecture |
| [#9965](https://github.com/zeroclaw-labs/zeroclaw/issues/9965) Harden runtime test fixtures | 16 | Closed today, but 4+ months of discussion |
| [#12373](https://github.com/zeroclaw-labs/zeroclaw/issues/12373) Write-only WebUI credential mgmt | 9 | Closed; depends on #12422 |
| [#8550](https://github.com/zeroclaw-labs/zeroclaw/issues/8550) OpenAI-compatible `/v1/chat/completions` | 6 | Long-standing integration gap |
| [#11539](https://github.com/zeroclaw-labs/zeroclaw/issues/11539) / [#11538](https://github.com/zeroclaw-labs/zeroclaw/issues/11538) Firejail sandbox failures | 4 each | Blocked workflows, no fix PR yet |

**Underlying need:** The community is coalescing around **secure-by-default credential handling** — operators want to grant agents narrow, task-scoped access without exposing secrets to the model or chat. RFC #12422 is effectively the architectural keystone for #12373, #12707 (OIDC refresh grants), and multiple draft consumers.

## 5. Bugs & Stability

Ranked by severity (all newly reported or updated today):

**S0 — Data loss / security risk:**
- [#13848](https://github.com/zeroclaw-labs/zeroclaw/issues/13848) — Shell tool allowlist bypass via equivalent argument forms (`python3 -c`, `npm exec`, etc.). **Fix PR: [#13849](https://github.com/zeroclaw-labs/zeroclaw/pull/13849)** ✅
- [#12299](https://github.com/zeroclaw-labs/zeroclaw/issues/12299) — `/v1/chat/completions` runs shell calls without the approval prompt the dashboard enforces.
- [#10379](https://github.com/zeroclaw-labs/zeroclaw/issues/10379) — Cancel/stop button in Desktop is disabled; no message queuing. Stale, still open.
- [#13620](https://github.com/zeroclaw-labs/zeroclaw/issues/13620) — Session transcript rewrites drop rows appended by another writer (channel trim / WebSocket / RPC).

**S1 — Workflow blocked:**
- [#11539](https://github.com/zeroclaw-labs/zeroclaw/issues/11539) & [#11538](https://github.com/zeroclaw-labs/zeroclaw/issues/11538) — Firejail sandbox fails with `--nowheel` / invalid private directory errors. **No fix PR visible.**
- [#13847](https://github.com/zeroclaw-labs/zeroclaw/issues/13847) — Ordinary chat runs later tool calls before model can use `ask_user` answer; action executes even when user says "No." **Fix PR: [#13854](https://github.com/zeroclaw-labs/zeroclaw/pull/13854)** ✅

**S2 — Degraded:**
- [#13309](https://github.com/zeroclaw-labs/zeroclaw/issues/13309) — Memory snapshot key-heading collision splits one memory into two.
- [#13791](https://github.com/zeroclaw-labs/zeroclaw/issues/13791) — Matrix blockquote stripping (closed today ✅).

**S3 — Minor:**
- [#13830](https://github.com/zeroclaw-labs/zeroclaw/issues/13830) — Dashboard Sessions tab doesn't refresh after channel/CLI turns.
- [#12421](https://github.com/zeroclaw-labs/zeroclaw/issues/12421) — Cron jobs bypass session-key scope, losing prompt-cache affinity.

**CI / Supply chain:**
- [#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586), [#13798](https://github.com/zeroclaw-labs/zeroclaw/issues/13798), [#13832](https://github.com/zeroclaw-labs/zeroclaw/issues/13832) — Three consecutive advisory-scan failures (RUSTSEC-2026-0691..0704, 0724). **Recurring and unresolved — should be treated as P1.**

## 6. Feature Requests & Roadmap Signals

**Likely candidates for the next release:**
- **OpenAI-compatible `/v1/chat/completions`** ([#8550](https://github.com/zeroclaw-labs/zeroclaw/issues/8550), P2, in-progress) — unlock Open WebUI, LobeChat, custom integrations.
- **MCP bundle tool exclusion** ([#12772](https://github.com/zeroclaw-labs/zeroclaw/issues/12772)) — currently only whole-bundle disable is supported.
- **Configurable `web_fetch` User-Agent** ([#13844](https://github.com/zeroclaw-labs/zeroclaw/issues/13844)) — small, low-risk, likely quick win.
- **`agy_cli` Antigravity CLI tool** ([#11075](https://github.com/zeroclaw-labs/zeroclaw/issues/11075), 2 👍) — peer of existing `codex_cli`/`claude_code`; Gemini CLI consumer deprecation creates pull.
- **`--pass-env` service install flag** — **PR [#13853](https://github.com/zeroclaw-labs/zeroclaw/pull/13853) already open.**
- **DocumentRag on memory search backend** — **PR [#13851](https://github.com/zeroclaw-labs/zeroclaw/pull/13851) already open**, replaces keyword-only `HardwareRag`.

**Longer-horizon (Goal Mode, credential scoping):** The 17-slice Goal Mode V1 series and RFC #12422 credential model are the two major architectural tracks. Expect them to land across multiple releases rather than in one.

## 7. User Feedback Summary

**Pain points:**
- **Sandbox usability (#11539/#11538):** Firejail users are hard-blocked with opaque errors — a real friction point for security-conscious deployments.
- **Desktop UX (#10379, S0-stale):** Users can't cancel a running AI turn or queue a follow-up. **PR [#13823](https://github.com/zeroclaw-labs/zeroclaw/pull/13823)** begins addressing queuing; cancel remains unresolved.
- **Trust/consent (#13847):** Model can execute an action after `ask_user` even when the user declines — erodes trust in the approval mechanism.
- **Integration barrier (#8550):** Lack of OpenAI-compatible API blocks standard client ecosystems.

**Positive signals:**
- Enterprise contributor interest: **#13855** (Wagent, LLC / aiapi.network) requests a corporate CLA to contribute a model provider — a sign of commercial adoption.
- Steady PR flow from repeat contributors (vadelma-agent, tidux, IftekharUddin, atheerium) indicates a healthy contributor base.

**Dissatisfaction:** Concentrated in security-bypass scenarios (shell allowlist, unapproved API paths) and stale P1 bugs lacking repro (#10379).

## 8. Backlog Watch

Items needing maintainer attention:

| Item | Age | Why it matters |
|---|---|---|
| [#8550](https://github.com/zeroclaw-labs/zeroclaw/issues/8550) OpenAI-compatible endpoint | ~6 months | High community demand, P2, still in-progress |
| [#11539](https://github.com/zeroclaw-labs/zeroclaw/issues/11539) / [#11538](https://github.com/zeroclaw-labs/zeroclaw/issues/11538) Firejail sandbox | ~3 months | S1 workflow-blocked, no fix PR |
| [#10379](https://github.com/zeroclaw-labs/zeroclaw/issues/10379) Desktop cancel/queue | ~4 months | S0 severity but tagged `status:stale` and `r:needs-repro` — needs repro triage |
| [#12422](https://github.com/zeroclaw-labs/zeroclaw/issues/12422) RFC: scoped outbound credentials | ~1.5 months | Blocking RFC, `needs-maintainer-review`, 6 dependent drafts |
| [#11953](https://github.com/zeroclaw-labs/zeroclaw/issues/11953) WebSocket dial address cap | ~2 months | Security-relevant, only 1 comment |
| [#12744](https://github.com/zeroclaw-labs/zeroclaw/pull/12744) Skills literal-args without shell | ~1 month | `needs-maintainer-review`, `risk:high`, size XL |
| Advisory scans [#13586](https://github.com/zeroclaw-labs/zeroclaw/issues/13586)/[#13798](https://github.com/zeroclaw-labs/zeroclaw/issues/13798)/[#13832](https://github.com/zeroclaw-labs/zeroclaw/issues/13832) | Recurring | 10 distinct RUSTSEC advisories unresolved for 8+ days |

---

**Health assessment:** ZeroClaw is **high-velocity but bottlenecked at review**. The open/merged ratio (46:4) and the growing advisory-scan debt suggest maintainer bandwidth is the limiting factor. The project's security posture is being actively tested by contributors (good sign), but several S0-class bugs lack immediate fixes. Priority for maintainers: (1) resolve accumulating RUSTSEC advisories, (2) triage stale S0 #10379, (3) drive RFC #12422 to a decision to unblock six downstream PRs.

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*