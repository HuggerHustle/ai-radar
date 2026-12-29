# OpenClaw Ecosystem Digest 2026-12-29

> Issues: 500 | PRs: 500 | Projects covered: 5 | Generated: 2026-12-29 03:36 UTC

- [OpenClaw](https://github.com/openclaw/openclaw)
- [Hermes Agent](https://github.com/nousresearch/hermes-agent)
- [IronClaw](https://github.com/nearai/ironclaw)
- [QwenPaw](https://github.com/agentscope-ai/QwenPaw)
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw)

---

## OpenClaw Deep Dive

# OpenClaw Project Digest — 2026-12-29

---

## 1. Today's Overview

OpenClaw remains a high-velocity project with 1,000 combined issue/PR updates in the last 24 hours (500 issues, 500 PRs), split almost evenly between open and closed work (215 open/285 closed issues; 297 open/203 merged/closed PRs). Four releases shipped today, including three beta iterations and a new `extended-stable` LTS-equivalent build, indicating an active stabilization push ahead of a stable cut. The issue tracker shows a heavy maintenance load: a large share of top-commented issues carry `stale` labels, suggesting many high-value bugs are aging without resolution. Severe stability concerns persist — a P0 iOS token-loss bug, a P1 Gateway restart-loop (8,190 restarts over 35 hours), and a P1 heap-growth leak are all open and drawing maintainer attention. Overall project health is mixed: strong release cadence and contributor throughput contrast with unresolved high-severity regressions and long-tail stale backlog.

---

## 2. Releases

Four releases in the last 24 hours:

**v2026.12.24-beta.3** — [Release link](https://github.com/openclaw/openclaw/releases)
- **Multi-account Gateway fix**: Reconnecting on a shared Gateway now clears the previous account's saved chats; New Session shows only the caller's recent sessions. Fixes #233714 (#233776, #178700). Credit: @vyctorbrzezowski, @Marvinthebored, @jjjhenriksen.
- **Reply-timing fix**: A message sent just as a reply finishes is now handled correctly.
- No breaking changes noted; beta channel only.

**v2026.12.24-beta.2**
- **Crash/update resilience**: Device chats retain unsaved files for recovery if the Gateway stops or an update interrupts a command (#232076, #232378). Credit: @daniel-lxs.
- **Compaction recovery**: Long chats can recover from a failed summary without retrying it after every message; OpenClaw now suggests `/compact` instead.
- Migration note: chat-recovery semantics changed — operators relying on automatic summary retries should verify behavior.

**v2026.12.22** (stable)
- 292 commits, 259 PRs, 82 contributors. Full notes at [docs.openclaw.ai/releases](https://docs.openclaw.ai/releases).

**v2026.11.35** — `extended-stable` (LTS-equivalent)
- End-of-November 2026 baseline plus critical security updates, reliability/performance fixes, and new model support. Gateway-only. Recommended for production users who cannot track the beta line.

**Assessment**: No major breaking changes in this window; the beta series is converging on session-isolation and recovery correctness. The LTS release signals maturity for conservative deployments.

---

## 3. Project Progress

203 PRs were merged/closed in the last 24 hours. Notable closed issues resolved (or closed as stale) include:

- **#202001** — Prompt cache invalidation from system-prompt section churn (`openai-completions`) — closed.
- **#202954** — Auto-update `managed-service-stop-failed` loop (~330 failed runs) — closed.
- **#201251** — `openclaw update` baseline capture taking 5,409s — closed.
- **#204150** — `doctor --fix` unable to remove retained update runtimes (self-child process census bug) — closed.
- **#203473** — Secrets egress proxy stalling chunked HTTP after 64 KiB — closed.
- **#200351** — `gateway status` 16–22s on Windows (blocked in `spawnSync → tasklist.exe`) — closed.
- **#203775** — "Desktop lobster" agent-activity widget (Focus Week 5 proposal) — closed.

Active PRs advancing features/fixes today (sample):
- [#235041](https://github.com/openclaw/openclaw/pull/235041) — Let agents finish a reply after repeated tool call (`roboclaw-bot`, XL).
- [#235245](https://github.com/openclaw/openclaw/pull/235245) — Keep owner tools from sub-agents of automations on CLI models (security-sensitive).
- [#234950](https://github.com/openclaw/openclaw/pull/234950) — Stop remote background commands on claw reset/unlink (security).
- [#235025](https://github.com/openclaw/openclaw/pull/235025) — Keep corrections in chat during startup/reconnect.
- [#233763](https://github.com/openclaw/openclaw/pull/233763) — Keep rejected input out of retry signals.
- [#233844](https://github.com/openclaw/openclaw/pull/233844) — Configurable operation timeouts (session-title generation first; 3 dependent PRs queued).
- [#233607](https://github.com/openclaw/openclaw/pull/233607) — Separate model startup vs. generation time in OTel traces.
- [#233244](https://github.com/openclaw/openclaw/pull/233244) — Save downloads from Docker sandbox browser.

Themes: session-state consistency, security hardening around automation/sub-agent tool grants, and observability improvements.

---

## 4. Community Hot Topics

**Issues (by comment count):**

1. [#185111](https://github.com/openclaw/openclaw/issues/185111) — **47 comments** — Large-session context reads scan the full transcript (19–25s per read on a 231k-event Telegram session). Core scaling pain for long-lived sessions. P1.
2. [#209231](https://github.com/openclaw/openclaw/issues/209231) — **34 comments** — System prompt calls docs.openclaw.ai a "mirror" of installed docs, but site serves `main`; agents on releases read settings their install rejects. Documentation/versioning architectural issue.
3. [#130257](https://github.com/openclaw/openclaw/issues/130257) — **21 comments** — Tasks ledger records no tokens/cost for delegated ACP runs (parent $0.04 vs child $14.14). Cost attribution gap for agent delegation. Stale.
4. [#130247](https://github.com/openclaw/openclaw/issues/130247) — **20 comments** — Cron jobs cannot end: no `--until`/`--max-runs`, no cumulative run counter. Stale.
5. [#198050](https://github.com/openclaw/openclaw/issues/198050) — **18 comments** — Recovered tool warning marks delivered silent cron run as failed and repeats report.

**PRs:**
- [#233844](https://github.com/openclaw/openclaw/pull/233844) — Operation timeouts (split 1 of 4; dependents #233846/#233850/#233847).
- [#233607](https://github.com/openclaw/openclaw/pull/233607) — Tracing split (XL; closes #233585).

**Underlying needs**: Users are pushing OpenClaw into **long-horizon, multi-agent, cost-sensitive workloads** (Telegram DMs with 200k+ events, delegated ACP sub-runs, scheduled cron reporting). The hottest issues are about *observability of scale* — context-read latency, cost attribution, and lifecycle control — not feature breadth. Documentation versioning (#209231) reflects a real agent-reliability risk: the assistant acting on docs mismatched to its install.

---

## 5. Bugs & Stability

Ranked by severity:

| Sev | Issue | Summary | Fix PR? |
|---|---|---|---|
| **P0** | [#223264](https://github.com/openclaw/openclaw/issues/223264) | iOS app with two paired Gateways loses macOS Gateway token on every iPhone restart. Auth-provider impact, release blocker. | No |
| **P1** | [#222470](https://github.com/openclaw/openclaw/issues/222470) | Gateway restart-loops for 35h (8,190 restarts) after WAL replaced under live writer; no recovery path for corrupt state DB. Data loss + crash-loop. | No |
| **P1** | [#198802](https://github.com/openclaw/openclaw/issues/198802) | Gateway heap grows ~90 MB/h — plugin cache retains every generation's namespace maps (incl. disabled plugins). | No |
| **P1** | [#185111](https://github.com/openclaw/openclaw/issues/185111) | 19–25s context snapshot reads on large sessions. | No |
| **P1** | [#194114](https://github.com/openclaw/openclaw/issues/194114) | Gateway-controlled GPT-Live Talk call ends seconds after first delegation completes. `fix-shape-clear`/`queueable-fix`. | Candidate flagged |
| **P1** | [#187972](https://github.com/openclaw/openclaw/issues/187972) | Codex native replay oversized image request (>33.5MB) — needs pre-relay budget. Waiting on maintainer. | No |
| **P2** | [#170928](https://github.com/openclaw/openclaw/issues/170928) | Windows gateway 7–9 min to readiness, intermittently unresponsive. Regression. | No |
| **P2** | [#227498](https://github.com/openclaw/openclaw/issues/227498) | HTTP `cdpUrl` query string breaks `snapshot`/`screenshot` on attach-only browser profiles. | Linked PR open |
| **P2** | [#198002](https://github.com/openclaw/openclaw/issues/198002) | Shared browser tabs disappear when Chrome blocks debugger access. | Linked PR open |
| **P2** | [#209573](https://github.com/openclaw/openclaw/issues/209573) | 79k active transcript events → per-turn hydration latency grows; `/new` doesn't reset. | No |
| **P2** | [#233489](https://github.com/openclaw/openclaw/issues/233489) | Apple app doesn't display assistant-sent images or voice/audio. New (2026-12-26). | Needs info |

**Notable pattern**: The most dangerous open bugs are **state-DB integrity** (#222470), **memory leaks** (#198802), and **session scale** (#185111, #209573). None currently have merged fixes; #194114 is flagged queueable. Several top-severity items are also `stale`, which is a health concern.

---

## 6. Feature Requests & Roadmap Signals

Most-requested / highest-signal features:

- [#206611](https://github.com/openclaw/openclaw/issues/206611) — Opt-in semantic search for Knowledge (`knowledge_grep`) reusing memory embeddings, keyword fallback. **Likely candidate** — small surface, reuses existing infra; watch #234894 (Knowledge tool visibility PR) as adjacent work.
- [#215485](https://github.com/openclaw/openclaw/issues/215485) — Per-secret injection mode (`always` vs `on-request`) + `secrets` array on exec. **Strong roadmap signal** — aligns with `secrets.egressProxy` security work and #76493 (SecretRef in `mcp.servers[].env`). Waiting on maintainer.
- [#195187](https://github.com/openclaw/openclaw/issues/195187) — Traverse eligible profiles after subscription exhaustion before model fallback. Likely tied to auth-provider roadmap.
- [#130247](https://github.com/openclaw/openclaw/issues/130247) — Cron lifecycle: `--until`/`--max-runs`/run counters. Frequently discussed; likely **next-version scheduler work** given #194794 (configurable cron inspect links) is already in PR.
- [#203471](https://github.com/openclaw/openclaw/issues/203471) — `doctor --lint` progress output.
- [#202178](https://github.com/openclaw/openclaw/issues/202178) — Dismiss delivered browser notifications after viewing.
- [#203793](https://github.com/openclaw/openclaw/issues/203793) — Hide picker models failing with `model_not_found`.
- [#202706](https://github.com/openclaw/openclaw/issues/202706) — Show externally managed GitHub access read-only in settings.

**Prediction for next release window**: secret-scoping (#215485/#76493), Knowledge semantic search (#206611), and cron lifecycle controls (#130247/#194794) have the clearest implementation paths and maintainer engagement. Operation timeouts (#233844) are already staged as a 4-PR split and should land soon.

---

## 7. User Feedback Summary

**Pain points (real users):**
- **Scale degradation**: Long-lived sessions (Telegram DMs at ~54k messages) become unusably slow — 19–25s context reads, growing per-turn hydration. Users explicitly cite 17-day-old sessions.
- **Cost opacity**: Delegated ACP runs produce unattributable spend (parent $0.04 vs child $14.14) — a blocker for teams budgeting agent automation.
- **Lifecycle control**: Cron jobs can't self-terminate; users report unwanted repeated deliveries (8 Telegram cards in 26 min, #204076) despite loop detectors.
- **Update fragility**: Multiple update-failure reports (2026.11.x line) — baseline capture taking 5,409s, `managed-service-stop-failed` loops, config-invalid failures. Update reliability is a recurring dissatisfaction theme.
- **Platform inconsistency**: Windows gateway readiness 7–9 min and 16–22s `status` calls; iOS multi-Gateway token loss; Apple app missing media rendering.

**Use cases observed**: multi-device personal assistant (iOS + macOS + Windows Gateways), staff-chat scheduled reports (Slack/Mattermost/Telegram/Feishu), browser automation via shared tabs, voice-call/Talk consultations, ACP sub-agent delegation.

**Satisfaction signals**: High contributor participation (82 contributors in v2026.12.22), active community feature proposals (Focus Week series), and quick beta iteration on reported issues (#233714 fixed within the beta line). Dissatisfaction concentrates on **reliability at scale and update/upgrade robustness** rather than missing features.

---

## 8. Backlog Watch

Important items needing maintainer attention:

- [#76493](https://github.com/openclaw/openclaw/issues/76493) — SecretRef in `mcp.servers[].env` (7 👍, security impact, needs security review). Open since May 2026.
- [#130257](https://github.com/openclaw/openclaw/issues/130257) — ACP cost attribution (21 comments, stale, needs product decision).
- [#130247](https://github.com/openclaw/openclaw/issues/130247) — Cron termination controls (20 comments, stale, needs product decision).
- [#144606](https://github.com/openclaw/openclaw/issues/144606) — Finite automation tool requests lose scope before creator discovery (security, needs product + security review).
- [#203471](https://github.com/openclaw/openclaw/issues/203471) — `doctor --lint` progress output (waiting on maintainer).
- [#187972](https://github.com/openclaw/openclaw/issues/187972) — Codex pre-relay image budget (P1, waiting on maintainer).
- [#209231](https://github.com/openclaw/openclaw/issues/209231) — Docs versioning mismatch (34 comments, `no-new-fix-pr`).
- [#194794](https://github.com/openclaw/openclaw/pull/194794) — Cron inspect-link config (PR open since Nov 7, P3).
- [#198374](https://github.com/openclaw/openclaw/pull/198374) — Windows Scheduled Task error naming (PR open since Nov 13, needs author).

**Recommendation**: The backlog shows a maintainer-bandwidth bottleneck on **product-decision-labeled, security-review-labeled, and stale-P1** items. Prioritizing #222470 (state-DB recovery path) and #198802 (heap leak) in the next beta cycle would materially de-risk production deployments, while #76493/#215485 would close a long-standing security ergonomics gap.

---

*Data source: github.com/openclaw/openclaw, 24h window ending 2026-12-29. Comment counts and labels as reported; `undefined` comment counts on new PRs indicate same-day creation.*

---

## Cross-Ecosystem Comparison

# Cross-Project Comparison Report — Personal AI Assistant / Agent Open-Source Ecosystem
**Data window:** 24 hours ending 2026-12-29
**Projects:** OpenClaw, Hermes Agent, IronClaw, QwenPaw, ZeroClaw

---

## 1. Ecosystem Overview

The personal AI assistant / agent OSS landscape in late 2026 is consolidating around **long-horizon, multi-channel, cost-sensitive deployments** rather than feature breadth. Across all active projects, the dominant engineering pressure is no longer "can the agent do X?" but "can it run reliably, affordably, and safely for weeks at a time across Telegram/Slack/Feishu/iOS/Windows?" Community feedback shows convergent pain around **session-scale degradation, context/memory cost control, update-path reliability, and sandbox/identity hardening** — signals that these frameworks are crossing from demo-grade to production-grade expectations. The market is stratified: one reference-grade incumbent (OpenClaw), a fast-following commercial-lab project (Hermes), a Chinese ecosystem leader (QwenPaw), a security-first Rust entrant (ZeroClaw), and a dormant outlier (IronClaw).

---

## 2. Activity Comparison

| Project | Issues (24h) | PRs (24h) | Release Status | Health Score* | Notes |
|---|---|---|---|---|---|
| **OpenClaw** | ~1,000 (500 issues / 500 PRs touched) | 500 (203 merged/closed, 297 open) | **4 releases** incl. `extended-stable` LTS | **B+** | High throughput; P0/P1 stability debt unresolved |
| **Hermes Agent** | 50 (48 open / 2 closed) | 50 (43 open / 7 merged) | 1 canary (`v1.1.2`) | **B** | Open:closed skew signals merge-throughput bottleneck |
| **QwenPaw** | 28 (13 active / 15 closed) | 47 (30 open / 17 merged) | No release (2.3.1 latest) | **B+** | Bug-heavy triage; two critical security items open |
| **ZeroClaw** | 16 (mostly open) | 50 (30 open / 20 merged) | No release (`v0.9.1` assembling) | **B** | Security-weighted; CI advisory failure unaddressed |
| **IronClaw** | 0 | 0 | None | **N/A** | Dormant — no activity in 24h |

*Health Score is a qualitative composite of throughput, merge ratio, unresolved severity-weighted bugs, and maintainer responsiveness. B+/B indicates healthy activity with identifiable bottlenecks; N/A for inactive projects.*

**Interpretation:** OpenClaw operates an order of magnitude larger than peers (10–20× issue/PR volume), but its severity-weighted backlog (P0 iOS token loss, P1 restart-loop, P1 heap leak) is proportionally heavier. ZeroClaw and Hermes show the classic **open-PR-accumulation** pattern where contributions outpace review bandwidth — a leading indicator of maintainer strain.

---

## 3. OpenClaw's Position

**Advantages over peers:**
- **Scale of contributor base:** 82 contributors in a single stable release (v2026.12.22); peers operate with 5–15 active contributors per window.
- **Release discipline:** Only project shipping a formal LTS-equivalent (`extended-stable`), signaling enterprise-readiness ambition.
- **Feature surface:** Multi-device Gateway, browser automation, ACP sub-agent delegation, voice/Talk — no peer matches this breadth.
- **Ecosystem gravity:** Hot issues (#185111, #209231, #130257) attract 20–47 comments — discussion density 3–5× peers.

**Technical approach differences:**
- OpenClaw is a **Gateway-centric architecture** (session-isolation, multi-account, WAL state DB) with explicit sub-agent/ACP delegation. Peers are lighter: Hermes leans on a Desktop + CLI + A2A model; QwenPaw emphasizes multi-channel (QQ/Telegram/Feishu/WeCom/DingTalk) with a plugin harness; ZeroClaw is a **Rust, identity-first** design (OIDC daemon refresh, `call_local` verification).
- OpenClaw's complexity is its moat *and* its liability — most P0/P1 bugs stem from state-DB integrity and Gateway lifecycle.

**Community size comparison:**
| Project | Est. Active Contributors/Window | Discussion Depth |
|---|---|---|
| OpenClaw | 80+ | Very high (47-comment threads) |
| Hermes | 20–30 | Medium-high (29-comment peak) |
| QwenPaw | 15–25 | Medium (27-comment peak) |
| ZeroClaw | 10–15 | Medium (8-comment peak) |

OpenClaw remains the **de facto reference implementation**, but its lead is narrowing as peers close specific gaps (ZeroClaw on security identity, QwenPaw on multi-channel, Hermes on desktop polish).

---

## 4. Shared Technical Focus Areas

Five cross-cutting requirements emerge independently across ≥3 projects:

| Theme | Projects | Specific Needs |
|---|---|---|
| **Session-scale / context cost control** | OpenClaw (#185111, #209573), QwenPaw (#9361, #9540, #9508), Hermes (#157583, #10585), ZeroClaw (#13786, #11908) | Context-read latency at 200k+ events; memory-recall budgets; prompt-cache preservation; system-prompt skill drop silently |
| **Update-path reliability** | OpenClaw (#202954, #201251, #204150), Hermes (#169598, #178690), QwenPaw (2.3.1 fixes) | Silent update failures; baseline capture taking hours; restart loops post-update |
| **Sandbox / secret hardening** | OpenClaw (#76493, #215485), QwenPaw (#9528 Landlock escape, #9537 deny_paths), ZeroClaw (#13798 advisories, #10755 provenance), Hermes (#178694, #178682, #178554) | Token masking in errors; tool-preview redaction; webhook signature validation; path-deny enforcement |
| **Memory correctness & provenance** | OpenClaw (#130257 cost attribution), ZeroClaw (#10755, #12607), Hermes (#10354/#10355 Living Memory), QwenPaw (#9361) | Auditable merges; correction semantics; cost attribution for delegated runs |
| **Headless / automation reliability** | Hermes (#98488 A2A deadlock), QwenPaw (#9414 background tasks), ZeroClaw (#11324 daemon identity), OpenClaw (#235245 owner-tool grants) | Approval gates in non-interactive contexts; notification routing; identity verification |
| **i18n / surface parity** | Hermes (#148341, #177931), QwenPaw (multi-channel), OpenClaw (implicit) | Mobile parity with Desktop; CJK IME performance; localized warnings |

**The convergence is striking:** four independent teams are independently re-discovering that **memory and context budgets are the #1 cost/reliability lever** in 2026 — this is now a category-defining requirement, not a per-project feature.

---

## 5. Differentiation Analysis

| Dimension | OpenClaw | Hermes Agent | QwenPaw | ZeroClaw |
|---|---|---|---|---|
| **Primary focus** | Gateway-scale multi-device assistant | Desktop + CLI + A2A commercial-lab agent | Multi-channel (CN-first) agent platform | Security/identity-first Rust agent |
| **Target users** | Power users, multi-device, teams budgeting agents | Researchers, Desktop-first users | Chinese enterprise & consumer channels | Enterprise-adjacent, auditability-driven |
| **Architecture** | Gateway + session DB + ACP delegation | Desktop/TUI + A2A + canary releases | Plugin harness + channel adapters | Daemon + OIDC + Rust runtime |
| **Language/stack** | Mixed (TS/Go/Rust components) | Python + native desktop | Python + desktop shell | Rust |
| **Distinctive feature** | `extended-stable` LTS, sub-agent security grants | Living Memory proposals, harness switching | Full-duplex voice, MLX local inference | Daemon-held OIDC refresh (ADR-017) |
| **Weakest area** | State-DB integrity, Windows readiness | Update trust, mobile parity | Sandbox escapes, context cost | CI advisory debt, XL PR bottleneck |

**Key architectural divergence:** OpenClaw treats the **Gateway as the trust boundary**; ZeroClaw treats **daemon identity** as the boundary; Hermes treats the **Desktop session** as the boundary; QwenPaw treats the **channel adapter** as the boundary. These are genuinely different security models, and each surfaces different bug classes — a signal that the ecosystem has not yet converged on a canonical agent security architecture.

---

## 6. Community Momentum & Maturity

**Activity tiers:**

- **Tier 1 — High-velocity incumbent:** **OpenClaw** (1,000 touches/24h). Rapid iteration but **stabilizing under load** — the beta line is converging on session isolation while a P0/P1 tail persists.
- **Tier 2 — Fast iterating, bandwidth-constrained:** **Hermes Agent** and **QwenPaw** (50 and 47 touches/24h). Both are **feature-converging** — multiple related PRs closing (steer mode, harness switching, memory gating) — but their open:closed ratios reveal maintainer throughput as the binding constraint.
- **Tier 3 — Focused hardening:** **ZeroClaw** (16 issues / 50 PRs). Actively **stabilizing** — security-first posture, ADR-driven architecture, but an unaddressed CI advisory and stalled XL PRs.
- **Tier 4 — Dormant:** **IronClaw** — no activity; likely abandoned or in stealth reset.

**Maturity signals:**
- OpenClaw is the only project with an LTS line → most mature release engineering.
- ZeroClaw is the only project with formal ADRs → most mature *design* process.
- Hermes and QwenPaw have the largest open-PR backlogs relative to merges → least mature review pipelines.
- All four active projects show **stale-P1 items** — a category-wide maintainer-bandwidth problem.

---

## 7. Trend Signals (Value for AI Agent Developers)

1. **Memory and context budgeting is the new battleground.** Across four projects, users quantify waste precisely (5.3K chars/request, 14K chars per two-word message, 80% API-cost reduction requests). **Actionable:** build memory systems with explicit token budgets, provenance metadata, and gating primitives — this is where differentiation and cost savings live.

2. **"Reliable for weeks" is the new bar.** Sessions running 17+ days, 200k+ events, and 79k active transcripts are common. Frameworks that don't engineer for long-horizon state (WAL integrity, compaction recovery, per-turn hydration cost) will lose power users. **Actionable:** treat session-scale latency as a P1 metric from day one.

3. **Silent failures destroy trust faster than crashes.** Recurring theme: updates that "succeed" but don't apply, skills silently dropped at prompt budget, overwrites without warning, memory corrections that don't take. **Actionable:** audit every silent-degradation path; prefer loud failures with recovery guidance.

4. **Security is shifting from "sandbox" to "identity + provenance."** ZeroClaw's OIDC daemon refresh, OpenClaw's owner-tool grants, QwenPaw's Landlock escapes, and Hermes' webhook signing all point the same direction: **verifiable agent identity and auditable memory provenance** are becoming table stakes. **Actionable:** adopt ADR-style design records and treat identity as a first-class primitive, not a plugin.

5. **Update/upgrade robustness is an underserved differentiator.** Every active project has open update-failure bugs. A framework that ships *reliable, resumable, verified* updates would win meaningful mindshare. **Actionable:** invest in update-path testing and rollback semantics as a feature, not a chore.

6. **i18n and surface parity signal real production adoption.** CJK IME lag, 17-language mobile parity, Chinese channel support (QQ/Feishu/WeCom) — these are not vanity features; they reflect paying, non-English users. **Actionable:** design for i18n and multi-surface parity early; retrofitting is expensive (see Hermes #148341).

7. **Maintainer bandwidth is the ecosystem's shared bottleneck.** Open-PR accumulation across Hermes, QwenPaw, and ZeroClaw, plus stale-P1s in OpenClaw, indicates the category is **contribution-rich but review-poor**. **Actionable for adopters:** factor maintainer responsiveness into framework selection; for contributors: small, well-scoped PRs land faster (e.g., QwenPaw's #9538/#9539 pattern).

---

**Bottom line for decision-makers:** OpenClaw remains the reference and the safest bet for breadth and release maturity, but its stability debt at scale is real. ZeroClaw offers the strongest security architecture story. Hermes and QwenPaw are strong regional/desktop alternatives with active roadmaps but review-constrained throughput. Across all projects, **memory/context economics and update reliability** are the two highest-leverage investment areas for the next two quarters.

*Report compiled from 2026-12-29 community digests. Health scores are qualitative; all counts as reported by source digests.*

---

## Peer Project Reports

<details>
<summary><strong>Hermes Agent</strong> — <a href="https://github.com/nousresearch/hermes-agent">nousresearch/hermes-agent</a></summary>

# Hermes Agent — Project Digest
**Date:** 2026-12-29
**Repository:** [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

---

## 1. Today's Overview

Hermes Agent is in a high-velocity maintenance and stabilization phase. Over the last 24 hours, the project saw **50 issues updated** (48 open, only 2 closed) and **50 PRs updated** (43 open, 7 merged/closed), alongside **1 new canary release** (`v1.1.2`). The activity skew is heavily toward open items, indicating that incoming report and PR volume is outpacing merge throughput — a common pattern for a fast-moving agent framework with an active community. Noteworthy themes today include i18n/localization gaps (mobile, estop), desktop/session reliability, compaction and prompt-cache efficiency, and several security-hardening PRs (token masking, tool-preview redaction, webhook signature handling). Overall project health is strong but maintainer bandwidth appears to be the binding constraint, with a large set of `needs-decision` and `sweeper:destination-undecided` items accumulating.

---

## 2. Releases

**New release:** `canary.20261228T065539Z-v1.1.2` — [Hermes Agent canary](https://github.com/NousResearch/hermes-agent/releases)
- **Release date:** December 28, 2026
- **Channel:** Canary (pre-stable)
- **Contents:** The release notes expose a **Hermes Builds table** and **Hermes Desktop downloads** (macOS Apple Silicon DMG, with additional OS/arch entries truncated in the source).

**Notes for users:**
- No explicit breaking-change or migration notes were published with this canary in the provided data.
- This is a canary build, so it is not recommended for production use; users on stable should wait for the promoted stable tag.
- Given today's PR queue includes an update-mechanism fix ([#178690](https://github.com/NousResearch/hermes-agent/pull/178690) — fetching stable release commit and tag together) and a macOS silent-update failure ([#169598](https://github.com/NousResearch/hermes-agent/issues/169598)), users on macOS should be cautious with in-app updates until those land.

---

## 3. Project Progress

**Merged/closed PRs today (7 total, notable):**
- [#167407](https://github.com/NousResearch/hermes-agent/pull/167407) — **CLOSED** `chore(test): add hypothesis to dev dependencies with hermetic conftest profile`. Adds `hypothesis==6.170.29` for property-based/stateful testing and redirects Hypothesis storage into a session temp dir so parallel workers don't dirty the checkout. Improves test infrastructure reliability.

**Closed issues today (2 total, notable):**
- [#89001](https://github.com/NousResearch/hermes-agent/issues/89001) — **CLOSED** `[type/security] maleware` (needs-repro). A user-reported malware-scare screenshot on install; closed as likely misdiagnosis, but reflects ongoing user trust concerns around the install/update path.
- [#163135](https://github.com/NousResearch/hermes-agent/issues/163135) — **CLOSED** `[type/security] Secrets: in Docker mode the agent shares uid 10000 with the gateway, so the .env read block cannot hold`. A meaningful Docker security-model issue now closed, though the resolution mechanism isn't detailed in the excerpt.

**Features/fixes advancing in the open PR queue (high-signal):**
- **Update reliability:** [#178690](https://github.com/NousResearch/hermes-agent/pull/178690) fix for double-fetch during stable updates.
- **Compaction correctness:** [#178689](https://github.com/NousResearch/hermes-agent/pull/178689) stops GPT compaction output from growing each cycle; [#178624](https://github.com/NousResearch/hermes-agent/pull/178624) sends role-typed turns to the summarizer.
- **Security hardening:** [#178694](https://github.com/NousResearch/hermes-agent/pull/178694) mask tokens in `last_auth_error`; [#178682](https://github.com/NousResearch/hermes-agent/pull/178682) redact every tool preview before truncation; [#178554](https://github.com/NousResearch/hermes-agent/pull/178554) take webhook event from signed body.
- **CLI/TUI correctness:** [#178707](https://github.com/NousResearch/hermes-agent/pull/178707) `--stdin` for piped input; [#162193](https://github.com/NousResearch/hermes-agent/pull/162193) `/save` no longer overwrites files silently.
- **Localization:** [#171564](https://github.com/NousResearch/hermes-agent/pull/171564) localize model-switch confirmation warnings.

---

## 4. Community Hot Topics

Ranked by comment volume and reactions in the last 24h:

| Rank | Item | Comments | 👍 | Link |
|---|---|---|---|---|
| 1 | **[#148341] Mobile app beta has no i18n — ship the same 17-language UI** | 29 | 5 | [Issue](https://github.com/NousResearch/hermes-agent/issues/148341) |
| 2 | **[#10567] Add `--host` and CORS config for dashboard (Tailscale/VPN access)** | 14 | 14 | [Issue](https://github.com/NousResearch/hermes-agent/issues/10567) |
| 3 | **[#98488] A2A-served turns fall through to interactive CLI approval and block for full timeout** | 14 | 0 | [Issue](https://github.com/NousResearch/hermes-agent/issues/98488) |
| 4 | **[#167992] Desktop typing lag in long sessions (IME 90–360 ms vs synthetic 0–11 ms)** | 12 | 1 | [Issue](https://github.com/NousResearch/hermes-agent/issues/167992) |
| 5 | **[#169598] macOS desktop update silently fails if app doesn't quit cleanly** | 10 | 0 | [Issue](https://github.com/NousResearch/hermes-agent/issues/169598) |

**Underlying needs analysis:**
- **#148341 (i18n parity):** The strongest signal today. Users expect the mobile beta to match Desktop/web's 17-language support. This is a **parity gap between surfaces**, and the high comment count suggests sustained user pressure.
- **#10567 (remote dashboard access):** 14 👍 with a clear use case — accessing `hermes dashboard` over Tailscale/VPN. Hardcoded `127.0.0.1` binding and localhost-only CORS block legitimate remote use. This is a **deployment-flexibility** need.
- **#98488 (A2A approval deadlock):** A headless A2A turn hits the dangerous-command gate, renders an approval prompt to a non-existent terminal, and stalls 300s. This is a **headless/automation reliability** blocker with no reactions but real severity.
- **#167992 (desktop typing lag):** Performance regression specifically affecting CJK IME input in long sessions — an **accessibility/internationalization-adjacent performance** issue.
- **#169598 (macOS silent update failure):** Trust/UX failure where the app returns on the old version with no error. Impacts **update-path reliability**.

---

## 5. Bugs & Stability

Ranked by severity (P1/P2 priority and impact):

**P1 / High:**
- **[#169598](https://github.com/NousResearch/hermes-agent/issues/169598)** — macOS desktop update silently fails; returns on old version with no error. *No fix PR visible today.*
- **[#148341](https://github.com/NousResearch/hermes-agent/issues/148341)** — Mobile i18n missing (listed here for parity impact; arguably a feature gap). *No fix PR visible.*

**P2 / Medium-High:**
- **[#98488](https://github.com/NousResearch/hermes-agent/issues/98488)** — A2A turns block for full `approvals.timeout` (300s) on dangerous-command gate because approval renders to a non-existent terminal. **Automation-breaking.** *No fix PR visible.*
- **[#167992](https://github.com/NousResearch/hermes-agent/issues/167992)** — Desktop typing lag (90–360 ms/keystroke) in long sessions with real CJK IME input. *No fix PR visible.*
- **[#160525](https://github.com/NousResearch/hermes-agent/issues/160525)** — Gateway follow-up can load another profile's transcript when restored profiles share a session ID. **Cross-profile data isolation risk.** *No fix PR visible.*
- **[#157583](https://github.com/NousResearch/hermes-agent/issues/157583)** — Turn after an image message misses prompt cache (image rows reloaded without injected context). Cost/latency impact. *No fix PR visible.*
- **[#174749](https://github.com/NousResearch/hermes-agent/issues/174749)** — Desktop loses selected plugin tab on second click when tab strip is crowded. *No fix PR visible.*
- **[#171430](https://github.com/NousResearch/hermes-agent/issues/171430)** — Android shows every conversation unread on first open; leaves 5–10 older unread. *No fix PR visible.*
- **[#177931](https://github.com/NousResearch/hermes-agent/issues/177931)** — `agent/estop.py::paused_reply()` hardcodes English instead of `agent.i18n.t()`. *Fix likely trivial; no PR visible.*
- **[#156594](https://github.com/NousResearch/hermes-agent/issues/156594)** — `comfyui` skill returns 500 on every bundled workflow (`_comment` key sent as a prompt node). *No fix PR visible.*

**P3 / Lower:**
- [#70647](https://github.com/NousResearch/hermes-agent/issues/70647) — `-z/--oneshot` silently ignores piped stdin despite docs. **Fix PR exists:** [#178707](https://github.com/NousResearch/hermes-agent/pull/178707).
- [#42280](https://github.com/NousResearch/hermes-agent/issues/42280) — Desktop composer pastes Word rich text as image attachment.
- [#124687](https://github.com/NousResearch/hermes-agent/issues/124687) — TUI OSC-11 theme flash on startup.
- [#171532](https://github.com/NousResearch/hermes-agent/issues/171532) — Gateway Webapp images/pasted text fail to open from history.

**Security-track bugs (open):**
- [#98753](https://github.com/NousResearch/hermes-agent/issues/98753) — Tool-result credentials can survive across durable/callback sinks (P3).
- [#171532](https://github.com/NousResearch/hermes-agent/issues/171532) and [#89001](https://github.com/NousResearch/hermes-agent/issues/89001, now closed).

**Stability assessment:** No crashes reported today, but **several correctness/data-isolation bugs (#98488, #160525, #157583) and update-path failures (#169598) lack corresponding fix PRs**, suggesting the bug backlog is widening faster than fixes arrive.

---

## 6. Feature Requests & Roadmap Signals

**Most likely to land in the next version (active PRs already in flight):**
- **Piped-stdin support for `-z/--oneshot`** — [PR #178707](https://github.com/NousResearch/hermes-agent/pull/178707) directly addresses [#70647](https://github.com/NousResearch/hermes-agent/issues/70647). High confidence.
- **`/save` overwrite safety** — [PR #162193](https://github.com/NousResearch/hermes-agent/pull/162193).
- **Localized model-switch warnings** — [PR #171564](https://github.com/NousResearch/hermes-agent/pull/171564).
- **Composer ghost-text reply suggestions** — [PR #137560](https://github.com/NousResearch/hermes-agent/pull/137560) (salvage).
- **Desktop "expand text diagrams by default" setting** — [PR #178688](https://github.com/NousResearch/hermes-agent/pull/178688).

**Strong community demand, not yet in PR (candidates for roadmap):**
- **Dashboard `--host` / CORS for Tailscale/VPN** — [#10567](https://github.com/NousResearch/hermes-agent/issues/10567) (14 👍). High-value, low-complexity; likely candidate.
- **Mobile app i18n (17 languages)** — [#148341](https://github.com/NousResearch/hermes-agent/issues/148341). Parity demand; large surface area.
- **Multi-Telegram-bot gateway routing** — [#10452](https://github.com/NousResearch/hermes-agent/issues/10452) (4 👍, `effort-large`).
- **Scope `session_search` to current chat by default** — [#10554](https://github.com/NousResearch/hermes-agent/issues/10554). Behavior change flagged.
- **`/context` slash command + richer `/usage`** — [#10617](https://github.com/NousResearch/hermes-agent/issues/10617).
- **Multi-resolution context compression (MEMORY.md/USER.md)** to cut API costs 80%+ — [#10585](https://github.com/NousResearch/hermes-agent/issues/10585).
- **Living Memory System / Living System Architecture** — [#10354](https://github.com/NousResearch/hermes-agent/issues/10354), [#10355](https://github.com/NousResearch/hermes-agent/issues/10355). Large, architecture-level proposals flagged `needs-decision` and `destination-undecided`.
- **First-run web onboarding wizard** — [#10488](https://github.com/NousResearch/hermes-agent/issues/10488).

**Prediction:** The `--stdin` fix, `/save` safety, and i18n warning localization are the most likely near-term landings. The dashboard remote-access request (#10567) has the strongest effort-to-value ratio and community backing for the next minor feature slot.

---

## 7. User Feedback Summary

**Pain points (explicit):**
- **Surface parity:** Users are frustrated that Desktop and web have 17-language support but Mobile beta and even some core paths (`estop.py`) remain English-only ([#148341](https://github.com/NousResearch/hermes-agent/issues/148341), [#177931](https://github.com/NousResearch/hermes-agent/issues/177931)).
- **Headless/automation reliability:** A2A tasks hitting interactive approval panels is a real blocker for programmatic use ([#98488](https://github.com/NousResearch/hermes-agent/issues/98488)); Docker secrets isolation was a concern until [#163135](https://github.com/NousResearch/hermes-agent/issues/163135) closed.
- **Performance in long sessions:** Both Desktop typing ([#167992](https://github.com/NousResearch/hermes-agent/issues/167992)) and prompt-cache misses ([#157583](https://github.com/NousResearch/hermes-agent/issues/157583)) degrade the long-session experience users specifically value ("as the agent grows with you" — [#10585](https://github.com/NousResearch/hermes-agent/issues/10585)).
- **Update trust:** macOS silent-update failures erode confidence in the release channel ([#169598](https://github.com/NousResearch/hermes-agent/issues/169598)).
- **Cost sensitivity:** Multiple requests target token/cost reduction ([#10585](https://github.com/NousResearch/hermes-agent/issues/10585), [#10617](https://github.com/NousResearch/hermes-agent/issues/10617)).

**Satisfaction signals:**
- Users describe Hermes as "incredible" and praise its growth-with-you memory model ([#10585](https://github.com/NousResearch/hermes-agent/issues/10585)).
- High 👍 counts on remote-access (#10567, 14) and multi-bot (#10452, 4) show engaged, deployment-serious users.

**Dissatisfaction drivers:** Silent failures (no error dialog) and configuration that silently ignores user input (pipes, overwrites) recur as themes.

---

## 8. Backlog Watch

Long-unanswered or important items needing maintainer attention (older creation dates, active today):

| Issue/PR | Age (created) | Priority | Concern |
|---|---|---|---|
| [#10567](https://github.com/NousResearch/hermes-agent/issues/10567) | 2026-04-15 | P3, 14 👍 | Remote dashboard access — high community backing, still undecided |
| [#10354](https://github.com/NousResearch/hermes-agent/issues/10354) | 2026-04-15 | P3, architecture | Living System Architecture — `needs-decision`, no destination |
| [#10355](https://github.com/NousResearch/hermes-agent/issues/10355) | 2026-04-15 | P3, tool/memory | Living Memory System — large scope, undecided |
| [#10452](https://github.com/NousResearch/hermes-agent/issues/10452) | 2026-04-15 | P3, effort-large | Multi-Telegram bots — 4 👍, awaiting decision |
| [#10488](https://github.com/NousResearch/hermes-agent/issues/10488) | 2026-04-15 | P3 | First-run web onboarding wizard |
| [#10418](https://github.com/NousResearch/hermes-agent/issues/10418) | 2026-04-15 | P3, effort-small | Configurable TUI input max height — trivial, still open |
| [#10422](https://github.com/NousResearch/hermes-agent/issues/10422) | 2026-04-15 | P3 | jMRI standard retrieval interface for MCP |
| [#70647](https://github.com/NousResearch/hermes-agent/issues/70647) | 2026-07-24 | P2 | `-z/--oneshot` ignores stdin — **fix PR #178707 now open** |
| [#98488](https://github.com/NousResearch/hermes-agent/issues/98488) | 2026-08-30 | P2, `needs-decision` | A2A approval deadlock — severity high, no fix |
| [#98753](https://github.com/NousResearch/hermes-agent/issues/98753) | 2026-08-30 | P

</details>

<details>
<summary><strong>IronClaw</strong> — <a href="https://github.com/nearai/ironclaw">nearai/ironclaw</a></summary>

No activity in the last 24 hours.

</details>

<details>
<summary><strong>QwenPaw</strong> — <a href="https://github.com/agentscope-ai/QwenPaw">agentscope-ai/QwenPaw</a></summary>

# QwenPaw Project Digest — 2026-12-29

## 1. Today's Overview

QwenPaw shows **high-velocity maintenance activity** with 28 issues and 47 PRs updated in the last 24h, though no new releases were cut. The ratio of activity is skewed toward triage: 15 issues closed versus 13 still active, and 17 PRs merged/closed versus 30 open, suggesting maintainers are processing a large backlog rather than shipping new features. The issue mix is notably **bug-heavy**, spanning sandbox security (Landlock escapes), Windows compatibility, provider/model configuration, and multi-channel session reliability — a sign the project is maturing into real-world deployment scenarios. Long-running feature threads (mid-turn steering, harness switching, Linux desktop parity) are converging toward mergeable PRs, indicating the roadmap is actively being executed. Overall project health is **strong but resource-stretched**: many "Under Review" PRs and 2-comment issues indicate maintainer attention is the binding constraint.

## 2. Releases

**No new releases in the last 24 hours.** The latest referenced shipped versions in issues are **2.3.1 / 2.3.1.post1** and a **2.3.0-beta.1** desktop build. Several fixes merged today (e.g., #9414 background task hardening, #9153 channel queue isolation) would likely roll into a forthcoming 2.3.2 or 2.4.0.

## 3. Project Progress

**Merged/closed PRs today (high-impact):**

- **[#9414](https://github.com/agentscope-ai/QwenPaw/pull/9414) — fix(tasks): harden background task notification ownership and policy** (closed) — Fixes misrouted task notifications to the root session, stops creating new chats when the caller chat is missing, blocks internal/nested tasks from notifying, and stops forcing `approval_level=off`. Directly closes a class of reliability/security concerns.
- **[#9153](https://github.com/agentscope-ai/QwenPaw/pull/9153) — fix(channels): isolate independent delivery groups drained from session queue** (closed, closes #9137) — Prevents one ACL/owner group's failure from poisoning an entire drained batch.

**Notable issues closed today (fixes landed or resolved):**

- **[#9412](https://github.com/agentscope-ai/QwenPaw/issues/9412)** — Background task notifications targeting the wrong session / forcing approval off (resolved by #9414).
- **[#9160](https://github.com/agentscope-ai/QwenPaw/issues/9160)** — Windows version detection logic fix (build ≥ 22000 = Windows 11).
- **[#9176](https://github.com/agentscope-ai/QwenPaw/issues/9176)** — Windows mypy shutdown PID narrowing errors.
- **[#8435](https://github.com/agentscope-ai/QwenPaw/issues/8435)** — LLM stream hang from unreleased rate-limiter semaphore.
- **[#9303](https://github.com/agentscope-ai/QwenPaw/issues/9303)** — `no_active_turn` steer rejection at turn-startup window.
- **[#8071](https://github.com/agentscope-ai/QwenPaw/issues/8071)** — Plugin-facing theme extension point (27 comments, finally closed).
- **[#8616](https://github.com/agentscope-ai/QwenPaw/issues/8616)** — Windows 11 IoT LTSC startup failure.

**Open PRs actively advancing features:**

- **[#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165)** — Harness switching (QwenPaw ↔ Codex) in the same chat.
- **[#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417)** — Full-duplex voice chat with agent handoffs.
- **[#9356](https://github.com/agentscope-ai/QwenPaw/pull/9356)** — QwenPaw Creator 2.1.1 (cut-aware planning, async images).
- **[#9533](https://github.com/agentscope-ai/QwenPaw/pull/9533)** — Unified Console settings/resource management.
- **[#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647)** — Standalone MLX provider plugin (Apple Silicon local inference).

## 4. Community Hot Topics

Ranked by discussion volume:

1. **[#8071 — Plugin-facing theme extension point](https://github.com/agentscope-ai/QwenPaw/issues/8071)** (27 comments, closed) — The single most-discussed item updated today. Underlying need: **plugin ecosystem maturity**. Plugin authors only have one theme knob (`colorPrimary`) versus the rich user-facing palette UI, so third-party plugins visually clash with the host. Closing this signals the project is investing in extensibility as a differentiator.

2. **[#9464 — Desktop misses frontend plugins loaded after startup scan](https://github.com/agentscope-ai/QwenPaw/issues/9464)** (8 comments, open) — Plugin loading order/race condition. Underlying need: **reliable plugin lifecycle in desktop vs. browser parity**.

3. **[#9361 — Gate and budget automatic memory recall](https://github.com/agentscope-ai/QwenPaw/issues/9361)** (7 comments, open) — A two-character confirmation word injects ~14K characters of irrelevant memory into context every turn, with no min-length gate, no token budget, and link expansion always on. Underlying need: **context cost control and prompt-injection surface reduction**. This is a sophisticated power-user concern.

4. **[#9377 — Stale session-level model override bricks conversations](https://github.com/agentscope-ai/QwenPaw/issues/9377)** (5 comments) & **[#7990 — Missing `thinking_param_style` for Aliyun Token Plan](https://github.com/agentscope-ai/QwenPaw/issues/7990)** (5 comments) — Both center on **model/provider configuration robustness**.

5. **[#1775 — Codex-style steer mode](https://github.com/agentscope-ai/QwenPaw/issues/1775)** (5 comments, closed) — Foundational feature request for mid-turn correction, which spawned the cluster of steer-related work (#8774, #7461, #9303).

**Analysis:** The community's dominant needs are (a) **controllable context/memory costs**, (b) **plugin ecosystem extensibility**, and (c) **provider/model configuration that degrades gracefully** rather than bricking sessions.

## 5. Bugs & Stability

Ranked by severity:

### Critical — Security
- **[#9528 — Landlock sandbox escape to unconfined host execution (CWE-367)](https://github.com/agentscope-ai/QwenPaw/issues/9528)** (open) — Per-command enforcement script written to shared `/tmp` and executed as a plain host process, enabling a TOCTOU race to escape the sandbox. **No fix PR linked yet.**

### Critical — Sandbox Policy
- **[#9537 — `deny_paths` not enforced for subpaths of system read-only paths](https://github.com/agentscope-ai/QwenPaw/issues/9537)** (open) — `deny_paths=["/etc/hostname"]` still leaves the file readable. **Fix PR exists: [#9539](https://github.com/agentscope-ai/QwenPaw/pull/9539)** (open).

### High — Session Bricking / Data Loss
- **[#9540 — `recall_history` schema duplicates ~5.3K chars per request](https://github.com/agentscope-ai/QwenPaw/issues/9540)** (open) — Fixed cost on every request, no override path.
- **[#9536 — `supports_audio=false` ignored; one audio block permanently breaks session](https://github.com/agentscope-ai/QwenPaw/issues/9536)** (open) — Code 3209 rejection unrecognized. **Fix PR exists: [#9538](https://github.com/agentscope-ai/QwenPaw/pull/9538)** (open).
- **[#9086 — Unbounded `full_history=true` saturates backend; large QQ sessions can't recover via `/new`](https://github.com/agentscope-ai/QwenPaw/issues/9086)** (open) — No fix PR.
- **[#9508 — Scroll keeps inline base64 media until eviction; sessions stall near compaction trigger](https://github.com/agentscope-ai/QwenPaw/issues/9508)** (open) — No fix PR.

### Medium — Platform-Specific
- **[#9530 — Windows `run_code` subprocesses hang on inherited worker stdin](https://github.com/agentscope-ai/QwenPaw/issues/9530)** (open) — No stdin redirection in `_worker.py`/`process.py`.
- **[#9514 — Telegram channel `STARTUP_TIMEOUT`, never retried](https://github.com/agentscope-ai/QwenPaw/issues/9514)** (open).
- **[#9506 — Web App `/m` login loop](https://github.com/agentscope-ai/QwenPaw/issues/9506)** (open) — Email sign-in succeeds but returns to login page repeatedly.

### Lower
- **[#9535 — Custom providers can add but not save "decision" models (`unsupported_provider`)](https://github.com/agentscope-ai/QwenPaw/issues/9535)** (open).

**Trend:** Today skews toward **security-sensitive and session-persistence bugs**. Two have in-flight fix PRs (#9539, #9538); the sandbox escape #9528 notably has **no fix PR**, making it the highest-risk open item.

## 6. Feature Requests & Roadmap Signals

| Request | Issue | Likelihood for next version |
|---|---|---|
| Mid-turn steer / in-round event injection | [#1775](https://github.com/agentscope-ai/QwenPaw/issues/1775), [#8774](https://github.com/agentscope-ai/QwenPaw/issues/8774), [#7461](https://github.com/agentscope-ai/QwenPaw/issues/7461) | **High** — three related threads closed today; foundational PRs in flight |
| Memory recall gating/budgeting | [#9361](https://github.com/agentscope-ai/QwenPaw/issues/9361) | **High** — well-specified, power-user demand |
| Background task callback/notification | [#7056](https://github.com/agentscope-ai/QwenPaw/issues/7056) | **Landed** — closed, related to merged #9414 |
| Linux desktop parity (deb + AppImage, Wayland Computer Use, Chrome Native Messaging) | [#8442](https://github.com/agentscope-ai/QwenPaw/issues/8442) | **Medium** — closed, large scope |
| Dedicated model for auto chat titles | PR [#9358](https://github.com/agentscope-ai/QwenPaw/pull/9358) | **Medium-High** — open, small |
| Harness switching (QwenPaw ↔ Codex) | PR [#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) | **Medium** — large, under review |
| Full-duplex voice chat | PR [#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417) | **Medium** — large, under review |
| MLX standalone provider (Apple Silicon) | PR [#8647](https://github.com/agentscope-ai/QwenPaw/pull/8647) | **Medium** — under review |

**Prediction:** The next minor release (2.4.x) will likely headline **steer/mid-turn interaction**, **memory recall controls**, and **background task robustness**, with voice/harness switching and MLX landing as larger tentpole features.

## 7. User Feedback Summary

**Pain points (dissatisfaction):**
- **Runaway context costs** — Users are quantifying waste precisely (5.3K chars/request in #9540; 14K chars per two-word message in #9361). This is the most articulate and repeated complaint, indicating the cost/context budget story lags the feature set.
- **Session fragility** — A single audio block (#9536), a stale disabled provider (#9377), or unbounded history (#9086) can permanently brick or stall a conversation. Users expect graceful degradation.
- **Platform inconsistency** — Desktop vs. browser plugin behavior diverges (#9464); Windows gets out-of-band failures (#9530, #9514, #8616); the mobile web login loop (#9506) blocks entry entirely.
- **Data loss on crash** — #6542 (closed) about non-realtime JSONL flushing reflects anxiety over losing long, valuable conversations.

**Positive signals / satisfaction:**
- The community is **deeply engaged and technically sophisticated** — issue #9361 and #9540 include file paths and line numbers, implying users are reading source, not just reporting surface symptoms.
- Fast closure of the 27-comment theme-extension thread (#8071) and prompt fixes for #9537/#9536 suggest responsive maintainership on well-scoped reports.
- Demand for **Codex-parity** features (#1775) and **Linux/macOS parity** (#8442) signals users see QwenPaw as a serious primary agent tool, not a toy.

**Use cases surfacing:** Multi-channel deployment (QQ, Telegram, Feishu, WeCom, DingTalk), long-running autonomous tasks, local/Apple-Silicon inference (MLX), voice interaction, and plugin customization.

## 8. Backlog Watch

Items needing maintainer attention (long-lived or unanswered, high impact):

- **[#9528 — Landlock sandbox escape (CWE-367)](https://github.com/agentscope-ai/QwenPaw/issues/9528)** — Security-critical, zero fix PR, opened 2026-12-28. **Highest priority.**
- **[#9086 — Unbounded `full_history=true` saturates backend](https://github.com/agentscope-ai/QwenPaw/issues/9086)** — Open since 2026-12-06, confirmed still present on upstream `main`, no fix. Affects large-scale channel deployments.
- **[#9508 — Base64 media retained until eviction stalls sessions](https://github.com/agentscope-ai/QwenPaw/issues/9508)** — Opened 2026-12-26, no fix PR, directly compounds the context-cost theme.
- **[#8647 — MLX standalone provider plugin](https://github.com/agentscope-ai/QwenPaw/pull/8647)** — Under Review since 2026-11-09 (~7 weeks), XXXL size. Apple-Silicon users blocked on this.
- **[#6953 — Sort tool schemas to stabilize LLM prefix cache](https://github.com/agentscope-ai/QwenPaw/pull/6953)** — First-time contributor, open since 2026-08-12 (~4.5 months), small perf win with cache/cost upside; low-risk candidate to merge or close.
- **[#9165](https://github.com/agentscope-ai/QwenPaw/pull/9165) & [#9417](https://github.com/agentscope-ai/QwenPaw/pull/9417)** — Two XXXL feature PRs under review; both will need sustained reviewer bandwidth.
- **[#9535 — Custom provider "decision" models unsaveable](https://github.com/agentscope-ai/QwenPaw/issues/9535)** & **[#9377 — Stale model override bricks chat](https://github.com/agentscope-ai/QwenPaw/issues/9377)** — Related provider-config robustness gaps; neither yet has a linked fix.

**Health note:** The backlog is not stale by neglect but by **throughput** — maintainers closed a substantial batch today, yet security and context-cost issues continue to arrive faster than fix PRs. Prioritizing a fix for #9528 and a design response to the memory/context-cost cluster (#9361, #9540, #9508) would materially improve project health in the next cycle.

</details>

<details>
<summary><strong>ZeroClaw</strong> — <a href="https://github.com/zeroclaw-labs/zeroclaw">zeroclaw-labs/zeroclaw</a></summary>

# ZeroClaw Project Digest — 2026-12-29

## 1. Today's Overview

ZeroClaw shows **very high sustained activity**, with 16 issues and 50 PRs touched in the last 24 hours (30 PRs still open, 20 merged/closed). No new release was cut today, so work is accumulating on `master` ahead of the next version bump. Activity skews heavily toward **security/runtime hardening and provider robustness**, with a notable cluster around daemon identity (OIDC, `call_local`) and memory/system-prompt correctness. On the risk side, a **high-severity advisory scan failure** (#13798) was opened by the CI bot and remains unaddressed, and several long-lived architecture trackers (#11324, #12707) continue to block dependent work. Overall health is good on throughput but mixed on stability: multiple S2 "degraded behavior" bugs remain open without linked fix PRs.

---

## 2. Releases

**No new releases in the last 24 hours.** (Latest referenced release in-flight is the `v0.9.1` line; several closed PRs are already tagged `release:v0.9.1`, indicating the next patch is being assembled from the current merge queue.)

---

## 3. Project Progress

### Merged / Closed PRs (20 total; highlights)

| PR | Title | Area |
|---|---|---|
| [#12644](https://github.com/zeroclaw-labs/zeroclaw/pull/12644) | `chore(lint): fix clippy lints introduced by Rust 1.99` | Unblocks future toolchain bump |
| [#12352](https://github.com/zeroclaw-labs/zeroclaw/pull/12352) | `fix(providers): recognize claude-opus-5-5 and other adaptive-only models` | Adaptive-thinking routing for Claude ≥4.7 |
| [#12105](https://github.com/zeroclaw-labs/zeroclaw/pull/12105) | `fix(openai): preserve tool-result images in Responses requests` | Multimodal tool outputs |
| [#12552](https://github.com/zeroclaw-labs/zeroclaw/pull/12552) | `fix(deps): patch SMTP advisories with a bounded base64 duplicate` | Security/deps |
| [#12496](https://github.com/zeroclaw-labs/zeroclaw/pull/12496) | `docs(adr): propose daemon-held OIDC refresh … ADR-017` | Enables tracker #12707 |
| [#13681](https://github.com/zeroclaw-labs/zeroclaw/pull/13681) | `fix(tools): reject non-integer pushover priority` | Tool input validation |
| [#12589](https://github.com/zeroclaw-labs/zeroclaw/pull/12589) | `chore(desktop): remove unlinked mobile entrypoint` | Cleanup |
| [#13536](https://github.com/zeroclaw-labs/zeroclaw/pull/13536) | `test(windows): make video fallback fixtures portable` | CI portability |
| [#12670](https://github.com/zeroclaw-labs/zeroclaw/pull/12670) | `docs(agents): correct the direction of workspace.access` | Docs correctness |
| [#12510](https://github.com/zeroclaw-labs/zeroclaw/pull/12510) | `test(gateway): skip reply-end write-deadline test on Windows` | CI stability |

**Themes advanced today:** provider compatibility (Anthropic adaptive thinking, OpenAI Responses images), dependency security patching, and CI/test hygiene. The ADR-017 merge (#12496) formally green-lights the daemon-held OIDC refresh design, unblocking implementation work in #12707 and #13821.

### Newly Opened PRs (today)

- [#13822](https://github.com/zeroclaw-labs/zeroclaw/pull/13822) — `feat(web): show cache reporting coverage and reasoning tokens in chat usage`
- [#13823](https://github.com/zeroclaw-labs/zeroclaw/pull/13823) — `feat(web): queue plain-text follow-ups in an active chat`
- [#13820](https://github.com/zeroclaw-labs/zeroclaw/pull/13820) — `fix(daemon): accept a Feishu heartbeat.target`
- [#13821](https://github.com/zeroclaw-labs/zeroclaw/pull/13821) — `fix(zerocode): reissue managed device cert on interactive OIDC re-login`

---

## 4. Community Hot Topics

Ranked by comment activity among items updated in the last 24h:

1. **[#10755](https://github.com/zeroclaw-labs/zeroclaw/issues/10755)** — *memory: preserve preference provenance when consolidation merges into typed rows* (8 comments, `risk:high`, `domain:security`). The hottest thread today. Underlying need: users want the memory consolidation pipeline to be **auditable** — when a typed `Preference` survives a merge, the incoming update's classification is silently bypassed. This is a correctness-and-trust concern for long-running assistants.
2. **[#10884](https://github.com/zeroclaw-labs/zeroclaw/issues/10884)** — *Streaming clients hard-code a 300s idle timeout that `timeout_secs` cannot raise* (5 comments, `priority:p1`). Underlying need: **configurable timeout control** for slow-first-token reasoning models; operators are hitting "provider timed out" on otherwise healthy turns.
3. **[#11324](https://github.com/zeroclaw-labs/zeroclaw/issues/11324)** — *verify the daemon's identity in `call_local` and share one CLI daemon client* (4 comments, `status:blocked`, `risk:high`, `topic:identity-access`). Blocks consolidation of two one-shot daemon clients; identity verification gap for agent-targeting CLI mutations.
4. **[#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707)** — *[Tracker]: Daemon-held OIDC refresh grants for device sessions (ADR-017)* (2 comments, updated today). Design just merged; implementation now starting (see #13821).
5. **[#13786](https://github.com/zeroclaw-labs/zeroclaw/issues/13786)** — *Skills silently dropped when `max_system_prompt_chars` (64000) exceeded* (2 comments, new this week).

**Analysis:** The community's center of gravity is **security-adjacent correctness** — memory provenance, daemon identity, and prompt-budget enforcement. These are not cosmetic issues; they reflect operators running ZeroClaw in multi-agent/enterprise-adjacent configurations where auditability and identity matter.

---

## 5. Bugs & Stability

Ranked by severity/risk. Note whether a fix PR exists.

| Severity | Issue | Area | Fix PR? |
|---|---|---|---|
| **High** (security) | [#13798](https://github.com/zeroclaw-labs/zeroclaw/issues/13798) — CI advisory scan failed (10 RUSTSEC IDs: 0691–0704, 0724) | deps/CI | ❌ none yet |
| **High** (risk) | [#10755](https://github.com/zeroclaw-labs/zeroclaw/issues/10755) — preference provenance lost on consolidation merge | memory | Related PR #10007 referenced, not a direct fix |
| **S2** | [#10884](https://github.com/zeroclaw-labs/zeroclaw/issues/10884) — hard-coded 300s streaming idle timeout | provider | ❌ none linked |
| **S2** | [#13786](https://github.com/zeroclaw-labs/zeroclaw/issues/13786) — skills silently dropped at prompt budget | runtime | ❌ none linked |
| **S2** | [#13791](https://github.com/zeroclaw-labs/zeroclaw/issues/13791) — Matrix replies strip legitimate leading blockquotes | channel:matrix | ❌ none linked |
| **S2** | [#13206](https://github.com/zeroclaw-labs/zeroclaw/issues/13206) — long non-streamed Anthropic requests cut off | provider:anthropic | Partially mitigated by #12832 (streaming defaults) |
| **S3** | [#11908](https://github.com/zeroclaw-labs/zeroclaw/issues/11908) — system prompt budget not enforced (unlimited default) | runtime | `status:in-progress` |
| **S3** | [#12607](https://github.com/zeroclaw-labs/zeroclaw/issues/12607) — memory recall misses saved fact, stores both versions | memory | ❌ none linked |

**Closed as fixed today:**
- [#13472](https://github.com/zeroclaw-labs/zeroclaw/issues/13472) — Piper TTS sent OpenAI-style requests to Piper's own HTTP server ✅
- [#12067](https://github.com/zeroclaw-labs/zeroclaw/issues/12067) — `untrusted_guard_sensitivity` inverted prompt-guard vs leak-detector ✅
- [#12504](https://github.com/zeroclaw-labs/zeroclaw/issues/12504) — Anthropic unsigned thinking block caused every retry to fail ✅
- [#11710](https://github.com/zeroclaw-labs/zeroclaw/issues/11710) — truncated workspace file told agent to read what the header forbids ✅

**Assessment:** Four bugs closed is solid progress, but the **open S2 list is growing faster than it shrinks** and most open S2s lack linked fix PRs. The advisory scan failure (#13798) is the most urgent — it blocks the dependency-security posture and has zero responses so far.

---

## 6. Feature Requests & Roadmap Signals

**Newly requested / active enhancements:**

| Issue | Request | Signal strength |
|---|---|---|
| [#13794](https://github.com/zeroclaw-labs/zeroclaw/issues/13794) | Dashboard notification for unbound `cron_result` events (instead of appending to every chat) | Medium — UX polish, low-risk |
| [#13761](https://github.com/zeroclaw-labs/zeroclaw/issues/13761) | Official MySQL 8.4 LTS support (beyond MariaDB alias from #12807) | Medium — enterprise DB demand |
| [#11324](https://github.com/zeroclaw-labs/zeroclaw/issues/11324) | Verify daemon identity in `call_local`; unify CLI daemon client | High — security architecture, currently blocked |
| [#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) | Daemon-held OIDC refresh grants (ADR-017) | High — tracker, implementation started |

**Predictions for the next version (`v0.9.1` / `v0.10`):**
1. **Anthropic streaming + adaptive-thinking fixes** (#12352 merged, #12105 merged) — near-certain to ship.
2. **Feishu heartbeat support** — PR #13820 opened today, small and targeted; likely to land in the next patch.
3. **zerocode OIDC device-cert reissue** (#13821) — directly implements the just-merged ADR-017; a realistic `v0.9.1` candidate.
4. **Web dashboard usage/queue improvements** (#13822, #13823) — both opened today by the same author; if review is fast, they could make the next minor.
5. **MySQL 8 official support** (#13761) — larger scope, more likely `v0.10+`.

---

## 7. User Feedback Summary

**Pain points voiced by real users today:**

- **Timeouts are not tunable enough.** #10884 (Audacity88): operators can't raise `timeout_secs` beyond the hard-coded 300s stream idle limit — a direct blocker for slow reasoning models. This is a recurring theme across the provider surface (#13206 is closely related).
- **Memory is unreliable and non-auditable.** #12607 (jamesdwilson) describes a concrete Telegram scenario where recall missed a saved fact, saved a wrong answer, and kept both versions after correction. Combined with #10755, users are telling us **memory needs provenance and correction semantics**, not just storage.
- **Silent data loss is unacceptable.** #13786 and #11908 both describe the system prompt quietly dropping skills/content without clear error — users only notice by observing degraded behavior.
- **Enterprise identity is a real requirement.** #12707 and #13821 show demand for device-bound sessions and IdP refresh continuity (Okta/Entra ID mentioned in ADR-017), typically driven by orgs deploying ZeroClaw at scale.
- **Database flexibility.** #13761 (zhek) asks for genuine MySQL 8 support — "best-effort alias of MariaDB" is not enough for production users.

**Satisfaction signals:** Users are engaged and constructive (detailed repros, timelines, diagnostics), and several bug reporters have seen their issues closed within days (#13472, #12504, #12067). That responsiveness is a positive health indicator.

---

## 8. Backlog Watch

Important items needing maintainer attention — long-lived, high-impact, or stalled:

| Item | Age | Status | Why it matters |
|---|---|---|---|
| [#10755](https://github.com/zeroclaw-labs/zeroclaw/issues/10755) — memory provenance | ~3.5 months (since 2026-09-10) | open, `risk:high`, 8 comments | Highest-comment issue; correctness gap in memory pipeline. Referenced PR #10007 doesn't fully address it. |
| [#10884](https://github.com/zeroclaw-labs/zeroclaw/issues/10884) — 300s idle timeout | ~3.5 months (since 2026-09-15) | open, `priority:p1`, no fix PR | Blocks slow-model users; trivial-sounding but high user impact. |
| [#11324](https://github.com/zeroclaw-labs/zeroclaw/issues/11324) — daemon identity in `call_local` | ~3 months (since 2026-10-01) | **`status:blocked`**, `risk:high` | Blocks CLI identity hardening; follow-up from #10876 and #11313. |
| [#11908](https://github.com/zeroclaw-labs/zeroclaw/issues/11908) — prompt budget not enforced | ~2.3 months (since 2026-10-20) | `status:in-progress` | Three compounding defects; affects all agents at scale. |
| [#12707](https://github.com/zeroclaw-labs/zeroclaw/issues/12707) — OIDC refresh tracker | ~1.2 months (since 2026-11-25) | tracker, moving now | Design merged (#12496); watch implementation slices (e.g. #13821). |
| [#13083](https://github.com/zeroclaw-labs/zeroclaw/pull/13083) — compose execution scopes / approval replies | ~3.5 weeks (since 2026-12-05) | **open XL PR**, no merged activity | Large cross-cutting PR (agent + channel + approval); could become a merge bottleneck. |
| [#12316](https://github.com/zeroclaw-labs/zeroclaw/pull/12316) — SimpleX messaging + voice + encrypted calls | ~1.7 months (since 2026-11-09) | open XL PR | Long-running XL channel addition; needs reviewer bandwidth or explicit deferral. |
| [#13272](https://github.com/zeroclaw-labs/zeroclaw/pull/13272) — AI/ML API provider + web search | ~2.5 weeks (since 2026-12-11) | `needs-author-action`, `risk:high` XL | Stalled awaiting author; blocks provider expansion PR. |

**Maintainer priorities suggested by the data:**
1. Triage the **advisory scan failure (#13798)** — zero comments and a `risk:high` label make this the single most urgent open item.
2. Assign owners to **#10884, #13786, #13791** — three S2 bugs with no fix PR in flight.
3. Unblock **#11324** (currently `status:blocked`) — it gates daemon identity consolidation and interacts with the OIDC workstream.
4. Decide on the two **XL PRs (#13083, #12316)** — either schedule review or explicitly park them so contributors aren't left guessing.

---

*Digest generated from GitHub data current as of 2026-12-29. Activity assessment: **high-throughput, security-weighted, with a growing open-bug tail that warrants triage attention.***

</details>

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*